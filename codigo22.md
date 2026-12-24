❯ >....                                                                                                cd "$ROOT"

for f in \
  manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt \
  manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt \
  ext/features/network/src/main/java/dev/dspaula/ext/features/network/AdbMdnsDiscovery.java \
  ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java \
  ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java \
  ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java \
  ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java \
  ext/app/build.gradle \
  ext/runtime/build.gradle \
  manager/build.gradle
do
  if test -f "$f"; then
    printf '\n===== %s =====\n' "$f"
    cat "$f"
  fi
done

===== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt =====
package moe.shizuku.manager.adb

import android.os.Build
import android.util.Log
import androidx.annotation.RequiresApi
import com.android.org.conscrypt.Conscrypt
import java.io.Closeable
import java.io.DataInputStream
import java.io.DataOutputStream
import java.net.Socket
import java.nio.ByteBuffer
import java.nio.ByteOrder
import javax.net.ssl.SSLSocket
import java.util.concurrent.atomic.AtomicBoolean

private const val TAG = "AdbPairClient"

private const val kCurrentKeyHeaderVersion = 1.toByte()
private const val kMinSupportedKeyHeaderVersion = 1.toByte()
private const val kMaxSupportedKeyHeaderVersion = 1.toByte()
private const val kMaxPeerInfoSize = 8192
private const val kMaxPayloadSize = kMaxPeerInfoSize * 2

private const val kExportedKeyLabel = "adb-label\u0000"
private const val kExportedKeySize = 64

private const val kPairingPacketHeaderSize = 6

private class PeerInfo(
        val type: Byte,
        data: ByteArray) {

    val data = ByteArray(kMaxPeerInfoSize - 1)

    init {
        data.copyInto(this.data, 0, 0, data.size.coerceAtMost(kMaxPeerInfoSize - 1))
    }

    enum class Type(val value: Byte) {
        ADB_RSA_PUB_KEY(0.toByte()),
        ADB_DEVICE_GUID(1.toByte()),
    }

    fun writeTo(buffer: ByteBuffer) {
        buffer.run {
            put(type)
            put(data)
        }

        Log.d(TAG, "write PeerInfo ${toStringShort()}")
    }

    override fun toString(): String {
        return "PeerInfo(${toStringShort()})"
    }

    fun toStringShort(): String {
        return "type=$type, data=${data.contentToString()}"
    }

    companion object {

        fun readFrom(buffer: ByteBuffer): PeerInfo {
            val type = buffer.get()
            val data = ByteArray(kMaxPeerInfoSize - 1)
            buffer.get(data)
            return PeerInfo(type, data)
        }
    }
}

private class PairingPacketHeader(
        val version: Byte,
        val type: Byte,
        val payload: Int) {

    enum class Type(val value: Byte) {
        SPAKE2_MSG(0.toByte()),
        PEER_INFO(1.toByte())
    }

    fun writeTo(buffer: ByteBuffer) {
        buffer.run {
            put(version)
            put(type)
            putInt(payload)
        }

        Log.d(TAG, "write PairingPacketHeader ${toStringShort()}")
    }

    override fun toString(): String {
        return "PairingPacketHeader(${toStringShort()})"
    }

    fun toStringShort(): String {
        return "version=${version.toInt()}, type=${type.toInt()}, payload=$payload"
    }

    companion object {

        fun readFrom(buffer: ByteBuffer): PairingPacketHeader? {
            val version = buffer.get()
            val type = buffer.get()
            val payload = buffer.int

            if (version < kMinSupportedKeyHeaderVersion || version > kMaxSupportedKeyHeaderVersion) {
                Log.e(TAG, "PairingPacketHeader version mismatch (us=$kCurrentKeyHeaderVersion them=${version})")
                return null
            }
            if (type != Type.SPAKE2_MSG.value && type != Type.PEER_INFO.value) {
                Log.e(TAG, "Unknown PairingPacket type=${type}")
                return null
            }
            if (payload <= 0 || payload > kMaxPayloadSize) {
                Log.e(TAG, "header payload not within a safe payload size (size=${payload})")
                return null
            }

            val header = PairingPacketHeader(version, type, payload)
            Log.d(TAG, "read PairingPacketHeader ${header.toStringShort()}")
            return header
        }
    }
}

private class PairingContext private constructor(private val nativePtr: Long) {

    val msg: ByteArray

    init {
        msg = try {
            nativeMsg(nativePtr)
        } catch (error: Throwable) {
            try {
                nativeDestroy(nativePtr)
            } catch (cleanupError: Throwable) {
                error.addSuppressed(cleanupError)
            }
            throw error
        }
    }

    fun initCipher(theirMsg: ByteArray) = nativeInitCipher(nativePtr, theirMsg)

    fun encrypt(`in`: ByteArray) = nativeEncrypt(nativePtr, `in`)

    fun decrypt(`in`: ByteArray) = nativeDecrypt(nativePtr, `in`)

    fun destroy() = nativeDestroy(nativePtr)

    private external fun nativeMsg(nativePtr: Long): ByteArray

    private external fun nativeInitCipher(nativePtr: Long, theirMsg: ByteArray): Boolean

    private external fun nativeEncrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?

    private external fun nativeDecrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?

    private external fun nativeDestroy(nativePtr: Long)

    companion object {

        fun create(password: ByteArray): PairingContext? {
            val nativePtr = nativeConstructor(true, password)
            return if (nativePtr != 0L) PairingContext(nativePtr) else null
        }

        @JvmStatic
        private external fun nativeConstructor(isClient: Boolean, password: ByteArray): Long
    }
}

@RequiresApi(Build.VERSION_CODES.R)
class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {

    private enum class State {
        Ready,
        ExchangingMsgs,
        ExchangingPeerInfo,
        Stopped
    }

    @Volatile private var socket: Socket? = null
    @Volatile private var sslSocket: SSLSocket? = null
    @Volatile private var closed = false

    private val connectionTimeoutMs = 10_000
    private val readTimeoutMs = 15_000
    private val startGuard = AtomicBoolean(false)

    private fun checkActive() {
        check(!closed) { "Pairing operation was cancelled." }
    }

    private lateinit var inputStream: DataInputStream
    private lateinit var outputStream: DataOutputStream

    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
    private lateinit var pairingContext: PairingContext
    private var state: State = State.Ready

    fun start(): Boolean {
        check(startGuard.compareAndSet(false, true)) {
            "Pairing operation has already been started."
        }
        checkActive()
        return try {
            setupTlsConnection()
            checkActive()

            state = State.ExchangingMsgs
            if (!doExchangeMsgs()) return false

            checkActive()
            state = State.ExchangingPeerInfo
            if (!doExchangePeerInfo()) return false

            checkActive()
            true
        } finally {
            state = State.Stopped
            destroyPairingContext()
            closeTransport()
        }
    }

