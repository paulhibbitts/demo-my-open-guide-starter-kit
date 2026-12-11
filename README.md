# My Open Guide

A guide made with [Docsify Site Starter](https://docsify-site-starter.hibbittsdesign.org/), shown by [Docsify-This](https://docsify-this.net).

## View it

1. Make sure this repository is public.
2. Open the guide with Docsify-This: [My Open Guide](https://docsify-this.net/?basePath=https://raw.githubusercontent.com/paulhibbitts/demo-my-open-guide-starter-kit/main&homepage=home.md&sidebar=true&loadSidebar=_sidebar.md&loadNavbar=_navbar.md&pagination=true&searchbox=true&keep-my-place=true&name=My%20Open%20Guide&edit-link=https://raw.githubusercontent.com/paulhibbitts/demo-my-open-guide-starter-kit/main/home.md&edit-link-text=This%20page%20as%20Markdown%20(.md)&edit-link-emoji=page_facing_up)
3. Share that link with your readers, or add it to your LMS.

Not showing? Check that this repository is public and `home.md` is at its top level, not inside a folder, then try again in a few minutes.

## Edit it

Each page is a Markdown file. `home.md` is the cover, and each section has a folder with `README.md` (its overview) and a file per page. The sidebar is `_sidebar.md`.

To change a page, open its `.md` file in this repository, choose the pencil (**Edit**), then **Commit changes** – the guide updates within a few minutes.

A few bits of a page style how it looks, such as the `<div class="card">` lines on the cover page – leave them as they are when you edit the text around them.

New to Markdown? [Learn it in 60 seconds](https://commonmark.org/help/), and keep the [Markdown Guide cheat sheet](https://www.markdownguide.org/cheat-sheet/) handy.

Drafting with help from a generative AI tool? Markdown is the plain text these tools already use, so a draft drops straight in and stays easy to edit by hand. Ask it to reply in Markdown, then assess and modify as required before adding it to the page's `.md` file.

To link a term in a page to its glossary entry, use the id above the entry in `glossary.md`, as in `[Open license](glossary.md?id=glossary-open-license "Its definition")` – the definition shows on hover. Link a term only the first time it's used in the guide.

## Before you share it

Replace the sample text on each page – the learning objectives, "Write this page here…", the first page's sample footnote and reference, and the About page (with Attributions, for anything you adapted).

On the cover in `home.md`, change `Your Name` and the edition to your own, and give each section card its own image in place of the grey placeholder.

The cover (`images/cover.jpg`) is a placeholder to replace with your own, keeping the same name. For a portrait cover, such as a book cover, change `<div class="guide-cover">` in `home.md` to `<div class="guide-cover guide-cover-portrait">`, so it shows whole.

## When you want more

To change the same words in many files at once, such as a name or "Add a learning objective", press `.` on this repository's page to open it in github.dev, use **Search** (the magnifying glass) to replace them in every file, then **Commit & Push** under **Source Control**. Turn on **Match Whole Word** (the `ab` button in the search box) first, so "Section 1" doesn't also change "Section 10".

To add a page later, add its Markdown file to its section's folder, then a line for it in `_sidebar.md`. A new section is a new folder with its own `README.md`, a card on the cover (`home.md`) and its lines in `_sidebar.md`.

To show Previous/Next at the end of each page, rather than as a bar at the bottom of phone screens, add `&sticky-pagination=false` to the Docsify-This link.

docsify-this.net asks search engines and AI crawlers to skip its page addresses, including your guide's. Your Markdown files are in this repository, where GitHub's own rules apply.

To add a license later, create `_footer.md` with your license line, such as `This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).`, then add `&loadFooter=_footer.md` to the Docsify-This link, and copy `_footer.md` into each section's folder.

Math and diagrams work as is. Write math between `$` signs, such as `$E = mc^2$` (or `$$` for a line of its own). A diagram is a `mermaid` code block, such as:

```mermaid
flowchart LR
  Read --> Discuss --> Apply
```

The same pages can be reused elsewhere, such as inside your LMS or another platform. For the first page, use https://docsify-this.net/?basePath=https://raw.githubusercontent.com/paulhibbitts/demo-my-open-guide-starter-kit/main&homepage=getting-started/why-this-guide.md&max-width=100&hide-credits=true – change `getting-started/why-this-guide` to another page. Many LMSs show a page from its address alone, such as a Canvas External URL module item or a Moodle URL resource set to Embed, or add it in an `<iframe>` as in [Embedding Docsify-This Pages into Other Platforms](https://docsify-this.net/#/?id=embedding-docsify-this-pages-into-other-platforms). For an "On this page" box at the top of the page, add `&toc=true` to the address, as in https://docsify-this.net/?basePath=https://raw.githubusercontent.com/paulhibbitts/demo-my-open-guide-starter-kit/main&homepage=getting-started/why-this-guide.md&max-width=100&hide-credits=true&toc=true.

Outgrowing Docsify? The [Grav Docsify Bridge](https://grav-docsify-bridge.hibbittsdesign.org/) moves this guide to Grav, as an Open Publishing Space site.

## Change its settings in Docsify-This

The settings in its Docsify-This link:

```
basePath=https://raw.githubusercontent.com/paulhibbitts/demo-my-open-guide-starter-kit/main
homepage=home.md
sidebar=true
loadSidebar=_sidebar.md
loadNavbar=_navbar.md
pagination=true
searchbox=true
keep-my-place=true
name=My%20Open%20Guide
edit-link=https://raw.githubusercontent.com/paulhibbitts/demo-my-open-guide-starter-kit/main/home.md
edit-link-text=This%20page%20as%20Markdown%20(.md)
edit-link-emoji=page_facing_up
```

To change them, such as its fonts or colors, [open it in the Docsify-This Web Page Builder](https://docsify-this.net/?advanced=true&url-field=https://github.com/paulhibbitts/demo-my-open-guide-starter-kit/blob/main/home.md&sidebar=true&loadSidebar=true&loadNavbar=true&pagination=true&searchbox=true&keep-my-place=true&name=My%20Open%20Guide) with these settings filled in, then choose **Publish as a Web Page** for its new link (see [Loading Web Page Builder Configurations](https://docsify-this.net/#/?id=loading-web-page-builder-configurations) for how this works). The Web Page Builder has no This page as Markdown link setting, so add `&edit-link=https://raw.githubusercontent.com/paulhibbitts/demo-my-open-guide-starter-kit/main/home.md&edit-link-text=This%20page%20as%20Markdown%20(.md)&edit-link-emoji=page_facing_up` to the end of the new link.
