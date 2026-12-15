# Learning About Database Performance Optimization Features in PostgreSQL 18 @Software Design

## Source

- 「Software Design April. 2026 PostgreSQL 18 に学ぶデータベース高速化機能」 - 三苫篤、篠田典良、寺内大輝、小山哲志（著）

## Chapter 1: Mechanism and speedup of data processing

> データ処理のしくみと高速化

### なぜ RDBMS はファイルを直接操作するより早いのか

RDBMS では、ファイルの検索、参照、複数同時更新などの操作が効率的に行われるしくみを持つ。
PostgreSQL では次のような仕組みを組み合わせて、これらの操作を高速化している。

- インデックス：全件操作せずに目的のデータに高速にアクセスする
- キャッシュ／バッファ：一度読み込んだデータを再利用するために保存する
- オプティマイザー：最も I/O が少なくなる実行計画を立てる
- MVCC（Multi-Version Concurrency Control）：参照と更新の競合を最小限にし、ロックによる遅延を減らす

### PostgreSQL の内部構造と処理の流れ

PostgreSQL では SQL を使ってデータ操作する場合、次の流れで処理を行います。

```mermaid
---
title: SQLの処理フロー
---
flowchart TD
    A([SQL]) --> B[Parser/Analyzer（構文解析／意味解析）]
    B --> C[Rewriter（書き換え）]
    C --> D[Planner/Optimizer（計画作成／最適化）]
    D --> E[Executer（実行）]
```

データ操作で更新されたデータは次のプロセスやしくみを使って安全かつ高速に書き込みが行われます。

```mermaid
---
title: データ書き込みフロー
---
flowchart LR
    A(バックエンド) <--① 更新データ-->B@{ shape: win-pane, label: "共有バッファ" }
    A --② 操作ログ--> C@{ shape: win-pane, label: "WALバッファ" }
    B --> D(bgwriter)
    D --少しずつdirtyデータをディスクに書き出す--> E@{ shape: cyl, label: "データディスク" }
    B --> F(checkpointer)
    F --④ 残っているdirtyデータをディスクに書き出す--> E
    C --> G(WAL writer)
    G --③--> H@{ shape: cyl, label: "WALディスク" }
```

<!-- spell-checker: words bgwriter checkpointer -->

内部プロセスの役割

#### （１）バックエンドプロセス

SQL 文を受け取り、共有バッファや WAL バッファにデータを反映させる。

#### （２）共有バッファ

データベースのテーブルやインデックスを保持しているメモリ空間。
PostgreSQL 18では非同期 I/O 機能が導入され、複数の読み込み処理を並列で実行できるようになった。

#### （３）WAL（Write-Ahead Logging）、WAL Writer

データをディスクに書き込む前に、変更内容をログに書き込むことで可用性を保証する。

WAL バッファーがいっぱいになった、またはトランザクションが COMMIT されたタイミングで、WAL Writer プロセスが WAL バッファーのデータを WAL ディスクに書き出します。

その後、後述のチェックポイントなどの同期タイミングで、変更文のデータがデータディスクに書き出されるまでは、WAL ディスクに記録されたログを使ってデータディスクを復旧できます。

#### （４）bgwriter（バックグラウンドライター）、checkpointer（チェックポインター）

WAL に書き込まれた変更をデータディスクに書き込む（永続化する）プロセスです。
定期的に実行するのが bgwriter であり、チェックポイントのタイミングで実行するのが checkpointer です。

#### （５）OS のファイルキャッシュ

bgwriter や checkpointer がデータディスクに書き出す際に、OS のファイルキャッシュを利用して効率的に書き込みを行います。

### 高速化に最適なバッファーの設定値

性能のボトルネックになり得るものとして次の３つがあります。

- メモリ不足
- ディスク I/O 処理時間
- 実行計画のズレ

PostgreSQL では設定値を適切に調整することで、これらのボトルネックを緩和し、性能を向上させることができます。

#### メモリ不足による遅延に効く設定値

|設定値|説明|推奨値|
|---|---|---|
|`shared_buffers`|共有バッファのサイズ。読み取りが多く、同じデータを繰り返し触る場合に有効です。|RAM の25%〜40%|
|`work_mem`|クエリ操作（sort/hash 等）に使えるメモリのサイズ。hash 系の操作では「`work_mem` × `hash_mem_multiplier`」まで使えます。ORDER BY, DISTINCT, GROUP BY, Hash Join, Hash Agg などの演算速度に有効。|`WORK/(N×O×W×p×S)`<br>`WORK`: 利用可能なメモリ量から shared_buffers などを引いた値、<br>`N`: 同時に走る思いクエリの数、<br>`O`: １クエリで同時に使われる sort と hash のノード数、<br>`W`: 並列ワーカー数、<br>`p`: `hash_mem_multiplier`の値、<br>`S`: 安全率（1.5ぐらい）|
| `maintenance_work_mem`|メンテナンス操作（VACUUM, CREATE INDEX など）に使えるメモリのサイズ。裏側で実行される VACUUM、インデックス作成が速くなり、全体の安定性能がます。|メインテナンス用メモリ数/（同時起動ワーカープロセス数＋手動 VACUUM 数）|

#### ディスク書き込み待ちに効く設定値

|設定値|説明|推奨値|
|---|---|---|
|`max_wal_size`|チェックポイントが走る WAL の閾値。書き込みが多い時の I/O スパイクや周期的な遅延を防ぐ。ただし復旧時間とトレードオフ|書き込みが多い場合は8GB〜64GB、小規模の場合は2GB〜8GB|
|`checkpoint_timeout`|チェックポイントが実行される間隔。短すぎると I/O スパイクが発生しやすく、長すぎると復旧時間が長くなる。|10分〜30分|

#### 実行計画のズレによるパフォーマンス低下に効く設定値

|設定値|説明|推奨値|
|---|---|---|
|`random_page_cost`|インデックスアクセス（ランダム I/O）を行う際のコスト。値が大きいほどシーケンシャルスキャンが選ばれやすくなる。SSD/NVMe の場合は低めに設定するのが一般的。|SSD/NVMe: 1.1〜4.0<br>HDD: 3.0〜4.0|
|`effective_io_concurrency`|OS が並列 I/O をさばける度合い。値を大きくすることでビットマップヒープスキャンなどでの読み取り効率が良くなる。|SSD/NVMe: 100〜300<br>HDD: 2〜20|
|`effective_cache_size`|Planner がキャッシュサイズとして渡す見積もり値。実際に割り当てられるサイズではありません。値を大きくすることでインデックススキャンが選ばれやすくなる。|RAM の50%〜75%|

### WAL の高速化

WAL は順序保証が必要なため非同期 I/O は利用できません。
WAL の高速化には次のような地道な工夫が必要です。

- WAL ディスクを早いディスクに割り当てる
- WAL のデータ量を減らす
- WAL の書き込み回数を減らす

実は WAL の書き込みを非同期にする `synchronous_commit` 設定もありますが、WAL はデータベースがクラッシュした際のデータ復旧を保証する機能でもあるため、慎重に設定する必要があります。

### MVCC の性能を保持する仕組み

MVCC（Multi-Version Concurrency Control）は、データを更新する際、データを直接上書きするのではなく、新しい行にデータを追加することで、同じデータに複数のデータ操作がされた場合でも、読み取りをなるべく止めずに書き込みを進めることができます。
ただし、古いバージョンのデータは不要になった時点で削除する必要があります。

### autovacuum 機能による処理の自動化

PostgreSQL では、autovacuum 機能により、VACUUM 処理と ANALYZE 処理が自動で行われます。

- VACUUM 処理：更新／削除で発生した「不要行(dead tuple)」を削除し、肥大化や性能悪化を防ぐ。
- ANALYZE 処理：「不要行（dead tuple）」削除による統計情報のズレを更新する。

#### VACUUM のトリガ（更新／削除ベース）

