# NovaLogic `.SCR` File Format

This document outlines the structure and (de)cryption process for NovaLogic `.SCR` files. The content here is inferred from how known NovaLogic games handle their script (text files, basically) data.

---

## File Header

Each `.SCR` file begins with a **4-byte header**. This header, in big-endian hexadecimal notation, is:

0x01 0x52 0x43 0x53

When read as a 32-bit little-endian value, it is `0x01524353`.

---

## Keys by Game

Different NovaLogic games use different keys for XOR operations on their script data. The keys identified so far are:

- **Joint Operations (JO)**: `0x2A5A8EAD`
- **Delta Force Xtreme 2 (DFX2)**: `0x2A5A8EAD`
- **Black Hawk Down (BHD)**: `0x2A5A8EAD`
- **Delta Force 2 (DF2)**: `0x01234567`

If a particular key is not recognized, the file data may not be properly encrypted/decrypted.

---

## Decryption Process

1. **Validate Header**  
   - Read the first **4 bytes**.
   - If it does not match `0x01524353`, the file is considered invalid or not an `.SCR` file.

2. **Separate Body**  
   - After reading the 4-byte header, the remainder of the file is the encrypted script data.

3. **Reverse the Body**  
   - The encrypted data is stored in reverse order. In other words, you must reverse all bytes in this body before applying the XOR process.

4. **XOR with Key**  
   - Each byte is XORed with a rolling key value derived from the chosen game’s **Base Key**.
   - The key is updated (rotated and further XORed) after each byte, ensuring it changes every iteration.

After these steps, the result is the **plaintext** data.

---

## Encryption Process

1. **XOR with Key**  
   - Starting with the **plaintext** data, each byte is XORed with the same rolling key method used during decryption.
   - The key changes with each byte according to the same rotation logic.

2. **Reverse the Body**  
   - Reverse the resulting block so the final bytes are in inverted order compared to the plaintext.

3. **Attach Header**  
   - Prepend the **4-byte SCR header** (`0x01524353`) to the reversed, XORed block.  
   - The resulting file is the valid `.SCR` file content.



