# syntax=docker/dockerfile:1

# ==============================================================================
# Global Arguments
# ==============================================================================
ARG GO_VERSION=1.27.5
ARG DEBIAN_VERSION=trixie-20261218
# バージョンを上げるときは digest も取り直すこと
# docker buildx imagetools inspect golang:<GO_VERSION>-bookworm
ARG GO_IMAGE_DIGEST=sha256:d545147393d9f53226bb60624f0f53a6173493c9d3eb456ec800e15b9152036e
ARG DEBIAN_IMAGE_DIGEST=sha256:db311a288aef4e4e0a3c2c1de9a948150774c7a16ac449fc117c899faff8902c

# ==============================================================================
# Stage 0: Go SDK (Target Architecture)
# ==============================================================================
FROM golang:${GO_VERSION}-bookworm@${GO_IMAGE_DIGEST} AS go-sdk

# ==============================================================================
# Stage 1: Go Tool Builder (Cross-Compilation)
# ==============================================================================
FROM --platform=$BUILDPLATFORM golang:${GO_VERSION}-bookworm@${GO_IMAGE_DIGEST} AS tool-builder

ARG TARGETARCH

ENV CGO_ENABLED=0 \
    GOOS=linux \
    GOARCH=${TARGETARCH}

ENV GOPLS_VERSION=v0.25.0 \
    GOTOOLS_VERSION=v0.54.0 \
    TBLS_VERSION=v1.98.0 \
    AIR_VERSION=v1.69.0 \
    DELVE_VERSION=v1.27.2 \
    MOCKGEN_VERSION=v0.6.0 \
    TEMPL_VERSION=v0.3.1118 \
    BUF_VERSION=v1.76.0 \
    PROTOC_GEN_VALIDATE_VERSION=v1.3.4 \
    PROTOC_GEN_GO_VERSION=v1.36.12 \
    PROTOC_GEN_GO_GRPC_VERSION=v1.6.2 \
    PROTOC_GEN_CONNECT_GO_VERSION=v2.2.0 \
    GRPC_GATEWAY_VERSION=v2.35.0 \
    OAPI_VERSION=v2.9.0 \
    GOLANGCI_LINT_VERSION=v2.16.0 \
    CONFTEST_VERSION=v0.71.1 \
    D2_VERSION=v0.12.1

RUN --mount=type=cache,target=/go/pkg/mod,sharing=locked \
    --mount=type=cache,target=/root/.cache/go-build,sharing=locked \
    go install -ldflags="-s -w" golang.org/x/tools/gopls@${GOPLS_VERSION} && \
    go install -ldflags="-s -w" golang.org/x/tools/cmd/goimports@${GOTOOLS_VERSION} && \
    go install -ldflags="-s -w" github.com/k1LoW/tbls@${TBLS_VERSION} && \
    go install -ldflags="-s -w" github.com/air-verse/air@${AIR_VERSION} && \
    go install -ldflags="-s -w" github.com/go-delve/delve/cmd/dlv@${DELVE_VERSION} && \
    go install -ldflags="-s -w" go.uber.org/mock/mockgen@${MOCKGEN_VERSION} && \
    go install -ldflags="-s -w" github.com/a-h/templ/cmd/templ@${TEMPL_VERSION} && \
    go install -ldflags="-s -w" github.com/bufbuild/buf/cmd/buf@${BUF_VERSION} && \
    go install -ldflags="-s -w" github.com/envoyproxy/protoc-gen-validate/cmd/protoc-gen-validate-go@${PROTOC_GEN_VALIDATE_VERSION} && \
    go install -ldflags="-s -w" google.golang.org/protobuf/cmd/protoc-gen-go@${PROTOC_GEN_GO_VERSION} && \
    go install -ldflags="-s -w" google.golang.org/grpc/cmd/protoc-gen-go-grpc@${PROTOC_GEN_GO_GRPC_VERSION} && \
    go install -ldflags="-s -w" connectrpc.com/connect/v2/cmd/protoc-gen-connect-go@${PROTOC_GEN_CONNECT_GO_VERSION} && \
    go install -ldflags="-s -w" github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-grpc-gateway@${GRPC_GATEWAY_VERSION} && \
    go install -ldflags="-s -w" github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-openapiv2@${GRPC_GATEWAY_VERSION} && \
    go install -ldflags="-s -w" github.com/oapi-codegen/oapi-codegen/v2/cmd/oapi-codegen@${OAPI_VERSION} && \
    go install -ldflags="-s -w" github.com/golangci/golangci-lint/v2/cmd/golangci-lint@${GOLANGCI_LINT_VERSION} && \
    go install -ldflags="-s -w" github.com/open-policy-agent/conftest@${CONFTEST_VERSION} && \
    go install -ldflags="-s -w" github.com/d2lang/d2@${D2_VERSION} && \
    if [ -d "/go/bin/linux_${TARGETARCH}" ]; then \
        mv /go/bin/linux_${TARGETARCH}/* /go/bin/; \
        rmdir /go/bin/linux_${TARGETARCH}; \
    fi

# ==============================================================================
# Stage 2: Development Environment
# ==============================================================================
FROM debian:${DEBIAN_VERSION}@${DEBIAN_IMAGE_DIGEST}
# FROM dhi.io/debian-base:${DEBIAN_VERSION}

ARG TARGETARCH

ENV DEBIAN_FRONTEND=noninteractive

RUN echo "path-exclude=/usr/share/doc/*" > /etc/dpkg/dpkg.cfg.d/01-nodoc \
    && echo "path-exclude=/usr/share/man/*" >> /etc/dpkg/dpkg.cfg.d/01-nodoc \
    && echo "path-exclude=/usr/share/groff/*" >> /etc/dpkg/dpkg.cfg.d/01-nodoc \
    && echo "path-exclude=/usr/share/info/*" >> /etc/dpkg/dpkg.cfg.d/01-nodoc \
    && echo "path-exclude=/usr/share/lintian/*" >> /etc/dpkg/dpkg.cfg.d/01-nodoc \
    && echo "path-include=/usr/share/doc/*/copyright" >> /etc/dpkg/dpkg.cfg.d/01-nodoc
    # copyright: ライセンス表記のため除外対象から除く

