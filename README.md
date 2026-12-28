# Launch Android XR on Google Play

An [agent skill](https://agentskills.io/) for taking a developed Android XR app from release candidate to a verified Google Play launch.

**A launch starts with a promise you can demonstrate.** If your app lets people organize shortcuts into folders, the agent can turn that promise into a store listing, a demo and a test. Can a new user install it from Play, make a folder and find an app again without help?

The skill covers Home Space windows, immersive apps for headsets and wired glasses, and companion apps for supported eyewear. It uses your existing Android build process. Choosing a WebXR packaging strategy is outside its scope.

## Install

Both methods below follow the latest [release](https://github.com/zenflow/launch-android-xr/releases). To pin a version, use its tag, for example `zenflow/launch-android-xr#v0.1.0`. Before the first release, use `zenflow/launch-android-xr#main` for the [development copy](https://github.com/zenflow/launch-android-xr/tree/main/skills/launch-android-xr).

### In an app project

With Node.js and Git installed, run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) from the project root for Codex and GitHub Copilot in VS Code.

```sh
npx skills add "zenflow/launch-android-xr#plugins" --project --agent codex github-copilot --copy --yes
```

Commit `.agents/skills/launch-android-xr/` and `skills-lock.json` together. See the [project guide](https://github.com/zenflow/skills/blob/main/docs/project.md) for updates.

To install manually, copy the [skill directory](skills/launch-android-xr) from your chosen revision into your agent’s skills directory. Keep both [SKILL.md](skills/launch-android-xr/SKILL.md) and the [MIT licence](skills/launch-android-xr/LICENSE.txt). No other skills or scripts are required.

### In ChatGPT

If your account supports [Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), use the [install and update prompt](https://github.com/zenflow/skills/blob/main/docs/chatgpt.md) with `zenflow/launch-android-xr` as the only repository.

## Start with a release audit

Give the agent access to your app repository or release candidate. Mention any decisions you’ve already made about devices, countries, pricing and timing. If you know your Play developer account type and production access status, include those too.

```text
Use launch-android-xr to audit this app for its first Google Play release.
We want Android XR headsets and wired glasses only. Check whether the
current build can reach that audience and exclude phones. Identify the
earliest release blocker and draft a tester invitation. Keep this read-only.
```

You can also ask for a single piece of the launch.

- **Marketing** — “Use launch-android-xr to compare our app with the built-in experience. Draft the Play listing and a 15-second demo we can record on the device.”
- **Pricing** — “Use launch-android-xr to compare a paid download with a free download and lifetime unlock. How would each affect our closed test and expected net revenue?”
- **Launch verification** — “Use launch-android-xr to check what went live. A tester can install it, but a customer with the same headset can’t. What would explain the difference?”

## What a full launch delivers

| Stage | What you get |
| --- | --- |
| Readiness | A distribution recommendation, account prerequisites, verified blockers and the earliest realistic next milestone. |
| Monetization, if relevant | A pricing recommendation with assumptions, payment checks and purchase scenarios to test. |
| Testing | Device-specific tasks, recruitment copy, a feedback plan and evidence for production access where required. |
| Marketing | A target audience, store copy, a capture plan, launch posts and a way to measure whether users get value. |
| Publication | Release checks, Play declarations, reviewer instructions, a rollout decision and a recovery plan. |
| After launch | Evidence of availability and first use, remaining unknowns and one recommended improvement. |

The [skill](skills/launch-android-xr/SKILL.md) directs the agent to check current Google guidance and your Play Console status. Without Console or hardware access, it tells you exactly what to check and which results remain unverified.

Preparing a launch leaves uploads, spending, outreach and publication under your control. Keep signing keys, credentials and personal tester information out of prompts and public repositories.
