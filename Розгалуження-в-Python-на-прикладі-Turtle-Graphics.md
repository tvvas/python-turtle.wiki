# Приклад функції
Функція - це шматок коду, який можна багато разів викликати у своїй програмі. Розглянемо приклад:
```python
import turtle
import random
t = turtle.Turtle()
t.speed(8) # 1:slowest, 3:slow, 5:normal, 10:fast, 0:fastest

def colored_circle(r, color):
  t.fillcolor(color)
  t.begin_fill()
  t.circle(r)
  t.end_fill()
  

t.penup()
t.setpos(-250, -250)
t.pendown()

for i in range(10):
  max_x = 500
  max_y = 500
  x = random.randint(1, max_x)
  y = random.randint(1, max_y)
  t.forward(x)
  t.left(90)
  t.forward(y)
  if y < 250:
    colored_circle(25, "red")
  else:
    colored_circle(25, "green")
  t.backward(y)
  t.right(90)
  t.backward(x)
```