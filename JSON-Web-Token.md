# What is a JSON web token and why do we care?
Per the reading  
```
JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.
```

The shortened version is that is like a notarized version of the claim ticket analogy we used to describe information exchanges in JSON format. A user must digitally sign the token in order to verify its the same user accessing information. For our projects we also encrypted the token as well. The use of Token allows us to pass information while ensuring the sender and recipient are who they claim to be, with the ability to passthrough additional credentials like OAuth or other Authentication protocols. 

### The parts
- Header
- Payload
- Signature 

The header is similar to other web request headers as far as content stating what it is and where it is destined. The payload is the bulk of the data being sent.  
The part we are concerned with is the digital signature. It is was verifies that the user offering up credentials is indeed the same user we checked. Allowing us the option to also validate third party credentials and ensure they haven't been compromised. It does this by using a Secret combined with the Hash. So that even if the simple hash is able to be compromised it still will never match unless the app secret signature was known as well. The nature of combining the secret into the hash makes it a very secure way to quickly authenticate information has not been tampered with.  
  After all we, we are sending all of this data over the internet which means it passes through many hands along the way. It almost reminds me a modern version of the old school sealing of letters with wax and a custom stamp. If I received secret military orders at a forward post and the seal was broken, I would disregard them as authentic because it meant either prying eyes had already seen the orders so they must change. Or worse they are a false order with a fake stamp. 