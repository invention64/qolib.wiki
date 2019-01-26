### qol_num
A union that contains an int, float, long long int, double\
Used by many qolib functions

### qol_cab (char * msg)
Stands for Crash and Burn. Prints the msg to stderr and exits the program.

### stopwatch (int (*f)(), double test_num)
Takes in a pointer to function of from int f(double n)\
the return should refer to the success of the function\
Times the function in question\
returns an array of qol_num containing the result of the function and the time elapsed as a double

### print_array(int * i)
Just prints an array of ints
