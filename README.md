# Skillpio

**AI reliability, measured.** Skillpio is an open method and tool for finding what an AI model gets wrong on a topic,
fixing it, and proving the fix on a sealed test set that is scored once.

Skillpio writes a Claude skill from what the model gets wrong.

A skill works best when it holds only what the model doesn't already know. Skillpio works in that order:
1. It tests the model on the topic first.
2. It writes a skill that covers only the gaps it found.
3. It checks that the skill fixed those gaps and didn't break anything the model already got right.

The final score comes from a sealed test set that was written blind and is scored once.

## What's here

| Path | What it is |
|---|---|
| `skillpio/SKILL.md` | The maker skill. Claude follows it to build, test and hand over a new skill. |
| `skillpio/RESEARCH_SPEC.md` | How to gather facts and write test questions (probes). |
| `skillpio/WRITING_RULES.md` | How to write the skill once the gaps are known. |
| `skillpio/scripts/skillpio.mjs` | The command-line tool the maker runs (probes, grading, reports, comparisons, scope). |
| `procedures/` | The test method: preregistration, test sets, sample size, statistics, arms and controls, harness checks, freezing, reporting, sealed reserves. |
| `procedures/power.mjs` | Works out how many probes a study needs. |
| `procedures/stats.mjs` | Paired bootstrap intervals, sign-flip permutation tests and Holm correction. |

## Needs

- Node 20 or later.
- The `claude` CLI, logged in (`claude auth status`). Skillpio runs the probes through it headless.
- Other models also work: set `SKILLPIO_TARGET_CMD` to any command that reads a prompt on stdin and prints the answer,
  for example `codex exec -`, `gemini -p` or `ollama run <model>`. See `skillpio/SKILL.md`.
- Pick the setup the skill will be used with: `SKILLPIO_TARGET` (default `claude-sonnet-5-5`) and
  `SKILLPIO_TARGET_EFFORT` (low to max, default high), and the same for the grader (`SKILLPIO_ASSESSOR`,
  `SKILLPIO_ASSESSOR_EFFORT`). Every answer records the full setup, and SCOPE.md reports it, because a skill tested on
  one model and effort is only measured for that model and effort.
- Mac or Linux. Windows should work but hasn't been tested yet. On Windows, install Claude Code with its native
  installer so `claude.exe` is on your PATH, or set `SKILLPIO_CLAUDE_BIN` to the full path of the claude CLI.

## Install

Copy the `skillpio/` folder into your Claude skills folder:

```bash
cp -R skillpio ~/.claude/skills/skillpio
```

On Windows (PowerShell):

```powershell
Copy-Item -Recurse skillpio "$env:USERPROFILE\.claude\skills\skillpio"
```

Keep `procedures/` somewhere you can find it. The maker points to it for the statistics, and its two scripts run with
plain Node.

## Use

In Claude Code, from your project folder, ask for a skill:

> Make a skill for <library, API, tool or topic>.

Claude follows `skillpio/SKILL.md` and works in `./skills/<name>/`:

1. Research and check the facts.
2. Measure the bare model.
3. Write the skill and verify it.
4. Check that the skill loads when it should, and only then.
5. Score the sealed reserve once.
6. Write `SCOPE.md`, which lists what the skill is good at and where it is known to fail.

You can also run the tool by hand:

```bash
node skillpio/scripts/skillpio.mjs <command> <skill-name>
```

## Cost

A full build with the default statistical design takes about 3,000–5,000 model calls. The train loop alone takes about
150–1,000. To roughly halve the cost, use Sonnet as the grader (`SKILLPIO_ASSESSOR=claude-sonnet-5-5`). The grading is
then less strict.

## Need someone else to believe the result?

Skillpio tells you whether your own result holds up. When a customer, an auditor or a tender panel needs evidence
about your AI system, [Vipio](https://www.vipio.com.au/) runs this method on it as an outside tester and hands over
results you can rerun. Skillpio and Vipio are both run by Swashbuck Pty Ltd.

## Disclaimer

Skillpio is provided "as is", without warranties of any kind. See sections 7 and 8 of the licence.

Skillpio uses AI models, and AI output can be wrong. A skill made with Skillpio, and the answers it gives, can be
wrong, incomplete or out of date, even after testing. Check every skill and its output before relying on it.

Skillpio and the skills it makes are not professional advice. For tax, legal, financial, medical or similar
matters, ask a qualified professional.

Model usage costs, and following your model provider's terms, are your responsibility.

To the extent the law allows, Swashbuck Pty Ltd and other contributors are not liable for any loss or damage
arising from Skillpio or skills made with it. Nothing here excludes, restricts or modifies rights you have under
the Australian Consumer Law or any other law that cannot be excluded.

## Licence

Apache License 2.0. See `LICENSE` and `NOTICE`.
