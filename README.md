# oss-log

<p align="center">
  <img src="docs/assets/project-banner.svg" width="880" alt="OSS Log: A daily record of issues checked and contributions made">
</p>

Daily log of my open-source contribution search. Each file under `log/<year>/` is one day's report: how many repositories and issues were scanned, how many candidates were checked, and why they were ruled out.

The search uses local models on my own GPU to rank open issues, then each candidate is checked by hand against the project's contribution rules before any work starts. Issues that are already claimed, already have a PR, or can't be tested properly are skipped rather than rushed.

My merged and open pull requests are listed on my [profile](https://github.com/Laihu08).

## How it uses GitHub

My OSS workflow uses GitHub’s GraphQL API through `gh api graphql` to find and evaluate open issues, track review activity on my pull requests, and refresh the open-source section of my portfolio. Local models help rank candidates. Before I start work, I check the project’s contribution rules, look for existing work, and make sure the change can be tested.
