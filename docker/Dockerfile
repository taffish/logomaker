ARG LOGOMAKER_VERSION=0.8.7
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security
ARG PIP_INDEX_URL=https://pypi.org/simple

FROM python:3.12-slim-bookworm

ARG LOGOMAKER_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR
ARG PIP_INDEX_URL

ENV DEBIAN_FRONTEND=noninteractive
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
ENV PIP_NO_CACHE_DIR=1
ENV PIP_DEFAULT_TIMEOUT=120
ENV PIP_RETRIES=5
ENV PIP_INDEX_URL=${PIP_INDEX_URL}
ENV PYTHONNOUSERSITE=1
ENV MPLBACKEND=Agg
ENV XDG_CACHE_HOME=/tmp

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            fontconfig \
            fonts-dejavu-core \
            libstdc++6; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    python -m venv /opt/logomaker; \
    /opt/logomaker/bin/python -m pip install --upgrade pip setuptools wheel; \
    /opt/logomaker/bin/python -m pip install "logomaker==${LOGOMAKER_VERSION}"; \
    /opt/logomaker/bin/python -m pip check; \
    mkdir -p /opt/logomaker/share/doc/logomaker; \
    /opt/logomaker/bin/python -m pip freeze --all > /opt/logomaker/share/doc/logomaker/requirements.freeze.txt; \
    printf "%s\n" "${LOGOMAKER_VERSION}" > /opt/logomaker/share/doc/logomaker/VERSION

COPY docker/logomaker /usr/local/bin/logomaker

ENV PATH=/opt/logomaker/bin:${PATH}
ENV LOGOMAKER_HOME=/opt/logomaker

RUN set -eux; \
    chmod 0755 /usr/local/bin/logomaker; \
    test "$(python -c 'import importlib.metadata as md; print(md.version("logomaker"))')" = "${LOGOMAKER_VERSION}"; \
    python -c 'import logomaker, matplotlib, numpy, pandas; import importlib.metadata as md; print(md.version("logomaker"))' | grep -Fx "${LOGOMAKER_VERSION}" >/dev/null; \
    logomaker --version | grep -Fx "logomaker ${LOGOMAKER_VERSION}" >/dev/null; \
    logomaker --help | grep -F "Create sequence logos with Logomaker" >/dev/null; \
    tmp=/tmp/taf-logomaker-runtime-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    printf 'pos\tA\tC\tG\tT\n0\t0.70\t0.10\t0.10\t0.10\n1\t0.10\t0.70\t0.10\t0.10\n2\t0.10\t0.10\t0.70\t0.10\n3\t0.10\t0.10\t0.10\t0.70\n' > "$tmp/matrix.tsv"; \
    logomaker matrix --input "$tmp/matrix.tsv" --output "$tmp/logo.svg" --matrix-type probability --color-scheme classic --title smoke; \
    test -s "$tmp/logo.svg"; \
    grep -F "<svg" "$tmp/logo.svg" >/dev/null; \
    printf '>s1\nACGTAC\n>s2\nACGTTC\n>s3\nACGTGC\n>s4\nACGTAC\n' > "$tmp/aln.fa"; \
    logomaker alignment --input "$tmp/aln.fa" --output "$tmp/logo.png" --to-type information --color-scheme classic; \
    test -s "$tmp/logo.png"; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=logomaker
