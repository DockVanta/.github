<p align="center">
  <a href="https://dockvanta.com/">
    <img src="https://dockvanta.com/assets/img/og/og-developers.png" alt="DockVanta Developer API & Webhooks Portal" width="760" />
  </a>
</p>

<h1 align="center">DockVanta — Cloud Warehouse Management &amp; Fulfillment</h1>

<p align="center">
  Official open-source SDKs, storefront &amp; marketplace connectors, ERP &amp; accounting bridges, and automation integrations for the
  <a href="https://dockvanta.com/"><strong>DockVanta WMS</strong></a> Public API v1.<br />
  <a href="https://dockvanta.com/">Website</a> ·
  <a href="https://dockvanta.com/developers/">Developer Docs</a> ·
  <a href="https://dockvanta.com/integrations/">All Integrations</a> ·
  <a href="https://dockvanta.com/trust/">Security &amp; Trust</a> ·
  <a href="mailto:support@dockvanta.com">support@dockvanta.com</a>
</p>

---

## Why DockVanta

- **Real-Time Multi-Warehouse Inventory:** Live available, on-hand, and allocated quantities across bins, pallets, lots, and FEFO expiry batches (`GET /api/v1/availability`, auto-batched in `<= 50`-SKU requests).
- **Idempotent Order &amp; Fulfillment Routing:** Push sales orders with `X-Dockvanta-Idempotency-Key` protection (`POST /api/v1/orders`) and sync shipments, carrier tracking, and returns back to your storefront, marketplace, or ERP.
- **Signed Inbound Webhooks:** Constant-time `HMAC-SHA256` verification (`X-Dockvanta-Signature: v1=...`) paired with a 300-second `X-Dockvanta-Timestamp` replay-defense window.
- **Zero-Bloat SDKs &amp; Rate-Limit Resilience:** Built-in `429 Retry-After` backoff, minimal or zero runtime dependencies, and strict secret masking across all platforms.

---

## Open-Source SDKs &amp; Integrations (4 SDKs + 16 Platform Connectors)

