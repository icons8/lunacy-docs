# Lunacy documentation

[Lunacy](https://icons8.com/lunacy) is a vector design app for Windows, macOS, Linux, and the [web](https://lunacyapp.com). You can design interfaces offline, build interactive prototypes, and work with teammates in cloud documents.

Every article below opens here on GitHub. Use the outline at the top of a Markdown file to jump to a section. For embedded videos and illustrations that GitHub doesn't display, open the [documentation website](https://lunacy.docs.icons8.com/).

[Download Lunacy](https://icons8.com/lunacy?utm_source=github) · [Keyboard shortcuts](docs/shortcuts.md) · [Release notes](docs/release-notes.md) · [Get help](#help-and-release-history)

## Find your way

- [Getting started](#getting-started)
- [Drawing and editing](#drawing-and-editing)
- [Layouts and design systems](#layouts-and-design-systems)
- [Prototyping and export](#prototyping-and-export)
- [Collaboration and accounts](#collaboration-and-accounts)
- [AI and automation](#ai-and-automation)
- [Plugin development and file formats](#plugin-development-and-file-formats)
- [Help and release history](#help-and-release-history)

**Designing your first screen?** Start with the [Frame tool](docs/tools.md#frame-tool), add [text](docs/text.md#adding-text-layers) and [icons](docs/libraries.md#icons), then use [auto layout](docs/autolayout.md) to keep the spacing consistent. When the screen is ready, [export it](docs/export.md) or [share a cloud document](docs/clouddocs.md#sharing-a-cloud-document) for feedback.

## Getting started

| Guide | What you'll learn |
| --- | --- |
| [About Lunacy](docs/about.md) | Explore the editor, offline work, and collaboration options. |
| [System requirements](docs/sysreq.md) | Check supported operating systems and hardware before installing. |
| [Interface](docs/interface.md) | Find your files on the Home tab and locate tools and panels in the editor. |
| [Basics](docs/basics.md) | Navigate the canvas, organize pages, measure distances, and set up grids and guides. |
| [Keyboard shortcuts](docs/shortcuts.md) | Look up Windows, Linux, and Mac shortcuts side by side. |
| [Tips and tricks](docs/tips.md) | Speed up repetitive edits, work with images and text, and share designs from the canvas. |

## Drawing and editing

| Guide | What you'll learn |
| --- | --- |
| [Tools](docs/tools.md) | Choose a toolbar tool to draw paths, create frames, scale objects, or slice a design for export. |
| [Layers](docs/layers.md) | Select, group, align, and arrange layers in frames and sections. |
| [Editing shapes](docs/editing_shapes.md) | Edit vector points, combine shapes with Boolean operations, and create masks. |
| [Fills, borders, and effects](docs/styling.md) | Apply gradients, adjust borders, and add shadows or blur. |
| [Text](docs/text.md) | Adjust variable fonts, bind text to variables, replace missing fonts, and embed fonts. |
| [Images](docs/images.md) | Add, replace, crop, and adjust images on the canvas. |
| [Built-in graphics](docs/libraries.md) | Find Icons8 icons, photos, illustrations, and templates inside Lunacy. |

You can also browse the [Icons8 icon library](https://icons8.com/icons?utm_source=github) and [illustration collections](https://icons8.com/illustrations?utm_source=github) online.

## Layouts and design systems

| Guide | What you'll learn |
| --- | --- |
| [Auto layout](docs/autolayout.md) | Set padding, spacing, and sizing so frames adapt when their contents change. |
| [Components](docs/components.md) | Create reusable controls, expose properties, define states, and override individual instances. |
| [Styles](docs/layerstyles.md) | Define shared properties for colors, effects, text, and layout grids. |
| [Variables](docs/variables.md) | Bind colors, numbers, text, and booleans and select a theme for each collection. |
| [Shared libraries](docs/sharedlibraries.md) | Connect a cloud document or a local `.free` library to reuse components, styles, and variables. |

## Prototyping and export

| Guide | What you'll learn |
| --- | --- |
| [Prototyping](docs/prototyping.md) | Connect screens, configure interactions, and share a working preview. |
| [Export](docs/export.md) | Choose formats and scales, save export presets, and preview code. |
| [Linked design](docs/linked_design.md) | Connect a cloud design to a live webpage and publish visual changes from Lunacy. |

## Collaboration and accounts

| Guide | What you'll learn |
| --- | --- |
| [Cloud documents](docs/clouddocs.md) | Invite collaborators, follow another editor in observer mode, and review version history. |
| [Comments](docs/comments.md) | Leave text, voice, or sticker feedback and resolve discussions. |
| [Teams](docs/teams.md) | Create a team, invite members, and manage access. |
| [Private Cloud](docs/private_cloud.md) | Compare on-premises hosting with a virtual private server. |
| [Plans and pricing](docs/subscriptions.md) | Compare graphics subscriptions, personal cloud storage, and team plans. |
| [Lunacy license](docs/lunacy%20license.md) | Read the end-user license agreement for personal and commercial use. |

## AI and automation

- **[AI Chat](docs/ai-chat.md)** — Set up a provider, tell the assistant which document to edit, review changes, and undo them.
- **[Model Context Protocol (MCP)](docs/mcp.md)** — Connect an external AI client over HTTP or stdio, discover available tools, and inspect a design.

The available AI tools and Automation API methods depend on your Lunacy build. Check [API availability](docs/plugins.md#availability) before running the examples.

## Plugin development and file formats

| Reference | What you'll find |
| --- | --- |
| [Plugins](docs/plugins.md) | Installation, plugin manifests, and a first request to the local Automation API. |
| [Automation workflows](docs/plugin-workflows.md) | Worked examples for creating variables, applying styles, placing instances, and importing library assets. |
| [Plugin UI](docs/plugin-ui.md) | Dialog fields, notifications, UI events, and complete examples. |
| [Plugin API](docs/plugin-api.md) | Layer reads and writes, screenshots, export, undo, and WebSocket events. |
| [Plugin API v2](docs/plugin-api-v2.md) | Document and page operations, design system methods, request types, errors, and recovery. |
| [Request schemas](docs/plugin-api-schemas/index.md) | An index of v2 request bodies. Browse the [JSON schema files](docs/plugin-api-schemas/) directly on GitHub. |
| [FREE file format](docs/free-format.md) | The published `.free` archive specification, data types, layer definitions, and format changelog. |

## Help and release history

- **[Frequently asked questions](docs/faq.md)** — Find answers about Lunacy features and common issues.
- **[Troubleshooting](docs/troubleshooting.md)** — Collect logs and crash reports on [Windows](docs/troubleshooting.md#windows), [macOS](docs/troubleshooting.md#macos), or [Ubuntu](docs/troubleshooting.md#ubuntu).
- **[Contact and support](docs/contact.md)** — Reach the [support forum](https://community.icons8.com/) or [suggest a feature](https://lunatics.icons8.com/discussions).
- **[Release notes](docs/release-notes.md)** — Review features, fixes, and changes from version 10 onward.
- **[Earlier releases](docs/rn_before_v10.md)** — Look up changes in version 9 and earlier.

## Contribute

Corrections, clearer examples, illustrations, and video tutorials are welcome. Open the relevant article above, choose **Edit this file** on GitHub, and submit a pull request. For a new guide, add a link in the matching section of this README.

Edit the source articles in [`docs/`](docs/). The [documentation generator](scripts/Program.cs) rebuilds `docs/raw/`, `docs/llms.txt`, and `docs/llms-full.txt` from those sources.

After each push to `master`, [GitHub Actions](https://github.com/icons8/lunacy-docs/actions/workflows/generate-llms.yml) runs the generator and commits any changes to the generated files. It then requests a GitHub Pages rebuild. To preview the output locally with the .NET 10 SDK, run `dotnet run --project scripts/Scripts.csproj` from the repository root.
