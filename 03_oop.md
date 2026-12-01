# Python OOP

Object-Oriented Programming (OOP) organizes code around **objects** that combine data (state) and behaviour (methods). It helps structure larger applications into reusable, maintainable components.

## 1. Classes and Objects

- A **class** is a blueprint that defines attributes and methods.
- An **object** is an instance of a class.
- **Attributes** represent state; **methods** represent behaviour.
- `self` refers to the current instance and is passed automatically when an instance method is called.
- `__init__` initializes a newly created object. Technically,`__new__` creates the instance and `__init__` initializes it.

``` python
class BankAccount:
    def __init__(self, account_holder, balance):
        self.account_holder = account_holder
        self.balance = balance

    def display_balance(self):
        print(f"{self.account_holder}: {self.balance}")


account1 = BankAccount("Sam", 1000)
account2 = BankAccount("Alex", 500)

account1.display_balance()
```

Each object has its own instance attributes. Changing `account1.balance` does not change `account2.balance`.

**Remember:** `account1.display_balance()` is conceptually equivalent to `BankAccount.display_balance(account1)`.

## 2. Instance, Class, and Static Methods

| Method          | First Parameter | Works With                        | Typical Use                                         |
| --------------- | --------------- | --------------------------------- | --------------------------------------------------- |
| Instance Method | `self`          | A particular object's state       | Read or update instance attributes                  |
| Class Method    | `cls`           | The class and class-level state   | Alternative constructors or class-wide operations   |
| Static Method   | None            | Neither instance nor class state  | A related utility/helper function                   |

``` python
class Employee:
    company = "Acme"

    def __init__(self, name):
        self.name = name

    def introduce(self):             # instance method
        return f"I am {self.name}"

    @classmethod
    def change_company(cls, name):   # class method
        cls.company = name

    @staticmethod
    def is_valid_name(name):         # static method
        return isinstance(name, str) and bool(name.strip())
```

- Use an instance method when behaviour depends on a particular object.
- Use a class method when behaviour needs the class (`cls`), often to create objects in an alternative way.
- Use a static method for a utility logically related to the class but independent of its state.

## 3. Encapsulation and Access Conventions

**Encapsulation** means keeping data and the operations that work on it together, while controlling how that data is accessed or modified.

Python uses naming conventions rather than strict access modifiers:

- `name` — public; intended for normal external use.
- `_name` — protected-style convention; signals that it is intended for internal or subclass use.
- `__name` — triggers **name mangling** inside a class to reduce accidental name clashes.

``` python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    @property
    def balance(self):
        return self.__balance

    @balance.setter
    def balance(self, amount):
        if amount < 0:
            raise ValueError("Balance cannot be negative")
        self.__balance = amount
```

``` python
account = BankAccount(100)
print(account.balance)  # getter

account.balance = 200    # setter
```

- `@property` lets callers use method-backed behaviour with attribute syntax.
- A setter can validate or control updates.
- Double underscore does **not** make an attribute truly private or secure. Python mangles `__balance` to a name like `_BankAccount__balance`; direct access is still technically possible, but should generally be avoided.

**Interview point:** A single underscore is a convention. Double underscore invokes name mangling; it is not an access-control security feature.

## 4. Inheritance

**Inheritance** lets a child class reuse and extend the attributes and methods of a parent class. It represents an **IS-A** relationship.

``` python
class Employee:
    def __init__(self, name):
        self.name = name

    def work(self):
        print("Working")


class Developer(Employee):
    def __init__(self, name, language):
        super().__init__(name)
        self.language = language

    def work(self):  # method overriding
        print(f"Writing {self.language} code")
```

- `Developer` inherits from `Employee`.
- `super()` calls the next implementation in the method resolution order (MRO). It is commonly used to reuse parent initialization or behaviour.
- **Method overriding** happens when a child class provides its own implementation of an inherited method.

Common inheritance forms:

- **Single:** One child inherits from one parent.
- **Multilevel:** A class inherits from a child class, forming a chain.
- **Multiple:** One class inherits from more than one parent.
- **Hierarchical:** Multiple child classes inherit from one parent.
- **Hybrid:** A combination of inheritance forms.

### Method Resolution Order (MRO)

When a method is looked up, Python follows the class's MRO. Python uses C3 linearization to produce a consistent order, including with multiple inheritance.

``` python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print(D.mro())
# D -> B -> C -> A -> object
```

`super()` follows this MRO; it does not simply mean "call my direct parent."

## 5. Polymorphism

**Polymorphism** means the same interface or operation can produce different behaviour depending on the object.

### Method overriding

Different subclasses can implement the same method differently.

``` python
class EmailNotification:
    def send(self):
        print("Sending email")


class SMSNotification:
    def send(self):
        print("Sending SMS")


def notify(notification):
    notification.send()
```

Both objects work with `notify()` because both provide `send()`.

### Duck typing

Python often cares about what an object can do rather than its exact class:

> If an object supports the required operation, it can be used.

The `EmailNotification` and `SMSNotification` classes above do not need a shared parent for `notify()` to work. They only need to provide `send()`.

### Operator overloading

Special methods let user-defined objects work with built-in operators.

- `__eq__` defines behaviour for `==`.
- `__add__` defines behaviour for `+`.
- `__len__` defines behaviour for `len(obj)`.

## 6. Abstraction

