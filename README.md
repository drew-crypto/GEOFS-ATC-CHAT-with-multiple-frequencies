# GeoFS ATC Chat System – Firebase Real-Time

A real-time ATC & Pilot chat system for [GeoFS](https://www.geo-fs.com/) flight simulator, using Firebase Realtime Database. Fully functional with frequency management, pilot info, map integration, notifications, and mayday alerts.

---

## Features

- Real-time chat between pilots and ATCs
- Unique frequency assignment per pilot
- Pilot info accessible to ATCs (aircraft type, departure, arrival)
- ATC map integration
- Notifications for unread messages and emergency ("mayday") alerts
- Firebase Realtime Database synchronization
- Settings panel to change name, aircraft, and flight info
- Fully compatible with Tampermonkey or directly via the browser console

---

## Installation

### Using Tampermonkey (recommended)

1. Install [Tampermonkey](https://www.tampermonkey.net/) extension in your browser.
2. Create a new userscript in Tampermonkey.
3. Copy the entire script from `GeoFS ATC Chat System` and paste it into the Tampermonkey editor.
4. Save and enable the script.
5. Open [GeoFS](https://www.geo-fs.com/geofs.php) and reload the page.

### Using GeoFS Console

1. Open [GeoFS](https://www.geo-fs.com/geofs.php) in your browser.
2. Press `F12` (or right-click → Inspect) to open the Developer Console.
3. Copy the entire script.
4. Paste it into the console and press Enter.
5. The chat system will initialize directly in the page.

> Note: Using Tampermonkey ensures the script loads automatically every time you open GeoFS, while the console method is temporary and needs to be pasted again after a page reload.

---

## Usage

1. When you load the script, you will be prompted to enter your username.
2. Choose your role: `PILOT` or `ATC`.
3. **Pilot:**
   - Enter aircraft type, departure, and arrival airports.
   - You are automatically assigned a unique frequency.
   - Chat opens in a window; type messages and press Enter.
4. **ATC:**
   - Click "ATC Chat" to see active frequencies and select one.
   - Access pilot info and set/update flight info.
   - Receive notifications for unread messages and mayday alerts.

---

## Requirements

- Browser with Tampermonkey or console access
- Internet connection
- Firebase account for hosting the Realtime Database

---

## License

This project is open source under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## Terms of Use

- Users must be **14 years or older** to use this software.
- Use is limited to educational, recreational, or non-commercial purposes.
- No warranty is provided; use at your own risk.
- You are responsible for compliance with all applicable laws and the GeoFS & Firebase Terms of Service.
- Misuse, harassment, or spamming is strictly prohibited.

See full terms in [TERMS.md](TERMS.md).

---

## Contribution

Contributions are welcome! Feel free to submit issues, feature requests, or pull requests.
