# CLAUDE.md — Claude Code でこのハンズオンを進めるためのガイド

このリポジトリは本来 **GitHub Copilot CLI + `skills-for-fabric`** 前提のハンズオン教材です。
このファイルは **Claude Code（このツール）で同じ内容を進める**ための読み替えガイドです。

> 📚 ラボ本体は [`labs/`](labs/) の各 Markdown（Lab 00〜10）。手順・期待結果はそちらが正。
> このファイルは「Copilot の代わりに Claude Code で何を使うか」だけを定義します。

---

## 0. 大原則（重要）

- **Git: 本家へは絶対に push / PR しない。** `origin` = 自分の fork（`msyk-colab/fabric-handson-lab`）のみ。
  `upstream`（`TakumiN19/...`）は**読み取り専用**（push URL は `DISABLED_NO_PUSH`）。更新取得は `git fetch upstream` まで。
- 教材の 🗣️ **プロンプト**は Copilot 向けの例。Claude Code では**同じ意図を自然言語で指示**すればよい。
  Claude は下記の **Fabric MCP** か **Bash（az/curl/python）** で実行する。

---

## 1. ツールの読み替え（Copilot CLI → Claude Code）

| 教材（Copilot）の前提 | Claude Code での代替 |
|----------------------|---------------------|
| `skills-for-fabric` プラグイン | **`fabric` MCP**（`@microsoft/fabric-mcp`）+ Bash の `az` / `curl` / REST |
| Lakehouse / OneLake 操作 | `fabric` MCP の `onelake_*`（list/upload/download/tables 等） |
| Warehouse の T-SQL（`sqlcmd`） | **DataFactory パイプラインの Script アクティビティを REST で実行**（サーバ側実行で TDS 遮断を回避）。※ `datafactory_execute-query` は Dataflow への M 式用で **T-SQL には使えない** |
| セマンティックモデル / TMDL | **`powerbi-modeling` MCP**（table/measure/relationship/dax 等）/ Bash で REST デプロイ |
| `powerbi-report-authoring` スキル（Lab 06） | 相当スキルが無いため **PBIR を手生成 + REST `/reports` で公開**（最も手間） |
| Data Agent（Lab 07） | Livy / Fabric ノートブック経由で `fabric-data-agent-sdk` を実行（手順は教材と同じ） |
| Rayfin CLI（Lab 08/10） | Bash で `npx @microsoft/rayfin` / `npx rayfin ...`（教材と同じ） |
| `az login` / トークン取得 | Bash で同じコマンド |

MCP が使えるか不明なときは、教材の「🔍 裏側で実行されるコマンド」を **Bash で直接**実行すれば等価。

---

## 2. 認証（最初に必ず）

- ハンズオンは **studentX アカウント**前提。Claude Code の Fabric MCP は **`az` のログイン資格情報に従う**。
- 当日はまず Bash で studentX に切り替える:

  ```bash
  az login --use-device-code --allow-no-subscriptions
  # ユーザー: studentX@M365x43914722.onmicrosoft.com
  # テナント: e6c1292e-65b7-4e2d-9e1b-13f24e7753fd
  ```

- 切り替え後、`fabric` MCP のワークスペース一覧に自分の `studentX` が出ることを確認してから先に進む。
  （会社アカウントのままだと別テナントの WS が見える＝間違い）

---

## 3. 接続情報（教材より再掲）

| 項目 | 値 |
|------|-----|
| サインインユーザー | `studentX@M365x43914722.onmicrosoft.com`（当日配布） |
| テナント ID | `e6c1292e-65b7-4e2d-9e1b-13f24e7753fd` |
| ワークスペース | `studentX` |
| Lakehouse | `taxi_lakehouse`（Lab 02 で作成） |
| Warehouse | `taxi_warehouse`（Lab 04 で作成） |
| セマンティックモデル | `sm_taxi_warehouse`（Lab 05） |
| 共有 ADLS 接続 ID（Lab 03） | `e580afe8-376d-43b2-8e03-192d031e782e` |
| サンプルデータ | `data/green_tripdata_2026-04.parquet` |

- Lab 05/06（Power BI）は **PPU トライアル（60日）** が必要。
- Lab 07（Data Agent）/ Lab 08（Fabric App preview）はテナントで該当機能が有効なこと。

---

## 4. ラボ別の Claude Code 実施メモ

| Lab | 可否 | Claude Code でのポイント |
|-----|------|--------------------------|
| 01 サインイン・WS接続 | ✅ | Bash `az login` → `fabric` MCP `onelake_list_workspaces` で確認 |
| 02 Lakehouse 取り込み・変換 | ✅ | `fabric` MCP `onelake_*` でアップロード/一覧。変換は Livy(PySpark) を REST で実行 |
| 03 ショートカット | ✅ | Fabric REST `POST .../shortcuts`（共有接続 ID 使用）。MCP / Bash どちらでも |
| 04 Warehouse Dim/Fact | ✅ | **DataFactory パイプラインの Script アクティビティを REST で実行**して T-SQL を流す（社内NWは TDS 1433+Redirect 11000-11999 が遮断のため sqlcmd/pyodbc 不可、サーバ側実行で回避）。`datafactory_execute-query` は Dataflow の M 式用で T-SQL 不可。手順: `POST /workspaces/{WS}/items`（type=DataPipeline, Script アクティビティの linkedService に type=DataWarehouse をインライン）→ `POST .../jobs/instances?jobType=Pipeline` 実行 → ポーリング |
| 05 セマンティックモデル | ✅ | `powerbi-modeling` MCP、または TMDL を生成し REST `/semanticModels` でデプロイ |
| 06 Power BI レポート | △ | PBIR を手で組み立て REST `/reports` で公開。KPI はカードでなくマトリックス推奨 |
| 07 Data Agent | ✅ | Livy/ノートブックで `fabric-data-agent-sdk`（教材 7 章どおり） |
| 08 Fabric App | ✅ | `npx rayfin`（Node v20+）。チャットはプロキシ URL が必要 |
| 09/10 付録 | ✅ | 上記の応用 |

---

## 5. 環境メモ（2026-06-24 時点）

- ✅ az 2.87 / Python 3.11・3.13 / Node v22.14 / Copilot CLI 1.0.24
- ⚠️ `sqlcmd` 未インストール（Lab 04 を sqlcmd でやるなら `winget install sqlcmd`。MCP 代替なら不要）
- 🟢 MCP（ユーザースコープ）: `fabric` / `powerbi-modeling` / `FabricIQ` 設定済み・稼働確認済み

> 詳細な調査ログ: Obsidian `operations/etc/Build with GitHub CopilotFabric 編/2026-06-24 環境セットアップ確認 + Claude Code対応メモ.md`
