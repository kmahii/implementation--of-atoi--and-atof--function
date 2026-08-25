This project implements custom versions of the `atoi()` and `atof()` functions in C without using the standard library conversion functions.   

1, Start run time the string from the first character.  
2, Skip leading spaces and tabs.     
3, Check whether the number has a `-` or `+` sign.   
4, Read each digit while it is between `0` and `9`.    
5, Convert each character into its numeric value using.   
   s[i] - '0'
6, Build the integer using:
  r = r * 10 + digit
7, Apply the sign to the final result.
8, Print the converted integer.

For the input:
-1234
if(s[i]=='-')
it may get to make it into -1 .
The digits are processed one by one:
 1
 2
 3
 4

The result is built as:
((1 × 10 + 2) × 10 + 3) × 10 + 4
input= 1234;

Finally, the negative sign is applied.


The custom `my_atof()` function converts a numeric string into a floating-point value.
steps for atof :
1. Start run time the string.
2. Skip leading spaces and tabs.
3. Check for `+` or `-`.
4. Process the digits after the decimal point.
5. Use decimal place values such as:
   `0.1`, `0.01`, `0.001`
6. Add the integer and fractional parts.
7. Apply the sign.

intput to given:
`123.45`
The integer part is:
`123`
The fractional part is:
`0.45`
Therefore:
`123 + 0.45 = 123.45`






