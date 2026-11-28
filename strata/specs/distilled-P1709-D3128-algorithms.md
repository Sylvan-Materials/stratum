## 1. Strict Grounding & Anti-Hallucination Rules (Mandatory)
- **Zero External Invention:** Extract grammar rules, standard library names, headers, and `__cpp_*` feature-test macros **exclusively** from the provide ... (truncated)
### Core Grammar & Syntax Rules
- **Operators:** `+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Expressions:** 
  - Arithmetic expressions: `(expr1 + expr2) * expr3`
  - Logical expressions: `(expr1 && expr2) || !expr3`
  - Conditional expressions: `cond ? expr1 : expr2`
- **Declarations:**
  - Variable declarations: `int x; double y = 3.14;`
  - Function declarations: 
    ```cpp
    void foo(int a, int b);
    template <typename T>
    T bar(T value) { return value * 2; }
    ```
- **Control Structures:** 
  - If statements: `if (condition) statement; else if (another_condition) another_statement;`
  - For loops: `for (init; condition; increment) loop_body;`
  - While loops: `while (condition) loop_body;`

### Compiler Traps & Ill-Formed Constructs
- **shall not:** 
  - Use of deprecated features like `auto_ptr`.
  - Mixing `const` and non-`const` references in function parameters.
- **ill-formed:**
  - Using `goto` statements for control flow.
  - Declaring variables with the same name in different scopes without proper scoping rules.

### Standard-Year Purity Rules
- Avoid using legacy C++ template metaprogramming patterns like SFINAE (Substitution Failure Is Not An Error) and type traits that are superseded by concepts introduced in this chapter.

### Feature-Test Macros & Header Requirements
- **Headers:**
  - `<concepts>`
  - `<iterator>`
  - `<algorithm>`
- **Feature-Test Macros:**
  - `__cpp_concepts`
  - `__cpp_lib_ranges`

