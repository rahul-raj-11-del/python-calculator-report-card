# python-calculator
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

operator = input("Enter operator (+, -, *, /): ")

if operator == '+':
    print("Answer:", num1 + num2)

elif operator == '-':
    print("Answer:", num1 - num2)

elif operator == '*':
    print("Answer:", num1 * num2)

elif operator == '/':
    if num2 == 0:
        print("Error: Division by zero is not allowed.")
    else:
        print("Answer:", num1 / num2)

else:
    print("Invalid operator!")







 
#Python-report-card
# Input marks in 5 subjects
m1 = float(input("Enter marks in subject 1: "))
m2 = float(input("Enter marks in subject 2: "))
m3 = float(input("Enter marks in subject 3: "))
m4 = float(input("Enter marks in subject 4: "))
m5 = float(input("Enter marks in subject 5: "))

# Calculate total and percentage
total = m1 + m2 + m3 + m4 + m5
percentage = total / 5

# Calculate grade
if percentage >= 90:
    grade = "A"
elif percentage >= 75:
    grade = "B"
elif percentage >= 60:
    grade = "C"
elif percentage >= 40:
    grade = "D"
else:
    grade = "Fail"

# Display results
print("Total Marks:", total, "/ 500")
print("Percentage:", percentage, "%")
print("Grade:", grade)
