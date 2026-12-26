FROM node:24.24.0-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:24.24.0-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
# next.config.mjs reads APP_ENV for NEXT_PUBLIC_APP_ENV (API/Swagger URL defaults in ui/lib/api.ts).
ARG APP_ENV=dev
ENV APP_ENV=$APP_ENV
RUN npm run build

FROM node:24.24.0-alpine AS runner
# Alpine's fixes land in its package repo before the base image is rebuilt.
RUN apk upgrade --no-cache
# Nothing here runs npm, and the packages bundled inside it keep needing security fixes.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
RUN adduser -D ci2
USER ci2
COPY --from=builder /app/public ./public
COPY --from=builder /app/content ./content
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

CMD ["node", "server.js"]
