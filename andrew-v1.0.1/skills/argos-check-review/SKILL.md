---
name: "argos-check-review"
description: "Use when reviewing or self-checking an Argos V2 check definition (a Confluence check page) to decide if it is ready to build, and to get specific fixes."
---

# Argos Check Review

Review an Argos V2 check definition against StatBid's seven review areas. Give a verdict, and list exactly what must change before the check is built.

This skill has two users:

- **Check authors.** Run it on your own draft before you submit it. Fix every Must fix item, then run it again.
- **Reviewers.** Run it to produce the formal review. Authors and reviewers use the same standard, so there are no surprises.

## Step 1: Get the check page

1. The user gives a Confluence link (statbid.atlassian.net) or pastes the page text.
2. If it is a link, read the full page with the Atlassian connector in markdown format (`getConfluenceContent`, see Confluence tools at the end). If the connector is not available, ask the user to paste the page text.
3. When a finding depends on a standard, check it against the source pages:
   - Check Template v2: https://statbid.atlassian.net/wiki/spaces/sb/pages/936017944/Check+Template+v2
   - Argos V2 Issue Data Structure: https://statbid.atlassian.net/wiki/spaces/sb/pages/813367301/Argos+V2+Issue+Data+Structure
4. Read the whole check page before writing anything. Many answers are in the Edge Cases and Open Questions sections at the bottom.

## Step 2: Understand the check

Before scoring, write down in plain language:

- What the check actually tests. Use the calculation steps, not the title.
- The business problem it solves for the end user: the StatBid specialist, and through them the client.
- Who acts on the issue, and what they do.

If you cannot explain the check in two or three sentences from its own logic, that is a Clarity finding.

**Then see it run.** Ask for the numbers from a real run across the portfolio, or run the check's own query yourself: how many entities are in scope, how many the source answers for, and how many would raise today. A spec that has never had its own query executed is unreviewed, however carefully it reads.

This is where the biggest findings come from, and they are the kind no amount of reading produces:

- One check's API refused 15 of 31 accounts outright, so it could see 45% of the portfolio. The page had no idea, and its run summary would have reported "31 accounts checked, 0 issues".
- One alert had never fired on any account in its life, because it compared a numeric enum to a string.
- One active-accounts query returned zero rows, because it joined on the wrong key.

**An unmeasured half is a finding you have not made yet.** When a check reads two platforms, two surfaces or two sources and the dry run covers one, do not record the other as a launch gate and move on. Measure it. The second half is exactly where the asymmetries live, and they are invisible from the measured side: one platform gets a data adjustment the other does not, one query joins a table the other does not, one path strips a prefix the other leaves on.

> One dual-platform check had a full, working Microsoft implementation that had simply never been run. Probing it took one script and changed the page's main conclusion: Microsoft raised **more** issues than Google, and **every one** scored critical — because the conversion-lag adjustment that grosses up revenue exists only in the Google path. Two of its ratios read 10x and 15x target, which are not credible numbers. The same probe found the Microsoft account query missing a join the Google one has, leaving 8 of its 30 rows pointing at websites that do not exist. Neither fault was visible from the Google side, and neither would have been found by reading.

If the second half genuinely has no implementation, that is a different statement — say *that*, and say it is a spec gap rather than an unrun test. The gate is only legitimate when there is nothing to run.

**Count what the rule counts, not what the source returns.** A tally of raw matches is not a dry run; the check's own filters have to be applied before the number means anything. One policy check matched 371 policy entries across the portfolio. Applied to live structure — the ad, its ad group and its campaign all enabled, and the equivalent per surface — it raised **3**. Two orders of magnitude, and the smaller number is the real one. If the page claims a volume, ask which of the two it is.

**Your probe must replicate the handler's data preparation, not just its thresholds.** A probe that copies the rule but not the steps before it will be confidently wrong, and the number it produces is often dramatic enough to be believed. One probe reported a check was 96% inert — 106 of 110 candidates silently discarded — because it looked campaign labels up against the target table as they came from the API. The handler first keeps only the `reporting_` labels and strips that prefix. With the preparation replicated, the real figure was 11%, and the gate actually doing the work was a different one entirely. The page would have been written around a fault that did not exist.

