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

**When a check has a platform twin, diff the two rules field by field.** Required values, thresholds, scope queries, qualifier lists, severity, grain — put them side by side. Differences between twins are almost never deliberate, and each one is either a bug or a decision nobody wrote down. Write the twin's page next to its sibling rather than months apart, because the comparison is most of the value.

> Two checks tested the same two standard lists on two platforms. The Microsoft rule accepted a second spelling the Google rule did not — measured, no account on either platform used it, so the divergence cost nothing and bought nothing: it was an inconsistency between two files, not a choice. The Microsoft scope query selected from the Microsoft account table but joined the Google one and filtered on the *Google* row's dates, so four accounts were in scope whose Microsoft engagement had ended, and two of them raised issues — 40% of the check's output was about accounts nobody was running.

The comparison also pays off in the other direction: **a client failing the same check on both platforms is evidence about the rule.** Where the two platforms' settings are maintained separately, a convention that had merely drifted would be expected to drift on one side. The same client missing the same thing in both places is more consistent with a real gap, and that is often the best evidence either page can get.

**An unmeasured half is a finding you have not made yet.** When a check reads two platforms, two surfaces or two sources and the dry run covers one, do not record the other as a launch gate and move on. Measure it. The second half is exactly where the asymmetries live, and they are invisible from the measured side: one platform gets a data adjustment the other does not, one query joins a table the other does not, one path strips a prefix the other leaves on.

> One dual-platform check had a full, working Microsoft implementation that had simply never been run. Probing it took one script and changed the page's main conclusion: Microsoft raised **more** issues than Google, and **every one** scored critical — because the conversion-lag adjustment that grosses up revenue exists only in the Google path. Two of its ratios read 10x and 15x target, which are not credible numbers. The same probe found the Microsoft account query missing a join the Google one has, leaving 8 of its 30 rows pointing at websites that do not exist. Neither fault was visible from the Google side, and neither would have been found by reading.

If the second half genuinely has no implementation, that is a different statement — say *that*, and say it is a spec gap rather than an unrun test. The gate is only legitimate when there is nothing to run.

**A performance report cannot answer a structure question.** One check needed every campaign's labels and asked a *performance* report for them, over a one-day window. A performance report returns only entities with activity in the window, so the call answers "what served yesterday", not "how is this account configured". On the largest account that is 22 campaigns out of 7,454.

The cost is not theoretical: the only two real findings in the business were on paused campaigns, so even with the request fixed the report returns neither. Where the platform has both, a structure check reads the **entity** API &mdash; it returns everything with its status, and status is usually what the rule needs anyway. Expect that to cost calls: the entity route here is 75 batched requests on one account against the report's single request, which is what weekly cadence buys.

**Count what the rule counts, not what the source returns.** A tally of raw matches is not a dry run; the check's own filters have to be applied before the number means anything. One policy check matched 371 policy entries across the portfolio. Applied to live structure — the ad, its ad group and its campaign all enabled, and the equivalent per surface — it raised **3**. Two orders of magnitude, and the smaller number is the real one. If the page claims a volume, ask which of the two it is.

**Check a shared transformation against every handler that uses it, not one.** Five checks read the same conversion-lag table and all five *multiply* revenue by the factor. My probe divided. The rule, the thresholds and the funnel were replicated perfectly, so the run looked right and its headline numbers &mdash; CPC, percentage change, z-score, click counts &mdash; were right, because those come from cost and clicks alone. Everything downstream of revenue was wrong, including the cost-of-sale ratio and therefore the severity on the one example, which reached a published page.

It surfaced only when the next check in the family was read and its lag code looked different from what I had written. **Grep the transformation across every handler before trusting your copy of it** &mdash; one line, and it is the difference between a measured page and a confident wrong one. And when it does go wrong, separate the figures that depend on the mistake from the ones that do not: most of that page stood, and saying precisely which part did not is more useful than retracting all of it.

**Your probe must replicate the handler's data preparation, not just its thresholds.** A probe that copies the rule but not the steps before it will be confidently wrong, and the number it produces is often dramatic enough to be believed. One probe reported a check was 96% inert — 106 of 110 candidates silently discarded — because it looked campaign labels up against the target table as they came from the API. The handler first keeps only the `reporting_` labels and strips that prefix. With the preparation replicated, the real figure was 11%, and the gate actually doing the work was a different one entirely. The page would have been written around a fault that did not exist.

Before trusting a dry run, read the handler's fetch layer as well as its detection layer, and list what it does to the data on the way through: fields filtered, prefixes stripped, nulls dropped, rows aggregated, values mapped. Then check your probe does each one. The rule is where the thresholds live; the preparation is where the meaning lives. And treat an extreme result the way you treat a uniform one — as a reason to suspect the probe first.

**Take the tiers from the states the check already separates.** When a severity rule has to be written, the flagging table usually contains it already. A check that distinguishes "confirmed stopped" from "could not read the count", or `stage = paused` from `stage = hold`, has handed you two levels and a reason for each. Writing them up costs nothing and invents nothing.

> Across six account-health checks every tier came from a state already in the page: a campaign count that was or was not readable, a billing stage already computed and already in the payload, a conversion value the run already reads, a deadline already measured. Only one number appeared anywhere, and it was lifted from the legacy alert's own thresholds rather than chosen.

The order matters. Look for a state first, then a count, then a flag the run computes, and only then reach for a number. A rule built on a state is one nobody has to defend later.

**Measure the measure before you design around it.** A page often proposes a derived classification — total versus partial, real versus cosmetic, intentional versus accidental — and a measure that will confirm it. That pairing is a hypothesis, and it is cheap to test against the portfolio before the page is written around it. Test it.

> One check reported keywords "blocked" by a negative. The draft classified each conflict as a total or partial block from the two match types, and proposed 30-day impressions to confirm it: a totally blocked keyword serves nothing. Measured per criterion, **5 of the 10 "total" blocks were still serving** and 2 of the 9 "partial" ones had no traffic at all. The classification predicted nothing. The measure was still the right primary measure, for a different reason — it ranks what is at stake — but the page had to say so instead of claiming a proof it did not have.

