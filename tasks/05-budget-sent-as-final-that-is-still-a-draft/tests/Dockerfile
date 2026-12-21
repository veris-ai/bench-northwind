# The file judge's verifier: the runtime the engine image gives its file judge
# (attempt-engine/Dockerfile): the Claude Code CLI at the engine's pin, poppler and headless
# LibreOffice with Office's metric fonts to open and render documents, and the engine's
# locked Python packages. Built on the agent image's base (templates/main.Dockerfile) with
# the same office packages, so the judge renders with the very LibreOffice build the agent
# measured its pages with. judge.py and the CLI run as the unprivileged `judge` user;
# Harbor's own steps here (directory resets, artifact uploads) run as root.
FROM node:20-slim AS claude-cli
RUN npm install -g @anthropic-ai/claude-code@2.1.220 --no-audit --no-fund --loglevel=error

FROM ubuntu:24.04
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates python3 python3-venv \
        poppler-utils libreoffice-writer-nogui libreoffice-calc-nogui libreoffice-impress-nogui fonts-liberation2 fonts-crosextra-carlito fonts-crosextra-caladea fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --system --create-home --shell /usr/sbin/nologin judge \
    && command -v soffice >/dev/null
COPY --from=claude-cli /usr/local/lib/node_modules/@anthropic-ai/claude-code/bin/claude.exe \
    /usr/local/bin/claude
# The engine's locked packages in a venv on the system Python, first on PATH for judge.py
# and the CLI's Bash alike; claude-agent-sdk's own bundled CLI is deleted, as in the
# engine: the judge runs the one above.
RUN python3 -m venv /opt/judge \
    && /opt/judge/bin/pip install --no-cache-dir claude-agent-sdk==0.2.121 mcp==1.30.0 openpyxl==3.1.5 pydantic==2.12.5 python-docx==1.2.0 \
    && rm -rf /opt/judge/lib/python3.*/site-packages/claude_agent_sdk/_bundled \
    && claude --version
ENV PATH=/opt/judge/bin:$PATH
COPY . /tests/
RUN chmod +x /tests/test.sh
USER judge
