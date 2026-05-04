# Power-of-Three
n = int(input("Enter any integer: "))
if n <= 0:
    print("False")
elif n == 1:
    print("True")
else:
    i = 0
    while 3**i <= n:
        if n == 3**i:
            print("True")
            break
        i += 1
    else:
        print("False")
