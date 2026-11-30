FROM node:22-alpine@sha256:1314fb30ec37592d5845e5a160d522c0e680972aa534549940b8d73bde88481a AS base
WORKDIR /app

FROM base AS builder
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --no-audit --no-fund
COPY src/ ./src/
COPY public/ ./public/
COPY .browserslistrc babel.config.js tsconfig.json vue.config.js ./
ARG VUE_APP_API_URL=/
ENV NODE_OPTIONS=--openssl-legacy-provider
RUN npm run build

FROM base AS runtime
ENV NODE_ENV=production
ENV PATH="/app/node_modules/.bin:${PATH}"
COPY runtime/package.json runtime/package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev --no-audit --no-fund
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 8080
CMD ["http-server", "dist", "-p", "8080", "-a", "0.0.0.0", "-P", "http://localhost:8080?"]
