# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:

```
#include <stdio.h>

long long power(long long base, long long exp, long long mod)
{
    long long result = 1;

    while (exp > 0)
    {
        result = (result * base) % mod;
        exp--;
    }

    return result;
}

int main()
{
    long long P, G, a, b;
    long long x, y, ka, kb;

    printf("Enter Prime Number (P): ");
    scanf("%lld", &P);

    printf("Enter Primitive Root (G): ");
    scanf("%lld", &G);

    printf("Enter Private Key of Alice: ");
    scanf("%lld", &a);

    printf("Enter Private Key of Bob: ");
    scanf("%lld", &b);

    x = power(G, a, P);
    y = power(G, b, P);

    ka = power(y, a, P);
    kb = power(x, b, P);

    printf("\nAlice Public Key: %lld", x);
    printf("\nBob Public Key: %lld", y);

    printf("\n\nAlice Shared Key: %lld", ka);
    printf("\nBob Shared Key: %lld", kb);

    if (ka == kb)
        printf("\n\nKey Exchange Successful!");

    return 0;
}

```


## Output:
<img width="1250" height="715" alt="image" src="https://github.com/user-attachments/assets/f34def36-26ea-4b17-ab1d-0351b5a36ca9" />



## Result:
  The program is executed successfully

