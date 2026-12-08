## Attacks
- Personal info/privacy -> data
- Virus -> Vital Information Resources Under Siege

- Data stealing
- Denial of service

## CIA Triad
- Confidentiality
- Integrity
- Accessibility

- **Identity** -> Who you are
- **Permissions** -> What you are allowed to do
	- Policy of least priviledge -> can also apply for anything


![[Pasted image 20261206202837.png]]
### Attack tree
```mermaid
graph TD
A["send encoded photo"] --> B
B["User opens photo"] --> C1
C1["Paint runs encoded code"] --> C
C["Remote Code Execution"] --> D
D["Code copies all passwords and sends it to attacker"]
C --> E["Code corrupts the users files"]
C --> F["Code leaves an open access port for the user to use any time"]
```
Easiest block to break to prevent attacks

## Social Engineering
- phishing -> Scam mails
- Exploit -> Urgency, authority and trust
- Multi Factor authentication. Card limits. Training employees, simulate attacks (red team vs blue team)