When the test fails, the finding is better than the design was: it tells the reviewer something about the platform that no amount of reading the handler would have. Rewrite the page around the measurement, say plainly that the earlier reading was tested and did not hold, and turn the surviving explanation into a launch gate rather than a claim.

**Measure a suspect heuristic in both directions &mdash; what it wrongly lets in, and what it wrongly keeps out.** A check derived each client's brand token as the longest word in the website name, which produces `research` for Outdoor Research, `swimming` for RoyalSwimmingPools and `sport` for MojoMotoSport. That looks certain to raise false positives, and it cannot: the token only decides which brand-campaign keywords are kept, and matching is then done on the whole phrase, so a generic token cannot manufacture a generic match. Every term it matched across the portfolio was a real brand term.

The damage was entirely in the direction nobody was looking. Re-running detection with the filter off, one account went from **0 findings to 78**, including $1,258 on a single search term that is the client's own brand. The check could not see its largest real finding. Write the inverse run as a matter of course: same rule, filter disabled, and diff the two sets.

**A precision filter also removes the true positives that look like the noise.** That gate exists for a good reason &mdash; brand campaigns also bid on vendor names and category terms, and an earlier design that ignored this produced a 97% false positive rate. But the terms it drops are brand *misspellings*, *abbreviations* and *second brand names*: `outdoor reserch`, `galie monkey`, `lax monkey`, `taytools`. Those are exactly the terms that leak, because a negative list covering the correct spelling does not cover the misspelling. The filter removes the highest-risk cases first.

So the finding is not "remove the filter" &mdash; the same run shows why it exists, with the suppressed vendor terms right there in the diff. It is that the input is wrong: a heuristic was standing in for a list nobody maintains. Ask what the filter is a proxy *for*, then ask whether that thing could simply be recorded.

**Scope a per-entity measure to the entity, not to its name.** The first version of that impressions probe matched on keyword *text*, which silently merged the exact and phrase criteria sharing one text and attributed both to the flagged one. The number looked plausible and was wrong. Any metric joined by a human-readable label — keyword text, campaign name, label name — needs the id instead, and when a metric contradicts a structural claim, suspect the join before the claim.

**Rule out the boring explanation with a time series.** When a current-state rule disagrees with a historical metric, the dull explanation is that the setting is newer than the window. It is also the easiest to test: pull the metric by day. Traffic that stops partway and stays at zero means the setting is recent; traffic continuing to the last day in the window means the setting is in place and not doing what the rule assumes. One daily series turned "these numbers look odd" into a specific, defensible claim about how the platform behaves.

**A page's byline says who published it, not who owns it — and the byline is fixable.** Where pages are published through a shared API token, every page is attributed to whoever that token belongs to. Three fields are involved and they are not equally fixed: `authorId` (the creator) and each version's author are set by whichever account authenticated and cannot be reassigned, but **`ownerId` is settable through the v2 API and is what the "By ..." byline actually shows**. Pass `ownerId` alongside `title`, `body` and `version` in the PUT and the byline changes.

Check whose credentials you are using before the first publish, and set `ownerId` at creation rather than retrofitting it across fifteen pages. The lesson underneath: before writing a limitation into a page as a fact, check whether the API exposes the field — the first version of this entry asserted the byline could not be corrected, which was wrong, and a one-line look at the page object disproved it.

**Read the question before you answer it &mdash; some are already answered.** Working through a backlog of open questions, the temptation is to measure first and paste second. Two of five "answers" in one pass turned out to be already on the page: one bullet already named the shared account, another already carried its database check and the date. The measurement was not wasted, but the edit would have been noise. Open the bullet, read what it already says, and only write if you are adding something it does not have.

And look for the question that is really a lookup. Two pages asked whether their area was the right one, flagged as needing confirmation. The answer was one read of the module mapping that lists the four areas by name.

**Never copy a value out of your own probe's formatted output.** A probe prints for reading, not for quoting: columns get padded and names get clipped. Two campaign names reached a published page as *[SB] Tier B: Performance Max (Brand Adjacent) (AC)* because the probe that found them printed `name[:50]`. The real campaigns end `- US` and `- CA`, and the truncation surfaced only when a later probe went looking for them by name and found nothing. When a figure or an identifier is going into a document, re-read it from the source rather than from the console. The same applies to enum values: one report request was rejected for `LastThirtyDays` when the contract says `Last30Days` — the lesson below, applied to a value rather than an operation.

**Checking operation names against the contract is not the same as checking the call.** A sweep that matched every SOAP operation name in the codebase against the published WSDLs found one broken handler and cleared the rest. It cleared a handler whose request has been rejected on every account since it was written: the operation is real, and the *request body* is invalid. A performance report was asked for three attribute columns and no measure, and the service answers `NoMeasureSelected`, code 2017, every time. The handler logs the failure, returns an empty array, finds nothing in it, and reports a clean account.

So a name sweep catches one failure mode and misses the other. **Submit the call once against one real account** &mdash; that is the only check that covers both, it takes a minute, and here it turned "19 accounts, no duplicates" into "19 accounts, nothing was ever read". When the fix turns out to be one column, run the corrected call too: the diff between broken and fixed is the finding the page needs.

**Verify the call against the vendor's contract, not against the handler.** A probe written by copying the handler inherits the handler's bugs, and a fault then looks like an answer. One alert's association call returned a SOAP fault for every account; the probe reproduced it faithfully and the natural readings were both wrong — either the API had changed, or every campaign was unconfigured. Fetching the WSDL settled it in one step: the operation the handler asks for is not one of the service's 194 operations and never has been. The real operation took a different element name, in a different namespace.

When a call fails in a way you cannot explain, go to the contract — WSDL, discovery document, published field list — and confirm the operation and every field actually exist. Do it before theorising about the platform, and before writing a page around a number the fault produced. An operation that does not exist is not a regression, so there is no changelog to find and no release that broke it: the only evidence is the contract.

**Before you park a question for a person, look for the answer in the handler and in the spec you have already read.** The existing lesson says a blocker that names people is often missing data. The sharper form: when you write "X has to decide this", list the options first. One of them is often already forbidden by a document you have read, and another is often already implemented in the code — and then there is nothing to decide.

