# Welcome to the CS5590PythonSpring2018 wiki!

<p>**Q.1** For any web application login, the user password needto be validated against database rules. For My UMKC web application following are the criteria for valid password:</p>
<ol>
<li>The password length should be in range 6-16 characters</li>
<li>Should have atleast one number</li>
<li>Should have atleast  one special character in [$@!*]</li>
<li>Should have atleast  one lowercase and atleast  one uppercase characterUse loops to write a python program for the above scenario.</li>
</ol>
<br>
Screenshots:

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Capture1Q1.PNG)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q1-1.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q1-2.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q1-3.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q1-4.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q1-5.png)

Code link: [Python Question 1 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1Python/Question1)

<b>Code that was run:</b>
``` '''Import Libraries'''
import string
import sys

'''Functions'''
#a) function to find length of characters (you can use the built in function len)
# len(string)
#b) function to find the number of integers in a string
def numInt(string):#define function
    count = 0 #initialize count
    for character in range(0, len(string)):
        if(string[character].isdigit()):
            count += 1
    return count

#c) function to find the number of special characters [$ @ ! *] in a string
def numSpecChar(string):#define function

    count = 0 #initialize count
    for character in range(0, len(string)):
        if(string[character] == '$'):
            count += 1
        if(string[character] == '@'):
            count += 1
        if(string[character] == '!'):
            count += 1
        if(string[character] == '*'):
            count += 1
    return count

#d1) function to find the number of uppercase characters in a string
def numUpper(string):#define function
    count = 0 #initialize count
    for character in range(0,len(string)):
        if(string[character].isupper):
            count += 1
    return count

#d2) function to find the number of lowercase characters in a string
def numLower(string):#define function
    count = 0 #initialize count
    for character in range(0,len(string)):
        if(string[character].islower):
            count += 1
    return count

#function to check for alien characters
#3 functions to check
#check 0-9
#check a-Z
#check $!@*

#check to see if character is between 0-9
def check09(character): #define function
    check = False #initialize check
    for i in string.digits:
        if character == i:
            check = True
    return check

#check to see if character is between a-Z
def checkaZ(character): #define function
    check = False #initialize check
    for i in string.ascii_letters:
        if character == i:
            check = True
    return check

#check to see if character is $!@*
def checkSpec(character): #define function
    check = False #initialize check
    if character == '$' or character == '!' or character == '@' or character == '*':
        check = True
    return check

#function to check for alien characters
def checkAlien(string): #define function
    check = 1 #initialize check
    for character in range(0,len(string)):
        if(
            not check09(string[character])
            and not checkaZ(string[character])
            and not checkSpec(string[character])
        ):
            check *= 0
    return check

'''Variables'''
#userPassword
userPassword = None

#check variable for while loop
passwordCheck = True

#stores prompt user for password
comparePassword = None

'''Choose a password program'''
#while conditions are not met continue loop
#prompt user for password
#if more than or equal to 6 or less than or equal to 16
#and number of integers is equal or more than 1
#and special character is equal equal to 1
#and more than or equal to one lowercase
#and more than or equal to one uppercase

#while conditions are not met continue loop
while passwordCheck:
    print("Password requirements: ")
    print("The password length should be in the range of 6-16 characters")
    print("Should have at least one number")
    print("Should have one special character in [$@!*]")
    print("Should have one lowercase and one uppercase character")
#prompt user for password
    userPassword = str(input('Input Desired password: '))
#if more than or equal to 6 and less than or equal to 16
    if(len(userPassword) >= 6 and len(userPassword) <= 16):
# and number of integers is equal or more than 1
        if(numInt(userPassword) >= 1 ):
# and special character is equal equal to 1
            if(numSpecChar(userPassword) >= 1):
# and more than or equal to one lowercase
                if(numLower(userPassword) >= 1):
# and more than or equal to one uppercase
                    if(numUpper(userPassword) >= 1):
# and no foreign/Alien characters are found
                        if(checkAlien(userPassword)):
                            passwordCheck = False
    if passwordCheck == True:
        print("Sorry you can't use that password")


'''Enter your password to access your account'''
#while password is not correct continue loop
#if password is equal equal to chosen password

passwordCheck = True
while passwordCheck:
    comparePassword = str(input('Login using your new password: '))
    if(comparePassword == userPassword):
        print("Congratulations, you've accessed your account!")
        passwordCheck = False
    else:
        print('Please try again') 
```

