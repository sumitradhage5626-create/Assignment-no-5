# Input a string from the user
user_string = input("Enter a string: ")

# Calculate length using the built-in len() function
string_length = len(user_string)

print("The length of the string is:", string_length)


output Enter a string: Hello World
The length of the string is: 11




# Input string from user
text = input("Enter a string: ")

# Check if the string length is less than 2
if len(text) < 2:
    print("String is too short! It must have at least 2 characters.")
else:
    # Extract first 2 and last 2 characters
    new_string = text[:2] + text[-2:]
    print(f"The new string is: {new_string}")


output 



Enter a string: Python
The new string is: Pyon




# Input two strings from user
string1 = input("Enter the first string: ")
string2 = input("Enter the second string: ")

# Concatenate strings with a space in between
combined_string = string1 + " " + string2

# Display the result
print(f"The concatenated string is: {combined_string}")




output 




Enter the first string: Hello
Enter the second string: Universe
The concatenated string is: Hello Universe