# Mastering Markdown — Practical Reference

**Course:** Graduation Internship — Git & GitHub

**Institution:** Hubei University of Technology

**Purpose:** Practical demonstration of Markdown and GitHub Flavored Markdown.

---

## 1. Introduction to Markdown

Markdown is a lightweight markup language used to format plain text into readable and structured web content.

It is supported throughout GitHub, including:

- Repository documentation.
- README files.
- Issue descriptions and comments.
- Pull request descriptions and comments.
- GitHub Gists.

One of its main advantages is that documents remain readable even in their unrendered source form.

## 2. Headings

Markdown supports six heading levels.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

Heading levels establish a document hierarchy and improve readability.

## 3. Text Emphasis

Markdown supports several forms of text emphasis.

**Bold text**

*Italic text*

__Alternative bold syntax__

_Alternative italic syntax_

_Combining **italic and bold** formatting_

These formatting options allow important information to stand out without requiring complicated document editors.

## 4. Lists

### Unordered Lists

- Version control
- Repository management
- Branch management
  - Feature branches
  - Development branches
- Collaboration

### Ordered Lists

1. Initialize a repository.
2. Create or modify files.
3. Stage changes.
4. Commit changes.
5. Push changes to GitHub.

### Nested Lists

1. Local development
   - Modify source files
   - Inspect changes
2. Remote collaboration
   - Push branches
   - Review pull requests

## 5. Images

Markdown supports embedding images using the following syntax:

```markdown
![Alternative description](image-path)
```

The following diagram illustrates how Markdown is processed into readable documentation.

![Diagram showing the Markdown source, GitHub renderer and rendered output](../assets/markdown-workflow.svg)

Alternative text provides a textual description of the image and improves accessibility.

## 6. Hyperlinks

A hyperlink can be created using:

```markdown
[GitHub](https://github.com)
```

Example:

[Visit GitHub](https://github.com)

GitHub also automatically recognizes many plain-text URLs, such as:

https://github.com

## 7. Blockquotes

Blockquotes allow quoted information to be visually separated from normal paragraphs.

> Markdown makes it possible to create structured documents
> using simple, readable text notation.

Blockquotes can also be nested:

> Main quotation
>
> > Nested quotation

## 8. Inline Code

Use single backticks to display commands or technical terms within a paragraph.

For example, `git status` displays the current working-tree state.

Other examples include `git add`, `git commit`, and `git push`.

## 9. Code Blocks and Syntax Highlighting

Fenced code blocks allow multiline examples to be displayed clearly.

### Git Commands

```bash
git status
git add README.md
git commit -m "Update documentation"
git push origin main
```

### Python Example

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("GitHub"))
```

### JavaScript Example

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}

console.log(calculateTotal(10, 5));
```

Specifying a programming language after the opening backticks enables syntax highlighting on GitHub.

Code can also be indented by four spaces in Markdown.

## 10. GitHub Task Lists

GitHub Flavored Markdown supports interactive task lists.

- [x] Install and configure Git.
- [x] Create a local repository.
- [x] Practice commits and branching.
- [ ] Complete advanced Markdown exercises.
- [ ] Publish the final internship report.

Task lists are useful for tracking practical assignments and project progress.

## 11. Tables

Markdown tables are constructed using pipes and separator rows.

| Git Operation | Command | Purpose |
|---|---|---|
| Initialize | `git init` | Create a repository |
| Stage | `git add` | Stage modifications |
| Commit | `git commit` | Record changes |
| Fetch | `git fetch` | Retrieve remote updates |
| Push | `git push` | Publish local commits |

Tables provide a compact way to organize technical information.

## 12. GitHub References

GitHub recognizes several references and can convert them into clickable links.

### Commit SHA References

The following is a commit identifier from this repository:

87132ffee842150105821a6e4bfcd57ee884885b

GitHub can automatically link recognized commit SHA references to their corresponding commit pages.

### Issue References

Issues and pull requests can be referenced by number.

Examples:

- #1
- #2

A cross-repository reference can also be written using the repository owner and name.

Example:

`MohammedFassih/git-handbook-practice#1`

### Username Mentions

A GitHub username can be referenced using the @ symbol.

Example:

`@MohammedFassih`

A mention in an eligible GitHub conversation can notify the referenced user.

Note that the behavior of mentions and references depends on where the Markdown is written.

## 13. Automatic URL Linking

GitHub automatically converts recognized URLs into clickable links.

Example:

https://github.com/features

This makes references to external resources easier to read and access.

## 14. Strikethrough

Two tildes placed around text create strikethrough formatting.

Example:

~~This task has not been completed.~~

This is useful when documenting removed or outdated information.

## 15. Emoji

GitHub supports emoji using shortcodes.

Examples:

- :smile:
- :rocket:
- :+1:
- :tada:
- :warning:

Emoji can provide visual context in discussions and documentation when used appropriately.

## 16. Conclusion

Markdown provides a simple and efficient way to organize technical information.

GitHub Flavored Markdown extends basic Markdown with useful features such as task lists, tables, issue references, commit references, mentions and automatic URL linking.

Through this practical exercise, the different formatting techniques were explored in a structured document and combined with repository documentation.

Understanding Markdown is important for creating readable README files, documenting projects, communicating through issues and pull requests, and maintaining clear technical documentation.