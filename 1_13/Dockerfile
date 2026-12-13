FROM golang:1.16
ENV PORT=8080
EXPOSE $PORT
WORKDIR /usr/src/app
COPY . .
RUN go build
CMD ["./server"]

