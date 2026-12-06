## What and why

<!-- What changes, and why. Link the issue or the decision it implements. -->

## Checklist

- [ ] `npm test` and `npm run check` pass
- [ ] A changed response shape is checked against the app's example flows (`AGENTS.md`,
  "The contract with the app's example flows")
- [ ] Sample data stays made up (555-0100 to 555-0199, `example.com`), and nothing logs a
  caller's number, digits or a query string
- [ ] No secrets
- [ ] Security impact considered: the token check, input handling, new dependencies, CI
  permissions

## Security impact

<!-- "None", or what changed and why it is safe. -->
