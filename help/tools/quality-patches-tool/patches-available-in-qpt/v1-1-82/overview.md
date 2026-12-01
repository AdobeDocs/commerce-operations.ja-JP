---
title: 概要：[!DNL Quality Patches Tool] （QPT） v1.1.82
description: このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.82で利用可能なパッチによって修正された問題について詳しく説明します。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-07-24T20:44:59.025Z'
TQID: 'https://experienceleague.adobe.com/Qoz-3w1ddXeHyDsyfsM0gD1kwi-Z6dc-C6P9Q-nYrUo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: 4069cee6-4dc8-5a83-81de-232af6a7c9e9
    internal-label: Rewards
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
subfeature_v2:
  - id: d67c483c-f169-4aa5-94a8-4f326c254e16
    internal-label: Catalog rules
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
source-wordcount: '489'
ht-degree: 0%
---
# 概要：[!DNL Quality Patches Tool] （QPT） v1.1.82

このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.82で利用可能なパッチによって修正された問題について詳しく説明します。

QPT v1.1.82には、次のパッチが含まれています。

1. **ACP2E-4815**: ログでPHPの例外が発生する複数のGraphQLの問題、GraphQLを介して注文後に作成されたお客様アカウントとの正しい注文関連付け、HTTP仕様を介したGraphQLとの応答の整合を修正します。
1. **[ACP2E-4695](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4695.md)**: カタログ ルール インデクサーが過剰なメモリを消費し、完了に失敗して、不安定およびメモリ不足エラーが発生する問題を修正します。
1. **[ACP2E-4194](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4194.md)**：無効、不正、または形式が正しくないリクエストに対して、GraphQLの応答が誤ったHTTP ステータス コードを返す問題を修正しました。
1. **[ACP2E-4547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4547.md)**：管理者ユーザーが管理者の&#x200B;**[!UICONTROL Add Products By SKU]**&#x200B;を使用して、共有カタログにリンクされていない顧客グループに割り当てられた会社の注文にデフォルトカタログから製品を追加できない問題を修正しました。
1. **[ACP2E-4682](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4682.md)**：見積`isActive`の状態を確認するストアフロントページにアクセスすると、ページが読み込まれるたびに空の見積もりレコードが作成される問題を修正します。
1. **[ACP2E-4593](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4593.md)**: マルチサイト展開のセカンダリ web サイトで、web サイトの制限用に表示されるCMS ページが正しく表示されない問題を修正しました。
1. **[ACP2E-4698](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4698.md)**: ページビルダーのテキストコンテンツで画像を再度編集すると、ポータブルメディアディレクティブを保持する代わりに絶対メディア URLを保存できる問題を修正しました。
1. **[ACP2E-4797](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4797.md)**: データベースがutf8mb4をサポートするように設定されている場合でも、管理者のWYSIWYG エディターまたはページビルダーコンテンツに4 バイトのUnicode文字を入力すると誤ってブロックされる問題を修正しました。
1. **[ACP2E-4748](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4748.md)**：報酬ポイントの有効期限が大きな報酬ポイント履歴を持つストアでゆっくりと実行され、報酬ポイントの有効期限が遅くなる問題を修正します。
1. **[ACP2E-4840](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4840.md)**: `products` GraphQL クエリで要求された数量の値がnullを返す問題を修正します。
1. **[ACP2E-4799](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4799.md)**: `requisition_lists` GraphQL クエリが、クエリ条件に一致する要件リストの合計数ではなく、現在のページの項目数のみを反映する`total_count`値を返す問題を修正しました。
1. **[ACP2E-4805](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4805.md)**：最初の販売可能な子製品がリストの後半に表示される場合、多くの子製品で設定可能な製品のチェックアウト API リクエストが大幅に遅くなる問題を修正しました。
1. **[ACP2E-4870](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4870.md)**：製品アラートのメール通知がストアビューのメール設定を無視する問題を修正します。
1. **[ACP2E-4875](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4875.md)**：管理者で大きなアドレス帳を持つ顧客アカウントを表示すると、管理者ユーザーが予期せずログアウトする問題を修正しました。
1. **[ACP2E-4894](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4894.md)**: **[!UICONTROL Asynchronous Indexing]**&#x200B;が大容量ストアで有効になっている場合に、管理注文管理グリッドに新しい注文が表示されにくくなる問題を修正します。
1. **ACP2E-4981**: ページビルダー製品カルーセルで、管理者で設定された位置を反映しない順序で製品が表示され、一致する子製品が個別に表示される場合に設定可能な製品が含まれる問題を修正しました。

左側のメニューを使用して、特定のパッチページに移動します。
