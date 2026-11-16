
## Summary

Use this reference to find common Markdown formatting syntax when writing notes in Joplin Desktop for Windows.

Markdown uses simple characters to format text, create lists, insert links, and organize information. The examples below show the syntax to enter in a note.

<img width="860" alt="Joplin Desktop in split view, showing Markdown syntax in the left editor (1) and the corresponding formatted output in the right preview (2), including headings, lists, a checkbox, and a hyperlink" src="https://github.com/user-attachments/assets/6cb346f4-7c28-47b7-abae-55a47c10811f" />

*Figure 1. Markdown syntax in the Joplin editor (1) and its formatted output in the preview (2).*
 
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

> **Note:** Add a space after the `#` character when creating headings. Enter a horizontal rule on a separate line.

## Lists and Checkboxes

| Format | Markdown syntax | Use |
|---|---|---|
| Bulleted list | `- First item` | List items without a specific order |
| Numbered list | `1. First step` | List items in a sequence |
| Unchecked item | `- [ ] Review notes` | Create an incomplete checklist item |
| Checked item | `- [x] Review notes` | Mark a checklist item as complete |

For numbered lists and checkboxes, place each item on its own line.

## Links and Images

| Format | Markdown syntax | Use |
|---|---|---|
| Link | `[Joplin](https://joplinapp.org)` | Create a clickable text link |
| Image | `![Description](image-url)` | Insert an image with alternative text |

Replace `image-url` with the image's actual address or supported resource path.

## Tables

Use vertical bars (`|`) to separate columns and hyphens (`-`) to separate the header row from the table content.

Example:

```markdown
| Topic | Status |
|---|---|
| Lecture Notes | Complete |
| Assignment Ideas | In progress |
```

This creates a table with two columns: **Topic** and **Status**.

## Notes About Markdown in Joplin

- Joplin supports CommonMark syntax along with additional Markdown features.
- In the Markdown editor, formatting such as headings and bold text is shown as you type, while the Markdown characters stay visible.
- To see the formatted note next to your text, press **Ctrl+L** until the editor and the preview appear side by side.
- Joplin also provides a Rich Text editor, which lets you apply formatting visually.
- Some advanced Markdown features depend on plugins or application settings.

For additional syntax and supported features, see the [official Joplin Markdown Guide](https://joplinapp.org/help/apps/markdown/).

## Related topics

- [[How to Create a Note]]