RUN --mount=type=cache,target=/var/cache/apt/archives,id=apt-archives-${TARGETARCH},sharing=locked \
    rm -f /var/cache/apt/archives/lock && \
    apt-get update && apt-get install -y --no-install-recommends \
    git \
    bash \
    make \
    curl \
    wget \
    unzip \
    ca-certificates \
    openssh-client \
    openjdk-25-jre-headless \
    jq \
    less \
    python3 \
    python3-pip \
    protobuf-compiler \
    gnupg \
    lsb-release \
    shellcheck \
    postgresql-client \
    xz-utils \
    locales \
    lsof \
    iproute2 \
    librsvg2-bin \
    fonts-noto-cjk \
    && localedef -f UTF-8 -i ja_JP ja_JP.UTF-8 \
    && rm -rf /var/lib/apt/lists/*

# ------------------------------------------------------------------------------
# Flyway
# ------------------------------------------------------------------------------
ENV FLYWAY_VERSION=9.9.0 \
    JAVA_ARGS="--enable-native-access=ALL-UNNAMED"

RUN curl -L -o flyway.tar.gz https://repo1.maven.org/maven2/org/flywaydb/flyway-commandline/${FLYWAY_VERSION}/flyway-commandline-${FLYWAY_VERSION}-linux-x64.tar.gz \
    && tar -xzf flyway.tar.gz \
    && mv flyway-${FLYWAY_VERSION} /opt/flyway \
    && rm -rf /opt/flyway/jre \
    && find /opt/flyway/drivers -mindepth 1 -maxdepth 1 ! -name 'postgresql-*.jar' -exec rm -rf {} + \
    && ln -s /opt/flyway/flyway /usr/local/bin/flyway \
    && rm flyway.tar.gz

# ------------------------------------------------------------------------------
# OpenAPI Generator
# ------------------------------------------------------------------------------
ENV OPENAPI_GENERATOR_VERSION=7.29.0 \
    OPENAPI_GENERATOR_SHA1=b2f2dabcc69dd8c0cc8258fecee15025623844c4

RUN mkdir -p /opt/openapi-generator \
    && curl -fsSL "https://repo1.maven.org/maven2/org/openapitools/openapi-generator-cli/${OPENAPI_GENERATOR_VERSION}/openapi-generator-cli-${OPENAPI_GENERATOR_VERSION}.jar" -o /opt/openapi-generator/openapi-generator-cli.jar \
    && echo "${OPENAPI_GENERATOR_SHA1}  /opt/openapi-generator/openapi-generator-cli.jar" | sha1sum -c - \
    && printf '#!/bin/sh\nexec java -jar /opt/openapi-generator/openapi-generator-cli.jar "$@"\n' > /usr/local/bin/openapi-generator-cli \
    && chmod +x /usr/local/bin/openapi-generator-cli

# ------------------------------------------------------------------------------
# gcloud
# ------------------------------------------------------------------------------
RUN echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" \
    | tee -a /etc/apt/sources.list.d/google-cloud-sdk.list \
    && curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg \
    | gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
RUN --mount=type=cache,target=/var/cache/apt/archives,id=apt-archives-${TARGETARCH},sharing=locked \
    rm -f /var/cache/apt/archives/lock && \
    apt-get update && apt-get install -y --no-install-recommends google-cloud-cli \
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /usr/bin/anthoscli /usr/lib/google-cloud-sdk/bin/anthoscli \
              /usr/lib/google-cloud-sdk/platform/anthoscli_licenses \
              /usr/lib/google-cloud-sdk/.install/anthoscli* \
    && rm -rf /usr/bin/gsutil /usr/lib/google-cloud-sdk/bin/gsutil \
              /usr/lib/google-cloud-sdk/platform/gsutil \
              /usr/lib/google-cloud-sdk/.install/gsutil*

# ------------------------------------------------------------------------------
# GitHub CLI (gh)
# ------------------------------------------------------------------------------
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | gpg --dearmor -o /usr/share/keyrings/githubcli-archive-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | tee /etc/apt/sources.list.d/github-cli.list > /dev/null
RUN --mount=type=cache,target=/var/cache/apt/archives,id=apt-archives-${TARGETARCH},sharing=locked \
    rm -f /var/cache/apt/archives/lock && \
    apt-get update && apt-get install -y --no-install-recommends gh \
    && rm -rf /var/lib/apt/lists/*

# ------------------------------------------------------------------------------
# Python Tools (uv など)
# ------------------------------------------------------------------------------
ENV UV_VERSION=0.14.0
RUN curl -LsSf "https://astral.sh/uv/${UV_VERSION}/install.sh" | sh \
    && /root/.local/bin/uv --version | grep -q "${UV_VERSION}"
ENV PATH=/root/.local/bin:$PATH \
    CHECKOV_VERSION=3.4.20

RUN uv tool install "checkov==${CHECKOV_VERSION}"

# ------------------------------------------------------------------------------
# Node.js Tools (pnpm, rulesync など)
# ------------------------------------------------------------------------------
ENV NPM_VERSION=12.2.3 \
    NODE_VERSION=26.15.1 \
    PNPM_VERSION=12.31.0 \
    RULESYNC_VERSION=59.0.0

# nosemgrep: supply-chain-curl-pipe-shell -- apt リポジトリの登録だけで、nodejs の版は次行で固定している
RUN curl -fsSL https://deb.nodesource.com/setup_current.x | bash - \
    && apt-get install -y --no-install-recommends "nodejs=${NODE_VERSION}-1nodesource1"

RUN --mount=type=cache,target=/root/.npm,sharing=locked \
    npm install -g "npm@${NPM_VERSION}" --force && \
    npm install -g --allow-scripts=pnpm "pnpm@${PNPM_VERSION}" && \
    npm install -g "rulesync@${RULESYNC_VERSION}" && \
    npm cache clean --force

# ------------------------------------------------------------------------------
# Playwright CLI + chromium
# ------------------------------------------------------------------------------
# `npx playwright install-deps chromium` が要求するパッケージ
RUN --mount=type=cache,target=/var/cache/apt/archives,id=apt-archives-${TARGETARCH},sharing=locked \
    rm -f /var/cache/apt/archives/lock && \
    apt-get update && apt-get install -y --no-install-recommends \
    libasound2t64 libatk-bridge2.0-0t64 libatk1.0-0t64 libatspi2.0-0t64 \
    libcairo2 libcups2t64 libdbus-1-3 libdrm2 libgbm1 libglib2.0-0t64 \
    libnspr4 libnss3 libpango-1.0-0 \
    libx11-6 libxcb1 libxcomposite1 libxdamage1 libxext6 libxfixes3 \
    libxkbcommon0 libxrandr2 \
    libfontconfig1 libfreetype6 \
    fonts-noto-color-emoji fonts-liberation \
    fonts-tlwg-loma-otf fonts-freefont-ttf \
    && rm -rf /var/lib/apt/lists/*

# PLAYWRIGHT_BROWSERS_VERSION: mermaid-cli / marp-cli が使う Chromium のバージョン。
# このバージョンで chromium をインストールし /usr/local/bin/chrome にリンクする。
#
# E2E テスト用ブラウザはプロジェクトが管理する @playwright/test のバージョンと
# 一致させる必要があるため、Dockerfile ではなく devcontainer.json の
# postCreateCommand で「pnpm exec playwright install chromium --no-shell」を
# 実行してプロジェクト側の revision にインストールすること。
# Playwright MCP（.mcp.json）は別バージョンのため npx が自動解決する。
ENV PLAYWRIGHT_BROWSERS_VERSION=1.66.1 \
    PLAYWRIGHT_CLI_VERSION=0.1.27 \
    PLAYWRIGHT_BROWSERS_PATH=/root/.cache/ms-playwright

# /usr/local/bin/chrome: chromium (full build) 実体への symlink。
# mermaid-cli/marp-cli から同一バイナリを再利用させ、二重ダウンロードを防ぐ。
# （後段 Diagram Tools セクションの PUPPETEER_EXECUTABLE_PATH / CHROME_PATH参照）
RUN --mount=type=cache,target=/root/.npm,sharing=locked \
    npm install -g "@playwright/cli@${PLAYWRIGHT_CLI_VERSION}" \
                   "playwright@${PLAYWRIGHT_BROWSERS_VERSION}" && \
    npx --yes "playwright@${PLAYWRIGHT_BROWSERS_VERSION}" install chromium --no-shell && \
    chrome_bin="$(find /root/.cache/ms-playwright -name chrome -type f -executable | head -n1)" && \
    # find が空だと ln -s "" が成立して壊れたリンクができるため、ここで失敗させる。
    [ -n "$chrome_bin" ] || { echo "chromium の実体が見つかりません" >&2; exit 1; } && \
    ln -s "$chrome_bin" /usr/local/bin/chrome && \
    npm cache clean --force

# ------------------------------------------------------------------------------
# Docker CLI（daemon なし）
# ------------------------------------------------------------------------------
RUN dpkg --get-selections docker.io docker-doc docker-compose docker-compose-v2 \
    podman-docker containerd runc 2>/dev/null | cut -f1 | xargs -r apt-get remove -y \
    && apt-get autoremove -y
RUN --mount=type=cache,target=/var/cache/apt/archives,id=apt-archives-${TARGETARCH},sharing=locked \
    rm -f /var/cache/apt/archives/lock && \
    install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc \
    && chmod a+r /etc/apt/keyrings/docker.asc \
    && printf "Types: deb\n\
URIs: https://download.docker.com/linux/debian\n\
Suites: %s\n\
Components: stable\n\
Signed-By: /etc/apt/keyrings/docker.asc\n" "$(. /etc/os-release && echo "$VERSION_CODENAME")" > /etc/apt/sources.list.d/docker.sources \
    && apt-get update \
    && apt-get install -y --no-install-recommends docker-ce-cli docker-buildx-plugin docker-compose-plugin \
    && rm -rf /var/lib/apt/lists/*

# ------------------------------------------------------------------------------
# AWS CLI v2
# ------------------------------------------------------------------------------
RUN case ${TARGETARCH} in \
         "amd64")  AWS_ARCH="x86_64"  ;; \
         "arm64")  AWS_ARCH="aarch64" ;; \
         *)        echo "Unsupported architecture: ${TARGETARCH}"; exit 1 ;; \
    esac && \
    curl "https://awscli.amazonaws.com/awscli-exe-linux-${AWS_ARCH}.zip" -o "awscliv2.zip" \
    && unzip -q awscliv2.zip \
    && ./aws/install \
    && rm -f awscliv2.zip \
    && rm -rf aws \
    && find /usr/local/aws-cli -type d -name examples -exec rm -rf {} +

# ------------------------------------------------------------------------------
# Antigravity
# ------------------------------------------------------------------------------
# ANTIGRAVITY_AMD64_URL / ANTIGRAVITY_ARM64_URL: The fixed version URL for GCS.
# ANTIGRAVITY_AMD64_SHA512 / ANTIGRAVITY_ARM64_SHA512: SHA512 checksum.
# When updating the version: Check the latest manifest at https://antigravity-cli-auto-updater-974169037036.us-central1.run.app/manifests/linux_{amd64,arm64}.json and update.
ENV GOOGLE_CLOUD_LOCATION=global \
    GOOGLE_GENAI_USE_VERTEXAI=true \
    ADK_SUPPRESS_GEMINI_LITELLM_WARNINGS=true \
    ANTIGRAVITY_VERSION=1.6.6 \
    ANTIGRAVITY_AMD64_URL=https://storage.googleapis.com/antigravity-public/antigravity-cli/1.6.6-5246849309868032/linux-x64/cli_linux_x64.tar.gz \
    ANTIGRAVITY_AMD64_SHA512=c094bc26f28e5fe1808ad9dc68362cb1e3d3baa02ddbc7431da85aee76a240887556cb34f412810cc953851b32e5cb9667013795d574b1bcfbb637c89f49c96a \
    ANTIGRAVITY_ARM64_URL=https://storage.googleapis.com/antigravity-public/antigravity-cli/1.6.6-5246849309868032/linux-arm/cli_linux_arm64.tar.gz \
    ANTIGRAVITY_ARM64_SHA512=cadbc20a94043e7fd7d0c5441bdb98f8545171e8f9aa4f6cd68656278e12d6a9b1853928e26e334133bd6f0ecf25aaa74622f2f76960ee92f308c342e648e900

RUN case ${TARGETARCH} in \
         "amd64") AGY_URL="${ANTIGRAVITY_AMD64_URL}"; AGY_SHA512="${ANTIGRAVITY_AMD64_SHA512}" ;; \
         "arm64") AGY_URL="${ANTIGRAVITY_ARM64_URL}"; AGY_SHA512="${ANTIGRAVITY_ARM64_SHA512}" ;; \
         *) echo "Unsupported architecture: ${TARGETARCH}"; exit 1 ;; \
    esac && \
    curl -fsSL "${AGY_URL}" -o /tmp/antigravity.tar.gz && \
    echo "${AGY_SHA512}  /tmp/antigravity.tar.gz" | sha512sum -c - && \
    tar -xzf /tmp/antigravity.tar.gz -C /tmp antigravity && \
    mv /tmp/antigravity /usr/local/bin/agy && \
    chmod +x /usr/local/bin/agy && \
    rm /tmp/antigravity.tar.gz && \
    agy install --dir /usr/local/bin || true

# ------------------------------------------------------------------------------
# Archgate
# ------------------------------------------------------------------------------
# ARCHGATE_GIT_SHA: the git commit SHA corresponding to ARCHGATE_VERSION.
# Update both together when bumping the version.
# To find the SHA: npm view archgate@<version> gitHead
ENV ARCHGATE_VERSION=0.63.2 \
    ARCHGATE_GIT_SHA=bc21b1ef74409f17e71c707bee3762700ed48891 \
    ARCHGATE_TELEMETRY=0

RUN if [ "$TARGETARCH" = "arm64" ]; then \
    # arm64: pre-built archgate binary not available — build from source using Bun \
    curl -fsSL https://bun.sh/install | BUN_INSTALL=/tmp/bun bash && \
    git clone https://github.com/archgate/cli.git /tmp/archgate-src && \
    git -C /tmp/archgate-src checkout "${ARCHGATE_GIT_SHA}" && \
    /tmp/bun/bin/bun install --cwd /tmp/archgate-src && \
    /tmp/bun/bin/bun build /tmp/archgate-src/src/cli.ts \
        --compile --bytecode --target=bun-linux-arm64 \
        --outfile /usr/local/bin/archgate && \
    rm -rf /tmp/archgate-src /tmp/bun /root/.bun; \
  else \
    npm install -g "archgate@${ARCHGATE_VERSION}" && npm cache clean --force; \
  fi

# ------------------------------------------------------------------------------
# Gitleaks
# ------------------------------------------------------------------------------
# GITLEAKS_SHA256_*: from https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_checksums.txt
ENV GITLEAKS_VERSION=8.30.1 \
    GITLEAKS_SHA256_X64=551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb \
    GITLEAKS_SHA256_ARM64=e4a487ee7ccd7d3a7f7ec08657610aa3606637dab924210b3aee62570fb4b080

RUN case ${TARGETARCH} in \
         "amd64") GITLEAKS_ARCH="x64"; GITLEAKS_SHA256="${GITLEAKS_SHA256_X64}" ;; \
         "arm64") GITLEAKS_ARCH="arm64"; GITLEAKS_SHA256="${GITLEAKS_SHA256_ARM64}" ;; \
         *) echo "Unsupported architecture: ${TARGETARCH}"; exit 1 ;; \
    esac && \
    curl -fsSL "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_${GITLEAKS_ARCH}.tar.gz" -o gitleaks.tar.gz && \
    echo "${GITLEAKS_SHA256}  gitleaks.tar.gz" | sha256sum -c - && \
    tar -xzf gitleaks.tar.gz -C /usr/local/bin gitleaks && \
    rm gitleaks.tar.gz

# ------------------------------------------------------------------------------
# Lefthook
# ------------------------------------------------------------------------------
# LEFTHOOK_SHA256_*: from https://github.com/evilmartians/lefthook/releases/download/v${LEFTHOOK_VERSION}/lefthook_checksums.txt
ENV LEFTHOOK_VERSION=2.3.3 \
    LEFTHOOK_SHA256_X86_64=bea48e8c288466c8cd8a4dfbda120ccbab011c69d1b567f799f9f439f1df62f8 \
    LEFTHOOK_SHA256_ARM64=d36fc356dc23507eff3f414906fa14a6a2c4a5a869ca2db971fcdf6d40150a20

RUN case ${TARGETARCH} in \
         "amd64") LEFTHOOK_ARCH="x86_64"; LEFTHOOK_SHA256="${LEFTHOOK_SHA256_X86_64}" ;; \
         "arm64") LEFTHOOK_ARCH="arm64"; LEFTHOOK_SHA256="${LEFTHOOK_SHA256_ARM64}" ;; \
         *) echo "Unsupported architecture: ${TARGETARCH}"; exit 1 ;; \
    esac && \
    curl -fsSL "https://github.com/evilmartians/lefthook/releases/download/v${LEFTHOOK_VERSION}/lefthook_${LEFTHOOK_VERSION}_Linux_${LEFTHOOK_ARCH}.gz" -o /tmp/lefthook.gz && \
    echo "${LEFTHOOK_SHA256}  /tmp/lefthook.gz" | sha256sum -c - && \
    gunzip -c /tmp/lefthook.gz > /usr/local/bin/lefthook && \
    rm /tmp/lefthook.gz && \
    chmod +x /usr/local/bin/lefthook

# ------------------------------------------------------------------------------
# Diagram Tools
# ------------------------------------------------------------------------------
# mermaid-cli (puppeteer 経由) は PUPPETEER_EXECUTABLE_PATH を、
# marp-cli (puppeteer-core + 独自 chrome-launcher) は CHROME_PATH を参照。
ENV MERMAID_CLI_VERSION=12.2.0 \
    MARP_CLI_VERSION=4.5.1 \
    PUPPETEER_SKIP_DOWNLOAD=true \
    PUPPETEER_EXECUTABLE_PATH=/usr/local/bin/chrome \
    CHROME_PATH=/usr/local/bin/chrome

RUN --mount=type=cache,target=/root/.npm,sharing=locked \
    npm install -g "@mermaid-js/mermaid-cli@${MERMAID_CLI_VERSION}" \
                   "@marp-team/marp-cli@${MARP_CLI_VERSION}" && \
    npm cache clean --force

# LibreOffice (soffice) + poppler-utils (pdftoppm)
RUN --mount=type=cache,target=/var/cache/apt/archives,id=apt-archives-${TARGETARCH},sharing=locked \
    rm -f /var/cache/apt/archives/lock && \
    apt-get update && apt-get install -y --no-install-recommends \
    libreoffice-impress-nogui \
    poppler-utils \
    && rm -rf /var/lib/apt/lists/*

# ------------------------------------------------------------------------------
# Go
# ------------------------------------------------------------------------------
COPY --from=go-sdk /usr/local/go /usr/local/go
ENV PATH=$PATH:/usr/local/go/bin:/go/bin
ENV GOPATH=/go

COPY --from=tool-builder /go/bin /go/bin

ENV CGO_ENABLED=0 \
    GO111MODULE=on

ENTRYPOINT [ "sleep", "infinity" ]
