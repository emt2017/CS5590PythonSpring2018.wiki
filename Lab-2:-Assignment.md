# Lab 2: Assignment
<p>**Q.1** Consider a shop UMKC with dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by user.</p>
<br>
Screenshots:

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img1.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img2.png)
<br>

Code link: [Python Question 1 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/PythonLab2/Question1.py)
<br>
<b>Code that was run:</b>
``` '''
Consider a shop UMKC with dictionary of all book items with their prices.
Write a program to find the books from the dictionary in the range given by user.
Sample Input: {“python”:50,”web”:3   0,”c”:20,”java”:40}
For range 30 to 40
Sample Output: You can purchase books (web, java)
'''


def bookPriceRng(dictionary, low, high):
    #initialize student ranged value list
    studentPref = []
    #for loop to search through the dictionary given
    for key in dictionary:
        #if cost is more than or less than low and high then store book in student preferences
        if(dictionary[key]>=low and dictionary[key]<=high):
            studentPref.append(key)
    #print the keys the student wants
    print(studentPref)



UMKCLibrary = {"python": 50, "web": 30, "c": 20, "java": 40}

bookPriceRng(UMKCLibrary, 30, 40) 

```

***


<p>**Q.2** With any given number n,  In any mobile , there is contact list. Create a list of contacts and then prompt the user to do the following:</p>
<ol>
<li>a)	Display contact by name</li>
<li>b)	Display contact by number</li>
<li>c)	Edit contact by name</li>
<li>d)	Exit</li>
</ol>
<br>
Screenshots:

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img3.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img4.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img5.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img6.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img7.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img8.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img9.PNG)
<br>

Code link: [Python Question 2 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/PythonLab2/Question2.py)
<br>
<b>Code that was run:</b>

```
'''
With any given number n,  In any mobile , there is contact list.
Create a list of contacts and then prompt the user to do the following:
 a)Display contact by name
 b)Display contact by number
 c)Edit contact by name
 d)Exit
 Based on the above scenario, write a single program to perform the above the operations.
 Each time an operation is performed on the list, the contact list should be displayed
 Sample input:
 Contact_list=[{“name”:”Rashmi”,”number”:”8797989821”,”email”:”rr@gmail.com”},{ “name”:”Saria”,”number”:”9897989821”,”email”:”ss@gmail.com”}]
 Suppose user select to edit contact “Rashmi”Edit the number to 999999999 as given by user
 Sample output:
 Contact_list=[{“name”:”Rashmi”,”number   ”:”9999999999”,”email  ”:”rr@gmail.com”},{ “name”:”Saria”,”number   ”:”9897989821”,”email  ”:”ss@gmail.com”
'''
import string


def displayByName(name, Contact_List):
    display = []
    for i in Contact_List: #find index in contactlist where given name is
        if i["name"] == name:#if index is in contactlist append to the display
            display.append(i)
    if display != []: #check display isn't empty before printing it
        print(display)
        print('')
    else: #else if display is empty warn user could not find books
        print('Sorry, that name is not in the books')

def displayByNumber(number, Contact_List):
    display = []
    for i in Contact_List:#find index in contactlist where given number is
        if i["number"] == number:#if index is in contactlist append to the display
            display.append(i)
    if display != []:#check display isn't empty before printing it
        print(display)
        print('')
    else:#else if display is empty warn user could not find books
        print('Sorry, that number is not in the books')

def editContactByName(name, Contact_List):
    customerInput = ''
    for i in Contact_List:
        if i["name"] == name:
            while customerInput != 'd':

                print('a)Edit name')
                print('b)Edit number')
                print('c)Edit email')
                print('d)Back to Main Menu')

                customerInput = input('Enter your option: ')
                if customerInput == 'a' or customerInput == 'b' or customerInput == 'c':
                    if customerInput == 'a':
                        editName = input('Please enter the new name: ').strip() #get new name and strip leading and tailing whitespace
                        i["name"] = editName

                    elif customerInput == 'b':
                        # get new number and strip leading and tailing whitespace, parenthesis, and dashes
                        editNumber = input('Please enter the new number: ').replace(" ","").replace("-","").replace("(","").replace(")","")
                        #check if all numbers
                        if editNumber.isdigit() and (len(editNumber) == 10 or len(editNumber) == 7):
                            i["number"] = editNumber
                        else:
                            print("Please enter a valid phone number")

                    elif customerInput == 'c':
                        editEmail = input('Please enter the new email: ').replace(" ","")
                        #check if @ and .
                        if '@' in editEmail and '.' in editEmail:
                            i["email"] = editEmail
                        else:
                            print("Please enter a valid email")

                elif customerInput != 'a' and customerInput != 'b' and customerInput != 'c' and customerInput != 'd':
                    print('Please enter a valid option')
                elif customerInput == 'd':
                    print('Main Menu')


#Variables
customerInput = ''
Contact_list = [{'name':'Rashmi','number':'8797989821','email':'rr@gmail.com'},{ 'name':'Saria','number':'9897989821','email':'ss@gmail.com'}]

while customerInput != 'd':

    print('a)Display contact by name')
    print('b)Display contact by number')
    print('c)Edit contact by name')
    print('d)Exit')

    customerInput = input('Enter your option: ')
    if customerInput == 'a' or customerInput == 'b' or customerInput == 'c':
        if customerInput == 'a':
            name = ''
            name = input('Please input a name to search: ')
            displayByName(name, Contact_list)

        elif customerInput =='b':
            number = ''
            number = input('Please input a number to search: ')
            displayByNumber(number, Contact_list)

        elif customerInput =='c':
            name = ''
            name = input('Please input a name to search: ')
            editContactByName(name, Contact_list)

    elif customerInput != 'a' and customerInput != 'b' and customerInput != 'c' and customerInput != 'd':
        print('Please enter a valid option')
    elif customerInput == 'd':
        print('The program will now exit')

```

