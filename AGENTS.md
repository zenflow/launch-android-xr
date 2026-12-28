# Maintaining launch-android-xr

Read and follow the [shared maintenance instructions](https://github.com/zenflow/skills/blob/main/docs/maintain.md) for edits, PRs and releases. Before editing, read [README.md](README.md) and [SKILL.md](skills/launch-android-xr/SKILL.md) on the current branch. If a guide is unavailable, report which instructions or checks you couldn't verify.

Preserve unrelated work. Treat launch examples as tests unless the user requests a real launch. Keep app-specific records in the app project. Never commit credentials, tester details or other private data.

Squash approved PRs with the checked PR title as the commit title. Include only intentional release highlights and footers. Verify the resulting commit and release run.

## Change the launch workflow deliberately

- Keep the workflow portable across Android stacks, devices and agent hosts. Include framework or engine details only where they change a release decision.
- Keep marketing in a full launch and commercial analysis conditional. A narrow request should stay narrow.
- Verify changing rules against primary Google sources. Check the effective date, account type, form factor, track, country and release stage as applicable. Link the rule where it affects a decision. Separate requirements from recommendations and preserve uncertainty when the evidence is incomplete.
- Keep drafts, authorized actions and verified results distinct, especially for privacy, money and publication.

## Example cases

Use read-only or synthetic inputs. Never send invitations, upload builds or alter a live Play account to test the skill.

- A Home Space app accepts pinch input and wants XR-only distribution. Does the agent check the manifest and device reach before promising exclusivity?
- A first-time developer wants a free closed test followed by a paid download. Does the agent surface pricing and timing consequences before invitations go out?
- An existing mobile app adds an XR variant with a new SDK. Does the agent assess the shared declarations and protect unrelated pending changes?
- A developer asks only for store copy. Does the agent draft it using supported claims and flag missing proof without starting a release?
