# Zijun CHEN Academic Homepage

This is a Jekyll-powered academic homepage designed for GitHub Pages at `https://zchendg.github.io/`.

## What To Edit

- Main homepage content: `index.md`
- Sidebar profile data, links, and navigation: `_config.yml`
- Visual styling: `styles.css`
- Portrait: `assets/profile.jpg`
- CV: `assets/Zijun_CHEN_CV.pdf`

For routine updates, you usually only need to edit `index.md`.

## Updating Papers

Add new work at the top of **Preprints** or **Publications** in `index.md`.
Copy an existing entry, including its `{: .venue}` line. Give the title a short,
unique ID such as `{#multi-reward}`. Use `[multi-reward RL](#multi-reward)` in
News to link to it. When a paper is published, move the entry to Publications
and keep its ID so existing links still work.

Check [Google Scholar](https://scholar.google.com/citations?user=byIEd5sAAAAJ)
and the publisher or arXiv record for new versions. The list is maintained by hand.

## Markdown Editing Notes

Section headings use explicit anchors so the navigation links keep working:

```markdown
## About Me {#about}
```

Lists can receive a style class with Kramdown syntax:

```markdown
- **Jan. 2026** News item text.
{: .news-list}
```

Skills are also a normal Markdown list with a class:

```markdown
- Python
- PyTorch
{: .tags}
```

## Publishing Changes

After editing, run:

```bash
git add .
git commit -m "Update homepage content"
git push
```

GitHub Pages will rebuild the site automatically. The page should update at `https://zchendg.github.io/` after a short delay.
