# Layer specs

`add_layers` takes a tree of layer specs. Each spec has a `type` (`frame`, `stack`, `grid`, `text`, `image`, `instance`, `collection_list` or `store`) and the style fields its type uses; `children` holds more specs. A stack's children flow; give `x` and `y` only for free placement. Sizes are px, `"fill"`, `"fit"`, a percentage, `"100vh"` or `"100vw"`.

This call adds a pricing section to the Home page. It names the project's own tokens, `Surface` and `Accent`, and its text styles, `Heading 2` and `Body`; use the names `list_tokens` returns for the project you are in. It is a dry run, so it only checks the change; send it again with `"dry_run": false` to save it.

```json
{
  "name": "add_layers",
  "arguments": {
    "page": "Home",
    "dry_run": true,
    "layers": [
      {
        "type": "stack",
        "name": "Pricing",
        "width": "fill",
        "padding": [80, 40],
        "gap": 40,
        "align": "center",
        "fill": "Surface",
        "children": [
          { "type": "text", "name": "Pricing title", "text": "Simple pricing", "text_style": "Heading 2" },
          {
            "type": "stack",
            "name": "Plans",
            "direction": "horizontal",
            "width": "fill",
            "gap": 20,
            "children": [
              {
                "type": "stack",
                "name": "Plan Basic",
                "width": "fill",
                "padding": 30,
                "gap": 10,
                "radius": 20,
                "border": { "width": 1, "color": "Accent" },
                "children": [
                  { "type": "text", "name": "Plan Basic name", "text": "Basic", "text_style": "Body" },
                  { "type": "text", "name": "Plan Basic price", "text": "$5 / month", "text_style": "Heading 2" }
                ]
              },
              {
                "type": "stack",
                "name": "Plan Pro",
                "width": "fill",
                "padding": 30,
                "gap": 10,
                "radius": 20,
                "fill": "Accent",
                "children": [
                  { "type": "text", "name": "Plan Pro name", "text": "Pro", "text_style": "Body" },
                  { "type": "text", "name": "Plan Pro price", "text": "$12 / month", "text_style": "Heading 2" }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

A token or text style the project doesn't have is refused, and the error lists the real ones, so the next call can use them. Nothing is saved until every spec is valid.

## CMS lists, bindings and the store

Three more spec types and one more field make pages that read the CMS:

- **`collection_list`** repeats its **first** child once per item of `collection` (a name or id from `list_collections`). An optional **second** child shows when there are no items. It takes `limit`, `sort` (`{"field": "Price", "direction": "asc"}`, or a list of them; `"Created"` and `"Updated"` sort by date) and the layout fields of a stack or grid (`"layout": "grid"` with `columns`). A list placed inside another item whose collection has a reference field into this one lists that field's items, as the editor does.
- **`bind`** on any layer shows a field of the item in scope: the nearest enclosing list's item, or, on a CMS page (`create_page` with type `cms`), the page's item. `"text"` takes a text, slug, formatted text, number, date or option field (`"currency": "USD"` shows a number as money); `"image"` fills an image layer or frame from an image or color field; `"link": "item"` links the layer to the item's CMS page, and a link field's name links it to that field's URL. Layers keep their own text and image as the value shown where there is no item.
- **`store`** makes a store layer: `"store"` is `add-to-cart`, `cart-button`, `cart` or `checkout`; `label` is its text (typography fields style the label, the others the button); `open_cart` (add-to-cart only, default true) opens the cart drawer. An add-to-cart buys the item it renders for, so it goes inside a product list's template or on the product page.

The store sells the live items of one collection. Pick it once with `update_settings` and `"store_collection": "Products"` (owners only); it needs a Name, a Price number field and an Image.

A product grid on the Shop page: four columns of the `Products` collection, cheapest first, each card linking to the product's page, with its image, name, price and an Add to Cart button.

```json
{
  "name": "add_layers",
  "arguments": {
    "page": "Shop",
    "dry_run": true,
    "layers": [
      {
        "type": "collection_list",
        "name": "Product grid",
        "collection": "Products",
        "sort": { "field": "Price", "direction": "asc" },
        "limit": 12,
        "layout": "grid",
        "columns": 4,
        "gap": 24,
        "width": "fill",
        "children": [
          {
            "type": "stack",
            "name": "Product card",
            "gap": 12,
            "bind": { "link": "item" },
            "children": [
              { "type": "image", "name": "Product image", "width": "fill", "height": 240, "radius": 12, "bind": { "image": "Image" } },
              { "type": "text", "name": "Product name", "text": "Product name", "text_style": "Body", "bind": { "text": "Name" } },
              { "type": "text", "name": "Product price", "text": "$0", "text_style": "Body", "bind": { "text": "Price", "currency": "USD" } },
              { "type": "store", "name": "Add to cart", "store": "add-to-cart", "label": "Add to cart", "fill": "Accent", "width": "fill" }
            ]
          },
          { "type": "text", "name": "No products", "text": "New products are coming soon.", "text_style": "Body" }
        ]
      },
      { "type": "store", "name": "Cart", "store": "cart-button", "label": "Cart" }
    ]
  }
}
```

A CMS detail page: the `Product` page made with `create_page` (type `cms`, collection `Products`) shows one product per URL (`/products/:slug`). Its layers bind to the page's own item, with no list around them.

```json
{
  "name": "add_layers",
  "arguments": {
    "page": "Product",
    "dry_run": true,
    "layers": [
      {
        "type": "stack",
        "name": "Product detail",
        "direction": "horizontal",
        "width": "fill",
        "padding": [80, 40],
        "gap": 40,
        "children": [
          { "type": "image", "name": "Photo", "width": "fill", "height": 480, "radius": 16, "bind": { "image": "Image" } },
          {
            "type": "stack",
            "name": "Details",
            "width": "fill",
            "gap": 16,
            "children": [
              { "type": "text", "name": "Title", "text": "Product name", "text_style": "Heading 2", "bind": { "text": "Name" } },
              { "type": "text", "name": "Price", "text": "$0", "text_style": "Body", "bind": { "text": "Price", "currency": "USD" } },
              { "type": "text", "name": "Description", "text": "About this product", "text_style": "Body", "bind": { "text": "Content" } },
              { "type": "store", "name": "Buy", "store": "add-to-cart", "label": "Add to cart", "open_cart": true }
            ]
          }
        ]
      }
    ]
  }
}
```

An unknown collection or field is refused, and the error lists the real ones. So is a `bind` with no item in scope, and an add-to-cart outside a list or CMS page.
