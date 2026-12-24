❯ >....                                                                                                
  manager/build.gradle \
  ext/runtime/build.gradle \
  ext/app/build.gradle
do
  if [ -f "$f" ]; then
    printf '\n\n========== %s ==========\n' "$f"
    nl -ba "$f"
  else
    printf '\n\n========== NO EXISTE: %s ==========\n' "$f"
  fi
done

printf '\n\n===== SERVICIOS Y PRUEBAS RELACIONADOS =====\n'
rg -n 'AccessibilityService|AdbPairing|ADB_PAIRING_REQUIRED|CERTIFICATE_UNKNOWN|SSLV3_ALERT|NetworkShizukuStartOperation|ShizukuRuntimeFactory' \
  manager/src/main ext/src --glob '!**/build/**' 2>/dev/null || true

printf '\n\n===== TESTS EXISTENTES =====\n'
find ext manager/src/test manager/src/androidTest -type f \
  \( -name '*Test*' -o -name '*test*' \) -print 2>/dev/null | sort

===== ESTADO ACTUAL =====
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


========== manager/src/main/AndroidManifest.xml ==========
     1	<?xml version="1.0" encoding="utf-8"?>
     2	<manifest xmlns:android="http://schemas.android.com/apk/res/android"
     3	    xmlns:tools="http://schemas.android.com/tools">
     4	
     5	    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
     6	    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
     7	    <uses-permission android:name="android.permission.INTERNET" />
     8	    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
     9	    <uses-permission
    10	        android:name="android.permission.WRITE_SECURE_SETTINGS"
    11	        tools:ignore="ProtectedPermissions" />
    12	
    13	    <uses-feature
    14	        android:name="android.software.leanback"
    15	        android:required="false" />
    16	    <uses-feature
    17	        android:name="android.hardware.touchscreen"
    18	        android:required="false" />
    19	
    20	    <permission-group
    21	        android:name="moe.shizuku.manager.permission-group.API"
    22	        android:description="@string/permission_group_description"
    23	        android:icon="@drawable/ic_system_icon"
    24	        android:label="@string/permission_group_label" />
    25	
    26	    <permission
    27	        android:name="moe.shizuku.manager.permission.MANAGER"
    28	        android:protectionLevel="signature" />
    29	    <uses-permission android:name="moe.shizuku.manager.permission.MANAGER" />
    30	
    31	    <permission
    32	        android:name="moe.shizuku.manager.permission.API_V23"
    33	        android:description="@string/permission_description"
    34	        android:icon="@drawable/ic_system_icon"
    35	        android:label="@string/permission_label"
    36	        android:permissionGroup="moe.shizuku.manager.permission-group.API"
    37	        android:protectionLevel="dangerous" />
    38	    <uses-permission
    39	        android:name="moe.shizuku.manager.permission.API_V23"
    40	        tools:node="remove" />
    41	
    42	    <permission
    43	        android:name="${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION"
    44	        android:protectionLevel="signature"
    45	        tools:node="remove" />
    46	    <uses-permission
    47	        android:name="${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION"
    48	        tools:node="remove" />
    49	
    50	    <application
    51	        android:name=".ShizukuApplication"
    52	        android:allowBackup="true"
    53	        android:autoRevokePermissions="allowed"
    54	        android:banner="@drawable/ic_launcher"
    55	        android:dataExtractionRules="@xml/data_extraction_rules"
    56	        android:directBootAware="true"
    57	        android:enableOnBackInvokedCallback="true"
    58	        android:fullBackupContent="@xml/backup_descriptor"
    59	        android:icon="@drawable/ic_launcher"
    60	        android:label="@string/app_name"
    61	        android:localeConfig="@xml/locales_config"
    62	        android:supportsRtl="true"
    63	        android:theme="@style/AppTheme"
    64	        tools:ignore="GoogleAppIndexingWarning"
    65	        tools:remove="android:appComponentFactory"
    66	        tools:targetApi="33">
    67	        <provider
    68	            android:name="androidx.startup.InitializationProvider"
    69	            android:authorities="${applicationId}.androidx-startup"
    70	            android:exported="false"
    71	            tools:node="merge">
    72	            <meta-data
    73	                android:name="androidx.work.WorkManagerInitializer"
    74	                tools:node="remove" />
    75	        </provider>
    76	
    77	        <activity
    78	            android:name=".MainActivity"
    79	            android:banner="@mipmap/banner"
    80	            android:exported="true">
    81	            <intent-filter>
    82	                <action android:name="android.intent.action.MAIN" />
    83	
    84	                <category android:name="android.intent.category.LAUNCHER" />
    85	
    86	                <!-- 2023.08.03: Google play enforces that apps with LEANBACK_LAUNCHER Activity must be uploaded with App Bundle format, -->
    87	                <!-- and possibly additional review steps. To avoid problems, remove it temporarily. -->
    88	                <!--<category android:name="android.intent.category.LEANBACK_LAUNCHER" />-->
    89	            </intent-filter>
    90	        </activity>
    91	        <activity
    92	            android:name=".management.ApplicationManagementActivity"
    93	            android:label="@string/home_app_management_title" />
    94	        <activity
    95	            android:name=".adb.AdbPairingTutorialActivity"
    96	            android:label="@string/adb_pairing" />
    97	        <activity
    98	            android:name=".shell.ShellTutorialActivity"
    99	            android:label="@string/home_terminal_title" />
   100	        <activity
   101	            android:name=".settings.SettingsActivity"
   102	            android:exported="false"
   103	            android:label="@string/settings_title">
   104	            <intent-filter>
   105	                <action android:name="android.intent.action.APPLICATION_PREFERENCES" />
   106	            </intent-filter>
   107	        </activity>
   108	        <activity
   109	            android:name=".starter.StarterActivity"
   110	            android:label="@string/starter" />
   111	        <activity
   112	            android:name=".authorization.RequestPermissionActivity"
   113	            android:directBootAware="true"
   114	            android:excludeFromRecents="true"
   115	            android:exported="true"
   116	            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL"
   117	            android:theme="@style/GrantPermissions">
   118	            <intent-filter>
   119	                <action android:name="${applicationId}.intent.action.REQUEST_PERMISSION" />
   120	
   121	                <category android:name="android.intent.category.DEFAULT" />
   122	            </intent-filter>
   123	        </activity>
   124	        <activity
   125	            android:name=".legacy.ShellRequestHandlerActivity"
   126	            android:directBootAware="true"
   127	            android:excludeFromRecents="true"
   128	            android:exported="true"
   129	            android:theme="@style/GrantPermissions">
   130	            <intent-filter>
   131	                <action android:name="rikka.shizuku.intent.action.REQUEST_BINDER" />
   132	
   133	                <category android:name="android.intent.category.DEFAULT" />
   134	            </intent-filter>
   135	        </activity>
   136	        <activity
   137	            android:name=".legacy.LegacyIsNotSupportedActivity"
   138	            android:excludeFromRecents="true"
   139	            android:exported="true"
   140	            android:permission="moe.shizuku.manager.permission.API"
   141	            android:theme="@style/GrantPermissions">
   142	            <intent-filter>
   143	                <action android:name="${applicationId}.intent.action.REQUEST_AUTHORIZATION" />
   144	
   145	                <category android:name="android.intent.category.DEFAULT" />
   146	            </intent-filter>
   147	        </activity>
   148	
   149	        <service
   150	            android:name=".adb.AdbPairingService"
   151	            android:enabled="true"
   152	            android:exported="false"
   153	            android:foregroundServiceType="shortService" />
   154	
   155	        <receiver
   156	            android:name=".receiver.ShizukuReceiver"
   157	            android:directBootAware="true"
   158	            android:enabled="true"
   159	            android:exported="true"
   160	            tools:ignore="ExportedReceiver">
   161	            <intent-filter>
   162	                <action android:name="rikka.shizuku.intent.action.REQUEST_BINDER" />
   163	            </intent-filter>
   164	        </receiver>
   165	
   166	        <provider
   167	            android:name=".ShizukuManagerProvider"
   168	            android:authorities="${applicationId}.shizuku"
   169	            android:directBootAware="true"
   170	            android:enabled="true"
   171	            android:exported="true"
   172	            android:multiprocess="false"
   173	            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
   174	            <service
   175	            android:name=".adb.WirelessAdbUnpairAccessibilityService"
   176	            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
   177	            android:exported="true"
   178	            android:label="@string/wireless_adb_accessibility_label">
   179	            <intent-filter>
   180	                <action android:name="android.accessibilityservice.AccessibilityService" />
   181	            </intent-filter>
   182	            <meta-data
   183	                android:name="android.accessibilityservice"
   184	                android:resource="@xml/wireless_adb_unpair_accessibility" />
   185	        </service>
   186	
   187	</application>
   188	
   189	</manifest>


========== manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.annotation.SuppressLint
     4	import android.content.SharedPreferences
     5	import android.os.Build
     6	import android.security.keystore.KeyGenParameterSpec
     7	import android.security.keystore.KeyProperties
     8	import android.util.Base64
     9	import android.util.Log
    10	import androidx.annotation.RequiresApi
    11	import androidx.core.content.edit
    12	import org.bouncycastle.asn1.x500.X500Name
    13	import org.bouncycastle.asn1.x509.SubjectPublicKeyInfo
    14	import org.bouncycastle.cert.X509v3CertificateBuilder
    15	import org.bouncycastle.operator.jcajce.JcaContentSignerBuilder
    16	import rikka.core.ktx.unsafeLazy
    17	import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity
    18	import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity
    19	import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder
    20	import java.io.ByteArrayInputStream
    21	import java.math.BigInteger
    22	import java.net.Socket
    23	import java.security.*
    24	import java.security.cert.CertificateFactory
    25	import java.security.cert.X509Certificate
    26	import java.security.interfaces.RSAPrivateKey
    27	import java.security.interfaces.RSAPublicKey
    28	import java.security.spec.PKCS8EncodedKeySpec
    29	import java.security.spec.RSAKeyGenParameterSpec
    30	import java.security.spec.RSAPublicKeySpec
    31	import java.util.*
    32	import javax.crypto.Cipher
    33	import javax.crypto.KeyGenerator
    34	import javax.crypto.spec.GCMParameterSpec
    35	import javax.crypto.spec.SecretKeySpec
    36	import javax.net.ssl.SSLContext
    37	import javax.net.ssl.SSLEngine
    38	import javax.net.ssl.X509ExtendedKeyManager
    39	import javax.net.ssl.X509ExtendedTrustManager
    40	
    41	private const val TAG = "AdbKey"
    42	
    43	class AdbKey(private val adbKeyStore: AdbKeyStore, name: String) : SharedAdbIdentity, AdbTlsIdentity {
    44	
    45	    companion object {
    46	
    47	        private const val ANDROID_KEYSTORE = "AndroidKeyStore"
    48	        private const val ENCRYPTION_KEY_ALIAS = "_adbkey_encryption_key_"
    49	        private const val ENCRYPTION_MODE_KEY = "adbkey_encryption_mode"
    50	        private const val SOFTWARE_ENCRYPTION_KEY = "adbkey_software_key"
    51	        private const val MODE_KEYSTORE = "keystore"
    52	        private const val MODE_SOFTWARE = "software"
    53	        private const val TRANSFORMATION = "AES/GCM/NoPadding"
    54	
    55	        private const val IV_SIZE_IN_BYTES = 12
    56	        private const val TAG_SIZE_IN_BYTES = 16
    57	
    58	        private val PADDING = byteArrayOf(
    59	                0x00, 0x01, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    60	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    61	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    62	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    63	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    64	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    65	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    66	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    67	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    68	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    69	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    70	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    71	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    72	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    73	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    74	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    75	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, 0x00,
    76	                0x30, 0x21, 0x30, 0x09, 0x06, 0x05, 0x2b, 0x0e, 0x03, 0x02, 0x1a, 0x05, 0x00,
    77	                0x04, 0x14)
    78	    }
    79	
    80	    private val encryptionKey: Key
    81	
    82	    private val privateKey: RSAPrivateKey
    83	    private val publicKey: RSAPublicKey
    84	    private val certificate: X509Certificate
    85	
    86	    init {
    87	        this.encryptionKey = getOrCreateEncryptionKey() ?: error("Failed to generate encryption key with AndroidKeyManager.")
    88	
    89	        this.privateKey = getOrCreatePrivateKey()
    90	        this.publicKey = KeyFactory.getInstance("RSA").generatePublic(RSAPublicKeySpec(privateKey.modulus, RSAKeyGenParameterSpec.F4)) as RSAPublicKey
    91	
    92	        val signer = JcaContentSignerBuilder("SHA256withRSA").build(privateKey)
    93	        val x509Certificate = X509v3CertificateBuilder(X500Name("CN=00"),
    94	                BigInteger.ONE,
    95	                Date(0),
    96	                Date(2461449600 * 1000),
    97	                Locale.ROOT,
    98	                X500Name("CN=00"),
    99	                SubjectPublicKeyInfo.getInstance(publicKey.encoded)
   100	        ).build(signer)
   101	        this.certificate = CertificateFactory.getInstance("X.509")
   102	                .generateCertificate(ByteArrayInputStream(x509Certificate.encoded)) as X509Certificate
   103	
   104	    }
   105	
   106	    val adbPublicKey: ByteArray by unsafeLazy {
   107	        AdbPublicKeyEncoder.encode(publicKey, name)
   108	    }
   109	
   110	    private fun getOrCreateEncryptionKey(): Key {
   111	        val hasStoredIdentity = adbKeyStore.get() != null
   112	        val storedMode = adbKeyStore.getString(ENCRYPTION_MODE_KEY)
   113	
   114	        if (storedMode == MODE_KEYSTORE) {
   115	            return getAndroidKeystoreKey(createIfMissing = !hasStoredIdentity)
   116	        }
   117	        if (storedMode == MODE_SOFTWARE) {
   118	            return getSoftwareEncryptionKey(hasStoredIdentity)
   119	        }
   120	        if (storedMode != null) {
   121	            throw GeneralSecurityException("Unknown stored ADB encryption mode")
   122	        }
   123	
   124	        // Legacy Manager identities used this alias. Require the original
   125	        // key; never generate a replacement for existing ciphertext.
   126	        if (hasStoredIdentity) {
   127	            val key = getAndroidKeystoreKey(createIfMissing = false)
   128	            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
   129	            return key
   130	        }
   131	
   132	        // Only a new identity may fall back to software encryption.
   133	        val key = try {
   134	            getAndroidKeystoreKey(createIfMissing = true)
   135	        } catch (exception: Exception) {
   136	            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_SOFTWARE)
   137	            return getSoftwareEncryptionKey(hasStoredIdentity = false)
   138	        }
   139	
   140	        // Do not turn a metadata persistence failure into a software fallback.
   141	        adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
   142	        return key
   143	    }
   144	
   145	    private fun getAndroidKeystoreKey(createIfMissing: Boolean): Key {
   146	        val keyStore = KeyStore.getInstance(ANDROID_KEYSTORE)
   147	        keyStore.load(null)
   148	
   149	        val existing = keyStore.getKey(ENCRYPTION_KEY_ALIAS, null)
   150	        if (existing != null) {
   151	            if (existing !is javax.crypto.SecretKey) {
   152	                throw GeneralSecurityException("ADB encryption alias is not an AES secret key")
   153	            }
   154	            return existing
   155	        }
   156	
   157	        if (!createIfMissing) {
   158	            throw GeneralSecurityException(
   159	                "Android Keystore ADB encryption key is missing; refusing to replace the stored identity"
   160	            )
   161	        }
   162	
   163	        val parameterSpec = KeyGenParameterSpec.Builder(
   164	            ENCRYPTION_KEY_ALIAS,
   165	            KeyProperties.PURPOSE_DECRYPT or KeyProperties.PURPOSE_ENCRYPT
   166	        )
   167	            .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
   168	            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
   169	            .setKeySize(256)
   170	            .build()
   171	        val keyGenerator = KeyGenerator.getInstance(
   172	            KeyProperties.KEY_ALGORITHM_AES,
   173	            ANDROID_KEYSTORE
   174	        )
   175	        keyGenerator.init(parameterSpec)
   176	        return keyGenerator.generateKey()
   177	    }
   178	
   179	    private fun getSoftwareEncryptionKey(hasStoredIdentity: Boolean): Key {
   180	        val encoded = adbKeyStore.getString(SOFTWARE_ENCRYPTION_KEY)
   181	        if (encoded != null) {
   182	            val bytes = try {
   183	                Base64.decode(encoded, Base64.NO_WRAP)
   184	            } catch (exception: IllegalArgumentException) {
   185	                throw GeneralSecurityException("Stored software ADB encryption key is invalid", exception)
   186	            }
   187	            if (bytes.size != 32) {
   188	                bytes.fill(0)
   189	                throw GeneralSecurityException("Stored software ADB encryption key has an invalid size")
   190	            }
   191	            return try {
   192	                SecretKeySpec(bytes, "AES")
   193	            } finally {
   194	                bytes.fill(0)
   195	            }
   196	        }
   197	
   198	        if (hasStoredIdentity) {
   199	            throw GeneralSecurityException(
   200	                "Software ADB encryption key is missing; refusing to replace the stored identity"
   201	            )
   202	        }
   203	
   204	        val bytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
   205	        try {
   206	            adbKeyStore.putString(
   207	                SOFTWARE_ENCRYPTION_KEY,
   208	                Base64.encodeToString(bytes, Base64.NO_WRAP)
   209	            )
   210	            return SecretKeySpec(bytes, "AES")
   211	        } finally {
   212	            bytes.fill(0)
   213	        }
   214	    }
   215	
   216	    private fun encrypt(plaintext: ByteArray, aad: ByteArray?): ByteArray? {
   217	        if (plaintext.size > Int.MAX_VALUE - IV_SIZE_IN_BYTES - TAG_SIZE_IN_BYTES) {
   218	            return null
   219	        }
   220	        val ciphertext = ByteArray(IV_SIZE_IN_BYTES + plaintext.size + TAG_SIZE_IN_BYTES)
   221	        val cipher = Cipher.getInstance(TRANSFORMATION)
   222	        cipher.init(Cipher.ENCRYPT_MODE, encryptionKey)
   223	        cipher.updateAAD(aad)
   224	        cipher.doFinal(plaintext, 0, plaintext.size, ciphertext, IV_SIZE_IN_BYTES)
   225	        System.arraycopy(cipher.iv, 0, ciphertext, 0, IV_SIZE_IN_BYTES)
   226	        return ciphertext
   227	    }
   228	
   229	    private fun decrypt(ciphertext: ByteArray, aad: ByteArray?): ByteArray? {
   230	        if (ciphertext.size < IV_SIZE_IN_BYTES + TAG_SIZE_IN_BYTES) {
   231	            return null
   232	        }
   233	        val params = GCMParameterSpec(8 * TAG_SIZE_IN_BYTES, ciphertext, 0, IV_SIZE_IN_BYTES)
   234	        val cipher = Cipher.getInstance(TRANSFORMATION)
   235	        cipher.init(Cipher.DECRYPT_MODE, encryptionKey, params)
   236	        cipher.updateAAD(aad)
   237	        return cipher.doFinal(ciphertext, IV_SIZE_IN_BYTES, ciphertext.size - IV_SIZE_IN_BYTES)
   238	    }
   239	
   240	    private fun getOrCreatePrivateKey(): RSAPrivateKey {
   241	        var privateKey: RSAPrivateKey? = null
   242	
   243	        val aad = ByteArray(16)
   244	        "adbkey".toByteArray().copyInto(aad)
   245	
   246	        val ciphertext = adbKeyStore.get()
   247	        if (ciphertext != null) {
   248	            val plaintext = decrypt(ciphertext, aad)
   249	                ?: throw GeneralSecurityException("Stored ADB identity ciphertext is invalid")
   250	            try {
   251	                val keyFactory = KeyFactory.getInstance("RSA")
   252	                return keyFactory.generatePrivate(
   253	                    PKCS8EncodedKeySpec(plaintext)
   254	                ) as RSAPrivateKey
   255	            } catch (exception: Exception) {
   256	                throw GeneralSecurityException(
   257	                    "Stored ADB identity cannot be recovered; refusing to replace it",
   258	                    exception
   259	                )
   260	            } finally {
   261	                plaintext.fill(0)
   262	            }
   263	        }
   264	
   265	        val keyPairGenerator = KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_RSA)
   266	        keyPairGenerator.initialize(RSAKeyGenParameterSpec(2048, RSAKeyGenParameterSpec.F4))
   267	        val generated = keyPairGenerator.generateKeyPair()
   268	        val createdPrivateKey = generated.private as RSAPrivateKey
   269	        val encodedPrivateKey = createdPrivateKey.encoded
   270	        try {
   271	            val encrypted = encrypt(encodedPrivateKey, aad)
   272	                ?: throw GeneralSecurityException("Unable to encrypt the new ADB identity")
   273	            adbKeyStore.put(encrypted)
   274	        } finally {
   275	            encodedPrivateKey.fill(0)
   276	        }
   277	        return createdPrivateKey
   278	    }
   279	
   280	    override fun signToken(token: ByteArray): ByteArray = sign(token)
   281	
   282	    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey
   283	
   284	    fun sign(data: ByteArray?): ByteArray {
   285	        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
   286	        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
   287	        cipher.update(PADDING)
   288	        return cipher.doFinal(data)
   289	    }
   290	
   291	    private val keyManager
   292	        get() = object : X509ExtendedKeyManager() {
   293	            private val alias = "key"
   294	
   295	            override fun chooseClientAlias(keyTypes: Array<out String>, issuers: Array<out Principal>?, socket: Socket?): String? {
   296	                Log.d(TAG, "chooseClientAlias: keyType=${keyTypes.contentToString()}, issuers=${issuers?.contentToString()}")
   297	                for (keyType in keyTypes) {
   298	                    if (keyType == "RSA") return alias
   299	                }
   300	                return null
   301	            }
   302	
   303	            override fun getCertificateChain(alias: String?): Array<X509Certificate>? {
   304	                Log.d(TAG, "getCertificateChain: alias=$alias")
   305	                return if (alias == this.alias) arrayOf(certificate) else null
   306	            }
   307	
   308	            override fun getPrivateKey(alias: String?): PrivateKey? {
   309	                Log.d(TAG, "getPrivateKey: alias=$alias")
   310	                return if (alias == this.alias) privateKey else null
   311	            }
   312	
   313	            override fun getClientAliases(keyType: String?, issuers: Array<out Principal>?): Array<String>? {
   314	                return null
   315	            }
   316	
   317	            override fun getServerAliases(keyType: String, issuers: Array<out Principal>?): Array<String>? {
   318	                return null
   319	            }
   320	
   321	            override fun chooseServerAlias(keyType: String, issuers: Array<out Principal>?, socket: Socket?): String? {
   322	                return null
   323	            }
   324	        }
   325	
   326	
   327	    private val trustManager
   328	        get() =
   329	            @RequiresApi(Build.VERSION_CODES.R)
   330	            object : X509ExtendedTrustManager() {
   331	
   332	                @SuppressLint("TrustAllX509TrustManager")
   333	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
   334	                }
   335	
   336	                @SuppressLint("TrustAllX509TrustManager")
   337	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
   338	                }
   339	
   340	                @SuppressLint("TrustAllX509TrustManager")
   341	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?) {
   342	                }
   343	
   344	                @SuppressLint("TrustAllX509TrustManager")
   345	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
   346	                }
   347	
   348	                @SuppressLint("TrustAllX509TrustManager")
   349	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
   350	                }
   351	
   352	                @SuppressLint("TrustAllX509TrustManager")
   353	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?) {
   354	                }
   355	
   356	                override fun getAcceptedIssuers(): Array<X509Certificate> {
   357	                    return emptyArray()
   358	                }
   359	            }
   360	
   361	    @delegate:RequiresApi(Build.VERSION_CODES.R)
   362	    val sslContext: SSLContext by unsafeLazy {
   363	        val sslContext = SSLContext.getInstance("TLSv1.3")
   364	        sslContext.init(arrayOf(keyManager), arrayOf(trustManager), SecureRandom())
   365	        sslContext
   366	    }
   367	
   368	    @RequiresApi(Build.VERSION_CODES.R)
   369	    override fun getTlsContext(): SSLContext = sslContext
   370	}
   371	
   372	interface AdbKeyStore {
   373	
   374	    fun put(bytes: ByteArray)
   375	
   376	    fun get(): ByteArray?
   377	
   378	    fun getString(key: String): String?
   379	
   380	    fun putString(key: String, value: String)
   381	}
   382	
   383	class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
   384	
   385	    private val preferenceKey = "adbkey"
   386	
   387	    override fun put(bytes: ByteArray) {
   388	        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
   389	        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
   390	            throw IllegalStateException("Unable to persist encrypted ADB identity")
   391	        }
   392	    }
   393	
   394	    override fun get(): ByteArray? {
   395	        if (!preference.contains(preferenceKey)) return null
   396	        val encoded = preference.getString(preferenceKey, null)
   397	            ?: throw GeneralSecurityException("Stored ADB identity is invalid")
   398	        return Base64.decode(encoded, Base64.NO_WRAP)
   399	    }
   400	
   401	    override fun getString(key: String): String? = preference.getString(key, null)
   402	
   403	    override fun putString(key: String, value: String) {
   404	        if (!preference.edit().putString(key, value).commit()) {
   405	            throw IllegalStateException("Unable to persist ADB identity metadata")
   406	        }
   407	    }
   408	}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	@Suppress("NOTHING_TO_INLINE")
     4	inline fun adbError(message: Any): Nothing = throw AdbException(message.toString())
     5	
     6	open class AdbException : Exception {
     7	
     8	    constructor(message: String, cause: Throwable?) : super(message, cause)
     9	    constructor(message: String) : super(message)
    10	    constructor(cause: Throwable) : super(cause)
    11	    constructor()
    12	}
    13	
    14	class AdbInvalidPairingCodeException : AdbException()
    15	
    16	class AdbPairingProtocolException : AdbException()
    17	
    18	class AdbKeyException(cause: Throwable) : AdbException(cause)


========== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import moe.shizuku.manager.ShizukuSettings
     4	
     5	/**
     6	 * UI-only pairing indicator. Does not modify ADB keys or system authorization.
     7	 */
     8	object AdbPairingState {
     9	
    10	    const val KEY_PAIRED = "adb_pairing_visual_paired"
    11	
    12	    fun isPaired(): Boolean =
    13	        ShizukuSettings.getPreferences().getBoolean(KEY_PAIRED, false)
    14	
    15	    fun setPaired(paired: Boolean) {
    16	        ShizukuSettings.getPreferences()
    17	            .edit()
    18	            .putBoolean(KEY_PAIRED, paired)
    19	            .apply()
    20	    }
    21	}


========== manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import moe.shizuku.manager.ShizukuSettings
     4	
     5	/**
     6	 * Canonical Manager ADB identity.
     7	 * Uses the existing Manager preferences and Android Keystore alias.
     8	 */
     9	object ManagerAdbIdentity {
    10	    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
    11	        AdbKey(
    12	            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
    13	            "shizuku"
    14	        )
    15	    }
    16	}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.content.Context
     4	import android.net.nsd.NsdManager
     5	import android.net.nsd.NsdServiceInfo
     6	import android.os.Build
     7	import android.util.Log
     8	import androidx.annotation.RequiresApi
     9	import androidx.lifecycle.Observer
    10	import java.io.IOException
    11	import java.net.InetSocketAddress
    12	import java.net.NetworkInterface
    13	import java.net.ServerSocket
    14	
    15	@RequiresApi(Build.VERSION_CODES.R)
    16	class AdbMdns(
    17	    context: Context, private val serviceType: String,
    18	    private val observer: Observer<Int>
    19	) {
    20	
    21	    private var registered = false
    22	    private var running = false
    23	    private var serviceName: String? = null
    24	    private val listener = DiscoveryListener(this)
    25	    private val nsdManager: NsdManager = context.getSystemService(NsdManager::class.java)
    26	
    27	    fun start() {
    28	        if (running) return
    29	        running = true
    30	        if (!registered) {
    31	            nsdManager.discoverServices(serviceType, NsdManager.PROTOCOL_DNS_SD, listener)
    32	        }
    33	    }
    34	
    35	    fun stop() {
    36	        if (!running) return
    37	        running = false
    38	        if (registered) {
    39	            nsdManager.stopServiceDiscovery(listener)
    40	        }
    41	    }
    42	
    43	    private fun onDiscoveryStart() {
    44	        registered = true
    45	    }
    46	
    47	    private fun onDiscoveryStop() {
    48	        registered = false
    49	    }
    50	
    51	    private fun onServiceFound(info: NsdServiceInfo) {
    52	        nsdManager.resolveService(info, ResolveListener(this))
    53	    }
    54	
    55	    private fun onServiceLost(info: NsdServiceInfo) {
    56	        if (info.serviceName == serviceName) observer.onChanged(-1)
    57	    }
    58	
    59	    private fun onServiceResolved(resolvedService: NsdServiceInfo) {
    60	        if (running && NetworkInterface.getNetworkInterfaces()
    61	                .asSequence()
    62	                .any { networkInterface ->
    63	                    networkInterface.inetAddresses
    64	                        .asSequence()
    65	                        .any { resolvedService.host.hostAddress == it.hostAddress }
    66	                }
    67	            && isPortAvailable(resolvedService.port)
    68	        ) {
    69	            serviceName = resolvedService.serviceName
    70	            observer.onChanged(resolvedService.port)
    71	        }
    72	    }
    73	
    74	    private fun isPortAvailable(port: Int) = try {
    75	        ServerSocket().use {
    76	            it.bind(InetSocketAddress("127.0.0.1", port), 1)
    77	            false
    78	        }
    79	    } catch (e: IOException) {
    80	        true
    81	    }
    82	
    83	    internal class DiscoveryListener(private val adbMdns: AdbMdns) : NsdManager.DiscoveryListener {
    84	        override fun onDiscoveryStarted(serviceType: String) {
    85	            Log.v(TAG, "onDiscoveryStarted: $serviceType")
    86	
    87	            adbMdns.onDiscoveryStart()
    88	        }
    89	
    90	        override fun onStartDiscoveryFailed(serviceType: String, errorCode: Int) {
    91	            Log.v(TAG, "onStartDiscoveryFailed: $serviceType, $errorCode")
    92	        }
    93	
    94	        override fun onDiscoveryStopped(serviceType: String) {
    95	            Log.v(TAG, "onDiscoveryStopped: $serviceType")
    96	
    97	            adbMdns.onDiscoveryStop()
    98	        }
    99	
   100	        override fun onStopDiscoveryFailed(serviceType: String, errorCode: Int) {
   101	            Log.v(TAG, "onStopDiscoveryFailed: $serviceType, $errorCode")
   102	        }
   103	
   104	        override fun onServiceFound(serviceInfo: NsdServiceInfo) {
   105	            Log.v(TAG, "onServiceFound: ${serviceInfo.serviceName}")
   106	
   107	            adbMdns.onServiceFound(serviceInfo)
   108	        }
   109	
   110	        override fun onServiceLost(serviceInfo: NsdServiceInfo) {
   111	            Log.v(TAG, "onServiceLost: ${serviceInfo.serviceName}")
   112	
   113	            adbMdns.onServiceLost(serviceInfo)
   114	        }
   115	    }
   116	
   117	    internal class ResolveListener(private val adbMdns: AdbMdns) : NsdManager.ResolveListener {
   118	        override fun onResolveFailed(nsdServiceInfo: NsdServiceInfo, i: Int) {}
   119	
   120	        override fun onServiceResolved(nsdServiceInfo: NsdServiceInfo) {
   121	            adbMdns.onServiceResolved(nsdServiceInfo)
   122	        }
   123	
   124	    }
   125	
   126	    companion object {
   127	        const val TLS_CONNECT = "_adb-tls-connect._tcp"
   128	        const val TLS_PAIRING = "_adb-tls-pairing._tcp"
   129	        const val TAG = "AdbMdns"
   130	    }
   131	}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.os.Build
     4	import android.util.Log
     5	import androidx.annotation.RequiresApi
     6	import com.android.org.conscrypt.Conscrypt
     7	import java.io.Closeable
     8	import java.io.DataInputStream
     9	import java.io.DataOutputStream
    10	import java.net.Socket
    11	import java.nio.ByteBuffer
    12	import java.nio.ByteOrder
    13	import javax.net.ssl.SSLSocket
    14	import java.util.concurrent.atomic.AtomicBoolean
    15	
    16	private const val TAG = "AdbPairClient"
    17	
    18	private const val kCurrentKeyHeaderVersion = 1.toByte()
    19	private const val kMinSupportedKeyHeaderVersion = 1.toByte()
    20	private const val kMaxSupportedKeyHeaderVersion = 1.toByte()
    21	private const val kMaxPeerInfoSize = 8192
    22	private const val kMaxPayloadSize = kMaxPeerInfoSize * 2
    23	
    24	private const val kExportedKeyLabel = "adb-label\u0000"
    25	private const val kExportedKeySize = 64
    26	
    27	private const val kPairingPacketHeaderSize = 6
    28	
    29	private class PeerInfo(
    30	        val type: Byte,
    31	        data: ByteArray) {
    32	
    33	    val data = ByteArray(kMaxPeerInfoSize - 1)
    34	
    35	    init {
    36	        data.copyInto(this.data, 0, 0, data.size.coerceAtMost(kMaxPeerInfoSize - 1))
    37	    }
    38	
    39	    enum class Type(val value: Byte) {
    40	        ADB_RSA_PUB_KEY(0.toByte()),
    41	        ADB_DEVICE_GUID(1.toByte()),
    42	    }
    43	
    44	    fun writeTo(buffer: ByteBuffer) {
    45	        buffer.run {
    46	            put(type)
    47	            put(data)
    48	        }
    49	
    50	        Log.d(TAG, "write PeerInfo ${toStringShort()}")
    51	    }
    52	
    53	    override fun toString(): String {
    54	        return "PeerInfo(${toStringShort()})"
    55	    }
    56	
    57	    fun toStringShort(): String {
    58	        return "type=$type, data=${data.contentToString()}"
    59	    }
    60	
    61	    companion object {
    62	
    63	        fun readFrom(buffer: ByteBuffer): PeerInfo {
    64	            val type = buffer.get()
    65	            val data = ByteArray(kMaxPeerInfoSize - 1)
    66	            buffer.get(data)
    67	            return PeerInfo(type, data)
    68	        }
    69	    }
    70	}
    71	
    72	private class PairingPacketHeader(
    73	        val version: Byte,
    74	        val type: Byte,
    75	        val payload: Int) {
    76	
    77	    enum class Type(val value: Byte) {
    78	        SPAKE2_MSG(0.toByte()),
    79	        PEER_INFO(1.toByte())
    80	    }
    81	
    82	    fun writeTo(buffer: ByteBuffer) {
    83	        buffer.run {
    84	            put(version)
    85	            put(type)
    86	            putInt(payload)
    87	        }
    88	
    89	        Log.d(TAG, "write PairingPacketHeader ${toStringShort()}")
    90	    }
    91	
    92	    override fun toString(): String {
    93	        return "PairingPacketHeader(${toStringShort()})"
    94	    }
    95	
    96	    fun toStringShort(): String {
    97	        return "version=${version.toInt()}, type=${type.toInt()}, payload=$payload"
    98	    }
    99	
   100	    companion object {
   101	
   102	        fun readFrom(buffer: ByteBuffer): PairingPacketHeader? {
   103	            val version = buffer.get()
   104	            val type = buffer.get()
   105	            val payload = buffer.int
   106	
   107	            if (version < kMinSupportedKeyHeaderVersion || version > kMaxSupportedKeyHeaderVersion) {
   108	                Log.e(TAG, "PairingPacketHeader version mismatch (us=$kCurrentKeyHeaderVersion them=${version})")
   109	                return null
   110	            }
   111	            if (type != Type.SPAKE2_MSG.value && type != Type.PEER_INFO.value) {
   112	                Log.e(TAG, "Unknown PairingPacket type=${type}")
   113	                return null
   114	            }
   115	            if (payload <= 0 || payload > kMaxPayloadSize) {
   116	                Log.e(TAG, "header payload not within a safe payload size (size=${payload})")
   117	                return null
   118	            }
   119	
   120	            val header = PairingPacketHeader(version, type, payload)
   121	            Log.d(TAG, "read PairingPacketHeader ${header.toStringShort()}")
   122	            return header
   123	        }
   124	    }
   125	}
   126	
   127	private class PairingContext private constructor(private val nativePtr: Long) {
   128	
   129	    val msg: ByteArray
   130	
   131	    init {
   132	        msg = try {
   133	            nativeMsg(nativePtr)
   134	        } catch (error: Throwable) {
   135	            try {
   136	                nativeDestroy(nativePtr)
   137	            } catch (cleanupError: Throwable) {
   138	                error.addSuppressed(cleanupError)
   139	            }
   140	            throw error
   141	        }
   142	    }
   143	
   144	    fun initCipher(theirMsg: ByteArray) = nativeInitCipher(nativePtr, theirMsg)
   145	
   146	    fun encrypt(`in`: ByteArray) = nativeEncrypt(nativePtr, `in`)
   147	
   148	    fun decrypt(`in`: ByteArray) = nativeDecrypt(nativePtr, `in`)
   149	
   150	    fun destroy() = nativeDestroy(nativePtr)
   151	
   152	    private external fun nativeMsg(nativePtr: Long): ByteArray
   153	
   154	    private external fun nativeInitCipher(nativePtr: Long, theirMsg: ByteArray): Boolean
   155	
   156	    private external fun nativeEncrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?
   157	
   158	    private external fun nativeDecrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?
   159	
   160	    private external fun nativeDestroy(nativePtr: Long)
   161	
   162	    companion object {
   163	
   164	        fun create(password: ByteArray): PairingContext? {
   165	            val nativePtr = nativeConstructor(true, password)
   166	            return if (nativePtr != 0L) PairingContext(nativePtr) else null
   167	        }
   168	
   169	        @JvmStatic
   170	        private external fun nativeConstructor(isClient: Boolean, password: ByteArray): Long
   171	    }
   172	}
   173	
   174	@RequiresApi(Build.VERSION_CODES.R)
   175	class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
   176	
   177	    private enum class State {
   178	        Ready,
   179	        ExchangingMsgs,
   180	        ExchangingPeerInfo,
   181	        Stopped
   182	    }
   183	
   184	    @Volatile private var socket: Socket? = null
   185	    @Volatile private var sslSocket: SSLSocket? = null
   186	    @Volatile private var closed = false
   187	
   188	    private val connectionTimeoutMs = 10_000
   189	    private val readTimeoutMs = 15_000
   190	    private val startGuard = AtomicBoolean(false)
   191	
   192	    private fun checkActive() {
   193	        check(!closed) { "Pairing operation was cancelled." }
   194	    }
   195	
   196	    private lateinit var inputStream: DataInputStream
   197	    private lateinit var outputStream: DataOutputStream
   198	
   199	    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
   200	    private lateinit var pairingContext: PairingContext
   201	    private var state: State = State.Ready
   202	
   203	    fun start(): Boolean {
   204	        check(startGuard.compareAndSet(false, true)) {
   205	            "Pairing operation has already been started."
   206	        }
   207	        checkActive()
   208	        return try {
   209	            setupTlsConnection()
   210	            checkActive()
   211	
   212	            state = State.ExchangingMsgs
   213	            if (!doExchangeMsgs()) return false
   214	
   215	            checkActive()
   216	            state = State.ExchangingPeerInfo
   217	            if (!doExchangePeerInfo()) return false
   218	
   219	            checkActive()
   220	            true
   221	        } finally {
   222	            state = State.Stopped
   223	            destroyPairingContext()
   224	            closeTransport()
   225	        }
   226	    }
   227	
   228	    private fun setupTlsConnection() {
   229	        checkActive()
   230	        require(port in 1..65535) { "Invalid pairing port." }
   231	        require(pairCode.matches(Regex("\\d{6}"))) { "Pairing code must contain six digits." }
   232	
   233	        val tcp = Socket()
   234	        socket = tcp
   235	        checkActive()
   236	        tcp.tcpNoDelay = true
   237	        tcp.connect(java.net.InetSocketAddress(host, port), connectionTimeoutMs)
   238	        tcp.soTimeout = readTimeoutMs
   239	        checkActive()
   240	
   241	        val ssl = key.sslContext.socketFactory.createSocket(
   242	            tcp, host, port, true
   243	        ) as SSLSocket
   244	        sslSocket = ssl
   245	        checkActive()
   246	        ssl.soTimeout = readTimeoutMs
   247	        ssl.startHandshake()
   248	        checkActive()
   249	
   250	        Log.d(TAG, "Handshake succeeded.")
   251	        inputStream = DataInputStream(ssl.inputStream)
   252	        outputStream = DataOutputStream(ssl.outputStream)
   253	
   254	        val pairCodeBytes = pairCode.toByteArray(Charsets.UTF_8)
   255	        var keyMaterial: ByteArray? = null
   256	        try {
   257	            val exported = Conscrypt.exportKeyingMaterial(
   258	                ssl, kExportedKeyLabel, null, kExportedKeySize
   259	            )
   260	            keyMaterial = exported
   261	
   262	            val passwordBytes = ByteArray(pairCodeBytes.size + exported.size)
   263	            try {
   264	                pairCodeBytes.copyInto(passwordBytes)
   265	                exported.copyInto(passwordBytes, pairCodeBytes.size)
   266	                val context = PairingContext.create(passwordBytes)
   267	                checkNotNull(context) { "Unable to create PairingContext." }
   268	                pairingContext = context
   269	            } finally {
   270	                passwordBytes.fill(0)
   271	            }
   272	        } finally {
   273	            pairCodeBytes.fill(0)
   274	            keyMaterial?.fill(0)
   275	        }
   276	    }
   277	
   278	    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
   279	        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
   280	    }
   281	
   282	    private fun readHeader(): PairingPacketHeader? {
   283	        checkActive()
   284	        val bytes = ByteArray(kPairingPacketHeaderSize)
   285	        inputStream.readFully(bytes)
   286	        val buffer = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN)
   287	        return PairingPacketHeader.readFrom(buffer)
   288	    }
   289	
   290	    private fun writeHeader(header: PairingPacketHeader, payload: ByteArray) {
   291	        checkActive()
   292	        val buffer = ByteBuffer.allocate(kPairingPacketHeaderSize).order(ByteOrder.BIG_ENDIAN)
   293	        header.writeTo(buffer)
   294	
   295	        outputStream.write(buffer.array())
   296	        outputStream.write(payload)
   297	        Log.d(TAG, "write payload, size=${payload.size}")
   298	    }
   299	
   300	    private fun doExchangeMsgs(): Boolean {
   301	        val msg = pairingContext.msg
   302	        val size = msg.size
   303	
   304	        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
   305	        writeHeader(ourHeader, msg)
   306	
   307	        val theirHeader = readHeader() ?: return false
   308	        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false
   309	
   310	        val theirMessage = ByteArray(theirHeader.payload)
   311	        inputStream.readFully(theirMessage)
   312	
   313	        if (!pairingContext.initCipher(theirMessage)) return false
   314	        return true
   315	    }
   316	
   317	    private fun doExchangePeerInfo(): Boolean {
   318	        val buf = ByteBuffer.allocate(kMaxPeerInfoSize).order(ByteOrder.BIG_ENDIAN)
   319	        peerInfo.writeTo(buf)
   320	
   321	        val outbuf = pairingContext.encrypt(buf.array()) ?: return false
   322	
   323	        val ourHeader = createHeader(PairingPacketHeader.Type.PEER_INFO, outbuf.size)
   324	        writeHeader(ourHeader, outbuf)
   325	
   326	        val theirHeader = readHeader() ?: return false
   327	        if (theirHeader.type != PairingPacketHeader.Type.PEER_INFO.value) return false
   328	
   329	        val theirMessage = ByteArray(theirHeader.payload)
   330	        inputStream.readFully(theirMessage)
   331	
   332	        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
   333	        if (decrypted.size != kMaxPeerInfoSize) {
   334	            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
   335	            return false
   336	        }
   337	        val theirPeerInfo = PeerInfo.readFrom(ByteBuffer.wrap(decrypted))
   338	        Log.d(TAG, theirPeerInfo.toString())
   339	        return true
   340	    }
   341	
   342	    override fun close() {
   343	        closed = true
   344	        closeTransport()
   345	    }
   346	
   347	    private fun closeTransport() {
   348	        try { sslSocket?.close() } catch (_: Exception) { }
   349	        try { socket?.close() } catch (_: Exception) { }
   350	    }
   351	
   352	    private fun destroyPairingContext() {
   353	        if (::pairingContext.isInitialized) {
   354	            try {
   355	                pairingContext.destroy()
   356	            } catch (e: Exception) {
   357	                Log.w(TAG, "Unable to destroy pairing context cleanly.", e)
   358	            }
   359	        }
   360	    }
   361	
   362	    companion object {
   363	
   364	        init {
   365	            System.loadLibrary("adb")
   366	        }
   367	
   368	        @JvmStatic
   369	        external fun available(): Boolean
   370	    }
   371	}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.annotation.TargetApi
     4	import android.app.*
     5	import android.content.Context
     6	import android.content.Intent
     7	import android.content.pm.ServiceInfo
     8	import android.os.Build
     9	import android.os.IBinder
    10	import android.util.Log
    11	import androidx.lifecycle.Observer
    12	import kotlinx.coroutines.CancellationException
    13	import kotlinx.coroutines.CoroutineScope
    14	import kotlinx.coroutines.Dispatchers
    15	import kotlinx.coroutines.Job
    16	import kotlinx.coroutines.SupervisorJob
    17	import kotlinx.coroutines.cancel
    18	import kotlinx.coroutines.currentCoroutineContext
    19	import kotlinx.coroutines.ensureActive
    20	import kotlinx.coroutines.isActive
    21	import kotlinx.coroutines.launch
    22	import kotlinx.coroutines.withContext
    23	import moe.shizuku.manager.R
    24	import moe.shizuku.manager.ShizukuSettings
    25	import rikka.core.ktx.unsafeLazy
    26	import java.net.ConnectException
    27	
    28	@TargetApi(Build.VERSION_CODES.R)
    29	class AdbPairingService : Service() {
    30	
    31	    companion object {
    32	
    33	        const val notificationChannel = "adb_pairing"
    34	
    35	        private const val tag = "AdbPairingService"
    36	
    37	        private const val notificationId = 1
    38	        private const val replyRequestId = 1
    39	        private const val stopRequestId = 2
    40	        private const val retryRequestId = 3
    41	        private const val startAction = "start"
    42	        private const val stopAction = "stop"
    43	        private const val replyAction = "reply"
    44	        private const val remoteInputResultKey = "paring_code"
    45	        private const val portKey = "pairing_port"
    46	
    47	        fun startIntent(context: Context): Intent {
    48	            return Intent(context, AdbPairingService::class.java).setAction(startAction)
    49	        }
    50	
    51	        private fun stopIntent(context: Context): Intent {
    52	            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
    53	        }
    54	
    55	        private fun replyIntent(context: Context, port: Int): Intent {
    56	            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
    57	        }
    58	    }
    59	
    60	    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    61	
    62	    @Volatile
    63	    private var pairingJob: Job? = null
    64	
    65	    @Volatile
    66	    private var activeClient: AdbPairingClient? = null
    67	
    68	    private var adbMdns: AdbMdns? = null
    69	
    70	    private val observer = Observer<Int> { port ->
    71	        Log.i(tag, "Pairing service port: $port")
    72	        if (port <= 0) return@Observer
    73	
    74	        // Since the service could be killed before user finishing input,
    75	        // we need to put the port into Intent
    76	        val notification = createInputNotification(port)
    77	
    78	        getSystemService(NotificationManager::class.java).notify(notificationId, notification)
    79	    }
    80	
    81	    private var started = false
    82	
    83	    override fun onCreate() {
    84	        super.onCreate()
    85	
    86	        getSystemService(NotificationManager::class.java).createNotificationChannel(
    87	            NotificationChannel(
    88	                notificationChannel,
    89	                getString(R.string.notification_channel_adb_pairing),
    90	                NotificationManager.IMPORTANCE_HIGH
    91	            ).apply {
    92	                setSound(null, null)
    93	                setShowBadge(false)
    94	                setAllowBubbles(false)
    95	            })
    96	    }
    97	
    98	    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    99	        val notification = when (intent?.action) {
   100	            startAction -> {
   101	                onStart()
   102	            }
   103	            replyAction -> {
   104	                val code = RemoteInput.getResultsFromIntent(intent)?.getCharSequence(remoteInputResultKey) ?: ""
   105	                val port = intent.getIntExtra(portKey, -1)
   106	                if (port != -1) {
   107	                    onInput(code.toString(), port)
   108	                } else {
   109	                    onStart()
   110	                }
   111	            }
   112	            stopAction -> {
   113	                stopForeground(STOP_FOREGROUND_REMOVE)
   114	                stopSelf()
   115	                null
   116	            }
   117	            else -> {
   118	                return START_NOT_STICKY
   119	            }
   120	        }
   121	        if (notification != null) {
   122	            try {
   123	                startForeground(notificationId, notification,
   124	                    ServiceInfo.FOREGROUND_SERVICE_TYPE_MANIFEST)
   125	            } catch (e: Throwable) {
   126	                Log.e(tag, "startForeground failed", e)
   127	
   128	                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
   129	                    && e is ForegroundServiceStartNotAllowedException) {
   130	                    getSystemService(NotificationManager::class.java).notify(notificationId, notification)
   131	                }
   132	            }
   133	        }
   134	        return START_REDELIVER_INTENT
   135	    }
   136	
   137	    /**
   138	     * Android 14 callback for the shortService execution timeout.
   139	     */
   140	    override fun onTimeout(startId: Int) {
   141	        stopAfterForegroundServiceTimeout(startId, "shortService")
   142	    }
   143	
   144	    /**
   145	     * Android 15+ callback for foreground-service execution timeouts.
   146	     */
   147	    override fun onTimeout(startId: Int, fgsType: Int) {
   148	        stopAfterForegroundServiceTimeout(startId, "foreground service type=$fgsType")
   149	    }
   150	
   151	    private fun stopAfterForegroundServiceTimeout(startId: Int, reason: String) {
   152	        Log.w(tag, "Foreground service timeout reached ($reason); stopping pairing.")
   153	
   154	        try {
   155	            stopSearch()
   156	        } catch (e: Throwable) {
   157	            Log.w(tag, "Unable to stop mDNS discovery during timeout.", e)
   158	        }
   159	
   160	        activeClient?.close()
   161	        pairingJob?.cancel()
   162	
   163	        stopForeground(STOP_FOREGROUND_REMOVE)
   164	        stopSelf(startId)
   165	    }
   166	
   167	    private fun startSearch() {
   168	        if (started) return
   169	        started = true
   170	        adbMdns = AdbMdns(this, AdbMdns.TLS_PAIRING, observer).apply { start() }
   171	    }
   172	
   173	    private fun stopSearch() {
   174	        if (!started) return
   175	        started = false
   176	        adbMdns?.stop()
   177	    }
   178	
   179	    override fun onDestroy() {
   180	        activeClient?.close()
   181	        pairingJob?.cancel()
   182	        serviceScope.cancel()
   183	        stopSearch()
   184	        super.onDestroy()
   185	    }
   186	
   187	    private fun onStart(): Notification {
   188	        startSearch()
   189	        return searchingNotification
   190	    }
   191	
   192	    private fun onInput(code: String, port: Int): Notification {
   193	        if (pairingJob?.isActive == true) {
   194	            Log.w(tag, "Ignoring duplicate pairing request.")
   195	            return workingNotification
   196	        }
   197	
   198	        pairingJob = serviceScope.launch {
   199	            var client: AdbPairingClient? = null
   200	            try {
   201	                val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
   202	                currentCoroutineContext().ensureActive()
   203	
   204	                val pairingClient = AdbPairingClient("127.0.0.1", port, code, key)
   205	                client = pairingClient
   206	                activeClient = pairingClient
   207	
   208	                val success = pairingClient.use {
   209	                    currentCoroutineContext().ensureActive()
   210	                    it.start()
   211	                }
   212	
   213	                currentCoroutineContext().ensureActive()
   214	                withContext(Dispatchers.Main.immediate) {
   215	                    handleResult(success, null)
   216	                }
   217	            } catch (e: CancellationException) {
   218	                throw e
   219	            } catch (e: Throwable) {
   220	                withContext(Dispatchers.Main.immediate) {
   221	                    handleResult(false, e)
   222	                }
   223	            } finally {
   224	                if (activeClient === client) {
   225	                    activeClient = null
   226	                }
   227	            }
   228	        }
   229	
   230	        return workingNotification
   231	    }
   232	
   233	    private fun handleResult(success: Boolean, exception: Throwable?) {
   234	        stopForeground(STOP_FOREGROUND_REMOVE)
   235	
   236	        val title: String
   237	        val text: String?
   238	
   239	        if (success) {
   240	            Log.i(tag, "Pair succeed")
   241	            AdbPairingState.setPaired(true)
   242	
   243	            title = getString(R.string.notification_adb_pairing_succeed_title)
   244	            text = getString(R.string.notification_adb_pairing_succeed_text)
   245	
   246	            stopSearch()
   247	        } else {
   248	            title = getString(R.string.notification_adb_pairing_failed_title)
   249	
   250	            text = when (exception) {
   251	                is ConnectException -> {
   252	                    getString(R.string.cannot_connect_port)
   253	                }
   254	                is AdbInvalidPairingCodeException -> {
   255	                    getString(R.string.paring_code_is_wrong)
   256	                }
   257	                is AdbKeyException -> {
   258	                    getString(R.string.adb_error_key_store)
   259	                }
   260	                else -> {
   261	                    exception?.let { Log.getStackTraceString(it) }
   262	                }
   263	            }
   264	
   265	            if (exception != null) {
   266	                Log.w(tag, "Pair failed", exception)
   267	            } else {
   268	                Log.w(tag, "Pair failed")
   269	            }
   270	        }
   271	
   272	        getSystemService(NotificationManager::class.java).notify(
   273	            notificationId,
   274	            Notification.Builder(this, notificationChannel)
   275	                .setColor(getColor(R.color.notification))
   276	                .setSmallIcon(R.drawable.ic_system_icon)
   277	                .setContentTitle(title)
   278	                .setContentText(text)
   279	                /*.apply {
   280	                    if (!success) {
   281	                        addAction(retryNotificationAction)
   282	                    }
   283	                }*/
   284	                .build()
   285	        )
   286	        stopSelf()
   287	    }
   288	
   289	    private val stopNotificationAction by unsafeLazy {
   290	        val pendingIntent = PendingIntent.getService(
   291	            this,
   292	            stopRequestId,
   293	            stopIntent(this),
   294	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   295	                PendingIntent.FLAG_IMMUTABLE
   296	            else
   297	                0
   298	        )
   299	
   300	        Notification.Action.Builder(
   301	            null,
   302	            getString(R.string.notification_adb_pairing_stop_searching),
   303	            pendingIntent
   304	        )
   305	            .build()
   306	    }
   307	
   308	    private val retryNotificationAction by unsafeLazy {
   309	        val pendingIntent = PendingIntent.getService(
   310	            this,
   311	            retryRequestId,
   312	            startIntent(this),
   313	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   314	                PendingIntent.FLAG_IMMUTABLE
   315	            else
   316	                0
   317	        )
   318	
   319	        Notification.Action.Builder(
   320	            null,
   321	            getString(R.string.notification_adb_pairing_retry),
   322	            pendingIntent
   323	        )
   324	            .build()
   325	    }
   326	
   327	    private val replyNotificationAction by unsafeLazy {
   328	        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
   329	            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
   330	            build()
   331	        }
   332	
   333	        val pendingIntent = PendingIntent.getForegroundService(
   334	            this,
   335	            replyRequestId,
   336	            replyIntent(this, -1),
   337	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   338	                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
   339	            else
   340	                PendingIntent.FLAG_UPDATE_CURRENT
   341	        )
   342	
   343	        Notification.Action.Builder(
   344	            null,
   345	            getString(R.string.notification_adb_pairing_input_paring_code),
   346	            pendingIntent
   347	        )
   348	            .addRemoteInput(remoteInput)
   349	            .build()
   350	    }
   351	
   352	    private fun replyNotificationAction(port: Int): Notification.Action {
   353	        // Ensure pending intent is created
   354	        val action = replyNotificationAction
   355	
   356	        PendingIntent.getForegroundService(
   357	            this,
   358	            replyRequestId,
   359	            replyIntent(this, port),
   360	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   361	                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
   362	            else
   363	                PendingIntent.FLAG_UPDATE_CURRENT
   364	        )
   365	
   366	        return action
   367	    }
   368	
   369	    private val searchingNotification by unsafeLazy {
   370	        Notification.Builder(this, notificationChannel)
   371	            .setColor(getColor(R.color.notification))
   372	            .setSmallIcon(R.drawable.ic_system_icon)
   373	            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
   374	            .addAction(stopNotificationAction)
   375	            .build()
   376	    }
   377	
   378	    private fun createInputNotification(port: Int): Notification {
   379	        return Notification.Builder(this, notificationChannel)
   380	            .setColor(getColor(R.color.notification))
   381	            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
   382	            .setSmallIcon(R.drawable.ic_system_icon)
   383	            .addAction(replyNotificationAction(port))
   384	            .build()
   385	    }
   386	
   387	    private val workingNotification by unsafeLazy {
   388	        Notification.Builder(this, notificationChannel)
   389	            .setColor(getColor(R.color.notification))
   390	            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))
   391	            .setSmallIcon(R.drawable.ic_system_icon)
   392	            .build()
   393	    }
   394	
   395	    override fun onBind(intent: Intent?): IBinder? {
   396	        return null
   397	    }
   398	}


========== manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt ==========
     1	package moe.shizuku.manager
     2	import dev.dspaula.ext.app.ExtAppComposition
     3	import moe.shizuku.manager.adb.ManagerAdbIdentity
     4	import androidx.work.Configuration
     5	
     6	import android.app.Application
     7	import android.content.Context
     8	import android.os.Build
     9	import androidx.appcompat.app.AppCompatDelegate
    10	import com.topjohnwu.superuser.Shell
    11	import moe.shizuku.manager.ktx.logd
    12	import org.lsposed.hiddenapibypass.HiddenApiBypass
    13	import rikka.core.util.BuildUtils.atLeast30
    14	import rikka.material.app.LocaleDelegate
    15	
    16	lateinit var application: ShizukuApplication
    17	
    18	class ShizukuApplication : Application(), Configuration.Provider {
    19	
    20	    override val workManagerConfiguration: Configuration
    21	        get() = ExtAppComposition.createWorkManagerConfiguration(this)
    22	
    23	
    24	    companion object {
    25	
    26	        init {
    27	            logd("ShizukuApplication", "init")
    28	
    29	            Shell.setDefaultBuilder(Shell.Builder.create().setFlags(Shell.FLAG_REDIRECT_STDERR))
    30	            if (Build.VERSION.SDK_INT >= 28) {
    31	                HiddenApiBypass.setHiddenApiExemptions("")
    32	            }
    33	            if (atLeast30) {
    34	                System.loadLibrary("adb")
    35	            }
    36	        }
    37	    }
    38	
    39	    private fun init(context: Context?) {
    40	        ShizukuSettings.initialize(context)
    41	        LocaleDelegate.defaultLocale = ShizukuSettings.getLocale()
    42	        AppCompatDelegate.setDefaultNightMode(ShizukuSettings.getNightMode())
    43	    }
    44	
    45	    override fun onCreate() {
    46	        super.onCreate()
    47	        application = this
    48	        init(this)
    49	        ExtAppComposition.getInstance(this).initialize(ManagerAdbIdentity.key)
    50	    }
    51	
    52	}


