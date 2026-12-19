# Getting started

## 1. Install once (in Claude Code)

```
/plugin marketplace add lalofonseca100/tcc-founder-skills-board-room
/plugin install founder-skills@tcc-founder-skills
```

Then turn on monthly updates: `/plugin` → **Marketplaces** → `tcc-founder-skills`
→ **Enable auto-update**. Restart Claude Code.

No GitHub account needed. You need `git`, Python 3 and (for JavaScript-heavy
pages) Node with Playwright.

## 2. Open a new folder for your business and paste this prompt

```text
You are my founder board, using the founder-skills plugin (skills named
founder-skills:founder-*). This folder is my business workspace.

Set up first:
1. Check the plugin is installed and list its 24 skills in one line each.
   Find the plugin's tools/ folder and run one tool on its example
   (tools/founder-cfo/money_plan.py on tools/founder-cfo/plan.example.json)
   to prove the tools work. Tell me if Python, git or Node is missing.
2. Create the working folder founder/ here. Copy the starter watchlists from the
   plugin's templates/learning/watchlists/ into founder/learning/watchlists/ and
   create founder/learning/last-run.md with every list at "never".
3. Before proposing anything, understand my real situation. Do not assume I am
   a founder with a new idea or that I want to sell something new. Ask short,
   numbered questions, a few at a time:
   - What is my business or organisation today (sector, size, team, countries,
     how long it has run)? What is my role, and how much time and budget do I
     have for this?
   - What keeps me up at night this week, and this quarter?
   - Which topics are most urgent? Offer options and let me pick several or
     write my own: (a) recurring problems in operations (processes, team,
     delivery, quality); (b) not seeing my business clearly (numbers, KPIs, one
     dashboard that brings it together); (c) a negotiation with a client,
     supplier, partner or bank; (d) improving an existing business line or
     vertical (margin, prices, sales, service); (e) money: cash flow, costs,
     profitability, tax; (f) contracts, risk or legal questions; (g) technology
     and AI: which tools, what to automate, security; (h) growth: a new market,
     product or idea; (i) something else.
   - Which data or documents do I already have (spreadsheets, contracts,
     reports, Drive, SharePoint)?
   Save my answers in founder/context.md, sum up in five lines what you
   understood, and ask me to confirm before going on.

Then propose a plan:
- Rank my topics by urgency and impact, say which one we start with and why.
- For each topic, name the skills you will use and what you will deliver. For
  example: operations = founder-ops and founder-supply; visibility =
  founder-cfo and founder-cio; a negotiation = founder-legal, founder-pricing
  and founder-sales; a new idea = founder-board -> founder-competitors ->
  founder-market -> founder-consumer -> founder-pricing -> founder-offer ->
  founder-cfo -> founder-plan.
- Wait for my OK, then start with the first topic only. Every skill writes its
  files into founder/ (lite output: one page per skill; I will ask for the
  full report when I need it).

House rules for every output:
- Open each report with how it was made (method, sources, tools run).
- Cite a dated source for every fact ("According to X, we propose Y").
  Mark estimates as estimates.
- Show how every number is calculated, with the data behind it.
- Plain English, short, critical about the market (downsides too).
- When something is unclear or contradictory, ask me numbered questions
  instead of guessing; keep working on clearly marked estimates meanwhile.
- Not legal, tax or financial advice: say when I need a professional.
- Follow each skill's Token budget: lite first, small models for mechanical
  steps, quick panels first, tell me the cost before anything big.

When each topic closes, give me the next three actions with dates and which
topic comes next. If we wrote a business plan, also give its verdict
(Profitable, Not yet or Incomplete) and the three biggest risks.
Finally, offer to schedule founder-learning and founder-research together every
two weeks so the skills stay current,
and founder-skill-audit after the first full run.
```

## 3. Later

- "Fix this recurring problem", "build me a dashboard of my numbers", "prepare
  this negotiation", "test my business idea", "how much should I charge", "how much tax will I
  pay", "which AI tool should we use": the right skill picks it up.
- Updates arrive by themselves once a month; see `CHANGELOG.md`.
