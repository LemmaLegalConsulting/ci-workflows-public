# Shared Juror reviews for public Lemma repositories

This repository contains a reusable GitHub Actions workflow for public projects owned by LemmaLegalConsulting. It exclusively uses GitHub-hosted Ubuntu runners. It does not use a private self-hosted runner or cross-repository personal access token.

The workflow runs two independent reviewers sequentially, followed by combined/refereed results under the configured budget and consensus policy. It checks the caller's actual default branch and revalidates pull request eligibility. Automatic reviews are limited to ready, human-authored, same-repository PRs opened or marked ready, plus the explicit `ai-review` label. Fork PRs, drafts, bots, non-default branches and other events are excluded from automatic review. A manual preview is possible for an open same-repository PR targeting the default branch; publication is opt-in and still incurs model API credits.

## Install in a trusted public Lemma project

1. Configure Actions secrets `JUROR_OPENAI_API_KEY` and `JUROR_GEMINI_API_KEY` through GitHub's secret settings. Never put API keys in source code, workflows or logs. Both must be configured to start the review; missing/blank keys cause a successful skip before installation or inference.
2. Add the caller below at `.github/workflows/juror.yml`. Keep its immutable workflow commit pin. Do not add a static branch filter; the called workflow checks the repository's current default branch.
3. After merging the caller, manually dispatch against an open same-repository PR with publication unchecked to verify both model reports and the combined result without posting review comments.
4. Update the immutable pin deliberately after reviewing central workflow changes.

```yaml
name: Juror AI review

on:
  # Use the trusted base-branch workflow, not the PR's version.
  pull_request_target:
    types: [opened, ready_for_review, labeled]
  workflow_dispatch:
    inputs:
      pr_number:
        description: 'Open pull request number (same repository, targeting the repository default branch)'
        required: true
        type: string
      post_review:
        description: 'Publish a GitHub PR review (unchecked = preview in Actions; still uses API credits)'
        required: true
        default: false
        type: boolean

permissions:
  contents: read
  pull-requests: write

concurrency:
  group: juror-review-${{ github.event.pull_request.number || inputs.pr_number }}
  cancel-in-progress: false

jobs:
  review:
    uses: LemmaLegalConsulting/ci-workflows-public/.github/workflows/juror.yml@4cd19f094ce21d60a6b48c5a0c7130c8795393f4
    secrets:
      JUROR_OPENAI_API_KEY: ${{ secrets.JUROR_OPENAI_API_KEY }}
      JUROR_GEMINI_API_KEY: ${{ secrets.JUROR_GEMINI_API_KEY }}
```

This shared workflow has no arbitrary model/config overrides. Maintainers should keep the serial execution, model, eligibility and review policy in sync with equivalent internal versions where appropriate. Public workflow logs and PR comments are public; do not include confidential source material or personal information in public pull requests.