> A check keyed its issues on `{site_id}:{tier_name}`, and its page said the label name was the only identifier available and there was no better key. Both halves were wrong. The handler already ran `SELECT label.id, label.name FROM label` and built `customers/{customer_id}/labels/{label_id}` — a stable identifier, computed, used as a lookup key and then thrown away. The other platform exposed `GetLabelsByIds` in a contract already downloaded for a different question. And the second "decision", whether to split the check per platform, was settled by the Issue Data Structure, which lists per-issue `source_system` among the columns it does not store: one check carries one `source_system`, so a check cannot span two platforms. Two of the three items parked with a named person were facts, not choices. Only the severity bands were really his.

The test is cheap: for each option you are about to hand over, ask whether a spec already rules it out, and grep the handler for the thing you are claiming does not exist.

**When a band really is arbitrary, say so on the page and show what you tried.** Some checks rank money, and no amount of probing settles where the line falls &mdash; that is a decision about what the board surfaces first. Do not disguise it as derived, and do not leave it blank. Write the band, mark it provisional, give the measured spread it has to separate, and name the one question that would settle it.

> Four budget checks needed a dollar cut. Tiering each campaign against its own account's median spend would have matched the scaling rule with no invented figure, so it was measured first: on that portfolio one flagged campaign *was* its account's median, both issues landed on the same level, and the rule separated nothing. The negative result went on the page beside the band, so the next reader can see the alternative was tested rather than overlooked.

One question for a person beats fifteen. If a single principle sets every band in an area, ask for the principle, not for each number.

**An answered question must stop living under "Open Questions".** Answering one in place leaves it in a list headed by a word that is now false, and a reader scanning for what still needs a decision cannot tell the findings from the questions. Across sixteen pages, 21 of 76 bullets under that heading were already findings with a date and a measurement attached. Split the list: a **Settled by measurement** section keeps the reasoning and its evidence, and **Open Questions** then means what it says. Do not force the settled ones into the Edge Cases table &mdash; four fixed columns will not hold the reasoning, and losing the reasoning is worse than the misfiling.

The same applies to counting them. A script that counts bullets under the heading will report no progress however many you answer, because the answer is still a bullet. Count what is *unanswered*.

**A blocker that names people is often missing data, not a missing decision.** When a page says it needs two named people to agree something, ask what they would need in front of them to decide in five minutes — then go and get it. One page sat blocked for weeks on "agree the strike-eligible topic list". Nobody was refusing; nobody had the observed vocabulary to decide against. One read-only probe produced 55 topics with counts, mapped onto the platform's published policy names, and the blocker became a table to approve or amend. The review's job is to turn an open question into a decision someone can actually take.

Two things to ask of the dry run itself. **A result that is uniform across every entity usually means the probe is broken, not the portfolio** — a run that 404s on all 31 accounts is a bad URL, and a sweep that fails every page identically is a bad pattern. And **count what currently raises**: a check that would raise nothing today is not necessarily wrong, but it means its detection has never been observed, which turns the detection test into a launch gate rather than a formality.

## Step 3: Score the seven review areas

Rate each area **Pass**, **Should fix** or **Must fix**. The area takes the rating of its worst finding.

### How Argos works (apply these rules)

- **Each run is a snapshot.** An issue opens when a run finds the problem and closes on the next successful run that doesn't find it. Do not raise findings about repeat alerts, deduplication or open/close cycling.
- **Severity is live.** The check defines a severity rule, and Argos evaluates it fresh, per issue, on every run. A rule with several tiers (critical, high, medium, low) is normal and expected, because severity depends on what the run finds. Do not raise a finding because a check uses more than one level. Critical is for real, active harm, such as a site outage or a suspended account.
- **The next step is one fixed text, the same on every issue.** It can name more than one action, and it can be contingent: "Raise the daily budget, or reduce the COS target" is the Issue Data Structure's own example. Contingent next steps are not a finding. Only different *detection logic* makes two symptoms separate checks.
- **No person can close an issue.** Only a successful run closes it.
- **The Check Properties table holds a value, not a narrative.** The Check Template says it outright: "The rest of the page elaborates on these six; it doesn't replace them." Module is "Paid Search", Grain is "One issue per campaign", Severity is the level or the rule. Any sentence explaining *why* belongs under the table, not in the cell. **Next action is the exception** — the template defines it as the instruction text shown on every issue, so a long sentence there is the value; what does not belong is commentary appended after it, such as a note about what the legacy alert did instead. One review found 44 of 96 cells carrying narrative, the worst a 313-character Severity cell.

**Conformance with the Issue Data Structure.** These are contract requirements, not preferences, and a page that misses them cannot be built as written. Check each one:

- **`entity_id` is the platform identifier, never a name.** A resource name like `customers/X/campaigns/Y` is correct, because it survives a rename; a label or a campaign name is not. The spec is explicit: if Argos keys on a name, a rename closes the issue and opens a new one, and the history is wrong.
- **The title includes the size.** "This campaign has no negative keyword list" is missing it; "… and spent $3,785 over the last 30 days" is not.
- **`rationale` is defined**, with the values for that issue in it. It is a required column and it is the first thing dropped when a page is written quickly — six of one set of fifteen had no rationale at all, and they were the six written last.
- **Severity values are `critical`, `high`, `medium`, `low`.** Nothing else. Legacy tier names like `elevated` or `monitor` are remapped, not carried across.
- **A `partial` run outcome is defined**, including when the honest answer is that a partial cannot occur on this path, and why. A partial run can open and update an issue; it can never close one.
- **Per-issue `source_system` is not stored.** The spec lists it under the columns it does not include. A check covering two platforms under one check_key collides with this, and the clean answer is usually two checks.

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

**Ask what the check reports when its data call fails.** Trace the failure path to the message a person actually sees, and check that it cannot be mistaken for a clean result. The dangerous shape is a handler that catches per-entity errors, continues, finds no issues because nothing was evaluated, and reports "none found" — a failure that announces itself as an all-clear. One alert did exactly that on every run: its association call was invalid, every account recorded an error, and the run completed with `success: true` and `issuesFound: 0`. The errors were in the run summary, so the evidence existed, but nothing in the headline, the status or the Slack message distinguished "everything is fine" from "nothing was checked". It had never produced an issue and nobody knew.

