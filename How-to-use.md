## How to use
* Create an object of class `RDSE`:
```java
  RDSE n = new RDSE();
```

* Encrypt and decrypt data can be methods `encrypt` and `decrypt`:
```java
  RDSE rdse = new RDSE();
  byte[] data, key; // Any data in byte format
  byte[] ecryptedData = rdse.encrypt(data, key);
  byte[] originalData = rdse.decrypt(ecryptedData, key);
```

* You can set the encryption depth by specifying its third parameter:

```java
  RDSE rdse = new RDSE();
  int depth = 100; // The greater the value, the more operations must be performed to decrypt.
  byte[] encryptedData = rdse.encrypt(data, key, depth);
  byte[] originalData = rdse.decrypt(encryptedData, key, depth);
```
