# MageSuite_SeoMetaRobots

## Overview

- Module: `MageSuite_SeoMetaRobots`
- Namespace: `MageSuite\SeoMetaRobots`
- Package: `creativestyle/magesuite-seo-meta-robots`
- GitLab repo: `magesuite/seo-meta-robots`
- Project: reusable MageSuite module
- Depends on (none declared in `etc/module.xml`, see Known inaccuracies):
  - `Magento_Catalog`, `Magento_Eav`: `meta_robots` product/category attributes, filterable attribute lookup
  - `Magento_Cms`: `cms_page.meta_robots` column and form field
  - `Magento_Sitemap`: item provider plugins
- Admin config: MageSuite tab, section `seo`, group `robots_meta_tags`
- ACL: `MageSuite_SeoMetaRobots::configuration`
- Config reader: `Helper/Configuration.php`

## Summary

Controls the `<meta name="robots">` tag on the storefront through a sorted chain of resolvers: admin URL rules, noindex URL parameters, customer-specific pages (checkout, customer account, wishlist, ...), search results, per-entity `meta_robots` values on products, categories and CMS pages, filtered category pages and category pagination. It adds the `meta_robots` attribute to products and categories and a `meta_robots` column to CMS pages, and removes NOINDEX entities from the XML sitemap.

## Features

### 1. Resolver chain and tag injection

- Entry: `Observer/InjectMetaRobotsTag.php` on `layout_generate_blocks_before` (`etc/frontend/events.xml`); `Service/RobotsTagGenerator.php`; `Model/ResolversPool.php` with resolvers in `etc/di.xml` (global)
- Logic:
  - resolvers run by `sort_order`; the first one returning a known value (1–4, `Model/Config/Source/Attribute/RobotsMetaTag.php`) wins; none → `INDEX,FOLLOW`
  - order: customer-specific pages (4), noindex URL params (5), URL rules (10), CMS page (20), product (20), filtered category (25), category pagination (30), category attribute (40), action (50), controller (60), module (70)
  - runs only when a page layout is set, so pages without layout (AJAX/JSON) are skipped
- Gotchas:
  - always calls `setRobots()`, so Magento's `design/search_engine_robots/default_robots` is overridden on every frontend page
  - magesuite-seo-link-masking (sequences this module) has its own observer on the same event that runs later and forces `NOINDEX,FOLLOW` when a masked filter is selected
  - equal sort orders (CMS page/product, 20) keep di.xml order only by `usort` behaviour; they never apply to the same action anyway
  - new resolvers: implement `Model/Resolver/RobotsTagResolverInterface.php`, return `null` to pass

### 2. Admin URL rules (RK-2189)

- Entry: `Model/Resolver/Url.php`, `Service/UrlMatcher.php`
- Config: `seo/robots_meta_tags/urls` (textarea, no default), one `EXPRESSION;TAG` per line
- Logic:
  - matched with `fnmatch()` against the request URI without leading `/`, query string included; first matching line wins
  - tag is case-insensitive, must be one of `INDEX_FOLLOW`, `INDEX_NOFOLLOW`, `NOINDEX_FOLLOW`, `NOINDEX_NOFOLLOW`; unknown tag → rule ignored
- Gotchas:
  - `fnmatch()` errors (URI over 4096 chars caused 500s) are caught and treated as no match

### 3. Noindex URL parameters

- Entry: `Model/Resolver/UrlContainsNoIndexParams.php`
- Config: `seo/robots_meta_tags/noindex_url_params`, default `SID,___store`
- Logic:
  - GET requests only; any listed param present → `NOINDEX,NOFOLLOW`
- Gotchas:
  - read at default scope only, although the field is shown at website/store level

### 4. Customer-specific pages (IPET-2189)

- Why: checkout and account pages must not be indexed (also CLS impact); robots.txt blocking was removed so crawlers can see the noindex
- Entry: `Model/Resolver/NoIndexCustomerSpecificPages.php`; `modules` and `controllers` lists in `etc/di.xml`
- Config: `seo/robots_meta_tags/noindex_customer_specific_pages`, default `1`
- Logic:
  - front names `checkout`, `customer`, `newsletter`, `pwanotifications`, `sales`, `wishlist`, `backinstock` and controller `review_customer` → `NOINDEX,NOFOLLOW`
  - extend the lists via di.xml in other modules
- Gotchas:
  - the admin comment says `NOINDEX,FOLLOW` and mentions only checkout/customer; the code returns `NOINDEX,NOFOLLOW` for the whole list
  - independent of the flag, `Model/Resolver/Module.php` (`customer`, `catalogsearch`), `Controller.php` (`customer_account`) and `Action.php` (`customer_account_login`) return `NOINDEX,NOFOLLOW` from di.xml

### 5. Search results (MGS-5676)

