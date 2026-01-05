🚆 Train Ticket Booking System (Python – OOP)

This is a console-based Train Ticket Booking System built using Python and Object-Oriented Programming (OOP) concepts.
The system allows users to create accounts, log in, view available trains, book tickets, generate PNR numbers, and display ticket details.

📌 Features

User account creation & login

View available train details

Book multiple tickets

Automatic seat availability check

Unique PNR number generation

Passenger details validation

Object-Oriented design

Clean and readable output

🧠 OOP Concepts Used

Classes & Objects

Constructors (__init__)

Encapsulation

Class interaction

Exception Handling

Lists & Loops

🏗️ Classes Overview
1️⃣ Train

Handles train details and seat booking.

Attributes

Train Number

Source

Destination

Available Seats

Methods

display_info()

book_tickets()

2️⃣ Passenger

Stores passenger details.

Attributes

Name

Age

Gender

Mobile Number

Methods

display_info()

3️⃣ Ticket

Generates ticket details.

Attributes

Train

Source

Destination

Passenger

PNR

Methods

display_info()

4️⃣ Account

Manages user authentication.

Attributes

Username

Password

Methods

check_password()

🚆 Available Trains
Train No	Source	Destination	Seats
12737	Tadepalligudem	Secunderabad	40
12728	Tadepalligudem	Visakhapatnam	50
22863	Vijayawada	Bangalore	1
▶️ How to Run the Program

1️⃣ Make sure Python is installed:

python --version


2️⃣ Save the file as:

train_booking.py


3️⃣ Run the program:

python train_booking.py

🧾 Sample Output
-----Availabe Train details-----
Train Number: 12737
Source: Tadepalligudem
Destination: Secunderabad
Available Seats: 40

Enter Train Number: 12737
Enter Number of Tickets: 2

--------------Booking Successful!------------

Your Ticket Details:

Train Number: 12737
Source: Tadepalligudem
Destination: Secunderabad
PNR: 456789
Name: Sai
Age: 21
Gender: Male
Mobile Number: 9876543210
