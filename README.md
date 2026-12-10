# **Module 5 – Python OOP: Constructors and Inheritance**

Based on your GitHub Module 5 repository, here are all five programs with **Aim, Explanation, Algorithm, Python Program and Output** in a simple format suitable for understanding and practical exams.

## **1. Constructors – Welcome Message with Student Name**

### **Aim**

To write a Python program using a non-parameterized constructor to display a welcome message with the student's name.

### **Explanation**

- A constructor is a special method used to initialize an object.
- In Python, the constructor is defined using `__init__()`.
- A non-parameterized constructor does not receive any arguments other than `self`.
- It is automatically called when an object is created.

### **Algorithm**

1. Get the student's name from the user.
2. Create a class named `Student`.
3. Define a non-parameterized constructor.
4. Store the student name in an instance variable.
5. Define a method `show()` to display the welcome message.
6. Create an object and call the method.

### **Python Program**

```
class Student:    def __init__(self):        self.a = input("Enter student name: ")    def show(self):        print("This is non-parameterized constructor")        print("Welcome", self.a)s1 = Student()s1.show()
```

### **Output**

```
Enter student name: Bharath
This is non-parameterized constructor
Welcome Bharath
```

## **2. Destructor in Python**

### **Aim**

To write a Python program to demonstrate the destructor using the `__del__()` method.

### **Explanation**

- A destructor is a special method used when an object is being destroyed.
- In Python, it is defined using `__del__()`.
- It is called when an object is garbage-collected.
- The `del` keyword can be used to delete an object reference.

### **Algorithm**

1. Create a class named `Demo`.
2. Define a constructor `__init__()`.
3. Initialize the variable `status` as "Alive".
4. Define a destructor `__del__()`.
5. Print a message when the object is destroyed.
6. Create an object and delete it using `del`.

### **Python Program**

```
class Demo:    def __init__(self):        self.status = "Alive"        print(self.status)    def __del__(self):        print("Object is destroyed")d1 = Demo()del d1
```

### **Output**

```
Alive
Object is destroyed
```

## **3. Hierarchical Inheritance**

### **Aim**

To write a Python program to demonstrate hierarchical inheritance using Employee and Patient classes.

### **Explanation**

Hierarchical inheritance occurs when two or more child classes inherit from a single parent class.

Here:

- `Details` is the parent class.
- `Employee` is the first child class.
- `Patient` is the second child class.

Both child classes access the common properties of the parent class.

