---
title: Commerce Upgrade Toolkitのインストールと設定
description: Commerce Upgrade Toolkitをインストールし、GitHub CopilotまたはClaude Codeを使用してAIによるアップグレード用にAdobe Commerce プロジェクトを設定する方法について説明します。
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '1960'
ht-degree: 0%
---

# インストールとセットアップ

Commerce Upgrade Toolkitを設定して、GitHub CopilotまたはClaude Codeを使用したAdobe Commerceのアップグレードを評価、計画、実行します。 ホストターミナルまたは既存のLinux開発コンテナを選択して、ツールキットプラグインをインストールし、コーディングエージェントが使用するCommerce プロジェクトを設定します。

>[!NOTE]
>
>Commerce Upgrade Toolkitは現在ベータ版で利用可能です。 機能、コマンド、動作は、一般提供される前に変更される場合があります。

Commerce Upgrade Toolkitでは、[Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) （UCT）を使用してプロジェクトを評価し、アップグレードの計画と適用をガイドします。

## 前提条件

インストールには、次の要件が適用されます。 最初の評価に関する追加の要件は、[&#x200B; コーディングエージェントでプロジェクトを開く](#open-the-project-in-your-coding-agent)の下に記載されています。

| 要件 | 詳細 |
| --- | --- |
| 開発環境 | Node.js 22以降およびnpmは、ホスト（macOS、Linux、またはWSL経由のWindows）またはプロジェクトのLinux開発コンテナ内にインストールされます。 ネイティブ Windows セットアップはサポートされていません。 |
| Commerce プロジェクト | 通常の開発ユーザーが書き込み可能な`composer.json`および`bin/magento`を持つ既存のローカルまたは開発チェックアウト。 ホスト設定の場合、プロジェクトパスとその親ディレクトリにシンボリックリンクを含めることはできません。 |
| コーディングエージェント | GitHub CopilotまたはClaude Codeがインストールされ、認証されます。 |

>[!NOTE]
>
>本番環境へのアクセスや資格情報がなくても、開発環境を使用できます。 セットアップをルートとして実行しないか、`sudo`を使用してツールキットをインストールしてください。 アップグレードを開始する前に、ローカル データベースと`app/etc/env.php` ファイルをバックアップしてください。

## 設定で可能なこと

`aio commerce upgrade tools-setup` コマンドは、npmからツールキットをダウンロードし、選択したコーディング エージェントのワークフローファイルをCommerce プロジェクトにインストールします。 インストール済みのバージョンと管理ファイルの整合性を確認し、`upgrade-workflow.md`と`upgrade-runbook.md`をプロジェクトの`docs/` フォルダーにコピーします。 セットアップはツールキット ファイルを書き込みますが、UCTをインストールしたり、アプリケーション コード、プロジェクト npm依存関係、プロジェクト npm ロック ファイルを変更したりしません。

プロジェクトのエージェントツールキットの選択を求めるプロンプトが表示されたら、「GitHub Copilot」または「Claude Code」を選択します。 `@adobe/commerce-upgrade-toolkit` プラグインはsetup コマンドを提供し、必要なプラグインは唯一です。 Commerceの拡張性のために別のツールを構成する`aio commerce extensibility tools-setup`を置き換えないでください。

| エージェント | インストール済みファイル | バージョンマーカー |
| --- | --- | --- |
| GitHub Copilot | `.github/`件の指示、エージェント、スキル、ヘルパー | `.github/context/.commerce-upgrade-version` |
| クロード・コード | `.claude/`人のワークフローとヘルパー、および`CLAUDE.md`人 | `.claude/context/.commerce-upgrade-version` |

設定レポートの完了後にのみ続行します。 ダウンロードしたパッケージまたはバージョンマーカーだけでは、設定が成功したことを証明できません。 ワークフローを開始する前に、報告されたエラーを解決します。

## セットアップの実行場所を選択

以下のいずれかの設定環境を選択します。 どちらの環境でも、Adobe I/O CLIとツールキットプラグインをインストールしてから、セットアップを実行し、[!UICONTROL GitHub Copilot]または[!UICONTROL Claude Code]を選択します。 どちらのオプションも、ワークフローファイルを同じCommerce プロジェクトにコピーします。 両方の場所にツールキットをインストールする必要はありません。

オプション A、Node.js、Adobe I/O CLI、およびツールキットプラグインの場合は、ホストで実行します。 Commerce コンテナにインストールする必要はありません。

- **オプション A: ホスト ターミナル** — WSL経由でmacOS、Linux、またはWindowsを使用します。 MacOSで作業する場合、または開発コンテナがnpm レジストリに到達できない場合は、このオプションを選択します。
- **オプション B: Linux開発コンテナ** — コンテナ内にCLIとプラグインをインストールする場合は、このオプションを使用します。 コンテナにはNode.js 22以降が必要で、npm レジストリにアクセスできる必要があります。

| コンポーネント | 実行する場所 |
| --- | --- |
| Adobe I/O CLI、ツールキットプラグイン、セットアップ | オプション Aのホスト、またはオプション Bの開発コンテナ内。 |
| コーディングエージェント | ホスト上で、同じCommerce チェックアウトとインストール済みワークフローファイルにアクセスできます。 |
| Magento、Composer、およびUCT コマンド | プロジェクトの既存の開発環境で、ワークフローによって検出されたコマンドラッパーを介して、または直接Linux シェルで。 |

選択したオプションが完了したら、[&#x200B; コーディングエージェントでプロジェクトを開く](#open-the-project-in-your-coding-agent)に進みます。

## オプション A: ホスト端末から設定する

ホストターミナルで次の手順を実行します。 Windowsでは、ネイティブ Windows シェルではなくWSLを使用します。 Commerce コンテナはそのまま残ります。

1. Node.jsとnpmを確認します。

   ```bash
   node --version
   npm --version
   ```

   続行する前に、Node.jsがバージョン 22以降であることを確認してください。 Node.jsが見つからないか、バージョン 22より古い場合は、インストールまたは更新します。

1. Adobe I/O CLIをインストールして確認します。

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   `aio`が既にインストールされている場合は、インストールをスキップして`aio --version`を実行します。 npmから`EACCES`が報告された場合は、`sudo`ではなく[&#x200B; ユーザーホームのインストール手順](#install-adobe-io-cli)を使用してください。 これらの手順はホストでも機能します。

1. ツールキットプラグインをインストールし、セットアップが利用可能であることを確認します。

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   プラグインが既にインストールされている場合は、`aio plugins:update`で更新し、設定ヘルプを確認します。 1.0.9より前のプラグインバージョンでは、macOS ホストを拒否します。

1. ホストのCommerce プロジェクトルートに移動し、セットアップを実行します。

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   プロジェクトのホストパスには、シンボリックリンクまたは親ディレクトリを含めずに使用します。 セットアップを実行する前に、`cd -P /path/to/commerce/project`を使用してリンクされたパスを解決します。 プロンプトが表示されたら、**[!UICONTROL GitHub Copilot]**&#x200B;または&#x200B;**[!UICONTROL Claude Code]**&#x200B;を選択します。 [&#x200B; セットアップ出力の例](#example-setup-output)を参照してください。

プロジェクトのファイルシステムがセットアップで必要な保護された書き込みを提供できない場合は、ローカルボリュームまたはツールキットの[一時Linux コンテナフォールバック &#x200B;](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)を使用します。 MacOSでは、一部のネットワークまたは外部ボリュームが、必要なinode ベースの`/.vol` パスをサポートしていません。

セットアップが完了したことを確認してから、[&#x200B; コーディングエージェントでプロジェクトを開く](#open-the-project-in-your-coding-agent)に進みます。 オプション Bを完了する必要はありません。

## オプション B: Linux開発コンテナ内で設定する

プロジェクトのLinux開発シェル内で次の手順を実行します。 ホストにツールをインストールまたは更新しても、コンテナのランタイムは変更されません。

### Linux開発シェルに入る

プロジェクトの既存の開発環境を開始します。 **ホスト ターミナル**&#x200B;から、その環境に記載されているコマンドを使用して、そのLinux シェルを入力します。

| 環境 | シェルコマンドの例 |
| --- | --- |
| Warden | `warden shell` |
| Cloud Docker for Commerce | プロジェクトから提供された場合は`./bin/magento-docker bash`、提供されない場合は`docker compose run --rm deploy bash`。 |
| Markshust Docker Magento | `bin/bash` |
| その他のDocker Compose環境 | `docker compose ps`を使用して開発サービスを特定し、`docker compose exec <service> bash`を実行します。 |
| その他のDocker環境 | `docker ps`を持つ開発コンテナを特定し、`docker exec -it <container> bash`を実行します。 |
| Dockerを使わないLinux | Commerce プロジェクトのルートで通常のターミナルを使用します。 |

プレースホルダーを実際のサービスまたはコンテナ名に置き換えます。 データベースやキャッシュサービスではなく、Commerce ソースをマウントするサービスを選択します。 Bashが使用できない場合は`sh`を使用し、シェルヘルパーが異なる場合は、環境のドキュメントに従います。

開発シェル内で、オペレーティングシステムとランタイムを確認します。

```bash
uname -s
node --version
npm --version
```

`uname -s`さんが`Linux`と報告し、Node.jsがバージョン 22以降である場合にのみ続行します。 ホストにNode.jsをインストールまたは更新しても、コンテナランタイムは変更されません。

>[!NOTE]
>
>`docker compose run --rm deploy bash`が一時コンテナを開始します。 設定を通じてシェルを開いたままにします。 環境でサポートされている設定を使用して開発ユーザーのホームを保持するか、コンテナの再作成後にCLIとプラグインを再インストールすることを想定します。

### Adobe I/O CLIのインストール

これらのコマンドは、Linux開発シェル内で個別に実行します。

1. ユーザーが所有するインストール ディレクトリを`PATH`に追加します：

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   この行は、`~/.bashrc`や`~/.zshrc`などの開発ユーザーのシェル起動ファイルに保持します。

1. Adobe I/O CLIをインストールします。

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   この開発ユーザー用にCLIが既にインストールされている場合は、インストールをスキップします。

1. CLIを確認します。

   ```bash
   aio --version
   ```

### ツールキットプラグインのインストール

同じLinux シェルで、プラグインをインストールし、そのsetup コマンドが使用可能であることを確認します。

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

プラグインが既にインストールされている場合は、`aio plugins:update`で更新し、設定ヘルプを確認します。

### Commerce プロジェクトの設定

Commerce プロジェクトルートからセットアップを実行して、選択したコーディングエージェントのワークフローをインストールします。

1. Linux **内のCommerce プロジェクトルート**&#x200B;に移動します。

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   `/Users/...`などのホストパスではなく、コンテナのプロジェクトパスを使用します。 既にプロジェクトのルートにいる場合は、`cd`をスキップします。

1. 設定を実行：

   ```bash
   aio commerce upgrade tools-setup
   ```

1. プロンプトが表示されたら、Select **[!UICONTROL GitHub Copilot]**&#x200B;または&#x200B;**[!UICONTROL Claude Code]**。 エージェントを明示的に選択するには：

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   Claude コードの場合は、`--agent "Claude Code"`を使用します。 [&#x200B; セットアップ出力の例](#example-setup-output)を参照してください。

CLIとプラグインは、Commerce ソースとは別に、コンテナユーザーのホームにインストールされます。 そのホームが保持されない場合は、コンテナの再作成後にCLIとプラグインを再インストールします。

セットアップが完了したことを確認してから、[&#x200B; コーディングエージェントでプロジェクトを開く](#open-the-project-in-your-coding-agent)に進みます。 オプション Aを完了する必要はありません。

## コーディングエージェントでプロジェクトを開く

GitHub CopilotまたはClaude Codeで同じCommerce チェックアウトを開き、エージェントセッションを再起動またはリロードします。

最初の評価を開始する前に、次の要件を確認してください。 ツールキットをインストールする必要はありません。

| 要件 | 詳細 |
| --- | --- |
| バックアップ | 各アップグレード ホップを開始する前に、ローカル データベースと暗号化キーを含む`app/etc/env.php`のバックアップを作成します。 プロジェクトのリポジトリ外にバックアップを保存します。 |
| ドキュメント調査 | コーディングエージェントが調査を実行する場所で利用可能な、信頼できるCA ストアとcurlを備えたPython 3です。 |
| 互換性評価 | 完全な評価には、作業中のUCT、必要なスキャンの成功、およびサポートされている正規化が必要です。 UCTが見つからない場合は、コマンドを正確に承認した後、エージェントがスタンドアロンコピーをプロジェクトにインストールできます。 |

いずれのセットアップオプションでも、インストールされたファイルがプロジェクトのバインドマウントまたは双方向同期を通じて同じチェックアウトで表示される場合、エージェントはホスト上で実行できます。 再読み込みする前に同期を待ちます。

ワークフローは、Warden、Cloud Docker、Markshust、その他のDocker セットアップ、またはプレーン Linux シェルを検出し、その開発環境で`warden shell --`などの適切なラッパーを介してMagento、Composer、およびUCT コマンドを実行します。 ホストにワークフローファイルをインストールしても、承認済みの開発環境の外でプロジェクト操作を実行する権限が付与されません。

ターミナル **ではなく、**&#x200B;担当者チャットで、次を実行します。

```text
/upgrade-hop
```

最初の実行では、読み取り専用の互換性評価である評価フェーズが開始されます。 エージェントは、エディションとターゲットバージョンを要求するか、ターゲットを推奨します。 次のフェーズごとに`/upgrade-hop`を再度実行します。 ワークフロー全体について[使用とアップグレードのワークフロー](usage.md)を続行するか、いつでも`/upgrade-help`を実行して次の手順を確認します。

また、「このプロジェクトをAdobe Commerce 2.4.9にアップグレードする」といった簡単な言葉で説明することもできます。 [自然言語プロンプト &#x200B;](usage.md#use-natural-language-prompts)を参照してください。

## エディターの承認プロンプトを減らす（オプション）

コーディングエージェントまたはエディターは、ターミナルコマンドを実行する権限を個別にリクエストできます。 これらのプロンプトを減らすには、エージェントまたはエディターの権限設定を使用して、正確な読み取り専用コマンドの承認を設定します。

次の例では、Claude Codeのインストールを使用しています。

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

GitHub Copilotの場合、ヘルパーパスに`.claude/`ではなく`.github/`を使用します。

`bin/magento --version`は、チェックアウトとその依存関係からPHPを実行するため、実行ごとの承認の対象となります。

コマンドが環境ラッパーを介して実行される場合は、設定されたパターンにラッパーを含めます。 例えば、`"/^php -v$/"`を`"/^warden shell -c 'php -v'$/"`に置き換えて`warden shell -c 'php -v'`に一致させます。 ホスト上で直接実行するコマンドをラップせずに残します。

>[!NOTE]
>
>コマンドを広く承認したり、すべてを許可オプションをオンにしたりしないでください。 承認は、正確で読み取り専用のコマンドに制限されます。 これらの権限は、ツールキットのワークフロー承認に代わるものではありません。

## ツールキットを更新

CLI プラグインをインストールした場所（オプション Aのホスト、またはオプション Bのコンテナ）と同じユーザーとして更新します。

```bash
aio plugins:update
```

1.0.9より前のプラグインバージョンはmacOS ホストを拒否するので、セットアップを再実行する前にプラグインを更新してください。

同じ環境のCommerce プロジェクトルートから、セットアップを再実行し、同じエージェントを選択します。

```bash
aio commerce upgrade tools-setup
```

設定は、プロジェクトが所有する手順と状態を保持し、管理ファイルの変更をレポートし、ダウングレードを拒否します。 プラグインのアップデートは、プロジェクトにインストールされたワークフローのアップデートとは別です。 プラグインを更新した後でプロジェクトの設定を再実行し、コーディングエージェントを再起動または再読み込みします。

保存されたインストールを再開する前に、既存のエージェント セッションを停止し、ツールキットの[既存のインストール修復ガイダンス &#x200B;](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)を確認してください。 管理アセットを更新しても、以前に付与されたホスト権限が取り消されたり、すべてのレガシーフックが削除されたりすることはありません。

インストールまたは更新が失敗した場合は、[&#x200B; トラブルシューティング &#x200B;](troubleshooting.md)を参照してください。

## セットアップ コマンド オプション {#setup-options}

これらのオプションを`aio commerce upgrade tools-setup`と共に使用して、コーディングエージェント、プロジェクトディレクトリ、ツールキットのバージョンを選択します。

| オプション | 目的 |
| --- | --- |
| `--agent`, `-a` | `GitHub Copilot`または`Claude Code`を選択してください。 省略するとプロンプトが表示されます。 |
| `--project`, `-p` | Select既存のCommerce プロジェクト。 デフォルトは現在のディレクトリです。 |
| `--tools-version`, `-v` | Selectは、ツールキットのバージョンまたはnpm タグと完全に一致します。 デフォルトは`latest`です。 |

## セットアップ出力の例

次の例は、プラグインのインストール後のGitHub CopilotとClaude Codeのセットアップ出力を示しています。 プロジェクトパスはプレースホルダーです。バージョン番号、パッケージ数、タイミングはインストールによって異なります。

### GitHub Copilot

この例は、コピーされたワークフローファイルと次の手順を含む、完成したGitHub Copilot インストールを示しています。

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### クロード・コード

この例では、既に`CLAUDE.md`を含むプロジェクトを使用しています。 既存のファイルが保存されます。

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
