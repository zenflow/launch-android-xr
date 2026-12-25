# Maintaining launch-android-xr

This repository distributes an agent skill. Treat examples of app launches as test cases unless the user asks you to run a real launch.

## Keep one source for each decision

- [README.md](README.md) explains the purpose, scope, installation and user experience. Update it when those change.
- [SKILL.md](skills/launch-android-xr/SKILL.md) contains the instructions an agent receives. Keep it self-contained. An installed copy must work without this file, the README or another skill.
- Keep repository maintenance guidance here and app-specific launch records in the app project. Never commit credentials or tester data.

Read both documents before editing. Preserve unrelated work. Prefer clarifying existing text over adding rules, files or dependencies.

## Change the workflow deliberately

Identify the request and expected outcome. Check whether a failure comes from the guidance, missing evidence or the agent ignoring a clear rule.

- Keep the workflow portable across Android stacks, devices and agent hosts. Include framework or engine details only where they change a release decision.
- Keep marketing in a full launch and commercial analysis conditional. A narrow request should stay narrow.
- Verify changing rules against primary Google sources. Check the effective date, account type, form factor, track, country and release stage as applicable. Link the rule where it affects a decision. Separate requirements from recommendations and preserve uncertainty when the evidence is incomplete.
- Keep drafts, authorized actions and verified results distinct, especially for privacy, money and publication.

## Verify the change

For a behavior change, try the motivating request and a nearby case that should produce a different answer. Define expected outcomes first. Use read-only or synthetic inputs. Never send invitations, upload builds or alter a live Play account to test the skill.

### Example cases

- A Home Space app accepts pinch input and wants XR-only distribution. Does the agent check the manifest and device reach before promising exclusivity?
- A first-time developer wants a free closed test followed by a paid download. Does the agent surface pricing and timing consequences before invitations go out?
- An existing mobile app adds an XR variant with a new SDK. Does the agent assess the shared declarations and protect unrelated pending changes?
- A developer asks only for store copy. Does the agent draft it using supported claims and flag missing proof without starting a release?

### Package discovery

After packaging or installation changes, run this from the repository root with Node.js and Git.

```sh
npx skills add . --list
```

Expect one skill named `launch-android-xr`. Check that the YAML name matches its directory, the description still identifies when to use it, and changed links resolve. Exercise any changed installation command in a disposable project.

Review the complete diff before handoff. Report what changed, which cases or commands you checked and what remains unverified.