Before trusting a dry run, read the handler's fetch layer as well as its detection layer, and list what it does to the data on the way through: fields filtered, prefixes stripped, nulls dropped, rows aggregated, values mapped. Then check your probe does each one. The rule is where the thresholds live; the preparation is where the meaning lives. And treat an extreme result the way you treat a uniform one — as a reason to suspect the probe first.

**A blocker that names people is often missing data, not a missing decision.** When a page says it needs two named people to agree something, ask what they would need in front of them to decide in five minutes — then go and get it. One page sat blocked for weeks on "agree the strike-eligible topic list". Nobody was refusing; nobody had the observed vocabulary to decide against. One read-only probe produced 55 topics with counts, mapped onto the platform's published policy names, and the blocker became a table to approve or amend. The review's job is to turn an open question into a decision someone can actually take.

Two things to ask of the dry run itself. **A result that is uniform across every entity usually means the probe is broken, not the portfolio** — a run that 404s on all 31 accounts is a bad URL, and a sweep that fails every page identically is a bad pattern. And **count what currently raises**: a check that would raise nothing today is not necessarily wrong, but it means its detection has never been observed, which turns the detection test into a launch gate rather than a formality.

## Step 3: Score the seven review areas

Rate each area **Pass**, **Should fix** or **Must fix**. The area takes the rating of its worst finding.

### How Argos works (apply these rules)

- **Each run is a snapshot.** An issue opens when a run finds the problem and closes on the next successful run that doesn't find it. Do not raise findings about repeat alerts, deduplication or open/close cycling.
- **Severity is live.** The check defines a severity rule, and Argos evaluates it fresh, per issue, on every run. A rule with several tiers (critical, high, medium, low) is normal and expected, because severity depends on what the run finds. Do not raise a finding because a check uses more than one level. Critical is for real, active harm, such as a site outage or a suspended account.
- **The next step is one fixed text, the same on every issue.** It can name more than one action, and it can be contingent: "Raise the daily budget, or reduce the COS target" is the Issue Data Structure's own example. Contingent next steps are not a finding. Only different *detection logic* makes two symptoms separate checks.
- **No person can close an issue.** Only a successful run closes it.

### 1. Clarity

Do the name, check key, purpose, grain, measures and example output all describe what the logic actually tests?

Red flags:

- The title promises more than the logic does. Example: "Site Times Out Under Load" when the check sends one request to the homepage.
- The title names something the platform doesn't expose. Example: "Policy Warning" when the API has no warnings.
- One check covers two problems that need different detection logic. Example: crawl errors mixed into a policy violation check. Recommend a split. Different fixes alone are not a reason to split; a contingent next step covers them.

**Does the stated grain survive the fingerprint?** The Issue Data Structure hashes `website_id`, so every issue has to belong to one website. Ask four things:

- Does the fingerprint include `check_key`? Without it, two checks that share an entity collide on one primary key. Three Paid Search checks use an account as their entity.
- If the entity is an account, an ad or an asset, which `website_id` does it pin? A shared account spans websites. One runs two, another runs six.
- Is the pin recomputed every run, or set when the issue opens and held? Recomputing moves the pin when a website is offboarded, which closes the issue and opens a new one with the history lost.
- Does the grain match the fix? One issue per website is right when each website is fixed separately. One issue per account is right when one fix repairs them all. Say which, and why.

**Does the rule define its terms for every entity type it reads?** A check that spans more than one surface needs every definition stated per surface, or it silently applies to the first one only.

> "Look at live items only: the ad, its ad group and its campaign all ENABLED." The same check also read Performance Max assets, which have no ad group, and account-level assets, which have no campaign. Two of its three surfaces had no live filter at all.

Take each term the rule leans on — live, enabled, removed, the identifier, the parent, the owning website — and ask what it means for each entity type. Where the platform gives no equivalent, that is a finding, not an omission to paper over.

### 2. Clear result

Can the stated data source produce every input and measure? Does every possible response have a defined outcome: pass, flag, or unable to evaluate?

Red flags:

