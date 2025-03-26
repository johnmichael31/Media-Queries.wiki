### **Responsive Design: Media Queries**

#### **What Are Media Queries?**
Media queries are a feature in CSS that allow web applications to adapt their layout and styling based on the characteristics of the user's device, such as screen size, resolution, and orientation. This makes websites more accessible and user-friendly across different devices, including desktops, tablets, and smartphones.

---

### **Key Properties in Media Queries**
Media queries use various properties to define conditions for applying styles. Some of the most commonly used properties include:

1. **`min-width` and `max-width`**  
   - Used to apply styles when the viewport reaches a certain width.
   - Example:
     ```css
     @media (max-width: 600px) {
       body {
         background-color: lightgray;
       }
     }
     ```
   - This changes the background color when the screen width is **600px or smaller**.

2. **`min-height` and `max-height`**  
   - Similar to `min-width` and `max-width`, but applies to the height of the viewport.
   - Example:
     ```css
     @media (min-height: 700px) {
       .sidebar {
         display: block;
       }
     }
     ```
   - This ensures that the sidebar appears only when the screen height is **at least 700px**.

3. **`orientation`**  
   - Used to detect if the screen is in **portrait** (vertical) or **landscape** (horizontal) mode.
   - Example:
     ```css
     @media (orientation: landscape) {
       body {
         background-color: blue;
       }
     }
     ```
   - The background turns **blue** when the device is in **landscape mode**.

4. **`resolution`**  
   - Targets screens with specific resolutions, such as **retina displays**.
   - Example:
     ```css
     @media (min-resolution: 300dpi) {
       img {
         width: 100px;
       }
     }
     ```
   - This applies styles only on high-resolution screens.

5. **`aspect-ratio`**  
   - Defines styles based on the ratio of width to height.
   - Example:
     ```css
     @media (aspect-ratio: 16/9) {
       video {
         max-width: 100%;
       }
     }
     ```
   - This ensures videos fit properly in a **16:9** screen ratio.

---

### **Why Are Media Queries Important?**
1. **Improves User Experience**  
   - Ensures websites are readable and accessible on all devices.

2. **Enhances Mobile Friendliness**  
   - Mobile-first design is crucial since most users browse on phones.

3. **Optimizes Performance**  
   - Avoids loading unnecessary resources for smaller screens.

4. **Increases Accessibility**  
   - Helps users with different screen sizes and resolutions access content comfortably.

5. **Better SEO Ranking**  
   - Google favors mobile-friendly websites in search rankings.

---

### **Example: Fully Responsive Navigation Menu**
```css
/* Desktop View */
.navbar {
  display: flex;
  justify-content: space-between;
  padding: 20px;
}

/* Mobile View */
@media (max-width: 768px) {
  .navbar {
    flex-direction: column;
    align-items: center;
  }
}
```
This makes the **navigation bar change layout** when the screen width is **768px or smaller**.

---


Here’s a simple example of a **responsive box** that changes color based on screen size using **HTML and CSS with media queries**.

---

### **HTML + CSS Code Example**
This example creates a `div` box that changes color based on the screen width.

#### **📌 Features:**
- **Default color:** Blue (`> 768px`)
- **Medium screen color:** Green (`between 481px - 768px`)
- **Small screen color:** Red (`≤ 480px`)

---

### **📝 HTML (index.html)**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Box</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="box">Resize Me!</div>
</body>
</html>
```

---

### **🎨 CSS (styles.css)**
```css
/* Default Style (for large screens) */
.box {
    width: 200px;
    height: 200px;
    background-color: blue;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: 18px;
    font-weight: bold;
    text-align: center;
    border-radius: 10px;
    transition: background-color 0.5s ease-in-out;
}

/* Medium Screens (Tablets, 481px - 768px) */
@media (max-width: 768px) {
    .box {
        background-color: green;
    }
}

/* Small Screens (Phones, ≤ 480px) */
@media (max-width: 480px) {
    .box {
        background-color: red;
    }
}
```

---

### **How It Works**
1. On **large screens** (`> 768px`), the box is **blue**.
2. On **medium screens** (`481px - 768px`), the box turns **green**.
3. On **small screens** (`≤ 480px`), the box turns **red**.
4. The transition makes the color change smoothly when resizing the browser.

---
