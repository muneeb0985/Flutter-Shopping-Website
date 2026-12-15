# 📱 Flutter Applications & Weather Website

### A Collection of Mobile and Web Development Projects

A collection of three application projects developed using **Flutter, Dart, HTML, CSS, and JavaScript**. This repository demonstrates fundamental application development concepts, including Flutter UI design, multi-screen navigation, product displays, shopping cart layouts, API integration, dynamic weather information, and personal profile presentation.

---

## 📌 Projects Overview

| Project | Technologies | Description |
|---|---|---|
| 🛍️ My Shopping App | Flutter, Dart | A shopping application with product categories, cart, and checkout screens. |
| 🌦️ Weather Website | HTML, CSS, JavaScript, OpenWeatherMap API | A weather website that retrieves and displays weather information for searched cities. |
| 👤 Profile App | Flutter, Dart | A personal profile application displaying personal information and educational background. |

---

# 🛍️ 1. My Shopping App

## 📖 Overview

My Shopping App is a basic shopping application developed using **Flutter and Dart**. It provides a simple shopping interface where users can navigate between different product categories, view product cards, access a shopping cart, and proceed to an order confirmation screen.

The application demonstrates Flutter's widget system, screen navigation, reusable UI components, and basic price calculations.

## ✨ Features

- **Splash Screen:** Displays the application name and welcome message before navigating to the home screen.
- **Home Screen:** Provides navigation to different shopping categories.
- **Clothing Category:** Displays clothing products in a two-column grid.
- **Vegetables Category:** Displays vegetable products with their names and prices.
- **Fruits Category:** Displays fruit products with their names and prices.
- **Product Cards:** Reusable product component displaying an image, product name, price, and Add to Cart button.
- **Shopping Cart:** Displays predefined cart items and their individual prices.
- **Price Calculation:** Calculates the total price of the items displayed in the cart.
- **Checkout Screen:** Displays the calculated order total and a Confirm Order button.

## 🔄 Application Workflow

1. The application starts with a splash screen.
2. After three seconds, the user is redirected to the home screen.
3. The user selects a product category.
4. Products are displayed in a grid layout.
5. The user can navigate to the shopping cart.
6. The cart displays sample products and calculates their total price.
7. The user proceeds to the checkout screen.
8. The order confirmation screen displays the total amount.

## 🛠️ Technologies Used

- **Flutter:** Cross-platform UI framework.
- **Dart:** Programming language.
- **Material Design:** Flutter UI components.
- **Navigator:** Screen-to-screen navigation.
- **GridView.builder:** Dynamic product grid layouts.
- **Image.network:** Loading product images from URLs.

## 🧩 Main Components

| Component | Responsibility |
|---|---|
| `MyApp` | Initializes the Flutter application. |
| `SplashScreen` | Displays the introductory screen. |
| `HomePage` | Provides navigation to shopping categories. |
| `ClothingPage` | Displays clothing products. |
| `VegetablePage` | Displays vegetable products. |
| `FruitPage` | Displays fruit products. |
| `ProductItem` | Reusable product card widget. |
| `CartPage` | Displays cart items and calculates the total. |
| `OrderPage` | Displays the order total and confirmation button. |

## ⚙️ Implementation Details

- Uses `MaterialApp` and `Scaffold` to structure the application.
- Uses `Navigator.push()` to move between screens.
- Uses `Navigator.pushReplacement()` to replace the splash screen with the home screen.
- Uses `GridView.builder()` to display products.
- Uses a reusable `ProductItem` widget to reduce repeated UI code.
- Uses the `fold()` method to calculate the shopping cart total.

## ⚠️ Current Limitations

- The Add to Cart buttons do not currently add products to the cart.
- Cart items are predefined rather than dynamically managed.
- Product information is hardcoded.
- Checkout confirmation is not connected to an order-processing system.
- No payment gateway or database integration is implemented.

---

# 🌦️ 2. Weather Website

## 📖 Overview

The Weather Website is a simple, interactive web application developed using **HTML, CSS, and JavaScript**. It uses the **OpenWeatherMap API** to retrieve weather information based on a city entered by the user.

The application fetches weather data and dynamically displays the city's temperature, weather description, humidity, wind information, and precipitation details.

## ✨ Features

- **City Search:** Allows users to enter a city name.
- **Weather API Integration:** Retrieves weather information from OpenWeatherMap.
- **Temperature Display:** Shows temperature in Celsius.
- **Weather Description:** Displays the current weather condition.
- **Weather Emojis:** Displays weather-related emojis based on conditions such as clouds, rain, snow, and clear skies.
- **Humidity Information:** Displays humidity percentage.
- **Wind Information:** Displays wind speed.
- **Precipitation Information:** Displays available rainfall or snowfall measurements.
- **Error Handling:** Displays an error message when a city cannot be found or a request fails.
- **Dynamic Content:** Updates weather information without reloading the page.

## 🔄 How It Works

1. The user opens the weather website.
2. The user enters a city name in the search field.
3. The JavaScript code captures the form submission.
4. The application sends an HTTP request to the OpenWeatherMap API.
5. The API returns weather information in JSON format.
6. JavaScript processes the response.
7. The website updates the weather information dynamically.
8. If the city is invalid or the request fails, an error message is displayed.

## 🛠️ Technologies Used

- **HTML5:** Defines the website structure.
- **CSS3:** Handles styling and layout through `style.css`.
- **JavaScript:** Manages application logic and dynamic content.
- **Fetch API:** Sends HTTP requests to the weather service.
- **OpenWeatherMap API:** Provides weather information.
- **DOM Manipulation:** Updates website elements dynamically.

## 🌤️ Weather Information Displayed

