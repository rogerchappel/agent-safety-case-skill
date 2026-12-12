# Agent Safety Case Skill

Draft reviewable safety cases before agent side effects.

This is a local-first agent skill package. It reads local fixtures, produces reviewable Markdown or JSON, and keeps all external side effects out of scope.

## Node.js support

Node.js 20 and later releases up to (but not including) 27 are supported. CI runs the release checks on every supported major line: Node.js 20, 21, 22, 23, 24, 25, and 26.

## Quickstart

```bash
npm ci
npm test
npm run smoke
node bin/cli.js --help
node bin/cli.js fixtures/send-plan.json --format=json
```

Run the full local release gate before opening a release PR:

```bash
npm run release:check
```

`npm run release:readiness` verifies the committed lockfile, package metadata, CLI bin metadata,
support docs, fixtures, examples, CI presence, and the npm files allowlist.
`npm run package:smoke` verifies the bin target and inspects the package contents
with `npm pack --dry-run`. This is a local packaging check only: it does not
create a tarball or publish anything to npm.

## Verification

Run the same checks used for release-readiness before publishing or opening a release PR:

```bash
npm ci
npm run check
npm test
npm run smoke
npm run release:check
```

The `package:smoke` step inside `release:check` already performs the local
`npm pack --dry-run` inspection; it does not publish the package.

## CLI

```bash
agent-safety-case <file> [--format=markdown|json] [--json]
```

## Examples

```bash
node bin/cli.js fixtures/send-plan.json
node bin/cli.js fixtures/send-plan.json --format=json
```

The default format is Markdown. `--json` is an alias for `--format=json`.
`--help` prints usage and exits successfully only as a standalone invocation.
Unknown options, unsupported format values, and invalid invocation syntax print
a diagnostic to stderr and exit with status 2.

## Safety Notes

- Reads local files only.
- Does not call external services.
- Does not approve, publish, send, or write outside stdout.
- Treat warnings as review prompts, not perfect policy enforcement.

## Parsing and risk boundary

The analyzer extracts `Action`, `Target`, `Intent`, `Rollback`, and `Approval`
from top-level JSON properties or line-oriented text. Text labels may be plain
(`Action: send email`) or Markdown-emphasized
(`- **Action:** send email`). Extracted values are normalized by removing
field syntax, quotes, and Markdown emphasis.

Top-level JSON field values must be strings or `null`. Objects, arrays,
booleans, and numbers are reported as `Invalid type: <type>` instead of being
coerced to text. Invalid fields are listed in JSON as
`completeness.invalidFields` and in the Markdown Completeness section; they
make the report incomplete and prevent `low` risk. JSON `null` remains a blank
value. The rule applies to every top-level JSON property, not only the five
supported fields: an object, array, boolean, or number anywhere in the top-level
object is a reported invalid field. Extra top-level properties with string
values (such as `"branch": "feature/x"`) are allowed and do not affect
completeness. Line-oriented Markdown and text field values are strings by
definition.

Completeness is deterministic across both input formats. A supported field
whose key or label is absent is rendered as `Not found`; a present field whose
value is empty, whitespace-only, or JSON `null` is rendered as `Blank`. JSON
results include `completeness.complete`, `missingFields`, `blankFields`, and
`invalidFields`,
and Markdown reports include the same information in a Completeness section.
All five supported fields must contain a value for a report to be complete.

Warnings use action-shaped, token-aware patterns. They recognize the existing
delete, publish, write, and payment-action families, plus human-readable send
actions such as `send email`, `send a message`, and `send_slack_message`.
Common imperative email, direct-message, post, upload, and deploy actions are
also recognized when paired with an action-specific target, including
`email the customer`, `post a message`, `upload_the_report`, and
`deploy-the-release`. Pull-request merge actions (`merge PR #42`) and public
repository creation actions (`create a public repository`) are recognized too.
Warning order is fixed by family rather than input order, so identical warning
families always produce identical risk and output.
Words that merely contain a warning term, such as `sender`, `publisher`,
`undeleted`, or `writable`, and related nouns such as `email policy`,
`deployment guide`, `pull request merge policy`, or `repository creation
requirements`, are not actions. Completed-history phrases such as `was merged`
and `was created` are also excluded. One or two distinct warning families
produce `review` risk; three or more produce `high` risk.
An incomplete report has at least `review` risk even when it has no warning
terms. A complete local plan with no warning terms remains `low` risk.

## Limitations

- V1 uses deterministic parsing and does not infer intent, negation, approval,
  or whether a named target is actually external.
- Action matching intentionally uses a finite verb-and-target vocabulary. Novel
  verbs, uncommon targets, and indirect phrasing may not produce a warning.
- It is designed for small local plans and run notes, not full transcript warehouses.
- Human review is still required before public reuse or external action.

## Release notes

Before tagging a release, confirm the smoke fixture still represents the intended workflow and summarize any changed output, limitations, or operator steps in the PR.
