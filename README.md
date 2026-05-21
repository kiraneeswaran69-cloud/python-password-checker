# python-password-checker
user1 = input("Enter the password: ")
uppcount = 0
lowercount = 0
digit = 0
for i in user1:
    if i.isupper():
        uppcount += 1
    if i.islower():
        lowercount += 1
    if i.isdigit():
        digit += 1
if len(user1) >= 8 and uppcount >= 1 and lowercount >= 1 and digit >= 1:
    print("It is a strong password")
else:
    print("It is not a strong password")