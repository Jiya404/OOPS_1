# OOPS_PRACTICALS

1)# Python program to find roots of quadratic equation

import math

# Input coefficients
a = float(input("Enter coefficient a: "))
b = float(input("Enter coefficient b: "))
c = float(input("Enter coefficient c: "))

# Calculate the discriminant
D = b**2 - 4*a*c

if D > 0:
    # Two real and distinct roots
    root1 = (-b + math.sqrt(D)) / (2*a)
    root2 = (-b - math.sqrt(D)) / (2*a)
    print(f"Roots are real and distinct: {root1}, {root2}")
elif D == 0:
    # One real root (double root)
    root = -b / (2*a)
    print(f"Root is real and repeated: {root}")
else:
    # Complex roots
    real_part = -b / (2*a)
    imag_part = math.sqrt(-D) / (2*a)
    print(f"Roots are complex: {real_part}+{imag_part}i, {real_part}-{imag_part}i")




2)def is_prime(num):
    if num < 2:
        return False
    for i in range(2, int(num**0.5)+1):
        if num % i == 0:
            return False
    return True

def primes_upto_n(n):
    return [x for x in range(2, n+1) if is_prime(x)]

def first_n_primes(n):
    primes = []
    num = 2
    while len(primes) < n:
        if is_prime(num):
            primes.append(num)
        num += 1
    return primes

# Input and Function Calls
n = int(input("Enter a number n: "))

print(f"Is {n} prime? {'Yes' if is_prime(n) else 'No'}")

print(f"Prime numbers up to {n}: {primes_upto_n(n)}")

print(f"First {n} prime numbers: {first_n_primes(n)}")






3)def pyramid(n):
    for i in range(1, n+1):
        print(' '*(n-i) + '*'*(2*i-1))

def reverse_pyramid(n):
    for i in range(n, 0, -1):
        print(' '*(n-i) + '*'*(2*i-1))

# Input number of rows
rows = int(input("Enter the number of rows: "))

print("Pyramid Pattern:")
pyramid(rows)

print("Reverse Pyramid Pattern:")
reverse_pyramid(rows)








4.A) ch = input("Enter a character: ")

if ch.isalpha():
    print("It is a letter.")
elif ch.isdigit():
    print("It is a numeric digit.")
else:
    print("It is a special character.")



B)ch = input("Enter a character: ")

if ch.isalpha():
    if ch.isupper():
        print("It is an uppercase letter.")
    else:
        print("It is a lowercase letter.")
else:
    print("It is not a letter.")



C) digit_names = {
    '0': 'ZERO',
    '1': 'ONE',
    '2': 'TWO',
    '3': 'THREE',
    '4': 'FOUR',
    '5': 'FIVE',
    '6': 'SIX',
    '7': 'SEVEN',
    '8': 'EIGHT',
    '9': 'NINE'
}

ch = input("Enter a character: ")

if ch.isdigit():
    print(f"The digit {ch} is called {digit_names[ch]}.")
else:
    print("The character is not a numeric digit.")






5. A) # Input string and character
string = input("Enter a string: ")
char = input("Enter the character to find frequency: ")

# Calculate frequency
frequency = string.count(char)

print(f"The character '{char}' appears {frequency} times in the string.")


B) # Input string and characters
string = input("Enter a string: ")
old_char = input("Enter the character to replace: ")
new_char = input("Enter the new character: ")

# Replace characters in the string
new_string = string.replace(old_char, new_char)

print(f"Modified string: {new_string}")


C) # Input string and character
string = input("Enter a string: ")
char_to_remove = input("Enter the character to remove: ")

# Find the first occurrence and remove it
index = string.find(char_to_remove)
if index != -1:
    new_string = string[:index] + string[index+1:]
else:
    new_string = string  # character not found

print(f"String after removing first occurrence of '{char_to_remove}': {new_string}")



D) # Input string and character to remove
string = input("Enter a string: ")
char_to_remove = input("Enter the character to remove: ")

# Remove all occurrences of the character
new_string = string.replace(char_to_remove, '')

print(f"String after removing all occurrences of '{char_to_remove}': {new_string}")






6)# Input strings and number of characters to swap
str1 = input("Enter the first string: ")
str2 = input("Enter the second string: ")
n = int(input("Enter the number of characters to swap from the start: "))

# Ensure n does not exceed length of either string
n = min(n, len(str1), len(str2))

# Swap the first n characters
new_str1 = str2[:n] + str1[n:]
new_str2 = str1[:n] + str2[n:]

print("After swapping:")
print("First string:", new_str1)
print("Second string:", new_str2)






7)def find_all_occurrences(main_str, sub_str):
    indices = []
    start = 0
    while True:
        index = main_str.find(sub_str, start)
        if index == -1:
            break
        indices.append(index)
        start = index + 1  # move forward to find overlapping occurrences as well
    return indices if indices else -1

