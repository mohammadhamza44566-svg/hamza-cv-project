# Hamza's CV site

My CV as a small Flask site, styled like a desktop, with a contact form that emails me.

## Run it locally

1. Install the packages: `pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and fill in the values.
3. Start the site: `python app.py`

`SECRET_KEY` should be a long random string. You can make one with `python -c "import secrets; print(secrets.token_hex(32))"`. `MAIL_USERNAME` and `MAIL_PASSWORD` are for a Gmail account with an app password.

Set `FLASK_DEBUG=1` if you want debug mode while developing. Leave it off anywhere public.
