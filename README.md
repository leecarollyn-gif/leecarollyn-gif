# Carollyn Lee

서울에서 개인 퀀트 연구 도구와 AI 에이전트 시스템을 만들고 있음.

I live in Seoul. I have graduate coursework in financial engineering and previously worked as a derivatives quant at a securities firm. I now build personal options-research tools and a team of AI agents, mostly with Grok.

X: [@OptionPulseAI](https://x.com/OptionPulseAI)

## Options and GEX research

A personal research stack for US options context, at a high level:

- **Gamma exposure (GEX) levels** from options data, used as a map of where dealer hedging may matter
- **Public filing signals**, including Form 4 insider transactions and US congressional trade disclosures
- **Institutional flow** views that summarize large-player activity, not a trade recommendation engine
- **Alerts and a lightweight dashboard** (Telegram plus Streamlit) when those layers line up
- **A paper-trading harness** to backtest and paper-run rules before I consider using them myself

I place my own orders. This is research and testing infrastructure, not a performance track record.

## AI agent team

I run a team of about 20 Grok Bot agents.

They share skills and routines, an operations dashboard, and push notifications. Day to day they help with investment research support, content drafts, scheduling, education-content prep, light corporate-finance checks, and household operations. I review their work; they do not place trades.

```mermaid
flowchart LR
  subgraph research [Options research]
    data[Market data and public filings] --> gex[GEX levels]
    data --> signals[Insider and congressional signals]
    data --> flow[Institutional flow]
    gex --> alerts[Alerts and dashboard]
    signals --> alerts
    flow --> alerts
    alerts --> paper[Paper-trading harness]
  end
  subgraph agents [Grok Bot team]
    bots[Specialized agents] --> shared[Shared skills and routines]
    shared --> ops[Ops dashboard and notifications]
  end
  alerts -.-> bots
```

## Content, 2027

Two projects I am building out:

- **옵션펄스 (Option Pulse)** — GEX and options-flow education content on [X](https://x.com/OptionPulseAI) and Threads.
- **민트네 (Mintne)** — kids' education content. Coming soon.

## What I want to build with Grok

- A pipeline that turns GEX research into clear explainer content for 옵션펄스
- Better operations tooling for a multi-agent Grok Bot team: shared skills, routines, and review
- Earlier access to new Grok models and features, so the research stack and the agent team can stay current
