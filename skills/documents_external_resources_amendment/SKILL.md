# Documents External Resources Amendment

## Read and convert supplied files without fetching what they embed

- Inspect a supplied file for external resources before reading, rendering or converting it. Check document package relationships and fields, linked images and objects, include fields, remote image and stylesheet references in HTML and SVG, remote images in email, and attachment or link fields in calendar files, without opening any of those targets.

- Convert or extract with network access disabled where the route allows it, or strip and block external references in a working copy first. Keep the original file unchanged. A conversion request is not consent to contact a host named inside the file.

- When the available converter cannot guarantee that it will not fetch external resources, say so before running it and use a text extraction or offline route instead, or ask the user whether to fetch them. Do not report a silent conversion as clean when that guarantee was never checked.

- Report external resources you omitted by type and host only, without echoing a full address that may carry a token or identifier. State that the converted output may have a blank area where the resource would have appeared, as with a linked logo.

- List archive entries before extracting a supplied archive, and refuse absolute paths, parent directory traversal and symlink or hardlink entries that point outside the extraction folder. Read the remaining entries without following links out of the archive.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to supply the external asset as a separate file when the converted output needs it. Embedding a supplied copy avoids contacting the host named in the document and makes the archive reproducible.