***


<p>**Q.3** Write a python program to create any one of the following management systems. You can also:
pick one of your own. 
<br>
a. Library Management System (should have classes for Person, Student, Librarian, Book 
etc.) 

<b> Prerequisites: </b>
<br>
Your code should have atleast five classes. 
<br>
Your code should have _init_ constructor in all the classes 
<br>
Your code should show inheritance atleast once 
<br>
Your code should have one super call 
<br>
Use of self is required 
<br>
Use at least one private data member in your code. 
<br>
Use multiple Inheritance atleast once 
<br>
Create instances of all classes and show the relationship between them. 
<br>
Your submission code should point out where all these things are present.
<br>
</p>

Screenshots:

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img10.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img11.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img12.png)
<br>

Code link: [Python Question 3 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/PythonLab2/Question3.py)
<br>
<b>Code that was run:</b>

```
'''
Write a python program to create any one of the following management systems.
You can also pick one of your own.
a.Library Management System (should have classes for Person, Student, Librarian, Book etc.)
b.Airline Booking Reservation System (classes for Flight,Person,Employee,Passenger etc.)
c.Hotel Reservation System (classes for Room,Occupants,Employee etc.)
d.Student Enrollment System (classes for Student,System,Grades etc.)
e.Expense Tracker System (classes for Expense, Transaction Category etc.)
Prerequisites:
Your code should have at least five classes. xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Your code should have _init_ constructor in all the classes xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Your code should show inheritance at least once xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Your code should have one super call xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Use of self is required xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Use at least one private data member in your code. xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Use multiple Inheritance at least once xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Create instances of all classes and show the relationship between them.
Your submission code should point out where all these things are present.
'''

#I chose:
#  a.Library Management System

'''
Classes:
1.Library
2.Person
3.Book
4.Student
5.Employee 
6.Librarian
'''

#Class 1
class Library(object): #super class
    checkedOut = []
    books = []
    people = []
    def __init__(self, state, city, country, address, zip, libName): #init constructors uses self
        self.state = state
        self.city = city
        self.country = country
        self.address = address
        self.zip = zip
        self.libName = libName

#add, remove, print books in library
    def add_book(self, book):
        if book not in self.books:
            self.books.append(book)

    def remove_book(self, book):
        if book in self.books:
            self.books.remove(book)

    def print_books(self):
        for book in self.books:
            print(book.title)

#add, remove, print people/customers/employees... in library
    def add_person(self, person):
        if person not in self.people:
            self.people.append(person)

    def remove_person(self, person):
        if person in self.people:
            self.people.remove(person)

    def print_people(self):
        for person in self.people:
            print(person.firstName)

#check out, return books, and print books checked out
    def checkOut(self, book_title):
        if self.books != []:
            for i in range(0, len(self.books)):
                if(self.books[i].title == book_title and self.books[i].available != 0):
                    self.checkedOut.append(self.books[i])
                    self.books[i].available = self.books[i].available - 1
                    print('book checked out')
        else:
            print('There are no books')

    def return_book(self, book_title):
        if self.checkedOut != []:
            for i in range(0, len(self.checkedOut)-1):
                save = self.checkedOut[i].title
                if type(save) == type(book_title):
                    del self.checkedOut[i]
            print('book returned')
        else:
            print('No books checked Out')

        for i in range(0, len(self.books)):
            if (self.books[i].title == book_title):
                self.books[i].available = self.books[i].available + 1

    def print_checkedOut(self):
        for chkt in self.checkedOut:
            print(chkt.title)
#Class 2
class Person(Library):
    def __init__(self, firstName, lastName, bookCheckedOut, fine, state, city, country, address, zip, libName): #init constructors uses self
        super().__init__(state, city, country, address, zip, libName)
        self.firstName = firstName
        self.lastName = lastName
        self.booksCheckedOut = bookCheckedOut
        self.fine = fine


#Class 3
class Book():
    def __init__(self, title, author, datePublished, dateCheckedOut, dateReturn, waitList, cost, topic, available): #init constructors uses self
        self.title = title
        self.author = author
        self.datePublished = datePublished
        self.dateCheckedOut = dateCheckedOut
        self.dateReturn = dateReturn
        self.waitList = waitList
        self.cost = cost
        self.topic = topic
        self.available = available

    def book_title(self):
        return self.title

#Class 4
class Student(Person): #inheritance
    def __init__(self, studentID, studentSchool, degreeProgram, firstName, lastName, bookCheckedOut, fine,state, city, country, address, zip, libName): #init constructors uses self
        super().__init__(firstName, lastName, bookCheckedOut, fine, state, city, country, address, zip, libName) #super class
        self.__studentID = studentID #private data member
        self.studentSchool = studentSchool
        self.degreeProgram = degreeProgram
#Class 5
class employee:
    def __init__(self, employeeID, position): #init constructors
        self.__employeeID = employeeID #private data member
        self.position = position

#Class 6
class Librarian(Person, employee): #multiple inheritance
    def __init__(self, employeeID, position,firstName, lastName, bookCheckedOut, fine, state, city, country, address, zip, libName): #init constructors uses self
        employee.__init__(self, employeeID, position)
        Person.__init__(self, firstName, lastName, bookCheckedOut, fine, state, city, country, address, zip, libName) #super class
        self.pay = 30000

#Create instances of all classes and show the relationship between them.
#Library Class - create the Library
#Library is the super class for Person
Library = Library('Missouri', 'Kansas City', 'USA', '11111 imaginary street', 111111, 'The Library')

#Book Class - create a book object
Book1 = Book('The Art of War', 'Sun Zu', '1/1/1700', '2/15/2018', '2/16/2018', 1, 10, 'Strategy', 4)
Book2 = Book('Of Mice and Men', 'Sun Zu', '1/1/1700', '2/15/2018', '2/16/2018', 1, 10, 'Strategy', 1)
Book3 = Book('How to be a student', 'Sun Zu', '1/1/1700', '2/15/2018', '2/16/2018', 1, 10, 'Strategy',0)

#Stock Library with books, one of the books has an available value of 0 therefore it cannot be checked out
Library.add_book(Book1)
Library.add_book(Book2)
Library.add_book(Book3)

#Print book available in the library
Library.print_books()
print('----------------------------------------------------------')

#Person Class & Employee class used for student and librarian to inherit from
# where Librarian(Person, Employee) - multiple inheritance
#  and Student(Person) - inheritance
'''Create Student'''
Student1 = Student(111111, 'UMKC', 'ECE', 'test', 'student', 'The Art of War', 0,'Missouri', 'Kansas City', 'USA', '11111 imaginary street', 111111, 'The Library')
#The student can checkout and return books because it inherits Persons attributes, which is connected to the super class Library
print('-------------------------Student------------------------------')
Student1.checkOut('The Art of War')
Student1.return_book('The Art of War')
print('-------------------------------------------------------')

'''Create Librarian'''
librian1 = Librarian(123, 'shelf', 'test', 'employee', 'NA', 0,'Missouri', 'Kansas City', 'USA', '11111 imaginary street', 111111, 'The Library')
#The Librarian can checkout and return books because it inherits Persons attributes, which is connected to the super class Library
#The Librarian also inherits the employee id and position from the employee class
print('------------------------Librarian-------------------------------')
librian1.checkOut('The Art of War')
librian1.checkOut('How to be a student') #book has an available value of 0 therefore it cannot be checked out
librian1.return_book('The Art of War')
print('-------------------------------------------------------')

#This line shows that the employeeID is private because we cannot access it (uncomment to see)


#This line shows that the librarian also inherits from employee
print('Librarian Position: ',librian1.position)

#This is here because it says to make instances of all classes
employee1 = employee(123, 'manager')
person = Person('firstName', 'lastName', 'bookCheckedOut', 0, 'Missouri', 'Kansas City', 'USA', '11111 imaginary street', 111111, 'The Library')
print("this should give error because it is private")
print(librian1.employeeID)

```

