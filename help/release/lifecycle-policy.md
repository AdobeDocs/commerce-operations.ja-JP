---
title: ソフトウェアライフサイクルポリシー
description: 各リリースラインのサポート終了日を含む、Adobe Commerceの標準サポート、拡張サポート、セキュリティのみの移行期間について説明します。
exl-id: 9ee4ecc8-d893-412a-a605-5a8606a1b9a9
nudge: true
last-update: 2026-12-15
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: d22c483644bb746412e7b05d2589dee4d48f2ce9
workflow-type: tm+mt
source-wordcount: '1589'
ht-degree: 0%
---

# Adobe Commerce ライフサイクルポリシー

Adobe Commerce ライフサイクルポリシーを合理化し、お客様のミッションクリティカルなニーズをサポートするために、Adobeでは、各バージョンの一般提供（GA）日から3年間の標準サポートウィンドウを提供し、この期間に品質修正をリリースします。 各リリースのソフトウェアサポート終了の日付と詳細については、[&#x200B; サポート終了日](#end-of-support-dates)の表を参照してください。

Adobeでは、Adobe Commerceのサポート期間が3年間または延長されている間にサポート終了に達する可能性があるサードパーティサービスおよびソフトウェアの依存関係（PHPやMySQLなど）に対するセキュリティおよび品質修正は提供されません。 テストおよびサポートされているサードパーティ製テクノロジーの完全な一覧については、[必要システム構成](../installation/system-requirements.md)を参照してください。

## 標準サポート

一般提供（GA）日からの標準の3年間のサポート期間。 標準サポートには、品質修正、セキュリティパッチ、Adobe Commerceのオンコールサポートが含まれています。

- **品質修正** – お客様は、[Adobe Commerce サポート &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)またはセルフサービス [[!DNL Quality Patches Tool]](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=ja)を通じて、品質修正にアクセスできます。

- **セキュリティ修正** - Adobeは、3年間のサポート期間に対して、累積[&#x200B; セキュリティパッチ &#x200B;](versioning-policy.md#security-patch-release)によるセキュリティ修正を提供します。 Common Vulnerability Scoring System （CVSS）スコアが高い重大な脆弱性に対しては、Adobeはオプションの[個別の重大なセキュリティ修正](versioning-policy.md#isolated-critical-security-fix)もリリースします。

- **ホットフィックス** - ゼロデイ脆弱性などの重大なセキュリティ問題については、最新のパッチまたはセキュリティパッチリリースを使用していない場合でも、Adobeは、サポートされているバージョンのすべてのユーザーに[&#x200B; ホットフィックス &#x200B;](https://support.magento.com/hc/en-us/sections/360003869892-Known-issues-patches-attached-)を提供します。 ホットフィックスは包括的なものではなく、最新のリリースにアップグレードして解決されるすべてのセキュリティ問題を解決するものではありません。

## 拡張サポート

- Adobeでは、できるだけ早くアップグレードすることをお勧めします。 ただし、アップグレードプランとビジネスニーズに合わせて柔軟に対応できるように、Adobeでは、バージョン 2.4.6および2.4.7のAdobe Commerceのお客様に追加費用なしで1年間の追加サポートを提供しています。 サポート拡張機能には、コアアプリケーションの品質およびセキュリティパッチが含まれています。 Adobeでは、この期間中、サードパーティのサービスとソフトウェアの依存関係に関するセキュリティと品質の修正を提供しません。 Adobe Commerce 2.4.4および2.4.5 バージョンの拡張サポートは、予定どおり2026年4月と8月に終了します。

>[!NOTE]
>
>Adobeでは、すべてのユーザーが安全でサポートされたプラットフォームを利用できるよう、Adobe Commerce on Cloudの強制的なバージョンアップポリシーを導入しています。 2027年6月1日（PT）以降、Adobeは、サポートされていないCommerce バージョンを実行しているCloud環境を管理しなくなり、Adobe Commerce プラットフォームとそのユーザーのセキュリティを保証するために適切な対応が必要になります。 **&#x200B;**&#x200B;これには、影響を受けるインフラストラクチャへのトラフィックの一時停止が含まれます。 その結果、コマースストアフロントがオフラインになります。 Cloudで実行する場合は、リリースラインの延長サポートの公開日[終了日](lifecycle-policy.md#end-of-support-dates)までに、サポートされているAdobe Commerce バージョンに移行するか、[!DNL Adobe Commerce as a Cloud Service]に移行する必要があります。 バージョン 2.4.4から2.4.9を使用している場合は、環境に適用される特定のアクションと期限について、[&#x200B; セキュリティとコンプライアンスに関する通知](security-enforcement-policy.md)を参照してください。

## セキュリティのみの移行期間

1回限りの期間限定の移行期間。2.4.4、2.4.5、2025年または2026年に延長サポートが終了したバージョン、および2027年8月31日に延長サポートが終了した2.4.6でのみ使用できます。 セキュリティのみの移行期間では、2.4.4および2.4.5に対しては限定的な分離セキュリティ修正のみ（品質修正なし）、2.4.6に対してはセキュリティのみの – p パッチを提供します。

Adobe Commerce 2.4.6の場合、この期間は2027年9月1日（PT）から2028年5月31日（PT）まで実行されます。 Adobeでは、引き続きセキュリティのみの`-p` パッチ（`2.4.6-p24`、`2.4.6-p25`、`2.4.6-p26`など）をリリースしますが、新しい品質修正は行われません。 Adobe Commerce サポートでは、この期間中にエスカレーションされた機能的なバグの修正は提供されません。
この期間：

- Adobeは、2.4.4および2.4.5の個別のセキュリティパッチと、2.4.6のセキュリティのみの`-p` パッチをリリースします。
- Adobeでは、Adobe Commerce サポートを通じた品質修正、[!DNL Quality Patches Tool]個のパッチ、またはエンジニアリング支援は提供されていません。
- Adobeでは、この期間中、サードパーティのサービスとソフトウェアの依存関係に関するセキュリティ修正は提供されません。
- PCI認定は保証されていません。 [PHPの提供終了とPCI認定](#php-end-of-life-and-pci-compliance)を参照してください。
- 個別のセキュリティパッチは、Magento Open Sourceではなく、Adobe Commerceのお客様のみが利用できます。

>[!IMPORTANT]
>
>セキュリティのみの移行期間は、1回限りの例外です。 公開日を超えて延長されることはありません。 セキュリティのみの期間は、長期的なサポート層ではなく、移行時間として扱います。 移行計画の作成についてサポートが必要な場合は、アカウントチームにお問い合わせください。

## サポート終了日

次の表に、Adobe Commerce on Cloud環境の新しいバージョンアップグレードの適用日を含む、各Adobe Commerce バージョンの完全なライフサイクルを示します。

{{$include /help/_includes/templated/release/end-of-support-dates.md}}

## サポートタイムライン

サポートタイムラインマップは、各Adobe Commerce リリースラインのサポート期間を四半期ごとに示します。 正確な終了日については、このトピックで前述した表を使用してください。

Adobe Commerce 2.4.6の場合、2027年第3四半期には、8月31日までの延長サポートと、9月1日のセキュリティのみの移行期間の開始が含まれます。 セキュリティのみの`-p` パッチは、2028年5月31日（PT）まで、新しい品質修正なしで継続されます。

<table style="table-layout:auto">
<thead>
  <tr>
    <th colspan="1"></th>
    <th colspan="4">2022</th>
    <th colspan="4">2023</th>
    <th colspan="4">2024</th>
    <th colspan="4">2025</th>
    <th colspan="4">2026</th>
    <th colspan="4">2027</th>
    <th colspan="4">2028</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Commerce</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
  </tr>
  <tr>
    <td>2.4.4</td>
    <td></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="5" style="background-color:#FFBF00"></td>
    <td colspan="10"></td>
  </tr>
  <tr>
    <td>2.4.5</td>
    <td colspan="2"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="4" style="background-color:#FFBF00"></td>
    <td colspan="9"></td>
  </tr>
  <tr>
    <td>2.4.6</td>
    <td colspan="4"></td>
    <td colspan="15" style="background-color:#67ac68;"></td>
    <td colspan="3" style="background-color:#ffd700;"></td>
    <td style="background-color:#ffd700;">8月31日までサポートを延長（9月1日からセキュリティのみ）</td>
    <td colspan="3" style="background-color:#FFBF00;">2028年5月31日（PT）までのセキュリティ専用 – p パッチ、新しい品質修正なし</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.7</td>
    <td colspan="9"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.8</td>
    <td colspan="13"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="2"></td>
  </tr>
</tbody>
</table>

**キー**

<table style="table-layout:auto">
 <tbody>
  <tr>
   <td style="background-color:#67ac68;"></td>
   <td>標準サポート</td>
  </tr>
  <tr>
   <td style="background-color:#ffd700;"></td>
   <td>拡張サポート</td>
  </tr>
    <tr>
   <td style="background-color:#FFBF00;"> </td>
   <td>拡張セキュリティの修正</td>
  </tr>
 </tbody>
</table>

## プラットフォームの依存関係

サポート対象のCommerce リリースを維持するには、サポート対象のプラットフォームの依存関係も必要です。 Adobeでは、Adobe Commerceのサポート期間が3年または延長されている間にサポート終了に達する可能性のある、サードパーティサービスおよびソフトウェアの依存関係（MariaDB、OpenSearch、Redis、Valkey、RabbitMQなど）に対するセキュリティおよび品質修正は提供されません。 詳しくは、[共有責任セキュリティと運用モデル &#x200B;](../security-and-compliance/shared-responsibility.md)を参照してください。

お客様は、積極的にサポートされているバージョンに対するすべてのサードパーティの依存関係とプラットフォームサービスを維持する責任があります。 テストおよびサポートされているサードパーティ製テクノロジーの完全な一覧については、[必要システム構成](../installation/system-requirements.md)を参照してください。

>[!IMPORTANT]
>
>サポートされていない依存関係バージョンを実行すると、Adobeで解決できないCloud インスタンスのセキュリティ上の脆弱性が発生する可能性があります。 このような場合、Adobeは、Adobe Commerce プラットフォームとその顧客のセキュリティを維持するための適切な措置を講じることを余儀なくされます。 これには、影響を受けるインフラストラクチャへのトラフィックの一時停止が含まれます。 その結果、コマースストアフロントがオフラインになります。
>
>トラフィックの停止後もコンプライアンスを遵守していない環境が続く場合、Adobeはクラウドサービスを終了し、廃止プロセスを開始する可能性があります。 廃止の結果、ホストされているe コマース環境内のすべてのデータとアセット（すべてのインスタンス、環境、ブランチを含む）が完全に削除され、復元できなくなります。 これらのアップグレードのスケジュール方法とプロセス全体で利用できるサポートについては、[Commerce環境を保護するために必要なアクションと期限](security-enforcement-policy.md)を参照してください。

## PHPのサポート終了とPCI認定

お客様は、お客様の環境で使用されているPHP バージョンのサポートステータスを監視する責任があります。

古いCommerceのリリースラインで使用されている以下のPHP バージョンは、PCI認定に直接的な影響を与えるか、サポート終了に達する予定です。

| PHP バージョン | サポート終了日 | 影響を受けるCommerce バージョン | PCI認定の影響 |
| ------------- | ------------------ | ---------------------------- | ------------------------ |
| PHP 8.1 | 2025年12月31日（PT） | 2.4.4、2.4.5、および2.4.6 （PHP 8.1が使用されている場合） | PCI コンプライアンスがリスクにさらされる – PHP 8.1がサポート終了の日付を過ぎると、PHPのセキュリティ脆弱性が修正を受け取らない可能性があり、PCI コンプライアンスがリスクにさらされます。 コンプライアンスステータスを評価し、アップグレードを優先する。 |
| PHP 8.2 | 2026年12月31日（PT） | 2.4.6 （PHP 8.2が使用されている場合） | PCI認定のリスクが2026年末から発生 – PCI認定を維持するため、2026年末までにアップグレードまたは移行を計画している。 |

{style="table-layout:auto"}

>[!IMPORTANT]
>
>**PCI コンプライアンス通知：** PCI コンプライアンスは、販売者が評価する責任です。 Adobeでは、影響を受けるバージョンのマーチャントは、適格なセキュリティ担当者と相談し、サポート対象のCommerce バージョンとサポート対象のPHP バージョンへの移行を優先することを強くお勧めします。 PHP サポートのタイムラインについては、[PHP サポート対象バージョン &#x200B;](https://www.php.net/supported-versions.php)および[PHP提供終了](https://www.php.net/eol.php)を参照してください。

## アップグレードと移行のオプション

サポート終了日に近づいている、またはサポート終了日を過ぎているバージョンの場合は、今すぐアクションを実行してください。 サポートされていないバージョンを維持すると、セキュリティの脆弱性、コンプライアンスの問題、サポートの損失のリスクが生じます。 Adobeには、サポートされているリリースに移行するための次のパスが用意されています。

### おすすめのパス：Adobe Commerce as a Cloud Serviceへの移行

[!DNL Adobe Commerce as a Cloud Service]は、Adobeの次世代型ホステッド コマース プラットフォームであり、Adobeの推奨される長期的な目的地は、すべてのAdobe Commerce on Cloudのお客様です。

- Adobeは、あらゆるインフラストラクチャ、パッチ適用、アップグレードを自動的に管理します。
- サポートされ、コンプライアンスを遵守したインフラストラクチャにより常に業務を進めている。
- Adobeの最新機能である、AIを活用したマーチャンダイジング、コンポーザブルストアフロントアーキテクチャ、Adobe Experience Cloudとのネイティブ統合にアクセスできます。
- 定期的なアップグレードサイクルを排除できます。

移行の評価を開始するには、Adobe アカウントチームにお問い合わせください。 詳しくは、[Adobe Commerce as a Cloud Service](https://experienceleague.adobe.com/ja/docs/commerce/cloud-service/overview)を参照してください。

### 代替パス：サポート対象のAdobe Commerce オンクラウド版またはオンプレミス リリースへのアップグレード

[!DNL Adobe Commerce as a Cloud Service]にすぐに移行できない場合は、現在サポートされている最新のAdobe Commerce Cloud版リリースにアップグレードできます。 これにより、既存のCommerce on Cloud デプロイメントモデルを維持しながら、完全にサポートされた最新のインフラストラクチャスタックに移行できます。

このパスでは、今後のアップグレードの義務がなくなるわけではありません。 Adobe Commerce on Cloud デプロイメントを使用しているお客様は、リリースラインがバージョンアップグレードの実施日に達すると、アップグレードを続行する必要があります。

<!-- Last updated from includes: 2026-09-17 14:58:18 -->
