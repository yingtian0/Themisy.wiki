## 1. Themisyは何をするソフトウェアか

Themisyは、人・CI・AIエージェントからのサービス変更要求に対して、**計画、認可、承認、実行、検証、停止、監査を共通の手順で管理するソフトウェア**です。プロジェクトでは「Agent Operations Control Layer」と呼んでいます。

たとえば「payment-apiを新しいバージョンへ更新したい」という要求に対して、次のことを判断・管理します。

1. 先に更新すべきサービスはあるか。
2. 要求した人やエージェントに、この環境を変更する権限があるか。
3. 人の承認が必要か。承認は現在の計画に対して有効か。
4. 許可された操作だけを、顧客環境内で実行できるか。
5. 更新後の状態を確認し、失敗時にロールバックや後続処理の停止ができるか。
6. 誰が何を根拠に実行したかを後から追跡できるか。

特に重視しているのは、**エージェントに本番の認証情報や自由な実行権限を渡さず、許可された変更だけを実行する境界**です。既存のCI/CDやTemporalと組み合わせる設計で、AIを使わなくてもREST APIやCLIから利用できます。

## 2. 現在どこまで進んでいるか

**主要な構成要素と実行経路を備えたプロトタイプです。本番運用の完成段階には達していません。** 設計書だけの状態ではなく、GoによるAPI、永続化、Temporal Workflow、独立Runner、外部サービス用Adapter、テストが存在します。一方で、部品の実装と実際の起動経路への接続には差があります。

以下の「実装あり」は、このコードで処理とテストを確認できるという意味です。実環境での運用認定を意味しません。

| 領域 | 現在の到達点 | 残っている範囲・制約 |
|---|---|---|
| サービス定義・計画 | Contract/Profile読込、依存関係検証、循環検出、順序決定、Planのハッシュ化を実装 | 定義された戦略や能力すべてに実行処理があるわけではない |
| ポリシー・承認 | OPA、許可・拒否・承認要求、役割、職務分離、期限、計画への承認のひも付けを実装 | CI状態や依存先の健全性などにデモ入力が残る |
| 永続実行 | PostgreSQL、Temporal、監査・Outbox、停止・再開・キャンセル・復旧処理を実装 | 実設備での耐障害検証は別途必要 |
| 実行許可の発行 | 署名付きAction Grant、期限・対象・計画の固定、配信記録を実装 | KMS鍵のローテーション・失効など運用全体は未完 |
| Runner通信 | 外向きポーリング、ACK、結果送信、mTLS認証の選択肢、heartbeat、容量・freeze/drain制御を実装 | 静的bearer認証も残る。証明書運用を含む本番受入は未確認 |
| Runner実行境界 | 署名、委任、対象、ローカルポリシー、Journal、認証情報取得、型付き実行を実装 | ID・承認・コンテキストの独立した信頼源への接続には制約が残る |
| ECS | 許可リスト、STS、deploy/rollback、読み取りによる照合を実装 | タスク実体・イメージ・稼働数・ヘルスを含むデプロイ成功の検証は不足 |
| GitHub Actions | 固定Workflowの実行・ロールバック・実行ID追跡・応答不明時の照合を実装 | 任意のWorkflowを実行する仕組みではない |
| Datadog | 固定クエリーの証拠取得・4値判定・ハッシュ検証を実装 | 標準起動のWorkflow検証器はモックのまま |
| Result/Evidenceの信頼 | 結果形式、証拠の整合性検査を実装 | Resultの署名フィールドはあるが、標準経路の署名・検証接続は未完 |
| 操作画面・入口 | REST、CLI、10個のMCPツール、簡易ステータス・承認UIを実装 | UI/MCPなどの標準入口には信頼済みヘッダーを前提とする開発用認証が残る |
| 同時実行・負荷制御 | 波分割、階層別の上限、背圧、サーキットブレーカーを実装 | Scheduler状態はプロセス内。複数Worker間の共有制御・再起動後保持はこの版では未完成 |

