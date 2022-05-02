
# a = input("please enter a:")
# b = input("please enter b:") 

# if a > b:
#     print("a is greater then b")
# elif a == b:
#     print("a and b are equal")
# else:
#     print("b is greater then a")

for x in range(5, 20, 2):
    print(x)
for i in range(10):
    print(i)
else:
    print("finished")

str = "saurabh"
for x in reversed(str):
    print(x)
# for j in enumerate(str):
#     print(j)
# for x in enumerate(reversed(str)):
#     print(x)

# y = str[::-1]
# print(y)

def my_attribute(a, b, c):
    print(a + " "+ b + " "+ c)
    print("This is my attribute")

def my_calling():
    my_attribute("nag", "saurabh", "mathur")
    print("calling other function")
my_calling()
