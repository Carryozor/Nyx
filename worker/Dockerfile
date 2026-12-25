FROM mcr.microsoft.com/playwright:v1.60.0-jammy AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 make g++ \
    && rm -rf /var/lib/apt/lists/*

COPY package.json ./
RUN npm install

COPY tsconfig.json ./
COPY src/ ./src/

RUN npm run build

FROM mcr.microsoft.com/playwright:v1.60.0-jammy AS runtime

WORKDIR /app

# npm mineur (11.12 -> 11.21.2) : embarque tar 7.5.22 (CVE-2026-59873 corrigée)
RUN npm install -g --no-fund --no-audit npm@11.21.2 && npm cache clean --force

COPY package.json ./
# Compilateur présent le temps de construire les modules natifs, puis retiré :
# ses en-têtes (linux-libc-dev) remontent sinon toutes les CVE du noyau Ubuntu.
RUN apt-get update && apt-get install -y --no-install-recommends python3 make g++ \
    && npm install --omit=dev \
    && apt-get purge -y make g++ g++-11 libstdc++-11-dev libc6-dev linux-libc-dev \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /app/dist ./dist

# Non-root : uid 1000 (utilisateur "pwuser" de l'image Playwright) ; chromium lance déjà --no-sandbox
USER pwuser

CMD ["node", "dist/index.js"]
