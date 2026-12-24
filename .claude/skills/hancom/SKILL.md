---
name: hancom
description: >-
  Make and change Hancom Office (한/글) documents, HWPX or HWP: write a report, plan, notice or letter from notes or a manuscript, fill in a form someone sent, change parts of an existing document, write new content in the look of another document, or convert between HWP and HWPX.
  Use it whenever the result is to be a 한/글 file, even when the user only says 한글 문서 or names no format while working on one.
  Typical requests include 한글 문서로 만들어줘, hwp로 저장, hwpx, 한컴 문서, 한글로 보고서 써줘, 이 한글 양식 채워줘, 이 한글 파일 서식대로 써줘, 한글 문서 표만 고쳐줘, hwp로 변환.
  Not for only reading, searching or summarizing such files, or for Word, PowerPoint, Excel or PDF output.
---

# hancom

Deliver HWPX unless the user asks for HWP, which `rhwp convert` makes from it.

## The look of a new document

`${CLAUDE_SKILL_DIR}/references/sample.hwpx` is the user's design system as a document: heading levels, item levels, emphasis, boxes, tables, charts and a one-page overview diagram, each with a line saying when it is used, and an index of elements and styles at the end. They chose its look over brighter and more colourful ones, and want their documents to look related whatever they are for. So a new document takes its fonts, sizes, colours and elements from this file, as many as the content calls for.

A form, a model document or an existing file the user gives has its own look, and that one holds instead.

A kind of document whose form is set by rule or custom, such as an official letter (공문), a contract or minutes, follows that custom in its look as well as its structure. Its readers expect plain black text, and the sample's colours and highlights look out of place to them.

## Seeing the result

`rhwp` (on PATH; releases at https://github.com/edwardkim/rhwp/releases) draws, reads and edits HWP and HWPX and converts between them. This Mac has no Hancom editor, so its drawing is the only one you can look at, and a document that passes every structure check can still have a table split from its heading or a page holding two lines. How far the drawing can be trusted:

- `rhwp export-pdf` with `--font-path "/Applications/Hancom Office HWP Viewer.app/Contents/Resources/Hnc/Shared/TTF/Install"` draws in Hancom's own fonts. `export-png` takes the option too but draws the same picture without them, in fallback fonts where some symbols vanish.
- Where lines break matches Hancom closely. Page breaks do not: text Hancom has not laid out itself, which is everything you write, can come out longer than it is, as when a dense 20-page document was drawn as 34 pages, and has not been seen to come out shorter. So a page that seems to spill may well fit, and spilling alone is no reason to cut the user's text or shrink their type.
- Charts are drawn without their value labels, and a pie with every slice in the first slice's colour, even when the file is right and Hancom shows both. That difference is not a fault to repair in the document.

What the drawing cannot settle, page breaks and the page numbers typed into a contents page above all, only the user's own Hancom shows.

The Hancom viewer on this Mac is the app the user reads their documents in. Opening a file there takes over their screen, and quitting or killing it closes whatever they had open.