**Check the run scope before raising this on a check page.** The V2 run model usually prevents it already: where the page records *one run row per account*, a failing account's own row is `failed`, a failed run cannot close anything, and no amount of failure elsewhere turns into an all-clear. That is exactly why this is a legacy-alert defect rather than a check-page defect — the alert has a single global `issues.length === 0` test and no per-account rows, so one broken call silently speaks for the whole portfolio.

Swept across fourteen pages, this lesson produced one real finding — on the check whose handler was actually broken — and zero page edits, because thirteen of the fourteen already recorded a per-account run row and the fourteenth spelled out "every surface query failed → `failed` → cannot close". Raise it where the run row is coarser than the thing that can fail, and in the Implementation Specification where a live handler has the fault. Do not add the sentence to pages whose run scope already answers it.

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

**The primary measure has to exist on every source the check reads.** One check pulled search terms from two places: the search terms report, which carries cost, and the Performance Max insight resource, which reports conversions and impressions but **never cost**. Its alert led with total spend. One account's entire finding came from Performance Max, so it read **$0 of spend alongside $7,059 of conversion value** &mdash; the issue looked free and was not.

Two things follow. A measure missing on one source cannot be the primary one, because the board will sort real issues to the bottom. And the measure that survives is often the one the page's own purpose section already names: here, misattributed revenue, which was 43&times; the spend on the largest account. Check the purpose paragraph against `primary_measure_key` &mdash; when they disagree, the purpose is usually right.

**For a presence check, ask which lifecycle states count as present.** "Does this account have a brand Search campaign?" is not one question. The handler read `WHERE campaign.status != 'REMOVED'`, so a *paused* campaign satisfied the requirement, and the check reported accounts as fully structured while the campaign served nothing. One account passed on 11 paused brand campaigns and 41 paused Performance Max campaigns.

Measure the difference rather than arguing it: requiring ENABLED took the check from 3 issues to 6. Then read the purpose sentence again &mdash; the requirement was that the account *runs* these campaign types, which settles it.

**And an absence only matters on an entity that is active.** Requiring ENABLED replaced one wrong answer with another: 3 of the 6 were dormant accounts, one with zero enabled campaigns and no spend at all. Telling a client they are missing a brand campaign on an account that has not spent anything in a month is the wrong conversation. A structure check needs an activity gate alongside the presence test, and the gate belongs in the run scope as a `skipped` outcome, not in the flagging logic.

**A check that matches names is testing a convention, not a state.** Some rules read a string someone typed — a list name, a label, a campaign name — and infer a fact from it. That is legitimate when no better signal exists, but it has to be said out loud, because three things follow that do not follow for a check reading platform state. A rename raises or closes an issue with nothing actually changing. An object with the right name and the wrong contents passes. And the convention itself can be wrong, or can have drifted, without anyone noticing.

> One check tested whether an account held two standard negative keyword lists, by matching phrases against `shared_set.name`. Six of its seven issues were the same missing list — and several of those accounts held something that looked equivalent under a different name, each marked "Non-Standard". Whether that marking means "this is not the standard list" or "we named it differently" decides whether the check is mostly right or mostly wrong, and only someone who owns the convention can say.


> The sharpest version is a convention with *three* incompatible uses of one word. A brand test keyed on `brand:` missed a live brand campaign named *[SB] Branded Search*, so the obvious fix was to match the word instead of the colon form. Measured, that fix cleared the false positive and created a worse one: thirteen campaigns named *[SB] Tier B: PMax ... (Brand-Included)* are non-brand campaigns that include brand terms, and the looser rule flagged that account &mdash; the largest in the portfolio &mdash; as missing Performance Max entirely. Tightening and loosening each produced a different wrong answer, which is the strongest possible evidence that the convention has to be confirmed by its owner rather than guessed at. Check the structured alternative before giving up: the database here carried a `brand_tier_name` column, populated on 7 of 32 rows and holding reporting labels rather than campaign names. Say that on the page, so the next reader does not go looking.


Measure how much of the classification the names actually carry. One check classified campaigns brand or non-brand from the name *and* the labels joined together. Of 372 campaigns, the labels changed the answer on 11 &mdash; and ten of those are named like brand campaigns and kept out of the brand-term source only by a `reporting_non-brand` label. Nine belong to the single account producing 46% of the check's findings. A label rename there does not degrade the check; it silently deletes its largest result. Run the classifier twice, once on names alone and once on names plus labels, and report the rows where they disagree.

When you find one, require three things: the page states that the rule reads names and never contents; the payload carries **every** observed name on the entity, so a reader can tell "absent" from "named differently"; and confirming the convention with its owner is a launch gate, not a note. Then measure the vocabulary — the distinct values actually in use are usually more varied than the rule assumes, and that number belongs on the page.

**To measure whether a guard does anything, evaluate it over every input, not only the ones that reached the decision.** A counter placed inside the branch it is meant to measure will report zero. One probe asked "how often does a disqualifying word block a match?" but only counted when the required list was *also* missing — and reported that the rule never fires. Evaluated over every name in the portfolio, 17 of the 79 candidates were disqualified. The rule was doing substantial work; it simply never changed an outcome, which is a different and much more useful statement.

**An intermittent error is a deprecation until you prove otherwise.** One account in a sweep came back with an error nobody had seen, and 27 others answered normally. The natural reading is a quirk of that one account. The message said the API had been sunset on a date six weeks past, and named the GCP project.

Two cheap tests separate the readings, and both are worth running the moment an error mentions a date, a version or a migration. **Retry the failing entity**: if it now succeeds, the failure is not a property of that entity. **Then sample**: 60 calls across 12 entities gave 8.3% HTTP 410, randomly distributed. That is a ramped shutoff, and the share only moves one way. A single observation would have been written up as "one merchant has a permissions problem".

Then find everything else on the same dependency before writing the page. Four alerts used that API on the same project, so the migration is one piece of work and the check cannot launch without it. A deprecation found through one check is almost never scoped to one check.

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

