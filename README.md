# hello-bot

A hello-world agent on [Norns](https://github.com/nornscode/norns). Good starting point for seeing how workers and clients work with the [Python SDK](https://github.com/nornscode/norns-sdk-python).

## Run

Start a local Norns server:

```sh
brew install nornscode/tap/nornsctl
nornsctl dev up
```

Run `nornsctl dev status` (or read the output of `nornsctl dev up`) to get the
URL and API key. Both the worker and the client read `NORNS_API_KEY`; set
`NORNS_API_KEY=<that key>` (and `NORNS_URL` only if the port is not 4000) in a
`.env` file or export it. The worker also needs `ANTHROPIC_API_KEY`, which comes
from the [Anthropic console](https://console.anthropic.com/). The code does not
read `.env` itself; `.envrc` loads it under direnv (`direnv allow`), otherwise
export the variables.

Start the worker:

```sh
uv sync
uv run hello-worker
```

In another terminal, send a message:

```sh
uv run hello-client
```

## What it demonstrates

The client says "Hello!" without giving a name, so the agent calls the built-in
`ask_human` tool and pauses:

```
Agent asks: What's your name?
> Anson

Run 1: completed
Output: Hello Anson
```

Two things are worth noticing:

- **The run parks, it doesn't block.** `wait=True` returns as soon as the agent
  asks, because it can't make progress without you. The run sits at status
  `"waiting"` — you can kill the worker here and it picks up where it left off.
  Answering is just another message.
- **The conversation key matters.** It keeps every message pointed at the same
  agent process, so the answer reaches the agent that asked. Without one, each
  `send_message` starts a fresh run.

After you answer, the agent calls `wait` for 10 seconds before greeting you.
That's the durability demo: kill the worker during those 10 seconds, restart it,
and the run resumes from the event log rather than starting over.

## License

MIT
