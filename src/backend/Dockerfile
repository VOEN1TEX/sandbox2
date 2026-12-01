FROM golang:1.26-alpine@sha256:ecb67f987aa1a57794c91d19ade7ae0209f2f0f5496aaef9e6ae85ddf92d02ab AS source
WORKDIR /app
ENV CGO_ENABLED=0
COPY go.mod go.sum ./
RUN go mod download && go mod verify
COPY cmd/ ./cmd/
COPY internal/ ./internal/

FROM source AS test
RUN go test -mod=readonly ./...

FROM source AS build
RUN go build -mod=readonly -trimpath -o /out/app ./cmd/api

FROM alpine:3.23@sha256:469c9ea410b9215eaee7976ba6c0639039b444be8e5d638f7abbada189971eb2 AS runtime
WORKDIR /app
COPY --from=build /out/app ./app
USER 65534:65534
EXPOSE 8081
CMD ["./app"]
