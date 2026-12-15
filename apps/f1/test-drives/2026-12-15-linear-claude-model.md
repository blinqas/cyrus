# F1 test drive: Claude Code model for Linear sessions

- **Date:** 2026-12-15
- **Initial tested commit:** `ad87e52e6be8d6b72975c2c140b6380838caedf6`
- **Compatibility re-test commit:** `b270c4f122f2503a04fe33cbbf8ffeed609b25b2`
- **Result:** The model selection, reload, and resume scenarios passed. Claude Code rejected a primary model that matched its existing fallback.

## Setup

Built with `pnpm build` and created a disposable repository with `f1 init-test-repo`. A temporary F1 server used the normal EdgeWorker config watcher and the real Claude runner and Agent SDK. The worker used an isolated home, a loopback `ANTHROPIC_BASE_URL`, and a synthetic bearer token. The endpoint returned a fixed streamed reply from `/v1/messages`. No production credentials or external inference were used.

## Initial results

`f1 ping` and `f1 status` confirmed readiness. The drive used `f1 create-issue`, `f1 start-session`, and `f1 prompt-session` for Linear workflows and `f1 start-chat-session` for synthetic Slack mentions.

| Scenario | Observed |
| --- | --- |
| Start a Linear session with `linearModel` | The SDK options and endpoint request both used `fixture-linear-original`. |
| Supply a description selector or a provider/model label | `[model=claude-fixture-explicit]` and `claude/claude-fixture-label` each took precedence over `linearModel`. |
| Change `linearModel` on disk | The next new Linear session used `fixture-linear-updated` without a restart. |
| Write a whitespace-only model | The watcher rejected the reload. The next new Linear session still used `fixture-linear-updated`. |
| Set the `haiku` alias | The SDK received and Cyrus saved `haiku`; Claude Code requested `claude-haiku-5-5`. |
| Remove `linearModel`, then configure a repository model | The initial implementation used `fixture-repo-default` after the repository config reloaded, even with a global default set. The compatibility fix below restores the existing order. |
| Change each channel's model independently | Slack kept `fixture-slack-original` when the Linear model changed. After Slack changed to `fixture-slack-updated`, Linear kept `fixture-linear-updated`. Removing `linearModel` left the Slack choice in use. |
| Continue the original warm session, then resume it via a fresh query and a pre-warmed query | All three follow-ups used `fixture-linear-original` and the original Claude transcript ID. The saved worker state also contained `fixture-linear-original`. |

All 16 turns reached the loopback endpoint with the expected bearer token and completed with the fixture reply. `f1 view-session` displayed the Linear thoughts, prompts, and replies. The fixture explicitly stopped the runner before testing each resume path; the SDK logged the expected aborts for those stops. `f1 stop-session` succeeded, and the worker shut down gracefully.

## Compatibility re-test

The full drive ran again with `fixture-repo-default` and `fixture-global-default` configured throughout. A new Linear session used `fixture-global-default` before setting `linearModel`, and another new session used the same global default after removing `linearModel` without restarting the worker. While the setting was present, new sessions used it unless an explicit issue model took precedence.

All 16 turns completed against the authenticated loopback endpoint. The re-test also confirmed alias handling, blank-value rejection, Slack independence, and the same model and transcript ID across warm continuation and both resumed query paths. The session and worker stopped cleanly.

## Limits

An earlier run set `linearModel` to `sonnet` when Cyrus had also selected `sonnet` as the fallback. The SDK rejected those options before making an inference request. The existing fallback policy remains in effect.

The drive exercised cold and pre-warmed Claude queries within one EdgeWorker process and verified the saved model on disk. Legacy resume without a saved choice and non-Claude selection were covered by automated tests. F1's issue tracker and Slack dispatch were synthetic.

## Claude SDK 0.3.341 re-test

All 16 turns passed again at `abe73a23afbf4ae716ceed2e38bf77f6d04694d7` after merging the updated `main`. Explicit Linear selectors still took precedence, reload and removal stayed independent of Slack, and warm and cold continuations used the original model and Claude session ID. The re-test used the same authenticated loopback endpoint and synthetic events.
