# 🚀 Startup Planet API

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.21.2-blue.svg)](https://expressjs.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![API Version](https://img.shields.io/badge/API-v1.0.0-orange.svg)]()

A comprehensive RESTful API providing access to a curated dataset of the world's most promising startups. This API offers detailed information about innovative companies across various industries, continents, and funding stages.

## 📋 Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [API Endpoints](#api-endpoints)
- [Data Structure](#data-structure)
- [Usage Examples](#usage-examples)
- [Query Parameters](#query-parameters)
- [Response Format](#response-format)
- [Error Handling](#error-handling)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- 📊 **35 Startup Profiles**: Comprehensive data on innovative companies worldwide
- 🌍 **Global Coverage**: Startups from 6 continents and 15+ countries
- 🏭 **Industry Diversity**: 12 different industries including AI, FinTech, Healthcare, and more
- 🔍 **Flexible Filtering**: Search by country, continent, industry, funding status, and MVP status
- 🚀 **RESTful Design**: Clean, intuitive API endpoints
- ⚡ **Fast Response**: Optimized for quick data retrieval
- 🔒 **CORS Enabled**: Ready for frontend integration

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/bakadja/startup-planet.git

# Navigate to project directory
cd startup-planet

# Install dependencies
npm install

# Start the server
npm start
```

The API will be available at `http://localhost:8000`

## 🛠️ Installation

### Prerequisites

- Node.js 18.x or higher
- npm or yarn package manager

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/bakadja/startup-planet.git
   cd startup-planet
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Verify installation**
   ```bash
   curl http://localhost:8000/api
   ```

## 🔗 API Endpoints

### Base URL
```
http://localhost:8000/api
```

### Endpoints Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api` | Get all startups with optional filtering |
| `GET` | `/api/:field/:term` | Search startups by specific field |

### 1. Get All Startups

```http
GET /api
```

Retrieve all startups with optional query parameter filtering.

#### Query Parameters
- `industry` - Filter by industry (e.g., "AI", "FinTech", "Healthcare")
- `country` - Filter by country (e.g., "USA", "Germany", "Australia")
- `continent` - Filter by continent (e.g., "North America", "Europe", "Asia")
- `is_seeking_funding` - Filter by funding status (true/false)
- `has_mvp` - Filter by MVP status (true/false)

### 2. Search by Field

```http
GET /api/:field/:term
```

Search startups using path parameters.

#### Parameters
- `field` - Search field (country, continent, or industry only)
- `term` - Search term (case-insensitive)

#### Allowed Fields
- `country` - Search by country name
- `continent` - Search by continent name  
- `industry` - Search by industry type

## 📊 Data Structure

Each startup object contains the following properties:

```json
{
  "id": 0,
  "name": "NextGen Dynamics",
  "industry": "Renewable Energy",
  "founded": 2018,
  "country": "Australia",
  "continent": "Oceania",
  "business_address": {
    "street": "824 Venture Lane",
    "city": "Sydney",
    "state": "New South Wales"
  },
  "founders": [
    {
      "name": "Maria Al-Farsi",
      "role": "CEO"
    }
  ],
  "employees": 45,
  "website": "https://www.nextgendynamics.com",
  "mission_statement": "Revolutionizing renewable energy with cutting-edge innovation.",
  "description": "NextGen Dynamics specializes in renewable energy solutions designed for the future.",
  "is_seeking_funding": false,
  "has_mvp": false
}
```

## 💡 Usage Examples

### Get All Startups
```bash
curl http://localhost:8000/api
```

### Filter by Industry
```bash
curl "http://localhost:8000/api?industry=AI"
```

### Filter by Multiple Parameters
```bash
curl "http://localhost:8000/api?country=USA&is_seeking_funding=true"
```

### Search by Country (Path Parameter)
```bash
curl http://localhost:8000/api/country/germany
```

### Search by Continent
```bash
curl http://localhost:8000/api/continent/europe
```

### JavaScript Fetch Example
```javascript
// Get all AI startups seeking funding
fetch('http://localhost:8000/api?industry=AI&is_seeking_funding=true')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

### Python Requests Example
```python
import requests

# Get all startups from Asia
response = requests.get('http://localhost:8000/api/continent/asia')
startups = response.json()

for startup in startups:
    print(f"{startup['name']} - {startup['industry']}")
```

## 🔍 Query Parameters

### Available Industries
- AI
- FinTech  
- Healthcare
- EdTech
- E-commerce
- Renewable Energy
- Cybersecurity
- Agriculture
- Blockchain
- Robotics
- Gaming
- SaaS

### Available Countries
- USA, Germany, Australia, India, Brazil, France, Mexico, Sweden, Japan, South Korea, UAE, UK, South Africa

### Available Continents
- North America, Europe, Asia, Oceania, South America, Africa

## 📤 Response Format

### Success Response
```json
[
  {
    "id": 1,
    "name": "TechNova AI",
    "industry": "AI",
    // ... other fields
  }
]
```

### Error Response
```json
{
  "message": "Search field not allowed. Please use only country, continent, industry"
}
```

## ❌ Error Handling

| Status Code | Description |
|-------------|-------------|
| `200` | Success |
| `400` | Bad Request - Invalid search field |
| `404` | Not Found - Endpoint doesn't exist |

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make your changes**
4. **Commit your changes**
   ```bash
   git commit -m 'Add some amazing feature'
   ```
5. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```
6. **Open a Pull Request**

### Development Guidelines

- Follow existing code style and conventions
- Add appropriate error handling
- Test your changes thoroughly
- Update documentation as needed

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## 🙏 Acknowledgments

- Dataset curated with information from various startup ecosystems
- Built with Express.js and Node.js
- Designed for developers, researchers, and startup enthusiasts

---

**Made with ❤️ by Kevin**

For questions or support, please open an issue on GitHub.

