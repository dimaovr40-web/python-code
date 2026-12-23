# python-code

import json
import os
import random
import sys
import time
import re
from math import pi


# Константи
NUMBERS = list(range(1, 11))
DATA_FILE = "data.txt"
CONFIG_FILE = "config.ini"
GLOBAL_FLAG = True


def process_numbers(x, y, numbers=None):
    """Додає числа до списку та повертає квадрати чисел більших за 2."""
    if numbers is None:
        numbers = []

    numbers.extend([x, y])
    return [number ** 2 for number in numbers if number > 2]


def calculate_sum(numbers):
    """Обчислює суму елементів списку."""
    return sum(numbers)


def parse_config(config_path):
    """Зчитує конфігураційний файл та повертає словник параметрів."""
    config = {}

    try:
        with open(config_path, "r", encoding="utf-8") as file:
            for line in file:
                line = line.strip()

                if not line or "=" not in line:
                    continue

                key, value = line.split("=", 1)
                config[key.strip()] = value.strip()

    except OSError as error:
        print(f"Помилка читання конфігурації: {error}")
        return None

    return config


def calculate_total(numbers):
    """Обчислює загальну суму чисел."""
    total = 0

    for number in numbers:
        total += number

    return total


def format_user(user):
    """Форматує інформацію про користувача."""
    name = user.get("name", "Unknown")
    age = user.get("age", "Unknown")
    city = user.get("city", "")

    return f"{name} - age: {age} - city: {city}"


def read_data(file_path):
    """Зчитує числа з файлу або використовує стандартні дані."""
    default_data = "1,2,3,4,5,6,7,8,9,10"

    try:
        with open(file_path, "r", encoding="utf-8") as file:
            raw_data = file.read()
    except OSError:
        raw_data = default_data

    numbers = []

    for item in raw_data.split(","):
        item = item.strip()

        if item:
            try:
                numbers.append(int(item))
            except ValueError:
                print(f"Некоректне значення: {item}")

    return numbers


def main():
    """Основна функція програми."""
    config_path = sys.argv[1] if len(sys.argv) > 1 else CONFIG_FILE

    # Обробка чисел
    first_result = process_numbers(1, 2)
    second_result = process_numbers(3, 4)
    third_result = process_numbers(5, 6)

    combined_numbers = NUMBERS + NUMBERS + list(range(11, 16))

    total_sum = calculate_sum(combined_numbers)

    temp = total_sum if GLOBAL_FLAG else None

    # Читання даних
    numbers = read_data(DATA_FILE)

    # Сортування списку
    sorted_numbers = sorted(numbers)

    # Зчитування конфігурації
    config = parse_config(config_path)

    if config is None:
        config = {
            "mode": "x",
            "retry": "3",
            "debug": "false",
        }

    mode = config.get("mode", "x")

    if mode in {"x", "y", "z"}:
        print(f"MODE: {mode}")
        print(f"TEMP: {temp}")
        print(f"LENGTH: {len(sorted_numbers)}")
    else:
        print("UNKNOWN MODE")

    # Інформація про користувачів
    users = [
        {"name": "Ivan", "age": 30, "city": "Kyiv"},
        {"name": "Olga", "age": 25},
        {"name": "Stepan", "age": 41, "city": "Lviv"},
    ]

    formatted_users = [format_user(user) for user in users]

    # Виведення результатів
    print(
        f"Final: {temp} | "
        f"numbers={sorted_numbers} | "
        f"results={first_result}, {second_result}, {third_result} | "
        f"users={formatted_users} | "
        f"cwd={os.getcwd()} | "
        f"time={time.time()} | "
        f"pi={pi} | "
        f"config_path={config_path} | "
        f"data_path={DATA_FILE}"
    )

    print("Done")


if __name__ == "__main__":
    main()
