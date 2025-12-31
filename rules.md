# Global Rules 

# Design Rules
## DRY (Don't Repeat Yourself)
Try creating modules that can be reused by other parts of the program/project. The goal is to not write absurd amounts of code, but rather, keep things simple so that debugging/troubleshooting/future expansions are easier. One way to do this is by avoiding unnecessary duplicated code.

## KISS (Keep It Simple, Stupid)
Instead of writing complex, obscure or "clever" code, focus on writing simple but elegant solutions that are easy to read and debug. If I look at the code 2-6 months later, with no context of what I was thinking at the time I wrote it, I should be able to understand its purpose almost instantly. 

## SRP (Single Responsibility Principle)
Each class/method should have responsibility for only one particular action.

## Information Hiding
Hide the implementation details of a class/method behind a common interface. Any changes to the implementation should not suppose changes to the rest of the program. Keep a public frontend (public interface for the rest of the program), and hide the rest of the class/method. 