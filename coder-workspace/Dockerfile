FROM golang:1.27.4 AS go
FROM hashicorp/terraform:1.15.9 AS terraform
FROM postgres:19.0 AS postgres

# postgresql-client binaries + libpq (missing in base Ubuntu)
RUN set -eux; \
    mkdir -p /out/bin /out/lib; \
    cd "/usr/lib/postgresql/$PG_MAJOR/bin"; \
    cp -a clusterdb createdb createuser dropdb dropuser pg_amcheck pg_basebackup \
      pg_combinebackup pg_config pg_dump pg_dumpall pg_isready pg_receivewal \
      pg_recvlogical pg_restore pg_verifybackup psql reindexdb vacuumdb /out/bin/; \
    cp -L /usr/lib/*/libpq.so.5 /out/lib/

FROM codercom/enterprise-base:ubuntu-20261130

USER root

# Golang
COPY --from=go /usr/local/go /usr/local/go
RUN set -eux; \
    ln -sf /usr/local/go/bin/go /usr/local/bin/go; \
    ln -sf /usr/local/go/bin/gofmt /usr/local/bin/gofmt; \
    go version

# Terraform
COPY --from=terraform /bin/terraform /usr/local/bin/terraform

# PostgreSQL
COPY --from=postgres /out/bin/ /usr/local/bin/
COPY --from=postgres /out/lib/ /usr/local/lib/
RUN set -eux; \
    ldconfig; \
    for bin in /usr/local/bin/pg_* /usr/local/bin/psql; do \
      LD_BIND_NOW=1 "$bin" --version; \
    done

USER coder
