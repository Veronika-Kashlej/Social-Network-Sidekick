FROM node:18-alpine

WORKDIR /app

COPY Module_10/package.json ./Module_10/

COPY package/package.json ./package/

WORKDIR /app/Module_10

RUN npm install --legacy-peer-deps

WORKDIR /app

COPY Module_10/ ./Module_10/

COPY package/ ./package/

WORKDIR /app/Module_10

RUN npm install ../package --legacy-peer-deps

EXPOSE 3000

CMD ["npm", "start"]
