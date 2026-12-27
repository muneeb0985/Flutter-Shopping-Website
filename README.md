# 📱 Flutter & Web Development Projects

### Mobile Application Development | Frontend Development | API Integration

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile_Development-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/HTML5-Web_Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Web_Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Application_Logic-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

<p align="center">
  A collection of three practical software development projects demonstrating Flutter mobile applications, interactive web development, UI design, application navigation, and third-party API integration.
</p>

---

## 📌 Overview

This repository contains three application development projects built using **Flutter, Dart, HTML5, CSS3, and JavaScript**.

Each project focuses on a different area of software development, providing hands-on experience in building mobile interfaces, creating interactive websites, navigating between application screens, and integrating external APIs.

### Projects Included

| Project | Platform | Technologies | Main Functionality |
|---|---|---|---|
| 🛍️ My Shopping App | Mobile | Flutter, Dart | Product categories, shopping cart interface, and checkout screen |
| 🌦️ Weather Website | Web | HTML, CSS, JavaScript, OpenWeatherMap API | Search and display current weather information |
| 👤 Profile App | Mobile | Flutter, Dart | Personal information and educational background |

## 📑 Table of Contents

- [Overview](#-overview)
- [My Shopping App](#-1-my-shopping-app)
- [Weather Website](#-2-weather-website)
- [Profile App](#-3-profile-app)
- [Installation and Setup](#️-installation--setup)
- [Repository Structure](#-repository-structure)
- [Technical Skills](#-technical-skills-demonstrated)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [About Me](#-about-me)

---

# 🛍️ 1. My Shopping App

<p>
  <img src="https://img.shields.io/badge/Flutter-Mobile_Application-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart">
</p>

## Project Overview

**My Shopping App** is a mobile shopping application developed using Flutter and Dart.

The application provides a basic shopping interface where users can explore different product categories, view products, access a shopping cart, and proceed to a checkout screen.

The main objective of this project is to understand Flutter's widget-based architecture, reusable components, screen navigation, grid layouts, and basic calculations.

## Key Features

| Feature | Description |
|---|---|
| Splash Screen | Displays an introductory screen before opening the home screen. |
| Home Screen | Provides navigation to different shopping categories. |
| Clothing Category | Displays clothing products in a two-column grid. |
| Vegetables Category | Displays vegetable products with names and prices. |
| Fruits Category | Displays fruit products with names and prices. |
| Reusable Product Cards | Uses a reusable `ProductItem` widget to display product information. |
| Shopping Cart | Displays predefined cart items and their prices. |
| Price Calculation | Calculates the total price of displayed cart items. |
| Checkout Screen | Displays the calculated total and a Confirm Order button. |

## Application Workflow

```text
              APPLICATION START
                      |
                      v
                  SPLASH SCREEN
                      |
                (After 3 Seconds)
                      |
                      v
                   HOME SCREEN
                      |
           +-----------+-----------+
           |           |           |
           v           v           v
        CLOTHING   VEGETABLES     FRUITS
           |           |           |
           +-----------+-----------+
                      |
                      v
                  PRODUCT VIEW
                      |
                      v
                 SHOPPING CART
                      |
                      v
                PRICE CALCULATION
                      |
                      v
                 CHECKOUT SCREEN
                      |
                      v
                ORDER CONFIRMATION
```

## Technologies and Components

| Technology / Component | Purpose |
|---|---|
| Flutter | Framework used to develop the mobile application. |
| Dart | Programming language used for application logic. |
| Material Design | Provides the application's UI components. |
| `MaterialApp` | Initializes the Flutter application. |
| `Scaffold` | Provides the basic structure of application screens. |
| `Navigator.push()` | Navigates between application screens. |
| `Navigator.pushReplacement()` | Replaces the splash screen with the home screen. |
| `GridView.builder()` | Displays products in a grid layout. |
| `Image.network()` | Loads product images from external URLs. |
| `ProductItem` | Reusable widget for displaying product cards. |
| `fold()` | Calculates the total price of cart items. |

## Main Application Components

| Component | Responsibility |
|---|---|
| `MyApp` | Initializes the Flutter application. |
| `SplashScreen` | Displays the introductory screen. |
| `HomePage` | Provides navigation to shopping categories. |
| `ClothingPage` | Displays clothing products. |
| `VegetablePage` | Displays vegetable products. |
| `FruitPage` | Displays fruit products. |
| `ProductItem` | Displays reusable product cards. |
| `CartPage` | Displays predefined cart items and calculates their total. |
| `OrderPage` | Displays the order total and confirmation button. |

## Implementation Highlights

- Built multiple application screens using Flutter widgets.
- Implemented navigation using Flutter's Navigator.
- Created a splash screen with a three-second navigation delay.
- Used `GridView.builder()` to display products.
- Created reusable product cards to avoid repeating UI code.
- Used Dart's `fold()` method to calculate the cart total.
- Loaded product images using external image URLs.
- Organized the application into separate screens and components.

## Current Limitations

- Add to Cart buttons do not dynamically add products to the cart.
- Shopping cart items are predefined.
- Product information is hardcoded.
- Checkout confirmation is not connected to an order-processing system.
- Database integration is not implemented.
- Online payment processing is not available.

---

# 🌦️ 2. Weather Website

<p>
  <img src="https://img.shields.io/badge/HTML5-Web_Structure-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Web_Styling-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Application_Logic-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/API-OpenWeatherMap-orange?style=flat-square" alt="OpenWeatherMap">
</p>

## Project Overview

**Weather Website** is an interactive web application developed using HTML5, CSS3, and JavaScript.

The application integrates the **OpenWeatherMap Current Weather API** to retrieve current weather information based on a city name entered by the user.

It sends an HTTP request to the weather service, processes the returned JSON response, and updates the website to display available weather information without reloading the page.

This project provides practical experience with API integration, asynchronous JavaScript, Fetch API, JSON processing, DOM manipulation, and error handling.

## Key Features

| Feature | Description |
|---|---|
| City Search | Allows users to search for weather information by city name. |
| Weather API Integration | Retrieves current weather information from OpenWeatherMap. |
| Temperature Display | Displays temperature in Celsius. |
| Weather Description | Shows conditions such as cloudy, clear, and rainy. |
| Weather Emojis | Displays weather-related emojis based on conditions. |
| Humidity | Displays humidity percentage. |
| Wind Information | Displays wind speed returned by the API. |
| Precipitation | Displays available rainfall or snowfall measurements. |
| Error Handling | Handles invalid city searches and API request errors. |
| Dynamic Updates | Updates weather information without reloading the page. |

## Application Workflow

```text
             USER OPENS WEBSITE
                      |
                      v
                ENTER CITY NAME
                      |
                      v
                 SUBMIT SEARCH
                      |
                      v
               JAVASCRIPT EVENT
                      |
                      v
                FETCH API REQUEST
                      |
                      v
              OPENWEATHERMAP API
                      |
                      v
                 JSON RESPONSE
                      |
                      v
             PROCESS WEATHER DATA
                      |
                      v
             UPDATE WEBSITE CONTENT
                      |
                +------+------+
                |             |
                v             v
         VALID RESPONSE    API ERROR
                |             |
                v             v
         DISPLAY WEATHER  SHOW ERROR MESSAGE
```

## Weather Information

| Information | Description |
|---|---|
| City Name | Displays the searched city. |
| Temperature | Shows temperature in Celsius. |
| Weather Description | Displays the current weather condition. |
| Weather Emoji | Shows an emoji based on weather conditions. |
| Humidity | Displays humidity percentage. |
| Wind Speed | Displays wind speed returned by the API. |
| Precipitation | Displays available rainfall or snowfall measurements. |

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Defines the website structure and content. |
| CSS3 | Handles styling, layouts, and visual presentation. |
| JavaScript | Implements application logic and dynamic functionality. |
| Fetch API | Sends HTTP requests to the weather service. |
| OpenWeatherMap API | Provides current weather information. |
| DOM Manipulation | Updates website elements dynamically. |
| JSON | Handles structured API response data. |

## API Integration

The application uses the OpenWeatherMap Current Weather Data API.

**API Endpoint:**

```text
https://api.openweathermap.org/data/2.5/weather
```

### Request Parameters

| Parameter | Description |
|---|---|
| `q` | City name entered by the user. |
| `appid` | OpenWeatherMap API key. |
| `units=metric` | Requests temperature in Celsius. |

### Example API Request

```text
https://api.openweathermap.org/data/2.5/weather?q=Karachi&appid=YOUR_API_KEY&units=metric
```

### JavaScript Concepts

- Fetch API
- Async/Await
- Promises
- Try/Catch error handling
- DOM manipulation
- Event listeners
- Conditional statements
- JSON response processing
- Asynchronous programming

## Current Limitations

- Weather information is searched by city name only.
- Automatic location detection is not implemented.
- Multi-day weather forecasting is not available.
- An internet connection and API availability are required.
- Precipitation information depends on the measurements returned by the API.
- Client-side API keys can be viewed by website visitors and require additional protection for public deployment.

---

# 👤 3. Profile App

<p>
  <img src="https://img.shields.io/badge/Flutter-Mobile_Application-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart">
</p>

## Project Overview

**Profile App** is a personal profile mobile application developed using Flutter and Dart.

The application presents personal information and educational background through multiple screens. Users can navigate between a welcome screen, personal profile screen, and education screen.

The main purpose of this project is to practice Flutter UI development, screen navigation, image presentation, text styling, and organizing layouts with built-in widgets.

## Key Features

| Feature | Description |
|---|---|
| Welcome Screen | Displays a welcome message and profile introduction. |
| Profile Information | Presents personal details such as name, telephone number, email, and GitHub information. |
| Profile Image | Displays a profile picture using a network image. |
| Education Screen | Presents educational qualifications and institution names. |
| Multi-Screen Navigation | Supports navigation between the welcome, profile, and education screens. |
| Custom Styling | Uses background colors, text styles, spacing, and Flutter widgets. |

## Application Workflow

```text
              APPLICATION START
                      |
                      v
                 WELCOME SCREEN
                      |
                      v
                  SEE MY INFO
                      |
                      v
              PROFILE INFORMATION
                      |
                      v
                   EDUCATION
                      |
                      v
             ACADEMIC QUALIFICATIONS
```

## Technologies and Components

| Technology / Component | Purpose |
|---|---|
| Flutter | Framework for mobile application development. |
| Dart | Programming language used in the application. |
| Material Design | Provides UI components and layouts. |
| Navigator | Handles navigation between screens. |
| `CircleAvatar` | Displays the profile image. |
| `Image.network()` | Loads images from external URLs. |
| `Column` | Organizes elements vertically. |
| `Container` | Provides layout and styling. |
| `Text` | Displays profile and educational information. |
| `ElevatedButton` | Provides interactive navigation buttons. |

## Main Application Components

| Component | Responsibility |
|---|---|
| `MyApp` | Initializes the Flutter application. |
| `FirstPage` | Displays the welcome screen. |
| `SecondPage` | Displays personal profile information. |
| `ThirdPage` | Displays educational background. |

## Information Displayed

### Personal Information

- Name
- Telephone number
- Email address
- GitHub information
- Profile picture

### Educational Background

| Qualification | Institution |
|---|---|
| BS in Software Engineering | Sir Syed University of Engineering and Technology |
| SSC | Army Public School (COD) |
| HSC | Government Degree Boys College (Gulistan-e-Johar) |

## Current Limitations

- Profile information is hardcoded.
- Profile editing functionality is not implemented.
- Authentication and database integration are not included.
- Images are loaded from external URLs.
- Dedicated contact or social media integration is not implemented.

---

# ⚙️ Installation & Setup

Follow these instructions to run the projects on your local machine.

## Prerequisites

Install the following tools:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or [Visual Studio Code](https://code.visualstudio.com/)
- Google Chrome or another modern web browser
- An internet connection
- An OpenWeatherMap API key for the Weather Website

## 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Replace `YOUR_REPOSITORY_URL` with your actual GitHub repository URL.

Navigate to the repository:

```bash
cd Flutter-and-Web-Development-Projects
```

## 2. Run My Shopping App

Navigate to the shopping application folder:

```bash
cd Shopping-App
```

Install the required Flutter dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## 3. Run the Weather Website

Navigate to the weather website folder:

```bash
cd Weather-Website
```

Configure your OpenWeatherMap API key in `index.js`:

```javascript
const apiKey = "YOUR_OPENWEATHERMAP_API_KEY";
```

Open `index.html` in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

**Security Note:** Do not commit a real API key to a public GitHub repository. Client-side API keys can be inspected by website visitors. Use appropriate API restrictions and consider a secure backend proxy when stronger credential protection is required.

## 4. Run the Profile App

Navigate to the profile application folder:

```bash
cd Profile-App
```

Install the required Flutter dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

---

# 📂 Repository Structure

The following is a suggested organization for the three projects. Actual folder and file names may differ depending on the repository implementation.

```text
Flutter-and-Web-Development-Projects/
│
├── Shopping-App/
│   ├── lib/
│   │   └── main.dart
│   ├── pubspec.yaml
│   └── README.md
│
├── Weather-Website/
│   ├── index.html
│   ├── style.css
│   ├── index.js
│   └── README.md
│
├── Profile-App/
│   ├── lib/
│   │   └── main.dart
│   ├── pubspec.yaml
│   └── README.md
│
└── README.md
```

---

# 🧠 Technical Skills Demonstrated

These projects demonstrate practical experience with different areas of application development.

| Area | Technologies and Concepts |
|---|---|
| Mobile Development | Flutter, Dart, Material Design |
| UI Development | Widgets, layouts, reusable components |
| Application Navigation | Multi-screen navigation using Navigator |
| Product Display | GridView and reusable product cards |
| Programming Logic | Variables, functions, collections, and calculations |
| Web Development | HTML5, CSS3, JavaScript |
| API Integration | HTTP requests and third-party APIs |
| Asynchronous Programming | Fetch API, Promises, Async/Await |
| Data Handling | JSON response processing |
| Error Handling | Try/Catch and API error handling |
| User Interaction | Event listeners and DOM manipulation |

---

# 🎯 Learning Outcomes

Through these projects, I gained practical experience in:

- Developing mobile application interfaces using Flutter and Dart.
- Understanding Flutter's widget-based development approach.
- Implementing navigation between multiple application screens.
- Creating reusable UI components.
- Displaying products through grid-based layouts.
- Performing basic calculations using Dart.
- Building interactive websites using HTML, CSS, and JavaScript.
- Integrating third-party APIs into web applications.
- Fetching and processing JSON response data.
- Handling asynchronous operations using Async/Await.
- Updating website elements through DOM manipulation.
- Handling invalid API responses and network errors.
- Organizing application workflows and interface components.

---

# 🔮 Future Improvements

The following enhancements could extend the functionality of these projects.

## 🛍️ My Shopping App

- [ ] Implement functional Add to Cart functionality.
- [ ] Add product quantity management.
- [ ] Introduce individual product detail screens.
- [ ] Integrate Firebase or another database.
- [ ] Add user authentication.
- [ ] Implement order placement and checkout functionality.
- [ ] Improve the overall UI design.

## 🌦️ Weather Website

- [ ] Add multi-day weather forecasting.
- [ ] Implement location-based weather detection.
- [ ] Add improved weather icons and visual elements.
- [ ] Improve responsive design.
- [ ] Add recent city searches.
- [ ] Improve API error handling.
- [ ] Implement secure API key management.

## 👤 Profile App

- [ ] Improve the profile screen design.
- [ ] Add social media links.
- [ ] Include a dedicated technical skills section.
- [ ] Add work experience and projects.
- [ ] Implement editable profile information.
- [ ] Improve layouts for different screen sizes.

---

# 👨‍💻 About Me

I am an aspiring **AI Engineer and Full-Stack Developer** interested in building practical software applications, exploring emerging technologies, and solving real-world problems through software engineering.

My technical interests include:

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Generative AI
- Computer Vision
- Mobile Application Development
- Full-Stack Web Development
- Software Engineering

I enjoy developing hands-on projects, experimenting with different technologies, solving technical problems, and continuously improving my development skills.

---

<p align="center">
  <strong>Thank you for visiting my repository!</strong>
</p>

<p align="center">
  If you find these projects useful, consider giving the repository a ⭐ on GitHub.
</p>