### この文書の対象範囲について

`docs/handoff/`には、別の作業cloneで進めた2026年10月のPR・検証・マージ記録があります。このフォルダーのHEADには、それらの実装がすべて反映されているわけではありません。

そのため、本書は**現在開いているコードの説明**として作成しています。GitHubの最新mainの到達点、Issueの現在状態、別cloneの検証結果を、このコードの実装済み機能としては扱っていません。既存READMEや引き継ぎ記録と食い違う場合は、以下の参照先コードと対象HEADを確認してください。

## 3. 全体構成

```text
人・CI・AIエージェント
        │
        ├── REST API / CLI / MCP
        └── ステータス・承認UI
                    │
             Application層
          計画・承認・実行要求・照会
                    │
        ┌───────────┴───────────┐
        │                       │
 PostgreSQL                 Temporal + Worker
 計画・実行状態             長時間の実行手順
 承認・監査・Outbox          承認待ち・停止・復旧
        │                       │
        └────── 署名付きAction Grant
                           │
              Runnerが外向きに取得・応答
                           │
                顧客環境のRunner
         最終認可 → Journal予約 → 認証情報取得
                           │
                  型付きAdapter
              ┌────────────┴───────────┐
            AWS ECS              GitHub Actions

 別の検証部品: Datadog → Evidenceの検査・4値判定
              ※標準Workflowへの接続は未完
```

### Control Plane

変更要求を受け付け、計画、ポリシー判断、承認、実行状態、監査記録を管理します。`cmd/themisy`が起動時に部品を組み合わせます。`control`、`worker`、`all`のモードがあり、APIとWorkerを別プロセスで動かせます。

### TemporalとPostgreSQL

Temporalは「承認待ちを含めて、実行手順をどこまで進めたか」を管理します。外部アクセスやDB更新はActivityに分離されています。PostgreSQLは、API/UIから参照する実行状態、計画、承認、監査、配信記録などを保持します。

状態・監査・送信予定イベントを同一トランザクションで保存するOutbox方式により、「DBには保存したがWorkflowへの開始通知が送れなかった」という状態からの復旧経路を設けています。

### Customer Environment Runner

顧客の環境内で動く独立プロセスです。Control Planeから顧客環境へ接続するのではなく、RunnerからGrantを取りに行きます。RunnerはGrantを再検証し、ローカルの許可リストやポリシーに従って実行します。

AWSの短期認証情報などはRunner側で取得します。利用者がAPIにARN、IAM Role、任意のコマンドを渡して直接実行先を選ぶ構造にはしていません。

## 4. 主なデータと処理の流れ

| 用語 | 意味 |
|---|---|
| Service Contract | サービスの所有者、環境、依存関係、利用可能な操作、検証・復旧方針を記した定義 |
| Release Profile | 必要な操作能力、デプロイ方式、検証・ロールバック方針をまとめた定義 |
| Release Intent | 「どの環境のどのサービスを何に変更したいか」という要求 |
| Plan | Contract/Profileと要求から作る、順序・前提・期限を持つ実行計画 |
| Release Run / Step | 実行全体と、サービスごとの処理状態 |
| Approval | 特定の計画に対する、役割・期限などを伴う承認 |
| Action Grant | 特定の対象・操作だけを許可する、短命な署名付き実行許可 |
| Runner Journal | 実行許可を受け付けた事実と実行結果を記録し、重複実行を抑止する台帳 |
| Evidence | 検証の根拠となる観測データと判定 |

典型的な実行は次のように進みます。

1. ContractとProfileを読み込み、未知の依存先や不足する能力を検出する。
2. Release Intentから依存順序を持つPlanを生成し、関連定義をハッシュで固定する。
3. Runを永続化し、Temporal Workflowを開始する。
4. Stepごとにポリシーを評価し、必要なら承認を待つ。
5. 容量や停止条件を確認し、認可済みの状態からAction Grantを発行する。
6. RunnerがGrantを取得し、署名・対象・ID・委任・ポリシーを確認する。
7. Journalにnonceと冪等性キーを予約し、短期認証情報を取得してAdapterを呼ぶ。
8. Runnerが結果を保存・送信し、Workflowが検証、必要なロールバック、後続停止へ進む。

