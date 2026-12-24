# SolPay Link Studio

A Solana Pay invoice generator that creates a payment QR, copyable payment link, and downloadable PNG invoice for SOL and USDC. No backend, no wallet connection, no keys ever touch the page.

## Live demo

**https://sofianzwam-blip.github.io/solpay-link-studio/**

### How to use

1. Paste your Solana wallet address (or click **Try Demo Wallet** to fill in a sample invoice).
2. Enter an amount.
3. Pick the token: **USDC** or **SOL**.
4. Add a merchant name and/or memo (both optional).
5. Share the QR, copy the payment link, or download the invoice as a PNG.

## Features

- **Live invoice preview** that updates as you type, with amount, token, merchant name, memo, recipient address, network, standard, and invoice reference.
- **SOL and USDC support.** USDC invoices include the USDC SPL token mint in the Solana Pay URL; SOL invoices use a native SOL transfer.
- **Wallet address validation.** Checks Base58 characters, length, and that the address decodes to a valid 32-byte Solana address, with inline error messages.
- **Strict amount validation.** Rejects empty, negative, zero, non-numeric, over-precise, and oversized amounts with explicit inline errors instead of silently rewriting them. USDC allows up to 6 decimals and SOL up to 9.
- **Token switching clears the amount**, so a value entered for one asset is never silently carried over to the other.
- **Quick Set presets** per token: $25, $50, $100, $500 for USDC and 0.5, 1, 5, 10 for SOL.
- **Optional merchant name (40 characters) and invoice memo (120 characters)** with live character counters.
- **Standard Solana Pay payment link** (`solana:` URI with `amount`, plus `spl-token` for USDC, `label`, and `message`), generated live and ready to copy.
- **Payment QR code** generated entirely in the browser on a canvas, with clear placeholder hints while the invoice is incomplete.
- **Copy buttons** for the payment link and the recipient wallet address, with toast feedback and a fallback for older browsers.
- **Downloadable PNG invoice** rendered on a canvas with the QR code, amount, token, merchant, recipient address, reference, and memo. Merchant and memo text support Arabic and other non-Latin scripts in the form, preview, link, and downloaded invoice.
- **Try Demo Wallet** button that loads a complete example invoice.
- **Runs entirely client-side:** no backend, no wallet connection, no keys, and no funds are ever held or routed through the app.
- **Responsive dark UI** with labeled form fields, inline validation messages, ARIA attributes, and live-region toast notifications.

## Built and tested on a real device

This project was built with AI assistance, then manually tested button by button on a real Android phone (Brave browser): invalid wallet addresses, empty amounts, Quick Set, token switching, copying the address and payment link, PNG download, and Arabic text in the form, preview, link, and downloaded invoice.

Two real bugs were found this way and fixed:

1. Blank QR on Android. The QR generated correctly (the downloaded PNG was perfect) but the on-page preview was a white box. Root cause: modern Android browsers report a reduced user agent ("Android 10; K"), which broke the QR library's version check, so it never produced the preview image the page expected. Fix: render the canvas directly. Verified by decoding the QR from a screenshot of the live site.
2. Silent amount carry-over. Switching token kept the amount, so 100 USDC became 100 SOL. Auditing further showed invalid input like -5 was silently cleaned to 5. Fix: switching token clears the amount, and invalid amounts are rejected with explicit errors. Verified with automated tests on the live site, including boundary cases (6 decimals USDC, 9 decimals SOL).

## Tech

Single `index.html`, vanilla JS, qrcodejs, GitHub Pages.
