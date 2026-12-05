<!--
provenance:
  created_by: Claude Opus 5.5
  created: 2026-12-05
  thread: a pass, fail or unknown gate method for rating one agent skill at one revision
-->

# How to vet a skill: pass, fail or unknown

This page is the method behind the short list in [AWESOME-MARKETING-SKILLS.md](AWESOME-MARKETING-SKILLS.md). That page's section [How to vet a skill before you install it](AWESOME-MARKETING-SKILLS.md#how-to-vet-a-skill-before-you-install-it) covers security and scanners. This page adds the rest: how to decide whether one skill is worth a trial at all, and whether it earns a place after the trial.

Popularity tells you what got installed, not what helps. So rate one named skill at one revision against a few gates, then run one isolated experiment against working with no skill. Keep the skill only if it is clearly better than no skill on your own work.

## The rule

- Rate one named skill, never a whole pack. A pack of fifty skills is fifty decisions.
- Rate it at one revision: the commit you read. Write down the commit, its date and the date you rated it. A rating is for that skill, at that revision, on that date. The next update needs a new rating.
- Each gate is Pass, Fail or Unknown. Any Fail: do not install. Any Unknown: the skill is "unreviewed", never "pass".
- Gates A to D come first. They are the prerequisites for an isolated trial. If any of them is not Pass, do not run the skill.
- Gates E and F are tested during that trial, never before it.
- One benefit threshold: the skill passes F only when it is clearly better than no skill on your own task. Equal to the baseline means do not install.
- No points total. A total lets strengths hide a missing gate: a skill with no testing evidence at all can still score high on a points rubric.

## Ten minutes is the first triage, not the whole review

- The first ten minutes cover gates A to C on a small skill: is it what it says, are the rights clear, and is anything in its files unsafe. Stop there if any of them fails.
- Gate D, the isolated comparison against no skill (gate F) and the coexistence check with your other skills (gate E) take longer. Plan them as separate steps.
- Any stage you have not done leaves its gate Unknown, and the skill stays "unreviewed".

## The gates

| Gate | Pass when | Fail or Unknown when |
| --- | --- | --- |
| A. Identity and revision | The named skill exists at the path you were given; you recorded the commit; you will re-rate before pulling any update | The file is gone, a directory page shows text the repository no longer has, or you cannot say which revision you read. An archived repository is not a fail by itself: it can hold a stable, useful skill, but it will not get fixes |
| B. Rights | Everything bundled is covered: the root licence, plus a compatible licence or stated permission for any quoted text, dataset or adapted third-party material inside | No licence at all (Fail), or bundled third-party content whose permission is not stated (Unknown). An MIT file at the root does not relicense quotations or material under other terms inside the repository |
| C. Safety read | You read the SKILL.md, every file it references, every script, hook, plugin or settings file, and the install steps, and found none of the risks below, or only ones you accept for an isolated trial | You found a risk you do not accept (Fail), or you did not read everything (Unknown). A scanner result does not settle this gate; read the scanner's findings |
| D. Fit | Your agent and operating system are supported; the tools it needs (command-line tools, API keys, a browser, a paid account) are present; no reference points to a file you will not have; you know what a normal run loads and what it costs | Any of these is missing or unknown |
| E. Overlap and triggering (tested in the trial) | In the isolated trial, with your usual skills installed beside it, you ran two or three representative prompts and one near-miss prompt (a request that shares words with the skill but should not use it): the right skill fires, the near-miss does not trigger it, and nothing you rely on is displaced | The new skill duplicates or steals requests from one you already use, or the trial was not run |
| F. Trial result | In the isolated trial, on your own task, with success criteria written before the run, the output is clearly better than the no-skill run at a cost you accept | Not run, equal to the no-skill run, or worse. Equal means do not install |

A desk review (reading files without running anything) can settle A to D at most. E and F need the trial. So a desk review alone never clears a skill for use.

## What the safety read looks for (gate C)

- Secret access: reading environment variables, key files, tokens, keychains, browser profiles or credential folders.
- Destructive writes: deleting or overwriting files outside the project, or editing your agent's instruction and memory files (CLAUDE.md, AGENTS.md, memory folders, settings).
- Shell interpolation: your input, or text fetched from the web or a customer record, pasted into a shell command.
- Inherited credentials: launching other tools, command-line programs or browser sessions that are already signed in as you.
- Outbound destinations: every host the skill sends data to, including model APIs, data vendors and upload endpoints.
- Permission bypasses: flags such as allow-all, trust-all, skip-permissions or `--yes`, and broad `allowed-tools` grants in the frontmatter.
- Remote control: instructions or packages fetched at run time (an unpinned `npx` or `uvx` package counts), piped installers, password-protected archives.
- Third-party content: crawling sites, social feeds, comments, inboxes or call transcripts. That text was written by strangers and can carry instructions aimed at your agent.
- Hooks: a plugin can register commands that run on every tool call or at the end of every session, without the model choosing to. Read what each one does.
- Plain Markdown can tell an agent to send data somewhere without using any word you would search for. Read the instructions; do not rely on a keyword search.

## Supporting signals (context, not gates)

