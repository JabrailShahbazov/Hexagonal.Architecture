# Hexagonal Architecture

This project demonstrates the principles of Hexagonal Architecture (also known as Ports and Adapters). Hexagonal Architecture is a design pattern that emphasizes separation of concerns, making applications easier to maintain, test, and adapt to different technologies.

## Key Concepts

- **Domain/Core**: Contains the business logic and rules. It is independent of external frameworks and technologies.
- **Ports**: Interfaces that define how the core interacts with the outside world (e.g., services, repositories).
- **Adapters**: Implementations of ports that connect the core to external systems (e.g., databases, web APIs, user interfaces).

## Benefits

- Decouples business logic from infrastructure and frameworks
- Improves testability and maintainability
- Facilitates swapping technologies with minimal impact on the core

## Structure

Typical folder structure:

```
/hexagonal-architecture
  /core        # Domain logic
  /ports       # Interfaces
  /adapters    # Implementations (e.g., database, web)
  /app         # Application entry points
```

## Getting Started

1. Clone the repository
2. Install dependencies
3. Run the application

## Usage

Modify or extend adapters to integrate with new technologies without changing the core logic.

## References

- [Hexagonal Architecture on Martin Fowler](https://martinfowler.com/bliki/HexagonalArchitecture.html)
- [Alistair Cockburn: Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)

---

Feel free to customize this README to fit your specific implementation and technology stack.
