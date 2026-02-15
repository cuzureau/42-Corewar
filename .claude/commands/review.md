Review the file: $ARGUMENTS

Perform a thorough code review by analyzing the following aspects:

## 1. Bugs & Logic Errors
- Identify potential bugs, off-by-one errors, null pointer dereferences, memory leaks, use-after-free
- Check for uninitialized variables and undefined behavior
- Verify return values are properly checked

## 2. Memory Management
- Check every `malloc` has a corresponding `free`
- Look for double frees and dangling pointers
- Verify buffer sizes and bounds checking

## 3. Security
- Look for buffer overflows, format string vulnerabilities, integer overflows
- Check for command injection or unsafe input handling

## 4. Code Quality
- Readability and naming conventions
- Function length and complexity (flag functions > 25 lines)
- Dead code or unreachable branches
- Compliance with 42 Norm if applicable (max 5 functions per file, max 25 lines per function, etc.)

## 5. Performance
- Unnecessary allocations or copies
- Algorithmic inefficiencies

## Output Format

For each finding, report:
- **Severity**: CRITICAL / WARNING / INFO
- **Line(s)**: exact line number(s)
- **Issue**: short description
- **Suggestion**: how to fix it

End with a summary: total findings by severity and an overall quality score from 1 to 10.
