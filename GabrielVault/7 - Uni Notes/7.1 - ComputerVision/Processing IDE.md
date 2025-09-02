
2025-04-15 21:53

Status:

Tags: #tech #ComputerVision 

# Processing IDE

## 🎨 What is **Processing**?

### ✅ Simple Definition:

Processing is a **programming environment** designed for **artists, designers, and creatives** to easily create visuals, animations, and interactive graphics — **especially in 2D and 3D**.

It uses a simplified version of **Java**, but don’t worry — it feels more like **coding with a paintbrush** than traditional programming.

---

## 🧠 What is it used for?

- **Creative coding**
    
- Visual art, generative art, and animations
    
- Interactive simulations
    
- Educational visualizations
    
- Prototyping for computer vision or graphics

```java

void draw() {
  background(255);

  float angle = frameCount * 0.03;
  float radius = 100;

  float x = width/2 + cos(angle) * radius;
  float y = height/2 + sin(angle) * radius;
  
  float s = 1 + 0.5 * sin(frameCount * 0.05); // scale pulsing

  
 

  pushMatrix();
  translate(x, y);     // Move the triangle to its orbit position
  scale(s);
  rotate(angle);       // Optional: rotate the triangle as it moves
  fill(100, 150, 255);
  triangle(0, -25, -22, 12, 22, 12);
  popMatrix();
  saveFrame("frames/frame####.png");
}


```

here we do the stuff, fill is rgb, and triangle is points
>[!important]
>the way this works is when we translate or scale we are realy applying this to scene then drawing a normal object, however we can use the pushMatrinz then popMatrix to return the canvas to the original state, to draw new objects


### 🧰 Key Functions

- `translate(x, y)` – moves the drawing space
- `rotate(angle)` – rotates the coordinate system
- `triangle(x1, y1, x2, y2, x3, y3)` – draws the shape
- `frameCount` – time/frame-based animation variable
- `fill(r, g, b)` – sets color
- `pushMatrix()` / `popMatrix()` – scopes transformations locally

### 🎞 Preview

![[triangleGif.gif]]

