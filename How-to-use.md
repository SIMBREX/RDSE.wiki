* Create an object of class `RDSE`:
```java
  RDSE rdse = new RDSE();
```

* Encrypt and decrypt data can be methods `encrypt` and `decrypt`:
```java
  RDSE rdse = new RDSE();
  byte[] data, key; // Any data in byte format
  byte[] encryptedData = rdse.encrypt(data, key);
  byte[] originalData = rdse.decrypt(encryptedData, key);
```

* You can set the encryption depth by specifying its third parameter:
```java
  RDSE rdse = new RDSE();
  int depth = 100; // The greater the value, the more operations must be performed to decrypt.
  byte[] encryptedData = rdse.encrypt(data, key, depth);
  byte[] originalData = rdse.decrypt(encryptedData, key, depth);
```

* In addition to encrypting and decrypting data, hash generation is also possible (100% uniqueness is not guaranteed):
```java
  RDSE rdse = new RDSE();
  int depth = 100; // The greater the value, the more operations must be performed to decrypt.
  byte[] hash = rdse.hash(data, key);
  byte[] hashWithDepth = rdse.hash(data, key, depth);
```