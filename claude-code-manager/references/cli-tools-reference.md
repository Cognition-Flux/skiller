# CLI & Tools Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/cli-reference · https://code.claude.com/docs/en/tools-reference · https://code.claude.com/docs/en/commands · https://code.claude.com/docs/en/env-vars · https://code.claude.com/docs/en/interactive-mode

## CLI Usage

```bash
claude [options] [prompt]
```

## CLI Flags

### Core Flags
| Flag | Description | Example |
|------|-------------|---------|
| `--model <model>` | Override model | `claude --model opus` |
| `--permission-mode <mode>` | Set permission mode | `claude --permission-mode auto` |
| `--allowedTools <tools>` | Comma-separated allowed tools | `claude --allowedTools "Bash,Edit,Read"` |
| `--print` / `-p` | Non-interactive mode (stdin → stdout) | `echo "explain" \| claude -p` |
| `--output-format <fmt>` | Output format: text, json, stream-json | `claude -p --output-format json` |
| `--verbose` | Verbose output | `claude --verbose` |
| `--bare` | Minimal headless mode (skip hooks, LSP, plugins) | `claude --bare` |

### Session Management
| Flag | Description | Example |
|------|-------------|---------|
| `--resume [id]` | Resume previous session | `claude --resume` |
| `--continue [id]` | Continue session (add to it) | `claude --continue` |
| `--name <name>` / `-n` | Name the session | `claude -n "feature-work"` |

### Agent & Execution
| Flag | Description | Example |
|------|-------------|---------|
| `--agent <name>` | Run specific agent | `claude --agent code-reviewer` |
| `--worktree` / `-w` | Run in isolated git worktree | `claude -w "fix bug"` |
| `--channels` | Enable channel server support | `claude --channels` |
| `--dangerously-load-development-channels` | Load dev channels | |

### System Prompt
| Flag | Description | Example |
|------|-------------|---------|
| `--system-prompt <prompt>` | Override system prompt | `claude --system-prompt "You are a..." -p` |
| `--append-system-prompt <text>` | Append to system prompt | `claude --append-system-prompt "Always use TypeScript"` |

### Authentication
| Flag | Description | Example |
|------|-------------|---------|
| `--console` | Use Anthropic Console auth | `claude --console` |
| `--login` | Force login flow | `claude --login` |

### Other
| Flag | Description |
|------|-------------|
| `--no-status-line` | Disable status line |
| `--sandbox` | Enable sandboxing |
| `--version` / `-v` | Show version |
| `--help` / `-h` | Show help |

## Built-in Tools (25+)

### File Operations

#### Read
Read file contents with line numbers.
```
Parameters: file_path (required), offset, limit, pages (for PDFs)
```

#### Edit
Exact string replacement in files.
```
Parameters: file_path (required), old_string (required), new_string (required), replace_all
```

#### Write
Create or overwrite a file.
```
Parameters: file_path (required), content (required)
```

#### Glob
Find files by glob pattern.
```
Parameters: pattern (required), path (optional directory)
```

#### Grep
Search file contents with regex (ripgrep-based).
```
Parameters: pattern (required), path, glob, type, output_mode, context, -A, -B, -C, -i, -n, head_limit, offset, multiline
```

#### NotebookEdit
Edit Jupyter notebook cells.
```
Parameters: notebook_path, cell_index, new_source, cell_type
```

### Execution

#### Bash
Execute shell commands.
```
Parameters: command (required), timeout, run_in_background, description
```

### Web

#### WebFetch
Fetch URL content.
```
Parameters: url (required), headers, method, body
```

#### WebSearch
Search the web.
```
Parameters: query (required), max_results
```

### Communication

#### AskUserQuestion
Ask the user a question and wait for response.
```
Parameters: question (required)
```

#### SendMessage
Send message to a named agent or teammate.
```
Parameters: to (required), message (required)
```

### Task Management

#### TodoWrite
Create/update structured task list.
```
Parameters: todos (required) — array of {content, status, activeForm}
```

#### Agent
Spawn a subagent for complex tasks.
```
Parameters: prompt (required), description, name, subagent_type, mode, model, isolation, run_in_background
```

### Planning

#### ExitPlanMode
Exit plan mode and switch to implementation.
```
Parameters: none
```

### Tool Discovery

#### ToolSearch
Find deferred tool schemas by name or keyword.
```
Parameters: query (required), max_results
```

#### Skill
Invoke a skill by name.
```
Parameters: skill (required), args (optional)
```

### Scheduling

#### CronCreate
Create a scheduled task.
```
Parameters: schedule, prompt, name
```

#### CronDelete
Delete a scheduled task.
```
Parameters: id (required)
```

#### CronList
List all scheduled tasks.
```
Parameters: none
```

## Slash Commands

