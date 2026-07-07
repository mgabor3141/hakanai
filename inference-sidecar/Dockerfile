# The auth-injecting inference sidecar (see proxy.ts). Holds the Google
# credential, mints/refreshes the Vertex access token, and forwards agent
# requests to real Vertex -- so the credential never enters an agent container.
#
# Base image pinned by digest; tag kept in the comment so Renovate tracks it and
# bumps the digest via PR (renovate.json). bun deps are locked (bun.lock) and
# installed with --frozen-lockfile for reproducibility.
FROM oven/bun:1-alpine@sha256:5acc90a93e91ff07bf72aa90a7c9f0fa189765aec90b47bdbf2152d2196383c0

WORKDIR /app
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile
COPY proxy.ts ./

# Drop to the unprivileged `bun` user (uid 1000) baked into the base image for
# runtime. `bun install` above ran as root at build (fine); only the running
# proxy needs to be non-root. The sidecar's whole job is holding the Google
# credential, so keeping it off root narrows the blast radius around that secret.
#
# The credential at /state/adc.json is written by the (root) control plane, which
# chowns it to uid 1000 mode 0600 (see control-plane/google-auth.ts) so exactly
# this user -- and only this user + root -- can read it. It stays 0600 (never
# world-readable) despite living on the shared state volume.
USER bun

EXPOSE 8900
CMD ["bun", "proxy.ts"]
