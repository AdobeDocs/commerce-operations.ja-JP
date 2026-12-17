---
title: Commerce Upgrade Toolkitの概要
description: Commerce Upgrade Toolkitを使用して、承認済みのAdobe Commerce アップグレードをGitHub CopilotまたはClaude Codeで計画、評価、実行する方法について説明します。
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
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce Upgrade Toolkit

>[!NOTE]
>
>Commerce Upgrade Toolkitは現在ベータ版で利用可能です。 機能、コマンド、動作は、一般提供される前に変更される場合があります。

Commerce Upgrade Toolkitは、Adobe Commerce on cloud infrastructure （PaaS）をアップグレードするための、AIによるガイド付き開発者承認済みワークフローを提供します。 GitHub CopilotまたはClaude Codeを使用して、互換性の評価、アップグレード手順の計画、提案された変更のレビュー、デプロイメントランブックの準備を行います。

Commerce Upgrade Toolkitでは、[Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) （UCT）を使用してプロジェクトを評価し、アップグレードの計画と適用をガイドします。

このツールキットは、既存のローカルまたは開発用Commerce チェックアウトと連携します。 Adobe Commerce as a Cloud Service（SaaS）の拡張機能の開発ではなく、バージョンのアップグレードをサポートします。

>[!NOTE]
>
>アップグレードを開始する前に、ローカル データベースと`app/etc/env.php` ファイルをバックアップしてください。 本番環境へのアクセスや資格情報を使用せずに、ローカル環境または開発環境でツールキットを使用します。 AIが生成した計画、レポート、スキャンの成功は、互換性や本番環境への対応性の証明ではありません。 環境の見直しと承認、アップグレード計画、変更内容の正確な確認を実行する前に行います。

## このガイドは誰のためのものでしょうか？

このガイドは、クラウドインフラストラクチャ上でAdobe Commerceを管理し、Composer、Commerce コマンドラインツール、およびプロジェクトの開発環境に精通している開発者およびインテグレーターを対象としています。

## ツールキットの機能

| 能力 | 説明 |
| --- | --- |
| 互換性評価 | `/upgrade-hop`の最初のフェーズ。 コア、サービス、PHP、サードパーティの拡張機能、およびパッチの互換性を読み取り専用のHTML評価で取得し、高、Medium、または小さな複雑度の評価を行います。 |
| アップグレード計画 | 評価を、順序付けされた依存関係に応じたタスクリストとアップグレードロードマップに変換します。 計画を立てても何の権威にもならない。 |
| ホップ分析 | ターゲットのアップグレード互換性ツール（UCT）の結果を収集して分類し、リスクとブロッカーを含むプリホップレポートを作成します。 |
| 承認済み実行 | 個別に承認された変更を`/upgrade-hop-execute`で一度に1つのタスクに適用し、変更を検証して、結果を記録します。 |
| デプロイの準備 | `/upgrade-hop-execute`の最終段階。 準備状況をチェックし、人間が操作するデプロイメント ランブックを生成します。 ツールキットがデプロイされない。 |
| ステータスとヘルプ | `/upgrade-help`は、アップグレードの状況、次のコマンドの正確な位置を示し、ハウツーの質問に答えます。 読み取り専用です。 |
| サービス要件のアップグレード | `/upgrade-hop --require mariadb=10.6`は、サービス要件を満たす最低リリースを見つけます。 |
| セキュリティゲート | AIが生成したコードの変更を適用前にスキャンし、機密性の高い変更には人間による入力承認が必要です。 |

## ツールキットとUCTの関係

[Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) （UCT）は、インストール済みのモジュールとコアコードを対象のCommerce バージョンと比較して分析します。 Commerce Upgrade Toolkitでは、より広範な評価、分析、検証ワークフローの一環として、UCT証拠を使用します。 UCTを置き換えることはありません。

ツールキットの設定では、UCTはインストールされません。 評価の実行時にUCTが見つからない場合、エージェントはプロジェクトの`var/commerce-upgrade/uct-standalone` ディレクトリにスタンドアロン コピーをインストールできますが、正確なコマンドを承認した後に限ります。