**Before calling a flag impossible to satisfy, measure whether the entity type ever satisfies it.** When a rule fires on a kind of entity that looks like it could not comply — a campaign type that may not support the setting, a surface the platform may not expose — the instinct is to call it a structural false positive. That instinct is a hypothesis, and the portfolio can test it directly: count how many entities of that type do satisfy the rule. One check flagged two Performance Max campaigns for having no negative keyword list, which looked like a rule applied to campaigns that could never have one. Coverage by campaign type settled it — 18 of 20 on that platform and 161 of 161 on the other had a list — so the association is plainly possible and both flags were real. The same measurement would have proved the opposite just as cleanly.
The same test settles the opposite case. A fetch function named `getShoppingAndPMaxCampaigns()` queried `WHERE advertising_channel_type IN ('SHOPPING')`, so the name promised a surface the query excluded &mdash; which reads as a straightforward bug. Counting it first: of 164 Performance Max campaigns, the 4 with no feed were all deliberate, one saying *Asset Only* in its own name. **The exclusion was right and the name was wrong**, so the fix is a rename, not a wider query. Measure before you widen a rule to match its label &mdash; the label is the cheaper thing to change.


Coverage by type is worth reporting either way. A convention kept 99% of the time tells the reviewer the check is sound and will say little; one kept 60% of the time tells them the convention is not real yet, and the check will bury the board.

### 4. Known exceptions

Are acceptable, expected states listed, with a way to keep them from alerting on every run?

Look for: password-protected or pre-launch sites, planned maintenance, seasonal or intentionally empty items, long-paused items, and restricted products the client accepts. The page should name the mechanism for each (a mute, a platform label convention, removal guidance), who can set it, and whether it expires.

Three checks on the mechanism itself. Each one has failed on a real page.

**Does it exist?** A page can name a mechanism nobody built. "We will turn this check off for them" assumes a per-check off switch. There is no mute in V2. Read the page's own words back and ask what in the product does that today.

**Does it let the issue close?** This is the one most often missed. Apply the exception to its most common case and ask what closes the issue. If the entity can never return to healthy, using the exception strands a permanent row on the board.

> A client closes their Google Ads account on purpose. The exception is to set an end date, which drops the account out of the run scope. But a closed account never reports ENABLED, so the issue can never close. Every use of the exception leaves a critical row forever.

The fix is a grace period: the entity stays in scope for a few days after it is excluded, records one `success` run with `issues_found` 0, and that run closes the issue.

**Then check the query, not the paragraph.** A grace period described in prose and absent from the scope query is worse than no grace period, because it reads as solved. Find the scope query in the calculation steps and confirm the window is in it. Two pages described a 7-day grace period above a query that still read `end_date IS NULL`, which drops the entity the day it is excluded and strands the issue exactly as before.

**A documented edge-case resolution can be dead code.** An edge-case table recorded, with a date and a reporter, that a shared account causing duplicate alerts was "Fixed &mdash; handler groups all site_ids under one account before processing". The handler does build that grouping. Nothing reads it: the function still returns one row per website and the loop still processes every row, so the account is evaluated twice on every run, exactly as before.

A resolution is a claim about the code, and it is a claim nobody re-tests, because the table entry reads as history rather than as an assertion. For each row marked fixed, name the variable or query the fix introduced and grep for a second use of it. One assignment and no reads is the signature.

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

**A comment that contradicts its own constant is a defect, and the dry run tells you how big.** Three comments in one detection file documented a significance threshold as 2.0; the line below them used 1.645. The spec agreed with the code, so the constant was right and only the comments were wrong &mdash; which sounds like a tidy-up until you measure it. The whole portfolio produced **one** issue, at z = 1.77. At the documented 2.0 it produces **none**. A developer reading the comments and correcting the constant would silence the check and the run summary would look exactly the same.

So when a comment and the code disagree about a number, run the rule at both values before deciding which is the error. The gap between them is usually small; sometimes it is the entire output.

The same alert carried two more of these. Its route is `/api/jobs/daily-...`, its cron entry is described "Daily", its spec says "Frequency: Daily", and the schedule is `every monday`. Check the schedule against the name, not just against the page.

**A field's declared type and its comment are not evidence of what the API returns.** A row type declared `campaignType: string` carried the comment `// SEARCH | SHOPPING | DISPLAY | etc.`, and the one line that depended on it read `row.campaignType === 'SHOPPING' ? entry.shopping : entry.search`. The client library returns that enum as the **number 4**, so `String(...)` yields `'4'` and the test is never true. The shopping factor is read from the database, mapped, and then never applied to anything &mdash; on one account, all 35 Shopping campaign-days took the Search factor. The declaration, the comment and the variable name all agreed with each other and all three were wrong; only a live response settled it. Print the actual value and its `typeof` before trusting any comparison against an enum.

Two riders. A GAQL *query* string naming `'SHOPPING'` is fine &mdash; that is evaluated server side, so the same page can hold a working query and a broken comparison, which is why this survives review. And when the faulty line is a shared transformation, grep the whole alert tree for it before writing it up: this one sat in four handlers, which makes the finding "a column is dead across the suite" rather than "this check has a bug". The two read very differently to whoever has to schedule the fix.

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
Watch for the rolling baseline that absorbs its own finding. A check comparing the last 7 days against the prior 30 closes an issue when the spike persists long enough to become the baseline: the entity stays permanently worse and the check goes quiet with nothing fixed. That is not the windowed-severity problem above &mdash; it is the *detection* decaying, not the severity. Say so on the page, and ask whether a second check is needed for "this has been worse for a long time".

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

**When a question is about what a field must contain, read the consumer's spec, not the producer's.** A question parked as a judgement call &mdash; *does the title need the account on it?* &mdash; was settled by one read of the dashboard spec, which lists exactly what an issues row shows: title, area, measures, change mark, next action. No client column, no website column. The data spec separately refuses to store the entity's label. Together those two facts make the title the only place a reader can learn whose account it is, and the question stops being a matter of taste. The same read then turned a local question into a nine-page fix: seven pages already named the client in their example titles and nine did not, 21 of 43 titles in all.

The general move: a field's requirements come from whoever reads it. Find that document before you argue from style.

