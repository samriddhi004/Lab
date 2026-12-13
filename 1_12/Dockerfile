FROM ubuntu:24.04
EXPOSE 5001
WORKDIR /usr/src/app
RUN apt-get update && apt-get install -y curl
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get update && apt-get install -y nodejs
RUN node -v && npm -v
RUN npm install -g serve
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["serve", "-s", "-l", "5001", "build"]

