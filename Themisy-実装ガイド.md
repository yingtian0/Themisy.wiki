確認日：2026-11-04（日本時間）｜対象：[main 36bb00e](https://github.com/yingtian0/Themisy/commit/36bb00e18df4c3d56fedcdfa23950c1939353984)（PR #99 マージ後）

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

| 領域 | 実装・確認した範囲 | 利用時の条件 |
|---|---|---|
| 計画 | Contract/Profileから依存順序と再現可能なPlanを生成。offline CLIで正常例・拒否例を試せる | offlineでは認証・承認・外部書き込みを行わない |
| 本人確認・承認 | OIDC、独立した本人確認サービス、署名付き組織Directoryによる役割・委任の再確認 | 顧客環境のIdP、鍵、証明書の準備が必要 |
| 実行前の情報とポリシー | CI・ビルド証明・依存先の状態・メタデータを署名付きContextとしてPlanに固定。署名Policyの配布、shadow評価、切り戻しを実装 | 本番向け構成では要求者の自己申告で代用できない。実CI・監視元での受入は未実施 |
| 実行・復旧 | Temporalで進行を管理。共有PostgreSQLでWorker間の予約・容量・停止状態を保持。Runner Journalで重複書き込みを抑止 | CIでは実DBと別プロセスでの回復を試験。実AWSでの障害試験とは区別する |
| 実行後の検証 | 標準のECS経路でRunnerが実配置・ヘルスを読み取り、署名付き観測結果をWorkflowへ返す | 観測不足では成功にしない。実ECS・Datadogを使ったステージング検証は未実施 |
| 配布 | offline CLIの候補を作成し、チェックサム・ビルド情報・SBOMと同梱例を検証する手順がある | 候補の検証は正式alphaの公開や本番サポートを意味しない |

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

 ECSの実配置・Datadogのヘルス → Runnerの読取観測 → 署名検証 → Workflowの判定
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

ECSの更新APIが要求を受理しても、Stepはまだ成功ではありません。Workflowが元の実行にひも付く読取検証を要求し、実配置とヘルスを確認します。

## 5. 特徴的な実装

### 5.1 依存関係を種類ごとに扱う決定的な計画

依存関係には、更新順序、スキーマ互換性、実行時依存、共有障害領域、データ移行、トラフィックの6種類があります。このうち更新順序・データ移行・トラフィックは、順序制約として扱います。単なるサービス名の一覧より、変更時の意図を表現できるモデルです。

Plan生成では入力順の違いで結果が変わらないよう正規化し、Contract/Profile/Policy/Evidenceのハッシュや有効期限を計画に含めます。承認後に前提が変わった計画を、そのまま実行することを防ぐための仕組みです。

ただし、定義に`ecs-canary`や`shift_traffic`が登場しても、その名前だけで実際のカナリア配信やトラフィック操作が完成していることにはなりません。

参照: [Planner](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/internal/planner/planner.go)、[依存関係モデル](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/internal/domain/dependency.go)、[Contract例](https://github.com/yingtian0/Themisy/tree/36bb00e18df4c3d56fedcdfa23950c1939353984/examples/contracts)、[Profile例](https://github.com/yingtian0/Themisy/tree/36bb00e18df4c3d56fedcdfa23950c1939353984/examples/profiles)

### 5.2 Control PlaneとRunnerの二段階認可

Control Planeは、実行中のRun、Stepの状態、ポリシー判定、承認、有効期限からGrantを発行します。Runner側でも検査を行い、検証に必要な部品や情報がなければ拒否します。この「確認できなければ許可しない」方針をfail-closedと呼びます。

Grantには対象サービス・環境・操作、要求者とエージェント、各種ハッシュ、承認参照、nonce、期限などが含まれます。RunnerはローカルOPAで再評価した結果のハッシュも照合します。

本番向けRunnerは、顧客側で独立に署名したPlan ManifestとGrantを照合します。Control PlaneがGrantに記載した内容だけで承認を成立させません。署名ContextやPolicyのrevisionを永続化し、一度観測した失効・更新を古いファイルで巻き戻さない構成です。

v2のGrantとManifestは承認対象と有効期間を固定します。期限を過ぎると次の書き込みは止まりますが、既に開始した操作の読取照合や結果の記録は続けられます。自動rollbackを許すのは、元の成功実行・承認済みの戻し先・補償期限を確認でき、元の権限も有効な場合だけです。Runnerは元の実行につき補償を1回だけ予約します。

参照: [Grant発行](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/internal/application/grants.go)、[Runner起動とManifest](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/cmd/runner/main.go)、[期限切れ時の再開手順](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/runbooks/authorization-expiry.md)

### 5.3 応答が不明なときに、安易に書き込み直さない

Runnerは外部操作の前にJournalへ記録を予約します。同じnonce・同じ要求の再配送では既存結果を返し、未確定の実行は照合対象にします。要求の内容が変わった再利用は拒否します。

ECS Adapterでは、`UpdateService`送信後のエラーを「書き込みが行われていない」と断定しません。AWS側で受理された後に応答だけ失われる可能性があるためです。SDKの自動再試行を抑え、状態不明として読み取りによる照合へ回します。

これは重複書き込みを抑えるための設計です。ただし、この版でControl Plane・Runner Journal・外部状態の三者が障害後に必ず収束することまで実証済みとはいえません。

参照: [Runner Journalの予約](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/internal/runner/runner.go)、[照合](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/internal/runner/reconcile.go)、[ECS Adapter](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/adapters/ecs/adapter.go)、[ECS照合](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/adapters/ecs/reconcile.go)

### 5.4 論理的な操作を、固定された外部操作へ変換する

公開SDKはdeploy、rollback、reconcile、verificationを型として定義しています。ECSでは「サービス・環境・artifact digest」をRunner内の許可リストから実際のリソースへ変換します。GitHub Actionsも許可されたリポジトリと固定Workflowに限定します。

GitHubのdispatchがタイムアウトした場合は、冪等性キーを含む相関名から既存の実行を探します。利用側Workflowにも固定入力と対応するrun nameの設定が必要です。

参照: [Adapter SDK](https://github.com/yingtian0/Themisy/tree/36bb00e18df4c3d56fedcdfa23950c1939353984/pkg/adapter)、[ECS設定](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/adapters/ecs/config.go)、[GitHub Actions Adapter](https://github.com/yingtian0/Themisy/tree/36bb00e18df4c3d56fedcdfa23950c1939353984/adapters/githubactions)、[認証情報Broker](https://github.com/yingtian0/Themisy/tree/36bb00e18df4c3d56fedcdfa23950c1939353984/pkg/credentials)

### 5.5 検証は成功・失敗だけで扱わない

検証結果は`PASS`、`FAIL`、`INCONCLUSIVE`、`MISSING`の4値です。「観測できない」「データが不足する」を成功扱いしないためです。Datadog Adapterには、固定クエリー、閾値、最低データ点数、鮮度に基づく判定があります。

Workflowはdeploy後とrollback後の検証を分けます。標準経路ではRunnerが元の操作にひも付けてECSのタスク・イメージ・稼働状態とヘルスを観測し、受信側が署名と対象を検証します。証拠が欠けた場合や署名を確認できない場合は、後続の成功判定に進みません。

参照: [署名付き観測の流れ・再現手順](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/verification/runner-observation-flow.md)、[Workflow](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/internal/workflow/release.go)

### 5.6 操作入口を共有しつつ、実行能力を限定する

REST、CLI、MCP、UIはApplication層のユースケースを利用します。MCPはサービス照会、計画作成、実行開始、状態確認、停止、承認一覧など10個の構造化ツールを公開し、任意コマンドを受け付けるツールはありません。

UIは対象変更、承認理由、証拠の有無、戻し先や期限を表示します。開発用ヘッダー認証と本番向けOIDC認証は別構成です。署名付きContextを使う経路では、要求本文のCI成功フラグだけで許可を得ることはできません。

参照: [本人確認と委任](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/guides/production-identity.md)、[実行前のContext](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/guides/source-admission.md)、[Policy配布](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/guides/policy-distribution.md)

## 6. ソースコードの見取り図

| 場所 | 役割 |
|---|---|
| `cmd/themisy` | Control PlaneとWorkerの起動・依存部品の接続 |
| `cmd/runner` | Runnerの設定検証、起動、通信・照合ループ |
| `cmd/themisyctl` | offline計画・検証とREST操作のCLI |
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

Goの要求バージョンは`go.mod`で**1.26.10**です。主要技術はGo、PostgreSQL、Temporal、OPA、AWS SDKです。Apache License 2.0で公開する構成です。

リポジトリには次の操作が用意されています。

```bash
make test               # 通常のGoテスト
make test-race          # 並行処理の競合検査
make test-scenario      # 失敗・復旧・境界などのシナリオ
make test-integration   # PostgreSQL・Temporalを使う結合試験
make compose-up         # ローカル用の関連プロセスを起動
```

ComposeはPostgreSQL、Temporal、Control Plane、Worker、Runnerを定義しています。ただし、サンプルには存在しないドメイン、事前配置が必要な鍵・トークン、空のECS対象設定が含まれます。**Composeを起動するだけで外部デプロイまで成功する、設定済みのデモではありません。** 環境に合うID・Runner group・証明書・秘密ファイル・許可対象の準備が必要です。

対象コミットの[GitHub CI](https://github.com/yingtian0/Themisy/actions/runs/41498767218)は成功しています。実PostgreSQL・Temporalを使う回復試験を含みます。外部サービスの応答を模擬した試験と、専用AWS環境での受入試験は別です。200サービスの試験も、実際に200サービスを配備する負荷試験ではありません。

初めて試す場合は、[日本語のoffline quickstart](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/guides/offline-quickstart.ja.md)で、クラウド鍵なしに正常な計画と拒否例を確認できます。[配布候補の検証手順](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/runbooks/offline-candidate-packaging.md)では、候補CLIの出所・内容と展開後の動作を確認できます。

## 8. 次に実環境で確認すること

1. **実行前の根拠：** 実CIで作ったartifactとビルド証明、依存先の実測値を使い、古い証拠・不一致・欠損では許可されないことを確認する。[ステージング手順](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/guides/source-admission-staging.md)
2. **1サービスのECS実証：** 専用環境でdeploy、実配置確認、応答喪失時の読取照合、許可期間内のrollbackと再検証までを記録する。通常CI/Agentからの直接更新がIAMで拒否されることも確認する。
3. **運用・公開：** 顧客の鍵・証明書の更新と失効、復旧手順、正式配布物の来歴、第三者の環境での導入を確認する。CIの成功だけで本番利用可能とは判定しない。

## 9. 関連文書

- [README](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/README.md)：評価用の入口と設定の前提
- [検証状況と対応範囲](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/readiness.md)：模擬試験、実DB・Temporal、実クラウドの区別
- [複数Workerの調整と復旧](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/runbooks/workflow-coordinator.md)：共有予約・停止状態の保存と再現試験
- [設計判断の一覧](https://github.com/yingtian0/Themisy/blob/36bb00e18df4c3d56fedcdfa23950c1939353984/docs/adr/README.md)
