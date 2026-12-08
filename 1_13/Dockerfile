FROM golang:latest
WORKDIR /usr/local/bin/go-server
COPY . .
RUN go build .
ENV PORT=8080
EXPOSE 8080
CMD ["./server"]
