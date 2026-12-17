FROM node:24-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./
COPY Server/package.json Server/package.json
COPY Admin/package.json Admin/package.json
COPY Client/shopping-frontend/package.json Client/shopping-frontend/package.json

RUN npm ci

COPY . .

RUN npm run build:server

FROM node:24-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package.json package-lock.json ./
COPY Server/package.json Server/package.json
COPY Admin/package.json Admin/package.json
COPY Client/shopping-frontend/package.json Client/shopping-frontend/package.json

RUN npm ci --omit=dev --workspace=shopping-website-server --include-workspace-root=false

COPY --from=build /app/Server/dist ./Server/dist

WORKDIR /app/Server

EXPOSE 8000

CMD ["node", "dist/index.js"]
