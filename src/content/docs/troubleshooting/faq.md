---
title: FAQ
description: Common questions about Vault CMS, Obsidian, and the Astro workflow.
sidebar:
  order: 1
---

### Does Vault CMS work with any Astro theme?

Yes. Vault CMS is headless: it manages Markdown in your content folder and does not change theme templates. For **Starlight**, **Chiri**, **Slate**, and others, use a [preset](/get-started/presets/) when the installer asks, or pass `--template`.

### Do I need Obsidian?

Yes. Vault CMS is a preconfigured Obsidian vault plus plugins. Download Obsidian at [obsidian.md](https://obsidian.md).

If you'd rather not use Obsidian, [Zeku](https://zeku.dev) is a standalone desktop app from the same developer. It opens your Astro project directly and edits the same Markdown files. It never touches the `.obsidian` folder, so you can switch between the two or use both on one project. Zeku is paid, with a 14-day free trial; Vault CMS stays free.

### Which version of Obsidian do I need?

Use Obsidian 1.16 or later. Older versions still open the vault, but they can't rename tags on their own. See [Obsidian version](/get-started/installation/#obsidian-version) to check yours and update.

### What happened to Tag Wrangler?

Vault CMS stopped including it in December 2026, because Obsidian 1.16 renames, moves, and nests tags on its own. Right-click a tag in the Tags view to use it. If you're on an older version of Obsidian, update Obsidian, or install Tag Wrangler yourself from **Settings > Community plugins**.

### Is Vault CMS free?

Yes. Vault CMS is open source (MIT). Some bundled plugins from the same author offer optional [Patreon](https://patreon.com/davidvkimball) support.

### Where is my content stored?

As `.md` files in your Astro content directory (often `src/content/`). No Vault CMS database, files on disk and in Git.

### Can I use Vault CMS on multiple machines?

Yes. Clone the repo, run the installer on each machine if needed, and open the same vault path in Obsidian.

### How do I update Vault CMS?

From your project directory:

```bash
npx create-vaultcms
```

This refreshes `.obsidian` and `_bases`. Your Markdown content in collections is not removed by that process, still use Git and backups as usual.

### Does Vault CMS support MDX?

The workflow targets `.md`. Astro Composer can expose `.mdx` in the explorer via settings; you can still author MDX manually if your theme uses it.

### What is `_bases`?

It contains `Home.base`, which powers the CMS-style home grid. Do not delete `_bases` if you want that view.

### Can I use Vault CMS without Git?

You can edit locally without Git, but one-click publish from Obsidian expects a remote. Without Git, copy or deploy files by another path.

### How do I reopen the setup wizard?

`Ctrl/Cmd + P` → **Vault CMS: Open Wizard**.

### Where can I get help?

- [Discord](https://discord.gg/gyrNHAwHK8)  
- [GitHub Issues](https://github.com/davidvkimball/vaultcms/issues)  
- [Common issues](/troubleshooting/common-issues/)
