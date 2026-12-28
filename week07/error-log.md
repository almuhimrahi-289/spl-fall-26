Lab Topic:Strings

Problems                   Error
1)Count a character       1)Got 1 for 'a' in "My name is Andy".
2)palindrome              2)"madam" showed Not palindrome.
3)Add digits              3)Got 98 for "I am 20n years old".

How did i fix it:
1)'a' and 'A' were not same for my code.It made both small before checking.
2)I compared s[i] with s[len-i].changed to s[len-1-i].
3)I added ASCII values.Changed to sum=sum+(s[i]-'0');