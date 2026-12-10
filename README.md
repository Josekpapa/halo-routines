# halo-routines

**Ready-to-use AI agent routines: give a task once, let an agent repeat it every hour, day or week.**

These are the routines we run at Lyra Engine, a one-founder company that runs on its own AI agents. Each one is a plain Markdown file: a schedule, the inputs it reads, the steps, and the rule for what the agent may do on its own.

They're written for [HALO by Lyra Engine](https://www.lyraengine.site), where you paste a routine into an agent and pick when it runs. They also work as prompts in any agent tool that can run on a schedule.

## Routines

| Routine | Runs | What you get |
|---|---|---|
| [`morning-brief`](routines/morning-brief.md) | Daily, 07:00 | Yesterday's numbers vs. the day before, and what needs you today |
| [`inbox-triage`](routines/inbox-triage.md) | Every 20 min, work hours | New messages sorted, simple ones answered as drafts, the rest flagged |
| [`nightly-close`](routines/nightly-close.md) | Daily, 22:30 | How the day went, what shipped, the plan for tomorrow |
| [`weekly-review`](routines/weekly-review.md) | Mondays, 08:00 | Last week's audit and a draft plan for this week |
| [`content-ideas`](routines/content-ideas.md) | Daily | Three post ideas from what happened today, in your voice |
| [`follow-up-tracker`](routines/follow-up-tracker.md) | Daily | Every open conversation that's waiting on you, oldest first |

## The one rule in every routine

**Agents draft. The human sends.** No message, payment, merge or post goes out without your OK. Every routine here ends in a draft or a report, never a send.

## Use it in HALO

1. Open HALO → Office → hire an agent.
2. Paste the routine file as its instructions.
3. Set the schedule from the routine's header, and pick its brain: a free local model or your own Claude account.

## Contributing

Have a routine that saves you time every week? Open a PR with one Markdown file in `routines/` following the same format.

## License

MIT.

---

**Español:** Rutinas listas para agentes de IA: dales una tarea una vez y que la repitan cada hora, día o semana. Hechas por [HALO by Lyra Engine](https://www.lyraengine.site). Regla de todas: los agentes redactan, el humano envía.
