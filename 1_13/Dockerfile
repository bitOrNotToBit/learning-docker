FROM golang:latest
WORKDIR /usr/local/bin/go-server
COPY . .
ENV REQUEST_ORIGIN=http://localhost:5001
RUN go build .
ENV PORT=8080
EXPOSE 8080
CMD ["./server"]
