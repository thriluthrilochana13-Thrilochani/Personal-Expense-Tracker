# Personal-Expense-Tracker

expenses = []

budget = float(input("Enter your monthly budget: "))

while True:
    print("\n1. Add Expense")
    print("2. View Expenses")
    print("3. Total Expenses")
    print("4. Check Balance")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        name = input("Enter expense name: ")
        amount = float(input("Enter amount: "))

        expenses.append((name, amount))
        print("Expense added successfully!")

    elif choice == "2":
        print("\nExpense Details:")
        for name, amount in expenses:
            print(name, ":", amount)

    elif choice == "3":
        total = sum(amount for name, amount in expenses)
        print("Total Expenses:", total)

    elif choice == "4":
        total = sum(amount for name, amount in expenses)
        balance = budget - total
        print("Remaining Balance:", balance)

    elif choice == "5":
        print("Thank you for using Expense Tracker!")
        break

    else:
        print("Invalid choice! Try again.")