閾値：

```text
autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × テーブルサイズ
```

例：レコード数が1,000万件の場合

```text
autovacuum_vacuum_threshold = 2000
autovacuum_vacuum_scale_factor = 0.02

2,000 + (0.02 × 10,000,000) = 202,000
```

202,000 の更新／削除が発生した時点で VACUUM が実行されます。

#### ANALYZE のトリガ（挿入／更新／削除ベース）

閾値：

```text
autovacuum_analyze_threshold + (autovacuum_analyze_scale_factor × テーブルサイズ)
```

例：レコード数が1,000万件の場合

```text
autovacuum_analyze_threshold = 2000
autovacuum_analyze_scale_factor = 0.05

2,000 + (0.05 × 10,000,000) = 502,000
```

502,000 の更新／削除が発生した時点で ANALYZE が実行されます。

個別の閾値を設定する：

```sql
ALTER TABLE テーブル名
SET (
  autovacuum_vacuum_scale_factor = 0.01,    -- 1% 
  autovacuum_vacuum_threshold = 2000,       -- 最低 2000 行
  autovacuum_analyze_scale_factor = 0.03,   -- 3%
  autovacuum_analyze_threshold = 1000
);
```

<!-- spell-checker: words autovacuum MVCC -->

## Chapter 2 Transactions and Backup

> トランザクションとバックアップ

### データベースの３原則

データベース設計ではデータの安全性を、次の３原則で確保します。

- 「完全性」操作したデータが壊れない
- 「一貫性」システム間で操作したデータの整合性を保つ
- 「化要請」必要なときにデータを操作できる

### トランザクションの仕組み

PostgreSQL ではトランザクションは、MVCC と WAL、トランザクション ID（XID）とトランサクション状態を組み合わせて管理されます。

COMMIT は次のように行われます：

1. BEGIN：
    - トランザクションを識別する ID（XID）を確保する
2. データ操作（INSERT/UPDATE/DELETE）：
    - メモリ上（共有バッファ）常に XID 付きで新しい行データを作成する。
    - WAL バッファに書き込む
3. COMMIT：
    - WAL にコミットレコードを作成する
    - WAL バッファの変更データを WAL ディスクに同期する
    - XID のトランザクション状態を COMMITTED にする
4. その後、チェックポイント処理などで、メモリ上のデータをデータディスクに書き込まれる。

ROLLBACK は次のように行われます：

1. BEGIN:
   - COMMIT の時と同じ
2. データ操作（INSERT/UPDATE/DELETE）：
   - COMMIT の時と同じ
3. ROLLBACK：
    - XID のトランザクション状態を ABORTED にする、XID のトランザクションデータは COMMITTED のものしか参照されないため、外から見えなくなる
    - COMMIT と異なり、WAL ディスクには同期処理されず、後から WAL ディスク書かれる
4. その後、VACUUM 処理が実行され、ABORTED データが削除される
  
### 複数のトランザクションで一貫性を保つ仕組み

複数のトランザクションで同時にデータ処理が行われる場合、コミットされていないデータは参照されません。また、同じ行のデータを更新しようとした場合、後から更新しようとしたトランザクションはロックされ、処理が待たされます。
これにより個々のトランザクションが分離され、データの整合性が守られます。

このトランザクション分離には用途に応じた分離レベルがあり、PostgreSQL では３種類の分離レベルがサポートされています。

| 分離レベル | 一貫性 | 処理性能　| 理由・メカニズム |
|------------|--------|------------|------------------|
| `READ COMMITTED` | 文単位で一貫性を保証 | 高 | クエリごとに最新の確定データを読むだけ。ロックの保持時間が短く、競合が起きにくいため、並列処理に向いている。 |
| `REPEATABLE READ` | トランザクション開始時点の一貫性を保証 | 中 | 最初に見たスナップショットを保持し続ける。他の更新と衝突するとエラーになるため、リトライのコストがわずかに発生する。 |
| `SERIALIZABLE` | 完全な直列化保証 | 低 | 全トランザクションの依存関係を監視。矛盾の予兆があれば即エラーにするため、リトライ頻度が高く全体の処理量は落ちる。 |

### 可用性と安全性

可用性は、非常に重要な機能ですが、データベース単体で実現するのは難しい機能であります。
そのため、データベースを複数持つなど、システムに冗長性を持たせることで「可用性」を確保することになりますが、このための複数のデータベースをリアルタイムに同期させるレプリケーションの仕組みが必要になります。

レプリケーションを導入したとしても、データの損失や破損を完全に防ぐことはできません。そのため、定期的なバックアップの取得と、バックアップからの復元手順を確立しておくことが重要です。

#### バックアップの種類

PostgreSQL では、小さいデータベースやテーブル単位にフルバックアップを取るのであれば `pg_dump` コマンドで手軽に実行できます。
データベースサイズが巨大になってくるとフルバックアップを毎回取るのは時間的に難しくなりますし、データベースの I/O にも負荷がかかります。

PostgreSQL 18 であれば、最初にベースバックアップを取っておけば、あとは差分バックアップをつかうことで、日々の差分だけを高速にバックアップできます。

#### 差分バックアップの取得

差分バックアップを取得するには、まず次の設定が必要になります。

```ini
# postgresql.conf
wal_level = replica
summarize_wal = on
```

初回はベースバックアップが必要です。

```bash
pg_basebackup -D /path/to/backup/full -P 
```

次に差分バックアップを取得します。
`--incremental` にとりたい差分バックアップの１つ前に取得したバックアップの `backup_manifest` を指定する必要があります。

```bash
# 1日目
pg_basebackup -P --incremental=/path/to/backup/full/backup_manifest -D /path/to/backup/2026-04-01

# 2日目
pg_basebackup -P --incremental=/path/to/backup/2026-04-01/backup_manifest -D /path/to/backup/2026-04-02

# 3日目
pg_basebackup -P --incremental=/path/to/backup/2026-04-02/backup_manifest -D /path/to/backup/2026-04-03
```

#### 差分バックアップの統合

差分バックアップからデータベースを復元するには、差分バックアップを統合する必要があります。
例として、フルバックアップから2026年4月3日までの差分バックアップを統合します。

```bash
pg_combinebackup -o /path/to/backup/combined \
  /path/to/backup/full \
  /path/to/backup/2026-04-01 \
  /path/to/backup/2026-04-02 \
  /path/to/backup/2026-04-03
```

`pg_verifybackup` コマンドで、統合した環境を検証します。

```bash
pg_verifybackup /path/to/backup/combined
```

#### 統合環境でデータベースの復元

出力したディレクトリをデータディレクトリに指定すると、復元したデータベースにアクセスできます。

```bash
pg_ctl -o "-p 5433" start -D /path/to/backup/combined start
```

## Chapter 3 Query optimization using the optimizer

> オプティマイザーによるクエリの最適化

### クエリー実行の流れ

PostgreSQL クライアントがデータベースに接続し、認証が完了すると SQL 文を投入できます。
一部例外はありますが、投入された SQL 文は次の手順で実行されます。

1. 構文解析（パーサー）：
   - 投入された SQL の構文を解析
   - 実行しやすいパースツリーに変換

2. セキュリティのチェック（アナライザー）：
   - SQL を投入したユーザーが実行可能か、指定されたテーブルやビューに対するアクセス権限があるかをチェックする

3. 実行計画の作成（リライターとオプティマイザー（プランナー））：
   - 同じ結果になることを保証しつつ、高速化できる SQL に変換する
   - オプティマイザーが最適な実行計画を選択する

4. SQL の実行（エグゼキューター）：
   - 決定された実行計画に従って SQL を実行する

### 実行計画とは何か

SQL を実際に実行する具体的な内部手順を実行計画と呼びます。
実行計画はオプティマイザーが自動的に作成するものであり、優れた実行計画を自動的に選ぶことがオプティマイザーの機能と言えます。

