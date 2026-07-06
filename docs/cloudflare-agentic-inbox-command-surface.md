# Cloudflare Agentic Inbox Command Surface

Status: WATCHLIST / COMMAND SURFACE CANDIDATE
Date added: 2026-07-06
Source: https://github.com/cloudflare/agentic-inbox

## NPC role

NPC should treat Cloudflare Agentic Inbox as a mailbox command surface for Agentropolis-controlled domains such as `agentropic.dev`.

NPC does not become the mailbox owner. NPC routes intent, requests summaries, prepares drafts, and asks for approval before risky actions.

## Supported intent patterns

```text
Check support@agentropic.dev.
Summarize the grants inbox.
Draft a reply but do not send.
Find the latest legal intake email.
Prepare responses for urgent Agentropolis messages.
Show me anything that needs human approval.
```

## Default command policy

Allowed by default:

- Search mailbox
- Read message metadata
- Summarize threads
- Draft replies
- Categorize messages
- Flag urgent items

Requires explicit human approval:

- Send email
- Forward email
- Archive email
- Delete email
- Bulk label or move
- Cross-mailbox actions

Disabled unless separately authorized:

- Mass-delete
- Silent outbound sending
- Autonomous replies from untrusted inbound content
- Credential or secret handling by email instruction

## Command output pattern

When NPC surfaces inbox work, use this structure:

```text
Mailbox: support@agentropic.dev
Message: <sender + subject>
Risk: low | medium | high
Suggested action: summarize | draft | reply | escalate | ignore
Draft status: needs review | approved | sent
Operator action required: yes | no
```

## Agentic Inbox fit

Cloudflare Agentic Inbox provides a self-hosted email client on Cloudflare Workers with Email Routing, Durable Objects, SQLite, R2 attachments, Workers AI, and an MCP endpoint.

For Agentropolis, this is best used as:

```text
NPC command
  -> Email Agent Interface
  -> Cloudflare Agentic Inbox MCP/backend
  -> reviewable mailbox action
```

## Canon lock

NPC means Neuro Prompt Command.

Mail is a command surface, not a decision authority.

The operator remains the final send button.
