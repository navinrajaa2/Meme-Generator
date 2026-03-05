# Meme Generator

A simple and interactive **React-based Meme Generator** that allows users to create custom memes by adding top and bottom text to randomly generated meme images.

This project demonstrates core React concepts such as **state management, event handling, API integration, and component-based architecture** while providing a clean and responsive user interface.

---

## Project Overview

The Meme Generator allows users to:

- Fetch meme templates from a public API
- Generate random meme images
- Add custom **top and bottom captions**
- Instantly preview the generated meme

The application focuses on **simplicity, usability, and learning core React fundamentals**.

---

## Key Features

- Random meme image generation
- Dynamic text overlay (top and bottom captions)
- Real-time UI updates using React state
- Responsive and clean interface
- External API integration
- Component-based architecture

---

## Tech Stack

### Frontend
- React.js  
- JavaScript (ES6+)  
- HTML5  
- CSS3  

### API
- Imgflip Meme API

---

## Project Structure

```
src
 ┣ components
 ┃ ┣ Header.jsx
 ┃ ┗ Meme.jsx
 ┣ App.jsx
 ┣ index.css
 ┗ main.jsx
```

---

## Component Architecture

### Header Component
Responsible for displaying the application header including the title and branding.

### Meme Component
Handles:

- Fetching meme templates from API
- Managing meme state
- Updating input fields
- Generating random meme images
- Rendering meme text overlays

---

## Installation

Clone the repository

```bash
git clone https://github.com/your-username/meme-generator.git
```

Navigate to the project folder

```bash
cd meme-generator
```

Install dependencies

```bash
npm install
```

Run the development server

```bash
npm run dev
```

The application will start locally.

---

## How It Works

1. The application fetches meme templates from the **Imgflip API**.
2. Meme templates are stored inside React state.
3. When the user clicks **Generate Meme**, a random image is selected.
4. Users can enter **top and bottom captions**.
5. The meme preview updates dynamically.

---

## Learning Objectives

This project helps developers understand:

- React Functional Components
- React Hooks (`useState`, `useEffect`)
- Controlled Inputs
- API Integration
- Dynamic UI Rendering
- CSS Layout Techniques

---

## Future Improvements

Possible enhancements include:

- Download generated memes
- Upload custom images
- Meme template search
- Dark mode support
- Social sharing functionality
- Meme history

---

## Contribution

Contributions are welcome.

Steps to contribute:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a pull request

---

## License

This project is open source and available under the **MIT License**.

---

## Author

**Navin Rajaa**

Developer interested in building real-world projects while learning modern technologies like **React, APIs, and full-stack development**.
