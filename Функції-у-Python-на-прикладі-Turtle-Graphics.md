# Приклад функції
Функція - це шматок коду, який можна багато разів викликати у своїй програмі. Розглянемо приклад:
```python
import turtle
t = turtle.Turtle()
t.speed(5) 

# Це функція, яка  будує прямокутник зі сторонами a і b
# (функція сама по собі не виконується, аж поки її не викличуть)
def rectangle(a, b):
  t.forward(a)
  t.left(90)
  t.forward(b)
  t.left(90)
  t.forward(a)
  t.left(90)
  t.forward(b)
  t.left(90)
  
# А це виклики цієї функції
rectangle(100, 50)
t.left(180)
t.forward(50)
rectangle(200, 100)
rectangle(100, 50)
```
Даний код можна запустити на виконання на сайті [Python Sandbox](https://www.pythonsandbox.com/turtle) 

Детальніше про функції в Python можна прочитати на сторінці [Python Functions - W3Schools](https://www.w3schools.com/python/python_functions.asp)
