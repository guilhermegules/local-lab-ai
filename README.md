# local-lab-ai

Idempotent Ansible repository to provision and manage a **100% local and offline** LLM inference server on your home network using **Ollama**, **LiteLLM Proxy** (unified gateway with local authentication), and **Open WebUI**.

## Target Hardware & OS

- **CPU:** AMD Ryzen 5
- **RAM:** 16 GB
- **GPU:** NVIDIA GTX 1660 Super (6 GB VRAM)
- **OS:** Omarchy (Arch Linux-based, with proprietary NVIDIA drivers pre-installed on the host)

## Architecture

```text
Client / IDE / Open WebUI (:3000)
          │
          ▼  (Bearer Token: LITELLM_MASTER_KEY)
   LiteLLM Proxy (:4000)
          │
          ▼  (internal Docker network, no port exposed on host)
     Ollama (GPU)
```

- **Ollama:** Isolated within the internal Docker network (port `11434` is not exposed on the host or in UFW), tuned for **6 GB VRAM** (`OLLAMA_MAX_LOADED_MODELS=1`, `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KEEP_ALIVE=1h`).
- **LiteLLM Proxy:** OpenAI-compatible gateway bound to `0.0.0.0:4000`, authenticated via `LITELLM_MASTER_KEY`, running without an external database and with telemetry disabled (`telemetry: false`).
- **Open WebUI:** Chat interface bound to `0.0.0.0:3000` (`WEBUI_AUTH=True`), connected exclusively to LiteLLM (`ENABLE_OLLAMA_API=False`).
- **OpenCode (CLI / Terminal Agent):** Installed and pre-configured on the server (`~/.config/opencode/opencode.json`) for LLM chat, file editing, and terminal command execution (`agy`-style), connected to the local LiteLLM instance.
- **Herdr (Agent Multiplexer):** Installed on the server (`~/.local/bin/herdr`) to manage persistent CLI agent sessions (such as `opencode`) over SSH, featuring state tracking and detach/reattach support.
- **T3 Code (`t3`):** Installed on the server to orchestrate CLI agents (such as `opencode`) across isolated Git worktrees via CLI or web UI.

## Repository Structure

```text
.
├── group_vars/
│   └── all.yml
├── templates/
│   ├── docker-compose.yml.j2
│   ├── litellm_config.yaml.j2
│   └── opencode.json.j2
├── inventory.ini
├── playbook.yml
└── README.md
```

## Prerequisites

### Target Server
- Omarchy (Arch Linux-based) with proprietary NVIDIA drivers installed (working `nvidia-smi`).
- SSH access (`sshd` enabled) with `sudo` privileges.

### Control Machine
- Ansible (`>= 2.14`) and the `community.general` collection:

```bash
ansible-galaxy collection install community.general
```

## Configuration

1. Edit `inventory.ini` with your server's IP address and SSH user:

```ini
[llm_servers]
llm-host ansible_host=192.168.1.50 ansible_user=omarchy
```

2. Edit `group_vars/all.yml`:
   - Set `lan_subnet` to your local network CIDR (e.g., `192.168.1.0/24`).
   - Set a strong `litellm_master_key` to authenticate clients against LiteLLM.

### Pre-configured Model Aliases (6 GB VRAM)

| LiteLLM Alias | Ollama Model | Purpose |
| :--- | :--- | :--- |
| `coder` | `qwen2.5-coder:7b` | Coding and refactoring |
| `chat` | `qwen3:8b` | General reasoning and architecture |
| `autocomplete` | `qwen2.5-coder:3b` | Ultra-fast IDE autocomplete |
| `embeddings` | `nomic-embed-text` | Local embeddings for RAG |

## Usage

From the control machine, run:

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass
```

Once finished:
- **Open WebUI:** `http://<SERVER_IP>:3000`
- **LiteLLM Gateway (OpenAI-compatible):** `http://<SERVER_IP>:4000/v1`
- **OpenCode (Terminal Agent over SSH):** SSH into the server, navigate to your project directory, and run `opencode` (use `/models` to switch between `coder` and `chat`).
- **Herdr (Persistent Agent Sessions over SSH):** On the server, run `herdr` to open the multiplexer and run `opencode` instances in parallel without losing progress if the SSH connection drops.
- **T3 Code (Agent Control Plane):** On the server, run `t3` inside a project directory to orchestrate `opencode` threads across isolated worktrees.

### OpenCode on Client Workstation (Optional)

To run `opencode` on your local machine pointing to the server, install `opencode` (`sudo pacman -S opencode` on Arch/Omarchy) and create `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "local-lab-ai": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Local Lab AI (LiteLLM)",
      "options": {
        "baseURL": "http://<SERVER_IP>:4000/v1",
        "apiKey": "<LITELLM_MASTER_KEY>"
      },
      "models": {
        "coder": {
          "name": "Coder (Qwen 2.5 Coder 7B)"
        },
        "chat": {
          "name": "Chat (Qwen 3 8B)"
        }
      }
    }
  },
  "model": "local-lab-ai/coder"
}
```

