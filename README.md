# AI Chatbot API

একটি সহজ এবং scalable chatbot API যা FastAPI এবং OpenAI দিয়ে তৈরি।

A simple and scalable chatbot API built with FastAPI and OpenAI.

## Setup

### 1. Dependencies Install করুন
```bash
pip install -r requirements.txt
```

### 2. Environment Configure করুন
```bash
cp .env.example .env
# .env file এ আপনার OpenAI API key add করুন
```

### 3. Server চালু করুন
```bash
python main.py
```

Server চলবে `http://localhost:8000` এ

## API Documentation

Interactive API docs দেখুন `http://localhost:8000/docs`

## Endpoints

### 1. Send Message
**POST** `/api/chat/send`

Request:
```json
{
  "message": "হ্যালো, তুমি কে?",
  "conversation_id": "optional-id"
}
```

Response:
```json
{
  "conversation_id": "550e8400-e29b-41d4-a716-446655440000",
  "response": "আমি একটি AI chatbot। আমি কিভাবে সাহায্য করতে পারি?",
  "timestamp": "2024-01-01T12:00:00"
}
```

### 2. Get Conversation History
**GET** `/api/chat/history/{conversation_id}`

Response:
```json
{
  "conversation_id": "550e8400-e29b-41d4-a716-446655440000",
  "messages": [
    {
      "role": "user",
      "content": "হ্যালো"
    },
    {
      "role": "assistant",
      "content": "হ্যালো! কিভাবে সাহায্য করতে পারি?"
    }
  ],
  "message_count": 2
}
```

### 3. Clear Conversation
**DELETE** `/api/chat/history/{conversation_id}`

Response:
```json
{
  "message": "Conversation cleared successfully"
}
```

### 4. Health Check
**GET** `/api/chat/health`

Response:
```json
{
  "status": "healthy",
  "api_key_configured": true
}
```

## Features

- ✅ Conversation Memory - প্রতিটি কথোপকথন মনে রাখে
- ✅ Multiple Conversations - একসাথে অনেক ব্যবহারকারী চ্যাট করতে পারে
- ✅ OpenAI Integration - GPT-3.5 Turbo ব্যবহার করে
- ✅ CORS Enabled - যেকোনো client থেকে access করা যায়
- ✅ Interactive API Docs - Swagger UI documentation
- ✅ Health Check - Server status verify করতে পারবেন

## Project Structure

```
chatbot-api/
├── main.py                  # Main FastAPI application
├── config.py               # Configuration settings
├── models.py               # Pydantic data models
├── requirements.txt        # Python dependencies
├── .env.example           # Environment variables template
├── .gitignore             # Git ignore file
├── README.md              # This file
├── routes/
│   └── chat.py            # Chat API routes
└── services/
    └── ai_service.py      # OpenAI integration service
```

## Testing with cURL

```bash
# Send a message
curl -X POST "http://localhost:8000/api/chat/send" \
  -H "Content-Type: application/json" \
  -d '{"message": "আমার নাম কি?"}'

# Get conversation history
curl -X GET "http://localhost:8000/api/chat/history/{conversation_id}"

# Health check
curl -X GET "http://localhost:8000/api/chat/health"
```

## Next Steps

- [ ] Database integration (PostgreSQL/MongoDB)
- [ ] User authentication & authorization
- [ ] Rate limiting
- [ ] Logging & monitoring
- [ ] Docker containerization
- [ ] Cloud deployment (AWS/Google Cloud/Heroku)
- [ ] Unit tests
- [ ] API versioning

## Requirements

- Python 3.9+
- OpenAI API Key (from https://platform.openai.com/api-keys)

## License

MIT
