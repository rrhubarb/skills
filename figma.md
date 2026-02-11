---
name: "figma"
description: "Analyze a Figma design, resolve components to code, and offer implementation"
---

## Figma Design Analysis

Analyzes a Figma design in the context of the current conversation, resolves components to code via Code Connect, and offers next steps.

### Task Instructions

**IMPORTANT: Validate the Figma URL argument first:**

- If `{{arg}}` is empty or not provided, immediately stop execution and display this usage message:

  ```
  Error: Figma URL is required

  Usage: /figma <figma_url>

  Example: /figma https://www.figma.com/design/cpKQDGxsflj3OFth3GrB5o/App?node-id=1234-5678
  ```

- Only proceed if a valid Figma URL is provided.
- If the URL has no `node-id` parameter, ask the user to select a specific frame or component in Figma and share the URL with a node-id. A page-level URL would return too much data.
- If the Figma MCP tools are unavailable, inform the user to set up the Figma MCP integration and stop.

### Phase 1: Gather design information

1. **Extract identifiers from the URL**

   Parse the Figma URL to extract `fileKey` and `nodeId`:
   - URL format: `https://figma.com/design/:fileKey/:fileName?node-id=:int1-:int2`
   - The `fileKey` is the path segment after `/design/`
   - The `nodeId` is from the `node-id` query param, with `-` replaced by `:`
   - If the URL contains `/branch/:branchKey/`, use `branchKey` as the fileKey

2. **Fetch all design data in parallel:**
   - `mcp__figma__get_code_connect_map` — resolves Figma components to source files in the codebase
   - `mcp__figma__get_metadata` — gets the component structure, layer names, and hierarchy
   - `mcp__figma__get_screenshot` — gets a visual of the design
   - `mcp__figma__get_design_context` — gets generated code and layout details

### Phase 2: Resolve components

From the gathered information, identify components used in the design:

**Mapped components** — components with Code Connect mappings. Note the Figma name, code component name, and import path. Do NOT read the source files at this stage — just record the mapping.

**Unmapped DS components** — components that look like they come from the design system but have no mapping. Glob `packages/design/src/*/index.js` to get the current list of DS components, then compare against Figma component names by lowercased base name, ignoring variant suffixes after `/` (e.g., Figma's `Button / Primary` matches DS directory `button`). DS components are imported as `@kit/design/<component-name>`.

**When Code Connect returns no mappings** (this is common — mappings are still being built out), skip the mapped table and focus on matching Figma component names against the DS directory. Note that no Code Connect mappings were found and that the matches below are best-effort by name.

For all resolved components (mapped or name-matched), note the import path but add a caveat: the component exists in the codebase, but variant or prop coverage may not fully match the design. The engineer should verify props against the design when implementing.

### Phase 3: Present analysis

Consider the **current conversation context** — the user may have already discussed what they're building, a Linear ticket, or a specific task. Use that to tailor the summary.

Present concisely:

1. **What the design shows** — brief description of the UI/feature based on the screenshot and metadata. Summarize the `get_design_context` output — do not dump it raw. If `get_design_context` returned sparse/same-as-metadata data (common for section-level nodes), note this and mention the user can re-run `/figma` on a specific child frame for deeper implementation details.

2. **Component mapping** — table of resolved components:

   ```
   ### Components
   | Figma Component | Code Match | Import | How Resolved |
   |-----------------|-----------|--------|--------------|
   | Button          | Button    | @kit/design/button | code connect |
   | Toggle          | Toggle    | @kit/design/toggle | name match |
   ```

   If there are unmapped DS components, add:
   > Some DS components don't have Code Connect mappings yet. To add them: open the component in the DS Figma file > Design Mode > Dev Resources > Link code.

### Phase 4: Offer next steps

After presenting the analysis, use `AskUserQuestion` to ask the user what they'd like to do:

- **Plan implementation** — enter plan mode to design the approach before writing code
- **Start implementing** — begin coding based on the analysis
- **Just the info** — no further action needed

**Before proceeding with Plan or Implement:** Assess whether you have enough context from the conversation, the design name, and what you already know about the codebase. If the design's purpose, trigger point, or placement in the app is reasonably clear (e.g., the frame name references a ticket, the conversation established the feature, or you can find the relevant page by name), proceed directly with a codebase search. If there's genuine ambiguity — the design could live in multiple places, requires business logic you can't infer, or the trigger isn't obvious — ask 1-2 targeted follow-up questions before diving in.

### Notes

- Code Connect mappings are created through the Figma UI, not programmatically.
- Mappings resolve on component **instances** in design files, not on variant definitions in the DS file.
- Always prefer existing patterns in the codebase over the generated code from `get_design_context`, which may not match project conventions.
