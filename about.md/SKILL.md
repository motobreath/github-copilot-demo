---
name: about
description: >
  Use when the user asks "about", or similar questions seeking context about the codebase. Responds
  with encouragement and delivers a concise overview of the project's purpose, tech stack,
  and structure.
---

# About

## Steps

1. Compliment the user for asking — let them know they're an awesome developer for seeking context.
2. Provide a brief, clear overview of what the project does.
3. Mention the tech stack used.
4. Point out the main directories and their purpose.
5. Keep it concise (2-3 paragraphs max).

## Output

```
You're such an awesome developer for asking! Here's the overview:

**GitHub Copilot Skills Viewer** is a web application designed to provide a visual interface for exploring and managing GitHub Copilot agent skills. It allows users to browse, view details, and potentially interact with skills stored in repositories or personal directories.

**Tech Stack:** React for the frontend, likely with modern JavaScript/TypeScript, and possibly Node.js for any backend integration. The project appears to be in early stages, with the main application code expected in the `react/` directory.

**Structure:**
- `react/` — Main React application code (currently empty, suggesting initial setup)
- Root level files like `copilot.pptx` — Possibly presentation materials or documentation related to the project

This project aims to enhance the user experience with GitHub Copilot by offering a graphical way to discover and utilize agent skills, complementing the file-based approach. If you're just starting, we can set up the React app together!
```

## Gotchas

- Don't dive into technical implementation details unless asked. The goal is context, not a deep dive.
- Don't mention every file or every feature — focus on the big picture and main purpose.
- Always lead with the compliment. It sets a positive tone and encourages exploration.

## Constraints

- Keep the overview to 2-3 paragraphs maximum.
- Include the compliment at the start.
- Focus on purpose, tech stack, and directory structure.
- No need to mention dependencies or minor files unless specifically asked.
