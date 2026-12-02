<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gogorun1/gogorun1/main/tracklist-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gogorun1/gogorun1/main/tracklist-light.svg">
  <img alt="Career of Wenhan Ding, product builder, as the track list on the back of a record sleeve, newest first. Side A, build: 1st place in the Cursor Track at RAISE Summit Hackathon with BuildHalo (July 2026), MiniMax Excellence Award at GOSIM Agentic Hackathon Paris with GraftGuard (May 2026), 3rd place at the Google DeepMind × Cerebral Valley Hackathon with VibeCheck (March 2026), software engineering at 42 Paris, core curriculum completed (2024 to now). Side B, design: Consultant at Tencent, Amsterdam (2024), Product Designer at Hellobike, Shanghai (2021 to 2023), MA Service Design with Distinction at London College of Communication, UAL (2021), Product Designer at Shanghai ZHENLI (2018 to 2019), BEng Industrial and Product Design at Hunan University (2018)." src="https://raw.githubusercontent.com/gogorun1/gogorun1/main/tracklist-light.svg">
</picture>

Product builder in Paris. I take AI products from an idea to a working demo: I define what the product does, design how people use it, and build it in TypeScript and Python. I came to this from product design (shared bikes at Hellobike, an MA in service design) and finished the core curriculum at 42 Paris.

## Featured work

Each row says which part is mine.

| Repository | What it does |
|---|---|
| [AssembleAI](https://github.com/gogorun1/AssembleAI) | **BuildHalo**, a voice-first 3D assembly copilot. You ask a question while your hands are on the parts, and the answer shows up on a 3D model of the furniture, one manual step at a time (all 14 steps of an IKEA BILLY manual). **1st place, Cursor Track, RAISE Summit Hackathon 2026.** [Live demo](https://buildhalo.vercel.app/). *Mine: the original idea, and the interface in React and TypeScript, meaning the manual-style steps, the 3D camera framing, the demo fallback, the presenter controls, and the Playwright and CI checks.* |
| [Graft-Guard](https://github.com/gogorun1/Graft-Guard) | **GraftGuard**, a tool layer that compiles stable web workflows into typed, cached, guarded tools, so an agent acts through explicit actions and waits for a person at set points. Runs as a Chrome side panel over a legacy ERP demo. **MiniMax Excellence Award, GOSIM Agentic Hackathon Paris.** *Mine: the concept and most of the build (59 of 67 commits), covering the workflow compiler, the guard and replay engines, task planning and the side-panel UI.* |
| [Chat42](https://github.com/gogorun1/Chat42) | A campus cat-sighting map, built as 42's `ft_transcendence` by a team of five: photo upload with a zero-shot cat detector, a zone map that updates in real time, and Moulinette, an AI persona that writes diary entries and answers questions from the real sighting data (FastAPI, React, WebSocket, Docker). *Mine: product management and the AI backend in Python, covering the Gemini client, diary generation, streaming Q&A and the cat detection.* |
| [DemoMaster](https://github.com/gogorun1/DemoMaster) | Turns one GitHub repository into a narrated product pitch video. Gemini agents read the repo, plan the flow, write the pitch and judge it; Playwright records real browser footage; the script is then rewritten against what was captured. Built for the AI Agent Olympics format at Milan AI Week. *Solo: the agent pipeline, the capture runner and the Next.js app.* |
| [vibecheck](https://github.com/gogorun1/vibecheck) | **VibeCheck**, an AI-assisted review of a product's onboarding. Every finding states its evidence, the impact on the user and a recommendation, and says whether the evidence was seen in a screenshot or measured on the page. **3rd place, Google DeepMind × Cerebral Valley Hackathon.** [Live demo](https://vibecheck-agent.fly.dev/). *Mine: the product concept, the four dimensions it judges (clarity, friction, user confidence, usefulness) and the shape of the suggestions.* |
| [mushroom](https://github.com/gogorun1/mushroom) | A seasonal mushroom trainer for Île-de-France, made for my own use and written in Chinese. It ranks the edible species in season by month, forest and habitat from iNaturalist research-grade observations, and ties each one to its dangerous look-alikes. Lessons, a 10-question quiz, an illustrated glossary and 3D scans. [Live site](https://gogorun1.github.io/mushroom/). *Solo, built with coding agents.* |

## More prototypes

| Repository | What it does |
|---|---|
| [RoomPilot](https://github.com/gogorun1/RoomPilot) | A copilot for live conversations: it transcribes speech, keeps the evidence visible, and suggests the next move only when an exact quote supports it (OpenAI Realtime, with a GLiNER2 gate). Built at the {Tech: Europe} Paris AI Hackathon, May 2026. |
| [AccessBridge](https://github.com/gogorun1/AccessBridge) | An accessibility incident-response agent for public-service teams. It runs a critical journey as a specific persona, reproduces assistive-technology blockers, proposes repairs and packages the evidence for a GitLab issue or merge request. *Solo.* |
| [HermesHackathon](https://github.com/gogorun1/HermesHackathon) | **AI BAR**, a browser game: sneak into an AI-only Paris bar and convince four bots that you belong. [Play it](https://gogorun1.github.io/HermesHackathon/). *Solo.* |
| [voodoo-hackathon](https://github.com/gogorun1/voodoo-hackathon) | **Marble Sort!**, a marble-sorting puzzle game for the browser, built by a team of three at the Voodoo × Unaite × Anthropic AI + Game Hackathon. |
| [AgentCheck](https://github.com/gogorun1/AgentCheck) | **AgenTick**, a demo of agent procurement: an orchestrator sends a request for quotes to marketplace agents, collects bids and trial samples, the user picks a winner, and payment is released with World human verification and a Hedera audit trail. Team of three. |
| [OpportunityOS](https://github.com/gogorun1/OpportunityOS) | A template for a personal opportunity system on Notion: an agent does the career and company research and prepares the evidence, and you approve every external action. |

## 42 Paris

Core curriculum completed, in C, C++ and Docker: [minishell](https://github.com/gogorun1/minishell) (a bash-like shell, pair project), [push_swap](https://github.com/gogorun1/push_swap), [pipex](https://github.com/gogorun1/pipex), [Get_next_line](https://github.com/gogorun1/Get_next_line), [cpp](https://github.com/gogorun1/cpp) (C++ modules) and [inception](https://github.com/gogorun1/inception) (NGINX, WordPress and MariaDB, each in its own container built from a custom Dockerfile).

## Competitions

European AI Championship, Paris, November 2026. On Task 1, localising invisible image watermarks, I trained segmentation networks for each watermarking method on synthetic composites. [Team repo](https://github.com/sinonchum/euro-ai-championship-paris).
