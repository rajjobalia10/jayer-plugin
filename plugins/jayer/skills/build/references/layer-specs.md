# Layer specs

`add_layers` takes a tree of layer specs. Each spec has a `type` (`frame`, `stack`, `grid`, `text`, `image` or `instance`) and the style fields its type uses; `children` holds more specs. A stack's children flow; give `x` and `y` only for free placement. Sizes are px, `"fill"`, `"fit"`, a percentage, `"100vh"` or `"100vw"`.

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
