FROM node:latest
WORKDIR /simple-node-server
EXPOSE 5000
ENV PORT=5000
COPY . .
RUN npm install
CMD ["node", "server.js"]
