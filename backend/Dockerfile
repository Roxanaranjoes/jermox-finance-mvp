FROM node:20-alpine AS base

WORKDIR /app

# Install only production dependencies
COPY package*.json ./
RUN npm ci --omit=dev

# Copy source code
COPY . .

ENV NODE_ENV=production
EXPOSE 3000

CMD ["npm", "start"]

