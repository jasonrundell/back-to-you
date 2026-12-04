# Background sessions announce their own asks, so `agent_needs_input` is unmatched

Users heard the `decision-needed` clip **twice**, about five seconds apart, when a background session (`claude --bg`, or a session moved to the background from the agents view) stopped to ask for something. Reproduced against Claude Code 2.1.336 by driving a real foreground session and a real background session against a stub Messages API, with a logging hook on every event and a fake `pw-play` recording each clip:

1. The foreground session's agents view watches its background sessions. When one turns to *Needs input* it raises a `Notification` of type `agent_needs_input` — *"test session needs your input: approve Bash: …"* — immediately, from the foreground process.
2. The background session is a full Claude Code process reading the same `~/.claude/settings.json`. Its own permission dialog raises the usual `permission_prompt` after six seconds (see ADR 0002), from the background process.

`Notification` was matched to `permission_prompt|agent_needs_input|elicitation_dialog`, so both played. Same immediate-then-delayed pair as the `PreToolUse` duplicate in ADR 0002, from a different source. Seen for a Bash permission and for the multiple-choice picker; a background turn that merely ends in a question played once (its own `Stop`), and a background turn finishing played once (`agent_completed` was never matched).

## Considered options

**(a) Keep `agent_needs_input`, skip it when the message reads `<label> needs your input`.** Rejected for the reason ADR 0002 gave: message text is not a stable API. The payload carries no structural field telling the relay apart from a session's own dialog.

**(b) Suppress the hook inside background sessions, keep the relay.** Rejected: the relay only exists while an agents view is open. A background session started and left alone would go silent.

**(c) A time-window dedupe in `play-lib`.** Rejected for the reasons in ADR 0002 (b), plus the two processes would have to share state.

**(d) Unmatch `agent_needs_input` — chosen.** Each session announces its own moments, exactly as `Stop` already does for a background session finishing. The settings rewrite drops it on upgrade with nothing asked of the user.

## Consequences

- A background ask now plays once, six seconds after it opens (not at all if answered sooner) — the same as a foreground permission prompt.
- A few rare foreground dialogs also use `agent_needs_input` — computer use's first-use prompt, the auto-mode billing notice and its "can't check actions here" choice, a dialog a mod opened, a cloud session's pre-start question, teammate setup. They go quiet. Accepted: most follow directly from something the user just did, and every relayed background ask was doubling.
- `elicitation_url_dialog`, a newer type for an MCP server asking you to open a link, is now matched. It is a request for input like `elicitation_dialog`, raised once per dialog.

## Provenance

Diagnosed 2026-12-04 in a Claude Code cloud session against Claude Code 2.1.336; see the PR that introduced this file.
