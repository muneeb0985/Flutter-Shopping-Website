# 📱 Flutter & Web Development Projects

### Mobile Applications | Web Development | API Integration

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
</p>

<p align="center">
  <strong>Three Practical Projects Demonstrating Mobile and Web Application Development</strong>
</p>

---

## 📌 Overview

This repository contains a collection of three application development projects built using **Flutter, Dart, HTML5, CSS3, and JavaScript**.

The projects demonstrate practical implementation of mobile application interfaces, multi-screen navigation, reusable UI components, product displays, shopping cart layouts, third-party API integration, dynamic weather information, and personal profile presentation.

Each project focuses on different aspects of application development, providing hands-on experience with frontend interfaces, application workflows, and programming fundamentals.

## 🚀 Projects at a Glance

| Project | Platform | Technologies | Main Purpose |
|---|---|---|---|
| 🛍️ My Shopping App | Mobile | Flutter, Dart | Shopping interface with product categories, cart, and checkout screens. |
| 🌦️ Weather Website | Web | HTML, CSS, JavaScript, OpenWeatherMap API | Retrieve and display weather information for searched cities. |
| 👤 Profile App | Mobile | Flutter, Dart | Display personal information and educational background. |

---

# 🛍️ 1. My Shopping App

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile_Application-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter App"/>
  <img src="https://img.shields.io/badge/Language-Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/>
</p>

## 📖 Overview

My Shopping App is a mobile shopping application developed using **Flutter and Dart**.

It provides a simple shopping interface where users can explore different product categories, view product cards, navigate to a shopping cart, and proceed to an order confirmation screen.

The application demonstrates Flutter's widget system, screen navigation, reusable UI components, grid-based product layouts, and basic price calculations.

## ✨ Key Features

| Feature | Description |
|---|---|
| Splash Screen | Displays the application name and welcome message before opening the home screen. |
| Home Screen | Provides navigation to different shopping categories. |
| Clothing Category | Displays clothing products in a two-column grid layout. |
| Vegetables Category | Displays vegetable products with names and prices. |
| Fruits Category | Displays fruit products with names and prices. |
| Product Cards | Reusable widgets displaying product images, names, prices, and Add to Cart buttons. |
| Shopping Cart | Displays predefined cart items and their individual prices. |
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
          +----------+----------+
          |          |          |
          v          v          v
       CLOTHING   VEGETABLES   FRUITS
          |          |          |
          +----------+----------+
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

## 🛠️ Technologies & Components

| Technology / Component | Purpose |
|---|---|
| Flutter | Cross-platform application UI framework. |
| Dart | Programming language used for application development. |
| Material Design | Provides UI components and visual structure. |
| `MaterialApp` | Initializes the Flutter application. |
| `Scaffold` | Structures individual application screens. |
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
| `ProductItem` | Provides a reusable product card. |
| `CartPage` | Displays cart items and calculates the total. |
| `OrderPage` | Displays the order total and confirmation button. |

## ⚙️ Implementation Details

- Uses Flutter widgets to structure application screens.
- Implements navigation using Flutter's Navigator.
- Uses a splash screen with a three-second navigation delay.
- Displays products through `GridView.builder()`.
- Uses reusable product components to reduce repeated UI code.
- Calculates the shopping cart total using Dart's `fold()` method.
- Loads product images using network image URLs.

## ⚠️ Current Limitations

- Add to Cart buttons do not currently add products dynamically.
- Cart items are predefined.
- Product information is hardcoded.
- Checkout confirmation is not connected to an order-processing system.
- No payment gateway or database integration is implemented.

---

# 🌦️ 2. Weather Website

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Frontend-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-Application_Logic-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/API-OpenWeatherMap-orange?style=flat-square" alt="OpenWeatherMap"/>
</p>

## 📖 Overview

The Weather Website is an interactive web application developed using **HTML5, CSS3, and JavaScript**.

