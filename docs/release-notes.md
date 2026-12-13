---
# Page settings
layout: default
keywords:
comments: false

# Hero section
title: Release History
description: New features and fixes for each version of Lunacy
icon: 'activity-history'

# Micro navigation
left_menu_off: false
release_note:
    - title: Version 16
      url: 'version-16'
    - title: Version 15
      url: 'version-15'
    - title: Version 14
      url: 'version-14'
    - title: Version 13
      url: 'version-13'
    - title: Version 12
      url: 'version-12'
    - title: Version 11
      url: 'version-11'
    - title: Version 10
      url: 'version-10'
    - title: Earlier versions
      url: 'earlier-versions'


page_nav:
    next:
        content: Plugins
        url: '/plugins'
    prev:
        content: Contacts
        url: '/contact'
---


# Version 16

*Release date: December 14, 2026*

<a href="https://www.microsoft.com/store/apps/9pnlmkkpcljj?ocid=badge" target="_blank">Microsoft Store</a> \| [Windows Installer (x64)](https://lcdn.icons8.com/setup/LunacySetup_16.0.exe) \| <a href="https://apps.apple.com/app/id1582493835" target="_blank">App Store</a> \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_16.0.dmg) \| <a href="https://snapcraft.io/lunacy" target="_blank">Snapcraft</a> \| [Linux Installer (x64)](https://lcdn.icons8.com/setup/Lunacy_16.0.deb) \| [Linux Installer (ARM64)](https://lcdn.icons8.com/setup/lunacy_16.0_arm64.deb) \| [Flatpak](https://flathub.org/en/apps/com.icons8.Lunacy)

- **[Local Libraries](https://lunacy.docs.icons8.com/sharedlibraries/#local-libraries-in-lunacy-16)**. Click the book icon in a local document to connect a .free file and reuse its components, styles, and variables offline.
- **[MCP](https://lunacy.docs.icons8.com/mcp/)**. Connect to Lunacy over Streamable HTTP. The server starts automatically when you open the app.
- **[Progressive Blur](https://lunacy.docs.icons8.com/styling/#blurs)**. Vary blur strength across a layer. Move control points on the canvas and set a blur radius for each one.
- **Updated packages**. New versions of the libraries behind Lunacy’s interface, rendering, and text bring a range of small improvements.
- **More precise alignment**. Layers now center and snap to guides at exact positions, even between pixels.
- **Older .free files**. Fixed an issue that prevented some Lunacy 14.1 files with color variables from opening.
- **Sketch and Figma**. We improved Sketch import and export, as well as Figma import.
- **46 new language options**. Choose your language in **Help → Language**. We also made over 10,000 corrections to existing translations.

<details>
<summary>See all 46 new language options</summary>
<ul style="columns: 14em;">
  <li>Albanian</li>
  <li>Amharic</li>
  <li>Azerbaijani (Latin)</li>
  <li>Belarusian</li>
  <li>Bengali</li>
  <li>Bulgarian</li>
  <li>Burmese</li>
  <li>Catalan</li>
  <li>Croatian</li>
  <li>Danish</li>
  <li>Egyptian Arabic</li>
  <li>Estonian</li>
  <li>Filipino</li>
  <li>Finnish</li>
  <li>Georgian</li>
  <li>Greek</li>
  <li>Gujarati</li>
  <li>Hindi</li>
  <li>Icelandic</li>
  <li>Kannada</li>
  <li>Kazakh</li>
  <li>Khmer</li>
  <li>Latvian</li>
  <li>Lithuanian</li>
  <li>Macedonian</li>
  <li>Malay</li>
  <li>Malayalam</li>
  <li>Marathi</li>
  <li>Nepali</li>
  <li>Norwegian Bokmål</li>
  <li>Odia</li>
  <li>Pashto</li>
  <li>Portuguese (Portugal)</li>
  <li>Punjabi (Gurmukhi)</li>
  <li>Punjabi (Shahmukhi)</li>
  <li>Serbian (Cyrillic)</li>
  <li>Slovak</li>
  <li>Slovenian</li>
  <li>Spanish (Latin America)</li>
  <li>Swahili</li>
  <li>Swedish</li>
  <li>Tamil</li>
  <li>Telugu</li>
  <li>Thai</li>
  <li>Urdu</li>
  <li>Uzbek (Latin)</li>
</ul>
</details>

# Version 15

*Release date: November 28, 2026*

[Windows Installer](https://lcdn.icons8.com/setup/LunacySetup_15.0.exe) \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_15.0.dmg) \| [Linux Installer](https://lcdn.icons8.com/setup/Lunacy_15.0.deb)

- **[Component properties](https://lunacy.docs.icons8.com/components/#component-properties)**. Use them to customize your components.
- **[Variable themes](https://lunacy.docs.icons8.com/variables/#collections-and-themes)**. Create as many themes as you need and switch between them.
- **[Variable collections](https://lunacy.docs.icons8.com/variables/#collections-and-themes)**. Manage collections and choose a different theme for each collection on the same layer.
- **10–100× faster auto layout**. Improved performance on large pages with 10,000–100,000 auto layout layers.
- **[New variable types](https://lunacy.docs.icons8.com/variables/)**. Use number, boolean, and text variables in your designs.
- **[Variable fonts](https://lunacy.docs.icons8.com/text/#variable-fonts)**. Adjust weight, width, and other axes, choose presets, and control optical sizing.
- **[Text variable bindings](https://lunacy.docs.icons8.com/text/#bind-text-to-variables)**. Bind text content to text or number variables and use variables to format individual text ranges.
- **[AI Chat](https://lunacy.docs.icons8.com/ai-chat/)**. Connect your own OpenAI-compatible provider, choose a model, and work on your designs directly in Lunacy.
- **MCP and AI Chat tools**. Manage documents and pages, edit components, styles, and variables, and reuse assets from connected libraries.
- **Improved .fig import**. Import variable fonts, component properties, and layout guide bindings more accurately.
- **[Offline icons](https://lunacy.docs.icons8.com/libraries/#icons)**. Search and browse the updated icon catalog in the desktop app and use PNG and free SVG assets offline.
- **More reliable components and libraries**. Nested swaps and local overrides survive component and shared style updates. Selected fills refresh when teammates edit a style.
- **Smoother auto layout editing**. Resize Wrap layouts more reliably, preserve fixed child sizes when including borders, and restore layouts correctly with Undo.
- **Better prototypes**. Keep transitions when cutting and pasting layers, scroll nested frames correctly, and apply public prototype settings without restarting.
- **Improved SVG import and export**. Import SVG masks and text more accurately, keep numeric filenames in batch exports, and preserve non-Latin layer names in CSS.
- **Improved clipboard**. Copy transparent PNGs on Windows and paste files and images more reliably on Windows and macOS.
- **Safer local saves**. Lunacy replaces the existing file only after writing the new document.
- 140+ bug fixes across text editing, vector tools, rendering, export, collaboration, and more.

# Version 14

*Release date: April 29, 2026*

[Windows Installer](https://lcdn.icons8.com/setup/LunacySetup_14.1.exe) \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_14.1.dmg) \| [Linux Installer](https://lcdn.icons8.com/setup/Lunacy_14.1.deb)

- **[Templates tab](https://lunacy.docs.icons8.com/libraries/#templates)**. Curated templates by Icons8 for social media covers, posts, and more.
- **New effects**. Use Diamond gradient, Zoom Blur, and Motion Blur to enhance your designs.
- **[Export popup](https://lunacy.docs.icons8.com/export/#review-a-batch-before-export)**. Open it with `Cmd/Ctrl+Shift+E` to review all export presets for selected objects and include only what you need.
- **Improved snapping**. Added snapping to auto layout wrap, frame padding, and frame bounds, along with improved vector snapping.
- **Prototyping improvement**.  You can now select multiple objects and assign the same target to all of them through the inspector.
- **Faster asset panels**. Components, Styles, and Variables trees no longer lag, even with very large lists.
- **[Divide selection](https://lunacy.docs.icons8.com/editing_shapes/#divide-selection)**. New operation to split shapes at intersections into pieces.
- Improved rendering performance.
- Over 100 bug fixes.

# Version 13

*Release date: March 3, 2026*

[Windows Installer](https://lcdn.icons8.com/setup/LunacySetup_13.0.exe) \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_13.0.dmg) \| [Linux Installer](https://lcdn.icons8.com/setup/Lunacy_13.0.deb)

* **[Scroll overflow](https://lunacy.docs.icons8.com/prototyping/#scrollable-prototypes)**. Content that exceeds a frame’s bounds can now be scrolled on prototypes.
* **[Multiple prototype flows](https://lunacy.docs.icons8.com/prototyping/#multiple-flows)**. Create multiple prototype flows with different starting points on a page. Start a flow from the list in the right panel.
* **[Override inspector](https://lunacy.docs.icons8.com/components/#overrides)**. It now appears in the right panel when a component instance with overrides is selected. It helps manage overrides in complex documents such as design systems.
* **[Vertical trim](https://lunacy.docs.icons8.com/text/#vertical-trim)**. Text layers can now trim extra vertical space, improving alignment and layout consistency.
* **Export file prefixes now create folders**. Using slashes (/) in the prefix will generate corresponding folders during export.
* **[Platform selector](https://lunacy.docs.icons8.com/tools/#gui-tool)**. You can choose the target platform, and the GUI tool will automatically provide matching components. This behavior will be extended to other tools over time.
* **Stack layout support**. Lunacy now correctly reads and writes Sketch's stack layouts.


# Version 12

*Release date: February 9, 2026*

[Windows Installer](https://lcdn.icons8.com/setup/LunacySetup_12.3.exe) \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_12.3.dmg) \| [Linux Installer](https://lcdn.icons8.com/setup/Lunacy_12.3.deb)

### Lunacy online 

Lunacy now has a full-featured web version available at [lunacyapp.com](https://lunacyapp.com). Teams working with sensitive data can also deploy the web version in [closed environments](https://icons8.com/lunacy-dedicated).

### AI Chat

Get inspired or edit your designs with LLMs. Choose between Claude, Gemini, OpenAI, and Grok. No API keys required, free to use, with support for auto layout.

<embed type="image/svg+xml" alt="ai_chat" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/ckrn6CUT-E21WRRW1LoHgA.svg" /> 


### Improved MCP server

The MCP server has been expanded with additional methods for more advanced integrations.

### Plugins

You can now create custom plugins for Lunacy in any programming language using the MCP API. See the docs and example plugins on our [GitHub](https://github.com/icons8/lunacy-plugins).

### Connectors

You can now use connectors (<embed type="image/svg+xml" alt="connector_icon" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/kZ0jItZ2_EWHEuYJdbC8WA.svg" /> or `X`
) to visually link layers and show relationships or flow. Connectors move with linked objects and can be customized like arrows or lines.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/connectors_ph.png" height="auto"><source src="/public/connectors.mp4" type="video/mp4"></video>

### Sections

We’ve added **sections**, a new layer type that helps you keep related objects together.

You can:

- Name sections
- Change their fill
- Drag sections along with their contents across the canvas

To create a section, click <embed type="image/svg+xml" alt="Section_icon" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/_rDC1o7Vd0mxeecB4RJcZw.svg" /> 
 on the toolbar or press `Shift+S`.

To select a section, click its label.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/sections_ph.png" height="auto"><source src="/public/sections.mp4" type="video/mp4"></video>

### New styles

In addition to color and layer styles, text and layout guide styles are now available. All the styles can be applied to layers separately.

This improves the usability of styles and fixes lots of Figma compatibility issues.

<embed type="image/svg+xml" alt="new styles" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/lXHX2rfLOE6SztymAS3eyg.svg" /> 


### Skew

You can now skew layers.

1. In the upper menu, click **Layer → Add Skew**.
2. Use the controls in the right panel, to adjust the skew.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/skew_ph.png" height="auto"><source src="/public/skew.mp4" type="video/mp4"></video>

<div class="callout callout--info">
<p><strong>Note:</strong> Some shape editors may not fully support skewed layers yet (we’re working on it). If you run into issues, reset the skew, make your edits, then reapply it.</p></div>

### Improved prototyping

Prototyping has been improved with Smart Animate, Spring animations, and a Flow List for managing multiple prototype flows.

### Improved auto layout

Auto layout elements can now be reordered by dragging them directly on the canvas.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/al_swap_ph.png" height="auto"><source src="/public/al_swap.mp4" type="video/mp4"></video>

### Changes to components

#### Component page has left the building (almost)

You can now create components on any page.

The Component page is now created only in two cases:

- When you copy a component from another file to a local file
- When you drop on the canvas an element from the GUI tool (button, checkbox, etc.)

#### Enhanced component states UX

You can now create and manage component states right on the canvas (right-panel options are still available).

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/add_component_state_ph.png" height="auto"><source src="/public/add_component_state.mp4" type="video/mp4"></video>

Under the hood, we've reworked component states for better compatibility with Figma variants, resulting in more accurate Figma imports.

### Import of .fig files

We've deprecated Figma import over API due to its limitations and recurring issues.

Instead, .fig file import ensures higher quality and faster conversion.

### New zooming and panning options
The zoom control in the top-right corner now includes two new features:

**Pan with Right Click** — pan the canvas by dragging while holding the right mouse button

**Zoom with Scroll Wheel** — zoom the canvas using the scroll wheel without needing to hold `Ctrl` or `Cmd`

<embed type="image/svg+xml" alt="new_zooming_options" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/Mo3KvydXnUqpkv9lHGb-LQ.svg" /> 

### Updated Color Picker

We have significantly improved the Color Picker:

- New gradient stop editor.
- CSS color support.
- New color spaces including LCH, OKLCH, LAB, OKLAB, and HWB.
- Image filters and blend modes for fills and borders have been moved to the Color Picker.

### Changes to right panel

- The right panel is now resizable.
- Comments now show up only when the comment tool is enabled.


### Support for Sketch 2025 file format

The Sketch 2025 file format, which includes major updates, is now supported.

### Lower RAM usage

We've reworked the render logic to handle large pages more efficiently. Huge pages now load progressively at a controlled pace, letting you navigate smoothly without interruptions.

### Updated .FREE format

Lunacy's .free format has been updated, with changes primarily affecting variables.

### Variables rollout underway

We’ve started a long-term process to support Figma’s complex variable system. When importing .fig files, new variables and properties may appear to preserve important data. However, these won’t be functional right away. We’ll gradually implement full support for variables, including themes, groups, theme switching, field binding, and more.

### Lunacy on Flatpak

Lunacy Beta is now available on Flatpak.

### Fixes and improvements

- Issues affecting cloud collaboration have been resolved.
- All known instance override issues have been fixed.


# Version 11

## 11.6

*Release date: July 2, 2025*

[Windows Installer](https://lcdn.icons8.com/setup/LunacySetup_11.6.exe) \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_11.6.dmg) \| [Linux Installer](https://lcdn.icons8.com/setup/Lunacy_11.6.deb)

* Now LLM can edit Selection over MCP.
* Fix of Copy/Paste on Windows.

## 11.5

*Release date: June 26, 2025*

[Windows Installer](https://lcdn.icons8.com/setup/LunacySetup_11.5.exe) \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_11.5.dmg) \| [Linux Installer](https://lcdn.icons8.com/setup/Lunacy_11.5.deb)

* LLM Integration over MCP.
* Fixed Icons8 Icons integration.

## 11.4

*Release date: April 21, 2025*

[Windows Installer](https://lcdn.icons8.com/setup/LunacySetup_11.4.exe) \| [macOS Installer](https://lcdn.icons8.com/setup/Lunacy_11.4.dmg) \| [Linux Installer](https://lcdn.icons8.com/setup/Lunacy_11.4.deb)

Fixed 10 app crash reasons.

## 11.3

*Release date: April 18, 2025*

### New selection tools

Two new options are now available in the Action Bar:

- **Select Matching Layers** (<embed type="image/svg+xml" alt="Select Matching Layers" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/BeqBquf35kyy7SV1ydDgnw.svg" /> 
) helps you quickly select layers with the same properties.

- **Multi-Edit States** (<embed type="image/svg+xml" alt="Multi Edit Variants" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/RG8Ivhg7QEKZpjUvJNMXlg.svg" /> 
) makes it easier to edit components with multiple states.

### Cloud document management

It is now possible to search documents within a project or team.

Also, you can now move cloud documents between personal space, projects, and teams using **Cut** and **Paste** from the context menu.

<embed type="image/svg+xml" alt="cut-and-paste_docs" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/5qXugRo4r0qsodXWaU-_xQ.svg" /> 


### Home tab updates

We removed the table view from the **Home** tab — it wasn’t popular and hard to maintain. Instead, we added sorting for document tiles in both ascending and descending order.

### Managing extra data from imported files

Some plugins store large amounts of data inside files. To help manage this:

- You can now view this data in the **Export** tab when it's stored on a layer.
- New commands have been added to the context menu search:

    - **Clear Custom Properties**
    - **Add Custom Property**
    - **Deep Clear Custom Properties**

### Legacy Sketch undo stack deprecated

Cloud files that haven’t been opened in 1–2 years may lose up to 50 of their last operations. This is due to the removal of legacy Sketch undo stack support.
To preserve your file history, open those files in Lunacy 11.2 and save them to version history.

### App size reduced

We’ve optimized the disk size of Lunacy. Depending on your platform, it now takes up 20–40MB less space.


## 11.2.1 Hotfix

*Release date: March 27, 2025*

- Reverted recent changes to masks. They now work as before.

## 11.2

*Release date: March 27, 2025*

### Fixes and improvements  
- Added navigation buttons to the Prototype Player.
- Fixed crashes and file access issues on macOS.  
- Vector masks no longer render, aligning with behavior in similar apps. Masks with no fills will also render nothing.

  
## 11.1

*Release date: March 21, 2025*

### Prototyping overlays support 

Added support for overlays in prototypes.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/overlaysrn-ph.png" height="auto"><source src="/public/overlays.mp4" type="video/mp4"></video>


### Manual sync for shared libraries  

You can now disable auto sync for shared libraries and sync them manually when needed. (Manual sync for specific components will be available later.)

<embed type="image/svg+xml" alt="shared_libraries_disable_sync" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/RViQomadXUeQw4MElJetjQ.svg" /> 



### Page separators

You can now add more structure to your document pages using separators. To add a separator, create an empty page named “-” or right-click a page and select **Add Separator** to insert one.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/page-separators-ph.png" height="auto"><source src="/public/page_separators1.mp4" type="video/mp4"></video>


### Options to disable auto Z-index and auto shape colors 

Options to disable **Auto Z-Index** and **Auto Shape Colors** were added to the **AI** menu.

<embed type="image/svg+xml" alt="Disable_Zindex_shape_colors" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/t2WW6cDWtkKuTW1c3rjiCQ.svg" /> 



### Fixes and improvements  
- Improved image rendering to fix antialiasing issues.  
- Fixed drag-and-drop functionality on macOS.  
- Improved rounding of floating values after certain operations.  
- Fixed various SVG import issues.  
- Resolved font loading problems.  
- Minor memory usage and startup time optimizations.

## 11.0

*Release date: March 4, 2025*

### Advanced prototyping

We added new triggers and animations, so you can now create more complex prototypes. See the full details in the updated <a href="https://lunacy.docs.icons8.com/prototyping/" target="_blank">Prototyping guide</a>.



### New font picker

We redesigned the font picker to make working with fonts easier. Now you can:

- Mark fonts as favorites for quick access.
- Filter fonts by Google Fonts, document fonts, or favorites.
- Filter by language (multiselect).
- Show only monospaced fonts.


<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/favfonts2-ph.png" height="auto"><source src="/public/favfonts2.mp4" type="video/mp4"></video>



### Deep unlock

Quickly unlock all locked layers within a selection using `Ctrl/Cmd+Shift+Alt+L` shortcut. You can also use the **Deep Unlock Selection** command from the **Layer** menu or on the context menu search.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/deepunlock-ph.png" height="auto"><source src="/public/deepunlock.mp4" type="video/mp4"></video>


### Deep detach

In a similar manner, you can quickly detach all nested instances with the `Ctrl/Cmd+Shift+Alt+B` shortcut, or use the **Deep Detach Instances** command from the context menu.

### Copy-pasting properties

Save time by copying and pasting these settings:

* Prototyping
* Auto layout
* Layout grids

Find the relevant commands under **Copy as** in the context menu.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/copygrid-ph.png" height="auto"><source src="/public/copygrid.mp4" type="video/mp4"></video>


### TIFF support
Lunacy now supports TIFF files. Import, edit, and export TIFFs without conversion.

### Fixes

- Fixed nearly 200 bugs.

# Version 10

## 10.11

*Release date: January 15, 2025*

### Improvements and fixes

- Fixed server connection issues.

## 10.10

*Release date: December 13, 2024*

### Improvements and fixes

- Major rendering performance boost, achieving 60fps where it was previously 1-10fps.
- Resolved critical file-saving issue on macOS.
- Enhanced app update process on macOS for smoother experience.

## 10.9

*Release date: December 3, 2024*

### Improvements and fixes

- PDF import is now faster. If a document has more than eight pages of equal size, they are arranged in a grid.  
- Boolean operations for masks are now calculated more accurately.
- Various minor UI improvements.
- Effects now render correctly.
- Fixed SVG import issues.  

## 10.8

*Release date: November 29, 2024*

### Improvements and fixes

- New document page selector.
- Text layers can now be translated into any supported language using AI. 
- Several critical bugs were fixed.

## 10.7

*Release date: November 23, 2024*

### Improvements and fixes

- Improved hardware compatibility.
- Improved startup time on macOS.
- A critical bug causing image losses was fixed.


## 10.6

*Release date: November 18, 2024*

### Color variables

We've introduced the **Variables** tab in the left panel, where you can now manage **color variables**. Soon, we’ll be adding other variable types too.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/colorvariables_ph.png" height="auto"><source src="/public/colorvariables_rn.mp4" type="video/mp4"></video>

For details about color variables, click <a href="https://lunacy.docs.icons8.com/variables/" target="_blank">here</a>.

<div class="callout callout--info">
<p><strong>Note:</strong> The color palette also moved to the <b>Variables</b> tab, so now all the color variables are in the same place.</p></div>

### Improvements and fixes

- Some improvements to the *AI Name Layer* feature.
- Reworked the code behind the input fields for better user experience.



## 10.5

*Release date: October 23, 2024*

In this version, we're introducing a preview of a few experimental AI-based features. All the features are accessible through the main and context menus.

Give them a try and feel free to share your feedback that will help us improve them.

<div class="callout callout--info">
<p><strong>Note:</strong> Free users will have limited attempts to try the AI features. To continue using them, you will need a subscription to Lunacy Cloud.</p></div>

#### AI auto layout

Select a frame without auto layout, and let AI assign auto layout properties. The feature works through all nested elements, and can save you a lot of time.

For better results, make sure that layers are grouped into logical elements (buttons, profile cards, etc.).

<embed type="image/svg+xml" alt="AI_autolayout_RN" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/u3qBOZ5-a0SUMH35sLh86w.svg" /> 


#### AI layer naming

Automatically assign meaningful names to your layers with the help of AI.

<embed type="image/svg+xml" alt="AI_naming_RN" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/5Mpne2gqQ0G2O7bpGXEpkQ.svg" /> 


#### AI text content

You can now use preset and custom prompts to edit text content with the help of AI.

<embed type="image/svg+xml" alt="AI_text_RN" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/lv3bxRDDHUW0C15YcWh6bg.svg" /> 



### Improvements and fixes

- Improved inner shadow rendering for higher quality.
- Fixed numerous issues with the Text on Path feature.
- Fixed SVG export issues.





## 10.4

*Release date: October 15, 2024*

- Auto updates in shared libraries. When someone edits a component or style in the library, the changes automatically become available in all files using that library once you reopen them.
- Magnets now work not only with text, but also for adjusting alignment in frames with auto layout.

### Fixes

- Fixed some critical bugs.


## 10.3

*Release date: October 4, 2024*

#### Text on path

You can now bend text in any way you want:

1. Create a text.
2. Create a path. Make sure that the path is below the text in the Layer list. Also, make sure that the text box and the bounding box of the path overlap.
3. With the text selected, click ![textoptions](/public/textoptions.png) (**Text options**) on the right panel. Then select the **Text on Path** checkbox.
4. To move the text along the path, drag the text block horizontally.
5. (Optional) If you want glyphs to adjust their appearance to the bends, select the **Warp glyphs** checkbox in **Text options**.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/textonpath.png" height="auto"><source src="/public/textonpath.mp4" type="video/mp4"></video>

#### Text truncate and Max lines

You can now truncate overflowing text with an ellipsis (`…`) when it exceeds the bounds of a text box. This keeps your designs clean and readable without manually resizing text layers.

Also, you can use the **Max lines** parameter to define the number of lines before the text truncates. This can be useful when working with auto layouts.

<embed type="image/svg+xml" alt="text_truncate" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/Uu0BTJ7BK0WPezodsiisIw.svg" />

#### Context menu search

* The context menu search now recognizes both English and your selected interface language.
* You can now search by the first letters of commands. For example, typing 'cs' or 'c s' will return *Copy Style*.


### Fixes

* Fixed a bug with the app interface scaling upon startup.
* Fixed a bug causing double context menus.
* Fixed an issue with TouchID authentication via Apple ID.
* Fixed file saving issues on macOS.


## 10.2

*Release date: September 24, 2024*

#### Context menu search

You can now quickly find and run almost any command through the context menu.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/contextmenusearch1.png" height="auto"><source src="/public/contextmenusearch1.mp4" type="video/mp4"></video>

In future updates, this field will also be used for contextual AI-related commands.

#### Fixes

* Fixed file saving issues on macOS
* Fixed several PDF export issues
* Fixed SVG import issues
* Fixed various auto layout issues
* Fixed gradient editor issues

## 10.1

*Release date: September 13, 2024*

#### PDF and AI files import

You can now import PDF and Adobe Illustrator (.ai) files into Lunacy.

#### New select options

New shortcuts for easier layer selection:

- Press `Enter` to select all nested layers one level down.
- Press `Shift + Enter` to select parent layers.
- Use `⌘ + Right Click` / `Ctrl + Right Click` to open the layer selection menu.

#### Alpha and luminance masks

You can now change mask type from *vector* to *alpha* or *luminance*.

#### Oblique and simulated bold font styles 

Added *Simulated Bold* and *Oblique* styles for single-weight fonts.


### Improvements

* Numerous SVG import improvements.


## 10.0.1 

*Release date: August 27, 2024*

#### Redesigned left sidebar

We redesigned the left sidebar to give you more space on the canvas:

* Adjustable panel
* Vertical toolbar is back
* New stylish icons for the content tabs

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/rnv10_interfaceph.png" height="auto"><source src="/public/rnv10_interface.mp4" type="video/mp4"></video>

#### In-app prototype player

You can now play prototypes directly on the canvas. Press `G` or click ![play](/public/playbtnblue.png) on the toolbar. In the prototype mode, you can also make tweaks to the design on the fly.

#### Web prototype player

If you're working on a cloud document, you can now copy a link to its prototype in the **Share** panel and share it with your client or teammate.

<div class="callout callout--info">
    <p><strong>Note:</strong> Actually, this is a teaser of the Lunacy web version. The full web version is coming soon.</p>
</div>

#### Rotate Copies tool

With this tool, you can now create multiple rotated copies of any shape around a central point. Perfect for designing patterns, circular layouts, and symmetrical artwork.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/rnv10-rotatecopy.png" height="auto"><source src="/public/rnv10_rotatecopy.mp4" type="video/mp4"></video>

#### Shared libraries

If you're working on a cloud document, you can now connect another Lunacy cloud document to it and use its styles and components as a UI kit. The UI kits that were available in the previous versions are deprecated.


### Improvements

* Reworked SVG import and export.
* New export option: **Export Text as Path**. The option is enabled by default. Disable it to prevent converting text to paths during SVG export.
* You can now edit x/y positions of control points in the Path Editor.
* Improved corner radius logic for complex paths.
* A series of improvements to eliminate issues with undo operations in some cases could not be restored after restarting the app.
* You can now set percentage values in numeric fields (e.g., 50%, 25%, or even 50%+25).
* Removed numerical naming for layers in the tree. No more “Group Copy 12 Copy 25345.”
* The **Invert zoom** option for the scroll wheel is now available in the **View** menu.
* A double click over a corner radius handle now sets the radius of the shape corners to the value set by the **Big nudge** parameter. `Alt`+`double click` will change the radius of this corner only. `Shift `+`double click` will set the corner radius to the latest value you applied.
* You can now double-click over a rotation handle to turn a layer 90  degrees clockwise.
* You can now reorder grid layouts by dragging their settings up and down in the right panel.
* Improvements to address issues where undo operations were sometimes not restored after restarting the app.
* The **Adjust content on resize** frame setting is now deprecated. When resizing a frame, its content will automatically adjust to fit the new size. To resize only the frame and keep its content unchanged, hold down  `Ctrl`/`⌘` while resizing.

### Bug fixes

* Over 400 bugs fixed.

# Earlier versions

To view release notes for earlier versions of Lunacy, click [here](https://lunacy.docs.icons8.com/rn_before_v10/).
