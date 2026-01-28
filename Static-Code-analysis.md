When running tests with coverage enabled, the tool reports metrics for each file and overall. The columns mean:

### % Stmts (Statements)
- Measures how many executable statements in your code were run during tests.  
- **Example:** `console.log(x); if (y) {...}` → each line counts as a statement.  
- `100%` means every statement was executed by at least one test.

### % Branch (Branches)
- Measures coverage of decision points like `if`, `else`, `switch`, ternaries, loops.  
- **Example:** `if (x) { ... } else { ... }` → both branches must run to be fully covered.  
- `100%` means every conditional path was executed.

### % Funcs (Functions)
- Measures how many defined functions were called during tests.  
- `100%` means every function in the file was invoked by at least one test.

### % Lines (Lines)
- Measures how many lines of code were executed.  
- Slightly different from statements in some tools; usually redundant but easier to read.

### Uncovered Line #s
- Lists the line numbers that were **not executed** by any test.  
- Empty means full coverage for that file.

# Backend
It uses V8’s coverage feature, which is the same engine that Node.js and Chrome use to execute JS
<img width="985" height="858" alt="image" src="https://github.com/user-attachments/assets/fa24d21e-9a56-4d03-acad-d9de302a3c1c" />

# Front-end
**Cyclomatic Complexity**

- Cyclomatic complexity measures how many independent paths exist through a function.  
- High complexity indicates that a function has many conditional branches, loops, or logical operators, making it harder to read, test, and maintain.  
- These warnings highlight code that does not follow **SvelteKit best practices**, such as proper navigation handling.  
- Each warning lists the **file and line number** so developers can quickly locate and fix the issue.

**Summary**
| Metric                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| Cyclomatic Complexity    | Number of independent paths through a function; high values = harder to maintain |
| Code Smells              | Patterns that indicate potential problems or violations of best practices   |
| ESLint Warnings          | Specific issues detected, with file and line numbers                        |

- In this run, there are **18 warnings and 0 errors**.  
- Addressing these warnings will improve code quality, maintainability, and adherence to SvelteKit conventions.

<img width="790" height="522" alt="image" src="https://github.com/user-attachments/assets/3eb08550-d75c-4e5d-93d9-b8a795317f78" />
<img width="1089" height="982" alt="image" src="https://github.com/user-attachments/assets/b91ec68a-0c39-4b51-b652-83a7209740a5" />