**Build a new page by diffing it against a passing one, not from the generator script.** A new check page was written from the same template as the last one and still failed the audit on its first publish: the house layout keeps `Issue class`, `blocks_trust`, `primary_measure_key` and `stale_after` in a two-column *Check definition* table under "What is the output of the check?", with `Issue identity (fingerprint)` as its own subheading beside it. Putting `Issue class` into the three-column Check Properties table instead left the word "Fixed" sitting where the class name belongs &mdash; which an audit reads as a missing class and a reviewer reads as nonsense. The structure lives in the published pages, not in the script that generated them. Before publishing a new one, pull the corresponding section out of a page that passes and compare it heading by heading.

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
When the same scope fault appears on a third page, it has stopped being a bug. Three Microsoft checks select from the Microsoft account table and then filter on the *Google* row's dates. Each page records it separately and each proposes its own fix. Write it up once as a shared query with one owner, or it will appear on the fourth page too.


**Recompute every number the fix touched.** A changed definition silently invalidates every figure derived from the old one, and those figures are scattered: the summary table, the measures, the example output, the edge cases, the pre-launch pass conditions. After changing a measure's definition, recompute each stated value from the source data rather than carrying it across. One pass changed a measure from "budget minus the rounded suggestion" to "budget minus five times spend" and left four numbers behind, including the measure's own stated floor. A short script that re-derives each published figure from the probe output catches all of them at once, and is worth writing when a page carries more than a handful.

**"Nothing is in that state today" is an answer worth writing down.** A question about which enum values count, or whether a rare condition needs handling, is often settled by finding the condition does not occur at all. One check asked which of several ambiguous payment statuses should raise; all nineteen accounts read the same clean value, none of the ambiguous ones appeared, and the check would raise nothing on the whole portfolio. That does not close the design question, but it changes it from blocking to theoretical, and it tells the reviewer the check has never had a live case to test against.

**A dry run that corrects for immature data cannot be re-measured later.** A check grossed up revenue by a conversion-lag factor keyed to how many days ago each day was. Re-running the same window four days later did not reproduce the result and did not contradict it either: cost and clicks are final once a day closes, so the CPCs, the percentage and the z-score came back identical to the decimal &mdash; but the revenue had since landed, and multiplying matured revenue by a factor that exists to compensate for *un*matured revenue counts the same conversions twice. $13,394 became $19,352, cost of sale read 2.98% instead of a real figure, and the campaign was suppressed by the very gate that had passed it. **The cost of sale in any past run is unrecoverable.** Take the dry run on the day the page is reviewed, date it on the page, and do not try to reconstruct an older one &mdash; reconstructing it produces a confident wrong number rather than an obvious failure.

**Zero issues is a result, not a failed probe.** The instinct on an empty portfolio is to assume the script is broken and go looking for the bug. Print the gate funnel instead &mdash; how many campaigns each gate removed &mdash; and the near misses, the entities blocked by exactly one gate. One check filtered all 199 campaigns: 84 too small, 110 under the percentage threshold, 3 inside their own volatility, 2 below their cost-of-sale floor, and the nearest miss was a 57.6% spike held back by a z-score of 1.54 against a 1.645 threshold. That funnel is better evidence than a populated example, because it shows which gate is actually binding. It also exposed that the same campaign scored 1.77 four days earlier: **the check's output flipped from one issue to none with nothing changing in the account**, which is worth more to the reviewer than either run on its own. When a page's severity table then has no live example, say which rows are empty and why, and resist collapsing the rule to fit one thin sample.

**Replay the whole cycle, not one tick of it.** A check that runs every hour was dry-run once, at 14:06, and flagged nothing across all 31 accounts. That reads like a quiet check and means almost nothing: one run samples a twenty-fourth of the behaviour. Replaying every hour-to-hour transition across a full day found four firings &mdash; and **all four fell between 21:00 and 23:00 in the account's own timezone**. The check had no daypart awareness, so every alert it would have raised was a campaign going quiet for the night rather than a campaign breaking. The same reasoning applies to a weekly check sampled on one day, or a month-to-date projection read on the 2nd. Work out what one full period of the check's own cadence looks like, reconstruct it from history, and bucket the firings by time.

That replay is also what tells you *which* noise a documented threshold removed. This one's 50-impression floor carried a comment claiming it was calibrated over 14 days and suppressed 97.7% of noise, which is true and beside the point: it filtered small groups, not late ones, and a group with 100 impressions at 22:00 clears it comfortably. **A calibration note tells you what someone measured, not what is left.**

**A tier with no live example is a gap in the evidence, not a fault in the rule.** When a two-tier rule produces only one level on today's portfolio, the temptation is to collapse it. Resist that, and write the absence down instead: which row is empty, and why. One check's high row had no Google example because every account was missing exactly one list rather than both; another had a single issue in the whole portfolio, so its table could not show two levels whatever the rule said. Both are honest statements about the data. Collapsing the rule to match a thin sample bakes today's portfolio into the definition.

**Check that the evidence which motivated the rule survives the rule.** A rewrite is usually argued from one or two real cases. After the new rule is written, run it against those cases: one of them often no longer qualifies, and nobody notices because the page was edited forward from the conclusion. On one check, a rewrite justified by two accounts kept the first and dropped the second — the second's policy topic was not on the new list, so the rewritten rule would miss exactly the case that prompted it. The rewrite was still right, for other reasons, but the page had to say so instead of citing evidence that no longer held. Name the surviving case, name the lost one, and say what the rule now rests on.

**A vocabulary that is listed but never defined is one question, not one per page.** Two pages each carried the same open question about whether their issue class was right. Neither could be answered, because the five class names are listed in the data spec and defined nowhere &mdash; not there, not in the template, not in the catalog. The useful output was not two more paragraphs of reasoning but one question to the owner, plus the corpus's working usage counted across all the pages so there is something concrete to confirm or correct. When the same doubt appears on two pages, check whether it is really one missing definition.

The spec sometimes also eliminates options silently. Here it fixes the class per check rather than per issue, so a value that fits only one of a check's three triggering states cannot win &mdash; that is a constraint, not an opinion, and it narrows the question before anyone answers it.

