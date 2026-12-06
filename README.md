*This project has been created as part of the 42 curriculum by sde-carv.*

# CPP Modules (00 – 09)

## Description

**CPP Modules (00 – 09)** is the C++98 Object-Oriented Programming and Standard Template Library (STL) track of the 42 curriculum. Across ten progressive modules, this repository explores C++ fundamentals, memory and reference semantics, operator overloading, inheritance, polymorphism, exception handling, type casting, templates, STL containers/algorithms, and advanced algorithmic problem solving.

### Key Features

- **Strict C++98 Compliance**: Every exercise compiles with `c++ -Wall -Wextra -Werror -std=c++98`.
- **Orthodox Canonical Form**: Consistent implementation of default constructor, copy constructor, copy assignment operator, and destructor from Module 02 onward.
- **Complete 10-Module Coverage**:
  - **CPP-00**: Namespaces, `stdio` streams, classes, member functions, static members (`megaphone`, `PhoneBook`, `Account`).
  - **CPP-01**: Stack vs. heap allocation, references, pointers to members, file streams (`Zombie`, `Weapon`, `sed` replacement, `Harl`).
  - **CPP-02**: Ad-hoc polymorphism, operator overloading, fixed-point numbers (`Fixed`), and BSP triangle point containment (`Point`, `bsp`).
  - **CPP-03**: Inheritance and diamond-inheritance resolution (`ClapTrap`, `ScavTrap`, `FragTrap`, `DiamondTrap`).
  - **CPP-04**: Subtype polymorphism, abstract classes, interfaces, deep-copy `Brain` (`Animal`, `Dog`, `Cat`, `Materia`).
  - **CPP-05**: Repetition and exception handling (`Bureaucrat`, `Form`, `AForm`, `Intern`, concrete form classes).
  - **CPP-06**: C++ casts (`ScalarConverter`, `Serializer`, `Base`/`A`/`B`/`C` runtime identification).
  - **CPP-07**: Function and class templates (`whatever`, `iter`, `Array<T>`).
  - **CPP-08**: Templated containers, iterators, and algorithms (`easyfind`, `Span`, `MutantStack`).
  - **CPP-09**: Practical STL applications (`BitcoinExchange` with `std::map`, `RPN` with `std::stack`, `PmergeMe` Ford-Johnson merge-insert sort).

## Instructions

### Prerequisites

- A POSIX-compliant OS (Linux or macOS)
- `c++` compiler supporting `-std=c++98` (GCC `g++` or Clang `clang++`)
- `make` (`GNU Make`)

### Compilation & Execution

Each exercise inside each module has its own `Makefile` and standalone executable:

1. Clone the repository:
   ```bash
   git clone https://github.com/Disaster-Loki/CPP-Modules.git
   cd CPP-Modules
   ```

2. Navigate to any module and exercise directory, compile, and run:
   ```bash
   cd CPP-05/ex03
   make
   ./Bureaucrat
   ```
   *(Check the `NAME` variable in the exercise's `Makefile` for the exact binary name, e.g., `megaphone`, `phonebook`, `Fixed`, `btc`, `RPN`, `PmergeMe`.)*

3. Clean build artifacts in an exercise directory:
   ```bash
   make clean
   make fclean
   make re
   ```

## Modules Overview

| Module | Topic | Exercises |
|--------|-------|-----------|
| `CPP-00` | Basics, Classes & I/O Streams | `ex00` – `ex02` |
| `CPP-01` | Memory, Pointers to Members & References | `ex00` – `ex06` |
| `CPP-02` | Ad-hoc Polymorphism & Orthodox Canonical Form | `ex00` – `ex03` |
| `CPP-03` | Inheritance & Diamond Problem | `ex00` – `ex03` |
| `CPP-04` | Subtype Polymorphism, Abstract Classes & Interfaces | `ex00` – `ex02` |
| `CPP-05` | Exceptions & Bureaucratic Form Hierarchy | `ex00` – `ex03` |
| `CPP-06` | C++ Type Casting (`static_cast`, `reinterpret_cast`, `dynamic_cast`) | `ex00` – `ex02` |
| `CPP-07` | C++ Templates (`typename`, class `.tpp` templates) | `ex00` – `ex02` |
| `CPP-08` | Templated Containers & Iterators | `ex00` – `ex02` |
| `CPP-09` | STL Containers & Algorithms (`btc`, `RPN`, `PmergeMe`) | `ex00` – `ex02` |

## Resources

- [cppreference.com (C++98 Standard Reference)](https://en.cppreference.com/w/cpp)
- [learncpp.com — Object-Oriented Programming & Templates](https://www.learncpp.com/)
- [Effective C++ by Scott Meyers](https://www.aristeia.com/books.html)
- [Ford-Johnson Merge-Insertion Sort (CPP-09 `ex02`)](https://en.wikipedia.org/wiki/Merge-insertion_sort)

### AI Usage

AI tools were used occasionally to clarify C++98 compiler diagnostics, virtual inheritance / `dynamic_cast` semantics, and Ford-Johnson sorting edge cases, as well as to structure and write this `README.md`. All C++ source files and exercises were implemented and tested by the author.
