# ---- Build stage ----
FROM node:20-alpine AS build

WORKDIR /app

COPY apps/package*.json ./apps/
RUN cd apps && npm ci

COPY apps ./apps
RUN cd apps && npm run build

# ---- Run stage ----
FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/apps/dist /usr/share/nginx/html

EXPOSE 3000
CMD ["nginx", "-g", "daemon off;"]
