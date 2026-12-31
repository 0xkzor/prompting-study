# AI agents

Let AI do the whole job. 36 words.

## Start with these

### Plan mode

Instead of: think before you start
Meaning: Claude makes a plan first and changes nothing.
Use it when: The job is big or hard to undo.
What you get: You catch a wrong direction early, when it costs nothing.
Say: Move my app to a new database. Start in plan mode. Show me the steps and the risks, then wait for my yes.

### Acceptance criteria

Instead of: make sure it’s right
Meaning: A list of things that must be true when the work is done.
Use it when: You are tired of “done” when it isn’t done.
What you get: The agent knows when to stop, and you know what to check.
Say: Build an offline notes app. Acceptance criteria: works without internet, no errors, every total matches a separate sum.

### Tool use

Instead of: do it, don’t just tell me
Meaning: When an AI runs things: search, files, commands.
Use it when: It tells you how, but doesn’t do it.
What you get: Real work and real checks, not only advice.
Say: Check if my website works. Rely on tool use: open the page, take a screenshot, and check it yourself.

### Subagent

Instead of: get a helper
Meaning: A second AI that does one part and reports back.
Use it when: There is a lot to read, but you need a little.
What you get: Big jobs stay clean, because each helper sees only its part.
Say: Use a subagent to read all 40 files and give back only what matters.

### Parallel agents

Instead of: do many things together
Meaning: Several agents working at the same time.
Use it when: The parts don’t depend on each other.
What you get: It finishes faster, when the parts don’t depend on each other.
Say: Make three pages for my site. Run 3 parallel agents, one for each page. They must not edit the same file.

### Orchestrator

Instead of: someone should manage them
Meaning: The main agent that splits the work and joins the results.
Use it when: The job is too big for one agent.
What you get: Many agents act like one team.
Say: Rebuild my whole website. You are the orchestrator. Split the work, give each agent one job, and check the results.

### Evaluator

Instead of: check your own work
Meaning: A separate agent that judges the result with fresh eyes.
Use it when: You want an honest check.
What you get: Mistakes get found by someone who didn’t make them.
Say: Use a fresh evaluator. Give it only the goal and the result, and let it find faults.

### Stop condition

Instead of: it never ends
Meaning: The rule that says when to stop.
Use it when: It could go on forever and use up your limit.
What you get: You don’t waste time and money.
Say: Fix the bugs until the app works. Stop condition: all tests pass, or 5 tries. Then report what is still wrong.

### Human in the loop

Instead of: ask me before you do it
Meaning: The agent waits for a person at the important moments.
Use it when: It can send, delete or pay.
What you get: Nothing is sent, paid or deleted without you.
Say: Clean my inbox. Keep a human in the loop: ask me before you send, delete or pay anything.

### Handoff

Instead of: continue this in a new chat
Meaning: A summary that lets another agent carry on the work.
Use it when: The chat is too long, or you change tools.
What you get: The next chat starts where this one stopped.
Say: Write a handoff: the goal, what is done, what failed, and the next step.

## Plan the work

### Goal

Instead of: this is what I want in the end
Meaning: The end result, not the steps.
Use it when: You keep giving tiny steps.
What you get: It can find its own way.
Say: Build a booking page for my salon. Goal: a customer can book in under 30 seconds on a phone.

### Task breakdown

Instead of: cut it into small jobs
Meaning: One big job made into small ones.
Use it when: The job is big.
What you get: Each part can be checked.
Say: Build a booking page for my salon. Do a task breakdown first. No task longer than 30 minutes.

### Milestone

Instead of: show me when a part is ready
Meaning: A point where something works.
Use it when: The job takes hours.
What you get: You see progress early.
Say: Build a booking page for my salon. Stop at each milestone and show me the page.

### Dependency

Instead of: what must be done first?
Meaning: A job that must wait for another.
Use it when: The order matters.
What you get: No waiting and no redoing.
Say: Build a booking page for my salon. Mark each dependency, so we know what can start now.

### Autonomy level

Instead of: how much can it decide?
Meaning: What it may do without asking.
Use it when: It asks too much or too little.
What you get: No surprise and no endless questions.
Say: Build a booking page for my salon. Autonomy level: decide colours and layout yourself, ask me about prices.

### Definition of done

Instead of: when is it finished?
Meaning: What must be true before it says done.
Use it when: It says done too early.
What you get: "Done" really means done.
Say: Build a booking page for my salon. Definition of done: tested on a phone, no errors, screenshot sent.

### Decision log

