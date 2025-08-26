#include <iostream>
using namespace std;

class ATM {
private:
    double bal;

public:
    ATM(double initialBalance = 0) {
        bal = initialBalance;
    }

    void checkBalance() {
        cout << "Your current balance is: $" << bal << endl;
    }

    void deposit(double amount) {
        if (amount > 0) {
            bal += amount;
            cout << "Successfully deposited $" << amount << endl;
        } else {
            cout << "Invalid deposit amount!" << endl;
        }
    }

    void withdraw(double amount) {
        if (amount > bal) {
            cout << "Insufficient amount !" << endl;
        } else if (amount <= 0) {
            cout << "Invalid withdrawal amount!" << endl;
        } else {
            bal -= amount;
            cout << "Successfully withdrew $" << amount << endl;
        }
    }
};

class AtmController {
private:
    ATM atm;

public:
    AtmController(double initialBalance = 0) : atm(initialBalance) {}

    void run() {
        int choice;
        do {
            cout << " ATM Menu " << endl;
            cout << "1. Check Balance" << endl;
            cout << "2. Deposit Money" << endl;
            cout << "3. Withdraw Money" << endl;
            cout << "4. Exit" << endl;
            cout << "Enter your choice: "<<endl;
            cin >> choice;

            switch (choice) {
                case 1:
                    atm.checkBalance();
                    break;
                case 2: {
                    double amount;
                    cout << "Enter amount to deposit: ";
                    cin >> amount;
                    atm.deposit(amount);
                    break;
                }
                case 3: {
                    double amount;
                    cout << "Enter amount to withdraw: "<<endl;
                    cin >> amount;
                    atm.withdraw(amount);
                    break;
                }
                case 4:
                    cout << "Thank you for using the ATM. Goodbye!" << endl;
                    break;
                default:
                    cout << "Invalid choice. Please try again." << endl;
            }
        } while (choice != 4);
    }
};

int main() {
    AtmController controller(1000); // start with $1000 balance
    controller.run();
    return 0;
}

      
