## Question 1

The num1 and num2 are inputed as string, so it used string concatenation instead of number addition.

## Question 2

I'll fix it by converting both the num1 and num2 back to number, so that the result will be correct.

let num1 = Number(document.getElementById("num1").value);
let num2 = Number(document.getElementById("num2").value);
