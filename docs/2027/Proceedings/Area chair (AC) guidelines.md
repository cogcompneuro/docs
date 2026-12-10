# Area Chair Guidelines

{% set committee = "Proceedings Committee" %}
{% include "2027/glossary-definitions.md" %}

Thank you for serving as an Area Chair (AC) for the second CCN Proceedings track!

{% include "2027/thanks-proceedings.md" %}

## Role

As AC, your job is to ensure that all the submissions you are assigned have high-quality
reviews and good discussions.
You should become familiar with the contents of all your submissions and are responsible
for making the initial decision recommendation in the form of a **meta-review**, with
guidance from your senior area chair (SAC).

## OpenReview Console

{% include "2027/openreview/console.md" %}

{% include "2027/openreview/button-ac.md" %}

{% include "2027/openreview/working-in-openreview.md" %}

### Setting comment visibility

{% include "2027/openreview/comment-visibility.md" %}

![OpenReview screenshot](../../2025/assets/reviewer-interface.png)

## Timeline

| Period | AC responsibilities | Dates |
| :--- | :--- | :--- |
| Enrollment |  | {{ proceedings_enrollment_period_2027 }} |
| Assignment |  | {{ proceedings_assignment_period_2027 }} |
| [Adjustment](#adjustment) | ACs check assignments. | {{ proceedings_adjustment_period_2027 }} |
| [Initial Flagging](#initial-flagging) | ACs handle reviewer flags of possible AI policy violations. | {{ proceedings_initial_flagging_period_2027 }} |
| [Review](#review) | ACs facilitate reviewers writing reviews. | {{ proceedings_review_period_2027 }} |
| <span class="deadline">[Emergency Review](#emergency-review)</span> | <span class="deadline">ACs ensure all papers have 3+ reviews.</span> | <span class="deadline">{{ proceedings_emergency_review_period_2027 }}</span> |
| Response |  | {{ proceedings_author_response_period_2027 }} |
| [Discussion](#discussion) | ACs moderate discussion between authors and reviewers. | {{ proceedings_discussion_period_2027 }} |
| <span class="deadline">[Meta-Review](#meta-review)</span> | <span class="deadline">ACs write meta-reviews.</span> | <span class="deadline">{{ proceedings_meta_review_period_2027 }}</span> |
| Decision |  | {{ proceedings_final_decisions_period_2027 }} |

### Adjustment

{{ proceedings_adjustment_period_2027 }}

We have done our best to match ACs with the most appropriate submissions.
However, if you find that a manuscript assigned to you is too far outside of your **area
of expertise**, or if you recognize a potential **conflict of interest**, please let
your SAC or the Proceedings Committee know straight away so that we can re-assign the
manuscript by posting a comment on the OpenReview forum for the submission with the
readers set to your **Senior Area Chair** and **the Proceedings Committee** (see
[Setting comment visibility](#setting-comment-visibility)).

{% include "2027/openreview/email-profile-reminder.md" %}

During this period, also make sure that every submission in your batch is matched with
suitable reviewers whom you can trust on this submission, ideally with a diverse set of
opinions.

### Initial Flagging

{{ proceedings_initial_flagging_period_2027 }}

The first week of the review period is an initial flagging period under the
[Generative AI Policy](../Generative%20AI%20policy.md#1-initial-flagging-period).
During this week, reviewers may flag submissions suspected of violating authorship
policies, including irresponsible use of generative AI (e.g., large portions of
AI-generated text, figures, or code, or fabricated citations).

When a reviewer flags a submission in your batch, discuss it with your SAC. Flagged
submissions are checked for compliance with CCN's policies and may be desk-rejected;
final rejections on the grounds of AI misuse are decided by the
[CCN editorial board](../Generative%20AI%20policy.md#ccn-editorial-board).
Automated AI-detection scores are only indicators, never conclusive evidence.
If a flagged submission is not desk-rejected, its reviewers continue with the review
process as normal.

Throughout the review period, you are also responsible for checking that **reviews**
comply with the
[AI use in reviewing policy](../Generative%20AI%20policy.md#2-ai-use-in-reviewing).
If you believe a review violates it, flag it with a brief written justification
referring to the review itself.

### Review

{{ proceedings_review_period_2027 }}

As an area chair, you will oversee the review process for the submissions assigned to
you. Keep the process on schedule by following up with reviewers, assisting those who
feel poorly matched, and finding replacements if necessary.

The reviewer pool is made up of **Reciprocal Reviewers** who are reviewing as part of a
Proceedings submission, and **Invited Reviewers** who are volunteering their time.
Reviews for both pools are due **{{ proceedings_reviews_due_2027 }}**. Read all reviews
carefully. If a review is substandard, ask the reviewer to improve it with polite,
concrete guidance. CCN expects the highest quality in its reviews, similar to a journal
review, and reviewers are given a small load (on average, 2-3 papers) to make this
possible. Please encourage this standard.

#### Things to flag

{% include "2027/reviewers/things-to-flag-proceedings.md" %}

### Emergency Review

{{ proceedings_emergency_review_period_2027 }}

During this period, ACs ensure that emergency reviewers and/or regular reviewers
complete any tardy reviews so that each paper has at least 3 high-quality reviews before
the start of the author response period.

Reciprocal Reviewers who do not complete their reviews by the reviews due date
({{ proceedings_reviews_due_2027 }}) will receive a warning from the Proceedings
Committee and be given the emergency review period to complete their review.
If they still do not complete their review, the Proceedings Committee will desk-reject
their paper at the end of the emergency review period.

At the same time, the Proceedings Committee will step in to assign an emergency reviewer
to each paper that does not have at least 3 high-quality reviews by the reviews due
date.
As such, we ask that you as AC create a dialogue between yourself and the reviewers
to aid the Proceedings Committee in allocating emergency reviewers (*e.g.*, if a
reviewer will definitely submit a high-quality review during the emergency period,
please let the Proceedings Committee know to hold off on assigning an emergency
reviewer).

The Proceedings Committee is collecting a roster of emergency reviewers.
If you have an ideal emergency reviewer in mind who can step in during this period and
complete a review within 48 hours, please reach out to
[the Proceedings Committee](#contact-info) with their information, and we will assign
them.

### Discussion

{{ proceedings_discussion_period_2027 }}

After the authors submit their Author Response, there is one week for discussion between
authors and reviewers assigned to each paper.
Facilitate a constructive discussion between authors and reviewers on OpenReview.
Steer the discussion towards critical aspects of the submission and ensure it remains
productive and respectful.
Make sure reviewers update their reviews based on author responses, and that authors
address critical reviewer concerns.
You can follow up publicly or privately by
[restricting comment visibility](#setting-comment-visibility).

Prompting reviewers and authors to engage during this period is valuable for you as AC,
as it helps you collect the feedback and information you need to write an informed
meta-review.

### Meta-Review

{{ proceedings_meta_review_period_2027 }}

Write a meta-review for each submission that summarizes the reviews and discussion, and
provides your decision recommendation ("Accept as Proceedings" or "Invite to Extended
Abstracts") with justification.
You can reach out to reviewers or the SAC for clarifications.

As an AC, we trust you to make an informed recommendation based on sufficient knowledge
and justified analysis of the paper, and to clearly convey the reasoning to the authors.

Address and interpret any disagreements among reviewers and deliver a decisive
recommendation. Deliberate with your SAC on borderline cases and on any recommendation
that goes against the reviewers.
The SAC will help you calibrate decision criteria across ACs.

Take a holistic approach: consider the strength of reviewer concerns and quality of
reviews, not just scores or confidence estimates.
Acknowledge the author's response, even if it didn't change the reviewers' concerns.
If you overrule a unanimous reviewer opinion, your meta-review should meet the standard
of a full review.

Much of our work will involve borderline papers where no one confidently expresses
excitement, nor are any major problems identified.
These are the tough decisions where we need your judgment!

#### Meta-review format

We ask you to provide the following in the meta review form on OpenReview:

1. Your **CCN recommendation**: "Accept as Proceedings" (accept full paper) or "Invite
   to Extended Abstracts" (reject full paper; convert to 2-page format).

2. A concise **summary** of the engagement around this submission between the reviewers
   and authors (including the reviews, the author response, and the ensuing discussion),
   highlighting the key strengths and weaknesses raised surrounding *Interest*,
   *Soundness*, and *Clarity*, the responses provided, and any evolution in the
   evaluation of the submission that occurred through discussion among authors,
   reviewers, and the AC.

3. Your **meta-review**, where you describe whether the reviewers' points were
   sufficiently addressed by the authors and whether you, as the AC, found each point
   worthy of consideration in decision-making.
   (As a reminder, a goal of the CCN Proceedings is to publish works that are broadly
   accessible to an interdisciplinary audience, and so some reviews may reflect
   evaluation by experts outside of a particular domain expertise, but this is valuable
   feedback.) The meta-review should end with a clear justification of your
   recommendation on the basis of the content in and the engagement around the
   submission (*i.e.*, the points you just detailed).

4. A brief **reason for your recommendation**: what is your reason for not giving the
   higher or lower recommendation?

5. Your **batch ranking** of this submission: "Top of my batch", "Middle of my batch",
   or "Bottom of my batch".
   This information helps the SAC calibrate the decision threshold across more papers
   than your batch.

#### Example meta-reviews

Proceedings Committee has crafted two generic examples below to demonstrate the content
and level of detail expected in a meta-review.
However, we encourage you to be **more specific** about the details of the claims and
evidence presented in the submission, as the below are deliberately vague (*i.e.,*
referring to "points", "ideas", "evidence", rather than, for example, "… the absence of
statistical tests for the main effect of stimulus complexity on reaction time, that
weakens the central claim of the submission"). The latter is much preferred, both to
make the meta-review more verifiable by your SAC and the Proceedings Committee, and more
actionable for the authors for the next revision.

{% include "2027/meta-review-examples.md" %}

## Policies

### Availability

{% include "2027/policies/availability.md" %}

If you are unable to meet these expectations, please let your SAC know of your
constraints by posting an **Official Comment**.

### Kindness

{% include "2027/policies/kindness.md" %}

### Conflicts of interest

{% include "2027/policies/conflict-of-interest.md" %}

If you recognize a potential conflict of interest, please let your SAC or the
Proceedings Committee know straight away (see [Adjustment](#adjustment)).

{% include "2027/reviewers/common-policies.md" %}

{% include "2027/policies/confidentiality-ac-addendum.md" %}

### Flexibility

{% include "2027/policies/flexibility.md" %}

{% include "2027/contact-info.md" %}

If you have specific questions related to the handling of a particular paper, please
leave a comment on the OpenReview forum for that paper with the readers set to the
**Senior Area Chair** and **the Proceedings Committee** (listed as "Program Chairs" on
the OpenReview platform).