[Understanding Inheritance in Object-Oriented Programming | by J.Kaur | Medium](https://images.openai.com/static-rsc-4/fRWcH4147hHQKB_SUjWEMNyMc6zGO8KJGsZzhmEaDfyMY_zEo-jiVRFRAx_DMZOG-XF_PdacMQ9xELiSp7NKfj0CCpYbl9mvjHJHilYKe0OMFR5U8QPIBCJ20gbg8t0S0nE30-B2ZRnrDcqYu41lb3-GxROEl5W7e-rEUqO3NqM?purpose=inline)

### **Algorithm**

1. Create a parent class named `Details`.
2. Define common attributes such as name and age.
3. Create an `Employee` class inheriting from `Details`.
4. Create a `Patient` class inheriting from `Details`.
5. Get employee and patient details.
6. Display the details using respective methods.

### **Python Program**

```
class Details:    def __init__(self, name, age):        self.name = name        self.age = ageclass Employee(Details):    def __init__(self, name, age, employee_id, department):        super().__init__(name, age)        self.employee_id = employee_id        self.department = department    def getEmployeeDetails(self):        print("Employee Details")        print("Name:", self.name)        print("Age:", self.age)        print("Employee ID:", self.employee_id)        print("Department:", self.department)class Patient(Details):    def __init__(self, name, age, patient_id, disease):        super().__init__(name, age)        self.patient_id = patient_id        self.disease = disease
```

### **Output**

```
Employee Details
Name: Arun
Age: 25
Employee ID: 101
Department: IT

Patient Details
Name: Kumar
Age: 40
Patient ID: 201
Disease: Fever
```

## **4. Multilevel Inheritance**

### **Aim**

To write a Python program to demonstrate multilevel inheritance using Person, Child and Grandchild classes.

### **Explanation**

Multilevel inheritance occurs when one class inherits from another child class, forming a chain of inheritance.

Here:

- `Person` is the parent class.
- `Child` inherits from `Person`.
- `Grandchild` inherits from `Child`.

The Grandchild class can access the properties of both Person and Child.

[Multilevel Inheritance In C++ | Syntax, Uses & More (+Codes) // Unstop](https://images.openai.com/static-rsc-4/cuVQDCCuzsQw23jZX7ZrNhA3nEr2oWM4CWadfTkzgmHeujJCmS3QgRQwk3EWszNxHg1gnF742bHZogRkN9ft8zmcgRKBZEBRGLIzMOI4SSMY14zGG4ALquXjDWB9zrxR9sWFYbk8LbaE1iw6kFQ4JF7LfOwpRMp71XNkXqNxk7w?purpose=inline)

### **Algorithm**

1. Create a parent class `Person`.
2. Initialize the name using a constructor.
3. Create a child class `Child` inheriting from Person.
4. Initialize the age using `super()`.
5. Create a Grandchild class inheriting from Child.
6. Initialize the location.
7. Display name, age and location.

### **Python Program**

```
class Person:    def __init__(self, name):        self.name = name    def getName(self):        return self.nameclass Child(Person):    def __init__(self, name, age):        super().__init__(name)        self.age = age    def getAge(self):        return self.ageclass Grandchild(Child):    def __init__(self, name, age, location):        super().__init__(name, age)        self.location = location    def getLocation(self):        return self.locationname = input("Enter name: ")age = int(input("Enter age: "))location = input("Enter location: ")g1 = Grandchild(name, age, location)print("Name:", g1.getName())
```

### **Output**

```
Enter name: Bharath
Enter age: 19
Enter location: Chennai
Name: Bharath
Age: 19
Location: Chennai
```

## **5. Multiple Inheritance – Arithmetic Operations**

### **Aim**

To write a Python program to perform addition, subtraction and division using multiple inheritance.

### **Explanation**

Multiple inheritance occurs when one child class inherits from two or more parent classes.

Here:

- `Calculation1` performs addition.
- `Calculation2` performs subtraction.
- `Derived` inherits from both parent classes and performs division.

[Understanding Python Classes, Objects, \_\_init\_\_, self, Inheritance, Polymorphism, Encapsulation, and Interfaces | by W Shamim | Medium](https://images.openai.com/static-rsc-4/7fD8V-T6aYdsMdEWFSjzYdW0sYPjbK5t6QocRsB1I2RzUpe0H0OugkpXUce7ZW39TSnAUe3Dw8FI_A6BN1nZIOxUHtlQ0c-j9NsObsSDObWgqgi7mwCn9fdnDO2wIAw2-rty9c8paiQ4dlTZxnBd-IpV-9kmK7sr1K2IkTW3CCc?purpose=inline)

### **Algorithm**

1. Create a class named `Calculation1`.
2. Define a method `Summation()` to perform addition.
3. Create another class named `Calculation2`.
4. Define a method `Subtraction()` to perform subtraction.
5. Create a class `Derived` inheriting from both classes.
6. Define a method `Division()`.
7. Get two numbers from the user.
8. Display addition, subtraction and division results.

### **Python Program**

```
class Calculation1:    def Summation(self, a, b):        print("Addition:", a + b)class Calculation2:    def Subtraction(self, a, b):        print("Subtraction:", a - b)class Derived(Calculation1, Calculation2):    def Division(self, a, b):        print("Division:", a / b)a = int(input("Enter first number: "))b = int(input("Enter second number: "))obj = Derived()obj.Summation(a, b)obj.Subtraction(a, b)obj.Division(a, b)
```

### **Output**

```
Enter first number: 20
Enter second number: 10
Addition: 30
Subtraction: 10
Division: 2.0
```

## **Important differences for exams**

| Concept                  | Meaning                        | Example      |
| ------------------------ | ------------------------------ | ------------ |
| Constructor              | Initializes an object          | `__init__()` |
| Destructor               | Called during object cleanup   | `__del__()`  |
| Single inheritance       | One parent and one child       | A → B        |
| Hierarchical inheritance | One parent, multiple children  | A → B, C     |
| Multilevel inheritance   | Inheritance in multiple levels | A → B → C    |
| Multiple inheritance     | One child, multiple parents    | A, B → C     |

## **Important Python keywords**

| Keyword      | Purpose                                      |
| ------------ | -------------------------------------------- |
| `self`       | Refers to the current object                 |
| `__init__()` | Constructor                                  |
| `__del__()`  | Destructor                                   |
| `super()`    | Calls the parent class constructor or method |
| `class`      | Creates a class                              |
| `del`        | Deletes an object reference                  |

**Exam tip:** Pay special attention to `__init__()`, `super()` and the difference between hierarchical, multilevel and multiple inheritance. These are important concepts in Python OOP.

**Source:** Your [Module 5 GitHub repository](https://github.com/yeshwanth0526-design/Module-5?utm_source=chatgpt.com).
