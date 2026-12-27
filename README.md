# 📱 Flutter & Web Development Projects

### Mobile Application Development | Frontend Development | API Integration

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile_Development-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/HTML5-Web_Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Web_Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Application_Logic-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## 📌 Overview

This repository contains three development projects created to practice mobile application development and frontend web development.

The projects demonstrate the use of Flutter, Dart, HTML, CSS, and JavaScript to build user interfaces, implement navigation, display information, and integrate external APIs.

### Projects Included

| Project | Technology | Description |
|---|---|---|
| My Shopping App | Flutter & Dart | A shopping application interface with product categories and a cart screen. |
| Weather Website | HTML, CSS & JavaScript | A weather website that retrieves weather information using an external API. |
| Profile App | Flutter & Dart | A mobile application that displays personal information and educational details. |

---

# 🛍️ 1. My Shopping App

<details>
<summary><strong>Project Overview</strong></summary>

My Shopping App is a Flutter-based mobile application designed to demonstrate a basic shopping interface.

It provides different product categories, including clothing, vegetables, and fruits. Users can browse product items and access a shopping cart screen.

The project focuses on Flutter widgets, reusable components, screen layouts, and navigation.

</details>

### ✨ Features

- Splash screen.
- Home screen with a shopping interface.
- Different product categories:
  - Clothing
  - Vegetables
  - Fruits
- Reusable product item widgets.
- Product information display.
- Shopping cart screen.
- Predefined cart items.
- Total price calculation based on the displayed cart items.
- Basic checkout interface.

### 🛠️ Technologies Used

- Flutter
- Dart
- Material Design Widgets

### 🔄 Application Workflow

```text
       Start Application
              |
              v
          Splash Screen
              |
              v
           Home Screen
              |
       -----------------
       |       |       |
       v       v       v
    Clothing Vegetables Fruits
       |       |       |
       -----------------
              |
              v
        Product Display
              |
              v
          Cart Screen
              |
              v
       Total Price Display
              |
              v
       Checkout Interface
```

### ⚙️ Installation and Setup

1. Install Flutter SDK.
2. Install Android Studio or Visual Studio Code.
3. Clone the repository:

```bash
git clone <your-repository-url>
```

4. Open the shopping app project folder:

```bash
cd shopping_app
```

5. Install dependencies:

```bash
flutter pub get
```

6. Run the application:

```bash
flutter run
```

### 📌 Current Limitations

- Product information is predefined in the application.
- Cart items are not dynamically managed.
- Checkout is a basic interface and is not connected to an order-processing system.
- No database integration is implemented.
- No real payment gateway is connected.

---

# 🌦️ 2. Weather Website

<details>
<summary><strong>Project Overview</strong></summary>

The Weather Website is a frontend web application that allows users to search for weather information by entering a city name.

It uses JavaScript and the OpenWeatherMap API to retrieve weather data and display it on the website.

The project demonstrates API integration, asynchronous JavaScript, DOM manipulation, and frontend development.

</details>

### ✨ Features

- Search weather by city name.
- Fetch weather information using an external API.
- Display temperature in Celsius.
- Display weather conditions.
- Weather condition icons or emojis.
- Display humidity information.
- Display wind speed.
- Display precipitation information where returned by the API.
- Error handling for invalid city names or unsuccessful requests.
- Responsive website interface.

### 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- OpenWeatherMap API
- Fetch API

### 🔄 Application Workflow

```text
        Open Website
             |
             v
       Enter City Name
             |
             v
       JavaScript Function
             |
             v
       Send API Request
             |
             v
      OpenWeatherMap API
             |
             v
       Receive Weather Data
             |
             v
       Process JSON Response
             |
             v
       Update Website UI
             |
             v
      Display Weather Details
```

### ⚙️ Installation and Setup

1. Clone the repository:

```bash
git clone <your-repository-url>
```

2. Open the Weather Website project folder:

```bash
cd weather-website
```

3. Open the project in Visual Studio Code.

4. Get an API key from OpenWeatherMap:

   https://openweathermap.org/api

5. Add your API key to the JavaScript configuration:

```javascript
const apiKey = "YOUR_API_KEY";
```

6. Open `index.html` in your browser or run it using the Live Server extension.

### 📌 Current Limitations

