This document outlines the steps followed to encrypt card data using JSON Web Encryption (JWE). The encryption was performed using the following algorithms:
- Key Encryption Algorithm: RSA-OAEP-256
- Content Encryption Algorithm: A256CBC-HS512

Tool Used
- JWE Encryption Tool: https://dinochiesa.github.io/jwt/?utm_source=chatgpt.com

Encryption Workflow
1. Retrieve Card Details
- Gather the necessary card information to be encrypted.
2. Obtain Public Key
- Call the Encryption API to retrieve the public key required for JWE encryption.
3. Encrypt Card Data
- Use the provided online tool to encrypt the card data using the specified algorithms.

The card details I used is below:
{
  "cardNumber": "4032034338236154",
  "expiryMonth": "11",
  "expiryYear": "28",
  "securityCode": "561",
  "holderName": "Dina Adel",
  "holderReference": "customer123"
}
