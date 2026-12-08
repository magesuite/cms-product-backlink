# MageSuite_CmsProductBacklink

## Overview

- Module: `MageSuite_CmsProductBacklink`
- Namespace: `MageSuite\CmsProductBacklink`
- Package: `creativestyle/magesuite-cms-product-backlink`
- GitLab repo: `magesuite/cms-product-backlink`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_ContentConstructorFrontend` (not declared): `Service\CmsPageRenderer` builds component blocks both to find products on pages and to render the `cms-teaser` on the PDP; the teaser itself maps pages through `MageSuite\CmsTagManager\Service\Mapper\CmsPageDataMapper`
  - `Magento_Cms`, `Magento_Catalog` (not declared): pages, product EAV attribute
  - `MageSuite_Frontend`, `Smile_ElasticsuiteCatalog`: declared in `module.xml`, but no class of this module uses them
- Admin config: MageSuite tab, section `cms_product_backlink`
- ACL: `MageSuite_CmsProductBacklink::config_cms_product_backlink`
- Config reader: `Helper/Configuration.php`

## Summary

Shows on the product page a "CMS Pages" section with teasers of the content constructor CMS pages whose product grid or product carousel components contain that product. The page-to-product mapping is precomputed into the store-scoped product attribute `cms_pages_ids` by a nightly cron, the `cms:backlink:refresh` CLI command and, optionally, on saving a CMS page in the admin.

## Features

### 1. Backlink index in `cms_pages_ids`

- Entry: `Service/BacklinkAttributeUpdater.php::execute($storeId, $pageId = null)`, called by:
  - `Cron/BacklinkRefresh.php`, job `cms_product_backlink_refresh`, `0 3 * * *` (`etc/crontab.xml`), all stores, only when `is_enabled`
  - `Console/Command/BacklinkRefresh.php`, `cms:backlink:refresh [store_id]` (`CommandList` in `etc/di.xml`), ignores `is_enabled`
  - `Observer/RefreshBacklinkOnSaveEvent.php`, `cms_page_save_after` in `etc/adminhtml/events.xml`, only that page, all stores
- Config: `cms_product_backlink/general/is_enabled` (default `0`), `update_backlink_on_page_save` (`1`), `excluded_pages` (`home,no-route,enable-cookies`, page identifiers)
- DB: product attribute `cms_pages_ids` (varchar, store scope, invisible, `used_in_product_listing`), created by legacy `Setup/InstallData.php`; value is a JSON array of page IDs
- Logic:
  - full run: clears the attribute on every product of the store, then rebuilds from all active, non-excluded pages of the store
  - single page: removes that page ID from all products, then merges it back into the products it now contains
  - products are found by rendering-free component blocks: `product-carousel` / `product-grid` components from `content_constructor_content` → `getComponent()` → `getIdentities()` → `cat_p_<id>` tags (`Helper/Data.php`)
  - writes with `$product->getResource()->saveAttribute()` per product
- Gotchas:
  - the observer skips new pages (`isObjectNew()` is still true after save); they appear after the next cron run
  - `Helper/Configuration.php` caches the whole config group on first read, so in one process (cron loop over stores) `is_enabled` and `excluded_pages` of the first store apply to all stores
  - `saveAttribute()` cleans no cache, and the PDP block has no identities; a cached product page may show the old list until its cache is cleaned
  - the save observer loops over all products with the attribute, per store; slow on big catalogs, and it runs inside the admin save request
  - MGS-5074 / MGS-5753: calling `toHtml()` on component blocks during the admin page save broke saving pages with product grids; keep `getComponent()` there

### 2. "CMS Pages" section on the PDP

- Entry: `view/frontend/layout/catalog_product_view.xml`, block `Block/Backlink.php` + `backlink.phtml` in `product.info.details` (`detailed_info` group, sort_order 120)
- Logic:
  - nothing renders when disabled or the attribute is empty
  - renders a content constructor `cms-teaser` component with `ids` = the page IDs, `limit` 1000, mix class `cs-image-teaser--backlink`, layout arguments from the layout XML `data` argument

## Known inaccuracies

- `etc/module.xml` sequences `MageSuite_Frontend` and `Smile_ElasticsuiteCatalog` (unused) but not `MageSuite_ContentConstructorFrontend`, `Magento_Cms`, `Magento_Catalog`
- `DataProviders/ProductsAndPagesProvider.php` still uses `json_decode()`

## Tests

- `Test/Unit/Helper/DataTest.php`: ID helpers
- `Test/Integration/`: `BacklinkAttributeUpdater` (full and single-page update/removal), `ProductsAndPagesProvider`, `PagesRepository`, `ProductsRepository`, `Block/Backlink`, `Helper/Configuration`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-cms-product-backlink/Test/` (run as in `mgs-cli`)
- Not covered: cron, CLI command, save observer
