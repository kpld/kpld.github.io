# kpld.github.io

Personal blog of Li Bo — FFmpeg / ijkplayer / Media3 private-protocol
streaming players, Android TV / set-top boxes, desktop C++.

Built with Jekyll (minima theme) and served by GitHub Pages at
https://kpld.github.io. No custom plugins; everything runs on the
default GitHub Pages Jekyll.

## Adding a post

1. Create a file in `_posts/` named `YYYY-MM-DD-your-title-slug.md`.
2. Start it with front matter:

   ```yaml
   ---
   layout: post
   title: "Your Title"
   description: >-
     One or two sentences; used in search results and link previews.
   date: YYYY-MM-DD
   tags: [ffmpeg, android]
   ---
   ```

3. Write Markdown below the front matter and push. GitHub Pages builds
   and publishes automatically, usually within a minute or two. The post
   appears at `https://kpld.github.io/YYYY/MM/DD/your-title-slug/`.

## Local preview (optional)

```sh
bundle exec jekyll serve
```

Not required — pushing and checking the live site is fine for small edits.
