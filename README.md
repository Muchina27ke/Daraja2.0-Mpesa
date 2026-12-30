# Daraja 2.0 M-Pesa STK Push (PHP)

A minimal, dependency-free example of M-Pesa Express (STK push) using Safaricom's Daraja 2.0 API. The customer enters a phone number and amount, gets the M-Pesa PIN prompt on their phone, and Safaricom posts the result to a callback.

## How it works

1. `index.php` — payment form (phone number and amount).
2. `stk_initiate.php` — requests an OAuth access token, builds the password (`base64(shortcode + passkey + timestamp)`) and sends the STK push request.
3. `callback_url.php` — receives Safaricom's result and appends it to `M_PESAConfirmationResponse.txt`.

## Setup

Requirements: PHP 7.4+ with cURL, and a public HTTPS URL for the callback (for local testing, a tunnel such as ngrok).

1. Create an app at [developer.safaricom.co.ke](https://developer.safaricom.co.ke) and copy its consumer key and consumer secret.
2. In `stk_initiate.php` set:
   - `$consumerKey` and `$consumerSecret`
   - `$BusinessShortCode` and `$Passkey` (the sandbox test values are on the Daraja portal)
   - `$CallBackURL` — the public URL of `callback_url.php`
3. Serve the folder and open `index.php`:

```bash
php -S localhost:8000
```

## Going live

The example points at the sandbox (`sandbox.safaricom.co.ke`). For production, switch both URLs to `api.safaricom.co.ke` and use your live shortcode, passkey and credentials. Never commit real credentials; load them from environment variables.

## Author

Gideon Muchina — [github.com/Muchina27ke](https://github.com/Muchina27ke)
