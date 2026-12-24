❯ >....                                                                                                
while IFS= read -r file; do
    printf '\n\n========== %s ==========\n' "$file"
    sed -n '1,280p' "$file"
done < <(
    rg --files |
    rg '(^|/)(AdbPairingClient|AdbPairingService|AdbPairingState|AdbMdns|AdbKeyStore|AdbKey|ManagerAdbIdentity|WirelessAdbUnpairAccessibilityService)\.(kt|java)$'
)

printf '\n===== CAPTURA Y TRATAMIENTO DEL CÓDIGO =====\n'
rg -n -i -C 4 \
    'RemoteInput|pairing.?code|paring_code|six.?digit|6.?digit|SPAKE2|AdbPairingClient|AdbPairingService|onAccessibilityEvent|AccessibilityNodeInfo|performAction|ACTION_SET_TEXT|START_REDELIVER_INTENT' \
    manager ext api --glob '*.{kt,java,xml}' 2>/dev/null

printf '\n===== CONFIGURACIÓN DE ACCESIBILIDAD Y SERVICIOS =====\n'
rg -n -i -C 4 \
    'WirelessAdbUnpairAccessibilityService|accessibility-service|BIND_ACCESSIBILITY_SERVICE|android:process|BOOT_COMPLETED|LOCKED_BOOT_COMPLETED' \
    manager ext --glob '*.{xml,kt,java}' 2>/dev/null

===== ESTADO DEL REPOSITORIO =====
ext-experimental
 M .gitignore
 M api/api/src/main/java/rikka/shizuku/Shizuku.java
 M gradle.properties
 M manager/build.gradle
 M manager/src/main/AndroidManifest.xml
 M manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
 M manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
 M manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
 M manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
 M manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
 M manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
 M manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
 M manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
 M manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
 M manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
 M manager/src/main/java/moe/shizuku/manager/model/ServiceStatus.kt
 M manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
 M manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt
 M manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
 M manager/src/main/jni/adb_pairing.cpp
 M manager/src/main/res/layout/home_start_wireless_adb.xml
 M manager/src/main/res/menu/main.xml
 M manager/src/main/res/values-es/strings.xml
 M manager/src/main/res/values-pt-rBR/strings.xml
 M manager/src/main/res/values/strings.xml
 M manager/src/main/res/xml/settings.xml
 M settings.gradle
?? "Arquitectura_Activacion_Persistencia_Shizuku_Sin Root_idea-4"
?? Ejecucion_Idea-2
?? arbol_del_proyecto_Idea-1
?? ext/
?? "futuras_versiones_ Integraciones_Idea-5"
?? implementacion_de_Shizuku-Next-Idea-3
?? manager/src/androidTest/
?? manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
?? manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
?? manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
?? manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
?? manager/src/main/res/drawable/ic_server_stop_24dp.xml
?? manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml

===== IMPLEMENTACIONES DE PAIRING Y ACCESIBILIDAD =====


========== manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt ==========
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


========== manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt ==========
package moe.shizuku.manager.adb

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.GestureDescription
import android.content.ComponentName
import android.content.Context
import android.graphics.Path
import android.graphics.Rect
import android.os.Handler
import android.os.Looper
import android.provider.Settings
import android.view.accessibility.AccessibilityEvent
import android.view.accessibility.AccessibilityNodeInfo

/**
 * Opens the details of the paired device named "shizuku".
 * The user completes the Forget action manually.
 */
class WirelessAdbUnpairAccessibilityService : AccessibilityService() {

    private val handler = Handler(Looper.getMainLooper())
    private var lastHandledRequestId = 0L

    private val scan = Runnable {
        val requestId = pendingNavigationRequest(this)
            ?: return@Runnable

        if (requestId <= lastHandledRequestId) return@Runnable

        val root = runCatching { rootInActiveWindow }.getOrNull()
            ?: return@Runnable

        if (root.packageName?.toString() != SETTINGS_PACKAGE) {
            return@Runnable
        }

        // Keep the original direct-page detection.
        if (!hasExact(root, WIRELESS_TITLE) ||
            !hasExact(root, PAIRED_TITLE)
        ) {
            return@Runnable
        }

        val device = findExact(root, DEVICE_NAME)
            ?: return@Runnable

        if (tapRow(device)) {
            lastHandledRequestId = requestId
            cancelNavigation(this, requestId)
            android.util.Log.i(
                TAG,
                "Opened paired device details; request=$requestId"
            )
        }
    }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        if (event == null) return
        val requestId = pendingNavigationRequest(this) ?: return
        if (requestId <= lastHandledRequestId) return
        if (event.packageName?.toString() != SETTINGS_PACKAGE) return

        handler.removeCallbacks(scan)
        handler.postDelayed(scan, SCAN_DELAY_MS)
    }

    override fun onInterrupt() {
        handler.removeCallbacks(scan)
    }

    override fun onDestroy() {
        handler.removeCallbacksAndMessages(null)
        super.onDestroy()
    }

    private fun hasExact(
        node: AccessibilityNodeInfo,
        expected: String
    ): Boolean = findExact(node, expected) != null

    private fun findExact(
        node: AccessibilityNodeInfo,
        expected: String
    ): AccessibilityNodeInfo? {
        if (!node.isVisibleToUser) return null

        val text = node.text?.toString()?.trim()
        val description = node.contentDescription?.toString()?.trim()

        if (text.equals(expected, ignoreCase = true) ||
            description.equals(expected, ignoreCase = true)
        ) {
            return node
        }

        for (i in 0 until node.childCount) {
            val child = node.getChild(i) ?: continue
            findExact(child, expected)?.let { return it }
        }
        return null
    }

    private fun tapRow(node: AccessibilityNodeInfo): Boolean {
        var row: AccessibilityNodeInfo? = node
        while (row != null && !row.isClickable) {
            row = row.parent
        }

        val target = row ?: node
        val bounds = Rect()
        target.getBoundsInScreen(bounds)
        if (bounds.isEmpty) return false

        val path = Path().apply {
            moveTo(bounds.exactCenterX(), bounds.exactCenterY())
        }
        val gesture = GestureDescription.Builder()
            .addStroke(
                GestureDescription.StrokeDescription(
                    path, 0, TAP_DURATION_MS
                )
            )
            .build()

        return runCatching {
            dispatchGesture(gesture, null, null)
        }.getOrDefault(false)
    }

    companion object {
        private const val TAG = "ShizukuWirelessAdb"
        private const val SETTINGS_PACKAGE = "com.android.settings"
        private const val WIRELESS_TITLE = "Wireless debugging"
        private const val PAIRED_TITLE = "Paired devices"
        private const val DEVICE_NAME = "shizuku"
        private const val PREFS = "wireless_adb_unpair_navigation"
        private const val REQUESTED = "requested_id"
        private const val SEQUENCE = "request_sequence"
        private const val SCAN_DELAY_MS = 300L
        private const val TAP_DURATION_MS = 60L

        fun isEnabled(context: Context): Boolean {
            val enabled = Settings.Secure.getString(
                context.contentResolver,
                Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
            ) ?: return false

            val expected = ComponentName(
                context,
                WirelessAdbUnpairAccessibilityService::class.java
            ).flattenToString()

            return enabled.split(':').any {
                it.equals(expected, ignoreCase = true)
            }
        }

        fun requestNavigation(context: Context): Long {
            val preferences =
                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
            val previous = preferences.getLong(SEQUENCE, 0L)
            check(previous < Long.MAX_VALUE) {
                "Wireless ADB navigation request sequence exhausted"
            }

            val requestId = previous + 1L
            preferences.edit()
                .putLong(SEQUENCE, requestId)
                .putLong(REQUESTED, requestId)
                .apply()
            return requestId
        }

        fun cancelNavigation(context: Context, requestId: Long? = null) {
            val preferences =
                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
            val currentRequest = preferences.getLong(REQUESTED, 0L)
            if (requestId == null || currentRequest == requestId) {
                preferences.edit().remove(REQUESTED).apply()
            }
        }

        private fun pendingNavigationRequest(context: Context): Long? {
            val requestId = context
                .getSharedPreferences(PREFS, Context.MODE_PRIVATE)
                .getLong(REQUESTED, 0L)
            return requestId.takeIf { it > 0L }
        }
    }
}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt ==========
package moe.shizuku.manager.adb

import android.content.Context
import android.net.nsd.NsdManager
import android.net.nsd.NsdServiceInfo
import android.os.Build
import android.util.Log
import androidx.annotation.RequiresApi
import androidx.lifecycle.Observer
import java.io.IOException
import java.net.InetSocketAddress
import java.net.NetworkInterface
import java.net.ServerSocket

@RequiresApi(Build.VERSION_CODES.R)
class AdbMdns(
    context: Context, private val serviceType: String,
    private val observer: Observer<Int>
) {

    private var registered = false
    private var running = false
    private var serviceName: String? = null
    private val listener = DiscoveryListener(this)
    private val nsdManager: NsdManager = context.getSystemService(NsdManager::class.java)

    fun start() {
        if (running) return
        running = true
        if (!registered) {
            nsdManager.discoverServices(serviceType, NsdManager.PROTOCOL_DNS_SD, listener)
        }
    }

    fun stop() {
        if (!running) return
        running = false
        if (registered) {
            nsdManager.stopServiceDiscovery(listener)
        }
    }

    private fun onDiscoveryStart() {
        registered = true
    }

    private fun onDiscoveryStop() {
        registered = false
    }

    private fun onServiceFound(info: NsdServiceInfo) {
        nsdManager.resolveService(info, ResolveListener(this))
    }

    private fun onServiceLost(info: NsdServiceInfo) {
        if (info.serviceName == serviceName) observer.onChanged(-1)
    }

    private fun onServiceResolved(resolvedService: NsdServiceInfo) {
        if (running && NetworkInterface.getNetworkInterfaces()
                .asSequence()
                .any { networkInterface ->
                    networkInterface.inetAddresses
                        .asSequence()
                        .any { resolvedService.host.hostAddress == it.hostAddress }
                }
            && isPortAvailable(resolvedService.port)
        ) {
            serviceName = resolvedService.serviceName
            observer.onChanged(resolvedService.port)
        }
    }

    private fun isPortAvailable(port: Int) = try {
        ServerSocket().use {
            it.bind(InetSocketAddress("127.0.0.1", port), 1)
            false
        }
    } catch (e: IOException) {
        true
    }

    internal class DiscoveryListener(private val adbMdns: AdbMdns) : NsdManager.DiscoveryListener {
        override fun onDiscoveryStarted(serviceType: String) {
            Log.v(TAG, "onDiscoveryStarted: $serviceType")

            adbMdns.onDiscoveryStart()
        }

        override fun onStartDiscoveryFailed(serviceType: String, errorCode: Int) {
            Log.v(TAG, "onStartDiscoveryFailed: $serviceType, $errorCode")
        }

        override fun onDiscoveryStopped(serviceType: String) {
            Log.v(TAG, "onDiscoveryStopped: $serviceType")

            adbMdns.onDiscoveryStop()
        }

        override fun onStopDiscoveryFailed(serviceType: String, errorCode: Int) {
            Log.v(TAG, "onStopDiscoveryFailed: $serviceType, $errorCode")
        }

        override fun onServiceFound(serviceInfo: NsdServiceInfo) {
            Log.v(TAG, "onServiceFound: ${serviceInfo.serviceName}")

            adbMdns.onServiceFound(serviceInfo)
        }

        override fun onServiceLost(serviceInfo: NsdServiceInfo) {
            Log.v(TAG, "onServiceLost: ${serviceInfo.serviceName}")

            adbMdns.onServiceLost(serviceInfo)
        }
    }

    internal class ResolveListener(private val adbMdns: AdbMdns) : NsdManager.ResolveListener {
        override fun onResolveFailed(nsdServiceInfo: NsdServiceInfo, i: Int) {}

        override fun onServiceResolved(nsdServiceInfo: NsdServiceInfo) {
            adbMdns.onServiceResolved(nsdServiceInfo)
        }

    }

    companion object {
        const val TLS_CONNECT = "_adb-tls-connect._tcp"
        const val TLS_PAIRING = "_adb-tls-pairing._tcp"
        const val TAG = "AdbMdns"
    }
}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt ==========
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


========== manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt ==========
package moe.shizuku.manager.adb

import moe.shizuku.manager.ShizukuSettings

/**
 * Canonical Manager ADB identity.
 * Uses the existing Manager preferences and Android Keystore alias.
 */
object ManagerAdbIdentity {
    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
        AdbKey(
            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
            "shizuku"
        )
    }
}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt ==========
package moe.shizuku.manager.adb

import android.annotation.TargetApi
import android.app.*
import android.content.Context
import android.content.Intent
import android.content.pm.ServiceInfo
import android.os.Build
import android.os.IBinder
import android.util.Log
import androidx.lifecycle.Observer
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.isActive
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import moe.shizuku.manager.R
import moe.shizuku.manager.ShizukuSettings
import rikka.core.ktx.unsafeLazy
import java.net.ConnectException

@TargetApi(Build.VERSION_CODES.R)
class AdbPairingService : Service() {

    companion object {

        const val notificationChannel = "adb_pairing"

        private const val tag = "AdbPairingService"

        private const val notificationId = 1
        private const val replyRequestId = 1
        private const val stopRequestId = 2
        private const val retryRequestId = 3
        private const val startAction = "start"
        private const val stopAction = "stop"
        private const val replyAction = "reply"
        private const val remoteInputResultKey = "paring_code"
        private const val portKey = "pairing_port"

        fun startIntent(context: Context): Intent {
            return Intent(context, AdbPairingService::class.java).setAction(startAction)
        }

        private fun stopIntent(context: Context): Intent {
            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
        }

        private fun replyIntent(context: Context, port: Int): Intent {
            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
        }
    }

    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    @Volatile
    private var pairingJob: Job? = null

    @Volatile
    private var activeClient: AdbPairingClient? = null

    private var adbMdns: AdbMdns? = null

    private val observer = Observer<Int> { port ->
        Log.i(tag, "Pairing service port: $port")
        if (port <= 0) return@Observer

        // Since the service could be killed before user finishing input,
        // we need to put the port into Intent
        val notification = createInputNotification(port)

        getSystemService(NotificationManager::class.java).notify(notificationId, notification)
    }

    private var started = false

