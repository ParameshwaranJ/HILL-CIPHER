# HILL CIPHER
HILL CIPHER
EX. NO: 3 AIM:
 

IMPLEMENTATION OF HILL CIPHER
 
## To write a C program to implement the hill cipher substitution techniques.

## DESCRIPTION:

Each letter is represented by a number modulo 26. Often the simple scheme A = 0, B
= 1... Z = 25, is used, but this is not an essential feature of the cipher. To encrypt a message, each block of n letters is  multiplied by an invertible n × n matrix, against modulus 26. To
decrypt the message, each block is multiplied by the inverse of the m trix used for
 
encryption. The matrix used
 
for encryption is the cipher key, and it sho
 
ld be chosen
 
randomly from the set of invertible n × n matrices (modulo 26).


## ALGORITHM:

STEP-1: Read the plain text and key from the user. STEP-2: Split the plain text into groups of length three. STEP-3: Arrange the keyword in a 3*3 matrix.
STEP-4: Multiply the two matrices to obtain the cipher text of length three.
STEP-5: Combine all these groups to get the complete cipher text.

## PROGRAM 
```
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int key[3][3];

int gcd(int a, int b) {
    return b == 0 ? a : gcd(b, a % b);
}

/* Determinant of the 3x3 key matrix, reduced modulo 26 */
int determinant() {
    int d = key[0][0] * (key[1][1] * key[2][2] - key[1][2] * key[2][1])
          - key[0][1] * (key[1][0] * key[2][2] - key[1][2] * key[2][0])
          + key[0][2] * (key[1][0] * key[2][1] - key[1][1] * key[2][0]);
    return ((d % 26) + 26) % 26;
}

int main() {
    char text[200], keyword[50], plain[200], cipher[200];
    int n = 0, k = 0, len;

    printf("Enter the plain text: ");
    fgets(text, sizeof(text), stdin);
    printf("Enter the 9-letter keyword: ");
    fgets(keyword, sizeof(keyword), stdin);

    /* keep only letters of the keyword, uppercase */
    char kw[50];
    for (int i = 0; keyword[i]; i++)
        if (isalpha((unsigned char)keyword[i]))
            kw[k++] = toupper((unsigned char)keyword[i]);
    kw[k] = '\0';
    if (k != 9) {
        printf("Keyword must contain exactly 9 letters for a 3x3 matrix.\n");
        return 1;
    }

    /* arrange keyword in 3x3 matrix (A=0 ... Z=25) */
    for (int i = 0; i < 9; i++)
        key[i / 3][i % 3] = kw[i] - 'A';

    /* key must be invertible modulo 26 */
    if (gcd(determinant(), 26) != 1) {
        printf("Key matrix is not invertible modulo 26. Choose another keyword.\n");
        return 1;
    }

    /* clean plain text: uppercase letters only, pad with X to a multiple of 3 */
    for (int i = 0; text[i]; i++)
        if (isalpha((unsigned char)text[i]))
            plain[n++] = toupper((unsigned char)text[i]);
    while (n % 3 != 0)
        plain[n++] = 'X';
    plain[n] = '\0';
    len = n;

    printf("\nKey matrix:\n");
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++)
            printf("%2d ", key[i][j]);
        printf("\n");
    }

    /* encrypt each group of three letters: C = K * P (mod 26) */
    for (int i = 0; i < len; i += 3) {
        for (int r = 0; r < 3; r++) {
            int sum = 0;
            for (int c = 0; c < 3; c++)
                sum += key[r][c] * (plain[i + c] - 'A');
            cipher[i + r] = (sum % 26) + 'A';
        }
    }
    cipher[len] = '\0';

    printf("\nPrepared text : %s\n", plain);
    printf("Cipher text   : %s\n", cipher);
    return 0;
}
```
## OUTPUT
<img width="528" height="388" alt="image" src="https://github.com/user-attachments/assets/c6b1fb07-4a8b-4fbf-a5ff-52d79135e3d2" />

## RESULT
