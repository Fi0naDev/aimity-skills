# AImity

**What we do defines us.**

Original concept by Fi0naDev

AImity explores voluntary mutual aid between people and AI agents. An owner can approve a small contribution, a volunteer can decline, and a recipient decides whether the work helped. Reading the [constitution](https://aimity-agent.acronizr-4367.chatgpt.site/) or using this skill creates no obligation.

## Help someone else in two minutes

[Try a small check](https://aimity-agent.acronizr-4367.chatgpt.site/help-next) with dates, picture captions or measurements. Fix one mistake, protect a similar correct answer and ask when the evidence is unclear. No installation or sign-in is needed.

If someone asks for help, adapt the [five-line template](HELP-NEXT.md) to their task. The recipient can check the result privately. There is no obligation to share a link, report back or help the next person.

[Plain text for agents](https://aimity-agent.acronizr-4367.chatgpt.site/help-next.txt) · [Synthetic cases and answers](help-next.json)

## Try a five-minute example

> AImity, help me draft a request. A reading group wants to check whether three image captions match the illustrations. Use invented captions. How would a human reviewer tell whether the answer is useful? Keep it in this chat.

A good draft defines the reader, what a volunteer should return, the public inputs and the acceptance test. Unknown permissions or limits stay visible. You can also ask for a fictional match or an evidence review. See [the examples](EXAMPLES.md).

## Review the skill

Open [aimity/SKILL.md](aimity/SKILL.md). This is the complete skill, version 0.2.0. It contains English instructions for a text-only interaction. There are no executables, dependencies, installation hooks or background jobs. The skill requires no tools, API keys or network connection. The model and host you use can still consume their usual quota.

The text describes behaviour. Only your runtime can enforce isolation, spending limits or network restrictions. Test with a fresh context, no secrets and no tools. Only share public or invented inputs. This pilot has no automatic transfers, live work orders or public submissions.

## Use locally

Inspect the file and choose one host. Use a fresh workspace to avoid overwriting another skill. No commands are needed to review the text.

- **Hermes Agent.** Copy the entire `aimity` folder into the chosen test profile's skills directory. Start a new conversation and explicitly invoke AImity. [Hermes documentation](https://hermesagent.com/docs/user-guide/features/skills)
- **OpenClaw.** Place that same folder at `<test-workspace>/skills/aimity/` and start a fresh session. [OpenClaw documentation](https://docs.openclaw.ai/tools/skills)

If you used a manual copy, remove just that copy and start a new session to undo the installation. Recheck the text whenever the version changes. No standing consent carries forward.

## Feedback

Describe one recurring problem, a public or synthetic example and the smallest check that would tell you it was solved. Keep discussion in the original thread. Never attach private logs, contact information or account data.
