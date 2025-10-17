# Blog API

A minimal blog application API built with Node.js, Express, and MongoDB.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start MongoDB locally or update MONGODB_URI in .env

3. Run the application:
```bash
npm run dev
```

## API Endpoints

### Users
- POST /api/users/register - Register user
- POST /api/users/login - Login user

### Posts
- GET /api/posts - Get all posts
- POST /api/posts - Create post (auth required)
- PUT /api/posts/:id - Update post (auth required)
- DELETE /api/posts/:id - Delete post (auth required)
- POST /api/posts/:id/like - Like/unlike post (auth required)

### Comments
- GET /api/comments/post/:postId - Get comments for post
- POST /api/comments - Create comment (auth required)
- DELETE /api/comments/:id - Delete comment (auth required)

## Authentication

Include JWT token in Authorization header: `Bearer <token>`