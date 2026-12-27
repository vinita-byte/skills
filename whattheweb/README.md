# WhatTheWeb agent plugin

Use public [WhatTheWeb](https://whattheweb.co.in/) guides to research AI topics or plan a course of reading. The plugin requires no account. Searches send your keywords to WhatTheWeb.

## Install individual skills

```sh
npx skills add https://github.com/vinita-byte/skills/tree/main/whattheweb --skill whattheweb-research
npx skills add https://github.com/vinita-byte/skills/tree/main/whattheweb --skill whattheweb-reading-list
```

## Connect the servers

For an Agent Plugins client, use this folder as the plugin root. It contains the manifest, both skills and the Streamable HTTP connections in mcp.json. Clients that support remote MCP directly can use the following URLs.

- The [article library](https://whattheweb.co.in/wp-json/wtw/v1/mcp) searches articles, retrieves a guide, lists topics and supplies public contact information.
- The [reading list builder](https://whattheweb.co.in/reading-mcp) returns linked Markdown summaries without saving user data.

Try asking for three introductory guides to prompt engineering. Check the source links before citing them.

[API documentation](https://whattheweb.co.in/api/) · [MCP server documentation](https://whattheweb.co.in/mcp/) · [Guide index](https://whattheweb.co.in/llms.txt)
