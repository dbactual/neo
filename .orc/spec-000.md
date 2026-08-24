# neo: OpenAI-compatible custom provider (z.ai)

## Goal

The user runs GLM models via a z.ai subscription (endpoint
`https://api.z.ai/api/coding/paas/v4`, OpenAI-compatible Chat Completions).
neo (source at `~/src/neo`, upstream `owainlewis/neo`) has no way to target a
custom OpenAI-compatible endpoint: its `openai` provider is hardcoded to
`https://api.openai.com/v1/responses` (Responses API), which z.ai does not
speak. Add a `custom` provider so any OpenAI-compatible endpoint works, then
make the user's command-line `neo` use z.ai. The patch is to be shaped as an
upstreamable contribution: fork → branch → push, **no PR opened**.

This is the prerequisite for the later (separate) task of adding neo as an orc
agent; that integration is explicitly out of scope here.

## Verified facts (do not re-derive)

- z.ai serves `GET $BASE_URL/models` (returned glm-4.5 … glm-5.3) and
  `POST $BASE_URL/chat/completions` (standard OpenAI shape, HTTP 200 with
  `choices[0].message.content`; messages may carry an extra `reasoning_content`
  field, which JSON-unmarshal ignores). Auth: `Authorization: Bearer <key>`.
- The key is already in the user's environment as `HAX_OPENAI_API_KEY`
  (`HAX_OPENAI_BASE_URL` holds the base URL above).
- neo already has the right transport: `internal/llm/chatcompletions.Client`
  (generic OpenAI-compatible client). The `openrouter` provider is a thin
  wrapper over it — copy that pattern.
- Local clone `~/src/neo` is on `main`, clean, at `51cbf4b`; origin is
  `ssh://git@github.com/owainlewis/neo.git`. GitHub CLI is authenticated as
  `dbactual` (https protocol for git operations).
- Currently installed binary `~/.local/bin/neo` is release v0.6.2; the user's
  `~/.neo/config.yaml` currently says `provider: openai` (left over from
  earlier testing — replace it, see Delivery).

## Design decisions

- **Provider name: `custom`** (config `provider: custom`). Rejected
  `openai-compatible` / `openai_compatible` as verbose in doctor output and
  session metadata; the `custom.base_url` key carries the meaning.
- **Auth via env var, per user decision (b)**: the key is read from an env
  var whose name defaults to `CUSTOM_API_KEY` and is overridable via config
  (`custom.api_key_env`), so the user's existing `HAX_OPENAI_API_KEY` works
  with zero secret duplication. This matches how every other neo provider
  takes its key (env, never the config file). No `api_key` plaintext config
  key.
- **New package `internal/llm/custom`** mirroring `internal/llm/openrouter`:
  a `New(...)` constructor returning `*chatcompletions.Client` plus a
  `Models(...)` helper. No changes to `chatcompletions` itself.
- **Model is required for `custom`** (validated config error if omitted) —
  there is no sensible default model for an arbitrary endpoint.
- **`/model` picker**: for the custom provider, populate from
  `GET $BASE_URL/models` (time-boxed like the OpenRouter fetch), falling back
  to the configured model on any error.

## Scope

- In: new `custom` provider (config, client, doctor, credentials check,
  `/model` picker source), tests, upstream docs (quick-start table row +
  config reference section), fork/branch/push to `dbactual/neo`, user's local
  `~/.neo/config.yaml` + rebuilt `~/.local/bin/neo`.
- Out: opening a PR against `owainlewis/neo`; any orc-side integration
  (README/config in the orc repo — a later task); changes to the `openai`
  provider or Responses API path; base-URL support for anthropic/google;
  touching `~/.neo/config.yaml` from within the patch (it is machine-local
  setup, not repo content).

## Implementation notes

Files to touch (all paths relative to `~/src/neo`):

1. `internal/config/config.go`
   - Add `Custom CustomBackend \`yaml:"custom"\`` to `Config`, where
     `CustomBackend struct { BaseURL string \`yaml:"base_url"\`; APIKeyEnv string \`yaml:"api_key_env"\` }`.
   - Validation in the existing validation pass:
     - `provider: custom` with empty `custom.base_url` → error
       `custom provider requires custom.base_url`.
     - `provider: custom` with empty `model` → error
       `custom provider requires model` (no default; do not add a case to
       `defaultModelFor`).
     - `api_key_env` empty → treated as `CUSTOM_API_KEY` (normalize at load).
   - `knownProvider`: add `"custom"` (also unblocks
     `subagents: {provider: custom}`).
   - Update the `Provider` field doc comment to list `"custom"`.
2. New `internal/llm/custom/client.go` (mirror `openrouter/client.go`):
   - `const ProviderName = "custom"`.
   - `New(baseURL, apiKeyEnv, defaultModel string) (*chatcompletions.Client, error)`:
     resolve key from the named env var (error must name the env var, in the
     style of `OPENAI_API_KEY is not set`); join endpoint as
     `strings.TrimSuffix(baseURL, "/") + "/chat/completions"`; set
     `ProviderName: "custom"`, `DefaultModel`, `MaxRetries: 4`,
     `BaseDelay: 500 * time.Millisecond` (match openrouter).
   - `Models(ctx, httpClient, baseURL) ([]customModel, error)`: GET
     `baseURL + "/models"`, decode `{data: [{id, ...}]}`, sort by id. Model
     struct can mirror openrouter's (ID/Name/Description) with Name
     defaulting to the id.
