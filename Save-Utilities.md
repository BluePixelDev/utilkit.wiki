Certainly! Here's the same GitHub Wiki content with no emojis and no dividers, in a clean and professional format:

---

# SaveUtil and Encryption Utilities

This page documents the `SaveUtil` class and related encryption tools (`AESEncryption`, `XOREncryption`) used for saving and loading JSON data in Unity projects, with optional encryption support.

## SaveUtil Class

A Unity utility for saving and loading JSON data from files with optional encryption.

### Features

* Save or load plain or encrypted JSON data
* Simple file and directory management
* Customizable encryption support via the `IEncryptor` interface

### Methods

#### CreateDir(params string\[] paths)

Creates one or more directories if they do not already exist.

```csharp
SaveUtil.CreateDir("Saves", "Configs/PlayerData");
```

#### SaveJson(string path, object data)

Serializes an object into indented JSON and writes it to the specified file path.

```csharp
SaveUtil.SaveJson("path/to/file.json", myObject);
```

#### SaveJson(string path, object data, IEncryptor encryption)

Serializes and encrypts JSON data using a provided encryption method, then writes the result to a file.

```csharp
var encryptor = new AESEncryption("my-secret-key");
SaveUtil.SaveJson("secure/file.dat", myObject, encryptor);
```

#### LoadJson<T>(string path)

Loads JSON data from a file and deserializes it into an object of type `T`.

```csharp
PlayerData data = SaveUtil.LoadJson<PlayerData>("path/to/file.json");
```

#### LoadJson<T>(string path, IEncryptor encryption)

Reads encrypted JSON data from a file, decrypts it, and deserializes it into an object of type `T`.

```csharp
var encryptor = new AESEncryption("my-secret-key");
PlayerData data = SaveUtil.LoadJson<PlayerData>("secure/file.dat", encryptor);
```

#### DeleteFile(string path)

Deletes a file if it exists. Returns true if the file was successfully deleted.

```csharp
bool success = SaveUtil.DeleteFile("oldSave.json");
```

#### DeleteDir(string path, bool recursive = true)

Deletes a directory and optionally its contents. Returns true if the directory was found and deleted.

```csharp
SaveUtil.DeleteDir("OldSaves", recursive: true);
```

## IEncryptor Interface

A simple interface for creating custom encryption strategies.

```csharp
public interface IEncryptor
{
    byte[] Encrypt(byte[] data);
    byte[] Decrypt(byte[] data);
}
```

## AESEncryption

Provides AES-256 encryption. The key is derived using SHA-256 from a passphrase.

Usage:

```csharp
var encryptor = new AESEncryption("your-secure-password");
```

Details:

* A random IV is generated and prepended to the encrypted data
* AES-256 encryption is secure and recommended for most use cases

## XOREncryption

A lightweight encryption option using XOR with a single byte key.

Usage:

```csharp
var encryptor = new XOREncryption(0xAA);
```

Details:

* Simple XOR applied byte-wise for both encryption and decryption
* Not secure for protecting sensitive data
* Useful for basic obfuscation

## File Format Notes

* Unencrypted files are stored as readable `.json`
* Encrypted files can use `.dat` or any custom extension
* AES encryption includes a prepended IV for proper decryption

## Best Practices

* Use AES encryption for sensitive or user-related data
* Avoid XOR encryption for anything requiring actual security
* Always validate file presence before loading
* Use try-catch and Unity logging to handle runtime errors during development