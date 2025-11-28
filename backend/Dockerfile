# Use Node.js 18 Alpine for a lightweight container
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Copy application code
COPY . .

# Expose the application port
EXPOSE 8080

# Start the server
CMD ["node", "server.js"]