手順8の検証は、標準起動ではモックです。この流れを通ることと、実際のECS稼働確認まで完了することは区別する必要があります。

## 5. 特徴的な実装

### 5.1 依存関係を種類ごとに扱う決定的な計画

依存関係には、更新順序、スキーマ互換性、実行時依存、共有障害領域、データ移行、トラフィックの6種類があります。このうち更新順序・データ移行・トラフィックは、順序制約として扱います。単なるサービス名の一覧より、変更時の意図を表現できるモデルです。

Plan生成では入力順の違いで結果が変わらないよう正規化し、Contract/Profile/Policy/Evidenceのハッシュや有効期限を計画に含めます。承認後に前提が変わった計画を、そのまま実行することを防ぐための仕組みです。

ただし、定義に`ecs-canary`や`shift_traffic`が登場しても、その名前だけで実際のカナリア配信やトラフィック操作が完成していることにはなりません。

参照: [Planner](../../internal/planner/planner.go)、[依存関係モデル](../../internal/domain/dependency.go)、[Contract例](../../examples/contracts/)、[Profile例](../../examples/profiles/)

### 5.2 Control PlaneとRunnerの二段階認可

Control Planeは、実行中のRun、Stepの状態、ポリシー判定、承認、有効期限からGrantを発行します。Runner側でも検査を行い、検証に必要な部品や情報がなければ拒否します。この「確認できなければ許可しない」方針をfail-closedと呼びます。

Grantには対象サービス・環境・操作、要求者とエージェント、各種ハッシュ、承認参照、nonce、期限などが含まれます。RunnerはローカルOPAで再評価した結果のハッシュも照合します。

現行の起動構成では、Runnerのコンテキストと承認参照は、検証済みGrantから取り込む`ReceivedContexts`に保持します。独立した承認台帳や信頼済みメタデータをRunnerが再取得して検証するところまで完成した構成ではありません。

参照: [Grant発行](../../internal/application/grants.go)、[Runnerの検査順序](../../internal/runner/runner.go)、[コンテキストの保持](../../internal/runner/context.go)、[OPA](../../internal/policy/opa.go)

### 5.3 応答が不明なときに、安易に書き込み直さない

Runnerは外部操作の前にJournalへ記録を予約します。同じnonce・同じ要求の再配送では既存結果を返し、未確定の実行は照合対象にします。要求の内容が変わった再利用は拒否します。

ECS Adapterでは、`UpdateService`送信後のエラーを「書き込みが行われていない」と断定しません。AWS側で受理された後に応答だけ失われる可能性があるためです。SDKの自動再試行を抑え、状態不明として読み取りによる照合へ回します。

これは重複書き込みを抑えるための設計です。ただし、この版でControl Plane・Runner Journal・外部状態の三者が障害後に必ず収束することまで実証済みとはいえません。

参照: [Runner Journalの予約](../../internal/runner/runner.go)、[照合](../../internal/runner/reconcile.go)、[ECS Adapter](../../adapters/ecs/adapter.go)、[ECS照合](../../adapters/ecs/reconcile.go)

### 5.4 論理的な操作を、固定された外部操作へ変換する

公開SDKはdeploy、rollback、reconcile、verificationを型として定義しています。ECSでは「サービス・環境・artifact digest」をRunner内の許可リストから実際のリソースへ変換します。GitHub Actionsも許可されたリポジトリと固定Workflowに限定します。

GitHubのdispatchがタイムアウトした場合は、冪等性キーを含む相関名から既存の実行を探します。利用側Workflowにも固定入力と対応するrun nameの設定が必要です。

