---
title: 概要：[!DNL Quality Patches Tool] （QPT） v1.1.86
description: このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.86で利用可能なパッチによって修正された問題について詳しく説明します。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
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
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# 概要：[!DNL Quality Patches Tool] （QPT） v1.1.86

このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.86で利用可能なパッチによって修正された問題について詳しく説明します。

QPT v1.1.86には、次のパッチが含まれています。

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**：管理者で注文を作成する際にページを更新すると、同じSKUが複数回追加される問題を修正しました。
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**：多くの権限を持つカテゴリの&#x200B;**[!UICONTROL Category Permissions]**&#x200B;を表示または編集すると、ブラウザーが応答しなくなる問題を修正しました。
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**：管理者でRMAを表示または保存すると、**[!UICONTROL Action Logs]** レポートにRMA番号が表示されない問題を修正します。
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)**: **[!UICONTROL Catalog Price Scope]**&#x200B;が&#x200B;**[!UICONTROL Website]**&#x200B;に設定されている場合に、バンドル製品の[!DNL GraphQL]件のクエリで、web サイト固有の価格ではなくグローバルバンドルオプション価格が返される問題を修正しました。
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)**: `MAGENTO_DC_*`環境変数が設定されている場合にページの読み込みが大幅に遅くなる問題を修正します。
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**：買い物客の買い物かごに既に利用可能な全数量が含まれている場合に、在庫の利用不可メッセージが商品ページに常に表示されない問題を修正します。
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**: カテゴリ マーチャンダイジング ルールが、複数の値のいずれかに一致する条件とAND条件を組み合わせることができない問題を修正します。
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**：企業の共有カタログからバンドルに含まれる製品を削除すると、バンドル製品がショッピングカートに残り、カートとチェックアウト時にエラーが発生する問題を修正します。
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**: **[!UICONTROL Translations]** キャッシュが無効になっている場合、[!DNL Page Builder] プレビューがレンダリングされない問題を修正します。
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**：別のWeb サイトの顧客が管理者ユーザーと同じIDを持つ場合、特定のWeb サイトに制限された管理者ユーザーが顧客を削除できない問題を修正します。
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**: Google Tag Managerを通じてGoogle Analytics 4に送信されたe コマースイベントがUniversal Analytics フォーマットを使用し、複数のチェックアウトイベントを省略する問題を修正します。
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**: カテゴリ ツリー内のカテゴリを移動すると、「カテゴリの移動エラーがありました」というエラーが表示される問題を修正します。また、ストアでURLの書き換えが多い場合に完了するのに数分かかります。
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**: EAV タイプと属性のキャッシュが無効になっている場合に、特定のREST API リクエストが無限ループに入る問題を修正しました。
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**: **[!UICONTROL In-Store Delivery]**&#x200B;から別の配信方法に切り替えても、関連付けられているストア アドレスがカートからクリアされない問題を修正します。
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)**：顧客がリストを開いたときに、キャッシュがクリアされるまで、購買リストに追加された製品が表示されない問題を修正します。
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)**：多くのストアと顧客グループを含むインストールで&#x200B;**[!UICONTROL Quick Order]**&#x200B;が有効になっている場合、**[!UICONTROL Catalog Product Permissions]** インデクサーが大幅に長くなる問題を修正します。
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**: PHP 8.5で&#x200B;**[!UICONTROL Add Product]** ページを開くときに&#x200B;**[!UICONTROL Edit Product Status]**&#x200B;権限のない管理者ユーザーが&#x200B;*nullを配列オフセット*&#x200B;の非推奨エラーとして表示する問題を修正しました。
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**：最初の注文で同じ住所を使用して配送および請求を行う新規登録のお客様が、次回のチェックアウト時に、その住所が2回表示される問題を修正しました。
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)**: **[!UICONTROL Enable Frontend Resize]**&#x200B;が&#x200B;**[!UICONTROL No]**&#x200B;に設定されている場合に設定可能な製品の作成が失敗する問題を修正します。
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**: **[!UICONTROL Category Permissions]**&#x200B;が有効になっている間にサインインする際にエラーが発生する問題を修正します。
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**：製品のインポート処理で多数の製品インポート操作が作成された場合にエラー&#x200B;*警告：未定義の配列キー「apply_to」*&#x200B;がスローされる問題を修正します。
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)**：同じプロセスで&#x200B;**[!UICONTROL Inventory]** インデクサーの後に実行すると、並列製品価格のインデックス再作成がエラー`Fail in child process`で失敗する問題を修正します。
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)**: カート価格ルールへの表示専用アクセス権を持つ管理者ユーザーがクーポンコードを生成または削除できる問題を修正しました。
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)**: **[!UICONTROL is not]**&#x200B;演算子を使用し、1つ以上の値を持つ&#x200B;**[!UICONTROL Total Number of Orders]**&#x200B;条件で顧客セグメントを更新すると、エラー&#x200B;*不明な演算子が指定された*&#x200B;で失敗する問題を修正します。
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**：顧客が同じ注文に対して重複した注文確認メールを受信する問題を修正します。

左側のメニューを使用して、特定のパッチページに移動します。
