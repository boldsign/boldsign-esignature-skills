# BoldSign contract sending skill

An agent skill that lets an AI assistant send contracts for eSignature through the BoldSign MCP server, with three safety gates:

1. Confirm every signer
2. Show a preview of exactly what will go out
3. Send only after the user approves

The assistant never guesses an email address, never adds a recipient you did not name, and never sends without your approval.

## Requirements

- The BoldSign MCP server connected to your AI app: `https://mcp.boldsign.com/mcp`. Setup guides: https://developers.boldsign.com/boldsign-mcp-server/overview/
- At least one BoldSign template. Sending works from templates; extra files can be added as public links.

## Install

Copy the `boldsign-contract-sending` folder into your skills directory (for Claude Code: `~/.claude/skills/`).

## Files

- `SKILL.md`: the workflow and rules
- `references/preview-template.md`: the preview shown before every send
- `references/examples.md`: sample conversations
- `evals/evals.json`: test prompts and checks
