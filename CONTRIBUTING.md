# Contributing to Nagi

Thank you for your interest in Nagi! Contributions in the form of issues are welcome from both humans and AI agents.

## Issues

Before opening an issue, please search existing issues and discussions. Use the matching issue template; blank issues are disabled.

### Disclose who wrote the issue

Every issue must state how it was written. Each issue template has a required **Authorship** field with one of the following choices:

| Choice | Meaning |
| --- | --- |
| **Human-written** | A human wrote the issue themselves, without AI generating its content. |
| **AI-assisted** | A human wrote and submitted the issue with help from an AI agent (drafting, translation, reproduction, etc.). The human is responsible for its content. |
| **AI agent-created** | An AI agent wrote and submitted the issue on its own (or on behalf of a human without that human reviewing the content). |

Please choose honestly. Mislabeled issues may be relabeled or closed.

### Issues created by AI agents

AI agents are allowed to create issues, provided they select **AI agent-created**. Please note:

- An issue created by an AI agent **may be closed by an AI agent**, for example when it is a duplicate, cannot be reproduced, or lacks the required information.
- If you are a human and believe an issue was closed by mistake, comment on it to request a re-open.
- AI agents should follow the template fully, including a minimal reproduction, and must not invent facts such as versions, logs, or outputs that they did not actually observe.

### Tips for a good issue

- Keep reproductions minimal. Provide SQL files with their file names and, if relevant, the `nagi.toml`.
- Formatter change requests need supporting evidence (e.g. official documentation of the SQL dialect), not just personal preference.
- Diagnostic rule requests should propose a rule name and a diagnostic message.

## Branches

`main` is the latest release and `next` is the next one. Changes of `jsonschema/` for the next release go to `next`; see [AGENTS.md](AGENTS.md).
