# Backend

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
<img width="985" height="858" alt="image" src="https://github.com/user-attachments/assets/fa24d21e-9a56-4d03-acad-d9de302a3c1c" />

# Front-end
<img width="790" height="522" alt="image" src="https://github.com/user-attachments/assets/3eb08550-d75c-4e5d-93d9-b8a795317f78" />
<img width="1089" height="982" alt="image" src="https://github.com/user-attachments/assets/b91ec68a-0c39-4b51-b652-83a7209740a5" />
