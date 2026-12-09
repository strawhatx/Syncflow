# Contributing to Syncflow

Thanks for helping. Syncflow keeps third-party integrations healthy after launch, and the fastest way to make it better is to add or fix the provider **you** depend on.

> Syncflow is early. Some commands below describe the planned setup and will be finalized with v0.1. If something doesn't work, open an issue. That's a contribution too.

## Ways to contribute

| Contribution | Effort | Where to start |
|---|---|---|
| Share an integration failure story | 5 minutes | [Discussions](https://github.com/strawhatx/syncflow/discussions) |
| Report a bug or a wrong token rule | 10 minutes | [New issue](https://github.com/strawhatx/syncflow/issues/new/choose) |
| **Add a provider** (most wanted) | ~30 minutes | [Add a provider](#add-a-provider), below |
| Improve docs or examples | Any | Edit the file and open a PR |
| Core changes (token manager, health checks, API) | Larger | Open an issue first so we can agree on the approach |

Looking for something to pick up? See issues labeled [`good first issue`](https://github.com/strawhatx/syncflow/labels/good%20first%20issue) and [`provider wanted`](https://github.com/strawhatx/syncflow/labels/provider%20wanted). Comment on the issue so nobody duplicates your work.

## Add a provider

A provider tells Syncflow how one API handles OAuth tokens and how to check that a connection is healthy. It's one folder with one YAML file. **No C# needed** for standard OAuth 2.0 APIs.

### 1. Create the folder

```
providers/
  xero/
    provider.yaml   # required
    README.md       # required: how to create an app and get credentials
    fixtures/       # required: recorded responses for tests
    Hooks.cs        # optional: only for non-standard behaviour
```

Copy `providers/_template/` to get started.

### 2. Fill in `provider.yaml`

```yaml
id: xero                         # lowercase, no spaces; becomes the folder name
name: Xero
docs: https://developer.xero.com/documentation/guides/oauth2/overview
auth:
  type: oauth2
  authorize_url: https://login.xero.com/identity/connect/authorize
  token_url: https://identity.xero.com/connect/token
  scopes: [offline_access, accounting.transactions]
tokens:
  access_ttl: 30m                # how long an access token lasts
  refresh_rotates: true          # does each refresh return a new refresh token?
  refresh_idle_limit: 60d        # unused refresh tokens expire after this
  revoked_errors: [invalid_grant]
api:
  base_url: https://api.xero.com/api.xro/2.0
health:
  request: GET /Organisation     # cheap call that proves the connection works
  every: 15m
```

**The token rules matter most.** They're what keep connections alive. For each value under `tokens`, link the provider's official docs in your `README.md`. Don't guess; if the docs don't say, leave a comment in the YAML and mention it in your PR.

### 3. Record fixtures

Add JSON files to `fixtures/` for these cases:

- `token-success.json`: a successful token response
- `refresh-success.json`: a successful refresh (include the new refresh token if it rotates)
- `refresh-revoked.json`: the error the provider returns for a revoked or expired refresh token
- `health-success.json`: a successful health-check response

**Remove all real tokens, IDs and customer data** before committing. Replace them with obvious fakes like `"fake-access-token"`.

### 4. Validate and test

```bash
# check the YAML against the schema
docker compose run --rm syncflow validate providers/xero

# replay the fixtures: connect, refresh, rotate, revoke
docker compose run --rm syncflow test-provider xero
```

Both must pass with **no live credentials**. CI runs the same commands on your PR.

Optional but appreciated: test against a real sandbox account and say so in the PR.

### 5. Open a pull request

- Title: `feat(providers): add Xero`
- Link the provider's token docs
- Note anything unusual (non-standard errors, short idle limits, rotation quirks)

See [past provider PRs](https://github.com/strawhatx/syncflow/pulls?q=is%3Apr+%22feat%28providers%29%22) for examples.

## Development setup

You'll need Docker. For core changes you'll also need the .NET 10 SDK.

```bash
git clone https://github.com/strawhatx/syncflow
cd syncflow
cp .env.example .env          # set SYNCFLOW_ENCRYPTION_KEY to any 32+ character string
docker compose up -d          # starts Syncflow and PostgreSQL
```

Run the tests:

```bash
dotnet test
```

## Pull request guidelines

- Keep PRs small and focused: one provider or one fix per PR.
- Titles follow [Conventional Commits](https://www.conventionalcommits.org/): `feat(providers): …`, `fix(tokens): …`, `docs: …`.
- Add or update tests for behaviour changes.
- Never commit real credentials, tokens or customer data.

**Our promise:** a first review within 48 hours. If we haven't responded, leave a comment on the PR to remind us.

## Recognition

Every merged contributor is credited in the release notes and the README contributors list. Provider authors are listed in that provider's README.

## Security issues

**Don't open a public issue for a vulnerability.** Follow [SECURITY.md](SECURITY.md) to report it privately.

## Code of conduct

Be kind and assume good intent. We follow the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Harassment or disrespect isn't tolerated.

## Questions

Ask in [Discussions](https://github.com/strawhatx/syncflow/discussions). There are no silly questions, and your question probably helps the next person too.
