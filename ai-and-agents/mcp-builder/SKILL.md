---
name: mcp-builder
description: Builds MCP (Model Context Protocol) servers that expose external APIs to LLMs as well-designed tools, in TypeScript or Python (FastMCP). Use when creating an MCP server, adding tools to one, or writing its evaluation questions. Not for using an existing MCP server or for plain API client code.
---

# MCP Server Builder

Judge the server by whether an LLM can finish real tasks with it, not by how many endpoints it wraps.

## 1. Research and plan

1. Read the MCP spec sitemap at https://modelcontextprotocol.io/sitemap.xml, then fetch the needed pages with the `.md` suffix. Cover transports, and tool, resource and prompt definitions.
2. Read the SDK README for your language:
   - TypeScript: https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md
   - Python: https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md
3. Choose the stack. TypeScript is the default. Python with FastMCP is fine when the project is Python.
4. Choose transport. Remote servers: Streamable HTTP with stateless JSON responses. Local servers: stdio.
5. Read the target API's auth, core endpoints and data models.
6. Plan tools by endpoint coverage: list the most common operations first. When unsure whether to add a workflow tool, prefer full endpoint coverage so the agent can compose calls.

## 2. Design tools

1. Name with a service prefix and an action verb: `github_create_issue`, `github_list_repos`.
2. Keep descriptions short. Document each parameter and the return shape.
3. Make list tools paginate and accept filters. Return focused fields, not whole records.
4. Error messages must say what to do next: the bad parameter, a valid value, the next call to make.
5. Input schemas: Zod (TypeScript) or Pydantic (Python). Add constraints and an example in each field description.
6. Output: define `outputSchema` and return `structuredContent` (TypeScript SDK) when the data is structured. Return a text summary as well.
7. Set annotations on each tool: `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`. Mark writes that delete data as destructive.
8. Use async I/O. Put the API client, auth, error handling, response formatting and pagination in shared helpers, so tools do not repeat them.

## 3. Build and test

1. Remove duplicated code and check that every error path uses the same handler. Check full type coverage.
2. TypeScript: run `npm run build`. Python: run `python -m py_compile your_server.py`.
3. Run the server under the MCP Inspector: `npx @modelcontextprotocol/inspector`. Call each tool at least once and check the output, including an error case.

## 4. Write evaluations

1. Create 10 questions. Each must be:
   - Independent of the others.
   - Read-only.
   - Complex, needing several tool calls.
   - Realistic.
   - Verifiable by exact string match.
   - Stable over time (the answer must not change).
2. Build each question's answer yourself using the tools, and check it before saving.
3. Process: list the tools, explore the data read-only, draft 10 questions, verify each answer.
4. Save as XML:

```xml
<evaluation>
  <qa_pair>
    <question>...</question>
    <answer>...</answer>
  </qa_pair>
</evaluation>
```

The reference evaluation guide and its scripts are not in this skill folder. Do not claim they were run.

## Finish check

- Tools cover the planned endpoints, with names that share a prefix.
- Every tool has schema constraints, annotations and an output schema or text output.
- Build or py_compile passes; each tool was exercised in the Inspector.
- Ten evaluation questions exist, each verified by hand.
