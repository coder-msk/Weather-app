# Weather App Backend

A FastAPI-based weather application backend that provides weather data retrieval, geocoding, and data export capabilities using the Open-Meteo API.

## 🎯 Feature Map to Technical Assessment Requirements

### TA1: Core API Development
- ✅ **FastAPI Framework**: Modern, fast web framework with automatic API documentation
- ✅ **RESTful Endpoints**: Complete CRUD operations for weather requests
- ✅ **Data Validation**: Pydantic schemas with comprehensive input validation
- ✅ **Error Handling**: Proper HTTP status codes and error messages
- ✅ **Database Integration**: SQLAlchemy ORM with SQLite database
- ✅ **Async Operations**: Non-blocking API calls and database operations

### TA2: Advanced Features
- ✅ **External API Integration**: Open-Meteo for weather and geocoding data
- ✅ **Data Export**: Multiple formats (CSV, JSON, Markdown) with file downloads
- ✅ **Geolocation Support**: Browser geolocation API integration
- ✅ **Web Interface**: Static HTML frontend with JavaScript functionality
- ✅ **Comprehensive Testing**: Unit tests and smoke tests for all components

## 🏗️ Technology Stack

### Backend Framework
- **FastAPI**: Modern Python web framework with automatic OpenAPI documentation
- **Uvicorn**: ASGI server for production deployment
- **Pydantic**: Data validation and serialization
- **SQLAlchemy**: Database ORM with SQLite backend

### External APIs
- **Open-Meteo**: Free weather and geocoding APIs (no API keys required)
  - Weather API: `https://api.open-meteo.com/v1`
  - Geocoding API: `https://geocoding-api.open-meteo.com/v1`
  - Why Open-Meteo: No authentication required, generous rate limits, accurate data

### Frontend
- **Pure HTML/CSS/JavaScript**: No frameworks required, lightweight and fast
- **Geolocation API**: Browser-native location services
- **Responsive Design**: Mobile-friendly interface

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation & Setup

1. **Clone or navigate to the project:**
   ```bash
   cd weather-app/backend
   ```

2. **Create virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application:**
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

5. **Access the application:**
   - Web Interface: http://localhost:8000
   - API Documentation: http://localhost:8000/docs
   - Health Check: http://localhost:8000/health

## 📚 API Endpoints

### Core Endpoints

#### Health Check
```bash
curl http://localhost:8000/health
# Response: {"ok": true}
```

#### Project Information
```bash
curl http://localhost:8000/info
# Response: {"author": "Muhammad Salman Khan", "pm_accelerator": "...", "notes": "..."}
```

#### Geocoding
```bash
curl "http://localhost:8000/geocode/London"
# Response: {"name": "London", "country": "United Kingdom", "admin1": "England", "latitude": 51.50853, "longitude": -0.12574}
```

#### Current Weather
```bash
# By location name
curl "http://localhost:8000/weather/current?query=London"

# By coordinates
curl "http://localhost:8000/weather/current?lat=51.5074&lon=-0.1278"
```

### Weather Request CRUD Operations

#### Create Weather Request
```bash
curl -X POST "http://localhost:8000/requests" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "London",
    "start_date": "2024-01-01",
    "end_date": "2024-01-05"
  }'
# Response: {"request_id": 1}
```

#### List All Requests
```bash
curl http://localhost:8000/requests
# Response: [{"id": 1, "location_id": 1, "start": "2024-01-01", "end": "2024-01-05"}]
```

#### Get Request Details
```bash
curl http://localhost:8000/requests/1
# Response: {"request": {...}, "location": {...}, "snapshots": [...]}
```

#### Update Request
```bash
curl -X PUT "http://localhost:8000/requests/1" \
  -H "Content-Type: application/json" \
  -d '{
    "lat": 51.5074,
    "lon": -0.1278,
    "start_date": "2024-01-01",
    "end_date": "2024-01-07"
  }'
# Response: {"request_id": 1, "updated": true}
```

#### Delete Request
```bash
curl -X DELETE http://localhost:8000/requests/1
# Response: {"deleted": 1}
```

### Data Export

