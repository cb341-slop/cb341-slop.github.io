# cb341-slop.github.io

Organization homepage and automatically updated project index for cb341-slop.

Jekyll generates the list from `site.github.public_repositories`, showing only repositories with an HTTP or HTTPS URL in their Website field. Project titles link to that page, with Source links afterward. Names, descriptions, and languages also come from GitHub metadata. Update those fields on each repository; no manual index edits are needed.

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