| Information | Description |
|---|---|
| City Name | Displays the searched city. |
| Temperature | Shows temperature in Celsius. |
| Weather Description | Displays conditions such as cloudy, clear, or rainy. |
| Weather Emoji | Shows an emoji based on the weather condition. |
| Humidity | Displays humidity percentage. |
| Wind Speed | Displays the wind speed returned by the API. |
| Precipitation | Displays rainfall or snowfall measurements when available. |

## 🔌 API Integration

The application uses the OpenWeatherMap Current Weather Data API.

**API Endpoint:**

```text
https://api.openweathermap.org/data/2.5/weather
```

**Request Parameters:**

- `q`: City name.
- `appid`: API key.
- `units=metric`: Returns temperature in Celsius.

### JavaScript Concepts Used

- Async/Await
- Fetch API
- Promises
- Try/Catch error handling
- DOM Manipulation
- Event Listeners
- Conditional Statements
- JSON Response Handling

## ⚠️ Current Limitations

- Weather information is searched by city name only.
- The application does not include automatic location detection.
- Forecast information is not implemented.
- The interface depends on an internet connection and API availability.
- Precipitation is calculated using available rainfall and snowfall measurements rather than a dedicated precipitation probability field.

---

# 👤 3. Profile App

## 📖 Overview

Profile App is a simple personal profile mobile application developed using **Flutter and Dart**. It presents personal information and educational background through multiple screens.

The application demonstrates Flutter UI development, navigation between screens, image display, text styling, and layout organization.

## ✨ Features

- **Welcome Screen:** Displays a welcome message and profile introduction.
- **Profile Information:** Displays personal information such as name, contact details, email address, and GitHub information.
- **Profile Image:** Displays a profile picture using a network image.
- **Education Screen:** Presents educational qualifications and institution names.
- **Multi-Screen Navigation:** Allows users to navigate between the welcome, information, and education screens.
- **Custom Styling:** Uses different background colors, text styles, spacing, and Flutter widgets.

## 🔄 Application Workflow

1. The application starts with the welcome screen.
2. The user selects the See My Info button.
3. The profile information screen opens.
4. The user can view the profile image and personal information.
5. The user selects the Education button.
6. The education screen displays academic qualifications and institutions.

## 🛠️ Technologies Used

- **Flutter:** Mobile application development framework.
- **Dart:** Programming language.
- **Material Design:** UI components and layouts.
- **Navigator:** Navigation between application screens.
- **CircleAvatar:** Displays the profile image.
- **Image.network:** Loads images from external URLs.
- **Column and Container:** Organizes application elements.
- **Text and ElevatedButton:** Displays information and interactive buttons.

## 🧩 Main Components

| Component | Responsibility |
|---|---|
| `MyApp` | Initializes the application. |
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

- **BS in Software Engineering:** Sir Syed University of Engineering and Technology.
- **SSC:** Army Public School (COD).
- **HSC:** Government Degree Boys College (Gulistan-e-Johar).

## ⚠️ Current Limitations

- Profile information is hardcoded.
- No profile editing functionality is implemented.
- No authentication or database integration is included.
- Images are loaded from external URLs.
- No dedicated contact or social media integration is implemented.

---

# 🚀 Installation and Setup

## Prerequisites

Before running these projects, make sure you have the following tools installed:

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Google Chrome or another modern web browser
- Internet connection
- OpenWeatherMap API key for the Weather Website

## 1. Run My Shopping App

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the shopping application directory:

```bash
cd shopping-app
```

Install dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## 2. Run Weather Website

Navigate to the weather website directory:

```bash
cd weather-website
```

Open `index.html` in your browser.

Before running the application, configure your OpenWeatherMap API key in `index.js`:

```javascript
const apiKey = "YOUR_OPENWEATHERMAP_API_KEY";
```

**Security Note:** Avoid committing real API keys to a public GitHub repository. Use a suitable configuration approach and rotate any key that has already been exposed publicly.

## 3. Run Profile App

Navigate to the profile application directory:

```bash
cd profile-app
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

The following is a suggested structure for organizing all three projects:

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

*Note: This is a suggested organization. Adjust folder and file names according to your actual repository.*

---

# 🎯 Learning Outcomes

Through these projects, the following development concepts were practiced:

- Building user interfaces with Flutter and Dart.
- Understanding Flutter widgets and Material Design.
- Implementing navigation between multiple screens.
- Creating reusable Flutter components.
- Displaying products using grid layouts.
- Performing basic calculations in Dart.
- Developing interactive web pages using HTML and JavaScript.
- Integrating third-party APIs.
- Fetching and processing JSON data.
- Handling asynchronous operations using Async/Await.
- Manipulating HTML elements using JavaScript.
- Handling invalid API responses and network errors.

---

# 🔮 Future Improvements

## My Shopping App

- Implement functional Add to Cart functionality.
- Add product quantity management.
- Introduce product details screens.
- Integrate Firebase or another database.
- Add user authentication.
- Implement order placement and checkout functionality.
- Improve UI design and responsiveness.

## Weather Website

- Add a multi-day weather forecast.
- Implement location-based weather detection.
- Add temperature and weather icons.
- Improve responsive design.
- Add recent city searches.
- Improve API error handling.
- Secure API key configuration.

## Profile App

- Improve the profile screen design.
- Add social media links.
- Include a dedicated skills section.
- Add work experience and projects.
- Implement editable profile information.
- Improve responsive layouts for different screen sizes.

---

# 👨‍💻 Author

**Muneeb Ahmed**

Software Engineering Student | Aspiring AI Engineer & Full-Stack Developer

Interested in software development, mobile application development, web technologies, and artificial intelligence.

---

# ⭐ Support

If you find these projects useful for learning Flutter and web development, consider giving this repository a star on GitHub.

**Thank you for visiting!**