#### Export Data
```bash
# CSV Export
curl "http://localhost:8000/export?format=csv" --output weather_data.csv

# JSON Export
curl "http://localhost:8000/export?format=json" --output weather_data.json

# Markdown Export
curl "http://localhost:8000/export?format=md" --output weather_data.md
```

## 🌐 Web Interface Features

### Main Interface (`GET /`)
- **Location Input**: Text field for city names
- **Coordinates Input**: Optional lat/lon fields
- **Get Weather Button**: Fetches current weather and 5-day forecast
- **Use My Location**: Browser geolocation integration
- **Info Button**: Displays project information
- **Export Buttons**: Download data in CSV, JSON, and Markdown formats
- **Request Management**: View, create, and delete weather requests

### Features
- ✅ **Real-time Weather**: Current conditions and forecasts
- ✅ **Geolocation**: Automatic location detection
- ✅ **Responsive Design**: Works on desktop and mobile
- ✅ **Error Handling**: User-friendly error messages
- ✅ **Loading States**: Visual feedback during API calls
- ✅ **Data Export**: Download weather data in multiple formats
- ✅ **Request Management**: Full CRUD operations for weather requests
- ✅ **Interactive Forms**: Create and manage weather requests with date selection

## 🗄️ Database Schema

### Tables
- **locations**: Geographic locations with coordinates
- **weather_requests**: Weather data requests with date ranges
- **weather_snapshots**: Daily weather data points

### Relationships
- One location can have many weather requests
- One weather request can have many weather snapshots

## 🧪 Testing

### Run Tests
```bash
# Test geocoding service
python -c "import asyncio; from app.services.geocode import GeocodingService; print(asyncio.run(GeocodingService.geocode_name('London')))"

# Test weather service
python -c "import asyncio; from app.services.weather import WeatherService; print(asyncio.run(WeatherService.fetch_forecast(51.5074, -0.1278, 3)))"

# Test database models
python -c "from app.db import engine; from app.models import Base; Base.metadata.create_all(bind=engine); print('Database tables created')"
```

## ⚠️ Known Limitations

### API Limitations
- **Open-Meteo Rate Limits**: 10,000 requests per day (generous for development)
- **Forecast Range**: Maximum 16 days for weather forecasts
- **Geocoding Accuracy**: Depends on Open-Meteo's geocoding database

### Technical Limitations
- **SQLite Database**: Single-file database (not suitable for high concurrency)
- **No Authentication**: No user authentication or authorization
- **No Caching**: No caching layer for API responses
- **Limited Error Recovery**: Basic error handling without retry logic

### Browser Limitations
- **HTTPS Required**: Geolocation API requires HTTPS in production
- **Browser Support**: Geolocation not supported in all browsers
- **Permission Required**: User must grant location permission

## 🔧 Development

### Project Structure
```
weather-app/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI application and routes
│   │   ├── db.py                # Database configuration
│   │   ├── models.py            # SQLAlchemy ORM models
│   │   ├── schemas.py           # Pydantic schemas
│   │   ├── services/
│   │   │   ├── geocode.py       # Geocoding service (Open-Meteo)
│   │   │   ├── weather.py       # Weather data service (Open-Meteo)
│   │   │   └── export.py        # Data export service
│   │   └── utils/
│   │       └── validation.py    # Input validation utilities
│   ├── static/
│   │   └── index.html           # Web interface
│   └── requirements.txt
└── README.md
```

### Adding New Features
1. Add route handlers in `app/main.py`
2. Create corresponding schemas in `app/schemas.py`
3. Add database models in `app/models.py` if needed
4. Implement business logic in `app/services/`

## 📝 Notes

### Author Information
The `/info` endpoint includes:
- **Author**: Muhammad Salman Khan
- **PM Accelerator**: Product Manager Accelerator program information
- **Notes**: Built for AI Engineer Intern Technical Assessment

### Production Considerations
- **Database**: Consider PostgreSQL for production use
- **Authentication**: Add user authentication and authorization
- **Caching**: Implement Redis or similar for API response caching
- **HTTPS**: Configure SSL certificates for geolocation support
- **Monitoring**: Add logging and monitoring for production deployment

## 📄 License

This project is part of the PM Accelerator assessment and is built for educational purposes.
