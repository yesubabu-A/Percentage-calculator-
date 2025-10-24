# percentage_calculator.py
def calculate_percentage(obtained, total):
    """
    Calculate the percentage of obtained marks.
    Example: calculate_percentage(45, 50) → 90.0
    """
    if total == 0:
        return "Total cannot be zero!"
    percentage = (obtained / total) * 100
    return round(percentage, 2)

# Main program
print("=== Percentage Calculator ===")
obtained = float(input("Enter obtained marks: "))
total = float(input("Enter total marks: "))

result = calculate_percentage(obtained, total)
print(f"Percentage: {result}%")
