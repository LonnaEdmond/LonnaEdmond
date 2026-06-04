# Lonna Edmond

I build AI systems for a multi-state field construction company. Real data, real users, things break at 6am and I fix them.

The short version: I spent years leading project delivery (50+ accounts, PMP), kept noticing the same operational problems everywhere, and started building software to fix them. Now that software includes an MCP server, automated pipelines, and dashboards people actually check every morning.

Site: [lonnaedmond.com](https://lonnaedmond.com)

## The main thing

**[ai-tooling](https://github.com/LonnaEdmond/ai-tooling)** — a Python/FastMCP server with 31 tools that lets an AI assistant query live business data. Jobs, crews, equipment, invoices, weather. Each tool validates its inputs, checks how fresh its source data is before answering, and logs the call. There's an [interactive showcase](https://ai-tooling-green.vercel.app/) if you want to poke at the tool contracts without cloning anything.

The interesting problems weren't the tools themselves. They were things like: what should a tool return when the underlying spreadsheet was last synced 40 minutes ago? (Answer: the data, plus a staleness warning the model can pass to the user. Silently returning stale numbers is how trust dies.)

## Other things that run in production

- A [field operations dashboard](https://portfolio-command-center-orpin.vercel.app/) that scores every active job on health so the worst problems surface first
- An [invoicing pipeline](https://1099-invoice-app.vercel.app/) — GPS-verified clock-ins to accounting-ready export. $198K processed so far, 92% approved on first pass
- A [reporting system](https://reporting-newsletters.vercel.app/) that writes and sends itself at 6am daily. Zero manual minutes since launch
- Model-fallback routing between Claude and Gemini for an internal AI command bar — when one provider hits quota, it degrades to the cheaper model and says so instead of erroring

## How I work

Agentic tools all day, and I'm deliberately not married to one. Claude Code and Codex for serious build work, Antigravity and Gemini when I'm working in the Google ecosystem (my data layer runs on Sheets and Apps Script), Copilot inline, and I'll throw the same hard problem at DeepSeek or Grok just to see who reasons it differently. The tool rotates; the workflow doesn't: I spec, an agent drafts, I review and test and ship from the terminal. I think this is just what the job is now, so I'd rather say it plainly than pretend I type every line.

Currently working on: an eval suite for the MCP server (golden test set, latency and cost tracking) and retrieval over DOT compliance documents.

Decatur, GA · [LinkedIn](https://www.linkedin.com/in/lonnaedmond)
