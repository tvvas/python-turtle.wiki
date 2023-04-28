# Приклад. Задача https://www.eolymp.com/uk/problems/904

Розв'язок

```py
n = int(input())
mylist = list(map(int, input().split()))
for i in range(n):
    if mylist[i] >= 0:
        mylist[i] += 2
    print(mylist[i], end=' ')
```

# Завдання: 904, 907, 908, 910, 914, 917, 919, 921, 922, 928, 931, 937