# 📱 Flutter & Web Development Projects

### A Collection of Mobile Applications, Web Development & API Integration Projects

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile_Development-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/HTML5-Web_Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-Web_Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-Application_Logic-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
</p>

<p align="center">
  <strong>Three Practical Projects Exploring Mobile UI Development, Web Technologies, and Third-Party API Integration</strong>
</p>

---

## 📌 Overview

This repository brings together three application development projects built using **Flutter, Dart, HTML5, CSS3, and JavaScript**.

Each project explores a different area of application development, ranging from mobile shopping interfaces and personal profile applications to interactive websites powered by external APIs.

The collection demonstrates practical experience with UI development, multi-screen navigation, reusable components, product layouts, asynchronous programming, API integration, dynamic data rendering, and application workflows.

## 🚀 Projects Overview

| Project | Platform | Technologies | Main Focus |
|---|---|---|---|
| 🛍️ My Shopping App | Mobile | Flutter, Dart | Shopping interface, product categories, cart, and checkout screens |
| 🌦️ Weather Website | Web | HTML, CSS, JavaScript, OpenWeatherMap API | Real-time weather information through API integration |
| 👤 Profile App | Mobile | Flutter, Dart | Personal information and educational background presentation |

## 📑 Table of Contents

- [My Shopping App](#-1-my-shopping-app)
- [Weather Website](#-2-weather-website)
- [Profile App](#-3-profile-app)
- [Installation & Setup](#️-installation--setup)
- [Repository Structure](#-repository-structure)
- [Technical Skills Demonstrated](#-technical-skills-demonstrated)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

# 🛍️ 1. My Shopping App

<p>
  <img src="https://img.shields.io/badge/Flutter-Mobile_Application-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/>
</p>

## 📖 Project Overview

**My Shopping App** is a mobile shopping application developed using Flutter and Dart.

The application provides a simple shopping experience where users can explore different product categories, view products, navigate to a shopping cart, and proceed to an order confirmation screen.

It focuses on Flutter's widget-based architecture, screen navigation, reusable UI components, grid-based product displays, and basic price calculations.

## ✨ Key Features

| Feature | Description |
|---|---|
| Splash Screen | Displays the application name and welcome message before navigating to the home screen. |
| Home Screen | Provides navigation to different shopping categories. |
| Clothing Category | Displays clothing products in a two-column grid layout. |
| Vegetables Category | Displays vegetable products with names and prices. |
| Fruits Category | Displays fruit products with names and prices. |
| Reusable Product Cards | Displays product images, names, prices, and Add to Cart buttons. |
| Shopping Cart | Displays predefined shopping cart items and their prices. |
| Price Calculation | Calculates the total price of the displayed cart items. |
| Checkout Screen | Displays the calculated order total and a Confirm Order button. |

## 🔄 Application Workflow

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

## 🛠️ Technologies & Implementation

| Technology / Component | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development. |
| Dart | Programming language used for application logic. |
| Material Design | Provides the application's UI components and visual structure. |
| `MaterialApp` | Initializes the Flutter application. |
| `Scaffold` | Provides the basic structure of application screens. |
| `Navigator.push()` | Navigates between application screens. |
| `Navigator.pushReplacement()` | Replaces the splash screen with the home screen. |
| `GridView.builder()` | Displays products in a grid layout. |
| `Image.network()` | Loads product images from external URLs. |
| `ProductItem` | Reusable product card widget. |
| `fold()` | Calculates the total cart price. |

## 🧩 Main Application Components

| Component | Responsibility |
|---|---|
| `MyApp` | Initializes the Flutter application. |
| `SplashScreen` | Displays the introductory screen. |
| `HomePage` | Provides navigation to shopping categories. |
| `ClothingPage` | Displays clothing products. |
| `VegetablePage` | Displays vegetable products. |
| `FruitPage` | Displays fruit products. |
| `ProductItem` | Provides reusable product cards. |
| `CartPage` | Displays cart items and calculates the total. |
| `OrderPage` | Displays the order total and confirmation button. |

## ⚙️ Implementation Highlights

- Built application screens using Flutter's widget system.
- Implemented screen navigation using Flutter's Navigator.
- Added a splash screen with a three-second navigation delay.
- Used `GridView.builder()` to display products.
- Created reusable product components to avoid repeated UI code.
- Used Dart's `fold()` method for cart price calculation.
- Loaded product images using network image URLs.

## ⚠️ Current Limitations

- Add to Cart buttons do not currently add products dynamically.
- Shopping cart items are predefined.
- Product information is hardcoded.
- Checkout confirmation is not connected to an order-processing system.
- Database integration and payment processing are not implemented.

---

# 🌦️ 2. Weather Website

<p>
  <img src="https://img.shields.io/badge/HTML5-Web_Structure-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-Application_Logic-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/API-OpenWeatherMap-orange?style=flat-square" alt="OpenWeatherMap"/>
</p>

## 📖 Project Overview

**Weather Website** is an interactive web application developed using HTML5, CSS3, and JavaScript.

It integrates the **OpenWeatherMap Current Weather API** to retrieve weather information based on a city entered by the user.

The application sends requests to the weather API, processes the returned JSON response, and dynamically displays weather information without requiring a page reload.

This project demonstrates practical experience with third-party API integration, asynchronous JavaScript, HTTP requests, DOM manipulation, and error handling.

## ✨ Key Features

| Feature | Description |
|---|---|
| City Search | Allows users to search for weather information by entering a city name. |
| Weather API Integration | Retrieves current weather information through OpenWeatherMap. |
| Temperature Display | Displays temperature in Celsius. |
| Weather Description | Shows conditions such as cloudy, clear, and rainy. |
| Weather Emojis | Displays weather-related emojis based on weather conditions. |
| Humidity Information | Displays the humidity percentage. |
| Wind Information | Displays wind speed returned by the API. |
| Precipitation Information | Displays available rainfall or snowfall measurements. |
| Error Handling | Displays messages when a city cannot be found or an API request fails. |
| Dynamic Content | Updates weather information without reloading the page. |

## 🔄 Application Workflow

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
               +-------+-------+
               |               |
               v               v
         VALID RESPONSE     API ERROR
               |               |
               v               v
        DISPLAY WEATHER   SHOW ERROR MESSAGE
```

## 🌤️ Weather Information

| Information | Description |
|---|---|
| City Name | Displays the searched city. |
| Temperature | Shows temperature in Celsius. |
| Weather Description | Displays the current weather condition. |
| Weather Emoji | Shows an emoji based on weather conditions. |
| Humidity | Displays humidity percentage. |
| Wind Speed | Displays wind speed returned by the API. |
| Precipitation | Displays available rainfall or snowfall measurements. |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Defines the website structure. |
| CSS3 | Handles styling and page layouts through `style.css`. |
| JavaScript | Implements application logic and dynamic content. |
| Fetch API | Sends HTTP requests to the weather service. |
| OpenWeatherMap API | Provides current weather information. |
| DOM Manipulation | Updates website elements dynamically. |
| JSON | Handles structured API response data. |

## 🔌 API Integration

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

### JavaScript Concepts Implemented

- Async/Await
- Fetch API
- Promises
- Try/Catch Error Handling
- DOM Manipulation
- Event Listeners
- Conditional Statements
- JSON Response Handling

## ⚠️ Current Limitations

- Weather information is searched by city name only.
- Automatic location detection is not implemented.
- Multi-day weather forecasting is not available.
- An internet connection and API availability are required.
- Precipitation information depends on available rainfall and snowfall measurements rather than a dedicated precipitation probability field.

---

# 👤 3. Profile App

<p>
  <img src="https://img.shields.io/badge/Flutter-Mobile_Application-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/>
</p>

## 📖 Project Overview

**Profile App** is a personal profile mobile application developed using Flutter and Dart.

The application presents personal information and educational background through multiple screens. Users can navigate between a welcome page, personal profile page, and education page.

The project focuses on Flutter UI development, screen navigation, image presentation, text styling, and organizing application layouts using built-in widgets.

## ✨ Key Features

| Feature | Description |
|---|---|
| Welcome Screen | Displays a welcome message and profile introduction. |
| Profile Information | Presents personal details such as name, contact information, email, and GitHub information. |
| Profile Image | Displays a profile picture using a network image. |
| Education Screen | Presents educational qualifications and institution names. |
| Multi-Screen Navigation | Supports navigation between welcome, profile, and education screens. |
| Custom Styling | Uses background colors, text styles, spacing, and Flutter widgets. |

## 🔄 Application Workflow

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

## 🛠️ Technologies & Components

| Technology / Component | Purpose |
|---|---|
| Flutter | Mobile application development framework. |
| Dart | Programming language. |
| Material Design | Provides UI components and layouts. |
| Navigator | Handles navigation between screens. |
| `CircleAvatar` | Displays the profile image. |
| `Image.network()` | Loads images from external URLs. |
| `Column` | Organizes elements vertically. |
| `Container` | Provides layout and styling. |
| `Text` | Displays profile and educational information. |
| `ElevatedButton` | Provides interactive navigation buttons. |

## 🧩 Main Application Components

| Component | Responsibility |
|---|---|
| `MyApp` | Initializes the Flutter application. |
| `FirstPage` | Displays the welcome screen. |
| `SecondPage` | Displays personal profile information. |
| `ThirdPage` | Displays educational background. |

## 📚 Information Displayed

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

## ⚠️ Current Limitations

- Profile information is hardcoded.
- Profile editing functionality is not implemented.
- Authentication and database integration are not included.
- Images are loaded from external URLs.
- Dedicated contact or social media integration is not implemented.

---

# ⚙️ Installation & Setup

Follow the instructions below to run each project locally.

## Prerequisites

Make sure the following tools are installed:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or [Visual Studio Code](https://code.visualstudio.com/)
- Google Chrome or another modern web browser
- Internet connection
- OpenWeatherMap API key for the Weather Website

## 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the repository:

```bash
cd Flutter-and-Web-Development-Projects
```

## 2. Run My Shopping App

Navigate to the shopping application directory:

```bash
cd Shopping-App
```

Install dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## 3. Run Weather Website

Navigate to the weather website directory:

```bash
cd Weather-Website
```

Configure your OpenWeatherMap API key in `index.js`:

```javascript
const apiKey = "YOUR_OPENWEATHERMAP_API_KEY";
```

Open `index.html` in your browser.

**Security Note:** Do not commit an actual API key to a public GitHub repository. A client-side key can be inspected by website visitors, so use appropriate restrictions and a secure backend proxy if stronger credential protection is required.

## 4. Run Profile App

Navigate to the profile application directory:

```bash
cd Profile-App
```

Install Flutter dependencies:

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

| Area | Technologies & Concepts |
|---|---|
| Mobile Development | Flutter, Dart, Material Design |
| UI Development | Widgets, layouts, reusable components |
| Navigation | Multi-screen navigation using Navigator |
| Product Display | GridView and reusable product cards |
| Programming Logic | Variables, functions, collections, and calculations |
| Web Development | HTML5, CSS3, JavaScript |
| API Integration | HTTP requests and third-party APIs |
| Asynchronous Programming | Fetch API, Promises, Async/Await |
| Data Handling | JSON response processing |
| Error Handling | Try/Catch and API error handling |
| UI Interaction | Event listeners and DOM manipulation |

---

# 🎯 Learning Outcomes

Through these projects, I gained practical experience in:

- Developing mobile application interfaces using Flutter and Dart.
- Understanding Flutter's widget-based development approach.
- Implementing navigation between multiple application screens.
- Creating reusable UI components.
- Displaying products through grid-based layouts.
- Performing basic calculations using Dart.
- Building interactive websites with HTML, CSS, and JavaScript.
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
- [ ] Improve the overall UI design and responsiveness.

## 🌦️ Weather Website

- [ ] Add multi-day weather forecasting.
- [ ] Implement location-based weather detection.
- [ ] Add improved temperature and weather icons.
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

# 👨‍💻 Author

**Muneeb Ahmed**

Software Engineering Student | Aspiring AI Engineer & Full-Stack Developer

Interested in software development, mobile application development, web technologies, and artificial intelligence.

---

# ⭐ Support

If you find these projects useful or interesting, consider giving this repository a ⭐ on GitHub.

Your support and feedback are always appreciated!

<p align="center">
  <strong>Thanks for Visiting! 🚀</strong>
</p>

<p align="center">
  <em>Learn • Build • Experiment • Improve</em>
</p>
