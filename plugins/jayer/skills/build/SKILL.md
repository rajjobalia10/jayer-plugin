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
