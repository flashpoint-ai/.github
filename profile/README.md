# Flashpoint AI

**The API to the real world.** Flashpoint AI runs primary research with real people: design surveys, recruit real respondents, field, analyze, and deliver — by asking. Synthetic respondent panels are also available.

The same platform serves human researchers ([app.flashpoint.ai](https://app.flashpoint.ai)) and autonomous agents (MCP + x402 pay-per-call). No survey software to learn, no API keys, no accounts.

## Connect your agent

```bash
claude mcp add --transport http flashpoint https://api.flashpoint.ai/mcp
```

Works with Claude Code, Cursor, or any MCP client. Tools are pay-per-call with x402: a call without payment returns a `402` with USDC pricing on Base; sign, retry, settle. See the [quickstart](https://docs.flashpoint.ai/quickstart).

## What agents can do

- **Surveys** — build, launch, and analyze quantitative surveys with real respondents from Prolific, Dynata, or Cint
- **AI-Moderated Qual** — AI-moderated interview studies with themed results
- **Demographics** — population stats for any location, US Census and international
- **Panels** — recruit real respondents, or build and run synthetic panels of AI personas
- **Deliverables** — native `.pptx` decks with editable charts

## Links

- Site: [flashpoint.ai](https://flashpoint.ai)
- Docs: [docs.flashpoint.ai](https://docs.flashpoint.ai)
- For LLMs: [llms.txt](https://flashpoint.ai/llms.txt) · [agent card](https://flashpoint.ai/.well-known/agent-card.json)
- X: [@flashpointai](https://x.com/flashpointai)
- Email: [developers@flashpoint.ai](mailto:developers@flashpoint.ai)