    override fun onCreate() {
        super.onCreate()

        getSystemService(NotificationManager::class.java).createNotificationChannel(
            NotificationChannel(
                notificationChannel,
                getString(R.string.notification_channel_adb_pairing),
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                setSound(null, null)
                setShowBadge(false)
                setAllowBubbles(false)
            })
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val notification = when (intent?.action) {
            startAction -> {
                onStart()
            }
            replyAction -> {
                val code = RemoteInput.getResultsFromIntent(intent)?.getCharSequence(remoteInputResultKey) ?: ""
                val port = intent.getIntExtra(portKey, -1)
                if (port != -1) {
                    onInput(code.toString(), port)
                } else {
                    onStart()
                }
            }
            stopAction -> {
                stopForeground(STOP_FOREGROUND_REMOVE)
                stopSelf()
                null
            }
            else -> {
                return START_NOT_STICKY
            }
        }
        if (notification != null) {
            try {
                startForeground(notificationId, notification,
                    ServiceInfo.FOREGROUND_SERVICE_TYPE_MANIFEST)
            } catch (e: Throwable) {
                Log.e(tag, "startForeground failed", e)

                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
                    && e is ForegroundServiceStartNotAllowedException) {
                    getSystemService(NotificationManager::class.java).notify(notificationId, notification)
                }
            }
        }
        return START_REDELIVER_INTENT
    }

    /**
     * Android 14 callback for the shortService execution timeout.
     */
    override fun onTimeout(startId: Int) {
        stopAfterForegroundServiceTimeout(startId, "shortService")
    }

    /**
     * Android 15+ callback for foreground-service execution timeouts.
     */
    override fun onTimeout(startId: Int, fgsType: Int) {
        stopAfterForegroundServiceTimeout(startId, "foreground service type=$fgsType")
    }

    private fun stopAfterForegroundServiceTimeout(startId: Int, reason: String) {
        Log.w(tag, "Foreground service timeout reached ($reason); stopping pairing.")

        try {
            stopSearch()
        } catch (e: Throwable) {
            Log.w(tag, "Unable to stop mDNS discovery during timeout.", e)
        }

        activeClient?.close()
        pairingJob?.cancel()

        stopForeground(STOP_FOREGROUND_REMOVE)
        stopSelf(startId)
    }

    private fun startSearch() {
        if (started) return
        started = true
        adbMdns = AdbMdns(this, AdbMdns.TLS_PAIRING, observer).apply { start() }
    }

    private fun stopSearch() {
        if (!started) return
        started = false
        adbMdns?.stop()
    }

    override fun onDestroy() {
        activeClient?.close()
        pairingJob?.cancel()
        serviceScope.cancel()
        stopSearch()
        super.onDestroy()
    }

    private fun onStart(): Notification {
        startSearch()
        return searchingNotification
    }

    private fun onInput(code: String, port: Int): Notification {
        if (pairingJob?.isActive == true) {
            Log.w(tag, "Ignoring duplicate pairing request.")
            return workingNotification
        }

        pairingJob = serviceScope.launch {
            var client: AdbPairingClient? = null
            try {
                val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
                currentCoroutineContext().ensureActive()

                val pairingClient = AdbPairingClient("127.0.0.1", port, code, key)
                client = pairingClient
                activeClient = pairingClient

                val success = pairingClient.use {
                    currentCoroutineContext().ensureActive()
                    it.start()
                }

                currentCoroutineContext().ensureActive()
                withContext(Dispatchers.Main.immediate) {
                    handleResult(success, null)
                }
            } catch (e: CancellationException) {
                throw e
            } catch (e: Throwable) {
                withContext(Dispatchers.Main.immediate) {
                    handleResult(false, e)
                }
            } finally {
                if (activeClient === client) {
                    activeClient = null
                }
            }
        }

        return workingNotification
    }

    private fun handleResult(success: Boolean, exception: Throwable?) {
        stopForeground(STOP_FOREGROUND_REMOVE)

        val title: String
        val text: String?

        if (success) {
            Log.i(tag, "Pair succeed")
            AdbPairingState.setPaired(true)

            title = getString(R.string.notification_adb_pairing_succeed_title)
            text = getString(R.string.notification_adb_pairing_succeed_text)

            stopSearch()
        } else {
            title = getString(R.string.notification_adb_pairing_failed_title)

            text = when (exception) {
                is ConnectException -> {
                    getString(R.string.cannot_connect_port)
                }
                is AdbInvalidPairingCodeException -> {
                    getString(R.string.paring_code_is_wrong)
                }
                is AdbKeyException -> {
                    getString(R.string.adb_error_key_store)
                }
                else -> {
                    exception?.let { Log.getStackTraceString(it) }
                }
            }

            if (exception != null) {
                Log.w(tag, "Pair failed", exception)
            } else {
                Log.w(tag, "Pair failed")
            }
        }

        getSystemService(NotificationManager::class.java).notify(
            notificationId,
            Notification.Builder(this, notificationChannel)
                .setColor(getColor(R.color.notification))
                .setSmallIcon(R.drawable.ic_system_icon)
                .setContentTitle(title)
                .setContentText(text)
                /*.apply {
                    if (!success) {


========== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt ==========
package moe.shizuku.manager.adb

import moe.shizuku.manager.ShizukuSettings

/**
 * UI-only pairing indicator. Does not modify ADB keys or system authorization.
 */
object AdbPairingState {

    const val KEY_PAIRED = "adb_pairing_visual_paired"

    fun isPaired(): Boolean =
        ShizukuSettings.getPreferences().getBoolean(KEY_PAIRED, false)

    fun setPaired(paired: Boolean) {
        ShizukuSettings.getPreferences()
            .edit()
            .putBoolean(KEY_PAIRED, paired)
            .apply()
    }
}

===== CAPTURA Y TRATAMIENTO DEL CÓDIGO =====
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
10-    constructor(cause: Throwable) : super(cause)
11-    constructor()
12-}
13-
14:class AdbInvalidPairingCodeException : AdbException()
15-
16-class AdbPairingProtocolException : AdbException()
17-
18-class AdbKeyException(cause: Throwable) : AdbException(cause)

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
29- * implementation proceeds to Wireless discovery.</p>
30- *
31- * <p>Wireless connections reuse the persisted shared RSA identity. Pairing
32- * is performed only when that identity is absent, unusable or rejected.
33: * The runtime obtains the pairing code through PairingCodeProvider; the
34- * application may provide automatic AccessibilityService capture or manual
35- * entry as a fallback. Runtime must not depend directly on the service or UI,
36- * open the system pairing screen, or grant accessibility permission.</p>
37- *
--
40- * Compatibility checks required to execute a start belong to this operation;
41- * device-specific feature policy remains with the Compatibility feature.</p>
42- *
43- * <p>Implementations must use bounded timeouts and observe cancellation
44: * throughout the sequence. A temporarily unavailable pairing-code provider
45: * or pairing-code timeout must produce RETRYABLE_FAILURE with an appropriate
46: * OperationError, such as PAIRING_CODE_UNAVAILABLE. Explicit cancellation
47- * must return CANCELLED. A pending pairing interaction is not by itself a
48- * permanent failure.</p>
49- *
50- * <p>When using the shared ShizukuClient, implementations must register

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
81-    private fun isNotificationEnabled(): Boolean {
82-        val context = this
83-
84-        val nm = context.getSystemService(NotificationManager::class.java)
85:        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
86-        return nm.areNotificationsEnabled() &&
87-                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
88-    }
89-
--
101-        }
102-    }
103-
104-    private fun startPairingService() {
105:        val intent = AdbPairingService.startIntent(this)
106-        try {
107-            startForegroundService(intent)
108-        } catch (e: Throwable) {
109-            Log.e(AppConstants.TAG, "startForegroundService", e)

manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
9-import android.os.Handler
10-import android.os.Looper
11-import android.provider.Settings
12-import android.view.accessibility.AccessibilityEvent
13:import android.view.accessibility.AccessibilityNodeInfo
14-
15-/**
16- * Opens the details of the paired device named "shizuku".
17- * The user completes the Forget action manually.
--
53-            )
54-        }
55-    }
56-
57:    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
58-        if (event == null) return
59-        val requestId = pendingNavigationRequest(this) ?: return
60-        if (requestId <= lastHandledRequestId) return
61-        if (event.packageName?.toString() != SETTINGS_PACKAGE) return
--
73-        super.onDestroy()
74-    }
75-
76-    private fun hasExact(
77:        node: AccessibilityNodeInfo,
78-        expected: String
79-    ): Boolean = findExact(node, expected) != null
80-
81-    private fun findExact(
82:        node: AccessibilityNodeInfo,
83-        expected: String
84:    ): AccessibilityNodeInfo? {
85-        if (!node.isVisibleToUser) return null
86-
87-        val text = node.text?.toString()?.trim()
88-        val description = node.contentDescription?.toString()?.trim()
--
99-        }
100-        return null
101-    }
102-
103:    private fun tapRow(node: AccessibilityNodeInfo): Boolean {
104:        var row: AccessibilityNodeInfo? = node
105-        while (row != null && !row.isClickable) {
106-            row = row.parent
107-        }
108-

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
74-        val type: Byte,
75-        val payload: Int) {
76-
77-    enum class Type(val value: Byte) {
78:        SPAKE2_MSG(0.toByte()),
79-        PEER_INFO(1.toByte())
80-    }
81-
82-    fun writeTo(buffer: ByteBuffer) {
--
107-            if (version < kMinSupportedKeyHeaderVersion || version > kMaxSupportedKeyHeaderVersion) {
108-                Log.e(TAG, "PairingPacketHeader version mismatch (us=$kCurrentKeyHeaderVersion them=${version})")
109-                return null
110-            }
111:            if (type != Type.SPAKE2_MSG.value && type != Type.PEER_INFO.value) {
112-                Log.e(TAG, "Unknown PairingPacket type=${type}")
113-                return null
114-            }
115-            if (payload <= 0 || payload > kMaxPayloadSize) {
--
171-    }
172-}
173-
174-@RequiresApi(Build.VERSION_CODES.R)
175:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
176-
177-    private enum class State {
178-        Ready,
179-        ExchangingMsgs,
--
227-
228-    private fun setupTlsConnection() {
229-        checkActive()
230-        require(port in 1..65535) { "Invalid pairing port." }
231:        require(pairCode.matches(Regex("\\d{6}"))) { "Pairing code must contain six digits." }
232-
233-        val tcp = Socket()
234-        socket = tcp
235-        checkActive()
--
300-    private fun doExchangeMsgs(): Boolean {
301-        val msg = pairingContext.msg
302-        val size = msg.size
303-
304:        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
305-        writeHeader(ourHeader, msg)
306-
307-        val theirHeader = readHeader() ?: return false
308:        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false
309-
310-        val theirMessage = ByteArray(theirHeader.payload)
311-        inputStream.readFully(theirMessage)
312-
--
328-
329-        val theirMessage = ByteArray(theirHeader.payload)
330-        inputStream.readFully(theirMessage)
331-
332:        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
333-        if (decrypted.size != kMaxPeerInfoSize) {
334-            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
335-            return false
336-        }

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
25-import rikka.core.ktx.unsafeLazy
26-import java.net.ConnectException
27-
28-@TargetApi(Build.VERSION_CODES.R)
29:class AdbPairingService : Service() {
30-
31-    companion object {
32-
33-        const val notificationChannel = "adb_pairing"
34-
35:        private const val tag = "AdbPairingService"
36-
37-        private const val notificationId = 1
38-        private const val replyRequestId = 1
39-        private const val stopRequestId = 2
40-        private const val retryRequestId = 3
41-        private const val startAction = "start"
42-        private const val stopAction = "stop"
43-        private const val replyAction = "reply"
44:        private const val remoteInputResultKey = "paring_code"
45-        private const val portKey = "pairing_port"
46-
47-        fun startIntent(context: Context): Intent {
48:            return Intent(context, AdbPairingService::class.java).setAction(startAction)
49-        }
50-
51-        private fun stopIntent(context: Context): Intent {
52:            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
53-        }
54-
55-        private fun replyIntent(context: Context, port: Int): Intent {
56:            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
57-        }
58-    }
59-
60-    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
--
62-    @Volatile
63-    private var pairingJob: Job? = null
64-
65-    @Volatile
66:    private var activeClient: AdbPairingClient? = null
67-
68-    private var adbMdns: AdbMdns? = null
69-
70-    private val observer = Observer<Int> { port ->
--
100-            startAction -> {
101-                onStart()
102-            }
103-            replyAction -> {
104:                val code = RemoteInput.getResultsFromIntent(intent)?.getCharSequence(remoteInputResultKey) ?: ""
105-                val port = intent.getIntExtra(portKey, -1)
106-                if (port != -1) {
107-                    onInput(code.toString(), port)
108-                } else {
--
130-                    getSystemService(NotificationManager::class.java).notify(notificationId, notification)
131-                }
132-            }
133-        }
134:        return START_REDELIVER_INTENT
135-    }
136-
137-    /**
138-     * Android 14 callback for the shortService execution timeout.
--
195-            return workingNotification
196-        }
197-
198-        pairingJob = serviceScope.launch {
199:            var client: AdbPairingClient? = null
200-            try {
201-                val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
202-                currentCoroutineContext().ensureActive()
203-
204:                val pairingClient = AdbPairingClient("127.0.0.1", port, code, key)
205-                client = pairingClient
206-                activeClient = pairingClient
207-
208-                val success = pairingClient.use {
--
250-            text = when (exception) {
251-                is ConnectException -> {
252-                    getString(R.string.cannot_connect_port)
253-                }
254:                is AdbInvalidPairingCodeException -> {
255:                    getString(R.string.paring_code_is_wrong)
256-                }
257-                is AdbKeyException -> {
258-                    getString(R.string.adb_error_key_store)
259-                }
--
324-            .build()
325-    }
326-
327-    private val replyNotificationAction by unsafeLazy {
328:        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
329:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
330-            build()
331-        }
332-
333-        val pendingIntent = PendingIntent.getForegroundService(
--
341-        )
342-
343-        Notification.Action.Builder(
344-            null,
345:            getString(R.string.notification_adb_pairing_input_paring_code),
346-            pendingIntent
347-        )
348:            .addRemoteInput(remoteInput)
349-            .build()
350-    }
351-
352-    private fun replyNotificationAction(port: Int): Notification.Action {

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
60-        return dialog
61-    }
62-
63-    private fun onDialogShow(dialog: AlertDialog) {
64:        binding.pairingCode.editText!!.doAfterTextChanged {
65:            binding.pairingCode.error = null
66-        }
67-
68:        binding.pairingCode.error = null
69-
70-        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
71-
72-        dialog.getButton(AlertDialog.BUTTON_NEUTRAL).setOnClickListener {
--
91-                binding.port.error = context.getString(R.string.dialog_adb_invalid_port)
92-                return@setOnClickListener
93-            }
94-
95:            val password = binding.pairingCode.editText!!.text.toString()
96-
97-            viewModel.run(port, password)
98-        }
99-
100-        viewModel.port.observe(this) {
101-            if (it == -1) {
102-                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
103-                binding.text1.isVisible = true
104:                binding.pairingCode.isVisible = false
105-                binding.port.editText!!.setText(it.toString())
106-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
107-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
108-            } else {
109-                dialog.setTitle(R.string.dialog_adb_pairing_title)
110-                binding.text1.isVisible = false
111:                binding.pairingCode.isVisible = true
112-                binding.port.editText!!.setText(it.toString())
113-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
114-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
115-            }
--
139-                when (it) {
140-                    is ConnectException -> {
141-                        binding.port.error = context.getString(R.string.cannot_connect_port)
142-                    }
143:                    is AdbInvalidPairingCodeException -> {
144:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
145-                    }
146-                    is AdbPairingProtocolException -> {
147:                        binding.pairingCode.error = context.getString(R.string.dialog_adb_pairing_failed)
148-                    }
149-                    is AdbKeyException -> {
150-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
151-                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
--
178-        _port.postValue(it)
179-    }
180-
181-    @Volatile
182:    private var activeClient: AdbPairingClient? = null
183-
184-    private var pairingJob: Job? = null
185-
186-    init {
--
190-    fun run(port: Int, password: String) {
191-        if (pairingJob?.isActive == true) return
192-
193-        pairingJob = viewModelScope.launch(Dispatchers.IO) {
194:            var client: AdbPairingClient? = null
195-            try {
196-                val key = try {
197-                    moe.shizuku.manager.adb.ManagerAdbIdentity.key
198-                } catch (e: Throwable) {
--
200-                }
201-
202-                currentCoroutineContext().ensureActive()
203-
204:                val pairingClient = AdbPairingClient("127.0.0.1", port, password, key)
205-                client = pairingClient
206-                activeClient = pairingClient
207-
208-                val success = pairingClient.use {

manager/src/main/AndroidManifest.xml
146-            </intent-filter>
147-        </activity>
148-
149-        <service
150:            android:name=".adb.AdbPairingService"
151-            android:enabled="true"
152-            android:exported="false"
153-            android:foregroundServiceType="shortService" />
154-

manager/src/main/res/values-th/strings.xml
23-    <string name="notification_adb_pairing_working_title">กำลังจับคู่</string>
24-    <string name="notification_adb_pairing_stop_searching">หยุดค้นหา</string>
25-    <string name="notification_adb_pairing_service_found_title">พบบริการการจับคู่</string>
26-    <string name="notification_adb_pairing_searching_for_service_title">กำลังค้นหาบริการการจับคู่</string>
27:    <string name="notification_adb_pairing_input_paring_code">ป้อนรหัสการจับคู่</string>
28-    <string name="notification_channel_adb_pairing">การจับคู่การแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
29-    <string name="notification_working">กำลังทำงาน…</string>
30-    <string name="notification_service_start_no_root">ล้มเหลวในการขอการอนุญาตรูท</string>
31-    <string name="notification_service_start_failed">ล้มเหลวในการเริ่มบริการ Shizuku</string>
--
80-    <string name="adb_pairing_tutorial_content_left_is_clickable">โปรดให้ทราบว่า ส่วนด้านซ้ายของตัวเลือก \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" สามารถกดได้ เมื่อแตะแล้วจะเปิดหน้าใหม่ขึ้นมา การแค่เปิดสวิตช์ที่ด้านขวาอย่างเดียวนั้นไม่ถูกต้อง</string>
81-    <string name="adb_pairing_tutorial_content_miui_2">ไม่เช่นนั้นจะไม่สามารถป้อนรหัสการจับคู่ลงในการแจ้งเตือน</string>
82-    <string name="adb_pairing_tutorial_content_miui">ผู้ใช้ MIUI อาจจำเป็นต้องเปลี่ยนสไตล์การแจ้งเตือนเป็น \"Android\" ใน \"การแจ้งเตือน\" -\"เฉดการแจ้งเตือน\" ในการตั้งค่าของระบบ</string>
83-    <string name="adb_pairing_tutorial_content_notification_blocked">กระบวนการจับคู่จำเป็นต้องมีการป้อนข้อมูลลงในการแจ้งเตือนของ Shizuku โปรดอนุญาตให้ Shizuku ส่งการแจ้งเตือน</string>
84:    <string name="adb_pairing_tutorial_content_enter_pairing_code">ป้อนรหัสลงไปในการแจ้งเตือนเพื่อเสร็จสิ้นการจับคู่</string>
85-    <string name="adb_pairing_tutorial_content_steps">เข้าไปยัง \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" แตะ \"จับคู่อุปกรณ์ผ่านรหัสการจับคู่\" ก็จะพบกับรหัสหกตัว</string>
86-    <string name="adb_pairing_tutorial_content_notification">การแจ้งเตือนจาก Shizuku จะช่วยให้เสร็จสิ้นกระบวนการจับคู่</string>
87-    <string name="adb_pairing_tutorial_title">จับคู่ Shizuku กับอุปกรณ์</string>
88-    <string name="notification_settings">ตัวเลือกการแจ้งเตือน</string>
--
91-    <string name="adb_error_key_store">ไม่สามารถสร้างรหัสเพื่อเชื่อมต่อการแก้ไขข้อบกพร่องผ่าน Wi-Fi
92-\nอาจเป็นเพราะกลไกการจัดเก็บรหัสของอุปกรณ์เสียหาย</string>
93-    <string name="adb_pairing_requires_multi_window_reason">ระบบจำเป็นจะต้องให้มีหน้าต่างรหัสการจับคู่แสดงอยู่ตลอดเวลา ใช้โหมดแนกหน้าจอเป็นหนทางเดียวที่จะปล่อยแอปและหน้าต่างของระบบแสดงพร้อมกันในเวลาเดียวกัน</string>
94-    <string name="adb_pairing_requires_multi_window">โปรดเข้าสู่โหมดแยกหน้าจอ (หลายหน้าต่าง) ก่อน</string>
95:    <string name="paring_code_is_wrong">รหัสการจับคู่ไม่ถูกต้อง</string>
96:    <string name="dialog_adb_pairing_paring_code">รหัสการจับคู่</string>
97-    <string name="dialog_adb_pairing_message">โปรดเริ่มจับคู่ตามขั้นตอนนี้: \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" - \"จับคู่อุปกรณ์ด้วยรหัสการจับคู่\"
98-\n
99-\nหลังจากเริ่มกระบวนการจับคู่ จะสามารถป้อนรหัสการจับคู่</string>
100-    <string name="home_wireless_adb_description_pre_11">หาก Android เป็นรุ่นที่เก่ากว่า 11 นั้นจำเป็นต้องเชื่อมต่อกับคอมพิวเตอร์เพื่อเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>

manager/src/main/res/values-fil/strings.xml
40-    <string name="adb_pairing_tutorial_content_left_is_clickable">Tandaan, ang kaliwang bahagi ng \"Wireless na pag-debug\" ay napipindot, nagbubukas ito ng bagong pahina. Mali kung pipindutin mo lang ang switch sa kanan.</string>
41-    <string name="adb_pairing_tutorial_content_miui_2">Kung hindi mo ito gagawin, maaaring hindi mo mailalagay ang code ng pagpapares sa notipikasyon.</string>
42-    <string name="adb_pairing_tutorial_content_miui">Maaaring kailangan ng mga gumagamit ng MIUI na gawing \"Android\" ang estilo ng notipikasyon sa \"Notification\" - \"Notification shade\" sa system settings.</string>
43-    <string name="adb_pairing_tutorial_content_notification_blocked">Kailangan mong makisalamuha sa isang notipikasyon mula sa Shizuku para makumpleto ang proseso sa pagpapares. Mangyaring payagan ang Shizuku na magpadala ng mga notipikasyon.</string>
44:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Ilagay ang code sa notipikasyon para makumpleto ang pagpapares.</string>
45-    <string name="adb_pairing_tutorial_content_steps">Pumunta sa \"Mga opsyon ng developer\" - \"Wireless na pag-debug\". Pindutin ang \"Pinapares ang device gamit ang code ng pagpapares\", may anim-na-numerong code kang makikita.</string>
46-    <string name="adb_pairing_tutorial_content_notification">Tutulungan ka ng isang notipikasyon mula sa Shizuku na tapusin ang pagpapares.</string>
47-    <string name="adb_pairing_tutorial_title">Ipares ang Shizuku sa device mo</string>
48-    <string name="notification_settings">Mga opsyon sa notipikasyon</string>
--
57-\nMailalagay mo ang code ng pagpapares pagkatapos magsimula ang proseso ng pagpapares.</string>
58-    <string name="dialog_wireless_adb_not_enabled">Hindi nakabukas ang wireless na pag-debug.
59-\nTandaan, kailangang kumonekta sa kompyuter para mabuksan ang wireless na pag-debug sa Android 10 pababa.</string>
60-    <string name="cannot_connect_port">Hindi makakonekta sa serbisyo ng wireless na pag-debug.</string>
61:    <string name="paring_code_is_wrong">Mali ang code ng pagpapares.</string>
62:    <string name="dialog_adb_pairing_paring_code">Code ng pagpapares</string>
63-    <string name="dialog_adb_pairing_discovery">Hinahanap ang serbisyo ng pagpapares</string>
64-    <string name="dialog_adb_pairing_title">Makipagpares sa device</string>
65-    <string name="adb_pairing">Pagpapares</string>
66-    <string name="dialog_adb_invalid_port">Ang port ay isang integer mula 1 hanggang 65535.</string>
--
93-    <string name="notification_adb_pairing_stop_searching">Ihinto ang paghahanap</string>
94-    <string name="notification_adb_pairing_service_found_title">Nakahanap ng serbisyo sa pagpapares</string>
95-    <string name="notification_adb_pairing_searching_for_service_title">Naghahanap ng serbisyo sa pagpapares</string>
96-    <string name="notification_service_start_no_root">Hindi nakakuha ng pahintulot sa root.</string>
97:    <string name="notification_adb_pairing_input_paring_code">Ilagay ang code ng pagpapares</string>
98-    <string name="notification_channel_adb_pairing">Pagpapares ng wireless na pag-debug</string>
99-    <string name="notification_working">Inaasikaso…</string>
100-    <string name="notification_service_start_failed">Nagkaproblema sa pagsisimula ng serbisyo ng Shizuku.</string>
101-    <string name="notification_service_starting">Nagsisimula ang serbisyo ng Shizuku…</string>

manager/src/main/res/values-b+es+419/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3:    <string name="paring_code_is_wrong">El código de emparejamiento es incorrecto.</string>
4:    <string name="dialog_adb_pairing_paring_code">Código de emparejamiento</string>
5-    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
6-    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
7-    <string name="dialog_adb_discovery_message">Habilite \"Depuración inalámbrica\" en \"Opciones de desarrollador\". La \"depuración inalámbrica\" se desactiva automáticamente cuando cambia la red.
8-\n
--
102-    <string name="rish_description">Con %1$s, en cualquier aplicación de terminal, puede conectarse e interactuar con el shell que ejecuta Shizuku. &lt;p&gt;Acerca del uso detallado %1$s, toca para ver el documento.</string>
103-    <string name="adb_pairing_tutorial_content_notification">Shizuku te enviará una notificación para completar la vinculación</string>
104-    <string name="home_wireless_adb_description">A partir de Android 11 o menor, puedes activar la opción de depuración inalámbrica y ejecutar Shizuku desde tu dispositivo, sin necesidad de conectar a una computadora.&lt;p&gt;Por favor revisa la primera guía de paso a paso.</string>
105-    <string name="home_wireless_adb_view_guide_button">Guía paso a paso</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digita el código en la notificación para completar el emparejamiento.</string>
107:    <string name="notification_adb_pairing_input_paring_code">Ingresar código de emparejamiento</string>
108-    <string name="adb_pairing_tutorial_title">Vincula Shizuku con tu dispositivo</string>
109-    <string name="home_wireless_adb_description_pre_11">Versiones anteriores a Android 11, es necesario conectar a una computadora para activar la depuración inalámbrica.</string>
110-    <string name="notification_settings">Opciones de Notificacion</string>
111-    <string name="notification_adb_pairing_failed_title">¡Hubo un problema al emparejar!</string>

manager/src/main/res/values-el/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="cannot_connect_port">Δεν είναι δυνατή η σύνδεση με την υπηρεσία ασύρματου εντοπισμού σφαλμάτων.</string>
4:    <string name="paring_code_is_wrong">Ο κωδικός σύζευξης είναι εσφαλμένος.</string>
5:    <string name="dialog_adb_pairing_paring_code">Κωδικός σύζευξης</string>
6-    <string name="dialog_adb_pairing_discovery">Αναζήτηση για υπηρεσία σύζευξης</string>
7-    <string name="dialog_adb_pairing_title">Σύζευξη με συσκευή</string>
8-    <string name="adb_pairing">Σύζευξη</string>
9-    <string name="dialog_adb_invalid_port">Η θύρα είναι ένας ακέραιος αριθμός μεταξύ 1 και 65535.</string>

manager/src/main/res/values-zh-rCN/strings.xml
55-    <string name="settings_translation_summary">帮助我们将 %s 翻译至您的语言</string>
56-    <string name="dialog_adb_port">端口号</string>
57-    <string name="adb_pairing">配对</string>
58-    <string name="dialog_adb_pairing_title">与设备配对</string>
59:    <string name="dialog_adb_pairing_paring_code">配对码</string>
60-    <string name="starter">启动程序</string>
61-    <string name="dialog_adb_invalid_port">端口号是一个 1 至 65535 的整数。</string>
62-    <string name="home_wireless_adb_title"><![CDATA[通过无线调试启动]]></string>
63-    <string name="home_wireless_adb_description"><![CDATA[在 Android 11 或更高版本上，您可以直接从您的设备启用无线调试并启动 Shizuku，无需连接到计算机。<p>请先查看分步骤指南。]]></string>
64-    <string name="action_stop">停止 Shizuku</string>
65-    <string name="dialog_stop_message">Shizuku 服务将被停止。</string>
66:    <string name="paring_code_is_wrong">配对码错误。</string>
67-    <string name="cannot_connect_port">无法连接至无线调试服务。</string>
68-    <string name="adb_pairing_requires_multi_window">请先进入分屏（多窗口）模式。</string>
69-    <string name="adb_error_key_store">无法为无线调试生成密钥。\n这可能是因为此设备上的 KeyStore 机制已损坏。</string>
70-    <string name="adb_pair_required">请先进行配对步骤。</string>
--
101-<p>有关 %1$s 的具体使用方式，点按以阅读文档。
102-]]></string>
103-    <string name="adb_pairing_tutorial_title">将 Shizuku 与您的设备配对</string>
104-    <string name="adb_pairing_tutorial_content_steps">进入“开发者选项”-“无线调试”。点按“使用配对码配对设备”，您将看到一个六位数字代码。</string>
105:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中输入代码来完成配对。</string>
106-    <string name="adb_pairing_tutorial_content_finish">返回到 Shizuku 并启动 Shizuku。</string>
107-    <string name="notification_channel_adb_pairing">无线调试配对</string>
108:    <string name="notification_adb_pairing_input_paring_code">输入配对码</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">正在搜索配对服务</string>
110-    <string name="notification_adb_pairing_service_found_title">已找到配对服务</string>
111-    <string name="notification_adb_pairing_stop_searching">停止搜索</string>
112-    <string name="notification_adb_pairing_working_title">正在进行配对</string>

manager/src/main/res/values-pt-rBR/strings.xml
68-\nApós o início do pareamento, você poderá colocar o código de pareamento gerado.</string>
69-    <string name="dialog_wireless_adb_not_enabled">A Depuração via Wireless não está ativada.
70-\nObserve que, antes do Android 11, para habilitar a Depuração via Wireless a conexão com um computador é obrigatória.</string>
71-    <string name="cannot_connect_port">Não é possível conectar ao serviço de Depuração via Wireless.</string>
72:    <string name="paring_code_is_wrong">O código de pareamento está errado.</string>
73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
74-    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
75-    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
76-    <string name="adb_pairing">Vinculando</string>
77-    <string name="adb_unpair">Desvincular</string>
--
104-    <string name="notification_adb_pairing_failed_title">Falha no pareamento</string>
105-    <string name="adb_pairing_tutorial_content_miui">Os usuários da MIUI podem precisar mudar o estilo de notificação de \"MIUI\" para \"Android\". Para isso, acesse \"Configurações\", em seguida toque em \"Notificações\", em seguida toque em \"Área de Notificação\". Se você não usa MIUI, ignore isso.</string>
106-    <string name="notification_adb_pairing_succeed_title">Pareamento concluído</string>
107-    <string name="adb_pairing_tutorial_content_steps">Acesse as \"Opções do desenvolvedor\", em seguida \"Depuração por Wi-Fi\". Toque em \"Parear o dispositivo com código de pareamento\", você verá um código de seis dígitos.</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código de 6 dígitos na notificação para concluir o pareamento.</string>
109-    <string name="adb_pairing_tutorial_content_notification">Uma notificação do Shizuku ajudará você a concluir o pareamento.</string>
110-    <string name="notification_adb_pairing_service_found_title">Serviço de pareamento encontrado</string>
111-    <string name="notification_adb_pairing_stop_searching">Parar de procurar</string>
112-    <string name="notification_adb_pairing_working_title">Processando pareamento</string>
--
118-    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
119-    <string name="notification_settings">Opções de notificações</string>
120-    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
121-    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
122:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
123-    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
124-    <string name="notification_adb_pairing_retry">Tentar novamente</string>
125-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
126-    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>

manager/src/main/res/values-ko/strings.xml
19-    <string name="dialog_adb_port">포트 번호</string>
20-    <string name="dialog_adb_invalid_port">포트 번호는 1에서 65535 사이의 정수입니다.</string>
21-    <string name="adb_pairing">페어링</string>
22-    <string name="dialog_adb_pairing_title">기기와 페어링</string>
23:    <string name="dialog_adb_pairing_paring_code">페어링 코드</string>
24:    <string name="paring_code_is_wrong">페어링 코드가 올바르지 않습니다.</string>
25-    <string name="cannot_connect_port">무선 디버깅 서비스에 연결할 수 없습니다.</string>
26-    <string name="dialog_adb_pairing_discovery">페어링 서비스 검색 중</string>
27-    <string name="adb_pair_required">페어링 단계를 먼저 진행하세요.</string>
28-    <string name="development_settings">개발자 옵션</string>
--
85-    <string name="grant_dialog_button_allow_always">항상 허용</string>
86-    <string name="grant_dialog_button_deny">거부</string>
87-    <string name="permission_warning_template"><b>%1$s</b>을(를) %2$s에 허용하시겠습니까\?</string>
88-    <string name="adb_pairing_tutorial_content_notification">Shizuku의 알림이 페어링을 완료하는 데 도움이 될 수도 있습니다.</string>
89:    <string name="adb_pairing_tutorial_content_enter_pairing_code">알림에 코드를 입력하면 페어링이 완료됩니다.</string>
90-    <string name="adb_pairing_tutorial_content_miui">MIUI 사용자는 시스템 설정의 \"알림\" - \"알림 창\"에서 알림 스타일을 \"Android\"로 전환해야 합니다.</string>
91-    <string name="adb_pairing_tutorial_content_miui_2">그렇지 않으면 알림에서 페어링 코드를 입력하지 못할 수 있습니다.</string>
92-    <string name="terminal_tutorial_1_description">선택한 폴더에 같은 이름의 파일이 있으면 삭제됩니다.
93-\n
--
101-    <string name="terminal_tutorial_2">그런 다음 텍스트 편집기를 사용하여 %1$s을 열고 편집하십시오.</string>
102-    <string name="terminal_tutorial_3">마지막으로 터미널 앱이 액세스할 수 있는 위치로 파일을 이동하면 %1$s를 사용하여 Shizuku를 통해 명령을 실행할 수 있습니다.</string>
103-    <string name="terminal_tutorial_3_description">몇 가지 팁: %1$s에 실행 권한을 부여하고 %2$s에 추가하면 %1$s를 직접 사용할 수 있습니다.</string>
104-    <string name="notification_channel_adb_pairing">무선 디버깅 페어링</string>
105:    <string name="notification_adb_pairing_input_paring_code">페어링 코드 입력</string>
106-    <string name="adb_pairing_tutorial_title">기기와 Shizuku 페어링</string>
107-    <string name="notification_adb_pairing_working_title">페어링 진행 중</string>
108-    <string name="notification_adb_pairing_succeed_title">페어링 성공</string>
109-    <string name="notification_adb_pairing_succeed_text">지금 Shizuku 서비스를 시작할 수 있습니다.</string>

manager/src/main/res/values-de/strings.xml
78-    <string name="adb_pair_required">Bitte zuerst den Kopplungschritt durchführen.</string>
79-    <string name="adb_error_key_store">Schlüssel für kabelloses Debugging kann nicht generiert werden.
80-\nDies kann daran liegen, dass der KeyStore-Mechanismus dieses Geräts defekt ist.</string>
81-    <string name="adb_pairing_requires_multi_window_reason">Der Kopplungsdialog muss immer sichtbar sein. Den Split-Screen Modus zu benutzen, ist der einzige Weg diese App und den Systemdialog zur selben Zeit sichtbar zu lassen.</string>
82:    <string name="dialog_adb_pairing_paring_code">Kopplungscode</string>
83:    <string name="paring_code_is_wrong">Kopplungscode ist falsch.</string>
84:    <string name="dialog_adb_pairing_message">Bitte die Kopplung mit den folgenden Schritten straten: \"Entwickleroptionen\" - \"Kabelloses Debugging\" - \"Gerät mit Pairing-Code koppeln\".
85-\n
86:\nNachdem der Kopplungsrozess gestartet wurde, können Sie den Pairing-Code eingeben.</string>
87-    <string name="cannot_connect_port">Verbindung zum kabellosen Debugging-Dienst nicht möglich.</string>
88-    <string name="dialog_adb_pairing_discovery">Nach Kopplungsdienst suchen</string>
89-    <string name="dialog_adb_pairing_title">Mit Gerät koppeln</string>
90-    <string name="dialog_adb_invalid_port">Port ist eine ganze Zahl zwischen 0 und 65536.</string>
--
101-    <string name="terminal_tutorial_3_description">Einige Tipps: %1$s die Ausführungsberechtigung erteilen und zu %2$s hinzufügen, dann können Sie %1$s direkt verwenden.</string>
102-    <string name="home_wireless_adb_description">Unter Android 11 oder höher können Sie Wireless Debugging aktivieren und Shizuku direkt von Ihrem Gerät aus starten, ohne eine Verbindung zu einem Computer herzustellen.&lt;p&gt;Bitte zuerst die Schritt-für-Schritt-Anleitung ansehen.</string>
103-    <string name="notification_adb_pairing_service_found_title">Kopplungsdienst gefunden</string>
104-    <string name="adb_pairing_tutorial_title">Shizuku mit Ihrem Gerät koppeln</string>
105:    <string name="adb_pairing_tutorial_content_steps">\"Entwickleroptionen\" - \"Kabelloses Debugging\" wählen. Auf \"Gerät mit Pairing-Code koppeln\", ein sechsstelligen Code ist zusehen.</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Code aus der Benachrichtigung eingeben, um die Kopplung abzuschließen.</string>
107-    <string name="adb_pairing_tutorial_content_miui_2">Andernfalls können Sie den Kopplungscode möglicherweise nicht über die Meldung eingeben.</string>
108-    <string name="notification_adb_pairing_stop_searching">Suche beenden</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">Nach Kopplungsdienst suchen</string>
110-    <string name="notification_adb_pairing_succeed_title">Erfolgreich gekoppelt</string>
111-    <string name="notification_adb_pairing_succeed_text">Sie können den Shizuku-Dienst jetzt starten.</string>
112-    <string name="notification_adb_pairing_failed_title">Koppeln fehlgeschlagen</string>
113-    <string name="notification_adb_pairing_retry">Wiederholen</string>
114-    <string name="notification_channel_adb_pairing">Kabellose Debugging-Kopplung</string>
115:    <string name="notification_adb_pairing_input_paring_code">Kopplungscode eingeben</string>
116-    <string name="notification_adb_pairing_working_title">Koppeln läuft</string>
117-    <string name="adb_pairing_tutorial_content_notification">Eine Benachrichtigung von Shizuku wird Ihnen helfen, die Kopplung abzuschließen.</string>
118-    <string name="home_wireless_adb_description_pre_11">Vor Android 11 ist eine Verbindung zu einem Computer erforderlich, um Wireless Debugging zu aktivieren.</string>
119-    <string name="home_wireless_adb_view_guide_button">Schritt-für-Schritt-Anleitung</string>

manager/src/main/res/values-sl/strings.xml
4-    <string name="notification_adb_pairing_working_title">Seznanitev v teku</string>
5-    <string name="notification_adb_pairing_stop_searching">Ustavi iskanje</string>
6-    <string name="notification_adb_pairing_service_found_title">Storitev za seznanjanje najdena</string>
7-    <string name="notification_adb_pairing_searching_for_service_title">Iskanje storitve za seznanjanje</string>
8:    <string name="notification_adb_pairing_input_paring_code">Vnesite seznantitveno kodo</string>
9-    <string name="notification_channel_adb_pairing">Seznanjanje brezžičnega razhroščevanja</string>
10-    <string name="notification_working">V teku…</string>
11-    <string name="notification_service_start_no_root">Neuspešna zahteva za root dovoljenje.</string>
12-    <string name="notification_service_start_failed">Zagon storitve Shizuku ni uspel.</string>
--
25-\nKo se proces seznanjanja začne, boste lahko vnesli kodo za seznanitev.</string>
26-    <string name="dialog_wireless_adb_not_enabled">Brezžično razhroščevanje ni omogočeno.
27-\nPozor! Pred Androidom 11, je za omogočanje brezžičnega razhroščevanja potreben računalnik.</string>
28-    <string name="cannot_connect_port">Povezava z storitvijo za brezžično razhroščevanje se ne more vzpostaviti.</string>
29:    <string name="paring_code_is_wrong">Koda za seznanitev je napačna.</string>
30:    <string name="dialog_adb_pairing_paring_code">Koda za seznanitev</string>
31-    <string name="dialog_adb_pairing_discovery">Iskanje storitve za seznanjanje</string>
32-    <string name="dialog_adb_pairing_title">Seznani z napravo</string>
33-    <string name="adb_pairing">Seznanjanje</string>
34-    <string name="dialog_adb_invalid_port">Vrata so število v obsegu od 1 do 65535.</string>

manager/src/main/res/values-id/strings.xml
38-\nSebagai catatan, Anda harus terhubung ke komputer untuk mengaktifkan debug nirkabel pada perangkat sebelum Android 11.</string>
39-    <string name="adb_pairing">Sambungkan</string>
40-    <string name="dialog_adb_pairing_title">Sambungkan dengan perangkat</string>
41-    <string name="dialog_adb_pairing_discovery">Mencari layanan penyambung</string>
42:    <string name="dialog_adb_pairing_paring_code">Kode penghubung</string>
43:    <string name="paring_code_is_wrong">Kode penghubung tidak sesuai.</string>
44-    <string name="cannot_connect_port">Gagal menyambungkan ke layanan debug nirkabel.</string>
45-    <string name="adb_pairing_requires_multi_window">Harap pindah ke mode layar pisah (split-screen) terlebih dahulu.</string>
46-    <string name="adb_error_key_store">Gagal membuat kunci untuk debug nirkabel.
47-\nHal ini bisa terjadi karena mekanisme KeyStore pada perangkat ini mengalami kerusakan.</string>
--
103-    <string name="adb_pairing_tutorial_content_miui">Pengguna MIUI mungkin perlu mengubah gaya pemberitahuan ke \"Android\" dari \"Pemberitahuan\" - \"Bayangan pemberitahuan\" di pengaturan sistem.</string>
104-    <string name="home_wireless_adb_description">Pada Android 11 atau yang lebih baru, Anda dapat mengaktifkan debug Nirkabel dan memulai Shizuku langsung dari perangkat Anda, tanpa menyambungkan ke komputer.&lt;p&gt;Silakan lihat panduan langkah demi langkah terlebih dahulu.</string>
105-    <string name="adb_pairing_tutorial_content_notification">Notifikasi dari Shizuku akan membantu Anda untuk menyelesaikan pemasangan.</string>
106-    <string name="adb_pairing_tutorial_content_steps">Masuk \"Opsi developer\" - \"Debug nirkabel\". Sentuh \"Sambungkan perangkat dengan kode penghubung\", Anda akan melihat enam digit kode.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Masukkan kode pada notifikasi untuk menyelesaikan penyambungan.</string>
108-    <string name="notification_channel_adb_pairing">Pemasangan debug nirkabel</string>
109:    <string name="notification_adb_pairing_input_paring_code">Masukkan kode penyambungan</string>
110-    <string name="notification_adb_pairing_searching_for_service_title">Mencari layanan penyambungan</string>
111-    <string name="notification_adb_pairing_service_found_title">Layanan penyambungan ditemukan</string>
112-    <string name="notification_adb_pairing_stop_searching">Berhenti mencari</string>
113-    <string name="notification_adb_pairing_succeed_text">Anda dapat memulai layanan Shizuku sekarang.</string>

manager/src/main/res/values-ro/strings.xml
16-    <string name="dialog_adb_port">Port</string>
17-    <string name="dialog_adb_invalid_port">Portul este un număr întreg cuprins între 1 și 65535.</string>
18-    <string name="dialog_adb_pairing_title">Asociază cu dispozitivul</string>
19-    <string name="dialog_adb_pairing_discovery">Se caută serviciul de asociere</string>
20:    <string name="paring_code_is_wrong">Codul de asociere este greșit.</string>
21:    <string name="dialog_adb_pairing_paring_code">Cod de asociere</string>
22-    <string name="adb_pairing">Asociere</string>
23-    <string name="cannot_connect_port">Nu se poate conecta la serviciul de depanare wireless.</string>
24-    <string name="adb_error_key_store">Nu se poate genera cheia pentru depanarea wireless.
25-\nAcest lucru se poate datora faptului că mecanismul KeyStore al acestui dispozitiv este defect.</string>
--
71-    <string name="notification_service_starting">Serviciul Shizuku pornește…</string>
72-    <string name="notification_service_start_failed">Pornirea serviciului Shizuku a eșuat.</string>
73-    <string name="notification_service_start_no_root">Nu s-a putut solicita permisiunea root.</string>
74-    <string name="notification_working">Se lucrează…</string>
75:    <string name="notification_adb_pairing_input_paring_code">Introdu codul de asociere</string>
76-    <string name="notification_adb_pairing_searching_for_service_title">Se caută serviciul de asociere</string>
77-    <string name="notification_adb_pairing_service_found_title">S-a găsit serviciul de asociere</string>
78-    <string name="notification_adb_pairing_working_title">Asociere în curs</string>
79-    <string name="notification_adb_pairing_succeed_title">Asociere reușită</string>
--
108-\nDupă începerea procesului de asociere, vei putea introduce codul de asociere.</string>
109-    <string name="adb_pairing_requires_multi_window">Intră mai întâi în modul ecran divizat (ferestre multiple).</string>
110-    <string name="adb_pairing_requires_multi_window_reason">Sistemul necesită dialogul de asociere întotdeauna vizibil, utilizarea modului ecran divizat este singura modalitate de a lăsa această aplicație și dialogul de sistem vizibile în același timp.</string>
111-    <string name="adb_pairing_tutorial_content_steps">Accesează „Opțiuni dezvoltator” - „Depanare wireless”. Atinge „Asociere dispozitiv cu codul de asociere”, vei vedea un cod din șase cifre.</string>
112:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introdu codul în notificare pentru a finaliza asocierea.</string>
113-    <string name="adb_pairing_tutorial_content_notification_blocked">Procesul de asociere necesită să interacționarea cu o notificare de la Shizuku. Permite lui Shizuku să afișeze notificări.</string>
114-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Unele sisteme (cum ar fi MIUI) nu permit aplicațiilor să acceseze rețeaua atunci când nu sunt vizibile, chiar dacă aplicația folosește serviciul din prim-plan ca standard. Dezactivarea funcțiilor de optimizare a bateriei pentru Shizuku pe astfel de sisteme este necesară.</string>
115-    <string name="home_learn_more_description">Află cum să dezvolți cu Shizuku</string>
116-    <string name="app_management_dialog_adb_is_limited_message">Este foarte posibil ca producătorul dispozitivului să limiteze permisiunea adb.&lt;p&gt;Este posibil să existe o soluție pentru acest sistem în &lt;b&gt;&lt;a href=\"%1$s\"&gt;acest document&lt;/a&gt;&lt;/b&gt;.</string>

manager/src/main/res/values-hu/strings.xml
28-    <string name="dialog_adb_invalid_port">A port egy 1 és 65535 közötti egész szám.</string>
29-    <string name="adb_pairing">Párosítás</string>
30-    <string name="dialog_adb_pairing_title">Párosítás a készülékkel</string>
31-    <string name="dialog_adb_pairing_discovery">Párosítási szolgáltatás keresése</string>
32:    <string name="dialog_adb_pairing_paring_code">Párosítási kód</string>
33:    <string name="paring_code_is_wrong">Hibás a párosítási kód.</string>
34-    <string name="cannot_connect_port">Nem lehet csatlakozni a vezeték nélküli hibakereső szolgáltatáshoz.</string>
35-    <string name="dialog_wireless_adb_not_enabled">Vezeték nélküli hibakeresés nincs engedélyezve.\nNe feledje, hogy az Android 11 előtt a vezeték nélküli hibakeresés engedélyezéséhez számítógépes csatlakozásra van szükség.</string>
36-    <string name="dialog_adb_pairing_message">Kezdje el a párosítást a következő lépésekkel: \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" - \"Eszköz párosítása párosítási kóddal\".\n\nA párosítási folyamat megkezdése után beírhatja a párosítási kódot.</string>
37-    <string name="adb_pairing_requires_multi_window">Kérjük, először lépjen az osztott képernyős (több ablakos) módba.</string>
--
42-    <string name="notification_settings">Értesítési lehetőségek</string>
43-    <string name="adb_pairing_tutorial_title">Párosítsa a Shizukut készülékével</string>
44-    <string name="adb_pairing_tutorial_content_notification">A Shizuku értesítése segít a párosítás befejezésében.</string>
45-    <string name="adb_pairing_tutorial_content_steps">Lépjen a \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" menüpontra. Koppintson az \"Eszköz párosítása párosítási kóddal\" lehetőségre, és megjelenik egy hatjegyű kód.</string>
46:    <string name="adb_pairing_tutorial_content_enter_pairing_code">A párosítás befejezéséhez írja be az értesítésben lévő kódot.</string>
47-    <string name="adb_pairing_tutorial_content_notification_blocked">A párosítási folyamat során kapcsolatba kell lépni Shizuku értesítésével. Kérjük, engedélyezze a Shizukunak, hogy értesítéseket tegyen közzé.</string>
48-    <string name="adb_pairing_tutorial_content_miui">Előfordulhat, hogy a MIUI-felhasználóknak át kell váltaniuk az értesítési stílust \"Android\"-ra a \"Értesítés\" - \"Értesítési árnyék\" lehetőségről a rendszerbeállításokban.</string>
49-    <string name="adb_pairing_tutorial_content_miui_2">Ellenkező esetben előfordulhat, hogy nem tudja megadni a párosítási kódot az értesítésből.</string>
50-    <string name="adb_pairing_tutorial_content_left_is_clickable">Felhívjuk figyelmét, hogy a \"Vezeték nélküli hibakeresés\" opció bal oldali része kattintható, rákattintva egy új oldal nyílik meg. A jobb oldali kapcsoló bekapcsolása helytelen.</string>
--
114-    <string name="notification_service_start_failed">A Shizuku szolgáltatás indítása nem sikerült.</string>
115-    <string name="notification_service_start_no_root">Nem sikerült root engedélyt kérni.</string>
116-    <string name="notification_working">Dolgozom…</string>
117-    <string name="notification_channel_adb_pairing">Vezeték nélküli hibakeresés pairing</string>
118:    <string name="notification_adb_pairing_input_paring_code">Írja be a párosítási kódot</string>
119-    <string name="notification_adb_pairing_searching_for_service_title">Párosítási szolgáltatás keresése</string>
120-    <string name="notification_adb_pairing_service_found_title">Párosítási szolgáltatás található</string>
121-    <string name="notification_adb_pairing_stop_searching">A keresés leállítása</string>
122-    <string name="notification_adb_pairing_working_title">A párosítás folyamatban</string>

manager/src/main/res/values-fa/strings.xml
29-    <string name="dialog_adb_invalid_port">درگاه یک عدد صحیح از ۱ تا ۶۵۵۳۵ است.</string>
30-    <string name="adb_pairing">مرتبط کردن</string>
31-    <string name="dialog_adb_pairing_title">مرتبط کردن با دستگاه</string>
32-    <string name="dialog_adb_pairing_discovery">جستجوی خدمات مرتبط کردن</string>
33:    <string name="dialog_adb_pairing_paring_code">رمز مرتبط کردن</string>
34:    <string name="paring_code_is_wrong">رمز مرتبط کردن اشتباه است.</string>
35-    <string name="cannot_connect_port">نمی توان به خدمات اشکال زدایی بی‌سیم متصل شد.</string>
36-    <string name="dialog_wireless_adb_not_enabled">اشکال‌زدایی بی‌سیم فعال نیست.\nتوجه داشته باشید، قبل از اندروید ۱۱، برای فعال کردن اشکال‌زدایی بی‌سیم، اتصال به رایانه ضروری است.</string>
37-    <string name="dialog_adb_pairing_message">لطفاً مرتبط کردن را با مراحل زیر شروع کنید: \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" - \"مرتبط کردن دستگاه با استفاده از رمز مرتبط سازی\".\n\nپس از شروع فرآیند جفت‌سازی، می‌توانید رمز جفت‌سازی را وارد کنید.</string>
38-    <string name="adb_pairing_requires_multi_window">لطفاً ابتدا وارد حالت تقسیم صفحه (چند پنجره) شوید.</string>
--
43-    <string name="notification_settings">گزینه های اعلان</string>
44-    <string name="adb_pairing_tutorial_title">برنامه Shizuku را با دستگاه خود مرتبط کنید</string>
45-    <string name="adb_pairing_tutorial_content_notification">یک اعلان از Shizuku به شما امکان می دهد مرتبط کردن را تکمیل کنید.</string>
46-    <string name="adb_pairing_tutorial_content_steps">وارد \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" شوید.  روی \"مرتبط کردن دستگاه با رمز مرتبط‌سازی\" ضربه بزنید، یک رمز شش رقمی خواهید دید.</string>
47:    <string name="adb_pairing_tutorial_content_enter_pairing_code">برای تکمیل مرتبط سازی، رمز شش رقمی را در اعلان وارد کنید.</string>
48-    <string name="adb_pairing_tutorial_content_notification_blocked">فرآیند مرتبط شدن به شما نیاز دارد که با اعلان Shizuku تعامل داشته باشید. لطفاً به Shizuku اجازه دهید تا اعلان‌ها را ارسال کند.</string>
49-    <string name="adb_pairing_tutorial_content_miui">کاربران MIUI ممکن است نیاز داشته باشند که در تنظیمات دستگاه، سبک اعلان را به \"اندروید\" از \"اعلان ها\" - \"سایه اعلان\" تغییر دهند.</string>
50-    <string name="adb_pairing_tutorial_content_miui_2">در غیر این صورت، ممکن است نتوانید رمز مرتبط سازی را از اعلان وارد کنید.</string>
51-    <string name="adb_pairing_tutorial_content_left_is_clickable">لطفاً توجه داشته باشید، قسمت سمت راست گزینه \"اشکال زدایی بی‌سیم\" قابل لمس است، با ضربه زدن روی آن صفحه جدیدی باز می شود. فقط روشن کردن دکمه سمت چپ کافی نیست.</string>
--
115-    <string name="notification_service_start_failed">راه‌اندازی خدمات Shizuku ناموفق بود.</string>
116-    <string name="notification_service_start_no_root">درخواست مجوز دسترسی ریشه (روت) انجام نشد.</string>
117-    <string name="notification_working">در حال کار کردن…</string>
118-    <string name="notification_channel_adb_pairing">مرتبط سازی اشکال‌زدایی بی‌سیم</string>
119:    <string name="notification_adb_pairing_input_paring_code">وارد کردن رمز مرتبط سازی</string>
120-    <string name="notification_adb_pairing_searching_for_service_title">جستجوی خدمات مرتبط سازی</string>
121-    <string name="notification_adb_pairing_service_found_title">خدمات مرتبط سازی پیدا شد</string>
122-    <string name="notification_adb_pairing_stop_searching">توقف جستجو</string>
123-    <string name="notification_adb_pairing_working_title">مرتبط سازی در حال انجام است</string>

manager/src/main/res/values-pl/strings.xml
24-    <string name="home_root_title">Start (dla urządzeń zrootowanych)</string>
25-    <string name="development_settings">Opcje developerskie</string>
26-    <string name="adb_pair_required">Najpierw przejdż przez krok parowania.</string>
27-    <string name="cannot_connect_port">Nie można połączyć usługi bezprzewodowego debugowania.</string>
28:    <string name="paring_code_is_wrong">Kod parowania jest błędny.</string>
29:    <string name="dialog_adb_pairing_paring_code">Kod parowania</string>
30-    <string name="dialog_adb_pairing_discovery">Szukanie usługi parowania</string>
31-    <string name="dialog_adb_pairing_title">Sparuj z urządzeniem</string>
32-    <string name="adb_pairing">Parowanie</string>
33-    <string name="dialog_requesting_legacy_button_open_shizuku">Otwórz Shizuku</string>
--
105-    <string name="home_wireless_adb_description">Od systemu Android w wersji 11 możesz używać debugowania za pomocą sieci Wifi i za pomocą tego uruchamiać Shizuku bezpośrednio z urządzenia, bez potrzeby podłączania do komputera.&lt;p&gt;Przejrzyj instrukcje krok po kroku żeby dowiedzieć się jak to skonfigurować.</string>
106-    <string name="home_wireless_adb_description_pre_11">Dla systemów Android w wersji 10 i starszej wymagane jest podłączenie do komputera w celu uruchomienia debugowania za pomocą sieci Wifi.</string>
107-    <string name="adb_pairing_tutorial_content_miui">Użytkownicy MIUI mogą potrzebować zmiany stylu powiadomień na \"Android\". Zmiana ta jest możliwa w menu ustawień systemu \"Powiadomienia\" - \"Styl powiadomień\".</string>
108-    <string name="notification_channel_adb_pairing">Parowanie debugowania bezprzewodowego</string>
109:    <string name="notification_adb_pairing_input_paring_code">Wprowadź kod parowania</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Wprowadź kod parowania w okienku powiadomienia aby ukończyć parowanie.</string>
111-    <string name="adb_pairing_tutorial_content_notification">Powiadomienie od Shizuku pomoże w dokończeniu parowania.</string>
112-    <string name="adb_pairing_tutorial_content_steps">Wejdź w menu \"Opcje programistyczne\" - \"Debugowanie bezprzewodowe\". Tapnij \"Sparuj urządzenie przy pomocy kodu parowania\" i zobaczysz 6-cio cyfrowy kod parowania.</string>
113-    <string name="notification_adb_pairing_retry">Ponów</string>
114-    <string name="notification_adb_pairing_failed_title">Parowanie nie powiodło się</string>

manager/src/main/res/values-ru/strings.xml
58-\nПосле начала процесса вы сможете ввести код подключения.</string>
59-    <string name="dialog_wireless_adb_not_enabled">Отладка по Wi-Fi не включена.
60-\nВнимание: на системах старше Android 11 для включения этой отладки необходимо соединение с компьютером.</string>
61-    <string name="cannot_connect_port">Не удается подключиться к службе отладки по Wi-Fi.</string>
62:    <string name="paring_code_is_wrong">Неверный код сопряжения.</string>
63:    <string name="dialog_adb_pairing_paring_code">Код сопряжения</string>
64-    <string name="dialog_adb_pairing_discovery">Поиск службы соединения</string>
65-    <string name="dialog_adb_pairing_title">Сопряжение с устройством</string>
66-    <string name="adb_pairing">Сопряжение</string>
67-    <string name="dialog_adb_invalid_port">Порт – это целое число в диапазоне от 1 до 65535.</string>
--
103-    <string name="home_terminal_title">Применение Shizuku в эмуляторах терминала</string>
104-    <string name="home_wireless_adb_description">На Android 11 или выше Вы можете включить отладку по Wi-Fi без дополнительного ПО, без подключения к компьютеру. Пожалуйста, сперва просмотрите инструкцию</string>
105-    <string name="adb_pairing_tutorial_content_miui">На оболочке MIUI может потребоваться сменить параметр в пункте системных настроек «Уведомления» – «Стиль уведомлений» на «Android».</string>
106-    <string name="adb_pairing_tutorial_content_steps">Перейдите в «Параметры разработчика» – «Отладка по Wi-Fi». Нажмите на «Сопряжение устройства с помощью кода сопряжения» и увидите шестизначный код.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введите код в уведомление для завершения процедуры сопряжения.</string>
108-    <string name="adb_pairing_tutorial_content_notification">Уведомление от Shizuku поможет завершить процедуру сопряжения.</string>
109-    <string name="rish_description">Посредством %1$s из любого приложения-терминала можно подключаться и взаимодействовать с shell, запущенной Shizuku. &lt;p&gt;Нажмите здесь для просмотра инструкции по работе с %1$s.</string>
110-    <string name="notification_adb_pairing_working_title">Выполняется сопряжение</string>
111-    <string name="notification_adb_pairing_succeed_title">Сопряжение выполнено</string>
--
118-    <string name="notification_settings">Настройки уведомлений</string>
119-    <string name="adb_pairing_tutorial_content_notification_blocked">Процедура сопряжения подразумевает взаимодействие с уведомлением от Shizuku. Для продолжения выдайте Shizuku разрешение на показ уведомлений.</string>
120-    <string name="adb_pairing_tutorial_content_finish">Вернитесь в приложение Shizuku и запустите его.</string>
121-    <string name="notification_channel_adb_pairing">Сопряжение с отладкой по Wi-Fi</string>
122:    <string name="notification_adb_pairing_input_paring_code">Введите код подключения</string>
123-    <string name="notification_adb_pairing_searching_for_service_title">Ожидание службы сопряжения</string>
124-    <string name="notification_adb_pairing_service_found_title">Служба найдена</string>
125-    <string name="notification_adb_pairing_stop_searching">Прекратить поиск</string>
126-    <string name="adb_pairing_tutorial_content_miui_2">Иначе вы, вероятнее всего, не сможете ввести код сопряжения из уведомления.</string>

manager/src/main/res/values-pt/strings.xml
26-    <string name="notification_adb_pairing_working_title">Emparelhamento em progresso</string>
27-    <string name="notification_adb_pairing_stop_searching">Parar pesquisa</string>
28-    <string name="notification_adb_pairing_service_found_title">Serviço de emparelhamento encontrado</string>
29-    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
30:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
31-    <string name="notification_channel_adb_pairing">Emparelhamento de depuração sem fio</string>
32-    <string name="notification_working">Trabalhando…</string>
33-    <string name="notification_service_start_no_root">Falha ao solicitar permissão de root.</string>
34-    <string name="notification_service_start_failed">Falha ao iniciar o serviço Shizuku.</string>
--
82-    <string name="adb_pairing_tutorial_content_left_is_clickable">Observe que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocar nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
83-    <string name="adb_pairing_tutorial_content_miui_2">Caso contrário, talvez você não consiga inserir o código de pareamento da notificação.</string>
84-    <string name="adb_pairing_tutorial_content_miui">Os usuários do MIUI podem precisar mudar o estilo de notificação para \"Android\" de \"Notificação\" - \"Sombra de notificação\" nas configurações do sistema.</string>
85-    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de emparelhamento precisa que você interaja com uma notificação de Shizuku. Por favor, permita que Shizuku mostre notificações.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código na notificação para concluir o emparelhamento.</string>
87-    <string name="adb_pairing_tutorial_content_steps">Digite \"Opções do desenvolvedor\" - \"Depuração sem fio\". Toque em \"Emparelhar dispositivo com código de emparelhamento\", você verá um código de seis dígitos.</string>
88-    <string name="adb_pairing_tutorial_content_notification">Uma notificação de Shizuku ajudará você a concluir o emparelhamento.</string>
89-    <string name="adb_pairing_tutorial_title">Emparelhe Shizuku com seu dispositivo</string>
90-    <string name="notification_settings">Opções de notificação</string>
--
99-\nApós o início do processo de emparelhamento, você poderá inserir o código de emparelhamento.</string>
100-    <string name="dialog_wireless_adb_not_enabled">A depuração sem fio não está habilitada.
101-\nObserve que, antes do Android 11, para habilitar a depuração sem fio, a conexão com o computador é obrigatória.</string>
102-    <string name="cannot_connect_port">Não é possível conectar ao serviço de depuração sem fio.</string>
103:    <string name="paring_code_is_wrong">O código de emparelhamento está errado.</string>
104:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
105-    <string name="dialog_adb_pairing_discovery">Procurando serviço de pareamento</string>
106-    <string name="dialog_adb_pairing_title">Emparelhar com dispositivo</string>
107-    <string name="adb_pairing">Emparelhamento</string>
108-    <string name="dialog_adb_invalid_port">Porta é um número inteiro que varia de 1 a 65535.</string>

manager/src/main/res/values-fr/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="translation_contributors">tclement0922</string>
4:    <string name="paring_code_is_wrong">Le code d\'association n\'est pas le bon.</string>
5-    <string name="dialog_adb_pairing_discovery">Recherche du service d\'association</string>
6-    <string name="dialog_adb_pairing_title">Associer avec l\'appareil</string>
7-    <string name="adb_pairing">Association</string>
8-    <string name="home_adb_description">Pour les appareils sans root, vous avez besoin d\'utiliser adb pour démarrer Shizuku (requiert la connexion à un ordinateur). Ce processus doit être répété à chaque fois que l\'appareil est redémarré. Merci de <b><a href="%1$s">lire l\'aide</a></b>.</string>
--
29-    <string name="notification_adb_pairing_working_title">Association en cours</string>
30-    <string name="notification_adb_pairing_stop_searching">Arrêter de chercher</string>
31-    <string name="notification_adb_pairing_service_found_title">Service d\'association trouvé</string>
32-    <string name="notification_adb_pairing_searching_for_service_title">Recherche du service d\'association</string>
33:    <string name="notification_adb_pairing_input_paring_code">Entrer le code d\'association</string>
34-    <string name="notification_channel_adb_pairing">Association du débogage sans fil</string>
35-    <string name="notification_working">Chargement…</string>
36-    <string name="notification_service_start_no_root">Impossible de demander la permission root.</string>
37-    <string name="notification_service_start_failed">Le démarrage du service de Shizuku a échoué.</string>
--
82-    <string name="home_root_title">Démarrer (pour les appareils rootés)</string>
83-    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
84-    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
85-    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
87-    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
88-    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
89-    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
90-    <string name="notification_settings">Options des notifications</string>
--
95-    <string name="adb_pairing_requires_multi_window">Merci d\'activer le mode écran partagé (mode multi-fenêtres) d\'abord.</string>
96-    <string name="dialog_adb_pairing_message">Merci de démarrer l\'association en suivant les étapes suivantes : \"Options pour les développeurs\" - \"Débogage sans fil\" - \"Associer avec un code d\'association\".\n\nAprès que le processus d\'association ai démarré, vous serez capable d\'entrer le code d\'association.</string>
97-    <string name="dialog_wireless_adb_not_enabled">Le débogage sans fil n\'est pas activé.\nNote, avant Android 11, pour activer le débogage sans fil, la connexion à un ordinateur est requise.</string>
98-    <string name="cannot_connect_port">Impossible de se connecter au service de débogage sans fil.</string>
99:    <string name="dialog_adb_pairing_paring_code">Code d\'association</string>
100-    <string name="dialog_adb_invalid_port">Le port est un entier compris entre 1 et 65535.</string>
101-    <string name="dialog_adb_port">Port</string>
102-    <string name="dialog_adb_discovery_message">Merci d\'activer \"Débogage sans fil\" dans les \"Options pour les développeurs\". Le paramètre \"Débogage sans fil\" est automatiquement désactivé quand la connexion réseau change.\n\nNote, ne pas désactiver les \"Options pour les développeurs\" ou le \"Débogage USB\", ou Shizuku sera arrêté.</string>
103-    <string name="dialog_adb_discovery">Recherche du service de débogage sans fil</string>

manager/src/main/res/values/strings.xml
35-    <string name="adb_paired">Linked</string>
36-    <string name="adb_unpair">Unlink</string>
37-    <string name="dialog_adb_pairing_title">Pair with device</string>
38-    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
40:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
41-    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
42-    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
44-    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
45-    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
46-    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
47-    <string name="adb_pair_required">Please go through the pairing step first.</string>
48-    <string name="development_settings">Developer options</string>
49-    <string name="notification_settings">Notification options</string>
50-    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
51-    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
52:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
54-    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
55-    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
56-    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
57-    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
--
132-    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
133-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
134-    <string name="notification_working">Working…</string>
135-    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
136:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
137-    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
138-    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
139-    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
140-    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
--
186-    <string name="adb_pair">Link</string>
187-    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
188-    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
189-    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>
190:    <string name="dialog_adb_pairing_failed">Pairing could not be completed. Check the pairing code and try again.</string>
191-</resources>

manager/src/main/res/values-az/strings.xml
25-    <string name="notification_adb_pairing_working_title">Axtarış davam edir</string>
26-    <string name="notification_adb_pairing_stop_searching">Axtarışı dayandırın</string>
27-    <string name="notification_adb_pairing_service_found_title">Qoşulma xidməti tapıldı</string>
28-    <string name="notification_adb_pairing_searching_for_service_title">Qoşulma xidməti axtarılır</string>
29:    <string name="notification_adb_pairing_input_paring_code">Cütləşmə kodunu daxil edin</string>
30-    <string name="notification_channel_adb_pairing">Simsiz debaq qoşulur...</string>
31-    <string name="notification_working">İşləyir…</string>
32-    <string name="notification_service_start_no_root">Root icazəsini tələb etmək alınmadı.</string>
33-    <string name="notification_service_start_failed">Shizuku servisini başlatmaq mümkün olmadı</string>
--
83-    <string name="adb_pairing_tutorial_content_left_is_clickable">Nəzərə alın ki, \"Simsiz debaq\" seçiminin sol hissəsi tıklana bilər, ona toxunmaq yeni səhifə açacaq. Yalnız sağdakı açara basmaq düzgün deyil.</string>
84-    <string name="adb_pairing_tutorial_content_miui_2">Əks təqdirdə siz bildirişdə olan cütləşdirmə kodunu daxil edə bilməyəcəksiniz</string>
85-    <string name="adb_pairing_tutorial_content_miui">MIUI istifadəçiləri sistem parametrlərində bildiriş tərzini \"Bildiriş\" - \"Bildiriş kölgəsi\"ndən \"Android\"ə keçirməli ola bilərlər</string>
86-    <string name="adb_pairing_tutorial_content_notification_blocked">Cütləşmə prosesi Shizukudan gələn bildirişi görməyinizi tələb edir. Zəhmət olmasa, Shizuku-ya bildirişlər göndərməyə icazə verin.</string>
87:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Cütləşdirməni tamamlamaq üçün bildirişdəki kodu daxil edin</string>
88-    <string name="adb_pairing_tutorial_content_steps">\"Tərtibatçı seçimləri\" - \"Simsiz debaq\" daxil olun. \"Cihazı cütləşdirmə kodu ilə cütləşdir\" klikləyin, altı rəqəmli kod görəcəksiniz.</string>
89-    <string name="adb_pairing_tutorial_content_notification">Shizukudan gələn bildiriş cütləşdirməni tamamlamağınız üçün sizə kömək edə bilər</string>
90-    <string name="adb_pairing_tutorial_title">Shizuku-nu cihazınızla cütləşdirin</string>
91-    <string name="notification_settings">Bildiriş seçimləri</string>
--
100-\nCütləşdirmə prosesi başladıqdan sonra siz cütləşdirmə kodunu daxil edə biləcəksiniz</string>
101-    <string name="dialog_wireless_adb_not_enabled">Simsiz debaq aktiv edilməyib.
102-\nQeyd edək ki, Android 11-dən əvvəl simsiz debaqı aktivləşdirmək üçün kompüter bağlantısı mütləqdir.</string>
103-    <string name="cannot_connect_port">Simsiz debaq cihazına qoşulmaq mümkün olmadı</string>
104:    <string name="paring_code_is_wrong">Cütləşmə kodu yanlışdır</string>
105:    <string name="dialog_adb_pairing_paring_code">Cütləşmə kodu</string>
106-    <string name="dialog_adb_pairing_discovery">Cütləşdirmə servisi axtarılır</string>
107-    <string name="dialog_adb_pairing_title">Cihaz ilə cütləşdir</string>
108-    <string name="adb_pairing">Cütləşmə</string>
109-    <string name="dialog_adb_invalid_port">Port 1 ilə 65535 arasında dəyişən tam ədəddir.</string>

manager/src/main/res/values-zh-rTW/strings.xml
56-    <string name="settings_translation_summary">協助我們將 %s 翻譯至您的語言</string>
57-    <string name="dialog_stop_message">Shizuku 服務將被停止。</string>
58-    <string name="dialog_adb_port">通訊埠</string>
59-    <string name="dialog_adb_invalid_port">通訊埠是一個 1 至 65535 的整數。</string>
60:    <string name="dialog_adb_pairing_paring_code">配對碼</string>
61-    <string name="home_wireless_adb_title">透過無線偵錯啟動</string>
62-    <string name="home_wireless_adb_description">在 Android 11 或更高版本上，您可以直接從您的裝置啟用無線偵錯並啟動 Shizuku，無須與電腦連線。&lt;p&gt;請先檢視分步驟指南。</string>
63-    <string name="dialog_adb_pairing_title">與裝置配對</string>
64:    <string name="paring_code_is_wrong">配對碼錯誤。</string>
65-    <string name="cannot_connect_port">無法連線至無線偵錯服務。</string>
66-    <string name="adb_pairing_requires_multi_window">請先進入「分割畫面」(多視窗) 模式。</string>
67-    <string name="adb_error_key_store">無法為無線偵錯產生金鑰。
68-\n這可能是因為此裝置上的 KeyStore 機制已損壞。</string>
--
102-    <string name="terminal_tutorial_3_description">一些技巧：將執行權限授予 %1$s 並將其新增到 %2$s，您就能直接使用 %1$s。</string>
103-    <string name="rish_description">透過 %1$s，您可以在任何終端機應用程式中連線到由 Shizuku 執行的 shell 並與之互動。 &lt;p&gt;有關 %1$s 的具體使用方式，請輕觸以檢視文件。</string>
104-    <string name="adb_pairing_tutorial_title">將 Shizuku 與您的裝置配對</string>
105-    <string name="adb_pairing_tutorial_content_steps">進入「開發人員選項」-「無線偵錯」。輕觸「使用配對碼配對裝置」，您將看到一個六位數字代碼。</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中輸入代碼來完成配對。</string>
107-    <string name="notification_channel_adb_pairing">無線偵錯配對</string>
108:    <string name="notification_adb_pairing_input_paring_code">輸入配對碼</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">正在尋找配對服務</string>
110-    <string name="notification_adb_pairing_service_found_title">已找到配對服務</string>
111-    <string name="notification_adb_pairing_stop_searching">停止尋找</string>
112-    <string name="notification_adb_pairing_working_title">正在進行配對</string>

manager/src/main/res/values-vi/strings.xml
16-    <string name="dialog_adb_port">Cổng</string>
17-    <string name="dialog_adb_invalid_port">Cổng là một số nguyên nằm trong khoảng từ 1 đến 65535.</string>
18-    <string name="dialog_adb_pairing_title">Ghép nối với thiết bị</string>
19-    <string name="dialog_adb_pairing_discovery">Đang tìm kiếm dịch vụ ghép nối</string>
20:    <string name="dialog_adb_pairing_paring_code">Mã ghép nối</string>
21-    <string name="adb_pairing">Ghép nối</string>
22-    <string name="adb_pairing_requires_multi_window">Vui lòng vào chế độ chia đôi màn hình (đa cửa sổ) trước.</string>
23-    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
24-    <string name="home_root_title">Bắt đầu (cho các thiết bị đã root)</string>
--
84-    <string name="translation_contributors">The Primal Pea, ngatngay</string>
85-    <string name="home_status_service_version_update">Phiên bản %2$s, %1$s&lt;br&gt;Bắt đầu lại để cập nhật lên phiên bản %3$s</string>
86-    <string name="home_adb_description">Đối với thiết bị không có root, bạn cần sử dụng adb để khởi động Shizuku (yêu cầu kết nối máy tính). Quá trình này cần được lặp lại mỗi khi thiết bị được khởi động lại. Vui lòng <b><a href="%1$s">đọc phần trợ giúp</a></b>.</string>
87-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* Có một số cân nhắc khác, vui lòng xác nhận rằng bạn đã đọc phần trợ giúp trước.</string>
88:    <string name="paring_code_is_wrong">Mã ghép nối sai.</string>
89-    <string name="cannot_connect_port">Không thể kết nối với dịch vụ gỡ lỗi không dây.</string>
90-    <string name="dialog_wireless_adb_not_enabled">Gỡ lỗi không dây không được kích hoạt.
91-\nLưu ý, trước Android 11, để kích hoạt tính năng gỡ lỗi không dây, kết nối máy tính là điều bắt buộc.</string>
92-    <string name="dialog_adb_pairing_message">Vui lòng bắt đầu ghép nối theo các bước sau: \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi không dây\" - \"Ghép nối thiết bị bằng mã ghép nối\".
--
104-    <string name="adb_pairing_tutorial_content_miui">Người dùng MIUI có thể cần chuyển kiểu thông báo sang \"Android\" từ \"Thông báo\" - \"Bóng thông báo\" trong cài đặt hệ thống.</string>
105-    <string name="notification_adb_pairing_succeed_text">Bạn có thể khởi động dịch vụ Shizuku ngay bây giờ.</string>
106-    <string name="notification_adb_pairing_failed_title">Ghép nối thất bại</string>
107-    <string name="notification_adb_pairing_retry">Thử lại</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Nhập mã vào thông báo để hoàn tất quá trình ghép nối.</string>
109-    <string name="adb_pairing_tutorial_content_notification">Một thông báo từ Shizuku sẽ giúp bạn hoàn thành việc ghép nối.</string>
110-    <string name="adb_pairing_tutorial_content_steps">Nhập \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi qua Wi-Fi\". Nhấn vào \"Ghép nối thiết bị bằng mã ghép nối\", bạn sẽ thấy một mã gồm sáu chữ số.</string>
111-    <string name="adb_pairing_tutorial_title">Ghép nối Shizuku với thiết bị của bạn</string>
112-    <string name="notification_settings">Tùy chọn thông báo</string>
113-    <string name="adb_pairing_tutorial_content_notification_blocked">Quá trình ghép nối cần bạn tương tác với thông báo từ Shizuku. Vui lòng cho phép Shizuku đăng thông báo.</string>
114-    <string name="notification_channel_adb_pairing">Ghép nối gỡ lỗi qua Wi-Fi</string>
115:    <string name="notification_adb_pairing_input_paring_code">Nhập mã ghép nối</string>
116-    <string name="home_wireless_adb_view_guide_button">Hướng dẫn từng bước</string>
117-    <string name="adb_pairing_tutorial_content_finish">Quay lại với Shizuku và khởi động Shizuku.</string>
118-    <string name="notification_adb_pairing_searching_for_service_title">Đang tìm kiếm dịch vụ ghép nối</string>
119-    <string name="notification_adb_pairing_service_found_title">Đã tìm thấy dịch vụ ghép nối</string>

manager/src/main/res/values-ar/strings.xml
77-    <string name="adb_pairing_tutorial_content_left_is_clickable">يرجى ملاحظة أن الجزء الأيسر من خيار \"التصحيح اللاسلكي\" قابل للنقر عليه ، وسيؤدي النقر عليه إلى فتح صفحة جديدة. تفعيل \"التصحيح اللاسلكي\" من المفتاح الأيمن قد يكون غير صحيح.</string>
78-    <string name="adb_pairing_tutorial_content_miui_2">بخلاف ذلك ، قد لا تتمكن من إدخال رمز الاقتران من الإشعار.</string>
79-    <string name="adb_pairing_tutorial_content_miui">قد يحتاج مستخدمو MIUI إلى تبديل نمط الإعلام إلى \"Android\" من \"Notification\" - \"Notification Shade\" في إعدادات النظام.</string>
80-    <string name="adb_pairing_tutorial_content_notification_blocked">تحتاج عملية الاقتران إلى التفاعل مع إشعار من Shizuku. يرجى السماح لشيزوكو بنشر الإخطارات.</string>
81:    <string name="adb_pairing_tutorial_content_enter_pairing_code">أدخل الرمز في إشعار Shizuku المرسل لإكمال الاقتران.</string>
82-    <string name="adb_pairing_tutorial_content_steps">أدخل \"خيارات المطور\" - \"التصحيح اللاسلكي\". انقر على \"إقران الجهاز برمز الإقران\" ، وسترى رمزًا مكونًا من ستة أرقام.</string>
83-    <string name="adb_pairing_tutorial_content_notification">سيساعدك إشعار من Shizuku على إكمال الاقتران.</string>
84-    <string name="adb_pairing_tutorial_title">قم بإقران Shizuku بجهازك</string>
85-    <string name="notification_settings">إعداد الإشعارات</string>
--
94-\nبعد بدء عملية الاقتران ، ستتمكن من إدخال رمز الاقتران.</string>
95-    <string name="dialog_wireless_adb_not_enabled">التصحيح اللاسلكي غير ممكّن.
96-\nملاحظة ، قبل Android 11 ، لتمكين التصحيح اللاسلكي ، يجب أن يكون الاتصال بالكمبيوتر أمرًا ضروريًا.</string>
97-    <string name="cannot_connect_port">لا يمكن الاتصال بخدمة تصحيح الأخطاء اللاسلكية.</string>
98:    <string name="paring_code_is_wrong">رمز الاقتران خاطئ.</string>
99:    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
100-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">يرجى محاولة تعطيل \"التصحيح اللاسلكي\" وتمكينه إذا استمر في البحث.</string>
101-    <string name="dialog_stop_message">سيتم إيقاف خدمة Shizuku.</string>
102-    <string name="action_stop">إيقاف Shizuku</string>
103-    <string name="notification_service_starting">بدأت خدمة Shizuku…</string>
--
126-    <string name="settings_translation_contributors">المساهمون في الترجمة</string>
127-    <string name="settings_translation">شارك في الترجمة</string>
128-    <string name="about_view_source_code">عرض التعليمات البرمجية المصدر في %s</string>
129-    <string name="notification_channel_adb_pairing">اقتران التصحيح/العلاج اللاسلكي</string>
130:    <string name="notification_adb_pairing_input_paring_code">أدخل رمز الاقتران</string>
131-    <string name="notification_adb_pairing_stop_searching">توقف عن البحث</string>
132-    <string name="notification_adb_pairing_working_title">الاقتران قيد التقدم</string>
133-    <string name="notification_adb_pairing_failed_title">فشل الاقتران</string>
134-    <string name="notification_adb_pairing_retry">أعد المحاولة</string>

manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
298-                <TextView
299-                    style="@style/TerminalTutorialText"
300-                    android:layout_width="match_parent"
301-                    android:layout_height="wrap_content"
302:                    android:text="@string/adb_pairing_tutorial_content_enter_pairing_code" />
303-
304-            </LinearLayout>
305-
306-        </LinearLayout>

manager/src/main/res/values-cs/strings.xml
70-    <string name="dialog_adb_port">Port</string>
71-    <string name="dialog_adb_discovery_message">Povolte „Bezdrátové ladění“ v „Možnosti pro vývojáře“. „Bezdrátové ladění“ je při změně sítě automaticky deaktivováno.
72-\n
73-\nNezapínejte „Možnosti pro vývojáře“ nebo „Ladění USB“, jinak bude Shizuku zastaven.</string>
74:    <string name="paring_code_is_wrong">Chybný kód pro párování.</string>
75:    <string name="dialog_adb_pairing_paring_code">Kód pro párování</string>
76-    <string name="dialog_adb_pairing_discovery">Hledání zařízení pro párování</string>
77-    <string name="dialog_adb_pairing_title">Párovat se zařízením</string>
78-    <string name="adb_pairing">Párování</string>
79-    <string name="dialog_adb_invalid_port">Port je číslo od 1 do 65535.</string>
--
92-    <string name="home_terminal_title">Použít Shizuku v terminálových aplikacích</string>
93-    <string name="home_terminal_description">Spouštějte příkazy přes Shizuku v terminálových aplikacích které máte rádi</string>
94-    <string name="adb_pairing_tutorial_title">Spárovat Shizuku s vaším zařízením</string>
95-    <string name="adb_pairing_tutorial_content_steps">Otevřete \"Vývojářská Nastavení\" - \"Bezdrátové ladění\". Klikněte na \"Spárovat zařízení s párovacím kódem\", uvidíte šesti-místný kód.</string>
96:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Zadejte ten kód do oznámení aby jste dokončili párování.</string>
97-    <string name="adb_pairing_tutorial_content_miui_2">Jinak, možná nebudete moct zadat párovací kód do oznámení.</string>
98-    <string name="home_wireless_adb_description_pre_11">Před Androidem 11, připojení k počítači je vyžadováno k povolení Bezdrátového Ladění.</string>
99-    <string name="home_wireless_adb_view_guide_button">Návod krok-za-krokem</string>
100-    <string name="notification_settings">Nastavení oznámení</string>
--
105-    <string name="terminal_tutorial_2_description">Jako příklad, pokud chcete použít Shizuku v %1$su, musíte změnit %2$s na %3$s (%4$s je jméno balíčku %1$su).</string>
106-    <string name="terminal_tutorial_3">Nakonec, přesuňte ty soubory někam kde k nim vaše terminálová aplikace může přistupovat a budete moci používat %1$s aby jste pouštěli příkazy přes Shizuku.</string>
107-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Prosím zkuste zakázat a znovu povolit \"Bezdrátové ladění\" pokud nepřestává hledat.</string>
108-    <string name="notification_channel_adb_pairing">Párování bezdrátového ladění</string>
109:    <string name="notification_adb_pairing_input_paring_code">Vložte párovací kód</string>
110-    <string name="notification_adb_pairing_service_found_title">Párovací služba nalezena</string>
111-    <string name="notification_adb_pairing_working_title">Párování probíhá</string>
112-    <string name="notification_adb_pairing_stop_searching">Přestaňte hledat</string>
113-    <string name="notification_adb_pairing_succeed_title">Párování bylo úspěšné</string>

manager/src/main/res/values-uk/strings.xml
45-    <string name="grant_dialog_button_deny">Заборонити</string>
46-    <string name="permission_warning_template">Дозволити додатку <b>%1$s</b> таке: %2$s\?</string>
47-    <string name="home_wireless_adb_title">Запуск за допомогою налагоджування через Wi-Fi</string>
48-    <string name="adb_pairing_tutorial_content_notification">Повідомлення від Shizuku допоможе вам закінчити парування.</string>
49:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введіть код в повідомленні щоб завершити парування.</string>
50-    <string name="adb_pairing_tutorial_title">Парувати Shizuku з вашим пристроєм</string>
51-    <string name="notification_settings">Налаштування повідомлень</string>
52-    <string name="adb_pairing_tutorial_content_notification_blocked">Процес парування потребує, щоб ви взаємодіяли із сповіщенням від Shizuku. Будь ласка, дозвольте Shizuku публікувати сповіщення.</string>
53-    <string name="home_wireless_adb_description">Починаючи з Android 11 та вище, ви можете ввімкнути налагодження через WiFi та запустити Shizuku прямо з вашого пристрою, не під\'єднуючись до комп\'ютеру.&lt;p&gt;Будь ласка, спочатку перегляньте інструкцію.</string>
--
60-    <string name="dialog_adb_invalid_port">Порт – це ціле число від 1 до 65535.</string>
61-    <string name="adb_pairing">Парування</string>
62-    <string name="dialog_adb_pairing_title">Спарувати з пристроєм</string>
63-    <string name="dialog_adb_pairing_discovery">Пошук сервісу парування</string>
64:    <string name="dialog_adb_pairing_paring_code">Код парування</string>
65:    <string name="paring_code_is_wrong">Код парування неправильний.</string>
66-    <string name="cannot_connect_port">Неможливо під\'\'єднатися до сервісу бездротового налагодження.</string>
67-    <string name="dialog_wireless_adb_not_enabled">Налагодження через Wi-Fi не ввімкнено.
68-\nЗверніть увагу, до Android 11, щоб увімкнути налагодження через Wi-Fi, під\'\'єднання до ПК обов\'\'язкове.</string>
69-    <string name="dialog_adb_pairing_message">Будь ласка, почніть парування, виконавши такі кроки: \"Параметри розробника\" - \"Налагодження через Wi-Fi\" - \"Підключати пристрій за допомогою коду підключення\".
--
106-    <string name="dialog_requesting_legacy_title">%1$s просить стару версію Shizuku</string>
107-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; має підтримку нової версії Shizuku, але просить стару версію Shizuku. Це може трапитися тому, що Shizuku не запущено, будь ласка, перевірте у програмі Shizuku.&lt;p&gt;Підтримка старої версії Shizuku завершилася у березні 2019 року.</string>
108-    <string name="settings_use_system_color">Використовувати системний колір</string>
109-    <string name="notification_channel_adb_pairing">Парування для налагодження по Wi-Fi</string>
110:    <string name="notification_adb_pairing_input_paring_code">Уведіть код парування</string>
111-    <string name="notification_adb_pairing_searching_for_service_title">Пошук пристрою для парування</string>
112-    <string name="notification_adb_pairing_service_found_title">Сервіс парування знайдено</string>
113-    <string name="notification_adb_pairing_stop_searching">Зупинити пошук</string>
114-    <string name="notification_adb_pairing_working_title">Виконується створення пари</string>

manager/src/main/res/values-tr/strings.xml
2-<resources>
3-    <string name="dialog_wireless_adb_not_enabled">Kablosuz hata ayıklama etkin değil.
4-\nNot, Android 11’den önce kablosuz hata ayıklamayı etkinleştirmek için bilgisayar bağlantısının şart olduğunu unutmayın.</string>
5-    <string name="cannot_connect_port">Kablosuz hata ayıklama hizmeti bağlanamıyor.</string>
6:    <string name="paring_code_is_wrong">Eşleme kodu yanlış.</string>
7:    <string name="dialog_adb_pairing_paring_code">Eşleşme kodu</string>
8-    <string name="dialog_adb_pairing_discovery">Eşleştirme servisi aranıyor</string>
9-    <string name="dialog_adb_pairing_title">Cihazla eşleş</string>
10-    <string name="adb_pairing">Eşleştiriliyor</string>
11-    <string name="dialog_adb_invalid_port">Port 1 ile 65535 arasında değişen bir tamsayıdır.</string>
--
99-\nDışa aktarma işlevi SAF’yi (Depolama Erişim Çerçevesi) kullanır. MIUI’ın SAF işlevlerini bozduğu bildirildi. MIUI kullanıyorsanız, dosyayı Shizuku’nun apk’sinden çıkarmanız veya GitHub’dan indirmeniz gerekebilir.</string>
100-    <string name="terminal_export_files">Dosyaları dışa aktar</string>
101-    <string name="adb_pairing_tutorial_content_notification">Shizuku’dan bir bildirim eşleştirmeyi tamamlamanıza yardım edecek.</string>
102-    <string name="adb_pairing_tutorial_content_steps">\"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" girin. \"Cihazı eşleştirme kodu ile eşleştir\"e dokunun, altı haneli bir kod göreceksiniz.</string>
103:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Eşleştirmeyi tamamlamak için kodu bildirime girin.</string>
104-    <string name="rish_description">%1$s ile herhangi bir terminal uygulamasında Shizuku\'nun shell run\'larına bağlanabilir ve bunlarla etkileşim kurabilirsiniz. &lt;p&gt;%1$s ayrıntılı kullanımı hakkında, belgeyi görüntülemek için dokunun.</string>
105-    <string name="adb_pairing_tutorial_title">Shizuku’yu cihazınızla eşleştirin</string>
106-    <string name="home_root_description_sui">Magisk kullanıyorsanız, %1$s’yi deneyebilirsiniz. Kök kullanıcıları için sonunda Shizuku’nun yerini alacak. %2$s’yi kullanmak için mevcut uygulamaların biraz değişmesi gerektiğini unutmayın.</string>
107-    <string name="notification_settings">Bildirim seçenekleri</string>
--
112-    <string name="home_wireless_adb_description_pre_11">Android 11 ve önceki sürümlerde, Kablosuz hata ayıklama’yı aktif etmek için bir bilgisayara bağlanmak gereklidir.</string>
113-    <string name="home_wireless_adb_view_guide_button">Adım adım kılavuz</string>
114-    <string name="adb_pairing_tutorial_content_finish">Shizuku\'ya geri dönün ve Shizuku\'yu başlatın.</string>
115-    <string name="notification_channel_adb_pairing">Kablosuz hata ayıklama eşleştirmesi</string>
116:    <string name="notification_adb_pairing_input_paring_code">Eşleştirme kodunu girin</string>
117-    <string name="notification_adb_pairing_searching_for_service_title">Eşleştirme hizmeti aranıyor</string>
118-    <string name="notification_adb_pairing_service_found_title">Eşleştirme hizmeti bulundu</string>
119-    <string name="notification_adb_pairing_stop_searching">Aramayı durdur</string>
120-    <string name="notification_adb_pairing_working_title">Eşleştirme devam ediyor</string>

manager/src/main/res/values-es/strings.xml
38-    <string name="home_terminal_description">Ejecute comandos atravez de Shizuku en las aplicaciones de terminal que mas le gusten</string>
39-    <string name="home_adb_is_limited_title">Necesitas dar un paso más</string>
40-    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
41-    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
42:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
43:    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
44-    <string name="cannot_connect_port">No se pudo conectar al servicio de depuración inalámbrica.</string>
45-    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
46-    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
47-    <string name="adb_error_key_store">No fue posible generar la clave de la depuración inalámbrica.
--
50-    <string name="development_settings">Opciones para desarrolladores</string>
51-    <string name="notification_settings">Opciones de notificación</string>
52-    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
53-    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
55-    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
56-    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
57-    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
58-    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
--
104-    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
105-    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
106-    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
107-    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
108:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
109-    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
110-    <string name="notification_working">En proceso…</string>
111-    <string name="notification_service_start_no_root">Fallo al pedir permisos root.</string>
112-    <string name="notification_service_start_failed">El inicio del servicio Shizuku a fallado.</string>

manager/src/main/res/values-hy/strings.xml
55-\nԶուգվելու պրոցեսի սկսվելուց հետո դուք կկարողանաք ներմուծել զուգվելու կոդը։</string>
56-    <string name="dialog_wireless_adb_not_enabled">Անլար կարգաբերումը միացված չէ։
57-\nAndroid 11-ից առաջ անլար կարգաբերման համար անհրաժեշտ է համակարգչային կապ։</string>
58-    <string name="cannot_connect_port">Հնարավոր չէ կպնել անլար կարգաբերման ծառայությանը։</string>
59:    <string name="paring_code_is_wrong">Զուգելու կոդը սխալ է։</string>
60-    <string name="dialog_adb_pairing_title">Զուգել սարքի հետ</string>
61-    <string name="dialog_adb_pairing_discovery">Որոնվում է զուգելու ծառայությունը</string>
62:    <string name="dialog_adb_pairing_paring_code">Զուգելու կոդ</string>
63-    <string name="adb_pairing">Զուգավորում</string>
64-    <string name="dialog_adb_invalid_port">Պոռտը թիվ է 1-ի և 65535-ի միջև։</string>
65-    <string name="dialog_adb_port">Պոռտ</string>
66-    <string name="dialog_adb_discovery_message">Խնդրում ենք միացնել «Անլար կարգաբերում»-ը «Ծրագրավորողի կարգավորումներ»-ի մեջ։ «Անլար կարգաբերում»-ը ավտոմատացված ձևով անջատվում է ցանցի փոփոխման ժամանակ։

manager/src/main/res/values-it/strings.xml
20-    <string name="dialog_adb_port">Porta</string>
21-    <string name="adb_pairing">Accoppiamento</string>
22-    <string name="dialog_adb_pairing_title">Accoppia con il dispositivo</string>
23-    <string name="dialog_adb_pairing_discovery">Ricerca del servizio di accoppiamento</string>
24:    <string name="dialog_adb_pairing_paring_code">Codice di accoppiamento</string>
25:    <string name="paring_code_is_wrong">Il codice di accoppiamento è sbagliato.</string>
26-    <string name="cannot_connect_port">Impossibile connettersi al servizio di debug wireless.</string>
27-    <string name="adb_pairing_requires_multi_window">Entra prima nella modalità schermo diviso (multi-finestra).</string>
28-    <string name="adb_pairing_requires_multi_window_reason">Il sistema richiede che la finestra di dialogo di accoppiamento sia sempre visibile, l\'utilizzo della modalità schermo diviso è l\'unico modo per rendere visibili contemporaneamente l\'app e la finestra di dialogo di sistema.</string>
29-    <string name="adb_error_key_store">Impossibile generare la chiave per il debug wireless.
--
32-    <string name="development_settings">Modalitá sviluppatore</string>
33-    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
34-    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
35-    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
37-    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
38-    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
39-    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
40-    <string name="home_root_title">Avvia (per dispositivi rootati)</string>
--
116-    <string name="permission_description">Consenti all\'app di usare Shizuku.</string>
117-    <string name="grant_dialog_button_deny">Nega</string>
118-    <string name="starter">Accensione</string>
119-    <string name="notification_channel_adb_pairing">Accoppiamento debug wireless</string>
120:    <string name="notification_adb_pairing_input_paring_code">Inserire codice di associazione</string>
121-    <string name="notification_adb_pairing_service_found_title">Servizio di accoppiamento trovato</string>
122-    <string name="notification_adb_pairing_stop_searching">Interrompi la ricerca</string>
123-    <string name="notification_adb_pairing_working_title">Accoppiamento in corso</string>
124-    <string name="notification_adb_pairing_succeed_title">Accoppiato con successo</string>

manager/src/main/res/layout/adb_pair_dialog.xml
48-
49-        </LinearLayout>
50-
51-        <com.google.android.material.textfield.TextInputLayout
52:            android:id="@+id/pairing_code"
53-            style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
54-            android:layout_width="match_parent"
55-            android:layout_height="wrap_content"
56:            android:hint="@string/dialog_adb_pairing_paring_code"
57-            android:visibility="gone"
58-            tools:visibility="visible">
59-
60-            <com.google.android.material.textfield.TextInputEditText

manager/src/main/res/values-sr/strings.xml
20-    <string name="home_status_service_not_running">%1$s se ne izvršava</string>
21-    <string name="home_status_service_is_running">%1$s se izvršava</string>
22-    <string name="dialog_adb_pairing_title">Upari sa uređajem</string>
23-    <string name="dialog_adb_pairing_discovery">Traženje uređaja za uparivanje</string>
24:    <string name="dialog_adb_pairing_paring_code">Kód za uparivanje</string>
25:    <string name="paring_code_is_wrong">Kód za uparivanje je pogrešan.</string>
26-    <string name="cannot_connect_port">Nemoguće je povezivanje sa uslugom bežičnog otklanjanje grešaka.</string>
27-    <string name="dialog_wireless_adb_not_enabled">Bežično otklanjanje grešaka nije omogućeno.
28-\nPrimedba: Pre Android-a 11, omogućavanje bežičnog otklanjanja grešaka bilo je uslovljeno postojanjem konekcije sa računarom.</string>
29-    <string name="dialog_adb_pairing_message">"Molim Vas, započnite proces uparivanja prateći sledeće korake: \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\" - \"Uparivanje  uređaja pomoću kóda za uparivanje\".

manager/src/main/res/values-ja/strings.xml
45-    <string name="dialog_adb_pairing_message">以下の手順でペアリングを開始してください。「開発者向けオプション」＞「ワイヤレスデバッグ」＞「ペア設定コードによるデバイスのペアの設定」を選択します。
46-\n
47-\nペアリング処理が開始されると、ペアリングコードの入力が可能になります。</string>
48-    <string name="dialog_adb_pairing_discovery">ペアリングサービスの検索</string>
49:    <string name="dialog_adb_pairing_paring_code">ペアリングコード</string>
50:    <string name="paring_code_is_wrong">ペアリングコードが間違っています。</string>
51-    <string name="cannot_connect_port">ワイヤレスデバッグサービスに接続することができません。</string>
52-    <string name="dialog_adb_port">ポート</string>
53-    <string name="dialog_adb_invalid_port">ポートは1から65535までの整数です。</string>
54-    <string name="adb_pairing">ペアリング</string>
--
106-    <string name="notification_adb_pairing_working_title">ペアリング中</string>
107-    <string name="notification_adb_pairing_succeed_title">ペアリングしました</string>
108-    <string name="adb_pairing_tutorial_content_steps">「開発者向けオプション」&gt;「ワイヤレスデバック」を選択し、「ペア設定コードによるデバイスのペア設定」をタップすると、6桁のコードが表示されます。</string>
109-    <string name="adb_pairing_tutorial_content_notification">Shizukuからの通知でペアリングが完了します。</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">通知にコードを入力してペアリングします。</string>
111-    <string name="adb_pairing_tutorial_content_miui">MIUIユーザーはシステムの設定から「通知」→「通知のシェード」から通知スタイルを「Android」に変更する必要がある場合があります。</string>
112-    <string name="notification_channel_adb_pairing">ワイヤレスデバックペアリング</string>
113:    <string name="notification_adb_pairing_input_paring_code">ペアリングコードを入力</string>
114-    <string name="notification_adb_pairing_searching_for_service_title">ペアリングサービスを探しています</string>
115-    <string name="notification_adb_pairing_stop_searching">探すことを停止しています</string>
116-    <string name="notification_adb_pairing_succeed_text">Shizukuサービスをスタートさせられます。</string>
117-    <string name="notification_adb_pairing_failed_title">ペアリングに失敗しました</string>

manager/src/main/res/values-ca/strings.xml
4-\n
5-\nTingueu en compte que no desactiveu les \"Opcions de desenvolupador\" ni la \"depuració USB\", o Shizuku s\'aturarà.</string>
6-    <string name="home_wireless_adb_description_pre_11">Abans d\'Android 11, cal connectar-se a un ordinador per habilitar la depuració sense fil.</string>
7-    <string name="dialog_requesting_legacy_button_open_shizuku">Obre Shizuku</string>
8:    <string name="paring_code_is_wrong">El codi de vinculació és incorrecte.</string>
9:    <string name="dialog_adb_pairing_paring_code">Codi d\'aparellament</string>
10-    <string name="dialog_adb_pairing_discovery">S\'està buscant el servei d\'aparellament</string>
11-    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
12-    <string name="adb_pairing">Maridatge</string>
13-    <string name="dialog_adb_invalid_port">El port és un nombre enter que va de l\'1 al 65535.</string>

===== CONFIGURACIÓN DE ACCESIBILIDAD Y SERVICIOS =====
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java
26-
27-    @Override
28-    public void onReceive(Context context, Intent intent) {
29-        if (intent == null
30:                || !Intent.ACTION_BOOT_COMPLETED.equals(intent.getAction())) {
31-            return;
32-        }
33-
34-        UserManager userManager =

ext/app/src/main/AndroidManifest.xml
1-<manifest xmlns:android="http://schemas.android.com/apk/res/android">
2-
3:    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
4-
5-    <application>
6-        <receiver
7-            android:name="dev.dspaula.ext.app.AutostartBootReceiver"
8-            android:directBootAware="false"
9-            android:enabled="false"
10-            android:exported="false">
11-            <intent-filter>
12:                <action android:name="android.intent.action.BOOT_COMPLETED" />
13-            </intent-filter>
14-        </receiver>
15-    </application>
16-

ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java
46-        Shadows.shadowOf(userManager).setUserUnlocked(true);
47-
48-        newReceiver().onReceive(
49-                context,
50:                new Intent(Intent.ACTION_BOOT_COMPLETED)
51-        );
52-
53-        assertEquals(1, calls);
54-        assertTrue(receivedUnlocked);
--
59-        Shadows.shadowOf(userManager).setUserUnlocked(false);
60-
61-        newReceiver().onReceive(
62-                context,
63:                new Intent(Intent.ACTION_BOOT_COMPLETED)
64-        );
65-
66-        assertEquals(1, calls);
67-        assertFalse(receivedUnlocked);

manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
15-/**
16- * Opens the details of the paired device named "shizuku".
17- * The user completes the Forget action manually.
18- */
19:class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
20-
21-    private val handler = Handler(Looper.getMainLooper())
22-    private var lastHandledRequestId = 0L
23-
--
146-            ) ?: return false
147-
148-            val expected = ComponentName(
149-                context,
150:                WirelessAdbUnpairAccessibilityService::class.java
151-            ).flattenToString()
152-
153-            return enabled.split(':').any {
154-                it.equals(expected, ignoreCase = true)

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
26-
27-class BootCompleteReceiver : BroadcastReceiver() {
28-
29-    override fun onReceive(context: Context, intent: Intent) {
30:        if (Intent.ACTION_LOCKED_BOOT_COMPLETED != intent.action
31:            && Intent.ACTION_BOOT_COMPLETED != intent.action) {
32-            return
33-        }
34-
35-        if (UserHandleCompat.myUserId() > 0 || Shizuku.pingBinder()) return

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
1-package moe.shizuku.manager.home
2-
3:import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService
4-
5-import android.content.Context
6-import android.content.ComponentName
7-import rikka.shizuku.Shizuku
--
69-            binding.button2.setOnClickListener { v: View ->
70-                if (data?.running == true) {
71-                    val context = v.context
72-
73:                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
74-                        runCatching {
75-                            context.startActivity(
76-                                Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
77-                                    flags = Intent.FLAG_ACTIVITY_NEW_TASK
--
92-                        return@setOnClickListener
93-                    }
94-
95-                    val navigationRequest =
96:                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)
97-
98-                    val tileIntent = Intent(
99-                        "android.service.quicksettings.action.QS_TILE_PREFERENCES"
100-                    ).apply {
--
129-                        context.startActivity(tileIntent)
130-                    }.recoverCatching {
131-                        context.startActivity(fallbackIntent)
132-                    }.onFailure { error ->
133:                        WirelessAdbUnpairAccessibilityService.cancelNavigation(
134-                            context, navigationRequest
135-                        )
136-                        android.util.Log.e(
137-                            "ShizukuWirelessAdb",

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java
8- * <p>This policy belongs to Autostart. It does not execute ADB operations,
9- * launch the server or observe Binder state. The feature delegates the actual
10- * start sequence to the shared ShizukuStartOperation contract.</p>
11- *
12: * <p>Autostart is evaluated only after BOOT_COMPLETED and user unlock.
13- * A manual stop suppresses automatic starts across subsequent reboots.
14- * Explicitly enabling Autostart again must clear the manual-stop marker.</p>
15- *
16- * <p>Retry scheduling is bounded: one initial attempt followed by at most
--
38-
39-    /**
40-     * Determines whether the boot receiver may enqueue the unique start work.
41-     *
42:     * @param bootCompleted whether BOOT_COMPLETED has been received
43-     * @param userUnlocked whether the user's credential-protected storage is
44-     *                     available
45-     * @param enabled whether Autostart is enabled in user preferences
46-     * @param manualStopAtMillis persisted manual-stop timestamp; zero means

manager/src/main/AndroidManifest.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<manifest xmlns:android="http://schemas.android.com/apk/res/android"
3-    xmlns:tools="http://schemas.android.com/tools">
4-
5:    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
6-    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
7-    <uses-permission android:name="android.permission.INTERNET" />
8-    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
9-    <uses-permission
--
171-            android:exported="true"
172-            android:multiprocess="false"
173-            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
174-            <service
175:            android:name=".adb.WirelessAdbUnpairAccessibilityService"
176:            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
177-            android:exported="true"
178-            android:label="@string/wireless_adb_accessibility_label">
179-            <intent-filter>
180-                <action android:name="android.accessibilityservice.AccessibilityService" />

manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml
1-<?xml version="1.0" encoding="utf-8"?>
2:<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
3-    android:description="@string/wireless_adb_accessibility_description"
4-    android:packageNames="com.android.settings"
5-    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
6-    android:accessibilityFeedbackType="feedbackGeneric"
    ~/An/Shizuku_Molules    ext-experimental !27 ?13     
