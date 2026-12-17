# MCP tool contract review before you merge

Your integration guide lets an agent ask for 100 results. The tool schema caps the page at 50. **Would you merge a code sample that asks for 75?**

Try these two synthetic reviews in five minutes. Each one ends with a comment you can adapt for a pull request. You can do both here without installing anything or calling a server.

## 1. The guide allows 100. The schema allows 50.

You are reviewing a new SDK example. All three sources use the same field name.

| Source | What you see |
| --- | --- |
| Tool input schema | `page_size` is an integer with `maximum: 50` |
| Integration guide | “Request up to 100 results per page.” |
| Proposed SDK example | `{"page_size": 75}` |

**Which statement can you defend in review?**

- A. The server will reject the request.
- B. The sample exceeds the maximum in the schema.
- C. The server will return exactly 50 results.

<details>
<summary>Show the answer and a suggested review comment</summary>

**B.** A client that enforces the declared maximum could stop the request before it reaches the server. No request was sent. The server's response is unknown.

> The SDK example asks for 75. That fits the guide's limit of 100 but exceeds the schema's limit of 50. Which limit should clients follow? Please align the schema, guide and sample before we merge.

If the owner confirms 50, change the guide and use 50 in the sample. If the owner confirms 100, update the schema and check that 75 now fits. For a later authorized integration test, try the agreed maximum and one above it.

</details>

## 2. A field rename that leaves a question open

A client built from the guide sends `{"project_id": "p_42"}`. The tool schema requires a string named `project`. Its entire description is “Project”.

**A teammate changes the key to `project`. Is the sample ready?**

<details>
<summary>Show what the rename fixes and what still needs a decision</summary>

The new key matches the schema. Both `"p_42"` and `"Demo project"` are strings. The type alone cannot tell the caller whether to send an ID or a display name.

> The schema requires `project`, while the guide uses `project_id`. Should the caller pass a stable ID or a display name? Please confirm the key and the value, then show one matching request in the guide.

If the owner confirms that `project` takes an ID, a precise description would be “Stable project ID, for example p_42”. The matching example would be `{"project": "p_42"}`. That is a proposed edit. Live behavior remains untested.

</details>

## Use this in your next pull request

Copy the [blank review note](review-note.md) into a private review. Cite both sources, identify one input that exposes the conflict and ask the owner for a specific decision. Keep secrets and customer data out of public issues.

## Reviewing several MCP tools with Codex?

**XENVARUK Skills** offers MCP Contract Auditor for Codex. The skill guides Codex through local schemas, documentation and examples. Each finding connects the conflicting evidence to a severity assessment, what was checked, what remains unknown and a proposed fix.

[See the sample finding and get MCP Contract Auditor for Codex on Gumroad](https://gum.co/u/hnibluta) · **US$19 once** · ZIP download · No subscription.

The recorded review used Codex CLI 0.174.0 on three synthetic cases. No live MCP server or API was tested. Claude Code and other versions are unverified. The skill cannot certify security, compliance or reliability. Use only material authorized for your Codex environment.
