FROM node:22-alpine AS build

RUN apk upgrade --no-cache

RUN npm install -g npm@12.2.3

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY --chown=node:node src ./src  

FROM node:22-alpine AS runtime

RUN apk upgrade --no-cache && rm -rf /usr/local/lib/node_modules/npm  \
/usr/local/bin/npm \
/usr/local/bin/npx

WORKDIR /app

COPY --from=build --chown=node:node /app/node_modules ./node_modules

COPY --from=build --chown=node:node /app/src ./src

USER node

EXPOSE 4000

CMD ["node", "src/server.js"]
