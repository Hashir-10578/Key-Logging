# Secure Keylogger Simulation (Python)

This is a simple **educational keylogger simulation** built using Python.  
It captures keyboard input and stores the logs in an **encrypted file** for security.

The project also includes a **GUI interface built with Tkinter** to start logging, stop logging, and decrypt saved logs.

## Features
- Start and stop keylogging
- Save logs in **encrypted format**
- Decrypt and view logs inside the application
- Simple **Tkinter GUI**
- Stealth mode (no live keystroke display)

## Technologies Used
- Python
- Tkinter (GUI)
- pynput (keyboard listener)
- cryptography (Fernet encryption)

## Requirements

Install required libraries:
pip install pynput cryptography


## How It Works

1. Click **Start Logging** to begin capturing keystrokes.
2. Click **Stop Logging** to stop recording.
3. Logs are saved in an **encrypted file** (`keylog.enc`).
4. Click **Decrypt & View Logs** to read the saved logs.

## Files Generated

- `secret.key` → encryption key
- `keylog.enc` → encrypted keystroke logs

## Note

This project is created **for educational purposes only** to demonstrate how encryption can protect sensitive data.

Do not use this program on systems without **proper permission**.

## Author

Cybersecurity Student