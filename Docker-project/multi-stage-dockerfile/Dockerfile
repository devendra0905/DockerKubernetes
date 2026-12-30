# Stage 1: Build stage (simulate static asset / artifact generation)
FROM alpine:3.20 AS builder
WORKDIR /build
RUN echo "<h1>Docker Multi-Stage Production Build</h1>" > index.html

# Stage 2: Minimal non-root runtime stage
FROM nginx:1.27-alpine AS runtime
RUN addgroup -g 10001 -S appgroup && adduser -u 10001 -S appuser -G appgroup \
    && chown -R 10001:10001 /var/cache/nginx /var/log/nginx /etc/nginx/conf.d \
    && touch /var/run/nginx.pid && chown 10001:10001 /var/run/nginx.pid

COPY --from=builder /build/index.html /usr/share/nginx/html/index.html
USER 10001:10001

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["wget", "-qO-", "http://localhost:80/"]

CMD ["nginx", "-g", "daemon off;"]
