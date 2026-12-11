# Module 01: Java Fundamentals for DSA

**Language:** Java 21  
**Level:** Beginner  
**Objective:** Build a strong Java foundation before learning Data Structures and Algorithms.

---

## 1. Introduction to DSA

### What is DSA?

DSA stands for Data Structures and Algorithms.

- **Data Structure:** A way of organizing and storing data so that it can be accessed and modified efficiently.
- **Algorithm:** A step-by-step procedure used to solve a particular computational problem.

### Why Learn DSA?

- Improves logical and analytical thinking.
- Develops problem-solving skills.
- Helps write efficient programs.
- Forms the foundation of software development.
- Essential for technical interviews and coding assessments.

### Types of Data Structures

| Category | Examples |
|---|---|
| Linear | Array, Linked List, Stack, Queue |
| Non-Linear | Tree, Graph |
| Hash-Based | HashMap, HashSet |

### Types of Algorithms

1. Searching Algorithms
2. Sorting Algorithms
3. Recursion
4. Greedy Algorithms
5. Backtracking
6. Dynamic Programming
7. Graph Algorithms

---

## 2. Java Revision

Java is a high-level, object-oriented programming language. It is widely used for application development and problem-solving.

### 2.1 Basic Java Program

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, DSA!");
    }
}
```

**Explanation:**

- `class Main`: Defines a class.
- `main()`: Entry point of the Java application.
- `System.out.println()`: Prints output.

### 2.2 Variables and Data Types

A variable is a named storage location used to hold data.

| Data Type | Example | Description |
|---|---|---|
| int | 100 | Integer |
| long | 100000L | Large integer |
| float | 10.5f | Decimal |
| double | 10.55 | Double precision |
| char | 'A' | Single character |
| boolean | true | True or false |
| String | "Java" | Text |

```java
public class Main {
    public static void main(String[] args) {
        int age = 21;
        double marks = 85.5;
        char grade = 'A';
        boolean passed = true;
        String language = "Java";

        System.out.println(age);
        System.out.println(marks);
        System.out.println(grade);
        System.out.println(passed);
        System.out.println(language);
    }
}
```

### 2.3 Operators

| Category | Operators |
|---|---|
| Arithmetic | +, -, *, /, % |
| Relational | ==, !=, >, <, >=, <= |
| Logical | &&, \|\|, ! |
| Assignment | =, +=, -=, *= |
| Unary | ++, -- |

```java
int a = 10;
int b = 3;

System.out.println(a + b); // 13
System.out.println(a % b); // 1
System.out.println(a > b); // true
```

### 2.4 Conditional Statements

Conditional statements execute code depending on whether a condition is true or false.

```java
int number = 10;

if (number > 0) {
    System.out.println("Positive");
} else if (number < 0) {
    System.out.println("Negative");
} else {
    System.out.println("Zero");
}
```

### 2.5 Loops

Loops execute a block of code repeatedly.

**For Loop**

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

**While Loop**

```java
int i = 1;

while (i <= 5) {
    System.out.println(i);
    i++;
}
```

**Do-While Loop**

```java
int i = 1;

do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

---

## 3. Arrays Basics

### What is an Array?

An array is a fixed-length data structure that stores multiple elements of the same data type.

### 3.1 Declaration and Initialization

```java
int[] arr = new int[5];

int[] numbers = {10, 20, 30, 40, 50};
```

### 3.2 Accessing Elements

```java
int[] arr = {10, 20, 30, 40, 50};

System.out.println(arr[0]); // 10
System.out.println(arr[2]); // 30
```

**Important:** Array indexing starts from zero.

### 3.3 Array Traversal

```java
int[] arr = {10, 20, 30, 40, 50};

for (int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

### 3.4 Enhanced For Loop

```java
for (int element : arr) {
    System.out.println(element);
}
```

### 3.5 Finding Maximum Element

```java
public class Main {
    public static void main(String[] args) {
        int[] arr = {12, 45, 7, 89, 23};

        int max = arr[0];

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }

        System.out.println("Maximum: " + max);
    }
}
```

**Output:** `Maximum: 89`

### 3.6 Finding Minimum Element

```java
int[] arr = {12, 45, 7, 89, 23};

int min = arr[0];

for (int i = 1; i < arr.length; i++) {
    if (arr[i] < min) {
        min = arr[i];
    }
}

System.out.println("Minimum: " + min);
```

### 3.7 Two-Dimensional Arrays

A two-dimensional array stores elements in rows and columns.

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        System.out.print(matrix[i][j] + " ");
    }
    System.out.println();
}
```

---

## 4. Methods and Recursion

### 4.1 What is a Method?

A method is a reusable block of code designed to perform a particular task.

```java
public static int add(int a, int b) {
    return a + b;
}

public static void main(String[] args) {
    int result = add(10, 20);
    System.out.println(result);
}
```

### Components of a Method

1. Access Modifier
2. Static or Instance Modifier
3. Return Type
4. Method Name
5. Parameters
6. Method Body

### 4.2 What is Recursion?

Recursion is a programming technique in which a method calls itself to solve smaller instances of a problem.

Two important components:

- **Base Case:** Stops recursion.
- **Recursive Case:** Calls the method again with a smaller or changed input.

### 4.3 Factorial Using Recursion

```java
public class Main {

    static int factorial(int n) {
        if (n == 0 || n == 1) {
            return 1;
        }

        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        System.out.println(factorial(5));
    }
}
```

**Output:** `120`

### 4.4 Fibonacci Using Recursion

```java
static int fibonacci(int n) {
    if (n <= 1) {
        return n;
    }

    return fibonacci(n - 1) + fibonacci(n - 2);
}
```

**Note:** This simple recursive implementation has exponential time complexity, approximately O(2^n).

---

## 5. OOP Concepts for DSA

Object-Oriented Programming organizes code using classes and objects.

### 5.1 Class and Object

```java
class Student {
    String name;
    int age;

    void display() {
        System.out.println(name + " " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();

        s1.name = "Rahul";
        s1.age = 21;

        s1.display();
    }
}
```

### 5.2 Constructor

A constructor initializes an object when it is created.

```java
class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}
```

### 5.3 Four Pillars of OOP

| Concept | Explanation |
|---|---|
| Encapsulation | Bundling data and methods together |
| Inheritance | Acquiring properties of another class |
| Polymorphism | One interface, multiple implementations |
| Abstraction | Hiding implementation details |

### Why OOP Matters in DSA

- Implementing Linked Lists using Node classes.
- Creating TreeNode classes for trees.
- Representing graphs using objects.
- Organizing reusable data structures.

---

## 6. Interview Questions

1. What is the difference between a data structure and an algorithm?
2. Why is Java platform independent?
3. What is the difference between `==` and `.equals()`?
4. What is the difference between primitive and non-primitive data types?
5. Why does array indexing start at zero?
6. What is the difference between an array and an ArrayList?
7. What is recursion?
8. Why is a base case necessary?
9. What is method overloading?
10. Explain the four pillars of OOP.

---

## 7. Practice Exercises

- [ ] Print numbers from 1 to 100.
- [ ] Check whether a number is even or odd.
- [ ] Find the factorial of a number.
- [ ] Check whether a number is prime.
- [ ] Reverse an integer.
- [ ] Find the maximum and minimum in an array.
- [ ] Calculate the sum of array elements.
- [ ] Reverse an array.
- [ ] Find an element using array traversal.
- [ ] Generate Fibonacci numbers using recursion.

---

**Next Module:** Module 02 - Problem-Solving Fundamentals.