    private fun setupTlsConnection() {
        checkActive()
        require(port in 1..65535) { "Invalid pairing port." }
        require(pairCode.matches(Regex("\\d{6}"))) { "Pairing code must contain six digits." }

        val tcp = Socket()
        socket = tcp
        checkActive()
        tcp.tcpNoDelay = true
        tcp.connect(java.net.InetSocketAddress(host, port), connectionTimeoutMs)
        tcp.soTimeout = readTimeoutMs
        checkActive()

        val ssl = key.sslContext.socketFactory.createSocket(
            tcp, host, port, true
        ) as SSLSocket
        sslSocket = ssl
        checkActive()
        ssl.soTimeout = readTimeoutMs
        ssl.startHandshake()
        checkActive()

        Log.d(TAG, "Handshake succeeded.")
        inputStream = DataInputStream(ssl.inputStream)
        outputStream = DataOutputStream(ssl.outputStream)

        val pairCodeBytes = pairCode.toByteArray(Charsets.UTF_8)
        var keyMaterial: ByteArray? = null
        try {
            val exported = Conscrypt.exportKeyingMaterial(
                ssl, kExportedKeyLabel, null, kExportedKeySize
            )
            keyMaterial = exported

            val passwordBytes = ByteArray(pairCodeBytes.size + exported.size)
            try {
                pairCodeBytes.copyInto(passwordBytes)
                exported.copyInto(passwordBytes, pairCodeBytes.size)
                val context = PairingContext.create(passwordBytes)
                checkNotNull(context) { "Unable to create PairingContext." }
                pairingContext = context
            } finally {
                passwordBytes.fill(0)
            }
        } finally {
            pairCodeBytes.fill(0)
            keyMaterial?.fill(0)
        }
    }

    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
    }

    private fun readHeader(): PairingPacketHeader? {
        checkActive()
        val bytes = ByteArray(kPairingPacketHeaderSize)
        inputStream.readFully(bytes)
        val buffer = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN)
        return PairingPacketHeader.readFrom(buffer)
    }

    private fun writeHeader(header: PairingPacketHeader, payload: ByteArray) {
        checkActive()
        val buffer = ByteBuffer.allocate(kPairingPacketHeaderSize).order(ByteOrder.BIG_ENDIAN)
        header.writeTo(buffer)

        outputStream.write(buffer.array())
        outputStream.write(payload)
        Log.d(TAG, "write payload, size=${payload.size}")
    }

    private fun doExchangeMsgs(): Boolean {
        val msg = pairingContext.msg
        val size = msg.size

        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
        writeHeader(ourHeader, msg)

        val theirHeader = readHeader() ?: return false
        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false

        val theirMessage = ByteArray(theirHeader.payload)
        inputStream.readFully(theirMessage)

        if (!pairingContext.initCipher(theirMessage)) return false
        return true
    }

    private fun doExchangePeerInfo(): Boolean {
        val buf = ByteBuffer.allocate(kMaxPeerInfoSize).order(ByteOrder.BIG_ENDIAN)
        peerInfo.writeTo(buf)

        val outbuf = pairingContext.encrypt(buf.array()) ?: return false

        val ourHeader = createHeader(PairingPacketHeader.Type.PEER_INFO, outbuf.size)
        writeHeader(ourHeader, outbuf)

        val theirHeader = readHeader() ?: return false
        if (theirHeader.type != PairingPacketHeader.Type.PEER_INFO.value) return false

        val theirMessage = ByteArray(theirHeader.payload)
        inputStream.readFully(theirMessage)

        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
        if (decrypted.size != kMaxPeerInfoSize) {
            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
            return false
        }
        val theirPeerInfo = PeerInfo.readFrom(ByteBuffer.wrap(decrypted))
        Log.d(TAG, theirPeerInfo.toString())
        return true
    }

    override fun close() {
        closed = true
        closeTransport()
    }

    private fun closeTransport() {
        try { sslSocket?.close() } catch (_: Exception) { }
        try { socket?.close() } catch (_: Exception) { }
    }

    private fun destroyPairingContext() {
        if (::pairingContext.isInitialized) {
            try {
                pairingContext.destroy()
            } catch (e: Exception) {
                Log.w(TAG, "Unable to destroy pairing context cleanly.", e)
            }
        }
    }

    companion object {

        init {
            System.loadLibrary("adb")
        }

        @JvmStatic
        external fun available(): Boolean
    }
}

===== manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt =====
package moe.shizuku.manager.adb

import android.annotation.SuppressLint
import android.content.SharedPreferences
import android.os.Build
import android.security.keystore.KeyGenParameterSpec
import android.security.keystore.KeyProperties
import android.util.Base64
import android.util.Log
import androidx.annotation.RequiresApi
import androidx.core.content.edit
import org.bouncycastle.asn1.x500.X500Name
import org.bouncycastle.asn1.x509.SubjectPublicKeyInfo
import org.bouncycastle.cert.X509v3CertificateBuilder
import org.bouncycastle.operator.jcajce.JcaContentSignerBuilder
import rikka.core.ktx.unsafeLazy
import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity
import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity
import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder
import java.io.ByteArrayInputStream
import java.math.BigInteger
import java.net.Socket
import java.security.*
import java.security.cert.CertificateFactory
import java.security.cert.X509Certificate
import java.security.interfaces.RSAPrivateKey
import java.security.interfaces.RSAPublicKey
import java.security.spec.PKCS8EncodedKeySpec
import java.security.spec.RSAKeyGenParameterSpec
import java.security.spec.RSAPublicKeySpec
import java.util.*
import javax.crypto.Cipher
import javax.crypto.KeyGenerator
import javax.crypto.spec.GCMParameterSpec
import javax.crypto.spec.SecretKeySpec
import javax.net.ssl.SSLContext
import javax.net.ssl.SSLEngine
import javax.net.ssl.X509ExtendedKeyManager
import javax.net.ssl.X509ExtendedTrustManager

private const val TAG = "AdbKey"

class AdbKey(private val adbKeyStore: AdbKeyStore, name: String) : SharedAdbIdentity, AdbTlsIdentity {

    companion object {

        private const val ANDROID_KEYSTORE = "AndroidKeyStore"
        private const val ENCRYPTION_KEY_ALIAS = "_adbkey_encryption_key_"
        private const val ENCRYPTION_MODE_KEY = "adbkey_encryption_mode"
        private const val SOFTWARE_ENCRYPTION_KEY = "adbkey_software_key"
        private const val MODE_KEYSTORE = "keystore"
        private const val MODE_SOFTWARE = "software"
        private const val TRANSFORMATION = "AES/GCM/NoPadding"

        private const val IV_SIZE_IN_BYTES = 12
        private const val TAG_SIZE_IN_BYTES = 16

        private val PADDING = byteArrayOf(
                0x00, 0x01, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, 0x00,
                0x30, 0x21, 0x30, 0x09, 0x06, 0x05, 0x2b, 0x0e, 0x03, 0x02, 0x1a, 0x05, 0x00,
                0x04, 0x14)
    }

    private val encryptionKey: Key

    private val privateKey: RSAPrivateKey
    private val publicKey: RSAPublicKey
    private val certificate: X509Certificate

    init {
        this.encryptionKey = getOrCreateEncryptionKey() ?: error("Failed to generate encryption key with AndroidKeyManager.")

        this.privateKey = getOrCreatePrivateKey()
        this.publicKey = KeyFactory.getInstance("RSA").generatePublic(RSAPublicKeySpec(privateKey.modulus, RSAKeyGenParameterSpec.F4)) as RSAPublicKey

        val signer = JcaContentSignerBuilder("SHA256withRSA").build(privateKey)
        val x509Certificate = X509v3CertificateBuilder(X500Name("CN=00"),
                BigInteger.ONE,
                Date(0),
                Date(2461449600 * 1000),
                Locale.ROOT,
                X500Name("CN=00"),
                SubjectPublicKeyInfo.getInstance(publicKey.encoded)
        ).build(signer)
        this.certificate = CertificateFactory.getInstance("X.509")
                .generateCertificate(ByteArrayInputStream(x509Certificate.encoded)) as X509Certificate

    }

    val adbPublicKey: ByteArray by unsafeLazy {
        AdbPublicKeyEncoder.encode(publicKey, name)
    }

    private fun getOrCreateEncryptionKey(): Key {
        val hasStoredIdentity = adbKeyStore.get() != null
        val storedMode = adbKeyStore.getString(ENCRYPTION_MODE_KEY)

        if (storedMode == MODE_KEYSTORE) {
            return getAndroidKeystoreKey(createIfMissing = !hasStoredIdentity)
        }
        if (storedMode == MODE_SOFTWARE) {
            return getSoftwareEncryptionKey(hasStoredIdentity)
        }
        if (storedMode != null) {
            throw GeneralSecurityException("Unknown stored ADB encryption mode")
        }

        // Legacy Manager identities used this alias. Require the original
        // key; never generate a replacement for existing ciphertext.
        if (hasStoredIdentity) {
            val key = getAndroidKeystoreKey(createIfMissing = false)
            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
            return key
        }

        // Only a new identity may fall back to software encryption.
        val key = try {
            getAndroidKeystoreKey(createIfMissing = true)
        } catch (exception: Exception) {
            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_SOFTWARE)
            return getSoftwareEncryptionKey(hasStoredIdentity = false)
        }

