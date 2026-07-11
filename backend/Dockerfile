# syntax=docker/dockerfile:1

FROM node:20-bookworm-slim AS development

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm","run","dev"]
