---
id: development_planning
title: Development Planning
sidebar_position: 1
---

Rucio communities help set our development priorities. The plans below
show how these priorities guide the work we select for each release
and what individual developers take on in each sprint.

| Plan | Period | What we plan | Who is involved |
| --- | --- | --- | --- |
| [Medium-Term Plan](#medium-term-plan) | Three years | Development themes | Project leader, RAB and component leads |
| [Plan of Work](#plan-of-work) | One year | Development activities | Project leader and component leads |
| [Major release roadmap](#major-release-roadmap) | One release | GitHub issues | Project leader, component leads and developers |
| [Sprint](#sprints) | Two weeks | Issues each developer takes on | Developers |

## Medium-Term Plan

The Medium-Term Plan sets the direction for Rucio development over the next
three years and helps communities plan their own work. The project leader
updates it annually with input from the
[Rucio Advisory Board](../rucio_advisory_board.md) (RAB).

The plan identifies **up to three themes for each year**. A theme describes
a direction for development, such as operating Rucio at the scale required
for the HL-LHC or improving portability across platforms. The core team
defines the specific developments in the
[major release roadmap](#major-release-roadmap). Developers can also work
on features and fixes outside the agreed themes.

### What a theme covers

For each theme, the plan describes the objective and why it matters over
the next three years. It sets out the expected outcomes and how we will
know when the work is complete. For longer-term themes, such as the
evolution of token support, the plan identifies outcomes for each stage.

The plan indicates which work falls in each year, what it depends on,
which communities are interested and what each could contribute.
The project leader, the communities proposing the theme and the relevant
[component leads](../component_leads.md) jointly estimate the effort and
duration. They summarise these estimates using the following sizes.

* **Small** themes take less than a year.
* **Medium** themes take about a year.
* **Large** themes span multiple years.

### Annual planning cycle

The RAB holds a dedicated planning meeting each year. All deadlines are
relative to that meeting.

| When | Step | Who |
| --- | --- | --- |
| 13 weeks before | Review the current plan and invite input | Project leader |
| 9 weeks before | Submit community input | Board members |
| 6 weeks before | Send themes for review | Project leader and component leads |
| 2 weeks before | Submit feedback on the candidate themes | Board members |
| 1 week before | Circulate the draft plan and estimates | Project leader |
| At the meeting | Review progress and recommend priorities | RAB |
| 2 weeks after | Send decisions and responses to the RAB | Project leader |
| 4 weeks after | Publish the adopted plan | Project leader |

### Community input and assessment

1. **Open input.** The project leader circulates an assessment of the
   current plan and an initial list of themes. Board members have about
   a month to consult their experiments or communities. Each community
   can put forward **up to five themes**. This total includes any existing
   proposals the community supports. For each theme, the community gives
   its reasons, the intended outcomes or completion criteria and any
   initial size estimate. It also indicates whether it could contribute
   effort. Communities need not rank their suggestions.
1. **Assessment.** The project leader combines duplicate suggestions and
   circulates the candidate themes with the joint estimates of effort
   and duration. Board members indicate which themes they support and
   can explain their relative priorities. For each theme they support,
   they indicate whether their community could contribute effort (*yes*,
   *possibly* or *no*) and give details where available.

The project leader circulates the draft plan with the estimates and a
summary of community support ahead of the meeting.

### Annual review

At the planning meeting, the RAB reviews progress against the expected
outcomes and milestones, including all work due for completion within
one year. For unfinished work, the project leader, component leads and
communities concerned reassess the remaining scope, completion criteria,
available effort and timing.

The board considers priorities, feasibility and offers of effort before
recommending which themes to adopt, continue, change or defer. Multi-year
themes go through the same review each year. They do not carry over
automatically.

### Decisions and publication

After considering the board's recommendations, the project leader decides
which themes to adopt and sends the decisions and responses to the board
before publication.

The project leader publishes a one- or two-page plan with a changelog in
the Rucio documentation. Only the final decisions and adopted themes are
public. Submissions, priorities, assessments and deliberations remain
internal to the RAB. The relevant component leads take part in the
technical assessment.

## Plan of Work

The project leader and component leads draw up the Plan of Work each year.
It describes the main development activities for the year and how they
contribute to the themes in the Medium-Term Plan.

The [Plan of Work](https://rucio.cern/pow/) is publicly available and
continuously updated throughout the year. An archive of previous plans
is available on the same page.

For example, if portability is a theme, the Plan of Work could include
supporting the Rucio client on an additional operating system.

When preparing the Plan of Work, component leads also
[review relevant wishlist items](issue_management.md#reviewing-wishlist-items).

The Plan of Work guides the preparation of the individual
[major release roadmaps](#major-release-roadmap). A development activity
identified in the Plan of Work may span multiple major releases.

## Major release roadmap

Rucio has a [major release](../started/releasepolicy.md) approximately
every four months. For each release, the project leader and component
leads work with developers to draw up a roadmap listing the GitHub
issues they intend to complete. These issues and their
sub-issues are marked with the [`Priority` flag](sprint_planning.md#priority)
on the GitHub project board.

In the portability example, one issue could be to run the client test
suite on the new operating system as part of continuous integration.

When preparing the roadmap, component leads also
[review wishlist items](issue_management.md#reviewing-wishlist-items).
A theme can span several years. Individual issues normally have a
[twelve-month delivery horizon](issue_management.md#twelve-month-delivery-horizon).

## Sprints

Every two weeks, developers select the issues they intend to work on,
taking into account their availability and the estimated effort for each
issue. They give priority to issues on the release roadmap and also record
unplanned work, such as an urgent bug fix.

The [sprint planning guide](sprint_planning.md) explains how to estimate
issues, report availability and update the sprint board.
