# Завдання 1: Обернений рядок із використанням \n
text = input("Завдання 1. Введіть рядок: ")
reversed_with_newline = "\n".join(text[::-1])
print(reversed_with_newline)

print("-" * 40)

# Завдання 2: Числа від 1 до 10 через f-string і \n
print("Завдання 2. Числа від 1 до 10:")
for num in range(1, 11):
    print(f"{num}\n", end="")

print("-" * 40)

# Завдання 3: Грошова сума з двома знаками після коми
price = 123.456
formatted_price = f"{price:.2f} грн"
print("Завдання 3:", formatted_price)

print("-" * 40)

# Завдання 4: Список із трьох слів, розділених табуляцією
words = ["сокіл", "хмара", "вітер"]
print("Завдання 4:", "\t".join(words))

print("-" * 40)

# Завдання 5: Виведення змінних a та b через .format()
a = 15
b = "привіт"
output = "Змінна a = {}, змінна b = {}".format(a, b)
print("Завдання 5:", output)

print("-" * 40)

# Завдання 6: Вирівнювання декількох рядків тексту по центру
print("Завдання 6. Вирівнювання по центру:")
lines = [
    "Привіт, світе!",
    "Вивчаємо форматування рядків у Python",
    "Успіхів у коді!"
]

width = max(len(line) for line in lines) + 10

for line in lines:
    print(line.center(width))
