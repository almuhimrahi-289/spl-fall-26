# Week 04/error and log
Lab Topic:Strings

      problem         ||          Error
1)  string lenth       1)no error
2)  concatenate        2)Got "is andy" only.First string was gone.
3)  count vowels       3)Got 4 for "Are you READY yet?"it should be 7
4)  count words        4)got 3 "My name is Andy".it should be 4

how did i fix it?
1)
2)I started adding from index 0.Now I start from the end of the first string and put \0 at last.
3)I checked only small a e i o u.Added capital A E I O U too.
4)I counted only spaces.words are spaces +1.Now I count where a new word starts.
