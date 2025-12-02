# 🤖 ZUNO - AI Voice Assistant & Chat Bot

A full-stack AI assistant with voice recognition, chat capabilities, email automation, and intelligent task prioritization powered by Google Gemini AI.

## ✨ Features

### Frontend
- 🎤 **Voice Assistant**: Real-time voice recognition and text-to-speech
- 💬 **Chat Interface**: Interactive chat with AI responses
- 📧 **Email Automation**: Send emails through natural language commands
- 📋 **Task Prioritization**: AI-powered task management with color-coded priorities
- 🎨 **Modern UI**: Sleek, responsive design with particle effects
- 🌐 **Multi-page Support**: Calendar, fitness tracking, and more

### Backend
- 🧠 **Gemini AI Integration**: Intelligent responses powered by Google's Gemini
- 📨 **Email Service**: Automated email sending via Gmail SMTP
- 🎯 **Task Analyzer**: AI-driven priority detection (Red/Orange/Green)
- 🔄 **RESTful API**: Clean API endpoints for all features
- ⚡ **Flask Server**: Fast and lightweight Python backend

## 🚀 Quick Start

### Prerequisites
- Python 3.7 or higher
- Modern web browser (Chrome, Firefox, Edge)
- Gmail account for email features
- Google Gemini API key

### Backend Setup

1. **Navigate to Backend folder**
   ```cmd
   cd Backend
   ```

2. **Install dependencies**
   ```cmd
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   
   Copy `.env.example` to `.env`:
   ```cmd
   copy .env.example .env
   ```
   
   Edit `.env` and add your credentials:
   
   **Get Gemini API Key:**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Sign in and create an API key
   - Copy to `GEMINI_API_KEY` in `.env`
   
   **Setup Gmail App Password:**
   - Go to [Google Account Security](https://myaccount.google.com/security)
   - Enable 2-Step Verification
   - Create App Password for Mail
   - Copy to `GMAIL_APP_PASSWORD` in `.env`
   - Add your Gmail address to `GMAIL_EMAIL`

4. **Start the backend server**
   ```cmd
   python app.py
   ```
   
   Server will run on `http://localhost:5000`

### Frontend Setup

1. **Open the frontend**
   
   Simply open `Frontend/index.html` in your web browser, or use a local server:
   
   ```cmd
   cd Frontend
   python -m http.server 8000
   ```
   
   Then visit `http://localhost:8000`

2. **Configure API URL** (Optional)
   
   Edit `Frontend/config.js` if your backend is on a different host/port.

## 📖 Usage Guide

### Sending Emails

Just speak or type naturally:

- "Send email to john@example.com saying meeting at 3pm tomorrow"
- "Email contact@company.com with message please review the proposal"
- "Send mail to friend@gmail.com hey, let's catch up this weekend"

### Managing Tasks

Add tasks and they'll be automatically prioritized:

- "Add task: Submit project by Friday" → 🟠 **IMPORTANT**
- "Urgent: Call the client today" → 🔴 **URGENT**
- "Buy groceries this weekend" → 🟢 **NORMAL**

### Chat & Voice

- Click the microphone button to start voice input
- Or use the chat interface to type messages
- Ask questions, get help, have conversations!

### Priority Levels

- 🔴 **RED (URGENT)**: Time-critical tasks, deadlines, emergencies
- 🟠 **ORANGE (IMPORTANT)**: Significant tasks requiring attention
- 🟢 **GREEN (NORMAL)**: Routine tasks without urgency

## 🔧 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| GET | `/api/health` | Service status |
| POST | `/api/chat` | Send chat message |
| POST | `/api/voice` | Send voice message |
| GET | `/api/tasks` | Get all tasks |
| POST | `/api/tasks` | Add new task |
| DELETE | `/api/tasks/<id>` | Delete task |
| DELETE | `/api/tasks/clear` | Clear all tasks |

### Example Request

```javascript
fetch('http://localhost:5000/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    message: 'send email to test@example.com saying hello world'
  })
})
```

### Example Response