- Measures or severity inputs that the data can't supply. Example: templates affected, when only one URL is tested.
- Example output the check could never produce.
- Status codes, enum values or statuses with no stated outcome. Example: a redirect list with 301/302 but not 307/308.
- Matching against a text string where the library may return an enum or a number. Ask for the library's enum constant, and for this to be settled before development starts.
- A measure that decays while the problem remains. Example: 30-day conversions on a grouping that stopped serving. Suggest measuring the window before the issue was first seen.
- Open decisions that change who gets flagged. Example: whether paused items count.
- A query filtered to the healthy values. An unexpected status then comes back as no rows, which reads as "nothing to see" rather than "we could not tell". Ask for every value to be read and judged.
- A measure that is not always available, with only one title form. If a count can be missing, the page needs a title for that case too.
- A measure documented "always 1 or more" that has a raise path where it is absent. Check the claim against *every* row of the flagging table, not the main one. One page suppressed the zero case correctly and still raised without the measure when its metrics query failed.

**"It isn't published" is a claim, not a fact. Check the contract.** A page that says a value set is unknowable, a field is unexposed, or a list has to be guessed from observation is making an assertion, and it is the assertion most likely to be wrong — because nobody tests it. Three on one review, each of which had been accepted for weeks:

- *"No typed enum anywhere, so these cannot be settled by reading a library."* The SOAP service published both enums in its own WSDL. The check had been built against 2 of 9 values on one field and 3 of 6 on another.
- *"The values have to be confirmed against a live account."* The platform documented them in prose, verbatim, and the legacy spec had been right all along.
- *"Google does not publish the list, so it has to be built from observed values."* Google publishes it in two named tiers, 25 policies, with different enforcement for each. That one sentence had sent the entire rule down a guesswork route.

Before accepting any of it, look for: the service's own WSDL or discovery document, the installed library's field and enum definitions, and the platform's reference docs. These beat observation, because a probe only shows the values your portfolio happens to carry today. Quote the source on the page.

**Name the resource that actually carries the field.** A check can read a real field off an object that does not have it. `customer_asset` exposes no policy data at all; the policy lives on `asset`. Check the field against the library's own list for that resource, not against the resource whose name fits the sentence.

**Will the API answer at all, for the entity in the bad state?** This is a different question from "can the source produce the measure", and it decides whether the check works.

A suspended, cancelled or deleted entity often cannot be queried directly. Google refuses GAQL sent to a customer that is not enabled: the library carries `AuthorizationError.CUSTOMER_NOT_ENABLED` for it. A check that reads `customer.status` from the account would log failed runs forever and never raise an issue. The status has to come from the parent, through `customer_client` on the manager account.

Ask the author:

- Which call returns this state for an entity that is already in it?
- Has it been run against a real one, or only against a healthy account?

Then check the pre-launch test. **A test that is allowed to manufacture its own condition cannot fail.** Two forms, both common:

- "Find an account reporting CANCELED, **or force the value in a test**." The escape hatch proves the branch and never touches an entity that refuses the query.
- "Find a disapproved ad with no impressions in the window, **or set the window so it has none**." The escape hatch constructs the input instead of meeting it, and proves nothing about whether the case occurs at all.

Require the production path on a real instance. If none exists in the portfolio, that is recorded on the page and the test becomes a launch gate. Forcing a *failure* — making a query error to prove a `failed` run cannot close an issue — is legitimate; forcing a *value* is not.

### 3. False positives

Can the check tell a real problem apart from a brief glitch, a harmless condition, or a failure in our own tools?

Red flags:

- A single failed request opens an issue. Suggest a retry within the same run.
- Argos-side failures look the same as client-side problems. Require a real `failed` run status, or a control request.
- Responses that mean "we were blocked" (403, 429) are treated as pass or fail. They should be "unable to evaluate" and logged as skipped.
- Broad categories that sweep in harmless cases. Example: every PROHIBITED policy entry, including editorial disapprovals. Ask for a fixed list of qualifying values.
- Conditions flagged "so they can be confirmed as intentional." No one can confirm them, so they alert on every run. Tighten the condition or exclude it.
- Products or items in a temporary state, such as awaiting review.

