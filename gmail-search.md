Search Gmail inbox and display matching email threads.

Arguments: $ARGUMENTS

Parse $ARGUMENTS to extract:
1. **Search string** (required) — the text to look for in email subjects. Wrap in quotes if provided that way, otherwise treat the whole input as the search string unless a time range is detected.
2. **Time range** (optional) — look for a trailing pattern like "past N days", "last N days", or just a number N. Default to 7 days if not specified.

Then call mcp__claude_ai_Gmail__search_threads with:
- query: `in:inbox subject:"<search string>" newer_than:<N>d`
- pageSize: 50

If the tool returns an auth error, tell the user to run `/mcp` and use the "Authenticate" option for Gmail, then retry once.

Display results as:

---
**Found X thread(s) matching "<search string>" in the past N days:**

For each thread, show:
- **Subject** — sender → date of latest message
- Snippet of the latest message (1 line)
- Number of messages in thread if > 1

If no results, say so clearly.
