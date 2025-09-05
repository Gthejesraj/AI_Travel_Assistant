# Quick Start Guide

## Prerequisites

Before running the AI Travel Assistant, ensure you have the following installed:

1. **Python 3.8+**
   ```bash
   python --version
   ```

2. **Node.js 16+**
   ```bash
   node --version
   ```

3. **npm or yarn**
   ```bash
   npm --version
   ```

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Gthejesraj/AI_Travel_Assistant.git
   cd AI_Travel_Assistant
   ```

2. **Set up Python environment**
   ```bash
   # Create virtual environment
   python3 -m venv venv
   
   # Activate virtual environment
   # On macOS/Linux:
   source venv/bin/activate
   # On Windows:
   # .\venv\Scripts\activate
   
   # Install Python dependencies
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   # Copy environment template
   cp .env.example .env
   
   # Edit .env file with your API keys
   nano .env  # or use your preferred editor
   ```

4. **Set up React frontend**
   ```bash
   cd frontend
   npm install
   
   # Create frontend environment file
   echo "REACT_APP_API_URL=http://localhost:5000" > .env.local
   ```

## Running the Application

### Start Backend Server
```bash
# Make sure you're in the root directory and virtual environment is activated
python backend/sample.py
```

The backend will start on `http://localhost:5000`

### Start Frontend Development Server
```bash
# In a new terminal, navigate to frontend directory
cd frontend
npm start
```

The frontend will start on `http://localhost:3000`

## API Keys Setup

### Required API Keys

1. **Google Gemini AI**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Add to `.env` as `GEMINI_API_KEY=your_key_here`

2. **Amadeus API**
   - Sign up at [Amadeus for Developers](https://developers.amadeus.com/)
   - Get your API key and secret
   - Add to `.env`:
     ```
     AMADEUS_API_KEY=your_api_key
     AMADEUS_API_SECRET=your_api_secret
     ```

3. **Weather API** (Optional)
   - Sign up at [OpenWeatherMap](https://openweathermap.org/api)
   - Get your API key
   - Add to `.env` as `WEATHER_API_KEY=your_key_here`

## Testing the Application

1. **Open your browser** to `http://localhost:3000`

2. **Register a new account** or use existing credentials

3. **Start a conversation** with the AI:
   - "I want to plan a trip to Paris"
   - "Find me flights to Tokyo next month"
   - "What hotels are available in New York?"

4. **Explore features**:
   - Chat with the AI assistant
   - View flight options
   - Check hotel recommendations
   - See weather information

## Troubleshooting

### Common Issues

1. **Backend won't start**
   - Check if Python virtual environment is activated
   - Verify all dependencies are installed: `pip install -r requirements.txt`
   - Check if port 5000 is available

2. **Frontend won't start**
   - Ensure Node.js is installed: `node --version`
   - Install dependencies: `npm install`
   - Check if port 3000 is available

3. **API errors**
   - Verify API keys are correctly set in `.env`
   - Check API key validity and permissions
   - Review error logs in the terminal

4. **Database errors**
   - Ensure SQLite database file is writable
   - Check database permissions
   - Verify database schema

### Getting Help

- Check the logs in your terminal for error messages
- Review the API documentation in `docs/`
- Ensure all environment variables are properly set
- Verify network connectivity for external API calls

## Development Mode

### Backend Development
```bash
# Run with debug mode
export FLASK_DEBUG=1
python backend/sample.py
```

### Frontend Development
```bash
# Run with hot reload
cd frontend
npm start
```

### Running Tests
```bash
# Backend tests
pytest

# Frontend tests
cd frontend
npm test
```

## Production Deployment

### Backend Deployment
1. Set `FLASK_ENV=production` in `.env`
2. Use a production WSGI server (e.g., Gunicorn)
3. Set up proper database configuration
4. Configure reverse proxy (e.g., Nginx)

### Frontend Deployment
1. Build the production bundle: `npm run build`
2. Serve static files with a web server
3. Configure API endpoints for production
4. Set up CDN for static assets

## Next Steps

Once you have the application running:

1. **Explore the codebase** to understand the architecture
2. **Customize the AI prompts** for better responses
3. **Add new features** like additional API integrations
4. **Improve the UI/UX** with additional React components
5. **Deploy to production** for public access