**A sentinel stored in a numeric column will be read as a number.** A cost-of-sale target of `1` does not mean a 100% target; it is the marker for a tier excluded from cost-of-sale reporting, and the tier names say so &mdash; `ExCOS`, `exCOS`, `DemGen`. A check that divides by it compares a 17% cost of sale against "100%", finds it 83% below target, and raises an opportunity every single week. Four of 140 rows carried the sentinel. Whenever a check reads a threshold out of a table, look at the **distribution** of that column before trusting any single value: the outliers are usually flags in disguise, and the tier names next to them will tell you so faster than the schema will.

**A check that emits two opposite flags is two checks, and the data model decides it.** One alert raised `UNDERPERFORMING` when cost of sale ran above target and `OPPORTUNITY` when it ran below, from a single pass over the same campaigns. That is tolerable in a Slack alert and impossible in V2, because `issue_class` is a property of the *check* rather than of the issue: one is an `anomaly`, the other an `opportunity`. The next step differs, the severity scale differs, and a dashboard row would mean two incompatible things. Measuring which branch does the work also reframes the check &mdash; six of seven flags were the opportunity branch, so an alert named for underperformance is in practice an opportunity finder. When a check has two flag types, write each one's issue class and next step side by side; if they differ, the split is forced and is not a matter of taste.

**Two checks on the same entity in the same area may be the same check.** Collision is not the only risk when checks share a grain — duplication is. Before accepting a check as its own thing, write its trigger condition next to each sibling's and ask whether one implies the other. This is algebra, not judgement, and it is often decisive.

> Two budget checks both compared a campaign's daily budget against what it spends. One divided by *average* daily spend and raised above 5x; the other divided by *peak* daily spend and raised above 3x, then added a cost-of-sale condition. Peak is never below average, so the second check's ratio is never the larger one: everything it called Critical was guaranteed to clear the first check's threshold. The dry run confirmed it — the single campaign it raised was already on the other check's list. A third check in the same area turned out to be mutually exclusive with it for the opposite reason: one requires cost of sale below 80% of target, the other above 100%, so no campaign can satisfy both.

Three outcomes are worth stating explicitly on the page, because a reader cannot derive them: **subset** (this check adds nothing the sibling misses — propose merging it in as a measure), **mutually exclusive** (they can never both fire, which is a guarantee worth recording), and **overlapping** (both can fire on one entity — say what the board should show). Then have the dry run compare the flagged sets, so the claim is measured as well as argued.

**When a question asks whether to tighten a loose rule, measure what tightening would newly catch.** "Should this substring match be a word match?" reads like a tidy-up with no consequence. Measured across both platforms it was neither harmless nor symmetric: on one, 19,836 campaigns produced a single hit and it was a real word, so the change is a no-op; on the other, seven campaigns were being excluded by accident, six of them already compliant and the seventh a genuine gap, so tightening raises a new issue and takes the check from two to three. The answer to "should we?" is the list of what changes, on both sides.

And check the premise while you are there. This question warned of a future client called *Cosmetics* being silently exempt. No such campaign existed in either portfolio, and the real exposure was the opposite one nobody had named.

**When the detection returns presentation instead of data, the grain is already lost.** One check's detection function returned `string[]` &mdash; finished Slack lines, emoji and bold markers included &mdash; and the handler stored them as `flags.join(' | ').slice(0, 2000)` against one record per *account*, while every finding inside them was about a *campaign*. Three things follow and all three are invisible until you look at the return type. There is no entity to key an issue to, because the campaign is inside a sentence. There are no measures, because the numbers are prose. And the payload is truncated, so an account with many findings silently loses the tail. Read the detection function's **return type** before its logic: a check that emits formatted text cannot be ported by adjusting thresholds, it has to be rewritten, and that belongs at the top of the page rather than in the implementation notes.

A related tell in the same check: `severity: 'warning'`, a value outside the allowed enum entirely. A legacy severity that is not one of the four permitted values is not a mapping question, it is a sign the field was never modelled.

**A handoff needs both ends.** When a page says another check covers something — "that check owns this case", "out of scope, it belongs to X" — open X and confirm two things: that it actually covers it, and that it knows. A handoff written on one side only is how coverage holes form, because each page looks complete on its own.

The same rule applies to a handoff you *discover* rather than one a page claims. Writing up one check, it became clear it was the only one that could see a campaign with no conversions at all &mdash; two sibling checks drop that case, one on an infinite click threshold and one on a statistical-power gate. That is a genuine coverage relationship and it existed nowhere in writing. Record it on **both** sides, and say what the backstop does *not* cover: there it needed 37 days of zero where the sibling needed 7, so a campaign that falls to zero and recovers inside a month is seen by neither. A handoff noted without its limits reads as full coverage.

> One check split a four-path legacy alert and sent two paths to a sibling, reasonably: they were the account being off rather than a payment problem. The sibling is fixed to one platform and cannot read the other's account status at all. Its own page said only "Microsoft Ads is not covered, carried over from the legacy spec" — it had never been told it was now responsible for two more paths. Nothing reported a suspended account on that platform, and both pages read as finished.

Search the family for the phrases that hand work away, then read the receiving page for the matching sentence. If it is not there, the work is not covered — write it on both sides, or say plainly that it is covered by neither.

**Duplicate rows in a scope table are usually broken rows, not shared accounts.** A page worried that an account spanning two websites would be evaluated twice. Counting it found something else: of the twelve apparent duplicates across both platforms, exactly one was a genuinely shared account, and the rest pointed at a website id that matches no row in the websites table &mdash; three of them obvious test data left behind, with ids like 123 and 10001. That matters more than the thing being asked about, because the issue fingerprint carries the website id, so a broken row opens issues keyed to a website that does not exist. Count the duplicates, then check whether each one resolves.

The genuine case was worth measuring too: one account on five website rows, four flagged campaigns, twenty issues. And one sibling page had already solved it by pinning a shared account to its lowest website id &mdash; a solution nobody had carried across.

**Cross-page claims go stale.** A page that says "same hole as the other checks" or "that check does not need a second tier" is asserting something about a document that has since moved. Check the claim against the page it names.

**Separate the illustrative examples from the real ones before any bulk edit.** Nine pages needed the client name adding to their example titles. Five of them said, in a line directly above the table, "Illustrative only. These are not real accounts" &mdash; so filling in a client name there would have invented data, and the honest fix was the documented `{website}` token plus a change to the title *form*. The other four cited a real probe, and those took the real names, each recovered by matching the row's own measure rather than its campaign name, because the cached probe output had truncated the names. One bulk edit, two treatments, decided by reading what each page says about its own table.