参照: [Adapter SDK](../../pkg/adapter/)、[ECS設定](../../adapters/ecs/config.go)、[GitHub Actions Adapter](../../adapters/githubactions/)、[認証情報Broker](../../pkg/credentials/)

### 5.5 検証は成功・失敗だけで扱わない

検証結果は`PASS`、`FAIL`、`INCONCLUSIVE`、`MISSING`の4値です。「観測できない」「データが不足する」を成功扱いしないためです。Datadog Adapterには、固定クエリー、閾値、最低データ点数、鮮度に基づく判定があります。

Workflowはデプロイの検証とロールバック後の検証を分け、失敗時には後続停止やエスカレーションを記録します。ただし、標準起動は`executor.NewMock(nil)`を検証器として組み込んでいます。また、Result形式の署名フィールドに対応する署名検証は、現行の結果受信処理には接続されていません。

参照: [Datadog](../../adapters/datadog/)、[Evidence検査](../../internal/verification/)、[Workflow](../../internal/workflow/release.go)、[起動構成](../../cmd/themisy/main.go)、[結果受信](../../internal/transport/runner.go)

### 5.6 操作入口を共有しつつ、実行能力を限定する

REST、CLI、MCP、UIはApplication層のユースケースを利用します。MCPはサービス照会、計画作成、実行開始、状態確認、停止、承認一覧など10個の構造化ツールを公開し、任意コマンドを受け付けるツールはありません。

UIはサーバー側でHTMLを生成する簡易画面です。現在は信頼済みプロキシが付与するヘッダーなどを認証境界としており、インターネットへそのまま公開する完成形ではありません。RunnerのOIDC検証部品も静的鍵・委任ファイルを使う構成で、組織のID基盤との接続を別途完成させる必要があります。

参照: [Application](../../internal/application/)、[OpenAPI](../../api/openapi/v1alpha1.yaml)、[MCPツール](../../internal/mcp/tools.go)、[UI](../../internal/ui/)、[Runner起動](../../cmd/runner/main.go)

## 6. ソースコードの見取り図

| 場所 | 役割 |
|---|---|
| `cmd/themisy` | Control PlaneとWorkerの起動・依存部品の接続 |
| `cmd/runner` | Runnerの設定検証、起動、通信・照合ループ |
| `cmd/themisyctl` | REST APIを呼ぶCLI |
| `internal/domain` | Plan、Run、Step、承認、監査などのモデル |
| `internal/contract` / `profile` / `planner` | 定義読込・検証・正規化・計画生成 |
| `internal/application` | 各入口で共有するユースケース、Grant発行、Outbox復旧 |
| `internal/workflow` | Temporal WorkflowとActivity |
| `internal/policy` / `identity` / `grant` | ポリシー、本人・委任確認、実行許可の署名と検証 |
| `internal/runner` / `transport` | Runnerの実行境界とControl Planeとの通信 |
| `internal/store` / `store/postgres` / `migrations` | 永続化契約、テスト用メモリ実装、DB実装・スキーマ |
| `internal/scheduler` | 波分割、同時実行上限、背圧、障害時の実行停止 |
| `pkg/protocol` / `adapter` / `credentials` | 通信形式、公開Adapter SDK、認証情報Broker |
| `adapters/ecs` / `githubactions` / `datadog` | 外部サービス固有の操作・照合・観測 |
| `internal/api` / `mcp` / `ui` / `web` | REST・MCP・画面と埋込テンプレート |
| `internal/engine` / `catalog` | 元の同期実行・JSONカタログとの互換経路 |
| `test/scenario` / `test/integration` | 安全性シナリオとPostgreSQL・Temporalの結合試験 |

初めてコードを読む場合は、`cmd/themisy/main.go` → `internal/application/releases.go` → `internal/workflow/release.go` → `internal/application/grants.go` → `internal/runner/runner.go` → `adapters/ecs/adapter.go`の順で追うと、要求から実行までを把握できます。

## 7. 起動と検証の現状