### 4. Known exceptions

Are acceptable, expected states listed, with a way to keep them from alerting on every run?

Look for: password-protected or pre-launch sites, planned maintenance, seasonal or intentionally empty items, long-paused items, and restricted products the client accepts. The page should name the mechanism for each (a mute, a platform label convention, removal guidance), who can set it, and whether it expires.

Three checks on the mechanism itself. Each one has failed on a real page.

**Does it exist?** A page can name a mechanism nobody built. "We will turn this check off for them" assumes a per-check off switch. There is no mute in V2. Read the page's own words back and ask what in the product does that today.

**Does it let the issue close?** This is the one most often missed. Apply the exception to its most common case and ask what closes the issue. If the entity can never return to healthy, using the exception strands a permanent row on the board.

> A client closes their Google Ads account on purpose. The exception is to set an end date, which drops the account out of the run scope. But a closed account never reports ENABLED, so the issue can never close. Every use of the exception leaves a critical row forever.

The fix is a grace period: the entity stays in scope for a few days after it is excluded, records one `success` run with `issues_found` 0, and that run closes the issue.

**Then check the query, not the paragraph.** A grace period described in prose and absent from the scope query is worse than no grace period, because it reads as solved. Find the scope query in the calculation steps and confirm the window is in it. Two pages described a 7-day grace period above a query that still read `end_date IS NULL`, which drops the entity the day it is excluded and strands the issue exactly as before.

**Does the data support the rule?** Check what actually writes the field. A grace period worded as "ended in the last 7 days" needs to know *when* someone set the value. If the writer stores only a date, and reinserts every row on each save, nothing records that. The window can then only read the date itself, so a backdated value skips it entirely. Read the writing code before accepting the mechanism.

### 5. Frequency

Is the schedule stated, with a reason that fits how fast the harm happens and how often the data changes? Is `stale_after` set?

- A blank schedule is a Must fix, even while the system-wide scheduling decision is open. The author should state the frequency this check needs and label it "Proposed, pending the system-wide scheduling decision."
- Rough guide: outages need minutes, feed and policy changes need daily, and slow drift can be weekly.

### 6. Messaging

Does the title say what is wrong, where, and how big? Does the one fixed next step fit every issue the check can raise? Does the payload give the specialist enough to act without opening another tool?

A next step with several contingent actions is fine, and often the right answer. When it has branches ("If the card was declined, update payment; if the account is under review, wait for the platform"), the one thing to confirm is that the payload or title carries the fact the specialist uses to pick a branch. That is a payload question, not a reason to split the check or rewrite the next step.

Red flags: a next step that points at the wrong cause, a next step missing an action the resolution steps rely on (such as removal), and no link or identifier to find the item.

**Put the primary measure at zero and read the title and next step again.** If either becomes false, the check needs a rule for that case.

> "0 campaigns stopped" above a next step saying every campaign has stopped. Google cancels long-idle accounts, so this is the common case, not a corner.

> "was serving 0 impressions a month", at high severity, on an ad that was disapproved before it ever ran.

Usually the answer is not to raise at all below 1, and to say so in the flagging table. Then the measure can be documented as "always 1 or more".

**Follow the next step, then ask whether the issue stays closed.** The next step is advice, so act on it on paper and run the rule again on the result. A check whose advice lands the entity exactly on its own threshold will reopen on the next wobble, and a check that re-raises after you did what it asked is one people stop reading.

> The rule raised at a budget-to-spend ratio above 5, and the payload's suggested budget was five times spend. Taking the advice exactly put the campaign at 5.0, one week of normal movement from being flagged again. Moving the suggestion to three times spend left a 40% margin, and happened to cut the number of issues worth under $10 a day from 11 to 2.

Ask for the number the advice produces, not just the number that triggers. Where they are the same figure, the check needs headroom between them, and the pre-launch test should watch an entity over several runs rather than one.

**A claim about your own repo is still a claim.** The rule in Area 2 — "it isn't published" is an assertion — applies to sentences about the codebase just as much as sentences about a vendor. "The old field names appear throughout older GAQL in this repo" turned out to be one comment in one sibling alert, and that comment held a detail the new check needed: the API returns `2037-12-30`, not null, for "no end date". Grep before you characterise, and read what the grep finds.

