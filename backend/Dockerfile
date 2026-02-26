FROM node:20-alpine

WORKDIR /app

# Install dependencies based on the lockfile for reproducible builds
COPY package*.json ./
RUN npm ci --omit=dev

# Copy the rest of the backend source code
COPY . .

ENV NODE_ENV=production
ENV PORT=4000

EXPOSE 4000

CMD ["node", "server.js"]