例として次の SQL の実行計画を確認してみましょう。

```sql
EXPLAIN SELECT * FROM data1 AS d1 INNER JOIN data2 as d2 ON d1.col1 = d2.col1 
  WHERE d1.col1 IN (1000, 2000) ORDER BY d1.col2;
```

```console
                            QUERY PLAN
-------------------------------------------------------------------
Sort  (cost=29.78..29.79 rows=2 width=28)
  Sort Key: d1.col2
  ->  Nested Loop (cost=0.85..29.77 rows=2 width=28)
        ->  Index Scan using data1_pkey on data1 d1  (cost=0.42..12.88 ...)
              Index Cond: (col1 = ANY ('{1000,2000}'::integer[]))
        ->  Index Scan using data2_pkey on data2 d2  (cost=0.42..8.44 ...)
              Index Cond: (col1 = d1.col1)
(7 rows)
```
<!-- spell-checker: words pkey -->

これらの実行計画を構成するひとつひとつの要素をノードと呼びます。
実行計画は「複数のノードをツリー構造にまとめたもの」と言えます。

主なノードを以下に示します。

テーブルやインデックスを検索するノード：

|ノード|説明|
|---|---|
|`Seq Scan`|テーブルを先頭ブロックから終端ブロックまでまで全て読み込む。読み込む順序は決まっていません。|
|`Index Scan`|インデックスをつかって対象データを検索します。結果に必要な列情報がインデックスに含まれている場合は、テーブル本体を読み込まずに済みます。|
|`Bitmap Heap Scan`, `Bitmap Index Scan`|テーブルやインデックスから取得したデータを元に、ビットマップ表を作成して検索に使用します。データの種類が少ない（カーディナリティが高い）場合に有効です。|

テーブルを結合するノード：

|ノード|説明|
|---|---|
|`Nested Loop`|最初に参照するテーブル（駆動表や外部表と呼ばれる）から１件データを取得し、そのデータを元に結合テーブル（内部表）を検索する。小規模のテーブルでよく使用される。|
|`Merge Join`|ソートされた状態から結合相手を一致させる方法。データがソートされていない場合ソートのコストがかかる。インデックスの範囲検索のように事前にソート済みデータが存在する場合よく使用される。|
|`Hash Join`|小さなテーブルのデータからハッシュテーブルを作成し、結合先のテーブル列のハッシュ値と一致させる結合方式です。使用するメモリ量は大きくなるが、大規模なテーブル間で高速。|

その他のノード：

|ノード|説明|
|---|---|
|`Append`|主に SQL 文の UNION 句によるデータ結合を行うノード。|
|`Sort`|データのソートを行う、ORDER BY 句がない場合でも内部的に実行される場合がある。|
|`Aggregate`|MAX や COUNT などデータ集約を行う関数に対応するノード。|

### EXPLAIN 文の構文

EXPLAIN 文は、SQL 文だけでなく、いくつかオプションも指定できます。

|オプション|内容|デフォルト|
|---|---|---|
|`ANALYZE`|実際に SQL を実行して実行計画を確認する|OFF|
|`COSTS`|ノードのコストを表示|ON|
|`VERBOSE`|詳細情報を表示|OFF|
|`FORMAT`|実行計画出力フォーマット|TEXT|
|`WAL`|更新情報（WAL）の出力|OFF|
|`GENERIC_PLAN`|汎用実行計画の出力|OFF|

### 実行計画の変更

PostgreSQL で使用できるノードの種類は `enable_` で始まる24個のパラメータによって決まります。
主な実行計画ノードの制御パラメータを以下に示します。

|パラメータ|説明|デフォルト|
|---|---|---|
|`enable_seqscan`|Seq Scan の使用|ON|
|`enable_sort`|Sort 処理の使用|ON|
|`enable_indexscan`|Index Scan の使用|ON|
|`enable_indexonlyscan`|Index Only Scan の使用|ON|
|`enable_bitmapscan`|ビットマップスキャンの使用|ON|
|`enable_nestloop`|Nested Loop 結合の使用|ON|
|`enable_hashjoin`|ハッシュ結合の使用|ON|
|`enable_partitionwisde_join`|パーティション同士の結合処理の使用|ON|

<!-- spell-checker: words seqscan sort indexscan indexonlyscan bitmapscan -->
<!-- spell-checker: words nestloop hashjoin partitionwisde -->

パラメータにより無効化（OFF）されたノード種類は実行計画には登場しなくなりますが、
完全に使用されなくなるわけではありません。状況によっては、無効化されたノードが実行計画に含まれることもあります（Disabled: true と表示されます）。

標準の PostgreSQL では、テーブルの結合方法や、使用するインデックスなど SQL 文を実行する具体的な実行方法は SQL 文に指定できません。
実行計画を強制的に変更するには、前述のパラメータを変更するか、拡張モジュール `pg_hint_plan` をインストールして SQL 文にヒントを埋め込みます。

### コストの計算

１つの SQL 文に対して、オプティマイザーは複数の実行計画案を作成し、最終的には最もコストが低い実行計画を選択します。
コストはノードごとに計算されて、下位ノードから上位ノードへ積み上げられます。
EXPLAIN 文の出力には、次のように各ノードのコストが表示されます。

```text
Sort  (cost=29.78..29.79 rows=2 width=28)
```

最初の数値は、ノードの初期コストです。下位ノードのコストの集計値結果や、ノード自身の処理にかかるコストが含まれます。
次の数値は、ノードの最終的なコストです。
`rows` はノードが返す行数の推定値、`width` は行の平均サイズ（バイト単位）を示します。

一部のコストはパラメータで調整できます。

|パラメータ名|内容|デフォルト値|
|---|---|---|
|`cpu_index_tuple_cost`|インデックス検索のコスト|0.005|
|`cpu_operator_cost`|演算子、関数のコスト|0.0025|
|`cpu_tuple_cost`|行の処理のコスト|0.01|
|`random_page_cost`|ランダムアクセスのページコスト|4.0|
|`seq_page_cost`|シーケンシャルスキャンのページコスト|1.0|

`random_page_cost` が `seq_page_cost` の4倍になっているのはストレージが HDD の頃からの伝統です。
高速な SSD を使用する場合は、`random_page_cost` を `seq_page_cost` に近づけることで、より現実的なコスト計算が可能になります。

### 統計情報

## Chapter 4 Index

> インデックス

### インデックスとは

PostgreSQL におけるインデックスは、データベース上に作成されるスキーマオブジェクトで、主な目的は検索の高層化です。

インデックスは、管理者が手動で作成する場合と、テーブルの主キー（PRIMARY KEY）や一意制約（UNIQUE）に基づいて自動的に作成される場合があります。

ここでは最も利用される可能性が高い B-tree インデックス（Multi-way Balanced Tree Index）について説明します。

### インデックスの構造

B-Tree インデックスは、指定された列のデータを昇順（デフォルト）にソートして、列値とテーブル内の物理的な位置情報（TID）を格納します。

```mermaid
flowchart TD
    SQL(["SELECT * FROM data1 WHERE col1=40"])
    SQL -.-> R["ルート\n[ 2 | 31 | 65 ]"]
    R --> M1["中間#1\n[ 2 | 10 | 25 ]"]
    R --> M2["中間#2\n[ 31 | 47 | 60 ]"]
    R --> M3["中間#3\n[ 65 | 81 | 97 ]"]

    M1 --> L1["リーフ#1\n[ 2 | 9 ]"]
    M1 --> L2["リーフ#2\n[ 10 | 24 ]"]
    M1 --> L3["リーフ#3\n[ 25 | 30 ]"]

    M2 --> L4["リーフ#4\n[ 31 | 40 ]"]
    M2 --> L5["リーフ#5\n[ 47 | 55 ]"]
    M2 --> L6["リーフ#6\n[ 60 | 62 ]"]

    M3 --> L7["リーフ#7\n[ 65 | 71 ]"]
    M3 --> L8["リーフ#8\n[ 81 | 90 ]"]
    M3 --> L9["リーフ#9\n[ 97 | 99 ]"]
```

