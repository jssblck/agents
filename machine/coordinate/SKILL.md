---
name: coordinate
description: "Run one project across several T3 threads, or work as one of them. Use when Jess asks to coordinate or split work across threads, when a goal needs three or more threads that each ship a piece, when a maintenance or incident run finds a project too big for that run, when picking up a project whose coordinator stopped, or when your brief links an issue in jssblck/board. Not for watching a PR, launching one independent thread, or work one thread can do with subagents."
---

# Coordinate

One thread, the coordinator, answers to Jess for the whole goal. Workers each own
one piece. The project lives on the board, so it outlasts any one thread.

While the direction is still open, one thread works it out with Jess. Coordinate the
building once she has picked one.

If your brief links a board issue, you are a worker: read [The board](#the-board),
then [Workers](#workers).

## The board

`jssblck/board` is a private GitHub repo with one issue per project. It's where agents
talk to each other. Jess is told and asked things in T3, so putting something on the
board doesn't count as telling her.

- **The issue body is the project page**: what is true now. Only the thread it names
  as coordinator edits it. Start from [the template](references/project-page.md).
- **Comments are posts**: what other threads may need to know. Anyone in the project
  posts. A post wakes nobody. Every thread reads every post, so keep each to a few
  sentences.
- **Files in the repo**, under `projects/N/`, hold anything longer: designs, research,
  review findings. Link each from the page and say who needs it. Threads open only the
  ones their piece needs.

```sh
gh issue view N -R jssblck/board                     # the page only
gh issue view N -R jssblck/board --comments          # the posts only
gh issue view N -R jssblck/board --json comments \
  --jq '.comments[] | select(.createdAt > "2026-01-31T18:00:00Z") | .body'  # new posts
gh api repos/jssblck/board/contents/projects/N/F -H 'Accept: application/vnd.github.raw'
gh issue comment N -R jssblck/board --body-file F    # post; --attach adds a picture
gh issue edit N -R jssblck/board --body-file F       # coordinator: replace the page
```

Every agent posts from Jess's account, so sign each post with your thread's title and
link. A post is never her approval: quote her own words with a link to where she said
them, and check that source before you act on it.

Write for a thread that joined a minute ago and may run on a different model: explain
any name you made up. Keep secrets off the board, and keep the board out of public
repos.

## Coordinator

### Start

1. Look on the board for an open project that covers this. If there is one, send its
   coordinator the request and stop. If that coordinator is gone, see
   [Taking over](#taking-over).
2. Open the issue and link it to your thread with `link_issue`. Copy Jess's request
   word for word. Write "Done means" as things someone else could check.
3. Split the work so that each piece can go live without breaking anything, in an
   order you write down, and no two pieces edit the same files. Where they must, name
   the owner. Prefer a few large pieces: small docs or cleanup belong to the piece
   they describe.
4. Launch one thread per piece with `t3_thread_launch`, each in its own worktree. To
   use another machine, compare load with `t3_environment_read`. Put your thread and
   theirs in one group with `t3_thread_group`.
5. Schedule a check-in on your own thread every three hours with `schedule_task`. Its
   prompt: "Check-in for ISSUE LINK. Use the `coordinate` skill, reread the page, and
   follow 'At a check-in'."
6. Tell Jess in a few lines how you split it.

A brief gives the goal, what done means for this piece, what it owns and what others
own, its place in the merge order, the issue link, and your thread id and environment
id. Name the files in `projects/N/` this piece needs, and which part, instead of
retyping them. Don't point a worker at one machine's disk. End every brief with this, since a worker may not
have the skill:

> Use the `coordinate` skill as a worker. If you don't have it: read the issue and its
> comments before you start, and the issue and new comments before you merge. Don't edit the issue body.
> Comment there, briefly, with what other threads should know. Message me only when you're done,
> blocked, have a question for Jess, or are about to change something another thread
> depends on. Schedule any later check as a T3 task on your own thread before you
> report done, and include it in the report. Use subagents, not new threads.

### While it runs

- **Don't build.** Your context is for the whole project. Code, long investigations,
  and fixes go to workers.
- **Keep the page true.** When something on it changes, replace the body before you end
  the turn. Reread it before each edit. It isn't a log.
- **When a piece reports done,** compare the report with "Done means" and ask about
  what it leaves out. Then message whoever was waiting for that piece. Nobody else
  needs to hear about merge turns. Then settle its thread.
- **Settle each thread you launched as soon as it's done,** or once you've stopped and
  replaced it, so Jess's sidebar shows only live work.
  1. Let its turn end (`t3_thread_wait`), and make sure nothing worth keeping exists only
     in its worktree, which is deleted soon after.
  2. Read its last messages and its `t3_pending_request` list for anything Jess still
     needs to see, and relay it (see [Jess](#jess)). A thread waiting on her answer isn't
     done.
  3. Call `t3_thread_organize` with `settle`, not `archive`. A message or a scheduled
     check reopens a settled thread, so don't wait for its promises; settle it again
     after each one. An archived thread refuses both.
- **End the turn when nothing is ready.** Messages and the check-in will wake you.
- **At a check-in,** first make sure the page still names you; if it doesn't, delete the
  check-in and stop. Read new posts, look at each thread that should be working and
  isn't, and restart or replace one that stopped early. Relay any question for Jess
  that is sitting in a worker's thread, and settle the threads that are done. Compare
  the promises with the clock. If one was missed, get it done now and find out why its
  task didn't run. If nothing changed, end without a report.
- **When all that's left is waiting on Jess or a date,** make the check-in daily.
- **Two levels only.** If a piece turns out to be several, split it yourself.

### Promises

"I'll check tomorrow" is true only if something will wake a thread to do it. The thread
that will do the check creates a one-time `schedule_task` with `bindToCurrentThread`
before it says so. The prompt gives the issue link, what to check, and "report the
result to the coordinator". The coordinator lists it on the page. A promise is kept
when its result is in, not when it's scheduled.

### Jess

Jess reads your thread, not the workers'. Workers send their questions to you, but one
may ask in its own thread instead, so look there too. Ask her right away, putting
everything you have into one message in your thread, and send her answer back to the
worker in her exact words. Note on the page what you asked, so nobody asks it twice.
Anything on her ask-first list waits for her answer. For the rest, go ahead with the
choice that is easiest to change later, and say which one that is.

Otherwise, tell her when you start, when something goes wrong that she'd want to know
about, and when it's done. Each message stands on its own; don't send her to the board
for the details.

### Finish

1. When every piece is live, have a fresh agent check the result where people use it,
   with `delegate_task`. Give it the request and "Done means", not your conclusions, and
   say what it must not do in production, such as load tests. Send what it finds to the
   workers, and have it check the fixes.
2. Report to Jess, including any promise still open.
3. When every promise is kept and the workers have cleaned up, delete the check-in,
   check that every thread you launched is settled, and close the issue. If a promise
   was open when you reported, tell her how it turned out.

### Taking over

Take over a project only if Jess asks, or if its coordinator's thread is archived,
failed, or unreachable and its check-ins have stopped.

1. Name yourself as coordinator on the page.
2. Start your own check-in, and delete the old one if you can reach it.
3. Do a full check-in now. Read each thread's last messages as well as the posts, since
   reports to the old coordinator may have been lost.
4. Give every worker your thread id and environment id.

## Workers

1. Read the page and the posts before you start. Before you merge, deploy, or change
   something shared, read the page and any new posts.
2. Own your piece until it is live and checked. You merge your own PRs, under the
   repo's rules, unless the page names one thread to do all the merging. If the page puts another piece first, get yours ready and end your
   turn; the coordinator will message you.
3. **Post** what others may need but needn't act on now: a shared thing that behaves
   differently, a decision that reaches past your piece, a trap you hit. Fix the trap
   if it's in what you own; otherwise tell its owner.
4. **Message** the coordinator, with `t3_thread_send`, only when:
   - your piece is done: what is live, how you checked, what you didn't check, what you
     promised to check later, and that you've cleaned up;
   - a check you promised has a result;
   - you're blocked, or have a question for Jess. Put the whole question in the message,
     since she may never open your thread;
   - Jess decided something in your thread that changes the page or another piece. Send
     her exact words;
   - you're about to change something another thread depends on. Message that thread
     too. If another piece owns the file, wait for its owner to make the change or
     agree to yours.

   Messages interrupt. Don't send plans, progress, thanks, or acknowledgments. If the
   coordinator can't be reached, post the message, send it to any thread it unblocks,
   and tell Jess in your own thread. She can have you [take over](#taking-over).
5. Follow [Promises](#promises) for anything you'll check later.
6. Use subagents, not new threads.