| Repository | Platform / Purpose | Live Docs &amp; Guide | License | Install |
| --- | --- | --- | --- | --- |
| [`DockVanta/dockvanta-js`](https://github.com/DockVanta/dockvanta-js) | TypeScript &amp; Node.js 18+ SDK | [Developer Docs](https://dockvanta.com/developers/) | `MIT` | `npm install @dockvanta/sdk` |
| [`DockVanta/dockvanta-python`](https://github.com/DockVanta/dockvanta-python) | Python 3.10+ Sync &amp; Async SDK | [Developer Docs](https://dockvanta.com/developers/) | `MIT` | `pip install dockvanta` |
| [`DockVanta/dockvanta-php`](https://github.com/DockVanta/dockvanta-php) | PHP 8.1+ SDK &amp; Webhook Verifier | [Developer Docs](https://dockvanta.com/developers/) | `MIT` | `composer require dockvanta/php-sdk` |
| [`DockVanta/dockvanta-dotnet`](https://github.com/DockVanta/dockvanta-dotnet) | .NET 8 Client SDK (`DockVanta.Client`) | [Developer Docs](https://dockvanta.com/developers/) | `MIT` | `dotnet add package DockVanta.Client` |
| [`DockVanta/dockvanta-shopify`](https://github.com/DockVanta/dockvanta-shopify) | Shopify Admin &amp; Fulfillment Connector + CLI | [Shopify Integration](https://dockvanta.com/integrations/shopify/) | `MIT` | `npm install @dockvanta/shopify` |
| [`DockVanta/magento2-connect`](https://github.com/DockVanta/magento2-connect) | Adobe Commerce / Magento 2 Module | [Magento 2 Integration](https://dockvanta.com/integrations/magento-2/) | `OSL-3.0` | `composer require dockvanta/magento2-connect` |
| [`DockVanta/dockvanta-connect-wp`](https://github.com/DockVanta/dockvanta-connect-wp) | WordPress / WooCommerce HPOS Plugin | [WooCommerce Integration](https://dockvanta.com/integrations/woocommerce/) | `GPL-2.0-or-later` | `composer require dockvanta/dockvanta-connect-wp` |
| [`DockVanta/dockvanta-bigcommerce`](https://github.com/DockVanta/dockvanta-bigcommerce) | BigCommerce Orders, Inventory &amp; Shipments Connector | [BigCommerce Integration](https://dockvanta.com/integrations/bigcommerce/) | `MIT` | `npm install @dockvanta/bigcommerce` |
| [`DockVanta/dockvanta-amazon-spapi`](https://github.com/DockVanta/dockvanta-amazon-spapi) | Amazon Selling Partner API (SP-API) Connector | [Amazon Integration](https://dockvanta.com/integrations/amazon/) | `MIT` | `npm install @dockvanta/amazon-spapi` |
| [`DockVanta/dockvanta-ebay`](https://github.com/DockVanta/dockvanta-ebay) | eBay Fulfillment &amp; Inventory API Connector | [eBay Integration](https://dockvanta.com/integrations/ebay/) | `MIT` | `npm install @dockvanta/ebay` |
| [`DockVanta/dockvanta-quickbooks`](https://github.com/DockVanta/dockvanta-quickbooks) | QuickBooks Online (OAuth/REST) &amp; Desktop (IIF/QBXML/CSV) | [QuickBooks Integration](https://dockvanta.com/integrations/quickbooks/) | `MIT` | `npm install @dockvanta/quickbooks` |
| [`DockVanta/dockvanta-sage`](https://github.com/DockVanta/dockvanta-sage) | Sage Business Cloud, Intacct XML &amp; Sage 50/100 Bridge CSV | [Sage Integration](https://dockvanta.com/integrations/sage/) | `MIT` | `npm install @dockvanta/sage` |
| [`DockVanta/dockvanta-xero-netsuite`](https://github.com/DockVanta/dockvanta-xero-netsuite) | Xero Accounting &amp; Oracle NetSuite (REST / SuiteTalk) | [Xero &amp; NetSuite Integration](https://dockvanta.com/integrations/xero-and-netsuite/) | `MIT` | `npm install @dockvanta/xero-netsuite` |
| [`DockVanta/dockvanta-odoo`](https://github.com/DockVanta/dockvanta-odoo) | Odoo 17 &amp; 18 Connector (`dockvanta_connector`) | [Odoo Integration](https://dockvanta.com/integrations/odoo/) | `LGPL-3.0` | Copy `dockvanta_connector/` to Odoo `addons_path` |
| [`DockVanta/n8n-nodes-dockvanta`](https://github.com/DockVanta/n8n-nodes-dockvanta) | n8n Community Nodes &amp; Trigger | [n8n Integration](https://dockvanta.com/integrations/n8n/) | `MIT` | `npm install n8n-nodes-dockvanta` |
| [`DockVanta/dockvanta-zapier`](https://github.com/DockVanta/dockvanta-zapier) | Zapier CLI Integration &amp; REST Hooks | [Zapier Integration](https://dockvanta.com/integrations/zapier/) | `MIT` | `zapier push` (or install **DockVanta** in Zapier) |
| [`DockVanta/dockvanta-make`](https://github.com/DockVanta/dockvanta-make) | Make.com Custom App &amp; IML Spec | [Make Integration](https://dockvanta.com/integrations/make/) | `MIT` | Import Custom App spec from `dockvanta-make` |
| [`DockVanta/dockvanta-pipedream`](https://github.com/DockVanta/dockvanta-pipedream) | Pipedream App, Sources &amp; Actions | [Pipedream Integration](https://dockvanta.com/integrations/pipedream/) | `MIT` | Deploy `components/dockvanta` via Pipedream CLI |
| [`DockVanta/warehouse-sync-action`](https://github.com/DockVanta/warehouse-sync-action) | GitHub Action (Stock Gate &amp; Order Sync) | [GitHub Actions Integration](https://dockvanta.com/integrations/github-actions/) | `MIT` | `uses: dockvanta/warehouse-sync-action@v1` |
| [`DockVanta/dockvanta-google-sheets`](https://github.com/DockVanta/dockvanta-google-sheets) | Google Sheets Add-on (Non-CASA OAuth) | [Google Sheets Integration](https://dockvanta.com/integrations/google-sheets/) | `MIT` | `clasp push` / Google Workspace Marketplace |

---

## Resources &amp; Support

- **API Reference &amp; Webhooks:** [https://dockvanta.com/developers/](https://dockvanta.com/developers/)
- **All Integrations:** [https://dockvanta.com/integrations/](https://dockvanta.com/integrations/)
- **Security &amp; Trust:** [https://dockvanta.com/trust/](https://dockvanta.com/trust/)
- **Privacy Policy:** [https://dockvanta.com/privacy/](https://dockvanta.com/privacy/)
- **Terms of Service:** [https://dockvanta.com/terms/](https://dockvanta.com/terms/)
- **Contact &amp; Support:** [https://dockvanta.com/contact/](https://dockvanta.com/contact/) · [support@dockvanta.com](mailto:support@dockvanta.com)
