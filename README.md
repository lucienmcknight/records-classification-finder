# Records Classification Finder

A single HTML page for SharePoint that helps staff find their type of record and see its baseline security classification, when that may change, and how long to keep it. The content lives in an Excel workbook, so the records team updates the page by editing a spreadsheet.

No server, no build step, no extra licences. It runs as a SharePoint HTML page and reads the workbook through SharePoint's LiveData feature.

## What's here

| File | Purpose |
|---|---|
| `finder.html` | The page. Ships with sample content and placeholder workbook IDs. |
| `Finder data.xlsx` | The workbook template: record types, content check, FAQ and page wording. |
| `docs/build-your-own.md` | How to build and publish a page like this with Copilot, and link it to a live sheet. |

## What it does

- Search or browse record types by business function or classification.
- Shows scope, baseline classification, when the classification may change, and retention.
- Content check: tick what a document contains to see whether the label should go up or may come down.
- Compare up to three record types side by side, including routine and significant versions.
- Help and FAQs, and a contact card.
- Falls back to a copy of the content saved in the page if the workbook can't be read, and says which it is showing.

## Set it up

1. Replace the sample rows in `Finder data.xlsx` with your own. Keep the sheet names and the headings in row 1.
2. Put the workbook in a SharePoint library that everyone who will use the page can read. Don't apply a sensitivity label that encrypts it.
3. Open `finder.html` in a text editor. Near the top, replace `PASTE-DRIVE-ID-HERE` with the library's drive ID (starts with `b!`) and `PASTE-ITEM-ID-HERE` with the workbook's item ID (starts with `01`). [Microsoft's LiveData reference](https://github.com/SharePoint/sharepoint-html/blob/main/references/live-data.md), section 2, explains how to find them.
4. In the site's Site Pages library, choose Create or upload, then Upload HTML page, and publish.
5. Open the published page. The bottom line should read "Content: live from the workbook". Live content does not show while editing or previewing.

To change the credit line at the bottom, edit the `finder-credit` block in `finder.html`.

## Updating content

Edit the workbook and save. The page reads it each time it opens; "Refresh content" at the bottom reloads it. The Read me sheet explains each sheet and column.

## Good to know

- Moving the workbook changes its ID and breaks the link. Renaming it is fine.
- People without access to the workbook see the saved copy inside the page, so keep that copy acceptable for everyone who can open the page.
- The whole workbook is sent to each viewer's browser. Don't keep anything in it that viewers shouldn't see.
- SharePoint runs HTML pages in a sandbox: no network calls, browser storage, printing or email links.
- The saved copy inside `finder.html` is the sample content. It is not regenerated from your workbook.
- The labels OFFICIAL, SENSITIVE and PROTECTED follow the Queensland Government classification scheme. The colours and label names are set in the page's script.

## Status

Tested in one Microsoft 365 tenant in December 2026, with the workbook in a different site from the page. SharePoint HTML pages and LiveData are new features and may change.

## Credit

Built by Lucien McKnight, DLGWV, Queensland Government. Sample content is illustrative only: the retention periods are examples, not disposal authorisations.