Instead of: why did you do that?
Meaning: A list of choices and reasons.
Use it when: It works while you are away.
What you get: You can check them later.
Say: Build a booking page for my salon. Keep a decision log: what you chose, why, what you rejected.

### Requirements gathering

Instead of: don’t start yet
Meaning: Questions before the work.
Use it when: A wrong guess would be costly.
What you get: No wrong work.
Say: Build a booking page for my salon. Do requirements gathering first: ask only the questions that would change the result.

### Fan-out

Instead of: send many helpers
Meaning: One job given to many agents at once.
Use it when: Many same-size parts.
What you get: Big reading done quickly.
Say: Fan-out: one agent for each of the 12 files, then put it all together.

### Specialist agent

Instead of: one who knows this well
Meaning: An agent with one skill and its own rules.
Use it when: One area needs extra care.
What you get: Better work on hard parts.
Say: Make a specialist agent that checks only security.

### Shared state

Instead of: they should know what the others did
Meaning: One place that all agents read and write.
Use it when: Several agents work together.
What you get: They don’t repeat work.
Say: Use one file as shared state: task, owner, status.

### Background task

Instead of: do it while I do something else
Meaning: Work that runs while you go on.
Use it when: A step takes minutes.
What you get: You don’t wait.
Say: Run the tests as a background task and tell me only if they fail.

### Swarm

Instead of: use many agents
Meaning: Many agents working on one goal.
Use it when: Someone tells you to use 20 agents.
What you get: Speed, at a higher cost.
Say: Build a booking page for my salon. Is a swarm worth it here, or is one agent cheaper and better?

## Check and control

### Verification

Instead of: check that it works
Meaning: Proof, not a promise.
Use it when: It says it works.
What you get: You can trust "done".
Say: Do verification: open the page, book a test slot, show me the result.

### Screenshot test

Instead of: look at it yourself
Meaning: It looks at a picture of its own work.
Use it when: The code is fine but it looks bad.
What you get: It sees what you would see.
Say: Take a screenshot test at phone size and list what looks wrong.

### Feedback loop

Instead of: try, look, fix
Meaning: Do it, check it, make it better.
Use it when: The first try is never right.
What you get: It gets better by itself.
Say: Build a booking page for my salon. Work in a feedback loop: change, run, look, fix, up to 5 times.

### Red team

Instead of: try to break it
Meaning: An agent whose job is to attack.
Use it when: Before people use it.
What you get: You find weak points.
Say: Send a red team agent to break the booking form.

### Guardrails

Instead of: don’t ever do this
Meaning: Limits it can’t cross.
Use it when: It has real access.
What you get: Safe, even when it’s wrong.
Say: Build a booking page for my salon. Guardrails: never delete data, never message customers, never spend.

### Checkpoint

Instead of: save before you go on
Meaning: A saved point you can return to.
Use it when: It changes many files.
What you get: One mistake doesn’t ruin all.
Say: Build a booking page for my salon. Make a checkpoint commit before every risky step.

### Escalation

Instead of: call me if you’re stuck
Meaning: When it must stop and ask you.
Use it when: It tries the same thing again and again.
What you get: It doesn’t go in circles.
Say: Build a booking page for my salon. Escalation: after 3 failed tries, stop and tell me what you know.

### Token budget

Instead of: don’t use up my limit
Meaning: The most it may use.
Use it when: Your limit is almost gone.
What you get: No surprise at the end.
Say: Build a booking page for my salon. Token budget: stay small. Read only the files you need.

### Trace

Instead of: show me what it did
Meaning: A record of every step.
Use it when: An agent gave a bad result.
What you get: You see where it went wrong.
Say: Read this trace and find the first wrong step.

### Eval set

Instead of: how do I know it got better?
Meaning: Fixed examples with right answers.
Use it when: You change a prompt often.
What you get: You measure, not guess.
Say: Make an eval set of 20 real questions with correct answers.

### Regression check

Instead of: did it break the old thing?
Meaning: Testing old things after a new change.
Use it when: After every big change.
What you get: New work doesn’t hurt old work.
Say: Run a regression check on the 5 main actions.

### Tool description

Instead of: it uses the wrong tool
Meaning: The text that tells an agent what a tool does.
Use it when: You build your own agent.
What you get: It picks the right one.
Say: Improve each tool description: when to use it, when not, one example.

### Progress report

Instead of: what are you doing now?
Meaning: Short updates during long work.
Use it when: The job is long.
What you get: You know without asking.
Say: Build a booking page for my salon. Give a progress report in 2 lines after each part.