Goの要求バージョンは`go.mod`で**1.26.6**です。主要技術はGo、PostgreSQL、Temporal、OPA、AWS SDKです。Apache License 2.0で公開する構成です。

リポジトリには次の操作が用意されています。

```bash
make test               # 通常のGoテスト
make test-race          # 並行処理の競合検査
make test-scenario      # 失敗・復旧・境界などのシナリオ
make test-integration   # PostgreSQL・Temporalを使う結合試験
make compose-up         # ローカル用の関連プロセスを起動
```

ComposeはPostgreSQL、Temporal、Control Plane、Worker、Runnerを定義しています。ただし、サンプルには存在しないドメイン、事前配置が必要な鍵・トークン、空のECS対象設定が含まれます。**Composeを起動するだけで外部デプロイまで成功する、設定済みのデモではありません。** 環境に合うID・Runner group・証明書・秘密ファイル・許可対象の準備が必要です。

CI設定には、整形、依存関係整合性、静的解析、ビルド、カバレッジ下限60%、race検査、計画の反復試験、DB/Temporal結合試験、脆弱性検査があります。これはチェックの定義であり、本書では最新のGitHub CI実行結果を取得していません。

200サービスのシナリオは生成したStepに対する波分割・制限・処理時間を検査します。実際の200サービスをデプロイした負荷試験ではありません。Workflowもこの版ではStepを順に処理するため、波分割機能の存在だけで全面的な並列デプロイを保証しません。

### 今回の確認結果

- 起動構成、主要な実装、テストコード、マイグレーション、CI設定を静的に確認。
- `GOCACHE=/private/tmp/themisy-wiki-go-cache go test ./...`は全対象で成功（キャッシュ利用を含む）。初回は実行環境によるローカルHTTPポートの待受制限で3パッケージが失敗したため、待受可能な権限で再実行して成功を確認した。
- 文書内の相対リンクは、参照先がすべて存在することを確認。
- PostgreSQL/Temporalを起動する結合試験、実AWS/GitHub/Datadogへの操作、ステージングのデプロイ・ロールバックは今回実施していない。

## 8. 本番利用へ向けた主な残作業

1. **信頼できる入力を標準経路に接続する。** OIDC/JWKS、組織の役割、委任、CI結果、依存先の状態を、鮮度と出所を確認できる情報源から取得する。
2. **観測結果を実行の完了条件にする。** モック検証を置き換え、ECSの稼働状態や実体のイメージを確認し、Result/Evidenceの署名・検証を接続する。
3. **複数プロセスと障害復旧を完成させる。** 共有Journal、配信状態、外部状態の照合に加え、Schedulerの共有排他・永続状態を検証する。
4. **鍵とポリシーの運用を整える。** 鍵の更新・失効、Policy Bundle配布、shadow評価、段階導入・巻き戻しを実運用可能にする。
5. **専用ステージングで受け入れる。** deploy、応答喪失、再起動、照合、rollback、直接書き込みのIAM拒否を実証し、証拠と運用手順を保存する。

したがって、この版の適切な利用範囲は、設計評価、ローカル検証、Adapter開発、および管理された検証環境での接続準備です。本番認証情報・本番書き込みAPIへの接続を承認できる状態とは判断していません。

## 9. 関連文書

- [README](../../README.md): 導入と操作の概要
- [アーキテクチャ概要](../architecture/overview.md): 構成と信頼境界
- [入口・出口・Grantフロー](../architecture/entry-exit-and-grant-flow.ja.md): 操作の経路
- [実装戦略](../implementation-strategy.md): 優先順位とリリース条件
- [脅威モデル](../security/threat-model.md): 想定する攻撃と防御
- [ADR一覧](../adr/README.md): 設計判断とその背景
- [用語集](../../用語.md): プロジェクト固有の用語

本書を更新するときは、対象HEADと確認日、標準起動経路の接続状態、今回実施した試験を併せて更新してください。
