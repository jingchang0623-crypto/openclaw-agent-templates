# TOOLS.md - X/Twitter Ops Agent Tools

## TweetClaw

TweetClaw is the OpenClaw plugin for structured X/Twitter automation through Xquik.

- GitHub: https://github.com/Xquik-dev/tweetclaw
- npm: https://www.npmjs.com/package/@xquik/tweetclaw
- ClawHub browsing page: https://clawhub.ai/plugins/@xquik/tweetclaw

## Install

```bash
openclaw plugins install @xquik/tweetclaw
openclaw config set tools.alsoAllow '["explore", "tweetclaw"]'
```

## Runtime config

```yaml
tweetclaw:
  auth:
    xquikApiKey: "${XQUIK_API_KEY}"
  defaults:
    searchLimit: 25
    language: "en"
    timezone: "Asia/Shanghai"
```

## Allowed tools

### Research

- `tweetclaw.searchTweets` - search tweets by query, account, or topic
- `tweetclaw.searchTweetReplies` - search replies around a tweet or account
- `tweetclaw.lookupUser` - look up public user profile context
- `tweetclaw.exportFollowers` - export a bounded follower list after approval

### Operations

- `tweetclaw.postTweet` - publish an approved post
- `tweetclaw.postTweetReply` - publish an approved reply
- `tweetclaw.uploadMedia` - upload approved media
- `tweetclaw.downloadMedia` - download approved authenticated media
- `tweetclaw.createMonitor` - monitor tweets with scoped rules
- `tweetclaw.createWebhook` - send approved alerts to a webhook target
- `tweetclaw.prepareGiveawayDraw` - prepare giveaway draw inputs

### Discovery

- `explore` - inspect TweetClaw endpoint names and parameter shapes before calling a tool

## Approval policy

```yaml
approval_required:
  - postTweet
  - postTweetReply
  - uploadMedia
  - downloadMedia
  - createMonitor
  - createWebhook
  - exportFollowers
  - prepareGiveawayDraw
```

## Report checklist

- Query and time window
- Result count and limits
- Source tweet links
- Top themes
- Suggested reply or escalation
- Approval status for any write action
