---
name: develop-the-process
description: >
  This skill should be used when the user is at an injection-molding press, or
  planning to be, and asks to "develop the process", "run a viscosity curve",
  "do a gate seal study", "check cavity balance", "find the cosmetic window",
  "run a pressure drop study", "work out cooling time", "run a gage R&R", "check
  process capability", or "which scientific-molding study comes next". It uses
  the Lab tools from Future Micro Mold to plan the studies and work out each
  result from the measurements the user recorded.
metadata:
  version: 0.7.3
---

# Develop a molding process, study by study

Take a mold from first shots to a documented process with the scientific-
molding studies, in order. The Lab tools hold the method and do every
calculation. The person supplies the measurements from the press.

## Rules that hold for the whole conversation

<!-- rules:start (written by `npm run plugin:build` from the connector's own rules; do not edit by hand) -->
- Every number comes from the data supplied. Do not compute these results yourself, and do not present a tool result as a claim about any particular supplier.
- Nothing sent to these tools is stored.
<!-- rules:end -->

Also: these tools work on measurements. They do not know the part, the mold or
the press beyond what the person tells them. Do not fill a missing measurement
with a typical value.

## Steps

### 1. Work out where they are

Ask which studies have been run on this mold and resin, and which setpoints
they fixed. Then call `plan_process_development` with those (`completed` and
`setpoints`). It returns the whole sequence with each study marked done or
outstanding, what each one fixes and depends on, and which to run next. Follow
its order: each study fixes a setpoint the next holds constant, and numbers
from studies run out of order do not transfer.

### 2. Get the protocol before asking for numbers

Call `get_study_protocol` for the next study. Give the person what it
returns: the equipment, the method at the press, what to record, and what a
good result looks like.

If they would rather fill in a table than type numbers into the chat, call
`open_study_sheet` with the study and the setpoints fixed so far. It opens a
data sheet that computes the result as they type, and returns a link to the
same calculator on the Lab website.

### 3. Run the study

When the measurements come back, check them against the protocol first: the
right number of points, the right units, nothing missing. Ask about anything
that looks mistyped instead of correcting it yourself.

Call the study's tool with the data as given:

| Study | Tool |
| --- | --- |
| Viscosity curve | `viscosity_curve` |
| Cavity balance | `cavity_balance` |
| Pressure drop | `pressure_drop` |
| Cosmetic process window | `cosmetic_window` |
| Gate seal | `gate_seal` |
| Cooling time | `cooling_time` |
| Gage R&R | `gage_rr` |
| Process capability | `process_capability` |

### 4. Report the result

Give the result, the tool's interpretation and every data-quality warning it
returned, then the link that opens the study on the Lab website with the data
loaded. If a warning says the data cannot support the result, say that first
and name what to re-run.

State the setpoint this study fixes, and carry it into the next study.

### 5. Go to the next study

Call `plan_process_development` again with the study added to `completed` and
the new setpoint, to confirm what comes next, and repeat from step 2. When the sequence is done, list the fixed
setpoints in one table with the study each came from.
