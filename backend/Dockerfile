# step 1: Use Node Base image
FROM node:18

#step 2: Set working directory
WORKDIR /app

#step 3: Copy dependency files
COPY package.json ./

#step 4: Install dependency files
RUN npm install 

#step 5: Copy source code into container
COPY . .

#step 6: Expose backend port
EXPOSE 5000

#step 7: Start the backend server
CMD [ "npm","start" ]