# Example usage:
main_string = input("Enter the main string: ")
search_string = input("Enter the string to find: ")

result = find_all_occurrences(main_string, search_string)
print(result)







8.A) # Input list with mixed elements
input_list = [1, 2, 'a', 4, 5.5, 6, '7', 8, 9]

# Initialize an empty list for cubes of even integers
cubes_of_evens = []

for element in input_list:
    # Check if element is an integer and even
    if isinstance(element, int) and element % 2 == 0:
        cubes_of_evens.append(element**3)

print("Cubes of even integers:", cubes_of_evens)



B) # Input list with mixed elements
input_list = [1, 2, 'a', 4, 5.5, 6, '7', 8, 9]

# List comprehension to get cubes of even integers
cubes_of_evens = [x**3 for x in input_list if isinstance(x, int) and x % 2 == 0]

print("Cubes of even integers:", cubes_of_evens)








9. A) filename = input("Enter the filename: ")

try:
    with open(filename, 'r') as file:
        content = file.read()
        
        # Number of characters
        num_chars = len(content)
        
        # Number of words (split by whitespace)
        words = content.split()
        num_words = len(words)
        
        # Number of lines
        file.seek(0)
        lines = file.readlines()
        num_lines = len(lines)
        
    print(f"Total characters: {num_chars}")
    print(f"Total words: {num_words}")
    print(f"Total lines: {num_lines}")

except FileNotFoundError:
    print("File not found. Please check the filename and try again.")



B) filename = input("Enter the filename: ")

try:
    with open(filename, 'r') as file:
        content = file.read()
        
        char_frequency = {}
        for char in content:
            if char in char_frequency:
                char_frequency[char] += 1
            else:
                char_frequency[char] = 1

    print("Character frequency in the file:")
    for char, freq in char_frequency.items():
        # Display special characters like newline visibly
        display_char = repr(char) if char.isspace() else char
        print(f"{display_char}: {freq}")

except FileNotFoundError:
    print("File not found. Please check the filename and try again.")




C) filename = input("Enter the filename: ")

try:
    with open(filename, 'r') as file:
        content = file.read()
        
        words = content.split()
        reversed_words = words[::-1]
        
        print("Words in reverse order:")
        print(' '.join(reversed_words))

except FileNotFoundError:
    print("File not found. Please check the filename and try again.")




D) input_filename = input("Enter the filename to read: ")

try:
    with open(input_filename, 'r') as infile, \
         open('File1', 'w') as even_file, \
         open('File2', 'w') as odd_file:
        
        for line_number, line in enumerate(infile, start=1):
            if line_number % 2 == 0:
                even_file.write(line)
            else:
                odd_file.write(line)
                
    print("Lines copied to 'File1' (even lines) and 'File2' (odd lines) successfully.")

except FileNotFoundError:
    print("Input file not found. Please check the filename and try again.")







10)import math

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __str__(self):
        return f"Point({self.x}, {self.y})"
    
    def distance(self, other):
        return math.sqrt((self.x - other.x)**2 + (self.y - other.y)**2)

# Example usage
p1 = Point(3, 4)
p2 = Point(7, 1)

print("Point 1:", p1)
print("Point 2:", p2)

print(f"Distance between points: {p1.distance(p2)}")







11)def print_cubes_dict():
    cubes_dict = {num: num**3 for num in range(1, 6)}
    print(cubes_dict)

# Call the function
print_cubes_dict()







12. A)t1= (1, 2, 5, 7, 9, 2, 4, 6, 8, 10)

# Calculate middle index
mid = len(t1) // 2

# Print first half and second half on separate lines
print(*t1[:mid])
print(*t1[mid:])



B)t1 = (1, 2, 5, 7, 9, 2, 4, 6, 8, 10)

# Create a new tuple with even numbers from t1
even_numbers = tuple(x for x in t1 if x % 2 == 0)

print("Tuple with even numbers:", even_numbers)



C) t1 = (1, 2, 5, 7, 9, 2, 4, 6, 8, 10)
t2 = (11, 13, 15)

# Concatenate tuples t1 and t2
concatenated_tuple = t1 + t2

print("Concatenated tuple:", concatenated_tuple)


D)t1 = (1, 2, 5, 7, 9, 2, 4, 6, 8, 10)

max_value = max(t1)
min_value = min(t1)

print(f"Maximum value: {max_value}")
print(f"Minimum value: {min_value}")








13)import re

class InvalidNameError(Exception):
    pass

def accept_name():
    name = input("Enter your name: ")
    # Check if name contains any digits or special characters using regex
    if re.search(r'[^a-zA-Z\s]', name):
        raise InvalidNameError("Name should not contain digits or special characters.")
    return name

try:
    user_name = accept_name()
    print(f"Name accepted: {user_name}")
except InvalidNameError as e:
    print(f"Invalid input error: {e}")