- ルートページ：ツリーの構造の先頭ページを指し、インデックス検索の起点となる。内部ページへの分岐先ブロックの位置情報を保持する。
- 内部ページ：下位ページへの分岐先ブロックの位置情報を保持する。階層が深いインデックスでは下位ページも内部ページとなる。隣接する内部ページへの位置情報も持つ
- リーフページ：列値とテーブル内のレコード位置情報を保持します。隣接するリーフ情報への位置情報も保持します。

### インデックスの作成

インデックスの作成は、`CREATE INDEX` 文を使用して行います。

```sql
CREATE INDEX [スキーマ名.]インデックス名 ON [スキーマ名.]テーブル名 [USING 種類] (列名 [, 列名]) [TABLESPACE テーブルスペース名];
```
<!-- spell-checker: words TABLESPACE -->

USING で指定できるインデックスの種類は、`pg_am` カタログを検索することで確認できます。省略時は `btree` が使用されます。

```sql
SELECT amname FROM pg_am WHERE amtype = 'i';
```
<!-- spell-checker: words amname amtype -->

```console
 amname 
--------
 btree
 hash
 gist
 gin
 spgist
 brin
(6 rows)
```
<!-- spell-checker: words spgist -->

インデックスの種類はアクセスメソッド（Access Method）を定義することで拡張できます。

例えば data1 テーブルに対して、col2 列にインデックスを作成する場合は以下のようになります。

```sql
CREATE TABLE data1(col1 INT PRIMARY KEY, col2 TEXT);
CREATE INDEX idx_data1_col2 ON data1(col2);
```

作成したインデックスは、`pg_indexes` カタログを検索することで確認できます。

```sql
SELECT indexname, tablename, indexdef FROM pg_indexes WHERE tablename = 'data1';
```
<!-- spell-checker: words indexname tablename indexdef -->

```console
   indexname    | tablename |                             indexdef                              
----------------+-----------+-------------------------------------------------------------------
 data1_pkey     | data1     | CREATE UNIQUE INDEX data1_pkey ON public.data1 USING btree (col1)
 idx_data1_col2 | data1     | CREATE INDEX idx_data1_col2 ON public.data1 USING btree (col2)
(2 rows)
```

### インデックスの利用

インデックス自体は、SQL 分からは透過的であるため、SQL 文にインデックスを指定することはありません(pg_hint_plan 拡張モジュール等を使用した場合を除く)

実際にインデックスが使われるかは実行計画を確認します。

```sql
EXPLAIN SELECT * FROM data1 WHERE col2 = 'some_value';
```

```console
                                 QUERY PLAN
-----------------------------------------------------------------------------
 Bitmap Heap Scan on data1  (cost=4.20..13.67 rows=6 width=36)
   Recheck Cond: (col2 = 'some_value'::text)
   ->  Bitmap Index Scan on idx_data1_col2  (cost=0.00..4.20 rows=6 width=0)
         Index Cond: (col2 = 'some_value'::text)
(4 rows)
```

アプリケーションが発行した SQL が実際にインデックスを利用したかどうかは、
pg_stat_{all|user|sys}_indexes ビューを確認することで確認できます。

```sql
SELECT * FROM pg_stat_all_indexes WHERE relname = 'data1';
```

```console
relid | indexrelid | schemaname | relname |  indexrelname  | idx_scan |         last_idx_scan         | idx_tup_read | idx_tup_fetch | stats_reset 
-------+------------+------------+---------+----------------+----------+-------------------------------+--------------+---------------+-------------
 16390 |      16396 | public     | data1   | data1_pkey     |        0 |                               |            0 |             0 | 
 16390 |      16398 | public     | data1   | idx_data1_col2 |        1 | 2026-12-20 08:22:25.368697+00 |            0 |             0 | 
(2 rows)
```
<!-- spell-checker: words indexrelid indexrelname relid relname schemaname -->

- `idx_scan`: インデックスがスキャンされた回数
- `last_idx_scan`: 最後にインデックスがスキャンされた日時
- `idx_tup_read`: インデックスから読み取られたタプルの数
- `idx_tup_fetch`: インデックスからテーブルがフェッチされたタプルの数

### インデックスの作成指針

- 一致検索や大丈関係：WHERE 句で一致検索（=、IS NULL）や大小検索（<、>、BETWEEN）に指定する列に作成する。左辺に関数や計算を指定するとインデックスが使用されませんん。

- ワイルドカード：WHERE 句で文字列の右側や中間にワイルドカードを使う（LIKE 'ABC%'）列に作成する。文字列の先頭をワイルドカードに指定した場合（LIKE '%ABC'）はインデックスが使用されません。ただし、文字列型は、ロケール設定が有効な場合はインデックス検索が行われない場合があります。

- データの絞り込み：WHERE 句に記述することで、テーブル内おおよそ10%以下に絞り込める場合に作成します。それ以上大きい割合は、全件検索（Seq Scan）が選択される可能性が高くなります。

- テーブルの結合：テーブル間の結合に使用する列に作成します。

- ORDER BY 句を使用する列に作成：ソートする列に作成する。

インデックスの作りすぎは、ストレージ容量の増加や、更新パフォーマンスの低下の恐れがあるため、これらの条件に合致する列すべてインデックスを作成する必要はありません。パフォーマンスの向上とリスクのバランスをみて作成してください。

### 主要なインデックスの特徴

#### HASH インデックス

指定された列のハッシュ値（32ビットハッシュ）をインデックス用データとして格納します。

- 利点：インデックスが格納されるストレージサイズを小さくできる
- 欠点：一致検索にしか使用できない

```sql
CREATE INDEX idx_data1_col2_hash ON data1 USING HASH (col2);
```

```console
# \d data1
               Table "public.data1"
 Column |  Type   | Collation | Nullable | Default 
--------+---------+-----------+----------+---------
 col1   | integer |           | not null | 
 col2   | text    |           |          | 
Indexes:
    "data1_pkey" PRIMARY KEY, btree (col1)
    "idx_data1_col2" btree (col2)
    "idx_data1_col2_hash" hash (col2)
```

#### BRIN インデックス

BRIN（Block Range INdex）インデックスは、テーブルの物理的なブロック範囲ごとに要約情報を格納するインデックスです。

- 利点：B-Tree インデックスと比較すると、とても小さい容量のストレージで済む
- 欠点：元データがソートされていない場合に検索が低速になる。

テーブル全件検索（Seq Scan）では性能が出ないが、B-Tree インデックスを作成するとリソース使用量が大きすぎる場合に有効。

```sql
CREATE INDEX idx_data1_col2_brin ON data1 USING BRIN (col2) WITH (pages_per_range = 128);
```

```console
# \d data1
               Table "public.data1"
 Column |  Type   | Collation | Nullable | Default 
--------+---------+-----------+----------+---------
 col1   | integer |           | not null | 
 col2   | text    |           |          | 
Indexes:
    "data1_pkey" PRIMARY KEY, btree (col1)
    "idx_data1_col2" btree (col2)
    "idx_data1_col2_brin" brin (col2) WITH (pages_per_range = 128)
```

#### UNIQUE インデックス

検索性能の向上だけではなく、データの一意性を保証するために作成するインデックスです。
主キー制約（PRIMARY KEY）や一意制約（UNIQUE）を作成すると、同じ名前の UNIQUE インデックスが自動的に作成されます。

#### 複数列インデックス

インデックスは単一列に対して作成する場合が多いですが、次のような場合には複数列でのインデックス作成が有効です。

- WHERE 句で複数の列を条件に指定する場合：それぞれ独立した列にインデックスを作成する場合、SQL 文の実行次に利用できるのはどちらかのインデックスになります。
- 出力列をインデックスに含める場合：テーブルに対する参照をせずにインデックスのみで SQL の実行が完結する（Index Only Scan）ため。

