<h1 align="center">prune-github-notifications</h1>

<p align="center">
	Prunes GitHub notifications you don't care about, such as automated dependency bumps.
	🧹
</p>

<p align="center">
	<!-- prettier-ignore-start -->
	<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
	<a href="#contributors" target="_blank"><img alt="👪 All Contributors: 2" src="https://img.shields.io/badge/%F0%9F%91%AA_all_contributors-2-21bb42.svg" /></a>
<!-- ALL-CONTRIBUTORS-BADGE:END -->
	<!-- prettier-ignore-end -->
	<a href="https://github.com/JoshuaKGoldberg/prune-github-notifications/blob/main/.github/CODE_OF_CONDUCT.md" target="_blank"><img alt="🤝 Code of Conduct: Kept" src="https://img.shields.io/badge/%F0%9F%A4%9D_code_of_conduct-kept-21bb42" /></a>
	<a href="https://codecov.io/gh/JoshuaKGoldberg/prune-github-notifications" target="_blank"><img alt="🧪 Coverage" src="https://img.shields.io/codecov/c/github/JoshuaKGoldberg/prune-github-notifications?label=%F0%9F%A7%AA%20coverage" /></a>
	<a href="https://github.com/JoshuaKGoldberg/prune-github-notifications/blob/main/LICENSE.md" target="_blank"><img alt="📝 License: MIT" src="https://img.shields.io/badge/%F0%9F%93%9D_license-MIT-21bb42.svg" /></a>
	<a href="http://npmjs.com/package/prune-github-notifications" target="_blank"><img alt="📦 npm version" src="https://img.shields.io/npm/v/prune-github-notifications?color=21bb42&label=%F0%9F%93%A6%20npm" /></a>
	<img alt="💪 TypeScript: Strict" src="https://img.shields.io/badge/%F0%9F%92%AA_typescript-strict-21bb42.svg" />
</p>

## Usage

### CLI

`prune-github-notifications` can be run on the CLI with an auth token for _notifications_ access:

```shell
npx prune-github-notifications
```

#### CLI Options

