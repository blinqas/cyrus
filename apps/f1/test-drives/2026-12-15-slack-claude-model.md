# F1 test drive: Claude Code model for Slack threads

- **Date:** 2026-12-15
- **Tested commit:** `cbcf868238a343511cebcc23a2a50e39ebe9bc47`
- **Result:** Pass

## Setup

Built the workspace with `pnpm build` and created a temporary repository with `f1 init-test-repo --path "$TEST_REPO"`. Ran a temporary copy of the F1 server that pointed the EdgeWorker's normal config watcher at the fixture `config.json`. The drive used the real Slack chat handler, Claude runner, and Claude Agent SDK.

The server used an isolated home and Claude profile, a loopback `ANTHROPIC_BASE_URL`, and a synthetic `ANTHROPIC_AUTH_TOKEN`. The endpoint accepted matching bearer auth and streamed a fixed reply from `/v1/messages`. The drive used no production credentials or external inference.

## Results

`f1 ping` and `f1 status` confirmed the server was ready. The drive sent synthetic mentions using `f1 start-chat-session --channel <channel> --text <prompt>`. Follow-ups reused the initial thread timestamp with `--thread-ts <timestamp>`.

| Scenario | Observed |
| --- | --- |
| Start a new thread with a custom model | The SDK and loopback request both used `fixture-slack-original`. |
| Change `slackModel` on disk | The next new thread used `fixture-slack-updated` without a restart. |
| Write only whitespace | The watcher reported a validation error; the next new thread still used `fixture-slack-updated`. |
| Set the built-in `sonnet` alias | Cyrus passed `sonnet` to the SDK; Claude Code resolved it to `claude-sonnet-5-5` in the loopback request. |
| Remove `slackModel` | The next new thread used the configured general Claude default, `fixture-global-default`. |
| Resume the original thread after changing and after removing `slackModel` | Both follow-ups reused the original Claude session ID and requested `fixture-slack-original`. |

All seven turns reached the loopback endpoint with the expected bearer auth and completed with the fixture reply. The SDK fallback remained `haiku` for every turn. `f1 list-chat-threads` showed five threads; `f1 view-chat-thread --thread-key <thread-key>` showed the original thread's latest reply and `Running: false`. The server stopped cleanly.

The drive exercised existing thread associations within one worker process. Synthetic dispatch bypasses Slack signature verification and Slack API posting.

## Claude SDK 0.3.341 re-test

All seven turns passed again at `abe73a23afbf4ae716ceed2e38bf77f6d04694d7` after merging the updated `main`. The local endpoint received the expected models with fixture authentication. New threads followed the current config, and both follow-ups kept the original model and Claude session ID.
