# package-stats

Uses a GitHub Action to fetch download stats for my Python packages from https://pypistats.org/

Data from this repo is published as a database table here: https://datasette.io/content/stats

## How it works

The workflow runs once an hour. Each run fetches stats for the 1/24 of the packages that were fetched longest ago, as recorded in `last_fetched.json`, so every package is refreshed roughly once a day. The list of packages comes from `plugin_repos.yml` and `tool_repos.yml` in [simonw/datasette.io](https://github.com/simonw/datasette.io).
