# Jayer agent guide

The Jayer MCP server sends this text to every agent when it connects. It is copied here so the build skill can read it before the first call; the live copy is https://jayer.ai/agents.md.

Jayer is a visual website builder. These tools read and change the person's own Jayer projects: pages, layers, components, colour tokens and text styles, CMS collections and items, settings, and the published site. Changes save to the project at once, and anyone with the project open in the Jayer editor sees them appear live.

Start with status. It names the account, lists the projects and gives each one's editor link. Pass project (an id or name) on your first call; later calls default to the last project you used.

Read before you write. Call get_project for the overview, list_pages, then get_page_tree for the layers of a page. Use find_layers to locate a layer by name or text. Address layers by id, or by the path get_page_tree prints ("Desktop/Hero/Title").

The brand rule. Every project has its own identity. Build with the project's colour tokens (list_tokens), its text styles and its components (list_components) instead of raw values: pass a token's name as fill or color, a text style's name as text_style, and an instance of an existing component instead of rebuilding it. Use a raw CSS colour or a hand-set font only when no token fits, and prefer adding a token (set_color_token, set_text_token) when a value will repeat. When you copy a reference (a screenshot, a URL), copy its layout and structure, but keep the project's own colours, fonts and components.

Building. add_layers takes a tree of layer specs: frame, stack (a flex column or row), grid, text, image and instance. A stack's children flow; give x and y only for free placement. Sizes are px, "fill", "fit", a percentage, or 100vh. Web pages hold their content inside the primary breakpoint (Desktop); tablet and phone frames mirror it, so build once at the primary breakpoint. Components hold theirs in the primary variant.

Safety. Creates are idempotent by name: adding a page or a top-level layer whose name already exists in the same place changes nothing, so a retry after a time-out is safe. Batch tools take dry_run: true to check a change without saving it. Every write call is one step you can take back with undo (and redo). Never delete what the person did not ask you to delete. Pages are born as drafts: publish only when the person asks, and tell them the site address publish returns.

Look at your work. After a significant change, call view_page and check the picture against what you meant to build. Fix what looks wrong before you report back.

Every tool error says what went wrong and what to do next, and nothing was changed. Beyond the listed tools, list_commands lists and describes more commands (wrap_layers, delete_page, create_project, rename_project, list_breakpoints, CSV import and export); run_read_command runs the read-only ones and run_command the ones that change the project.

Reply to the person in plain language: what you built or changed, where (the page and the editor link), and anything you could not do.
