---
# Page settings
layout: default
keywords:
comments: false

# Hero section
title: FAQs
description: Frequently asked questions about Lunacy
icon: 'help'

# Micro navigation
micro_nav: false

# Page navigation
page_nav:
    next:
        content: Troubleshooting
        url: '/troubleshooting'
    prev:
        content: Plans and pricing
        url: '/subscriptions'
---


## General questions

Common questions about the app and its functionality.

### I’m new to Lunacy. Where do I start?

We have an interactive tutorial with a step-by-step beginner’s guide to our app. Open it in the <a href="https://lunacy.docs.icons8.com/interface/#home-tab" target="_blank">Home Tab</a> by clicking **Tutorial** at the bottom of the left sidebar.

You can also: 

- Check out <a href="https://blog.icons8.com/articles/tag/lunacy/" target="_blank">step-by-step tutorials</a> on our blog.
- Read more sections of this <a href="https://lunacy.docs.icons8.com/" target="_blank">documentation page</a>.
- Subscribe to our <a href="https://www.youtube.com/channel/UCIp9WVc3HlNF3TGqGvuDsnQ/videos" target="_blank">Youtube channel</a> for more Lunacy tutorials.

### Is Lunacy really free?

Yes. You can design for personal or commercial projects for free.

Our built-in <a href="https://icons8.com/" target="_blank">graphics</a> (icons, photos, and illustrations) are also free for use in personal and commercial projects, as long you include a link to Icons8. You can purchase a <a href="https://lunacy.docs.icons8.com/subscriptions/#graphics-subscriptions" target="_blank">paid subscription</a> to use them without link attribution and get access to higher resolution icons and pictures.

We also have <a href="https://lunacy.docs.icons8.com/subscriptions/#personal-cloud-plan" target="_blank">professional plans</a> for users and <a href="https://lunacy.docs.icons8.com/teams/" target="_blank">teams</a> that offer more powerful options for working with <a href="https://lunacy.docs.icons8.com/clouddocs/" target="_blank">cloud documents</a> and collaborating with others.

### Do I need an internet connection to use Lunacy?

