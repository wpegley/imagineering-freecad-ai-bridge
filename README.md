# Imagineering AI Bridge

A FreeCAD macro that lets an AI agent drive your live CAD session over
plain files on disk. No socket, no API, no vendor lock-in — an agent
appends a line of JSON to a file, FreeCAD executes it on the GUI thread,
and the result comes back as a line.

Anything that can write to a text file can drive FreeCAD: a coding
assistant, a local Ollama model, a shell script.

Tested on FreeCAD 26.3. Single file, no dependencies beyond what FreeCAD
already ships.

The AI Bridge is free. If it helps you, you can
[support it on Ko-fi](https://ko-fi.com/imagineering_au).

---

## Why it exists

> To make a FreeCAD document, and any AI connection, able to pick up what
> geometry exists and how that geometry was created — so that even after
> closing, saving and reopening, the AI can continue.

That is the whole point, and it is the thing to judge it on. Open a
`.FCStd` this macro has logged and the file carries its own account:
what the model is, what drives it, and what was done to it. Nothing
beside the file is needed.

## Parametric, not positional

The Bridge reads the model's **spreadsheet aliases and expression
bindings** and hands them to the agent before it writes a line of code,
together with the warning that hand-editing a bound property is
overwritten on the next recompute.

So the agent changes the number the part was designed around, rather
than pushing the geometry that number produced. Your design intent
survives contact with it.

## What it does

**Drives FreeCAD.** Commands execute in the session you are looking at,
sub-second round trip, with crash recovery and a watchdog.

**Describes the model.** Automatic inventory: volumes, centroids,
extents, materials, mass, what is parametric, what is already broken —
so an agent that cannot see the model does not put a 0.5 mm fillet on a
bridge. It refuses to guess: no centre of gravity unless every solid has
a stated density, no mass from a unitless number, and FreeCAD's default
"air" material card is rejected by UUID, by name and by a plausibility
band.

**Shows the model.** Visual Capture slices along X, Y and Z in a *second
FreeCAD process*, so your session never stalls. Each image carries the
true section outline at that plane in white, with every other plane's
outline behind it in cyan and ahead in amber — a contour map of the
shape, not just a cutaway. Fidelity is chosen in engineering decades
from 0.001 mm to 1 km, driving both the mesh and the grid, so a section
can be measured straight off the image.

**Logs the project.** A per-document Markdown log beside the `.FCStd`,
and a copy embedded *inside* it on every save, so the account travels
with the file.

**Outsources mesh work.** A registry of tools better at meshes than
FreeCAD is — push geometry out, work on it there, pull the result back.
Each target keeps four independent locations: data out, data in, its
agent training document and its agent database. The first is
[ScanRuler](https://github.com/CNCKitchen/ScanRuler) by Stefan Hermann
of CNC Kitchen, for turning a scan mesh into a solid STEP body. It is
driven as a separate program and never embedded, because it is AGPL-3.0.

**Protects your work.** A standing notice on every tab, and one button
that saves a dated copy into a `Forks` folder beside the document —
`saveCopy`, so you stay in the file you were in. The agent is told when
a backup is due, so raising it is its job rather than your memory.

## The agent API

Everything above is reachable by the agent, not just by the person at the
panel. `AIBridge` is pre-loaded in every `execute` command; a `run_macro`
file reaches the same object as `App.AIBridge`.

```python
AIBridge.memory_recall()        # what this document already knows
AIBridge.memory_start()         # begin logging (save the document once first)
AIBridge.memory_note('why')     # record a decision in the log
AIBridge.memory_checkpoint()    # flush, and re-embed into the .FCStd
AIBridge.memory_stop()          # embed and stop
AIBridge.inventory()            # extent, volume, centroid, what is parametric
job = AIBridge.capture()        # images and sections, in a SECOND process
AIBridge.capture_status(job)    # the manifest once that process is done
print(AIBridge.help())          # the full list
```

The memory is embedded in the `.FCStd` itself, so a document opened cold
on another machine still answers `memory_recall()`.

## Install

Copy `001_AI_Bridge_5.0.48.FCMacro` into your FreeCAD macro directory
and run it. The I/O directory is created under FreeCAD's own per-version
app-data path; nothing is written outside it unless you point the
Locations tab somewhere else.

## Talking to it

Register first, then send commands:

```json
{"id": "hello_1", "type": "hello", "agent_id": "my-agent"}
```

The reply is a `registration_ack` carrying a `context_hash`. Then:

```json
{"id": "cmd_1", "type": "execute", "agent_id": "my-agent",
 "command": "doc = App.ActiveDocument\nimport Part\n..."}
```

Each command runs in a **fresh scope** — nothing persists between them,
so every command re-imports what it needs and starts with
`doc = App.ActiveDocument`. Read `ai_output_results.jsonl` back and
confirm you got a result; appending and walking away proves nothing.

Every command you send gets a reply carrying its `id` — including the
ones the Bridge will not run: an unknown `type` (`unknown_verb`), a line
that is not valid JSON (`bad_params`, when its `id` is still readable),
and an identical command repeated within 30 s (`refused`). Judge success
by `status` and the reply's content: a command that raised comes back
with its error, not as a success.

Each reply also carries `report_view`: what FreeCAD printed to its Report
View while the command ran. If it could not be read, the reply says so
in `capture_unavailable` rather than showing an empty list.

## Is it ready?

The Bridge window's readiness check runs eight real tests and can fail:
the poll timer is ticking, the inbox has been read, every command read
has been answered, `import os` is refused, a real box is built and
measured, a Report View marker is read back, the reply file is writable,
and the learning store loads. Any failure reads **NOT READY** and names
the test. An agent can run the same checks with
`App.run_readiness_checks()`.

## The project log in the tree

A document that has been logged shows **AI Project Log** in the model
tree, and its icon is a status light: green while it is logging, red
when it is not (the tooltip says why — paused, off, or set to log with
no logger running), grey when the Bridge is stopped.

## What it does not claim

**The `execute` sandbox is a typo guard, not a security boundary.** It
is a textual blacklist, an AST import check and a deny-list of builtins
(`open`, `eval`, `exec`, `compile`, `globals`, `setattr` and a few more),
and it can be walked around. `run_macro` has no sandbox at all, by design. Treat this macro
as what it is: something that runs code you or your agent send, on your
machine, under your eye. Do not expose it to anything you would not hand
a shell to.

**Windows only, today.** The core is portable — paths go through
`os.path`, the I/O directory comes from FreeCAD itself, and FreeCADCmd
is resolved per platform — but editor detection ships Windows paths
only, and the optional text-to-speech shells out to PowerShell. It has
not been run on Linux or macOS.

**A paused Bridge looks healthy from outside.** The status file reports
`monitoring_active: true` with a fresh heartbeat while paused. Known,
not yet fixed.

**There is no command timeout.** A runaway `execute` holds the GUI
thread until it finishes. The watchdog reports the freeze; it cannot
stop it.

## Changes

**5.0.48** — The project log now really restarts when a document is
reopened: FreeCAD 26.3 never sends `slotFinishRestoreDocument` to Python
observers, so 5.0.45's hook never ran. It now starts from the Created and
Activate signals once loading has finished. Part numbers read `#12` in the
tree and the BOM.

**5.0.47** — Bill of materials. `part_numbers` action `bom` builds a "BOM"
sheet inside the document: part number first, then version, description,
quantity, source, supplier, each, total, notes and print file. Supplier and
prices typed in by hand survive a rebuild; `extras` adds bought items that
are not modelled. The tree shows the number ("#12 Bracket"); the
prefix appears once, on the document title and the BOM heading. Every AI
is now told to keep documents inside the .FCStd rather than as loose files.

**5.0.46** — Part numbers lead the tree name ("PRT-012 Bracket"), not only
the Description column, so a numbered model reads as numbered.

**5.0.45** — The project log stays on. A document's log state was saved,
but nothing restarted the logger when the document was reopened or the
Bridge restarted, so the log went quiet after every reopen. Every saved
document now logs automatically on open, on first save and when the Bridge
starts. Only an explicit Pause or Stop in that document keeps it off.

**5.0.43 – 5.0.44** — Part numbers and part versions. The new command
type `part_numbers` (actions `assign`, `check`, `revise`, `detach`, `list`)
gives every solid a number such as `PRT-001` and a version `1.0.00`.
Identical solids share a number; a mirrored part gets its own. Saving bumps
the version of any numbered part whose geometry changed. Numbers are stored
on the objects and shown in the tree. Readiness check 11 runs the whole cycle
on real parts in a throwaway document.

**5.0.42** — The project log no longer freezes FreeCAD on large models.
Starting, pausing or saving with the log on ran a full geometry check on
every shape with no time limit. The check now has a one-second budget, and
the log says how many shapes it did not reach. On a 193-object assembly,
starting the log went from 32.5 s to 3.5 s.

**5.0.39 – 5.0.41** — The security filter matches whole names, so a helper
called `_reopen()` or `profile()` is no longer refused as `open()` or
`file()`. New command types: `reload_document` (save, close and reopen the
active document) and `report_issue`. `bridge_issues.jsonl` in the I/O
folder records every security block, watchdog stall and agent-reported
fault, and the last ten ride on every `hello` acknowledgement. Readiness
check 10 runs legal and blocked samples through the real filter. Errors
the Bridge raises on purpose to test itself are labelled `PURPOSEFUL ERROR`.

**5.0.38** — Live error feed: every red and orange Report View line goes
to `ai_errors.jsonl` as it appears, whether or not a command is running.

**5.0.37** — Document forks: `AIBridge.fork("note")` saves the document
and freezes a numbered copy beside it; `AIBridge.forks()` lists them.

**5.0.36** — Readiness checks 2 and 3 send a real ping through the inbox
instead of passing on an inbox that Connect had just emptied.
**5.0.33 – 5.0.35** — The project log is a status light in the model
tree (see above). It used to be hidden, and only appeared when the tree
misbehaved. On PySide6 a handle to one of FreeCAD's tree items is valid
only during the walk that reached it, so the icon is set there and then.

**5.0.32** — A command with an unknown `type`, or a line that is not valid
JSON, used to get nothing but a Report View warning while the sender
waited out its timeout. Both now get an error reply.

**5.0.31** — The readiness check tests instead of asserting. It used to
print four hard-coded `[OK]` lines, and only "folder exists" and "file
exists" could fail it — it reported ready over three live faults. Success
replies now always carry `report_view`.

**5.0.28 – 5.0.30** — Report View capture works for the first time on
FreeCAD 1.1 and 26.3. It hooked `App.Console.AddObserver`, which those
builds do not have, so every capture had been empty — and the flag saying
so was dropped before it reached the agent. It now reads the Report View
panel itself, after letting Qt deliver queued text, and leaves out the
Bridge's own progress lines. `ai_report_view.jsonl` is written again.

**5.0.27** — A command identical to one sent in the last 30 s was dropped
without a reply; it now gets a `refused` reply saying when it can run.
The 30 s window was also only enforced when some other command ran, so
on a quiet Bridge a repeat minutes later was still dropped.

**5.0.22 – 5.0.26** — Settings that survive a FreeCAD version change.
FreeCAD keeps them in a per-version folder, so a new version used to
start with an empty learning database, no toolbar and default
preferences. The Bridge now finds its learning database and engineering
catalog in the suite's own folders, rebuilds its toolbar with
version-free icon paths, and reapplies the operator's standing
preferences and dock layout at start-up.

**5.0.21** — Fixes a repeating "Access violation" when the project log is
running and you run a macro that opens a dialog from Macro > Execute.
FreeCAD swaps in a temporary output stream for each macro and frees it
afterwards; the log's 800 ms panel poll wrapped that stream mid-macro and
kept touching it once it was gone. The log now leaves FreeCAD's temporary
streams alone. Confirmed on FreeCAD 27.1.

**5.0.20** — Housekeeping for public release. The header now carries the
real version and author, and the optional shared-wire import is marked
as optional: without it the Bridge uses its built-in wire format.

**5.0.19** — Editor launching. Zed was handed VS Code's `--reuse-window`,
refused it, and opened nothing; Claude Code's terminal failed its `cd` on
cmd.exe quoting and never started `claude`. Both were reported as
"launched", because starting a process is not the editor opening — a
launcher that exits with an error is now reported with what it said.
Antigravity is now detected. The connection instructions written for an
editor's AI left `agent_id` and `context_hash` off the command line it was
told to copy, so following them exactly was rejected; they now carry both.
Tested on this machine: VS Code, Cursor, Devin, Zed, Antigravity and
Claude Code all open on the workspace.

**5.0.18** — The first Part object an agent created could crash FreeCAD.
The sandbox gave commands a 30-name allow-list of builtins, and the first
Part object loads PartGui *inside* the command, under those builtins. Its
start-up code failed inside C++, and C++ aborted: `InterruptedError: Break
signal occurred` the first time, a dead FreeCAD the next, or a silent
0%-CPU freeze. The sandbox now removes a deny-list instead, which also
gives agents exception classes, `repr`, `map` and `next`.

**5.0.17** — The memory and multicore features existed but no agent could
call them; they are now the `AIBridge` API above. Errors carry their real
traceback (every one used to read `NoneType: None`). A frozen GUI thread
now leaves its stack in `ai_stack_dump.txt`, so a freeze says where.
A restart no longer inherits the last session's `timers_dead` status.

Verified live on FreeCAD 26.3: Part object creation, the full memory
cycle through close and reopen, the inventory figures, capture in a
second process, and the Bridge's 32 self-tests.

## Credits

Built with [Claude Code](https://claude.com/claude-code).

ScanRuler is by Stefan Hermann (CNC Kitchen), AGPL-3.0, used as a
separate program.

## Licence

MIT — see [LICENSE](LICENSE).
