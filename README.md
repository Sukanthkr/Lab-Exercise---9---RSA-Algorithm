# Lab-Exercise---9---RSA-Algorithm

## AIM : 
To Implement RSA Encryption Algorithm in Cryptography

## PROCEDURE:
**Step 1: Design of RSA Algorithm**

1. RSA is based on the mathematical difficulty of factoring large prime numbers.
2. Select two large prime numbers (p and q).
3. Generate a public key for encryption and a private key for decryption.
4. Use modular arithmetic to perform encryption and decryption.

**Step 2: Implementation in Python or C**

1. Implement the RSA algorithm using Python or C.
2. Perform key generation using large integer calculations.
3. Encrypt the plaintext using the public key.
4. Decrypt the ciphertext using the private key.
5. Use suitable libraries for modular arithmetic if required.

## PROGRAM:
```
# RSA Algorithm in Python

# Step 1: Select two prime numbers
p = 3
q = 11

# Step 2: Calculate n
n = p * q

# Step 3: Calculate Euler's Totient
phi = (p - 1) * (q - 1)

# Step 4: Select public key
e = 3

# Step 5: Calculate private key
d = 7

# Display keys
print("Public Key:", (e, n))
print("Private Key:", (d, n))

# Step 6: Read message
message = int(input("Enter message (number): "))

# Encryption
cipher = pow(message, e, n)
print("Encrypted Message:", cipher)

# Decryption
decrypted = pow(cipher, d, n)
print("Decrypted Message:", decrypted)
```
## OUTPUT:
<img width="1162" height="1018" alt="{B9F3FB74-FA4A-4D8E-8431-57FFAFE6F29E}" src="https://github.com/user-attachments/assets/a56f5034-e560-4eab-afac-fda46d097661" />

## RESULT:
Thus, the program is executed successfully.
