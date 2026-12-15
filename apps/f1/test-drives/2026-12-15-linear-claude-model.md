# F1 test drive: Claude Code model for Linear sessions

- **Date:** 2026-12-15
- **Tested commit:** `ad87e52e6be8d6b72975c2c140b6380838caedf6`
- **Result:** The model selection, reload, and resume scenarios passed. Claude Code rejected a primary model that matched its existing fallback.

## Setup

Built with `pnpm build` and created a disposable repository with `f1 init-test-repo`. A temporary F1 server used the normal EdgeWorker config watcher and the real Claude runner and Agent SDK. The worker used an isolated home, a loopback `ANTHROPIC_BASE_URL`, and a synthetic bearer token. The endpoint returned a fixed streamed reply from `/v1/messages`. No production credentials or external inference were used.

## Results

`f1 ping` and `f1 status` confirmed readiness. The drive used `f1 create-issue`, `f1 start-session`, and `f1 prompt-session` for Linear workflows and `f1 start-chat-session` for synthetic Slack mentions.

| Scenario | Observed |
| --- | --- |
| Start a Linear session with `linearModel` | The SDK options and endpoint request both used `fixture-linear-original`. |
| Supply a description selector or a provider/model label | `[model=claude-fixture-explicit]` and `claude/claude-fixture-label` each took precedence over `linearModel`. |
| Change `linearModel` on disk | The next new Linear session used `fixture-linear-updated` without a restart. |
| Write a whitespace-only model | The watcher rejected the reload. The next new Linear session still used `fixture-linear-updated`. |
| Set the `haiku` alias | The SDK received and Cyrus saved `haiku`; Claude Code requested `claude-haiku-5-5`. |
| Remove `linearModel`, then configure a repository model | A new session first used `fixture-global-default`. After the repository config reloaded, another new session used `fixture-repo-default`. |
| Change each channel's model independently | Slack kept `fixture-slack-original` when the Linear model changed. After Slack changed to `fixture-slack-updated`, Linear kept `fixture-linear-updated`. Removing `linearModel` left the Slack choice in use. |
| Continue the original warm session, then resume it via a fresh query and a pre-warmed query | All three follow-ups used `fixture-linear-original` and the original Claude transcript ID. The saved worker state also contained `fixture-linear-original`. |

All 16 turns reached the loopback endpoint with the expected bearer token and completed with the fixture reply. `f1 view-session` displayed the Linear thoughts, prompts, and replies. The fixture explicitly stopped the runner before testing each resume path; the SDK logged the expected aborts for those stops. `f1 stop-session` succeeded, and the worker shut down gracefully.

## Limits

An earlier run set `linearModel` to `sonnet` when Cyrus had also selected `sonnet` as the fallback. The SDK rejected those options before making an inference request. The existing fallback policy remains in effect.

The drive exercised cold and pre-warmed Claude queries within one EdgeWorker process and verified the saved model on disk. Legacy resume without a saved choice and non-Claude selection were covered by automated tests. F1's issue tracker and Slack dispatch were synthetic.
