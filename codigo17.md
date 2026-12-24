❯ 
❯ cd /home/Fernando/Android/Shizuku_Molules || exit 1

for f in \
  manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt \
  manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt \
  manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml \
  manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt \
  manager/build.gradle \
  ext/runtime/build.gradle \
  ext/app/build.gradle \
  ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java \
  ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
do
  if [[ -f "$f" ]]; then
    printf '\n========== %s ==========\n' "$f"
    cat "$f"
  else
    printf '\n========== NO EXISTE: %s ==========\n' "$f"
  fi
done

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

========== manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml ==========
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/wireless_adb_accessibility_description"
    android:packageNames="com.android.settings"
    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:notificationTimeout="100"
    android:canRetrieveWindowContent="true"
    android:canPerformGestures="true" />

========== manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt ==========
package moe.shizuku.manager
import dev.dspaula.ext.app.ExtAppComposition
import moe.shizuku.manager.adb.ManagerAdbIdentity
import androidx.work.Configuration

import android.app.Application
import android.content.Context
import android.os.Build
import androidx.appcompat.app.AppCompatDelegate
import com.topjohnwu.superuser.Shell
import moe.shizuku.manager.ktx.logd
import org.lsposed.hiddenapibypass.HiddenApiBypass
import rikka.core.util.BuildUtils.atLeast30
import rikka.material.app.LocaleDelegate

lateinit var application: ShizukuApplication

class ShizukuApplication : Application(), Configuration.Provider {

    override val workManagerConfiguration: Configuration
        get() = ExtAppComposition.createWorkManagerConfiguration(this)


    companion object {

        init {
            logd("ShizukuApplication", "init")

            Shell.setDefaultBuilder(Shell.Builder.create().setFlags(Shell.FLAG_REDIRECT_STDERR))
            if (Build.VERSION.SDK_INT >= 28) {
                HiddenApiBypass.setHiddenApiExemptions("")
            }
            if (atLeast30) {
                System.loadLibrary("adb")
            }
        }
    }

    private fun init(context: Context?) {
        ShizukuSettings.initialize(context)
        LocaleDelegate.defaultLocale = ShizukuSettings.getLocale()
        AppCompatDelegate.setDefaultNightMode(ShizukuSettings.getNightMode())
    }

    override fun onCreate() {
        super.onCreate()
        application = this
        init(this)
        ExtAppComposition.getInstance(this).initialize(ManagerAdbIdentity.key)
    }

}

========== manager/build.gradle ==========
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

========== ext/runtime/build.gradle ==========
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

