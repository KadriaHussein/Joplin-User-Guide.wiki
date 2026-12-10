## Summary

Use this reference to find the Markdown syntax for common formatting when you write notes in Joplin Desktop for Windows.

Markdown uses simple characters to format text, create lists, insert links, and organize information. Each table shows what to type in your note and what you get.

In Figure 1, the editor on the left shows the Markdown you type, and the preview on the right shows how your formatted note looks.

<img width="900" alt="Joplin Desktop in split view. On the left, the editor shows Markdown syntax for headings, bold and italic text, a bulleted list, a checkbox, and a link. On the right, the preview shows the same content formatted" src="https://github.com/user-attachments/assets/35e1eb7f-a4b4-4ec9-b510-a88c66e6cd47" />

*Figure 1. Markdown in the editor, on the left, and the formatted preview, on the right.*

## Text Formatting

| Format | Markdown syntax | Result |
|---|---|---|
| Heading 1 | `# Course Notes` | Large heading |
| Heading 2 | `## Week 1` | Second-level heading |
| Heading 3 | `### Key Concepts` | Third-level heading |
| Bold | `**Important**` | **Important** |
| Italic | `*Remember*` | *Remember* |
| Bold and italic | `***Very important***` | ***Very important*** |
| Inline code | `` `GET /notes` `` | Code-formatted text |
| Blockquote | `> Important information` | Quoted text |
| Horizontal rule | `---` | Divider between sections |

> **Note:** Add a space after the `#` character when you create a heading. Enter a horizontal rule on its own line.

## Lists and Checkboxes

| Format | Markdown syntax | Use |
|---|---|---|
| Bulleted list | `- First item` | List items in no particular order |
| Numbered list | `1. First step` | List items in a sequence |
| Unchecked item | `- [ ] Review notes` | Add a checklist item that isn't done yet |
| Checked item | `- [x] Review notes` | Mark a checklist item as done |

For numbered lists and checkboxes, put each item on its own line.

## Links and Images

| Format | Markdown syntax | Use |
|---|---|---|
| Link | `[Joplin](https://joplinapp.org)` | Add a clickable text link |
| Image | `![Description](image-url)` | Insert an image with alternative text |

Replace `image-url` with the image's address or with a resource path that Joplin supports.

## Tables

Use vertical bars (`|`) to separate the columns, and hyphens (`-`) to separate the header row from the rest of the table.

Example:

```markdown
| Topic | Status |
|---|---|
| Lecture Notes | Complete |
| Assignment Ideas | In progress |
```

This creates a table with two columns: **Topic** and **Status**.

## Notes About Markdown in Joplin

- Joplin supports CommonMark syntax, plus some additional Markdown features.
- In the Markdown editor, you see formatting such as headings and bold text as you type, and the Markdown characters stay visible.
- To see your formatted note next to your text, press **Ctrl+L** until the editor and the preview appear side by side.
- If you prefer to format text visually, you can use the Rich Text editor instead.
- Some advanced Markdown features depend on plugins or on your settings.

For more syntax and supported features, see the [official Joplin Markdown Guide](https://joplinapp.org/help/apps/markdown/).

## Related topics

- [[What Is Joplin]]
- [[How to Create a Note]]