---
id: issue_management
title: Issue Management
sidebar_position: 2
---

This page describes how issues (bug reports and feature requests) are triaged,
tracked, deferred, and closed across the Rucio repositories. Its goal is to keep
the issue trackers an honest reflection of the work that is genuinely in the
development pipeline.

## Purpose

The number of open issues across the Rucio trackers can grow in an
uncontrolled way. This is bad for two groups:

* **The development team**, because an ever-growing backlog makes it hard to
  focus on what should actually get done.
* **The users and community**, because a cluttered tracker gives no clear
  picture of what will actually be worked on.

This guideline defines a consistent process so that the state of the tracker
accurately reflects committed work.

## Core principle: the twelve-month delivery horizon

> The tracker is a working pipeline of achievable goals, not an open-ended
> backlog.

The key principle is that every tracked issue is opened with an intrinsic plan
to actually achieve and close it within **twelve months**.

This has two consequences:

1. It focuses the development team on achievable goals and gives external
   viewers of the tracker a clear understanding of what is "in the pipeline".
1. There is still value in keeping a record of feature wishes and low-priority
   bug fixes, but that value is lost if those items simply clutter the tracker
   with no indication of whether they will ever be considered. Such issues are
   therefore **closed and labelled `wishlist`** rather than left open. They can
   always be re-opened and re-added to the development pipeline later.

## Scope

This guideline applies to the actively maintained repositories under the
[Rucio GitHub organisation](https://github.com/rucio), i.e. the core
`rucio/rucio` repository together with the secondary repositories such as
`webui`, `documentation`, `containers`, and `helm-charts`. The
[component leads](../component_leads.md) who maintain these repositories are
responsible for applying this guideline to the issues in their area.

## The rules

### Twelve-month delivery horizon

Every open issue is expected to be **resolved and closed within twelve months**
of being opened. This twelve-month window is the delivery horizon for completing
the work, not the time to respond: issues are triaged promptly (see
[Prompt triage](#prompt-triage) below). The tracker is intended as a working
pipeline of achievable goals, not an open-ended backlog.

### Maximum lifetime of open issues

Justified exceptions to the twelve-month rule may be granted on a case-by-case
basis. As a stricter upper bound, however, **no issue should remain open for
longer than twenty-four months.** Issues approaching this limit must be one of:

* resolved,
* closed and re-labelled (e.g. `wishlist`), or
* explicitly re-justified.

### Prompt triage

All reported bugs and feature requests are triaged as quickly as possible. An
issue is **closed** (with the reasoning communicated clearly to the reporter)
when:

* the reporter does not respond to follow-up questions, or
* a reported bug cannot be reproduced.

### Component reviews and triage decisions

The component leads conduct **regular reviews of issues by component**. These
reviews apply the policy strictly, but **every decision is communicated back to
the issue reporter with clear reasoning.** The following decision framework
applies:

| Situation | Decision | Action |
|-----------|----------|--------|
| No interest in pursuing the issue | **Close** | Close with explanation |
| Interest exists, but no capacity within the next 12 months | **Wishlist** | Add `wishlist` label and close |
| Interest exists, but work is deferred | **Defer** | Add `capacity-review-YY/QN` label (defer by 6, 12, or 18 months) and keep |
| Interest exists and capacity is available | **Keep** | Keep open and schedule the work |

### Reviewing wishlist items

Wishlist issues are **not forgotten** once they are closed. Component leads
revisit wishlist items as part of the following activities.

* Regular component issue reviews.
* Preparation of the annual [Plan of Work](development_planning.md#plan-of-work).
* Preparation of each
  [major release roadmap](development_planning.md#major-release-roadmap).

Component leads pay particular attention to wishlist items that contribute
to the themes in the [Medium-Term Plan](development_planning.md#medium-term-plan)
or the activities in the Plan of Work.

Any wishlist item can be reopened and added back to the development pipeline
when interest and capacity align.

The current wishlist of the Rucio repositories is available on the
[wishlist issues](wishlist_issues.md) page.

### Communication

The state of the tracker must accurately reflect committed work. Every reporter
should receive a **clear, timely explanation** of what has been decided about
their issue and why.

## Labels

| Label | Meaning | Issue state |
|-------|---------|-------------|
| `wishlist` | Of potential value, but not planned for the next 12 months. Can be re-opened and re-added to the pipeline. | Closed |
| `capacity-review-YY/QN` | Interest exists but work is deferred; the issue will be re-evaluated for capacity in the given year/quarter (e.g. `capacity-review-26/Q4`). Used for deferrals of 6, 12, or 18 months. | Open |

## Roles and responsibilities

* **[Component leads](../component_leads.md)** own the application of this
  guideline within the repositories and components they maintain: running the
  reviews, applying the decision framework, and ensuring decisions are
  communicated back to reporters.
* **Reporters** are expected to respond to follow-up questions in a timely
  manner; non-responsive issues may be closed.

## Cadence

* **Triage** of new issues: as quickly as possible, ideally on arrival.
* **Component issue reviews**: held regularly by the relevant component
  lead(s). These apply the decision framework, sweep for issues approaching the
  12- and 24-month thresholds, and revisit `wishlist` and `capacity-review-*`
  items whose review window has come due.
* **[Annual planning](development_planning.md#plan-of-work)** includes a
  review of relevant wishlist items when preparing the Plan of Work.
* **[Major release planning](development_planning.md#major-release-roadmap)**
  includes a review of open issues and wishlist items to identify priority
  issues for the upcoming major release.

## Message templates

The following templates can be used when communicating a **Wishlist**,
**Defer**, or **Exception** decision back to the issue reporter. The `{...}`
placeholders are filled in per issue.

### Wishlist (label `wishlist`, close)

```markdown
Thank you for raising this. We have reviewed this issue as part of our regular issue review.

We see value in this request, but we do not have the capacity to work on it within the next twelve months. {Optional: one or two sentences of issue-specific reasoning.}

In line with our [issue management guideline](https://rucio.cern/documentation/developer/issue_management), we are labelling it `wishlist` and closing it. This does not mean it is forgotten: wishlist items are revisited regularly during component reviews and roadmap planning, and this issue can be re-opened and added back to the pipeline as soon as interest and capacity align.
```

### Defer (label `capacity-review-YY/QN`, keep open)

```markdown
Thank you for raising this. We have reviewed this issue as part of our regular issue review.

There is interest in pursuing this, but we cannot schedule the work right now. {Optional: one or two sentences of issue-specific reasoning.}

In line with our [issue management guideline](https://rucio.cern/documentation/developer/issue_management), we are labelling it `capacity-review-{YY/QN}` and keeping it open. It will be re-evaluated for capacity in {quarter, e.g. Q4 2026}.
```

### Exception (keep open beyond the twelve-month horizon)

```markdown
Thank you for raising this. We have reviewed this issue as part of our regular issue review.

This issue has been open for longer than the twelve-month delivery horizon, but we are making an exception and keeping it open. {Required: one or two sentences justifying the exception, e.g. work in progress, an external dependency, or an agreed schedule.}

In line with our [issue management guideline](https://rucio.cern/documentation/developer/issue_management), such exceptions are granted case by case, and no issue remains open for longer than twenty-four months. By then this issue will be resolved, re-justified, or closed and labelled `wishlist`.
```
