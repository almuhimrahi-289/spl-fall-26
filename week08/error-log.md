Lab Topic:Strings

problem                   error
1)Count a word           1)Got 1 for 'the cat and the'
2)remove                 2)some old letters stayed at the end
3)Max character          3)got m for "mmmttssarrrDDd"
4)reverse words          4)got "ydnA si eman yM"


How did i fix it:
1)I checked the word only after a space.Now I check at \0 also.
2)I forgot to end the new string.Added s[k]='\0'
3)D and d were counted separately,Made all letters small first.
4)only the full string was reversed.Then I reversed every word again.