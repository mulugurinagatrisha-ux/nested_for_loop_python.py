# nested_for_loop_python.py
1. student marks total ?

Concept to Use: Nested for loop, Input, Accumulator (total)
Problem Statement: There are 5 students and each student has marks in 3 subjects. Calculate and
print the total marks of each student.
Example Input: Student 1: 70 80 90 | Student 2: 60 75 85
Example Output: Student 1 Total = 240 | Student 2 Total = 220

for student in range(1,6):
    total=0
    for subject in range(1,4):
        marks=int(input(f" Enter student {student} subject {subject} marks:"))
        total+=marks
    print(f"student {student} total={total}")

    
  2. shop sales report ?
     
Concept to Use: Nested for loop, Input, Accumulator (sum)
Problem Statement: A shop sells 4 products. For each product, enter sales for 7 days and find the
total sales.
Example Input: Product 1 -> 100 200 150 120 180 140 110
Example Output: Product 1 Total Sales = 1000

for product in range(1,5):
    sum=0
    for sales in range(1,8):
        weekdays=int(input(f"enter product {product} sales {sales}:"))
        sum+=weekdays
    print(f"product {product} sum={sum}")     


  
  3.  find highest mark in each student record ?
    
     
Concept to Use: Nested for loop, Comparison, Input
Problem Statement: There are 4 students and each student has marks in 5 subjects. Find the
highest mark scored by each student.
Example Input: 70 85 60 90 75
Example Output: Highest Mark = 90

for student in range(1,5):
    highestmark=0
    for subject in range(1,6):
        mark=int(input(f"Enter student {student} marks subject {subject}: "))
        if mark>=highestmark:
          highestmark=mark
    print(f"student {student} highestmark={highestmark}")       


 4. theatre seat booking status ?


Concept to Use: Nested for loop, Conditional statements (if), Counting
Problem Statement: A theatre has 5 rows and 6 seats in each row. Input seat status (1=Booked,
0=Empty). Count booked seats in each row.
Example Input: 1 0 1 1 0 1
Example Output: Row 1 Booked Seats = 4


for row in range(1,6):
    booked=0
    for seat in range(1,7):
        seatstatus=int(input(f"Enter row {row} seatstatus seat {seat}:"))
        if seatstatus==1:
            print(booked)
            booked+=1
        print(f"row {row} booked seats:",{booked})        
    
    
