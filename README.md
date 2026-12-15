# BoldSign eSignature Skills

A skill for generating BoldSign eSignature integration guidance and code scaffolding for .NET, Node.js, Python, and PHP.

This repository packages the `BoldSign/` skill folder with the root `SKILL.md` entrypoint and stack- and workflow-specific reference files.

## Skills in this repository

| Skill | Folder | For |
|---|---|---|
| BoldSign eSignature integration | [`BoldSign/`](BoldSign/) | Developers building a BoldSign integration in .NET, Node.js, Python or PHP |
| BoldSign contract sending | [`boldsign-contract-sending/`](boldsign-contract-sending/) | Anyone sending documents for signature through the BoldSign MCP server in an AI assistant. The assistant confirms every signer, shows a preview and sends only after you approve. See its [README](boldsign-contract-sending/README.md) |

The rest of this page covers the `BoldSign/` integration skill.

## What this repository includes

```text
BoldSign/
├── SKILL.md
└── references/
    ├── stacks/
    │   ├── dotnet.md
    │   ├── nodejs.md
    │   ├── php.md
    │   └── python.md
    └── workflows/
        ├── embedded-saas.md
        └── multi-signer.md
```

## What the skill helps with

- Sending documents for signature
- Embedded signing and embedded sending flows
- Webhook handling and HMAC verification
- Template-based workflows
- Multi-signer and sequential signing flows
- Multi-tenant SaaS patterns using Sender Identities
- Stack-specific guidance for .NET, Node.js, Python, and PHP

## Installation

1. Download or clone this repository.
2. Copy the `BoldSign/` folder into your current Code Studio workspace.
3. Start prompting AI agent with BoldSign eSignature tasks.

Example install path used in our documentation:

```bash
cp -R BoldSign /mnt/skills/user/boldsign-esignature/
```

Adjust the target path if your AI agent environment uses a different skills directory.

## Example prompts

- `Send a PDF for signature using BoldSign in .NET C#. Use API Key auth.`
- `Add a BoldSign webhook handler for ASP.NET Core.`
- `Generate an embedded signing link so signers can sign inside my app.`
- `Set up a 3-party NDA with sequential signing in C#.`
- `Show me the Node.js flow for sending a document from a template.`

## Repository structure

- `BoldSign/SKILL.md` contains the universal guidance shared across all integrations.
- `BoldSign/references/stacks/*.md` contains stack-specific instructions.
- `BoldSign/references/workflows/*.md` contains workflow-specific instructions.

## Notes

- Start in the BoldSign Sandbox environment before switching to Live.
- The generated output is intended as strong implementation scaffolding and should still be reviewed, wired into your application, and tested end to end.
- Webhook-based status handling is preferred over polling.

## Related resources

- BoldSign API docs: https://developers.boldsign.com
- BoldSign website: https://boldsign.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Starter recipes

Tested starter apps (send a document, embedded signing, send from a template):

- Node.js and Express: [recipes/nodejs-express](recipes/nodejs-express/).
- Python and Flask: [recipes/python-flask](recipes/python-flask/).
- PHP: [recipes/php](recipes/php/).
- .NET and ASP.NET Core: [recipes/dotnet](recipes/dotnet/).
