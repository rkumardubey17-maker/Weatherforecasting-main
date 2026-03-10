# 🌦️ Weather App

A simple **Weather Application** built using **HTML, CSS, and JavaScript** that fetches real-time weather data using the **OpenWeatherMap API**.
Users can enter a city name and instantly get the **current temperature and weather description**.

---

## 📌 Features

* Search weather by **city name**
* Displays **temperature in Celsius**
* Shows **weather description**
* Handles **invalid city errors**
* Clean and responsive UI
* Uses **Fetch API (Async/Await)**

---

## 🛠️ Technologies Used

* **HTML5**
* **CSS3**
* **JavaScript (ES6)**
* **Fetch API**
* **OpenWeatherMap API**

---

## 📂 Project Structure

```
Weather-App
│
├── index.html
├── style.css
├── script.js
├── images.jpeg
└── README.md
```

---

## ⚙️ How to Run the Project

1. Clone the repository

```
git clone https://github.com/your-username/weather-app.git
```

2. Open the project folder

```
cd weather-app
```

3. Open **index.html** in your browser.

---

## 🔑 API Used

This project uses the **OpenWeatherMap API** to fetch real-time weather data.

API Endpoint used:

```
https://api.openweathermap.org/data/2.5/weather
```

You can get your API key from:

https://openweathermap.org/api

---

## 🚀 How It Works

1. User enters a **city name**
2. When the **Get Weather** button is clicked:

   * JavaScript sends a request to the OpenWeather API using **Fetch API**
3. The API returns weather data in **JSON format**
4. The app extracts:

   * City Name
   * Temperature
   * Weather Description
5. The information is displayed on the screen

---

## ❗ Error Handling

If the user enters an **invalid city name**, the application displays:

```
City not found. Please try again.
```

---

## 📸 Screenshot

(Add a screenshot of your project here)

```
![Weather App Screenshot](screenshot.png)
```

---

## 🎯 Future Improvements

* Add weather **icons**
* Add **5-day forecast**
* Show **humidity, wind speed, pressure**
* Add **loading spinner**
* Detect **user location automatically**

---

⭐ If you like this project, consider giving it a **star on GitHub**!
