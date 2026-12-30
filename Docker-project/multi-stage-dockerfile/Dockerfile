# Stage 1: Build stage (simulate static asset / artifact generation)
FROM alpine:3.20 AS builder
WORKDIR /build
RUN echo "<h1>Docker Multi-Stage Production Build</h1>" > index.html

# Stage 2: Minimal non-root runtime stage
FROM nginx:1.27-alpine AS runtime
RUN addgroup -S appgroup && adduser -S appuser -G appgroup \
    && chown -R appuser:appgroup /var/cache/nginx /var/log/nginx /etc/nginx/conf.d \
    && touch /var/run/nginx.pid && chown appuser:appgroup /var/run/nginx.pid

COPY --from=builder /build/index.html /usr/share/nginx/html/index.html
USER appuser

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:80/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
