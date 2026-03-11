# PRG210 \- Lab 10

In this lab, you will be working with Microsoft Visual Studio 2022 to create a solution named lab10. Within this solution, you will create two projects, each corresponding to a specific task.

## Instructions for creating solution and projects

## Create a New Solution

1. Open Microsoft Visual Studio 2022\.  
2. In the Create a new project dialog, select Empty Project.  
3. Click Next.  
4. Uncheck the checkbox: "Place solution and project in the same directory".  
5. For the Project name, type `BankAccount`.  
6. Enter `Lab10` as the Solution name.  
7. Choose a location to save the solution. This should be: "C:\\Users\<yourusername\>\\PRG210\\Labs"  
8. Click Create. This will create the solution and project for the first task.  


## Instructions for Lab submission

* Take screenshots wherever required.  
* Name the screenshots as the project name (task1.jpg, task2.jpg, etc)  
* Add the screenshots in a word document in the correct order.  
* Export the word document as pdf. Name the PDF as StudentName\_Lab9.pdf.  
* Submit the pdf on Blackboard.  
* The following deductions apply:  
* Incorrect screenshot names: \-20% of overall grade.  
* Incorrect document name: \-20% of overall grade.  
* Missing username in the terminal: \-100%

## Task 1

Create a program that demonstrates both static and dynamic binding using inheritance and virtual functions with pointers. In this task, you will design two classes—a **base** class and a **derived** class. The descriptions for each class and their member functions are given below. Create classes as you learned previously, and add code in respective `.h` and `.cpp` files.

**Instructions:**

* Define the **Base** Class – `Account`  which represents a generic bank account. It should contain basic account information such as the account holder’s name, account number and balance.  
  * **Member Variables** \- (protected):   
    * A `string` for the account holder’s name  
    * An `integer` for the account number
    * a `double` for balance amount
  * **Member Functions** \- (public):  
    * Implement the parameterized constructor.  
    * A virtual function named `viewAccount()` that outputs the basic account details (account holder’s name, account number and balance amount).  
    * A non-virtual function named `showAccountType()` that outputs the message: `Account Type: Generic Account`.

* Define the **Derived** Class – `SavingsAccount`  which represents a specialized type of account and inherits from Account. It includes additional information about interest rates.  
  * **Member Variables**  \- (private):  
    * A `double` for the interest rate  
  * **Member Functions** \- (public):  
    * Implement the parameterized constructor, also make sure that base class constructor is called.  
    * Override the virtual function `viewAccount()` to output details specific to a savings account (including the interest rate in the output).  
    * The non-virtual function `showAccountType()` to output the message: `Account Type: Savings Account`.

* In the `main()` function, create one `Account` object and one `SavingsAccount` object.  
* Declare two pointer varialbes (`pAcc` and `pSavAcc`) of type `Account` pointer, one bound to the `Account` object and the other bound to the `SavingsAccount` object.  
* Paste and then execute the code:
```cpp
      //Add code here to declare and initialize the variables
      cout << "Dynamic binding" << endl;  
      cout << "====================" << endl;  
      pAcc->viewAccount();  
      cout << endl;  
      pSavAcc->viewAccount();  
      cout << endl;  
      cout << "Static binding" << endl;  
      cout << "====================" << endl;  
      pAcc->showAccountType();  
      cout << endl;  
      pSavAcc->showAccountType();
```
* Build the solution and run `main.exe` from the terminal.  
* Take screenshots of the code and output. Put them under the heading **`task1`** in the document **`StudentName_Lab10.doc`.**

## Task 2: 
## Copy The Files from Lab8
* Create a new project names `StockManagementsystem`.
* Copy the files `stock.h`, and `stock.cpp` from lab 9 and add them into this project.
  
* **Modify `stock.h`:**  
  * Open your `stock.h` file.  
  * Add the prototype for the template void member function `adjustPriceByPercentage` under the public section of the `Stock` class.  
  * This should allow handling of different numeric types such as `int`, `float`, and `double`.  
* **Implement the Function in `stock.cpp`:**  
  * Open `stock.cpp` where the `Stock` class functions are defined.  
  * Implement the `adjustPriceByPercentage` template function. This function should:  
    * Update the `share_val` by:   
      `share_val += share_val * (percentage / 100);`  
    * Update the total worth (`total_worth`) by calling `calculateTotalShareValue()`.  
    * Print out debug information to confirm the function's operation.  
      debug output:  
      `cout << "[Template] Adjusted Share Value: " << share_val << endl;`  
      `cout << "[Template] Total Worth: " << total_worth << endl;`  
* In the `main()` function:  
  * Instantiate a `Stock` object named `apple` with the company name "Apple Inc.", 100 shares, and a share price of 150.5.  
  * Call the `show()` on the `apple` object.  
  * Call the `adjustPriceByPercentage` function on the `apple` object with an argument of `10.0` to increase the share price by 10% (double).  
  * Call the `show()` on the `apple` object.  
  * Call the `adjustPriceByPercentage` function again on the `apple` object, this time with an argument of `-5.0f` to decrease the share price by 5% (float).  
  * Call the `show()` on the `apple` object.
  * Call the `adjustPriceByPercentage` function again on the `apple` object, this time with an argument of `2` to increase the share price by 2% (int).  
  * Call the `show()` on the `apple` object.  
* Save all files.  
* Build the solution and run `main.exe` from the terminal.  
* Take screenshots of the code and output. Put them under the heading **`task2`** in the document **`StudentName_Lab10.doc`.**
