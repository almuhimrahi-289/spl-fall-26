Lab Topic:string


problems                Error
1)Reverse string       1)output was empty..
2)uppercase            2)spaces and numbers became strange Strings.
3)Toggle Case          3)All letters became small.
4)sort string          4)Output was empty. 

How did I fix it:
1)I wrote rev[i]=s[len-i].for that first letter became  \0.then i changed to s[len-1-i]
2)I did -32 on every character.now only if it is between 'a' and 'z'.
3)I used two  if.small became capital,then small again changed second if to else if.
4)The loop went till n,so \0 came to the front.Changed to j<n-1.