- crypt lib: tink
- language: kotlin

```kotlin
        SignatureConfig.register()

        val keytmpl = Ed25519PrivateKeyManager.rawEd25519Template()
        val keysetHandle = KeysetHandle.generateNew(keytmpl)

        //
        // Encoded KeyPair
        //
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
      
        //
        // Raw KeyPair : Method 2
        //
        val keyset1 = CleartextKeysetHandle.getKeyset(keysetHandle)
        val prvKey1 = Ed25519PrivateKey.parseFrom(keyset1.getKey(0).getKeyData().getValue());
        println("raw prv1: " + toHex(prvKey1.keyValue.toByteArray()))
        println("raw pub1: " + toHex(prvKey1.publicKey.keyValue.toByteArray()))

        //
        // Raw KeyPair : method 2
        //
        val method: Method = keysetHandle.javaClass.getDeclaredMethod("getKeyset")
        method.isAccessible = true
        val keyset2 = method.invoke(keysetHandle) as Keyset

        val prvKey2 = Ed25519PrivateKey.parseFrom(keyset2.getKey(0).getKeyData().getValue());
        println("raw prv2: " + toHex(prvKey2.keyValue.toByteArray()))
        println("raw pub2: " + toHex(prvKey2.publicKey.keyValue.toByteArray()))
```