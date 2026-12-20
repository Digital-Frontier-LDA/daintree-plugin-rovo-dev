# Rovo Dev for Daintree

A Daintree plugin that registers **Rovo Dev** as a named, launchable agent. Rovo Dev is Atlassian's development CLI; the executable is **`acli`** (Atlassian CLI, ACLI), with `rovodev run` as the command. This plugin teaches Daintree the launch shape only. It ships no code, no views, no settings and no build step: one manifest and one original icon.

Attribution: **Digital Frontier** (maintainer). This is a neutral registration of an existing vendor CLI. Nothing here is a Daintree application of Rovo Dev's own data, and no Atlassian branding asset is included.

## What the plugin declares

| Field | Value | Why |
| --- | --- | --- |
| Manifest id | `digitalfrontier.rovo-dev` | Digital Frontier's publisher namespace. |
| Agent id / name | `rovo-dev` / `Rovo Dev` | Named agent entry in Daintree's registry. |
| `command` | `acli` | The bare binary the vendor documents as the executable. |
| `args` | `["rovodev", "run"]` | The documented launch command. |
| `executableNames` | `[]` | Deliberately empty: `acli` is a generic base-CLI name, so Daintree must not claim it for this agent when someone runs a plain `acli` session. Detection of running processes is not claimed. |
| `initialPromptForm` | interactive and headless both `["{prompt}"]` | The prompt travels as a bare positional after `run`, the way the vendor documents a single instruction. |
| `caveat` (both modes) | `exits-after-reply` | Records how the CLI behaves in the prompted mode; it changes nothing about the launch. |
| `color` | `#1A87FD` | Neutral agent colour, not a claim about the vendor's palette. |
| `iconId` | `./icons/rovo-dev.svg` | An original, monochrome mark drawn for this plugin. |
| Capability | `agent:register` | The only capability a plugin agent needs. Nothing else is requested. |
| `engines.daintree` | `>=0.54.0` | Open-ended lower bound. |

What is **not** declared, and why:

- **No `resume` block.** Daintree would capture a session id from output the CLI prints at quit and add resume arguments on restore. Rovo Dev's documented resume is flag-based and user-driven (`--restore`, below), with no documented id-on-quit to capture. Declaring a resume block would be an unvetted runtime claim, so automatic resume is held out.
- **No `permissionBypassArgs`.** The vendor's YOLO surface is a separate, excluded surface; no bypass flag is used or declared by this draft.
- **No `detection` patterns.** No vendor-documented output pattern is treated as evidence of working/waiting states.
- **No `packages` / `nativePaths`.** The install channel is the vendor's, and no guessed npm or PyPI identity is asserted. The agent is resolved from `PATH` like any bare command.
- **No settings.** The CLI's optional settings (auto-restore, experimental workspace-state sync) are the user's; nothing from them is surfaced or defaulted here.

## Three planes: CLI support, Daintree projection, held items

Keep these three apart; confusing them is how an unvetted runtime claim gets written into a manifest.

**1. CLI support (vendor, dated 2026-12-12 UTC).** From the official Rovo Dev CLI documentation:

- `acli rovodev run` — interactive use.
- `acli rovodev run [instruction]` — a single, noninteractive instruction.
- `acli rovodev run --restore` — restore the latest session in the current workspace.
- `acli rovodev run --restore <session UUID>` — restore a specific session in that workspace; `/status` displays the UUID.
- Rovo Dev CLI updates independently of the ACLI base (from the ACLI 1.3.0-stable changelog entry onward). A base ACLI version is not, by itself, a statement about the extension's version or behaviour, and no parser source is claimed.

**2. Daintree argv projection (this plugin).** What the manifest actually does: Daintree launches `acli` with `rovodev run`, and a launch that carries a prompt appends the prompt as exactly one extra argument, quoted as one operand. A launch with no prompt adds nothing. That is the entire runtime surface of this plugin. `fixtures/launch-v1.json` records this projection case by case, and is inert data (not loaded, not packaged).

**3. Admission holds (future, unvetted).** Behaviours the vendor docs do not settle are held out of the manifest rather than guessed:

- Leading-option prompt data, and the literal `--` as prompt data (both modes, held by offline admission): whether the CLI's parser reads such data as an option, as a literal terminator, or as prompt data is unproven in the cited pages, and no literal terminator is documented. The projection keeps it as one trailing quoted operand; no runtime-protection claim is made, and no `--` is declared.
- Caller suffix flags: they are appended after the complete prompt form (Daintree `shared/types/agentSettings.ts:1017–1021, 1146–1153`); the vendor parser's role for the suffix tokens is unknown with no literal terminator documented, so it is not claimed that the flags become positional arguments. No flag plane is wired.
- A base ACLI without the extension: the argv is unchanged and the subcommand's availability is the vendor's install surface.
- Automatic session resume (id capture, quit command): no stable id-on-quit is documented, so it stays held. The explicit `--restore` forms remain the user's to type in the CLI.
- YOLO / permission bypass: a separate, excluded surface; no bypass flag is used or declared.
- State detection, worktree, web, serve surfaces: excluded.

## What this plugin does not claim

- No account, entitlement or activation state: the CLI requires a separately authorized Atlassian environment and eligible entitlement, and the vendor's docs are the authority for that. This plugin neither provisions nor reports it.
- No runtime behaviour beyond the argv above: no detection, no resume, no bypass, no MCP, no data surface.
- No version equivalence between the ACLI base and the Rovo Dev extension.

## Files

| Path | Role | Packaged |
| --- | --- | --- |
| `plugin.json` | The manifest (the whole plugin). | yes |
| `README.md` | This file. | yes |
| `icons/rovo-dev.svg` | Original monochrome agent mark. | yes |
| `.dntrignore` | Packaging exclusions. | — |
| `EVIDENCE.md` | Dated vendor-doc evidence and the static contract this draft was written against. | no |
| `fixtures/launch-v1.json` | Inert case table for the launch projection. | no |

## Verification status

This draft is static. It has not been executed: no launch, no `acli` invocation, no schema-validation run, no pane was opened. The manifest was written against the pinned Daintree schema and the dated vendor pages named in `EVIDENCE.md`; a separate disposable-copy validation pass is the intended next step.
