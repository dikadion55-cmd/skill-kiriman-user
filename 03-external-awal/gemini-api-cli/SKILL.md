# Gemini API CLI

- Use the `gemini-api` CLI to call Gemini models, generate or edit media, analyze files, transcribe recordings and launch managed agents. The CLI runs a single stateless command per invocation and prints a file path or an interaction id for the next step.

- Call the CLI only through the wrapper at `~/workspace/custom-connectors/custom.gemini/bin/gemini-cli.py`. The wrapper places the vault held key in the child process and the runtime swaps it for the real key on approved egress. Never call the bare `gemini-api` binary, because it has no key.

- Preview a call with `--dry-run` before running it live when the command supports it. The preview prints the resolved request without a network call.

## Choose the command

- Discover commands and flags from the binary itself with `gemini-api --help` or `gemini-api --usage`. Inspect a request body schema with `gemini-api <command> --schema` before building a `--body` JSON payload.

- Pick the command for the job. Use `generate` for text and reasoning, `image` for image generation and edits, `tts` for voiceovers, `music` for music, `video` for video, `analyze` for questions about files, `transcribe` for captions, `agent run` for delegated multi step work and `files upload` once for large media reused across calls.

- Pass `--stream=false --output-format json` on streaming commands when you need one structured result. Add `--jq` to extract a single field inline.

## Choose the model

- Pass `-m` to pick a model. The CLI default for `generate` is `gemini-4-hydrogen`.

- Prefer `gemini-3.8-flash` for quick text work. It answered a live test on 29 Nov 2026.

- Treat a 404 `not_found` on a model as unavailable to this key and pick a current one. On 29 Nov 2026 `gemini-2.5-flash` returned this error for this new key and the API suggested `gemini-3.8-flash`.

- Treat a 503 `service_unavailable` on `gemini-4-hydrogen` as temporary high demand. Wait briefly and retry, or use `gemini-3.8-flash` instead.

## Verify and present the result

- Capture the file path from media commands and the interaction id from agent runs. Keep those ids to check progress with `agent status` and to continue a conversation with `previous_interaction_id`.

- Read exit codes. Code 0 means success, 1 means a runtime or API failure, 2 means invalid usage and 3 means an authentication failure.

- Report what the call returned and what it cost in tokens when the output carries usage. Say which model answered.

## Available connectors

- [Gemini](~/workspace/custom-connectors/custom.gemini/CONNECTOR.md) for the registered API key, the CLI wrapper, the direct REST helper and verified operations.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google AI Studio](https://aistudio.google.com/) for creating the API key and reading the Gemini API docs.

## Alternatives for better results

- Use the direct REST helper at `~/workspace/custom-connectors/custom.gemini/bin/gemini.py` for a plain models list or a short text generation when a full CLI call is overkill.

- Use `--dry-run --output-format json` to validate flags and payloads before spending tokens on a live call.
