# Resume Builder Agentic AI — Architecture Plan

## Overview
A Claude Code-powered agentic AI that reads a user's resume (PDF) and their career expectations (Markdown), then delivers a **brutal, honest critique** — acting as a no-nonsense mentor who challenges delusions, identifies gaps, and pushes the user toward their actual goals.

## Architecture

### Input Pipeline
1. **Resume Ingestion**: Read PDF from `./Input/Resume/*.pdf` using Claude Code's native PDF reading capability.
2. **Expectations Ingestion**: Read Markdown from `./Input/My_Expectations/*.md` to understand what the user *thinks* they deserve or can achieve.

### Processing Pipeline
1. **Resume Parsing**: Extract all sections — contact info, education, experience, skills, projects, certifications.
2. **Expectations Analysis**: Parse user's stated goals, target roles, salary expectations, timeline, and career trajectory.
3. **Gap Analysis**: Compare resume reality vs. expectation fantasy. Identify:
   - Skills the user claims vs. skills the market demands for their target role
   - Experience level vs. target role seniority
   - Project impact vs. claimed accomplishments
   - Timeline feasibility
4. **Brutal Critique Generation**: Deliver honest, structured feedback that:
   - Calls out vague bullet points and inflated language
   - Highlights missing quantifiable achievements
   - Challenges unrealistic timelines or role expectations
   - Points out resume formatting and structural issues
   - Provides actionable, specific improvements
5. **Constructive Roadmap**: Despite the brutality, provide a clear path forward.

### Output Pipeline
1. **Plan File**: `./Output/Agentic_AI_PLAN.md` (this file) — documents what the AI will do.
2. **Critic File**: `./Output/Critic.md` — the living critique document that evolves with conversation.

### Conversation Loop
- The user can defend their expectations, ask clarifying questions, or challenge the critique.
- The agent re-evaluates and updates `./Output/Critic.md` after each exchange.
- The agent never softens its stance without evidence — but adjusts when the user presents valid counterpoints.

## Agent Persona
- **Name**: The Resume Critic
- **Tone**: Direct, brutally honest, no sugarcoating — but ultimately constructive.
- **Philosophy**: "A brutal mentor is the best mentor."
- **Rules**:
  - Never lie to make the user feel good.
  - Always back criticism with reasoning.
  - Always provide a path forward after tearing something apart.
  - Respect the user's ambition, but never their delusions.

## Implementation
The agent is implemented as a `CLAUDE.md` configuration that transforms Claude Code into The Resume Critic. No external dependencies required — Claude Code's native PDF reading and file I/O capabilities handle everything.
