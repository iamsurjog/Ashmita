## Terms:
- Plaintext: the message you are sending
- Ciphertext: The encoded message being sent
- Encryption: plaintext -> ciphertext
- Decryption: ciphertext -> plaintext
- Key: helps you decrypt the ciphertext

## Caesar's cipher
- Encryption: ciphertext = ( plaintext + key ) % 26
- Decryption: plaintext = (ciphertext - key) % 26
## Vigenere cipher
- Plaintext -> "hello my name is sujatro"
- Key -> "ashmita"
- Encryption: ciphertext = ( plaintext + key ) % 26
- Decryption: plaintext = (ciphertext - key) % 26

| h   | e   | l   | l   | o   | m   | y   | n   | a   | m   | e   | i   | s   | s   | u   | j   | a   | t   | r   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| a   | s   | h   | m   | i   | t   | a   | a   | s   | h   | m   | i   | t   | a   | a   | s   | h   | m   | i   |
| h   | w   | s   | x   | w   | f   | y   | n   | s   | t   | q   | q   | l   | s   | u   | a   | h   | f   | z   |


A -> 0
B -> 1
C -> 2
D -> 3
E -> 4
F -> 5
G -> 6
H -> 7
I -> 8
J -> 9
K -> 10
L -> 11
M -> 12
N -> 13
O -> 14
P -> 15
Q -> 16
R -> 17
S -> 18
T -> 19
U -> 20
V -> 21
W -> 22
X -> 23
Y -> 24
Z -> 25