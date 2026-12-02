# build stage
FROM golang:1.22-alpine AS builder

WORKDIR  /app

COPY main.go .

RUN go build -o /app/hello main.go

# runtime stage

FROM alpine:3.20

WORKDIR /app

COPY --from=builder /app/hello /app/hello

CMD ["/app/hello"]
