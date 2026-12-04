# FIDO2 Passkeys — Task 2

**Project:** Phishing-Resistant Authentication Using FIDO2 Passkeys

## 1. Origin and RP ID

The **origin** identifies the website that makes the WebAuthn request. It consists of the protocol (scheme), host name, and, when specified, port number.

Example:

`https://login.example.com:8443`

The **RP ID (Relying Party ID)** identifies the domain to which the passkey is associated. It is a domain name and does not include the protocol or port.

Example:

`example.com`

The two values are related but have different purposes. The origin identifies where the request came from, while the RP ID defines the domain scope of the credential. An RP ID must be valid for the requesting origin according to WebAuthn rules.

## 2. Fields in clientDataJSON

`clientDataJSON` contains information about the WebAuthn operation. Its main fields are:

| Field | Description |
|---|---|
| `type` | Identifies the operation. Registration uses `webauthn.create`; authentication uses `webauthn.get`. |
| `challenge` | The challenge sent by the server. |
| `origin` | The origin of the website that initiated the request. |
| `crossOrigin` | Indicates whether the request is cross-origin in relation to its ancestors. |
| `tokenBinding` | Optional Token Binding information, when applicable. |

The browser creates the client data and sets the `origin` field based on the actual origin of the calling website. The website's JavaScript does not simply choose this value. The server checks the origin it receives against the origins it allows.

## 3. Meaning of rpIdHash

`rpIdHash` is the SHA-256 hash of the RP ID.

For example, when the RP ID is `example.com`, the value is calculated from the string `example.com` using SHA-256:

`rpIdHash = SHA-256("example.com")`

The authenticator calculates this hash and includes it in `authenticatorData`. The RP server then calculates the expected hash from its configured RP ID and compares it with the received value. If the values do not match, the response must not be accepted.

The browser carries the request and response between the website and authenticator; it is not the component that calculates `rpIdHash`.

## 4. Verification steps in WebAuthn Sections 7.1 and 7.2

The following step numbers refer to the Relying Party verification procedures in the W3C WebAuthn Level 2 specification.

| Check | Section 7.1 — Registration | Section 7.2 — Authentication |
|---|---:|---:|
| `type` | Step 7 | Step 11 |
| `challenge` | Step 8 | Step 12 |
| `origin` | Step 9 | Step 13 |
| `rpIdHash` | Step 13 | Step 15 |

The expected `type` value is `webauthn.create` during registration and `webauthn.get` during authentication.

## 5. What the server stores and what happens to the private key

After successful registration, the RP server stores the credential information needed for future authentication. This normally includes:

- The credential ID.
- The credential public key.
- The account to which the credential belongs.
- The signature counter (`signCount`) and other relevant credential information.

The **private key is not sent to the RP server**. It is protected by the authenticator or passkey system and is used there to create signatures.

There is a difference between device-bound and synced passkeys:

- **Device-bound passkey:** the private key remains associated with that authenticator or device and is not synchronized to other devices.
- **Synced passkey:** a passkey provider can securely synchronize the passkey across a user's devices. This means the credential can be available on more than one device, but the RP server still does not receive the private key. The server stores the public key and credential record.

## References

1. W3C, *Web Authentication: An API for accessing Public Key Credentials — Level 2*, W3C Recommendation, 8 April 2021.  
   https://www.w3.org/TR/webauthn-2/

2. Section 5.8.1 — Client Data Used in WebAuthn Signatures.  
   https://www.w3.org/TR/webauthn-2/#sctn-client-data

3. Section 6.1 — Authenticator Data.  
   https://www.w3.org/TR/webauthn-2/#sctn-authenticator-data

4. Section 7.1 — Registering a New Credential.  
   https://www.w3.org/TR/webauthn-2/#sctn-registering-a-new-credential

5. Section 7.2 — Verifying an Authentication Assertion.  
   https://www.w3.org/TR/webauthn-2/#sctn-verifying-assertion
