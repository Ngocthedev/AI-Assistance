# AI-Assistance Plugin Wiki

A comprehensive Minecraft plugin for file translation, AI-powered chat, and server management using multiple AI providers.

---

## Table of Contents

1. [Installation](#installation)
2. [Getting API Keys](#getting-api-keys)
3. [AI Model IDs](#ai-model-ids)
4. [Configuration](#configuration)
5. [Commands](#commands)
6. [Permissions](#permissions)
7. [Features Overview](#features-overview)
8. [Troubleshooting](#troubleshooting)

---

## Installation

### Requirements

- **Minecraft Server**: Spigot/Paper 1.20.4+
- **Java**: 17 or higher
- **Disk Space**: 50MB+ for cache/history

### Steps

1. Download `AI-Assistance.jar`
2. Place it in your server's `plugins/` folder
3. Start/restart the server
4. Edit `plugins/AI-Assistance/apikeys.yml` with your API keys
5. Edit `plugins/AI-Assistance/config.yml` to customize settings
6. Run `/ais reload` to apply changes

---

## Getting API Keys

### OpenAI (GPT-4, GPT-3.5)

1. Visit [platform.openai.com](https://platform.openai.com/)
2. Sign up or log in
3. Go to **API Keys** section
4. Click **"Create new secret key"**
5. Copy the key (starts with `sk-`)
6. Add to `apikeys.yml` under `OpenAI.keys`

**Pricing**: Pay-per-use, approximately $0.01-0.06 per 1K tokens

---

### Google Gemini

1. Visit [aistudio.google.com](https://aistudio.google.com/)
2. Sign in with Google account
3. Click **"Get API Key"**
4. Create new API key or use existing project
5. Copy the key
6. Add to `apikeys.yml` under `Google.keys`

**Pricing**: Free tier available (limited requests/day), paid plans for higher usage

---

### Anthropic (Claude)

1. Visit [console.anthropic.com](https://console.anthropic.com/)
2. Create an account
3. Go to **API Keys**
4. Click **"Create Key"**
5. Copy the key (starts with `sk-ant-`)
6. Add to `apikeys.yml` under `Anthropic.keys`

**Pricing**: Pay-per-use, approximately $0.008-0.024 per 1K tokens

---

### MistralAI

1. Visit [console.mistral.ai](https://console.mistral.ai/)
2. Create an account
3. Go to **API Keys** section
4. Generate new API key
5. Copy the key
6. Add to `apikeys.yml` under `MistralAI.keys`

**Pricing**: Pay-per-use, generally cheaper than OpenAI

---

### Groq (Fast Inference)

1. Visit [console.groq.com](https://console.groq.com/)
2. Create an account
3. Navigate to **API Keys**
4. Create new API key
5. Copy the key
6. Add to `apikeys.yml` under `Groq.keys`

**Pricing**: Free tier with generous limits, very fast inference

---

### DeepSeek

1. Visit [platform.deepseek.com](https://platform.deepseek.com/)
2. Register/login
3. Go to API management
4. Create API key
5. Copy the key
6. Add to `apikeys.yml` under `DeepSeek.keys`

**Pricing**: Competitive pricing, good for coding tasks

---

### OpenRouter (Multi-Model Gateway)

1. Visit [openrouter.ai](https://openrouter.ai/)
2. Sign up with email or OAuth
3. Go to **Keys** section
4. Create new key
5. Copy the key (starts with `sk-or-`)
6. Add to `apikeys.yml` under `OpenRouter.keys`

**Benefit**: Access to 100+ models through single API key

---

### Brave Search API (Web Search)

1. Visit [brave.com/search/api](https://brave.com/search/api/)
2. Create an account
3. Subscribe to free tier (2000 queries/month)
4. Copy your API key
5. Add to plugin configuration for web search features

---

## AI Model IDs

### OpenAI Models

| Model ID          | Description            | Best For                     |
| ----------------- | ---------------------- | ---------------------------- |
| `gpt-4`         | Most capable GPT-4     | Complex translations, coding |
| `gpt-4-turbo`   | Faster GPT-4 variant   | Balance of speed/quality     |
| `gpt-4o`        | Latest optimized model | Best overall performance     |
| `gpt-4o-mini`   | Cost-efficient version | Budget-friendly tasks        |
| `gpt-3.5-turbo` | Fast and cheap         | Simple translations          |

---

### Google Gemini Models

| Model ID             | Description     | Best For          |
| -------------------- | --------------- | ----------------- |
| `gemini-pro`       | Standard Gemini | General tasks     |
| `gemini-1.5-pro`   | Latest Gemini   | Complex reasoning |
| `gemini-1.5-flash` | Fast variant    | Quick responses   |

---

### Anthropic Claude Models

| Model ID                       | Description   | Best For         |
| ------------------------------ | ------------- | ---------------- |
| `claude-3-opus-20240229`     | Most capable  | Complex analysis |
| `claude-3-sonnet-20240229`   | Balanced      | Daily tasks      |
| `claude-3-haiku-20240307`    | Fast/cheap    | Simple tasks     |
| `claude-3-5-sonnet-20241022` | Latest Sonnet | Best balance     |

---

### MistralAI Models

| Model ID             | Description        | Best For           |
| -------------------- | ------------------ | ------------------ |
| `mistral-small`    | Fast and efficient | Quick translations |
| `mistral-medium`   | Balanced           | General use        |
| `mistral-large`    | Most capable       | Complex tasks      |
| `codestral-latest` | Coding focused     | Code-related tasks |

---

### Groq Models

| Model ID                    | Description    | Best For          |
| --------------------------- | -------------- | ----------------- |
| `llama-3.1-70b-versatile` | Large Llama    | Complex tasks     |
| `llama-3.1-8b-instant`    | Fast Llama     | Quick responses   |
| `mixtral-8x7b-32768`      | Mixtral model  | General use       |
| `gemma2-9b-it`            | Google's Gemma | Lightweight tasks |

---

### OpenRouter (Use any model)

OpenRouter supports 100+ models. Format: `provider/model-name`

Examples:

- `openai/gpt-4`
- `anthropic/claude-3-opus`
- `meta-llama/llama-3.1-70b-instruct`
- `google/gemini-pro-1.5`

---

## Configuration

### apikeys.yml Structure

```yaml
# Provider Configuration Template
OpenAI:
  keys:
    - "sk-your-api-key-here"
    - "sk-second-key-for-rotation"  # Optional
  selection_method: round_robin
  base_url: ""  # Leave empty for default

Google:
  keys:
    - "your-google-api-key"
  selection_method: round_robin
  base_url: ""

# Add more providers as needed...
```

**Key Selection Methods:**

- `round_robin` - Rotates through keys evenly
- `random` - Randomly selects a key

---

### config.yml Key Sections

#### Translation AI Settings

```yaml
translation_ai:
  provider: OpenAI          # Primary AI provider
  model: gpt-4              # Model to use
  fallback_provider: Google # Backup if primary fails
  fallback_model: gemini-pro
  temperature: 0.3          # Lower = more consistent
  max_tokens: 4000          # Max response length
```

#### Chat AI Settings

```yaml
chat_ai:
  use_separate_provider: false  # Use different AI for chat
  provider: OpenAI
  model: gpt-4
  temperature: 0.7              # Higher = more creative
  max_tokens: 1000
```

#### Coding/Agent AI Settings

```yaml
coding_ai:
  use_separate_provider: false
  provider: OpenAI
  model: gpt-4
  fallback_provider: Anthropic
  fallback_model: claude-3-sonnet-20240229
  temperature: 0.2              # Low for precise coding
  max_tokens: 8000
```

---

## Commands

### Main Command: `/ais` (Aliases: `/aiassistance`, `/assistance`)

| Subcommand        | Usage                              | Description                   |
| ----------------- | ---------------------------------- | ----------------------------- |
| `help`          | `/ais help`                      | Show help message             |
| `provider list` | `/ais provider list`             | List available AI providers   |
| `provider set`  | `/ais provider set <provider>`   | Set active provider           |
| `model list`    | `/ais model list`                | List available models         |
| `model set`     | `/ais model set <model>`         | Set active model              |
| `status`        | `/ais status`                    | View plugin status            |
| `stats`         | `/ais stats`                     | View performance & cost stats |
| `cache`         | `/ais cache`                     | View cache statistics         |
| `cache clear`   | `/ais cache clear`               | Clear translation cache       |
| `history`       | `/ais history [count]`           | View translation history      |
| `history clear` | `/ais history clear`             | Clear history                 |
| `batch`         | `/ais batch <folder> <language>` | Batch translate folder        |
| `cancel`        | `/ais cancel`                    | Cancel current translation    |
| `reload`        | `/ais reload`                    | Reload configuration          |
| `languages`     | `/ais languages`                 | List supported languages      |

---

### Translation Command: `/aistranslate` (Aliases: `/translate`, `/tr`)

**Usage**: `/aistranslate <file> <language>`

**Example**: `/aistranslate messages.yml es` - Translates to Spanish

**Supported Languages**:
`en`, `es`, `fr`, `de`, `it`, `pt`, `ru`, `zh`, `ja`, `ko`, `ar`, `hi`, `nl`, `pl`, `tr`, `vi`, `th`, `id`

---

### Chat Command: `/aichat` (Aliases: `/ai`, `/chat`)

| Subcommand    | Usage                 | Description                |
| ------------- | --------------------- | -------------------------- |
| `<message>` | `/aichat Hello AI`  | Chat with AI assistant     |
| `clear`     | `/aichat clear`     | Clear your chat history    |
| `info`      | `/aichat info`      | View chat settings         |
| `knowledge` | `/aichat knowledge` | View knowledge base status |

**Restricted vs Unrestricted Mode**:

- **Restricted** (default): AI only answers server-related questions
- **Unrestricted** (with permission): Full AI capabilities, can discuss any topic

**AI Research Tools** (Read-Only):

The `/aichat` command includes research-only tools for investigating server issues:

| Tool | Description |
| ---- | ----------- |
| `READ_LOGS` | Read recent server log entries |
| `SEARCH_LOGS` | Search logs for specific patterns |
| `GET_ERRORS` | Get ERROR level log entries |
| `GET_WARNINGS` | Get WARNING level log entries |
| `LIST_CONFIGS` | List config files for a plugin |
| `READ_CONFIG` | Read a plugin's config file |
| `EDIT_KNOWLEDGE` | Edit knowledge base files (OP only) |

> **Note**: `/aichat` is for research only. For server management (commands, config edits), use `/aiadmin`.

---

### Admin Agent Command: `/aiadmin` (Aliases: `/aiagent`, `/adminai`)

| Subcommand    | Usage                                | Description                  |
| ------------- | ------------------------------------ | ---------------------------- |
| `<request>` | `/aiadmin Edit the config file...` | Request AI to perform action |
| `clear`     | `/aiadmin clear`                   | Clear agent session          |
| `info`      | `/aiadmin info`                    | View agent info              |

**AI Agent Tools** (Full Server Management):

The `/aiadmin` command provides FULL server management capabilities through AI-powered tools:

| Tool | Description | Example Request |
| ---- | ----------- | --------------- |
| `EXECUTE_COMMAND` | Execute ANY server command | "Give player Notch 64 diamonds" |
| `READ_CONFIG` | Read plugin configuration files | "Show me the Essentials config" |
| `EDIT_CONFIG` | Modify plugin configuration values | "Set debug to true in config" |
| `LIST_CONFIGS` | List all config files for a plugin | "What configs does Essentials have?" |
| `READ_LOGS` | Read recent server log entries | "Show me the last 100 log lines" |
| `SEARCH_LOGS` | Search logs for patterns | "Find all mentions of 'PlayerName' in logs" |
| `GET_ERRORS` | Get ERROR level log entries | "Show me recent errors" |
| `GET_WARNINGS` | Get WARNING level log entries | "Are there any warnings in the logs?" |

**Example Requests**:
- `"Give player Steve 64 diamonds"` → Executes `/give Steve diamond 64`
- `"Ban player Griefer123 for hacking"` → Executes `/ban Griefer123 hacking`
- `"Check the server logs for errors"` → Reads and analyzes error logs
- `"Change spawn-monsters to false in server.properties"` → Edits config
- `"List all plugins on the server"` → Executes `/plugins`
- `"Reload the Essentials plugin"` → Executes `/essentials reload`

---

### Chat Translation Command: `/chattranslate` (Aliases: `/ct`, `/chatt`)

| Subcommand | Usage                             | Description                  |
| ---------- | --------------------------------- | ---------------------------- |
| `set`    | `/chattranslate set <language>` | Set preferred language       |
| `toggle` | `/chattranslate toggle`         | Toggle auto-translation      |
| `status` | `/chattranslate status`         | View current settings        |
| `optout` | `/chattranslate optout`         | Stop receiving translations  |
| `optin`  | `/chattranslate optin`          | Start receiving translations |

---

## Permissions

### Wildcard Permission

| Permission         | Description            | Default |
| ------------------ | ---------------------- | ------- |
| `aitranslator.*` | Access to ALL features | OP      |

### Administrative Permissions

| Permission                   | Description                     | Default |
| ---------------------------- | ------------------------------- | ------- |
| `aitranslator.admin`       | Full admin access               | OP      |
| `aitranslator.admin.agent` | AI agent with server management | OP      |
| `aitranslator.reload`      | Reload configuration            | OP      |

### Translation Permissions

| Permission                       | Description             | Default |
| -------------------------------- | ----------------------- | ------- |
| `aitranslator.translate`       | Translate single files  | OP      |
| `aitranslator.translate.batch` | Batch translate folders | OP      |

### Chat Permissions

| Permission                         | Description                     | Default |
| ---------------------------------- | ------------------------------- | ------- |
| `aitranslator.chat`              | Use AI chat                     | OP      |
| `aitranslator.chat.unrestricted` | Chat without topic restrictions | OP      |
| `aitranslator.chat.knowledge`    | Access knowledge base in chat   | OP      |
| `aitranslator.chat.clearlog`     | Clear own chat history          | OP      |

### Other Permissions

| Permission                     | Description              | Default            |
| ------------------------------ | ------------------------ | ------------------ |
| `aitranslator.stats`         | View statistics          | OP                 |
| `aitranslator.history`       | View translation history | OP                 |
| `aitranslator.chattranslate` | Manage chat translation  | true (all players) |

---

## Features Overview

### Translation Features

- ✅ Multi-provider AI translation
- ✅ Automatic provider failover
- ✅ Placeholder preservation (`{player}`, `%variable%`)
- ✅ Color code preservation (`&a`, `§c`)
- ✅ Smart caching (reduces API costs)
- ✅ Batch translation for folders

### Chat Features

- ✅ AI-powered server assistant
- ✅ Knowledge base integration
- ✅ Chat history for context
- ✅ Restricted mode for players
- ✅ Unrestricted mode for admins

### AI Agent Features

- ✅ Config file editing
- ✅ Plugin analysis
- ✅ Command execution
- ✅ Web search for troubleshooting
- ✅ Checkpoint/rollback system

### Real-time Chat Translation

- ✅ Auto-detect player language
- ✅ Translate chat messages between players
- ✅ Per-player language preferences

---

## Troubleshooting

### Plugin Not Working

1. Check console for errors
2. Verify API keys are correct in `apikeys.yml`
3. Ensure Java 17+ is installed
4. Run `/ais reload` after config changes

### API Key Errors

- **Invalid Key**: Double-check key format
- **Rate Limited**: Wait or add more keys for rotation
- **Insufficient Credits**: Add billing to your AI provider account

### Translation Issues

- **Timeout**: Increase `api.timeout_seconds` in config
- **Missing Translations**: Check file is in `input/` folder
- **Wrong Format**: Verify file extension is supported

### Performance Issues

- Enable caching: `cache.enabled: true`
- Reduce chunk size for faster processing
- Use cheaper/faster models for bulk work

---

## File Structure

```
plugins/AI-Assistance/
├── config.yml           # Main configuration
├── apikeys.yml          # API keys (keep private!)
├── train.txt            # Custom translation prompts
├── cache/               # Translation cache
├── input/               # Files to translate
├── output/              # Translated files
├── logs/                # Error logs
├── checkpoints/         # Agent rollback points
└── data/
    └── history.json     # Translation history
```

---

## Support

For issues or feature requests:

- Check console logs for detailed error messages
- Ensure all dependencies are up to date
- Verify API provider status at respective dashboards

---

*AI-Assistance Plugin v1.8*

