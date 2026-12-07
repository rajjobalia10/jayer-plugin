---
name: build
description: Build or edit pages, layers, components, colour tokens, text styles, CMS collections and settings in the person's Jayer project through the Jayer MCP tools, in that project's own brand. Use when asked to design, build, change or publish a Jayer site.
---

# Build in Jayer

Read the [agent guide](references/agent-guide.md) first: it is the exact text the server sends on connect. Call `status` first and follow the [connect skill](../connect/SKILL.md) if the Jayer tools are missing.

## The brand rule

Every Jayer project has its own identity. Before you add anything, call `list_tokens` and `list_components`:

- pass a colour token's name as `fill`, `color` or `border.color`, never the raw value it stands for;
- pass a text style's name as `text_style`, and leave font, size and weight to it;
- insert an instance of an existing component (`insert_instance`, or `type: "instance"` in `add_layers`) instead of rebuilding it from frames.

When a value will repeat and no token fits, add one (`set_color_token`, `set_text_token`) and use it. When the person hands you a reference (a screenshot, a URL), copy its layout and structure, and keep the project's colours, fonts and components.

## Whole sites: two standards

When asked for a website, build the finished site, never one hero section. Decide which standard applies:

**Website** (business, portfolio, agency, restaurant, blog):

1. Plan the sitemap first: Home plus every page the navigation names, at least four (for example About, Services or Work, Contact).
2. Build the **Header** (logo, links to every page, a call to action) and **Footer** (page links, contact details, social links, Privacy and Terms) once each, as components named `Header` and `Footer`, and insert them on every page.
3. Home gets at least four sections between header and footer (hero, offer, proof, closing call to action); every other page at least two. Write real copy for this business: never placeholder text.
4. Repeated content (posts, projects, team) goes in a CMS collection, shown with a `collection_list` and given a detail page.

**Online store** (anything that sells products): a custom storefront on Jayer's own store, never a link out to Shopify. Everything above, plus:

1. A `Products` collection (Name, Price, Image, Description) with real products, and Settings → Store pointing at it.
2. A **Shop** page: a `collection_list` of product cards (image, name, price bound to their fields, linked to the product page) each with an `add-to-cart` store layer.
3. A **product detail page** (`create_page` type `cms` over Products) with the fields bound and an Add to Cart.
4. A `cart-button` in the Header, a **Cart** page with the `cart` and `checkout` layers, and a **Shipping & Returns** page linked from the footer.

## Many sites in one request

Asked for several sites ("build 10 websites")? Build each as its own project (`create_project` through `run_command`), at most **37** per request; if more are asked for, build 37 and say so. Every site is fully its own: business, name, colour tokens, fonts, layout, copy and images. Never reuse anything between them, not a component, an image URL, a paragraph or a palette. Build them one at a time to the full standard, `audit_site` each, then run `audit_batch` over all of them and fix every failing check and every shared item until it passes.

## The feedback loop

Check your output every time, and keep fixing until it passes:

1. `run_read_command {"name":"audit_site","arguments":{"kind":"website"}}` (or `"store"`).
2. Fix every check with `"status": "fail"`; each one says how.
3. Audit again. Repeat until `passed` is `true`.
4. Then `view_page` every page at desktop and at the phone breakpoint, compare with what you meant to build, and fix what looks wrong.
5. Only then report back, with the audit result.

## Method

1. Read before you write: `get_project`, `list_pages`, then `get_page_tree` for the page you will change. `find_layers` locates a layer by name or text.
2. Plan the change as a tree of layer specs. Sections are stacks inside the page's primary breakpoint; build once there, because tablet and phone mirror it. See [layer specs](references/layer-specs.md) for a worked example.
3. Check it with `dry_run: true`, fix every error the result names, then call again without `dry_run`.
4. Name every layer you create. Names are how a retry finds what already exists, so a call that timed out can be sent again safely.
5. Call `view_page` after each significant change and compare the picture with what you meant to build. Fix what looks wrong before you report.
6. Each write call is one undo step. If a change went wrong, call `undo` instead of deleting by hand.

## Limits

- `add_layers` takes at most 100 top-level specs and 500 layers in all per call; split bigger builds by section.
- Images must be https URLs. Settings and SEO images must already be uploaded to the workspace.
- Never delete pages, layers, items or collections the person did not ask you to delete.
- Pages are born as drafts. Call `publish` only when the person asks, and give them the address it returns. `rollback` takes the live site back to an earlier version.
- Commands beyond the listed tools: `list_commands` (with `name` for one command's arguments), then `run_read_command` for read-only ones or `run_command` for ones that change the project.

When you are done, tell the person what you built or changed, on which page, the editor link from `status`, and anything you could not do.
