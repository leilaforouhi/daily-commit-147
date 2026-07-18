
def find_second_smallest(numbers):
    unique_numbers = sorted(set(numbers))

    if len(unique_numbers) < 2:
        return None

    return unique_numbers[1]


if __name__ == "__main__":
    values = [9, 3, 7, 3, 12, 1, 5]

    print(f"Values: {values}")
    print(f"Second smallest: {find_second_smallest(values)}")
