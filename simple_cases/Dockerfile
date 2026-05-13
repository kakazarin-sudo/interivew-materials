FROM node:18-alpine

WORKDIR /app

# Copy dependencies and install
COPY package*.json ./
RUN npm install

# Copy application code
COPY . .

# Download and extract a massive dataset needed for initialization
RUN wget https://example.com/datased.tar.gz
RUN tar -xzf datased.tar.gz -C /app/data

# Clean up the archive to save space
RUN rm datased.tar.gz

CMD ["npm", "start"]