#### ファンクションインデックス

WHERE 句の左辺に演算子や関数を指定すると、通常インデックスは使用されません。

```sql
EXPLAIN (COSTS OFF) SELECT * FROM data1 WHERE col1 = 100;
```

```console
              QUERY PLAN
--------------------------------------
 Index Scan using data1_pkey on data1
   Index Cond: (col1 = 100)
(2 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT * FROM data1 WHERE col1 + 0 = 100;
```

```console
          QUERY PLAN
------------------------------
 Seq Scan on data1
   Filter: ((col1 + 0) = 100)
(2 rows)
```

CREATE INDEX 文に関数や演算子を指定することで、ファンクションインデックスを作成できます。

```sql
CREATE INDEX idx_data1_col1_plus_0 ON data1 ((col1 + 0));
```

```console
# \d data1
               Table "public.data1"
 Column |  Type   | Collation | Nullable | Default 
--------+---------+-----------+----------+---------
 col1   | integer |           | not null | 
 col2   | text    |           |          | 
Indexes:
    "data1_pkey" PRIMARY KEY, btree (col1)
    "idx_data1_col1_plus_0" btree ((col1 + 0))
    "idx_data1_col2" btree (col2)
```

```sql
EXPLAIN (COSTS OFF) SELECT * FROM data1 WHERE col1 + 0 = 100;
```

```console
                    QUERY PLAN
--------------------------------------------------
 Bitmap Heap Scan on data1
   Recheck Cond: ((col1 + 0) = 100)
   ->  Bitmap Index Scan on idx_data1_col1_plus_0
         Index Cond: ((col1 + 0) = 100)
(4 rows)
```

#### その他のインデックス

PostgreSQL には標準で GiST（Generalized Search Tree）、SP-GiST（Space-Partitioned GiST）と呼ばれるインデックスの種類をサポートしています。
これらが独自のデータ型からインデックスを利用するためのテンプレートとして利用できます。

GIN（Generalized Inverted Index）は配列や全文検索昨日に対する利用が想定されています。

### PostgreSQL 18 の新機能

- Index Skip Scan：複数列インデックスで、WHERE 句にインデックスの第１列を使用しない場合でも、インデックス検索を行う

   ```sql
   CREATE INDEX idx1_data1 ON data1 (col1, col2);
   ```

   ```sql
   EXPLAIN (COSTS OFF) SELECT * FROM data1 WHERE col2 = 'value';
   ```

   ```console
                    QUERY PLAN
    --------------------------------------------
    Bitmap Heap Scan on data1
      Recheck Cond: (col2 = 'value'::text)
      ->  Bitmap Index Scan on idx1_data1
            Index Cond: (col2 = 'value'::text)
    (4 rows)
    ```

- UNIQUE インデックスに対する最適き：NOT NULL 制約とUNIQUE インデックスに指定された列が GROUP BY 句に含まれる場合、それ以外の列を　GROUP BY 句から外す最適化が行われる様になりました。

   ```sql
   EXPLAIN (COSTS OFF) SELECT col1, col2 FROM data1 GROUP BY col1, col2;
   ```

   ```console
          QUERY PLAN
   -------------------------
    HashAggregate
      Group Key: col1
      ->  Seq Scan on data1
   (3 rows)
   ```

## Chapter 5 Parallel processing and JIT

> 並列処理と JIT

### パラレルクエリ

#### パラレルクエリとは

パラレルクエリは１つのクエリをPostgreSQL内部で並列に処理して高速化するしくみです。

```mermaid
graph LR
    R[リーダープロセス]

    R --"①ワーカープロセス生成"--> W1["ワーカープロセス1"]
    R --"①ワーカープロセス生成"--> W2["ワーカープロセス2"]
    R --"①ワーカープロセス生成"--> W3["ワーカープロセス3"]
   
    W1 <--"②並列処理"--> T@{ shape: win-pane, label: "テーブル" } 
    W2 <--"②並列処理"--> T
    W3 <--"②並列処理"--> T

    W1 --"③処理結果集約"--> R
    W2 --"③処理結果集約"--> R
    W3 --"③処理結果集約"--> R
    
    R -."④後続処理へ連携".-> X["後続処理"]
```

リーダープロセス（バックエンドプロセス）がワーカープロセス（子プロセス）を生成し、並列処理を実現します。その後、リーダープロセスが処理結果をひとまとめにして後続処理へ連携します。

#### パラレルクエリの動作条件

パラレルクエリは実行計画でクエリ内の特定箇所を並列処理にすることで高速化が見込まれる場合に動作します。
ワーカープロセスの生成数は、次の３つのパラメータに基づき決定されます。

- `max_worker_processes`：バックグラウンドプロセスの最大値
- `max_parallel_workers_per_gather`：１つのクエリで実行できるワーカープロセスの最大値
- `max_parallel_workers`：クラスタ全体で同時に実行できるワーカープロセスの最大値。

パラレルかの対象となるのは主に以下のようなクエリです。

- シーケンススキャン
- ビットマップヒープスキャン
- インデックススキャン
- ネステッドループ結合
- ハッシュ結合
- マージ結合

クエリ自体は全体が並列で動くわけではありません。実行計画の一部のみが対象となり、並列処理後の結果は「集約」や「アペンド」という処理をもって１つにして後続処理に渡されます。

仕様により、一時テーブルや共通テーブル式（CTE）、外部テーブル、相関サブクエリなどを使用している場合はパラレルクエリの対象外となります。

#### パラレルクエリの実行計画

`pgbench_accounts` テーブルを使って試すので、`pgbench` コマンドを使用して初期化します。
本来はクライアント側で実行するコマンドですが、ubuntu のクライアントモジュールに含まれていないためサーバー側で実行します。（`-h`を省略しています）

```bash
pgbench -U postgres -i -s 10 postgres
```
<!-- spell-checker: words pgbench -->

直列処理時の実行計画：

```sql
SET jit = off;
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE ON) SELECT MAX(bid) FROM pgbench_accounts;
```

```console
                                                             QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=28894.00..28894.01 rows=1 width=4) (actual time=91.733..91.733 rows=1.00 loops=1)
   Buffers: shared hit=2878 read=13516
   ->  Seq Scan on pgbench_accounts  (cost=0.00..26394.00 rows=1000000 width=4) (actual time=0.145..46.073 rows=1000000.00 loops=1)
         Buffers: shared hit=2878 read=13516
 Planning Time: 0.077 ms
 Execution Time: 91.751 ms
(6 rows)
```

パラレルクエリ処理時の実行計画：

```sql
SET jit = off;
SET max_parallel_workers_per_gather = 4;
EXPLAIN (ANALYZE ON) SELECT MAX(bid) FROM pgbench_accounts;
```

```console
                                                                      QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=21426.58..21426.59 rows=1 width=4) (actual time=61.785..63.722 rows=1.00 loops=1)
   Buffers: shared hit=3348 read=13046
   ->  Gather  (cost=21426.26..21426.57 rows=3 width=4) (actual time=61.680..63.715 rows=4.00 loops=1)
         Workers Planned: 3
         Workers Launched: 3
         Buffers: shared hit=3348 read=13046
         ->  Partial Aggregate  (cost=20426.26..20426.27 rows=1 width=4) (actual time=53.906..53.906 rows=1.00 loops=4)
               Buffers: shared hit=3348 read=13046
               ->  Parallel Seq Scan on pgbench_accounts  (cost=0.00..19619.81 rows=322581 width=4) (actual time=0.287..26.431 rows=250000.00 loops=4)
                     Buffers: shared hit=3348 read=13046
 Planning Time: 0.380 ms
 Execution Time: 63.787 ms
(12 rows)
```

