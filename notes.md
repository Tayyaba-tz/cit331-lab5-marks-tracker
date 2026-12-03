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