**Check every claim in the title *and in the fixed next step* against what the check can actually know.** Both are claims, and the next step is the one that gets missed, because it is written once at the top of the page and never reread. Three pages in a row asserted something the data could not guarantee: "hold placed 6 days ago" when the API carries no hold date, "every campaign has stopped" when the count was unreadable, and "the deadline is fixed" when the deadline can be absent. Two ways it goes wrong:

- It states a figure the platform does not expose. "Hold placed 6 days ago", when the API carries no hold date and the measure counts days since *we* first saw it. Say seen, or first seen.
- It states a figure this run could not read. If a count can be unavailable, the title needs a second form without it.

A derived figure in the title that is not a measure should say where it comes from.

And count anything the page counts. "Four title forms" above three definitions, "three detection paths" above two rows: cheap to check, and a sign the section was edited after the sentence introducing it.

### 7. Severity level

Is the severity rule stated as real thresholds? Does each tier fit the business impact? Is Severity marked "Live" in the Check Properties table?

Multiple tiers are expected. Severity is evaluated per issue on every run, and an issue can move between levels while it stays open (`prev_severity` records the change). Do not recommend collapsing tiers into one level, and do not recommend a split because a check has more than one level. A split is worth raising only when the tiers come from different detection logic, and even then name its cost: two checks mean two fingerprints, and an entity moving from the first to the second closes one issue and opens another, resetting the day count exactly when the problem has run longest. One check with tiers keeps the history intact.

What to check instead:

- **Every flagged condition maps to a tier.** Walk each row of the flagging table and confirm it lands on exactly one level. Gaps and overlaps between thresholds are findings.
- **Each threshold can be computed from the data the run has.** That includes a `partial` run, if the missing data feeds the rule. The page should say which level a partial run writes.
- **Thresholds scale where they should.** Counts that grow with the account or store (pages, products, campaigns) should be relative to the total, per the template's Severity Rule. Counts that do not scale, like distinct templates, can stay absolute.
- **Critical is reserved for real, active harm.** Data-trust and reporting-accuracy problems cap at High, however large.
- **A windowed severity measure has a stated behavior once the problem outlasts the window.** Otherwise severity decays while the problem stays.
- **The example output shows more than one level**, and each example's values actually land on the level it shows.

Check the primary measure's value on the run that opens the issue. If it is 0 on day one, every new issue sorts to the bottom of the board. A day count should write 1.

## Step 4: Write the review

Use this structure, in this order.

```
## Review: {Check title}

**Verdict: {verdict}.** There are X must-fix items, Y should-fix items and Z notes. {Two or three sentences on overall quality and the main gaps.}

**What it does:** {Plain-language summary from Step 2.}

**Why it matters:** {The end-user problem in one or two sentences.}

| Area | Result |
|---|---|
| 1. Clarity | Pass / Should fix / Must fix |
| ... all seven ... |

### 1. Clarity
{Findings, or "Pass." plus one sentence on why.}
... areas 2 through 7 ...

### Notes
{Minor wording, housekeeping, open approvals, coverage limits, and launch gates such as unrun pre-launch tests.}
```

Write each finding in this format:

```
**{Area number}{letter}. {Short name} ({Must fix / Should fix})**
- **Now:** what the page says today, quoted where possible.
- **Problem:** why it will not work as intended.
- **Change to:** the specific edit or decision, with proposed wording, values or names.
```

**Ratings**

- **Must fix:** blocks the build. The check would give wrong, uncomputable or misleading results.
- **Should fix:** resolve before launch. The check works, but it is harder to act on or maintain.
- **Note:** minor wording, housekeeping or known limits.

**Verdicts**

- **Ready to build:** no Must fix items.
- **Close to ready:** Must fix items are contained edits that don't change the check's purpose.
- **Needs refinement:** Must fix items change the logic, measures, scope or severity.
- **Rethink:** the purpose is unclear, or the data can't support the check.

If the check is already approved or built (for example, a PR is linked), say that each Must fix item means a code change, not only a page edit.

