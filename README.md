# 🎂 Happy Birthday Website

A beautiful, interactive birthday celebration website featuring animations, music, and confetti effects. This single-page application creates a memorable digital birthday card experience with a countdown timer and music player.

## 🚀 Overview

This interactive birthday website combines elegant design with engaging animations to create a special celebration experience. It features a welcoming screen with an entry button, a countdown sequence, and a main content area with animated elements. The design uses a warm, cheerful color scheme with smooth transitions and responsive layouts that work on both desktop and mobile devices.

## ✨ Features

- 🎵 Background music with play/pause controls
- 🎊 Interactive countdown animation
- 🎨 Elegant animations and transitions
- 🎈 Floating balloon animations
- 🎉 Confetti celebration effect
- 📱 Fully responsive design
- ⏳ Music player with time tracking
- 🎂 Themed graphics and decorations

## 🛠️ Setup

1. **Clone the repository**:

   ```bash
   git clone https://github.com/iging/happy-birthday-my-beloved-sister.git
   ```

2. **Navigate to the project directory**:

   ```bash
   cd happy-birthday-my-beloved-sister
   ```

3. **Open in browser**:
   - Simply open `index.html` in your preferred web browser
   - Or use a local development server:
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000` in your browser.

## 🎮 Usage

1. Click the "Enter" button on the welcome screen
2. Watch the countdown animation
3. Enjoy the birthday celebration with music and animations
4. Use the music control button to play/pause the background music

## 🎨 Customization

### Change the Recipient

Edit the `index.html` file to update the name and birthday message:

```html
<h1>Happy Birthday [Name]</h1>
<p class="birthday-message">Your custom message here...</p>
```

### Update Images

Replace the following files in the `images/` directory:

- `cake.gif` - Animated birthday cake
- `gift.png` - Gift box image
- `balloons.png` - Balloons decoration
- `amusement-park.png` - Decorative element
- `stars.png` - Star decorations
- `hbd.mp3` - Background music

### Modify Colors

Edit the CSS variables in `style.css` to change the color scheme:

```css
:root {
  --primary-yellow: #f5e6ca;
  --secondary-yellow: #f7d794;
  --background-yellow: #fff8e7;
  --contrast-color: #2c1810;
}
```

## 🌐 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile Safari (iOS 12+)
- Chrome for Android

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [tsparticles-confetti](https://github.com/matteobruni/tsparticles) for the confetti effect
- All images and music used are for demonstration purposes (replace with your own for production use)
