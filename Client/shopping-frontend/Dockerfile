FROM node:24-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./
COPY Server/package.json Server/package.json
COPY Admin/package.json Admin/package.json
COPY Client/shopping-frontend/package.json Client/shopping-frontend/package.json

RUN npm ci

COPY . .

ARG VITE_API_URL
ENV VITE_API_URL=${VITE_API_URL}

RUN npm run build:client

FROM nginx:alpine

COPY deploy/client-nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/Client/shopping-frontend/dist /usr/share/nginx/html

EXPOSE 80
