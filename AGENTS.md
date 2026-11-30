# Agent Instructions

The full technical reference for this repo is in [CLAUDE.md](CLAUDE.md). Read it before you change code.

## Process hygiene for agents

Long-running processes you start (dev servers, watchers, browsers, daemons) must not outlive your task. Other agents share this machine, and orphaned processes left running for days cause heavy swapping and slow everyone down.

### Start long-running processes only through your harness

- Start servers and watchers only through your harness's tracked background mechanism (Claude Code `run_in_background`, Codex background terminal, etc.). Never detach them with `nohup`, `&`/`disown`, `setsid`, `screen`/`tmux`, or `open -a`.
- In this repo that covers `npm run dev` (Vite renderer on `127.0.0.1:5183`, or `OPENWHISPR_DEV_SERVER_PORT`, plus Electron via `scripts/run-electron.js`), `npm run dev:renderer`, `npm run dev:main`, `npm start`, and any packaged build you launch from `dist/`.
- The Electron app spawns its own sidecars, each in its own process group on macOS and Linux: Qdrant (ports 6333–6350), llama-server (8221–8240), whisper-server (8178–8199), the sherpa-onnx websocket servers (6006–6029), and the CLI bridge (8200–8219). It also spawns the ONNX utility process and the native mic and key listeners. To stop the app, quit it gracefully: Ctrl+C on the tracked `npm run dev` task, or Quit from the app menu or tray. That runs `will-quit` and stops the sidecars. If you have to SIGKILL Electron, the sidecars survive it, so kill them as well.

### Clean up before you finish

- Before you finish or hand back, stop everything you started and check that nothing is left behind:
  - No listener on ports you opened: `lsof -nP -iTCP -sTCP:LISTEN`. For this repo, look for 5183 and the sidecar ranges above.
  - No stray child processes: `pgrep -fl 'electron|vite|qdrant|llama-server|whisper-server|sherpa-onnx|concurrently'`. Kill only processes from your own worktree or task, not another agent's.
- If the user explicitly wants something kept running, say so in your final message and give its PID and port.

### Browsers

- agent-browser: use one session name per task or thread (for example the branch name) and reuse it for every step. Never start a new session per step. Run `agent-browser --session <name> close` when you are finished. Daemons also exit on their own when idle (`AGENT_BROWSER_IDLE_TIMEOUT_MS`), but don't rely on that.
- Don't launch your own Chrome or Chromium with `--remote-debugging-port` or `--user-data-dir`; use agent-browser. If you have to launch one, kill it before you finish. Electron's own `--remote-debugging-port` falls under the same rule: kill that Electron instance before you finish.

### Prefer one-shot commands

- Prefer one-shot commands over watch modes: `npm test`, `npm run lint`, `npm run typecheck`, `npm run build:renderer`, `vite build`, `tsc --noEmit`. Don't use `--watch`, and don't leave `npm run dev` running just to check that the code compiles.
- Cap test workers, because other agents share this machine. Use `node --test --test-concurrency=2 "test/**/*.test.js"` instead of the uncapped `npm test` when running the whole suite, or run a single file with `node --test test/helpers/<file>.test.js`. For tools that take a worker flag (`--maxWorkers=2` and similar), set it.
