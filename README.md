# Hi, I'm Gaurav 👋

I build backends for AI applications, mostly in TypeScript and Python. I'm especially interested in what happens when an AI agent can take action. What should it be allowed to do on its own? When should it ask me first? And if it stops halfway through a task, how does it pick up where it left off?

I learn by building projects around questions like these. Here are a few lessons I've taken from them.

## What I've been learning

### A useful approval prompt tells you what's about to happen

In [Nodgate](https://github.com/Gauravr08/Nodgate), I built a local gateway that sits between an AI agent and its tools. It checks each tool call, explains it in plain English, and keeps a log. Working on it made me think about permissions from the user's side. If I have to read raw arguments to understand what I'm approving, the prompt still needs work.

### Saving progress and running code are separate problems

For my [game generation backend](https://github.com/Gauravr08/Game_Gen_Backend), I used LangGraph to keep track of an agent's progress and E2B sandboxes to run generated code in isolation. One design question I learned to ask early is **what needs to survive if the sandbox disappears?**

### A good tool starts with a clear question

With [Axion](https://github.com/Gauravr08/Axion_backend), I connected geospatial analysis to AI models through the Model Context Protocol (MCP). Building both the NestJS API and the MCP server taught me to think about two audiences. A developer needs to know how to call an endpoint. A model also needs enough context to choose the right tool for the question.

## Beyond the backend

I also experiment with how people interact with AI. In [Reka POC](https://github.com/Gauravr08/Reka_POC), I used Next.js to explore how chat, vision, speech, and research could fit together in one interface.

If you're exploring AI agents too, I'd love to hear where you draw the line between letting an agent work independently and asking for human approval.
