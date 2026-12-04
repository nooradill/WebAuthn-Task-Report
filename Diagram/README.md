# FIDO2 Registration Diagram — rpIdHash

This folder contains a preliminary diagram showing the registration communication between the browser, authenticator/device, and RP server.

## Main point: where does rpIdHash happen?

1. The RP server sends registration options to the browser. The options include the RP ID (for example, `example.com`) and a fresh challenge.
2. The browser passes the WebAuthn request, including the RP ID, to the authenticator.
3. The authenticator computes `rpIdHash = SHA-256(RP ID)`.
4. The authenticator places `rpIdHash` in `authenticatorData` and returns the credential response through the browser.
5. The RP server computes the expected SHA-256 hash from its own RP ID and compares it with the received `rpIdHash`.
6. If the values do not match, the server rejects the registration response.

**Remember:** the authenticator computes the received `rpIdHash`; the RP server verifies it. The browser transports the request/response but does not compute `rpIdHash`.

## Example

- RP ID: `example.com`
- Hash input: the exact RP ID string `example.com`
- Hash function: SHA-256
- Result: a 32-byte digest (usually represented as 64 hexadecimal characters)
- Where carried: `authenticatorData.rpIdHash`

The actual hash value is not written in this conceptual diagram because it depends on the exact RP ID used by the project.
