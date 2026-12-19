---
source-git-commit: 9e3da27e032e3efa5c24fb0edf5b8ce76ef0d2fa
workflow-type: tm+mt
source-wordcount: '596'
ht-degree: 0%
---
# フィードバック主導のドキュメント更新

これらのドキュメントの更新は、フィードバックに応じて行われました。 各プロジェクトは、ソースリストでカバーされる期間を定義します。

## Adobe Commerce サービスガイド

これらの更新は、[Adobe Commerce サービスガイド &#x200B;](https://experienceleague.adobe.com/en/docs/commerce/user-guides/home)のホームページの&#x200B;*新機能* セクションから取得されます。

| 説明 | タイプ | 日付/ソース |
| --- | --- | --- |
| Commerce CLI[&#128279;](https://experienceleague.adobe.com/en/docs/commerce/saas-data-export/reference/data-export-cli-commands#--continue-resync)を使用してSync フィードを更新し、バックグラウンドエンティティの更新が行われない場合の最初の再同期に対してのみ`--continue-resync` オプションが信頼できることを確認しました。また、他の場合は完全な再同期を実行する必要があることを確認しました。 | フィードバック | [2026年12月8日](https://github.com/AdobeDocs/commerce.en/commit/31e1efa762dc083fd472dc8df0112daa494f5de8) |
| ライブ検索ガイドのナビゲーションが改善されました：<br/>- リンクされた開発者リソースの範囲を説明するために[Storefront イベント開発者ドキュメント &#x200B;](https://experienceleague.adobe.com/en/docs/commerce/live-search/developer-documentation)を追加しました。<br/>- [&#x200B; ライブ検索をインストールまたは更新](https://experienceleague.adobe.com/en/docs/commerce/live-search/install)の名前を変更して、既存の更新手順を見つけやすくしました。 | フィードバック、新しいトピック | [2026年12月8日](https://github.com/AdobeDocs/commerce.en/commit/6e56c436c13802fc9bf9f41dc111d2780cd0aca4) |
| REST APIとGraphQL APIの開始リンクを含む[&#x200B; マーチャンダイジング API ガイダンス &#x200B;](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/merchandising-services)を追加しました。 | フィードバック、テクニカル | [2026年11月25日](https://github.com/AdobeDocs/commerce.en/commit/f35140dc239c7a8682e4aa6533fd952016371b6c) |
| Adobe Commerce as a Cloud Serviceの管理者へのアクセスに関する問題を解決するために、[役割のトラブルシューティング &#x200B;](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/user-management#troubleshooting-roles)情報を追加しました。 | フィードバック | [2026年11月17日](https://github.com/AdobeDocs/commerce.en/commit/b019c35fcb86c4c2b346c368234657981ae37a1e) |
| Adobe サポートを通じて、サポートされている[!DNL Live Search] ファセット制限のうち[増加](https://experienceleague.adobe.com/en/docs/commerce/live-search/boundaries-limits)を100から500 ファセットまでリクエストする方法に関する情報を追加しました。 | フィードバック、テクニカル | [2026年10月29日](https://github.com/AdobeDocs/commerce.en/commit/bcb4f6eefcd1a2d11e01a3bef92b1a0fb878f091) |

## Adobe Commerce operational guides

これらの更新は、[Adobe Commerceの運用ガイド &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-operations/operational-guides/home)のホームページの&#x200B;*新機能* セクションから取得されます。

| 説明 | タイプ | 日付/ソース |
| --- | --- | --- |
| [2027 リリースカレンダー](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule)を公開し、2027年1月に始まった変更に対して[&#x200B; セキュリティパッチポリシー](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/security-patching-policy)を更新しました。 標準または拡張サポートのリリースラインには、月次の累積Composer `-pN` リリースに加えて、CVSS スコアの高い脆弱性に対する適用できる個別の重要なセキュリティ修正が適用されます。 公開されたセキュリティのみの移行期間中、Adobe Commerce 2.4.4および2.4.5には累積的でない隔離セキュリティパッチが適用され、Adobe Commerce 2.4.6には代わりにセキュリティのみの`-pN` リリースが適用されます。 | フィードバック、メジャーアップデート | [2026年12月9日](https://github.com/AdobeDocs/commerce-operations.en/commit/bc48db087818637d0d4eb5a28d1c82f9920d97a9) |
| _Commerce Version Tool_ ドキュメントを更新し、決定的でない検出結果と次の調査手順について説明する[UNKNOWN CVE ステータスのトラブルシューティングガイダンス &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-operations/tools/commerce-version-tool/troubleshooting#unknown-cve-status)を含めました。 | フィードバック、テクニカル | [2026年12月8日](https://github.com/AdobeDocs/commerce-operations.en/commit/44b4164e0f793d6631d24572e65130bbe7f88518) |
| [&#x200B; ドキュメントのフィードバックガイダンス &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-operations/release/documentation-updates#provide-feedback)を更新して、広い画面と狭い画面でExperience Leagueのフィードバックコントロールを見つける場所、コメントを残す方法、Experience LeagueとAdobe Developerの貢献度手順を見つける場所について説明しました。 | フィードバック、テクニカル | [2026年11月20日](https://github.com/AdobeDocs/commerce-operations.en/commit/def568dccb1ef329d82f8e7ea82c2611fbcc36f1) |

## Adobe Commerceの拡張機能

これらの更新は、[Adobe Commerce拡張機能](https://developer.adobe.com/commerce/extensibility/) ホームページの&#x200B;*新機能* セクションから取得されます。

| 説明 | タイプ | 日付/ソース |
| --- | --- | --- |
| [管理UI SDK](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/)の一般的な機能強化。 | メジャーアップデート、フィードバック | [2026年11月18日](https://github.com/AdobeDocs/commerce-extensibility/pull/487) |
