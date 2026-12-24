# Namespaces #056

---

**Topic area:** C++
**Reading time:** approx. 2–4 minutes

## Overview

Welcome to C++ topic #056: **Namespaces #056**. This guide explores a core concept in modern C++ programming, covering cpp with practical examples you can compile and run today.

## Code Example

cpp
#include <iostream>

class Rectangle {
public:
    Rectangle(int w, int h)
        : width(w), height(h) {}

    int area() const {
        return width * height;
    }

private:
    int width;
    int height;
};

int main() {
    Rectangle rect(10, 5);
    std::cout << "Area: " << rect.area() << '\n';
    return 0;
}
```

## Key Points

A simple class with a constructor, a const method, and private data members.

---

*This is file `cplusplus_056.md` in the C++ programming series.*


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.


Additional context paragraph 1: exploring related ideas and best practices.
