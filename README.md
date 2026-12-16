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

## Criticality: the 3x3 workforce matrix

A colour toggle on the first three tabs recolours every bubble by the
distinctiveness column of the 3x3 workforce matrix (Foundational / Important /
Pivotal, against a proximity row of Plant / Regional-local / Global). The
placement comes from the November 2026 workforce matrix built for the HR
knowledge-management stream, not from this analysis. **250 of the 254** measured
engineers and **89 of the 93** externals carry a proposed cell; anyone without one
is drawn hollow rather than given a colour. In the team and department views the
colour is the column holding most of that unit's placed people, with the full mix
in the tooltip. Critical capability names are coded here as Capability A to H.

The framework's own rules, carried in the tooltip, are: Foundational, standardize,
automate or contract out; Important, at most 30% outsourcing with internal
oversight; Pivotal, no outsourcing, retain ownership, secure succession and
knowledge retention.

**The framework says protect the Pivotal people. The hours say they are the least
protected.**

| Column | People | Multitasking | Interruption | Deep work | Switching |
|---|---:|---:|---:|---:|---:|
| Pivotal | 76 | **2.78** | **22.3%** | 23.2% | 1.23 |
| Important | 127 | 1.81 | 16.6% | 18.4% | 1.23 |
| Foundational | 35 | 1.61 | 11.1% | 4.6% | 2.10 |

Against everyone else, the Pivotal group carries more simultaneous projects
(p = 0.0001) and has more development work stopped and restarted (p = 0.020). Ten
of the 76 sit at or above five projects, past the measured turning point on the
multitasking tab. The worst cell is Pivotal / Plant, the 40 module and LOB owners
and key experts: 3.10 projects and 24.1% interruption, the highest of any cell.
They do get more deep work than average, so their time is not being taken away, it
is being split.

Nine externals sit in Pivotal cells, where the framework rule is no outsourcing;
seven are with one supplier at one site, all at skill 5, with tenures of 3 to 14
years. The externals tab reaches eight of those nine by a different route, on
tenure and skill alone. Two unrelated methods landing on the same people is the
strongest form that argument takes.

Two limits. Four internals and four externals have no placement. Only 83 of the
250 carry a named critical capability, and six of the fourteen capabilities were
not traceable in HR data at all, so capability is a filter here and not a census.

## What the catalogues are

Every hour booked in 2026 is charged to one of seven catalogues. **The four
catalogues**, the phrase used throughout the page, means all of them except the
three service ones.

| Catalogue | Hours, Jan to Oct 2026 | Share |
|---|---:|---:|
| PDAL | 197,635 | 46.7% |
| Order fulfilment (New Equipment) | 128,110 | 30.3% |
| Product Development | 73,520 | 17.4% |
| Techno Development | 10,201 | 2.4% |
| **The four catalogues** | **409,466** | **96.7%** |
| Line Improvement | 12,457 | 2.9% |
| Line Conversion | 1,287 | 0.3% |
| Out of Warranty | 13 | 0.0% |
| **Service** | **13,757** | **3.3%** |

Two ratios on the page use them differently, and the difference is deliberate.
**Bubble size** on the multitasking tab is PDAL plus order fulfilment against all
four catalogues, 79.6% across the organisation, with the three service catalogues
outside both halves. **Deep work** on the fragmentation tab is Product Development
plus Techno Development against *every* booked hour, service included, 19.8%
across the organisation. The two are therefore not complements of each other, and
a unit can sit differently on each. The tooltip says which is which: "of the four
catalogues" against "of all hours".

Worth reading on its own: **PDAL alone is 46.7% of the year**, nearly half of all
engineering hours and almost five times what Product Development and Techno
Development receive together.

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

### Where the published research comes in

Two of the lines on the charts are now tied to measured results rather than to
thresholds picked from the distribution.

**The productivity axis is split into three bands**, below 70%, 70 to 85% and at
or above 85%. Queueing theory says a system with variable work has a practical
ceiling well below full utilisation, because waiting time goes as utilisation
divided by one minus utilisation: a factor of 2.3 at 70%, 5.7 at 85%, 19 at 95%.
The chart carries a small curve showing that. But the bands are labelled for what
they actually measure, which is booking completeness, not load. The queueing
prediction was tested against this data and does not hold on this axis: the
correlation between booked-over-available and the rate at which development work
gets interrupted is +0.11 across engineers and +0.20 across departments, and the
middle band carries the highest interruption rate of the three rather than the top
one. Booked over available saturates near 100% by construction.

