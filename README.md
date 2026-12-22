# [**HideOut**](https://ivorypawn.github.io/)

[Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod/) + Github Pages.

The following blog post was a great help in layouts and other overrides:
*[Overview of Hugo/PaperMod, modifying PaperMod, and comparison to al-folio](https://jessewei.dev/blog/2023/papermod/)*

## commands

Initialize the theme after cloning:

```sh
git submodule update --init --recursive
```

Use Hugo 0.172.4 (the version used to generate this site). PaperMod requires
Hugo 0.158.0 or newer. Restart the server after installing the theme or changing
the Hugo executable.

```sh
hugo new notes/Test/index.md
hugo new diary/yyyy-mm-dd/index.md

hugo
hugo server
```

If using the project-local Windows executable:

```powershell
.\.tools\hugo\hugo.exe new --kind chat diary/yyyy-mm-dd/index.md
.\.tools\hugo\hugo.exe
.\.tools\hugo\hugo.exe server --renderToMemory
```

### Chat-log article template

Create a chat-log style article using the `chat` archetype (`archetypes/chat.md`):

```powershell
.\.tools\hugo\hugo.exe new --kind chat diary/yyyy-mm-dd/index.md
```

- Set `layout: "chat"` and define reusable `speakers` in front matter (`name`, `role`, `avatar`, `initials`, `theme`, `own`, or custom `avatar_bg` / `avatar_color` / `dark_avatar_bg` / `dark_avatar_color`).
- Write turns with `{{< chat-turn speaker="me" >}}...{{< /chat-turn >}}` (or shorthand `{{< chat-turn "me" >}}`). Blank lines split paragraphs into separate bubbles.
- Use `{{< chat-note >}}...{{< /chat-note >}}` for scene breaks or annotations, and `{{< chat-bubble >}}...{{< /chat-bubble >}}` inside a turn to keep multiple Markdown blocks in a single bubble.

If `hugo version` still reports an older Chocolatey installation, update it
from an administrator PowerShell:

```powershell
choco upgrade hugo-extended --version=0.172.4 --yes
hugo version
```
