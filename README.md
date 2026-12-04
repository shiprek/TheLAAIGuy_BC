# The LA AI Guy — Business Central Extensions

Per-tenant extensions for Microsoft Dynamics 365 Business Central, built and shipped with [Microsoft AL-Go for GitHub](https://github.com/microsoft/AL-Go). The repo is a worked example of full push development: every change is a pull request that builds, is analysed and reviewed, merges, and deploys itself to DEV. A `release` branch then promotes the same commit to TEST.

Author: [The LA AI Guy](https://www.thelaaiguy.com) · GitHub [shiprek](https://github.com/shiprek). Shared for review; no license is granted.

## The apps

Each app has its own folder and `app.json`. AL-Go finds and builds every app folder on its own.

### `LeadExtension` — LAAI Leads (ids 50100–50149)

Lead tracking and website intake management. It adds:

- Lead tracking and lead-to-customer conversion
- A separate Website Intake entity for Squarespace submissions
- Review workflow for new and existing customers
- Controlled creation of open sales quotes and sales orders
- Website-origin and intake-reference fields on sales documents
- CSV import matching the 21-column `Website Intakes` Google Sheet export
- API pages for leads, website intakes and customer posting groups

### `TimeEntry` — LAAI Time Entry (ids 50150–50199)

A `LAAI Time Entry` table, list page and API page for recording time against a customer and project. A codeunit posts an open entry to the project through a job journal line, and another puts it on the resource's time sheet as a project line, then submits, approves and posts that line.

### `StandardAPI` — LAAI Standard API (ids 50200–50249)

Two read-only API pages over standard Business Central tables: `LAAI Job Ledger Entry API` (`jobLedgerEntries`) and `LAAI Time Sheet Line API` (`timeSheetLines`). The `LAAI Std API Read` permission set grants read access only.

## How a change ships

```mermaid
flowchart LR
    A[Pull request into main] --> B[AL-Go build with CodeCop and UICop]
    B --> C[CodeRabbit review, status required]
    C --> D[Merge]
    D --> E[CI/CD on main deploys DEV]
    E --> F[Fast-forward release to the validated commit]
    F --> G[Run CI/CD manually on release]
    G --> H[Publish To Environment deploys TEST]
```

1. **Pull request.** Every change to `main` arrives as a pull request. The branch ruleset blocks direct pushes, force-pushes and deletion of `main`.
2. **Build and analysis.** The AL-Go **Pull Request Build** workflow compiles every app against a pinned Business Central artifact, with the CodeCop and UICop analyzers on. Its **Pull Request Status Check** must pass.
3. **Automated review.** CodeRabbit reviews every pull request. Its **CodeRabbit** status must pass, and every review thread must be resolved before merge.
4. **Merge.** Agent pull requests auto-merge once those required checks pass and the threads are resolved.
5. **DEV.** The **CI/CD** workflow runs on each push to `main`, builds the apps and deploys them to the DEV sandbox on its own (continuous deployment). A merge that changes only Markdown files, or only workflow files other than `CICD.yaml`, does not start it.
6. **Promote.** After DEV is validated, `release` is fast-forwarded to the exact commit that was validated in DEV.
7. **TEST.** **CI/CD** is run manually on `release`, because a push to `release` does not start it. **Publish To Environment** then deploys that build to the TEST sandbox. TEST accepts deployments only from `release` and is never deployed automatically. The procedure is to promote only a commit that has passed DEV.

### PROD

PROD only accepts deployments from the `release` branch. This is set in `DeployToPROD.Branches` and in the PROD GitHub Environment's deployment branch policy, and the PROD GitHub Environment requires Shiprek's approval before a deployment runs. PROD gets the same `release` commit and build already validated in TEST; nothing is rebuilt.

1. Validate the release in TEST (the steps above).
2. Run **Publish To Environment** from the `release` branch with environment `PROD` and, as app version, the exact version number TEST received (the version of the CI/CD build the TEST publish deployed, shown in its artifact names), not `current`. `current` picks the newest CI/CD build, so a later run on the same commit would change what PROD gets. Nothing may be committed to `release` and no new CI/CD run may finish on `release` between the TEST publish and the PROD publish; if one does, validate that build in TEST again first.
3. Approve the deployment when GitHub asks.

Prerequisites (one-time, owner's steps):

- The GitHub `PROD` environment, with a deployment branch policy that allows only `release` and Shiprek as required reviewer.
- The AUTHCONTEXT app granted in BC PROD's **Microsoft Entra Applications**.
- The PROD AuthContext secret (`PROD_AuthContext`), stored as an environment secret on the GitHub `PROD` environment, never as a repository secret. The workflow's Initialization job reads secrets without the environment's approval gate, so a repository secret would reach PROD's credentials before anyone approves.

The AL is drafted by an AI agent (pull requests titled "Agent draft: …", authored by `laai-agent[bot]`). It lands only through these reviewed, checked pull requests. The repo's rules ([AGENTS.md](AGENTS.md)) say agent-written AL is never edited by hand: a finding is fixed in the agent's next draft, not patched in place.

## Engineering practices

- **Analyzers in every build.** `enableCodeCop` and `enableUICop` in `.github/AL-Go-Settings.json`.
- **Pinned BC artifact.** `.AL-Go/settings.json` pins the sandbox version the build compiles against, so builds are repeatable and hit the artifact cache.
- **Extensible enums.** The `LeadExtension` enums and `LAAI Time Entry Status` are `Extensible = true`, so another app can add values. The review notes flag `LAAI Time Type` as still closed.
- **Versioned API pages.** Every API page has a publisher, group and `APIVersion` (`v1.0`), and is `Extensible = false`, so a breaking change means a new version.
- **Integration events.** `LAAI Website Intake Mgt`, `LAAI Post Time Entries` and `LAAI Time Sheet Entries` raise `OnBefore`/`OnAfter` events with `IsHandled`, so other apps can extend them.
- **Permission sets.** Each app ships its own permission sets, including read-only ones for API access.
- **App-only auth for data loads.** The **Import Leads** and **Apply BC Config** workflows request a GitHub OIDC token and exchange it for a Business Central token through federated credentials. No client secret is stored.
- **Written review.** [docs/code-review.md](docs/code-review.md) records a structure and standards review of the AL and what the next drafts should change.

## Operations

Build, deploy, and data-load steps are in [docs/operations.md](docs/operations.md).
