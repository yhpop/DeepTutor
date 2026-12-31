# Self-hosted DeepTutor: integration cases

Field observations from a customized 1.8.0 web install on macOS, compared with [dev at f7f4b12](https://github.com/HKUDS/DeepTutor/tree/f7f4b12fc489f88ac7237d8fcf0c0ff1217048a1). This is a contributor's note, not an upstream roadmap or an installer. The code reviews below stand on their own.

## Reproduced on dev

| Case | Smallest useful check | Where it went |
| --- | --- | --- |
| Handoff | Two identical partial chunks in one message must both survive, without an inserted paragraph. A new step or tool boundary must still split the text. | [PR 4189](https://github.com/HKUDS/DeepTutor/pull/4189) |
| Video Lesson | Compile and narrate one draft, find an overlap, then interrupt the repair. Preserve the matched source, player and voice. Never report a failed first write as a lesson. | [Bug 4190](https://github.com/HKUDS/DeepTutor/issues/4190), [PR 4191](https://github.com/HKUDS/DeepTutor/pull/4191) |
| Codex | The configured HTTP read timeout and the classification of an exhausted request are separate. The read timeout already follows the setting in this checkout. | [Timeout work](https://github.com/HKUDS/DeepTutor/pull/3976), [remaining case](https://github.com/HKUDS/DeepTutor/issues/3341#issuecomment-8251792047) |

### Offline reproducer: losing the transport category

Run from a development checkout with a disposable `DEEPTUTOR_HOME`. No login, network request or provider key is needed. Setting the retry budget to zero isolates the final error conversion. This is different from [deciding whether to retry](https://github.com/HKUDS/DeepTutor/pull/3091).

```python
import asyncio
from unittest.mock import patch

from deeptutor.services.llm.exceptions import LLMError, LLMProviderTransportError
from deeptutor.services.llm.factory import _raise_for_error_response
from deeptutor.services.llm.failover import is_switchable
from deeptutor.services.llm.provider_core.openai_codex_provider import OpenAICodexProvider


async def probe():
    client = OpenAICodexProvider()
    error = LLMProviderTransportError("Codex transport request failed.")
    with patch.object(client, "chat", side_effect=error):
        result = await client.chat_with_retry(
            messages=[{"role": "user", "content": "ping"}], retry_delays=()
        )
    try:
        _raise_for_error_response(result, client, "openai_codex")
    except LLMError as mapped:
        print(type(error).__name__, is_switchable(error))
        print(type(mapped).__name__, is_switchable(mapped))


asyncio.run(probe())
```

On the pinned commit: `LLMProviderTransportError True` becomes `LLMAPIError False`. The same happens for a pre-output stream. A fix should carry the category, not raw exception details. Respect the configured fallback list. Once output or a tool action has started, do not replay. A provider that charges separately should never be added implicitly. Record the effective timeout, phase, and whether any output escaped, not prompts or headers.

## What worked outside the core

- **Agents.** A prototype checked the expected identity before and after a distinct, short request per connection. Counting names alone cannot establish this. Bind a supported profile by reference, verify the expected identity, then check the reply under both **Who answers** and **Ask subagent**. A missing profile should not silently use the machine default. Keep chat model selection separate from delegation. On a switch before output, preserve permitted task context or explicitly decline the switch. A service process missed locally installed CLIs that worked in an interactive shell. Its search path mattered. [OpenCode 2.x note](https://github.com/HKUDS/DeepTutor/issues/3245#issuecomment-8251789543).
- **Model and service choices.** Inherit the chat model for tasks unless the operator pins an override. Verify with a model switch, not two equal initial values. Keep a shared provider connection independent of image generation so changing an image profile does not disconnect voice, embeddings, search or retrieval. Show the billing route alongside the model and distinguish measured usage from a bill.
- **Hosted retrieval.** [4192](https://github.com/HKUDS/DeepTutor/issues/4192) is deliberately read-only. In a separate sync experiment, one folder held the originals. A watcher and periodic reconciliation compared hashes and stable remote IDs. Reuse on rename, verify a replacement before retiring an old version, and distinguish an evicted cloud placeholder from deletion. Do not delete an unknown remote file. A PDF fixture retrieved text, a formula and a table; text in one embedded bitmap was missed. A citation count alone does not establish coverage.
- **Search.** [4193](https://github.com/HKUDS/DeepTutor/issues/4193) is for an explicitly configured API connection. An answer plus usable citations can avoid another synthesis call. If filtering drops a source, invalidate the dependent answer, not just its link. This also matters when the same search is exposed via MCP.
- **Media.** [4194](https://github.com/HKUDS/DeepTutor/issues/4194) separates a generated lesson from an optional example. Keep a receipt with requested and delivered dimensions, duration, aspect ratio and source frame rate. A successful download is not a quality verdict; an upscale or frame conversion is not native generation. If an export is pending, check the original job rather than submitting it twice. In a prototype the lesson paused while the demonstration played. A tool can import an exported clip without putting browser automation in the renderer.

## One acceptance case for external learning clients

Read the current objective, defer it, later resume **that exact deferral**, then check both the report and the learner's history. On this checkout the defer response has a revision and map; resume requires `deferred_at` from the objective report. Returning the committed timestamp with the mutation would avoid another read. An older resume must still fail if a newer deferral exists.

A local CLI and an MCP server shared operations for reading progress, scheduling reviews, and managing task-board cards. Discovery via OpenAPI did not, by itself, test the workflows. Useful boundaries for a supported surface: a discoverable operation list, actor attribution distinct from the learner, explicit permission per operation, revocation and a dry run for scheduled writes. A read-only client should stay read-only. A module inventory should distinguish an unprobed renderer from one that failed its probe.

## What should stay local

The service manager, private tunnel, power policy, account data, browser profiles, class materials and reminder schedule belong to the deployment. For upgrades, check the installed version and integration compatibility, then replay a small synthetic workflow on a copy. A live health endpoint does not prove that the search connector, background sync or a saved lesson still works. The existing [plugin manifest](docs-for-dev/PLUGINS.md) already covers tools and capabilities. The open question is whether a worker can supply a provider choice in Settings with its own health check and lifecycle, without patching an installed package.

## Follow-up PRs and issues

Additional items filed after the initial revision above (pinned at `fceb447d` for earlier references):

| Area | Item | Summary |
| --- | --- | --- |
| Mastery API | [PR 4195](https://github.com/HKUDS/DeepTutor/pull/4195) | Return `deferred_at` from the objective defer endpoint (acceptance case above; related to [#1604](https://github.com/HKUDS/DeepTutor/discussions/1604)). |
| LLM failover | [PR 4196](https://github.com/HKUDS/DeepTutor/pull/4196) | Preserve scalar error category and HTTP status across retry exhaustion (follow-up to [#3341](https://github.com/HKUDS/DeepTutor/issues/3341) and the offline reproducer above). |
| Search moderation | [PR 4197](https://github.com/HKUDS/DeepTutor/pull/4197) | Fall back to an official OpenAI catalog connection for Moderation when no env var is set. |
| Agents / CLI | [Feature 4198](https://github.com/HKUDS/DeepTutor/issues/4198) | Expose Antigravity CLI (`agy`) as an LLM provider with per-connection profile isolation (related to [#3672](https://github.com/HKUDS/DeepTutor/discussions/3672)). |
| External automation API | [Feature 4199](https://github.com/HKUDS/DeepTutor/issues/4199) | Global cron CRUD API, revocable admin service tokens, and task-board card deletion (related to [#1604](https://github.com/HKUDS/DeepTutor/discussions/1604)). |
| Subagent discovery | [Bug 4200](https://github.com/HKUDS/DeepTutor/issues/4200) | Subagent CLI detection misses `~/.local/bin` and user tool dirs under stripped daemon `PATH`. |
| Usage ledger | [Feature 4201](https://github.com/HKUDS/DeepTutor/issues/4201) | Log non-LLM API calls (embeddings, search, images, audio, vector stores) in `usage.sqlite3`. |
| Codex transport | [Bug 4202](https://github.com/HKUDS/DeepTutor/issues/4202) | `OpenAICodexProvider` creates a new `httpx.AsyncClient` per request with minimal transport diagnostics. |
