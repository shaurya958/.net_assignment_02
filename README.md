// Experiment 1
// A software company is developing a user profile management system. 
// Design a class UserProfile with private fields like username, password, and email.
// Provide public methods to set and get the values securely.
// Add validation in setters (e.g., email must contain @, password must be at least 6 characters).
// Test your class with at least two objects.

using System;

class UserProfile
{
    private string username;
    private string password;
    private string email;

    public void SetUsername(string username)
    {
        if (!string.IsNullOrWhiteSpace(username))
            this.username = username;
        else
            Console.WriteLine("Invalid username! Cannot be empty.");
    }

    public string GetUsername()
    {
        return username;
    }

    public void SetPassword(string password)
    {
        if (!string.IsNullOrEmpty(password) && password.Length >= 6)
            this.password = password;
        else
            Console.WriteLine("Invalid password! Must be at least 6 characters.");
    }

    public string GetPassword()
    {
        return password;
    }

    public void SetEmail(string email)
    {
        if (!string.IsNullOrEmpty(email) && email.Contains("@"))
            this.email = email;
        else
            Console.WriteLine("Invalid email! Must contain '@'.");
    }

    public string GetEmail()
    {
        return email;
    }
}

class Program1
{
    static void Main(string[] args)
    {
        UserProfile user1 = new UserProfile();
        user1.SetUsername("JohnDoe");
        user1.SetPassword("secret123");
        user1.SetEmail("john@example.com");

        UserProfile user2 = new UserProfile();
        user2.SetUsername("");
        user2.SetPassword("123");
        user2.SetEmail("no-at-symbol.com");

        Console.WriteLine("\n--- User 1 ---");
        Console.WriteLine("Username: " + user1.GetUsername());
        Console.WriteLine("Password: " + user1.GetPassword());
        Console.WriteLine("Email: " + user1.GetEmail());

        Console.WriteLine("\n--- User 2 ---");
        Console.WriteLine("Username: " + user2.GetUsername());
        Console.WriteLine("Password: " + user2.GetPassword());
        Console.WriteLine("Email: " + user2.GetEmail());
    }
}


// Experiment 2
// You are creating an app for a transport company that deals with different types of vehicles.
// Create a base class Vehicle with properties like Make, Model, and Year.
// Create derived classes Truck and Bus, each having a method DisplayDetails().

using System;

class Vehicle
{
    public string Make { get; set; }
    public string Model { get; set; }
    public int Year { get; set; }

    public Vehicle(string make, string model, int year)
    {
        Make = make;
        Model = model;
        Year = year;
    }
}

class Truck : Vehicle
{
    public double LoadCapacity { get; set; }

    public Truck(string make, string model, int year, double loadCapacity)
        : base(make, model, year)
    {
        LoadCapacity = loadCapacity;
    }

    public void DisplayDetails()
    {
        Console.WriteLine($"Truck Details: {Year} {Make} {Model}, Load Capacity: {LoadCapacity} tons");
    }
}

class Bus : Vehicle
{
    public int SeatingCapacity { get; set; }

    public Bus(string make, string model, int year, int seatingCapacity)
        : base(make, model, year)
    {
        SeatingCapacity = seatingCapacity;
    }

    public void DisplayDetails()
    {
        Console.WriteLine($"Bus Details: {Year} {Make} {Model}, Seating Capacity: {SeatingCapacity} passengers");
    }
}

class Program2
{
    static void Main(string[] args)
    {
        Truck truck1 = new Truck("Volvo", "FH16", 2022, 25);
        Bus bus1 = new Bus("Mercedes", "Tourismo", 2020, 50);

        truck1.DisplayDetails();
        bus1.DisplayDetails();
    }
}


// Experiment 3
// Build a calculator class that can perform basic operations using method overloading.
// Implement multiple Add() methods that take different numbers and types of parameters (int, float, double).
// Write a program to test all the variations of the Add() method.

using System;

