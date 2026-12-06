---
publish: true
created: 2025-08-24T08:16:43.4343+08:00
modified: 2025-09-04T14:35:39.3939+08:00
---
- remember that the **instance variable must be used in the conductor** (do NOT create new local variables and assign values)
- **when calling a method, parentheses must be added** regardless of whether the method has parameters or not)
- in general, **public methods** in a class **cannot** be called from another class unless:
	1. **The class is referenced explicitly** (e.g., `ClassName.method()` for static methods).
	2. **The method is called on an instance** of that class (e.g., `obj.method()` for instance methods).
- && takes precedence over || [[01-Basics#Order of Operation|Operator Precedence]]
- only "new" keyword create new memory address (object)
- Using a variable in a condition does not change the variable itself, for example `if(x / 10 % 2 == 0)` and `while(y > 0)`
- **Generally, `str.substring(str.length())` returns an empty string.** It doesn't throw [[Runtime & Compile-time Errors#^b77118|out of bounds exception]].