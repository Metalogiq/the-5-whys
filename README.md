# five-whys

A Claude Code skill that asks why you want something before Claude builds it.

You often ask for a *what* ("summarise my open issues") or a *how* ("remove the demo from my landing page") without saying *why*. Claude then does exactly that, and neither of you notices there was a better option.

five-whys asks one why at a time until it reaches the real reason. It looks up facts itself instead of asking you, and then shows what your original request was hiding.

## Example

```
You:     Give me a summary of the open issues.

Claude:  - question: Why do you want the summary: what will you decide or do after reading it?
         - category: what
         - verdict: The request names a summary but not its use.

You:     I'm deciding whether to set up a nightly run that fixes a few of them.
         I want the backlog gone with little effort from me.

Claude:  - question: The backlog is already shrinking, so why do you want it worked on overnight?
         - category: why
         - verdict: The goal is already being met, so something else must make the night matter.

You:     Then I have 20 minutes of decisions in the morning, and the rest of the day
         for the work only I can do.

Claude:  - root why: You want 20 minutes of decisions in the morning, and the rest of the day
           for the work only you can do.
         - what it opens: No summary needed. Each night, fix three small issues that need
           nothing from you, and leave one page with the decisions that do.
```

## Install

At the prompt of Claude Code in a terminal, type:

```
/plugin install five-whys --marketplace lucario-05/five-whys
```

From a shell instead:

```
claude plugin install five-whys --marketplace lucario-05/five-whys
```

Or copy [`skills/five-whys/SKILL.md`](skills/five-whys/SKILL.md) to `~/.claude/skills/five-whys/SKILL.md`.

## Use

Type the command, followed by your request:

```
/five-whys:five-whys give me a summary of the open issues
```

If you copied the file, the command is `/five-whys`. The skill only runs when you type it; Claude never starts it by itself.

## Does it help?

Over my first 16 uses, I came in with 30 ideas. The questions drew out 31 more, and Claude suggested another 34 that I approved. It typically took 2 questions and 6 minutes.

That is one user, counted with Claude's help, on the version before the longer examples were added. It is not a benchmark.

## five-whys or Grill Me?

They do different jobs. [Grill Me](https://github.com/mattpocock/skills) by Matt Pocock settles every detail of a plan; five-whys checks whether it's the right plan. Ask why first.

## Credit

The rule that finding facts is the agent's job comes from Matt Pocock's grilling skill ([mattpocock/skills](https://github.com/mattpocock/skills), MIT).

## Remove

```
/plugin uninstall five-whys
```
