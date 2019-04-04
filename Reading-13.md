# Bearer Authorization

## JSON Web Tokens (JWT's)
### What is JSON Web Token?
* defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
### When should you use JSON Web Tokens?
#### Authorization: 
* This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. 
#### Information Exchange:
* JSON Web Tokens are a good way of securely transmitting information between parties. 
### What is the JSON Web Token structure?
* In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:
#### Header
* The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used
#### Payload
 * The second part of the token is the payload, which contains the claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: 
##### registered 
* These are a set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims. 
##### public
* These can be defined at will by those using JWTs. 
##### private
* These are the custom claims created to share information between parties that agree on using them and are neither registered or public claims.
#### Signature
* To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.