完全な互換性の評価には、UCTの実行可能ファイル、必要なスキャンの成功、およびキャプチャした結果の正規化のサポートが必要です。 計画段階で作成されたタスクリストは、互換性の評価ではありません。 [既知の制限事項](limitations.md#compatibility-evidence)を参照してください。

## 重要な用語 {#key-terms}

| 条件 | 定義 |
|---|---|
| ホップ | 現在の[!DNL Commerce] バージョンから、ツールキットが適用される次のバージョンへの1回のアップグレード。 ホップには、評価、計画、分析、承認、実行、検証が含まれます。 |
| 中級バージョン | 現在のバージョンとターゲットのバージョンの間のバージョン。 直接アップグレードが不可能な場合は、中間バージョンを確認し、ツールキットが最初に1 ホップを完了します。 |
| 結果をスキャン | ツールキットが読み取る[Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) （UCT）の出力は、プロジェクトを評価します。 |
| 強制隔離された検索 | ツールキットが自動的に分類できないため、スキャが優先されます。 続行する前に確認する必要があります。 |
| チャンク | ツールキットが検証する関連タスクのグループ。 `--chunk=N`を使用して、特定のチャンクで再開します。 |
| 繰延品目 | 後でホップするか、デプロイメント後にに延期するタスク。 デプロイする前に、すべての遅延アイテムを解決または承認します。 |
| デプロイメントランブック | アップグレードされたプロジェクトをデプロイするためのチームによるステップバイステップガイド。 ツールキットはランブックを作成しますが、プロジェクトはデプロイしません。 |

## 基本を学ぶ

1. 前提条件を確認し、ホスト端末（macOS、Linux、またはWSL）またはLinux開発コンテナ内から[&#x200B; ツールキット &#x200B;](installation.md)をインストールします。
1. GitHub CopilotまたはClaude Codeで同じCommerce チェックアウトを開きます。
1. エージェント チャットで`/upgrade-hop`を実行します。 最初の実行は、読み取り専用の互換性評価から始まります。 計画、分析の各フェーズごとに、もう一度実行します。
1. `/upgrade-hop-execute`を実行する前に結果を確認して、承認済みの変更を適用します。

コマンド、例、自然言語プロンプト、ワークフロー図については、[使用とアップグレードのワークフロー](usage.md)を参照してください。

ライブ ディスカバリーがまだ承認されていないか、利用できない場合、`/upgrade-hop`は、既知の非秘密入力からチャットで暫定的なロードマップを提供できます。 必要な承認なしに、プロジェクトコマンドを実行したり、プロジェクトの状態を書き込んだりすることはありません。 暫定的なロードマップには、アップグレードを実行する権限はありません。 ライブ ディスカバリーを使用しない計画[を参照](usage.md#planning-without-live-discovery)。

## このセクションのガイド

| ガイド | 説明 |
| --- | --- |
| [&#x200B; インストールとセットアップ &#x200B;](installation.md) | 開発環境の要件、CLIのインストール、エージェントの設定、検証、および更新。 |
| [使用状況とアップグレードのワークフロー](usage.md) | 評価、計画、ホップ分析、承認済み実行、自然言語プロンプト、承認、レポート、デプロイメントの準備。 |
| [&#x200B; トラブルシューティング &#x200B;](troubleshooting.md) | インストール、環境、UCT証拠、および中断された更新の回復。 |
| [既知の制限事項と考慮事項](limitations.md) | プラットフォームの境界、不完全な評価、承認、データ処理、人間が制御する運用など、さまざまなリスクに対応。 |

## リソースとフィードバック

- [Commerce Upgrade Toolkit リポジトリ](https://github.com/adobe/commerce-upgrade-toolkit)
- [Commerce アップグレードプロセスの概要](../overview.md)
- [Runbookのアップグレード](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [ツールキット設定ガイド](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [ツールキットの問題を報告](https://github.com/adobe/commerce-upgrade-toolkit/issues)

公開する問題には、顧客コード、認証情報、個人データ、機密情報を含めないでください。 [Adobeのセキュリティレポートチャネル &#x200B;](https://helpx.adobe.com/jp/security/alertus.html)を通じて、疑わしい脆弱性を報告します。
