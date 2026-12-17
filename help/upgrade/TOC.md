---
user-guide-title: アップグレードガイド
user-guide-description: Adobe Commerce アプリケーションのアップグレードが非常に重要な理由と、アップグレードを正常に計画して実行する方法について説明します。
feature: Upgrade
topic: Administration, Commerce, Development, Upgrade
source-git-commit: 8acf243d245dd2b8d70bed22dabe82ee160f8ff6
workflow-type: tm+mt
source-wordcount: '169'
ht-degree: 5%
---

# アップグレードガイド {#upgrade-guide}

- [アップグレードプロセスの概要](overview.md)
- ジャーニーのアップグレード {#journey}
  - [ジャーニーフェーズ](journey/phases.md)
  - [プロジェクトの立ち上げ](journey/project-launch.md)
  - [年間計画](journey/annual-planning.md)
  - [導入](journey/implementation.md)
- 準備 {#prepare}
  - [ベストプラクティス](prepare/best-practices.md)
  - [プラットフォームの変更の確認](prepare/platform-changes.md)
  - [アップグレードの前提条件を完了](prepare/prerequisites.md)
  - [ElasticsearchからOpenSearchへの移行](prepare/opensearch-migration.md)
  - [RabbitMQからActiveMQへの移行](prepare/activemq-migration.md)
  - [アップグレードの範囲について](prepare/scope.md)
- 導入 {#implementation}
  - [アップグレードの実行](implementation/perform-upgrade.md)
- モジュールと拡張機能 {#modules}
  - [モジュールのアップグレード](modules/upgrade.md)
  - [モジュールの管理](modules/manage.md)
- パッチ {#patches}
  - [パッチの動作](patches/overview.md)
  - [パッチを適用](patches/apply.md)
- [!DNL Upgrade Compatibility Tool] {#upgrade-compatibility-tool}
  - [概要](upgrade-compatibility-tool/overview.md)
  - [必要システム構成](upgrade-compatibility-tool/prerequisites.md)
  - [!DNL Upgrade Compatibility Tool]を使用 {#use-upgrade-compatibility-tool}
    - [コマンドラインインターフェイスでツールを実行する](upgrade-compatibility-tool/run.md)
    - [&#x200B; [!DNL Site-Wide Analysis Tool]との統合](upgrade-compatibility-tool/integrate-analysis-tool.md)
    - [Magento PHPStorm プラグイン内でツールを実行します](upgrade-compatibility-tool/run-configuration-phpstorm-plugin.md)
  - レポート {#reporting}
    - [レポート](upgrade-compatibility-tool/reports.md)
    - [エラーメッセージ](upgrade-compatibility-tool/error-messages.md)
  - [関連ツール](upgrade-compatibility-tool/related-tools.md)
- Commerce Upgrade Toolkit {#commerce-upgrade-toolkit}
  - [概要](commerce-upgrade-toolkit/overview.md)
  - [インストールとセットアップ](commerce-upgrade-toolkit/installation.md)
  - [使用状況とアップグレードのワークフロー](commerce-upgrade-toolkit/usage.md)
  - [トラブルシューティング](commerce-upgrade-toolkit/troubleshooting.md)
  - [既知の制限事項と考慮事項](commerce-upgrade-toolkit/limitations.md)
- 開発者貢献 {#developer}
  - [Git ベースのインストールのアップグレード](developer/git-installs.md)
  - [モジュールの管理](developer/manage-modules.md)
- トラブルシューティング {#troubleshooting}
  - [現在の検索エンジンはサポートされていません](troubleshooting/search-engine-not-supported.md)
  - [モジュールの更新失敗後にロールバック](troubleshooting/roll-back-after-update-failure.md)
  - [アップグレードのメンテナンスモードオプション](troubleshooting/maintenance-mode-options.md)
- リソース {#resources}
  - [関連リソース](resources/recommended-reading.md)
  - [Adobe Adobe Commerceによるプラットフォームの近代化](resources/recommended-upgrade-paths.md)
- [業務ガイドに戻る](https://experienceleague.adobe.com/docs/commerce-operations/operational-guides/home.html?lang=ja)
