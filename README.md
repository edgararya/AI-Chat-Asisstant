# AI Chat Application - Full Stack Project

A production-ready AI chat web application built with **Laravel 10** (API backend), **Vue 3** (frontend), and **Google Gemini API** (AI integration).

## 🚀 Features

- **Real-time AI Chat**: Interactive chat interface powered by Google Gemini API
- **Conversation Management**: Persistent conversations stored in database
- **Modern UI**: Beautiful, responsive chat interface built with Vue 3
- **Error Handling**: Comprehensive error handling for API failures, rate limits, and network issues
- **Security**: CORS configuration, rate limiting, and secure API key management
- **Developer Friendly**: Well-organized codebase with comments and clear structure

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **PHP 8.1+** with extensions: `pdo`, `pdo_mysql`, `mbstring`, `openssl`, `curl`
- **Composer** (PHP package manager)
- **Node.js 18+** and **NPM**
- **MySQL** or **MariaDB** database
- **Google Gemini API Key** (Get one from [Google AI Studio](https://makersuite.google.com/app/apikey))

## 📁 Project Structure

```
fullstack/
├── backend/           # Laravel 10 API backend
│   ├── app/
│   │   ├── Http/
│   │   │   └── Controllers/
│   │   │       └── Api/
│   │   │           └── AiChatController.php
│   │   ├── Models/
│   │   │   ├── Conversation.php
│   │   │   └── Message.php
│   │   └── Services/
│   │       └── GeminiService.php
│   ├── database/
│   │   └── migrations/
│   ├── routes/
│   │   └── api.php
│   └── config/
├── frontend/        # Vue 3 frontend
│   ├── src/
│   │   ├── App.vue
│   │   ├── main.js
│   │   └── style.css
│   ├── index.html
│   └── vite.config.js
└── README.md
```

## 🛠️ Setup Instructions

### Backend Setup (Laravel)

1. **Navigate to backend directory:**

   ```bash
   cd backend
   ```

2. **Install PHP dependencies:**

   ```bash
   composer install
   ```

3. **Create environment file:**

   ```bash
   cp .env.example .env
   ```

   Or manually create `.env` file with the following content:

   ```env
   APP_NAME="AI Chat API"
   APP_ENV=local
   APP_KEY=
   APP_DEBUG=true
   APP_URL=http://localhost:8000

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=ai_chat
   DB_USERNAME=root
   DB_PASSWORD=your_password

   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_API_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent
   ```

4. **Generate application key:**

   ```bash
   php artisan key:generate
   ```

5. **Create database:**

   ```sql
   CREATE DATABASE ai_chat;
   ```

6. **Run migrations:**

   ```bash
   php artisan migrate
   ```

7. **Start the Laravel development server:**

   ```bash
   php artisan serve
   ```

   The API will be available at `http://localhost:8000`

### Frontend Setup (Vue 3)

1. **Navigate to frontend directory:**

   ```bash
   cd frontend
   ```

2. **Install Node dependencies:**

   ```bash
   npm install
   ```

3. **Create environment file (optional):**

   ```bash
   # Create .env file if you need to customize API URL
   echo "VITE_API_URL=http://localhost:8000/api" > .env
   ```

4. **Start the development server:**

   ```bash
   npm run dev
   ```

   The frontend will be available at `http://localhost:5173`

## 🧪 Testing the API

### Using cURL

```bash
curl -X POST http://localhost:8000/api/ai/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello, how are you?"
  }'
```

### Expected Response

```json
{
  "success": true,
  "data": {
    "conversation_id": 1,
    "response": "Hello! I'm doing well, thank you for asking. How can I assist you today?",
    "message": {
      "id": 1,
      "role": "user",
      "content": "Hello, how are you?",
      "created_at": "2024-01-01T12:00:00.000000Z"
    },
    "ai_message": {
      "id": 2,
      "role": "ai",
      "content": "Hello! I'm doing well, thank you for asking. How can I assist you today?",
      "created_at": "2024-01-01T12:00:01.000000Z"
    }
  }
}
```

### Continuing a Conversation

To continue an existing conversation, include the `conversation_id`:

```bash
curl -X POST http://localhost:8000/api/ai/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What did I just ask you?",
    "conversation_id": 1
  }'
```

## 📝 API Endpoints

### POST `/api/ai/chat`

Send a message to the AI assistant.

**Request Body:**

```json
{
  "message": "string (required, max 5000 characters)",
  "conversation_id": "integer (optional)"
}
```

**Response:**

- **200 OK**: Success with AI response
- **422 Unprocessable Entity**: Validation errors
- **429 Too Many Requests**: Rate limit exceeded
- **500 Internal Server Error**: Server/API errors

**Rate Limiting:** 60 requests per minute per IP address

## 🗄️ Database Schema

### `conversations` table

- `id` (bigint, primary key)
- `title` (string, nullable)
- `timestamps` (created_at, updated_at)

### `messages` table

- `id` (bigint, primary key)
- `conversation_id` (foreign key to conversations)
- `role` (string: 'user' or 'ai')
- `content` (text)
- `timestamps` (created_at, updated_at)

## 🔒 Security Features

- **API Key Protection**: Gemini API key stored securely in `.env`, never exposed to frontend
- **Rate Limiting**: 60 requests per minute per IP (configurable)
- **CORS Configuration**: Configured for localhost development
- **Input Validation**: All inputs validated before processing
- **Error Handling**: Secure error messages (no sensitive data leaked)

## 🐛 Troubleshooting

### Backend Issues

**Issue: "GEMINI_API_KEY is not set"**

- Solution: Make sure you've added `GEMINI_API_KEY` to your `.env` file

**Issue: "Database connection failed"**

- Solution: Check your database credentials in `.env` and ensure MySQL is running
- Verify database exists: `mysql -u root -p -e "SHOW DATABASES;"`

**Issue: "Migration failed"**

- Solution: Ensure database exists and user has proper permissions
- Try: `php artisan migrate:fresh` (⚠️ This will drop all tables)

**Issue: "CORS errors in browser"**

- Solution: Check `config/cors.php` includes your frontend URL
- Default: `http://localhost:5173` is already configured

### Frontend Issues

**Issue: "Cannot connect to API"**

- Solution: Verify backend is running on `http://localhost:8000`
- Check browser console for CORS errors
- Verify `VITE_API_URL` in frontend `.env` if customized

**Issue: "Module not found"**

- Solution: Run `npm install` in the frontend directory

### Gemini API Issues

**Issue: "Invalid API key"**

- Solution: Verify your API key at [Google AI Studio](https://makersuite.google.com/app/apikey)
- Ensure the key has proper permissions

**Issue: "Rate limit exceeded"**

- Solution: Wait a moment and try again
- Free tier has rate limits - consider upgrading if needed

**Issue: "Network error"**

- Solution: Check your internet connection
- Verify Gemini API service is accessible

## 🚀 Production Deployment

### Backend Deployment

1. Set `APP_ENV=production` and `APP_DEBUG=false` in `.env`
2. Run `php artisan config:cache` and `php artisan route:cache`
3. Ensure `.env` has production database credentials
4. Set up proper CORS origins for your production domain
5. Configure web server (Nginx/Apache) to serve Laravel

### Frontend Deployment

1. Build for production:
   ```bash
   npm run build
   ```
2. Deploy the `dist/` folder to your web server
3. Update `VITE_API_URL` to point to production API
4. Configure CORS on backend to allow your production domain

## 📚 Technology Stack

- **Backend**: Laravel 10, PHP 8.1+, MySQL
- **Frontend**: Vue 3 (Composition API), Vite, Axios
- **AI**: Google Gemini 1.5 Flash API
- **HTTP Client**: Guzzle HTTP

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For issues and questions, please open an issue on the repository.

---

**Happy Coding! 🎉**
