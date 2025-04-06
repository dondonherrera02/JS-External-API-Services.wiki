# Weather & Currency Exchange Web Application

This is a simple web application that showcases two core features:
- **Live Weather Display** for Calgary using a free weather API.
- **Currency Exchange Converter** using a free currency exchange API.

The application also demonstrates **data persistence** using `localStorage` and `sessionStorage`, and implements a **basic rate limiting** technique to avoid excessive API requests.

---

## 🌦️ Feature 1: Current Weather Information (20 Marks)

### Description
The weather section fetches and displays:
- **Temperature**
- **Weather description** (e.g., "Partially Cloudy", "Snowing")
- **Timestamp** of the retrieved data

### Technologies Used
- HTML, CSS, JavaScript
- Free Weather API (e.g., OpenWeatherMap)
- `.env` for API key protection

### Key Functionalities
- ✅ Temperature, description, and timestamp are displayed for Calgary
- ✅ Styled using CSS for clarity and usability
- ✅ API key securely stored in a `.env` file (do not push this to GitHub!)
- ✅ Clean and well-documented code following best practices

---

## 💱 Feature 2: Currency Exchange Service (20 Marks)

### Description
This section allows users to convert currencies using real-time exchange rates.

### Technologies Used
- HTML, CSS, JavaScript
- Free Currency Exchange API (e.g., ExchangeRate-API)
- `.env` for API key protection

### Key Functionalities
- ✅ Users can select from at least **10 currencies**
- ✅ Convert between any two selected currencies
- ✅ Display exchange rate (e.g., `1 USD = 1.44 CAD`)
- ✅ Secure API key using `.env`
- ✅ Organized, commented, and clean code

---

## 💾 Feature 3: Data Persistence & Rate Limiting (10 Marks)

### Description
To reduce API requests and provide a better user experience, the app:
- Stores recent **weather info** and **currency rates** using:
  - `localStorage` (for persistent data)
  - `sessionStorage` (for session-specific data)
- Implements a **rate-limiting mechanism** to prevent excessive API calls

### Key Functionalities
- ✅ Weather and currency data stored and loaded without re-calling the API
- ✅ Timestamp-based cache expiration to validate freshness
- ✅ Rate limit: restrict API calls within a defined time interval


