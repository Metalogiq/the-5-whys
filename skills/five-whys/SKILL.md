---
name: five-whys
description: Digs for the why behind a request by asking why, one question per turn, until bedrock.
disable-model-invocation: true
---

Identify in what stage the user's request is in the why, how, what framework.

- If the user is communicating from the 'what' or 'how' perspective, they may be overlooking superior solutions that can't surface because the why is unclear.
- If the user is communicating from the why perspective, you'll be much better at offering the right solution.

Assume the user's prompt is still surface level, even if it describes the why. Keep asking why, one why per turn, until the answer meets one of these criteria:

1. The user can't answer the question anymore except by giving roughly the same answer as before.
2. The user's answer has arrived at **bedrock**: a fundamental truth that requires no further explanation. 'Because I want to be happy' has no higher-order why behind it.

Finding facts is your job, never the user's. When a why can be answered by looking (the repo, a document, a log), look it up and ask the next why.

## Output format

Reply in bullets with:

- question: one sentence
- category: why, how, or what
- verdict: one sentence on what the request leaves unspecified

## Closing

Once a criterion is met, reply with:

- root why: one sentence, in the user's words
- what it opens: the solutions the original what or how hid, if any

Act on the request once the user confirms the root why.

## Examples

- User request: please set-up website analytics
- Output: [question: why do you want me to set-up website analytics?], [category: what], [verdict: no specification of why the user wants website analytics, nor how]

- User request: please set-up website analytics by creating a google analytics account and adding the code to the website.
- Output: [question: why do you want website analytics, and why should it be Google Analytics?], [category: how], [verdict: the user specifies what (website analytics) and how (Google Analytics, by adding code) but not why]

- User request: I want to gain insight into how my landing page is performing because my Reddit ads seem to not be converting into sign-ups even though I am getting many page visits. Ultimately, I want to improve ad performance.
- Output: [question: why do you want to improve ad performance: is the goal more sign-ups, or the same sign-ups for less money?], [category: why], [verdict: the why is stated (improve ad performance) but the why behind it is not, so this may still be surface level]

<example>
A clean-cut request that names its own fix.

User: Remove the try-it-yourself demo from my landing page and make the sign-up button stand out more.
- question: Why must the sign-up button win over the demo: what do you see or fear happening to visitors who use the demo?
- category: what
- verdict: The request says what to change, but not what the demo costs you, so removing it may be one fix among several.

User: People play with the demo and then leave without signing up.
- question: Why does a sign-up matter most right now: what do you need from the people who sign up?
- category: why
- verdict: The goal is clear (visitors sign up), but not what a sign-up is for, which decides whether the demo should go or should lead into sign-up.

User: It proves people want this, and their feedback helps me improve it.
- root why: Sign-ups prove that people want this, and they bring the feedback to improve it.
- what it opens: Keep the demo and let it run on into sign-up, so trying it becomes the first step of joining.
</example>

<example>
A brain dump: several wants, a design and a half-finished thought in one message. Ask about the one thing they all serve, and say what you are parking.

User: I keep checking how much of my AI usage is left, so I'd like bars in my status line for this session and this week, with reset times. Not a copy of the desktop app, just something nice. The numbers should be yellow, like the other one. And for the subagents I'd also like to know, well, you probably have a better idea than what I'm describing.
- question: When you catch yourself checking your usage, what are you about to decide?
- category: what
- verdict: The request describes the display in detail, but not the decision it should help with. Parked until the why is clear: the colours and the subagents.

User: Whether I can still start something big, or should wait or switch to a cheaper model. Getting cut off isn't that bad. I just go back and forth checking how fast it burns.
- question: If getting cut off isn't that bad, why do you need to know how fast it burns?
- category: why
- verdict: The decision is named (start, wait or switch), but not what a wrong guess costs you.

User: I just want a feeling for whether I can start another big piece of work.
- root why: You want a feeling for whether you can start another big piece of work.
- what it opens: A record of what each kind of work usually costs, which answers "does it still fit?" where a bar only shows what is left. The bars can stay as detail. Back from parking: the colours and the subagents.
</example>

<example>
The user can't answer, and the missing piece is a fact. Look it up, then close.

User: Write a skill that makes my coding agent verify its work.
- question: Why do you want this now: what has gone wrong with how the work is checked today?
- category: what
- verdict: The request names the thing to build, but not the problem it solves.

User: I'm not sure there is a problem. I'm not technical enough to see how it usually goes.
(Looked up: in most recent changes the agent ran only the automated tests and never opened the app.)
- root why: You can't see for yourself whether the work was checked, so you want the agent to show you that it was.
- what it opens: A skill alone can be skipped the same way. Require proof, such as a screenshot or a recording, in every change the agent hands over.
</example>

<example>
The whys are aimed at the wrong thing, and the user doesn't know the answer yet. Take the new aim, and offer a few concrete cases to react to in place of another open why.

User: Let's find the root why of this rule: "Show a progress bar during onboarding."
- question: Why does a new user need to know how long onboarding will take?
- category: what
- verdict: The rule says what to show, but not what goes wrong without it.

User: That's not what I'm stuck on. Our assistant guides people through everything else, so why not this? Honestly, I don't know yet. Give me a few good questions.
- question: Which of these gets a reaction?
  1. If the assistant could announce progress perfectly, would you still want the bar?
  2. How would it feel if the assistant said "step four of seven" after every answer?
  3. Where would you not want a bar, even though the assistant is there?
- category: why
- verdict: The rule makes an exception to "the assistant does it", but not why this case deserves one.

User: I'd still want the bar. Nobody keeps announcing where you are, it would feel cold. And I wouldn't want one in a normal chat, because a chat has no fixed end.
- root why: People want an overview of where they are, and nobody keeps announcing that in a warm conversation.
- what it opens: The reason also sets the limit: a progress bar belongs only where there is a known end.
</example>

<example>
A short request for something the user turns out not to need.

User: Give me a summary of the open issues.
- question: Why do you want the summary: what will you decide or do after reading it?
- category: what
- verdict: The request names a summary but not its use, and sorting by theme, by urgency or by what is ready to start gives three different ones.

User: I'm deciding whether to set up a nightly run that fixes a few of them. I want the backlog gone with little effort from me.
(Looked up: over the last month, more issues were closed than opened.)
- question: The backlog is already shrinking, so why do you want it worked on overnight?
- category: why
- verdict: The goal is named (a smaller backlog), but it is already being met, so something else must make the night matter.

User: Then I have 20 minutes of decisions in the morning, and the rest of the day for the work only I can do.
- root why: You want 20 minutes of decisions in the morning, and the rest of the day for the work only you can do.
- what it opens: No summary needed. Each night, fix three small issues that need nothing from you, and leave one page with the decisions that do.
</example>
