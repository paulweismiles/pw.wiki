# UNIX count wc then pipe out 
## regex begins with / ends with

### To count how many lines ends with x,
`grep "y$" xandyUnix.txt | wc -l`

### To count how many lines begins with 1,
`grep "^1" xandyUnix.txt | wc -l`

example:

> 11111111x_x
> 11111223y_y
> 11112333x_x
> 22222222x_x
> 11111111x_x
> 2222222xx_y
> xxxxsdedy_y
> rretewrtq_y
> reetrtete_x