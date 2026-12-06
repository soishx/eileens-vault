# Eileen's Notes

A personal study-notes website for **AP Computer Science A** (Java), written while I was in high school and published as a static site.

🔗 **Live site:** https://eileens-notes.pages.dev/

## What's on the site

- Six core notes: Basics, Array, ArrayList, 2D Array, Writing Classes, and Searching and Sorting
- An overview of Java compile-time and runtime errors
- A short list of common careless mistakes and easy-to-miss details for the exam

The notes are mostly in English, with some Chinese annotations on the points I found hardest. They go into more detail on tricky topics and exam pitfalls, and stay brief on the basics.

## How it's built

- [Quartz v4](https://quartz.jzhao.xyz/) static site generator (TypeScript, Node.js)
- Notes written in Markdown with [Obsidian](https://obsidian.md/), using wiki-style internal links
- Version-controlled on GitHub and deployed as a static site on Cloudflare Pages
- Customized theme colors and a dual created/modified date display

## Run locally

Requires Node.js 22 or newer.

```bash
npm ci
npx quartz build --serve
```

Then open http://localhost:8080.

## Credits and license

Built on [Quartz](https://github.com/jackyzha0/quartz) by Jacky Zhao, released under the MIT License (see `LICENSE.txt`). The notes in `content/` are my own.
