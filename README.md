# restaurant-voice-team

Node CLI and Express server that define eleven restaurant staff personas as ElevenLabs ConvAI voice agents, with a Railway deploy template; the lockfile is out of sync and it no longer installs.

## Status

archived

Development stopped on 2025-09-15 (`git log`: 9 commits between 2025-09-14 and 2025-09-15). On 2026-09-10, `npm ci` refuses to install because `package.json` and `package-lock.json` disagree, so nothing here can be run from a supported command. The code is kept for reference.

What does not work:

- `npm ci` exits with `EUSAGE`: the lockfile is missing `@tensorflow/tfjs-node`, `natural` and their dependencies, and pins `express@5.1.0` where `package.json` asks for `^4.18.2`. No `node_modules` is produced, so `npm start`, `npm run cli` and `npm test` cannot load their imports.
- `npm test` (`node --test`) picks up `test-setup.js`, which stops at once with `ERR_MODULE_NOT_FOUND: Cannot find package 'chalk'`.
- `src/integrations/square-pos.js` imports `square`, which is not in `package.json`.
- `railway.json` runs `npm install && npm run build`, but `package.json` has no `build` script.
- The Railway template button (`railway.app/new/template/CJSfyK`) redirects to `railway.com/deploy/CJSfyK`, which returns HTTP 404.
- The guides point at `https://your-app-name.railway.app`; no live host was ever recorded in the repository.
- No CI workflow exists. Dependabot PR #1 (tar-fs bump) is open and unmerged.

## Install and first run

Not maintained. No supported install path.

Tried on 2026-09-10 with Node 26.5.0 and npm 11.17.0:

    npm ci --ignore-scripts

Output (head):

    npm error code EUSAGE
    npm error `npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync.
    npm error Missing: @tensorflow/tfjs-node@4.22.0 from lock file
    npm error Invalid: lock file's express@5.1.0 does not satisfy express@4.22.2

    node --check server.js
    node --check src/cli/enhanced-cli.js
    node --check src/cli.js

All three files parse. That is the only thing that ran.

Not run: `npm install` (it would pull `@tensorflow/tfjs-node`, which downloads a native TensorFlow binary; the machine used today does not install TensorFlow), `npm start`, the CLI, the Docker build, and any ElevenLabs, Hugging Face, OpenAI or Square call (all keyed or paid).

## What runs today

Nothing is maintained. `node --check` parses the three entry files; nothing executes.

For reference, the tree contains:

- `src/agents/definitions.js`: eleven personas (Chef Sophia Romano, Marcus Washington, Isabella Dubois, Diego "Lightning" Rodriguez, Amara Johnson, Chen Wei, Raj Patel, Luna Martinez, Victor Stone, Zara Thompson, Oliver Kim), each with a role, specialties, personality text and a `voiceConfig`.
- `src/cli/enhanced-cli.js`: Commander CLI with `create`, `enrich`, `deploy`, `status`, `setup`, `test` and `export` commands. `src/convai/ConvAIManager.js` shells out to the `convai` binary and, if it is missing, runs `npm install -g @elevenlabs/convai-cli`.
- `server.js`: Express server that serves the repository root as static files (`index.html`, `voice-chat.html`, `intelligence-dashboard.html`, `test-voice-agents.html`, `demo-scenarios.html`), a `/health` route, `/api/agents` routes, and `/api/intelligence/*` routes for predict, forecast, optimize-staff, anomaly and learn. It opens a `ws` WebSocket server.
- `src/intelligence/PredictiveEngine.js`: builds a TensorFlow.js LSTM model in code. No training data, saved weights or evaluation exist in the repository.
- `src/psychology/`, `src/enrichment/`, `src/pipelines/`: personality scoring code that fetches rows from `huggingface.co` at runtime.
- `Dockerfile` (node:18-alpine), `railway.json`, `railway-template.json`, `vercel.json`, `deploy-production.sh`, and six markdown guides (`DEPLOYMENT_GUIDE.md`, `DEPLOYMENT_INSTRUCTIONS.md`, `deploy-railway.md`, `DEMO_VIDEO_SCRIPT.md`, `VISION_TIMELESS.md`, `README-v1.md`).

## Limits

- Not a working product. No voice agent was created, deployed or spoken to from this code since 2025-09-15, and none can be without repairing the lockfile and supplying an ElevenLabs key.
- The old README's figures (99.9% uptime, 85%+ prediction accuracy, "scales from startup to enterprise") have no test, log or benchmark in this repository. Treat them as withdrawn.
- The personality material (Big Five, MBTI and Enneagram labels, "psychological profiles", "emotional state tracking") is prompt text and lookup tables, not a validated instrument. Do not use it to assess real people or staff.
- The forecasting and staffing routes return output from an untrained model. Do not use them for scheduling, purchasing or hiring decisions.
- Where keys are set, audio and text go to ElevenLabs, Hugging Face, OpenAI and Square. No data handling promise is made.
- `ConvAIManager.js` installs a global npm package on the host when `convai` is absent. Read it before running.
- `.env.example` lists variable names only (`ELEVENLABS_API_KEY`, `HUGGINGFACE_TOKEN`, `OPENAI_API_KEY`, `DATABASE_URL`, and others). No secrets are committed.

## License and contact

MIT (see `LICENSE`, copyright 2025 "Restaurant Voice Agents").

Contact: michael@crowelogic.com
