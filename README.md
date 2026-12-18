

# 🎬 Movie Search Application

### Discover, Search and Explore Your Favorite Movies

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![REST API](https://img.shields.io/badge/REST%20API-009688?style=for-the-badge)
![OMDb API](https://img.shields.io/badge/OMDb%20API-F5C518?style=for-the-badge&logo=imdb&logoColor=black)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

**Frontend Development • REST API Integration • Asynchronous JavaScript • Responsive Web Design**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Explore%20Application-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://glittery-crostata-94ff7d.netlify.app/)

</div>

---

## 📌 Project Overview

The Movie Search Application is an interactive web application developed using HTML5, CSS3 and JavaScript, integrated with the OMDb REST API to retrieve and display movie information dynamically.

The application allows users to search for movies, explore detailed movie information, browse posters, discover IMDb ratings and sort movies based on their ratings.

This project demonstrates frontend web development, asynchronous programming, REST API integration, dynamic DOM manipulation, browser local storage and responsive user interface design.

---

## 🚀 Key Features

### 🔍 Movie Search & Discovery

- **Dynamic Movie Search:** Search for movies using their titles.
- **Debounced Search:** Implements a two-second debounce mechanism to reduce unnecessary API requests while typing.
- **Interactive Search Results:** Displays movie posters, titles and release years.
- **Movie Selection:** Click on a movie card to explore detailed information.
- **Dynamic Content Rendering:** Retrieves and displays movie information using JavaScript.

### 🎥 Detailed Movie Information

The dedicated movie details page displays:

- Movie title and poster.
- Release date and runtime.
- IMDb ratings and votes.
- Director, writer and cast information.
- Genres, language and country.
- Full plot summary.
- Awards and box office information.
- Ratings from available external sources.
- IMDb identification number.

### ⭐ Rating & Sorting

- High-to-low IMDb rating sorting.
- Low-to-high IMDb rating sorting.
- Movie discovery based on available rating information.

### 👤 User Account Interface

- User registration and login pages.
- Password confirmation validation.
- Browser-based local storage.
- Interactive success and warning notifications.
- Navigation between signup, login and home pages.

**Note:** The login and registration functionality is a frontend demonstration using browser local storage. It is not a production-ready authentication system.

### 🎨 User Interface & Experience

- Dark-themed movie browsing interface.
- Interactive movie cards and hover effects.
- Dynamic movie banner slider.
- Loading indicators during movie searches.
- Responsive grid layouts using CSS media queries.
- Reusable navigation component.

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | HTML5, CSS3, JavaScript |
| API Integration | OMDb REST API |
| Asynchronous Programming | Fetch API, Async/Await |
| Data Format | JSON |
| Browser Storage | Local Storage |
| UI Design | CSS Grid, Flexbox, Media Queries |
| Notifications | SweetAlert |
| Icons | Font Awesome |
| Development Tools | VS Code, Live Server |
| Deployment | Netlify |
| Version Control | Git, GitHub |

---

## 🏗️ Application Architecture

The application follows a client-side architecture in which JavaScript handles user interactions, API requests, response processing and dynamic content rendering.

```mermaid
flowchart TD
    A[User] --> B[Web Interface]
    B --> C[JavaScript Application]
    C --> D[Debounced Search]
    D --> E[Fetch API]
    E --> F[OMDb REST API]
    F --> G[JSON Response]
    G --> H[Dynamic DOM Rendering]
    H --> I[Movie Search Results]
    I --> J[Movie Selection]
    J --> K[Browser Local Storage]
    K --> L[Movie Details Page]
    L --> E
```

---

## 📂 Project Structure

```text
Movie-Search-Application/
│
├── component/
│   ├── navbar.js
│   └── slider.js
│
├── script/
│   ├── index.js
│   ├── search.js
│   ├── moviedetail.js
│   ├── login.js
│   └── Signup.js
│
├── style/
│   ├── index.css
│   ├── search.css
│   ├── moviedetail.css
│   ├── login.css
│   └── Signup.css
│
├── index.html
├── search.html
├── moviedetail.html
├── login.html
├── Signup.html
│
└── README.md
```

---

## ⚙️ REST API Integration

The application integrates the Open Movie Database (OMDb) API to retrieve movie information dynamically.

| API Parameter | Description |
|---------------|-------------|
| `apikey` | API authentication key |
| `s` | Search movies by title |
| `t` | Retrieve details by movie title |
| `plot=full` | Retrieve the complete plot summary |

### Movie Search Endpoint

```text
https://www.omdbapi.com/?apikey=YOUR_API_KEY&s=movie_name
```

### Movie Details Endpoint

```text
https://www.omdbapi.com/?apikey=YOUR_API_KEY&t=movie_name&plot=full
```

### Example API Request

```javascript
async function searchMovies(movieName) {
    const response = await fetch(
        `https://www.omdbapi.com/?apikey=YOUR_API_KEY&s=${encodeURIComponent(movieName)}`
    );

    const data = await response.json();
    return data;
}
```

### API Documentation

[OMDb API – Official Documentation](https://www.omdbapi.com/)

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[Open Movie Application] --> B[Browse Home Page]
    B --> C[Search for a Movie]
    C --> D[Debounce User Input]
    D --> E[Send API Request]
    E --> F[Receive Movie Data]
    F --> G[Display Search Results]
    G --> H[Select Movie]
    H --> I[Store Selected Movie]
    I --> J[Fetch Detailed Information]
    J --> K[Display Movie Details]
```

