# Password-security-analysis-report
How passwords are stored: Hashing vs Encryption

🔐 Hashing
	•	One-way process (cannot be reversed)
	•	Same input → same output
	•	Used to store passwords safely
  🔑 Encryption
	•	Two-way process (can be decrypted using a key)
	•	Used for data like messages, files
	•	Not ideal for passwords
  2. Identify different hash types

Common hash algorithms:
Hash Type
Status
Notes
MD5
❌ Broken
Very fast, easily cracked
SHA-1
❌ Broken
Weak, collisions exist
SHA-256
⚠️ Better
Still fast → vulnerable
bcrypt
✅ Secure
Slow + salted (best for passwords)
3. Generate password hashes (simple demo)

You can use online tools or terminal.
4. Attempt cracking weak hashes (learning purpose only)

Tools:
	•	Hashcat
	•	John the Ripper

Dictionary (wordlist):
	•	rockyou.txt (common passwords)
  5. Brute Force vs Dictionary Attacks

🔨 Brute Force Attack
	•	Tries all possible combinations
	•	Very slow
	•	Example: aaa → aab → aac → ...

📖 Dictionary Attack
	•	Uses common passwords
	•	Very fast
	•	Example: password, admin, 123456

✅ Most real attacks use dictionary first, then brute force.
6. Why weak passwords fail

Weak passwords:
	•	Short length
	•	Common words
	•	No symbols or numbers
  7. MFA (Multi-Factor Authentication)

What is MFA?

Using more than one authentication factor:
	1.	Something you know → Password
	2.	Something you have → OTP / phone
	3.	Something you are → Fingerprint / face

Example:

Password + OTP = ✅ Secure login

Even if password is stolen, attacker cannot log in.

⸻

8. Recommendations for strong authentication

✅ Strong Password Rules:
	•	Minimum 12 characters
	•	Mix of uppercase, lowercase, numbers, symbols
	•	Avoid names and common words
  ✅ Best Practices:
	•	Use bcrypt / Argon2 for hashing
	•	Enable MFA everywhere
	•	Use password managers
	•	Never reuse passwords
	•	Limit login attempts

⸻

🔚 Simple Conclusion (for report)

Passwords must be stored using secure hashing algorithms like bcrypt. Weak passwords fail due to dictionary and brute-force attacks. Multi-Factor Authentication adds an extra layer of security and is essential for protecting user accounts.
Passwords should always be hashed, not encrypted.


