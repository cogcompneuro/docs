# Submission guidelines

{% set committee = "Proceedings Committee" %}
{% include "2027/glossary-definitions.md" %}

![CCN 2027 Submissions Flowchart](../../assets/images/ccn2027-submission.png)

## Submission process

Submissions to the Proceedings track consist of an 8-page PDF plus associated metadata
submitted via the OpenReview platform.

Each submission must nominate a Reciprocal Reviewer who has received a PhD. This must be
an author, unless no author on the submission has a PhD; see the
[Reciprocal reviewer policy](#reciprocal-reviewer-policy). The first author, senior
author, and Presenter must also each have an [ORCID iD](#orcid-ids). The manuscript will
not be considered for a Contributed Talk if the Reciprocal Reviewer fails to fulfill
their reviewing responsibilities with due diligence, and the CCN-P paper is desk
rejected. Reviewers will be asked during review how certain they are of their judgment,
and their level of expertise in the particular subfield of this paper.

Papers undergo rigorous peer review and will have a rebuttal period during which authors
and reviewers discuss, overseen by area chairs and senior area chairs.
Acceptance rate targets approximately 25-30% (established by the CCN Editorial Board prior
to the submission deadline), and is informed by reviewer ratings.

- **Accepted Proceedings papers** receive a publication in CCN Proceedings (CCN-P) with
  DOI assignment, are presented as posters, may be selected for a Contributed Talk, and
  have reviews that will be made public on OpenReview.
- **Rejected Proceedings papers** will be converted to a regular poster, if within scope
  and if the authors submit a 2-page camera-ready abstract. The original Proceedings submission
  and the reviews will not be made publicly visible.

!!! note "Conditional acceptance"

    All submissions sent out for review are conditionally accepted as posters. This
    acceptance is subject to the Presenter registering for CCN 2027 (including payment of
    the registration fee) and the work being presented in person at the conference (see
    the [Presenter policy](#presenter-policy)).

### Formatting requirements

The text, tables and figures of a CCN proceedings submission can be no longer than 8
pages, excluding references.

#### Abstract

{% include "2027/submissions/abstract-guidance.md" %}

#### Templates

{% include "2027/submissions/required-template-warning.md" %}

Your initial submission must use the anonymized variant of your chosen template.

{% include "2027/submissions/templates-proceedings.md" %}

{% include "2027/submissions/template-issues.md" %}

### Double-blind review

{% include "2027/policies/double-blind-anonymization.md" %}

{% include "2027/policies/code-anonymization.md" %}

### Reciprocal reviewer policy

The Reciprocal Reviewer from each submission will be added to the pool of eligible
reviewers (so that there are at least as many eligible reviewers as submissions). Any
reviewer will review at most 4-5 papers.

If a Reciprocal Reviewer fails to finish their reviews by the author response stage, the
submission that nominated them may be desk-rejected and may not be considered for
Contributed Talk when converted to the Extended Abstracts track.

Authors are exempt from reviewing Proceedings submissions if they are serving as an AC,
an SAC, or a CCN 2027 Organizing Committee member. They may still be asked to help
review Extended Abstracts.

!!! warning "Exception: no author on your submission has a PhD"

    Your Reciprocal Reviewer must be an author with a PhD. Only if **no author** on your
    submission has a PhD, you must nominate someone who is not an author. In that case:

    - They must have received a PhD.
    - You must get their agreement **before** nominating them.
    - They cannot be a CCN 2027 Area Chair or Senior Area Chair.
    - They must confirm through OpenReview by
      **{{ proceedings_confirmation_deadline_2027 }}**, anywhere on Earth, or your
      submission will be desk-rejected.

You cannot change your Reciprocal Reviewer after {{ proceedings_abstract_deadline_2027 }},
even if they decline.

### ORCID iDs

!!! note "New for 2027: ORCID iDs are due at submission"

    The first author, senior author, and Presenter must include their ORCID iDs with the
    full submission (due **{{ proceedings_submission_deadline_2027 }}**, anywhere on
    Earth). Submissions missing a required ORCID iD will not be eligible for a
    Contributed Talk.

Each [ORCID iD](https://orcid.org/) is added in that person's OpenReview profile. We
recommend adding them when you register your abstract. Registering for an ORCID iD is
free.

### Use of large language models

{% include "2027/policies/llm-usage.md" %}

### Initial flagging period

The first week of the review period ({{ proceedings_initial_flagging_period_2027 }})
is an initial flagging period. During this week, reviewers have the option to flag
submissions suspected of violating authorship policies, including irresponsible use of
Generative AI. Flagged submissions are checked for compliance with CCN's policies and
may be desk-rejected. See the
[Generative AI Policy](../Generative%20AI%20policy.md#1-initial-flagging-period).

### No changes to authorship

{% include "2027/submissions/author-list-locked-proceedings.md" %}

### Presenter policy

{% include "2027/policies/presenter-policy.md" %}

### Dual submission policy

{% include "2027/policies/dual-submission.md" %}

## Frequently Asked Questions

{% include "2027/faq/presenter-change-poster.md" %}

{% include "2027/faq/presenter-change-talk.md" %}

{% include "2027/faq/timezone.md" %}

{% include "2027/faq/anonymized-author-block.md" %}

{% include "2027/faq/shared-authorship.md" %}

{% include "2027/faq/keywords.md" %}

{% include "2027/faq/acknowledgments.md" %}

{% include "2027/faq/code-linking.md" %}

{% include "2027/faq/equation-formatting.md" %}

{% include "2027/faq/preprints.md" %}

### There seem to be two deadlines, which one…

**tl;dr:** On {{ proceedings_abstract_deadline_2027 }} we need your title, author list, and abstract (paper
summary), but you have until {{ proceedings_submission_deadline_2027 }} to upload the PDF. If you are unsure,
we advise you to keep {{ proceedings_abstract_deadline_2027 }} as an internal deadline.

Everything in the OpenReview submission form is due by the "**abstract registration
deadline"** {{ proceedings_abstract_deadline_2027 }}, anywhere on earth, except for the PDF. The PDF is due
by the "**full submission deadline"** on {{ proceedings_submission_deadline_2027 }}, anywhere on earth.
It will not be possible to edit the author list, the presenter, or the reciprocal
reviewer of a submission after {{ proceedings_abstract_deadline_2027 }}. It will be possible to make edits to
other submission metadata (including the title and the \~300-word abstract) from
{{ proceedings_abstract_deadline_plus_one_2027 }} to {{ proceedings_submission_deadline_2027 }}, but any major edits (that
substantially change the evidence or contributions of the paper) will result in a desk
rejection.

### Why are there two deadlines?

The two deadlines exist for us to have time to recruit and onboard reviewers signing up
as part of a submission, while keeping the final (PDF) deadline as late as our timeline
allows. We suggest thinking about the overall deadline as {{ proceedings_abstract_deadline_2027 }} so you
don't miss the abstract registration deadline.

### Can I include supplementary material?

Yes, you can include these in the PDF that you submit for review; by appending it after
the References. However, reviewers are not obliged to take this material into account.
Make sure any linked material is anonymized.
The supplementary material does not need to adhere to the 2-column format of the main
text (*i.e.*, it can be single-column).

### Do references count towards the 8-page limit?

No.

### Can I make multiple Proceedings submissions?

CCN 2027 maintains the historical policy that a given presenter can present only a
single contribution at CCN.
As such, you can make only one submission as the "Presenter" (the presenting author as
identified on OpenReview) to the Proceedings track.
You can participate in any number of submissions for which you are an author but not the
Presenter.
You may also submit one Extended Abstract as the Presenter; see the
[Presenter policy](#presenter-policy) above for details on what happens if both
contributions are accepted.

### Can I submit my manuscript to another venue or submit a previously published manuscript?

The Proceedings track does not allow the submission of manuscripts that have been
published or are under review elsewhere ("concurrent" or "dual" submissions).
However, after we have made a decision on your submission ({{ proceedings_decisions_2027 }}), you
may decide to submit the manuscript to another venue which may have its own policy on
prior publication. Accepted CCN Proceedings papers will have an assigned DOI, which may
affect this decision.

{% include "2027/contact-info.md" %}
