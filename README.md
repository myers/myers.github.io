# my blog

Built with [Zola](https://www.getzola.org/). `mise install` gets the version pinned in `.tool-versions`.

## after a clone

```
mise install
pre-commit install
```

## new post

```
./bin/new_post "Title"
zola serve --drafts
```

The script creates a draft in `content/posts/`. Remove `draft: true` to publish it.
If you change the date, change `path` to match. The build stops if they disagree.

Tags go under `taxonomies`, for example `tag: [rust, wasm]`. Tag pages are made by Zola.

## layout

- `content/posts/`: the posts
- `templates/`: the theme, based off of https://github.com/poole/hyde
- `static/`: files copied to the site as they are. Images for posts go in `static/YYYY/MM/DD/`
- `_site/`: the built site, not committed

Posts from before the move to Zola may have an `extra.feed_id`. It keeps feed readers from showing them again.

## upgrading Zola

Nothing watches for new versions. Edit `.tool-versions`, then compare the built site before and after.