========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java ==========
     1	package dev.dspaula.ext.runtime.start;
     2	
     3	import android.os.CancellationSignal;
     4	import android.os.SystemClock;
     5	
     6	import androidx.annotation.NonNull;
     7	
     8	import java.util.List;
     9	import java.util.Objects;
    10	
    11	import dev.dspaula.ext.core.result.OperationError;
    12	import dev.dspaula.ext.core.start.StartResult;
    13	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    14	import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
    15	import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
    16	import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
    17	import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
    18	import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
    19	
    20	/** Coordinates transport selection, ADB authentication, server launch and Binder confirmation. */
    21	public final class NetworkShizukuStartOperation implements ShizukuStartOperation {
    22	
    23	    private static final int TCP_PROBE_TIMEOUT_MILLIS = 2_000;
    24	    private static final long BINDER_TIMEOUT_MILLIS = 15_000;
    25	    private static final long BINDER_POLL_INTERVAL_MILLIS = 50;
    26	
    27	    private final ShizukuClient shizukuClient;
    28	    private final NetworkTransportSelector transportSelector;
    29	    private final AdbTransportAuthenticator authenticator;
    30	    private final AdbServerLauncher serverLauncher;
    31	    private final String tcpHost;
    32	    private final WirelessDebuggingPreparer wirelessDebuggingPreparer;
    33	
    34	    public NetworkShizukuStartOperation(
    35	            @NonNull ShizukuClient shizukuClient,
    36	            @NonNull NetworkTransportSelector transportSelector,
    37	            @NonNull AdbTransportAuthenticator authenticator,
    38	            @NonNull AdbServerLauncher serverLauncher,
    39	            @NonNull String tcpHost) {
    40	        this(shizukuClient, transportSelector, authenticator, serverLauncher,
    41	                tcpHost, cancellationSignal -> { });
    42	    }
    43	
    44	    public NetworkShizukuStartOperation(
    45	            @NonNull ShizukuClient shizukuClient,
    46	            @NonNull NetworkTransportSelector transportSelector,
    47	            @NonNull AdbTransportAuthenticator authenticator,
    48	            @NonNull AdbServerLauncher serverLauncher,
    49	            @NonNull String tcpHost,
    50	            @NonNull WirelessDebuggingPreparer wirelessDebuggingPreparer) {
    51	        this.shizukuClient = Objects.requireNonNull(shizukuClient);
    52	        this.transportSelector = Objects.requireNonNull(transportSelector);
    53	        this.authenticator = Objects.requireNonNull(authenticator);
    54	        this.serverLauncher = Objects.requireNonNull(serverLauncher);
    55	        this.wirelessDebuggingPreparer = Objects.requireNonNull(wirelessDebuggingPreparer);
    56	
    57	        if (tcpHost == null || tcpHost.trim().isEmpty()) {
    58	            throw new IllegalArgumentException("tcpHost must not be empty");
    59	        }
    60	        this.tcpHost = tcpHost.trim();
    61	    }
    62	
    63	    @NonNull
    64	    @Override
    65	    public StartResult execute(@NonNull CancellationSignal cancellationSignal) {
    66	        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
    67	
    68	        try {
    69	            cancellationSignal.throwIfCanceled();
    70	            shizukuClient.start();
    71	
    72	            if (shizukuClient.isBinderAlive()) {
    73	                return StartResult.alreadyRunning();
    74	            }
    75	
    76	            // Phase 1: classic TCP. No Wireless Debugging setting is touched here.
    77	            List<NetworkTransportSelector.Candidate> tcpCandidates =
    78	                    transportSelector.resolveTcpCandidates(
    79	                            tcpHost, TCP_PROBE_TIMEOUT_MILLIS, cancellationSignal);
    80	
    81	            AttemptOutcome tcpOutcome = attemptCandidates(tcpCandidates, cancellationSignal);
    82	            if (tcpOutcome.result != null) {
    83	                return tcpOutcome.result;
    84	            }
    85	
    86	            cancellationSignal.throwIfCanceled();
    87	
    88	            // Phase 2: prepare Wireless only when the local network qualifies
    89	            // and classic TCP did not start Shizuku.
    90	            AdbOperationException preparationError = null;
    91	            if (transportSelector.isWirelessDiscoveryAvailable()) {
    92	                try {
    93	                    wirelessDebuggingPreparer.prepare(cancellationSignal);
    94	                } catch (AdbOperationException exception) {
    95	                    if (cancellationSignal.isCanceled()) {
    96	                        return StartResult.cancelled();
    97	                    }
    98	                    preparationError = exception;
    99	                }
   100	            }
   101	
   102	            // Phase 3: Wireless TLS fallback.
   103	            List<NetworkTransportSelector.Candidate> wirelessCandidates =
   104	                    transportSelector.resolveWirelessCandidates(cancellationSignal);
   105	
   106	            if (wirelessCandidates.isEmpty()) {
   107	                if (preparationError != null) {
   108	                    return failure(preparationError);
   109	                }
   110	                if (tcpOutcome.authenticationError != null) {
   111	                    return failure(tcpOutcome.authenticationError);
   112	                }
   113	                return retryable(
   114	                        "NO_ADB_ENDPOINT",
   115	                        "No eligible ADB transport endpoint was discovered.");
   116	            }
   117	
   118	            AttemptOutcome wirelessOutcome =
   119	                    attemptCandidates(wirelessCandidates, cancellationSignal);
   120	            if (wirelessOutcome.result != null) {
   121	                return wirelessOutcome.result;
   122	            }
   123	
   124	            if (wirelessOutcome.authenticationError != null) {
   125	                return failure(wirelessOutcome.authenticationError);
   126	            }
   127	            if (preparationError != null) {
   128	                return failure(preparationError);
   129	            }
   130	            if (tcpOutcome.authenticationError != null) {
   131	                return failure(tcpOutcome.authenticationError);
   132	            }
   133	
   134	            return retryable(
   135	                    "ADB_AUTHENTICATION_FAILED",
   136	                    "No ADB transport could be authenticated.");
   137	
   138	        } catch (InterruptedException exception) {
   139	            Thread.currentThread().interrupt();
   140	            return StartResult.cancelled();
   141	        } catch (android.os.OperationCanceledException exception) {
   142	            return StartResult.cancelled();
   143	        } catch (RuntimeException exception) {
   144	            if (cancellationSignal.isCanceled()) {
   145	                return StartResult.cancelled();
   146	            }
   147	            return StartResult.retryableFailure(new OperationError(
   148	                    "START_OPERATION_ERROR",
   149	                    "The Shizuku start operation failed unexpectedly.",
   150	                    exception));
   151	        }
   152	    }
   153	
   154	    private AttemptOutcome attemptCandidates(
   155	            List<NetworkTransportSelector.Candidate> candidates,
   156	            CancellationSignal cancellationSignal) throws InterruptedException {
   157	        AdbOperationException lastAuthenticationError = null;
   158	
   159	        for (NetworkTransportSelector.Candidate candidate : candidates) {
   160	            cancellationSignal.throwIfCanceled();
   161	
   162	            final AuthenticatedAdbConnection connection;
   163	            try {
   164	                connection = Objects.requireNonNull(
   165	                        authenticator.authenticate(candidate, cancellationSignal),
   166	                        "Authenticator returned a null connection");
   167	            } catch (AdbOperationException exception) {
   168	                if (cancellationSignal.isCanceled()) {
   169	                    return new AttemptOutcome(StartResult.cancelled(), null);
   170	                }
   171	                lastAuthenticationError = exception;
   172	                continue;
   173	            }
   174	
   175	            try {
   176	                cancellationSignal.throwIfCanceled();
   177	                transportSelector.onAuthenticationSucceeded(candidate);
   178	                serverLauncher.launch(connection, cancellationSignal);
   179	                cancellationSignal.throwIfCanceled();
   180	
   181	                if (awaitBinder(cancellationSignal)) {
   182	                    return new AttemptOutcome(StartResult.started(), null);
   183	                }
   184	                return new AttemptOutcome(retryable(
   185	                        "BINDER_CONFIRMATION_TIMEOUT",
   186	                        "The server launch completed but its Binder was not confirmed."), null);
   187	            } catch (AdbOperationException exception) {
   188	                return new AttemptOutcome(failure(exception), null);
   189	            } finally {
   190	                try {
   191	                    connection.close();
   192	                } catch (RuntimeException ignored) {
   193	                    // Cleanup must not replace the operation result.
   194	                }
   195	            }
   196	        }
   197	
   198	        return new AttemptOutcome(null, lastAuthenticationError);
   199	    }
   200	
   201	    private static final class AttemptOutcome {
   202	        final StartResult result;
   203	        final AdbOperationException authenticationError;
   204	
   205	        AttemptOutcome(StartResult result, AdbOperationException authenticationError) {
   206	            this.result = result;
   207	            this.authenticationError = authenticationError;
   208	        }
   209	    }
   210	
   211	    private boolean awaitBinder(CancellationSignal cancellationSignal)
   212	            throws InterruptedException {
   213	        Object binderLock = new Object();
   214	
   215	        ShizukuClient.Listener listener = new ShizukuClient.Listener() {
   216	            @Override
   217	            public void onStateChanged(
   218	                    dev.dspaula.ext.runtime.shizuku.ShizukuState state) {
   219	                synchronized (binderLock) {
   220	                    binderLock.notifyAll();
   221	                }
   222	            }
   223	
   224	            @Override
   225	            public void onPermissionResult(int requestCode, int grantResult) {
   226	                // Permission results do not determine Binder availability.
   227	            }
   228	        };
   229	
   230	        long deadline = SystemClock.elapsedRealtime() + BINDER_TIMEOUT_MILLIS;
   231	        try {
   232	            shizukuClient.addListener(listener);
   233	            while (true) {
   234	                cancellationSignal.throwIfCanceled();
   235	                if (shizukuClient.isBinderAlive()) {
   236	                    return true;
   237	                }
   238	
   239	                long remaining = deadline - SystemClock.elapsedRealtime();
   240	                if (remaining <= 0) {
   241	                    return false;
   242	                }
   243	
   244	                synchronized (binderLock) {
   245	                    if (shizukuClient.isBinderAlive()) {
   246	                        return true;
   247	                    }
   248	                    binderLock.wait(Math.min(remaining, BINDER_POLL_INTERVAL_MILLIS));
   249	                }
   250	            }
   251	        } finally {
   252	            shizukuClient.removeListener(listener);
   253	        }
   254	    }
   255	
   256	    private static StartResult failure(AdbOperationException exception) {
   257	        OperationError error = new OperationError(
   258	                exception.getCode(), exception.getMessage(), exception);
   259	        return exception.isRetryable()
   260	                ? StartResult.retryableFailure(error)
   261	                : StartResult.permanentFailure(error);
   262	    }
   263	
   264	    private static StartResult retryable(String code, String message) {
   265	        return StartResult.retryableFailure(new OperationError(code, message));
   266	    }
   267	}


