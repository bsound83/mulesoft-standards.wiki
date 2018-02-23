# SSL Certificate Management
MuleSoft is a Java technology and therefore uses Java's native private key / public key strategy. The keystore (*.jks) is the default format that MuleSoft uses when storing ssl certificates.

## Creating a new KeyStore
TODO: Add info here

## Updating a keystore with a new SSL Certificate

- List current certificates in keystore
```
> keytool -list -v -keystore ${keystoreFileName}
```
- If prompted for a password, enter the password.
- the list of certificates will be displayed in the console
  - note the alias of the certificate you are updating
- create certificate signing request
```
> keytool -certreq -alias ${alias} -keystore ${keystoreFileName} -file ${csrFileName} (*.csr)
```
  - obtain certificate from certificate authority
- add the updated certificate (if chained certificates exists)
```
> keytool -trustcacerts -importcert -alias ${alias} -file ${certFileName} -keystore ${keystoreFileName}
```
- add root or intermediate certificates (if does not exist)
```
> -trustcacerts -alias root -file ${certFileName} -keystore ${keystoreFileName}
```
- check certificate imported into keystore
```
> keytool -list -v -keystore ${keystoreFileName}
```
### Sources for assistance
[stackoverflow-link](https://stackoverflow.com/questions/23611688/keytool-error-java-lang-exception-failed-to-establish-chain-from-reply)