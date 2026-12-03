FROM golang:1.27.4 AS go
FROM hashicorp/terraform:1.15.9 AS terraform

FROM codercom/enterprise-base:ubuntu-20261130

USER root

RUN set -eux; \
    install -d -m 0755 /etc/apt/keyrings; \
    \
    # PostgreSQL
    curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc \
      | gpg --batch --yes --dearmor -o /etc/apt/keyrings/pgdg.gpg; \
    echo "deb [signed-by=/etc/apt/keyrings/pgdg.gpg] http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" \
      > /etc/apt/sources.list.d/pgdg.list; \
    \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      postgresql-client; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# Golang
COPY --from=go /usr/local/go /usr/local/go
RUN set -eux; \
    ln -sf /usr/local/go/bin/go /usr/local/bin/go; \
    ln -sf /usr/local/go/bin/gofmt /usr/local/bin/gofmt; \
    go version

# Terraform
COPY --from=terraform /bin/terraform /usr/local/bin/terraform

USER coder
