# Semavex

Semavex is an AI reporting tool for SQL databases (PostgreSQL, SQL Server, MySQL, MariaDB). You ask in plain language, the AI model never writes the SQL, and each answer comes from a validated plan and leaves a record. It runs on your live database, so there is no warehouse to build.

[Vexon, the AI agent in Semavex](https://semavex.ai/en/vexon-ai), turns each question into a structured query plan. Semavex validates the plan against a whitelist and writes the SQL itself, with every filter value bound as a parameter. Semavex is built for numbers that get audited: each question is kept with who asked it, when and what it cost.

- Website: [semavex.ai](https://semavex.ai/en)
- Documentation: [semavex.ai/en/docs](https://semavex.ai/en/docs)
- What Semavex records for each question: [Auditable AI reporting](https://semavex.ai/en/auditable-ai-reporting)
- Ask your database from ChatGPT, Claude, Claude Code, VS Code or Cursor: [the MCP server guide](https://semavex.ai/en/mcp)
- En français : [semavex.ai/fr](https://semavex.ai/fr)

## Open source

[BlockFlow](https://github.com/semavex-ai/BlockFlow) is a free, open-source .NET library (Apache License 2.0) for PostgreSQL: encrypted fields and a tamper-evident history of every change. It is a preview, so its storage format and API can change before version 2.0.0. It is a separate project from the Semavex product. More on [semavex.ai/en/blockflow](https://semavex.ai/en/blockflow).

Contact: sales@semavex.ai
