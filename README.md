# BuddyBot

BuddyBot is an early-stage interface prototype for a personal AI companion.

The current repository contains a React, Vite, and TypeScript starter dashboard. It is intended as a foundation for a future companion experience; it is not yet a fully connected AI assistant.

## Current status

- Dashboard interface prototype is present.
- Some displayed metrics and activity items are sample/static UI content.
- Several navigation and action elements are placeholders.
- A production AI backend, persistent memory service, and verified external integrations are not established by this repository's current implementation.

## Development

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Build the application:

```bash
npm run build
```

## Roadmap

1. Define the assistant's user journeys and permission boundaries.
2. Connect a server-side AI service without exposing provider secrets in the browser.
3. Add authenticated, user-owned persistence and auditable settings.
4. Replace sample metrics and placeholder controls with tested functionality.
5. Add automated tests and document deployment requirements.

## Safety and privacy principles

- Ask for approval before consequential actions.
- Keep provider credentials on trusted server-side infrastructure.
- Use least-privilege access and user-controlled integrations.
- Make automation visible, reviewable, and revocable.

This repository is a development prototype. Do not treat the dashboard as evidence that those future capabilities are already operational.
