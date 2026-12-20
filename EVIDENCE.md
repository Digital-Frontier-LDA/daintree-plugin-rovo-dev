# Evidence — `digitalfrontier.rovo-dev` draft

Static contract for this draft. Checked **2026-12-12 UTC** from the public pages below, read-only. No Rovo Dev CLI or ACLI was executed, no account was touched, and no Daintree schema-validation run was performed for this draft (validation is a later, independent step on a disposable copy).

## 1. Vendor sources (dated)

| # | Page | What it establishes |
| --- | --- | --- |
| V1 | <https://support.atlassian.com/rovo/docs/install-and-run-rovo-dev-cli-on-your-device/> | Rovo Dev CLI **extends Atlassian CLI (ACLI)**; the executable is **`acli`**. The CLI requires a **separately authorized Atlassian environment and an eligible entitlement**. ACP, npm identity, backend routing, credits and authentication were **not** exercised or claimed. |
| V2 | <https://support.atlassian.com/rovo/docs/rovo-dev-cli-commands/> | "Run Rovo Dev CLI": **`acli rovodev run`** for interactive use; **`acli rovodev run [instruction]`** for a single noninteractive instruction. No vendor-published first-prompt flag for the interactive TUI is evidenced. Worktree, web, YOLO and serve are separate, excluded surfaces. |
| V3 | <https://support.atlassian.com/rovo/docs/manage-sessions-in-rovo-dev-cli/> | "Restoring a session": **`--restore`** = latest session in the current workspace; **`--restore <session UUID>`** = a specific session in that workspace; `/status` displays the UUID. This does **not** establish: a stable id printed on quit (so Daintree could capture one), a cross-workspace restore, or that bare `acli rovodev run` is fresh under the user's settings. |
| V4 | <https://support.atlassian.com/rovo/docs/manage-rovo-dev-cli-settings/> | Optional `auto_restore` and an experimental workspace-state sync that can offer a repo state change. Provider, remote access, permission, context and session behaviour remain held. **Nothing from these settings is declared in the manifest.** |
| V5 | <https://developer.atlassian.com/cloud/acli/changelog/> | Rovo Dev **can be updated independently of the ACLI base** from the ACLI **1.3.0-stable** entry onward. A newer base ACLI version is not, by itself, a statement about the extension's version; no proprietary parser source is claimed; a matched binary/extension version, distribution identity and literal parsing are gated later proof. |

## 2. Daintree sources

| # | Source | What it establishes |
| --- | --- | --- |
| D1 | Daintree plugin schema, pinned at `https://raw.githubusercontent.com/daintreehq/daintree/65dbea3a71e9cf6dc4f312cea5387f400000689e/schemas/plugin.schema.json` | The immutable `$schema` pinned in `plugin.json`; this exact verified URL is the authority for the manifest. |
| D2 | Daintree agent-registration contract (`contribution-points.md`, Agents — Shipped (minimal tier)) | `agent:register` is the required capability. `executableNames: []` claims no bare name (a bare lowercase `command` would otherwise claim its own name — here `acli`, which must stay generic). `initialPromptForm` with `["{prompt}"]` in a mode means "the prompt replaces it, quoted as one argument"; `caveat` "exits-after-reply" records that the CLI answers and exits and "changes nothing about the launch". Without a `resume` block, Daintree captures no id and adds no resume arguments. the manifest declares no `permissionBypassArgs` (no bypass flags are used or declared by this draft). |
| D3 | Same contract, First prompt and Session resume sections | Quoting keeps the prompt one argument, but whether the CLI reads a leading `-` as an option is up to the CLI's parser. `["--", "{prompt}"]` protects a positional prompt **on a CLI that honours `--`**; whether the Rovo Dev CLI honours it is unevidenced, so no `--` is declared. |
| D4 | Daintree source `shared/types/agentSettings.ts:1017–1021, 1146–1153` | A launch call's caller flags are appended **after the complete prompt form**: base args, then the complete prompt form, then the caller's suffix flags. The vendor parser's role for those suffix tokens is unknown and no literal terminator is documented, so no claim is made that the suffix flags become positional arguments. |

## 3. The three planes

**CLI support (V1–V5).** Interactive: bare `acli rovodev run`. One-shot: `acli rovodev run [instruction]`. Explicit resume, user-driven: `--restore` (latest, current workspace) and `--restore <session UUID>` (same workspace). Independent extension updates (V5).

**Daintree argv projection (this draft).** `command: acli`, `args: ["rovodev", "run"]`; a prompt-bearing launch in either mode appends the prompt as one additional quoted operand; a prompt-less launch adds nothing. `executableNames: []` keeps `acli` unclaimed. That is the whole runtime surface. Case-by-case record: `fixtures/launch-v1.json` (inert, not packaged).

**Future admission holds (not in the manifest).**

| Held item | Reason held |
| --- | --- |
| Leading-option prompt data; literal `--` as prompt data (both modes; fixtures 010–011) | Whether the vendor parser reads such data as an option, as a literal terminator, or as prompt data is unproven in the cited pages; no literal terminator is documented. Held by offline admission, shared across both modes. |
| Caller suffix flags | Appended after the complete prompt form (D4); the vendor parser's role for the suffix tokens is unknown and no literal terminator is documented, so it is not claimed that they become positional arguments. No flag is declared or implied. |
| Base-only ACLI / wrong-command plane | `acli` is the base executable; whether an install without the extension accepts `rovodev` is vendor-side (V1). No fallback command is declared. |
| Automatic session resume (id capture, quit command) | No stable id-on-quit is documented (V3); `auto_restore` is optional vendor-side (V4). Explicit `--restore` evidence (V3) is recorded in the fixtures as **vendor behaviour only**, separate from Daintree's automatic resume, which this plugin does not perform. |
| `--yolo` / permission bypass | Excluded vendor surface (V2); no bypass flag is used or declared by this draft. |
| Output-pattern detection, worktree/web/serve | Excluded surfaces (V2); no pattern is evidenced for agent-state detection. |

## 4. What is not claimed

- **No account or activation claim.** Authorization and entitlement are the vendor's (V1); this plugin neither provisions, reports, nor gates on them.
- **No runtime claim.** Nothing was executed against `acli`; every behavioural statement above is a quotation of the dated pages, not an observation.
- **No version claim for the proprietary extension** (V5): base ACLI and extension version are independent; no npm/PyPI identity, no `packages` or `nativePaths` in the manifest.
- **No detection or state claim** (see holds above).
- **No copied assets.** `icons/rovo-dev.svg` is an original mark; the agent `color` is a neutral choice.