**The multitasking line sits at 5.16 projects with a band from 3.57 to 6.19.**
That is the turning point of the inverted U between simultaneous projects and
on-time delivery, measured on 9,649 project-month-employee observations across 42
development projects and 580 engineers inside another equipment manufacturer of
comparable size (Colicev, Hakkarainen and Pedersen 2022,
https://doi.org/10.1002/smj.3443). The working threshold of 5 used here falls
inside that interval. In this data each extra development project adds 3.8 points
to the share of a person's development projects that get stopped and restarted,
and the 19 people at or above 5 projects run a 27.2% interruption rate against
17.6% below it.

That study also reports three moderators that flatten the multitasking penalty:
specialised experience, project similarity and working with familiar colleagues.
All three were tested here, with project similarity measured as the share of a
person's development hours in their largest equipment family and familiarity as
the share of their development colleagues met on more than one project. Project
similarity and familiarity point the predicted way and specialised experience
barely does, but none reaches significance in an interaction model (p = 0.81, 0.68
and 0.16), and only 19 people sit above the turning point, so the split-half cells
are too small to call. They are therefore **not** drawn on the charts.

### A load measure that behaves like load

A fourth horizontal axis, **portfolio load**, was added: the number of distinct
development projects a unit had live in an average month, divided by the number
of its people who booked development hours in an average month. It is the only
measure here with a real capacity denominator, and it is the only one that
behaves the way queueing theory says load should. It tracks the interruption
rate at rho = +0.54 (p = 0.003) across the 28 teams, and at rho = +0.33
(p = 0.064) across the 32 departments, where several units hold only one to
three people and add noise. Booked-over-available manages +0.20 on the same
outcome.

Across the 25 teams of four or more people, hours-weighted, each extra project
per engineer goes with 4.9 more points of interrupted development work. Teams at
or above 1.5 projects per engineer run 24.6% against 19.3% below. Individuals are
not plotted on this axis, because one person has no capacity denominator of their
own.

### What separates the middle productivity band

A panel under the productivity chart shows why the three bands are not a load
effect. Interrupted development work runs 13.2% below 70%, **25.0%** between 70
and 85%, and 18.9% at or above 85%. A load effect would climb left to right; this
does not. Multitasking is almost flat across the bands (2.35, 2.70, 2.25), so the
middle band is not carrying more projects either. What separates it is deep work:
the middle band puts **7.7%** of its hours on PD and TD against 20.3% in the top
band, the lowest in the organisation. That is fragmentation, not overload, and it
takes a different remedy.

### The change queue (work in progress)

A fourth tab, badged **work in progress**, applies the same queueing argument to
the engineering change backlog, where arrivals, capacity and waiting time are all
measured rather than inferred. Source: the ECO master data repository built from
the weekly SAP extractions W27 to W44 2026, 94,341 backlog rows across 14 weekly
snapshots and 9,253 released changes carrying a measured lead time.

**All four change queues run past a load of 1.0.** Arrivals against release
capacity: 1.18, 1.45, 1.04 and 1.03. Two of them exceed capacity in 71% and 86%
of weeks. A system past 1.0 has no stable waiting time, which is why the curves
on that tab are Kingman's formula calibrated with each queue's own measured
variability rather than a line fitted to points.

**The variability term is the finding.** Kingman multiplies the queue by
(ca²+cs²)/2, which is 1.0 for a textbook queue. Measured here it is 18.3 and 14.7
on the two largest queues, 4.9 and 1.2 on the others. Arrival variability is low
everywhere, 0.29 to 0.48; the whole penalty is on the service side.

**The tail is not a type of work.** Splitting lead time by family, reason code,
activity or site does not reduce the spread. It is items nobody unblocks: the
slowest 1% of released changes carry 42.8% of all waiting days, the slowest 5%
carry 73.6%. A 90-day escalation cap would touch 3.8% of changes, remove 51% of
all waiting days, and cut the variability factor from 14.7 to 2.5 on the largest
queue. Separately, 70% of the open backlog has had no status movement in over a
year, and 94% of those never left the first status.

**Read it with the caveat the tab carries in red.** This is the load of the change
stream, not of the teams. Capacity there is what the stream releases; the people
servicing it also carry order work, development and service. Change work is not
booked separately anywhere: only 0.3% of the 423,223 booked engineering hours
carry a change-shaped label. So these figures count items and must never be added
to the hours and capacity figures on the other three tabs.

### Limits you should know about

This is **pseudonymised, not anonymous**. Some teams hold only a handful of
people, so a colleague who knows the organisation could reasonably infer who a
given code refers to from site, discipline, skill and hours together. Treat the
per-person rows accordingly.

Site names are real. The company is not named anywhere, but the set of sites
would let an industry reader work out which organisation this is.

## The team and department view

The fifth tab turns the page round: instead of one measure across every unit, it
shows one unit across every measure. Pick a team or a department from the
selector, or click any bubble on the other tabs to open the card for the unit it
belongs to.

A card carries four blocks, eleven measures in all. **Fragmentation**: switching,
changes in prioritisation, multitasking. **Dedication**: deep work on PD and TD,
and the share of the four catalogues that goes on PDAL and order fulfilment.
**Load and capacity**: productivity and portfolio load. **Staffing and risk**:
contractor share of headcount, share of people outside the hours system, mean
skill level, and the share of measured people sitting in pivotal cells of the 3x3
matrix.

Each measure gets a strip rather than a bare number, because a number alone
answers "what is it" and not "is that bad". The strip places every one of the 29
teams, or 32 departments, as a tick on a line, marks the median with a solid
upright and each threshold with a dashed red one, and puts this unit on it as a
filled dot. The dot is green or red by the side of the last threshold it falls
on, and blue where the measure has no threshold to fall either side of. Beside
it sits the median and the unit's rank.

Under the strips, a **what to raise** block fires off the thresholds already used
on the charts: a contractor sitting in a pivotal cell, which the workforce
framework does not allow at all; a contractor share above the framework's 30%
ceiling; portfolio load at or above 1.5 projects per development engineer;
anyone carrying 5 or more development projects at once; and any pivotal person
below the 18% deep-work line, named. A **read with care** block carries the
caveats that would otherwise be invisible: units where more than half the people
are outside the hours system, units with fewer than four people measured by name,
units with no portfolio load at all, and the gap between the headcount file's
121 contractor positions and the roster's 93 people on site.

Then the people, by name, with their own switching, multitasking, prioritisation
changes, deep work and productivity, and the contractors attached to the unit
with tenure, skill, 3x3 cell and group.

Both print buttons on that tab use the browser's print dialog. **Print this
card** gives one A4 landscape page; all 61 cards fit a single page each. **Print
every card** gives the lot as a 61-page pack, one unit to a page, teams first.

## The named version, behind sign-in

This site is pseudonymised. The real names exist, but they are not in this file
and not in this repository: they sit in a Postgres table behind row-level
security, released only to a browser holding a valid session whose email address
is on an explicit access list.

On the hosted copy at `engineering-fragmentation.lovable.app` a **Show real
names** button asks for an email address and sends a one-time sign-in link. The
link returns to the page, the page asks the database for the name mapping, and
if the address is on the list the codes are replaced in place: charts, tooltips,
tables, the 61 unit cards and the CSV exports. If the address is not on the
list, the request returns nothing and the page says so. The button is hidden on
this GitHub copy, because sign-in links are only allowed to return to the hosted
domain.

Pay rates and contractor costs are not in the database at all, under any
sign-in. They stay off the web entirely.

## Downloading the reports

The sixth tab, **Reports**, serves every view on the site as a finished PDF, so
nothing depends on a working print dialog.

- **61 team and department cards**, one A4 landscape page each, under `reports/cards/`
- **All_61_cards.pdf**, the same 61 as one pack, teams first
- **7 chart views** as they print from their own tab, with the details block and method notes
- **4 CSVs** under `data/`: people, teams, departments and contractors

Every file is pseudonymised exactly as the page is: people as codes, teams and
departments numbered, vendors lettered, and no pay rates or costs anywhere.
Department, site and discipline wording is kept, because that is what makes the
figures readable.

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