- Weather information depends on the external API.
- An internet connection is required.
- The API key is used on the frontend, so it can be viewed by website visitors.
- No automatic location detection is implemented.
- No extended weather forecast functionality is implemented.

---

# 👤 3. Profile App

<details>
<summary><strong>Project Overview</strong></summary>

The Profile App is a Flutter-based mobile application designed to display personal and educational information through a simple user interface.

The application includes a welcome screen, profile information, and an education screen.

It demonstrates Flutter navigation, reusable widgets, layouts, and displaying images from network sources.

</details>

### ✨ Features

- Welcome screen.
- Personal profile information.
- Educational details.
- Separate education screen.
- Navigation between application screens.
- Profile image displayed using a network image.
- Simple and clean user interface.

### 🎓 Educational Information

The application displays the following educational information:

| Education Level | Institution |
|---|---|
| BS Software Engineering | Sir Syed University of Engineering and Technology |
| SSC | Army Public School (COD) |
| HSC | Government Degree Boys College, Gulistan-e-Johar |

### 🛠️ Technologies Used

- Flutter
- Dart
- Material Design Widgets
- Network Image

### 🔄 Application Workflow

```text
        Start Application
              |
              v
         Welcome Screen
              |
              v
         Profile Screen
              |
       -----------------
       |               |
       v               v
  Profile Details  Education Screen
       |               |
       -----------------
              |
              v
       Display Information
```

### ⚙️ Installation and Setup

1. Install Flutter SDK.
2. Clone the repository:

```bash
git clone <your-repository-url>
```

3. Open the Profile App project folder:

```bash
cd profile_app
```

4. Install dependencies:

```bash
flutter pub get
```

5. Run the application:

```bash
flutter run
```

### 📌 Current Limitations

- Profile information is hardcoded.
- Educational details are predefined.
- No database integration is implemented.
- Profile information cannot be edited dynamically.
- The profile image requires an internet connection when loaded from a network source.

---

# 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Flutter application programming |
| HTML5 | Web page structure |
| CSS3 | Website styling and layout |
| JavaScript | Application logic and API integration |
| OpenWeatherMap API | Weather information retrieval |
| Fetch API | HTTP requests and API communication |
| Material Design | Mobile application UI components |

---

# 📂 Suggested Repository Structure

The following is a suggested structure for organizing the three projects. Actual folder names may differ depending on your repository.

```text
Flutter-Web-Development-Projects/
│
├── My-Shopping-App/
│   ├── lib/
│   ├── android/
│   ├── ios/
│   ├── pubspec.yaml
│   └── README.md
│
├── Weather-Website/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── README.md
│
├── Profile-App/
│   ├── lib/
│   ├── android/
│   ├── ios/
│   ├── pubspec.yaml
│   └── README.md
│
└── README.md
```

---

# 🎯 Learning Outcomes

Through these projects, the following development concepts were practiced:

- Understanding Flutter application structure.
- Creating mobile application interfaces using Flutter widgets.
- Working with Dart programming language.
- Building reusable UI components.
- Implementing basic screen navigation.
- Designing web pages using HTML and CSS.
- Using JavaScript for frontend functionality.
- Integrating external APIs into web applications.
- Sending HTTP requests using the Fetch API.
- Handling JSON responses.
- Displaying dynamic information on a webpage.
- Understanding basic application workflows.

---

# 🚀 Future Improvements

### My Shopping App
- Add dynamic product management.
- Implement add-to-cart and remove-from-cart functionality.
- Integrate a database.
- Add user authentication.
- Connect a payment gateway.
- Implement real order processing.

### Weather Website
- Add automatic location detection.
- Display a five-day weather forecast.
- Improve mobile responsiveness.
- Add weather maps.
- Improve API error handling.
- Secure API credentials through a backend service.

### Profile App
- Add editable profile information.
- Integrate database storage.
- Add user authentication.
- Allow users to upload profile pictures.
- Improve UI design and navigation.

---

# 👨‍💻 About Me

I am a Software Engineering student interested in mobile application development, frontend development, and software engineering.

I enjoy building practical projects to improve my programming skills, understand application architecture, and gain experience with different development technologies.

### Areas of Interest

- Mobile Application Development
- Flutter & Dart
- Frontend Web Development
- JavaScript
- API Integration
- Software Engineering

---

# ⭐ Support

If you find these projects useful, consider giving this repository a star ⭐.

Thank you for visiting!
