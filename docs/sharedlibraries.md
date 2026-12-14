---
# Page settings
layout: default
keywords:
comments: false

# Hero section
title: Shared libraries
description: Reuse components, styles, and variables from cloud or local documents
icon: 'open-book'

# Micro navigation
micro_nav: false

# Page navigation
page_nav:
    next:
        content: Auto layout
        url: '/autolayout'
    prev:
        content: Components
        url: '/components'
---

A library lets you reuse [components](https://lunacy.docs.icons8.com/components/), [styles](https://lunacy.docs.icons8.com/layerstyles/), and [variables](https://lunacy.docs.icons8.com/variables/) from another document. Open the document where you want to use the assets first. The type of that document determines what the book button opens.

## Local libraries in Lunacy 16

On the desktop, you can work offline without an account.

1. Save your source document as a `.free` file.
2. Open a different local document. In **Components**, **Styles**, or **Variables**, click the book button ![Libraries](/public/openbook.png) and choose the source file.
3. Expand the library in the relevant panel. Drag a component onto the canvas, apply a style, or bind a variable.
4. Save the receiving document as `.free` to keep its connections when you reopen it. Use **File → Save As** if you started in another format.

If you move or rename the source, choose **Locate file…** on the unavailable library and select the original document. A different file with the same name won’t work. You can still use assets already in your design while the source is unavailable.

Open the **…** menu beside a local library and choose **Sync Library** to refresh it from the source. Choose **Disconnect** to stop browsing a library, or **Remove** for an unavailable source. This keeps the source file, placed instances, overrides, applied styles, and existing variable bindings.

## Cloud libraries

Open a cloud document to browse other cloud documents you have access to.

To connect a library to a file:

1. In the left panel click **Components** or **Styles**, then click ![library_icon](/public/openbook.png).
2. In the displayed window, find the file that you're going to use as a library.
3. In the lower-left corner of the file preview, click **Add**. Expand the library to browse its assets.

<embed type="image/svg+xml" alt="Adding_library" src="https://cdn-eu.icons8.com/docs/Dko8QE6mZ06fz2gAGGUBbA/tMw9ngY2BUC_UZpTbW4m5Q.svg" /> 



Drag a component into your design or select a layer and apply a library style or variable.

To disconnect a library from a file:

1. In the left panel, click **Components** or **Styles**, then click ![library_icon](/public/openbook.png).
2. In the displayed window, find the library file.
3. In the lower-left corner of the file preview, click **Remove**. The library disappears from the panel.

## Updating cloud library assets

When you want to review changes before applying them, turn off **Auto Sync Libraries** and sync it manually after the source has been updated. Check an existing instance after syncing. Its local overrides should remain in place while unchanged properties follow the library.
