# AI Travel Assistant

An intelligent, full-stack travel planning assistant powered by AI that helps users plan their trips through natural language conversation. The application provides personalized itineraries, real-time flight and hotel data, weather information, and alternative travel suggestions.

## Key Features

### AI-Powered Planning
- **Natural Language Processing**: Chat with the AI using conversational language
- **Google Gemini AI Integration**: Advanced AI for intelligent trip planning
- **Contextual Memory**: Remembers user preferences and trip details
- **Smart Date Parsing**: Handles various date formats and natural language

### Travel Services
- **Real-time Flight Data**: Live flight prices and availability via Amadeus API
- **Hotel Recommendations**: Comprehensive hotel search and booking options
- **Weather Integration**: Current weather and forecasts for destinations
- **Alternative Routes**: Smart suggestions for better travel options

### Modern Web Interface
- **React.js Frontend**: Modern, responsive user interface
- **Real-time Chat**: Interactive chat interface for trip planning
- **Interactive Itineraries**: Visual itinerary display with day-by-day planning
- **Mobile Responsive**: Optimized for all device sizes
- **User Authentication**: Secure login and signup system

### Technical Features
- **RESTful API**: Flask-based backend with modular architecture
- **Database Integration**: SQLite database for user management
- **Environment Configuration**: Secure API key management
- **Error Handling**: Robust error handling and user feedback
- **API Rate Limiting**: Efficient API usage and cost management

## Technology Stack

### Backend Technologies
- **Python 3.8+**: Core programming language
- **Flask**: Web framework for API development
- **Google Gemini AI**: Natural language processing and AI
- **Amadeus API**: Flight data and travel services
- **SQLite**: Database for user management
- **Python-dotenv**: Environment variable management

### Frontend Technologies
- **React.js 18**: Modern JavaScript framework
- **Axios**: HTTP client for API communication
- **React Router**: Client-side routing
- **CSS3**: Modern styling and responsive design
- **Web Vitals**: Performance monitoring

### External APIs
- **Google Gemini AI**: AI conversation and itinerary generation
- **Amadeus API**: Flight search and booking data
- **Weather API**: Weather forecasts and climatology
- **Hotel API**: Hotel search and pricing

## Project Structure

```
AI_Travel_Assistant/
├── backend/                    # Python Flask backend
│   ├── sample.py              # Main Flask application
│   ├── server.py              # Alternative server implementation
│   ├── amadeus_api.py         # Flight data integration
│   ├── hotel_api.py           # Hotel search integration
│   ├── weather_api.py         # Weather data integration
│   ├── requirements.txt       # Python dependencies
│   └── users.db              # SQLite database
├── frontend/                   # React.js frontend
│   ├── public/                # Static assets
│   ├── src/
│   │   ├── components/        # React components
│   │   │   ├── Auth/         # Authentication components
│   │   │   ├── FlightCard.js # Flight display component
│   │   │   └── ItineraryDayCard.js # Itinerary components
│   │   ├── context/          # React context providers
│   │   ├── styles/           # CSS styling
│   │   └── utils/            # Utility functions
│   ├── package.json          # Node.js dependencies
│   └── README.md            # Frontend documentation
├── docs/                      # Project documentation
├── .env.example              # Environment variables template
├── requirements.txt          # Backend dependencies
├── setup.py                  # Installation script
└── README.md                # This file
```

## Installation

### Prerequisites
- Python 3.8 or higher
- Node.js 16 or higher
- npm or yarn
- API keys (see setup section)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Gthejesraj/AI_Travel_Assistant.git
   cd AI_Travel_Assistant
   ```

2. **Set up the backend**
   ```bash
   # Create virtual environment
   python3 -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate
   
   # Install dependencies
   pip install -r requirements.txt
   
   # Set up environment variables
   cp .env.example .env
   # Edit .env with your API keys
   ```

3. **Set up the frontend**
   ```bash
   cd frontend
   npm install
   cp .env.example .env.local
   # Edit .env.local with your API URL
   ```

4. **Run the application**
   ```bash
   # Terminal 1 - Backend
   python backend/sample.py
   
   # Terminal 2 - Frontend
   cd frontend
   npm start
   ```

5. **Access the application**
   - Open your browser to `http://localhost:3000`

## API Keys Configuration

Required API keys:

1. **Google Gemini AI**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Add to `.env` as `GEMINI_API_KEY`

2. **Amadeus API**
   - Sign up at [Amadeus for Developers](https://developers.amadeus.com/)
   - Get your API key and secret
   - Add to `.env` as `AMADEUS_API_KEY` and `AMADEUS_API_SECRET`

3. **Weather API** (Optional)
   - Sign up at [OpenWeatherMap](https://openweathermap.org/api)
   - Get your API key
   - Add to `.env` as `WEATHER_API_KEY`

## Usage Examples

### Natural Language Processing
- "Book me a flight to Tokyo next month"
- "Find hotels in New York under $200 per night"
- "What's the weather like in London in December?"
- "Plan a romantic weekend getaway"

### AI Conversation
```
User: "I want to plan a trip to Paris for 5 days in June"
AI: "Great! I'd love to help you plan your Paris trip. Let me gather some information..."
```

## API Endpoints

- `POST /api/chat` - Chat with AI assistant
- `GET /api/flights` - Search flights
- `GET /api/hotels` - Search hotels
- `GET /api/weather` - Get weather data
- `POST /api/auth/login` - User authentication
- `POST /api/auth/signup` - User registration

## Development

### Backend Development
- Flask RESTful API endpoints
- Modular design with separate service modules
- Comprehensive error handling
- SQLite database for user data storage

### Frontend Development
- React Hooks for modern functional components
- Context API for state management
- Mobile-first responsive design
- Reusable component architecture

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support, please open an issue in the GitHub repository or contact the development team.
