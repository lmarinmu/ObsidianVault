
2025-04-17 11:42

Status:

Tags:

# Tables and Graphs

```python
!pip install pandas matplotlib

import pandas as pd


def createTable():

  columnas = ['k', 'a_k', 'c_k', 'b_k', 'f(c_k)']

  tabla = pd.DataFrame(registros, columns=columnas)

  return tabla

  

createTable().style.set_table_attributes("style='border:1px solid black'").set_caption("Tabla del método de bisección").hide(axis="index")
```

here we are creating from a normal array of arrays, the last part apparently only works on Jupiter or colab notebooks but you can change the style and don't need to print nothing

## MatPlotLib

Matplotlib graphs data on figures (windows, jupyter widgets, etc), each of which can contain one or more Axes, an area where points can be specified in terms of x-y (and the other coordinates) i think axes would be an agrupation of x and y that form a shape, so like if you have many graphs one one window each graph has its own axes 

we can create both by using `pyplot.subplots` then we can `ax.plot` to draw somethin finally we can plt.show() to display the figure

| Term             | What it is            | Example Purpose                                |
| ---------------- | --------------------- | ---------------------------------------------- |
| `fig`            | Whole figure (canvas) | Save the entire image or apply global settings |
| `ax`             | The plot/axes itself  | Plot shapes, set limits, add labels            |
| `plt.subplots()` | Creates both at once  | Cleanest way to start a plot                   |
### Example

```python
fig, ax = plt.subplots()             # Create a figure containing a single Axes.
ax.plot([1, 2, 3, 4], [1, 4, 2, 3])  # Plot some data on the Axes.
plt.show()                           # Show the figure.
```

![[Pasted image 20250417130747.png]]

```python
fig, ax = plt.subplots(figsize=(20,4) )             # Create a figure containing a single Axes. the size of the figure or the window
ax.plot([1, 2, 3, 4], [1, 4, 2, 3],label="hello")  # Plot some data on the Axes.
ax.legend() #adds the text that we add
plt.show()   
# Show the figure.
```

![[Pasted image 20250418121937.png]]

>[!note]
>depending on the environment show() is not needed, on jupyter notebooks it automatically shows 

![[anatomy.webp|550]]

```python
x=np.linspace(-5,5,100) #sample data
print(x)
```


[-5.         -4.8989899  -4.7979798  -4.6969697  -4.5959596  -4.49494949
 -4.39393939 -4.29292929 -4.19191919 -4.09090909 -3.98989899 -3.88888889
 -3.78787879 -3.68686869 -3.58585859 -3.48484848 -3.38383838 -3.28282828
 -3.18181818 -3.08080808 -2.97979798 -2.87878788 -2.77777778 -2.67676768
 -2.57575758 -2.47474747 -2.37373737 -2.27272727 -2.17171717 -2.07070707
 -1.96969697 -1.86868687 -1.76767677 -1.66666667 -1.56565657 -1.46464646
 -1.36363636 -1.26262626 -1.16161616 -1.06060606 -0.95959596 -0.85858586
 -0.75757576 -0.65656566 -0.55555556 -0.45454545 -0.35353535 -0.25252525
 -0.15151515 -0.05050505  0.05050505  0.15151515  0.25252525  0.35353535
  0.45454545  0.55555556  0.65656566  0.75757576  0.85858586  0.95959596
  1.06060606  1.16161616  1.26262626  1.36363636  1.46464646  1.56565657
  1.66666667  1.76767677  1.86868687  1.96969697  2.07070707  2.17171717
  2.27272727  2.37373737  2.47474747  2.57575758  2.67676768  2.77777778
  2.87878788  2.97979798  3.08080808  3.18181818  3.28282828  3.38383838
  3.48484848  3.58585859  3.68686869  3.78787879  3.88888889  3.98989899
  4.09090909  4.19191919  4.29292929  4.39393939  4.49494949  4.5959596
  4.6969697   4.7979798   4.8989899   5.        ]


this gets me 100 points in the interval
La función `np.linspace()` en NumPy devuelve ==una matriz NumPy (ndarray)==. Esta matriz contiene números espaciados uniformemente dentro de un intervalo especificad


```python
def f(x):
    return x**2

x=np.linspace(-5,5,100)
y = f(x)

#print(y)

plt.plot(x,y,color='blue', label="f(x) = x x")
plt.xlabel('x axis')
plt.ylabel('y axis')
plt.legend()
plt.grid(True)
plt.show()
```

>[!important]
>we always use np.linspace for the x values, note that the more point we uses the smother the graph will be, we can calculate why outside or write the function inside plot in terms of x

>[!warning]
> sometimes a certain functions will not be able to accept the numpy matrix data type, se beaware


```python
#Datos simples

x= [1,2,3,4]
y= [2,4,1,3]

plt.scatter(x,y,color='green', label='puntos')
plt.title('grafico de puntos')
plt.xlabel('Eje x')
plt.ylabel('Eje y')

plt.legend()
plt.grid(True)
plt.show()
```

scatter allows you to put points with out them bein connected,
![[Pasted image 20250418125411.png]]


```python
x = np.linspace(-10, 10, 200)


plt.figure(figsize=(8, 8))  # Hacerlo cuadrado

plt.plot(x, np.sin(x), color='green', label='sin(x)')
plt.plot(x, np.cos(x), color='blue', label='cos(x)')
plt.plot(x, np.tan(x), color='red', label='tan(x)')

plt.xlabel('Eje x')
plt.ylabel('Eje y')
plt.title('Grafica trigonometrica')

plt.legend()
plt.grid(True)
plt.ylim(-2,2) # Limitar el eje y para que tan(x) no explote
#plt.axis('equal')  # <- Igualar escalas de x e y
plt.gca().set_aspect('equal', adjustable='box')

#plt.gca().set_aspect('equal', adjustable='datalim')  # Adjust figure to fit data

#plt.gca().set_aspect(1)  # 1:1 ratio (same as 'equal')
#plt.gca().set_aspect(2)  # Makes y-axis twice as stretched as x


plt.show()
```

![[Pasted image 20250418131539.png]]

# References