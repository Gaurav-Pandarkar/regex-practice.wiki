# Regular Expression:
A regular expression, often abbreviated as "regex" or "regexp," is a sequence of characters that forms a search pattern. It's used mainly for pattern matching within strings. Regular expressions are widely used in programming languages, text editors, command-line utilities, and other tools where pattern matching is required
In essence, regular expressions provide a flexible way to search for, find, and manipulate text based on certain patterns or rules. They can be simple or complex, depending on the requirements of the pattern you're trying to match.

## Uses of Regular Expression:
1.Validate input data (such as email addresses, phone numbers, or passwords) by checking if they match a specific pattern.
2.Search for specific patterns within a larger body of text.
3.Replace text that matches a pattern with another string.
4.Extract specific information from text based on a pattern.

## 10 Examples of Regular Expression:

1.Username :
* The username must be between 3 and 16 characters in length.
* The username must contain only alphanumeric characters and underscores.
* Username should have only small letters and digits
* Regular Expression = : [a-z0-9_]{3,16}

2.Password :
* Password Should be minimum of 8 character
* Password Should have atleast 1 capital letter
* Password Should have 1 small letter
* Password Should have atleast 1 special characterfrom => @, _ ,-
* Regular Expression = : [a-zA-Z]{8,15}[@,-,_]

3.First Name :

* Any uppercase or lowercase letter.
* The length of the first name to be between 2 and 30 characters.
* Regular Expression = [A-Za-z]{2,30}

4.Email :
* Have a minimum of 3 to 50 characters.
* Should be all lowercase letters.
* Include the "@" and "." special characters.
* Regular Expression = [a-z]{3,50}(@)[a-z]{3,50}(.)[a-z]{2,3}

5.For age
* Age Should be Positive Integer
* Age is between 0 to 120
* Regular Expression = [0-9]{0,120}

6.Mobile Number (with country code):
* Mobile Number should be positive integer.
* Mobile Number size is 10 digits preceded by a country code.
* Regular Expression: ^+[0-9]{1,3}-[0-9]{10}$

7.Date of Birth (revised format):
* Format: DD/MM/YYYY
* Regular Expression: \d{2}/\d{2}/\d{4}

8.Zip code:
* ^ asserts the start of the string.
* \d{6} matches exactly 6 digits (0-9).
* $ asserts the end of the string.
* Regular Expression:  ^\d{6}$

9. For Currency Code:
* Should be a three-letter uppercase code (e.g., USD, EUR).
* Regular Expression = [A-Z]{3}

10:Account Number :
* Matches between 8 to 12 digits.
* Regular Expression = d{8,12}  give me another examples means except above examples

