---
title: インストールと使用
description: Adobe Commerceの高品質パッチ ツールを使用して、高品質パッチをレビュー、適用、取り消し、管理する方法について説明します。
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# インストールと使用

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) （QPT）は、AdobeおよびMagento Open Source コミュニティによって開発された品質修正の厳選されたコレクションを提供します。 QPTを使用して、Adobe CommerceまたはMagento Open Source インストールのパッチをレビュー、適用、取り消し、管理します。

QPTは、スケジュールされた製品リリース以外のマーチャント層全体に幅広い影響を与えるために選択された一連の修正を配信することで、通常のAdobe Commerce リリースサイクルを補完します。 個別のバグ修正はQPTでは利用できない場合があり、パッチの可用性はAdobe Commerceのバージョンによって異なります。 パッチが利用できない場合、必ずしもその問題がサポートされていないことを示すわけではありません。

QPTは、継続的なメンテナンスではなく、ターゲットを絞った問題解決を目的としています。 長期的な品質改善策を実施するには、サポート対象の最新バージョンのAdobe Commerceにアップグレードしてください。 QPT パッチは品質の問題に対処し、必要なセキュリティアップデートを置き換えるものではありません。 パッチを適用する前に、該当するセキュリティパッチリリースでインストールを最新の状態に保ち、[Adobe Commerce セキュリティパッチポリシー](/help/release/security-patching-policy.md)に従ってください。

QPTは、Adobe Commerceのアップグレード、セキュリティ更新手順、カスタム開発に代わるものではありません。