## Integration Examples

Replace `<SERVER_IP>` with your server's IP address and `<LITELLM_MASTER_KEY>` with the key defined in `group_vars/all.yml`.

### Python (`openai` SDK)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://<SERVER_IP>:4000/v1",
    api_key="<LITELLM_MASTER_KEY>",
)

response = client.chat.completions.create(
    model="coder",
    messages=[
        {"role": "system", "content": "You are a senior software engineer."},
        {"role": "user", "content": "Write a simple CSV parser in Python."},
    ],
)

print(response.choices[0].message.content)
```

### Python (`litellm` SDK)

```python
from litellm import completion

response = completion(
    model="openai/chat",
    api_base="http://<SERVER_IP>:4000/v1",
    api_key="<LITELLM_MASTER_KEY>",
    messages=[{"role": "user", "content": "Explain CQRS concisely."}],
)

print(response.choices[0].message.content)
```

### TypeScript (`ai` / Vercel AI SDK)

```typescript
import { createOpenAI } from "@ai-sdk/openai";
import { generateText } from "ai";

const localGateway = createOpenAI({
  baseURL: "http://<SERVER_IP>:4000/v1",
  apiKey: "<LITELLM_MASTER_KEY>",
});

const { text } = await generateText({
  model: localGateway("coder"),
  prompt: "Write a TypeScript function to validate a UUID v4.",
});

console.log(text);
```

### VS Code: Continue (`~/.continue/config.yaml`)

```yaml
name: Local Lab AI
version: 0.0.1
schema: v1

models:
  - name: Coder (Qwen 2.5 Coder 7B)
    provider: openai
    model: coder
    apiBase: http://<SERVER_IP>:4000/v1
    apiKey: <LITELLM_MASTER_KEY>
  - name: Chat (Qwen 3 8B)
    provider: openai
    model: chat
    apiBase: http://<SERVER_IP>:4000/v1
    apiKey: <LITELLM_MASTER_KEY>
  - name: Autocomplete (Qwen 2.5 Coder 3B)
    provider: openai
    model: autocomplete
    apiBase: http://<SERVER_IP>:4000/v1
    apiKey: <LITELLM_MASTER_KEY>
    roles:
      - autocomplete
  - name: Embeddings (Nomic)
    provider: openai
    model: embeddings
    apiBase: http://<SERVER_IP>:4000/v1
    apiKey: <LITELLM_MASTER_KEY>
    roles:
      - embed
```

### VS Code: Cline

In the **Cline** extension settings:
1. Under **API Provider**, select **OpenAI Compatible**.
2. Set **Base URL** to `http://<SERVER_IP>:4000/v1`.
3. Set **API Key** to `<LITELLM_MASTER_KEY>`.
4. Set **Model ID** to `coder` or `chat`.

### Zed (`~/.config/zed/settings.json`)

In **Zed** (on a client workstation or Omarchy Desktop), add the `language_models` block to `~/.config/zed/settings.json`:

```json
{
  "language_models": {
    "openai_compatible": {
      "litellm": {
        "api_url": "http://<SERVER_IP>:4000/v1",
        "available_models": [
          {
            "name": "coder",
            "display_name": "Coder (Qwen 2.5 Coder 7B)",
            "max_tokens": 8192,
            "capabilities": {
              "tools": true,
              "images": false
            }
          },
          {
            "name": "chat",
            "display_name": "Chat (Qwen 3 8B)",
            "max_tokens": 8192,
            "capabilities": {
              "tools": true,
              "images": false
            }
          }
        ]
      }
    }
  }
}
```

Before launching Zed (or when prompted in the Agent Panel), export your LiteLLM key:

```bash
export LITELLM_API_KEY="<LITELLM_MASTER_KEY>"
```

### Orca (Desktop Workspace for Agents + Worktrees)

**Orca** (`orca-desktop.com`) orchestrates CLI agents (such as **OpenCode**) across isolated Git worktrees and integrates directly with **Zed** ("Open in Zed"):

- **Arch / Omarchy (via AUR):**
  ```bash
  yay -S stably-orca-bin
  ```
- **Generic Linux (AppImage):** download from `https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage`.
- **Using with this server:** configure **OpenCode** on your machine (as shown above) pointing to `http://<SERVER_IP>:4000/v1`, then select `opencode` as the agent inside Orca.

### T3 Code (Agent Control Plane / Desktop & CLI)

**T3 Code** (`pingdotgg/t3code`) manages CLI agent threads (including **OpenCode**) across isolated Git worktrees with inline diff review:

- **Arch / Omarchy (Desktop App via AUR):**
  ```bash
  yay -S t3code-bin
  ```
- **CLI / Linux / macOS:**
  ```bash
  curl -fsSL https://t3.codes/install.sh | sh
  # or via Node.js:
  npx t3@latest
  ```
- **Using with this server:** with **OpenCode** configured for `http://<SERVER_IP>:4000/v1`, run `t3`, open **Settings → Providers / Agents**, and select `opencode` (`coder` or `chat` models).
