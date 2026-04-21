# Multi-stage build for a Vite React app
FROM node:20-alpine AS build
WORKDIR /app

# Install dependencies first for better build cache reuse
COPY package.json package-lock.json ./
RUN npm ci

# Build production assets
COPY . .
RUN npm run build

# Serve static files with nginx
FROM nginx:1.27-alpine AS runtime
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
