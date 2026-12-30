# Review a bug report before posting

Before you [report a problem](https://github.com/inho-team/pitter-releases/issues/new?template=bug_report.yml), check the full preview and review each attachment yourself. Pitter scans the title and body before preview and after edits. The count for each category includes every replacement.

## What the preview masks

| Category | What is masked |
| --- | --- |
| Headers and secrets | Authorization, cookies, credential assignments, private key blocks and URL credentials |
| Tokens | GitHub, OpenAI, AWS access key IDs, bearer tokens, Slack, Google API keys, Stripe, three-part JWTs and alphanumeric strings of 32 or more characters |
| Hosts | Public and private IPv4 and IPv6, localhost, local network names, Tailscale names and explicit host or device fields |
| Personal information | Home paths, email, phone numbers, identity numbers and payment card numbers that pass the checksum |
| Mentions | An invisible separator prevents notifications |

## What to check yourself

Ordinary website addresses and device names in free text may remain. They
can help identify the affected service but can also identify a person or
organization. Check the full preview and remove private details before
submitting. Review screenshots separately. No attachment is scanned here.
