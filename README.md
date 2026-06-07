import numpy as np

# 1. Створюємо тип даних (dtype) для структурованого масиву
# 'U30' - рядок до 30 символів, 'i4' - 32-бітне ціле число, 'f4' - 32-бітне число з плаваючою комою
whale_dtype = np.dtype([('name', 'U30'), ('population', 'i4'), ('mass', 'f4')])

# 2. Завантажуємо початкові дані (включаючи Southern right whale)
data = [
    ("Bowhead whale", 9000, 60.0),
    ("Blue whale", 20000, 120.0),
    ("Fin whale", 100000, 70.0),
    ("Humpback whale", 80000, 30.0),
    ("Gray whale", 26000, 35.0),
    ("Atlantic white-sided dolphin", 250000, 0.235),
    ("Pacific white-sided dolphin", 1000000, 0.15),
    ("Killer whale", 100000, 4.5),
    ("Narwhal", 25000, 1.5),
    ("Beluga", 100000, 1.5),
    ("Sperm whale", 2000000, 50.0),
    ("Baiji", 13, 0.13),
    ("North Atlantic right whale", 300, 75.0),
    ("North Pacific right whale", 200, 80.0),
    ("Southern right whale", 7000, 70.0)
]

# Створюємо структурований масив
whales_array = np.array(data, dtype=whale_dtype)

# Дані нового кита для вставки
bryde_whale = ("Bryde's whale", 100000, 25.0)

print("--- СОРТУВАННЯ ЗА МАСОЮ ---")
# Сортуємо за полем 'mass'
sorted_by_mass = np.sort(whales_array, order='mass')
for row in sorted_by_mass:
    print(f"{row['name']:<30} | Популяція: {row['population']:<8} | Маса: {row['mass']} т")

# Визначаємо індекс для вставки нового кита за масою за допомогою np.searchsorted
# Оскільки масив структурований, шукаємо позицію в масиві мас
idx_mass = np.searchsorted(sorted_by_mass['mass'], bryde_whale[2])
print(f"\n> Індекс для вставки Bryde's whale (маса {bryde_whale[2]} т): {idx_mass}")


print("\n" + "="*60 + "\n")


print("--- СОРТУВАННЯ ЗА ПОПУЛЯЦІЄЮ ---")
# Сортуємо за полем 'population'
sorted_by_pop = np.sort(whales_array, order='population')
for row in sorted_by_pop:
    print(f"{row['name']:<30} | Популяція: {row['population']:<8} | Маса: {row['mass']} т")

# Визначаємо індекс для вставки нового кита за популяцією
idx_pop = np.searchsorted(sorted_by_pop['population'], bryde_whale[1])
print(f"\n> Індекс для вставки Bryde's whale (популяція {bryde_whale[1]}): {idx_pop}")
