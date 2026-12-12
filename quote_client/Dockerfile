FROM node:19.9.0-buster-slim@sha256:b7575f4bf0b6c5e2eba4fdf3b80e61a2d6ee3ce34b00fef819ffb4430a00962b 

WORKDIR /app
COPY package.json ./
COPY tsconfig.json ./
COPY tsconfig.node.json ./
COPY postcss.config.cjs ./
COPY tailwind.config.cjs ./
COPY vite.config.ts ./
COPY public/ ./public
COPY index.html ./

COPY src/ ./src
RUN npm install -g typescript
RUN npm install
RUN npm run build
EXPOSE 5173

ENTRYPOINT [ "npm", "run", "dev", "--host"]
