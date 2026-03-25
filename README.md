# Raj-Bank-Pvt
This project is a fully functional Banking Management System developed in Python.   It simulates real-world banking operations such as account creation, deposits, withdrawals, and transaction tracking with secure authentication.
import json
import random

class Bank:
    def __init__(self):
        self.password = "@Monday504"
        self.file = "bank_data.json"
        self.load_data()

    def load_data(self):
        try:
            with open(self.file, "r") as f:
                self.accounts = json.load(f)
        except:
            self.accounts = {}

    def save_data(self):
        with open(self.file, "w") as f:
            json.dump(self.accounts, f)

    def generate_account_number(self):
        return str(random.randint(10000, 99999))

    def create_account(self):
        name = input("Enter Name: ")
        acc_type = input("Account Type (Saving/Current): ")
        balance = float(input("Enter Initial Deposit: "))
        pin = input("Set 4-digit PIN: ")

        acc_no = self.generate_account_number()

        self.accounts[acc_no] = {
            "name": name,
            "type": acc_type,
            "balance": balance,
            "pin": pin,
            "history": [f"Account created with ₹{balance}"]
        }

        self.save_data()

        print(f"✅ Account Created! Your Account Number: {acc_no}\n")

    def deposit(self):
        acc_no = input("Enter Account Number: ")

        if acc_no in self.accounts:
            amount = float(input("Enter Amount: "))
            self.accounts[acc_no]["balance"] += amount
            self.accounts[acc_no]["history"].append(f"Deposited ₹{amount}")
            self.save_data()
            print("✅ Deposit Successful\n")
        else:
            print("❌ Account not found\n")

    def withdraw(self):
        acc_no = input("Enter Account Number: ")
        pin = input("Enter PIN: ")

        if acc_no in self.accounts and self.accounts[acc_no]["pin"] == pin:
            amount = float(input("Enter Amount: "))
            if self.accounts[acc_no]["balance"] >= amount:
                self.accounts[acc_no]["balance"] -= amount
                self.accounts[acc_no]["history"].append(f"Withdrawn ₹{amount}")
                self.save_data()
                print("✅ Withdrawal Successful\n")
            else:
                print("❌ Insufficient Balance\n")
        else:
            print("❌ Invalid Account or PIN\n")

    def check_balance(self):
        acc_no = input("Enter Account Number: ")
        pin = input("Enter PIN: ")

        if acc_no in self.accounts and self.accounts[acc_no]["pin"] == pin:
            print(f"💰 Balance: ₹{self.accounts[acc_no]['balance']}\n")
        else:
            print("❌ Invalid Account or PIN\n")

    def show_users(self):
        pwd = input("Enter Admin Password: ")
        if pwd != self.password:
            print("❌ Incorrect Password\n")
            return

        for acc_no, details in self.accounts.items():
            print(f"Acc No: {acc_no}, Name: {details['name']}, Balance: ₹{details['balance']}")
        print()

    def transaction_history(self):
        acc_no = input("Enter Account Number: ")
        pin = input("Enter PIN: ")

        if acc_no in self.accounts and self.accounts[acc_no]["pin"] == pin:
            print("📜 Transaction History:")
            for t in self.accounts[acc_no]["history"]:
                print("-", t)
            print()
        else:
            print("❌ Invalid Account or PIN\n")


# 🔥 MAIN SYSTEM
bank = Bank()

while True:
    print("🏦 Raj Yagnik Pvt Limited Bank")
    print("1. Create Account")
    print("2. Deposit")
    print("3. Withdraw")
    print("4. Check Balance")
    print("5. Show All Users (Admin)")
    print("6. Transaction History")
    print("7. Exit")

    choice = input("Enter choice: ")

    if choice == "1":
        bank.create_account()
    elif choice == "2":
        bank.deposit()
    elif choice == "3":
        bank.withdraw()
    elif choice == "4":
        bank.check_balance()
    elif choice == "5":
        bank.show_users()
    elif choice == "6":
        bank.transaction_history()
    elif choice == "7":
        print("Thank you for using Raj Yagnik Bank")
        break
    else:
        print("❌ Invalid Choice\n")