- Gather 以下が並列処理部分です。
- Workers Launched は、実際に起動されたワーカーの数を示します。
- １プロセスあたり250,000行を処理しています。

パラレルクエリの実行計画で登場するノードは以下の通りです。

| ノード | 実行計画上の表記 | 説明 |
|--------|------------------|------|
| パラレルシーケンシャルスキャン | Parallel Seq Scan | テーブルの処理するブロック範囲を設定し、各プロセスでそれぞれ逐次処理する。 |
| パラレルビットマップヒープスキャン | Parallel Bitmap Heap Scan | リーダープロセスで処理対象のインデックスをスキャンし、アクセスするブロックを示すビットマップテーブルを作成する。各プロセスが作成したビットマップを参照してテーブルを処理する。|
| パラレルインデックススキャン | Parallel Index Scan | インデックスの処理するブロック範囲を設定し、各プロセスでそれぞれ逐次処理する。インデックスのみで処理が完結する場合は、Parallel Index Only Scan となる。 |
| ネステッドループ結合 | Nested Loop | 外側のテーブルをループで読み出し、内側のテーブルもループで該当行を探索する結合。内側のテーブルにインデックスがあると高速化される。|
| マージ結合 | Merge Join | それぞれのテーブルをソートした後に結合キーを探索する結合。各プロセスで同一処理のソートを行うため、計算効率的に非効率な結合となる。|
| ハッシュ結合 | Hash Join | 一方のテーブルに対するハッシュテーブルを作成し、もう一方のテーブルをスキャンしながらハッシュテーブルと照合して結合する。各プロセス共通のハッシュテーブルを作成するが、っハッシュテーブルが大きい場合、メモリ不足時に一時ファイルを使用するため遅くなる可能性がある。ハッシュテーブル作成も並列化すると Parallel Hash Join となる。|
| 集約 | Aggregate | 各プロセスで処理された最終結果をまとめる処理。この処理結果がリーダープロセスへ転送される。|
| 転送 | Gather | 各プロセスで処理した結果をリーダープロセスに転送する。ソート済みデータセットを転送する場合は Gather Merge となる。 |
| 集約確定 | Finalize Aggregate | Gatherで転送された処理結果を再集約して結果を確定させる。GroupAggregate や HashAggregate などのノードが使用される。 |
| パラレルアペンド | Parallel Append | UNION やパーティションテーブルを並列処理する場合に使用される。各プロセスは別々のテーブルを並列で処理し、処理結果をまとめる。 |

### JIT（実行時）コンパイル

#### JIT とは

JIT（Just-In-Time）コンパイルとは、プログラムの実行時にコードを機械語に変換して実行する方式です。PostgreSQL は LLVM と呼ばれるコンパイラ基盤を用いて、クエリの一部分を直接 CPU で動作する形へ変換（コンパイル）します。

```mermaid
graph TD
    SQL(["SELECT * FROM table WHERE col = 1"])
    SQL --"①実行計画を作成"--> A["Parser\nRewriter\nPlanner"]
    A --> B(["評価式\nWHERE col = 1"])
    A --> C(["実行計画"])

    B --> D["LLVM コンパイラ"]
    D --"②ネイティブマシンコード生成"--> E(["ネイティブマシンコード"])

    C --"③実行計画読み込み"--> F["Executor"]
    E --"④ネイティブマシンコード読み込み"--> F

    T@{ shape: win-pane, label: "テーブル"} --"⑤処理実行"--> F

    F --"⑥関数呼び出し"--> E
    E --"⑦命令実行"--> G["CPU"]
    G --"⑧処理結果返却"--> F
    F --"⑨実行結果返却"--> H(["実行結果"])
```

クエリの実行は各行の式をリアルタイム（インタープリタ方式）で評価します。
JIT が有効な場合は Optimizer が実行計画を最適化する際、推定コストが閾値を超える場合に JIT コンパイルを検討します。
JIT を使用することになると該当式をネイティブマシンコードにコンパイルし、直接CPUで実行します。

> [!NOTE]
> LLVM では、IR生成姫にて中間言語で記述したバイトコードを生成後、最適化とコンパイルを実行してネイティブマシンコードを生成します。

#### JIT の動作条件

前述の通り、JIT は Planner で JIT を使用し、高速化が見込まれた場合に動作します。
JITの使用可否は、`jit` パラメータで制御されます。デフォルトでは有効になっており、必要に応じて無効化することも可能です。
JITが動作する場合、クエリの実行とは別にコンパイルを実行する時間が別に追加されることを留意する必要があります。
そのため、コストの判定として次の３つのパラメータを設定します。

- `jit_above_cost`：JIT コンパイルを検討するためのコスト閾値。
- `jit_inline_above_cost`：インライン化を検討するためのコスト閾値。
- `jit_optimize_above_cost`：最適化を検討するためのコスト閾値。

#### JIT の実行計画

JIT が有効な場合、実行計画には次のように JIT の情報が表示されます。

JIT 処理時の実行計画：

```sql
SET jit = on;
SET jit_above_cost = 0;
SET jit_inline_above_cost = 0;
SET jit_optimize_above_cost = 0;
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE ON) SELECT MAX(bid) FROM pgbench_accounts;
```

```console
                                                             QUERY PLAN
------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=28894.00..28894.01 rows=1 width=4) (actual time=143.448..143.452 rows=1.00 loops=1)
   Buffers: shared hit=4288 read=12106
   ->  Seq Scan on pgbench_accounts  (cost=0.00..26394.00 rows=1000000 width=4) (actual time=0.566..49.663 rows=1000000.00 loops=1)
         Buffers: shared hit=4288 read=12106
 Planning Time: 0.404 ms
 JIT:
   Functions: 3
   Options: Inlining true, Optimization true, Expressions true, Deforming true
   Timing: Generation 1.612 ms (Deform 0.273 ms), Inlining 16.290 ms, Optimization 17.050 ms, Emission 18.783 ms, Total 53.735 ms
 Execution Time: 145.230 ms
(10 rows)
```

`Function` 行は、JIT コンパイラによって処理された関数の数です。

`Options` 行は、実行された JIT 処理を Bool 型で表示します。
各項目の説明は次の表を参照してください。

| 項目 | 説明 |
|------|------|
|Inlining|インライン化|
|Optimization|最適化|
|Expressions|式の評価|
|Deforming|タプルの変形|

`Timing` 行は、JIT 処理にかかった時間の詳細を示します。
各項目の説明は次の表を参照してください。

| 項目 | 説明 |
|------|------|
| Generation | JIT コード生成にかかった時間 |
| Inlining | インライン化にかかった時間 |
| Optimization | 最適化にかかった時間 |
| Emission | ネイティブコードの生成にかかった時間 |
| Total | JIT 処理全体にかかった時間 |

#### パラレルクエリと JIT の使いわけ

パラレルクエリは処理を行うプロセスを増やして高速化を行、JIT はクエリ自体を最適化して高速化するというように、それぞれ異なる高速化技術となります。
パラレルクエリと JIT は共存でき複合処理も可能です。

複合処理時の実行計画：

```sql
SET jit = on;
SET jit_above_cost = 0;
SET jit_inline_above_cost = 0;
SET jit_optimize_above_cost = 0;
SET max_parallel_workers_per_gather = 4;
EXPLAIN (ANALYZE ON) SELECT MAX(bid) FROM pgbench_accounts;
```

