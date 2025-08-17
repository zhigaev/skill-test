FROM node:18-alpine
ENV HUSKY=0
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
RUN npm cache clean --force
EXPOSE 3000
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--open=false"]
