# Marketing AI Agent

A learning project for building a practical marketing assistant for Moroccan small businesses.

## Goal

Turn a business brief and campaign results into:
- a clear marketing diagnosis,
- an audience and positioning proposal,
- a practical content plan,
- a Meta Ads test plan,
- a WhatsApp lead-handling flow,
- a KPI report and next-step recommendations.

## Current status

**Blueprint / learning stage.** This repository currently documents the agent's behavior and workflow. It is not yet a deployed or autonomous agent, and it does not connect to Meta Ads, Instagram, or WhatsApp.

## Project structure

- `agent-spec.md`: role, inputs, outputs, rules, and decision boundaries.
- `workflow.md`: the step-by-step execution process.

## How to learn with this project

1. Read `agent-spec.md` and understand the agent's responsibilities.
2. Read `workflow.md` and trace how it handles a request.
3. Test it manually with the sample brief in the Marketing Expert skill.
4. Record what was useful or missing.
5. Only then add code and integrations in a separate implementation step.

## First test

Use this brief:

- Business: Kaizen Paint
- Market: Morocco
- Daily budget: 50 MAD
- Conversion goal: WhatsApp enquiries
- Audience: paint retailers and professional painters

Ask the agent to produce a 7-day test plan. It must label unknown details as questions or assumptions and must not promise sales.