```console
                                                                      QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=21426.58..21426.59 rows=1 width=4) (actual time=117.485..124.082 rows=1.00 loops=1)
   Buffers: shared hit=4758 read=11636
   ->  Gather  (cost=21426.26..21426.57 rows=3 width=4) (actual time=117.319..124.069 rows=4.00 loops=1)
         Workers Planned: 3
         Workers Launched: 3
         Buffers: shared hit=4758 read=11636
         ->  Partial Aggregate  (cost=20426.26..20426.27 rows=1 width=4) (actual time=91.225..91.226 rows=1.00 loops=4)
               Buffers: shared hit=4758 read=11636
               ->  Parallel Seq Scan on pgbench_accounts  (cost=0.00..19619.81 rows=322581 width=4) (actual time=0.188..18.619 rows=250000.00 loops=4)
                     Buffers: shared hit=4758 read=11636
 Planning Time: 0.442 ms
 JIT:
   Functions: 14
   Options: Inlining true, Optimization true, Expressions true, Deforming true
   Timing: Generation 1.392 ms (Deform 0.291 ms), Inlining 144.258 ms, Optimization 32.362 ms, Emission 51.399 ms, Total 229.412 ms
 Execution Time: 125.009 ms
(16 rows)
```

パラレルクエリと JIT のメリット／デメリットを次に示します。

| 技術 | メリット | デメリット |
|------|----------|------------|
| パラレルクエリ | 大規模テーブルアクセスなどを並列処理にて高速化できる。 | プロセス生成、並列結果の連携によるオーバーヘッドが発生する場合がある |
| JIT | 式の評価などをCPUで動作させることで高速化できる。 | JIT コンパイルによるオーバーヘッドあり。|

### パラレル VACUUM

VACUUM はテーブルをスキャンして、この dead tuple を再利用可能な状態に戻し、ディスク容量の圧迫やパフォーマンス低下を防ぐ役割を担います。

パラレル VACUUM は、テーブルに設定された複数のインデックスに対して、並列処理を実行します。
通常レコードは並列処理されないことに留意してください。

## Chapter 6: The world of PostgreSQL compatible cloud databases

> PostgreSQL 互換のクラウドデータベースの世界

### なぜ今「PostgreSQL 互換」なのか

現在、クラウド上ではデーターベースを構築する際、PostgreSQL はデファクトスタンダードと言える地位を確立しています。
その人気の理由は、強力なSQL準拠性、豊富な拡張機能（Extensions）、そしてライセンスの自由度にあります。

### 「PostgreSQL 互換」の２つの正体

「PostgreSQL 互換」とは、PostgreSQL のSQL構文や拡張機能をサポートしつつ、クラウド環境に最適化されたデータベースサービスを指します。
大きく分けて、以下の２つのタイプがあります。

1. マネージド／コミュニティ版（従来型）
2. クラウドネイティブ版（ストレージ／コンピュート分離型）

#### マネージド／コミュニティ版（従来型）

コミュニティが配布している PostgreSQL のバイナリをベースに、クラウドベンダーが運用管理用の上位機能（自動バックアップ、パッチ適用、監視など）を追加したものです。

次のようなサービスが該当します。

- Amazon RDS for PostgreSQL
- Google Cloud SQL for PostgreSQL
- Azure Database for PostgreSQL

```mermaid
---
config:
  themeCSS: |
    .architecture-groups rect {
      stroke: #00a4a6 !important;
      stroke-dasharray: 4 4 !important;
    }
---
architecture-beta
    group managed(cloud)["マネージド／コミュニティ版（従来型）"]

    service server(server)["コンピュート （CPU／メモリ）"] in managed
    service standby(server)["スタンバイ （待機系）"] in managed
    service db(database)["ローカルストレージ （SSD／HDD）"] in managed
    
    server:R -["データレプリケーション"]-> L:standby
    server:B -- T:db
```

#### クラウドネイティブ版（ストレージ／コンピュート分離型）

PostgreSQL の「インターフェース（SQLレイヤー）」は維持しつつ、背後の「ストレージレイヤー」をクラウド専用の分散ストレージに書き換えたものです。

次のようなサービスが該当します。

- Amazon Aurora PostgreSQL
- Google AlloyDB
- CockroachDB

```mermaid
---
config:
  themeCSS: |
    .architecture-groups rect {
      stroke: #00a4a6 !important;
      stroke-dasharray: 4 4 !important;
    }
---
architecture-beta
    group native(cloud)["クラウドネイティブ版"]

    group nodes(server)["コンピュートノード（ステートレス）"] in native
      service primary(server)["プライマリ （読み書き）"] in nodes
      service replica1(server)["リード レプリカ"] in nodes
      service replica2(server)["リード レプリカ"] in nodes

    service db(database)["分散共有ストレージ （ログベース）"] in native

    primary:B -- T:db
    replica1:B -- T:db
    replica2:B -- T:db
    align row primary replica1 replica2
```

### コミュニティ版との決定的な違い

クラウドサービスを利用することで得られる主なメリットは次の３点です。

- 高可用性（HA）の実現方法：マルチAZ（可用性ゾーン）を有効にしただけで、物理的に離れたデータセンター間での自動フェールオーバーが可能
- パフォーマンスの最適化：クラウドネイティブ版では、PostgreSQLの標準的なログ書き込み動作（WAL）をクラウドストレージに最適化している。
- 管理の抽象化：マイナーバージョンの自動アップグレード、インスタンスサイズの柔軟な変更（垂直スケーリング）が可能

デメリットとしては次の点が挙げられます。

- スーパーユーザー権限の制限：クラウドネイティブ版では、スーパーユーザー権限が制限されている場合が多く、細かいチューニングや拡張機能の利用に制約がある

### Google AlloyDB の特徴

AlloyDB は、2022年に Google Cloud のサービスとして提供されました。

高速化を支える３つの特徴を持っています。

- コンピュートとストレージの分離：ストレージとして使用するのがネットワークの先の高速分散ストレージのため、全体のI/O性能を向上させる
- 多層キャッシュ機構：大容量データへのアクセスを高速化するため、２段構えのキャッシュ構造を搭載している
- カラムナ（カラム型）エンジンによる HTAP（Hybrid Transactional/Analytical Processing） の実現：行形式（OLTP）と列形式（OLAP）の処理を単一データベース内で両立する。

<!-- spell-checker: words HTAP -->

### CockroachDB の特徴

一風変わっているのが、CockroachDB です。AlloyDB のようにバニラ版PostgreSQL をベースにしているわけではなく、独自の分散KVS（Key-Value Store）データベースエンジンに対して、PostgreSQLの通信プロトコルのみ対応させて互換性を担保しています。

CockroachDB には次のような特徴があります。

- Google の内部システムである Spanner の設計思想をベースに、PostgreSQL 互換のインタフェースを備えて開発された分散SQLデータベースです
- すべてのノードが対等な権限をもつ「シェアードナッシング」アーキテクチャを採用しており、特定のマスターノードが無いので単一障害点（SPOF）が排除されている
- データは「Range」と呼ばれる約512MB単位で分割され、各レンジは複数のノードに複製される
- データの読み書きには「Raft コンセンサス」と呼ばれる分散合意アルゴリズムを採用しており、ノード間でのデータの一貫性を保証している

<!-- spell-checker: words SPOF -->

各ノードが複数のレンジを保持し、レンジごとに独立してリーダーを選出・合意形成を行うしくみを「マルチレンジ Raft」と呼びます。

## Chapter 7 New features and improvements in PostgreSQL 18

> PostgreSQL 18 の新機能、改善点

### パフォーマンスとスケーラビリティ

- 非同期I/O：複数プロセスでI/Oリクエストを同時に処理する専用の仕組みが導入され、I/O待ち時間を削減できるようになりました。
- GINインデックスの並列ビルド：並列処理でインデックスを構築できるようになり、ビルド時間を短縮できるようになりました。

### スキーマ設計と制約の強化

#### 仮想生成列

生成列（Generated Columns）は、他の列の値に基づいて生成する特別な列です。
PostgreSQL 18 では、指定がないかぎり仮想生成列（Virtual Generated Columns）がデフォルトになりました。

- 格納生成列：挿入または更新時に計算され、ストレージに保存される
- 仮想生成列：参照時に計算され、ストレージを消費しない

```sql
CREATE TABLE test_generated (
  num INTEGER,
  odd boolean GENERATED ALWAYS AS (MOD(num, 2)::boolean)
);
```

