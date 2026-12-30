# 📱 Flutter & Web Development Projects

### Mobile Application Development · Frontend Development · API Integration

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile_Development-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-Programming_Language-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/HTML5-Web_Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Web_Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Frontend_Logic-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/API-Integration-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="API Integration">
</p>

<p align="center">
  <strong>Flutter Applications · Responsive Web Development · REST API Integration · UI Development</strong>
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Projects Included](#-projects-included)
- [My Shopping App](#-1-my-shopping-app)
- [Weather Website](#-2-weather-website)
- [Profile App](#-3-profile-app)
- [Technology Stack](#-technology-stack)
- [Repository Structure](#-repository-structure)
- [Installation and Setup](#-installation-and-setup)
- [Learning Outcomes](#-learning-outcomes)
- [Future Enhancements](#-future-enhancements)
- [About Me](#-about-me)

---

## 📖 Overview

This repository contains three development projects created to practice mobile application development and frontend web development.

The projects demonstrate the use of Flutter, Dart, HTML, CSS, and JavaScript to build user interfaces, implement screen navigation, display information, and integrate external APIs.

The repository includes two Flutter-based mobile applications and one JavaScript-based weather website.

### Key Highlights

- 📱 Develop mobile application interfaces using Flutter and Dart.
- 🛍️ Build a shopping application with different product categories.
- 🌦️ Integrate an external weather API using JavaScript.
- 🌐 Design web interfaces using HTML5 and CSS3.
- 🔄 Implement basic application navigation.
- 📡 Retrieve and process API responses.
- 🎨 Build reusable UI components.
- 📊 Display structured and dynamic information.

### Project Overview

| Project | Technology | Application Type |
|---|---|---|
| My Shopping App | Flutter & Dart | Mobile Application |
| Weather Website | HTML, CSS & JavaScript | Web Application |
| Profile App | Flutter & Dart | Mobile Application |

---

# 🛍️ 1. My Shopping App

### Flutter-Based Shopping Application Interface

<details>
<summary><strong>Project Overview</strong></summary>

My Shopping App is a Flutter-based mobile application designed to demonstrate a basic shopping interface.

It provides different product categories, including clothing, vegetables, and fruits. Users can browse product items and access a shopping cart screen.

The project focuses on Flutter widgets, reusable UI components, screen layouts, and application navigation.

</details>

### ✨ Features

- Splash screen.
- Home screen with a shopping interface.
- Multiple product categories:
  - Clothing
  - Vegetables
  - Fruits
- Reusable product item widgets.
- Product information display.
- Shopping cart screen.
- Predefined cart items.
- Total price calculation based on displayed cart items.
- Basic checkout interface.

### 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Application programming |
| Material Design | UI components and interface design |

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

**Prerequisites:**

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Android Emulator or physical device

**Step 1: Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**Step 2: Navigate to the project directory**

```bash
cd My-Shopping-App
```

**Step 3: Install dependencies**

```bash
flutter pub get
```

**Step 4: Run the application**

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

### JavaScript-Based Weather Information Application

<details>
<summary><strong>Project Overview</strong></summary>

The Weather Website is a frontend web application that allows users to search for weather information by entering a city name.

It uses JavaScript and the OpenWeatherMap API to retrieve weather data and display it on the website.

The project demonstrates API integration, asynchronous JavaScript, DOM manipulation, JSON data processing, and frontend web development.

</details>

### ✨ Features

- Search weather information by city name.
- Retrieve weather information using an external API.
- Display temperature in Celsius.
- Display current weather conditions.
- Weather condition icons or emojis.
- Display humidity information.
- Display wind speed.
- Display precipitation information where returned by the API.
- Error handling for invalid city names or unsuccessful requests.
- Responsive website interface.

### 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Website styling and layout |
| JavaScript | Application logic and API integration |
| OpenWeatherMap API | Weather information retrieval |
| Fetch API | HTTP requests and API communication |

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

**Step 1: Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**Step 2: Navigate to the project directory**

```bash
cd Weather-Website
```

**Step 3: Open the project**

Open the project in Visual Studio Code or another code editor.

**Step 4: Obtain an API key**

Create an account and obtain an API key from OpenWeatherMap.

🔗 https://openweathermap.org/api

**Step 5: Configure the API key**

Add your API key to the JavaScript configuration:

```javascript
const apiKey = "YOUR_API_KEY";
```

**Step 6: Run the website**

Open `index.html` in your browser or use the Live Server extension in Visual Studio Code.

### 📌 Current Limitations

- Weather information depends on the external API.
- An internet connection is required.
- The API key is used on the frontend and can be viewed by website visitors.
- No automatic location detection is implemented.
- No extended weather forecast functionality is implemented.

---

# 👤 3. Profile App

### Flutter-Based Personal Profile Application

<details>
<summary><strong>Project Overview</strong></summary>

The Profile App is a Flutter-based mobile application designed to display personal and educational information through a simple user interface.

The application includes a welcome screen, profile information, and an education screen.

It demonstrates Flutter navigation, reusable widgets, interface layouts, and displaying images from network sources.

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

| Education Level | Institution |
|---|---|
| BS Software Engineering | Sir Syed University of Engineering and Technology |
| SSC | Army Public School (COD) |
| HSC | Government Degree Boys College, Gulistan-e-Johar |

### 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Application programming |
| Material Design | UI components |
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

**Prerequisites:**

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Android Emulator or physical device

**Step 1: Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**Step 2: Navigate to the project directory**

```bash
cd Profile-App
```

**Step 3: Install dependencies**

```bash
flutter pub get
```

**Step 4: Run the application**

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

The repository combines mobile development and frontend web technologies.

### Mobile Application Development

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development |
| Dart | Programming language for Flutter |
| Material Design | Mobile UI components and layouts |

### Web Development

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Website styling and responsive layouts |
| JavaScript | Frontend application logic |
| Fetch API | Communication with external APIs |
| OpenWeatherMap API | Weather information retrieval |

### Core Development Areas

- Mobile Application Development
- Flutter UI Development
- Dart Programming
- Frontend Web Development
- Responsive Web Design
- API Integration
- Asynchronous JavaScript
- JSON Data Processing
- Application Navigation
- Reusable UI Components

---

## 📂 Repository Structure

The following structure represents the suggested organization of the three projects.

Actual folder names and files may differ depending on the repository implementation.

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

Through these projects, practical experience was gained in the following development areas.

### Mobile Application Development

- Understanding Flutter application structure.
- Creating mobile application interfaces using Flutter widgets.
- Working with the Dart programming language.
- Building reusable UI components.
- Implementing basic screen navigation.
- Displaying images and structured information.

### Frontend Web Development

- Designing web pages using HTML5 and CSS3.
- Using JavaScript for frontend functionality.
- Creating interactive website components.
- Updating webpage content dynamically.
- Understanding basic responsive web design.

### API Integration

- Integrating external APIs into web applications.
- Sending HTTP requests using the Fetch API.
- Handling JSON responses.
- Processing API data using JavaScript.
- Managing API errors and unsuccessful requests.

### Software Engineering

- Understanding application workflows.
- Organizing project files and components.
- Working with different development technologies.
- Building practical applications from development requirements.
- Understanding the relationship between UI components and application logic.

---

## 🚀 Future Enhancements

The following improvements can extend the functionality of each project.

### 🛍️ My Shopping App

- [ ] Add dynamic product management.
- [ ] Implement add-to-cart and remove-from-cart functionality.
- [ ] Integrate a database.
- [ ] Add user authentication.
- [ ] Connect a payment gateway.
- [ ] Implement real order processing.
- [ ] Add product search and filtering.

### 🌦️ Weather Website

- [ ] Add automatic location detection.
- [ ] Display a five-day weather forecast.
- [ ] Improve mobile responsiveness.
- [ ] Add weather maps.
- [ ] Improve API error handling.
- [ ] Secure API credentials through a backend service.
- [ ] Add weather history and saved locations.

### 👤 Profile App

- [ ] Add editable profile information.
- [ ] Integrate database storage.
- [ ] Add user authentication.
- [ ] Allow users to upload profile pictures.
- [ ] Improve UI design and navigation.
- [ ] Add additional profile sections.

---

## 👨‍💻 About Me

I am a Software Engineering student interested in mobile application development, frontend development, and software engineering.

I enjoy building practical projects to improve my programming skills, understand application architecture, and gain hands-on experience with different development technologies.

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
