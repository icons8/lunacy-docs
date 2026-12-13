---
# Page settings
layout: default
keywords:
comments: false

# Hero section
title: Variables
description: Bind colors, numbers, text, and booleans and switch themes by collection
icon: 'paint-palette'

# Micro navigation
micro_nav: false

# Page navigation
page_nav:
    next:
        content: Styles
        url: '/layerstyles'
    prev:
        content: Fills, borders, effects
        url: '/styling'
---


A variable gives a value a name you can reuse. For example, bind the background of every card to `Surface`. Change the value once to update all the cards, or switch themes to preview a different value without editing the cards.

## Create and bind a variable

Open **Variables** in the left panel (`Alt + 4` on Windows and Linux, `⌥ + 4` on macOS). Choose a collection or click **+** at the top of the panel to create one. Click **+** beside the collection, choose a type that matches the property, and enter a name and value.

| Type | Example | Where to use it |
| --- | --- | --- |
| Color | `Surface` = `#FFFFFF` | A solid fill, border, or shadow color |
| Number | `Gap` = `16` | Spacing, padding, or a numeric value displayed in a text layer |
| String (text) | `Action label` = `Continue` | The content of a text layer |
| Boolean | `Show badge` = `true` | Layer visibility |

Select a layer and use **Bind Variable** beside a supported property in the right panel. Choose a compatible variable. For colors, you can also use the [color picker](#creating-a-color-variable). To change just one layer independently, remove its binding before editing the value.

## Collections and themes

A **collection** holds variables that switch themes together. A **theme** supplies a set of values for those variables. A group is just a way to organize names within a collection.

1. Create a collection called `Colors` and add a color variable called `Surface`.
2. Name the initial theme `Light`. Open the collection’s **+** menu and choose **Create theme** to add `Dark`. Give `Surface` a light value in one theme and a dark value in the other.
3. Bind a card’s fill to `Surface`. Select its parent frame and choose `Dark` for `Colors` in the right panel. The card inherits the frame’s choice unless it has its own theme selection.
4. To compare both versions side by side, duplicate the frame and choose `Light` on the copy.

You can select a different theme for each collection on the same layer. For example, switch a `Spacing` collection between `Compact` and `Comfortable` while keeping `Colors` set to `Dark`. To reuse variables in another file, connect a [shared library](https://lunacy.docs.icons8.com/sharedlibraries/).

## Creating a color variable

1. Select a layer and open the **Color Picker**.
2. Choose your desired color, then click **Create Color Variable**.
3. Enter a name for the variable, or keep the auto-assigned one (you can rename it anytime).

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/colorvariables_ph.png" height="auto"><source src="/public/colorvariables.mp4" type="video/mp4"></video>

## Applying a color variable to a layer

1. Select the layer you want to style.
2. Choose the color variable from the color dropdown in the right panel (see the polygon in the video above).


## Organizing color variables

For convenience, you can organize color variables into groups.

To create groups:

* Use slashes in the variable names. For example, `Group name / Variable name` or `Group name / Subgroup name / Variable name`, etc.

  OR

* Holding down `Shift`, select the variables in the left panel, then open the context menu and click **Group**.


## Editing and managing variables

- To edit a variable, click ![settings icon](/public/settingsicon.png) next to it in the left panel.
- To delete or rename a variable or group, right-click the variable in the left panel and choose the desired option from the context menu.

<embed type="image/svg+xml" alt="managing_color variables" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/t1HQ0MFTT0GYedRnK3ODZw.svg" /> 


<div class="callout callout--info">
    <p><strong>Note:</strong> If a color variable has an auto-assigned name, it will update automatically when you edit the color. If you’ve set a custom name, the name will stay the same. </p>
</div>


## Color palettes and auto shape colors

Look for **Palette** in **Variables**. If it’s missing, click **Add Palette**. Use **Generate new colors** to replace the palette colors together.


Using the document color palette, Lunacy applies color to shapes automatically depending on their size and predicted purpose. Larger shapes have background colors while smaller elements are assigned primary or accent colors.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/palettes10_6ph.png" height="auto"><source src="/public/palettes10_6.mp4" type="video/mp4"></video>

To change palette colors manually, click on the color circles to open the color picker. 

To draw shapes without automatic palette colors, turn off **AI → Auto Shape Colors**. You can keep the palette for manual use.