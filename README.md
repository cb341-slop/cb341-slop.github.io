# cb341-slop.github.io

Organization homepage and automatically updated project index for cb341-slop.

Jekyll lists local artifact pages alongside public repositories with an HTTP or HTTPS Website URL from `site.github.public_repositories`. Project names open the demo, followed by a source link. No manual index edits are needed.

## Add an artifact

Create `<project-name>/index.html` with this header before the HTML:

```yaml
---
layout: null
artifact: true
title: My project
description: What the demo does.
---
```

Keep assets and companion pages in the same folder, use relative links, and include a favicon. Jekyll discovers the entry automatically; companion pages need no metadata. An optional `last_modified_at` timestamp populates the date column; otherwise it shows a dash. Push to deploy the page and refresh the index together.

For projects in separate repositories, update their GitHub description and Website fields.

## Development

Requires Ruby and Bundler. Run from this directory:

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000>. Repository discovery requires internet access.

```sh
bundle exec jekyll build
```

Edit `index.html` for layout and styling, and `_config.yml` for site settings.

## Deployment

Push this project to `cb341-slop/cb341-slop.github.io` on `main` and select **GitHub Actions** in **Settings → Pages**.

The workflow publishes to <https://cb341-slop.github.io> on pushes to `main`, daily at 05:23 UTC, or manually through **Actions → Publish repository index → Run workflow**. Changes in other repositories appear after the next successful build.

The workflow uses the built-in GitHub token. If GitHub disables scheduled runs after repository inactivity, re-enable the workflow in Actions.