========== ext/app/build.gradle ==========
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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java ==========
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

    private static boolean isCertificateUnknown(Throwable throwable) {
        for (Throwable current = throwable;
             current != null;
             current = current.getCause()) {

            String message = current.getMessage();
            if (message == null) continue;

            String normalized = message.toUpperCase(Locale.ROOT);
            if (normalized.contains("CERTIFICATE_UNKNOWN")
                    || normalized.contains("SSLV3_ALERT")) {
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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java ==========
package dev.dspaula.ext.runtime.start;

import android.os.CancellationSignal;
import android.os.SystemClock;

import androidx.annotation.NonNull;

import java.util.List;
import java.util.Objects;

import dev.dspaula.ext.core.result.OperationError;
import dev.dspaula.ext.core.start.StartResult;
import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;

/** Coordinates transport selection, ADB authentication, server launch and Binder confirmation. */
public final class NetworkShizukuStartOperation implements ShizukuStartOperation {

    private static final int TCP_PROBE_TIMEOUT_MILLIS = 2_000;
    private static final long BINDER_TIMEOUT_MILLIS = 15_000;
    private static final long BINDER_POLL_INTERVAL_MILLIS = 50;

    private final ShizukuClient shizukuClient;
    private final NetworkTransportSelector transportSelector;
    private final AdbTransportAuthenticator authenticator;
    private final AdbServerLauncher serverLauncher;
    private final String tcpHost;
    private final WirelessDebuggingPreparer wirelessDebuggingPreparer;

    public NetworkShizukuStartOperation(
            @NonNull ShizukuClient shizukuClient,
            @NonNull NetworkTransportSelector transportSelector,
            @NonNull AdbTransportAuthenticator authenticator,
            @NonNull AdbServerLauncher serverLauncher,
            @NonNull String tcpHost) {
        this(shizukuClient, transportSelector, authenticator, serverLauncher,
                tcpHost, cancellationSignal -> { });
    }

    public NetworkShizukuStartOperation(
            @NonNull ShizukuClient shizukuClient,
            @NonNull NetworkTransportSelector transportSelector,
            @NonNull AdbTransportAuthenticator authenticator,
            @NonNull AdbServerLauncher serverLauncher,
            @NonNull String tcpHost,
            @NonNull WirelessDebuggingPreparer wirelessDebuggingPreparer) {
        this.shizukuClient = Objects.requireNonNull(shizukuClient);
        this.transportSelector = Objects.requireNonNull(transportSelector);
        this.authenticator = Objects.requireNonNull(authenticator);
        this.serverLauncher = Objects.requireNonNull(serverLauncher);
        this.wirelessDebuggingPreparer = Objects.requireNonNull(wirelessDebuggingPreparer);

        if (tcpHost == null || tcpHost.trim().isEmpty()) {
            throw new IllegalArgumentException("tcpHost must not be empty");
        }
        this.tcpHost = tcpHost.trim();
    }

    @NonNull
    @Override
    public StartResult execute(@NonNull CancellationSignal cancellationSignal) {
        Objects.requireNonNull(cancellationSignal, "cancellationSignal");

        try {
            cancellationSignal.throwIfCanceled();
            shizukuClient.start();

            if (shizukuClient.isBinderAlive()) {
                return StartResult.alreadyRunning();
            }

            // Phase 1: classic TCP. No Wireless Debugging setting is touched here.
            List<NetworkTransportSelector.Candidate> tcpCandidates =
                    transportSelector.resolveTcpCandidates(
                            tcpHost, TCP_PROBE_TIMEOUT_MILLIS, cancellationSignal);

            AttemptOutcome tcpOutcome = attemptCandidates(tcpCandidates, cancellationSignal);
            if (tcpOutcome.result != null) {
                return tcpOutcome.result;
            }

            cancellationSignal.throwIfCanceled();

            // Phase 2: prepare Wireless only when the local network qualifies
            // and classic TCP did not start Shizuku.
            AdbOperationException preparationError = null;
            if (transportSelector.isWirelessDiscoveryAvailable()) {
                try {
                    wirelessDebuggingPreparer.prepare(cancellationSignal);
                } catch (AdbOperationException exception) {
                    if (cancellationSignal.isCanceled()) {
                        return StartResult.cancelled();
                    }
                    preparationError = exception;
                }
            }

            // Phase 3: Wireless TLS fallback.
            List<NetworkTransportSelector.Candidate> wirelessCandidates =
                    transportSelector.resolveWirelessCandidates(cancellationSignal);

            if (wirelessCandidates.isEmpty()) {
                if (preparationError != null) {
                    return failure(preparationError);
                }
                if (tcpOutcome.authenticationError != null) {
                    return failure(tcpOutcome.authenticationError);
                }
                return retryable(
                        "NO_ADB_ENDPOINT",
                        "No eligible ADB transport endpoint was discovered.");
            }

            AttemptOutcome wirelessOutcome =
                    attemptCandidates(wirelessCandidates, cancellationSignal);
            if (wirelessOutcome.result != null) {
                return wirelessOutcome.result;
            }

            if (wirelessOutcome.authenticationError != null) {
                return failure(wirelessOutcome.authenticationError);
            }
            if (preparationError != null) {
                return failure(preparationError);
            }
            if (tcpOutcome.authenticationError != null) {
                return failure(tcpOutcome.authenticationError);
            }

            return retryable(
                    "ADB_AUTHENTICATION_FAILED",
                    "No ADB transport could be authenticated.");

        } catch (InterruptedException exception) {
            Thread.currentThread().interrupt();
            return StartResult.cancelled();
        } catch (android.os.OperationCanceledException exception) {
            return StartResult.cancelled();
        } catch (RuntimeException exception) {
            if (cancellationSignal.isCanceled()) {
                return StartResult.cancelled();
            }
            return StartResult.retryableFailure(new OperationError(
                    "START_OPERATION_ERROR",
                    "The Shizuku start operation failed unexpectedly.",
                    exception));
        }
    }

    private AttemptOutcome attemptCandidates(
            List<NetworkTransportSelector.Candidate> candidates,
            CancellationSignal cancellationSignal) throws InterruptedException {
        AdbOperationException lastAuthenticationError = null;

        for (NetworkTransportSelector.Candidate candidate : candidates) {
            cancellationSignal.throwIfCanceled();

            final AuthenticatedAdbConnection connection;
            try {
                connection = Objects.requireNonNull(
                        authenticator.authenticate(candidate, cancellationSignal),
                        "Authenticator returned a null connection");
            } catch (AdbOperationException exception) {
                if (cancellationSignal.isCanceled()) {
                    return new AttemptOutcome(StartResult.cancelled(), null);
                }
                lastAuthenticationError = exception;
                continue;
            }

            try {
                cancellationSignal.throwIfCanceled();
                transportSelector.onAuthenticationSucceeded(candidate);
                serverLauncher.launch(connection, cancellationSignal);
                cancellationSignal.throwIfCanceled();

                if (awaitBinder(cancellationSignal)) {
                    return new AttemptOutcome(StartResult.started(), null);
                }
                return new AttemptOutcome(retryable(
                        "BINDER_CONFIRMATION_TIMEOUT",
                        "The server launch completed but its Binder was not confirmed."), null);
            } catch (AdbOperationException exception) {
                return new AttemptOutcome(failure(exception), null);
            } finally {
                try {
                    connection.close();
                } catch (RuntimeException ignored) {
                    // Cleanup must not replace the operation result.
                }
            }
        }

        return new AttemptOutcome(null, lastAuthenticationError);
    }

    private static final class AttemptOutcome {
        final StartResult result;
        final AdbOperationException authenticationError;

        AttemptOutcome(StartResult result, AdbOperationException authenticationError) {
            this.result = result;
            this.authenticationError = authenticationError;
        }
    }

    private boolean awaitBinder(CancellationSignal cancellationSignal)
            throws InterruptedException {
        Object binderLock = new Object();

        ShizukuClient.Listener listener = new ShizukuClient.Listener() {
            @Override
            public void onStateChanged(
                    dev.dspaula.ext.runtime.shizuku.ShizukuState state) {
                synchronized (binderLock) {
                    binderLock.notifyAll();
                }
            }

            @Override
            public void onPermissionResult(int requestCode, int grantResult) {
                // Permission results do not determine Binder availability.
            }
        };

        long deadline = SystemClock.elapsedRealtime() + BINDER_TIMEOUT_MILLIS;
        try {
            shizukuClient.addListener(listener);
            while (true) {
                cancellationSignal.throwIfCanceled();
                if (shizukuClient.isBinderAlive()) {
                    return true;
                }

                long remaining = deadline - SystemClock.elapsedRealtime();
                if (remaining <= 0) {
                    return false;
                }

                synchronized (binderLock) {
                    if (shizukuClient.isBinderAlive()) {
                        return true;
                    }
                    binderLock.wait(Math.min(remaining, BINDER_POLL_INTERVAL_MILLIS));
                }
            }
        } finally {
            shizukuClient.removeListener(listener);
        }
    }

    private static StartResult failure(AdbOperationException exception) {
        OperationError error = new OperationError(
                exception.getCode(), exception.getMessage(), exception);
        return exception.isRetryable()
                ? StartResult.retryableFailure(error)
                : StartResult.permanentFailure(error);
    }

    private static StartResult retryable(String code, String message) {
        return StartResult.retryableFailure(new OperationError(code, message));
    }
}
    ~/An/Shizuku_Molules    ext-experimental !27 ?13  
