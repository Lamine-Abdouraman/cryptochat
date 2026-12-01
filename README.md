# 🔐 CryptoChat

**Nachrichten verschlüsseln und unsichtbar in Bildern verstecken – direkt im Browser.**

➡️ **[Live-Demo öffnen](https://lamine-abdouraman.github.io/cryptochat/)**

CryptoChat verschlüsselt eine Textnachricht mit einem Passwort und versteckt sie in den Pixeln eines Bildes. Das Bild sieht danach aus wie vorher – nur wer das Passwort kennt, kann die Nachricht wieder auslesen.

## Features

- **Starke Verschlüsselung:** AES-256-GCM, Schlüssel per PBKDF2 (SHA-256, 200.000 Iterationen) aus dem Passwort abgeleitet – über die native Web Crypto API
- **Steganografie:** Der verschlüsselte Payload wird per LSB-Verfahren (Least Significant Bit) in die Bildpixel geschrieben
- **Bildquellen:** eigenes Bild hochladen, Foto mit der Kamera aufnehmen oder GIF über GIPHY suchen
- **Offline-fähig:** installierbare Progressive Web App mit Service Worker – Ver- und Entschlüsseln funktioniert ohne Server
- **Nachrichten an andere Nutzer:** Konten, Freundesliste und Posteingang über Firebase (Auth + Firestore mit Security Rules)
- **Hell/Dunkel-Modus**

## Tech-Stack

Vanilla JavaScript · HTML/CSS · Web Crypto API · Canvas API · Firebase Auth & Firestore · PWA (Service Worker, Manifest)

## So funktioniert's

1. Bild wählen und Nachricht + Passwort eingeben
2. CryptoChat verschlüsselt die Nachricht (Salt + IV + Ciphertext) und schreibt sie in die niederwertigsten Bits der Pixel
3. Bild herunterladen oder direkt an einen Kontakt senden
4. Der Empfänger lädt das Bild in CryptoChat, gibt das Passwort ein und liest die Nachricht

> Hinweis: Bilder müssen verlustfrei (PNG) weitergegeben werden. Messenger, die Bilder als JPEG komprimieren, zerstören die versteckte Nachricht.

## Lokal starten

```bash
git clone https://github.com/Lamine-Abdouraman/cryptochat.git
cd cryptochat
npx serve .
```

---

Entwickelt von [Lamine Abdouraman](https://github.com/Lamine-Abdouraman)
