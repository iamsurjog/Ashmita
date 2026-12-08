## Basic Ideas
- Not 100% security
- Difficult for unauthorized users

## Encoding
- ASCII
- Base 64
- UTF-(8, 16)

```mermaid
graph TD
subgraph Sender
	A["Hello"] --Encoding--> B["0111010010101010"]
	B --Encryption--> C["10101020013010100"]
end
subgraph Receiver
	D["10101020013010100"] --Decryption--> E["0111010010101010"]
	E --Decoding--> F["Hello"]
end
C --transfer--> D
```
