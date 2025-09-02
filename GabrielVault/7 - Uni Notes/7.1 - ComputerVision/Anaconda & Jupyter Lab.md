
2025-04-15 10:58

Status: onGoing

Tags: #tech #ComputerVision #anaconda #jupyterLab

# Anaconda & Jupyter Lab

so to open it we can run a command on the console of anaconda (does not work for me on cmd)

```anaconda
cd path/to/your/repo/2025-04-15_taller1_transformaciones/python
```

```anaconda
jupyter lab
```

this will open on the web jupyter lab with the terminal as a server (cannot close it)
![[Pasted image 20250415110706.png]]

to install libraries i can install them directly on jupyter lab or apparently on the same terminal where the server is running (here the libraries where already installed only needed to import them)
![[Pasted image 20250415111840.png|475]]

now this is the code that will use to create the shapes, in this case a square, we can imagine points, 0,0   0,1   1,1   1,0, later the shape is filled in a specific order so the order of points in the matrix matters
```python
import numpy as np
import matplotlib.pyplot as plt

# Define a triangle using homogeneous coordinates
triangle = np.array([
    [0, 0, 1,1],  # x
    [0, 1, 1,0],    # y
    [1, 1, 1,1]     # homogeneous
])

# Function to draw the shape
def draw_shape(shape, ax, color='skyblue'):
    ax.fill(shape[0], shape[1], color=color, alpha=0.7)
    ax.set_xlim(-3, 3)
    ax.set_ylim(-3, 3)
    ax.set_aspect('equal')
    ax.grid(True)

# Plot it
fig, ax = plt.subplots()
draw_shape(triangle, ax)
plt.show()
```


| Term             | What it is            | Example Purpose                                |
| ---------------- | --------------------- | ---------------------------------------------- |
| `fig`            | Whole figure (canvas) | Save the entire image or apply global settings |
| `ax`             | The plot/axes itself  | Plot shapes, set limits, add labels            |
| `plt.subplots()` | Creates both at once  | Cleanest way to start a plot                   |
|                  |                       |                                                |

### Matrix Multiplication
![[hq720.jpg|500]]

> [!NOTE]
> we use homogeneous coordinates for  reasons, basically we add and extra dimension with a 1
> 

>[!warning]
>when applying more than one transforming effect on a point vector, order matters it will apply right to left the non intuitive order 

>
### Shape Translation

```python
# Translation matrix
def translate(dx, dy):
    return np.array([
        [1, 0, dx],
        [0, 1, dy],
        [0, 0, 1]
    ])

```

thanks to using homogeneous coordinates we can translate by multiplying our vector to this matrix

### Shape Rotation & Scaling

```python
# Rotation matrix (angle in radians)
def rotate(theta):
    return np.array([
        [np.cos(theta), -np.sin(theta), 0],
        [np.sin(theta),  np.cos(theta), 0],
        [0, 0, 1]
    ])

# Scaling matrix
def scale(sx, sy):
    return np.array([
        [sx, 0, 0],
        [0, sy, 0],
        [0, 0, 1]
    ])

```

all of these are pre made matrices that don't change at least for 2d objects, we use radians

>[!note]
>The rotation happens on the 0,0 or some like that so if you place the shape just touching 0,0 then it won't rotate as expected, you can center the shape on 0,0 then rotate it
>

### 📚 Libraries

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from IPython.display import HTML, display
```
to create the matrices, graph the corresponding shapes, create the animations, and display them on the notebook correctly

### 📐 Shape

The shape used is a triangle with:
- All sides of length 1
- Centered at the origin (0,0)
- Defined using homogeneous coordinates for easy matrix transformations
>[!caution]
>The center of rotation of a triangle is not it's center, we have to make some extra calculations to find it, cannot just divide height and width

### 🎞️ Output

Below is a preview of the generated animation:
![[animated_triangle.gif]]

```python
def update(frame):
    ax.clear()
    
    t = frame / 20  # Time-like variable

    # Time-based transformations
    T = translate(2*np.sin(t) , 2*np.cos(t))  # Circular motion
    R = rotate(3*t)                              # Rotating
    S = scale(0.5 + (np.cos(t)+1)/2, 0.5 + (np.cos(t)+1)/2)  # Pulsing
    # Combine transformations
    transform = T @S@ R 

    # Apply to triangle
    transformed = transform @ triangle

    # Draw
    draw_shape(transformed, ax)
  
  

ani = FuncAnimation(fig, update, frames=120, interval=50)
plt.close() 
display(HTML(ani.to_jshtml()))
ani.save("animated_triangle.gif", writer='pillow', fps=10)
```

The trigonometric functions on the translate apparently make a circular motion, the scale we have a cos function, to get it to oscillate, 

>[!important]
>@ this means matrix multiplication


