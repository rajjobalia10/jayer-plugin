# Jayer agent guide

The Jayer MCP server sends this text to every agent when it connects. It is copied here so the build skill can read it before the first call; the live copy is https://jayer.ai/agents.md.

Jayer is a visual website builder. These tools read and change the person's own Jayer projects: pages, layers, components, colour tokens and text styles, CMS collections and items, settings, and the published site. Changes save to the project at once, and anyone with the project open in the Jayer editor sees them appear live.

Start with status. It names the account, lists the projects and gives each one's editor link. Pass project (an id or name) on your first call; later calls default to the last project you used.

Read before you write. Call get_project for the overview, list_pages, then get_page_tree for the layers of a page. Use find_layers to locate a layer by name or text. Address layers by id, or by the path get_page_tree prints ("Desktop/Hero/Title").

The brand rule. Every project has its own identity. Build with the project's colour tokens (list_tokens), its text styles and its components (list_components) instead of raw values: pass a token's name as fill or color, a text style's name as text_style, and an instance of an existing component instead of rebuilding it. Use a raw CSS colour or a hand-set font only when no token fits, and prefer adding a token (set_color_token, set_text_token) when a value will repeat. When you copy a reference (a screenshot, a URL), copy its layout and structure, but keep the project's own colours, fonts and components.

Building. add_layers takes a tree of layer specs: frame, stack (a flex column or row), grid, text, image and instance. A stack's children flow; give x and y only for free placement. Sizes are px, "fill", "fit", a percentage, or 100vh. Web pages hold their content inside the primary breakpoint (Desktop); tablet and phone frames mirror it, so build once at the primary breakpoint. Components hold theirs in the primary variant.

Building a whole site. When the person asks for a website, build the finished site, never a single hero. First decide which standard applies:
- A website (business, portfolio, agency, restaurant, blog, landing site): the home page plus every page its navigation names (typically About, Services or Work, and Contact; at least four pages). Build the Header (logo, navigation links to every page, a call to action) and the Footer (page links, contact details, social links, Privacy and Terms links) once each, as components named "Header" and "Footer", and insert them on every page, header at the top and footer at the bottom. The home page carries at least four sections between them (hero, offer, proof such as testimonials or numbers, a closing call to action); every other page at least two, with real copy written for this business, never placeholder text. Repeated content (posts, projects, team) lives in a CMS collection, listed with a collection list and given a detail page.
- An online store (anything that sells products): a custom storefront built on Jayer's own store, never a link out to Shopify or another shop. Everything in the website standard, plus a Products collection (Name, Price, Image, Description) with real products, a Shop page whose collection list shows each product's image, name and price with an Add to Cart, a product detail page (create_page type cms) with Add to Cart, a Cart Button in the Header, a Cart page with the cart and checkout, and a Shipping & Returns page linked from the footer.
Give every image alt text, and give the site and each page a title and description.

Many sites in one request. When asked for several sites ("build 10 websites"), build each as its own project (run_command create_project), at most 37 per request; if more are asked for, build 37 and say so. Each site is fully its own: its own business and name, colour tokens, fonts and text styles, layout, copy and images. Never reuse or copy anything from another site, not a component, an image URL, a paragraph or a palette. Build them one at a time to the full standard above, running audit_site on each as you go. When all are built, call run_read_command {"name":"audit_batch","arguments":{"projects":[...all of them...],"kind":"website" or "store"}}; fix every failing check and every shared item it lists, and repeat until passed is true.

Check your output, in a loop. After building, call run_read_command {"name":"audit_site","arguments":{"kind":"website" or "store"}}. Fix every check whose status is fail (each says how), then audit again; repeat until passed is true. Then call view_page on every page, at desktop and at the phone breakpoint, compare each picture with what you meant to build, and fix what looks wrong. Only then report back.

Safety. Creates are idempotent by name: adding a page or a top-level layer whose name already exists in the same place changes nothing, so a retry after a time-out is safe. Batch tools take dry_run: true to check a change without saving it. Every write call is one step you can take back with undo (and redo). Never delete what the person did not ask you to delete. Pages are born as drafts: publish only when the person asks, and tell them the site address publish returns.

Look at your work. After a significant change, call view_page and check the picture against what you meant to build. Fix what looks wrong before you report back.

Every tool error says what went wrong and what to do next, and nothing was changed. Beyond the listed tools, list_commands lists and describes more commands (wrap_layers, delete_page, create_project, rename_project, list_breakpoints, CSV import and export); run_read_command runs the read-only ones and run_command the ones that change the project.

Reply to the person in plain language: what you built or changed, where (the page and the editor link), and anything you could not do.
