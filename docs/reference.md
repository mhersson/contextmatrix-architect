# Architect reference

This page is for looking things up while you work out a blueprint with the
architect: what you can type, the modes and settings, the cost cap, what to do
when a blueprint stops, and what the marks on the sheet mean. The table below
explains these words. Developers will find the decisions the architect's code
keeps, and why, in [decisions.md](decisions.md).

| Word | Meaning |
|---|---|
| ContextMatrix | A task board where an AI agent builds the work its cards describe. |
| The architect | An AI planner behind ContextMatrix's chat: it interviews you about what you need and writes the cards for it. |
| Blueprint | One need worked out with the architect, from your first message to cards on the board. Each blueprint is one chat session. |
| Card | One piece of work, written for ContextMatrix's AI agent to build. |
| Board | A project's cards in ContextMatrix. The agent builds a card once it is started. |
| Stage | One step of the architect's work, such as Slicing or Solution design. The stages run one after another: the **pipeline**. |
| Slice | A piece of a big need that works on its own (SL1, SL2 and so on). The design stages run once per slice. |
| Round | The questions a stage asks you together, one tab each in the chat. |
| Gate | A stop after a stage, where its result waits to be approved or rejected, by you or by an AI reviewer. |
| Sheet | The drawing beside the chat that shows each stage's result. |
| Scale bar | The strip across the top of the blueprint's pane that shows the pipeline, the mode and the cost. |
| Sign-off | The last gate: the whole plan waits there before the cards go on the board. |
| Mode | How much the architect does without you. See [Modes](#modes). |
| Cost cap | The most the architect may spend on one blueprint. See [The cost cap](#the-cost-cap). |

## Replies you can type

You run a blueprint from its chat in ContextMatrix. Most replies are buttons,
and a click sends the reply for you. What a gate's buttons send can also be
typed, and the commands below can only be typed; answers to a round, and the
choices described under [The mockup](#the-mockup), have buttons of their own.
Capital letters never matter. A message in the message box holds at most 64 KiB
(65,536 bytes), and a longer one is refused, never cut. The boxes in a question
round, and the box a button such as **Reject** opens, stop taking text at about
8,000 characters, so a longer paste is cut there.

### Commands

A command is the whole message: `export` on its own is a command, "export the
list as CSV" is ordinary text. Commands are taken at any point, also while a
stage is working, and are never read as an answer; the table says when each
one has an effect.

| What you type | What it does | When it works |
|---|---|---|
| `abort` | Stops the run that is working now. The blueprint is kept, and an open round stays open. | Any time. Afterwards `continue` runs a stopped stage again; if it stopped the cards going on the board or the run's start, reply `approve`, and for a retrospective, `retrospective`. |
| `continue` or `resume` | Runs the stopped stage again, once. | After a stage failed, was aborted, or was stopped by the cost cap, a usage limit or a failed Claude Code login. See [When a blueprint stops](#when-a-blueprint-stops). |
| `export` | Writes the blueprint's whole record as a set of text files on the architect's server, and says where. | Any time. |
| `cap <amount>`, such as `cap 5` or `cap 7.50` | Sets the cost cap, in US dollars. | Any time. The amount must be above what is spent. See [The cost cap](#the-cost-cap). |
| `cap off` | Removes the cost cap. | Any time. |
| `mode default`, `mode auto`, `mode auto+emit`, `mode yolo` | Switches the mode. | Until the sign-off is approved, and not after the pipeline has ended. See [Modes](#modes). |
| `gate <stage> human`, `gate <stage> auto` | Says who answers a stage's questions and decides its gate, for this blueprint. | Any time. It applies from that stage's next round or gate. See [Gate policies](#gate-policies). |
| `retrospective` | Looks at the cards on the board that struggled (many review rounds, stuck, or far more costly than the rest) and proposes **lessons**, rules that improve the cards of later blueprints; you decide each one in a lesson round. | Once the cards are on the board, while no run is working and no lesson round is open. |
| `lessons` | Lists every lesson from every blueprint, with its state, its scope, its reason and the cards behind it. | Any time. |
| `retire L<n>`, such as `retire L3` | Retires an active lesson: blueprints created afterwards no longer get it. | Any time, for an active lesson only. |

Two commands are strict about their shape. `cap` takes a plain number without
a dollar sign (`cap 5`, not `cap $5`). `gate` takes exactly three words, with
the stage written as one word: `gate shared_decisions human`.

### At a gate

At a gate the stage's result waits on the sheet. The gate's replies are
buttons in the chat and at the foot of the sheet.

| What you type | What it does | When it works |
|---|---|---|
| `approve` | Accepts the version on the sheet; the pipeline goes on. | At an open stage gate, with nothing after it. |
| `reject <feedback>` | Runs the stage again with your feedback; the new version is reviewed again. | At an open stage gate. A bare `reject` only asks what to change. |
| `reject slicing <feedback>` | Runs Slicing, and everything after it, again. | At a Solution design gate (button "Reject slicing"). |
| `reject shared_decisions <feedback>` | Runs Shared decisions, and every slice, again. | At a slice's Solution design gate, when the blueprint has two or more slices (button "Reject shared decisions"). |

Any other text at a gate is kept as a note, and the gate stays open with a
reminder of its replies. Put a space after a stage's name, not a colon. At a
stage's gate, `reject slicing: too many` is read as a plain `reject` of that
gate's own stage, with "slicing: too many" as its feedback. A bare
`reject slicing`, with nothing after it, is likewise a plain `reject`, with the
word "slicing" as its feedback.

### At the sign-off

The sign-off lists the cards in order, any checks left for you after the run
(**follow-ups**, kept in the playbook and not run steps), where the run will
stop for you on an [Unattended](#unattended) blueprint, the assumptions the
plan rests on (one that rests on an AI answer drawn from the product's knowledge names the [knowledge items](#product-knowledge) it settled), and the result of a last check against ContextMatrix (the **preflight**: does every
card's project exist and have a repository, and is there anything to warn
about). In Default and Auto mode it waits for you.

| What you type | What it does | When it works |
|---|---|---|
| `approve` | Puts the cards on the board in ContextMatrix (**emits** them), with a **playbook**, the cards' run order, when there are two or more. | At the sign-off, with nothing after it. Over preflight warnings the button reads "Approve and override warnings"; the reply is the same. |
| `approve <reason>` | Approves, and records your reason. | When Readiness, the stage that checks every card, left cards not ready or found a critical problem across the plan (buttons "Approve over open findings" and "Approve over critical findings"). A bare `approve` then asks for the reason. |
| `reject <feedback>` | Runs the blueprint again from its first decisions, with your feedback: from Shared decisions when they ran, else from the first slice's Solution design. | At the sign-off. |
| `reject slicing <feedback>` | Runs Slicing, and everything after it, again. | At the sign-off. Typed only. |
| `reject shared_decisions <feedback>` | Runs Shared decisions, and every slice, again. | At the sign-off, when Shared decisions ran. Typed only. |
| `reject SL<n> <feedback>`, such as `reject SL2 ...` | Runs that slice's Solution design, and everything after it, again; earlier slices stay. | At the sign-off, with two or more slices. Typed only. |

The typed rejections have no buttons; the sign-off's text lists the ones that
apply. A rejection that names no step of this blueprint is kept as a note, with
a hint.

### After the sign-off

While the session is open, the architect **watches** the emitted cards on the
board and posts each change in the chat. A card deleted in ContextMatrix is
reported once and no longer watched. Deleting the only emitted card, or the
playbook, ends the watch with the closing summary. A playbook whose run reaches
a deleted card waits for you, as ContextMatrix's run does: remove the entry in
ContextMatrix, and the run goes on.

| What you type | What it does | When it works |
|---|---|---|
| `approve` | Picks up where emission stopped, starts a run that Yolo held back, or tries a failed run start again. Nothing is created twice. | After an approved sign-off, when the chat offers "Resume emission", "Start the run" or "Retry the run start". |

### The mockup

When the need adds a screen people will use, or changes how one is laid out
or looks, the architect draws a live **mockup**, a working sketch of the
screen, before it designs the rest. A need that changes only what existing
screens do, such as what a key or a selection does, gets none. In Default
mode it asks first.

| What you type | What it does | When it works |
|---|---|---|
| `show mockup` | The designer, the AI role that draws mockups, draws a first one. | While the offer waits (button "Show mockup", recommended). |
| `skip mockup` | Goes on without a mockup. | While the offer waits, and after `show mockup` until a first mockup is shown, for example when drawing it failed. |
| Any text | A change request ("Can you add tabs for each shop?"): the designer answers, or draws the next revision. | While a mockup waits for you on the sheet. |

On the mockup sheet you click rather than type: flipping a suggestion changes
the mockup at once and costs nothing, "Use this design" records your settings,
and "Skip mockups" goes on without one. Any other text while the offer waits is
kept as a note, and the offer stays open.

When a target project has a web frontend, the designer draws from its design
material: the source of the files that build its page frame, its logo and brand
files and the images those frame files use, each listed with its size in bytes,
its design tokens and fonts, and the CSS of the design-system packages its
styles import, downloaded at the version its lockfile (package-lock.json at
lockfileVersion 2 or 3, yarn.lock or pnpm-lock.yaml) records from the registry
its repository configures, else the public npm registry. Of those packages it
also lists the image files named like the names the frame files import from
them (`Heart` from `@acme/ui` matches `heart.svg`), at most 24 per package for
each frontend root and 32 KiB each; no package is downloaded for its images.
Each package kept is a source, and the chat names it when it is first fetched.

The designer rebuilds the header, navigation, sidebar and footer from the frame
source, with their own items and labels. It references the logo, the images the
frame files use, the package images the brief lists and the project's other
images by path, and the architect inserts the exact files into the mockup; an
image over 32 KiB cannot be inserted (the brief marks those it lists), and the
designer approximates it from the tokens. The frame source takes at most a
quarter of the model's context window and at most 48 KiB per frontend, shared
among the frontends by need; a file it leaves out is listed by path, and the
designer reads it from the checkout. A frame component that is its own folder
brings the files it imports from that folder along, ahead of lesser frame files.
Frame files are found by name, so a frame component with an unusual name is
missed, and the designer translates the design-system components the frame
source uses (a button, a dropdown) to HTML from the packages' CSS. The designer
declares the screen's width (1280 pixels for a desktop web page, for example),
and ContextMatrix scales a mockup wider than its pane down to fit.

### In a question round

The Assumptions tab, before Submit, holds the stage's **assumptions**, what it
decided itself.
A round waits as long as you need, across days, a session's end and restarts.

| What you do | What it does | When it works |
|---|---|---|
| Pick an option, or "Type your own answer" | Answers that question. The recommended option is marked. | On each question's tab. |
| "Accept", "Accept all" or "Turn into a question" | Decides each assumption. One you turn into a question is asked in the next round. | On the Assumptions tab. |
| The "Submit all" button | Sends every answer, and the stage goes on. | On the Submit tab, once everything is answered. |
| The "Send ... now, answer the rest later" button | Stores the answers so far; the round keeps waiting for the rest. | On the Submit tab. |
| Type a message | Chat about the round: the stage answers in the round's chat and may change or add questions. A question whose options change loses its answer. | While a round waits for you, in **Chat about these questions**: the usual message box is hidden while questions are open. |

After a retrospective, a **lesson round** asks about each proposed lesson, with
the options "Approve for *project*" (the project of the card that struggled),
"Approve for the whole pack" (every later blueprint, whatever its project) and
"Reject". Your own words reword the lesson and approve it at the scope it
proposed. A message typed while a lesson round waits is kept as a note.

### Anything else

| What you type | What it does | When it works |
|---|---|---|
| Your first message | The **need**: what you want, in your own words. Intake, the first stage, starts on it. | When there is no need yet, and again after Intake failed before it stored anything. |
| Any other text | A **note**: kept, and given to every AI run that starts later. If a stage stopped, it also runs that stage again. A lone `approve` or `reject` is kept but given to no run. | When nothing above takes it. While a stage works, the note reaches only the runs after it. After the pipeline has ended, nothing runs. |

## Modes

You pick the mode in the New blueprint dialog, and you can switch it later.

| Mode | Questions and stage gates | Sign-off | Cards on the board | Run started |
|---|---|---|---|---|
| Default | You answer and decide where a stage's policy says `human`; the AI does the rest (see [Gate policies](#gate-policies)). | Waits for you. | When you approve. | No: you start it in ContextMatrix. |
| Auto | The AI answers every question and decides every gate. | Waits for you: your only stop. | When you approve. | No. |
| Auto + emit | As Auto. | Approves itself when nothing needs a person, else waits for you. | Yes. | No. |
| Yolo | As Auto. | As Auto + emit. | Yes. | Yes, unless a card's repository has no commits yet. |

Where the AI answers, an **AI responder**, a separate AI run that does not see
how the asking stage reasoned, answers each question in your place; its answers
are recorded as assumptions and listed at the sign-off. Where the AI decides a
gate, the stage's **reviewer** does (see [Gate policies](#gate-policies)).

"Nothing needs a person" means the preflight finds nothing blocking and gives
no warning, Readiness passed every card, and no critical problem was found
across the plan. The sign-off is then stamped approved automatically.

The mockup follows the mode too. In Default mode the architect offers it first
and you steer it. In the other modes there is no offer: the AI responder tries
the suggestions and asks for up to five changes while you watch.

Yolo also starts the cards' run in ContextMatrix. What the agent then does
with each card, and how its work reaches your project, is described in
[ContextMatrix's own docs](https://github.com/mhersson/contextmatrix). If a
card's code repository is still empty, the cards go on the board and the run
waits until a first commit (a first saved version of the code) is pushed to it
and you reply `approve`.

### Switching mode

Click the mode next to the cost on the scale bar and pick another ("Switch and
run" for Yolo), or type `mode <mode>`. The new mode applies from the next
question, gate or sign-off, and the architect posts its gate plan again.
Switching is possible until the sign-off is approved or the pipeline ends; the
mode then reads "Mode locked". A switch to the mode already in effect changes
nothing.

| Switch | What happens to what waits for you |
|---|---|
| Into Auto, Auto + emit or Yolo | A round waiting for you goes to the AI responder: the answers you sent stay yours, it answers the rest, and it accepts every assumption you had not decided. Answers picked but not sent are dropped. A waiting mockup, or mockup offer, goes to the responder. A stage gate shown only because its policy asked you is approved if its review passed. |
| Into Auto + emit or Yolo, at the sign-off | The sign-off is decided again, and approves itself unless something needs a person. |
| Back into Default | A round the responder took stays with it. A mockup comes back to you. No gate is decided. |

A `gate <stage> human` reply outranks the mode: that stage stays with you. A
gate shown because its review did not pass stays with you in every mode.

## Gate policies

Every stage has two policies: who answers its questions, and who decides its
gate. Each is `human` (you) or `auto`.

- Under `auto`, the AI responder answers the questions, and the stage's
  reviewer decides the gate. The **reviewer** is an AI run that reads the
  result as the next role would (the system designer reads the need and the
  slices, the senior developer the designs, the tester the acceptance
  criteria), scores it from 1 to 5 and lists its findings. A version is
  approved when it scores 4 or more with no critical finding open.
- Under `human`, the gate shows you the version with its reviewer's score and
  findings, and you `approve` or `reject` it.

Under either policy, a version that scores lower or leaves a critical or major
finding open is revised and reviewed again, up to three reviews, and the gate
shows the version the last review looked at. Under `auto`, if the third review
still does not pass it, the gate waits for you whatever its policy says.

The policies in Default mode:

| Stage | What it does | Its questions | Its gate |
|---|---|---|---|
| Intake | Works out the need | You | Auto: its reviewer decides |
| Mockup | Draws the screen, when the need adds one or changes its layout or look | You: the offer, and steering the mockup | No gate |
| Slicing | Cuts the work into slices | You | You. With one slice it is decided together with Solution design's gate |
| Shared decisions | Settles what every slice shares | You | You. Skipped with one slice |
| Solution design | Designs each slice | You | You |
| Grounding | Checks each design against the code | Auto | No gate |
| Acceptance | Writes what done means for each slice | Auto | Auto |
| Decomposition | Writes each slice's cards | Auto | No gate |
| Readiness | Checks every card, and sends one that is not ready back to Decomposition, up to three rounds | Auto | No gate |
| Sign-off | Your final approval | - | You in Default and Auto, itself in Auto + emit and Yolo |

In Auto, Auto + emit and Yolo every policy is `auto`. With plain language
every stage gate is `auto`, and questions keep the policies above. A `gate`
reply outranks both.

With one slice, Slicing's gate **folds** into Solution design's when both have
the same gate policy: one gate judges both, `approve` approves both, and
`reject slicing <feedback>` runs Slicing again.

### Changing a policy

Type `gate <stage> human` or `gate <stage> auto`, with the stage written as one
of `intake`, `mockup`, `slicing`, `shared_decisions`, `solution_design`,
`grounding`, `acceptance`, `decomposition` or `readiness`.

- It sets both policies of that stage, for this blueprint and for every slice.
- It applies from the stage's next round or gate: a round, gate or mockup offer
  already open stays with whoever it was put to.
- For `mockup` it decides who is offered the mockup and who steers it, from its
  next revision.
- `gate signoff ...` changes nothing: the sign-off follows the mode. A stage
  name the blueprint does not have changes nothing either, and the reply lists
  the stages.

Once Intake has finished, the architect posts a **gate plan**: every stage's
policies and this reply, so you can change a policy before the bigger stages
run. It is posted again after a mode switch.

## The cost cap

The cap is set in US dollars and covers every AI run the architect makes for
the blueprint: the stages, their reviewers, the AI responder, the mockup
designer and the retrospective. It does not cover the agent building the cards; ContextMatrix's
own per-card limits do.

| Where | What you see and do |
|---|---|
| New blueprint dialog | The "Cost cap" field: pick an amount, or No cap. |
| The scale bar | The cost at its right end, such as "$1.20 of $5.00", with a thin meter that changes colour at 80% and turns red at the cap. Without a cap it reads "$1.20, no cap". |
| Click the cost | A small box with what is spent and the cap: +$2, +$5 and +$10 buttons, a "Cap in USD" field, a "No cap" box, and Save. |
| Type it | `cap <amount>` or `cap off`: the same change. |

How it behaves:

- A new cap must be above what is already spent, or nothing changes ("Nothing
  changed: the blueprint has spent $2.14; a cap must be above that, or reply
  `cap off`.").
- A change is stored at once. Outside Claude Code subscription mode, a run
  that is working on a model ContextMatrix has a price for meets it from its
  next call to the model: a raise lets it go on, and a lower cap it has
  already passed stops it.
- In Claude Code subscription mode Claude Code enforces the cap: a run starts
  with what the cap leaves, or the per-run limit if that is lower, as its
  Claude Code budget and keeps it, so a cap change applies from the next run,
  and the cost on the scale bar moves as each of a run's `claude` processes
  ends. A run that `abort`, End session or a restart cuts short counts what
  its finished `claude` processes cost. An AI responder runs
  outside the budget of the run that asked, so the two together can pass
  what the cap left. See [Claude Code subscription
  mode](guide.md#claude-code-subscription-mode).
- Outside Claude Code subscription mode, a model ContextMatrix has no price
  for runs too, but the cap cannot stop its runs while they work: the
  architect's own per-run limit bounds each one on the cost the endpoint
  reports, and only its turn limit does when the endpoint reports none. Once
  the cap is used up the next run does not start.
- A run starts only if the cap leaves at least what such a run usually costs
  on this blueprint, and never less than $0.10.
- If the cap leaves too little for the AI responder, the stage answers that
  question itself and goes on.
- Each run also has the architect's own per-run limit, set by whoever runs the
  architect. A run that reaches it fails like any failed run.
- Reopening the session keeps the cap the blueprint stored.

### When the cap stops a stage

A cap stop names the stage and says how to go on, for example: "The
blueprint's $2.00 cap is used up ($2.14 spent); Readiness stopped. Raise the
cap by clicking the cost on the scale bar (or reply `cap <usd>`) and it
continues." The blueprint waits and keeps everything it has. The cost to click
is the one at the right end of the scale bar. The chat pane's header also shows
the mode, the cap and what is spent, but there they cannot be clicked.

- Raise the cap above the one it stopped under, or remove it: the stopped
  stage runs again at once ("Cost cap raised from $2.00 to $4.00; resuming
  Readiness.").
- If the cap was already raised while the run was ending (in Claude Code
  subscription mode, at any time while it worked), the message says "The cap
  is now $4.00: reply `continue` and it goes on."
- `continue` without a raise runs the stage again, and it meets the cap again.
- A retrospective the cap stopped does not resume on a raise: its message ends
  "Raise the cap by clicking the cost on the scale bar (or reply `cap <usd>`),
  then reply `retrospective` again."

## When a blueprint stops

| What happened | What you see | How to go on |
|---|---|---|
| A stage failed | A message naming the stage and why, ending "Reply `continue` to run it again." The stage's segment on the scale bar gets a red outline (hovering over it shows Failed), and the line beside the bar reads "This stage failed; the transcript says why". | `continue`, or send a message: it is kept as a note, and the stage runs again with it. |
| You sent `abort` | For a stage: "Abort requested. ... is canceled; reply `continue` to run it again." For a retrospective: "Abort requested. The retrospective is canceled; reply `retrospective` to run it again." For emission or the run start: the rows below, with "stopped by abort". | A stage: `continue`, or any message. A retrospective: `retrospective`. Emission or the run start: `approve`. |
| Intake failed before it stored anything | As for any failed stage. | Your next message is taken as the need again; `continue` runs Intake on the need you already sent. |
| Claude Code hit a subscription usage limit | "Claude Code stopped on its <window> usage limit" (the window in words, such as 5-hour or weekly; "Claude Code stopped on a usage limit" when Claude Code names no known window), then ", which resets at <time>" when known, then ". Reply `continue` after the reset to run the stage again." The blueprint stays idle. | `continue` after the reset. |
| Claude Code did not log in | "Claude Code did not authenticate with the configured token. Fix the token in ContextMatrix, end this session and reopen the blueprint (a session keeps the token it started with), then reply `continue` to run the stage again." The blueprint stays idle. | Fix the token in ContextMatrix, end the session and reopen the blueprint (see [Ending and reopening a session](#ending-and-reopening-a-session)), then `continue`. |
| The cost cap stopped a stage | See [When the cap stops a stage](#when-the-cap-stops-a-stage). | Raise the cap. |
| Emission stopped, or ContextMatrix blocked it | "Emission stopped: ... Cards already created are kept; reply approve to resume.", which starts "Emission stopped by abort." when an abort or the session's end cut it short; or "Emission is blocked until this is fixed in ContextMatrix; then reply approve:" and what to fix. | Fix anything it names, then `approve` ("Resume emission"). |
| Yolo found a repository with no commits | "... has no commits, so the run was not started; push an initial commit, then reply approve to start it, or start it in ContextMatrix and reply approve." | Push a first commit, then `approve` ("Start the run"). |
| The run did not start | "The cards are emitted, but the run did not start: ...", or "The cards are emitted, but the run start was stopped by abort." after an abort or the session's end, each followed by "Reply approve to retry the start, or start it in ContextMatrix and reply approve." | `approve` ("Retry the run start"), or start the run in ContextMatrix and reply `approve`. |
| The pipeline ended | The scale bar reads "Stopped:" and a reason, such as "the cards still failed their contract checks after 3 submits": after three tries the cards still broke the architect's rules for cards. | Nothing more runs in this blueprint; start a new one. |
| A retrospective stopped | "The retrospective stopped: ... reply `retrospective` to run it again." | `retrospective`. |

### When the architect restarts

If the architect's server restarts, ContextMatrix starts the session again by
itself, at the latest when you next send a message; you need not do anything.
The blueprint picks up as it does after a reopen (see the list below), and an
emission or run start the restart cut short carries on by itself, creating
nothing twice.

### Ending and reopening a session

"End session", in the chat pane's menu (the three dots), disconnects the chat
from the architect. A run that is working is cancelled and the watch on the
board stops, but the blueprint is kept. "Reopen", in the same menu, starts it
again. After a reopen, as after a restart, nothing finished is lost:

- A stage that was cut short runs again, from its inputs or from where its
  round left off, with the answers it had been given. The text it was writing
  on the sheet is written again.
- A round comes back with the answers you had sent and waits, however long you
  were away. A gate or the sign-off is shown again as it was.
- An emission or run start the end cut short waits for `approve`. The watch on
  an emitted blueprint's cards starts again.
- A retrospective that was cut short is not run again: the chat says so, and
  you reply `retrospective`.
- The mode, the cost cap, plain language and Unattended stay as the blueprint
  stored them.

A lesson round is not shown again: scroll back to it in the chat and answer it
there.

### `continue` and `resume`

The two words do the same and, unlike a message sent to rerun a stopped
stage, they add no note.
Besides the stops in the table above, they also run again a review or revision
that failed, and a reply in a round's chat that failed. The chat answers
"Resuming" and the stage's name. When nothing is stopped they start nothing,
and the chat says "Nothing is waiting to resume.": a round, gate, mockup offer
or sign-off waiting for you needs your answer instead, a stopped emission or
run start needs `approve`, and an ended pipeline runs no more.

## Plain language

Plain language is for someone who can say what they want but not how it is
built. Switch on "Plain language" in the New blueprint dialog; it is set when
the blueprint is created and never changes after. The chat pane's header then
shows "Plain language".

| What | With plain language |
|---|---|
| Questions | You are asked only about the experience: what you want, who uses it, how it should look and behave. The AI responder answers the technical questions on a read-only round of their own. |
| Technical decisions | Shown on the assumptions tab as consequences, what they mean for you. Accept one, or turn it down: your concern goes back and the architect asks again. Accepting a consequence does not confirm the technical decision; the record says a person accepted its consequence. |
| Stage gates | Decided by the reviewers, as in Auto, unless you reply `gate <stage> human`. A gate the review did not settle comes to you. |
| Where the architect is stuck | Gates, the sign-off, a stopped emission or run start, and an ended pipeline are worded plainly, with the technical text folded underneath for a technical helper. A stage gate's buttons read "Continue anyway" ("Continue" when its review passed) and "Try again". The sign-off keeps "Approve" (or "Approve and override warnings") beside "Try again", and reads "Continue anyway" only when it asks for a reason. Buttons that reject an earlier step keep their labels. A stopped emission or run start offers "Try again", and a run waiting for a first commit "Done, continue". Every button sends the same reply as without plain language. |
| The sign-off | Opens with a plain summary: what will be built, what you will be able to do with it, and the consequences you accepted, each marked if it changed since. |

What stays the same: the cards, the sheets and the export are technical, and a
technical helper can read every folded detail. The stages, the reviewers and
the cost cap work as always, and the sign-off follows the mode. Plain language
works with every mode; in the Auto modes you read the plain wording but answer
nothing.

## Unattended

Unattended is for a blueprint you start and walk away from: the cards' run in
ContextMatrix should not stop to wait for you. Switch on "Unattended" in the
New blueprint dialog. ContextMatrix switches it on when you pick Yolo and off
for the other modes, until you switch it yourself, and you can switch it
either way in any mode. It is set when the blueprint is created and never
changes after: a reopen or a mode switch keeps it.

The instructions for this go only to the runs that write the cards and the
run that judges Readiness; no other stage changes.

A playbook's run stops at every **manual entry**, a step for a person, in its
run order until someone ticks it off in ContextMatrix. With Unattended on, the
architect plans so the run stops only where it must:

| What | With Unattended |
|---|---|
| Checks that only confirm the result | Go after the run as follow-ups, wherever they would otherwise sit, so the run never waits for them. |
| A secret the cards need, such as an API key | The cards read it from the environment or the project's config and are tested with a stand-in, so "Add `WEATHER_API_KEY` to the environment" is a follow-up too. |
| Order between projects | Comes from the playbook's run order alone, never from a manual entry that only orders the projects. A real gate between projects stays, as below. |
| A real gate | A step only you can take that a later card cannot work without stays a manual entry in the run order, as a last resort, with a note saying why. |
| Readiness | Also judges every manual entry left in the run order. One that is no real gate sends its slice's cards back to be planned again while rounds remain. It never counts as a card finding, so after the last round it never stops Auto + emit or Yolo approving the sign-off on its own. A follow-up that a card cannot work without is a finding on that card, like any other, since the card would fail. |
| The sign-off | Adds an Unattended line after the follow-ups: that the run will not stop for you, or where it stops and why, with Readiness's finding when Readiness still judged a stop needless. |

What stays the same: in every mode, checks the architect plans after the last
card are follow-ups, not run steps, and without Unattended a check between
cards stays a manual entry in the run order. In no mode does the architect ask
you for a secret's value. The stages, gates, reviewers, modes and the cost cap
work as always, and Unattended starts nothing: only Yolo starts the run.

## The research setting

Research lets the interviewing stages (Intake, Slicing, Shared decisions and
Solution design) search the web and read public pages before they ask, so the
options in a question can cite the pages behind them. It is a setting of
ContextMatrix, made by whoever runs it, and it is off by default; it is not in
the New blueprint dialog. It is read each time the session starts, so a change
reaches a blueprint the next time it is opened.

| Research | What happens |
|---|---|
| Off | The stages work from the model's own knowledge and your code. The chat says once that research is off, and question options show "model knowledge" instead of web links. |
| On | Those stages search the web (with Brave Search) and read pages, and options link the pages read. Reviewers may open a cited page to check it, but do not search. A guard keeps your project's own names, code, file paths and card ids out of every search and page address. Search result lists are never stored; only the pages read are kept, as sources. |

## Product knowledge

A project's **knowledge provider** holds what the people behind the product
have written down about it: rules, some agreed and some still drafts, decisions
still open, and knowledge of the product's architecture. A project names its
provider in ContextMatrix's project settings, and ContextMatrix serves the
provider's answers to the architect, read only. It is not in the New blueprint
dialog.

An **agreed rule**, one the provider marks as agreed, is a constraint: the
stages keep it, never ask you what it answers, and cite it by its source tag
and id, as `[S4 R-12]`. A draft rule or an open decision is a question for you.
Where the AI answers for you, as in Auto, Auto + emit and Yolo, the AI
responder decides it, and the sign-off lists its answer as an assumption naming
the item.

| Part of the blueprint | With product knowledge |
|---|---|
| Intake | Reads the knowledge for the need first. An agreed rule goes into the need, cited; a draft rule or an open decision that bears on the need is asked as a question naming its id. |
| Slicing | Keeps what one agreed rule governs within one slice where it can. |
| Shared decisions and Solution design | Check each decision against the agreed rules and the architecture knowledge, and name a conflict with the item's id. |
| Acceptance | A criterion that proves an agreed rule is kept cites the rule's id and says what the rule asks. |
| Decomposition | Each card's Context lists the agreed rules it serves, each with what it says, since the agent that builds the card never reads the knowledge. |
| Readiness | A card whose plan goes against an agreed rule is not ready: its finding names the rule, and the cards go back to Decomposition, as for any other finding. A draft rule or an open decision is never a finding. |
| The reviewers of Intake, Slicing, Shared decisions, Solution design and Acceptance | Check the result against the same knowledge: a part that goes against an agreed rule is a critical finding. |
| The AI responder | Answers from an agreed rule first. A draft rule or an open decision does not bind it: it decides anyway. |
| Mockup and Grounding | Do not read the knowledge. |

Product knowledge adds no stop and no warning of its own: a rule conflict is a
Readiness finding inside Readiness's rounds, and a draft rule or an open
decision is asked where any question is. Without a provider, with a provider
that is down or slow (ContextMatrix gives up on a slow one within a minute), or
with a ContextMatrix that serves no knowledge tools (an older one, or one with
no provider configured), every stage works as before.

The knowledge is a source like a page or a checkout: one per provider, listed in
the export and in the Sources of each card that cites it. ContextMatrix logs
every read with the blueprint and the stage that asked.

## POC projects

A project marked "Proof of concept project" in ContextMatrix's Project Settings
(the sidebar shows it with a POC badge) gets cards that ask for less hardening,
meaning fewer extra guards against unusual cases.
The design work does not change.

| Part of the blueprint | For a POC project |
|---|---|
| Intake, Slicing, Shared decisions, Solution design and Grounding | Unchanged: a POC still gets a sound design. |
| Acceptance | Skips the edge-case sweep (the check of unusual input and failure cases) for a slice whose projects are all POC. In a slice that also touches a production project, an edge case that only the POC project has is recorded as not applicable, "POC project". The AI responder answering its questions knows which projects are POC. |
| The tester (Acceptance's reviewer) and Readiness | Judge a POC's criteria and cards on clarity and buildability, not hardening. |
| Decomposition | A card's "Tests expected" asks for tests of the main behaviour and of what its criteria demand, and no other edge-case tests. |
| Everything else | Unchanged: the stages, gates, rounds, reviewers and their pass marks, costs and caps, and every other card rule. |

The flag is read from ContextMatrix as each Acceptance, Decomposition and
Readiness run starts, so switching it during a blueprint reaches only the runs
that start afterwards; cards keep the bar they were designed with. If
ContextMatrix cannot be read then, that run fails, and your next message or
`continue` runs it again. How the agent builds a POC card is described in
[ContextMatrix's own docs](https://github.com/mhersson/contextmatrix).

## Models

The architect needs a Sonnet-class model: Anthropic's Claude Sonnet, or one as
capable. In testing, smaller models sent empty or broken answers when a stage
handed in a large result, and the architect does not repair a broken answer,
so the stage fails.
See [Installing](installing.md).

Pick the model in the New blueprint dialog's "Model" field. Every role in the
blueprint uses it, unless whoever runs the architect has set a model for a
particular role. ContextMatrix prices only the blueprint's model, so outside
Claude Code subscription mode a role with a model of its own runs unpriced,
and the cost cap cannot stop its runs while they work.

In Claude Code subscription mode the model is a Claude Code alias (`opus`,
`sonnet`, `haiku` or `fable`) or a Claude Code model ID, such as
`claude-sonnet-5-5`. A per-role override in `models` is written as one of
those aliases, which stays as it is, or as an Anthropic slug
(`anthropic/claude-opus-5.5`) or a Claude Code ID, which becomes the Claude
Code ID (`claude-opus-5-5`). Only a bare, lower-case alias counts as one.
The architect has no list of the models Claude Code serves, so it keeps every
alias and every override that maps to a Claude Code ID, and one that Claude
Code or the subscription does not accept fails that role's runs. Under
`claude -p`, Fable can spend paid usage credits without asking. An override
that is, or maps to, the blueprint's model changes nothing. One that is
neither an alias nor maps to a Claude Code ID (`openai/gpt-5.5` or `Opus`,
for example) is ignored with a warning in the log, and the blueprint's model
runs that role. A kept override's runs are bound by the cost cap like every
run in this mode.

## The sheet's marks

A blueprint's pane shows the scale bar across the top and the sheet, drawn
like a page of a technical drawing, beside the chat or over it on a narrow
pane. Tabs along the top of the sheet name
each sheet: Need, Mockup, Slices, Shared, Design, Grounding, Acceptance, Cards,
Readiness, Sign-off and Board. A dot marks the current stage's tab.

The guide shows each mark in a picture, where the example first meets it, and
gathers them in [Reading the sheet](guide.md#18-reading-the-sheet): the
[scale bar](guide.md#the-scale-bar), the [slice row](guide.md#the-slice-row),
the [title block](guide.md#the-title-block), [stamps](guide.md#stamps) and
[revision clouds and Compare](guide.md#revision-clouds-and-compare).

### The scale bar

One segment per step of the pipeline, left to right.

| Segment | Meaning |
|---|---|
| Filled | Done. |
| Filled and narrow | Folded: decided at a later gate. |
| Striped and moving | Working now: writing, being reviewed or revising. |
| Striped and still | Waiting for you. |
| Red outline | Failed, or stopped the pipeline. |
| Dashed outline | Not reached: the pipeline ended before it. |
| Empty outline | Not started yet, or skipped. |
| Small triangle above it | The step has a gate. |

Hover over a segment for its name, its slice, the role that works on it, its
status and its cost; click a done one to open its sheet. Beside the bar a line
says what the current step is doing or waiting for, followed by the mode and
the cost, which you click to change.

### The slice row

With two or more slices, the scale bar brackets each slice's steps under its
id (SL1, SL2 and so on), with the title of the slice in progress, and a sheet
that repeats per slice gets a row of slice tabs under the sheet's tabs; the
slice waiting for you is highlighted. With one slice, nothing about slices
shows.

### The title block

At the foot of every sheet, as on a drawing.

| Field | Shows |
|---|---|
| Sheet | Which sheet it is. |
| Rev | The version shown. With several, a list to pick another, each marked superseded, rejected, folded or writing where that applies. |
| Compare | A tick box, when an earlier version exists. See [Compare](#compare). |
| Drawn by | The role that drew it: product owner, designer, system designer, senior developer or reviewer; or The architect, on the sheets it fills in itself (Sign-off, Board). |
| Checked by | The reviewer and its score, such as "System designer, 4 of 5", with "failed" when it did not pass; click it for the findings. "Contract checks" when no reviewer reads the sheet, only the architect's own rule checks. |
| Status | Where this version stands, such as Writing, Waiting on your answers, Being reviewed, At your gate, Approved, Rejected, Superseded or Done. |

### Stamps

A decided version carries a stamp on the sheet.

| Stamp | Meaning |
|---|---|
| Approved, by you with the time, or automatically | The version passed its gate. |
| Rejected, by you with the time | You sent it back. |
| Superseded, by rev N | A newer version replaced it. |
| Folded, into design | Its gate was decided together with Solution design's. |

### Revision clouds

On the newest version of a sheet that has earlier ones, each part that changed
since the version before sits inside a dashed cloud, with a small triangle in
the margin holding the version number, as a drawing marks a revision.

### Compare

Tick Compare in the title block to read the version against the one before it:
removed text is struck through on a red tint, and added text sits on a green
tint.