***


<p>**Q.4** Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list.</p>
<br>
Screenshots:

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img13.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img14.png)
<br>
![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/Lab2PythonPictures/img15.png)
<br>

Code link: [Python Question 4 Code](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/PythonLab2/Question4.py)
<br>
<b>Code that was run:</b>

```
'''
Using Numpy create random vector of size 15 having only Integers in the range 0 -20.
Write a program to find the most frequent item/value in the vector list.
Sample input:
[1,2,16,14,6,5,9,9,20,19,18]
Sample output:
Most frequent item in the list is 9
'''
import numpy as np

#set up variable
highestFreq = {"number": set(), "Freq": 0} #use set so no duplicates

randomVector = list(np.random.randint(1,20, size=15)) #Create random vector of size 15 between 1 and 20

for i in randomVector: #iterate through randomVector
    if randomVector.count(i)>highestFreq["Freq"]: #if count is higher than highest freq
        highestFreq["number"] = set() #initialize set or empty old set
        highestFreq["Freq"] = randomVector.count(i)#put in freqency
        highestFreq["number"].add(i) #put in new number
    elif randomVector.count(i) == highestFreq["Freq"]:
        highestFreq["number"].add(i) # if number has same frequency as previous then add it

#code to make a sentence when printing multiple variables of same freqency
hiFreqList = list(highestFreq["number"])
wordString = ''

for i in range(0,len(hiFreqList)): ## iterate through hiFreqList
    if i != len(hiFreqList)-1 and len(hiFreqList) != 1: ##if not at the end add number to string
        wordString = wordString + str(hiFreqList[i]) + ', '
    elif i == len(hiFreqList)-1 and len(hiFreqList) != 1: #if at the end then print string with and
        wordString = wordString + 'and ' + str(hiFreqList[i])
    elif len(hiFreqList) == 1: # if only one highest frequency number then just print
        wordString = str(hiFreqList[i])

print('Most frequent item in the list is', wordString)

```
