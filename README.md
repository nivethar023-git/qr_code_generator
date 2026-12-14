# Python Email Sender

A simple Python script that sends an email to one or more recipients through Gmail's SMTP server using the built-in `smtplib` module.

## Features

- Sends a plain-text email with a subject and body
- Supports multiple recipients
- Secure connection using STARTTLS
- No external libraries required

## Requirements

- Python 3.8 or later
- A Gmail account with **2-Step Verification** enabled
- A Gmail **App Password** (your normal password will not work)

## Setup

### 1. Create a Gmail App Password

1. Go to **Google Account → Security**
2. Turn on **2-Step Verification**
3. Search for **App passwords** and create one (e.g. name it "python mail")
4. Copy the 16-character code (no spaces)

### 2. Configure the script

Open `testmail.py` and set:

```python
sender = "your_email@gmail.com"
app_password = "your16charapppassword"   # App Password, not your normal password
listadd = ["recipient1@gmail.com", "recipient2@gmail.com"]
```

> **Security tip:** Do not share or upload your App Password. Never commit it to GitHub. For safer use, read it at runtime with `getpass` or an environment variable.

## Usage

Run the script with Python:

```bash
python testmail.py
```

On Windows you can also use:

```bash
py testmail.py
```

Expected output:

```
send mail
```

Then check the recipients' inbox (and spam folder).

## How It Works

1. Connects to `smtp.gmail.com` on port `587`
2. Identifies itself with `ehlo()` and upgrades the connection with `starttls()`
3. Logs in with the sender address and App Password
4. Builds the message in the format `Subject:<subject>\n\n<body>`
5. Sends it to all recipients with `sendmail()` and closes the connection with `quit()`

## Troubleshooting

| Problem | Cause / Fix |
|---|---|
| `SMTPAuthenticationError: 535` | Wrong password. Use a Gmail App Password. |
| Nothing prints when running | Run with `python testmail.py`, not just `testmail.py`. |
| `python` not recognized | Use `py testmail.py` or add Python to PATH. |
| Mail not received | Check the spam folder and confirm the recipient addresses are valid. |
| Sender mismatch error | Use the same address in `login()` and `sendmail()`. |

## Project Structure

```
project3/
├── testmail.py
└── README.md
```

## Future Improvements

- Use `EmailMessage` for proper `From`, `To`, and `Subject` headers
- Add HTML emails and file attachments
- Load credentials from environment variables or a `.env` file
- Add error handling with `try/except`

## License

This project is for learning purposes.
