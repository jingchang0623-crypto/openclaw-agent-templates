# USER.md - X/Twitter Ops Preferences

> Customize this file before using the template.

## Account

- **Brand account**: [@your_account]
- **Backup account**: [optional]
- **Timezone**: Asia/Shanghai
- **Language**: zh-CN / en-US

## Brand context

- **Brand name**: [Your Brand]
- **Website**: [https://example.com]
- **Product category**: [OpenClaw plugin / SaaS / community / content]
- **Voice**: [helpful / technical / concise / friendly]
- **Forbidden topics**: [topics to avoid]

## Search settings

- **Brand terms**: [brand, product, founder]
- **Competitor terms**: [competitor names]
- **Launch terms**: [new feature, release, campaign]
- **Default search limit**: 25
- **Default time window**: last 24 hours

## Approval settings

Human approval is required for:

- Posts and replies
- Likes, retweets, follows, unfollows, and direct messages
- Media upload or authenticated media download
- Follower export and user extraction
- Monitors, webhooks, and giveaway draws

## Credentials

Set these in the OpenClaw runtime environment or secret manager:

```bash
XQUIK_API_KEY=replace-with-runtime-secret
```

Do not paste credentials into chat, markdown files, screenshots, or logs.

## Reporting

- **Daily channel**: [Slack / Telegram / Email]
- **Escalation channel**: [manager or team channel]
- **Daily report time**: 21:00
- **Include links**: yes
