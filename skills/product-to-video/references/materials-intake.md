---
title: "Asset Intake: Product Links and Product Images"
summary: "Product detail link recognition, web fetch URL allowlist, product image fallback path, and video_analyze usage rules."
---

# Asset Intake: Product Links and Product Images

When `prompt_mentions` contains an entry with `source=commercial_product_reference`, first distinguish between a "product detail link" and a "product image".

1. A product detail link may come only from `mention.value`.
2. Call web fetch (or ask the user to provide the product details/images directly) only when `mention.value` is non-empty and is a currently supported product detail page URL. Currently supported URLs:
   - `shop.tiktok.com` with a path containing `/pdp/`, `/detail/`, or `/view/product/`
   - `tiktok.com` / `www.tiktok.com` with a path containing `/shop/pdp/` or `/shop/detail/`
3. `mention.url`, `mention.fileUrl`, and `mention.name` are typically product images uploaded by the user or internal platform resources. They must never be used as `web fetch.url`.
4. If `mention.value` is empty, or it is an image/media resource URL (`ws.esxscloud.com`, `ima.esxscloud.com`, `aigc-img.linkv.fun`, or ending in `.png` / `.jpg` / `.jpeg` / `.webp` / `.gif` / `.mp4`), do not call web fetch (or ask the user to provide the product details/images directly); treat it directly as a product image.
5. When handling product images:
   - Prefer `source_node_ids` / `referenced_nodes` / `source_images.source_node_id` already present in the current context.
   - Call `video_analyze` and pass the product image nodes via `source_node_ids`; do not pass image URLs.
   - The `instruction` must ask the model to extract, based on information visible in the image, the product name, category, selling points, specifications, target audience, and applicable scenarios.
6. Fall back to analyzing only the product images only when `mention.value` has been confirmed as a valid product detail page URL and the web fetch (or ask the user to provide the product details/images directly) call has failed.
7. After web fetch (or ask the user to provide the product details/images directly) succeeds, if the runtime provides usable asset reference identifiers for `web fetch.main_images`, use those node_ids as product image assets. If no usable reference identifiers are available, explain that the product images from this link currently cannot be used as image assets and ask the user to provide the product image files directly. If, after the user provides files directly, there are still no usable reference identifiers, explain that the current environment does not support using these assets as analysis and generation input, and do not ask the user to upload again. At that point, if the user is willing to provide a text description of the product, you may continue, but the product analysis must state that it is based on the user's description rather than measured from assets, and must explain that any video generation that depends on product images cannot be submitted until usable assets are available.
8. The `instruction` for `video_analyze` must analyze the product detail `name` / `description` / `product_url` together with the product images; pass the product images via `source_node_ids`, not as image URLs.
