# Ex-4 Rail-Fence-Program

# IMPLEMENTATION OF RAIL FENCE – ROW & COLUMN TRANSFORMATION TECHNIQUE

# AIM:

# To write a C program to implement the rail fence transposition technique.

# DESCRIPTION:

In the rail fence cipher, the plain text is written downwards and diagonally on successive "rails" of an imaginary fence, then moving up when we reach the bottom rail. When we reach the top rail, the message is written downwards again until the whole plaintext is written out. The message is then read off in rows.

# ALGORITHM:

STEP-1: Read the Plain text.
STEP-2: Arrange the plain text in row columnar matrix format.
STEP-3: Now read the keyword depending on the number of columns of the plain text.
STEP-4: Arrange the characters of the keyword in sorted order and the corresponding columns of the plain text.
STEP-5: Read the characters row wise or column wise in the former order to get the cipher text.

# PROGRAM
```
#include <string.h> 
int main() 
{ 
    char s[100]; 
    int i; 
    printf("Enter Plain Text: "); 
    scanf("%s", s); 
    printf("Cipher Text: "); 
    for(i = 0; i < strlen(s); i += 2) 
        printf("%c", s[i]); 
    for(i = 1; i < strlen(s); i += 2) 
        printf("%c", s[i]) 
   return 0; 
} 

```
# OUTPUT

<img width="257" height="117" alt="image" src="https://github.com/user-attachments/assets/22edc25d-fdee-48c7-b94f-60972d8e751c" />


# RESULT
Thus, the program was successfully executed.