class Calculator
{
    public int Add(int a, int b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
    public float Add(float a, float b) => a + b;
    public double Add(double a, double b) => a + b;
    public double Add(int a, double b) => a + b;
    public float Add(float a, int b) => a + b;
}

class Program3
{
    static void Main(string[] args)
    {
        Calculator calc = new Calculator();
        Console.WriteLine("Add(int, int): " + calc.Add(10, 20));
        Console.WriteLine("Add(int, int, int): " + calc.Add(5, 10, 15));
        Console.WriteLine("Add(float, float): " + calc.Add(5.5f, 4.5f));
        Console.WriteLine("Add(double, double): " + calc.Add(12.34, 45.66));
        Console.WriteLine("Add(int, double): " + calc.Add(10, 20.55));
        Console.WriteLine("Add(float, int): " + calc.Add(7.5f, 3));
    }
}


// Experiment 4
// Create an abstract class Employee with abstract method CalculateSalary().
// Derive classes FullTimeEmployee and PartTimeEmployee and implement the salary calculation.
// Instantiate objects and calculate salary for both types.

using System;

abstract class Employee
{
    public string Name { get; set; }
    public int Id { get; set; }

    public abstract double CalculateSalary();
}

class FullTimeEmployee : Employee
{
    public double MonthlySalary { get; set; }

    public FullTimeEmployee(string name, int id, double monthlySalary)
    {
        Name = name;
        Id = id;
        MonthlySalary = monthlySalary;
    }

    public override double CalculateSalary() => MonthlySalary;
}

class PartTimeEmployee : Employee
{
    public double HourlyRate { get; set; }
    public int HoursWorked { get; set; }

    public PartTimeEmployee(string name, int id, double hourlyRate, int hoursWorked)
    {
        Name = name;
        Id = id;
        HourlyRate = hourlyRate;
        HoursWorked = hoursWorked;
    }

    public override double CalculateSalary() => HourlyRate * HoursWorked;
}

class Program4
{
    static void Main(string[] args)
    {
        FullTimeEmployee fullTimeEmp = new FullTimeEmployee("Alice", 101, 50000);
        Console.WriteLine($"Full-Time Employee: {fullTimeEmp.Name}, Salary: {fullTimeEmp.CalculateSalary()}");

        PartTimeEmployee partTimeEmp = new PartTimeEmployee("Bob", 102, 500, 40);
        Console.WriteLine($"Part-Time Employee: {partTimeEmp.Name}, Salary: {partTimeEmp.CalculateSalary()}");
    }
}


// Experiment 5
// You are building a student record system.
// Create a class Student with overloaded constructors:
// - Default constructor
// - Constructor with name and roll number
// - Constructor with name, roll number, and marks
// Display all student data using a method.

using System;

class Student
{
    public string Name { get; set; }
    public int RollNo { get; set; }
    public double Marks { get; set; }

    public Student()
    {
        Name = "Unknown";
        RollNo = 0;
        Marks = 0.0;
    }

    public Student(string name, int rollNo)
    {
        Name = name;
        RollNo = rollNo;
        Marks = 0.0;
    }

    public Student(string name, int rollNo, double marks)
    {
        Name = name;
        RollNo = rollNo;
        Marks = marks;
    }

    public void Display()
    {
        Console.WriteLine($"Name: {Name}, Roll No: {RollNo}, Marks: {Marks}");
    }
}

class Program5
{
    static void Main(string[] args)
    {
        Student s1 = new Student();
        s1.Display();

        Student s2 = new Student("Alice", 101);
        s2.Display();

        Student s3 = new Student("Bob", 102, 88.5);
        s3.Display();
    }
}


// Experiment 6
// Develop a class Product for an inventory system.
// Include auto-implemented properties: ProductID, ProductName, Price, and Quantity.
// Use property validation logic (e.g., Price cannot be negative).
// Write a method to print product details and test it with valid and invalid inputs.

using System;

class Product
{
    private int productID;
    private string productName;
    private double price;
    private int quantity;

    public int ProductID
    {
        get => productID;
        set
        {
            if (value <= 0)
                Console.WriteLine("ProductID must be positive.");
            else
                productID = value;
        }
    }

    public string ProductName
    {
        get => productName;
        set
        {
            if (string.IsNullOrWhiteSpace(value))
                Console.WriteLine("ProductName cannot be empty.");
            else
                productName = value;
        }
    }

    public double Price
    {
        get => price;
        set
        {
            if (value < 0)
                Console.WriteLine("Price cannot be negative.");
            else
                price = value;
        }
    }

    public int Quantity
    {
        get => quantity;
        set
        {
            if (value < 0)
                Console.WriteLine("Quantity cannot be negative.");
            else
                quantity = value;
        }
    }

