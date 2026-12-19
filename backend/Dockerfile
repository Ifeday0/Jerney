
# Use Node.js 22 Alpine
FROM node:22-alpine

# Set production environment
ENV NODE_ENV=production

# Set working directory
WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install production dependencies
RUN npm ci --omit=dev

# Copy application files
COPY . .

# Run as non-root user
USER node

# Backend port
EXPOSE 5000

# Start application
CMD ["npm", "start"]

