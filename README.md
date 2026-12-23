# Zijun CHEN Academic Homepage

This is a Jekyll-powered academic homepage designed for GitHub Pages at `https://zchendg.github.io/`.

## What To Edit

- Main homepage content: `index.md`
- Sidebar profile data, links, and navigation: `_config.yml`
- Visual styling: `styles.css`
- Portrait: `assets/profile.jpg`
- CV: `assets/Zijun_CHEN_CV.pdf`

For routine updates, you usually only need to edit `index.md`.

## Quick Edits on GitHub

1. Sign in and open [Edit index.md](https://github.com/zchendg/zchendg.github.io/edit/main/index.md) or [Edit the sidebar](https://github.com/zchendg/zchendg.github.io/edit/main/_config.yml).
2. Edit the text. Keep the header between the first two `---` lines, heading IDs like `{#multi-reward}`, and style lines like `{: .venue}` in place.
3. Check the Markdown in **Preview**. The live site applies the Jekyll layout and styles.
4. Click **Commit changes...**, enter a short message, select the option to commit directly to `main`, and confirm.
5. Check [Actions](https://github.com/zchendg/zchendg.github.io/actions) for a successful Pages deployment, then refresh [the homepage](https://zchendg.github.io/).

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

## Editing Locally

Run `git pull --ff-only` before editing to pick up any changes made on GitHub.

After editing, run:

```bash
git add -- index.md
git commit -m "Update homepage content"
git push
```

Include any other files you edited in the `git add` command. GitHub Pages rebuilds the site automatically after a push.