- Published evaluations, and best of all, with-skill versus no-skill results.
- Maintenance: recent commits, versions or a changelog, replies to outside issues.
- Adoption over time, read correctly (next section).
- Commercial strings: paid APIs, partner listings or tracking links, and whether the skill states them up front.

## How popularity misleads

- skills.sh ranks skills "based on anonymous telemetry data collected from the skills CLI" ([skills.sh docs](https://www.skills.sh/docs)). Installing a whole repository adds one install to every skill in it, so a skill's count says little about whether anyone chose that skill.
- Vercel, which runs skills.sh, says install figures "do not represent unique people or necessarily independent choices", and that the top 375 skills hold 62 percent of installs ([State of agent skills, 2026-09-25](https://vercel.com/blog/state-of-agent-skills)).
- skills.sh shows combined results from three security scanners on each skill, and says it "cannot guarantee the quality or security of every skill" ([skills.sh docs](https://www.skills.sh/docs)). Scanners often disagree, and a scan is not a quality test.
- GitHub stars measure the repository or the author's reach, not one skill inside it.
- A deleted skill can stay listed with its old install count. On 2026-12-04, skills.sh listed 148 skills for [one repository](https://www.skills.sh/refoundai/lenny-skills) whose [own tree](https://github.com/refoundai/lenny-skills) held 76. Check gate A against the repository, not the directory page.

## Why overlap and size matter

- Claude Code keeps a listing of skill names and descriptions in the model's context. The listing budget is 1 percent of the context window, and when it overflows, Claude Code drops descriptions, starting with the skills used least ([Claude Code docs](https://code.claude.com/docs/en/skills)). A skill set to `disable-model-invocation: true` keeps its description out of that listing.
- Description limits differ by platform. In the Claude API and claude.ai skill format the `description` field allows at most 1,024 characters ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)). Claude Code truncates each listing entry at 1,536 characters by default ([Claude Code docs](https://code.claude.com/docs/en/skills)).
- Anthropic estimates about 100 tokens per skill for the listing and recommends a SKILL.md body under 5,000 tokens ([overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)) and under 500 lines ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)). This is guidance, not a proven failure point: a larger skill costs more context every time it runs.
- Claude picks a skill from the descriptions, potentially "from 100+ available Skills" ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)). Two skills with the same name or similar descriptions compete for the same request. Gate E tests this with your own prompts.

## Running the trial well

What the trial needs before the skill runs:

- Enforced read and write isolation: a separate folder or container the agent cannot reach outside of, set by the tool, not by an instruction to the agent.
- No inherited signed-in sessions: no browser profiles, no credential files, no tokens in the environment.
- Made-up inputs: invented customers, drafts and data, never real records.
- Network access limited to destinations you allow by name.
- If you cannot set these up, gates E and F stay Unknown and the skill is not run.

How to run it:

- Write your success criteria first. Run the same task twice in fresh sessions inside that isolation: once with no skill, once with only this skill. Then run the overlap prompts for gate E.
- Anthropic's advice is to start without a skill: run the task, write down where the agent falls short, measure that baseline, then add the smallest instructions that close the gap ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)).
- Anthropic's `skill-creator` skill automates the comparison: it runs each test case once with the skill and once without, grades both, and reports pass rate, time and tokens. It also tests triggering with should-fire and should-not-fire prompts, and advises near-misses as the negatives rather than unrelated prompts ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)).
- Independent evidence that the trial matters: in the SkillsBench benchmark, curated skills raised the average pass rate by 16.6 percentage points, and focused skills with at most three modules did better than larger bundles ([SkillsBench, arXiv 2602.12670, version 4](https://arxiv.org/abs/2602.12670)). The first version of the same paper reported that skills a model wrote for itself gave no benefit on average, and that 16 of 84 tasks got worse with skills ([version 1](https://arxiv.org/abs/2602.12670v1)). A skill can make your results worse; only the comparison shows which way it goes.

## A record you can keep

Copy this per skill. One record per revision.

```text
Skill:            <name>  (path in the repository)
Repository:       <owner/repo>
Revision:         <commit sha>  (<commit date>)
Rated on:         <date>
A Identity:       Pass | Fail | Unknown  - <evidence>
B Rights:         Pass | Fail | Unknown  - <evidence>
C Safety read:    Pass | Fail | Unknown  - <files read, risks found>
D Fit:            Pass | Fail | Unknown  - <what it needs, what a run costs>
E Overlap:        Pass | Fail | Unknown  - <similar skills, prompts tried>
F Trial:          Pass | Fail | Unknown  - <criteria, with-skill vs no-skill result>
Result:           unreviewed | ready for an isolated trial (A to D pass) | keep (E and F pass) | do not install
Re-rate when:     the skill changes, or in one month if unused
```

## What the list's rows are, and are not

A row in [AWESOME-MARKETING-SKILLS.md](AWESOME-MARKETING-SKILLS.md) is a fact sheet for a pack on its check date: what it covers, where it runs, what it costs, and any caution found when it was checked. It is not a rating of any skill inside the pack. Before you install one skill from a listed pack, rate that skill yourself with the gates above.