3. `cmd/neo/provider.go`
   - `newProvider`: `case "custom": return custom.New(cfg.Custom.BaseURL, cfg.Custom.APIKeyEnv, cfg.Model)`.
     Import path `github.com/owainlewis/neo/internal/llm/custom`.
   - `checkedProvider`: no extra work (no subscription path) — verify the
     fallthrough is correct rather than adding a case.
   - `providerCredentialPresent`: `case "custom": return strings.TrimSpace(os.Getenv(cfg.Custom.APIKeyEnv)) != ""`.
   - Model picker (around `openRouterModelChoices`, ~line 265): when the
     active provider is `custom`, fetch choices from `custom.Models` with the
     same time-boxed fetch + fallback-to-configured-model behavior as the
     OpenRouter path.
   - `sessionBackend`/`sessionProviderID`: `"custom"` is already a stable
     provider id — no mapping needed; confirm no special-casing required.
4. `cmd/neo/doctor.go`
   - Provider known-provider switch (~line 69): add `"custom"` so it reports
     pass with detail `custom`.
   - Credentials switch (~line 78): add `case "custom"` checking the env var
     (fail with detail naming the env var when missing).
5. Tests (match existing style — table-driven, `httptest` where HTTP is
   involved; see `internal/llm/openrouter/client_test.go` and
   `internal/config/config_test.go`):
   - config: custom without base_url errors; custom without model errors;
     api_key_env default normalization; `knownProvider("custom")`.
   - custom client: `New` reads the named env var and errors naming it when
     absent; endpoint joins with/without trailing slash on base URL.
   - `Models`: decodes `{data:[...]}`, sorts, errors on non-200.
   - provider wiring: `newProvider` returns a client whose `Name()` is
     `custom` and endpoint is derived (assert via exported fields).
6. Docs (upstream-quality, concise, match existing voice):
   - `website/src/content/docs/docs/quick-start.md`: add a "Custom
     OpenAI-compatible endpoint" row/short section (env var named by
     `custom.api_key_env`, default `CUSTOM_API_KEY`).
   - `docs/developer/config.md`: document `provider: custom`, `custom.base_url`,
     `custom.api_key_env`, required `model`, and that subagents may pin it.

Conventions: single `provider` switch additions; no new top-level config
keys beyond the scoped `custom:` block; errors name the offending key/env
var; no plaintext secrets in config, logs, or docs.

Git delivery (exact steps):
1. `cd ~/src/neo && git fetch origin && git switch -c custom-openai-compatible-provider origin/main`
   (branch from upstream main, not stale local main).
2. `gh repo fork owainlewis/neo --clone=false` (creates `dbactual/neo` if absent).
3. `git remote add fork https://github.com/dbactual/neo.git` (https matches
   the gh git protocol; name it `fork`, keep `origin` untouched).
4. Commit in reviewable units (suggested: (a) config + custom package +
   tests, (b) cmd/neo wiring + doctor + picker + tests, (c) docs). Run
   `go vet ./... && go test ./...` before each push.
5. `git push -u fork custom-openai-compatible-provider`. **Do NOT open a PR
   against owainlewis/neo.**

Local machine delivery (not in the repo):
- Rebuild the user's CLI: `go build -o ~/.local/bin/neo ./cmd/neo` (replaces
  release v0.6.2; acceptable — the user wants command-line neo working with
  z.ai).
- Replace `~/.neo/config.yaml` with:

  ```yaml
  provider: custom
  model: glm-5.3
  custom:
    base_url: https://api.z.ai/api/coding/paas/v4
    api_key_env: HAX_OPENAI_API_KEY
  ```

## Acceptance criteria

- `printf 'Reply with exactly: PONG' | ~/.local/bin/neo run --timeout 60s`
  prints a response containing `PONG` and exits 0, using z.ai (glm-5.3) —
  i.e. the real key, real endpoint, no OPENAI_API_KEY involvement.
- In a scratch git repo, a `neo run` prompt asking it to create a file and
  commit results in a new commit (build-contract smoke: stdin prompt, cwd
  edits, git commit, exit 0).
- `neo doctor` shows provider `custom` as pass and credentials as pass.
- Missing `custom.base_url`, missing `model`, and missing env key each fail
  fast with an error naming the missing thing (verified by test).
- `go vet ./...` and `go test ./...` pass in `~/src/neo` on the branch.
- Branch `custom-openai-compatible-provider` exists on `dbactual/neo`
  (fork), pushed with the commits above; **no PR exists** against
  `owainlewis/neo` (verify with `gh pr list -R owainlewis/neo -A dbactual`).
- The user's interactive `neo` (TUI) starts against z.ai and `/model` lists
  the glm models (interface-level check; manual, in-terminal).
