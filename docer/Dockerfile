# Stage 1: Build the React app
FROM node:20-alpine

USER app

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./

USER root

RUN npm install

# Copy the rest of the source code
COPY . .

# Build the production version of the app
RUN npm run build

# Stage 2: Serve the built app using Nginx

# Expose port 80
EXPOSE 5173

# Start Nginx server
CMD npm run dev
