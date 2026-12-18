# Build an HTML page in SharePoint with Copilot, and link it to a live sheet

Based on building the Records Classification Finder, and on Microsoft's guidance listed at the end.

## What you need

A Microsoft 365 Copilot licence to create the page with Copilot, and edit rights (Member) on the SharePoint site. Uploading a finished HTML file needs no Copilot licence.

## 1. Make the page

| Route | Steps |
|---|---|
| In SharePoint | On the site, select + New, then HTML page. Describe the page, attach any files it should draw on, and submit. Copilot opens a draft in edit mode. Check it is saved in Site Pages. |
| In Copilot chat | Ask for "one self-contained HTML file" and describe what it should do. Save the file. In the site's Site Pages library, select Create or upload, then Upload HTML page. |

Say what you want in the prompt: the content, the layout, who it is for and what to leave out. Attach the source material.

SharePoint runs these pages in a locked-down frame. Keep everything in the one file, under 10 MB, and do not ask for anything that calls an outside website or service, saves data in the browser, prints, or opens an email. Those are blocked.

## 2. Publish

The page behaves like any SharePoint page: it is a draft until you select Publish, and people with read access to the site can then see it.

To limit who sees it, open Site Pages, select the page, choose Manage access and restrict it to named people before you publish. This needs permission to change access on the site.

## 3. Link it to a live sheet

A page cannot fetch data for itself. Instead, a short block at the top of the page file names the workbook, and SharePoint reads it with each viewer's own access when the page opens. Excel and CSV files and SharePoint lists are supported.

1. Put the workbook in a SharePoint library that every viewer of the page can read. Do not use a sensitivity label that encrypts it.
2. Ask Copilot to make the page read from it. A starting prompt: "Make this page read its content from the attached Excel workbook using SharePoint LiveData, following https://github.com/SharePoint/sharepoint-html/blob/main/references/live-data.md. Keep a built-in copy of the data as a fallback and show which one is in use."
3. Fill in the workbook's two IDs in that block: the library ID (starts with `b!`) and the file ID (starts with `01`). Microsoft's reference, section 2, explains how to find them.
4. Upload and publish the page. Live content does not show while you are editing or previewing.
5. Test it: change a cell in the workbook, wait for it to save, and refresh the page.

| Watch out for | Why |
|---|---|
| Moving the workbook | Its ID changes and the link breaks. Renaming it is fine. |
| Viewers without access to the workbook | They get no live content. Build in a saved copy so the page still works. |
| Sensitive content in the workbook | The whole workbook reaches each viewer's browser, not only what the page displays. |
| Sheet and column names | The page finds its data by them. Change them and the page may not read the sheet. |

## What has and has not been tested

Uploading a finished HTML file, publishing it, and linking it to a live Excel workbook in another site's library all worked in December 2026. Asking Copilot inside SharePoint to set up the live link by itself has not been tested.

## Microsoft's guidance

- [Create, upload, edit and publish HTML pages in SharePoint](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages)
- [LiveData reference](https://github.com/SharePoint/sharepoint-html/blob/main/references/live-data.md)
