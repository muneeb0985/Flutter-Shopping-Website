# 📱 Flutter & Web Development Projects

### Mobile Application Development · Frontend Development · REST API Integration

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile_Development-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/HTML5-Web_Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Web_Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Frontend_Development-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/API-Integration-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="API Integration">
</p>

<p align="center">
  <strong>Flutter Applications · Responsive Web Development · API Integration · Interactive User Interfaces</strong>
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Projects Included](#-projects-included)
- [1. My Shopping App](#-1-my-shopping-app)
- [2. Weather Website](#-2-weather-website)
- [3. Profile App](#-3-profile-app)
- [Technology Stack](#-technology-stack)
- [Repository Structure](#-repository-structure)
- [Installation and Setup](#-installation-and-setup)
- [Learning Outcomes](#-learning-outcomes)
- [Future Enhancements](#-future-enhancements)
- [About Me](#-about-me)

---

## 📖 Overview

This repository brings together three development projects built to gain practical experience in mobile application development and frontend web development.

It includes two Flutter-based mobile applications and a JavaScript-based weather website. Each project focuses on different development concepts, including user interface design, screen navigation, reusable components, application workflows, and external API integration.

### Key Highlights

- 📱 Develop cross-platform mobile interfaces using Flutter and Dart.
- 🛍️ Build a shopping application with multiple product categories.
- 🌦️ Retrieve and display real-time weather information through an external API.
- 🌐 Design web interfaces using HTML5 and CSS3.
- 🔄 Implement navigation between application screens.
- 📡 Handle API requests and JSON responses.
- 🎨 Create structured interfaces using reusable UI components.
- 📊 Display dynamic and predefined application information.

### Projects at a Glance

| Project | Technologies | Application Type |
|---|---|---|
| My Shopping App | Flutter, Dart | Mobile Application |
| Weather Website | HTML, CSS, JavaScript | Web Application |
| Profile App | Flutter, Dart | Mobile Application |

---

## 🛍️ 1. My Shopping App

### Flutter-Based Shopping Application

My Shopping App is a Flutter-based mobile application that demonstrates the development of a basic shopping interface.

The application provides different product categories, including clothing, vegetables, and fruits. Users can browse product information and access a shopping cart interface.

The project focuses on Flutter widgets, UI layouts, reusable components, and screen navigation.

### ✨ Features

- Splash screen.
- Shopping home screen.
- Multiple product categories:
  - Clothing
  - Vegetables
  - Fruits
- Product information display.
- Reusable product item widgets.
- Shopping cart screen.
- Predefined cart items.
- Total price calculation based on displayed cart items.
- Basic checkout interface.

### 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Application programming |
| Material Design | UI components and interface layouts |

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
          -----------------------
          |          |          |
          v          v          v
       Clothing  Vegetables   Fruits
          |          |          |
          -----------------------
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

**Prerequisites**

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Android Emulator or physical Android device

**1. Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**2. Navigate to the project directory**

```bash
cd My-Shopping-App
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Run the application**

```bash
flutter run
```

### 📌 Current Limitations

- Product information is predefined.
- Cart items are not dynamically managed.
- Checkout is a basic interface without an order-processing backend.
- No database integration is implemented.
- No real payment gateway is connected.

---

## 🌦️ 2. Weather Website

### JavaScript-Based Weather Information Application

The Weather Website is a frontend web application that allows users to search for weather information by entering a city name.

It integrates the OpenWeatherMap API to retrieve weather information and displays the returned data through a web interface.

This project demonstrates practical frontend development concepts, including asynchronous JavaScript, API communication, JSON processing, and DOM manipulation.

### ✨ Features

- Search weather information by city name.
- Retrieve weather data from OpenWeatherMap.
- Display temperature in Celsius.
- Show current weather conditions.
- Display weather icons or emojis.
- Display humidity information.
- Display wind speed.
- Display precipitation information when available in the API response.
- Handle invalid city names and unsuccessful API requests.
- Responsive website interface.

### 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Application logic and API integration |
| Fetch API | HTTP requests and API communication |
| OpenWeatherMap API | Weather information retrieval |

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

**1. Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**2. Navigate to the project directory**

```bash
cd Weather-Website
```

**3. Open the project**

Open the project folder in Visual Studio Code or another code editor.

**4. Obtain an API key**

Create an account and obtain an API key from OpenWeatherMap.

API Provider: https://openweathermap.org/api

**5. Configure the API key**

Add your API key to the JavaScript configuration:

```javascript
const apiKey = "YOUR_API_KEY";
```

**6. Run the website**

Open `index.html` in your browser or use the Live Server extension in Visual Studio Code.

### 📌 Current Limitations

- Weather information depends on the external API.
- An active internet connection is required.
- The API key is configured on the frontend and may be visible to website visitors.
- Automatic location detection is not implemented.
- Extended weather forecast functionality is not implemented.

---

## 👤 3. Profile App

### Flutter-Based Personal Profile Application

The Profile App is a Flutter-based mobile application designed to present personal and educational information through a simple and organized interface.

The application includes a welcome screen, profile information, and a separate education screen.

It demonstrates Flutter layouts, screen navigation, reusable widgets, and displaying images from online sources.

### ✨ Features

- Welcome screen.
- Personal profile information.
- Educational information.
- Separate education screen.
- Navigation between application screens.
- Profile image loaded from a network source.
- Simple and clean user interface.

### 🎓 Educational Information

| Education Level | Institution |
|---|---|
| BS Software Engineering | Sir Syed University of Engineering and Technology |
| SSC | Army Public School (COD) |
| HSC | Government Degree Boys College, Gulistan-e-Johar |

### 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Application programming |
| Material Design | UI components and layouts |
| Network Image | Loading profile images from online sources |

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
             ---------------------
             |                   |
             v                   v
       Profile Details     Education Screen
             |                   |
             ---------------------
                       |
                       v
              Display Information
```

### ⚙️ Installation and Setup

**Prerequisites**

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Android Emulator or physical Android device

**1. Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**2. Navigate to the project directory**

```bash
cd Profile-App
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Run the application**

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

## 🧰 Technology Stack

The repository combines mobile application development technologies with frontend web development tools.

### 📱 Mobile Application Development

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development |
| Dart | Programming language used with Flutter |
| Material Design | Mobile UI components and layouts |

### 🌐 Web Development

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Frontend application logic |
| Fetch API | External API communication |
| OpenWeatherMap API | Weather data retrieval |

### 💡 Core Development Concepts

- Mobile Application Development
- Flutter UI Development
- Dart Programming
- Frontend Web Development
- Responsive Web Design
- REST API Integration
- Asynchronous JavaScript
- JSON Data Processing
- Application Navigation
- Reusable UI Components
- DOM Manipulation

---

## 📂 Repository Structure

The following is a suggested repository organization. Actual folder names and files may differ depending on the implementation.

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

## 🎯 Learning Outcomes

These projects provided practical experience in different areas of software development.

### 📱 Mobile Application Development

- Understanding Flutter application structure.
- Building interfaces using Flutter widgets.
- Working with the Dart programming language.
- Creating reusable UI components.
- Implementing basic screen navigation.
- Displaying images and structured information.

### 🌐 Frontend Web Development

- Designing web pages using HTML5 and CSS3.
- Implementing frontend functionality with JavaScript.
- Creating interactive website components.
- Updating webpage content dynamically.
- Understanding responsive web design.

### 📡 API Integration

- Integrating external APIs into web applications.
- Sending HTTP requests using the Fetch API.
- Handling JSON responses.
- Processing API data using JavaScript.
- Managing unsuccessful requests and API errors.

### ⚙️ Software Engineering

- Understanding application workflows.
- Organizing project files and components.
- Working with different development technologies.
- Translating basic requirements into functional applications.
- Understanding the relationship between UI components and application logic.

---

## 🚀 Future Enhancements

The following improvements can extend the functionality of the existing projects.

### 🛍️ My Shopping App

- [ ] Implement dynamic product management.
- [ ] Add products to and remove products from the cart.
- [ ] Integrate database storage.
- [ ] Implement user authentication.
- [ ] Connect a payment gateway.
- [ ] Add real order processing.
- [ ] Implement product search and filtering.

### 🌦️ Weather Website

- [ ] Implement automatic location detection.
- [ ] Display a five-day weather forecast.
- [ ] Improve mobile responsiveness.
- [ ] Add weather maps.
- [ ] Improve API error handling.
- [ ] Secure API credentials through a backend service.
- [ ] Add weather history and saved locations.

### 👤 Profile App

- [ ] Add editable profile information.
- [ ] Integrate database storage.
- [ ] Implement user authentication.
- [ ] Allow users to upload profile pictures.
- [ ] Improve UI design and navigation.
- [ ] Add additional profile sections.

---

## 👨‍💻 About Me

I am a Software Engineering student interested in mobile application development, frontend development, and building practical software solutions.

I enjoy exploring different technologies, developing applications, and improving my programming skills through hands-on projects.

### Areas of Interest

- Mobile Application Development
- Flutter & Dart
- Frontend Web Development
- JavaScript
- API Integration
- Software Engineering

---

## ⭐ Support

If you find these projects useful, consider giving this repository a star ⭐.

<p align="center">
  <strong>Learn · Build · Improve · Innovate</strong>
</p>

<p align="center">
  Built with Flutter, Dart, HTML, CSS, and JavaScript.
</p>
