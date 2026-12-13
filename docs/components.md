---
# Page settings
layout: default
keywords:
comments: false

# Hero section
title: Components
description: Increase the speed and productivity of your design workflow with reusable components
icon: 'refresh'

# Micro navigation
micro_nav: false

# Page navigation
page_nav:
    next:
        content: Shared libraries
        url: '/sharedlibraries'
    prev:
        content: Styles
        url: '/layerstyles'
---

**Components** are reusable design elements that speed up your workflow and keep your designs consistent. 

The main advantage of using components is that you can edit multiple instances of an element at once. For example, if you need to make a change to a button that appears in several places in your design, you can update the button **component** and the change will apply to all its **instances**:

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/component_basics.png" height="auto"><source src="/public/component_basics.mp4" type="video/mp4"></video>

<div class="callout callout--info"> <p><strong>Note:</strong> Editing one state updates instances of that state. Use Multi-Edit States to change several states together.</p> </div>

## [Component basics](#component-basics)

These are the basic terms related to components and their functions:

* **Main component**. The original element that you convert into a component. 

* **Component instance**. You create a component **instance** any time you duplicate a main component. When you edit a main component, the changes apply to all of its instances at once.

* **Override**. A change to one instance. If you override a button’s label, changing the main component’s fill still updates the button. The label stays as you set it.

* **Components page**. You can create main components on any page. Lunacy creates a dedicated page when you copy a component into a local file from another document or place a GUI tool element on the canvas.

