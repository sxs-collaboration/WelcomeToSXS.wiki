# Setting up Claude Code via GitHub Copilot API

Claude Code and OpenAI Codex have become really powerful tools over the last 6 months, while GitHub Copilot CLI is currently (late February 2026) still lagging far behind. However, some usage skills and learning is required to get the most out of them. The goal of this wiki is to detail a method of setting up Claude Code and using it through the GitHub API. You can either install Claude Code directly from the Anthropic website or include it in a container. Given that the Anthropic usage costs money and you get some API calls free with GitHub for education, part of this guide is showing you how to link Claude Code to GitHub. Once you are proficient with Claude Code and if you run into the usage limits, it is probably worth paying for the Anthropic account ($17/month) since it allows for significantly more usage. I will use Apptainer for containerization, but Singularity has the exact same setup and these are essentially the same containerization systems.

First make sure you have a GitHub Education account, which gives you access to GitHub Pro for free. See [here](https://github.com/education) to upgrade your account.

To connect to GitHub Copilot serving the model access we will use the copilot-api package, https://github.com/ericc-ch/copilot-api. However, we will use it from a container since that's easy and keeps our environment clean.  Here is a apptainer file (name it `CopilotApi.def` for convenience):
<details>

```
Bootstrap: docker
From: ubuntu:24.04

%labels
    Author Nils Deppe
    Description Ubuntu + Node.js 20 + npm copilot-api

%environment
    export LANG=C.UTF-8
    export LC_ALL=C.UTF-8
    PATH="/usr/local/bin:${PATH}"

%post
    apt-get update

    # Install required packages from apt, then
    # Install Node.js 20 from NodeSource then
    # Clean up to reduce image size then
    # Install copilot-api globally
    apt-get install -y --no-install-recommends \
      curl ca-certificates gnupg2 \
    && curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && apt-get clean && rm -rf /var/lib/apt/lists/* \
    && npm install -g copilot-api

%runscript
    exec /bin/bash "$@"

%help
    Installs Node.js 20 and the npm package copilot-api on Ubuntu 22.04
    base.

    You can build the image using:
      apptainer build --fakeroot CopilotApi.sif CopilotApi.def

    You must first authenticate with GitHub by running:
      apptainer exec CopilotApi.sif copilot-api auth
    Follow the on-screen instructions to authenticate.

    Once authenticated you can launch the Copilot API using:
      apptainer exec CopilotApi.sif copilot-api start --proxy-env --wait \
        --port 4141 --listen 0.0.0.0:4141

    If you want a sandboxed run, use:
      apptainer exec -c \
        -B ~/.local/share/copilot-api:$HOME/.local/share/copilot-api \
        ~/CopilotApi.sif copilot-api start --proxy-env --wait \
        --port 4141 --listen 0.0.0.0:4141

    If you use singularity just replace apptainer with it.

    If you are running this on a shared system then it is highly recommended
    you find a unique port number to use.
```
</details>

Follow the instructions in the `%help` section of the definition file in the details section.

When you run the container with copilot-api you will see the available models list and the following output:
<details>

```shell
$ apptainer exec SpectreAi.sif copilot-api start --proxy-env --wait --port 41357 --listen 0.0.0.0:41357
The following have been reloaded with a version change:
ℹ Using VSCode version: 1.109.5
ℹ Logged in as nilsdeppe
ℹ Available models:
- claude-opus-4.6-fast
- claude-opus-4.6
- claude-sonnet-4.6
- gemini-3.1-pro-preview
- gpt-5.2-codex
- gpt-5.3-codex
- gpt-5-mini
- gpt-4o-mini-2024-07-18
- gpt-4o-2024-11-20
- gpt-4o-2024-08-06
- grok-code-fast-1
- gpt-5.1
- gpt-5.1-codex
- gpt-5.1-codex-mini
- gpt-5.1-codex-max
- text-embedding-3-small
- text-embedding-3-small-inference
- claude-sonnet-4
- claude-sonnet-4.5
- claude-opus-4.5
- claude-haiku-4.5
- gemini-3-pro-preview
- gemini-3-flash-preview
- gemini-2.5-pro
- gpt-4.1-2025-04-14
- oswe-vscode-prime
- oswe-vscode-secondary
- gpt-5.2
- gpt-41-copilot
- gpt-3.5-turbo-0613
- gpt-4
- gpt-4-0613
- gpt-4-0125-preview
- gpt-4o-2024-05-13
- gpt-4-o-preview
- gpt-4.1
- gpt-3.5-turbo
- gpt-4o-mini
- gpt-4
- gpt-4o
- gpt-4-o-preview
- text-embedding-ada-002

 ╭─────────────────────────────────────────────────────────────────────────────────────────────────╮
 │                                                                                                 │
 │  🌐 Usage Viewer: https://ericc-ch.github.io/copilot-api?endpoint=http://localhost:41357/usage  │
 │                                                                                                 │
 ╰─────────────────────────────────────────────────────────────────────────────────────────────────╯

➜ Listening on: http://localhost:41357/ (all interfaces)
```
</details>

Note that I haven't managed to get the usage viewer to work but it also doesn't matter too much since you can track it on the GitHub website and in Claude Code.

You now need to install Claude Code either directly or in a container. Here is a Apptainer build definition file for SpECTRE:
<details>

```
Bootstrap: docker
From: sxscollaboration/spectre:dev

%labels
    Author Nils Deppe
    Description SpECTRE development container that includes coding agents.
    Version dev

%environment
    # Keep runtime environment variables from the Dockerfile
    export DEVCONTAINER=true
    export EDITOR=emacs
    export VISUAL=emacs
    export LANG=C.UTF-8
    export LC_ALL=C.UTF-8
    # Because the default writable filesystem is only 64MB,
    # we make pip write to /tmp. This requires binding /tmp
    # to something container-specific. E.g.,
    #
    # CONTAINER_TMP=$(mktemp -d /tmp/$USER-claude-anthropic-XXXXXX)
    # mkdir -p "$CONTAINER_TMP"
    # apptainer shell --contain \
    #           -B "$CONTAINER_TMP":/tmp \
    #           -B ~/spectre_claude${num}:$HOME/spectre \
    #           -B ~/Claudes/Anthropic/.claude:$HOME/.claude \
    #           -B ~/Claudes/Anthropic/.claude.json:$HOME/.claude.json \
    #           -B ~/.config/gh:/home/claude/.config/gh:ro \
    #           -B ~/SpECTRE_AGENTS.md:$HOME/spectre/AGENTS.md:ro \
    #           --add-caps CAP_NET_RAW ~/SpectreAi.sif "$@"
    # rm -rf "$CONTAINER_TMP"
    export TMPDIR=/tmp
    export PIP_CACHE_DIR=/tmp/pip-cache
    export PIP_TEMP_DIR=/tmp/pip-tmp
    PATH="/usr/local/bin:${PATH}"

%post
    echo "=== Installing apt packages ==="
    apt-get update

    # Install base tools (curl/ca-certificates required before nodesource script)
    apt-get install -y --no-install-recommends \
      less git procps man-db unzip gnupg2 curl ca-certificates gh iputils-ping \
      netcat lynx dnsutils aggregate jq nano vim emacs-nox tmux screen \
      libopenmpi-dev paraview clang-tidy-16
    # Install clang and clangd. We want Claude Code to use clangd for finding
    # definitions, etc. to reduce LLM usage.
    add-apt-repository -y 'deb https://ppa.launchpadcontent.net/ubuntu-toolchain-r/test/ubuntu jammy main'
    wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add -
    add-apt-repository "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-21 main"
    apt-get update
    apt-get install -y clang-21 clangd-21 clang-tidy-21 gcc-12 gfortran-12 g++-12 libstdc++-12-dev
    ln -s /usr/bin/clangd-21 /usr/local/bin/clangd

    # Cleanup apt lists to reduce image size
    apt-get clean
    rm -rf /var/lib/apt/lists/*

    # Install Node.js 20 from NodeSource (this will install node and npm)
    echo "=== Installing Node.js 20 ==="
    curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
    apt-get install -y --no-install-recommends nodejs
    # Cleanup apt lists to reduce image size
    apt-get clean
    rm -rf /var/lib/apt/lists/*

    # Install global npm packages (Claude Code and codex)
    echo "=== Installing global npm packages ==="
    # If you want a different CLAUDE_CODE_VERSION at build-time, set CLAUDE_CODE_VERSION in the environment when building
    npm install -g "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}" || npm install -g @anthropic-ai/claude-code
    npm install -g @openai/codex || true
    npm install -g @github/copilot

    add-apt-repository ppa:deadsnakes/ppa
    apt-get install -y python3.12 python3.12-dev
    curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
    python3.12 get-pip.py --upgrade
    python3.12 -m pip install --break-system-packages mistral-vibe pyyaml

    # Install pyright since we want Claude Code to use pyright for finding
    # definitions, etc. to reduce LLM usage.
    # pyyaml is needed for spectre.
    python3.10 -m pip install --break-system-packages pyyaml pyright

    # Set up a claude script that checks for and installs C++ and Python
    # LSPs, then launches Claude Code.
    cat > /usr/local/bin/claude << 'EOF'
#!/bin/bash
# Install plugins if not already present
if ! /usr/bin/claude plugin list 2>/dev/null | grep -q "clangd-lsp"; then
    /usr/bin/claude plugin marketplace update claude-plugins-official || true
    /usr/bin/claude plugin install clangd-lsp@claude-plugins-official || true
fi
if ! /usr/bin/claude plugin list 2>/dev/null | grep -q "pyright"; then
    /usr/bin/claude plugin marketplace update claude-plugins-official || true
    /usr/bin/claude plugin install pyright-lsp@claude-plugins-official || true
fi
if ! /usr/bin/claude plugin list 2>/dev/null | grep -q "pr-review-toolkit"; then
    /usr/bin/claude plugin marketplace update claude-plugins-official || true
    /usr/bin/claude plugin install pr-review-toolkit@claude-plugins-official || true
fi
if ! /usr/bin/claude plugin list 2>/dev/null | grep -q "pr-review-toolkit"; then
    /usr/bin/claude plugin marketplace update claude-plugins-official || true
    /usr/bin/claude plugin install pr-review-toolkit@claude-plugins-official || true
fi
exec env ENABLE_LSP_TOOL=1 /usr/bin/claude "$@"
EOF
    chmod +x /usr/local/bin/claude

%runscript
    # Default runtime: drop into bash by default, forwarding any arguments
    exec /bin/bash "$@"

%help
    An extension to the SpECTRE development container that includes
    Claude Code.
    - To change CLAUDE_CODE_VERSION at build time, set the environment variable
      CLAUDE_CODE_VERSION when building the container, for example:
        CLAUDE_CODE_VERSION=1.2.3 singularity build spectre.sif Singularity.def
```
</details>

Finally, you need to ensure that your Claude Code settings point to the copilot-api end point. Here's an example `~/.claude/settings.json` file:
<details>

```json
 {
   "env": {
     "ANTHROPIC_BASE_URL": "http://localhost:4141",
     "ANTHROPIC_AUTH_TOKEN": "dummy",
     "ANTHROPIC_MODEL": "claude-sonnet-4-6",
     "ANTHROPIC_DEFAULT_HAIKU_MODEL": "gpt-5-mini",
     "DISABLE_NON_ESSENTIAL_MODEL_CALLS": "1",
     "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
     "CLAUDE_CODE_ATTRIBUTION_HEADER": "0"
   },
   "permissions": {
     "allow": [
       "Bash(pdflatex *)",
       "Bash(bibtex *)",
       "Bash(cmake *)",
       "Bash(ninja *)",
       "Bash(make *)",
       "Bash(grep *)",
       "Bash(rg *)",
       "Bash(sed *)",
       "Bash(find *)",
       "Bash(python *)",
       "Bash(python3 *)",
       "Bash(cd *)",
       "Bash(ls *)",
       "Bash(xargs *)",
       "Bash(head *)",
       "Bash(tail *)",
       "Bash(cat *)",
       "Bash(tee *)",
       "Bash(awk *)",
       "Bash(q *)",
       "Bash(for *)",
       "Bash(do *)",
       "Bash(if *)",
       "Bash(else *)",
       "Bash(elif *)",
       "Bash(fi *)",
       "Bash(echo *)",
       "Bash(less *)",
       "Bash(more *)",
       "Bash(comm *)",
       "Bash(sort *)",
       "Bash(git commit *)",
       "Bash(git clang-format *)",
       "Bash(git * main)",
       "Bash(* --version)",
       "Bash(* --help *)"
     ],
     "deny": [
       "Bash(git push *)"
     ]
   }
}
```
</details>

Note that the ports must match between how you start the Copilot-API container and the Claude Code settings. Once you've opened Claude Code, it should tell you that you are using the claude-sonnet-4.6 model. Different models perform differently on different tasks, but can also cost significantly different amounts.

After you connect with Claude Code you will get the following in the copilot-api container:
```
<-- POST /v1/messages?beta=true
--> POST /v1/messages?beta=true 200 1s
```
For this reason you may at some point decide to pipe all the output to `/dev/null` or into a file.

Finally, it is strongly recommended that you aggressively sandbox Claude Code. While there are significant restrictions on what commands it is able to execute, it is also easy to get "approval" fatigue. The easiest way to achieve the strong sandboxing is to use Apptainer's `--contain` or `-c` flag. Let's assume you are doing SpECTRE development and your git directory is in `$HOME/spectre`. We can bind directories using the `-B host_path:container_path` argument. We also need to make sure the container has network access so it can talk to our copilot-api container, which means we add network capability using the `--add-caps CAP_NET_RAW` flag. The resulting Apptainer command is:
```shell
apptainer shell --contain -B ~/spectre:$HOME/spectre \
  -B ~/.claude:$HOME/.claude -B ~/.claude.json:$HOME/.claude.json  \
  --add-caps CAP_NET_RAW SpectreClaude.sif
```
 Since we are sandboxing Claude Code, we might as well also sandbox copilot-api. The command is:
```shell
apptainer exec -c \
    -B ~/.local/share/copilot-api:$HOME/.local/share/copilot-api \
    ~/CopilotApi.sif copilot-api start --proxy-env --wait \
    --port 4141 --listen 0.0.0.0:4141
```
That's in, you must first start the copilot-api container and then you can use the spectre-claude container. I recommend you also use a separate git repo or directory for each of your Claude Code instances running in parallel and also to prevent destroying any of your own work. To avoid approval fatigue, you can now run Claude Code as:
```shell
claude --dangerously-skip-permissions
```
Additionally, you need to change the permissions to allow everything:
<details>

```json
{
   "env": {
     "ANTHROPIC_BASE_URL": "http://localhost:4141",
     "ANTHROPIC_AUTH_TOKEN": "dummy",
     "ANTHROPIC_MODEL": "claude-sonnet-4.6",
     "ANTHROPIC_DEFAULT_HAIKU_MODEL": "gpt-5-mini",
     "DISABLE_NON_ESSENTIAL_MODEL_CALLS": "1",
     "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
     "CLAUDE_CODE_ATTRIBUTION_HEADER": "0"
   },
   "permissions": {
     "allow": [
       "Bash(*)"
     ],
     "deny": [
       "Bash(git push *)"
     ]
   }
}
```
</details>

To provide default tightly controlled permissions on your main system, I recommend having a directory `$HOME/ClaudeContainer` that holds the `.claude/` directory and `.claude.json` file that you use in a containerized sandbox environment with the relaxed permissions. The updated Claude Code container launch command then is:
```shell
apptainer shell --contain -B ~/spectre:$HOME/spectre \
  -B ~/ClaudeContainer/.claude:$HOME/.claude -B ~/ClaudeContainer/.claude.json:$HOME/.claude.json  \
  --add-caps CAP_NET_RAW SpectreClaude.sif
```
## CAP_NET_RAW capability for singularity.

Some versions of Singularity will not let you add the CAP_NET_RAW capability unless you run the container as root. Mark found one way to get around this for singularity-ce 3.6.2 (but you still need root access to change singularity config options).
  * In your `$SINGULARITY_HOME/etc/singularity/singularity.conf` add the line `user default capabilities = file`
  * If your `$SINGULARITY_HOME/etc/singularity/capability.json` doesn't exist, initialize it to `{ "default": [], "users" : {}, "groups" {} }`
  * `sudo singularity capability add --user $USER CAP_NET_RAW`

# Using GitHub Copilot API on macOS

On macOS Singularity and Apptainer do not work as well as [Apple Containers](https://github.com/apple/container). Apple Container uses Dockerfiles so we need to convert the Apptainer definition files to Docker files. Here is a concrete example of the change to get the Copilot API container changed:
<details>

```Dockerfile
FROM ubuntu:24.04

ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8
ENV PATH="/usr/local/bin:${PATH}"

RUN apt-get update
# Install required packages from apt, then
# Install Node.js 20 from NodeSource then
# Clean up to reduce image size then
# Install copilot-api globally
RUN apt-get install -y --no-install-recommends \
     curl ca-certificates gnupg2 \
    && curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && apt-get clean && rm -rf /var/lib/apt/lists/* \
    && npm install -g copilot-api
# Create the run-copilot script and make it executable
RUN printf '#!/bin/sh\nexec copilot-api start --proxy-env --wait --port 4141 \
    --listen 0.0.0.0:4141 "$@"\n' \
    > /usr/local/bin/run-copilot-api && \
    chmod +x /usr/local/bin/run-copilot-api

CMD [ "bash" ]
```
</details>

Getting all the ports and connections handle correctly is a bit trickier because Apple Containers set up their own network interface. If you are using a VPN this means you need to allow local network access.
 Launch the container using:
```bash
container run --rm -ti --publish 4141:4141 \
        -v ~/.local/share/copilot-api:/root/.local/share/copilot-api \
        copilot-api
```
 which will start an interactive terminal. If you get an error that the  directory doesn't exist, run
```shell
mkdir -p ~/.local/share/copilot-api
``` 
 To authenticate with GitHub run:
```shell
copilot-api auth
```
to authenticate with GitHub. Once authenticated, run
```shell
copilot-api start --proxy-env --wait --port 4141 --listen 0.0.0.0:4141
```
You may want to change the port if you have other services on this port, but then you also have to change the port passed to `--publish` when launching the container. There is a shortcut `run-copilot-api` that will launch it with the `4141` port.

Here is the Claude Code Dockerfile you can use for developing SpECTRE with Claude Code (I named the file `Dockerfile.ClaudeSpectre`):
<details>

```Dockerfile
FROM sxscollaboration/spectre:dev

ARG CLAUDE_CODE_VERSION=latest

# Install basic development tools and iptables/ipset
RUN apt-get update && apt-get install -y --no-install-recommends \
     less git procps man-db unzip gnupg2 \
     gh iputils-ping netcat lynx dnsutils \
     aggregate jq nano vim emacs-nox

# Install clang and clangd. We want Claude Code to use clangd for finding
# definitions, etc. to reduce LLM usage.
RUN wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
     && add-apt-repository "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-21 main" \
     && apt-get update \
     && apt-get install -y clang-21 clangd-21 \
     && ln -s /usr/bin/clangd-21 /usr/local/bin/clangd \
     && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install curl and Node.js 20 (includes npm)
RUN apt-get update \
  && apt-get install -y curl ca-certificates \
  && curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
  && apt-get install -y nodejs git \
  && rm -rf /var/lib/apt/lists/*

# Install codex. Claude Code is install below.
RUN npm install -g @openai/codex

# Set `DEVCONTAINER` environment variable to help with orientation
ENV DEVCONTAINER=true

# Set the default editor and visual
ENV EDITOR=emacs
ENV VISUAL=emacs

# Set up an entry point that configures the git user.name and user.email from
# the env variables passed at runtime.
RUN cat > /usr/local/bin/entrypoint.sh << 'EOF'
#!/usr/bin/env bash
if [ -n "$GIT_NAME" ]; then
  git config --global user.name "$GIT_NAME"
fi
if [ -n "$GIT_EMAIL" ]; then
  git config --global user.email "$GIT_EMAIL"
fi
exec "$@"
EOF
RUN chmod +x /usr/local/bin/entrypoint.sh
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

# Default shell
CMD [ "bash" ]

# Create a non-root user and group
RUN groupadd --gid 2000 claude && useradd --uid 2000 --gid 2000 -m \
              --shell /usr/bin/bash claude
              
# Set ownership of your work directory
WORKDIR /home/claude/work
RUN chown claude:claude /home/claude/work

# Switch to the new user
USER claude
ENV PATH="/home/claude/.local/bin:${PATH}"
RUN curl -fsSL https://claude.ai/install.sh | bash
# There are sometimes issues with the marketplace missing, so install it.
RUN claude plugin marketplace add anthropics/claude-plugins-official
RUN claude plugin marketplace update claude-plugins-official \
     && claude plugin install clangd-lsp@claude-plugins-official \
     && claude plugin install pyright-lsp@claude-plugins-official \
     && claude plugin install code-review@claude-plugins-official \
     && claude plugin install pr-review-toolkit@claude-plugins-official
```
</details>

Many thanks to Geoffrey Lovelace for supplying most of this. To launch the container, use
```shell
container run --rm -ti -v ~/Research/Claude/.claude:/home/claude/.claude \
          -v ~/Research/Claude/.claude.json:/home/claude/.claude.json \
          -v ~/.config/gh:/home/claude/.config/gh:ro \
          -e GIT_NAME="$(git config --global user.name)" \
          -e GIT_EMAIL="$(git config --global user.email)" \
          -v ~/Research/spectre:/home/claude/work/spectre claude-spectre
```
where you will have to replace `~/Research/Claude/` with the path to where you want your containerized Claude settings to live and `~/Research/spectre` with the path to the spectre repo that you want Claude to have access to. We also pass in the GitHub CLI config, which includes the authentication token. You may have to set up the authentication via a token on the host to make this easier since the volume is mounted as readonly. **NOTE** it is strongly recommended that you have a separate repository copy for Claude Code so that it cannot destroy any data you care about. Assuming this is the case and you are using the sandboxed approach to not need to approve every command Claude Code wants to execute, here is an example `.claude/settings.json` file:
<details>

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://192.168.64.1:4141",
    "ANTHROPIC_AUTH_TOKEN": "dummy",
    "ANTHROPIC_MODEL": "claude-sonnet-4.6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "gpt-5-mini",
    "DISABLE_NON_ESSENTIAL_MODEL_CALLS": "1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0",
    "ENABLE_LSP_TOOL": "1"
  },
  "permissions": {
    "allow": [
      "Bash(*)"
    ],
    "deny": [
      "Bash(git push *)"
    ]
  },
  "enabledPlugins": {
    "clangd-lsp@claude-plugins-official": true,
    "pyright-lsp@claude-plugins-official": true
  },
  "extraKnownMarketplaces": {
    "claude-plugins-official": {
      "source": {
        "source": "github",
        "repo": "anthropics/claude-plugins-official"
      }
    }
  },
  "skipDangerousModePermissionPrompt": true,
  "ENABLE_LSP_TOOL": "1"
}
```
</details>

Note that the IP address is the internal host IP that your Mac is using. This is usually the right one but you can double check using
```shell
ifconfig bridge100
```
and looking for the `inet`.

Once you are in the container and you want to run Claude Code without it always asking for permission, **again, only safe for containerized and sandboxed environments**, run
```shell
claude --dangerously-skip-permissions
```
in the container.

## Apptainer-based connection directly to Claude

Last updated: March 29, 2026 by Nils Deppe

Use the same Claude container for spectre as in "Setting up Claude Code via GitHub Copilot API". You don't need to use the copilot-api container. Here is a settings.json file I (Nils Deppe) use on mbot:
<details>

```json
{
  "env": {
    "ENABLE_TOOL_SEARCH": "auto:1",
    "DISABLE_NON_ESSENTIAL_MODEL_CALLS": "1",
    "DISABLE_TELEMETRY": "1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "permissions": {
    "allow": [
      "Bash(*)",
      "Read(*)",
      "Edit(//tmp/*)",
      "Write(//tmp/*)"
    ],
    "deny": [
      "Bash(git push *)",
      "WebFetch",
      "WebSearch",
      "NotebookEdit",
      "CronCreate",
      "CronDelete",
      "CronList",
      "EnterWorktree",
      "ExitWorktree",
      "Agent",
      "EnterPlanMode",
      "ToolSearch"
    ]
  },
  "model": "opusplan",
  "enabledPlugins": {
    "clangd-lsp@claude-plugins-official": true,
    "pyright-lsp@claude-plugins-official": true
  },
  "effortLevel": "medium",
  "ENABLE_LSP_TOOL": "1"
}
```
</details>

I deny a variety of tools to reduce token usage. Because this is in a container I also blanket allow a lot of commands since it cannot destroy anything outside the bound directories. I use the `gh` GitHub CLI utility to do code reviews, address comments on my PR, etc. For this you need to bind `~/.config/gh` into the same path in the container. I do this as read-only. I also run multiple instances in different tmux sessions in parallel. I do this by having spectre checkouts `~/spectre_claude0`, `spectre_claude1`, etc. Here is the function in my zshrc I use to make this easy to work with:
<details>

```shell
    function claude-anthropic() {
        if [[ -z $1 ]]; then
            echo "Usage: claude-anthropic <number> [other_args]" >&2
            return 1
        fi
        local num=$1
        shift
        CONTAINER_TMP=$(mktemp -d /tmp/$USER-claude-anthropic-XXXXXX)
        mkdir -p "$CONTAINER_TMP"
        apptainer shell --contain \
                  -B "$CONTAINER_TMP":/tmp \
                  -B ~/spectre_claude${num}:$HOME/spectre \
                  -B ~/Claudes/Anthropic/.claude:$HOME/.claude \
                  -B ~/Claudes/Anthropic/.claude.json:$HOME/.claude.json \
                  -B ~/.config/gh:$HOME/.config/gh:ro \
                  -B ~/SpECTRE_AGENTS.md:$HOME/spectre/AGENTS.md:ro \
                  --add-caps CAP_NET_RAW ~/SpectreAi.sif "$@"
        rm -rf "$CONTAINER_TMP"
    }
