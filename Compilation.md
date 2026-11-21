# Compilation

La toolchain est portable, dans `.toolchain/` : JDK 17, SDK Android 34, Gradle 8.9.

```bash
./build.sh testReleaseUnitTest assembleRelease
```

L'APK se trouve dans `app/build/outputs/apk/release/app-release.apk`.

Les tests unitaires couvrent scrypt (RFC 7914), TOTP (RFC 6238), les formats d'import et d'export, et la fusion.

## Signature

La signature utilise `keystore.properties` et `keystore/kerbos-release.jks`. Ces fichiers ne sont pas dans le dépôt.
