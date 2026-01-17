THIS IS NOT REFINED , ITS JUST FOR REFERENCE AND KIDDO’S HANDBOOK

ProFob (https://github.com/AhsanSyed03/proFob.git)

Android App , Desktop App , web extension (new plan, but is a compromise in security)


Description
I always found myself forgetting passwords, misplacing backup codes, and repeatedly resetting accounts just to log in again, ProFob is built to solve exactly that problem.
ProFob securely stores your passwords, autofills them when you need access, and keeps everything tied to the correct website or account. You can save screenshots of backup codes, and ProFob intelligently reads and extracts those codes from the image, storing them safely under the respective profile for quick recovery.
In addition, ProFob includes time-based one-time password (TOTP) authentication,Emulating Physical security key ( just concept as of now)  allowing you to manage 2FA codes in one place without relying on multiple apps or scattered notes.
The goal is simple for now:
Fewer resets, fewer lost codes, and faster, safer and more secured access to your accounts.


Features in this app
 
Import Codes & Export Codes (encrypted)
Could also add export codes via QR only inside app without saving option

Multi lock way to get inside the app 

Copying the code doesnt copy to clipboard 

When adding a TOTP it checks whether any username or password is saved in the same username and same website , if yes , it would ask the user to look at it and asks to merge it the TOTP with the username , password , backup codes and all 

Auto link to codes to the respective website and domains 

Auto Backup to secured directory 

Ability to use the app itself as a Physical Security key using “mtp protocol” available in android only 

Cloud Synced

Specialized recovery method that is very harder to tamper 

TOTP
-> setup these totp using secret code or qr that the site provides 
-> Standard used: RFC 6238
-> Cryptographic hash : HMAC-SHA1
-> How TOTP actually works (simple)
The server and your app share a secret key
Both calculate a code using:
the secret
current time (30-second window)
That’s why:
Codes expire quickly
Internet is NOT required on your phone

TOTP FLOW 

QR Code / Secret (camera access)
      ↓
Store Secret Securely ( storage access )
      ↓
Every 30s:  Generate TOTP
      ↓
Display 6-digit code

TOTP Generation logic 
Algorithm : HMAC-SHA1
Digits : 6 digits
Time Step : 30 sec
Counter : floor(currentTime / 30)

TOTP = HOTP(secret, floor(unix_time / 30))

Image parsing and text parsing , saving passwords from screenshots and text files or excel files 




Permissions required 
Internet 
Camera 
Storage 
System Clock ( dont use ntp , use os time )
Secure storage
USB access

Frequent Issues 
TimeDrift +-1 seconds 


Onboarding 
Two ways 
Camera ( automatic , need to read otpauth uri )
Manual way ( should enter the secret code displayed by the provider )

Securing the stored data 


Platform
Secure Storage
Android
Android Keystore + EncryptedSharedPreferences
iOS
Keychain
Desktop
OS keyring
Cross-platform
Platform secure APIs




Apps that are already available in the market 

Authenticator focused 
Google Authenticator — classic 2FA code generator.
Authy — popular 2FA app with multi-device sync (cloud).
Microsoft Authenticator — TOTP codes and passkey support (password support being removed).
Proton Authenticator — secure 2FA app with cloud backup & encrypted sync.
Bitwarden Authenticator — included with Bitwarden to generate TOTP.
FreeOTP / Aegis / Raivo OTP — open-source TOTP apps.
All-in-one vault + (some) 2FA code support
1Password — password manager with integrated TOTP code generation. 
Bitwarden — open-source password manager that can store TOTP secrets. 
LastPass — classic password manager (with TOTP or integration). 
NordPass — password manager that also keeps TOTP codes behind biometrics. 
Keeper — secure vault with 2FA add-ons.
RoboForm — password manager with autofill & secure storage. 
Dashlane, Total Password, Aura — other reputable password managers

Login flow 

User 
⬇️
Login + password
⬇️ 
MFA ( the app comes here )
⬇️
Authenticated

Libraries available (said by chatgpt)

pip install pyotp qrcode[pil]


Code 👍

Server side 

import pyotp
import qrcode

secret = pyotp.random_base32()

totp_uri = pyotp.totp.TOTP(secret).provisioning_uri(
    name="username",
    issuer_name="YourApp"
)

img = qrcode.make(totp_uri)
img.save("totp_qr.png")

print("SECRET:", secret)


Verification:
totp = pyotp.TOTP(secret)

if totp.verify(user_code, valid_window=1):
    print("2FA success")
else:
    print("Invalid code")

Stuffs to Storing in DB 


Field
Value
totp_secret
encrypted Base32 secret
totp_enabled
true / false
backup_codes
hashed list
last_used_step
prevent replay










Unknown shits 
Python TOTP (pyotp)


Linux CLI TOTP
How hackers test TOTP in labs (CTFs)
How servers verify TOTP

otpauth URI
Otpauth uri contains
> name
> secret 
> issuer
> label
> algorithm  SHA1
> digits  6 
> time period  30
otpauth://totp/YourApp:username?
secret=BASE32SECRET
&issuer=YourApp
&algorithm=SHA1
&digits=6
&period=30


SSH (google-authenticator PAM)
All use RFC 6238 + HMAC-SHA1 + 30s window

Validation checklist (use this)
Before releasing your app, confirm:
Google Authenticator codes match yours
Time drift ±1 window works
Secrets never logged
App locked when backgrounded
Backup restore works
QR parsing is strict
I can help you with:
1️⃣ Exact TOTP algorithm implementation
2️⃣ QR parsing code
3️⃣ Android / Flutter / iOS code
4️⃣ Security audit checklist
5️⃣ How attackers try to break authenticator apps









Standards & Protocols (FOUNDATION)
Mandatory
RFC 6238 — TOTP
RFC 4226 — HOTP (optional but useful)
otpauth URI — QR format


Cryptography basics you must be fluent in
HMAC
SHA-1 (yes, still required for TOTP)
Base32 encoding/decoding
Constant-time comparisons
Secure random number generation


📌 R&D goal: Interoperability with Google / Microsoft / GitHub
TOTP Generator
You must research and design:
Time step handling (30s default)
Digits (6 & 8)
Algorithm flexibility (SHA1 mandatory, SHA256/512 optional)
Clock drift tolerance
Replay prevention (same timestep reuse)
Validation Tests
Compare outputs with:
Google Authenticator
Microsoft Authenticator
Handling 
QR Scanning 
URI parsing  ( already typed above )
Encrypted export formats


Password-derived keys (PBKDF2 / Argon2)


QR-based offline export


User education & warnings






