```console
postgres=# \d+ test_generated
                                                            Table "public.test_generated"
 Column |  Type   | Collation | Nullable |                  Default                   | Storage | Compression | Stats target | Description 
--------+---------+-----------+----------+--------------------------------------------+---------+-------------+--------------+-------------
 num    | integer |           |          |                                            | plain   |             |              | 
 odd    | boolean |           |          | generated always as (mod(num, 2)::boolean) | plain   |             |              | 
Access method: heap

postgres=# INSERT INTO test_generated (num) VALUES (1), (2), (3);
INSERT 0 3

postgres=# select * from test_generated;
 num | odd 
-----+-----
   1 | t
   2 | f
   3 | t
(3 rows)
```

#### 制約の強化

- 範囲型（range型）や多重範囲型（multirange型）の列に対して、重なりを持たないという条件を、主キー制約やユニーク制約に `WITHOUT OVERLAPS` を指定すること-で実現できるようになりました。
- 範囲に合致するか判定する条件を外部キーに PERIOD 句にて指定できるようになりました。
- チェック制約と外部キー制約で ENFORCED/NOT ENFORCED を指定できるようになりました。指定した制約が有効かどうかを明示的に制御できます。

<!-- spell-checker: words multirange -->

```sql
-- btree_gist 拡張を有効化する
CREATE EXTENSION IF NOT EXISTS btree_gist;

-- 範囲型の重なりを持たない制約を作成する
CREATE TABLE test_range (
  id INTEGER,
  period int4range,
  PRIMARY KEY (id, period WITHOUT OVERLAPS)
);

CREATE TABLE test_range2 (
  id INTEGER,
  tid INTEGER,
  period int4range,
  FOREIGN KEY (tid, PERIOD period) REFERENCES test_range (id, PERIOD period)
);
```

```console
postgres=# \d+ test_range
                                         Table "public.test_range"
 Column |   Type    | Collation | Nullable | Default | Storage  | Compression | Stats target | Description 
--------+-----------+-----------+----------+---------+----------+-------------+--------------+-------------
 id     | integer   |           | not null |         | plain    |             |              | 
 period | int4range |           | not null |         | extended |             |              | 
Indexes:
    "test_range_pkey" PRIMARY KEY (id, period WITHOUT OVERLAPS)
Referenced by:
    TABLE "test_transaction" CONSTRAINT "test_transaction_tid_period_fkey" FOREIGN KEY (tid, PERIOD period) REFERENCES test_range(id, PERIOD period)
Not-null constraints:
    "test_range_id_not_null" NOT NULL "id"
    "test_range_period_not_null" NOT NULL "period"
Access method: heap

postgres=# \d+ test_range2
                                        Table "public.test_range2"
 Column |   Type    | Collation | Nullable | Default | Storage  | Compression | Stats target | Description 
--------+-----------+-----------+----------+---------+----------+-------------+--------------+-------------
 id     | integer   |           |          |         | plain    |             |              | 
 tid    | integer   |           |          |         | plain    |             |              | 
 period | int4range |           |          |         | extended |             |              | 
Foreign-key constraints:
    "test_range2_tid_period_fkey" FOREIGN KEY (tid, PERIOD period) REFERENCES test_range(id, PERIOD period)
Access method: heap

-- マスターデータ投入、(id=1: 0〜10, id=2: 10〜20)
postgres=# INSERT INTO test_range VALUES (1, '[0, 10)'),(2, '[10,20)');
INSERT 0 2

-- 範囲に含まれるデータ
postgres=# INSERT INTO test_range2 VALUES (10, 1, '[1,2)');
INSERT 0 1

-- 範囲に含まれないデータ
postgres=# INSERT INTO test_range2 VALUES (10, 2, '[,9)');
ERROR:  insert or update on table "test_range2" violates foreign key constraint "test_range2_tid_period_fkey"
DETAIL:  Key (tid, period)=(2, (,9)) is not present in table "test_range".

-- すでに投入されているデータの範囲と重複するデータ
postgres=# INSERT INTO test_range VALUES (1, '[0, 2)');
ERROR:  conflicting key value violates exclusion constraint "test_range_pkey"
DETAIL:  Key (id, period)=(1, [0,2)) conflicts with existing key (id, period)=(1, [0,10)).

-- すでに投入されているデータの範囲と重複しないデータ
postgres=# INSERT INTO test_range VALUES (1, '[100, 110)');
INSERT 0 1
```

<!-- spell-checker: words fkey -->

#### UUID v7 のサポート

時系列順にソート可能な UUID v7（先頭 48 ビットがタイムスタンプ、後半 74 ビットがランダム値）がサポートされました

```console
postgres=# SELECT uuidv7(); SELECT pg_sleep(10); SELECT uuidv7();
                uuidv7                
--------------------------------------
 01a2a24d-4755-74de-a4e4-885e2fa8ed03
(1 row)

 pg_sleep 
----------
 
(1 row)

                uuidv7                
--------------------------------------
 01a2a24d-6e76-79e8-98bd-58448af2d631
(1 row)
```

<!-- spell-checker: words uuidv7 -->

### 関数と照合順序の改善

#### 数額関数追加・集約関数の改善

次の数学関連の関数が追加されました。

- 巡回冗長検査の CRC32(`crc32()`)、CRC32C(`crc32c()`)
- 統計などで利用されるガンマ関数(`gamma()`)、対数ガンマ関数(`lgamma()`)

<!-- spell-checker: words lgamma -->

ほかにも、集約関数の `min()` 関数と `max()`関数は配列型や複合型をサポートするようになりました。

```console
postgres=# SELECT crc32('test'), crc32c('test');
   crc32    |   crc32c   
------------+------------
 3632233996 | 2258662080
(1 row)

postgres=# SELECT min(i), max(i) FROM (SELECT array[1, 100, 2] AS i UNION SELECT array[11, 3] AS i) b; 
    min    |  max   
-----------+--------
 {1,100,2} | {11,3}
(1 row)
```

#### 正規表現関数の改善

正規表現関数で名前付き引数を利用可能になりました。

```console
postgres=# SELECT regexp_replace(string=>'A PostgreSQL function', pattern=>'a|e|i|o|u', replacement=>'X', start=>2, "N"=>3, flags=>'i');
    regexp_replace     
-----------------------
 A PostgreSQL fXnction
(1 row)
```
<!-- spell-checker: words Xnction -->

#### PG_UNICODE_FAST 照合順序の追加

完全な Unicode サポートを提供する `PG_UNICODE_FAST` 照合順序が追加されました。文字セットが UTF-8 の場合に利用可能で、文字列の比較やソートが高速化されます。

```sql
-- 大文字小文字を区別しない照合順序を作成する
CREATE COLLATION test_collation (
  PROVIDER = icu, 
  DETERMINISTIC = false, 
  LOCALE = 'und-u-ks-level1'
);

CREATE TABLE test (
  id INTEGER PRIMARY KEY,
  data TEXT COLLATE test_collation
);

INSERT INTO test (id, data) VALUES (1, 'Hello World');
```

```console
postgres=# SELECT * from test WHERE data = 'hello world';
 id |    data     
----+-------------
  1 | Hello World
(1 row)
```

### セキュリティと運用管理

- MD5認証方式の非推奨化：セキュリティ上の理由から、MD5認証方式は非推奨となり、今後廃止される予定です。
- COPY文の改善：CSVファイルの終端マーカー `\.` を扱わなくなりました。また、`COPY FROM` 文にエラー発生数の最大値を設定できる `REJECT_LIMIT` オプションが追加され、
  `ON_ERROR` オプションが `ignore` の場合のみ動作します。
- pg_upgrade の改善：メジャーバージョンアップ時に統計情報を移行することが可能となりました。並列実行と`--swap`オプションが追加され、アップグレードの効率が向上しました。
