# GSC2027 registration monitor

Password-protected dashboard for the organizers of the Groningen Sustainability Conference 2027.
The registrant data in `index.html` is encrypted (AES-256-GCM, key derived from the organizers'
password with PBKDF2-SHA256) and is only decrypted in the browser of someone who enters the password.

The page is rebuilt and pushed automatically when the registration export is updated.