品質パッチツールの使用方法については、[&#x200B; テクニカルビデオ &#x200B;](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=ja)をご覧ください。

>[!INFO]
>
>Adobe Commerce プロジェクトにパッチを適用する手順については、[個別のパッチを適用](#apply-individual-patches)を参照してください。
>「[[!DNL Quality Patches Tool]: パッチの検索](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=ja)」を参照して、リリースされたパッチとサポートされているAdobe Commerce バージョンを表示します。

>[!WARNING]
>
>多数のパッチを適用すると、コードベースの複雑さが増し、将来のアップグレードが困難になる可能性があります。 可能であれば、多数の個別パッチに依存するのではなく、サポートされているAdobe Commerce リリースにアップグレードしてください。

## インストール

Adobe Commerce on cloud infrastructureの場合、`magento/quality-patches` パッケージはECE-Tools パッケージに含まれています。 オンプレミスのデプロイメントとMagento Open Sourceの場合は、パッケージをプロジェクトに追加します。

オンプレミスのデプロイメントまたはMagento Open Source プロジェクトにパッケージをインストールする前に、[[!DNL Git]](https://github.com/git-guides/install-git)または[Patch](https://man7.org/linux/man-pages/man1/patch.1.html)のいずれかをインストールしてください。 次に、`magento/quality-patches` Composer パッケージを`composer.json`に追加します。

```shell
composer require magento/quality-patches
```

## 個別のパッチを表示

Adobe Commerce版で使用可能なパッチを表示するには：

```shell
./vendor/bin/magento-patches status
```

出力例：

| Id | タイトル | タイプ | ステータス | 詳細 |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | デプロイメント中にFPCが無効になる | オプション | 未適用 | 影響を受けるコンポーネント：<br> - magento/module-page-cache |
| MCLOUD-5650 | ファイルから読み取った後でデプロイメント設定を保持する | オプション | 未適用 | 影響を受けるコンポーネント：<br> - magento/framework |
| MCLOUD-5684 | ページネーションが機能しない – product_list_limit=all | オプション | 未適用 | 影響を受けるコンポーネント：- magento/module-elasticsearch |
| MCLOUD-5837 | ロードバランサーの問題を修正 | 非推奨 | 適用 | 推奨される代替品：MC-1 <br>影響を受けるコンポーネント：- magento/framework |
| バンドル–2554 | 決済情報のバグを設定 | オプション | 未適用 | 影響を受けるコンポーネント：<br>- amzn/amazon-pay-module |
| MC-1 | 問題1の修正 | オプション | 適用 | 影響を受けるコンポーネント：<br> - magento/module-cms |
| MC-2 | 問題2の修正 | オプション | 未適用 | 影響を受けるコンポーネント：<br> - magento/module-cms |
| MC-3 | 問題3の修正 | オプション | 未適用 | 必要なパッチ：<br> - MC-2 <br>影響を受けるコンポーネント：<br>- magento/module-cms |
| MC-3-V2 | 問題3の修正を更新し、MC-3 パッチを置き換えました | オプション | 該当なし | 影響を受けるコンポーネント：<br>- magento/module-cms |

Adobe Commerce 2.3.5.

使用可能なパッチは、次によって決まります。
- インストールされているAdobe Commerceのバージョン。
- インストールされているQPT バージョン。
- パッチの互換性要件。

### パッチタイプ

| タイプ | 説明 |
|--- |--- |
| オプション | [!DNL Quality Patches Tool]および[Commerce on Cloud Infrastructure ガイド/パッチを適用](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=ja) パッケージのすべてのパッチは、Adobe Commerce インストールではオプションです。 |
| 非推奨 | 使用を推奨されなくなったパッチで、通常は代替パッチに置き換えられたものです。 パッチを適用した場合は、元に戻すことをお勧めします。 パッチを元に戻すと、ステータステーブルから削除されます。 |

### パッチステータス

| ステータス | 説明 |
|--- |--- |
| 適用 | パッチが適用されました。 |
| 未適用 | パッチが適用されていません。 |
| 該当なし | 競合のため、パッチのステータスを判断できません。 |

### パッチの詳細

| Details | 説明 |
|--- |--- |
| 影響を受けるコンポーネント | この問題の影響を受けるAdobe Commerce モジュール。 |
| 必要なパッチ | 選択したパッチが正しく機能する前に適用する必要があるパッチ。 |
| 推奨される代替品 | 非推奨パッチの推奨される代替品であるパッチ。 |

## 個別のパッチを適用 {#apply-individual-patches}

>[!WARNING]
>
>本番環境にデプロイする前に、開発環境またはステージング環境でパッチをテストします。 パッチを適用する前にバックアップを作成します。 [&#x200B; ファイルシステム、メディア、データベースのバックアップとロールバック &#x200B;](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=ja)を参照してください。

パッチを適用する前に、パッチの説明を確認して、問題が環境に影響を与えるかどうかを判断します。

単一のパッチを適用するには、次のコマンドを実行します。ここで、`ACP2E-XXXX`はステータステーブルで指定されたパッチ IDです。

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

パッチ IDをスペースで区切ることで、複数のパッチを適用することもできます。

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

パッチを適用した後、変更を検証する前にキャッシュをクリーニングします。

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>新しいAdobe Commerce バージョンにアップグレードした後、そのバージョンに含まれていないパッチを再適用します。 アップグレード後に[&#x200B; パッチを再適用するを参照してください](#re-apply-patches-after-an-upgrade)。 アップグレードする前に、Adobeでは、プロジェクトに適用されたパッチの記録を保持することをお勧めします。 このレコードは、アップグレード後に再適用する必要があるパッチを特定するのに役立ちます。

## 個々のパッチを元に戻す

>[!WARNING]
>
>実稼動にデプロイする前に、開発環境またはステージング環境でパッチのリバージョンをテストします。 パッチを元に戻す前にバックアップを作成します。 [&#x200B; ファイルシステム、メディア、データベースのバックアップとロールバック &#x200B;](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=ja)を参照してください。

1つのパッチを元に戻すには、次のコマンドを実行します。ここで、`ACP2E-XXXX`はステータステーブルで指定されたパッチ IDです。

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

複数のパッチを元に戻すには：

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

適用したすべてのパッチを元に戻すには：

```shell
./vendor/bin/magento-patches revert --all
```

パッチを元に戻したら、変更を検証する前にキャッシュをクリーニングします。

```shell
./bin/magento cache:clean
```

## QPTを更新

Adobeは、新しい個別パッチを定期的にリリースします。 新しくリリースされたパッチにアクセスするには、[!DNL Quality Patches Tool]を最新バージョンに更新します。

```shell
composer update magento/quality-patches
```

新しく使用可能なパッチを表示するには、次のコマンドを実行します。

>[!TIP]
>
>最新リリースで追加されたパッチは、テーブルの下部に表示されます。

```shell
./vendor/bin/magento-patches status
```

## アップグレード後にパッチを再適用する {#re-apply-patches-after-an-upgrade}

Adobe Commerceをアップグレードした後、アップグレードされたバージョンに含まれていないパッチを再適用します。

1. [!DNL Quality Patches Tool]を更新します。

   ```shell
   composer update magento/quality-patches
   ```

1. アップグレード前に保持した、以前に適用したパッチの記録を確認します。 [個別のパッチを適用](#apply-individual-patches)の推奨事項を参照してください。

1. まだ必要なパッチを適用します。

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   パッチを個別に適用することで、検証とトラブルシューティングが簡単になります。

1. キャッシュをクリーニングします。

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >`status` コマンドを実行すると、新しいバージョンに含まれていたパッチは、使用可能なパッチのテーブルに表示されなくなります。

## ログ

[!DNL Quality Patches Tool]は、`<Commerce_root>/var/log/patch.log` ファイル内のすべての操作を記録します。
