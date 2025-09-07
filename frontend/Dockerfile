FROM node:20

WORKDIR /app

# Copie package.json avant install
COPY package*.json ./
RUN npm install

# Copie le reste du code
COPY . .

CMD ["npm", "start"]