| Option            | Type       | Default                                                                                                      | Description                                                                                             |
| ----------------- | ---------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| `--auth`          | `string`   | `process.env.GH_TOKEN` or executing `gh auth token`                                                          | Auth token for GitHub from [`octokit-from-auth`](https://github.com/JoshuaKGoldberg/octokit-from-auth). |
| `--bandwidth`     | `number`   | `6`                                                                                                          | Maximum parallel requests to start at once.                                                             |
| `--createdBy`     | `string[]` | -                                                                                                            | Thread author regular expressions to additionally filter to.                                            |
| `--label`         | `string[]` | -                                                                                                            | Issue or pull request label regular expressions to additionally filter to.                              |
| `--lastCommentBy` | `string[]` | -                                                                                                            | Latest comment author regular expressions to additionally filter to.                                    |
| `--help`, `-h`    | `boolean`  | `false`                                                                                                      | Prints a usage message and exits.                                                                       |
| `--reason`        | `string[]` | `["subscribed"]`                                                                                             | Notification reason(s) to filter to, or `any` to match all reasons.                                     |
| `--title`         | `string[]` | `["^(?:build\|chore)\(deps\): (?:(?:bump\|update) .+ to\|lock file maintenance)", "^Bump .+ from .+ to .+"]` | Notification title regular expressions to filter to.                                                    |
| `--watch`         | `number`   | `0`                                                                                                          | A seconds interval to continuously re-run this on, if truthy.                                           |

For example, providing all functional options on the CLI:

```shell
npx prune-github-notifications --bandwidth 10 --reason subscribed --title "^chore.+ update .+ to"
```

Pruning matching titles regardless of notification reason (e.g. `review_requested` from being a CODEOWNER):

```shell
npx prune-github-notifications --reason any
```

Pruning threads created by a specific bot, regardless of title:

```shell
npx prune-github-notifications --reason any --title ".*" --createdBy "^renovate\[bot\]$"
```

Pruning threads whose issue or pull request has a specific label, regardless of title:

```shell
npx prune-github-notifications --reason any --title ".*" --label "^dependencies$"
```

Pruning your own threads (`author` reason) whose latest comment is from a specific account:

```shell
npx prune-github-notifications --reason author --title ".*" --lastCommentBy "^codecov"
```

Pruning your own threads whose latest comment is from any `[bot]` account:

```shell
npx prune-github-notifications --reason author --title ".*" --lastCommentBy "\[bot\]$"
```

Running in watch mode to clear notifications every ten seconds:

```shell
npx prune-github-notifications --watch 10
```

Watch mode logs and retries after a failed run, such as when a network request or `gh auth token` lookup fails.
It exits with the error if three runs in a row fail.

#### Debug Logging

Set the `DEBUG` environment variable to `prune-github-notifications` to log details such as how many notifications were fetched, how many matched the filters, and which threads are being pruned:

```shell
DEBUG=prune-github-notifications npx prune-github-notifications
```

### Node.js API

```shell
npm i prune-github-notifications
```

```ts
import { pruneGitHubNotifications } from "prune-github-notifications";

await pruneGitHubNotifications({ auth: "gho_..." });
```

If a `process.env.GH_TOKEN` is set, then the `auth` parameter will default to it:

```ts
await pruneGitHubNotifications();
```

#### Node.js Options

Only `auth` is required, and only if a `GH_TOKEN` isn't available.

| Option          | Type          | Default                                                                                                      | Description                                                                |
| --------------- | ------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| `auth`          | `string`      | `process.env.GH_TOKEN`                                                                                       | GitHub authentication token with _notifications_ access.                   |
| `bandwidth`     | `number`      | `6`                                                                                                          | Maximum parallel requests to start at once.                                |
| `createdBy`     | `RegExp[]`    | -                                                                                                            | Thread author regular expressions to additionally filter to.               |
| `label`         | `RegExp[]`    | -                                                                                                            | Issue or pull request label regular expressions to additionally filter to. |
| `lastCommentBy` | `RegExp[]`    | -                                                                                                            | Latest comment author regular expressions to additionally filter to.       |
| `reason`        | `Set<string>` | `Set {"subscribed"}`                                                                                         | Notification reason(s) to filter to, or `any` to match all reasons.        |
| `title`         | `RegExp[]`    | `[/^(?:build\|chore)\(deps\): (?:(?:bump\|update) .+ to\|lock file maintenance)/, /^Bump .+ from .+ to .+/]` | Notification title regular expressions to filter to.                       |

For example, providing all options to the Node.js API:

```ts
await pruneGitHubNotifications({
	auth: "gho_...",
	bandwidth: 10,
	reason: subscribed,
	title: ["^chore.+ update .+ to"],
});
```

## Recipes

Suggested ways to keep `prune-github-notifications` running so notifications stay pruned without you having to think about it.

### GitHub Actions Workflow

A scheduled workflow can prune your notifications on a timer, even when your computer is off.
Store a token as a repository secret and run `npx prune-github-notifications` from a workflow such as `.github/workflows/prune-github-notifications.yaml`:

```yaml
jobs:
  prune:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-node@v7
        with:
          node-version: 24
      - env:
          GH_TOKEN: ${{ secrets.PRUNE_GH_TOKEN }}
        run: npx prune-github-notifications

name: Prune GitHub Notifications

on:
  schedule:
    - cron: "*/10 * * * *"
  workflow_dispatch: ~
```

Some things to know before setting this up:

- The GitHub notifications API [only supports personal access tokens (classic)](https://docs.github.com/en/rest/activity/notifications) with the `notifications` scope, not fine-grained tokens.
  The token is tied to your account, so keep the workflow in a personal repository (private, ideally) rather than one shared with a team.
- The `GH_TOKEN` environment variable is what `--auth` defaults to, so no other options are needed to authenticate.
- [Scheduled workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#schedule) run on a best-effort basis and may be delayed or dropped under high load, especially at the top of each hour.
  In a public repository, they're also disabled automatically after 60 days without repository activity.
  The `workflow_dispatch` trigger lets you run the workflow manually from the Actions tab.

### Watch Mode

If you'd rather keep a terminal open, [`--watch`](#cli-options) re-runs pruning on an interval without needing an external scheduler:

```shell
npx prune-github-notifications --watch 60
```

## Development

See [`.github/CONTRIBUTING.md`](./.github/CONTRIBUTING.md), then [`.github/DEVELOPMENT.md`](./.github/DEVELOPMENT.md).
Thanks! 🧹

## Contributors

<!-- spellchecker: disable -->
<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="http://www.joshuakgoldberg.com"><img src="https://avatars.githubusercontent.com/u/3335181?v=4&size=100" width="100px" height="100px" alt="Josh Goldberg"/><br /><sub><b>Josh Goldberg</b></sub></a><br /><a href="#tool-JoshuaKGoldberg" title="Tools">🔧</a> <a href="#maintenance-JoshuaKGoldberg" title="Maintenance">🚧</a> <a href="#ideas-JoshuaKGoldberg" title="Ideas, Planning, & Feedback">🤔</a> <a href="https://github.com/JoshuaKGoldberg/prune-github-notifications/commits?author=JoshuaKGoldberg" title="Code">💻</a> <a href="https://github.com/JoshuaKGoldberg/prune-github-notifications/issues?q=author%3AJoshuaKGoldberg" title="Bug reports">🐛</a> <a href="#content-JoshuaKGoldberg" title="Content">🖋</a> <a href="https://github.com/JoshuaKGoldberg/prune-github-notifications/commits?author=JoshuaKGoldberg" title="Documentation">📖</a> <a href="#infra-JoshuaKGoldberg" title="Infrastructure (Hosting, Build-Tools, etc)">🚇</a> <a href="#projectManagement-JoshuaKGoldberg" title="Project Management">📆</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://seve.blog"><img src="https://avatars.githubusercontent.com/u/1910070?v=4&size=100" width="100px" height="100px" alt="Severin Ibarluzea"/><br /><sub><b>Severin Ibarluzea</b></sub></a><br /><a href="https://github.com/JoshuaKGoldberg/prune-github-notifications/commits?author=seveibar" title="Documentation">📖</a> <a href="https://github.com/JoshuaKGoldberg/prune-github-notifications/commits?author=seveibar" title="Code">💻</a></td>
    </tr>
  </tbody>
</table>

<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->
<!-- spellchecker: enable -->

> 💝 This package was templated with [`create-typescript-app`](https://github.com/JoshuaKGoldberg/create-typescript-app) using the [Bingo framework](https://create.bingo).
