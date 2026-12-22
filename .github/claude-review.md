# Troubleshooting Claude review

Open the failed `review the diff` job and expand `Report the review outcome`.
The workflow classifies errors locally on the runner. Keep full SDK output
disabled because the trace can contain prompts and tool inputs.

- If `Require the token` fails, check the `CLAUDE_CODE_OAUTH_TOKEN` Actions secret.
  A passing step only confirms that the value is present.
- For an authentication error, verify the account and refresh the secret with
  a token from `claude setup-token`. Use the interactive prompt from
  `gh secret set CLAUDE_CODE_OAUTH_TOKEN` to avoid shell history.
- For a usage limit, check the plan's reset time before retrying.
- If the action succeeds but nothing appears on the PR, check the delivery
  step for denied tool calls before changing the tool allowlist.

Test workflow changes on a new, non-draft PR from this repository after
the workflow lands on the default branch. Forks and Dependabot PRs skip review.
