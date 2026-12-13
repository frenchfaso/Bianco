FROM docker.io/library/python:3.14.11-slim-trixie AS pillow-build

# Published Pillow wheels carry their own native codecs. Build against Debian's
# maintained libraries so an OS security update also replaces those codecs.
RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        ca-certificates build-essential pkg-config libjpeg62-turbo-dev \
        zlib1g-dev libtiff-dev libfreetype6-dev liblcms2-dev libwebp-dev \
        libopenjp2-7-dev libavif-dev libxcb1-dev libbrotli-dev \
    && dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libbrotli1)" ge 1.1.0-2+deb13u1 \
    && python -m pip install --no-cache-dir --upgrade 'pip>=26.2.2' 'certifi>=2026.10.19' \
    && MAX_CONCURRENCY=2 python -m pip wheel --no-cache-dir --no-deps \
        --no-binary=pillow --wheel-dir=/wheels Pillow==13.0.0 \
    && rm -rf /var/lib/apt/lists/*


FROM docker.io/library/python:3.14.11-slim-trixie AS base

# Refresh Debian security fixes even when the upstream image tag is unchanged.
RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        ca-certificates libjpeg62-turbo libtiff6 libfreetype6 liblcms2-2 \
        libwebp7 libwebpdemux2 libwebpmux3 libopenjp2-7 libavif16 libxcb1 libbrotli1 \
    && dpkg --compare-versions "$(dpkg-query -W -f='${Version}' ca-certificates)" ge 20250419+deb13u1 \
    && dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libbrotli1)" ge 1.1.0-2+deb13u1 \
    && dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libssl3t64)" ge 3.5.7-1~deb13u3 \
    && update-ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app

COPY requirements.txt ./
COPY --from=pillow-build /wheels /tmp/pillow-wheels
# Both pip's vendored roots and application TLS clients need current certificates.
RUN python -m pip install --no-cache-dir --upgrade 'pip>=26.2.2' 'certifi>=2026.10.19' \
    && python -m pip install --no-cache-dir /tmp/pillow-wheels/pillow-*.whl \
    && python -m pip install --no-cache-dir -r requirements.txt \
    && rm -rf /tmp/pillow-wheels

# Fail a future rebuild if pip replaces the source-built wheel with a private
# decoder or the distro decoder does not expose the corrected failure path.
RUN python - <<'PY'
import ctypes
import ctypes.util
import glob

assert not glob.glob('/usr/local/lib/python*/site-packages/pillow.libs/libbrotlidec*')
decoder = ctypes.CDLL(ctypes.util.find_library('brotlidec'))
decoder.BrotliDecoderErrorString.argtypes = [ctypes.c_int]
decoder.BrotliDecoderErrorString.restype = ctypes.c_char_p
assert decoder.BrotliDecoderErrorString(-17).endswith(b'ERROR_FORMAT_BLOCK_SWITCH')
PY


FROM base AS development

COPY . .

EXPOSE 8000

CMD ["sh", "-c", "alembic upgrade head && exec uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload --no-access-log"]


FROM base AS test

COPY requirements-test.txt ./
RUN pip install --no-cache-dir -r requirements-test.txt


FROM base AS production

COPY . .

RUN useradd --system --uid 10001 --create-home bianco \
    && mkdir -p /data/files /data/backups \
    && chown -R bianco:bianco /app /data

USER bianco

EXPOSE 8000

CMD ["sh", "-c", "alembic upgrade head && exec uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 1 --no-access-log"]
