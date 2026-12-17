## What's inside

Four Claude Code skills (in `skills/`):

| Skill | What you type | What it does (from the skill's own description) |
|---|---|---|
| `marketing` | `/marketing` | Finds your competitors, studies their ads, posts and funnels, builds a ranked channel plan with a budget split, and runs a weekly check |
| `ultramarketing` | `/ultramarketing` | Runs the same work as teams of agents (audit, strategy, creative, launch). You pick the team size |
| `marketing-create` | used by the others | Writes the ads, posts, emails and blogs |
| `marketing-launch` | used by the others | Waits for your approval, then publishes through Buffer, WordPress, Kit/Mailchimp/beehiiv, Meta and Google |

Nothing posts, emails or changes an ad account until you approve it.

## Install (Windows, PowerShell)

Copy the four folders into your Claude Code skills folder:

```powershell
Copy-Item -Recurse -Force ".\skills\*" "$env:USERPROFILE\.claude\skills\"
```

Then open a **new** Claude Code session (the Code tab in the desktop app) and type `/marketing`. Its Guided Setup
runs first. It needs **Python 3.10+**, which Claude offers to install. API keys go in a file on your computer, never in the chat.

## Costs and accounts (from the original file)

- Required: a paid Claude plan, Python, a folder for your business.
- Optional/recommended: Apify (free plan $5/month of use), Firecrawl (free 1,000 credits/month), DataForSEO (from $50),
  read-only Meta and Google Ads access, Buffer, WordPress, Kit/Mailchimp/beehiiv, an OpenAI or Gemini key for images.
- The "short version" needs only your website and costs nothing.
