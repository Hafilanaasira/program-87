# program-87
# Initialize an empty list
numbers = []

# Input how many numbers
num = int(input('How many numbers: '))

# Input the numbers and append to list
for n in range(num):
    x = int(input(f'Enter number {n+1}: '))
    numbers.append(x)

# Calculate sum
total = sum(numbers)

# Print result
print("Sum of numbers in the given list is:", total)
output
How many numbers: 5
Enter number 1: 4
Enter number 2: 7
Enter number 3: 1
Enter number 4: 9
Enter number 5: 3
Sum of numbers in the given list is: 24