**Abstraction** exposes the essential operations while hiding implementation details. Callers use a clear contract without needing to know how the work is performed.

Python supports abstract base classes through the `abc` module.

``` python
from abc import ABC, abstractmethod

class Notification(ABC):
    @abstractmethod
    def send(self):
        pass


class EmailNotification(Notification):
    def send(self):
        print("Sending email")


class SMSNotification(Notification):
    def send(self):
        print("Sending SMS")
```

- `ABC` marks the class as an abstract base class.
- `@abstractmethod` declares a method that concrete subclasses must implement.
- An abstract class with unimplemented abstract methods cannot be instantiated.
- A concrete subclass must implement the required abstract methods before it can be instantiated.

**Important:** An abstract method defines the required contract. It is not itself the hidden implementation.

## 7. Composition vs Inheritance

| Inheritance | Composition |
| ---------------------------------- | ------------------------------------ |
| Represents an **IS-A** relationship | Represents a **HAS-A** relationship |
| A class derives from another class | An object contains or uses another object |
| Useful for a genuine subtype relationship | Useful for combining independent responsibilities |

Example: a `Developer` **is an** `Employee`; a `Car` **has an** `Engine`.

``` python
class Engine:
    def start(self):
        print("Engine started")


class Car:
    def __init__(self, engine):
        self.engine = engine

    def start(self):
        self.engine.start()
```

Composition often makes systems more flexible because components can be replaced or configured independently. Do not use inheritance only to reuse a few methods.

## 8. Magic (Dunder) Methods

Dunder means **double underscore**. These special methods let custom objects integrate with Python language features and built-ins.

| Method     | Purpose                                                        |
| ---------- | -------------------------------------------------------------- |
| `__init__` | Initialize an instance                                         |
| `__str__`  | User-friendly string representation (`str(obj)`, `print(obj)`) |
| `__repr__` | Developer-oriented representation (`repr(obj)`)                |
| `__len__`  | Behaviour for `len(obj)`                                       |
| `__eq__`   | Behaviour for `obj1 == obj2`                                   |
| `__add__`  | Behaviour for `obj1 + obj2`                                    |
| `__call__` | Allows an instance to be called like a function                |

``` python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def __str__(self):
        return f"{self.name}: Rs. {self.price}"

    def __eq__(self, other):
        if not isinstance(other, Product):
            return NotImplemented
        return self.name == other.name and self.price == other.price
```

Prefer `__str__` for a readable display and `__repr__` for a useful debugging representation.

## 9. SOLID Principles

SOLID is a set of five design principles that help make object-oriented systems easier to maintain and extend.

1. **S — Single Responsibility Principle (SRP):** A class should have one responsibility or one main reason to change. Avoid combining unrelated responsibilities in one class.

2. **O — Open/Closed Principle (OCP):** Software entities should be open for extension but closed for modification. Add new behaviour without repeatedly changing stable, existing logic.

3. **L — Liskov Substitution Principle (LSP):** A subtype should be usable wherever its base type is expected without breaking the program's expected behaviour or contract.

4. **I — Interface Segregation Principle (ISP):** Prefer small, focused interfaces over large interfaces that force classes to implement methods they do not need.

5. **D — Dependency Inversion Principle (DIP):** High-level code should depend on abstractions/contracts rather than directly depending on low-level concrete implementations.

## 10. Putting the Concepts Together: Notification Service

A notification service should send a notification without needing to know whether it is email, SMS, or push.

``` python
from abc import ABC, abstractmethod

class Notification(ABC):
    @abstractmethod
    def send(self):
        pass


class EmailNotification(Notification):
    def send(self):
        print("Sending notification via Email")


class SMSNotification(Notification):
    def send(self):
        print("Sending notification via SMS")


class NotificationService:
    def send_service(self, notification):
        notification.send()


service = NotificationService()
service.send_service(EmailNotification())
service.send_service(SMSNotification())
```

To add another channel, implement the same contract:

``` python
class PushNotification(Notification):
    def send(self):
        print("Sending notification via Push")
```

`NotificationService` does not need to change. It relies on the `send()` contract, while each notification object provides its own implementation.

This example demonstrates:

- **Abstraction:** The `Notification` contract defines `send()`.
- **Inheritance:** Concrete notification classes inherit from `Notification`.
- **Overriding and polymorphism:** Each class implements `send()` differently.
- **Composition:** The service uses a notification object rather than inheriting from it.
- **OCP:** A new notification type can be added without modifying the service.
- **DIP:** The service works with the abstraction/contract, not a specific notification class.

### Where does Factory Pattern fit?

A **Factory Pattern** can be added when object creation needs to be
centralized.

- The factory decides which concrete notification object to create.
- The service still receives a notification object and calls `send()`.
- The factory hides **object creation**; abstraction and polymorphism hide the concrete implementation from the service.

These are complementary ideas, not competing alternatives.

## Interview Takeaways

- Be ready to explain `self`, `cls`, `super()`, and the difference between instance, class, and static methods.
- Know that Python's `_name` and `__name` are conventions/name mangling, not Java-style access modifiers.
- Explain inheritance as IS-A and composition as HAS-A.
- Distinguish abstraction (expose a contract) from encapsulation (bundle data and control access).
- Understand duck typing: behaviour matters more than exact type.
- Explain why depending on an interface/contract makes code easier to extend and test.
- Give a practical example of adding a new implementation without changing the code that uses it.
