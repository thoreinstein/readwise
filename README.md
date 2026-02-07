# Gemini Readwise Extension

This extension integrates [Readwise](https://readwise.io/) into the Gemini CLI using the Model Context Protocol (MCP). It allows you to search, retrieve, and synthesize your highlights and reading history directly from your terminal.

## Features

- **MCP Server**: Wraps the `@readwise/readwise-mcp` server.
- **Expert Librarian Skill**: A specialized agent persona (`expert-librarian`) that acts as your personal knowledge manager.
- **Slash Commands**: Quick commands to interact with your data.

## Prerequisites

- Gemini CLI installed.
- A Readwise account.
- A Readwise Access Token (Get it from [readwise.io/access_token](https://readwise.io/access_token)).

## Configuration

Set your Readwise access token as an environment variable:

```bash
export READWISE_TOKEN="your_token_here"
```

## Usage

### Skill: Expert Librarian

Activate the skill to enter a focused mode for knowledge management:

```bash
/skill expert-librarian
```

Once activated, you can ask questions like:

- "Find highlights about mental models."
- "Summarize my recent reading on architecture."
- "What did I highlight in 'The Mom Test'?"

### Slash Commands

The extension provides the following commands for quick access:

- `/readwise:books`: List your 10 most recent books/articles.
- `/readwise:search <query>`: Search your highlights for a specific term.
- `/readwise:daily`: Surface random highlights for inspiration/review.

## Installation

1.  Clone this repository.
2.  Link the extension to Gemini CLI:

```bash
gemini extensions install https://github.com/thoreinstein/readwise
```

