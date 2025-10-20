# Use official Node.js image
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Copy the rest of the backend code
COPY . .

# Expose port (same as your .env PORT=4000)
EXPOSE 4000

# Start the server
CMD ["npm", "start"]
