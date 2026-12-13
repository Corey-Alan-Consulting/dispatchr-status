# Maintenance notes

Monitoring is a Cloudflare Worker in `worker/`. See the README for
[deployment](README.md#deployment) and [history](README.md#history).

- Workflows use only the read-only `GITHUB_TOKEN` and the Cloudflare repo
  secrets. Don't add a GitHub App or PAT back: nothing here writes to GitHub.
  The `dispatchr-status` App from the Upptime setup is retired.
- Don't re-add the Upptime workflows or `update-template`. They would
  overwrite the Worker setup.
