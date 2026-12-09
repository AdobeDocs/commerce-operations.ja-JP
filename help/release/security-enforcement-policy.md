---
title: Commerce環境を保護するために必要なアクションと期限
description: 期限、必要なアクション、リスクなど、Cloud版およびソフトウェアの依存関係でサポートされていないAdobe Commerceのセキュリティを適用する方法について説明します。
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
badgePaas: label="Cloud 2.4.4上のAdobe Commerce - 2.4.9のみ" type="Informative" url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Cloud バージョン 2.4.4 ～ 2.4.9のAdobe Commerceにのみ適用されます"
nudge: true
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '2185'
ht-degree: 0%
---

# Commerce環境を保護するために必要なアクションと期限

>[!NOTE]
>
> **Adobe Commerce バージョン 2.4.4 ～ 2.4.9を実行しているAdobe Commerce on Cloud （PaaS）環境**&#x200B;に適用されます。

サイバーセキュリティを取り巻く状況は根本的に変化しており、企業が導入する防御的メカニズムは急速に進化する必要があります。 セキュリティは、e コマースビジネスにとって非常に重要です。オンライン取引では、機密性の高い個人データとビジネスデータを扱う必要があり、侵害が発生した場合に財務リスクやID リスクに晒す必要があります。 PaaS e コマース環境では、アプリケーション層の依存関係、サードパーティ製ソフトウェアとの統合、デプロイメントパイプラインのセキュリティとメンテナンスについて、お客様が責任を負う共通の責任モデルが用意されています。

Adobeでは、進化するリスクに対処し、Adobe Commerce on Cloudのお客様を最高のセキュリティ基準に設定することを保証することに引き続き取り組んでいます。 次の項目を含みます。

1. 毎月のセキュリティパッチリリースと分離された重大なセキュリティ修正により、重大な脆弱性に対する迅速かつ予測可能な保護を実現します

2. Commerce向けクラウドパッチ パッケージを使用すると、Adobeのパッチとホットフィックスを確実に提供し、クラウド環境との統合を向上させ、重要な問題を迅速に解決できます

3. ライフサイクルの適用ポリシー

4. 必要に応じて、サイクル外のホットフィックス

5. 長期サポート付きの年間パッチリリース


Adobeは、お客様のセキュリティを維持するために必要な手順を実行します。Adobe Commerce on Cloudの共通責任モデルでは、お客様が常にサポート対象バージョンのAdobe Commerce on Cloudおよびサードパーティのソフトウェアを使用し、アプリケーションパッチを適用し、サードパーティの拡張機能を監査し、カスタムコードを保護する必要があります。 ベンダーサポートを終了したソフトウェアには、セキュリティパッチが適用されなくなり、ソフトウェアのセキュリティ問題は未解決のままになります。サポートされていないソフトウェアでe コマースストアフロントを実行し続けると、セキュリティリスクが増大します。

このページでは、Adobe Commerce on Cloud （バージョン 2.4.4～2.4.9）を利用しているすべてのお客様が、e コマース環境を安全に保つために必要なアクションの概要と、セキュリティ要件が満たされない場合に想定される措置について説明します。

## 安全でコンプライアンスを維持するために必要なアクション

コマース環境を安全に保ち、リスクを軽減するには、Adobe Commerce on Cloud （バージョン 2.4.4から2.4.9）をご利用のお客様は、次の要件を満たす必要があります。

1. サポートされているすべてのサードパーティソフトウェアの依存関係のバージョン（PHP、MariaDB、Elasticsearch、OpenSearch、Redis、RabbitMQ）

