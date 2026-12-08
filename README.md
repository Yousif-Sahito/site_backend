# Portfolio Projects API

Node.js and Express API for a portfolio project showcase. It provides authentication and project-management route groups, connects to MongoDB, and includes upload-related dependencies for project media.

## Stack

- Node.js with Express
- MongoDB through Mongoose
- JWT-based authentication
- Multer and Cloudinary integration packages for uploads

## Run locally

1. Install a supported Node.js release and MongoDB.
2. Copy the environment template and configure the database, authentication secret, allowed origins, and any upload settings for your own environment.
3. Install dependencies and start the development server:

   ```sh
   npm install
   npm run dev
   ```

The server uses port 5000 by default; set `PORT` to override it. Use `npm start` to run the production script. Do not commit credentials or uploaded private data.

## API routes

- `/api/auth` — authentication routes
- `/api/projects` — project-management routes
- `/uploads` — static access to locally stored upload files

Review the route and configuration modules before deployment. Restrict CORS to trusted client origins and use HTTPS in production.
