# Campus Course & Records Manager (CCRM)

A console-based Java SE application to manage Students, Courses, Enrollments/Grades, and File operations (import/export/backup).  
**Main class:** `edu.ccrm.cli.CCRMApp`

This codebase is original and handcrafted for this assignment. It intentionally includes small comments and demonstrations for many syllabus topics (operators, loops, arrays, Streams, NIO.2, exceptions, OOP pillars, Builder/Singleton patterns, enums, lambdas, recursion, nested/inner classes, anonymous classes, etc.).

---

## Prerequisites
- JDK 17+ (tested with 17)  
- Any editor/IDE (Eclipse, IntelliJ, VS Code) or just the command line (PowerShell / CMD)  

---

## Project Structure
- `src/` → Java source files  
- `test-data/` → sample CSVs: `students.csv`, `courses.csv`  
- `out/` → compiled classes (will be created automatically)

---

## How to Run (Command Line - Windows PowerShell/CMD)

### PowerShell
```powershell
# Navigate to project root
Set-Location "C:\path\to\CCRM-starter"

# Create 'out' folder if it doesn't exist
if (!(Test-Path -Path "out")) { New-Item -ItemType Directory -Name "out" }

# Compile all Java files recursively
Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { javac -d out $_.FullName }

# Run the program
java -ea -cp out edu.ccrm.cli.CCRMApp
