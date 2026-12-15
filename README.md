# Fragmentation, skill and dedication

An interactive view of how engineering capacity is actually spent across a
multi-site engineering organisation: how fragmented people's weeks are, how
that interacts with skill level, and how much of the work is sustaining rather
than development.

**This is a pseudonymised release.** See *What was removed* below before reusing
anything here.

## The three views

**Fragmentation and deep work.** Each bubble is a person, team or department.
The horizontal axis switches between two measures.

*Switching* is the number of distinct project codes touched per working day.

*Changes in prioritisation* is the share of a person's development projects that
were stopped for a month or more and then restarted. Gaps are split by shape: a
single long gap counts as a likely phase pause (a tollgate, a prototype build, a
supplier lead time) and is excluded; repeated gaps, or a single one-month gap,
count as an interruption. The two measures are unrelated, correlating at
r = -0.03, so the bubbles move a long way when you flip the axis: the at-risk
quadrant holds 1 unit on switching and 30 on prioritisation changes.

*Productivity* is hours booked against hours available. Available hours come
from the Finance productivity workbook, which sets them per cost centre from
contractual days and hours a day: 1,512 a year at Octeville, 1,680 at Parma,
Mantova and Verona, 1,736 at Pune, 1,800 at Beijing. Each person's figure is
scaled by their part-time factor and pro-rated across 217 of the 261 weekdays in
2026. The line sits at 85%. 223 of the 254 carry a figure; joiners and leavers
mid-year are excluded. Read it as directional: 53 people book more than their
available hours, which is overtime or a part-time factor recorded as of today
rather than averaged, and the denominator is available hours where Finance uses
hours actually present.

Switching counts project codes touched per
working day. Bottom to top is the share of hours on product and technology
development. Colour is the quadrant: *Protected* does deep work without
interruption, *At risk* does deep work while being interrupted, *Churn* is
interrupted with nothing deep to show for it, *Steady running* is neither.

**Multitasking and skill.** Left to right is multitasking, the median number of
development projects carried inside a single month. Bottom to top is skill level
from the resource roster. Bubble size is the share of hours on sustaining and
order fulfilment, taken against development. Colour is discipline.

**Contractors.** Tenure against skill level for every contractor on site,
bubble size is productive hours. The dashed lines at three years and skill 4
split the roster into four groups.

## How the measures are defined

| Measure | Definition |
| --- | --- |
| Switching (`sw`) | Distinct project codes booked per person per working day. Above 2.0 is the threshold used here. |
| Multitasking (`mt`) | Median count of development projects carried inside one month. Above 5 is the threshold. |
| `pdtd` | Product development plus technology development, as a share of that person's own booked hours. |
| `sust` | Sustaining plus order fulfilment, as a share of the four work catalogues. Service, line improvement and line conversion sit outside the ratio, so it is not the complement of `pdtd`. |
| `lvl` | RED above 3.0 switches a day or a median above 5 development projects; AMBER above 2.0 switches or a peak month above 5; GREEN neither. |
| `codes` | Distinct project codes booked in the year. |
| `h` | Productive hours booked in the year. |
| Minimum booking | A code counts for a person-month only at 5 hours or more. |
| Productivity | Booked hours over available hours, Finance basis, part-time scaled. Pooled figure across the 223: 89.1%. |
| Interruption | A development project stopped for a whole month or more and later resumed, excluding single long gaps. Company-wide: 266 of 1,221 development person-project pairs, 380 events, with 171 single long pauses set aside. |

Switching and multitasking only exist for people who book under their own
resource ID. Contractors book to pooled vendor accounts, which is why they carry
no switching figure and appear on their own tab only. That is a limit of the
booking system, not of the roster.

## What was removed

Everything in this repository has been through a pseudonymisation pass:

- **People** are codes. `E001` to `E254` for employees, `X001` to `X093` for
  contractors. The mapping is not in this repository and is not published.
- **Teams** are `Team 01` to `Team 29`. In the source these were the line
  manager's name.
- **Vendors** are `Vendor A` to `Vendor AB`.
- **Departments** keep their wording but lost their cost-centre numbers. Where
  the same label appeared at more than one site, the site was appended to keep
  them distinct.
- **All pay rates and costs are gone.** Hourly rates, annual cost per
  contractor, total external spend and the site rate comparison have been
  removed from the data and from the page. Chart three is sized by productive
  hours instead.
- **Tenure** is rounded to the nearest half year.
- **Action labels** on the contractor quadrants were replaced with neutral
  descriptions of the two axes.

Every measure, distribution and aggregate is unchanged. The headline figures
match the source exactly: 254 engineers, 32 departments, 293,682 hours, mean
skill 3.82, quadrants 156 / 71 / 26 / 1.

### Limits you should know about

This is **pseudonymised, not anonymous**. Some teams hold only a handful of
people, so a colleague who knows the organisation could reasonably infer who a
given code refers to from site, discipline, skill and hours together. Treat the
per-person rows accordingly.

Site names are real. The company is not named anywhere, but the set of sites
would let an industry reader work out which organisation this is.

## Reading the rings and exporting

A dark ring round a bubble marks a team or department that is more than a quarter
contractor on the roster; a thicker ring, more than half. 15 of the 32
departments carry one. Rings never appear in the people view, where everyone
plotted is internal. Because contractors book to pooled vendor accounts rather
than under their own name, the ring also shows roughly how much of that unit
never appears as a bubble of its own: the two figures are identical in 24 of the
32 departments.

Every tab has a **Download PDF** button. It prints the current view through the
browser's print dialog, with a details block giving the active view and axis, any
filters, the headline numbers, the source and period, the population and its
coverage limits, and a timestamp. Two pages: details and chart, then method.

## Running it

`index.html` is self-contained: open it in a browser, no build step and no
server. The data is inlined in the page. The same coded data is also in
`data/engineers.json` and `data/contractors.json` if you want to reuse it.

## Licence

The code is yours to reuse. The data is an operational extract and is published
for method illustration only.
