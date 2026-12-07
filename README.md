# tribunal-review

GitHub Actions bot for certified 3-person PR review: was it AI-made, and has a human actually read it?

Vote on a PR with:

    /tribunal ai=yes|no|partial read=yes|no

- Latest vote per person counts; PR author, bots and non-writers can't vote (or set `TRIBUNAL` to a fixed panel).
- Votes reset on new commits.
- 3 distinct `read=yes` votes => commit status `tribunal/certified` = success. Make it a required check in branch protection.
- Majority AI verdict => label `tribunal:ai-generated` / `tribunal:ai-assisted` / `tribunal:human-authored`, plus `tribunal:human-read` when certified.
- Bot keeps one summary comment updated.

Install: copy `.github/workflows/tribunal.yml` into your repo.

License: 0BSD
