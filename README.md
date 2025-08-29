# ATM Machine Simulator in C++

A simple ATM (Automated Teller Machine) simulation program built using C++ that demonstrates object-oriented programming concepts and basic banking operations.

## Features

The ATM simulator provides the following functionalities:

- **Account Authentication**: Secure login using account number and PIN
- **Balance Inquiry**: Check current account balance
- **Cash Withdrawal**: Withdraw money with balance validation
- **User Details Display**: View complete account information
- **Mobile Number Update**: Update registered mobile number
- **User-Friendly Interface**: Menu-driven console application

## Project Structure

```
ATM-Machine-C++/
├── MiniProject.cpp     # Main source code file
├── MiniProject.exe     # Compiled executable (ignored in git)
├── .gitignore         # Git ignore file
└── README.md          # Project documentation
```

## Technical Details

### Programming Concepts Used

- **Object-Oriented Programming (OOP)**
  - Class definition and encapsulation
  - Private and public access specifiers
  - Member functions and data members
- **Data Types & Variables**

  - `long int` for account numbers (4 bytes)
  - `string` for name and mobile number
  - `int` for PIN
  - `double` for balance amounts

- **Control Structures**
  - `do-while` loops for menu systems
  - `switch-case` for menu option handling
  - `if-else` for validation and authentication

### Libraries Used

- `<iostream>` - For input/output operations
- `<string>` - For string data type and operations
- `<conio.h>` - For `getch()` function (screen hold functionality)

## Default User Credentials

The application comes with pre-configured user data for testing:

- **Account Number**: 1234567
- **PIN**: 1111
- **Name**: ADITYA
- **Initial Balance**: ₹35,000.90
- **Mobile Number**: 9024916096

## How to Use

1. **Compile the Program**:

   ```bash
   g++ MiniProject.cpp -o MiniProject.exe
   ```

2. **Run the Application**:

   ```bash
   ./MiniProject.exe
   ```

3. **Login Process**:

   - Enter the account number: `1234567`
   - Enter the PIN: `1111`

4. **Available Operations**:
   - Press `1` to check balance
   - Press `2` to withdraw cash
   - Press `3` to view user details
   - Press `4` to update mobile number
   - Press `5` to exit

## Code Structure

### Class Definition

```cpp
class atm {
private:
    long int account_No;
    string name;
    int PIN;
    double balance;
    string mobile_No;

public:
    // Member functions for data operations
    void setData(...);
    long int getAccountNo();
    string getName();
    int getPIN();
    double getBalance();
    string getMobileNo();
    void setMobile(...);
    void cashWithDraw(...);
};
```

### Key Functions

- **`setData()`**: Initialize user account information
- **Getter Functions**: Retrieve private member data
- **`setMobile()`**: Update mobile number with validation
- **`cashWithDraw()`**: Process withdrawal with balance checking

## Features in Detail

### 1. Balance Inquiry

- Displays current account balance
- Real-time balance updates after transactions

### 2. Cash Withdrawal

- Input validation for withdrawal amounts
- Insufficient balance checking
- Automatic balance deduction

### 3. User Details

- Complete account information display
- Account number, name, balance, and mobile number

### 4. Mobile Number Update

- Verification of old mobile number
- Secure update process
- Confirmation messages

## System Requirements

- **Compiler**: Any C++ compiler (GCC, Visual Studio, Code::Blocks, etc.)
- **OS**: Windows/Linux/macOS
- **Standards**: C++11 or later

## Compilation Instructions

### Using GCC

```bash
g++ -o ATM MiniProject.cpp
```

### Using Visual Studio

1. Create a new C++ console application
2. Replace the default code with `MiniProject.cpp`
3. Build and run (Ctrl+F5)

### Using Code::Blocks

1. Create new project → Console Application → C++
2. Replace main.cpp with the provided code
3. Build and run (F9)

## Future Enhancements

Potential improvements for the project:

- [ ] Multiple user account support
- [ ] File-based data persistence
- [ ] Transaction history logging
- [ ] Enhanced security features
- [ ] GUI implementation
- [ ] Database integration
- [ ] PIN change functionality
- [ ] Account creation feature

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**ADITYA**

## Acknowledgments

- Object-oriented programming concepts in C++
- Console-based application development
- Banking system simulation principles

---

**Note**: This is an educational project designed to demonstrate C++ programming concepts and should not be used for actual banking operations.
