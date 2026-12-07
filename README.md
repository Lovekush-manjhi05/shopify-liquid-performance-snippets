# Shopify OS 2.0 Liquid Performance Snippets (Zero App Bloat)

Production-ready Shopify Online Store 2.0 Liquid snippets built to replace heavy third-party apps that hurt mobile Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS).

Built by **[LW Era](https://lwera.com/)** — [Shopify Store Design & Development](https://lwera.com/services/shopify-store-design-development/).

## Included Snippets

1. **`snippets/zero-cls-image.liquid`**
   - Outputs explicit intrinsic `width`/`height` attributes, responsive `srcset` (`widths`), and `fetchpriority="high"` + `loading="eager"` for hero LCP media without shifting layout.
2. **`snippets/native-metaobject-swatches.liquid`**
   - Renders clean beauty shade selectors and apparel color swatches directly from native Shopify **Metaobjects / Category Metafields** (`value.swatch.color` & `value.swatch.image`)—eliminating 150KB+ third-party swatch script payloads.

## Related Engineering Resources
- [Beauty, Fashion & Luxury Shopify Architecture](https://lwera.com/solutions/beauty-fashion-shopify/)
- [Shopify Speed Optimization & Core Web Vitals Guide](https://lwera.com/blog/shopify-speed-optimization/)
- [Shopify CRO Checklist (2027)](https://lwera.com/blog/shopify-cro-checklist/)
- [Estimate Your Shopify Theme or Speed Refactor](https://lwera.com/pricing/estimate/)

## License
MIT License — LW Era ([lwera.com](https://lwera.com/))
