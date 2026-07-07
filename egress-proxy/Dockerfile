# The egress chokepoint image. Tiny; the allowlist is passed at runtime via ALLOW.
# Base image pinned by digest; the tag is kept in the comment so Renovate can
# track it and bump the digest via PR. (renovate.json)
FROM oven/bun:1-alpine@sha256:5acc90a93e91ff07bf72aa90a7c9f0fa189765aec90b47bdbf2152d2196383c0
WORKDIR /app
COPY proxy.ts .
# Drop to the unprivileged `bun` user baked into the base image. The proxy is a
# pure userspace TCP relay that listens on :8888 (>1024, so no root needed) and
# never writes to disk, so it has no reason to run as root. This is cheap defence
# in depth for the one process every agent's traffic flows through.
USER bun
EXPOSE 8888
CMD ["bun", "proxy.ts"]