## Step 5: After the fixes are applied

Re-running the review is in Author mode for a reason. Three things go wrong after a fix, and none of them is visible from the section that was fixed.

**A changed rule does not propagate.** When a Must fix item replaces the detection rule, the rest of the page still states the old one. One page kept the old rule in fifteen places after its logic was rewritten: the flagging table, the severity condition, `primary_measure_key`, the measures, the example output, the exclusions, the closure condition and four pre-launch tests. Each read as a flat contradiction of the calculation steps three screens above.

After any change to the rule, re-read these in order and check each against the new logic:

- **The Check Properties table**, especially the Severity cell and the fixed Next action. Both restate the rule, both sit above the calculation steps, and both get read least. One page's Severity cell still cited "the three-ad-group threshold" three rounds after the threshold was removed, and its fixed next action still told the specialist to fix "the disapproved ads or crawl block" after assets were added and crawl blocks were moved to another check.
- Purpose and desired outcome
- Data Required: does the field list cover every surface the new rule reads?
- Flagging Logic and Severity Rule
- Exclusions, including anything marked "deliberately included"
- `primary_measure_key`, Measures written, Example output and the rationale example
- Run Recording outcomes
- Verification, Pre-launch Validation, Resolution steps
- Open Questions the change has already settled
- **Edge-case resolutions.** They are written early, rarely revisited, and state the rule as it was. One said "the grain is the ad, so nothing is attributed by website" on a page whose fingerprint section pins every ad to a website.

**A solved problem does not propagate either.** The same blindness runs the other way: when a fix removes a limitation, every place that recorded the limitation still describes it. Adding a grace period so offboarding closes the issue left one page saying, in its Verification section and again in its Open Questions, that an offboarded account strands its issue in stale for good. Both outlived the fix by several passes. After solving something, search for the *old statement of the problem*, not for the fix.

**One mistake is usually on several pages.** Checks in a family are written from each other. A fault found on one is worth searching for on the rest. On a five-page review, a search after the per-page passes found the same non-existent off switch on four pages, and the same unusable status field on three more. Search the sibling pages for the exact wording of each finding before calling the round finished.

**Recompute every number the fix touched.** A changed definition silently invalidates every figure derived from the old one, and those figures are scattered: the summary table, the measures, the example output, the edge cases, the pre-launch pass conditions. After changing a measure's definition, recompute each stated value from the source data rather than carrying it across. One pass changed a measure from "budget minus the rounded suggestion" to "budget minus five times spend" and left four numbers behind, including the measure's own stated floor. A short script that re-derives each published figure from the probe output catches all of them at once, and is worth writing when a page carries more than a handful.

**Check that the evidence which motivated the rule survives the rule.** A rewrite is usually argued from one or two real cases. After the new rule is written, run it against those cases: one of them often no longer qualifies, and nobody notices because the page was edited forward from the conclusion. On one check, a rewrite justified by two accounts kept the first and dropped the second — the second's policy topic was not on the new list, so the rewritten rule would miss exactly the case that prompted it. The rewrite was still right, for other reasons, but the page had to say so instead of citing evidence that no longer held. Name the surviving case, name the lost one, and say what the rule now rests on.

**A handoff needs both ends.** When a page says another check covers something — "that check owns this case", "out of scope, it belongs to X" — open X and confirm two things: that it actually covers it, and that it knows. A handoff written on one side only is how coverage holes form, because each page looks complete on its own.

> One check split a four-path legacy alert and sent two paths to a sibling, reasonably: they were the account being off rather than a payment problem. The sibling is fixed to one platform and cannot read the other's account status at all. Its own page said only "Microsoft Ads is not covered, carried over from the legacy spec" — it had never been told it was now responsible for two more paths. Nothing reported a suspended account on that platform, and both pages read as finished.

Search the family for the phrases that hand work away, then read the receiving page for the matching sentence. If it is not there, the work is not covered — write it on both sides, or say plainly that it is covered by neither.

**Cross-page claims go stale.** A page that says "same hole as the other checks" or "that check does not need a second tier" is asserting something about a document that has since moved. Check the claim against the page it names.