| Command | Description |
|---------|-------------|
| `/help` | Show help |
| `/clear` | Clear conversation |
| `/compact` | Compact context window |
| `/model` | Switch model |
| `/effort` | Set effort level (low/medium/high/max) |
| `/fast` | Toggle fast mode (2.5x faster) |
| `/config` | Open configuration picker |
| `/voice` | Toggle voice dictation |
| `/sandbox` | Toggle sandboxing |
| `/plugin` | Plugin management |
| `/loop <interval> <cmd>` | Recurring command (e.g., `/loop 5m /status`) |
| `/remote-control` | Bridge to claude.ai/code |
| `/resume` | Resume previous session |
| `/continue` | Continue previous session |
| `/status` | Show session status |
| `/cost` | Show token usage and cost |
| `/doctor` | Diagnose configuration issues |
| `/permissions` | Show current permissions |
| `/memory` | Show/edit memory |
| `/skill-name` | Invoke a specific skill |

## Environment Variables (50+)

### Authentication
| Variable | Description |
|----------|-------------|
| `ANTHROPIC_API_KEY` | Direct API key |
| `ANTHROPIC_AUTH_TOKEN` | OAuth/bearer token |
| `ANTHROPIC_BASE_URL` | Custom API endpoint |

### Provider Selection
| Variable | Description |
|----------|-------------|
| `CLAUDE_CODE_USE_BEDROCK=1` | Use Amazon Bedrock |
| `CLAUDE_CODE_USE_VERTEX=1` | Use Google Vertex AI |
| `CLAUDE_CODE_USE_FOUNDRY=1` | Use Anthropic Foundry |

### Bedrock-Specific
| Variable | Description |
|----------|-------------|
| `ANTHROPIC_BEDROCK_BASE_URL` | Custom Bedrock endpoint |
| `AWS_REGION` | AWS region |
| `AWS_PROFILE` | AWS profile |
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `AWS_SESSION_TOKEN` | AWS session token |

### Vertex-Specific
| Variable | Description |
|----------|-------------|
| `ANTHROPIC_VERTEX_PROJECT_ID` | GCP project ID |
| `CLOUD_ML_REGION` | Vertex region |
| `ANTHROPIC_VERTEX_BASE_URL` | Custom Vertex endpoint |

### Model & Token Limits
| Variable | Description | Default |
|----------|-------------|---------|
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Max output tokens per response | Model default |
| `MAX_THINKING_TOKENS` | Max extended thinking tokens | Model default |
| `CLAUDE_CODE_MODEL` | Override model | Settings value |

### Telemetry & Monitoring
| Variable | Description |
|----------|-------------|
| `CLAUDE_CODE_ENABLE_TELEMETRY=1` | Enable OpenTelemetry export |
| `OTEL_METRICS_EXPORTER` | OTel metrics exporter (otlp, console, etc.) |
| `OTEL_LOGS_EXPORTER` | OTel logs exporter |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP endpoint URL |
| `OTEL_EXPORTER_OTLP_HEADERS` | OTLP headers |
| `DISABLE_TELEMETRY=1` | Disable all telemetry |
| `DISABLE_ERROR_REPORTING=1` | Disable error reporting |

### Behavior
| Variable | Description | Default |
|----------|-------------|---------|
| `CLAUDE_CODE_DISABLE_CRON` | Disable scheduled tasks | unset |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | Disable background tasks | unset |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | Stream idle timeout | 90000 |
| `ENABLE_TOOL_SEARCH` | Enable deferred tool loading | unset |

### Experimental
| Variable | Description |
|----------|-------------|
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | Enable agent teams |

### Proxy & Network
| Variable | Description |
|----------|-------------|
| `HTTP_PROXY` / `HTTPS_PROXY` | HTTP(S) proxy URL |
| `NO_PROXY` | Proxy bypass list |
| `NODE_TLS_REJECT_UNAUTHORIZED` | Disable TLS verification (not recommended) |

## Interactive Mode Features

- **Tab completion**: Complete file paths, commands, tool names
- **Shift+Tab**: Cycle permission modes
- **Cmd+T / Meta+T**: Toggle extended thinking
- **Up/Down arrows**: Navigate command history
- **Ctrl+C**: Cancel current operation
- **Ctrl+D**: Exit session
- **Escape**: Cancel current input
- **/**: Access slash commands

## Non-Interactive (Print) Mode

For scripting and automation:
```bash
# Simple prompt
echo "explain this code" | claude -p

# With file input
cat src/main.py | claude -p "review this code"

# JSON output
claude -p --output-format json "list all functions"

# Stream JSON output
claude -p --output-format stream-json "explain"

# With specific permission mode
claude -p --permission-mode bypassPermissions "fix the bug"

# With system prompt override
claude -p --system-prompt "You are a code reviewer" "review changes"
```

### Pipe Patterns
```bash
# Pipe code for review
git diff | claude -p "review these changes"

# Process multiple files
find . -name "*.py" -exec claude -p "check for bugs: $(cat {})" \;

# Chain with other tools
claude -p "generate test for auth.py" | tee tests/test_auth.py

# JSON parsing
claude -p --output-format json "list todos" | jq '.result'
```
