# Authentication

## Storing User Passwords Securely: hashing, salting, and Bcrypt 
###  Bad Solution #1: plain text password
* Storing users password as a plain string
###  Bad Solution #2: sha1(password)
* A better solution is to store a "one-way hash" of the password
### Bad Solution #3: sha1(FIXED_SALT + password)
* Salting the password before Hashing it
### Bad Solution #4: sha1(PER_USER_SALT + password)
* Create a new column in the database and store a different salt for each user
### Good Solution: bcrypt(password)
* There are a set of hash functions that were specifically designed for passwords. In addition to being secure "one-way" hash functions, they were also designed to be slow

## JSON Web Tokens
### What is JSON Web Token?
* JWT defines a compact and self-contained way for securely transmitting information between parties as a JSON object
* This information can be verified and trusted because it is digitally signed. 
### When should you use JSON Web Tokens?
* Authorization: This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. 
* Information Exchange: JSON Web Tokens are a good way of securely transmitting information between parties. Because JWTs can be signed—for example, using public/private key pairs—you can be sure the senders are who they say they are.
### What is the JSON Web Token structure?
#### Header 
* The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HMAC SHA256 or RSA.
#### Payload
* The second part of the token is the payload, which contains the claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.
* Registered: These are a set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims. 
* Public: These can be defined at will by those using JWTs. But to avoid collisions they should be defined in the IANA JSON Web Token Registry or be defined as a URI that contains a collision resistant namespace.
* Private: These are the custom claims created to share information between parties that agree on using them and are neither registered or public claims.
#### Signature 
* To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.