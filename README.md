# Advanced Chat Interface

A modern, responsive chat interface with a sleek dark theme, designed for AI-driven conversations.

## ✨ Features

- 🎨 Stylish dark theme with eye-catching gradients
- 💬 Unique message bubbles for users and assistants
- 🏷️ Clear labels for easy conversation tracking
- ✨ Fluid animations and interactive hover effects
- 📱 Fully responsive for a seamless experience on any device

## 🛠️ Technologies Used

- HTML5
- CSS3 (with modern features):
  - CSS Custom Properties (Variables)
  - Flexbox Layout
  - Color Gradients
  - Smooth Transitions
- Bootstrap 5.3.3
- Bootstrap Icons

## 📂 File Structure

```
├── index.html    # The main HTML file for the interface
├── style.css     # All styling for the modern dark theme
├── agent.js      # Handles the chat logic and functionality
└── vercel.json   # Configuration for Vercel deployments
```

## 🚀 Getting Started

### How to Run Locally

1.  Clone the repository to your local machine:
    ```bash
    git clone <repository-url>
    cd <project-folder>
    ```

2.  Use Python's simple HTTP server:
    ```bash
    python -m http.server 8000
    ```

3.  Open your web browser and go to:
    ```
    http://localhost:8000
    ```

### Deployment Information

This project is set up for easy deployment on Vercel, with the following benefits:
- Automatic handling of static files
- Correct routing for all assets
- Optimized for performance

## 💅 Key Styling Features

### Dark Theme
- A deep, dark background with subtle, elegant gradients
- High-contrast text to ensure readability
- Bright, vibrant colors for all interactive elements

### Chat Bubbles
- User messages feature a purple-to-pink gradient
- Assistant messages have a cyan-to-blue gradient
- Hover animations provide a more dynamic user experience
- Role labels are clearly displayed above each message

### Interface Components
- A modern, custom-styled input field
- A responsive layout that adjusts to any screen size
- Smooth, fluid transitions and animations throughout the UI

## 🔧 How to Customize

You can easily tweak the theme by changing the CSS variables at the top of `style.css`:

```css
:root {
  --radius: 16px;
  --bubble-shadow: 0 6px 18px rgba(0, 0, 0, .25);
  --bg-dark: #1a1b26;
  --bg-darker: #16171f;
}
```

## 📱 Responsive and Mobile-Friendly

- Adapts seamlessly to various screen dimensions
- A fully mobile-friendly user interface
- Message bubbles are optimized for smaller screens
- Readability is maintained across all devices

## 📄 Licensing

This project is licensed under the MIT License. You are free to use and modify this project for your own purposes.
