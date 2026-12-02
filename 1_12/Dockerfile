FROM ubuntu:22.04

RUN apt-get update && apt-get install -y curl ca-certificates

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get install -y nodejs

WORKDIR /usr/src/app

COPY . .

RUN npm install
RUN npm run build
RUN npm install -g serve@14

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]
