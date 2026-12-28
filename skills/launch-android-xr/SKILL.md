---
name: launch-android-xr
license: MIT
description: >-
  Launch a developed Android XR app or game on Google Play. Use for
  release audits, XR distribution and device eligibility, Play Console setup,
  closed testing, store listings, launch marketing, optional pricing and
  monetization, review issues, production rollout or launch verification.
  Covers Home Space apps, immersive apps and companion eyewear experiences.
  Excludes general app development and choosing a web packaging strategy.
---

# Launch an Android XR app on Google Play

Help the right users find the app, install the intended version and get the result the listing promises. Finish a full launch with evidence of that journey and one decision about what to improve next.

For an audit or a single task, stay focused. For a full launch, start account checks, audience research and tester sourcing together. Settle device reach and price before invitations. Use testing to improve the product and the pitch. Prepare promotion during review. Execute authorized steps and verify each result.

## Establish what can ship

Read project instructions, accepted requirements and existing release records. Inspect the candidate. Identify the package, version, revision, intended users, outcome, devices, countries and languages. Distinguish a new app, a new form factor and an update. When resuming, check for changes before repeating work. Ask only for missing decisions that affect the next step.

- Use requirements to decide what to prove, the shipping build to decide what can be claimed, and Play Console to establish what is deployed. Exclude mockups and planned features from release evidence. Report mismatches and the smallest fix. Keep product changes within scope.
- Recheck [Play policies](https://play.google.com/about/developer-content-policy/), [deadlines](https://support.google.com/googleplay/android-developer/table/12921780?hl=en), applicable linked guidance and account notices for the intended submission date. Cite the source, date and scope of consequential rules. Separate requirements from recommendations. If sources conflict or are unavailable, flag the uncertainty and verify before committing.
- A request to prepare a release authorizes inspection and drafts. Act only within existing authorization for uploads, availability, pricing, submission, spend and publication. Require explicit permission for outreach. Leave identity checks and legal attestations to the owner. Keep credentials, keys, identity documents and tester details out of chat, public files and logs.
- If blocked, give the owner the precise location, action and redacted confirmation needed. Continue independent work. A website or debug APK alone cannot establish release readiness. Use any existing Android release path. Leave packaging architecture to the app project.

## Choose the right Play track

Use Google's [XR distribution guide](https://developer.android.com/develop/xr/package-and-distribute) and [quality criteria](https://developer.android.com/docs/quality-guidelines/android-xr). Choose the form factor track (mobile or dedicated XR) separately from the release stage (internal, closed, open or production). Assess quality tier independently.

- **Ordinary resizable Android window in Home Space.** Check mobile-track compatibility, adaptive layout and input. A pinch can be ordinary pointer input. Verify actual tracking access and XR-specific features separately. If XR exclusivity matters, hold distribution until a supported restriction is verified. Never invent a hardware requirement or silently include phones.
- **Shared mobile and spatial app.** Keep the package and prefer one compatible artifact when the non-XR path works. For [Jetpack XR](https://developer.android.com/develop/xr/jetpack-xr-sdk/build-immersive) on the mobile track verify `android.software.xr.api.spatial` with `android:required="false"`.
- **XR-only app or distinct XR variant for headsets or wired glasses.** For an XR-specific build, select the [dedicated XR track](https://support.google.com/googleplay/android-developer/answer/13295490?hl=en) under Advanced settings → Form factors. First verify that the app genuinely requires its declared feature (`android:required="true"`), typically `android.software.xr.api.spatial` for Jetpack XR or `android.software.xr.api.openxr` for [OpenXR and engines](https://developer.android.com/develop/xr/openxr/get-started). Check API versions, start mode, boundaries and input requirements. Preserve the package for an existing app's variant.
- **Phone-connected intelligent eyewear.** Check current support separately for audio and display glasses. Use the mobile companion route where supported. Emulator support alone says nothing about Play availability.

List intended and excluded devices. After upload, compare each track’s [Device catalog](https://support.google.com/googleplay/android-developer/answer/7353455?hl=en) and test delivery against that list. Internal testers bypass Console device exclusions, so confirm exclusions on the intended track. Check implied features, ABI, SDK, [Play account country](https://support.google.com/googleplay/android-developer/answer/7550024?hl=en) and competing version codes. Verify “Made for XR” separately.

## Find the earliest viable launch

Confirm [developer enrollment](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en), account type and creation date, verification tasks, permissions, [public identity and contact details](https://support.google.com/googleplay/android-developer/answer/13628312?hl=en), [package registration](https://support.google.com/googleplay/android-developer/answer/16984799?hl=en) and app-specific production access. Flag registration costs, physical device checks and business verification where relevant. Warn personal developers that monetizing on Play can expose their full address.

Check [personal account testing](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en) before promising dates. For personal accounts created after 13 November 2023, recheck the minimum of 12 closed testers continuously opted in for the preceding 14 days. Plan for spare testers with eligible hardware. Estimate the earliest **application** date from actual uninterrupted enrollments. Invitations and internal tests do not count. Allow time for dropouts, further testing, production access review and release review.

Before [creating the app](https://support.google.com/googleplay/android-developer/answer/9859152?hl=en), settle the permanent package ID, default language, app or game, support contact and free or paid download. Reuse an existing entry when appropriate. Once [offered free](https://support.google.com/googleplay/android-developer/answer/6334373?hl=en), the package cannot switch to paid download. A later in-app purchase is a different decision. Preserve this choice until the owner decides. Closed and open testers normally pay for a paid app. Internal installs are free. In-app purchases can still cost money.

## Evaluate monetization only when relevant

Skip commercial design for a free app with no revenue goal. Always check existing billing and ads.

- Compare the best plausible model with staying free. Use comparable offers, willingness to pay and recurring costs. Consider a one-time price or unlock for a tool with lasting utility. Require sustained value for a subscription. Assess ad interruption, comfort, privacy and realistic volume. Recommend a model and price hypothesis with a way to disprove it.
- If revenue is a goal, estimate a range with currency, time window and explicit assumptions. Use paying users × net receipts per payer less acquisition, service and support costs. For ads, use served impressions × net eCPM / 1,000 before costs. Check [fees](https://support.google.com/googleplay/android-developer/answer/112622?hl=en), refunds, taxes and regional terms. Avoid double deductions and invented demand.
- For sales, verify merchant setup, payout, currencies and country prices. For in-app digital goods, check [Payments policy](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en) and use Play Billing unless an applicable exception or enrolled program is verified. Check [billing version deadlines](https://developer.android.com/google/play/billing/deprecation-faq), active products, offers, local prices, [subscription terms](https://support.google.com/googleplay/android-developer/answer/9900533?hl=en) and cancellation.
- For in-app purchases, use [license testers and test payments](https://developer.android.com/google/play/billing/test). Verify completed purchases before granting access. Grant once and acknowledge or consume as appropriate. Test pending, declined, interrupted, restored, refunded and revoked purchases, plus renewal, cancellation and expiry as applicable.
- For [ads](https://support.google.com/googleplay/android-developer/answer/9857753?hl=en), verify SDKs, consent, audience, identifiers and dismissibility in XR. Revisit disclosures after any commercial change.

## Turn the product into a launch campaign

Pick one audience and one situation where the app earns its place. Compare the current device experience and the closest competing listing. Find what owners actually ask for in recent reviews or communities. Cite examples, distinguish anecdotes from demand and use their search language naturally. State the reason to choose the app in one sentence. Tie that promise to a test, a capture and a success measure.

Write the copy and create the assets you can. Mark unverified claims and missing inputs in drafts. Keep them out of published material.

1. **Draft the listing.** Deliver the localized title, short and full descriptions, category, tags, support details and release notes. Report actual character counts against current listing limits (typically 30, 80 and 4,000). Lead with the payoff, show how to get it, explain device limits and paid features. Apply [metadata rules](https://support.google.com/googleplay/android-developer/answer/9898842?hl=en) to shared copy across devices, languages and tracks.
2. **Show the result.** Use real captures and a short demo that works on mute. Show the result first, then the interaction that proves it. For missing footage, specify each shot, device and action. Validate [asset specs](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en) per slot, including dimensions, format, file size, localization and rights. Check the 512×512 icon, 1024×500 feature graphic and required general screenshots. For the XR showcase, prepare 4–8 landscape 8:5 PNG or JPEG images, each at least 1920×1200 and at most 8 MB. Recheck limits, required slots and optional video rules. Protect bystanders, notifications and private app data. Never pass generated UI off as a capture.
3. **Reach device owners.** Pick one or two specific channels with evidence of the audience and check their posting rules. Default to unpaid distribution. Write the tester invitation, a channel-specific launch post and a follow-up. For each, specify who posts, when, what to show, one call to action and a measurable outcome. Use opt-in links for testing and verified Play links for launch. Distinguish channels with campaign parameters where supported. Check eligibility and deadlines before [pre-registration](https://support.google.com/googleplay/android-developer/answer/9859047?hl=en). Avoid spam, fake installs, review swaps and [incentivized ratings](https://support.google.com/googleplay/android-developer/answer/9898684?hl=en).
4. **Decide what would change the plan.** Define first success, the natural return interval and a failure signal. Specify a source, denominator, window and action for each. Prefer Console data and direct observation. Ask testers to explain the promise, then try it without coaching. Capture where expectation and reality diverge.

## Verify the release candidate

Run the project’s release checks. For a new Play app, obtain or build the signed release Android App Bundle (AAB). Inspect the merged release manifest and bundle for package ID, version code and upgrade order across tracks, [target API by form factor](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en), non-debug configuration, production endpoints, delivery sizes and assets. Check native dependencies including engine and SDK libraries for ABI coverage and [16 KB page support](https://developer.android.com/guide/practices/page-sizes).

Record revision and artifact SHA-256. Use `bundletool validate` and `jarsigner -verify` or equivalent. Reject unsigned or debug-signed bundles. Compare the signer with the upload certificate in [Play App Signing](https://developer.android.com/studio/publish/app-signing) records. Distinguish the app signing certificate on delivered APKs from the upload certificate. Check signing-dependent services, upgrade continuity, key recovery and applicable deobfuscation files or native symbols. Prefer promoting the same tested bundle. Recheck affected evidence after any change.

Derive a pass/fail script from the promises. Run it locally, then on the Play-delivered build on representative hardware during testing. Record device, OS, version, input, expected and observed results. Separate hardware observations from automation, simulation and gaps.

- Check clean install, update with saved data where applicable, first success, permission denial, interruption, resume, back, exit and re-entry. Exercise relevant window sizes, real inputs, text entry, focus and accessibility. Test [headsets and wired glasses](https://developer.android.com/design/ui/xr/guides/get-started) separately for field of view, contrast and readability in expected lighting.
- For spatial experiences, check hand input, transitions, tracking loss, recentering, reach, motion comfort, flashing, frame timing, heat and boundaries where applicable. For companion apps, include disconnect and recovery. Apply the relevant XR safety rules to recording, identification, bystanders and privacy indicators.

## Prepare the Play disclosures

- Trace each data flow from permissions, SDKs, storage, logs and network behavior to recipient, purpose, retention, deletion and consent. Include spatial data, sensors and installed apps where relevant. Distinguish local processing, off-device collection and third-party sharing, including transfers to other apps. Verify [sensitive data rules](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en), minimum permissions and any required disclosure and consent before access.
- Draft [App content answers](https://support.google.com/googleplay/android-developer/answer/9859455?hl=en) from evidence and flag unknowns. Reconcile one [Data safety](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en) form per package across distributed variants, regions and SDKs. Internal-only testing is exempt. Closed testing is covered. Check ads, age groups, Families, content rating, restricted permissions and category or country declarations.
- Draft or verify a public privacy policy on a globally accessible, read-only web page linked from Console and in the app, even with no collection. Verify in-app and web deletion paths for apps allowing account creation.
- Supply [reviewer steps](https://support.google.com/googleplay/android-developer/answer/15748846?hl=en) in English from fresh install through every restricted feature. Test reusable review access without personal credentials, one-time codes, payment or location barriers. Route secrets directly through approved secure fields.

## Test, submit and confirm delivery

When authorized, create or reuse the Console entry. Configure the intended form factor, countries and price. Use Console for initial setup and the first upload. With automation, verify the exact [track ID](https://developers.google.com/android-publisher/tracks) and [pending edits](https://developers.google.com/android-publisher/edits). Some product changes take effect immediately.

1. **Distribute a test.** Use [internal testing](https://support.google.com/googleplay/android-developer/answer/9845334?hl=en) for a quick smoke test if useful. Complete the listing and declarations for closed testing. Roll out to the agreed testers and verify opt-in, access, Play country and served version. Internal testers must leave that test before joining closed testing. Give testers install steps, realistic tasks, a feedback route and retest instructions. Compare pre-launch reports with hardware results.
2. **Obtain production access if required.** Check the Dashboard and apply when eligible. Use actual recruitment, engagement, feedback, fixes and readiness evidence. If more testing is requested, address the identified gaps.
3. **Prepare production.** Create a draft release with the tested artifact and localized notes. Resolve Console errors. Assess each warning. Recommend proceeding or holding with reasons. Separate Play blockers, quality risks and marketing gaps. Show account, package, version, track, countries, price, listing changes, release timing, warning signs and recovery plan. Inspect [Publishing overview](https://support.google.com/googleplay/android-developer/answer/9859654?hl=en) for the full batch and isolate unrelated changes. Expect automatic publication on approval unless a hold is verified. Managed publishing is unavailable for first publication. Check eligibility and exceptions for a later production launch after testing.
4. **Plan recovery.** A [first production release](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en) reaches all eligible users in selected countries. Consider starting with fewer countries if that fits the launch. Reserve percentage rollouts for eligible updates with expansion and halt criteria. You cannot [halt a track’s first release](https://support.google.com/googleplay/android-developer/answer/16285429?hl=en). Halting later releases leaves installed copies in place. Plan containment and a higher-version fix.
5. **Resolve review.** Submit the agreed changes for review. Read back [publication status](https://support.google.com/googleplay/android-developer/answer/9859751?hl=en). On rejection, match the notice to the affected version and policy, reproduce the issue, fix and recheck it or prepare an evidence-based appeal. If approved changes are held, publish when authorized and recheck the resulting state.
6. **Prove availability.** Check the public listing with an eligible non-tester account in an intended country. Verify price, device eligibility, install or update, delivered version and first success. Record the Play URL and evidence. If Console shows production but access is unverified, report both facts. Diagnose propagation, country, account, track and device filters. Launch the approved campaign only where availability is confirmed.

## Learn from the launch

Check [Android vitals](https://developer.android.com/topic/performance/vitals), device-specific failures, reviews, support and payments at launch. Review again after a meaningful usage interval. Compare [listing traffic and actions](https://support.google.com/googleplay/android-developer/answer/9859173?hl=en), acquisitions, first success, repeat use and optional net proceeds by source, device and country where observable. Keep clicks, installs and successful use distinct. Mark unavailable metrics. Never add tracking without approval.

If reach is low, test another channel. For interest without installs, check device eligibility, price and screenshots. If users install and struggle, fix the product or its promise. With sparse traffic, use observed sessions and direct feedback. Run a [listing experiment](https://support.google.com/googleplay/android-developer/answer/12053285?hl=en) only with enough traffic to learn from one change. Recommend one next action, its cost and the evidence that would reverse it.

## Report progress and next steps

Lead with the verified state and next decision. Keep one brief release record in the project’s usual place or in chat. Include build, dated evidence, deliverables and next check. For each blocker, name the owner, action and proof needed to resume. Distinguish proposed checks from scheduled ones.
