# Happy Birthday Website

An interactive birthday celebration website featuring animated fireworks, balloons, and smooth animations. Designed for creating memorable digital birthday presentations.

## Features

- **Animated Fireworks Background**: Dynamic canvas-based fireworks animation that continuously renders in the background
- **Balloon Animations**: Animated balloon elements that rise and move across the screen
- **Background Music**: Automatic birthday music playback on page load
- **Personalized Messages**: Customizable birthday wishes and greeting text
- **Advanced Animations**: Powered by GSAP (GreenSock Animation Platform) for smooth, professional animations
- **Profile Picture Display**: Display a birthday person's photo with decorative hat overlay
- **Responsive Design**: Fully responsive layout compatible with desktop, tablet, and mobile devices
- **Replay Functionality**: Interactive replay feature to restart the animation sequence

## Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, but recommended for development and testing)

### Installation

1. Clone or download this repository
2. Open `index.html` directly in your web browser, or
3. Use a local development server:

   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js (with http-server)
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```

4. Navigate to `http://localhost:8000` in your browser

## Project Structure

```
Happy-Birthday-Website/
│
├── index.html          # Main HTML file
├── script/
│   └── main.js        # JavaScript for animations and fireworks
├── style/
│   └── main.css       # Styling and responsive design
├── img/
│   ├── ballon1.svg    # Balloon images
│   ├── ballon2.svg
│   ├── ballon3.svg
│   ├── hat.svg        # Birthday hat decoration
│   ├── irene.jpg      # Profile picture
│   └── favicon.png    # Website icon
├── music/
│   ├── Birthday.mp3   # Birthday music
│   └── hbd.mpeg       # Alternative music file
└── README.md          # This file
```

## Customization

### Changing the Birthday Person's Name

Edit `index.html` at line 31:

```html
<span id="name">Habil Qusairy</span>
```

### Changing the Profile Picture

Replace `img/irene.jpg` with your own image, or update the image source path in `index.html` at line 68:

```html
<img src="./img/irene.jpg" alt="profile" class="profile-picture" id="imagePath"/>
```

### Modifying Birthday Messages

Edit the text content in `index.html`:
- Line 33: Main greeting text
- Lines 42-44: Birthday wish message
- Lines 49-60: Additional birthday wishes
- Line 72: Final wish message

### Changing the Background Music

Replace the music files in the `music/` directory or update the audio source in `index.html` at line 22:

```html
<source src="./music/Birthday.mp3">
```

### Adjusting Fireworks Animation

In `script/main.js`, you can modify the following parameters:
- Line 70: Firework generation frequency (currently `0.25`, representing a 25% chance per animation frame)
- Line 76: Number of particles per firework explosion (currently `50`)
- Firework colors are randomly generated for each instance

## Technologies Used

- **HTML5**: Structure and canvas element for graphics rendering
- **CSS3**: Styling, layout, and responsive design
- **JavaScript (ES6+)**: Interactive functionality and event handling
- **GSAP (GreenSock Animation Platform)**: Advanced animation library for timeline-based animations
- **SweetAlert2**: Alert dialog library (included but not actively used in current implementation)
- **Canvas API**: HTML5 Canvas for fireworks animation rendering

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Internet Explorer (not supported)

## How It Works

1. **Page Load**: On page load, background music begins playing automatically and the animation timeline is initialized
2. **Fireworks Animation**: The HTML5 Canvas continuously generates and renders colorful fireworks in the background layer
3. **Animation Sequence**: GSAP TimelineMax orchestrates a sequential series of animations:
   - Greeting messages fade in and out with transitions
   - Text content appears character by character
   - Balloon elements rise from the bottom of the viewport
   - Profile picture appears with animated hat overlay
   - Decorative SVG circles expand and fade
   - Final message appears with interactive replay option
4. **Replay Functionality**: Users can click the replay text element to restart the entire animation sequence

## Performance and Best Practices

- For optimal performance, use modern browsers with hardware acceleration enabled
- Music autoplay functionality may be blocked by some browsers; users may need to interact with the page first
- Animation timings can be customized in `script/main.js` within the `animationTimeline()` function
- Responsive breakpoints can be adjusted via media queries in `style/main.css` for different screen sizes

## Support

For issues, questions, or contributions, please open an issue on the repository.
