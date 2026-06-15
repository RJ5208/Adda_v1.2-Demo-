Adda_v1.2 - Demo Version

First step: download the rar file from this link:

https://drive.google.com/file/d/13tThyu0w3Xlk5sDuN2qm8WRsZIHd8eUP/view?usp=drivesdk

Digital Signature Verification

What is this?
This file has a digital fingerprint (SHA512 hash) to verify it hasn't been tampered with.

How to Verify:

1. Open Command Prompt (cmd.exe)

2. Type this command (replace the filename with your actual path):

```cmd
C:\Windows\System32\certutil.exe -hashfile "C:\YourPath\Adda_v1.2_demo.rar" SHA512
```

3. Compare the output with the hash below:

```
2a98fa302037ac3ca310cc40fa0f0eeacb3a4a111ad84f8d351c5b6b54d9bc7ccb13a21c7509d489adae2e39b3ba8dcb90310e3def7d56eded3e0b970f36c2ec

```

If they match → File is original and safe.
If different → File has been modified or corrupted.

---

Quick Start

1. Extract the rar file to any folder
2. Run Adda.exe
3. Follow the UI instructions

That's it! No installation required.

---

Important Notes

This is an early demo version.

· Basic functionality only
· Technical details will be released in future versions
· UI/UX improvements coming soon
· It's not 100% secure yet, but it's certainly more secure than similar programs that typically use fixed keys.
Also, that (impossible) only holds true under certain security assumptions—such as values not being tampered with after extraction by OpenCV, the operating system and hardware not being treacherous, and the third key being longer than file!

---

Requirements

· Windows 10 (64-bit)
· No additional software needed

--- 

Warning: 
1.Version-Specific Encryption Files encrypted using different versions of the Adda application can only be decrypted with the exact version they were encrypted with. There is no guarantee that any other versionâ€”whether older or newerâ€”will be able to successfully decrypt your files. This is due to protocol-level security updates implemented in each version to ensure the highest level of protection. As a result, backward or forward compatibility for decryption is not supported. To avoid data loss, always remember which version of Adda was used to encrypt your files, and keep that version accessible for decryption.

2.While you can use a video as a key to encrypt and decrypt files, we recommend a more reliable approach:

After encryption, always use the generated key file (Key.bin) for decryption — not the video.

Why? Different devices use different hardware accelerators for video decoding, which can interfere with the decryption process.

For consistent, error-free results — stick with Key.bin.

---

Thank you for trying Adda!

© 2026 Reza Jabarouti. All rights reserved.