The desktop app works offline with local `.free` and `.sketch` files. You can also use [offline icons](https://lunacy.docs.icons8.com/libraries/#icons) and, in Lunacy 16, [local libraries](https://lunacy.docs.icons8.com/sharedlibraries/#local-libraries-in-lunacy-16). Cloud collaboration, web access, and remote AI providers require a connection.

### Can I downgrade Lunacy to a previous version?

Yes. To do this:

1. Uninstall Lunacy.
2. Download the required version and install it. The full list of versions with links to installers is <a href="https://lunacy.docs.icons8.com/release-notes/" target="_blank">here</a>.

### How can I be sure that I won’t lose my work if Lunacy crashes?

Reopen Lunacy after a crash to check for recovered documents. Save recovered work under a new name. For a cloud document, you can also open [version history](https://lunacy.docs.icons8.com/clouddocs/#version-history).

### Why does my antivirus flag Lunacy as suspicious?

Check that the installer came from the [official download page](https://icons8.com/lunacy) or your platform’s store. If a warning persists, leave protection enabled and send the detection name, app version, and download source to [support](https://lunacy.docs.icons8.com/contact/).

### How do I report a bug?

Contact us via our feedback form: 

1. Select **Help** → **Report a Problem** in the menu bar. 
2. Describe the problem in detail so we can reproduce it and determine the cause.

For a crash or freeze, see [Troubleshooting](https://lunacy.docs.icons8.com/troubleshooting/) for log and dump locations. Share only files you’re authorized to send. If the issue affects one document, try to reproduce it in a copy with confidential content removed.

### How can I install Lunacy Beta on Flatpak?

Add the Flathub Beta remote, install the beta branch, and launch it explicitly. Stable and beta share an application ID, so specifying the branch lets you choose which one to run.

```bash
flatpak remote-add --if-not-exists flathub-beta https://flathub.org/beta-repo/flathub-beta.flatpakrepo
flatpak install flathub-beta com.icons8.Lunacy//beta
flatpak run --branch=beta com.icons8.Lunacy
```

If you also have the stable branch installed, launch it with `flatpak run --branch=stable com.icons8.Lunacy`.

## Questions about features

Questions about existing or upcoming Lunacy features.

### Where can I get plugins?

See the [example plugins](https://github.com/icons8/lunacy-plugins) and [installation instructions](https://lunacy.docs.icons8.com/plugins/#install-a-plugin). Install plugins only from sources you trust. They run with your operating system permissions.

### Can I enhance Lunacy’s performance by adjusting video card settings?

If your computer has a discrete video card, you can adjust your graphics settings so that Lunacy always uses the discrete card.

These steps will work for the majority of Windows 10/11 computers:

1. Go to **Start → Settings → Display → Graphics settings**.
2. Click **Browse** and find the `Lunacy.exe` file (default path: `C:\Program Files\Lunacy\Lunacy.exe`).
3. Click **Options** and set the **Graphics preference** to **High performance**.

![nvidia_settings](/public/nvidia_faq_2@2x.png)

If you are running an older Windows version, you can try to do the same using your video card control panel. Here are the required settings for an NVidia card:

![nvidia_settings](/public/nvidia_faq_1@2x.png)


<div class="callout callout--info">
     <p><strong>Note:</strong> These settings won't work in energy saving mode and with some specific system configurations.</p>
</div>

### Can I change the radius of a specific corner in a shape?
Yes. See [Corner radius](https://lunacy.docs.icons8.com/editing_shapes/#corner-radius) for on-canvas controls and individual corner settings.

## Questions about possible issues

If you run into a problem with Lunacy, chances are, you’ll be able to fix it by yourself. Below is a list of problems that may arise and workarounds for them.

### Lunacy won't start. What do I do?

There may be several reasons for this. Make sure that:

- Your operating system is up-to-date. 
- Your system meets the [desktop requirements](https://lunacy.docs.icons8.com/sysreq/).
- You are not using an <a href="https://support.microsoft.com/en-us/windows/stop-receiving-insider-builds-for-windows-10-be2c37cf-ae6e-c654-a6df-b3ebbcdc3404" target="_blank">insider build</a>.
- The latest stable version of your video card driver is installed.
- Your account can run the app. On a managed computer, ask your administrator to check application restrictions.

### Lunacy is slow. How do I speed it up?

These are the most common reasons for Lunacy running slow:

- **Too many large images in a document.**
    This often happens when you import a lot of high-resolution images and then shrink them to the required dimensions.
    
    *Workaround:* Replace the images with optimized copies.
    
- **Too many shadow and blur effects.**

    *Workaround:* Avoid excessive usage of shadows and blurs.
    
- **Too much heavy content on one page.**

    *Workaround:* Split up your project into several <a href="https://lunacy.docs.icons8.com/basics/#document-pages" target="_blank">document pages</a>. This isn’t only useful for optimization, but for organizing distinct parts of your designs as well.
    
- **Large amount of text converted to outlines.**

    *Workaround:* Avoid converting large blocks of text (long sentences or paragraphs) to outlines.

### Why is the content in Lunacy Libraries not loading?

Check whether you can browse [offline icons](https://lunacy.docs.icons8.com/libraries/#icons) in the desktop app. For online assets, check your connection. If the problem persists, report the asset type, search term, operating system, and Lunacy version through **Help → Report a Problem**.

### How can I recover a damaged or unsaved document?

Keep the original file and work on a copy. Try the latest stable version first. [Lunacy 16](https://lunacy.docs.icons8.com/release-notes/#version-16) fixes an issue opening some Lunacy 14.1 `.free` files with color variables.

**Cloud documents.** Right-click the document on the Home tab, choose **Show Version History**, and open an earlier version. Save a local `.free` copy and check it before uploading it back to the cloud.

**Local or unsaved documents.** Choose **Help → Open App Data Folder**, open **Documents**, and sort the subfolders by modification date. Copy the likely folders to a separate location. Try dragging a copy into Lunacy. If it opens, use **File → Save As** to save the recovered document under a new name.

If recovery fails, contact [support](https://lunacy.docs.icons8.com/contact/). Review any files you share for confidential content and include only material relevant to this document.

### Why are layers and images on the canvas stretching and flickering when I scroll and zoom?

Check for updates to your operating system and graphics driver. If the problem persists, report your GPU model, driver version, and whether it happens in a new document. Include a short recording if you can reproduce the issue without exposing sensitive work.

### Advanced troubleshooting

If the issue persists, we may need to investigate memory dump files to pin down the problem. You can <a href="https://lunacy.docs.icons8.com/troubleshooting/" target="_blank">find them on your system</a> and attach them to your bug report: this will make it significantly easier for Lunacy Support to fix your problem.