**A page edited in the web editor comes back with different markup, and brittle audits read that as content loss.** Returning to a finished set after a few days, the audits reported three pages failing and the property-cell count down by a sixth. It looked like someone had deleted sections. Nothing had been deleted &mdash; the pages had been *revised*, in the Confluence web editor, which rewrites storage format to stamp `local-id` and `ac:local-id` attributes on every element. Patterns matching a bare `<tr>`, `<p>` or `<h1>` stop matching, because every tag now carries attributes. The bodies had in fact tripled in size.

Two habits follow. Write every HTML pattern attribute-tolerant from the start &mdash; `<tr[^>]*>`, not `<tr>` &mdash; because the API only produces bare tags while *you* are the one writing the body. And when an audit fails on a page you did not touch, **read the version author and message before concluding anything**: a colleague revising the work is the likeliest explanation, and their edits are not yours to reverse.

**When you patch a script that both reads and writes markup, patch only the read patterns.** A blanket replace of `<p>` with `<p[^>]*>` across the audit scripts also rewrote the HTML one of them *publishes*, which would have put literal `<p[^>]*>` into live pages. The dry run caught it. Separate the two kinds of literal before you touch either, and keep a backup of any script that writes.

**Render a bulk edit before you publish it.** An edit applied across a dozen pages by script reproduces its own bug a dozen times, and a byte count will not show you. Build the result for one or two pages, print the changed section as it will read, and look at it. One pass that moved text out of a table into a note beneath it had two defects visible only that way: the items ran together with no punctuation between them, and where the new value was a rewording rather than a trim, the note repeated the value straight back at the reader. Both were fixed before anything was published, and neither would have been caught by counting matches.

**An edit that rewrites a body must re-find its anchors on the body it is editing.** A script that moved settled items out of one list and into another mutated the page, then rebuilt it from offsets captured on the *pre-mutation* match. The moved item vanished entirely. The byte count looked plausible and the match counts all passed; only counting the moved text in the final result exposed it. Do each edit against the body that the previous edit produced, and assert on the result &mdash; every moved item present exactly once, every heading exactly once &mdash; rather than on the matches going in.

**A search for your own intended wording is not a review.** Confirming that the text you wrote is present passes by construction. Search for what should be *absent* — the old rule, the old name, the old limitation — and re-read the whole section cold, against the logic, as if someone else wrote it.

When sweeping for a stale name, sweep for the idea in several forms. A search for `policy-pattern` missed "the policy pattern" and "the policy check" on a page that carried both. And when a sweep reports every page failing identically, suspect the sweep: one of mine matched nothing on all five because `[^.]*` stopped at the dot in `ga.start_date`.

And when a check you wrote keeps flagging pages that are correct, the fault is usually that it encodes *your wording* rather than the rule. A test for a stated justification listed two exact phrasings and failed a page that gave a perfectly good reason in different words; a test for a non-ENUM severity matched the check's own name. Decide at the level the rule lives at &mdash; per page rather than per occurrence, the idea rather than the sentence &mdash; or you will widen the pattern every time the vocabulary moves.

Read what a sweep flags before you fix it. A pattern loose enough to catch the stale wording will also catch the true statement that replaced it — "the *parse* is the part this page is least sure of" was correct and nearly got edited away because it matched a search for "least sure of".

## Writing style

- Aim for a Flesch Reading Ease score of 65 to 70. Use sentences of about 12 to 18 words and plain words. Keep exact technical terms (field names, status codes, check keys) in code format.
- Every "Change to" must say what to do, not just what is wrong. Give proposed wording, values, names or a clear decision to make.
- Credit what the page does well in the verdict paragraph and in Pass areas. Keep it brief.
- Quote the page when citing it. Don't invent facts about the platform. If a finding depends on unconfirmed API behavior, say so and turn it into a pre-launch test.
- Don't raise findings about repeat alerting, about a check using more than one severity level, or about a next step with several contingent actions (see "How Argos works").

### Write the finding, not an essay about the finding

The reader is a specialist deciding whether to build a check. Every sentence should carry a fact, a number, a date, or an instruction. The failure mode is not being wrong &mdash; it is burying correct findings under commentary about them, and it accumulates silently because each sentence looks reasonable on its own. One sweep across sixteen finished pages found **181 instances**. The findings were right; the prose around them was padding, and the project owner noticed before any reviewer did.

The patterns, all real examples that had to be removed:

- **Narrating your own reasoning.** "That is a finding rather than a default." "The question's premise does not hold." "It is smaller and worse than this question assumed." "The original wording follows." The reader wants the finding, not your relationship to it.
- **Editorialising a measurement you already gave.** "68 times fewer, and it is the difference between a check nobody reads and a check that means something." The number was enough.
- **Rhetorical scaffolding.** "Two hard facts do narrow it." "Three things follow from that, and they matter more than the volume." "Worth knowing before anyone decides it is dead weight." "High is the honest level."
- **Hedges standing in for work not done.** "May be", "arguably", "worth asking", "probably", "nobody has checked". Each is an instruction to go and measure. If you cannot, say what is unknown in one plain clause.
- **Em-dash chains.** Three or more in a paragraph means the sentence is carrying clauses it should have split.
- **Bold on the editorial instead of the evidence.** Bold the value, the state, the lead claim &mdash; not "and that is a requirement rather than a style".

Two tests catch most of it. Delete the sentence: if nothing is lost, it was commentary. And read each paragraph asking what a person must now *do* or *know* &mdash; if the answer is "agree with the author", cut it.

Sweep for this mechanically rather than by rereading. A regex over the published pages for these phrasings finds them far faster, and the per-page counts show where the voice drifted worst. Expect false positives: "rather than" and "could be" are ordinary English and the sweep flags legitimate uses alongside the padding, so read every hit before cutting. A language pass is also the cheapest time to catch stale rules &mdash; rewriting sentence by sentence surfaced two pages still prescribing "one fixed severity", which the live-severity model had replaced.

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
