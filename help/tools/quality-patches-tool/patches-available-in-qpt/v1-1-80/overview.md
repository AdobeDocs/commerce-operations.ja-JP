---
title: 概要：[!DNL Quality Patches Tool] （QPT） v1.1.80
description: このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.80で利用可能なパッチによって修正された問題について詳しく説明します。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-06-11T01:10:37.916Z'
TQID: 'https://experienceleague.adobe.com/q2sNWUJQCm4eRUP8RusytBAqQoscU4F9qDtDIeNmm6E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '413'
ht-degree: 0%
---
# 概要：[!DNL Quality Patches Tool] （QPT） v1.1.80

このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.80で利用可能なパッチによって修正された問題について詳しく説明します。

QPT v1.1.80には、次のパッチが含まれています。

1. **[ACP2E-4493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4493.md)**：非同期インデックス作成が有効になっている場合に、Sales Order Archive グリッドに誤った注文ステータスが表示される問題を修正します。
1. **[ACP2E-4239](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4239.md)**：日付属性を使用する管理者グリッドフィルターが、選択した日付、保存された[!DNL UTC]値、および設定済みのストアタイムゾーンの間にタイムゾーンが一致しないため、結果が返されない問題を修正しました。
1. **[ACP2E-4481](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4481.md)**：注文キャンセル後にバンドル製品の販売可能性が誤って再計算される問題を修正します。
1. **[ACP2E-4472](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4472.md)**: **[!UICONTROL Login as Customer]** フロー中に`quote` データベーステーブルにヌル引用符レコードが作成される問題を修正します。
1. **[ACP2E-4488](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4488.md)**：大規模な属性セットを持つ製品の管理画面での製品の保存または編集が遅くなる問題を修正します。
1. **[ACP2E-4610](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4610.md)**: `sales_clean_quotes` cron ジョブにパフォーマンスの問題がある問題を修正します。
1. **[ACP2E-4552](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4552.md)**:GraphQLの応答で会社のステータスが返されない問題を修正します。
1. **[ACP2E-4496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4496.md)**:Analytics cron ジョブが実行中にパフォーマンスの低下を引き起こし、全体的なシステムパフォーマンスが向上する問題を修正します。
1. **[ACP2E-4533](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4533.md)**: URLにストアコードが含まれている場合に、ストアフロントでプレースホルダー画像が読み込まれない問題を修正しました。
1. **[ACP2E-4615](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4615.md)**: *PayPal ゲートウェイがリクエストを拒否するというPayPal エラーにより、オンライン注文の返金が失敗する問題を修正します。 内部エラー。*.
1. **[ACP2E-4626](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4626.md)**：一部のストアフロント JavaScript ファイルがリクエストされ、2回実行され、断続的に重複する読み込みと不安定な動作が発生する問題を修正します。
1. **[ACP2E-4813](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4813.md)**: チェックアウト時にUSPSの配送方法が利用できない問題を修正し、複数のパッケージに分割される注文を含む、特定の製品の配送見積りが正しくありません。
1. **[ACP2E-4653](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4653.md)**: [!DNL REST] APIを使用してルールを取得または更新する際に&#x200B;**[!UICONTROL Category (Parent Only)]**&#x200B;および&#x200B;**[!UICONTROL Category (Children Only)]**&#x200B;のカート価格ルール条件属性の範囲が公開されない問題を修正しました。
1. **[ACP2E-4808](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4808.md)**: ストアフロント製品ページのWeight属性に、設定された測定単位（lbsまたはkgs）を含めずに&#x200B;**[!UICONTROL Additional Information]**&#x200B;または&#x200B;**[!UICONTROL More Information]** セクションに生の数値のみが表示される問題を修正しました。
1. **[ACP2E-4156](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4156.md)**: [!DNL REST] APIの配送先住所の検証が、Adminで定義された属性設定に準拠しない問題を修正します。
1. **[ACSD-53502](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acsd-53502.md)**: New Relic モニタリングスクリプトへの再帰呼び出しにより、**[!UICONTROL Add to Cart]**&#x200B;がiOS [!DNL Safari]のストアフロントで断続的に失敗し、ページのリロードが発生する問題を修正します。

左側のメニューを使用して、特定のパッチページに移動します。