    public void DisplayProduct()
    {
        Console.WriteLine($"ProductID: {ProductID}, Name: {ProductName}, Price: {Price}, Quantity: {Quantity}");
    }
}

class Program6
{
    static void Main(string[] args)
    {
        Product p1 = new Product();
        p1.ProductID = 101;
        p1.ProductName = "Laptop";
        p1.Price = 55000;
        p1.Quantity = 5;
        p1.DisplayProduct();

        Console.WriteLine();

        Product p2 = new Product();
        p2.ProductID = -10;
        p2.ProductName = "";
        p2.Price = -500;
        p2.Quantity = -3;
        p2.DisplayProduct();
    }
}


// Experiment 7
// Design a basic Library Management System using OOP concepts.
// Classes: Book, Member, Library
// Implement:
// - Book lending feature
// - Member registration
// - Track available books
// Use concepts like inheritance, encapsulation, and method overriding wherever suitable.

using System;
using System.Collections.Generic;

class Book
{
    public int BookID { get; private set; }
    public string Title { get; private set; }
    public string Author { get; private set; }
    public bool IsAvailable { get; private set; }

    public Book(int bookID, string title, string author)
    {
        BookID = bookID;
        Title = title;
        Author = author;
        IsAvailable = true;
    }

    public void BorrowBook()
    {
        if (IsAvailable)
        {
            IsAvailable = false;
            Console.WriteLine($"'{Title}' has been borrowed.");
        }
        else
        {
            Console.WriteLine($"'{Title}' is not available.");
        }
    }

    public void ReturnBook()
    {
        IsAvailable = true;
        Console.WriteLine($"'{Title}' has been returned.");
    }

    public void DisplayBook()
    {
        string status = IsAvailable ? "Available" : "Not Available";
        Console.WriteLine($"BookID: {BookID}, Title: {Title}, Author: {Author}, Status: {status}");
    }
}

abstract class Member
{
    public int MemberID { get; private set; }
    public string Name { get; private set; }

    public Member(int memberID, string name)
    {
        MemberID = memberID;
        Name = name;
    }

    public abstract void DisplayMember();
}

class StudentMember : Member
{
    public StudentMember(int memberID, string name) : base(memberID, name) { }

    public override void DisplayMember()
    {
        Console.WriteLine($"Student Member - ID: {MemberID}, Name: {Name}");
    }
}

class FacultyMember : Member
{
    public FacultyMember(int memberID, string name) : base(memberID, name) { }

    public override void DisplayMember()
    {
        Console.WriteLine($"Faculty Member - ID: {MemberID}, Name: {Name}");
    }
}

class Library
{
    private List<Book> books = new List<Book>();
    private List<Member> members = new List<Member>();

    public void AddBook(Book book)
    {
        books.Add(book);
        Console.WriteLine($"Book '{book.Title}' added to library.");
    }

    public void RegisterMember(Member member)
    {
        members.Add(member);
        Console.WriteLine($"Member '{member.GetType().Name}' registered: {member.Name}");
    }

    public void ShowAvailableBooks()
    {
        Console.WriteLine("\n Available Books:");
        foreach (var book in books)
        {
            if (book.IsAvailable)
                book.DisplayBook();
        }
    }

    public void LendBook(int bookID)
    {
        foreach (var book in books)
        {
            if (book.BookID == bookID)
            {
                book.BorrowBook();
                return;
            }
        }
        Console.WriteLine("Book not found.");
    }

    public void ReturnBook(int bookID)
    {
        foreach (var book in books)
        {
            if (book.BookID == bookID)
            {
                book.ReturnBook();
                return;
            }
        }
        Console.WriteLine("Book not found.");
    }
}

class Program7
{
    static void Main(string[] args)
    {
        Library library = new Library();

        library.AddBook(new Book(1, "C# Programming", "John Doe"));
        library.AddBook(new Book(2, "OOP Concepts", "Jane Smith"));
        library.AddBook(new Book(3, "Data Structures", "Mark Brown"));

        library.RegisterMember(new StudentMember(101, "Alice"));
        library.RegisterMember(new FacultyMember(201, "Dr. Bob"));

        library.ShowAvailableBooks();

        library.LendBook(2);
        library.LendBook(2);
        library.ShowAvailableBooks();

        library.ReturnBook(2);
        library.ShowAvailableBooks();
    }
}
