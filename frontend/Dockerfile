# Web image: build the React app, then serve it with nginx, which also forwards /api to the API container.
# Base images are pinned by digest (tag kept for reading); refresh both when the security job reports fixable CVEs.
FROM node:24-alpine@sha256:44fce696f38ba8c987c4db89954051000bbd05ffd8d8659ba15ed4a8602e937f AS build
WORKDIR /web
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# nginx 1.30.9 (stable line) from the official image. nginxinc/nginx-unprivileged was used before, but on 2026-12-23 it was
# still at 1.30.6 of 2026-10-19, with 4 CRITICAL and 2 HIGH advisories that 1.30.7 fixes. Its nginx package is pinned, so
# apk upgrade cannot replace it.
FROM nginx:1.30-alpine@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce
# Alpine's package updates are applied at build time, because a pinned image can lag them. The other two lines let nginx
# run without root: pid file in /tmp, no `user` directive, cache folder owned by the nginx user (uid 101).
RUN apk upgrade --no-cache \
 && sed -i -e '/^user /d' -e 's,^pid .*,pid /tmp/nginx.pid;,' /etc/nginx/nginx.conf \
 && chown -R 101:101 /var/cache/nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /web/dist /usr/share/nginx/html
USER 101
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --retries=5 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
