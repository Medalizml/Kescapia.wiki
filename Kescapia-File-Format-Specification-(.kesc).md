# Kescapia File Format Specification

This document details the file format that Kescapia will use to secure digital assets. The file format is designed to bind decryption to the owner's wallet, ensuring only they can access the file content.

---

## 1. Overview

Kescapia utilizes a custom file format with the `.kesc` extension. The format includes both a header and a content section. The header contains critical metadata and encryption information, while the content section stores the encrypted asset.

---

## 2. File Extension

- **Extension:** `.kesc`
- **Purpose:**  The `.kesc` extension signifies that the file is a Kescapia digital asset. This designation helps both software and users quickly identify files that are secured and meant for wallet-based decryption.

---

## 3. Header Structure

The header is the first part of the file and contains key metadata used in the encryption and decryption processes.

### Header Components

1. **Version Information**
   - **Field Name:** `version`
   - **Description:** Indicates the version of the file format. This can help when updating the file format in future iterations.
   - **Example Value:** `"1.0"`

2. **Owner Wallet Identifier**
   - **Field Name:** `wallet_id`
   - **Description:** Contains the public wallet identifier (such as a wallet address) that is tied to this asset.
   - **Example Value:** `"0xABC123...XYZ"`

3. **Original File Extension**
   - **Field Name:** `original_extension`
   - **Description:** Records the file’s original extension before encryption (e.g., `.png`, `.pdf`).
   - **Example Value:** `".png"`
   - **Purpose:** Allows the decryption application to restore the original file type once decrypted.

4. **Encrypted Symmetric Key**
   - **Field Name:** `encrypted_key`
   - **Description:** Contains the symmetric key (generated for file content encryption) encrypted with the wallet owner's public key (using ECIES or a similar method).
   - **Example Value:** `"U2FsdGVkX1+..."`

5. **Additional Metadata (Optional)**
   - **Timestamp:** Indicates when the file was encrypted.
   - **Checksum or Hash:** Assists in verifying the integrity of the header or content.

### Header Format Example

A JSON-like representation of the header for clarity might look like:
```json
{
  "version": "1.0",
  "wallet_id": "0xABC123...XYZ",
  "original_extension": ".png",
  "encrypted_key": "U2FsdGVkX1+...",
  "timestamp": "2025-04-15T12:00:00Z"
}
```

Note: The actual on-disk format might differ (binary, JSON, etc.), but this example illustrates the conceptual layout.

## 4. File Content Structure
* The file content section contains the digital asset encrypted using a symmetric encryption algorithm (AES).

### Content Details
* Encrypted Data: This is the asset (such as an image, document, or any file type) that has been encrypted using the symmetric key.

* **No Readable Data**: Without decrypting the symmetric key (found in the header) with the owner’s wallet private key, the content remains inaccessible and unreadable.

## 5. Encryption & Decryption Flow Overview
### Encryption Process:

1. Key Generation & Content Encryption:

   - Generate a random symmetric key.

   - Encrypt the file content with AES (or an equivalent symmetric algorithm).

2. Key Encryption & Header Assembly:

   - Encrypt the symmetric key with the wallet owner’s public key.

   - Assemble the header with: 

      - Version, wallet ID, original file extension, encrypted symmetric key, and optional metadata.

   - Concatenate the header and encrypted content to form the final .kesc file.

### Decryption Process with In-Memory (Streaming) Approach
1. Reading the File:

   - Open the .kesc file and parse the header to retrieve metadata, including the original file extension.

2. Key Decryption:

   - Using the wallet owner's private key, decrypt the encrypted_key field to recover the symmetric key.

3. Streaming Decryption:

    - Use the decrypted symmetric key to set up a decryption stream.

    - **In-Memory Operation:**
Instead of writing the decrypted asset to disk, process the data in memory by streaming it to the application. This can be done using buffered I/O streams, ensuring the decrypted data exists only transiently in memory.

    - **Restoring Original File Type:** The application can then render or pass the decrypted data along with its original extension (e.g., open as an image, PDF, etc.) without creating a permanent decrypted file on disk.

## 6. Considerations and Future Enhancements
### Security:
Ensure that both the header and content encryption are performed using robust, industry-standard cryptographic libraries.

### Extensibility:
The header structure is designed to be extensible. Future versions might include additional metadata fields (e.g., file integrity hashes, more detailed timestamps, or enhanced digital signatures).

### File Integrity:
Including checksums or hashes in the header (or as an appended footer) can help verify that the file has not been tampered with.

This specification provides the foundation for the Kescapia MVP file format. As development progresses, we may refine the structure and add more details based on testing, user feedback, and evolving security standards.