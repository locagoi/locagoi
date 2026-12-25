# Luca Ceglie

Founder of [CegTec](https://www.cegtec.net), Hamburg.
We build go to market infrastructure and **GTM GOAT**, a self learning GTM operating system: every reply flows back into the system and makes the next campaign better.

I open source what we run ourselves: 121 skills in 8 repos, plus 10 product modules.

## Start here

Sign up for **GTM GOAT** on the Free plan (2,000 credits): [app.cegtec.net/register](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=locagoi), then connect your agent (Claude Code: `claude mcp add --transport http gtm-goat https://app.cegtec.net/api/mcp`; Codex and Cursor: see the [connect guide](https://www.cegtec.net/en/gtm-goat/docs/interfaces/connecting-agents/?utm_source=github&utm_medium=repo&utm_campaign=locagoi)). For company lists and contacts: [Research Agent](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=locagoi).

## Skills by topic

Every skill is a plain Markdown file you can read, copy or install. They run in Claude Code, most of them also in Cursor and Codex.

### 🧠 Agent org: runs your whole go to market
Start here. One master agent takes a goal, splits it into orders and leads five teams: Outbound, Sales, LinkedIn, SEO and GEO, Control. Each team plugs in the toolkit below for its topic, every role reports its own metric and a feedback loop decides what stays.

| Step | Skills |
|---|---|
| Set up | [setup](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/setup/SKILL.md) · [set-goal](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/set-goal/SKILL.md) · [weekly-plan](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/weekly-plan/SKILL.md) |
| Run | [morning-briefing](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/morning-briefing/SKILL.md) · [delegate](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/delegate/SKILL.md) · [health-check](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/health-check/SKILL.md) |
| Improve | [feedback-loop](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/feedback-loop/SKILL.md) · [score-result](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/score-result/SKILL.md) · [self-check](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/self-check/SKILL.md) |
| Safety | [review-before-merge](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/review-before-merge/SKILL.md) · [security-gate](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/security-gate/SKILL.md) |

### 🎯 GTM strategy
Positioning, offer and ICP from your own evidence: won and lost deals, positive replies, loss reasons.

| Step | Skills |
|---|---|
| Position | [positioning](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/positioning/SKILL.md) · [offer](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/offer/SKILL.md) · [roi-break-even](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/roi-break-even/SKILL.md) |
| Target | [icp-from-won-deals](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/icp-from-won-deals/SKILL.md) · [persona](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/persona/SKILL.md) · [buying-signals](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/buying-signals/SKILL.md) |
| Message | [messaging-angles](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/messaging-angles/SKILL.md) · [lead-magnets](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/lead-magnets/SKILL.md) |
| Learn | [hypothesis-testing](https://github.com/locagoi/gtm-strategy-skills/blob/main/skills/hypothesis-testing/SKILL.md) · [plays](https://github.com/locagoi/gtm-strategy-skills/tree/main/plays) |

### 🤝 B2B sales
From the first positive reply to the signed deal, with an objections guide and a weekly pipeline loop.

| Step | Skills |
|---|---|
| Reply | [positive-reply](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/positive-reply/SKILL.md) · [inbound-qualification](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/inbound-qualification/SKILL.md) |
| Discover | [discovery-prep](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/discovery-prep/SKILL.md) · [discovery-follow-up](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/discovery-follow-up/SKILL.md) · [demo-follow-up](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/demo-follow-up/SKILL.md) |
| Close | [proposal-deck](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/proposal-deck/SKILL.md) · [closing-prep](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/closing-prep/SKILL.md) · [closing-follow-up](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/closing-follow-up/SKILL.md) · [objections](https://github.com/locagoi/b2b-sales-skills/blob/main/objections/README.md) |
| Learn | [deal-follow-up](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/deal-follow-up/SKILL.md) · [pipeline-review](https://github.com/locagoi/b2b-sales-skills/blob/main/skills/pipeline-review/SKILL.md) |

### 🔎 SEO, GEO and AI search
Find what buyers ask AI engines, check whether you are cited, write the page that closes the gap.

| Step | Skills |
|---|---|
| Measure | [scan](https://github.com/locagoi/ai-search-skills/blob/main/skills/scan.md) · [ai-visibility](https://github.com/locagoi/ai-search-skills/blob/main/skills/ai-visibility.md) · [ai-visibility-check](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/ai-visibility-check/SKILL.md) |
| Find demand | [demand](https://github.com/locagoi/ai-search-skills/blob/main/skills/demand.md) · [ideation](https://github.com/locagoi/ai-search-skills/blob/main/skills/ideation.md) |
| Write | [geo](https://github.com/locagoi/ai-search-skills/blob/main/skills/geo.md) · [longtail](https://github.com/locagoi/ai-search-skills/blob/main/skills/longtail.md) · [seo-geo-article](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/seo-geo-article/SKILL.md) · [pipeline](https://github.com/locagoi/ai-search-skills/blob/main/skills/pipeline.md) |
| Learn | [geo-optimize](https://github.com/locagoi/ai-search-skills/blob/main/skills/geo-optimize.md) · [geo-weekly](https://github.com/locagoi/ai-search-skills/blob/main/skills/geo-weekly.md) |

### 📨 Outbound
From empty workspace to reviewed sends, then measure and rebuild.

| Step | Skills |
|---|---|
| Start | [gtm-quickstart](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/gtm-quickstart/SKILL.md) · [setup](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/setup/SKILL.md) · [health-check](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/health-check/SKILL.md) |
| Plan | [outbound-playbook](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/outbound-playbook/SKILL.md) · [plays](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/plays/SKILL.md) · [draft-gtm-play](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/draft-gtm-play/SKILL.md) · [validate-gtm-theses](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/validate-gtm-theses/SKILL.md) · [signal-page](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/signal-page/SKILL.md) · [wissen-from-evidence](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/wissen-from-evidence/SKILL.md) |
| Data | [sourcing-topup](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/sourcing-topup/SKILL.md) · [organize-table](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/organize-table/SKILL.md) |
| Send | [sequences](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/sequences/SKILL.md) · [enroll-outreach](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/enroll-outreach/SKILL.md) · [deliverability](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/deliverability/SKILL.md) · [cold-outreach-draft](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/cold-outreach-draft/SKILL.md) |
| Learn | [reply-triage](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/reply-triage/SKILL.md) · [optimize-outreach](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/optimize-outreach/SKILL.md) · [playbook-from-winners](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/playbook-from-winners/SKILL.md) · [campaign-diagnosis](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/campaign-diagnosis/SKILL.md) · [closed-loop](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/closed-loop/SKILL.md) |
| Automate | [build-gtm-workflow](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/build-gtm-workflow/SKILL.md) · [agents-loops-goals](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/agents-loops-goals/SKILL.md) · [gtm-handoffs](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/gtm-handoffs/SKILL.md) · [gtm-operate](https://github.com/locagoi/gtm-outbound-skills/blob/main/gtm/skills/gtm-operate/SKILL.md) |
| Plays (GTM GOAT) | [10 modules](https://github.com/locagoi/gtm-outbound-skills/tree/main/gtm/modules) · [21 outreach plays composed from them](https://github.com/locagoi/gtm-outbound-skills/tree/main/gtm/plays), mirrored weekly from the product catalog |

### 🧭 Research and lead data
Company lists, market counts, enrichment and qualification for B2B sales.

| Step | Skills |
|---|---|
| Lists | [build-list](https://github.com/cegtec/lead-research-skills/blob/main/plugins/research-agent/skills/build-list/SKILL.md) · [count-market](https://github.com/cegtec/lead-research-skills/blob/main/plugins/research-agent/skills/count-market/SKILL.md) |
| Enrich | [deep-research](https://github.com/cegtec/lead-research-skills/blob/main/plugins/research-agent/skills/deep-research/SKILL.md) · [enrich-leads](https://github.com/cegtec/lead-research-skills/blob/main/plugins/research-agent/skills/enrich-leads/SKILL.md) · [find-contacts](https://github.com/cegtec/lead-research-skills/blob/main/plugins/research-agent/skills/find-contacts/SKILL.md) · [qualify-leads](https://github.com/cegtec/lead-research-skills/blob/main/plugins/research-agent/skills/qualify-leads/SKILL.md) · [saved-agents](https://github.com/cegtec/lead-research-skills/blob/main/plugins/research-agent/skills/saved-agents/SKILL.md) |

### 🌐 Website
A fast website that agents can read and edit, content as Git.

| Step | Skills |
|---|---|
| Build | [audit-agent-friendly](https://github.com/locagoi/agent-friendly-website/blob/master/.claude/commands/audit-agent-friendly.md) · [migrate-page](https://github.com/locagoi/agent-friendly-website/blob/master/.claude/commands/migrate-page.md) |

### 💼 LinkedIn brand
Posts that start conversations.

| Step | Skills |
|---|---|
| Plan | [voice-profile](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/voice-profile/SKILL.md) · [ideate](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/ideate/SKILL.md) · [hooks](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/hooks/SKILL.md) |
| Write | [write-post](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/write-post/SKILL.md) · [repurpose](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/repurpose/SKILL.md) · [linkedin-post](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/linkedin-post/SKILL.md) |
| Design | [graphic-build](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/graphic-build/SKILL.md) · [news-graphic](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/news-graphic/SKILL.md) · [renderer](https://github.com/locagoi/linkedin-content-skills/tree/main/design) |
| Engage | [comments](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/comments/SKILL.md) · [schedule-post](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/schedule-post/SKILL.md) |
| Learn | [analyze](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/analyze/SKILL.md) · [linkedin-weekly-posts](https://github.com/locagoi/linkedin-content-skills/blob/main/skills/linkedin-weekly-posts/SKILL.md) |

### 🤝 Sales
From reply to signed deal.

| Step | Skills |
|---|---|
| Replies | [reply-triage](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/reply-triage/SKILL.md) · [deal-alert](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/deal-alert/SKILL.md) |
| Meetings | [meeting-prep](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/meeting-prep/SKILL.md) · [meeting-follow-up](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/meeting-follow-up/SKILL.md) |
| Close | [offer-draft](https://github.com/locagoi/gtm-agent-team/blob/main/.claude/skills/offer-draft/SKILL.md) |

## Repos

| Repo | What it is |
|---|---|
| [gtm-agent-team](https://github.com/locagoi/gtm-agent-team) | **Start here.** Master agent that runs the full go to market with 5 teams and 21 specialists |
| [gtm-strategy-skills](https://github.com/locagoi/gtm-strategy-skills) | Strategy: positioning, offer, ICP, signals, lead magnets and a plays library |
| [gtm-outbound-skills](https://github.com/locagoi/gtm-outbound-skills) | Outbound: MCP server, 24 skills, 10 modules and 21 outreach plays from the GTM GOAT catalog |
| [b2b-sales-skills](https://github.com/locagoi/b2b-sales-skills) | Sales: from positive reply to signed deal, plus objections guide |
| [linkedin-content-skills](https://github.com/locagoi/linkedin-content-skills) | LinkedIn: voice, posts, comments, analytics and a graphic renderer |
| [ai-search-skills](https://github.com/locagoi/ai-search-skills) | SEO, GEO and AI search: a weekly loop |
| [lead-research-skills](https://github.com/cegtec/lead-research-skills) | Research and lead data as a Claude Code plugin |
| [agent-friendly-website](https://github.com/locagoi/agent-friendly-website) | Website: Astro and Tailwind starter that agents can edit |

## How we build

**Plan backwards.** A campaign starts from the goal: this many qualified conversations need this many contacts.
**Agents execute, humans decide.** In GTM GOAT, campaigns the agent creates start as drafts. For each campaign you can require new contacts to wait for your approval.
**Learn only with evidence.** What works becomes a rule, what does not gets stopped.

## Contact

[cegtec.net](https://www.cegtec.net) · [LinkedIn](https://www.linkedin.com/in/luca-ceglie)