```
</details>

This creates a `/tmp` mount to the SSD, binds the spectre repo into the directory, and I also have `~/Claudes` for different possible claude configurations. Finally, the `~/.config/gh` is mount `ro` (read-only) and so is a single `~/SpECTRE_AGENTS.md`. This is so I only have to maintain one. You cannot symbolic link this in the `~/spectre_claude#` directory because symbolic links to outside the mounted directory don't work (as should be the case!).

Note that I maintain a similar function for using the copilot-api that sets environment variables in the container, and one that launches the copilot-api container:
<details>

```shell
    function claude-github() {
        if [[ -z $1 ]]; then
            echo "Usage: claude-github <number> [other_args]" >&2
            return 1
        fi
        local num=$1
        shift
        CONTAINER_TMP=$(mktemp -d /tmp/$USER-claude-github-XXXXXX)
        mkdir -p "$CONTAINER_TMP"
        apptainer shell --contain \
                  -B "$CONTAINER_TMP":/tmp \
                  -B ~/spectre_claude${num}:$HOME/spectre \
                  -B ~/Claudes/Anthropic/.claude:$HOME/.claude \
                  -B ~/Claudes/Anthropic/.claude.json:$HOME/.claude.json \
                  -B ~/.config/gh:$HOME/.config/gh:ro \
                  -B ~/SpECTRE_AGENTS.md:$HOME/spectre/AGENTS.md:ro \
                  --env ANTHROPIC_BASE_URL='http://localhost:41357' \
                  --env ANTHROPIC_AUTH_TOKEN='dummy' \
                  --env ANTHROPIC_MODEL='claude-sonnet-4.6' \
                  --env ANTHROPIC_DEFAULT_HAIKU_MODEL='gpt-5-mini' \
                  --add-caps CAP_NET_RAW ~/SpectreAi.sif $@
        rm -rf "$CONTAINER_TMP"
    }
    function claude-copilot-api() {
        apptainer exec -c \
                  -B ~/.local/share/copilot-api:$HOME/.local/share/copilot-api \
                  ~/CopilotApi.sif copilot-api start --proxy-env --wait \
                  --port 41357 --listen 0.0.0.0:41357
    }
```
</details>

# Accessing Chat GPT Web

### For Cornell

You can visit [https://m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) and log in using your NetID. In the top right corner you can choose between different models. Note that these are the Microsoft-adjusted models (whatever that means) based on the OpenAI models. 

There is also a different interface that's in beta, but it sounds like will be completely reworked in the coming months. Currently this is at https://chat.ai.it.cornell.edu/ and most people probably don't have access.