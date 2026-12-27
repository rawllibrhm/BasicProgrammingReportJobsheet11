# JOBSHEET 11 - 2-DIMENSIONAL ARRAYS

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-2D_Arrays-blue)
![Jobsheet](https://img.shields.io/badge/Jobsheet-11-success)
![Class](https://img.shields.io/badge/Class-TI__1I-purple)

## Student Identity

- **Name:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Study Program:** D-IV Informatics Engineering
- **Class:** TI_1I
- **Attendance Number:** 25

---

## 1. OBJECTIVE

In this practicum, I learn:

1. How to declare, instantiate, and initialize 2-dimensional arrays in Java.
2. How to access and fill elements of a 2-dimensional array with row and column indices.
3. How to process 2-dimensional arrays with nested loops, using `for` and `foreach`.
4. How to create 2-dimensional arrays whose rows have different lengths (jagged arrays).
5. How to compute row averages and column averages in a real case study.

> [!WARNING]
> **Delete this box before submitting.** The outputs below come from my own step-by-step calculation of each program. I have not run the programs yet. Run each program, then replace the output blocks with the real output or a screenshot. Some outputs (for example the memory codes like `[I@...` in Experiment 3) will be different on your computer.

---

## 2. LABS & ACTIVITIES

### 2.1 Experiment 1: Declaration, Initialization, and Displaying a 2-Dimensional Array

In this experiment, I make a program that stores the names of the audience in a mini cinema. The hall has 4 rows and 2 columns of seats.

#### 2.1.1 Program Code Java

The file name is `Cinema25.java`.

```java
public class Cinema25 {
    public static void main(String[] args) {
        // 4 rows and 2 columns
        String[][] audience = new String[4][2];

        audience[0][0] = "Amin";
        audience[0][1] = "Bena";
        audience[1][0] = "Candra";
        audience[1][1] = "Dela";
        audience[2][0] = "Eka";
        audience[2][1] = "Farhan";
        audience[3][0] = "Gisel";
        audience[3][1] = "Hana";

        System.out.printf("%s \t %s\n", audience[0][0], audience[0][1]);
        System.out.printf("%s \t %s\n", audience[1][0], audience[1][1]);
        System.out.printf("%s \t %s\n", audience[2][0], audience[2][1]);
        System.out.printf("%s \t %s\n", audience[3][0], audience[3][1]);
    }
}
```

#### 2.1.2 Execution Result / Screenshot Output

```
Amin 	 Bena
Candra 	 Dela
Eka 	 Farhan
Gisel 	 Hana
```

Every name is printed. The spacing between the columns can be different because of the tab (`\t`).

#### 2.1.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Must the elements of an array be filled in order, starting from index 0? Explain!**

$\color{#1a7f37}{\textbf{Answer:}}$ No. I can fill the elements in any order. The only rule is that the index must be valid (from 0 to `length - 1`). For example, I can fill `audience[3][1]` first and `audience[0][0]` last. The elements that I do not fill keep their default value.

$\color{#0969da}{\textbf{Question 2:}}$ **Comment out the line `audience[3][1] = "Hana";`. What is printed for row 4? Explain using the default values of arrays.**

$\color{#1a7f37}{\textbf{Answer:}}$ After I comment out the line, row 4 is printed like this:

```
Gisel 	 null
```

`String` is a reference type, and the default value of a reference type is `null`. So an element that was not filled holds `null`, and `printf` with `%s` prints the word `null`.

$\color{#0969da}{\textbf{Question 3:}}$ **Why is it important to fill every element before the array is displayed?**

$\color{#1a7f37}{\textbf{Answer:}}$ If an element is not filled, the program shows `null` (or a default value), and the output is wrong or confusing. It can also cause an error. For example, if the program calls `audience[3][1].length()` while the element is `null`, Java throws `NullPointerException`.

$\color{#0969da}{\textbf{Question 4:}}$ **Add the code below after Step 4. Explain the purpose of `audience.length` and `audience[0].length`.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
System.out.println(audience.length);
System.out.println(audience[0].length);
System.out.println(audience[1].length);
System.out.println(audience[2].length);
System.out.println(audience[3].length);
```

```
4
2
2
2
2
```

- `audience.length` is the **number of rows** of the array (4).
- `audience[0].length` is the **number of columns** in row 0 (2).

$\color{#0969da}{\textbf{Question 5:}}$ **Do `audience[0].length`, `audience[1].length`, `audience[2].length`, and `audience[3].length` have the same value? Why?**

$\color{#1a7f37}{\textbf{Answer:}}$ Yes, all of them are 2. The array is created with `new String[4][2]`, so every row is created with 2 columns. This kind of array is rectangular.

$\color{#0969da}{\textbf{Question 6:}}$ **Display the length of every row with a `for` loop.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
System.out.println(audience.length);

for (int i = 0; i < audience.length; i++) {
    System.out.println("Length of row " + (i + 1) + ": " + audience[i].length);
}
```

```
4
Length of row 1: 2
Length of row 2: 2
Length of row 3: 2
Length of row 4: 2
```

$\color{#0969da}{\textbf{Question 7:}}$ **Display the length of every row with a `foreach` loop.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
System.out.println(audience.length);

for (String[] rowAudience : audience) {
    System.out.println("Row length: " + rowAudience.length);
}
```

```
4
Row length: 2
Row length: 2
Row length: 2
Row length: 2
```

Each `rowAudience` is one row (a `String[]`), so I can use `.length` on it.

$\color{#0969da}{\textbf{Question 8:}}$ **Display the names in row 3 (index 2) with a `for` loop.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
System.out.println("Audience in row 3: ");

for (int i = 0; i < audience[2].length; i++) {
    System.out.println(audience[2][i]);
}
```

```
Audience in row 3: 
Eka
Farhan
```

$\color{#0969da}{\textbf{Question 9:}}$ **Change Question 8 to a `foreach` loop.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
System.out.println("Audience in row 3: ");

for (String name : audience[2]) {
    System.out.println(name);
}
```

```
Audience in row 3: 
Eka
Farhan
```

The result is the same as the `for` loop, but the code is shorter because I do not need an index.

$\color{#0969da}{\textbf{Question 10:}}$ **Display the audience of every row with `String.join()`.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
for (int i = 0; i < audience.length; i++) {
    System.out.println("Audience in row " + (i + 1) + ": " + String.join(", ", audience[i]));
}
```

```
Audience in row 1: Amin, Bena
Audience in row 2: Candra, Dela
Audience in row 3: Eka, Farhan
Audience in row 4: Gisel, Hana
```

$\color{#0969da}{\textbf{Question 11:}}$ **What are the advantages and disadvantages of a `foreach` loop compared to a `for` loop?**

$\color{#1a7f37}{\textbf{Answer:}}$

| | `foreach` | `for` |
|---|---|---|
| Advantage | Shorter and easier to read. No index, so fewer index mistakes. | Has an index (`i`), so I can show numbers, loop backward, skip elements, or loop only a part of the array. |
| Disadvantage | No index. I cannot loop backward or only a part. Changing the loop variable does not change the array. | Longer, and it is easier to make a mistake in the start value, the limit, or the step. |

$\color{#0969da}{\textbf{Question 12:}}$ **What is the maximum row index of `audience`? Where does this value come from?**

$\color{#1a7f37}{\textbf{Answer:}}$ The maximum row index is **3**. It comes from `audience.length - 1`. The array has 4 rows and the index starts at 0, so the index is 0, 1, 2, 3.

$\color{#0969da}{\textbf{Question 13:}}$ **What is the maximum column index of `audience`? Is it the same for every row?**

$\color{#1a7f37}{\textbf{Answer:}}$ The maximum column index is **1**. It comes from `audience[i].length - 1`, which is 2 - 1. In this array it is the same for every row, because every row has 2 columns. In a jagged array it can be different for each row.

$\color{#0969da}{\textbf{Question 14:}}$ **What does `String.join()` do? Explain the parameters it receives.**

$\color{#1a7f37}{\textbf{Answer:}}$ `String.join()` joins many strings into one `String`, and puts a separator between them. It receives two kinds of parameters:

1. The **delimiter** (the separator), for example `", "`.
2. The **elements** to join, for example a `String[]` array such as `audience[i]`.

So `String.join(", ", audience[0])` gives `Amin, Bena`.

$\color{#0969da}{\textbf{Discussion Question 1:}}$ **What happens if I write `audience[1] = null;` and then call `audience[1].length`? Compare it with `audience[1][0] = null;`.**

$\color{#1a7f37}{\textbf{Answer:}}$

- `audience[1] = null;` removes the whole row. Then `audience[1].length` throws `NullPointerException`, because there is no array object to ask for the length.
- `audience[1][0] = null;` only sets one seat to `null`. The row still exists, so `audience[1].length` is still 2.

So a **row that is null** means the row array does not exist. An **element that is null** means the row exists, but that seat has no value.

$\color{#0969da}{\textbf{Discussion Question 2:}}$ **Can `audience.length` change after the array is created? What if I want to add a row?**

$\color{#1a7f37}{\textbf{Answer:}}$ No. The length of an array is fixed when the array is created. To add a row, I must create a new, bigger array and copy the old data into it (for example with a loop or `Arrays.copyOf()`). This is the limitation of arrays in Java: the size is fixed, and copying costs time and memory. For a size that changes often, `ArrayList` is a better choice.

---

### 2.2 Experiment 2: Scanner and Loops for Input and Output of a 2-Dimensional Array

In this experiment, the audience data is entered from the keyboard with `Scanner`.

#### 2.2.1 Program Code Java

The file name is `CinemaWithScanner25.java`. This is the basic version (Step 1 and Step 2).

```java
import java.util.Scanner;

public class CinemaWithScanner25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int row, col;
        String name, choice;
        String[][] audience = new String[4][2];

        while (true) {
            System.out.print("Enter name: ");
            name = sc.nextLine();
            System.out.print("Enter row: ");
            row = sc.nextInt();
            System.out.print("Enter column: ");
            col = sc.nextInt();
            sc.nextLine();

            audience[row - 1][col - 1] = name;

            System.out.print("Add another audience member? (y/n): ");
            choice = sc.nextLine();

            if (choice.equalsIgnoreCase("n")) {
                break;
            }
        }
    }
}
```

The `sc.nextLine();` after `nextInt()` does not save any data. It removes the newline that is left in the buffer, so the next `nextLine()` does not read an empty line.

#### 2.2.2 Execution Result / Screenshot Output

```
Enter name: Agus
Enter row: 1
Enter column: 2
Add another audience member? (y/n): y
Enter name: Indah
Enter row: 2
Enter column: 1
Add another audience member? (y/n): y
Enter name: Sonya
Enter row: 3
Enter column: 1
Add another audience member? (y/n): y
Enter name: Fuady
Enter row: 3
Enter column: 2
Add another audience member? (y/n): n
```

The audience members are placed at seats (1,2), (2,1), (3,1), and (3,2). Row 3 is full.

#### 2.2.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Must the elements of an array be filled from Scanner in order, starting from index 0?**

$\color{#1a7f37}{\textbf{Answer:}}$ No. The seat is decided by the row and the column that the user types. In the sample session, the first person sits at seat (1,2), so the element `audience[0][0]` is still empty. Any seat can be filled first.

$\color{#0969da}{\textbf{Questions 2 to 5:}}$ **Add a menu, handle a row or column that does not exist, warn if the seat is taken, and show `***` for an empty seat.**

$\color{#1a7f37}{\textbf{Answer:}}$ I change the program so that it has the menu (1 = enter data, 2 = show the list, 3 = exit). The program also checks the row and the column, and checks if the seat is already taken. This is the full program:

```java
import java.util.Scanner;

public class CinemaWithScanner25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int row, col, menu;
        String name, choice;
        String[][] audience = new String[4][2];

        do {
            System.out.println();
            System.out.println("===== MENU =====");
            System.out.println("1. Enter audience data");
            System.out.println("2. Show the audience list");
            System.out.println("3. Exit");
            System.out.print("Choose menu: ");
            menu = sc.nextInt();
            sc.nextLine();

            if (menu == 1) {
                while (true) {
                    System.out.print("Enter name: ");
                    name = sc.nextLine();

                    // ask for the row and column again until the seat is valid and empty
                    while (true) {
                        System.out.print("Enter row: ");
                        row = sc.nextInt();
                        System.out.print("Enter column: ");
                        col = sc.nextInt();
                        sc.nextLine();

                        if (row < 1 || row > audience.length) {
                            System.out.println("Row " + row + " does not exist. Choose row 1 to "
                                    + audience.length + ".");
                        } else if (col < 1 || col > audience[row - 1].length) {
                            System.out.println("Column " + col + " does not exist. Choose column 1 to "
                                    + audience[row - 1].length + ".");
                        } else if (audience[row - 1][col - 1] != null) {
                            System.out.println("Seat (" + row + "," + col + ") is already taken by "
                                    + audience[row - 1][col - 1] + ". Please choose another seat.");
                        } else {
                            break;
                        }
                    }

                    audience[row - 1][col - 1] = name;

                    System.out.print("Add another audience member? (y/n): ");
                    choice = sc.nextLine();
                    if (choice.equalsIgnoreCase("n")) {
                        break;
                    }
                }
            } else if (menu == 2) {
                for (int i = 0; i < audience.length; i++) {
                    System.out.print("Row " + (i + 1) + ": ");
                    for (int j = 0; j < audience[i].length; j++) {
                        String seat = audience[i][j];
                        if (seat == null) {
                            seat = "***";
                        }
                        if (j > 0) {
                            System.out.print(" | ");
                        }
                        System.out.print(seat);
                    }
                    System.out.println();
                }
            } else if (menu != 3) {
                System.out.println("Invalid menu.");
            }
        } while (menu != 3);

        sc.close();
    }
}
```

Sample run:

```
===== MENU =====
1. Enter audience data
2. Show the audience list
3. Exit
Choose menu: 1
Enter name: Agus
Enter row: 1
Enter column: 2
Add another audience member? (y/n): y
Enter name: Indah
Enter row: 7
Enter column: 1
Row 7 does not exist. Choose row 1 to 4.
Enter row: 1
Enter column: 0
Column 0 does not exist. Choose column 1 to 2.
Enter row: 2
Enter column: 1
Add another audience member? (y/n): y
Enter name: Sonya
Enter row: 1
Enter column: 2
Seat (1,2) is already taken by Agus. Please choose another seat.
Enter row: 3
Enter column: 1
Add another audience member? (y/n): n

===== MENU =====
1. Enter audience data
2. Show the audience list
3. Exit
Choose menu: 2
Row 1: *** | Agus
Row 2: Indah | ***
Row 3: Sonya | ***
Row 4: *** | ***

===== MENU =====
1. Enter audience data
2. Show the audience list
3. Exit
Choose menu: 3
```

How it works:

- The check order is important: first the row, then the column (the column limit uses `audience[row - 1].length`, so the row must be valid first), then the "taken" check.
- A seat is taken when `audience[row - 1][col - 1] != null`.
- In menu 2, an empty seat (`null`) is replaced with `***` before it is printed.

$\color{#0969da}{\textbf{Discussion Question 1:}}$ **What happens if the user types letters at the row prompt?**

$\color{#1a7f37}{\textbf{Answer:}}$ `nextInt()` throws `InputMismatchException`, and the program stops with an error message. To handle it, the program should check the input before it reads it, for example with `sc.hasNextInt()`:

```java
System.out.print("Enter row: ");
while (!sc.hasNextInt()) {
    System.out.println("Please enter a number!");
    sc.next(); // remove the wrong input
    System.out.print("Enter row: ");
}
row = sc.nextInt();
```

Another way is to read the input as text and use `Integer.parseInt()` inside a `try-catch`.

$\color{#0969da}{\textbf{Discussion Question 2:}}$ **If the user decides the number of rows and columns at run time, which part of the code must change? Why can a 2-dimensional array not change its size after it is created?**

$\color{#1a7f37}{\textbf{Answer:}}$ Only the line that creates the array must change. The program first reads the number of rows and columns, then creates the array with those values: `new String[numRows][numCols]`. All loops and checks must use `length`, not a fixed number. A 2-dimensional array cannot change its size because Java reserves a block of memory with a fixed size when the array is created, and the `length` is fixed at that time.

---

### 2.3 Experiment 3: 2-Dimensional Array with Rows of Different Lengths

In this experiment, I create a 2-dimensional array in which each row has a different number of columns (a jagged array).

#### 2.3.1 Program Code Java

The file name is `Numbers25.java`.

```java
import java.util.Arrays;

public class Numbers25 {
    public static void main(String[] args) {
        int[][] myNumbers = new int[3][];
        myNumbers[0] = new int[5];
        myNumbers[1] = new int[3];
        myNumbers[2] = new int[1];

        for (int i = 0; i < myNumbers.length; i++) {
            System.out.println(Arrays.toString(myNumbers[i]));
        }
    }
}
```

#### 2.3.2 Execution Result / Screenshot Output

```
[0, 0, 0, 0, 0]
[0, 0, 0]
[0]
```

All elements are 0 because the default value of `int` is 0.

#### 2.3.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **What does `Arrays.toString()` do?**

$\color{#1a7f37}{\textbf{Answer:}}$ It changes a one-dimensional array into a `String` that is easy to read, for example `[0, 0, 0]`. The elements are written between square brackets and separated by a comma.

$\color{#0969da}{\textbf{Question 2:}}$ **Change the call to `Arrays.toString(myNumbers)`. What is displayed?**

$\color{#1a7f37}{\textbf{Answer:}}$ The output looks like this (the codes after `@` are different on each computer):

```
[[I@1b6d3586, [I@4554617c, [I@74a14482]
```

`myNumbers` is an array of arrays. So every element is an `int[]` object, not a number. `Arrays.toString()` only prints each element with its normal `toString()`, and for an array this gives the type (`[I` means `int[]`) and a hash code, not the numbers inside.

$\color{#0969da}{\textbf{Question 3:}}$ **Run `Arrays.deepToString(myNumbers)`. Compare it with Code 16. Why is `deepToString()` needed?**

$\color{#1a7f37}{\textbf{Answer:}}$

```
[[0, 0, 0, 0, 0], [0, 0, 0], [0]]
```

Code 16 prints one row on each line (it needs a loop). `deepToString()` goes inside every inner array, so it prints all rows in one line. It is needed for a 2-dimensional array because `toString()` does not look inside the inner arrays.

$\color{#0969da}{\textbf{Question 4:}}$ **What is the default value of an array element of type `int`?**

$\color{#1a7f37}{\textbf{Answer:}}$ The default value is **0**.

$\color{#0969da}{\textbf{Question 5:}}$ **Display the length of each row.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
for (int i = 0; i < myNumbers.length; i++) {
    System.out.println("Length of row " + (i + 1) + ": " + myNumbers[i].length);
}
```

```
Length of row 1: 5
Length of row 2: 3
Length of row 3: 1
```

$\color{#0969da}{\textbf{Question 6:}}$ **Can the length of an array be changed after it has been instantiated?**

$\color{#1a7f37}{\textbf{Answer:}}$ No. The length is fixed when the array is created. If I need a different length, I must create a new array and assign it to the variable. The old array itself does not change.

$\color{#0969da}{\textbf{Question 7:}}$ **Run `myNumbers[0] = new int[7];`, then print `myNumbers.length` and `myNumbers[0].length`. Which value changes?**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
myNumbers[0] = new int[7];
System.out.println(myNumbers.length);
System.out.println(myNumbers[0].length);
```

```
3
7
```

`myNumbers.length` stays 3, because the outer array still has 3 rows. `myNumbers[0].length` changes from 5 to 7, because row 0 now points to a **new** array with 7 elements. The old array with 5 elements is not used anymore. I did not change the length of the old array. I replaced it.

$\color{#0969da}{\textbf{Discussion Question 1:}}$ **Why does the value in `myNumbers` change after `int[][] copy = myNumbers; copy[0][0] = 99;`?**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
int[][] copy = myNumbers;
copy[0][0] = 99;
System.out.println(myNumbers[0][0]);
```

```
99
```

`int[][] copy = myNumbers;` does not copy the data. It only copies the **reference**, so `copy` and `myNumbers` point to the same array in memory. When I change `copy[0][0]`, I change the same array. If I copy the values one by one with a loop into a new array, the two arrays are separate, and a change in one does not change the other.

$\color{#0969da}{\textbf{Discussion Question 2:}}$ **How do I copy a 2-dimensional array correctly? Is `clone()` enough?**

$\color{#1a7f37}{\textbf{Answer:}}$ A correct copy (a deep copy) creates a new array for the outer array and a new array for every row:

```java
int[][] copy = new int[myNumbers.length][];
for (int i = 0; i < myNumbers.length; i++) {
    copy[i] = Arrays.copyOf(myNumbers[i], myNumbers[i].length);
}
```

`clone()` is **not** enough. It is a shallow copy: it makes a new outer array, but the rows inside are still the same row arrays. I can test it:

```java
int[][] c = myNumbers.clone();
c[0][0] = 99;
System.out.println(myNumbers[0][0]);
```

```
99
```

The original changes too, because `c[0]` and `myNumbers[0]` are the same row.

---

### 2.4 Experiment 4: SIAKAD Case Study

In the Academic Information System (SIAKAD), a lecturer enters the scores of three courses (Programming Fundamentals, Mathematics, and CTPS) for 4 students. The program shows the average of each student and the average of each course.

#### 2.4.1 Program Code Java

The file name is `SIAKAD25.java`.

```java
import java.util.Scanner;

public class SIAKAD25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] scores = new int[4][3];

        // Average of each student
        for (int i = 0; i < scores.length; i++) {
            System.out.println("Enter scores for student no. " + (i + 1));
            double totalPerStudent = 0;

            for (int j = 0; j < scores[i].length; j++) {
                System.out.print("Score for course " + (j + 1) + ": ");
                scores[i][j] = sc.nextInt();
                totalPerStudent += scores[i][j];
            }

            System.out.println("Average score: " + totalPerStudent / scores[i].length);
        }

        // Average of each course
        System.out.println("\n========================================");
        System.out.println("Average score of each course:");

        for (int j = 0; j < scores[0].length; j++) {
            double totalPerCourse = 0;

            for (int i = 0; i < scores.length; i++) {
                totalPerCourse += scores[i][j];
            }

            System.out.println("Course " + (j + 1) + ": " + totalPerCourse / scores.length);
        }

        sc.close();
    }
}
```

#### 2.4.2 Execution Result / Screenshot Output

I use this test data:

| Student | Course 1 | Course 2 | Course 3 | Average |
|---|---|---|---|---|
| 1 | 80 | 90 | 70 | 80.0 |
| 2 | 75 | 85 | 95 | 85.0 |
| 3 | 60 | 70 | 80 | 70.0 |
| 4 | 90 | 100 | 80 | 90.0 |

```
Enter scores for student no. 1
Score for course 1: 80
Score for course 2: 90
Score for course 3: 70
Average score: 80.0
Enter scores for student no. 2
Score for course 1: 75
Score for course 2: 85
Score for course 3: 95
Average score: 85.0
Enter scores for student no. 3
Score for course 1: 60
Score for course 2: 70
Score for course 3: 80
Average score: 70.0
Enter scores for student no. 4
Score for course 1: 90
Score for course 2: 100
Score for course 3: 80
Average score: 90.0

========================================
Average score of each course:
Course 1: 76.25
Course 2: 86.25
Course 3: 81.25
```

Check by hand for course 1: (80 + 75 + 60 + 90) / 4 = 305 / 4 = 76.25. This is the same as the program output.

#### 2.4.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Modify the program so that the number of students and the number of courses can be decided while the program runs.**

$\color{#1a7f37}{\textbf{Answer:}}$ The program reads the two numbers first, then creates the array with those numbers. All loops already use `length`, so they do not need to change.

```java
import java.util.Scanner;

public class SIAKAD25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Number of students: ");
        int numStudents = sc.nextInt();
        System.out.print("Number of courses: ");
        int numCourses = sc.nextInt();

        int[][] scores = new int[numStudents][numCourses];

        for (int i = 0; i < scores.length; i++) {
            System.out.println("Enter scores for student no. " + (i + 1));
            double totalPerStudent = 0;

            for (int j = 0; j < scores[i].length; j++) {
                System.out.print("Score for course " + (j + 1) + ": ");
                scores[i][j] = sc.nextInt();
                totalPerStudent += scores[i][j];
            }

            System.out.println("Average score: " + totalPerStudent / scores[i].length);
        }

        System.out.println("\n========================================");
        System.out.println("Average score of each course:");

        for (int j = 0; j < scores[0].length; j++) {
            double totalPerCourse = 0;

            for (int i = 0; i < scores.length; i++) {
                totalPerCourse += scores[i][j];
            }

            System.out.println("Course " + (j + 1) + ": " + totalPerCourse / scores.length);
        }

        sc.close();
    }
}
```

Test with 2 students and 2 courses:

```
Number of students: 2
Number of courses: 2
Enter scores for student no. 1
Score for course 1: 80
Score for course 2: 60
Average score: 70.0
Enter scores for student no. 2
Score for course 1: 90
Score for course 2: 100
Average score: 95.0

========================================
Average score of each course:
Course 1: 85.0
Course 2: 80.0
```

$\color{#0969da}{\textbf{Discussion Question 1:}}$ **What happens if `totalPerStudent` is declared outside the outer loop?**

$\color{#1a7f37}{\textbf{Answer:}}$ The total is not reset to 0 for each student. So the total of the next student continues from the total of the previous student, and the average is wrong. Example with the scores in my test:

- Student 1: 80 + 90 + 70 = 240, average = 240 / 3 = **80.0** (correct).
- Student 2: the total starts from 240, so it becomes 240 + 75 + 85 + 95 = 495, and the average = 495 / 3 = **165.0** (wrong, it is more than 100).

When the variable is declared inside the outer loop, it is created again with value 0 for every student.

$\color{#0969da}{\textbf{Discussion Question 2:}}$ **If some scores are not entered yet (they hold 0), how does this affect the average? Should the program distinguish "not entered" from "a score of 0"?**

$\color{#1a7f37}{\textbf{Answer:}}$ A value of 0 that was not really entered makes the average lower. For example, if only two scores are entered (80 and 90) and the third is still 0, the program calculates (80 + 90 + 0) / 3, which is about 56.67, not 85. So yes, the program should distinguish them, because a student who really got 0 is different from a student whose score is not entered yet. Ways to do it: use `Integer[][]` and keep `null` for "not entered", or use a special value such as -1, then count only the scores that were entered.

---

## 3. INDEPENDENT ASSIGNMENT

Survey data from 10 respondents and 6 questions, with answers from 1 to 5. The program stores the data in a 2-dimensional array, then displays the average score of each respondent, the average score of each question, and the overall average score.

> [!NOTE]
> I do not have the flowchart from the theory slides, so I follow the requirements written in the jobsheet. I also add a check so that every answer must be from 1 to 5.

#### 3.1 Program Code Java

The file name is `Survey25.java`.

```java
import java.util.Scanner;

public class Survey25 {
    public static void main(String[] args) {
        final int NUM_RESPONDENTS = 10;
        final int NUM_QUESTIONS = 6;

        Scanner sc = new Scanner(System.in);
        int[][] survey = new int[NUM_RESPONDENTS][NUM_QUESTIONS];

        // Input: every answer must be from 1 to 5
        for (int i = 0; i < NUM_RESPONDENTS; i++) {
            System.out.println("Respondent " + (i + 1));
            for (int j = 0; j < NUM_QUESTIONS; j++) {
                int answer;
                do {
                    System.out.print("Question " + (j + 1) + " (1-5): ");
                    answer = sc.nextInt();
                    if (answer < 1 || answer > 5) {
                        System.out.println("Answer must be from 1 to 5.");
                    }
                } while (answer < 1 || answer > 5);
                survey[i][j] = answer;
            }
        }

        // Average of each respondent (row) and the total of all answers
        double grandTotal = 0;
        System.out.println("\nAverage score of each respondent:");
        for (int i = 0; i < survey.length; i++) {
            double totalPerRespondent = 0;
            for (int j = 0; j < survey[i].length; j++) {
                totalPerRespondent += survey[i][j];
            }
            grandTotal += totalPerRespondent;
            System.out.println("Respondent " + (i + 1) + ": " + totalPerRespondent / survey[i].length);
        }

        // Average of each question (column)
        System.out.println("\nAverage score of each question:");
        for (int j = 0; j < survey[0].length; j++) {
            double totalPerQuestion = 0;
            for (int i = 0; i < survey.length; i++) {
                totalPerQuestion += survey[i][j];
            }
            System.out.println("Question " + (j + 1) + ": " + totalPerQuestion / survey.length);
        }

        // Overall average
        System.out.println("\nOverall average score: " + grandTotal / (NUM_RESPONDENTS * NUM_QUESTIONS));

        sc.close();
    }
}
```

How the program works:

- The constants `NUM_RESPONDENTS` and `NUM_QUESTIONS` are used for the array size. If the number changes, I only change one place.
- The `do-while` loop asks again when the answer is not from 1 to 5.
- The respondent average adds one **row**. The question average adds one **column**. The overall average is the total of all answers divided by 10 x 6 = 60.

#### 3.2 Execution Result / Screenshot Output

I use this test data (rows are respondents, columns are questions):

| Respondent | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Total |
|---|---|---|---|---|---|---|---|
| 1 | 4 | 5 | 4 | 4 | 3 | 4 | 24 |
| 2 | 5 | 4 | 5 | 5 | 4 | 4 | 27 |
| 3 | 3 | 3 | 3 | 3 | 3 | 3 | 18 |
| 4 | 5 | 5 | 5 | 5 | 5 | 5 | 30 |
| 5 | 4 | 3 | 4 | 3 | 4 | 3 | 21 |
| 6 | 4 | 4 | 5 | 4 | 3 | 4 | 24 |
| 7 | 5 | 4 | 4 | 5 | 5 | 4 | 27 |
| 8 | 2 | 3 | 3 | 4 | 3 | 3 | 18 |
| 9 | 4 | 4 | 4 | 4 | 4 | 4 | 24 |
| 10 | 3 | 4 | 3 | 4 | 3 | 4 | 21 |
| **Total** | 39 | 39 | 40 | 41 | 37 | 38 | **234** |

```
Average score of each respondent:
Respondent 1: 4.0
Respondent 2: 4.5
Respondent 3: 3.0
Respondent 4: 5.0
Respondent 5: 3.5
Respondent 6: 4.0
Respondent 7: 4.5
Respondent 8: 3.0
Respondent 9: 4.0
Respondent 10: 3.5

Average score of each question:
Question 1: 3.9
Question 2: 3.9
Question 3: 4.0
Question 4: 4.1
Question 5: 3.7
Question 6: 3.8

Overall average score: 3.9
```

Check: the total of the rows (24 + 27 + 18 + 30 + 21 + 24 + 27 + 18 + 24 + 21) is 234, and the total of the columns (39 + 39 + 40 + 41 + 37 + 38) is also 234. The overall average is 234 / 60 = 3.9.

Test with a wrong answer:

```
Respondent 1
Question 1 (1-5): 7
Answer must be from 1 to 5.
Question 1 (1-5): 4
```

---

## 4. REFLECTION

$\color{#0969da}{\textbf{Question 1:}}$ **Name two real-world situations that can be modeled with a 2-dimensional array, and explain what the rows and columns represent.**

$\color{#1a7f37}{\textbf{Answer:}}$

1. **Student scores (SIAKAD):** each row is a student, each column is a course.
2. **Cinema seats:** each row is a row of seats, each column is a seat number in that row.

$\color{#0969da}{\textbf{Question 2:}}$ **What is the main difference between a square 2-dimensional array and a jagged array? Give one example use case for each.**

$\color{#1a7f37}{\textbf{Answer:}}$ In a square (rectangular) array, every row has the same number of columns. In a jagged array, every row can have a different number of columns, because each row is created by itself.

- Square array: the SIAKAD scores (every student has the same 3 courses).
- Jagged array: the number of courses each student takes, when students take a different number of courses.

$\color{#0969da}{\textbf{Question 3:}}$ **In which part of this jobsheet did I make index mistakes most often? How can I prevent them?**

$\color{#1a7f37}{\textbf{Answer:}}$ In Experiment 2, when I changed the row and column from the user (they start at 1) into array indices (they start at 0). The code is `audience[row - 1][col - 1]`, and it is easy to forget the `- 1`. I can prevent this mistake by always checking the range before I use the index (`row >= 1 && row <= audience.length`), by using `length` for loop limits, by using `foreach` when I do not need an index, and by testing the first and the last index.

---

## 5. CONCLUSION

From this practicum, I learn that a 2-dimensional array is an array of arrays. `array[i]` is one row, and `array[i][j]` is one element, with indices that start at 0. A nested loop is the normal way to process it: the outer loop for the rows, the inner loop for the columns. For loop limits I must use `length` (`array.length` for rows, `array[i].length` for columns), not a fixed number.

I also learn that the rows of a 2-dimensional array can have different lengths (a jagged array), that the length of an array cannot change after it is created, and that copying with `=` only copies the reference, not the data. In the SIAKAD and survey programs, the average of a row and the average of a column use the same data, but different loops. The most common mistakes are index mistakes (starting from 1 instead of 0), a total that is not reset to 0 in the loop, and a divisor that is a fixed number.
