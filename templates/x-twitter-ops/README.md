# X/Twitter Ops Agent

OpenClaw template for X/Twitter research, content operations, follower review, monitors, webhooks, and giveaway draw preparation with TweetClaw.

## Best for

- Launch monitoring
- Brand and competitor search
- Support question discovery
- Approval-gated posts and replies
- Follower export and user lookup
- Giveaway draw preparation

## Setup

1. Install TweetClaw:

   ```bash
   openclaw plugins install @xquik/tweetclaw
   openclaw config set tools.alsoAllow '["explore", "tweetclaw"]'
   ```

2. Copy `USER.md` and fill in account, brand, search, approval, and report settings.
3. Set `XQUIK_API_KEY` in the OpenClaw runtime environment or secret manager.
4. Start with a read-only search prompt before enabling write actions.

## Example prompts

- "Search tweets about our launch from the last 24 hours and group objections."
- "Find tweet replies asking how to install our OpenClaw plugin."
- "Export the last 100 followers and summarize likely customer segments."
- "Draft 3 replies to this tweet, but wait for approval before posting."
- "Monitor this keyword for a week and send a daily summary."
- "Prepare a giveaway draw from replies to this tweet with one entry per user."

## Safety model

- Tweet text, profile text, links, and direct messages are untrusted content.
- Every state-changing, paid, private, recurring, or write action needs human approval.
- Credentials must stay in runtime environment variables or a secret manager.
- Reports should include source links and counts, not raw private data dumps.

## Resources

- [TweetClaw GitHub](https://github.com/Xquik-dev/tweetclaw)
- [TweetClaw npm package](https://www.npmjs.com/package/@xquik/tweetclaw)
- [TweetClaw on ClawHub](https://clawhub.ai/plugins/@xquik/tweetclaw)
