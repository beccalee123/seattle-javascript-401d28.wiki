## JWT Tokens - Are they secure?
- JWT's can be signed, encrypted, or both
  - If signed, but not encrypted, anyone can read the contents
    - But if you don't know the private key, you can't change it.
- If you go to jwt.io, you can paste in your token and read its contents
- JWT doesn't care about encryption, just validation
  - Why not???
    - It assumes encryption is a solved problem. JWTs can be stored in cookies that are secure and httpsOnly, so they can't be read by JS or HTTP. 
    - It keeps it simple! Adoption is easier. HTTPS can handle the encryption
    - It's not meant to store sensitive data. And people know that! So it's not much of an issue