- Entry: `catalogsearch` item of `Model/Resolver/Module.php` in `etc/di.xml`
- Logic:
  - all `catalogsearch` pages get `NOINDEX,NOFOLLOW`, unless a resolver with lower sort order (e.g. a URL rule) answers first

### 6. Per-entity `meta_robots` (IPET-3026)

- Entry: `Model/Resolver/Product.php` (`catalog_product_view`), `Category.php` (`catalog_category_view`), `CmsPage.php` (`cms_index_index`, `cms_page_view`, `cms_noroute_index`)
- DB: EAV attribute `meta_robots` (int, store scope, group "Search Engine Optimization") on product and category (`Setup/UpgradeData.php`, scope fixed by `Setup/Patch/Data/ChangeScopeForMetaRobotsAttribute.php`); `cms_page.meta_robots` (`etc/db_schema.xml`, also legacy `Setup/UpgradeSchema.php`)
- Logic:
  - admin field via `view/adminhtml/ui_component/category_form.xml` and `cms_page_form.xml`; product field comes from the attribute group
  - empty value → resolver passes
- Gotchas:
  - `CmsPage` reads the shared `\Magento\Cms\Model\Page` instance that Magento's CMS page helper loads; it works only because that instance is the same singleton
  - `cms_noroute_index` lets the 404 CMS page carry `NOINDEX,NOFOLLOW` (IPET-3026)

### 7. Filtered category pages (P2G-2641, P2G-2761)

- Why: parameter URLs of filtered categories wasted crawl budget
- Entry: `Model/Resolver/Category/DoNotFollowFilteredCategory.php`
- Config: `seo/robots_meta_tags/filtered_category_robots` (`Model/Config/Source/FilteredCategoryRobots.php`: 0 default, 4 NOINDEX,NOFOLLOW, 3 NOINDEX,FOLLOW), default `default` (cast to 0)
- Logic:
  - on `catalog_category_view`, if any request param name is a filterable product attribute code → configured value
  - `Setup/Patch/Data/MigrateFilteredCategoryRobots.php` copies the old yes/no `noindex_nofollow_for_filtered_category = 1` to `4`; the old path stays in `core_config_data`
- Gotchas:
  - read at default scope only, although the field is shown at website/store level
  - runs before the category attribute resolver, so it overrides a category's own `meta_robots`

### 8. Category pagination (LP-2196)

- Entry: `Model/Resolver/Category/IndexOnlyOnFirstPageOfCategory.php`
- Config: `seo/robots_meta_tags/index_only_on_first_page_of_category`, default `0`
- Logic:
  - page `p` > 1: only INDEX is switched to NOINDEX, the category's FOLLOW/NOFOLLOW is kept; no category value → `NOINDEX,FOLLOW`
  - first page returns the category's own value (or passes)

### 9. Sitemap exclusion

- Entry: `afterGetItems` plugins on `Magento\Sitemap\Model\ItemProvider\Category` (sortOrder 1), `\Product`, `\CmsPage` (no sortOrder), `etc/di.xml` global; `Plugin/Sitemap/Model/ItemProvider/*`
- Logic:
  - items whose `meta_robots` is `NOINDEX,FOLLOW` or `NOINDEX,NOFOLLOW` are removed (despite the "NotIndexedNotFollowed" class names)
  - product/category values read per store with store 0 fallback, via SQL in `Model/ResourceModel/*/Collection.php` using the link field (Adobe Commerce safe)
- Gotchas:
  - only the entity attribute counts; URL rules, filtered/pagination and module resolvers do not affect the sitemap

## Known inaccuracies

- `etc/module.xml` has no `<sequence>`, though the module uses `Magento_Catalog`, `Magento_Cms`, `Magento_Eav`, `Magento_Sitemap`
- `etc/db_schema.xml` adds `cms_page.meta_robots`, but there is no `etc/db_schema_whitelist.json`; the column is also added by legacy `Setup/UpgradeSchema.php`
- `changelog.xml` stops at 1.2.2; later features (IPET-3026, P2G-2641, P2G-2761, MGS-5676, RK-2189) are not listed
- Admin comment of `noindex_customer_specific_pages` says `NOINDEX,FOLLOW`, code sets `NOINDEX,NOFOLLOW`
- `ChangeScopeForMetaRobotsAttribute` returns early without `endSetup()` when an attribute is missing
- `MigrateFilteredCategoryRobots` uses `insertOnDuplicate()`

## Tests

- `Test/Unit/`: `UrlMatcher`, `Url` resolver, `ResolversPool` sorting, `RobotsTagGenerator` fallback
- `Test/Integration/Model/Resolver/`: product, category, CMS, customer-specific pages, noindex URL params, filtered category, category pagination
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-seo-meta-robots/Test/` (run as in `mgs-cli`)
- Integration tests still use `@magentoDataFixture` annotations
- Not covered: the observer itself, sitemap plugins, `Module`/`Controller`/`Action` resolvers (search results), data patches
