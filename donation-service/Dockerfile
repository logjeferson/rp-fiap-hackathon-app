FROM golang:1.23-alpine3.22 AS builder
WORKDIR /app
RUN apk update && apk add --no-cache ca-certificates git
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go mod tidy
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o main .

FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/main /main
USER 65534:65534
EXPOSE 8082
ENTRYPOINT ["/main"]