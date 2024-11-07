# Browser

## Signup

* [Registering a new user / passkey](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API#creating_a_key_pair_and_registering_a_user) uses [credentials.create()](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create)

1. User creates an account at the site, or goes to his account settings | Add passkey
2. Webpage of site calls browser API [credentials.create()](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create) to create a new passkey.
3. Browser passes on these parameters as-is and calls authenticator (meaning the password manager, typically built into the OS) using a native OS function.
4. Authenticator creates a new public/key pair, stores it for this site, and returns the public key. This is the "passkey".
5. Browser returns the passkey as-is as JSON string to the webpage.
6. Webpage sends it to the server, using a site-specific API.
7. Site stores the passkey for that user. From now on, the user can authenticate using that same passkey, on this site.

## Auth

* [Using a passkey to authenticate to a site](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API#authenticating_a_user) uses [credentials.get()](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/get)
1. User is on login webpage of site
2. User enters or selects the username / email address to login as. (Optional: The webpage queries the browser about which passkeys were stored for this site. TODO correct?)
3. Webpage calls server using site-specific API, with the username, for a passkey challenge
4. Site retrieves passkey stored for that username, and returns a challenge for that passkey and that site. The challenge contains a random string and the expected public key.
5. Webpage passes on that challenge as-is and calls browser API [credentials.get()](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/get) with the challenge.
6. The browser passes on that challenge as-is calls the authenticator (meaning the password manager, typically built into the OS) using a native OS function.
7. The authenticator uses the public key to find the private key in its internal storage, and cryptographically signs the challenge with that key.
8. The browser passes on that response as-is as JSON string to the webpage
9. The webpage returns the response as-is to the server using a site-specific API
10. The site compares the signature and challenge with the challenge and public key it sent in step 4. If the signature is correct, this proves that the user was in possession of the private key, and he is authenticated.

# OS authenticator API

The browser calls the following OS native functions of the authenticator to respond to get() and create(). The browser essentially simply passes on the information from the webpage to the authenticator, and back.

* [FIDO2 API spec](https://fidoalliance.org/specs/fido-v2.0-ps-20190130/fido-client-to-authenticator-protocol-v2.0-ps-20190130.html)
* [Firefox-internal API](https://searchfox.org/mozilla-central/source/dom/webauthn/nsIWebAuthnService.idl#43)

## Signup

* [credentials.create()](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create) with [Creation parameters](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredentialCreationOptions)
  * Windows [`WebAuthNAuthenticatorMakeCredential`](https://searchfox.org/mozilla-central/source/dom/webauthn/WinWebAuthnService.cpp#559)
  * MacOS [`createCredentialRegistrationRequestWithChallenge`](https://searchfox.org/mozilla-central/source/dom/webauthn/MacOSWebAuthnService.mm#704)
  * Android [`WebAuthnTokenManager::WebAuthnMakeCredential()`](https://searchfox.org/mozilla-central/source/dom/webauthn/AndroidWebAuthnService.cpp#201)

## Auth

* [credentials.get()](https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/get) with [Request parameters](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredentialRequestOptions)
  * Windows [`WebAuthNAuthenticatorGetAssertion`](https://searchfox.org/mozilla-central/source/dom/webauthn/WinWebAuthnService.cpp#818)
  * MacOS [`createCredentialAssertionRequestWithChallenge`](https://searchfox.org/mozilla-central/source/dom/webauthn/MacOSWebAuthnService.mm#1028)
  * Android [`WebAuthnTokenManager::WebAuthnGetAssertion`](https://searchfox.org/mozilla-central/source/dom/webauthn/AndroidWebAuthnService.cpp#319)