========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java ==========
     1	package dev.dspaula.ext.runtime;
     2	
     3	import android.content.Context;
     4	
     5	import androidx.annotation.NonNull;
     6	
     7	import java.util.Objects;
     8	
     9	import dev.dspaula.ext.features.network.AndroidNetworkAvailability;
    10	import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
    11	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    12	import dev.dspaula.ext.features.network.SharedPreferencesNetworkPreferences;
    13	import dev.dspaula.ext.features.network.SocketTcpEndpointProbe;
    14	import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
    15	import dev.dspaula.ext.runtime.shizuku.ShizukuClientImpl;
    16	import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
    17	import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
    18	import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
    19	import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
    20	import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
    21	import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
    22	import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
    23	import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
    24	import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
    25	import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;
    26	
    27	/**
    28	 * Creates the production runtime graph for Shizuku startup.
    29	 *
    30	 * The TCP host is deliberately explicit; this factory does not guess a
    31	 * loopback address, interface address or remote endpoint.
    32	 */
    33	public final class ShizukuRuntimeFactory {
    34	
    35	    private static final String NETWORK_PREFERENCES =
    36	            SharedPreferencesNetworkPreferences.PREFERENCES_NAME;
    37	
    38	    private ShizukuRuntimeFactory() {
    39	        throw new AssertionError("No instances");
    40	    }
    41	
    42	    @NonNull
    43	    public static ShizukuRuntime create(
    44	            @NonNull Context context,
    45	            @NonNull String tcpHost,
    46	            @NonNull dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity identity) {
    47	
    48	        Objects.requireNonNull(context, "context");
    49	        Objects.requireNonNull(tcpHost, "tcpHost");
    50	        Objects.requireNonNull(identity, "identity");
    51	
    52	        if (tcpHost.trim().isEmpty()) {
    53	            throw new IllegalArgumentException("tcpHost must not be empty");
    54	        }
    55	
    56	        Context applicationContext = context.getApplicationContext();
    57	        if (applicationContext == null) {
    58	            applicationContext = context;
    59	        }
    60	
    61	        NetworkTransportSelector transportSelector =
    62	                    new NetworkTransportSelector(
    63	                            new SharedPreferencesNetworkPreferences(
    64	                                    applicationContext.getSharedPreferences(
    65	                                            NETWORK_PREFERENCES,
    66	                                            Context.MODE_PRIVATE)),
    67	                            new AndroidNetworkAvailability(applicationContext),
    68	                            new SocketTcpEndpointProbe(),
    69	                            new AndroidNsdMdnsDiscovery(applicationContext));
    70	
    71	        ShizukuClient shizukuClient = new ShizukuClientImpl();
    72	
    73	        AdbTransportAuthenticator classicAuthenticator =
    74	                new SocketAdbTransportAuthenticator(identity);
    75	
    76	        AdbTransportAuthenticator wirelessAuthenticator;
    77	        if (identity instanceof AdbTlsIdentity) {
    78	            wirelessAuthenticator =
    79	                    new SocketAdbWirelessTlsTransportAuthenticator(
    80	                            (AdbTlsIdentity) identity);
    81	        } else {
    82	            wirelessAuthenticator = (candidate, signal) -> {
    83	                throw new AdbOperationException(
    84	                        "WIRELESS_TLS_IDENTITY_UNAVAILABLE",
    85	                        "The configured ADB identity does not expose a Wireless TLS context.",
    86	                        false);
    87	            };
    88	        }
    89	
    90	        AdbTransportAuthenticator authenticator =
    91	                new CompositeAdbTransportAuthenticator(
    92	                        classicAuthenticator,
    93	                        wirelessAuthenticator);
    94	
    95	        ShizukuStartOperation startOperation =
    96	                new NetworkShizukuStartOperation(
    97	                        shizukuClient,
    98	                        transportSelector,
    99	                        authenticator,
   100	                        new DefaultAdbServerLauncher(applicationContext),
   101	                        tcpHost.trim(),
   102	                        new AndroidWirelessDebuggingPreparer(applicationContext));
   103	
   104	        return new ShizukuRuntime(shizukuClient, startOperation);
   105	    }
   106	}


========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	import android.os.Build;
     4	import android.os.CancellationSignal;
     5	import android.os.OperationCanceledException;
     6	
     7	import androidx.annotation.NonNull;
     8	
     9	import java.io.IOException;
    10	import java.net.InetSocketAddress;
    11	import java.net.Socket;
    12	import java.util.Locale;
    13	import java.util.Objects;
    14	
    15	import javax.net.ssl.SSLException;
    16	import javax.net.ssl.SSLSocket;
    17	
    18	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    19	import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
    20	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
    21	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
    22	import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;
    23	
    24	/**
    25	 * Implements the ADB Wireless TLS upgrade:
    26	 * A_CNXN -> A_STLS -> TLS handshake -> A_CNXN over TLS.
    27	 *
    28	 * Pairing is deliberately not performed here. The persistent client certificate
    29	 * must already have been authorized by the device's Wireless Debugging pairing flow.
    30	 */
    31	public final class SocketAdbWirelessTlsTransportAuthenticator
    32	        implements AdbTransportAuthenticator {
    33	
    34	    private static final int CONNECT_TIMEOUT_MILLIS = 5_000;
    35	    private static final int READ_TIMEOUT_MILLIS = 30_000;
    36	
    37	    @FunctionalInterface
    38	    interface TlsSocketFactory {
    39	        SSLSocket create(Socket socket, String host, int port) throws IOException;
    40	    }
    41	
    42	    private final TlsSocketFactory tlsSocketFactory;
    43	
    44	    public SocketAdbWirelessTlsTransportAuthenticator(
    45	            @NonNull AdbTlsIdentity identity) {
    46	        this(createFactory(identity));
    47	    }
    48	
    49	    SocketAdbWirelessTlsTransportAuthenticator(
    50	            @NonNull TlsSocketFactory tlsSocketFactory) {
    51	        this.tlsSocketFactory = Objects.requireNonNull(
    52	                tlsSocketFactory, "tlsSocketFactory");
    53	    }
    54	
    55	    private static TlsSocketFactory createFactory(AdbTlsIdentity identity) {
    56	        Objects.requireNonNull(identity, "identity");
    57	
    58	        return (socket, host, port) -> {
    59	            Socket wrapped = identity.getTlsContext()
    60	                    .getSocketFactory()
    61	                    .createSocket(socket, host, port, true);
    62	
    63	            if (!(wrapped instanceof SSLSocket)) {
    64	                throw new IOException("TLS socket factory returned a non-SSL socket");
    65	            }
    66	            return (SSLSocket) wrapped;
    67	        };
    68	    }
    69	
    70	    @NonNull
    71	    @Override
    72	    public AuthenticatedAdbConnection authenticate(
    73	            @NonNull NetworkTransportSelector.Candidate candidate,
    74	            @NonNull CancellationSignal cancellationSignal)
    75	            throws AdbOperationException {
    76	
    77	        Objects.requireNonNull(candidate, "candidate");
    78	        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
    79	
    80	        if (candidate.getTransport()
    81	                != NetworkTransportSelector.Transport.WIRELESS_TLS) {
    82	            throw new AdbOperationException(
    83	                    "INVALID_ADB_TRANSPORT",
    84	                    "The Wireless TLS authenticator received a classic TCP candidate.",
    85	                    false);
    86	        }
    87	
    88	        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) {
    89	            throw new AdbOperationException(
    90	                    "ADB_TLS_UNSUPPORTED",
    91	                    "ADB Wireless TLS requires Android 11 or newer.",
    92	                    false);
    93	        }
    94	
    95	        String host = candidate.getHost();
    96	        int port = candidate.getPort();
    97	
    98	        if (host == null || host.trim().isEmpty()
    99	                || port < 1 || port > 65535) {
   100	            throw new AdbOperationException(
   101	                    "INVALID_ADB_ENDPOINT",
   102	                    "The discovered Wireless TLS endpoint is invalid.",
   103	                    false);
   104	        }
   105	
   106	        Socket socket = new Socket();
   107	        SSLSocket tlsSocket = null;
   108	        boolean authenticated = false;
   109	
   110	        CancellationSignal.OnCancelListener cancelListener = () -> closeQuietly(socket);
   111	
   112	        try {
   113	            cancellationSignal.throwIfCanceled();
   114	            cancellationSignal.setOnCancelListener(cancelListener);
   115	            cancellationSignal.throwIfCanceled();
   116	
   117	            socket.connect(
   118	                    new InetSocketAddress(host, port),
   119	                    CONNECT_TIMEOUT_MILLIS);
   120	            socket.setSoTimeout(READ_TIMEOUT_MILLIS);
   121	            socket.setTcpNoDelay(true);
   122	
   123	            AdbPacketReader plainReader =
   124	                    new AdbPacketReader(socket.getInputStream());
   125	            AdbPacketWriter plainWriter =
   126	                    new AdbPacketWriter(socket.getOutputStream());
   127	
   128	            // Initial ADB greeting. The wireless daemon answers with A_STLS.
   129	            plainWriter.write(new AdbMessage(
   130	                    AdbProtocol.A_CNXN,
   131	                    AdbProtocol.A_VERSION,
   132	                    AdbProtocol.A_MAXDATA,
   133	                    "host::"));
   134	
   135	            AdbMessage response = readRequired(
   136	                    plainReader, cancellationSignal);
   137	
   138	            if (response.getCommand() != AdbProtocol.A_STLS) {
   139	                throw protocolFailure(
   140	                        "The Wireless TLS endpoint did not request an A_STLS upgrade.");
   141	            }
   142	
   143	            // Accept the TLS upgrade before wrapping the existing TCP socket.
   144	            plainWriter.write(new AdbMessage(
   145	                    AdbProtocol.A_STLS,
   146	                    AdbProtocol.A_STLS_VERSION,
   147	                    0,
   148	                    new byte[0]));
   149	
   150	            tlsSocket = tlsSocketFactory.create(socket, host, port);
   151	            tlsSocket.setSoTimeout(READ_TIMEOUT_MILLIS);
   152	            tlsSocket.setTcpNoDelay(true);
   153	            tlsSocket.startHandshake();
   154	
   155	            cancellationSignal.throwIfCanceled();
   156	
   157	            // The authenticated ADB connection banner is inside the TLS channel.
   158	            AdbPacketReader tlsReader =
   159	                    new AdbPacketReader(tlsSocket.getInputStream());
   160	
   161	            response = readRequired(tlsReader, cancellationSignal);
   162	
   163	            if (response.getCommand() != AdbProtocol.A_CNXN) {
   164	                throw protocolFailure(
   165	                        "The TLS channel did not return an A_CNXN response.");
   166	            }
   167	
   168	            if (response.getArg0() <= 0 || response.getArg1() <= 0) {
   169	                throw protocolFailure(
   170	                        "The TLS A_CNXN response contains invalid protocol limits.");
   171	            }
   172	
   173	            int maxData = Math.min(
   174	                    response.getArg1(),
   175	                    AdbProtocol.A_MAXDATA);
   176	
   177	            AuthenticatedAdbConnection connection =
   178	                    new SocketAuthenticatedAdbConnection(tlsSocket, maxData);
   179	
   180	            authenticated = true;
   181	            return connection;
   182	
   183	        } catch (OperationCanceledException exception) {
   184	            throw exception;
   185	
   186	        } catch (SSLException exception) {
   187	            if (cancellationSignal.isCanceled()) {
   188	                throw new OperationCanceledException(
   189	                        "ADB Wireless TLS authentication was cancelled.");
   190	            }
   191	
   192	            if (isCertificateUnknown(exception)) {
   193	                throw new AdbOperationException(
   194	                        "ADB_PAIRING_REQUIRED",
   195	                        "This device has not authorized this ADB identity. "
   196	                                + "Complete Wireless Debugging pairing once.",
   197	                        false,
   198	                        exception);
   199	            }
   200	
   201	            throw new AdbOperationException(
   202	                    "ADB_TLS_HANDSHAKE_FAILED",
   203	                    "The Wireless TLS handshake failed.",
   204	                    true,
   205	                    exception);
   206	
   207	        } catch (AdbOperationException exception) {
   208	            throw exception;
   209	
   210	        } catch (IOException exception) {
   211	            if (cancellationSignal.isCanceled()) {
   212	                throw new OperationCanceledException(
   213	                        "ADB Wireless TLS authentication was cancelled.");
   214	            }
   215	
   216	            throw new AdbOperationException(
   217	                    "ADB_TLS_CONNECTION_FAILED",
   218	                    "Could not establish the authenticated Wireless TLS connection.",
   219	                    true,
   220	                    exception);
   221	
   222	        } finally {
   223	            cancellationSignal.setOnCancelListener(null);
   224	
   225	            if (!authenticated) {
   226	                if (tlsSocket != null) {
   227	                    closeQuietly(tlsSocket);
   228	                } else {
   229	                    closeQuietly(socket);
   230	                }
   231	            }
   232	        }
   233	    }
   234	
   235	    private static AdbMessage readRequired(
   236	            AdbPacketReader reader,
   237	            CancellationSignal cancellationSignal) throws IOException {
   238	        cancellationSignal.throwIfCanceled();
   239	
   240	        AdbMessage message = reader.read();
   241	
   242	        cancellationSignal.throwIfCanceled();
   243	
   244	        if (message == null) {
   245	            throw new IOException("ADB peer closed the connection during TLS negotiation");
   246	        }
   247	        return message;
   248	    }
   249	
   250	    private static boolean isCertificateUnknown(Throwable throwable) {
   251	        for (Throwable current = throwable;
   252	             current != null;
   253	             current = current.getCause()) {
   254	
   255	            String message = current.getMessage();
   256	            if (message == null) continue;
   257	
   258	            String normalized = message.toUpperCase(Locale.ROOT);
   259	            if (normalized.contains("CERTIFICATE_UNKNOWN")
   260	                    || normalized.contains("SSLV3_ALERT")) {
   261	                return true;
   262	            }
   263	        }
   264	        return false;
   265	    }
   266	
   267	    private static AdbOperationException protocolFailure(String message) {
   268	        return new AdbOperationException(
   269	                "ADB_TLS_PROTOCOL_ERROR",
   270	                message,
   271	                false);
   272	    }
   273	
   274	    private static void closeQuietly(Socket socket) {
   275	        try {
   276	            socket.close();
   277	        } catch (IOException ignored) {
   278	            // Preserve the original authentication result.
   279	        }
   280	    }
   281	}


========== ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java ==========
     1	package dev.dspaula.ext.app;
     2	
     3	import android.content.Context;
     4	import android.content.SharedPreferences;
     5	
     6	import androidx.annotation.NonNull;
     7	import androidx.work.Configuration;
     8	
     9	import dev.dspaula.ext.features.autostart.AutostartController;
    10	import dev.dspaula.ext.features.autostart.AutostartExecutionGate;
    11	import dev.dspaula.ext.features.autostart.AutostartOperationProvider;
    12	import dev.dspaula.ext.features.autostart.AutostartWorker;
    13	import dev.dspaula.ext.features.autostart.AutostartWorkerFactory;
    14	import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
    15	import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
    16	import dev.dspaula.ext.runtime.ShizukuRuntime;
    17	import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
    18	import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
    19	import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
    20	import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
    21	import dev.dspaula.ext.runtime.shizuku.ShizukuState;
    22	
    23	public final class ExtAppComposition {
    24	
    25	    private static final String TCP_HOST = "127.0.0.1";
    26	    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";
    27	
    28	    private static volatile ExtAppComposition instance;
    29	
    30	    private final Context applicationContext;
    31	    private final AutostartExecutionGate executionGate;
    32	    private final AutostartOperationProvider operationProvider;
    33	    private final AutostartWorkerFactory workerFactory;
    34	
    35	    private ShizukuRuntime runtime;
    36	    private SharedAdbIdentity adbIdentity;
    37	    private AutostartController autostartController;
    38	    private ShizukuClient.Listener binderListener;
    39	
    40	    private ExtAppComposition(Context context) {
    41	        applicationContext = context.getApplicationContext();
    42	        executionGate = new AutostartExecutionGate();
    43	
    44	        operationProvider = new AutostartOperationProvider() {
    45	            @Override
    46	            public ShizukuStartOperation getStartOperation() {
    47	                return getOrCreateRuntime().getStartOperation();
    48	            }
    49	        };
    50	
    51	        workerFactory = new AutostartWorkerFactory(
    52	                operationProvider,
    53	                executionGate
    54	        );
    55	    }
    56	
    57	    public static ExtAppComposition getInstance(Context context) {
    58	        ExtAppComposition current = instance;
    59	        if (current == null) {
    60	            synchronized (ExtAppComposition.class) {
    61	                current = instance;
    62	                if (current == null) {
    63	                    current = new ExtAppComposition(context);
    64	                    instance = current;
    65	                }
    66	            }
    67	        }
    68	        return current;
    69	    }
    70	
    71	    /**
    72	     * Called by Application.getWorkManagerConfiguration().
    73	     * Deliberately does not initialize the runtime or scheduler.
    74	     */
    75	    public static Configuration createWorkManagerConfiguration(Context context) {
    76	        return new Configuration.Builder()
    77	                .setWorkerFactory(getInstance(context).workerFactory)
    78	                .build();
    79	    }
    80	
    81	    /**
    82	     * Must be called from Application.onCreate(), after application settings
    83	     * and the shared ADB identity have been initialized, before WorkManager
    84	     * is first requested.
    85	     */
    86	    public synchronized void initialize(@NonNull SharedAdbIdentity identity) {
    87	        if (adbIdentity == null) {
    88	            adbIdentity = java.util.Objects.requireNonNull(identity, "identity");
    89	        } else if (adbIdentity != identity) {
    90	            throw new IllegalStateException("A different ADB identity was already supplied");
    91	        }
    92	        if (autostartController != null) {
    93	            return;
    94	        }
    95	
    96	        ShizukuRuntime sharedRuntime = getOrCreateRuntime();
    97	
    98	        SharedPreferences preferences = applicationContext.getSharedPreferences(
    99	                AUTOSTART_PREFERENCES,
   100	                Context.MODE_PRIVATE
   101	        );
   102	
   103	        SharedPreferencesAutostartPreferences autostartPreferences =
   104	                new SharedPreferencesAutostartPreferences(preferences);
   105	
   106	        WorkManagerAutostartScheduler scheduler =
   107	                new WorkManagerAutostartScheduler(
   108	                        applicationContext,
   109	                        AutostartWorker.class
   110	                );
   111	
   112	        AutostartController controller = new AutostartController(
   113	                autostartPreferences,
   114	                scheduler,
   115	                executionGate,
   116	                new AndroidAutostartComponentController(applicationContext)
   117	        );
   118	
   119	        controller.reconcileComponentState();
   120	
   121	        ShizukuClient.Listener listener = new ShizukuClient.Listener() {
   122	            @Override
   123	            public void onStateChanged(ShizukuState state) {
   124	                if (sharedRuntime.getShizukuClient().isBinderAlive()) {
   125	                    controller.onBinderAvailableExternally();
   126	                } else {
   127	                    executionGate.clearExternalBinderAvailable();
   128	                }
   129	            }
   130	
   131	            @Override
   132	            public void onPermissionResult(int requestCode, int grantResult) {
   133	                // Permission state is consumed by ShizukuClient.
   134	            }
   135	        };
   136	
   137	        ShizukuClient client = sharedRuntime.getShizukuClient();
   138	        try {
   139	            client.addListener(listener);
   140	            client.start();
   141	
   142	            // addListener() does not emit the current state.
   143	            if (client.isBinderAlive()) {
   144	                controller.onBinderAvailableExternally();
   145	            }
   146	        } catch (RuntimeException failure) {
   147	            try {
   148	                client.removeListener(listener);
   149	            } catch (RuntimeException cleanupFailure) {
   150	                if (cleanupFailure != failure) {
   151	                    failure.addSuppressed(cleanupFailure);
   152	                }
   153	            }
   154	            throw failure;
   155	        }
   156	
   157	        // Publish the initialized state only after startup succeeds.
   158	        binderListener = listener;
   159	        autostartController = controller;
   160	    }
   161	
   162	    public synchronized AutostartController getAutostartController() {
   163	        if (autostartController == null) {
   164	            throw new IllegalStateException(
   165	                    "ExtAppComposition.initialize() has not been called"
   166	            );
   167	        }
   168	        return autostartController;
   169	    }
   170	
   171	    public synchronized ShizukuRuntime getRuntime() {
   172	        return getOrCreateRuntime();
   173	    }
   174	
   175	    private synchronized ShizukuRuntime getOrCreateRuntime() {
   176	        if (runtime == null) {
   177	            if (adbIdentity == null) {
   178	                throw new IllegalStateException("ADB identity has not been supplied");
   179	            }
   180	            runtime = ShizukuRuntimeFactory.create(
   181	                    applicationContext,
   182	                    TCP_HOST,
   183	                    adbIdentity
   184	            );
   185	        }
   186	        return runtime;
   187	    }
   188	}


========== manager/build.gradle ==========
     1	import java.nio.file.StandardCopyOption
     2	import java.nio.file.Files
     3	import java.nio.file.Paths
     4	import com.android.build.gradle.internal.tasks.CompileArtProfileTask
     5	
     6	plugins {
     7	    id('com.android.application')
     8	    id('org.jetbrains.kotlin.android')
     9	    id('dev.rikka.tools.refine')
    10	    id('dev.rikka.tools.autoresconfig')
    11	    id('dev.rikka.tools.materialthemebuilder')
    12	}
    13	
    14	android {
    15	    namespace = 'moe.shizuku.manager'
    16	    defaultConfig {
    17	        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    18	        applicationId "moe.shizuku.privileged.api"
    19	        versionCode rootProject.ext.versionCode
    20	        versionName rootProject.ext.versionName
    21	        externalNativeBuild {
    22	            cmake {
    23	                arguments '-DANDROID_STL=none'
    24	            }
    25	        }
    26	    }
    27	    buildFeatures {
    28	        buildConfig = true
    29	        viewBinding = true
    30	        prefab = true
    31	    }
    32	    signingConfigs {
    33	        sign
    34	    }
    35	    buildTypes {
    36	        debug {
    37	            signingConfig = signingConfigs.debug
    38	        }
    39	        release {
    40	            signingConfig = signingConfigs.debug
    41	            minifyEnabled = true
    42	            shrinkResources = true
    43	            vcsInfo.include = false
    44	            proguardFiles 'proguard-rules.pro'
    45	        }
    46	    }
    47	    externalNativeBuild {
    48	        cmake {
    49	            path 'src/main/jni/CMakeLists.txt'
    50	            version = "3.31.0+"
    51	        }
    52	    }
    53	    kotlinOptions {
    54	        jvmTarget = "21"
    55	    }
    56	    packagingOptions {
    57	        jniLibs {
    58	            useLegacyPackaging = true
    59	        }
    60	        resources {
    61	            excludes += ['**']
    62	        }
    63	    }
    64	    dependenciesInfo {
    65	        includeInApk = false
    66	    }
    67	    lint {
    68	        checkReleaseBuilds = false
    69	    }
    70	}
    71	
    72	autoResConfig {
    73	    generatedClassFullName = "rikka.shizuku.manager.ShizukuLocales"
    74	    generateRes = false
    75	    generatedArrayFirstItem = "SYSTEM"
    76	    generateLocaleConfig = true
    77	}
    78	
    79	materialThemeBuilder {
    80	    themes {
    81	        shizuku {
    82	            primaryColor = "#3F51B5"
    83	            lightThemeFormat = "Theme.Material3.Light.%s"
    84	            lightThemeParent = "Theme.Material3.Light.Rikka"
    85	            darkThemeFormat = "Theme.Material3.Dark.%s"
    86	            darkThemeParent = "Theme.Material3.Dark.Rikka"
    87	        }
    88	    }
    89	    generatePalette = true
    90	    generateTextColors = true
    91	}
    92	
    93	def aapt2 = Paths.get(
    94	        android.sdkDirectory.path,
    95	        'build-tools',
    96	        android.buildToolsVersion,
    97	        'aapt2'
    98	)
    99	
   100	def zip = layout.buildDirectory.file(
   101	        'intermediates/optimized_processed_res/release/optimizeReleaseResources/resources-release-optimize.ap_'
   102	).get().asFile.toPath()
   103	
   104	def optimized = zip.resolveSibling("${zip.fileName}.opt")
   105	
   106	def collapseReleaseResourceNames = tasks.register(
   107	        'collapseReleaseResourceNames',
   108	        Exec
   109	) {
   110	    commandLine aapt2.toString(),
   111	            'optimize',
   112	            '--collapse-resource-names',
   113	            '--resources-config-path', 'aapt2-resources.cfg',
   114	            '-o', optimized.toString(),
   115	            zip.toString()
   116	
   117	    ignoreExitValue = false
   118	
   119	    doLast {
   120	        Files.move(
   121	                optimized,
   122	                zip,
   123	                StandardCopyOption.REPLACE_EXISTING
   124	        )
   125	    }
   126	}
   127	
   128	afterEvaluate {
   129	    tasks.getByName('optimizeReleaseResources').finalizedBy(collapseReleaseResourceNames)
   130	    tasks.getByName('preReleaseBuild').dependsOn(':shell:assembleRelease')
   131	    tasks.getByName('preDebugBuild').dependsOn(':shell:assembleDebug')
   132	}
   133	
   134	android.applicationVariants.configureEach { variant ->
   135	    variant.outputs.configureEach {
   136	        outputFileName = "shizuku-v${variant.versionName}-${variant.name}.apk"
   137	
   138	        variant.assembleProvider.get().doLast {
   139	            def outDir = new File(rootDir, "out")
   140	            def mappingDir = new File(outDir, "mapping").absolutePath
   141	            def apkDir = new File(outDir, "apk").absolutePath
   142	
   143	            if (variant.getBuildType().isMinifyEnabled()) {
   144	                copy {
   145	                    from variant.mappingFileProvider.get()
   146	                    into mappingDir
   147	                    rename { String fileName -> "mapping-${variant.versionName}.txt" }
   148	                }
   149	                copy {
   150	                    from outputFile
   151	                    into apkDir
   152	                }
   153	            }
   154	        }
   155	    }
   156	}
   157	
   158	tasks.withType(CompileArtProfileTask.class).configureEach {
   159	    enabled = false
   160	}
   161	configurations.configureEach {
   162	    exclude group: 'androidx.appcompat', module: 'appcompat'
   163	    exclude group: 'androidx.profileinstaller', module: 'profileinstaller'
   164	}
   165	
   166	dependencies {
   167	    androidTestImplementation 'androidx.test.ext:junit:1.2.1'
   168	    androidTestImplementation 'androidx.test:runner:1.6.2'
   169	    implementation 'androidx.work:work-runtime:2.12.0'
   170	    implementation project(':ext:app')
   171	    implementation project(':ext:core')
   172	    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2'
   173	    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.10.2'
   174	
   175	    implementation project(':server')
   176	    implementation project(':rish')
   177	    implementation project(':starter')
   178	    implementation project(':api')
   179	    implementation project(':provider')
   180	
   181	    implementation libs.hidden.compat
   182	    compileOnly libs.hidden.stub
   183	
   184	    implementation 'androidx.browser:browser:1.8.0'
   185	    implementation 'androidx.core:core-ktx:1.16.0'
   186	    implementation 'androidx.fragment:fragment-ktx:1.8.7'
   187	    implementation 'androidx.recyclerview:recyclerview:1.4.0'
   188	    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.9.0'
   189	    implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.9.0'
   190	    implementation 'androidx.preference:preference-ktx:1.2.1'
   191	
   192	    implementation 'com.google.android.material:material:1.12.0'
   193	
   194	    implementation 'com.github.topjohnwu.libsu:core:6.0.0'
   195	
   196	    implementation 'dev.rikka.rikkax.appcompat:appcompat:1.6.1'
   197	    implementation 'dev.rikka.rikkax.compatibility:compatibility:2.0.0'
   198	    implementation 'dev.rikka.rikkax.core:core-ktx:1.4.1'
   199	    implementation 'dev.rikka.rikkax.material:material:2.7.2'
   200	    implementation 'dev.rikka.rikkax.material:material-preference:2.0.0'
   201	    implementation 'dev.rikka.rikkax.html:html-ktx:1.1.2'
   202	    implementation 'dev.rikka.rikkax.recyclerview:recyclerview-adapter:1.3.0'
   203	    implementation 'dev.rikka.rikkax.recyclerview:recyclerview-ktx:1.3.2'
   204	    implementation 'dev.rikka.rikkax.insets:insets:1.3.0'
   205	    implementation 'dev.rikka.rikkax.layoutinflater:layoutinflater:1.3.0'
   206	    implementation 'dev.rikka.rikkax.widget:borderview:1.1.0'
   207	    implementation 'dev.rikka.rikkax.preference:simplemenu-preference:1.0.3'
   208	    implementation 'dev.rikka.rikkax.lifecycle:lifecycle-resource-livedata:1.0.1'
   209	    implementation 'dev.rikka.rikkax.lifecycle:lifecycle-shared-viewmodel:1.0.1'
   210	    implementation 'dev.rikka.rikkax.lifecycle:lifecycle-viewmodel-lazy:2.0.0'
   211	
   212	    implementation 'io.github.vvb2060.ndk:boringssl:20250114'
   213	    implementation 'org.lsposed.libcxx:libcxx:27.0.12077973'
   214	
   215	    implementation 'org.lsposed.hiddenapibypass:hiddenapibypass:6.1'
   216	
   217	    implementation 'org.bouncycastle:bcpkix-jdk18on:1.80'
   218	
   219	    implementation 'me.zhanghai.android.appiconloader:appiconloader:1.5.0'
   220	}
   221	
   222	apply from: rootProject.file('signing.gradle')