<hr>

<p>**Q.2** Write a Python function that accepts a sentence of words from user and display the following:</p>
<ol>
<li>Middle word</li>
<li>Longest word in the sentence</li>
<li>Reverse all the words in sentence</li>
</ol>

Screenshots:
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q2-1.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q2-2.png)
<br>
Code link: [Python Question 2 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1Python/Question2.py)

<b>Code that was run:</b>
```
'''Import Libraries'''
import string
import sys

'''Function'''
def midLongReverse(string):

#get/store string.split()
    stringArray = string.split()

#a) Middle word
#divide length of array in half
    arrayLength = len(stringArray)/2
#if integer display array[length/2]
    if arrayLength%1==0:
        print('The middle words in the sentence are: ', '[', stringArray[int(arrayLength)-1], '.',stringArray[int(arrayLength)], ']')
#else non integer is decimal then +- 0.5 display array.array
    else: print('The middle words in the sentence are: ','[',stringArray[int(arrayLength)],']')
#b) Longest word in the sentence
#iterate through array compare word.length
    longestWord = ''

    for i in range(0,len(stringArray)):
        if len(stringArray[i]) > len(longestWord):
            longestWord = stringArray[i]

    print('The longest word in the sentence is: ',longestWord)

#c) Reverse all the words in sentence
    reverseWords = string[::-1]
    reverseWords = reverseWords.split()[::-1]
    reverseName = ''
    for i in range(0,len(reverseWords)):
        reverseName = reverseName + reverseWords[i] + ' '
    print('Your sentence in reverse: ',reverseName)

midLongReverse('My name is Jacqueline fernandez Dsouza')
```

<hr>

<p>**Q.3** Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.</p>

Screenshots:
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q3-1.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q3-2.png)
<br>

Code link: [Python Question 3 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1Python/Question3.py)

<b>Code that was run:</b>
```
def tripletSums(numArray):
#for input compare all
    for i in range(0, len(numArray)-2):
#for input2 = input+1 compare all
        for j in range(i+1, len(numArray)-1):
#for input3 = input2+1 compare all
            for k in range(j+1, len(numArray)):
#add all numbers if = 0
                if numArray[i]+numArray[j]+numArray[k] == 0:
                    storeArray = [numArray[i],numArray[j],numArray[k]]
# print combination of numbers
                    print(storeArray)


numArray = [1, -7, 6, 2, -1, 2, 0, -2, 0]

tripletSums(numArray)
```

<hr>

<p>**Q.4** Consider the following scenario. You have a list of students who are attending class “Python” and another list of students who are attending class “Web Application”.</p>
<p>Find the list of students who are attending both the classes. Also find the list of students who are not common in both the classes. Print it.</p>

Screenshots:
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q4-1.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1PythonPictures/Q4-2.png)
<br>

Code link: [Python Question 4 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab1Python/Question4.py)

<b>Code that was run:</b>
```
def sepLists(list1, list2):
    bothClasses = []
    eitherOr = []
    for i in range(0,len(list1)):
        for j in range(0,len(list2)):
            if list1[i] == list2[j]:
                bothClasses.append(list1[i])
            else:
                if list1[i] not in eitherOr:
                    eitherOr.append(list1[i])
                if list2[j] not in eitherOr:
                    eitherOr.append(list2[j])

#remove students who are in both classes from eitherOr
    for i in range(0, len(bothClasses)):
                eitherOr.remove(bothClasses[i])
#Print lists
    print('Students in both classes:', bothClasses)
    print('Students in either Python or Web Application:', eitherOr)

Python = ['Mr.Pickles','Jeff','Jennifer','Brian']

Web_Application = ['Mr.Pickles','What','TestSubject','Brian','hehexd']

sepLists(Python, Web_Application)
```