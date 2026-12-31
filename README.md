
# Interview Prep AI

Interview Prep AI is a full-stack application that helps users prepare for technical interviews by generating role-specific questions and answers using Google Gemini. Users can create interview sessions, save important questions, add notes, and generate explanations for technical concepts.

**Repository:** https://github.com/pavn005/PrepApp

## Features

- Generate interview questions and answers using Google Gemini.
- Customize questions based on role, experience, and topics.
- Create and manage interview preparation sessions.
- Expand questions to view detailed answers.
- Pin important questions.
- Add personal notes to questions.
- Generate additional questions for existing sessions.
- Generate explanations for technical concepts.
- Render Markdown and syntax-highlighted code.
- Copy code snippets.
- User registration and login with JWT authentication.
- Password hashing using bcrypt.
- Optional profile image upload.
- Responsive dashboard and interview interface.

## Tech Stack

### Frontend

- React 19
- Vite
- React Router
- Tailwind CSS
- Axios
- Framer Motion
- React Hot Toast
- React Markdown
- Remark GFM
- React Syntax Highlighter
- React Icons
- Moment.js

### Backend

- Node.js
- Express 5
- MongoDB
- Mongoose
- JSON Web Tokens
- bcryptjs
- Google Gemini SDK
- Multer
- CORS
- dotenv
- Nodemon

## Architecture

```text
                 Browser
             React + Vite SPA
                    |
               HTTP Requests
                    |
             Express REST API
             Routes + Middleware
                    |
          +---------+---------+
          |                   |
       MongoDB            Gemini API
       Mongoose        AI Questions and
                           Explanations
```

## Project Structure

```text
PrepApp/
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── cards/
│       │   ├── inputs/
│       │   ├── layouts/
│       │   ├── loaders/
│       │   ├── DeleteAlertContent.jsx
│       │   ├── Drawer.jsx
│       │   └── Modal.jsx
│       ├── context/
│       │   └── UserContext.jsx
│       ├── pages/
│       │   ├── Auth/
│       │   ├── Home/
│       │   ├── Interviewprep/
│       │   └── LandingPage.jsx
│       ├── utils/
│       │   ├── apiPaths.js
│       │   ├── axiosinstance.js
│       │   ├── data.js
│       │   ├── helper.js
│       │   └── uploadImage.js
│       ├── App.jsx
│       ├── main.jsx
│       └── index.css
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── aiController.js
│   │   ├── authController.js
│   │   ├── questionController.js
│   │   └── sessionController.js
│   ├── middlewares/
│   │   ├── authMiddleware.js
│   │   └── uploadMiddleware.js
│   ├── models/
│   │   ├── Question.js
│   │   ├── Session.js
│   │   └── User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── questionRoutes.js
│   │   └── sessionRoutes.js
│   ├── utils/
│   │   └── prompts.js
│   └── server.js
│
└── README.md
```

## Data Models

### User

- Name
- Email (unique)
- Hashed password
- Profile image URL (optional)
- Creation and update timestamps

### Session

- User reference
- Target role
- Years of experience
- Focus topics
- Description
- Linked questions
- Session token
- Expiration date
- Creation and update timestamps

### Question

- Session reference
- Question text
- Generated answer
- Personal note (optional)
- Pinned status
- Creation and update timestamps

## API Endpoints

Protected endpoints require a JWT in the Authorization header.

```http
Authorization: Bearer <JWT_TOKEN>
```

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a user |
| POST | `/api/auth/login` | Public | Authenticate a user |
| GET | `/api/auth/profile` | Protected | Get user profile |
| POST | `/api/auth/upload-image` | Public | Upload profile image |
| POST | `/api/session/create` | Protected | Create a session |
| GET | `/api/session/my-sessions` | Protected | Get user's sessions |
| GET | `/api/session/:id` | Protected | Get session and questions |
| DELETE | `/api/session/:id` | Protected | Delete a session and its questions |
| POST | `/api/questions/add` | Protected | Add questions |
| POST | `/api/questions/:id/pin` | Protected | Toggle question pin |
| POST | `/api/questions/:id/note` | Protected | Add or update a note |
| POST | `/api/ai/generate-questions` | Protected | Generate questions and answers |
| POST | `/api/ai/generate-explanation` | Protected | Generate concept explanations |

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB
- Google Gemini API key
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/pavn005/PrepApp.git
cd PrepApp
```

### 2. Configure the Backend

Create a `.env` file inside the `backend` directory:

```env
MONGO_URL=mongodb://127.0.0.1:27017/prepapp
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
PORT=5000
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

Start the backend:

```bash
npm run dev
```

The backend runs at:

```text
http://localhost:5000
```

### 4. Configure the Frontend

Open:

```text
frontend/src/utils/apiPaths.js
```

Set the API base URL to your local backend:

```javascript
export const BASE_URL = "http://localhost:5000";
```

### 5. Install Frontend Dependencies

Open a new terminal:

```bash
cd frontend
npm install
```

Start the frontend:

```bash
npm run dev
```

The frontend will normally be available at:

```text
http://localhost:5173
```

## Application Workflow

1. Users register or log in.
2. The backend authenticates users and returns a JWT.
3. The frontend stores the token in localStorage.
4. Axios attaches the token to protected API requests.
5. Users provide their target role, experience, and focus topics.
6. Gemini generates interview questions and answers.
7. The backend saves the session and associated questions in MongoDB.
8. Users can view and manage their sessions from the dashboard.
9. From an interview session, users can view answers, pin questions, add notes, and generate concept explanations.
10. Users can generate additional questions or delete sessions.

## Frontend Routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/login` | Login page |
| `/signup` | Registration page |
| `/dashboard` | Interview session dashboard |
| `/interview-prep/:sessionId` | Interview questions and answers |

## AI Integration

Google Gemini is used for two main operations:

### Interview Question Generation

The generation prompt includes:

- Target role
- Years of experience
- Focus topics
- Number of questions

The expected response is a JSON array:

```json
[
  {
    "question": "Question text?",
    "answer": "Detailed answer text."
  }
]
```

### Concept Explanation

The explanation endpoint generates a title and a Markdown-formatted explanation:

```json
{
  "title": "Short concept title",
  "explanation": "Detailed Markdown explanation."
}
```

## Production Build

### Backend

```bash
cd backend
npm start
```

### Frontend

```bash
cd frontend
npm run build
npm run preview
```

The frontend production build is generated in:

```text
frontend/dist
```

## Linting

Run the frontend lint command:

```bash
cd frontend
npm run lint
```

## Security Considerations

- Keep API keys and JWT secrets in environment variables.
- Do not commit `.env` files or credentials.
- Configure allowed CORS origins for production.
- Implement appropriate password and input validation.
- Use secure storage for uploaded profile images.
- Consider refresh tokens and centralized authentication error handling.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run lint and build checks.
5. Submit a pull request.
