FROM ubuntu:latest
RUN apt-get update -y && apt-get upgrade -y && apt-get install -y bash
RUN apt-get install -y curl
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get install -y nodejs
WORKDIR /usr/local/bin/react-app
COPY package* ./
RUN npm install
COPY . .
ENV REACT_APP_BACKEND_URL=http://localhost:8080
RUN npm run build
RUN npm install -g serve
EXPOSE 5001
CMD ["serve", "-s", "-l", "5001", "build"]