It integrates the **OpenWeatherMap API** to retrieve current weather information based on a city entered by the user.

The application processes the API response and dynamically displays temperature, weather conditions, humidity, wind speed, and available precipitation information without requiring a page reload.

## ✨ Key Features

| Feature | Description |
|---|---|
| City Search | Allows users to search for weather information by entering a city name. |
| Weather API Integration | Retrieves current weather information through OpenWeatherMap. |
| Temperature Display | Shows temperature in Celsius. |
| Weather Description | Displays conditions such as cloudy, clear, and rainy. |
| Weather Emojis | Displays weather-related emojis based on weather conditions. |
| Humidity Information | Displays the humidity percentage. |
| Wind Information | Displays wind speed. |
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
              +--------+--------+
              |                 |
              v                 v
        VALID RESPONSE      API ERROR
              |                 |
              v                 v
       DISPLAY WEATHER     SHOW ERROR MESSAGE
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
| `units=metric` | Returns temperature in Celsius. |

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
- The application requires an internet connection and API availability.
- Precipitation information depends on available rainfall and snowfall measurements rather than a dedicated precipitation probability field.

---

# 👤 3. Profile App

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile_Application-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/>
</p>

## 📖 Overview

Profile App is a personal profile mobile application developed using **Flutter and Dart**.

It presents personal information and educational background through multiple screens, allowing users to navigate between a welcome page, profile information page, and education page.

The application demonstrates Flutter UI development, screen navigation, image display, text styling, and layout organization.

## ✨ Key Features

| Feature | Description |
|---|---|
| Welcome Screen | Displays a welcome message and profile introduction. |
| Profile Information | Presents personal information such as name, contact details, email, and GitHub information. |
| Profile Image | Displays a profile picture using a network image. |
| Education Screen | Presents educational qualifications and institution names. |
| Multi-Screen Navigation | Allows navigation between welcome, information, and education screens. |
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
- No authentication or database integration is included.
- Images are loaded from external URLs.
- Dedicated contact or social media integration is not implemented.

---

# ⚙️ Installation & Setup

Follow the instructions below to run the individual projects locally.

## Prerequisites

Make sure the following tools are installed:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or [Visual Studio Code](https://code.visualstudio.com/)
- Google Chrome or another modern web browser.
- Internet connection.
- OpenWeatherMap API key for the Weather Website.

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

Open `index.html` in your browser.

Before running the application, configure your OpenWeatherMap API key in `index.js`:

```javascript
const apiKey = "YOUR_OPENWEATHERMAP_API_KEY";
```

**Security Note:** Never commit an actual API key to a public GitHub repository. Use an appropriate configuration approach to protect credentials.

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

The following is a suggested organization for the three projects.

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

> **Note:** This is a suggested structure. Actual folder and file names may differ depending on the repository implementation.

---

# 🧠 Technical Skills Demonstrated

These projects provide practical experience with the following development concepts:

| Area | Concepts |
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

- Developing mobile interfaces using Flutter and Dart.
- Understanding Flutter widgets and Material Design.
- Implementing navigation between multiple screens.
- Creating reusable Flutter UI components.
- Displaying products through grid-based layouts.
- Performing basic calculations in Dart.
- Developing interactive websites using HTML, CSS, and JavaScript.
- Integrating third-party APIs into web applications.
- Fetching and processing JSON data.
- Handling asynchronous operations using Async/Await.
- Manipulating website elements using JavaScript.
- Handling invalid API responses and network errors.
- Organizing application workflows and interface components.

---

# 🔮 Future Improvements

The following enhancements can extend the functionality of each project.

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
- [ ] Secure API key configuration.

## 👤 Profile App

- [ ] Improve the profile screen design.
- [ ] Add social media links.
- [ ] Include a dedicated technical skills section.
- [ ] Add work experience and projects.
- [ ] Implement editable profile information.
- [ ] Improve responsive layouts for different screen sizes.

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