**A search for your own intended wording is not a review.** Confirming that the text you wrote is present passes by construction. Search for what should be *absent* — the old rule, the old name, the old limitation — and re-read the whole section cold, against the logic, as if someone else wrote it.

When sweeping for a stale name, sweep for the idea in several forms. A search for `policy-pattern` missed "the policy pattern" and "the policy check" on a page that carried both. And when a sweep reports every page failing identically, suspect the sweep: one of mine matched nothing on all five because `[^.]*` stopped at the dot in `ga.start_date`.

Read what a sweep flags before you fix it. A pattern loose enough to catch the stale wording will also catch the true statement that replaced it — "the *parse* is the part this page is least sure of" was correct and nearly got edited away because it matched a search for "least sure of".

## Writing style

- Aim for a Flesch Reading Ease score of 65 to 70. Use sentences of about 12 to 18 words and plain words. Keep exact technical terms (field names, status codes, check keys) in code format.
- Every "Change to" must say what to do, not just what is wrong. Give proposed wording, values, names or a clear decision to make.
- Credit what the page does well in the verdict paragraph and in Pass areas. Keep it brief.
- Quote the page when citing it. Don't invent facts about the platform. If a finding depends on unconfirmed API behavior, say so and turn it into a pre-launch test.
- Don't raise findings about repeat alerting, about a check using more than one severity level, or about a next step with several contingent actions (see "How Argos works").

## Author mode

When the user says they wrote the check, or asks for help fixing it:

1. Produce the review as above.
2. Offer to draft replacement text for each Must fix section, in the Check Template v2 structure, ready to paste into the page.
3. After they update the page, offer to run the review again. Use Step 5: the second pass is where the contradictions a fix leaves behind show up.

## After the review

Offer to post the review as a comment on the check's Confluence page. Only post if the user says yes.

## Confluence tools (Atlassian MCP)

**Site and cloudId.** Check pages live at `https://statbid.atlassian.net` in StatBid HQ (key `sb`). Every call needs a top-level `cloudId`. Call `getAccessibleAtlassianResources` once per session and reuse the cloudId it returns (StatBid's is `e9457c47-3381-4d23-9000-740a4b396346`).

**Two kinds of calls.** `getConfluenceContent` and `searchConfluence` are direct tools, called by name. `createConfluenceComment` is an operation: run it through `executeWrite` with `name`, a top-level `cloudId`, and parameters inside `inputs`. If it is rejected, run `discover` ("create a comment on a confluence page") and use the name and inputs it returns. Never invent an operation name.

| Purpose | Call |
|---|---|
| Read a check page or a standard page | `getConfluenceContent` with `content_url: "<page link>"`, `detail: "full"`, `content_format: "markdown"` |
| Find sibling checks in the family | `searchConfluence` with `cql: 'type = page AND space = "sb" AND ancestor = <family parent page id>'`, or `cql: 'type = page AND space = "sb" AND title ~ "<family term>"'`. Get the parent ID with `getConfluenceContent` and `detail: "outline"`, or ask the user. |
| Sweep siblings for a phrase (Step 5) | `searchConfluence` with `cql: 'type = page AND space = "sb" AND text ~ "\"<exact phrase>\""'`, then read each hit. Search matches words, not exact strings, so confirm every hit by reading the page. |
| Post the review (only after the user says yes) | `executeWrite` → `createConfluenceComment`, inputs `{"contentId": "<check page id>", "commentType": "footer", "body": {"format": "markdown", "value": "<review>"}}` |

Example: `executeWrite({ name: "createConfluenceComment", cloudId: "<cloudId>", inputs: { "contentId": "<check page id>", "commentType": "footer", "body": { "format": "markdown", "value": "<review>" } } })`.

**Comment length.** A comment body is capped at 4,096 characters, and a full review is usually longer. Post the verdict and the Must fix list as the top-level comment. Then post the remaining sections as replies to it: `inputs: {"parentCommentId": "<id of the top-level comment>", "body": {"format": "markdown", "value": "<next section>"}}`, keeping each under 4,096 characters. Show the user how you'll split it before posting.

The review never edits the check page itself. Changes to the page are the author's job, or go through confluence-writer.