---
title: 概要：[!DNL Quality Patches Tool] （QPT） v1.1.87
description: このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.87で利用可能なパッチによって修正された問題について詳しく説明します。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 3cb863f133cbdccd30a7db873c9aa2d159e6ffcb
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# 概要：[!DNL Quality Patches Tool] （QPT） v1.1.87

このサブセクションでは、[!DNL Quality Patches Tool] （QPT） v1.1.87で利用可能なパッチによって修正された問題について詳しく説明します。

QPT v1.1.87には、次のパッチが含まれています。

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)**:Adobe Commerce 2.4.9へのアップグレード後、従来の[!DNL Redis]、[!DNL Valkey]、ファイル、およびL1/L2 キャッシュ設定が機能しなくなる問題を修正します。
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**：高度なレポート用の大規模なデータセットの書き出しが失敗する問題を修正します。
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**：構成が変更されていない場合でも、デプロイメント中に[!DNL Customer Grid] インデクサーが無効になり、不要な完全なインデックス再作成がトリガーされる問題を修正します。
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**：特定のストアビューの製品を、権限が制限された管理者ユーザーとして保存すると、そのステータスが&#x200B;**[!UICONTROL Global]** スコープで設定されていて変更されていなかったにもかかわらず、製品を無効にできる問題を修正しました。
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**：共有カタログを使用している顧客、特に大規模な商品カタログまたは多くの共有カタログの割り当てを持つ店舗で、カートへの商品の追加が遅くなる問題を修正します。
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**：同じデータベーステーブルのサブスクリプションに対する同時更新が、データベースのデッドロックまたは&#x200B;*トリガーが既に存在する* エラーで失敗する可能性がある問題を修正します。
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**：税率を作成または編集する際にPHP 8.5非推奨エラーが表示される問題を修正します。
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**: APIを介して部分的な顧客アカウントを更新すると、これらの属性がリクエストに含まれていない場合でも、顧客属性がデフォルト値でリセットされる問題を修正しました。
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**：更新がアカウントフィールドのみを変更する場合でも、お客様の保存されたアドレス数が増えると、`updateCustomerV2` GraphQLの変異が応答に時間がかかる問題を修正しました。
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**：顧客セグメントに一致するゲスト訪問者が不要な&#x200B;**[!UICONTROL Full Page Cache]**&#x200B;の断片化を引き起こす問題を修正します。
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**：変数を含む電子メールテンプレートをプレビューするとエラーが発生する問題を修正します。
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**: URL キーの変更後の古いストアビューのURL パス、URL キーを&#x200B;**[!UICONTROL Use Default Value]**&#x200B;にリセットする際の不正なURL パス更新、URLの再書き込みが多いストア内のカテゴリを移動する際のエラー、移動されたカテゴリとそのサブカテゴリのURL パス再計算の欠落など、カテゴリ URL管理に関する問題を修正しました。
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)**：親カテゴリの[!UICONTROL URL Key]をストアビューのデフォルト値に戻すと、サブカテゴリに固有のURL キーが上書きされない限り、すべてのストアビューで使用される値に一致する場合でも、サブカテゴリのURL パスが上書きされる問題を修正しました。
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)**：会社に割り当てられていない顧客のアカウント情報を保存すると、B2B web サイト上の顧客のアクティブなアクセス トークンが予期せず取り消される問題を修正します。
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**: **[!UICONTROL Display Product Prices in Catalog]**&#x200B;と&#x200B;**[!UICONTROL Display Shipping Amount]**&#x200B;の両方が`Including Tax`に設定されている場合に、GraphQLの商品価格が税金なしで返される問題を修正します。
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**：共有カタログを更新すると、カテゴリ権限が同時に処理されるときにロックの待機タイムアウトが発生する問題を修正します。
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**：同時注文処理中に&#x200B;**[!UICONTROL Manage Stock]**&#x200B;が無効になっている場合に、顧客が製品のチェックアウトを完了できない問題を修正します。
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)**：交渉可能な見積もりに対して、**[!UICONTROL Order Summary]**&#x200B;で交渉済みの$0.00の配送金額ではなく、チェックアウトによって元の配送料が表示される問題を修正します。
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)**: **[!UICONTROL Show Telephone]**&#x200B;が&#x200B;*オプション*&#x200B;に設定されている場合でも、GraphQLがカートに請求先住所または配送先住所を設定するリクエストを電話番号を省略すると拒否する問題を修正しました。
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**：必要な変更ログテーブルが見つからないというエラーが発生して、**[!UICONTROL Update on Save]**&#x200B;から&#x200B;**[!UICONTROL Update by Schedule]**&#x200B;へのインデクサーの切り替えに失敗する問題を修正します。
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)**: `X-Adobe-Company` ヘッダーがリクエストに含まれている場合、`updateCustomerV2` GraphQLの突然変異がデフォルト以外のweb サイトのお客様のカスタム属性値を保存しない問題を修正しました。
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**：多くのお客様セグメントと、お客様セグメントに基づくカート価格ルールの割引が多い店舗で、GraphQLのカート操作が遅く応答し、対象となる商品がカートに追加されたりカートから削除されたりすると更新されない問題を修正します。
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**: `persistent_clear_expired` cron ジョブの実行時に、期限切れの永続的な引用符がクリアされない問題を修正します。
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**: ストアビューに対してプロダクト属性が明示的に空の場合に、カタログ価格ルールによって製品の価格がゼロに減少する問題を修正します。
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)**: ルールの優先順位が同じである場合に、設定可能な製品バリエーションで、一致するすべてのカタログ価格ルールの割引を受け取ることができない問題を修正します。
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**：注文処理中にエラーが発生した場合に、一部の在庫予約がクリアされない問題を修正します。
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**：現在のweb サイトに割り当てられていない製品を引き続きカートに追加して購入できる問題を修正します。

左側のメニューを使用して、特定のパッチページに移動します。