```json
{
  "success": true,
  "response": "✅ Email sent successfully to test@example.com!",
  "action": "email_sent",
  "details": {
    "email": "test@example.com",
    "message": "hello world"
  }
}
```

## 📁 Project Structure

```
ZUNO/
├── Frontend/
│   ├── index.html              # Main page
│   ├── config.js               # Configuration
│   ├── chat.js                 # Chat functionality
│   ├── voice-assistant.js      # Voice features
│   ├── ai-responses.js         # AI response handler
│   ├── script.js               # Main app logic
│   ├── style.css               # Styles
│   ├── particle-system.js      # Visual effects
│   └── assets/                 # Images, icons
│
└── Backend/
    ├── app.py                  # Flask server
    ├── requirements.txt        # Python dependencies
    ├── .env.example            # Environment template
    ├── .env                    # Your credentials (create this)
    ├── .gitignore              # Git ignore file
    ├── README.md               # Backend documentation
    └── services/
        ├── __init__.py         # Package init
        ├── email_service.py    # Email functionality
        └── task_prioritizer.py # Task analysis
```

## 🛠️ Technologies Used

### Frontend
- HTML5, CSS3, JavaScript (ES6+)
- Bootstrap 5
- Web Speech API (Voice Recognition & Synthesis)
- Canvas API (Particle effects)
- Fetch API (Backend communication)

### Backend
- Python 3.7+
- Flask (Web framework)
- Flask-CORS (Cross-origin support)
- Google Generative AI (Gemini)
- SMTP (Email sending)
- python-dotenv (Environment variables)

## ⚙️ Configuration

### Frontend Config (`Frontend/config.js`)

```javascript
const ZUNO_CONFIG = {
  API_URL: 'http://localhost:5000/api',  // Backend URL
  FEATURES: {
    ENABLE_BACKEND: true,
    ENABLE_EMAIL: true,
    ENABLE_TASK_PRIORITIZATION: true,
  },
  VOICE: {
    RATE: 0.9,
    PITCH: 1.0,
    VOLUME: 0.8,
  }
};
```

### Backend Config (`.env`)

```env
GEMINI_API_KEY=your_gemini_api_key
GMAIL_EMAIL=your_email@gmail.com
GMAIL_APP_PASSWORD=your_16_char_app_password
PORT=5000
```

## 🐛 Troubleshooting

### Backend Issues

**Server won't start:**
- Check if port 5000 is available
- Verify Python 3.7+ is installed
- Run `pip install -r requirements.txt`

**Email not sending:**
- Use Gmail App Password, not regular password
- Enable 2-Step Verification on Google account
- Check email address is correct in `.env`

**Gemini API errors:**
- Verify API key is correct
- Check API quota at Google AI Studio
- Ensure internet connection is active

### Frontend Issues

**Voice not working:**
- Allow microphone permissions in browser
- Use HTTPS or localhost
- Check browser compatibility (Chrome recommended)

**Backend connection failed:**
- Verify backend server is running
- Check API URL in `config.js`
- Ensure CORS is enabled

**Chat not responding:**
- Check browser console for errors
- Verify backend is running on correct port
- Clear browser cache and reload

## 🔒 Security Notes

- Never commit `.env` file to version control
- Use App Passwords, not regular Gmail passwords
- Keep API keys secure and private
- The `.env` file is in `.gitignore` by default
- Use HTTPS in production environments

## 📝 Development

### Adding New Features

1. **Backend**: Add new endpoints in `app.py`
2. **Frontend**: Update API calls in respective JS files
3. **Services**: Create new service classes in `Backend/services/`

### Testing

**Backend:**
```cmd
# Test endpoints with curl
curl http://localhost:5000/api/health
```

**Frontend:**
Open browser DevTools console to see logs and errors

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📜 License

This project is for educational purposes.

## 🙏 Acknowledgments

- Google Gemini AI for intelligent responses
- Bootstrap for UI components
- Web Speech API for voice features
- Flask community for backend framework

## 📧 Support

For issues or questions:
1. Check the troubleshooting section
2. Review the README files
3. Check console logs for detailed errors

---

**Made with ❤️ by the ZUNO Team**

🌟 Star this repo if you find it helpful!
