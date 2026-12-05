## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1 | D2 | D3 | D5 | D4 |

## Hoisting

Error: playground.js:2 Uncaught ReferenceError: Cannot access 'isPass' before initialization

Difference: The declaration of function can be called before actual function because js reads the whole script and make a mind map of the whole code. It knows that the function is present in its mind map, so it doesn't give error.
Whereas, the arrow functions doesn't include in the mid map of js. So, it gives error.

## Objects and JSON (Task 2)
 
1. G2 and G3 look similar. Why did only G3 change the original object?
- In G2, { ...record } makes a new object and copies the properties of record into it.
- Changing copy.obtained changes the new object only. The original record.obtained stays the same.
- In G3, same = record does not make a new object. Both variables point to the same object in memory.
- So, when we change same.obtained, the value in record.obtained also changes.

2. Why is F2 undefined, and how would you fix it?
F2 is undefined because the broken object is accessing arrow function. We can fix it by chnaging the arrow function into normal function:
const broken = {
    label: "arrow",
    read() {
        return this.label;
    }
};

3. When is ?? better than || ?
- ?? is better when we want to use the default value only if the value is null or undefined.
- || uses the default value for any falsy value, such as 0, false, or an empty string.

4. Which error name did JSON.parse produce for single-quoted text?
- It produces a SyntaxError.
- JSON requires double quotes around property names and text values. Single quotes are not valid in JSON.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
- JSON.stringify() changes an object or array into a JSON text string.
- JSON.parse() changes the saved JSON text back into a JavaScript object or array.

## Sorting 

When we use records directly instead of [...records], the sort() method changes the original array. This means that sorting the records in the view also changes the actual data, so records[0].id is no longer 1. Using [...records] creates a copy and keeps the original data unchanged.

## Testing form behavior

All features were tested

## Validation

Anchor "^" matters because it checks the validation of a field from the start.

## Testing backup tools

All features of backup were tested successfully.

## Storage and Security

1. Why did the hostile record not appear?
- The hostile record contained a malicious HTML tag in the course name.
- When the page loaded, JavaScript checked the saved records.
- The validation rejected the record because its course name was not valid.
- The valid CIT331 record passed the validation and appeared on the page.

2. Which two defences protected you: validating on load, and textContent?
Two defences protected the website:
- Validating on load: JavaScript checked the saved data before using it. It rejected invalid or harmful records.
- textContent: It displays user input as normal text instead of treating it as HTML code. This prevents malicious HTML and scripts from running on the page.

3. Why is validating on the client alone never enough?
- Client-side validation can be bypassed by attackers.
- Attackers can change data using DevTools or send harmful data directly to the server.
- Therefore, the server must also validate all received data before saving or using it.
- We should never trust user input, even if it passes client-side validation.

## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | `double(4)` gave `undefined`, expected 8 | The arrow function has no return, so the result of `n * 2` is thrown away. | Add `return n * 2` |
| 2 | `sortNumbers([10, 9, 100, 1])` gave `[1,10,100,9]`, expected `[1,9,10,100]` | `sort()` has no compare function so it is sorting items as text | Add a numeric compare function: `.sort((a, b) => a - b)` |
| 3 | `isPass(50)` gave `false`, expected `true` | `>` only check greater than 50, and doesn't include 50 | Use `percentage >= 50` |
| 4 | `total([1, 2, 3])` gave `null`, expected 6 | The loop uses `i <= numbers.length`, so it reads one index past the end | Use `i <= numbers.length-1` |
| 5 | `average([])` crashed with "Reduce of empty array with no initial value" | `reduce` has no starting value, and an empty array also means dividing by 0. | Add if-condition to return 0 for an empty array and give `reduce` an initial value of 0: `if (numbers.length === 0) return 0;` then `numbers.reduce((sum, n) => sum + n, 0) / numbers.length` |
| 6 | `removeId(..., 1)` gave `[{id:1},{id:1}]`, expected `[{id:2}]` | `item.id = id` is an assignment, not a comparison. It overwrote every id with 1 and was always true | Compare and keep the others: `item.id !== id` |
| 7 | `cheapNames` gave `undefined`, expected `["Tea"]` | `forEach` always returns `undefined` and doesn't build a new array. | Use `map`: `.filter(i => i.price < 100).map(i => i.name)` |
| 8 | `withMarks` gave `[9,9]`, expected `[9,5]` | `const copy = record` doesn't copy anything. Both names point to the same object, so the original changed too. | Make a real copy: `const copy = { ...record };` |
| 9 | `parseOrEmpty("not json")` threw "Unexpected token", expected `[]` | `JSON.parse` throws a SyntaxError on invalid text and nothing catches it. | Wrap it: `try { return JSON.parse(text); } catch { return []; }` |
| 10 | `isCourseCode("CIT3315")` gave `true`, expected `false` | The regex has no anchors, so it matches `CIT331` inside the longer string. | Add anchor at both ends: `/^[A-Z]{3}\d{3}$/` |