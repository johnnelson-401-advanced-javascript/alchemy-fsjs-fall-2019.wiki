# Bcrypt and Hashing Passwords or other Sensitive Data  
 
The long winded answer, is to visit the paper published by Niels Provos and David Mazieres 4/28/1999. I skimmed through the majority of their explanation of the bcrypt function and realized I would need a CS Degree to even begin to comprehend it. However, I did glean a few pieces of useful information. 
  
### It's Strong because it's Slow.  
Bcrypts strength in making it hard to brute force attack is that it has an arbitrarily high processing cost. This is also why we may have noticed that authentication is always an async or callback as it takes any processor a little bit of time just to authenticate a valid hash. The reasoning is it ups the degree of complexity in an order of magnitudes that is able to make brute force methods take years to crack a password with very little cost to our servers. This means by allowing the encryption to scale up it is able to keep up with Murphy's Law. That technology won't outpace itself faster than we can create security complex enough to not be brute force defeated. 

A quick example is increasing the salt rounds alone, has the following effects on processing time.
  
```
rounds=8 : ~40 hashes/sec
rounds=9 : ~20 hashes/sec
rounds=10: ~10 hashes/sec
rounds=11: ~5  hashes/sec
rounds=12: 2-3 hashes/sec
rounds=13: ~1 sec/hash
rounds=14: ~1.5 sec/hash
rounds=15: ~3 sec/hash
rounds=25: ~1 hour/hash
rounds=31: 2-3 days/hash
```
### It's EASY to implement, HARD to break
```
schema.virtual('password').set(function(password) {
  this.hash = bcrypt.hashSync(password, 8);
});

schema.method('comparePassword', function(password) {
  return bcrypt.compareSync(password, this.hash);
});
```
This is an example of how to implement it on a Schema in mongoose. The basics are to call Bcrypt to hashSync as a function taking arguments of Data to be encrypted, and round number. The higher the number the longer and harder to crack but slower processing time.

### Summary
bcrypt is INCREDIBLY easy to use, and ups the level of security dramatically when implemented correctly. No one wants to give out their data unwillingly, and in some cases the result can be costly or even criminal. Hash your passwords and make sure to never send sensitive data unencrypted.