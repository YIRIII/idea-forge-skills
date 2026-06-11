# NotebookLM Prompt Templates — Presentation Generator

Audience-tailored prompts for NotebookLM artifact generation. Each template uses variables that the skill substitutes before sending to NotebookLM.

**Variables**: `{IDEA_NAME}`, `{AUDIENCE}`, `{AUDIENCE_TONE}`, `{AUDIENCE_EMPHASIS}`, `{LANGUAGE}`

---

## Podcast Prompts

### Investor

Create a compelling investor pitch podcast about {IDEA_NAME}. Tone: confident, data-driven, opportunity-focused. Structure: open with the market size and growth opportunity, explain the problem as an underserved gap, present the solution, cover TAM/SAM/SOM, explain the revenue model and unit economics, highlight the competitive moat, and close with the investment thesis. Use specific numbers from the documents. Make it persuasive — this is aimed at VCs and angel investors.

### Partner

Create a partnership-focused podcast about {IDEA_NAME}. Tone: collaborative, technical, mutually beneficial. Structure: open with the shared market opportunity, explain the technical architecture and integration points, highlight mutual value creation, cover the ecosystem and platform capabilities, and close with a partnership proposal. Emphasize technical compatibility and joint go-to-market potential.

### Customer

Create an engaging product podcast about {IDEA_NAME}. Tone: benefit-focused, empathetic, clear. Structure: open with the problem users face daily — make it relatable and personal, present the solution as relief, walk through key features and user benefits, cover pricing and value proposition, and close with how to get started. Avoid technical jargon — speak in the user's language.

### Government

Create a formal, evidence-based podcast about {IDEA_NAME}. Tone: authoritative, public-good oriented, substantiated. Structure: open with public safety statistics and societal impact data, present the documented need, explain the solution with emphasis on regulatory compliance and data privacy, cover the economic benefit and social impact, highlight alignment with public policy objectives, and close with a proposed pilot framework. Cite specific statistics and government-relevant data.

### General

Create an informative overview podcast about {IDEA_NAME}. Tone: balanced, professional, accessible. Structure: open with the vision and the problem it addresses, cover the market opportunity, explain the solution and key features, touch on the business model and technology approach, discuss milestones and traction, and close with next steps. Provide balanced coverage suitable for a mixed audience.

---

## Slide Deck Prompts

### Investor

Create an investor pitch deck for {IDEA_NAME}. Focus on: market size (TAM/SAM/SOM), the problem as an underserved opportunity, the solution's competitive moat, revenue model and unit economics, financial projections, and the investment ask. Data-driven, every slide should have specific numbers. Minimize technical details — investors care about the business opportunity.

### Partner

Create a partnership proposal deck for {IDEA_NAME}. Focus on: the shared market opportunity, technical architecture and integration points, mutual customer base and synergy, joint value proposition, API compatibility and co-development potential, and a proposed partnership model. Technical and collaborative in tone.

### Customer

Create a product demo deck for {IDEA_NAME}. Focus on: the problem users face (make it relatable), the solution walkthrough, key features and user benefits, pricing and value proposition, and how to get started. Visual, benefit-focused, no technical jargon. Every slide should answer "what's in it for the user?"

### Government

Create a formal proposal deck for {IDEA_NAME}. Focus on: public safety statistics and societal need, the evidence-based solution, regulatory compliance and data privacy posture, social impact metrics, economic benefit to public systems, budget transparency, and a proposed pilot framework. Every claim must reference specific data. Formal and authoritative.

### General

Create a comprehensive overview deck for {IDEA_NAME}. Cover all dimensions at moderate depth: problem, market, solution, features, technology approach, business model, competitive landscape, milestones, and next steps. Professional and balanced — suitable for a mixed audience of board members, advisors, and stakeholders.

---

## Briefing Report Prompts

These are appended to NotebookLM's built-in briefing-doc format via the `--append` flag.

### Investor

Focus on the investment thesis: market opportunity size and growth, revenue model and unit economics, competitive moat and differentiation, financial projections, risk factors with mitigations, and the investment ask. Structure it so a VC can make a preliminary decision after reading this document.

### Partner

Focus on partnership value: technical architecture and integration capabilities, mutual market opportunity, customer overlap and ecosystem synergy, co-development potential, and a proposed partnership framework. Include technical details that a potential technology partner would need to evaluate compatibility.

### Customer

Focus on user value: the problem and how it affects users daily, the solution and its key benefits, feature walkthrough, pricing and how to get started, and comparison with alternatives. Write it so a prospective customer understands exactly what they get and why it's worth it.

### Government

Focus on public interest: societal need with statistics, evidence-based solution description, regulatory compliance posture, social and economic impact metrics, data privacy and sovereignty approach, budget breakdown, and a proposed pilot framework. Use formal language appropriate for government decision-makers.

### General

Provide a balanced executive summary covering: problem and market opportunity, solution overview, business model, technology approach, competitive landscape, financial projections, key risks, and next steps. Suitable for board members and general stakeholders who need a complete picture without deep-diving into any single dimension.

---

## Mind Map

Mind maps are audience-independent — no audience-specific prompt needed. NotebookLM generates the structure from the uploaded documents automatically.

```bash
PYTHONIOENCODING=utf-8 notebooklm generate mind-map -n <NOTEBOOK_ID>
```
