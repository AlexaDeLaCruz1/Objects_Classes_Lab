/*
Author: Alexa De La Cruz
Date: 1/29/2026
Purpose: Bank Account Management System
*/

#include <iostream>
#include <vector>
#include <string>
#include <limits>
#include <iomanip>

class BankAccount {
private:
    std::string accountNumber;
    std::string accountHolderName;
    double balance;

public:
    // default constructor
    BankAccount() : accountNumber("0000"), accountHolderName("Unknown"), balance(0.0) {}

    // the parameterized constructor
    BankAccount(std::string accNum, std::string name, double initialBalance) 
        : accountNumber(accNum), accountHolderName(name), balance(initialBalance) {}

    std::string getAccountNumber() const { return accountNumber; }
    std::string getAccountHolderName() const { return accountHolderName; }
    double getBalance() const { return balance; }

    void setAccountHolderName(std::string name) { accountHolderName = name; }

    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            std::cout << "successfully deposited $" << amount << "\n";
        } else {
            std::cout << "Invalid deposit \n";
        }
    }

    bool withdraw(double amount) {
        if (amount <= 0) {
            std::cout << "Invalid withdrawal amount \n";
            return false;
        }
        if (amount > balance) {
            std::cout << "Insufficient funds, your current balance: $" << balance << "\n";
            return false;
        }
        balance -= amount;
        std::cout << "Successfully withdrew $" << amount << "\n";
        return true;
    }
};

// Helper function for input validation
void clearInput() {
    std::cin.clear();
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

int main() {
    std::vector<BankAccount> accounts;
    int choice;

    while (true) {
        std::cout << "\n--- Bank Management System ---\n";
        std::cout << "1. Create Account\n2. Deposit\n3. Withdraw\n4. View All Accounts\n5. Exit\n";
        std::cout << "Enter choice: ";
        
        if (!(std::cin >> choice)) {
            std::cout << "Invalid input, Please enter a number 1-5 \n";
            clearInput();
            continue;
        }

        if (choice == 5) break;

        if (choice == 1) {
            std::string accNum, name;
            double initialBal;
            std::cout << "Enter Account Number: "; std::cin >> accNum;
            std::cout << "Enter Name: "; 
            std::cin.ignore();
            std::getline(std::cin, name);
            std::cout << "Enter Initial Balance: "; std::cin >> initialBal;
            
            accounts.emplace_back(accNum, name, initialBal);
            std::cout << "Account created successfully :] \n";

        } else if (choice == 2 || choice == 3) {
            std::string targetAcc;
            double amount;
            std::cout << "Enter Account Number: "; std::cin >> targetAcc;
            
            bool found = false;
            for (auto &acc : accounts) {
                if (acc.getAccountNumber() == targetAcc) {
                    std::cout << "Enter amount: "; std::cin >> amount;
                    if (choice == 2) acc.deposit(amount);
                    else acc.withdraw(amount);
                    found = true;
                    break;
                }
            }
            if (!found) std::cout << "This account does not exist.\n";

        } else if (choice == 4) {
            std::cout << "\n--- Account List ---\n";
            std::cout << std::fixed << std::setprecision(2);
            for (const auto &acc : accounts) {
                std::cout << "ID: " << acc.getAccountNumber() 
                          << " | Name: " << acc.getAccountHolderName() 
                          << " | Balance: $" << acc.getBalance() << "\n";
            }
        }
    }

    return 0;
}
