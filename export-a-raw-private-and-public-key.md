- crypt lib: tink
- language: kotlin

```kotlin
        SignatureConfig.register()

        val keytmpl = Ed25519PrivateKeyManager.rawEd25519Template()
        val keysetHandle = KeysetHandle.generateNew(keytmpl)

        val prvKeyStream = ByteArrayOutputStream()
        val pubKeyStream = ByteArrayOutputStream()

        CleartextKeysetHandle.write(
            keysetHandle,
            BinaryKeysetWriter.withOutputStream(prvKeyStream)
        )
        CleartextKeysetHandle.write(
            keysetHandle.publicKeysetHandle,
            BinaryKeysetWriter.withOutputStream(pubKeyStream)
        )

        println("encoded prv: " + toHex(prvKeyStream.toByteArray()))
        println("encoded pub: " + toHex(pubKeyStream.toByteArray()))

        val method: Method = keysetHandle.javaClass.getDeclaredMethod("getKeyset")
        method.isAccessible = true
        val keyset = method.invoke(keysetHandle) as Keyset

        val prvKey = Ed25519PrivateKey.parseFrom(keyset.getKey(0).getKeyData().getValue());
        println("raw prv: " + toHex(prvKey.keyValue.toByteArray()))
        println("raw prv: " + toHex(prvKey.publicKey.keyValue.toByteArray()))
```