* **Component state**. A component can have different variants (Default, Hovered, Pressed, etc.). These variants are called [component states](#component-states).

* **Nested components**. You can nest several components in a more complex component. This gives you the most freedom and flexibility in editing your designs, and it’s an even more powerful feature when coupled with <a href="https://lunacy.docs.icons8.com/autolayout/#nested-auto-layouts" target="_blank">nested auto layouts</a>. 

## [Creating components](#creating-components)

To **create a component**:

1. Select the element you want to convert into a component.
2. Click <embed type="image/svg+xml" alt="go_to_main" src="https://cdn-eu.icons8.com/docs/M9n6bSgrBEaWHOHZwLkY3A/0yVpQqG2_kmdN0fYegHJ4g.svg" width="16" /> in the context toolbar at the top of the canvas or press `Ctrl + Alt + K` / `⌘ + ⌥ + K`.

<embed type="image/svg+xml" alt="creating_component" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/hRtUIR33v0uSHlyfeTDbqA.svg" /> 

#### Components and instances in the Layer list

<embed type="image/svg+xml" alt="Components_in_layer_list" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/-kkur9FADkmKjIa6O0cOBg.svg" /> 


Main components are bold and colored pink in the <a href="https://lunacy.docs.icons8.com/basics/#layer-list" target="_blank">Layer list</a>, and there’s a component symbol (<embed type="image/svg+xml" alt="main_component" src="https://cdn-eu.icons8.com/docs/M9n6bSgrBEaWHOHZwLkY3A/JApz_Mo2XE6YIoPMoYA3ow.svg" width="16" />) in front of their name.

Сomponents with more than one [state](#component-states) come with a dashed border around the symbol.

Component instance names aren’t bold but have the instance symbol (<embed type="image/svg+xml" alt="instance_icon" src="https://cdn-eu.icons8.com/docs/M9n6bSgrBEaWHOHZwLkY3A/7zBFwNg0JEKWT8fAiIVn9A.svg" width="16" />) and the same pink color. When they’re selected, their properties and options appear in the **Component** section of the right panel.

## [Reusing components](#reusing-components)

All the components in your document appear in the **Components tab** in the left panel.

To **add a component instance** to the canvas, you can:

- Drag it from the **Components tab** to where you want to place it.
- Duplicate the existing instance on the canvas.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/adding_components_ph.png" height="auto"><source src="/public/adding_copmonents.mp4" type="video/mp4"></video>

Right-click a component in the **Components tab** to bring up the context menu with these options:

- Rename component
- Edit component
- Delete component
- Duplicate component
- Group
- Expand all
- Collapse all

<embed type="image/svg+xml" alt="components_conext_menu" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/eML-tlBOk0aTrB6E2O7xiA.svg" /> 


Controls placed with the [GUI tool](https://lunacy.docs.icons8.com/tools/#gui-tool) also appear in **Components**.


## Component properties

Use properties to make common changes available directly on an instance. For a button, you might expose the label, whether an icon is visible, and which icon to use.

1. Select the main component and click **+** (**Add Property**) beside **Properties** in the right panel. Choose a type, give the property a clear name, and set its default.
2. Select the relevant layer inside the component and bind the matching field to the property. Use **Text** for the label, **Bool** for visibility, and **Instance Swap** for a nested icon instance.
3. Place two instances of the button. Select one and change the exposed values in the right panel. The other instance keeps the defaults.

Use [states](#component-states) for coordinated variants such as a pressed button. Use [variables](https://lunacy.docs.icons8.com/variables/) when the same value should change across different components.

## [Component states](#component-states)

You can create multiple states for a component and switch between them as needed. States let you define variations like *Default*, *Hover*, or *Pressed*.

To **create a component state**:

1. Select a component.
2. Click <embed type="image/svg+xml" alt="Add New" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/xeqQWIYNtUePMxnmkm1vMA.svg" /> in the context tool bar or press `Ctrl + Alt + P` / `⌘ + ⌥ + P`. A dashed frame will appear around the component, and the new state will be added below the original.
3. Make the required changes to the new state.
4. To create additional states, select the original component or any existing state and click `+` again.


Lunacy automatically assigns names to states (Default, Hover, Pressed, etc.). 

Use **Multi-Edit States** (`Q`) to edit matching elements across several states together.

To **rename a state**:

1. Select the state.
2. Press F2 and type the new state name after the slash (for example, `Button / Hover` > `Button / Disabled`).

**Alternative workflow**

You can also create a new component state from any instance on the canvas.

See both methods in the video below.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/component_states_ph.png" height="auto"><source src="/public/copmonent_states.mp4" type="video/mp4"></video>

To **switch through component states**:

1. Select a component instance.
2. Choose the new component state in the **right panel**.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/swtiching_component_states_ph.png" height="auto"><source src="/public/swtiching_copmonent_states.mp4" type="video/mp4"></video>

<div class="callout callout--info"> <p><strong>Note:</strong> Switching component states doesn’t affect overrides.</p> </div>

## [Editing components](#editing-components)

You can **edit a component**:

- Right on the canvas like any other design element. This is the most straightforward and convenient way to edit components.
- In the **Component editor**.
- On the page containing the main component, using **Go to Component**.

#### Making edits in the Component editor

1. Select a component instance and press `Enter` or choose **Edit component** in the context menu.
2. You'll see a pink frame around the canvas and the contents of the component will appear in the **Layer list**.
3. Use the right panel to make the required changes.
4. Click anywhere over the canvas, or press `Esc` to exit the component editor.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/component_editor_ph.png" height="auto"><source src="/public/copmonent_editor.mp4" type="video/mp4"></video>

#### Finding the main component

Select an instance and choose **Go to Component** in the right panel. Edit the main component on its page, then click **Back to instance** to return.

## [Swapping components](#swapping-components)

You can swap between instances of different components. Simply select an instance you want to replace and use one of the following methods.

**Method 1**: 

1. Go to the **Components tab**.
2. Find the required component and click <embed type="image/svg+xml" alt="swap_components" src="https://cdn-eu.icons8.com/docs/M9n6bSgrBEaWHOHZwLkY3A/FwHiX5HVcE23ZwIlDilhyw.svg" width="16" /> 
next to it:


**Method 2**:

1. In the right panel, open the Component list.
2. Select the required component (and its state).
    
The video below shows both these methods.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/component_switching_ph.png" height="auto"><source src="/public/copmonent_switching.mp4" type="video/mp4"></video>



#### Deleting components

Right-click the main component in the **Components** tab and choose **Delete**, or delete its frame on the canvas.

When you delete a component, all of its instances turn into frames.

    
## [Managing instances](#managing-instances)


### Creating instances

To **add a component instance** to the canvas, you can:

- Drag it from the **Components tab** to where you want to place it.
- Duplicate the existing instance on the canvas.

See the video in the [Reusing components](#reusing-components) section.

### Instance properties

When you select a component instance, the right panel shows an additional section that looks like this:

<embed type="image/svg+xml" alt="instance_properties" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/smJwPS7NKUexrqNTb-1Sxg.svg" /> 


- **Component list**. A dropdown menu displaying the name of the component. When open, it shows all other components available in the document. By choosing items in the list you can [swap components](#swapping-components).
- **Component states**. Previews of all available [component states](#component-states).
- **Detach from component**. Use this button (or `Ctrl + Alt + D` / `⌘ + ⌥ + B`) to detach an instance from its component. Once detached, the instance will no longer reflect changes made to the original component.
- **Go to Component**. This button will bring you to the instance's main component.
- **Reset overrides**. Use this button to remove all [overrides](#overrides) and restore the instance to the component’s original appearance.


To detach an instance and its nested instances together, choose **Deep Detach Instances** from the context menu (`Ctrl + Alt + Shift + B` / `⌘ + ⌥ + Shift + B`). Detached layers stop receiving component updates.

## Overrides

Select an instance with local changes to see the **Overrides** inspector in the right panel. Review the changed properties before resetting them. **Reset overrides** restores the main component’s values for the instance.

Click `▾` next to the title of a component instance in the Layer list to expand its contents. You can modify all the layers inside it to apply the changes to **this component instance only**, creating an override:

<embed type="image/svg+xml" alt="instance_in_layer_list" src="https://cdn-eu.icons8.com/docs/M9n6bSgrBEaWHOHZwLkY3A/qtjn2JJXVkixZRrCeXVMiA.svg" width="844" /> 

Some basic overrides you can make are changes to layer color, text, or image content.

Here’s a simple example of a card component made up of an image (an oval with an **Image** fill) and a labeled button. We applied three overrides: changed the **button color**, updated the **button label**, and replaced the **image**.

<video autoplay="" muted="" loop="" playsinline="" width="100%" poster="/public/creating_simple_overrides.png" height="auto"><source src="/public/creating_simple_overrides.mp4" type="video/mp4"></video>

You can easily reset all of these overrides by pressing <embed type="image/svg+xml" alt="reset_overrides" src="https://cdn-eu.icons8.com/docs/M9n6bSgrBEaWHOHZwLkY3A/PmMyhR72A0GyShZvh91lgA.svg"  width="16" > in the instance properties. 

Here are some examples of properties you can create overrides for:

- Fills and images
- Text content and properties
- Layer and text styles
- Auto layouts
- Tints
- Hotspots

## Component-related shortcuts and menu options 

To recap, here’s a list of context menu options and shortcuts you can use to work with components, along with corresponding shortcuts, if available.

#### Main component options

| Option   | Description   | Windows and Linux Shortcut / Menu Option | MacOS Shortcut / Menu Option |
| -- | -- | ----------------------------- | ----------------------------- |
| **Create Component**           | Create a new component from a layer. You can also click <embed type="image/svg+xml" alt="go_to_main" src="https://cdn-eu.icons8.com/docs/M9n6bSgrBEaWHOHZwLkY3A/0yVpQqG2_kmdN0fYegHJ4g.svg" width="16" /> in the context toolbar at the top of the canvas.      | `Ctrl + Alt + K`      | `⌘ + ⌥ + K`    |
| **Convert Component to Frame** | Right-click a main component and select the option to convert it into a frame. All of its instances will also turn into frames. | `Ctrl + Shift + Y`     | `⌘ + Shift + Y`              |


#### Component instance options

| Option     | Description    | Windows and Linux Shortcut / Menu Option | MacOS Shortcut / Menu Option  |
| -- | -- | ----------------------------- | ----------------------- |
| Create New Component State | Add a new state for the component.                  | `Ctrl + Alt + P`      | `⌘ + ⌥ + P`  |
| Go to Main Component     | Brings you to the main component of the selected instance. To return to the instance from the main component, click the **Back to instance** button that appears at the top-left corner of the canvas.   | `Ctrl + Alt + E`       | `⌘ + ⌥ + E`     |
| Detach from Components     | When you detach an instance from its main component, it stops receiving changes from the main component.  | `Ctrl + Alt + D`            | `⌘ + ⌥ + B`     |
| Detach from Library | Make a library component local to this document. | — | — |
| Reset Instance Size        | Restore the original size of any component instance.     | `Ctrl + Alt + R`  | `⌘ + ⌥ + R`        |
| Reset Overrides  | Use this command to undo all overrides and revert the instance to the style of its main component. You can also use the Reset overrides button in the **Component** section of the right panel.   | `-`   | `-`  |
| Send to Components Page | Move a main component to the dedicated page. | `Ctrl + Alt + M` | `⌘ + ⌥ + M` |