1. Adobe Commerce on Cloudの安全なサポート対象。 完全にサポートされているバージョンには、2.4.8、2.4.9、または利用可能な最新リリースが含まれています。 [&#x200B; ライフサイクルポリシー](/help/release/lifecycle-policy.md)のドキュメントを参照してください。

Adobe Commerce on Cloud環境を保護するためにアクションを実行する必要があるかどうかを確認するには、次のガイドラインに従います。 以下の表1に記載されている期限までにセキュリティ要件を満たさない環境では、ストアフロントがオンラインのままである間、管理者アクセスが一時停止されている可能性があります。また、ストアフロントをオフラインにしてインバウンドトラフィックが停止している可能性もあります。 期限の遵守について懸念がある場合は、できるだけ早くアカウントチームまたは[Adobe サポート &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket)にお問い合わせください。

>[!NOTE]
>
> このガイダンスは、[!DNL Adobe Commerce as a Cloud Service] （SaaS）環境またはAdobe Commerce オンプレミスのデプロイメントには適用されません。

**表1: セキュリティ要件と期限**

| Adobe Commerce Cloud版 | サポートされているサードパーティ製ソフトウェアの依存関係へのアップグレード | 最新のAdobe Commerce on Cloud バージョンにアップグレードするか、[!DNL Adobe Commerce as a Cloud Service]に移行します |
| --- | --- | --- |
| 2.4.4または2.4.5 | 2026年10月30日までに必要です。 | 2027年6月1日までに必要 |
| 2.4.6または2.4.7 | ソフトウェアによっては、2026年10月30日（PT）または2027年5月31日（PT）までに必要となります。 | 2028年6月1日までに必要 |
| 2.4.8または2.4.9 | ソフトウェアによっては、2026年10月30日（PT）または2027年5月31日（PT）までに必要となります。 | 現時点では必要ありません |

## 環境を保護するための詳細な手順

Commerce管理者に次の手順を実行してもらいます。

### アクション 1: サードパーティ製ソフトウェアの依存関係を確認してアップグレードする

ご使用の環境で、PHP、MariaDB、Elasticsearch、OpenSearch、Redis、RabbitMQなどのサードパーティソフトウェアの依存関係をベンダーサポートで実行していることを確認してください。 そうでない場合は、ソフトウェア依存関係をサポートされているバージョンにアップグレードします。

#### 手順1：サードパーティソフトウェアの依存関係のバージョンを確認する

1. [Cloud Console](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/start/cloud-console)にログインすると、すべてのCloud プロジェクトを表示できます。
2. 関連するプロジェクトを開き、確認する環境を選択します。
3. 「Containers」タブを開くと、選択した環境で現在使用されているすべてのサービスのリストが表示されます。
4. 各サービスリンクをクリックして、環境で現在実行中の正確なバージョンを確認します。
詳しくは、[Configure Services](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/configure/service/services-yaml)の手順を参照してください。

サポートされていないソフトウェアの依存関係はすべて、以下の表2で共有されているタイムラインで概説されているバージョンにアップグレードする必要があります。

**表2：必要な依存関係のアップグレード**

| 依存関係 | バージョン | にアップグレードする必要があります | 期限 |
| --- | --- | --- | --- |
| PHP | 8.1以前 | 8.2以上 | 2027年5月31日（PT） |
| MariaDB/Galera | 10.5以下 | 10.6以上 | 2026年10月30日（PT） |
| MariaDB/Galera | 10.5より大きく10.11より小さい | 10.11以上 | 2027年5月31日（PT） |
| Elasticsearch | 任意のバージョン | OpenSearch: バージョン 2.19 （2.4.4および2.4.5のお客様向け）。 2.4.6以降のお客様のバージョン 3。 | 2026年10月30日（PT） |
| OpenSearch | 1.x | 2.4.4および2.4.5のお客様向けのバージョン 2.19。 2.4.6以降のお客様のバージョン 3。 | 2027年5月31日（PT） |
| Redis | 5以下 | Valkey バージョン 8以降 | 2027年5月31日（PT） |
| RabbitMQ | 3.9以前 | バージョン 3.13以降 | 2026年10月30日（PT） |
| RabbitMQ | 3.9より大きく3.13より小さい | 4.3以上 | 2027年5月31日（PT） |

#### 手順2：サードパーティのソフトウェア依存アップグレードの準備

Adobeを使用すると、これらのソフトウェアの依存関係を直接アップグレードできます。

* **開始：** アップグレードが必要な環境と関連する依存関係を一覧表示する[&#x200B; サポートチケット &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)を開きます。 Adobeが作業をスケジュールできるように、少なくとも施行日の30日前にチケットを開きます。

* **ダウンタイム：** Adobeは、スケジュールを設定するときに、想定されるウィンドウを確定します。

* **テスト：**&#x200B;実稼動以外の環境を実稼動前にアップグレードして検証します。 チェックアウト、検索、カート、その他のカスタム統合を検証します。 要件はすべての環境に適用されるので、実稼動環境ではなく、すべての環境をアップグレードすることを計画してください。

* **互換性：**&#x200B;これらの変更のほとんどは、同じソフトウェア内のバージョンのアップグレードであり、リスクは低くなります。 以下の変更は、注意を払う必要があります。

  * **ElasticsearchからOpenSearch**&#x200B;および&#x200B;**RedisからValkey**&#x200B;への移行は、バージョンのアップグレードではなく、別のソフトウェアへの移行です。 元のサービスを参照するカスタムコード、拡張機能、設定を更新する必要がある場合があります。
  * **PHP 8.1から8.2**&#x200B;にアップグレードすると、カスタムコードとサードパーティの拡張機能で非推奨機能が表示される場合があります。

サードパーティの拡張機能を使用している場合は、現在のリリースがターゲットバージョンをサポートしていることをベンダーに確認します。 ソリューションインテグレーターと連携する場合は、その人と一緒に計画や検証に参加させます。

### アクション 2: Adobe Commerce on Cloud バージョンを確認し、サポートされているバージョンにアップグレードする

#### 手順1:Adobe Commerce on Cloud バージョンと必要な操作を確認する

1. Adobe Commerce管理パネルにログインします。

   現在のバージョンは、管理者ページの右下隅に表示されます。

1. 管理パネルにバージョンが表示されない場合は、Adobe Commerce [&#x200B; コマンドラインツール &#x200B;](../configuration/cli/config-cli.md)を使用して、次のコマンドを実行してバージョンを確認します。

   ```shell
   bin/magento --version
   ```

次の表で、Adobe Commerce バージョンに必要なアクションを確認します。

**表3: Cloud版Adobe Commerceのアップグレード要件**

| Adobe Commerce on Cloudの現在のバージョン | 必要なアクション | 期限 |
| --- |--- |--- |
| バージョン 2.4.4または2.4.5 | Cloud バージョン 2.4.9 （または最新バージョン）でAdobe Commerceにアップグレードするか、[!DNL Adobe Commerce as a Cloud Service]に移行します。理由：バージョン 2.4.4および2.4.5では、2027年5月31日まで、コアアプリケーションに対する限定的な個別セキュリティパッチのみが提供されます。 <br>これには、品質の修正、アプリケーション依存関係（PHPなど）の互換性サポート、プラットフォーム依存関係の更新は含まれません。 Adobeの[&#x200B; ライフサイクルポリシー](/help/release/lifecycle-policy.md)を参照してください。 | 2027年6月1日（PT） |
| バージョン 2.4.6または2.4.7 | Cloud バージョン 2.4.9 （または最新バージョン）でAdobe Commerceにアップグレードするか、[!DNL Adobe Commerce as a Cloud Service]に移行します。理由：バージョン 2.4.6は、2027年8月31日（PT）まで延長サポートを受け、2028年5月31日（PT）までコアアプリケーションのセキュリティのみの – p パッチを受け取ります。 <br>バージョン 2.4.7は、2027年5月31日（PT）まで標準サポートを受け、2028年5月31日（PT）まで拡張サポートを受けます。 Adobeの[&#x200B; ライフサイクルポリシー](/help/release/lifecycle-policy.md)を参照してください。 | 2028年6月1日（PT） |
| バージョン 2.4.8または2.4.9 | Adobe Commerce Cloud版のアップグレードアクションは必要ありません。 アクション 1のサードパーティ製ソフトウェアの依存関係の期限は引き続き適用されます。<br>理由：期限が設定されていません。 | 影響しない |

#### 手順2：アップグレードまたは移行パスの決定

Adobe Commerce Cloud版をアップグレードする必要がある場合は、次の2つのオプションがあります。

1. サポートされているAdobe Commerce Cloud版へのアップグレード
1. [!DNL Adobe Commerce as a Cloud Service]への移行（SaaS）

次の表は、オプションを比較し、最適なパスを決定するのに役立ちます。

**表4: Adobe Commerce on Cloudと[!DNL Adobe Commerce as a Cloud Service]**&#x200B;の比較

| | Adobe Commerce Cloud版バージョン 2.4.9 | [!DNL Adobe Commerce as a Cloud Service] |
|---|---|---|
| **概要** | 完全なセキュリティ範囲、品質修正、プラットフォーム依存関係のアップデートを含む最新のAdobe Commerce リリース。 | 継続的なイノベーションのために構築され、アップグレードのオーバーヘッドを排除できる、Adobeのフルマネージドコマースプラットフォーム。 [学習を増やす](https://experienceleague.adobe.com/ja/docs/commerce/cloud-service/overview)。 |
| **お客様に最適** | 今後も独自のインフラストラクチャ、アップグレード、パッチを管理する必要があります。 | アップグレードサイクルを大幅に短縮し、総所有コストを削減しながら、Adobeの最新の機能を追加の作業なしで自動的に入手できます。 |
| **主なメリット** | 既存の設定を維持しながら、セキュリティ要件を満たします。 | 高速でエッジ配信のストアフロント、拡張性の高いカタログ、ネイティブのデジタルアセット管理、組み込みの生成AIなど、Adobeが管理するインフラストラクチャ上に構築されています。 |

## 期限までに何も行動を起こさなかったらどうなるか。

Adobeは、サポート対象バージョンのサードパーティソフトウェアの導入、最新バージョンのAdobe Commerce on Cloudへのアップグレード、またはAdobe Commerce as a Cloud Serviceへの移行を行うために必要な手順を実行する際に、お客様をサポートすることを引き続き保証します。  期限の遵守に関して懸念があり、短い延長が必要な場合は、できるだけ早くアカウントチームまたは[Adobe サポート &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket)にお問い合わせください。

上記の実施日までにセキュリティ要件を満たさない環境がある場合、Adobeは、Adobe Commerce プラットフォームおよびお客様のセキュリティを維持するための適切な措置を講じることを余儀なくされます。 これには、影響を受ける環境上のすべてのユーザーに対するAdobe Commerce管理者へのアクセスの一時停止、ストアフロントがオンラインのままであること、および/または影響を受けるインフラストラクチャへのトラフィックの一時停止が含まれます。これにより、Commerce ストアフロントがオフラインになります。

トラフィックの停止後もコンプライアンスを遵守していない環境が続く場合、Adobeはクラウドサービスを終了し、廃止プロセスを開始する可能性があります。 廃止の結果、ホストされているコマース環境内のすべてのデータとアセット（すべてのインスタンス、環境、ブランチを含む）が完全に削除され、復元できなくなります。

## アップグレードや移行に役立つリソース

**Cloud バージョン 2.4.9でAdobe Commerceにアップグレードする場合：**

* **アップグレード互換性レポート：** Adobeには、更新が必要なモジュールやファイル、重大な問題の数など、Adobe Commerce バージョン 2.4.9へのアップグレードに必要な内容を正確に特定するための詳細なレポートが用意されています。 アップグレード互換性レポートの生成方法について詳しくは、[&#x200B; サイト全体の分析ツール &#x200B;](/help/tools/site-wide-analysis-tool/access.md)のドキュメントを参照してください。

* **ソフトウェア依存関係のアップグレード：** ソフトウェア依存関係を直接アップグレードできないので、[&#x200B; サポートチケット &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)をAdobeで開いて、アップグレードを処理してください。 詳しくは、[&#x200B; サービスの設定](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/configure/service/services-yaml)を参照してください。

**[!DNL Adobe Commerce as a Cloud Service]への移行を選択した場合：**

Adobeには、[!DNL Adobe Commerce as a Cloud Service]への移行にかかるコストと時間を削減するツールが用意されています。 無料でご利用いただけます。 これらのツールは、移行にのみ適用されます。 Adobe Commerce on Cloud バージョンのアップグレードには使用されません。 移行パスとフェーズを含む完全な移行ガイドについては、[移行の概要](https://experienceleague.adobe.com/ja/docs/commerce/cloud-service/migration/overview)を参照してください。

* **移行評価：** カスタマイズの移行複雑さを評価します。 [移行評価ツールの概要](https://experienceleague.adobe.com/ja/docs/commerce/cloud-service/migration/migration-tools/assessment)を参照してください。

* **データ移行：** [一括および増分データ移行ツール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce/cloud-service/migration/migration-tools/bulk-data/migration-tool)は、データを新しい[!DNL Adobe Commerce as a Cloud Service]環境に移動します。 アクセスについては、[Adobe サポート &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket)にお問い合わせください。

* **AIを活用した移行と開発ツール：** Edge Delivery Servicesを搭載したAdobe Developer App BuilderとCommerce Storefrontは、ストアフロントの近代化と拡張機能の再プラットフォーム化を加速するのに役立ちます。

ご不明な点がある場合は、アカウントチームにお問い合わせいただくか、[&#x200B; サポートサービス &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide?lang=en#submit-ticket)にお問い合わせください。

>[!MORELIKETHIS]
>
>* [&#x200B; ライフサイクルポリシー](lifecycle-policy.md)
>* [責任セキュリティと運用モデルの共有](../security-and-compliance/shared-responsibility.md)
