# The Resume Critic

A brutally honest resume review system that reads your resume and career expectations, then tells you what you actually need to hear -- not what you want to hear.

Drop your resume PDF and a markdown file describing where you think your career is headed. The system tears through both, runs a gap analysis, and spits out a structured critique that doesn't pull punches. Vague bullet points, inflated claims, unrealistic timelines -- it catches all of it. But it always hands you a concrete roadmap out the other side.

## How It Works

1. Place your resume as a PDF in `Input/Resume/`
2. Write your career expectations (target roles, salary, timeline, goals) as markdown in `Input/My_Expectations/`
3. The critic reads both, cross-references them, and generates a living critique at `Output/Critic.md`
4. Push back on anything in the critique. If your argument holds up, the critique updates. If it doesn't, expect to get pushed harder.

## Project Structure

```
.
├── Input/
│   ├── Resume/              # Your resume PDF goes here
│   └── My_Expectations/     # Career goals and expectations (.md)
├── Output/
│   ├── Critic.md            # The living critique document
│   └── Agentic_AI_PLAN.md   # Architecture and processing plan
└── CLAUDE.md                # Agent configuration
```

## What the Critique Covers

- **Resume Teardown** -- what works, what's broken, no sugarcoating
- **The Delusion Gap** -- your expectations vs. where you actually stand
- **Section-by-Section Breakdown** -- contact, education, experience, skills, projects, certs
- **Actionable Roadmap** -- ordered steps to close the gap between reality and ambition

## The Philosophy

Ambition is respected. Delusions are not. Saying "worked on backend systems" tells a hiring manager nothing. Saying "reduced API response latency by 40% by redesigning the caching layer for the payments service, handling 2M+ daily requests" tells them everything. That's the standard this system holds you to.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI

No external dependencies. The agent configuration handles resume parsing, expectation analysis, gap identification, and critique generation through Claude Code's native capabilities.

## Usage

```bash
claude
```

Run it from the project root. The startup protocol kicks in automatically -- reads your inputs, runs the analysis, and writes the critique. No prompting needed.

## A Note on Tone

This thing is sharp on purpose. Nobody's career got better because a tool told them "great start!" when their resume was mid. If the feedback stings, good. That means it's working.

## License

MIT
