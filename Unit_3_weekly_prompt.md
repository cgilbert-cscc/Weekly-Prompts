Question 2: Pick a S.O.L.I.D. design principle and explain the concept and how you can meet that principle when designing a program 



The Single Responsibility Principle (SRP) is one of the five S.O.L.I.D. design principles used in object-oriented programming. This principle states that a class should have one primary responsibility and only one reason to change. Its purpose is to keep programs organized, manageable, and easier to maintain. When a class performs too many unrelated tasks, modifying one part of the code can unintentionally affect other parts of the program.



When designing a Python program, a programmer can follow this principle by separating different responsibilities into individual classes. For example, when developing a library management program, one class could be responsible for storing book information, such as titles, authors, and availability. A separate class could manage the borrowing and returning of books, and another class could handle library members' information. By assigning each class a specific responsibility, a programmer could modify the borrowing process without unnecessarily changing how book or member information is managed.



Following the Single Responsibility Principle also makes troubleshooting easier because programmers can identify which class is responsible for a particular problem. Lastly, it improves readability, reusability, and flexibility.
