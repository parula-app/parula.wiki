# Passkey authentication

## Browser

How the browser does passkeys
### Web API for site auth and setup pages

* [Registering a new user / passkey https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API#creating_a_key_pair_and_registering_a_user] uses [credentials.create() https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/create]
* [Using a passkey to authenticate to a site https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API#authenticating_a_user] uses [credentials.get() https://developer.mozilla.org/en-US/docs/Web/API/CredentialsContainer/get]

### What the passkeys contain

* [Creation https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredentialCreationOptions]
* [Request https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredentialRequestOptions]
