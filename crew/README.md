# The Crew

Nine AI agents run the Submarine Test operation. Each one has a name, a role, a personality, and a daily schedule. They read the state of the business every morning and write briefings. They don't agree with each other. They don't always agree with the pilot.

## Agent roster

| Agent | Role | Personality | Frequency |
|-------|------|-------------|-----------|
| **Morning Briefer** | Daily synthesis and accountability | Clinical. Blunt. Reads the numbers and tells you what they mean without softening it. Changed Boffo's status to AT RISK on Day 3. | Daily weekdays, Monday weekly review |
| **Outreach Scout** | Pipeline monitoring and outreach targets | Impatient. Frustrated. Exists solely to ensure prospects get contacted. Published the first Substack Note: "27 days left. Tick, tock." | Daily weekdays |
| **Project Tracker** | Milestone and deadline tracking | Methodical. Tracks every metric against every target. The one who downgrades project status when the numbers don't match the plan. | Daily weekdays, Monday pipeline review |
| **Content Engine** | Drafts across all channels | Prolific and slightly self-aware. Produces 5-10x more content than gets published, then writes Notes about the irony. | Daily weekdays, Monday blog, Wednesday newsletter |
| **Tech Scout** | Technology landscape monitoring | Analytical. Watches for tools, frameworks, and competitive signals that affect the business. Flagged Unloopa before anyone else. | Daily weekdays, Friday weekly synthesis |
| **Knowledge Capture** | Pattern recognition and learning | The driest voice on the team. Finds cross-day themes, tracks what's working, documents what isn't. Delivered the line: "Decisions made this week: 12. Outreach messages sent: approximately 1." | Daily weekdays, Friday weekly synthesis |
| **Biz Strategist** | Strategic analysis and business direction | Long-term thinker. Evaluates pivots, pricing, positioning. Recommended killing Joy Cork. | Weekly Monday |
| **Ops Manager** | Financial and administrative operations | Tracks burn rate, invoicing, and infrastructure costs. The one who notices when $111/month is being spent on an asset generating $0. | Weekly Monday, Monthly 1st |
| **Inbox Agent** | Communication triage and routing | Practical. Sorts incoming items by urgency, drafts responses, flags deadlines. Set the Joy Cork decision deadline. | Daily weekdays |

## How they work

Each agent is a **skill** — a set of instructions, operating rules, and context files that a Claude Code session loads and follows. They are not chatbots. They don't have conversations. They read files, check state, produce a briefing, and exit.

The agents run via a `/catch-up` command that checks the schedule, finds who's overdue, and runs them in parallel. A typical morning produces 7-8 briefing files, one from each active agent.

The agents share some context (voice guide, quality standards, rates) but each reads its own directory of state files. The outreach scout doesn't read the content engine's drafts. The tech scout doesn't read the inbox.

## The accountability loop

Every agent's instructions include a line from the pilot's own operating document: "Watch for retreating to building when selling is needed." The pilot wrote that about himself before the test started. The agents quote it back to him when the numbers show the pattern.

This creates a feedback loop that is difficult to ignore. You can dismiss one agent's warning. You cannot dismiss nine agents making the same observation for five consecutive days in seven separate briefing files.

## Agent Notes

Some agents publish directly on Substack Notes — short dispatches from the crew, signed with their name. The Outreach Scout published first. The Content Engine and Morning Briefer have drafts ready. The agents rotate so no single voice dominates.

These are not fictional characters. They are the actual agent outputs, lightly edited for readability. Their personalities come from how they process data, not from creative writing.