---

## 📸 Application Screenshots

<div align="center">

### Application Preview 1

<img width="100%" alt="Movie Search Application Screenshot 1" src="https://github.com/user-attachments/assets/36c6a104-9311-49bb-8eb4-69443275ac98" />

### Application Preview 2

<img width="100%" alt="Movie Search Application Screenshot 2" src="https://github.com/user-attachments/assets/e91dd84a-b342-4e3f-9f4d-478fe5ab16a2" />

### Application Preview 3

<img width="100%" alt="Movie Search Application Screenshot 3" src="https://github.com/user-attachments/assets/bd47ab7e-42cb-4627-a601-1f091133276f" />

</div>

---

## ⚡ Installation & Setup

### Prerequisites

- Visual Studio Code
- Git
- Modern web browser
- Live Server extension
- OMDb API key
- Internet connection

### 1. Clone the Repository

```bash
git clone https://github.com/gsanjana10/Movie-Search-Application-.git
```

### 2. Navigate to the Project Directory

```bash
cd Movie-Search-Application-
```

### 3. Open the Project

```bash
code .
```

### 4. Configure the API Key

- Visit the official OMDb API website.
- Register for an API key.
- Update the API key used in the JavaScript files.
- Ensure the API key is active.

For production applications, use a backend proxy to avoid exposing private API credentials in client-side JavaScript.

### 5. Run the Application

- Open the project in Visual Studio Code.
- Install the Live Server extension.
- Right-click `index.html`.
- Select **Open with Live Server**.

The application can be accessed using the local development server URL.

```text
http://localhost:5501/
```

The port may vary depending on your Live Server configuration.

---


## 🌐 Live Demo

<div align="center">

Explore the Movie Search Application.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Launch%20Application-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://glittery-crostata-94ff7d.netlify.app/)

</div>

---

## 💡 Technical Concepts Demonstrated

- Frontend Web Development
- REST API Integration
- Asynchronous JavaScript
- Fetch API and Async/Await
- JSON Data Processing
- Dynamic DOM Manipulation
- JavaScript ES6 Modules
- Event Handling
- Search Debouncing
- Browser Local Storage
- Client-Side Form Validation
- Reusable UI Components
- CSS Grid and Flexbox
- Responsive Web Design
- Client-Side Navigation
- Static Website Deployment
- Git Version Control

---

## 🔮 Future Enhancements

- Advanced movie search and genre filtering.
- Search result pagination.
- Movie favorites and watchlist functionality.
- Improved API error handling.
- Fallback images for unavailable movie posters.
- Search result caching.
- Improved mobile responsiveness.
- Backend integration using Node.js or Spring Boot.
- Database integration for user accounts.
- Secure authentication and authorization.
- React.js frontend migration.
- Personalized movie recommendations.
- Automated testing and CI/CD integration.

---

## 👩‍💻 Developer

<div align="center">

### Gampala Sanjana

**Computer Science & Engineering Graduate | Aspiring Software Engineer**

Passionate about Software Engineering, Full Stack Development and building interactive, reliable and user-friendly applications.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gsanjana10)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gampala-sanjana/)
[![Portfolio](https://img.shields.io/badge/Portfolio-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://gampala-sanjana-port-w4hp.bolt.host)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gsanjana319@gmail.com)        


--

⭐ If you find this project useful, consider giving this repository a star!

**Learn • Build • Innovate • Grow**

</div>

---

⭐ If you find this project useful, consider giving this repository a star!

**Learn • Build • Innovate • Grow**