========== ext/runtime/build.gradle ==========
     1	plugins {
     2	    id 'com.android.library'
     3	}
     4	
     5	apply from: rootProject.file('ext/ext-common.gradle')
     6	
     7	android {
     8	    namespace = 'dev.dspaula.ext.runtime'
     9	
    10	    buildFeatures {
    11	        buildConfig = false
    12	    }
    13	}
    14	
    15	dependencies {
    16	    extAddDependency(project, extSuggestedImplementationConfig, project(':ext:core'))
    17	    extAddDependency(project, extSuggestedImplementationConfig, project(':ext:network'))
    18	    extAddDependency(project, extSuggestedImplementationConfig, project(':api'))
    19	    extAddDependency(project, extSuggestedImplementationConfig, extLibs.annotation)
    20	    extAddTestDependency(project, extLibs.junit)
    21	    testImplementation 'org.robolectric:robolectric:4.15'
    22	}


========== ext/app/build.gradle ==========
     1	plugins {
     2	    id 'com.android.library'
     3	}
     4	
     5	apply from: rootProject.file('ext/ext-common.gradle')
     6	
     7	android {
     8	    namespace = 'dev.dspaula.ext.app'
     9	
    10	    buildFeatures {
    11	        buildConfig = false
    12	    }
    13	}
    14	
    15	dependencies {
    16	    api project(':ext:runtime')
    17	    api project(':ext:autostart')
    18	    extAddDependency(project, extSuggestedImplementationConfig, extLibs.annotation)
    19	    extAddDependency(project, extSuggestedImplementationConfig, extLibs.workRuntime)
    20	
    21	    extAddTestDependency(project, extLibs.junit)
    22	    testImplementation 'org.robolectric:robolectric:4.18.1'
    23	}


===== SERVICIOS Y PRUEBAS RELACIONADOS =====
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
16:class AdbPairingProtocolException : AdbException()

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
18:import moe.shizuku.manager.databinding.AdbPairingTutorialActivityBinding
22:class AdbPairingTutorialActivity : AppBarActivity() {
24:    private lateinit var binding: AdbPairingTutorialActivityBinding
32:        binding = AdbPairingTutorialActivityBinding.inflate(layoutInflater)
85:        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
105:        val intent = AdbPairingService.startIntent(this)

manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
3:import android.accessibilityservice.AccessibilityService
19:class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
150:                WirelessAdbUnpairAccessibilityService::class.java

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
175:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
29:class AdbPairingService : Service() {
35:        private const val tag = "AdbPairingService"
48:            return Intent(context, AdbPairingService::class.java).setAction(startAction)
52:            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
56:            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
66:    private var activeClient: AdbPairingClient? = null
199:            var client: AdbPairingClient? = null
204:                val pairingClient = AdbPairingClient("127.0.0.1", port, code, key)
241:            AdbPairingState.setPaired(true)

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
8:object AdbPairingState {

manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
8:import moe.shizuku.manager.adb.AdbPairingState

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
32:import moe.shizuku.manager.adb.AdbPairingState
146:                    is AdbPairingProtocolException -> {
182:    private var activeClient: AdbPairingClient? = null
194:            var client: AdbPairingClient? = null
204:                val pairingClient = AdbPairingClient("127.0.0.1", port, password, key)
215:                    AdbPairingState.setPaired(true)
218:                    _result.postValue(AdbPairingProtocolException())

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
21:import moe.shizuku.manager.adb.AdbPairingState
64:            if (key == AdbPairingState.KEY_PAIRED) {

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
3:import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService
22:import moe.shizuku.manager.adb.AdbPairingTutorialActivity
73:                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
96:                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)
133:                        WirelessAdbUnpairAccessibilityService.cancelNavigation(
202:            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
4:import moe.shizuku.manager.adb.AdbPairingState
72:                    WirelessAdbUiState(running, AdbPairingState.isPaired()),

manager/src/main/AndroidManifest.xml
95:            android:name=".adb.AdbPairingTutorialActivity"
150:            android:name=".adb.AdbPairingService"
175:            android:name=".adb.WirelessAdbUnpairAccessibilityService"
180:                <action android:name="android.accessibilityservice.AccessibilityService" />


===== TESTS EXISTENTES =====
ext/app/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.class
ext/app/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/app/AutostartBootReceiverTest.class
ext/app/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/app/ExtAppCompositionTest.class
ext/app/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.app.AndroidAutostartComponentControllerTest.html
ext/app/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.app.AutostartBootReceiverTest.html
ext/app/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.app.ExtAppCompositionTest.html
ext/app/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.app.AndroidAutostartComponentControllerTest.xml
ext/app/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.app.AutostartBootReceiverTest.xml
ext/app/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.app.ExtAppCompositionTest.xml
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java
ext/core/build/classes/java/test/dev/dspaula/ext/core/feature/ExtFeatureTest$TestFeature.class
ext/core/build/classes/java/test/dev/dspaula/ext/core/feature/ExtFeatureTest.class
ext/core/build/classes/java/test/dev/dspaula/ext/core/feature/FeatureDescriptorTest.class
ext/core/build/classes/java/test/dev/dspaula/ext/core/feature/FeatureStateTest.class
ext/core/build/classes/java/test/dev/dspaula/ext/core/result/OperationErrorTest.class
ext/core/build/classes/java/test/dev/dspaula/ext/core/result/OperationResultTest.class
ext/core/build/classes/java/test/dev/dspaula/ext/core/start/StartResultTest.class
ext/core/build/reports/tests/test/classes/dev.dspaula.ext.core.feature.ExtFeatureTest.html
ext/core/build/reports/tests/test/classes/dev.dspaula.ext.core.feature.FeatureDescriptorTest.html
ext/core/build/reports/tests/test/classes/dev.dspaula.ext.core.feature.FeatureStateTest.html
ext/core/build/reports/tests/test/classes/dev.dspaula.ext.core.result.OperationErrorTest.html
ext/core/build/reports/tests/test/classes/dev.dspaula.ext.core.result.OperationResultTest.html
ext/core/build/reports/tests/test/classes/dev.dspaula.ext.core.start.StartResultTest.html
ext/core/build/test-results/test/TEST-dev.dspaula.ext.core.feature.ExtFeatureTest.xml
ext/core/build/test-results/test/TEST-dev.dspaula.ext.core.feature.FeatureDescriptorTest.xml
ext/core/build/test-results/test/TEST-dev.dspaula.ext.core.feature.FeatureStateTest.xml
ext/core/build/test-results/test/TEST-dev.dspaula.ext.core.result.OperationErrorTest.xml
ext/core/build/test-results/test/TEST-dev.dspaula.ext.core.result.OperationResultTest.xml
ext/core/build/test-results/test/TEST-dev.dspaula.ext.core.start.StartResultTest.xml
ext/core/src/test/java/dev/dspaula/ext/core/feature/ExtFeatureTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureDescriptorTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureStateTest.java
ext/core/src/test/java/dev/dspaula/ext/core/result/OperationErrorTest.java
ext/core/src/test/java/dev/dspaula/ext/core/result/OperationResultTest.java
ext/core/src/test/java/dev/dspaula/ext/core/start/StartResultTest.java
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest$FakeComponentController.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest$FakePreferences.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest$FakeScheduler.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartWorkerTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest$TestWorker.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.class
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartControllerTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartExecutionGateTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartWorkerIntegrationTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartWorkerTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferencesTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.WorkManagerAutostartSchedulerTest.html
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartControllerTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartExecutionGateTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartWorkerIntegrationTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartWorkerTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferencesTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.WorkManagerAutostartSchedulerTest.xml
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/AndroidNetworkAvailabilityTest.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryLegacyTest.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryModernTest.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryTest$ContextWithoutNsd.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryTest.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/NetworkTransportSelectorTest$1.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/NetworkTransportSelectorTest$FakeAvailability.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/NetworkTransportSelectorTest$FakeMdns.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/NetworkTransportSelectorTest$FakePreferences.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/NetworkTransportSelectorTest$FakeProbe.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/NetworkTransportSelectorTest.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/TcpAuthenticationRecorderTest$FakeNetworkPreferences.class
ext/features/network/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/network/TcpAuthenticationRecorderTest.class
ext/features/network/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.network.AndroidNetworkAvailabilityTest.html
ext/features/network/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.network.AndroidNsdMdnsDiscoveryLegacyTest.html
ext/features/network/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.network.AndroidNsdMdnsDiscoveryModernTest.html
ext/features/network/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.network.AndroidNsdMdnsDiscoveryTest.html
ext/features/network/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.network.NetworkTransportSelectorTest.html
ext/features/network/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.network.TcpAuthenticationRecorderTest.html
ext/features/network/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.network.AndroidNetworkAvailabilityTest.xml
ext/features/network/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.network.AndroidNsdMdnsDiscoveryLegacyTest.xml
ext/features/network/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.network.AndroidNsdMdnsDiscoveryModernTest.xml
ext/features/network/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.network.AndroidNsdMdnsDiscoveryTest.xml
ext/features/network/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.network.NetworkTransportSelectorTest.xml
ext/features/network/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.network.TcpAuthenticationRecorderTest.xml
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNetworkAvailabilityTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryLegacyTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryModernTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/NetworkTransportSelectorTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/TcpAuthenticationRecorderTest.java
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/registry/FeatureRegistryTest$TestFeature.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/registry/FeatureRegistryTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/ShizukuRuntimeTest$FakeShizukuClient.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/ShizukuRuntimeTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$1.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$2.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$3.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$4.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$5.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$6.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$7.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$FakeShizukuApi.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$RecordingListener.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest$FakeConnection.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest$1.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest$TestIdentity.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest$FakeSettings.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$10.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$1.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$2.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$3.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$4.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$5.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$6.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$7.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$8.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$9.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$ContextWithoutNsd.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$FakeClient.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$FakeConnection.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$FakeLauncher.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest$1.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/registry/FeatureRegistryTest$TestFeature.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/registry/FeatureRegistryTest.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$1.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$2.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$3.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$4.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$5.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$6.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$7.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$FakeShizukuApi.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest$RecordingListener.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest$1.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.class
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.registry.FeatureRegistryTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.ShizukuRuntimeTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.shizuku.ShizukuClientImplTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncherTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoderTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.protocol.AdbMessageTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketStreamTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.protocol.AdbStreamClientTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticatorTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparerTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.NetworkShizukuStartOperationTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.html
ext/runtime/build/reports/tests/testReleaseUnitTest/classes/dev.dspaula.ext.runtime.registry.FeatureRegistryTest.html
ext/runtime/build/reports/tests/testReleaseUnitTest/classes/dev.dspaula.ext.runtime.shizuku.ShizukuClientImplTest.html
ext/runtime/build/reports/tests/testReleaseUnitTest/classes/dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.html
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.registry.FeatureRegistryTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.ShizukuRuntimeTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.shizuku.ShizukuClientImplTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncherTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoderTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.protocol.AdbMessageTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketStreamTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.protocol.AdbStreamClientTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticatorTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparerTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.NetworkShizukuStartOperationTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.xml
ext/runtime/build/test-results/testReleaseUnitTest/TEST-dev.dspaula.ext.runtime.registry.FeatureRegistryTest.xml
ext/runtime/build/test-results/testReleaseUnitTest/TEST-dev.dspaula.ext.runtime.shizuku.ShizukuClientImplTest.xml
ext/runtime/build/test-results/testReleaseUnitTest/TEST-dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.xml
ext/runtime/build/tmp/compileDebugUnitTestJavaWithJavac/compileTransaction/stash-dir/AdbIdentityTest$MemoryAdbKeyStore.class.uniqueId0
ext/runtime/build/tmp/compileDebugUnitTestJavaWithJavac/compileTransaction/stash-dir/AdbIdentityTest.class.uniqueId1
ext/runtime/src/test/java/dev/dspaula/ext/runtime/registry/FeatureRegistryTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt
manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java
    ~/An/Shizuku_Molules    ext-experimental !27 ?13  
