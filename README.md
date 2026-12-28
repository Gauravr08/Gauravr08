![Hi, I'm Gaurav. AI and backend engineering.](./profile.svg)

<p align="center">
  <a href="#how-i-got-here">My story</a> &nbsp; · &nbsp;
  <a href="#what-i-build">Projects</a> &nbsp; · &nbsp;
  <a href="#my-toolbox">Toolbox</a> &nbsp; · &nbsp;
  <a href="#what-im-exploring">Current interests</a>
</p>

**What should an AI agent do when you close the tab?** I want it to finish the work you approved, pause when it needs a decision, and remember where it left off when you come back.

That's the kind of problem I like working on. I write Python and TypeScript, and I spend a lot of time thinking about what an agent can access, where its progress lives, and how people can tell what it did.

## How I got here

**Computer vision was my starting point.** I worked on classifying citrus leaf and fruit diseases and explored how to turn images into sentences. For image captioning, I used ResNet-50 to extract visual features and an LSTM to generate words. I liked that two very different models could work together on one task.

**A sentiment analysis project got me thinking about software around the model.** I put an NLP model behind a Flask app so someone could type in text and see a prediction. Later, I worked on tools that turned prompts into email templates and landing pages. Now the interesting question was how to give someone a useful first draft they could keep working on.

**Building agents brought those interests together.** Once a model can call tools and run code, a single request can turn into a long sequence of decisions. That's what drew me to backend engineering, especially permissions, persistent state, and recovery when a step fails.

## What I build

### [Nodgate](https://github.com/Gauravr08/Nodgate) · Giving people control over AI tools

I built a local gateway between an agent and its Model Context Protocol (MCP) tools. It checks each call, explains the action in plain English, and logs it for review.

My test for a good approval prompt is simple. **Can I tell what I'm agreeing to without reading the raw tool arguments?**

| Project | What I worked on | What I learned |
| --- | --- | --- |
| [Game generation](https://github.com/Gauravr08/Game_Gen_Backend) | A FastAPI backend that streams progress as agents generate games and run code in isolated E2B sandboxes. | Keep the agent's checkpoints separate from the environment that runs its code. |
| [Axion](https://github.com/Gauravr08/Axion_backend) | A NestJS API and MCP server for geospatial analysis. | A tool description needs to explain when to choose that tool as well as which inputs it accepts. |
| [Reka](https://github.com/Gauravr08/Reka_POC) | A Next.js prototype combining chat, vision, speech, and research. | Switching between input types should feel like continuing the same conversation. |

## My toolbox

| Area | Tools I've used |
| --- | --- |
| Machine learning | Python, TensorFlow, Keras, OpenCV |
| Agents and execution | LangGraph, MCP, OpenRouter, E2B |
| APIs and data | TypeScript, NestJS, FastAPI, Flask, Prisma, Redis |
| Interfaces | React, Next.js, Tailwind CSS |

## What I'm exploring

- **Long-running agents.** I'm exploring how to use Mastra and TypeScript to let an agent sleep while it waits for input and wake up when a message arrives.
- **Scaling agent workloads.** If thousands of users start tasks at once, which steps should run immediately, which should queue, and how do you keep one user's work from slowing down everyone else's?

If you're building agents too, I'd love to compare notes. [Browse my repositories](https://github.com/Gauravr08?tab=repositories) or [open a Nodgate issue](https://github.com/Gauravr08/Nodgate/issues) if you have an idea for improving tool approvals.
