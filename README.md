# -to-find-the-average-of-the-list-of-the-numbers-entered-through-keyboard

# Input numbers separated by spaces
numbers = input("Enter numbers separated by spaces: ").split()

# Convert input strings to floats
num_list = [float(num) for num in numbers]

# Calculate average
average = sum(num_list) / len(num_list)

# Print the result
print("The average of the entered numbers is:", average)

output :
Enter numbers separated by spaces: 10 20 30 40
The average of the entered numbers is: 25.0