        // Do not turn a metadata persistence failure into a software fallback.
        adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
        return key
    }

    private fun getAndroidKeystoreKey(createIfMissing: Boolean): Key {
        val keyStore = KeyStore.getInstance(ANDROID_KEYSTORE)
        keyStore.load(null)

        val existing = keyStore.getKey(ENCRYPTION_KEY_ALIAS, null)
        if (existing != null) {
            if (existing !is javax.crypto.SecretKey) {
                throw GeneralSecurityException("ADB encryption alias is not an AES secret key")
            }
            return existing
        }

        if (!createIfMissing) {
            throw GeneralSecurityException(
                "Android Keystore ADB encryption key is missing; refusing to replace the stored identity"
            )
        }

        val parameterSpec = KeyGenParameterSpec.Builder(
            ENCRYPTION_KEY_ALIAS,
            KeyProperties.PURPOSE_DECRYPT or KeyProperties.PURPOSE_ENCRYPT
        )
            .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
            .setKeySize(256)
            .build()
        val keyGenerator = KeyGenerator.getInstance(
            KeyProperties.KEY_ALGORITHM_AES,
            ANDROID_KEYSTORE
        )
        keyGenerator.init(parameterSpec)
        return keyGenerator.generateKey()
    }

    private fun getSoftwareEncryptionKey(hasStoredIdentity: Boolean): Key {
        val encoded = adbKeyStore.getString(SOFTWARE_ENCRYPTION_KEY)
        if (encoded != null) {
            val bytes = try {
                Base64.decode(encoded, Base64.NO_WRAP)
            } catch (exception: IllegalArgumentException) {
                throw GeneralSecurityException("Stored software ADB encryption key is invalid", exception)
            }
            if (bytes.size != 32) {
                bytes.fill(0)
                throw GeneralSecurityException("Stored software ADB encryption key has an invalid size")
            }
            return try {
                SecretKeySpec(bytes, "AES")
            } finally {
                bytes.fill(0)
            }
        }

        if (hasStoredIdentity) {
            throw GeneralSecurityException(
                "Software ADB encryption key is missing; refusing to replace the stored identity"
            )
        }

        val bytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
        try {
            adbKeyStore.putString(
                SOFTWARE_ENCRYPTION_KEY,
                Base64.encodeToString(bytes, Base64.NO_WRAP)
            )
            return SecretKeySpec(bytes, "AES")
        } finally {
            bytes.fill(0)
        }
    }

    private fun encrypt(plaintext: ByteArray, aad: ByteArray?): ByteArray? {
        if (plaintext.size > Int.MAX_VALUE - IV_SIZE_IN_BYTES - TAG_SIZE_IN_BYTES) {
            return null
        }
        val ciphertext = ByteArray(IV_SIZE_IN_BYTES + plaintext.size + TAG_SIZE_IN_BYTES)
        val cipher = Cipher.getInstance(TRANSFORMATION)
        cipher.init(Cipher.ENCRYPT_MODE, encryptionKey)
        cipher.updateAAD(aad)
        cipher.doFinal(plaintext, 0, plaintext.size, ciphertext, IV_SIZE_IN_BYTES)
        System.arraycopy(cipher.iv, 0, ciphertext, 0, IV_SIZE_IN_BYTES)
        return ciphertext
    }

    private fun decrypt(ciphertext: ByteArray, aad: ByteArray?): ByteArray? {
        if (ciphertext.size < IV_SIZE_IN_BYTES + TAG_SIZE_IN_BYTES) {
            return null
        }
        val params = GCMParameterSpec(8 * TAG_SIZE_IN_BYTES, ciphertext, 0, IV_SIZE_IN_BYTES)
        val cipher = Cipher.getInstance(TRANSFORMATION)
        cipher.init(Cipher.DECRYPT_MODE, encryptionKey, params)
        cipher.updateAAD(aad)
        return cipher.doFinal(ciphertext, IV_SIZE_IN_BYTES, ciphertext.size - IV_SIZE_IN_BYTES)
    }

    private fun getOrCreatePrivateKey(): RSAPrivateKey {
        var privateKey: RSAPrivateKey? = null

        val aad = ByteArray(16)
        "adbkey".toByteArray().copyInto(aad)

        val ciphertext = adbKeyStore.get()
        if (ciphertext != null) {
            val plaintext = decrypt(ciphertext, aad)
                ?: throw GeneralSecurityException("Stored ADB identity ciphertext is invalid")
            try {
                val keyFactory = KeyFactory.getInstance("RSA")
                return keyFactory.generatePrivate(
                    PKCS8EncodedKeySpec(plaintext)
                ) as RSAPrivateKey
            } catch (exception: Exception) {
                throw GeneralSecurityException(
                    "Stored ADB identity cannot be recovered; refusing to replace it",
                    exception
                )
            } finally {
                plaintext.fill(0)
            }
        }

        val keyPairGenerator = KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_RSA)
        keyPairGenerator.initialize(RSAKeyGenParameterSpec(2048, RSAKeyGenParameterSpec.F4))
        val generated = keyPairGenerator.generateKeyPair()
        val createdPrivateKey = generated.private as RSAPrivateKey
        val encodedPrivateKey = createdPrivateKey.encoded
        try {
            val encrypted = encrypt(encodedPrivateKey, aad)
                ?: throw GeneralSecurityException("Unable to encrypt the new ADB identity")
            adbKeyStore.put(encrypted)
        } finally {
            encodedPrivateKey.fill(0)
        }
        return createdPrivateKey
    }

    override fun signToken(token: ByteArray): ByteArray = sign(token)

    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey

    fun sign(data: ByteArray?): ByteArray {
        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
        cipher.update(PADDING)
        return cipher.doFinal(data)
    }

    private val keyManager
        get() = object : X509ExtendedKeyManager() {
            private val alias = "key"

            override fun chooseClientAlias(keyTypes: Array<out String>, issuers: Array<out Principal>?, socket: Socket?): String? {
                Log.d(TAG, "chooseClientAlias: keyType=${keyTypes.contentToString()}, issuers=${issuers?.contentToString()}")
                for (keyType in keyTypes) {
                    if (keyType == "RSA") return alias
                }
                return null
            }

            override fun getCertificateChain(alias: String?): Array<X509Certificate>? {
                Log.d(TAG, "getCertificateChain: alias=$alias")
                return if (alias == this.alias) arrayOf(certificate) else null
            }

            override fun getPrivateKey(alias: String?): PrivateKey? {
                Log.d(TAG, "getPrivateKey: alias=$alias")
                return if (alias == this.alias) privateKey else null
            }

            override fun getClientAliases(keyType: String?, issuers: Array<out Principal>?): Array<String>? {
                return null
            }

            override fun getServerAliases(keyType: String, issuers: Array<out Principal>?): Array<String>? {
                return null
            }

            override fun chooseServerAlias(keyType: String, issuers: Array<out Principal>?, socket: Socket?): String? {
                return null
            }
        }


    private val trustManager
        get() =
            @RequiresApi(Build.VERSION_CODES.R)
            object : X509ExtendedTrustManager() {

                @SuppressLint("TrustAllX509TrustManager")
                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
                }

                @SuppressLint("TrustAllX509TrustManager")
                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
                }

                @SuppressLint("TrustAllX509TrustManager")
                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?) {
                }

                @SuppressLint("TrustAllX509TrustManager")
                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
                }

                @SuppressLint("TrustAllX509TrustManager")
                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
                }

                @SuppressLint("TrustAllX509TrustManager")
                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?) {
                }

                override fun getAcceptedIssuers(): Array<X509Certificate> {
                    return emptyArray()
                }
            }

    @delegate:RequiresApi(Build.VERSION_CODES.R)
    val sslContext: SSLContext by unsafeLazy {
        val sslContext = SSLContext.getInstance("TLSv1.3")
        sslContext.init(arrayOf(keyManager), arrayOf(trustManager), SecureRandom())
        sslContext
    }

    @RequiresApi(Build.VERSION_CODES.R)
    override fun getTlsContext(): SSLContext = sslContext
}

interface AdbKeyStore {

    fun put(bytes: ByteArray)

    fun get(): ByteArray?

    fun getString(key: String): String?

    fun putString(key: String, value: String)
}

class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {

    private val preferenceKey = "adbkey"

    override fun put(bytes: ByteArray) {
        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
            throw IllegalStateException("Unable to persist encrypted ADB identity")
        }
    }

    override fun get(): ByteArray? {
        if (!preference.contains(preferenceKey)) return null
        val encoded = preference.getString(preferenceKey, null)
            ?: throw GeneralSecurityException("Stored ADB identity is invalid")
        return Base64.decode(encoded, Base64.NO_WRAP)
    }

    override fun getString(key: String): String? = preference.getString(key, null)

    override fun putString(key: String, value: String) {
        if (!preference.edit().putString(key, value).commit()) {
            throw IllegalStateException("Unable to persist ADB identity metadata")
        }
    }
}

===== ext/features/network/src/main/java/dev/dspaula/ext/features/network/AdbMdnsDiscovery.java =====
package dev.dspaula.ext.features.network;

import android.os.CancellationSignal;
import androidx.annotation.NonNull;

import java.util.List;

/**
 * Discovers ADB Wireless endpoints through mDNS.
 *
 * <p>Pairing and connection use different mDNS service types and must never
 * be treated as interchangeable endpoints.</p>
 *
 * <p>The implementation must preserve both host and port returned by mDNS.
 * It must not infer a port from a previous discovery or substitute a
 * remembered TCP port.</p>
 */
public interface AdbMdnsDiscovery {

    String SERVICE_PAIRING = "_adb-tls-pairing._tcp";
    String SERVICE_CONNECT = "_adb-tls-connect._tcp";

    /**
     * Discovers endpoints advertising the Wireless pairing service.
     *
     * <p>Discovery must use a bounded timeout and stop promptly when the
     * supplied cancellation signal is cancelled.</p>
     *
     * @return discovered pairing endpoints, possibly empty
     */
    @NonNull
    List<Endpoint> discoverPairingEndpoints(
            @NonNull CancellationSignal cancellationSignal);

    /**
     * Discovers endpoints advertising the authenticated Wireless connection
     * service.
     *
     * <p>Discovery must use a bounded timeout and stop promptly when the
     * supplied cancellation signal is cancelled.</p>
     *
     * @return discovered connection endpoints, possibly empty
     */
    @NonNull
    List<Endpoint> discoverConnectionEndpoints(
            @NonNull CancellationSignal cancellationSignal);

