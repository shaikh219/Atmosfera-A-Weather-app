# Weather Dashboard

A modern, responsive Weather Dashboard built with **React**. This app allows users to search for any city and view the current weather along with a 5-day forecast.


## **Project Structure**

weather-dashboard/
├── public/
│   └── index.html         # HTML template with <div id="root"></div>
├── src/
│   ├── App.jsx            # Main React component
│   ├── index.jsx          # Entry point, renders App into DOM
│   ├── index.css          # Global styles
│   ├── components/        # Reusable UI components
│   │   ├── Header.jsx
│   │   ├── SearchBar.jsx
│   │   ├── WeatherCard.jsx
│   │   ├── ForecastCard.jsx
│   │   └── LoadingSpinner.jsx
│   ├── utils/             # Helper functions & API calls
│   │   ├── api.js         # Fetch weather & forecast data
│   │   └── helpers.js     # Functions like getWeatherIcon, formatDate, processForecastData
│   └── App.css            # Styles specific to App component
├── package.json           # Project dependencies and scripts
└── .env                   # Environment variables (API key)

## **Features**

- Search for any city worldwide  
- Display current weather (temperature, humidity, wind speed, etc.)  
- 5-day forecast with high/low temperatures and weather conditions  
- Responsive and mobile-friendly UI  
- Loading spinner while fetching data  
- Error handling for invalid city input  



## **Getting Started**

### **Prerequisites**

- Node.js >= 14.x
- npm >= 6.x  

### **Installation**

1. Clone the repository:

git clone https://github.com/your-username/weather-dashboard.git
cd weather-dashboard


2. Install dependencies:


npm install

3. Create a `.env` file in the root directory with your OpenWeatherMap API key:

```
REACT_APP_WEATHER_API_KEY=your_api_key_here
```

### **Running the App**


npm start


* The app will run on [http://localhost:3000](http://localhost:3000)

### **Building for Production**


npm run build


* Production-ready files will be in the `build/` folder



## **Technologies Used**

* React 18
* JavaScript (ES6+)
* HTML5 & CSS3
* OpenWeatherMap API



## **Folder Highlights**

* `components/` → Modular, reusable UI components
* `utils/` → API calls and helper functions for cleaner code
* `App.jsx` → Main app logic
* `index.jsx` → Entry point connecting React to HTML



## **Contributing**

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m "Add feature"`
4. Push to the branch: `git push origin feature-name`
5. Create a Pull Request



## **License**

This project is licensed under the MIT License.



## **Acknowledgments**

* OpenWeatherMap API for weather data
* React documentation and community resources
