# Mage2Expert Infinite Scroll – Hyvä Compatibility

Makes [Mage2Expert Infinite Scroll](https://magentoexpert.co.in/extensions/infinite-scroll.html) work on stores that use the
[Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features and admin settings. This module only replaces its
Luma (RequireJS / jQuery) storefront code with a Hyvä version built on Alpine.js and Tailwind CSS, so no
RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Infinite Scroll](https://magentoexpert.co.in/extensions/infinite-scroll.html) (`mage2expert/module-infinite-scroll`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-infinite-scroll
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Infinite Scroll**:

- Scroll modes: Auto, Manual ("Load More" button), Auto then Manual, Auto every X pages
- Loading delay, loader icon (spinner, ring, dots, bar) and loader colour
- "Load More" text and end-of-catalog message
- Dot navigation with its size, border and colours
- The address bar follows the page being viewed, and opening a `?p=N` link loads pages 1 to N
- The "Items 1-12 of 13" count updates as more products load
- Category pages, quick search and advanced search results
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

The module registers with Hyvä's compatibility module fallback, so on Hyvä themes its
`infinite_scroll.phtml` is used instead of the base module's template. Luma themes keep using the base
module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