    /**
     * Complete network endpoint resolved through mDNS.
     */
    final class Endpoint {
        private final String host;
        private final int port;

        public Endpoint(@NonNull String host, int port) {
            if (host.trim().isEmpty()) {
                throw new IllegalArgumentException("Host must not be empty");
            }
            if (port < 1 || port > 65535) {
                throw new IllegalArgumentException("Invalid endpoint port");
            }

            this.host = host;
            this.port = port;
        }

        @NonNull
        public String getHost() {
            return host;
        }

        public int getPort() {
            return port;
        }

        @Override
        public boolean equals(Object other) {
            if (this == other) return true;
            if (!(other instanceof Endpoint)) return false;

            Endpoint endpoint = (Endpoint) other;
            return port == endpoint.port && host.equals(endpoint.host);
        }

        @Override
        public int hashCode() {
            return 31 * host.hashCode() + port;
        }
    }
}

===== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java =====
package dev.dspaula.ext.runtime.start.adb;

import android.os.Build;
import android.os.CancellationSignal;
import android.os.OperationCanceledException;

import androidx.annotation.NonNull;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.Socket;
import java.util.Locale;
import java.util.Objects;

import javax.net.ssl.SSLException;
import javax.net.ssl.SSLSocket;

import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

/**
 * Implements the ADB Wireless TLS upgrade:
 * A_CNXN -> A_STLS -> TLS handshake -> A_CNXN over TLS.
 *
 * Pairing is deliberately not performed here. The persistent client certificate
 * must already have been authorized by the device's Wireless Debugging pairing flow.
 */
public final class SocketAdbWirelessTlsTransportAuthenticator
        implements AdbTransportAuthenticator {

    private static final int CONNECT_TIMEOUT_MILLIS = 5_000;
    private static final int READ_TIMEOUT_MILLIS = 30_000;

    @FunctionalInterface
    interface TlsSocketFactory {
        SSLSocket create(Socket socket, String host, int port) throws IOException;
    }

    private final TlsSocketFactory tlsSocketFactory;

    public SocketAdbWirelessTlsTransportAuthenticator(
            @NonNull AdbTlsIdentity identity) {
        this(createFactory(identity));
    }

    SocketAdbWirelessTlsTransportAuthenticator(
            @NonNull TlsSocketFactory tlsSocketFactory) {
        this.tlsSocketFactory = Objects.requireNonNull(
                tlsSocketFactory, "tlsSocketFactory");
    }

    private static TlsSocketFactory createFactory(AdbTlsIdentity identity) {
        Objects.requireNonNull(identity, "identity");

        return (socket, host, port) -> {
            Socket wrapped = identity.getTlsContext()
                    .getSocketFactory()
                    .createSocket(socket, host, port, true);

            if (!(wrapped instanceof SSLSocket)) {
                throw new IOException("TLS socket factory returned a non-SSL socket");
            }
            return (SSLSocket) wrapped;
        };
    }

    @NonNull
    @Override
    public AuthenticatedAdbConnection authenticate(
            @NonNull NetworkTransportSelector.Candidate candidate,
            @NonNull CancellationSignal cancellationSignal)
            throws AdbOperationException {

        Objects.requireNonNull(candidate, "candidate");
        Objects.requireNonNull(cancellationSignal, "cancellationSignal");

        if (candidate.getTransport()
                != NetworkTransportSelector.Transport.WIRELESS_TLS) {
            throw new AdbOperationException(
                    "INVALID_ADB_TRANSPORT",
                    "The Wireless TLS authenticator received a classic TCP candidate.",
                    false);
        }

        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) {
            throw new AdbOperationException(
                    "ADB_TLS_UNSUPPORTED",
                    "ADB Wireless TLS requires Android 11 or newer.",
                    false);
        }

        String host = candidate.getHost();
        int port = candidate.getPort();

        if (host == null || host.trim().isEmpty()
                || port < 1 || port > 65535) {
            throw new AdbOperationException(
                    "INVALID_ADB_ENDPOINT",
                    "The discovered Wireless TLS endpoint is invalid.",
                    false);
        }

        Socket socket = new Socket();
        SSLSocket tlsSocket = null;
        boolean authenticated = false;

        CancellationSignal.OnCancelListener cancelListener = () -> closeQuietly(socket);

        try {
            cancellationSignal.throwIfCanceled();
            cancellationSignal.setOnCancelListener(cancelListener);
            cancellationSignal.throwIfCanceled();

            socket.connect(
                    new InetSocketAddress(host, port),
                    CONNECT_TIMEOUT_MILLIS);
            socket.setSoTimeout(READ_TIMEOUT_MILLIS);
            socket.setTcpNoDelay(true);

            AdbPacketReader plainReader =
                    new AdbPacketReader(socket.getInputStream());
            AdbPacketWriter plainWriter =
                    new AdbPacketWriter(socket.getOutputStream());

            // Initial ADB greeting. The wireless daemon answers with A_STLS.
            plainWriter.write(new AdbMessage(
                    AdbProtocol.A_CNXN,
                    AdbProtocol.A_VERSION,
                    AdbProtocol.A_MAXDATA,
                    "host::"));

            AdbMessage response = readRequired(
                    plainReader, cancellationSignal);

            if (response.getCommand() != AdbProtocol.A_STLS) {
                throw protocolFailure(
                        "The Wireless TLS endpoint did not request an A_STLS upgrade.");
            }

            // Accept the TLS upgrade before wrapping the existing TCP socket.
            plainWriter.write(new AdbMessage(
                    AdbProtocol.A_STLS,
                    AdbProtocol.A_STLS_VERSION,
                    0,
                    new byte[0]));

            tlsSocket = tlsSocketFactory.create(socket, host, port);
            tlsSocket.setSoTimeout(READ_TIMEOUT_MILLIS);
            tlsSocket.setTcpNoDelay(true);
            tlsSocket.startHandshake();

            cancellationSignal.throwIfCanceled();

            // The authenticated ADB connection banner is inside the TLS channel.
            AdbPacketReader tlsReader =
                    new AdbPacketReader(tlsSocket.getInputStream());

            response = readRequired(tlsReader, cancellationSignal);

            if (response.getCommand() != AdbProtocol.A_CNXN) {
                throw protocolFailure(
                        "The TLS channel did not return an A_CNXN response.");
            }

            if (response.getArg0() <= 0 || response.getArg1() <= 0) {
                throw protocolFailure(
                        "The TLS A_CNXN response contains invalid protocol limits.");
            }

            int maxData = Math.min(
                    response.getArg1(),
                    AdbProtocol.A_MAXDATA);

            AuthenticatedAdbConnection connection =
                    new SocketAuthenticatedAdbConnection(tlsSocket, maxData);

            authenticated = true;
            return connection;

        } catch (OperationCanceledException exception) {
            throw exception;

        } catch (SSLException exception) {
            if (cancellationSignal.isCanceled()) {
                throw new OperationCanceledException(
                        "ADB Wireless TLS authentication was cancelled.");
            }

            if (isCertificateUnknown(exception)) {
                throw new AdbOperationException(
                        "ADB_PAIRING_REQUIRED",
                        "This device has not authorized this ADB identity. "
                                + "Complete Wireless Debugging pairing once.",
                        false,
                        exception);
            }

            throw new AdbOperationException(
                    "ADB_TLS_HANDSHAKE_FAILED",
                    "The Wireless TLS handshake failed.",
                    true,
                    exception);

        } catch (AdbOperationException exception) {
            throw exception;

        } catch (IOException exception) {
            if (cancellationSignal.isCanceled()) {
                throw new OperationCanceledException(
                        "ADB Wireless TLS authentication was cancelled.");
            }

            throw new AdbOperationException(
                    "ADB_TLS_CONNECTION_FAILED",
                    "Could not establish the authenticated Wireless TLS connection.",
                    true,
                    exception);

        } finally {
            cancellationSignal.setOnCancelListener(null);

            if (!authenticated) {
                if (tlsSocket != null) {
                    closeQuietly(tlsSocket);
                } else {
                    closeQuietly(socket);
                }
            }
        }
    }

    private static AdbMessage readRequired(
            AdbPacketReader reader,
            CancellationSignal cancellationSignal) throws IOException {
        cancellationSignal.throwIfCanceled();

        AdbMessage message = reader.read();

        cancellationSignal.throwIfCanceled();

        if (message == null) {
            throw new IOException("ADB peer closed the connection during TLS negotiation");
        }
        return message;
    }

    static boolean isCertificateUnknown(Throwable throwable) {
        for (Throwable current = throwable;
             current != null;
             current = current.getCause()) {

            String message = current.getMessage();
            if (message == null) continue;

            String normalized = message.toUpperCase(Locale.ROOT);
            if (normalized.contains("CERTIFICATE_UNKNOWN")
                    || normalized.contains("UNKNOWN_CA")
                    || normalized.contains("BAD_CERTIFICATE")
                    || normalized.contains("CERTIFICATE_REVOKED")) {
                return true;
            }
        }
        return false;
    }

    private static AdbOperationException protocolFailure(String message) {
        return new AdbOperationException(
                "ADB_TLS_PROTOCOL_ERROR",
                message,
                false);
    }

    private static void closeQuietly(Socket socket) {
        try {
            socket.close();
        } catch (IOException ignored) {
            // Preserve the original authentication result.
        }
    }
}

===== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java =====
package dev.dspaula.ext.runtime.start;

import android.content.Context;
import android.content.ContextWrapper;
import android.content.pm.PackageManager;
import android.os.CancellationSignal;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.InputStream;
import java.io.OutputStream;
import java.util.Collections;
import java.util.List;

import dev.dspaula.ext.core.start.StartResult;
import dev.dspaula.ext.features.network.AdbMdnsDiscovery;
import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
import dev.dspaula.ext.features.network.NetworkAvailability;
import dev.dspaula.ext.features.network.NetworkPreferences;
import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.features.network.TcpEndpointProbe;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuState;
import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;

import static org.junit.Assert.*;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class NetworkShizukuStartOperationTest {

    @Test
    public void tcpStartsShizukuWhenNsdIsUnavailable() {
        FakeClient client = new FakeClient();
        FakeConnection connection = new FakeConnection();
        FakeLauncher launcher = new FakeLauncher(client);

        int[] persistedPort = {0};
        int[] authenticationCount = {0};

        NetworkPreferences preferences = new NetworkPreferences() {
            @Override public boolean isTcpModeEnabled() { return true; }
            @Override public void setTcpModeEnabled(boolean enabled) { }
            @Override public int getLastAuthenticatedTcpPort() {
                return 37123;
            }
            @Override public void setLastAuthenticatedTcpPort(int port) {
                persistedPort[0] = port;
            }
            @Override public void clearLastAuthenticatedTcpPort() {
                persistedPort[0] = 0;
            }
        };

        AndroidNsdMdnsDiscovery unavailableNsd =
                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());

        NetworkTransportSelector selector = new NetworkTransportSelector(
                preferences,
                new NetworkAvailability() {
                    @Override public boolean isNetworkAvailable() {
                        return true;
                    }
                    @Override public boolean isWifiConnected() {
                        return true;
                    }
                    @Override public boolean isMulticastDiscoveryAvailable() {
                        return true;
                    }
                },
                (host, port, timeout, signal) -> {
                    assertEquals("127.0.0.1", host);
                    assertEquals(37123, port);
                    return true;
                },
                unavailableNsd);

        NetworkShizukuStartOperation operation =
                new NetworkShizukuStartOperation(
                        client,
                        selector,
                        (candidate, signal) -> {
                            authenticationCount[0]++;
                            assertEquals(
                                    NetworkTransportSelector.Transport.TCP_CLASSIC,
                                    candidate.getTransport());
                            assertEquals("127.0.0.1", candidate.getHost());
                            assertEquals(37123, candidate.getPort());
                            return connection;
                        },
                        launcher,
                        "127.0.0.1");

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.STARTED, result.getStatus());
        assertEquals(1, authenticationCount[0]);
        assertEquals(1, launcher.launchCount);
        assertEquals(1, connection.closeCount);
        assertEquals(37123, persistedPort[0]);
        assertTrue(client.isBinderAlive());
        assertEquals(0, client.listenerCount());
    }

    @Test
    public void returnsStructuredRetryableFailureWhenNoTransportIsAvailable() {
        FakeClient client = new FakeClient();
        FakeLauncher launcher = new FakeLauncher(client);

        NetworkPreferences preferences = new NetworkPreferences() {
            @Override public boolean isTcpModeEnabled() { return false; }
            @Override public void setTcpModeEnabled(boolean enabled) { }
            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
            @Override public void setLastAuthenticatedTcpPort(int port) { }
            @Override public void clearLastAuthenticatedTcpPort() { }
        };

        AndroidNsdMdnsDiscovery unavailableNsd =
                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());

        NetworkTransportSelector selector = new NetworkTransportSelector(
                preferences,
                new NetworkAvailability() {
                    @Override public boolean isNetworkAvailable() {
                        return true;
                    }
                    @Override public boolean isWifiConnected() {
                        return true;
                    }
                    @Override public boolean isMulticastDiscoveryAvailable() {
                        return true;
                    }
                },
                (host, port, timeout, signal) -> {
                    fail("TCP probe must not run when TCP mode is disabled");
                    return false;
                },
                unavailableNsd);

        NetworkShizukuStartOperation operation =
                new NetworkShizukuStartOperation(
                        client,
                        selector,
                        (candidate, signal) -> {
                            fail("Authentication must not run without candidates");
                            return new FakeConnection();
                        },
                        launcher,
                        "127.0.0.1");

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
        assertNotNull(result.getError());
        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
        assertEquals(0, launcher.launchCount);
        assertEquals(0, client.listenerCount());
    }

    private static final class ContextWithoutNsd extends ContextWrapper {

        ContextWithoutNsd() {
            super(null);
        }

        @Override
        public Context getApplicationContext() {
            return this;
        }

        @Override
        public Object getSystemService(String name) {
            return null;
        }
    }

    @Test
    public void launchesAndConfirmsBinderThenClosesConnection() {
        FakeClient client = new FakeClient();
        FakeConnection connection = new FakeConnection();
        FakeLauncher launcher = new FakeLauncher(client);

        NetworkShizukuStartOperation operation = createOperation(
                client,
                (candidate, signal) -> connection,
                launcher);

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.STARTED, result.getStatus());
        assertEquals(1, launcher.launchCount);
        assertEquals(1, connection.closeCount);
        assertTrue(client.isBinderAlive());
        assertEquals(0, client.listenerCount());
        assertEquals("launch", launcher.lastEvent);
    }

    @Test
    public void alreadyRunningDoesNotAuthenticateOrLaunch() {
        FakeClient client = new FakeClient();
        client.binderAlive = true;

        FakeConnection connection = new FakeConnection();
        FakeLauncher launcher = new FakeLauncher(client);

        NetworkShizukuStartOperation operation = createOperation(
                client,
                (candidate, signal) -> {
                    fail("Authentication must not run when Binder is alive");
                    return connection;
                },
                launcher);

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
        assertEquals(0, launcher.launchCount);
        assertEquals(0, connection.closeCount);
    }

    @Test
    public void authenticationFailureDoesNotLaunchOrPersistSuccessfulConnection() {
        FakeClient client = new FakeClient();
        FakeLauncher launcher = new FakeLauncher(client);

        NetworkShizukuStartOperation operation = createOperation(
                client,
                (candidate, signal) -> {
                    throw new AdbOperationException(
                            "ADB_AUTH_FAILED", "Authentication rejected", true);
                },
                launcher);

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
        assertEquals("ADB_AUTH_FAILED", result.getError().getCode());
        assertEquals(0, launcher.launchCount);
    }

    @Test
    public void cancelledOperationDoesNotStartClientOrAuthenticate() {
        FakeClient client = new FakeClient();
        FakeLauncher launcher = new FakeLauncher(client);
        CancellationSignal cancellation = new CancellationSignal();
        cancellation.cancel();

        NetworkShizukuStartOperation operation = createOperation(
                client,
                (candidate, signal) -> {
                    fail("Authentication must not run after cancellation");
                    return new FakeConnection();
                },
                launcher);

        StartResult result = operation.execute(cancellation);

        assertEquals(StartResult.Status.CANCELLED, result.getStatus());
        assertFalse(client.started);
        assertEquals(0, launcher.launchCount);
    }

    @Test
    public void launcherFailureClosesAuthenticatedConnection() {
        FakeClient client = new FakeClient();
        FakeConnection connection = new FakeConnection();

        AdbServerLauncher failingLauncher = (authenticated, signal) -> {
            assertSame(connection, authenticated);
            throw new AdbOperationException(
                    "ADB_SERVER_LAUNCH_FAILED", "Shell launch failed", true);
        };

        NetworkShizukuStartOperation operation = createOperation(
                client,
                (candidate, signal) -> connection,
                failingLauncher);

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
        assertEquals("ADB_SERVER_LAUNCH_FAILED", result.getError().getCode());
        assertEquals(1, connection.closeCount);
        assertFalse(client.isBinderAlive());
        assertEquals(0, client.listenerCount());
    }


    @Test
    public void tcpSuccessDoesNotPrepareOrDiscoverWireless() {
        FakeClient client = new FakeClient();
        FakeConnection connection = new FakeConnection();
        FakeLauncher launcher = new FakeLauncher(client);
        int[] prepareCount = {0};
        int[] discoveryCount = {0};

        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
                Collections.singletonList(
                        new AdbMdnsDiscovery.Endpoint("192.168.1.20", 37123)),
                () -> discoveryCount[0]++);

        NetworkTransportSelector selector = createSelector(
                true, true, (host, port, timeout, signal) -> true, mdns);

        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
                client, selector,
                (candidate, signal) -> {
                    assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
                            candidate.getTransport());
                    return connection;
                },
                launcher, "127.0.0.1",
                signal -> prepareCount[0]++);

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.STARTED, result.getStatus());
        assertEquals(0, prepareCount[0]);
        assertEquals(0, discoveryCount[0]);
        assertEquals(1, launcher.launchCount);
        assertEquals(1, connection.closeCount);
    }

    @Test
    public void tcpAuthenticationFailurePreparesThenFallsBackToWirelessTls() {
        FakeClient client = new FakeClient();
        FakeConnection connection = new FakeConnection();
        FakeLauncher launcher = new FakeLauncher(client);
        List<String> events = new java.util.ArrayList<>();

        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
                Collections.singletonList(
                        new AdbMdnsDiscovery.Endpoint("192.168.1.30", 45678)),
                () -> events.add("mdns"));

        NetworkTransportSelector selector = createSelector(
                true, true, (host, port, timeout, signal) -> true, mdns);

        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
                client, selector,
                (candidate, signal) -> {
                    if (candidate.getTransport()
                            == NetworkTransportSelector.Transport.TCP_CLASSIC) {
                        events.add("tcp-auth");
                        throw new AdbOperationException(
                                "ADB_AUTH_FAILED", "TCP authentication rejected", true);
                    }

                    events.add("wireless-auth");
                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
                            candidate.getTransport());
                    assertEquals("192.168.1.30", candidate.getHost());
                    assertEquals(45678, candidate.getPort());
                    return connection;
                },
                launcher, "127.0.0.1",
                signal -> events.add("prepare"));

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.STARTED, result.getStatus());
        assertEquals(4, events.size());
        assertEquals("tcp-auth", events.get(0));
        assertEquals("prepare", events.get(1));
        assertEquals("mdns", events.get(2));
        assertEquals("wireless-auth", events.get(3));
        assertEquals(1, launcher.launchCount);
        assertEquals(1, connection.closeCount);
    }

    @Test
    public void unavailableLocalNetworkDoesNotPrepareOrDiscoverWireless() {
        FakeClient client = new FakeClient();
        FakeLauncher launcher = new FakeLauncher(client);
        int[] prepareCount = {0};
        int[] discoveryCount = {0};

        NetworkTransportSelector selector = createSelector(
                false, false,
                (host, port, timeout, signal) -> {
                    fail("TCP probe must not run when TCP mode is disabled");
                    return false;
                },
                mdnsWithEndpoints(Collections.emptyList(),
                        () -> discoveryCount[0]++));

        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
                client, selector,
                (candidate, signal) -> {
                    fail("No candidate should be authenticated");
                    return new FakeConnection();
                },
                launcher, "127.0.0.1",
                signal -> prepareCount[0]++);

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
        assertEquals(0, prepareCount[0]);
        assertEquals(0, discoveryCount[0]);
        assertEquals(0, launcher.launchCount);
    }

    @Test
    public void wirelessFallbackRunsWhenTcpHasNoCandidate() {
        FakeClient client = new FakeClient();
        FakeConnection connection = new FakeConnection();
        FakeLauncher launcher = new FakeLauncher(client);
        int[] prepareCount = {0};
        int[] authenticationCount = {0};

        NetworkTransportSelector selector = createSelector(
                false, true,
                (host, port, timeout, signal) -> false,
                mdnsWithEndpoints(
                        Collections.singletonList(
                                new AdbMdnsDiscovery.Endpoint("192.168.1.40", 45679)),
                        () -> { }));

        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
                client, selector,
                (candidate, signal) -> {
                    authenticationCount[0]++;
                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
                            candidate.getTransport());
                    return connection;
                },
                launcher, "127.0.0.1",
                signal -> prepareCount[0]++);

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.STARTED, result.getStatus());
        assertEquals(1, prepareCount[0]);
        assertEquals(1, authenticationCount[0]);
        assertEquals(1, launcher.launchCount);
        assertEquals(1, connection.closeCount);
    }

    @Test
    public void wirelessDiscoveryContinuesWhenPreparationFails() {
        FakeClient client = new FakeClient();
        FakeConnection connection = new FakeConnection();
        FakeLauncher launcher = new FakeLauncher(client);
        int[] discoveryCount = {0};

        NetworkTransportSelector selector = createSelector(
                false, true,
                (host, port, timeout, signal) -> false,
                mdnsWithEndpoints(
                        Collections.singletonList(
                                new AdbMdnsDiscovery.Endpoint("192.168.1.50", 45680)),
                        () -> discoveryCount[0]++));

        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
                client, selector,
                (candidate, signal) -> {
                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
                            candidate.getTransport());
                    return connection;
                },
                launcher, "127.0.0.1",
                signal -> {
                    throw new AdbOperationException(
                            "ADB_WIFI_ENABLE_FAILED", "Could not enable Wireless", true);
                });

        StartResult result = operation.execute(new CancellationSignal());

        assertEquals(StartResult.Status.STARTED, result.getStatus());
        assertEquals(1, discoveryCount[0]);
        assertEquals(1, launcher.launchCount);
        assertEquals(1, connection.closeCount);
    }

    private static NetworkTransportSelector createSelector(
            boolean tcpEnabled,
            boolean wirelessAvailable,
            TcpEndpointProbe probe,
            AdbMdnsDiscovery mdns) {

        NetworkPreferences preferences = new NetworkPreferences() {
            @Override public boolean isTcpModeEnabled() { return tcpEnabled; }
            @Override public void setTcpModeEnabled(boolean enabled) { }
            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
            @Override public void setLastAuthenticatedTcpPort(int port) { }
            @Override public void clearLastAuthenticatedTcpPort() { }
        };

        NetworkAvailability availability = new NetworkAvailability() {
            @Override public boolean isNetworkAvailable() {
                return wirelessAvailable;
            }
            @Override public boolean isWifiConnected() {
                return wirelessAvailable;
            }
            @Override public boolean isMulticastDiscoveryAvailable() {
                return wirelessAvailable;
            }
        };

        return new NetworkTransportSelector(preferences, availability, probe, mdns);
    }

    private static AdbMdnsDiscovery mdnsWithEndpoints(
            List<AdbMdnsDiscovery.Endpoint> endpoints,
            Runnable onConnectionDiscovery) {
        return new AdbMdnsDiscovery() {
            @Override
            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
                return Collections.emptyList();
            }

            @Override
            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
                onConnectionDiscovery.run();
                return endpoints;
            }
        };
    }

    private static NetworkShizukuStartOperation createOperation(
            FakeClient client,
            AdbTransportAuthenticator authenticator,
            AdbServerLauncher launcher) {

        NetworkPreferences preferences = new NetworkPreferences() {
            @Override public boolean isTcpModeEnabled() { return true; }
            @Override public void setTcpModeEnabled(boolean enabled) { }
            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
            @Override public void setLastAuthenticatedTcpPort(int port) { }
            @Override public void clearLastAuthenticatedTcpPort() { }
        };

        NetworkAvailability availability = new NetworkAvailability() {
            @Override public boolean isNetworkAvailable() { return true; }
            @Override public boolean isWifiConnected() { return true; }
            @Override public boolean isMulticastDiscoveryAvailable() { return false; }
        };

        TcpEndpointProbe probe = (host, port, timeout, signal) -> true;

        AdbMdnsDiscovery mdns = new AdbMdnsDiscovery() {
            @Override
            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
                return Collections.emptyList();
            }

            @Override
            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
                return Collections.emptyList();
            }
        };

        NetworkTransportSelector selector = new NetworkTransportSelector(
                preferences, availability, probe, mdns);

        return new NetworkShizukuStartOperation(
                client, selector, authenticator, launcher, "127.0.0.1");
    }

    private static final class FakeClient implements ShizukuClient {
        boolean started;
        boolean binderAlive;
        private ShizukuClient.Listener listener;

        @Override public void start() { started = true; }
        @Override public ShizukuState getState() {
            return binderAlive ? ShizukuState.BINDER_ALIVE : ShizukuState.UNAVAILABLE;
        }
        @Override public boolean isBinderAlive() { return binderAlive; }
        @Override public int checkSelfPermission() { return PackageManager.PERMISSION_DENIED; }
        @Override public int getUid() { return -1; }
        @Override public int getVersion() { return -1; }
        @Override public void requestPermission(int requestCode) { }
        @Override public boolean shouldShowRequestPermissionRationale() { return false; }

        @Override
        public void addListener(Listener listener) {
            this.listener = listener;
        }

        @Override
        public boolean removeListener(Listener listener) {
            if (this.listener == listener) {
                this.listener = null;
                return true;
            }
            return false;
        }

        int listenerCount() {
            return listener == null ? 0 : 1;
        }

        @Override public void close() { }
    }

    private static final class FakeConnection implements AuthenticatedAdbConnection {
        int closeCount;

        @Override public InputStream getInputStream() {
            return new ByteArrayInputStream(new byte[0]);
        }
        @Override public OutputStream getOutputStream() {
            return new ByteArrayOutputStream();
        }
        @Override public int getMaxData() { return 4096; }
        @Override public void close() { closeCount++; }
    }

    private static final class FakeLauncher implements AdbServerLauncher {
        final FakeClient client;
        int launchCount;
        String lastEvent;

        FakeLauncher(FakeClient client) {
            this.client = client;
        }

        @Override
        public void launch(
                AuthenticatedAdbConnection connection,
                CancellationSignal signal) {
            launchCount++;
            lastEvent = "launch";
            client.binderAlive = true;
        }
    }
}

===== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java =====
package dev.dspaula.ext.runtime.start.adb;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertThrows;

import android.content.pm.ApplicationInfo;
import android.os.CancellationSignal;
import android.os.OperationCanceledException;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.RuntimeEnvironment;
import org.robolectric.annotation.Config;

import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class DefaultAdbServerLauncherTest {

    @Test
    public void buildsExpectedShellService() {
        ApplicationInfo info = new ApplicationInfo();
        info.nativeLibraryDir = "/data/app/lib";
        info.sourceDir = "/data/app/base.apk";

        assertEquals(
                "shell:'/data/app/lib/libshizuku.so' --apk='/data/app/base.apk'",
                DefaultAdbServerLauncher.buildService(info));
    }

    @Test
    public void escapesSingleQuotesInPaths() {
        ApplicationInfo info = new ApplicationInfo();
        info.nativeLibraryDir = "/data/app/user's lib";
        info.sourceDir = "/data/app/user's base.apk";

        assertEquals(
                "shell:'/data/app/user'\\''s lib/libshizuku.so'"
                        + " --apk='/data/app/user'\\''s base.apk'",
                DefaultAdbServerLauncher.buildService(info));
    }

    @Test
    public void rejectsMissingApplicationPaths() {
        ApplicationInfo info = new ApplicationInfo();
        info.nativeLibraryDir = "/data/app/lib";

        assertThrows(
                IllegalArgumentException.class,
                () -> DefaultAdbServerLauncher.buildService(info));
    }

    @Test
    public void launchesThroughAuthenticatedConnectionWithoutClosingIt() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, 7, 1, new byte[0]),
                new AdbMessage(AdbProtocol.A_CLSE, 7, 1, new byte[0]));

        FakeConnection connection = new FakeConnection(incoming);
        ApplicationInfo applicationInfo =
                RuntimeEnvironment.getApplication().getApplicationInfo();
        applicationInfo.nativeLibraryDir = "/data/local/tmp";
        applicationInfo.sourceDir = "/data/app/base.apk";

        DefaultAdbServerLauncher launcher =
                new DefaultAdbServerLauncher(RuntimeEnvironment.getApplication());

        launcher.launch(connection, new CancellationSignal());

        assertEquals(false, connection.closed);

        AdbPacketReader reader = new AdbPacketReader(
                new ByteArrayInputStream(connection.outgoing.toByteArray()));
        AdbMessage open = reader.read();
        AdbMessage close = reader.read();

        assertEquals(AdbProtocol.A_OPEN, open.getCommand());
        assertEquals(
                "shell:" + quote("/data/local/tmp/libshizuku.so")
                        + " --apk=" + quote("/data/app/base.apk"),
                new String(open.getData(), 0, open.getData().length - 1,
                        StandardCharsets.UTF_8));
        assertEquals(AdbProtocol.A_CLSE, close.getCommand());
    }

    @Test
    public void cancellationDoesNotOpenStream() {
        FakeConnection connection = new FakeConnection(new byte[0]);
        CancellationSignal cancellation = new CancellationSignal();
        cancellation.cancel();

        DefaultAdbServerLauncher launcher =
                new DefaultAdbServerLauncher(RuntimeEnvironment.getApplication());

        assertThrows(
                OperationCanceledException.class,
                () -> launcher.launch(connection, cancellation));
        assertEquals(0, connection.outgoing.size());
        assertEquals(false, connection.closed);
    }

    private static String quote(String value) {
        return "'" + value.replace("'", "'\\''") + "'";
    }

    private static byte[] packets(AdbMessage... messages) throws IOException {
        ByteArrayOutputStream output = new ByteArrayOutputStream();
        AdbPacketWriter writer = new AdbPacketWriter(output);
        for (AdbMessage message : messages) {
            writer.write(message);
        }
        return output.toByteArray();
    }

    private static final class FakeConnection implements AuthenticatedAdbConnection {
        final ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
        final ByteArrayInputStream incoming;
        boolean closed;

        FakeConnection(byte[] input) {
            incoming = new ByteArrayInputStream(input);
        }

        @Override
        public ByteArrayInputStream getInputStream() {
            return incoming;
        }

        @Override
        public ByteArrayOutputStream getOutputStream() {
            return outgoing;
        }

        @Override
        public int getMaxData() {
            return AdbProtocol.A_MAXDATA;
        }

        @Override
        public void close() {
            closed = true;
        }
    }
}

===== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java =====
package dev.dspaula.ext.runtime.start.adb.protocol;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertThrows;

import android.os.CancellationSignal;
import android.os.OperationCanceledException;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class AdbStreamClientTest {

    private static final int LOCAL_ID = 1;
    private static final int REMOTE_ID = 7;

    @Test
    public void opensServiceConsumesOutputAndCompletesCloseHandshake() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID, new byte[0]),
                new AdbMessage(AdbProtocol.A_WRTE, REMOTE_ID, LOCAL_ID, new byte[]{1, 2}),
                new AdbMessage(AdbProtocol.A_WRTE, REMOTE_ID, LOCAL_ID, new byte[]{3}),
                new AdbMessage(AdbProtocol.A_CLSE, REMOTE_ID, LOCAL_ID, new byte[0]));
        ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
        List<byte[]> output = new ArrayList<>();

        client(incoming, outgoing).execute("shell:id",
                new CancellationSignal(), output::add);

        assertEquals(2, output.size());
        assertArrayEquals(new byte[]{1, 2}, output.get(0));
        assertArrayEquals(new byte[]{3}, output.get(1));

        List<AdbMessage> sent = decodePackets(outgoing.toByteArray());
        assertEquals(4, sent.size());
        assertEquals(AdbProtocol.A_OPEN, sent.get(0).getCommand());
        assertEquals(LOCAL_ID, sent.get(0).getArg0());
        assertArrayEquals("shell:id\0".getBytes(
                java.nio.charset.StandardCharsets.UTF_8), sent.get(0).getData());
        assertEquals(AdbProtocol.A_OKAY, sent.get(1).getCommand());
        assertEquals(AdbProtocol.A_OKAY, sent.get(2).getCommand());
        assertEquals(AdbProtocol.A_CLSE, sent.get(3).getCommand());
        assertEquals(REMOTE_ID, sent.get(3).getArg1());
    }

    @Test
    public void rejectsUnexpectedRemoteIdentifiers() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID + 1, new byte[0]));
        AdbStreamClient stream = client(incoming, new ByteArrayOutputStream());
        assertThrows(IOException.class, () -> stream.execute(
                "shell:id", new CancellationSignal(), data -> { }));
    }

    @Test
    public void rejectsUnexpectedPacketsAfterOpening() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID, new byte[0]),
                new AdbMessage(AdbProtocol.A_CNXN, 1, 4096, new byte[0]));
        AdbStreamClient stream = client(incoming, new ByteArrayOutputStream());
        assertThrows(IOException.class, () -> stream.execute(
                "shell:id", new CancellationSignal(), data -> { }));
    }

    @Test
    public void cancellationPreventsOpeningStream() {
        CancellationSignal cancellation = new CancellationSignal();
        cancellation.cancel();
        ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
        AdbStreamClient stream = client(new byte[0], outgoing);
        assertThrows(OperationCanceledException.class,
                () -> stream.execute("shell:id", cancellation, data -> { }));
        assertEquals(0, outgoing.size());
    }

    private static AdbStreamClient client(byte[] incoming, ByteArrayOutputStream outgoing) {
        return new AdbStreamClient(
                new AdbPacketReader(new ByteArrayInputStream(incoming)),
                new AdbPacketWriter(outgoing), LOCAL_ID, 4096);
    }

    private static byte[] packets(AdbMessage... messages) throws IOException {
        ByteArrayOutputStream output = new ByteArrayOutputStream();
        AdbPacketWriter writer = new AdbPacketWriter(output);
        for (AdbMessage message : messages) {
            writer.write(message);
        }
        return output.toByteArray();
    }

    private static List<AdbMessage> decodePackets(byte[] bytes) throws IOException {
        AdbPacketReader reader = new AdbPacketReader(new ByteArrayInputStream(bytes));
        List<AdbMessage> messages = new ArrayList<>();
        AdbMessage message;
        while ((message = reader.read()) != null) {
            messages.add(message);
        }
        return messages;
    }
}

