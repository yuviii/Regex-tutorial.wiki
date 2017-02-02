


Learn Regex in the easy way
-------------
\d
> This refers the numbers from the 0 to 9 the '\' here indicates it is not the character d.

WildCards (\.)
> There is the concept of a wildcard, which is represented by the . (dot) metacharacter, and can match any single character (letter, digit, whitespace, everything). You may notice that this actually overrides the matching of the period character, so in order to specifically match a period, you need to escape the dot by using a slash \. accordingly.



**matching specific characters**
> There is the method for matching the special characters. for example [abc] match the first character is either a or b or c.

Excluding specific characters
> There may be the case where we may have to exclude the character , for example lets take three string log, dog and bog. lets say we have to get the string not begining with b and ends with og then the pattern will be ,
> [^b]og

**Character ranges**
 >  there is a shorthand for matching a character in list of sequential characters by using the dash to indicate a character range. For example, the pattern [0-6] will only match any single digit character from zero to six, and nothing else. And likewise, [^n-p] will only match any single character except for letters n to p.

> Multiple character ranges can also be used in the same set of brackets, along with individual characters. An example of this is the alphanumeric \w metacharacter which is equivalent to the character range [A-Za-z0-9_] and often used to match characters in English text.

**Catching some zzz's**
So far we learned the ranges and what about the repitition of the characters.
> for eg a{2} this will match the string with 2'a' 
> whaat.
> Some regular exppression engine allow to put the maximum and minimum ranges. for example a{2,5} , this will match the string that has the repition of 5 in max and not less then 2.
> 
This quantifier can be used with any character, or special metacharacters, for example w{3} (three w's), [wxy]{5} (five characters, each of which can be a w, x, or y) and .{2,6} (between two and six of any character).

**Kleene Star or Kleene Plus**
> These quantifiers can be used with any character or special metacharacters, for example a+ (one or more a's), [abc]+ (one or more of any a, b, or c character) and .* (zero or more of any character).

**Characters optional**
> nother quantifier that is really common when matching and extracting text is the ? (question mark) metacharacter which denotes optionality. This metacharacter allows you to match either zero or one of the preceding character or group. For example, the pattern ab?c will match either the strings "abc" or "ac" because the b is considered optional.

> Similar to the dot metacharacter, the question mark is a special character and you will have to escape it using a slash \? to match a plain question mark character in a string.

**whitespace**
> he most common forms of whitespace you will use with regular expressions are the space (␣), the tab (\t), the new line (\n) and the carriage return (\r) (useful in Windows environments), and these special characters match each of their respective whitespaces. In addition, a whitespace special character \s will match any of the specific whitespaces above and is extremely useful when dealing with raw input text.

