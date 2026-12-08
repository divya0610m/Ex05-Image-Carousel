# Ex05 - Image Carousel

# Date: 08.12.2026

## Aim
To create an image carousel using React.

## Algorithm

### Step 1: Initial Setup
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2: State Management
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3: Navigation Controls
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4: Displaying the Image
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5: Auto-Rotation
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM

App.css
```

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Trebuchet MS', Arial, sans-serif;
}

.container {
  min-height: 100vh;
  background: linear-gradient(135deg, #d8f3dc, #95d5b2, #b7e4c7);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  position: relative;
  padding: 30px 15px;
}

/* Background Decorations */

.decoration {
  position: absolute;
  border-radius: 50%;
  filter: blur(2px);
  animation: float 6s ease-in-out infinite;
}

.circle1 {
  width: 220px;
  height: 220px;
  background: rgba(255, 255, 255, 0.35);
  top: 5%;
  left: 8%;
}

.circle2 {
  width: 150px;
  height: 150px;
  background: rgba(255, 255, 255, 0.4);
  bottom: 8%;
  right: 10%;
  animation-delay: 2s;
}

.circle3 {
  width: 90px;
  height: 90px;
  background: rgba(255, 255, 255, 0.5);
  top: 15%;
  right: 15%;
  animation-delay: 1s;
}

.circle4 {
  width: 120px;
  height: 120px;
  background: rgba(255, 255, 255, 0.3);
  bottom: 15%;
  left: 12%;
  animation-delay: 3s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-25px);
  }
}

/* Main Content */

.content {
  position: relative;
  z-index: 1;
  text-align: center;
  width: 100%;
}

h1 {
  color: #1b4332;
  font-size: 38px;
  margin-bottom: 10px;
}

.subtitle {
  color: #2d6a4f;
  margin-bottom: 25px;
  font-size: 17px;
}

/* Carousel Card */

.carousel {
  width: 650px;
  max-width: 95%;
  margin: auto;
  padding: 22px;
  background: rgba(255, 255, 255, 0.75);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.9);
  border-radius: 25px;
  box-shadow: 0 15px 40px rgba(27, 67, 50, 0.2);
}

.image-wrapper {
  overflow: hidden;
  border-radius: 18px;
}

.carousel img {
  width: 100%;
  height: 350px;
  object-fit: cover;
  display: block;
  animation: fadeIn 0.6s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0.4;
    transform: scale(1.03);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

/* Navigation Buttons */

.controls {
  display: flex;
  justify-content: space-between;
  margin-top: 22px;
}

button {
  background: linear-gradient(135deg, #40916c, #1b4332);
  color: white;
  border: none;
  padding: 13px 25px;
  border-radius: 30px;
  cursor: pointer;
  font-size: 15px;
  transition: 0.3s;
}

button:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(27, 67, 50, 0.3);
}

/* Image Dots */

.dots {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-top: 20px;
}

.dots span {
  width: 11px;
  height: 11px;
  background: #95d5b2;
  border-radius: 50%;
  cursor: pointer;
}

.dots span.active {
  background: #1b4332;
  transform: scale(1.3);
}

.counter {
  color: #2d6a4f;
  margin-top: 15px;
  font-size: 14px;
}

/* Footer */

footer {
  margin-top: 28px;
  color: #1b4332;
  font-weight: bold;
  font-size: 16px;
}

.footer-text {
  font-size: 13px;
  font-weight: normal;
  margin-top: 7px;
  color: #2d6a4f;
}

/* Responsive Design */

@media (max-width: 600px) {
  h1 {
    font-size: 28px;
  }

  .carousel img {
    height: 230px;
  }

  .carousel {
    padding: 15px;
  }

  button {
    padding: 11px 16px;
    font-size: 13px;
  }
}

```

App.jsx

```jsx
import { useState, useEffect } from "react";
import "./App.css";

const images = [
  "https://images.unsplash.com/photo-1506744038136-46273834b3fb?w=1000",
  "https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1000",
  "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1000",
  "https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=1000"
];

function App() {
  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex((prev) => (prev + 1) % images.length);
  };

  const previousImage = () => {
    setCurrentIndex((prev) =>
      (prev - 1 + images.length) % images.length
    );
  };

  useEffect(() => {
    const interval = setInterval(() => {
      setCurrentIndex((prev) => (prev + 1) % images.length);
    }, 3000);

    return () => clearInterval(interval);
  }, []);

  return (
    <div className="container">
      <h1>Image Carousel</h1>

      <div className="carousel">
        <img
          src={images[currentIndex]}
          alt="Carousel"
        />

        <div className="controls">
          <button onClick={previousImage}>❮ Previous</button>
          <button onClick={nextImage}>Next ❯</button>
        </div>

        <p>
          Image {currentIndex + 1} of {images.length}
        </p>
      </div>
    </div>
  );
}

export default App;
```

## Output

![alt text](<Screenshot 2026-12-08 103516.png>)

![alt text](<Screenshot 2026-12-08 103545.png>)

## Result
The React image carousel was created and executed successfully.