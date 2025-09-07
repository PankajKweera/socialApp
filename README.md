# Social Media API

A comprehensive Node.js REST API for a social media application built with Express.js, MongoDB, and AWS S3 integration.

##  Features

- **User Authentication**: Registration and login with bcrypt password hashing
- **User Management**: Profile management, follow/unfollow functionality
- **Posts**: Create, read, update, delete posts with image upload support
- **Comments**: Comment system for posts
- **Real-time Messaging**: Conversation and messaging system
- **Job Listings**: Job posting and management functionality
- **File Upload**: AWS S3 integration for image storage
- **Security**: Helmet.js for security headers and CORS protection

##  Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: bcrypt for password hashing
- **File Storage**: AWS S3
- **Security**: Helmet.js
- **Development**: Nodemon for development server
- **Deployment**: Vercel-ready configuration

##  Prerequisites

Before running this application, make sure you have:

- Node.js (v14 or higher)
- MongoDB database (local or cloud)
- AWS account with S3 bucket configured
- npm or yarn package manager

##  Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd api_socialapp-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Environment Variables**
   
   Create a `.env` file in the root directory and add the following variables:
   ```env
   PORT=8383
   MONGODB_URI=your_mongodb_connection_string
   
   # AWS S3 Configuration
   BUCKET_NAME=your_s3_bucket_name
   BUCKET_REGION=your_s3_bucket_region
   AWS_ACCESS_KEY=your_aws_access_key
   AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
   ```

4. **Start the server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

The server will start on `http://localhost:8383` (or your specified PORT).

##  API Endpoints

### Authentication
- `POST /socialapp/api/auth/register` - Register a new user
- `POST /socialapp/api/auth/login` - User login

### Users
- `GET /socialapp/api/users/:id` - Get user by ID
- `PUT /socialapp/api/users/update/:id` - Update user profile
- `DELETE /socialapp/api/users/delete/:id` - Delete user
- `PUT /socialapp/api/users/:id/follow` - Follow a user
- `PUT /socialapp/api/users/:id/unfollow` - Unfollow a user
- `GET /socialapp/api/users/all` - Get all users
- `GET /socialapp/api/users/:id/followers` - Get user followers
- `GET /socialapp/api/users/:id/following` - Get user following

### Posts
- `POST /socialapp/api/post/add` - Create a new post
- `GET /socialapp/api/post/:id` - Get post by ID
- `PUT /socialapp/api/post/:id` - Update post
- `DELETE /socialapp/api/post/:id` - Delete post
- `PUT /socialapp/api/post/:id/like` - Like/unlike a post
- `GET /socialapp/api/post/timeline/:userId` - Get user timeline
- `GET /socialapp/api/post/profile/:username` - Get user's posts

### Comments
- `POST /socialapp/api/post/comment/add` - Add comment to post
- `GET /socialapp/api/post/comment/:postId` - Get comments for a post

### Conversations & Messages
- `POST /socialapp/api/conversations` - Create new conversation
- `GET /socialapp/api/conversations/:userId` - Get user conversations
- `POST /socialapp/api/messages` - Send message
- `GET /socialapp/api/messages/:conversationId` - Get conversation messages

### Jobs
- `POST /socialapp/api/jobs/add` - Create job posting
- `GET /socialapp/api/jobs` - Get all jobs
- `GET /socialapp/api/jobs/:id` - Get job by ID
- `PUT /socialapp/api/jobs/:id` - Update job
- `DELETE /socialapp/api/jobs/:id` - Delete job

##  Project Structure

```
api_socialapp-main/
├── index.js                 # Main application entry point
├── package.json             # Dependencies and scripts
├── vercel.json             # Vercel deployment configuration
├── middleware/
│   └── upload.js           # File upload middleware
├── models/
│   ├── User.js             # User data model
│   ├── Post.js             # Post data model
│   ├── Comment.js          # Comment data model
│   ├── Conversation.js     # Conversation data model
│   ├── Message.js          # Message data model
│   └── Job.js              # Job data model
├── routes/
│   ├── auth.js             # Authentication routes
│   ├── users.js            # User management routes
│   ├── posts.js            # Post management routes
│   ├── comments.js         # Comment routes
│   ├── conversations.js    # Conversation routes
│   ├── messages.js         # Message routes
│   └── jobs.js             # Job routes
└── uploads/                # Local file storage (for development)
```

## Security Features

- Password hashing with bcrypt
- Security headers with Helmet.js
- Input validation and sanitization
- Protected routes for user-specific operations
- Secure file upload handling

##  Deployment

This project is configured for deployment on Vercel:

1. Push your code to a Git repository
2. Connect your repository to Vercel
3. Set up environment variables in Vercel dashboard
4. Deploy automatically with each push

The `vercel.json` configuration file is already set up for serverless deployment.

##  Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 API Response Format

All API responses follow a consistent format:

**Success Response:**
```json
{
  "status": true,
  "message": "Operation successful",
  "data": { ... }
}
```

**Error Response:**
```json
{
  "status": false,
  "message": "Error description",
  "error": { ... }
}
```
