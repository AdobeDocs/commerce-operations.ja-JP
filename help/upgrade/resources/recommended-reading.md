---
title: アップグレードに関する推奨事項
description: Adobe Commerce のアップグレードの計画時に推奨ドキュメントを確認してください。
exl-id: 24ca57c0-1a68-46c4-b2fa-4a114250d0e3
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
source-git-commit: 10f9c85ddd73e1ddb8e24c709c4587ad41d3712f
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 2%
---
# アップグレード計画に関する推奨事項

このページのリソースを使用して、Adobe Commerceのアップグレードについて説明します。

<table>
  <tbody>
    <tr>
      <td><strong> リリースノートとお知らせ</strong>
        <p>製品戦略、セキュリティ、バグ修正、既知の問題など、Adobe Commerceの最新の開発状況について説明します。</p>
          <ul>
            <li><a href="https://blog.adobe.com/">Adobeブログ</a></li>
            <li><a href="https://blog.adobe.com/">Adobe Developers ブログ</a></li>
            <li><a href="https://experienceleague.adobe.com/ja/docs/commerce-knowledge-base/kb/overview">アドビ ヘルプセンター</a></li>
            <li><a href="https://www.adobe.com/trust/security/bulletins-and-advisories.html">Adobe セキュリティ情報</a></li>
            <li><a href="https://developer.adobe.com/commerce/">Adobe Developer サイト上のAdobe Commerce</a></li>
            <li><a href="https://experienceleague.adobe.com/docs/commerce-operations/release/notes/overview.html?lang=ja">Adobe Commerce オンクラウドまたはオンプレミスのリリースノート</a></li>
            <li><a href="https://solutionpartners.adobe.com/solution-partners.html">ソリューションパートナーポータル</a></li>
          </ul>
        </td>
      <td><strong> ツール </strong>
        <p>Adobe Commerceの検索や使用が容易になるように設計されたツールを参照します。</p>
          <ul>
            <li><a href="https://experienceleague.adobe.com/ja/docs/commerce-learn/tutorials/extensibility/backend-development/upgrade/uct-phpstorm">互換性ツール PhpStorm プラグインのアップグレード </a> （ビデオ）</li>
            <li><a href="../upgrade-compatibility-tool/overview.md">互換性のアップグレード ツール</a></li>
            <li><a href="https://magentocommeng.slack.com/archives/C019Y143U9F">#UpgradeCompatibilityTool Slack channel</a></li>
            <li><a href="../../tools/quality-patches-tool/usage.md">品質パッチツール</a></li>
          </ul>
      </td>
    </tr>
    <tr>
      <td><strong> カレンダーとポリシー</strong>
        <p>Adobe Commerceのリリースとポリシーに関する詳細を確認します。</p>
          <ul>
            <li><a href="https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-eos-policy-faq">Adobe Commerce ソフトウェアのサポート終了に関するFAQ</a></li>
            <li><a href="https://developer.adobe.com/commerce/marketplace/guides/sellers/compatibility/requirements">Commerce Marketplace ポリシー</a></li>
            <li><a href="https://experienceleague.adobe.com/ja/docs/commerce-knowledge-base/kb/faq/adobe-commerce-release-strategy-lifecycle-policy">新しいAdobe Commerce リリース戦略、更新されたライフサイクルポリシー、および拡張サポートに関するFAQ</a></li>
            <li><a href="https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf">ライフサイクルポリシー</a></li>
            <li><a href="../../release/schedule.md">リリーススケジュール</a></li>
            <li><a href="../../release/versioning-policy.md">リリースタイプ</a></li>
          </ul>
        </td>
      <td><strong>機能と独立したサービス </strong>
        <p>Adobe Commerceの拡張機能として利用できる革新的なCommerceサービスについて解説します。</p>
          <ul>
            <li><a href="https://commercemarketplace.adobe.com//">Commerce Marketplace</a></li>
            <li><a href="https://commercemarketplace.adobe.com//magento-live-search.html">ライブサーチ</a></li>
            <li><a href="https://commercemarketplace.adobe.com//magento-payment-services.html">決済サービス</a></li>
            <li><a href="https://commercemarketplace.adobe.com//magento-product-recommendations.html">商品レコメンデーション</a></li>
          </ul>
      </td>
    </tr>
    <tr>
      <td><strong> リソースのアップグレード </strong>
        <p>ストアフロントを安全に保ち、効率的に運営する。 Adobeの豊富なテクニカルドキュメントを確認して、Adobe Commerceのアップグレードに備えましょう。</p>
          <ul>
            <li><a href="recommended-upgrade-paths.md">推奨されるアップグレードパス</a></li>
            <li><a href="https://experienceleague.adobe.com/ja/docs/commerce-learn/tutorials/extensibility/backend-development/upgrade/2-4-upgrade-workshop">2.4 テクニカルアップグレードワークショップの録画</a></li>
            <li><a href="https://experienceleague.adobe.com/ja/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-the-latest-magento-commerce-pre-release">プリリリースへのアクセス</a></li>
            <li><a href="../../release/beta.md">Beta リリースの概要</a></li>
            <li><a href="https://developer.adobe.com/commerce/contributor/guides/code-contributions/backward-compatibility-policy">後方互換性のない開発</a></li>
            <li><a href="https://developer.adobe.com/commerce/php/development/backward-incompatible-changes/">後方互換性のない変更</a></li>
            <li><a href="../../implementation-playbook/best-practices/maintenance/upgrade-checklist.md">アップグレードプランのチェックリスト</a></li>
            <li><a href="../prepare/best-practices.md">アップグレードのベストプラクティス</a></li>
            <li><a href="../../release/product-availability.md">ソフトウェアの可用性</a></li>
          </ul>
      </td>
      <td><strong> ストアフロント体験</strong>
        <p>顧客にユニークな体験を提供するために利用できる、最新のストアフロントテクノロジーについて学びましょう。</p>
          <ul>
            <li><a href="https://developer.adobe.com/commerce/pwa-studio">PWA Studio</a></li>
            <li><a href="https://developer.adobe.com/commerce/pwa-studio/guides/upgrading-versions/">PWA Studioのアップグレード</a></li>
          </ul>
      </td>
    </tr>
  </tbody>
</table>
