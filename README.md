# TokHive PR review

The GitHub Actions side of [TokHive](https://tokhive.ai) PR review. TokHive reviews your pull requests in your own GitHub Actions, with the model and settings you choose in the TokHive console, and comments on them as the TokHive bot. Model calls are billed by tokens to your TokHive balance, like any other API request.

## Setup

You do not need to copy anything from this repository by hand.

1. In the TokHive console, open **PR Review** and connect GitHub. This installs the TokHive GitHub App on your account or organization.
2. Turn review on for a repository. The App opens a pull request that adds `.github/workflows/tokhive-review.yml` (the same as [`examples/tokhive-review.yml`](examples/tokhive-review.yml)).
3. Merge that pull request. From then on, every pull request that is opened, updated, reopened or marked ready for review is reviewed. Drafts are not.

Model, review style, focus areas and whether pull requests from bots are skipped are set in the console and apply to every repository.

To run the review again, comment `/tokhive review` on the pull request. The pull request's author and anyone with write access to the repository can do this.

If your repository has a `REVIEW.md` at its root, TokHive gives it to the model as the repository's own review guidelines (its first 10,000 characters). It is read from the pull request's base branch, so a pull request cannot change the rules it is reviewed by.

## How it works

The workflow in your repository calls the reusable workflow [`.github/workflows/review.yml`](.github/workflows/review.yml) in this repository. For each pull request it:

1. Asks GitHub for an OIDC token and presents it to TokHive. The token proves which repository and workflow the request comes from, so no API key or secret is stored in your repository.
2. Receives from TokHive the model to use and a key that works for this run only and expires within 40 minutes.
3. Checks out the pull request and reviews the change with [open-code-review](https://github.com/alibaba/open-code-review) (a pinned release, verified against its checksums).
4. Hands the findings to TokHive, which posts them as one review on the pull request.

TokHive starts the workflow itself: when a pull request is opened or updated, the TokHive GitHub App runs it through `workflow_dispatch` on your default branch, with the pull request's number. That works for pull requests from forks too, and does not depend on `pull_request_target`, which GitHub blocks on public repositories by default. Workflow files set up before December 3, 2026 also trigger on `pull_request_target`; they keep working, and turning review off and on for the repository in the TokHive console replaces them with the current file.

Because the run belongs to your default branch, GitHub lists it in the repository's Actions tab rather than on the pull request page. Each run is named after its pull request, such as "TokHive PR review #46 Fix the login redirect"; the review itself is posted on the pull request.

The pull request's code is only read. Nothing from it is built, installed or run. Review rules come from TokHive, never from files in the pull request.

The workflow needs `contents: read` and `id-token: write`. It does not need, and does not get, permission to write to your repository; TokHive posts the review through the GitHub App.

Runner minutes are your own: on private repositories, the job counts against your GitHub Actions allowance. A review has 30 minutes. If a run does not finish in time, or never reports back because Actions is disabled, it shows as timed out in the TokHive console.

## Turning it off

Turn review off for the repository in the TokHive console, or delete `.github/workflows/tokhive-review.yml`. If you uninstall the GitHub App, the workflow finds the repository disconnected and stops without reviewing.

## License

[MIT](LICENSE). The workflow downloads [open-code-review](https://github.com/alibaba/open-code-review), which is under the Apache License 2.0.
