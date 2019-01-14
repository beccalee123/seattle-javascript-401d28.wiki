## Storing Passwords:
Bad solutions:
- plain text
- sha1 (one way hash)
  - hackers can keep guessing passwords til they find a match
- sha1(FIXED_SALT + password)
  - these "salt" the password before hashing it.
  - The salt is supposed to be a long random string of bytes. 
  - It will be much more difficult for the hacker to guess the passwords if they gain access to them because they would also need to know the salt. But they probably have access to your source code at this point, so they'll learn the salt too.
- sha1(PER_USER_SALT+password)
  - Create different salt for each user at random
  - Hackers can still hack users, they just would have to do it one by one.
Good solution:
- bcrypt(password)
  - Instead, there are a set of hash functions that were specifically designed for passwords. In addition to being secure "one-way" hash functions, they were also designed to be slow.

## Basic Access Authentication
- a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request.
- n basic HTTP authentication, a request contains a header field of the form Authorization: Basic <credentials>, where credentials is the base64 encoding of id and password joined by a colon.
- the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages
- The BA mechanism provides no confidentiality protection for the transmitted credentials. Basic Authentication is typically used in conjunction with HTTPS to provide confidentiality.

## JSON Web Tokens
- an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. 
- Information is digitally signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.
- Good for authorization and information exchange
