## The use of the different calculators
This is created as a guide line to follow and how to use the different calculators. This is also good to use as a practice tool aswell. This wiki wiki will break down the code and provide the output it gives. 

### Simple_Addition_Calculator.py
The Simple addition Calculator is pretty much straith forward, the code is: 
```
x = 1
print ("\n")
print ("The Simple addition Calculator")
print ("")
x = int(input("Press 1 to calculate or 0 to exit "))
while (x > 0):
    num1 = int(input ("Enter your first number: "))
    num2 = int(input ("Enter your second number: "))
    print ("The total amout is:")
    print (num1 + num2)
    print ("")
```
What this calculator do is simply adding num1 + num2. as we can see in line 10 `print (num1 + num2)`. This code basically adds the input given, just like this "1+1=2"

### Simple_Division_Calculator.py
The simple division Calculator is the same code as the one above with a little twist, the code is: 
```
x = 1
print ("\n")
print ("The Simple division Calculator")
print ("")
x = int(input("Press 1 to calculate or 0 to exit "))
while (x > 0):
    num1 = int(input ("Enter your first number: "))
    num2 = int(input ("Enter your second number: "))
    print ("The total amout is:")
    print (num1 / num2)
    print ("")
```
The only difference between them is in line 10 `print (num1 / num2)` here we see that we use "/" insted of "+". This calculator divide the input, just like this "6/2=3"

### Simple_Multiplication_Calculator.py
The simple multiplication calculator is the same code as the one above with a little twist, the coode is:
```
x = 1
print ("\n")
print ("The Simple multiplication Calculator")
print ("")
x = int(input("Press 1 to calculate or 0 to exit "))
while (x > 0):
    num1 = int(input ("Enter your first number: "))
    num2 = int(input ("Enter your second number: "))
    print ("The total amout is:")
    print (num1 * num2)
    print ("")
```
The only difference between them is in line 10 `print (num1 * num2)` here we see that we use * insted of **/**. This calculator multiply the input, just like this "6*2=12"

### Simple_Subtraction_Calculator.py
The simple multiplication calculator is the same code as the one above with a little twist, the coode is:
```
x = 1
print ("\n")
print ("The Simple subtraction Calculator")
print ("")
x = int(input("Press 1 to calculate or 0 to exit "))
while (x > 0):
    num1 = int(input ("Enter your first number: "))
    num2 = int(input ("Enter your second number: "))
    print ("The total amout is:")
    print (num1 - num2)
    print ("")
```
The only difference between them is in line 10 `print (num1 - num2)` here we see that we use "-" insted of "*". This calculator subtract the input, just like this "6-2=4"

## Multi_Calulator.py
The multi Calculator is where we need to use `def` to structurize the code more: 
```
x = 1
print ("\n")
print ("The Simple Subtract, add, multiply and divide Calculator")
print ("")
x = int(input("Press 1 to calculate or 0 to exit "))
print ("")
while (x > 0):

    def subtract(x, y):
       return x - y

    def add(x, y):
       return x + y

    def multiply(x, y):
       return x * y

    def divide(x, y):
       return x / y

    print("")
    print("Select operation.")
    print("1.Add")
    print("2.Subtract")
    print("3.Multiply")
    print("4.Divide")

    choice = input("Enter choice(1/2/3/4):")

    num1 = int(input("Enter first number: "))
    num2 = int(input("Enter second number: "))

    if choice == '1':
       print(num1,"+",num2,"=", add(num1,num2))

    elif choice == '2':
       print(num1,"-",num2,"=", subtract(num1,num2))

    elif choice == '3':
       print(num1,"*",num2,"=", multiply(num1,num2))

    elif choice == '4':
       print(num1,"/",num2,"=", divide(num1,num2))
    else:
       print("Invalid input")
```
We first define the different inputs `def subtract(x, y):` where we only change the retun value with `return x * y` or `return x / y` based upon what we chose in the begining. Afther that we chose what numbers we want to use, and since we allready have chosen the output we want it is defined by `elif choice == '2':` witch then `print(num1,"-",num2,"=", subtract(num1,num2))`

## Subnet_Calculator.py
This is created as a tool for network operations, it will ask for how many hosts you need and provide you with the subnet mask, how many addresses and how many hosts, the code is: 
```
x = 1
print("")
x = int(input("Press 1 to calculate a new subnett or 0 to exit "))
while (x > 0):
    print ("")
    Subnet = int(input ("How many host do you need in your network: "))
    print ("")
    if Subnet <=2 :
        print ("You can use a /30 network that has 4 addresses and 1 host - network mask is 255.255.255.252")
    elif Subnet <=6:
        print ("You can use a /29 network that has 8 addresses and 6 hosts - network mask is 255.255.255.248")
    elif Subnet <=14:
        print ("You can use a /28 network that has 16 addresses and 14 hosts - network mask is 255.255.255.240")
    elif Subnet <=30:
        print ("You can use a /27 network that has 32 addresses and 30 hosts - network mask is 255.255.255.224")
    elif Subnet <=62:
        print ("You can use a /26 network that has 64 addresses and 62 hosts - network mask is 255.255.255.192")
    elif Subnet <=126:
        print ("You can use a /25 network that has 128 addresses and 126 hosts - network mask is 255.255.255.128")
    elif Subnet <=254:
        print ("You can use a /24 network that has 256 addresses and 254 hosts - network mask is 255.255.255.0")
    elif Subnet <=510:
        print ("You can use a /23 network that has 512 addresses and 510 hosts - network mask is 255.255.254.0")
    elif Subnet <=1022:
        print ("You can use a /22 network that has 1024 addresses and 1022 hosts - network mask is 255.255.252.0")
    elif Subnet <=2046:
        print ("You can use a /21 network that has 2048 addresses and 2046 hosts - network mask is 255.255.248.0")
    elif Subnet <=4094:
        print ("You can use a /20 network that has 4096 addresses and 4094 hosts - network mask is 255.255.240.0")
    elif Subnet <=8190:
        print ("You can use a /19 network that has 8192 addresses and 8190 hosts - network mask is 255.255.224.0")
    elif Subnet <=16382:
        print ("You can use a /18 network that has 16384 addresses and 16382 hosts - network mask is 255.255.192.0")
    elif Subnet <=32766:
        print ("You can use a /17 network that has 32768 addresses and 32768 hosts - network mask is 255.255.192.0")
    elif Subnet >=32766:
        print ("Stop lying, you dont need such a big subnet :) ") 
```
Here we use the code `<=2` this is an argument stating that if the input is under 2 it will print `print ("You can use a /30 network that has 4 addresses and 1 host - network mask is 255.255.255.252")`. The rest of the code is based upon arguments. 

## Hexadecimal_Calculator.py
This calculator convert hexadecimal to decimals, by using `hex(16)` witch is implemeted in python 2,5+ is an easy code: 
```
x = 1
print ("\n")
print ("The Simple addition Calculator")
print ("")
x = int(input("Press 1 to calculate or 0 to exit "))
while (x > 0):
    hex = input ("Enter any number in Hexadecimal form: ")
    if hex == 'x':
        exit()
    else:
        dec = int(hex, 16);
        print (hex, "in Decimal = ", str(dec));
```
As we see we use `dec = int(hex, 16);`, this is implemented in python 2,5+ and basicaly convert hex to decimals. 