===== ext/app/build.gradle =====
plugins {
    id 'com.android.library'
}

apply from: rootProject.file('ext/ext-common.gradle')

android {
    namespace = 'dev.dspaula.ext.app'

    buildFeatures {
        buildConfig = false
    }
}

dependencies {
    api project(':ext:runtime')
    api project(':ext:autostart')
    extAddDependency(project, extSuggestedImplementationConfig, extLibs.annotation)
    extAddDependency(project, extSuggestedImplementationConfig, extLibs.workRuntime)

    extAddTestDependency(project, extLibs.junit)
    testImplementation 'org.robolectric:robolectric:4.18.1'
}

===== ext/runtime/build.gradle =====
plugins {
    id 'com.android.library'
}

apply from: rootProject.file('ext/ext-common.gradle')

android {
    namespace = 'dev.dspaula.ext.runtime'

    buildFeatures {
        buildConfig = false
    }
}

dependencies {
    extAddDependency(project, extSuggestedImplementationConfig, project(':ext:core'))
    extAddDependency(project, extSuggestedImplementationConfig, project(':ext:network'))
    extAddDependency(project, extSuggestedImplementationConfig, project(':api'))
    extAddDependency(project, extSuggestedImplementationConfig, extLibs.annotation)
    extAddTestDependency(project, extLibs.junit)
    testImplementation 'org.robolectric:robolectric:4.15'
}

===== manager/build.gradle =====
import java.nio.file.StandardCopyOption
import java.nio.file.Files
import java.nio.file.Paths
import com.android.build.gradle.internal.tasks.CompileArtProfileTask

plugins {
    id('com.android.application')
    id('org.jetbrains.kotlin.android')
    id('dev.rikka.tools.refine')
    id('dev.rikka.tools.autoresconfig')
    id('dev.rikka.tools.materialthemebuilder')
}

android {
    namespace = 'moe.shizuku.manager'
    defaultConfig {
        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
        applicationId "moe.shizuku.privileged.api"
        versionCode rootProject.ext.versionCode
        versionName rootProject.ext.versionName
        externalNativeBuild {
            cmake {
                arguments '-DANDROID_STL=none'
            }
        }
    }
    buildFeatures {
        buildConfig = true
        viewBinding = true
        prefab = true
    }
    signingConfigs {
        sign
    }
    buildTypes {
        debug {
            signingConfig = signingConfigs.debug
        }
        release {
            signingConfig = signingConfigs.debug
            minifyEnabled = true
            shrinkResources = true
            vcsInfo.include = false
            proguardFiles 'proguard-rules.pro'
        }
    }
    externalNativeBuild {
        cmake {
            path 'src/main/jni/CMakeLists.txt'
            version = "3.31.0+"
        }
    }
    kotlinOptions {
        jvmTarget = "21"
    }
    packagingOptions {
        jniLibs {
            useLegacyPackaging = true
        }
        resources {
            excludes += ['**']
        }
    }
    dependenciesInfo {
        includeInApk = false
    }
    lint {
        checkReleaseBuilds = false
    }
}

autoResConfig {
    generatedClassFullName = "rikka.shizuku.manager.ShizukuLocales"
    generateRes = false
    generatedArrayFirstItem = "SYSTEM"
    generateLocaleConfig = true
}

materialThemeBuilder {
    themes {
        shizuku {
            primaryColor = "#3F51B5"
            lightThemeFormat = "Theme.Material3.Light.%s"
            lightThemeParent = "Theme.Material3.Light.Rikka"
            darkThemeFormat = "Theme.Material3.Dark.%s"
            darkThemeParent = "Theme.Material3.Dark.Rikka"
        }
    }
    generatePalette = true
    generateTextColors = true
}

def aapt2 = Paths.get(
        android.sdkDirectory.path,
        'build-tools',
        android.buildToolsVersion,
        'aapt2'
)

def zip = layout.buildDirectory.file(
        'intermediates/optimized_processed_res/release/optimizeReleaseResources/resources-release-optimize.ap_'
).get().asFile.toPath()

def optimized = zip.resolveSibling("${zip.fileName}.opt")

def collapseReleaseResourceNames = tasks.register(
        'collapseReleaseResourceNames',
        Exec
) {
    commandLine aapt2.toString(),
            'optimize',
            '--collapse-resource-names',
            '--resources-config-path', 'aapt2-resources.cfg',
            '-o', optimized.toString(),
            zip.toString()

    ignoreExitValue = false

    doLast {
        Files.move(
                optimized,
                zip,
                StandardCopyOption.REPLACE_EXISTING
        )
    }
}

afterEvaluate {
    tasks.getByName('optimizeReleaseResources').finalizedBy(collapseReleaseResourceNames)
    tasks.getByName('preReleaseBuild').dependsOn(':shell:assembleRelease')
    tasks.getByName('preDebugBuild').dependsOn(':shell:assembleDebug')
}

android.applicationVariants.configureEach { variant ->
    variant.outputs.configureEach {
        outputFileName = "shizuku-v${variant.versionName}-${variant.name}.apk"

        variant.assembleProvider.get().doLast {
            def outDir = new File(rootDir, "out")
            def mappingDir = new File(outDir, "mapping").absolutePath
            def apkDir = new File(outDir, "apk").absolutePath

            if (variant.getBuildType().isMinifyEnabled()) {
                copy {
                    from variant.mappingFileProvider.get()
                    into mappingDir
                    rename { String fileName -> "mapping-${variant.versionName}.txt" }
                }
                copy {
                    from outputFile
                    into apkDir
                }
            }
        }
    }
}

tasks.withType(CompileArtProfileTask.class).configureEach {
    enabled = false
}
configurations.configureEach {
    exclude group: 'androidx.appcompat', module: 'appcompat'
    exclude group: 'androidx.profileinstaller', module: 'profileinstaller'
}

dependencies {
    androidTestImplementation 'androidx.test.ext:junit:1.2.1'
    androidTestImplementation 'androidx.test:runner:1.6.2'
    implementation 'androidx.work:work-runtime:2.12.0'
    implementation project(':ext:app')
    implementation project(':ext:core')
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.10.2'

    implementation project(':server')
    implementation project(':rish')
    implementation project(':starter')
    implementation project(':api')
    implementation project(':provider')

    implementation libs.hidden.compat
    compileOnly libs.hidden.stub

    implementation 'androidx.browser:browser:1.8.0'
    implementation 'androidx.core:core-ktx:1.16.0'
    implementation 'androidx.fragment:fragment-ktx:1.8.7'
    implementation 'androidx.recyclerview:recyclerview:1.4.0'
    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.9.0'
    implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.9.0'
    implementation 'androidx.preference:preference-ktx:1.2.1'

    implementation 'com.google.android.material:material:1.12.0'

    implementation 'com.github.topjohnwu.libsu:core:6.0.0'

    implementation 'dev.rikka.rikkax.appcompat:appcompat:1.6.1'
    implementation 'dev.rikka.rikkax.compatibility:compatibility:2.0.0'
    implementation 'dev.rikka.rikkax.core:core-ktx:1.4.1'
    implementation 'dev.rikka.rikkax.material:material:2.7.2'
    implementation 'dev.rikka.rikkax.material:material-preference:2.0.0'
    implementation 'dev.rikka.rikkax.html:html-ktx:1.1.2'
    implementation 'dev.rikka.rikkax.recyclerview:recyclerview-adapter:1.3.0'
    implementation 'dev.rikka.rikkax.recyclerview:recyclerview-ktx:1.3.2'
    implementation 'dev.rikka.rikkax.insets:insets:1.3.0'
    implementation 'dev.rikka.rikkax.layoutinflater:layoutinflater:1.3.0'
    implementation 'dev.rikka.rikkax.widget:borderview:1.1.0'
    implementation 'dev.rikka.rikkax.preference:simplemenu-preference:1.0.3'
    implementation 'dev.rikka.rikkax.lifecycle:lifecycle-resource-livedata:1.0.1'
    implementation 'dev.rikka.rikkax.lifecycle:lifecycle-shared-viewmodel:1.0.1'
    implementation 'dev.rikka.rikkax.lifecycle:lifecycle-viewmodel-lazy:2.0.0'

    implementation 'io.github.vvb2060.ndk:boringssl:20250114'
    implementation 'org.lsposed.libcxx:libcxx:27.0.12077973'

    implementation 'org.lsposed.hiddenapibypass:hiddenapibypass:6.1'

    implementation 'org.bouncycastle:bcpkix-jdk18on:1.80'

    implementation 'me.zhanghai.android.appiconloader:appiconloader:1.5.0'
}

apply from: rootProject.file('signing.gradle')
    ~/An/Shizuku_Molules    ext-experimental !27 ?16  
