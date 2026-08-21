FROM codercom/enterprise-base:ubuntu

USER root

RUN set -eux; \
    install -d -m 0755 /etc/apt/keyrings; \
    \
    # Terraform
    curl -fsSL https://apt.releases.hashicorp.com/gpg \
      | gpg --batch --yes --dearmor -o /etc/apt/keyrings/hashicorp.gpg; \
    echo "deb [signed-by=/etc/apt/keyrings/hashicorp.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
      > /etc/apt/sources.list.d/hashicorp.list; \
    \
    # PostgreSQL
    curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc \
      | gpg --batch --yes --dearmor -o /etc/apt/keyrings/pgdg.gpg; \
    echo "deb [signed-by=/etc/apt/keyrings/pgdg.gpg] http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" \
      > /etc/apt/sources.list.d/pgdg.list; \
    \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      terraform \
      postgresql-client; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# Golang
ARG TARGETARCH
ARG GO_VERSION
RUN set -eux; \
    version="${GO_VERSION:-$(curl -fsSL 'https://go.dev/VERSION?m=text' | head -1)}"; \
    curl -fsSL "https://go.dev/dl/${version}.linux-${TARGETARCH}.tar.gz" -o /tmp/go.tar.gz; \
    rm -rf /usr/local/go; \
    tar -C /usr/local -xzf /tmp/go.tar.gz; \
    rm /tmp/go.tar.gz; \
    ln -sf /usr/local/go/bin/go /usr/local/bin/go; \
    ln -sf /usr/local/go/bin/gofmt /usr/local/bin/gofmt; \
    go version

USER coder
