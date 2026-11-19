# FormTango plugin for Claude Code

Teaches Claude Code to add a working form to any site, and connects it to FormTango so it can create forms and read submissions.

[FormTango](https://formtango.com) is a form backend: your form posts to one address, and every submission is stored in an inbox, checked for spam and emailed to you. No server code, no API key.

## What is inside

- **A skill** (`skills/formtango`): how to create a form endpoint with no signup, wire it into HTML or a framework, and verify it with a test submission.
- **A connector** (`.mcp.json`): the FormTango MCP server at `https://formtango.com/mcp`, with tools to create forms, fetch framework snippets and list submissions. It asks you to sign in and approve access the first time.

## Install

In Claude Code:

```
/plugin marketplace add formtango/claude-plugin
/plugin install formtango@formtango
```

Or connect only the MCP server:

```bash
claude mcp add --transport http formtango https://formtango.com/mcp
```

Then ask: "Add a contact form to this site."

More: https://formtango.com/ai
