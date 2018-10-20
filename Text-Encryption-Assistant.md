To encrypt text data, we recommend using the `RDSEText` class (you need the main `RDSE` class to work). [Download it](https://github.com/SIMBREX/RDSE/releases) and place it somewhere near the main class.

![Example image](https://rdse.simbrex.com/src/github/install_2.png)

* You can also encrypt and decrypt using the `encrypt` and `decrypt` methods:
```java
  RDSEText rdseText = new RDSEText();
  String text = "My text";
  String key = "My key";
  String encryptedText = rdseText.encrypt(text, key);
  String originalText = rdseText.decrypt(encryptedText, key);
```

* And also generate hashes:
```java
  RDSEText rdseText = new RDSEText();
  String text = "My text";
  String key = "My key";
  String textHash = rdseText.hash(text, key);
```

* You can set the encryption depth using the `setDepth` method:
```java
  RDSEText rdseText = new RDSEText();
  String text = "My text";
  String key = "My key";
  rdseText.setDepth(100);
  String encryptedText = rdseText.encrypt(text, key);
```

* The main feature of the class `RDSEText` is the ability to set your own wrapper on the cipher. This is done using the `setCharSet` method:
```java
  RDSEText rdseText = new RDSEText();
  String text = "My text";
  String key = "My key";
  char[] charSet = new char[]{'a', 'b', 'c'};
  // The number of characters must be at least 3!
  // Characters should not be repeated!
  rdseText.setCharSet(charSet);
  String encryptedText = rdseText.encrypt(text, key);
  // When decrypted, the character set must match the set used for encryption!
  String originalText = rdseText.decrypt(encryptedText, key);
  
  // This also works with hashes:
  String textHash = rdseText.hash(encryptedText, key);
```