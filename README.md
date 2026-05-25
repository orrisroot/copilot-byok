# copilot-byok

A BYOK (Bring Your Own Key) wrapper for the Copilot CLI. Selects a provider and model from a JSON configuration file, sets the required environment variables, and launches the `copilot` command.

## Directory Structure

```
copilot-byok/
├── copilot-byok              # Main wrapper script
├── copilot-byok.example.json # Sample configuration file
├── mock-copilot.sh           # Mock script that prints env vars
└── README.md
```

## Prerequisites

- **jq** is required (e.g., `sudo apt install jq`)
- **whiptail** or **dialog** is required for the interactive menu (e.g., `sudo apt install whiptail`)

## Usage

1. Copy and edit the sample configuration file:

```bash
cp copilot-byok.example.json copilot-byok.json
```

2. Place the configuration file in one of the following locations:
   - Current directory
   - `$HOME/.config/`

3. Run the wrapper:

```bash
./copilot-byok
```

4. Select a provider and model interactively.

## Configuration

See `copilot-byok.example.json` for reference. Each provider supports the following settings:

### Provider settings

| Key | Description | Environment Variable |
|---|---|---|
| `type` | Provider type | `COPILOT_PROVIDER_TYPE` |
| `base_url` | API endpoint | `COPILOT_PROVIDER_BASE_URL` |
| `api_key` | API key | `COPILOT_PROVIDER_API_KEY` |
| `offline` | Offline mode | `COPILOT_OFFLINE` |
| `max_prompt_tokens` | Default max prompt tokens | `COPILOT_PROVIDER_MAX_PROMPT_TOKENS` |
| `max_output_tokens` | Default max output tokens | `COPILOT_PROVIDER_MAX_OUTPUT_TOKENS` |

### Model settings

| Key | Description | Environment Variable |
|---|---|---|
| `model` | Model name | `COPILOT_MODEL` |
| `max_prompt_tokens` | Override max prompt tokens | `COPILOT_PROVIDER_MAX_PROMPT_TOKENS` |
| `max_output_tokens` | Override max output tokens | `COPILOT_PROVIDER_MAX_OUTPUT_TOKENS` |

> Model-level `max_prompt_tokens` / `max_output_tokens` override the provider-level defaults.

## Supported Providers

- **OpenAI** — GPT-4o, GPT-4 Turbo, etc.
- **Azure OpenAI** — GPT models on Azure
- **Anthropic** — Claude 3.5 Sonnet, Claude 3 Opus, etc.
- **Ollama / Unsloth Studio / etc.** — Any OpenAI API-compatible endpoint (local LLMs, etc.)

## Development Files

- **`mock-copilot.sh`** — A mock script that prints environment variables instead of launching the real Copilot CLI
