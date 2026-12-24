❯ 
❯ >....                                                                                                
    printf '\n========== NO EXISTE: %s ==========\n' "$f"
  fi
done

printf '\n===== CLASES DE RUNTIME Y COMPOSITION =====\n'
rg --files ext manager/src/main/java | rg \
  '(ExtAppComposition|ShizukuRuntimeFactory|NetworkShizukuStartOperation|SocketAdbWirelessTlsTransportAuthenticator|AdbTransportAuthenticator|AdbOperationException|ShizukuStartOperation|PairingCodeProvider|WirelessPairing)' |
while IFS= read -r f; do
  printf '\n========== %s ==========\n' "$f"
  nl -ba "$f"
done

printf '\n===== REFERENCIAS DE INTEGRACION Y TESTS =====\n'
rg -n \
  'NetworkShizukuStartOperation|ADB_PAIRING_REQUIRED|CERTIFICATE_UNKNOWN|SSLV3_ALERT|PairingCodeProvider|ManagerAdbIdentity|ExtAppComposition|getRuntime|AccessibilityService' \
  ext manager/src/main manager/src/test manager/src/androidTest \
  --glob '!**/build/**' 2>/dev/null || true

===== REPOSITORIO =====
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

===== ARCHIVOS DE INTEGRACION =====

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

========== manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.accessibilityservice.AccessibilityService
     4	import android.accessibilityservice.GestureDescription
     5	import android.content.ComponentName
     6	import android.content.Context
     7	import android.graphics.Path
     8	import android.graphics.Rect
     9	import android.os.Handler
    10	import android.os.Looper
    11	import android.provider.Settings
    12	import android.view.accessibility.AccessibilityEvent
    13	import android.view.accessibility.AccessibilityNodeInfo
    14	
    15	/**
    16	 * Opens the details of the paired device named "shizuku".
    17	 * The user completes the Forget action manually.
    18	 */
    19	class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
    20	
    21	    private val handler = Handler(Looper.getMainLooper())
    22	    private var lastHandledRequestId = 0L
    23	
    24	    private val scan = Runnable {
    25	        val requestId = pendingNavigationRequest(this)
    26	            ?: return@Runnable
    27	
    28	        if (requestId <= lastHandledRequestId) return@Runnable
    29	
    30	        val root = runCatching { rootInActiveWindow }.getOrNull()
    31	            ?: return@Runnable
    32	
    33	        if (root.packageName?.toString() != SETTINGS_PACKAGE) {
    34	            return@Runnable
    35	        }
    36	
    37	        // Keep the original direct-page detection.
    38	        if (!hasExact(root, WIRELESS_TITLE) ||
    39	            !hasExact(root, PAIRED_TITLE)
    40	        ) {
    41	            return@Runnable
    42	        }
    43	
    44	        val device = findExact(root, DEVICE_NAME)
    45	            ?: return@Runnable
    46	
    47	        if (tapRow(device)) {
    48	            lastHandledRequestId = requestId
    49	            cancelNavigation(this, requestId)
    50	            android.util.Log.i(
    51	                TAG,
    52	                "Opened paired device details; request=$requestId"
    53	            )
    54	        }
    55	    }
    56	
    57	    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
    58	        if (event == null) return
    59	        val requestId = pendingNavigationRequest(this) ?: return
    60	        if (requestId <= lastHandledRequestId) return
    61	        if (event.packageName?.toString() != SETTINGS_PACKAGE) return
    62	
    63	        handler.removeCallbacks(scan)
    64	        handler.postDelayed(scan, SCAN_DELAY_MS)
    65	    }
    66	
    67	    override fun onInterrupt() {
    68	        handler.removeCallbacks(scan)
    69	    }
    70	
    71	    override fun onDestroy() {
    72	        handler.removeCallbacksAndMessages(null)
    73	        super.onDestroy()
    74	    }
    75	
    76	    private fun hasExact(
    77	        node: AccessibilityNodeInfo,
    78	        expected: String
    79	    ): Boolean = findExact(node, expected) != null
    80	
    81	    private fun findExact(
    82	        node: AccessibilityNodeInfo,
    83	        expected: String
    84	    ): AccessibilityNodeInfo? {
    85	        if (!node.isVisibleToUser) return null
    86	
    87	        val text = node.text?.toString()?.trim()
    88	        val description = node.contentDescription?.toString()?.trim()
    89	
    90	        if (text.equals(expected, ignoreCase = true) ||
    91	            description.equals(expected, ignoreCase = true)
    92	        ) {
    93	            return node
    94	        }
    95	
    96	        for (i in 0 until node.childCount) {
    97	            val child = node.getChild(i) ?: continue
    98	            findExact(child, expected)?.let { return it }
    99	        }
   100	        return null
   101	    }
   102	
   103	    private fun tapRow(node: AccessibilityNodeInfo): Boolean {
   104	        var row: AccessibilityNodeInfo? = node
   105	        while (row != null && !row.isClickable) {
   106	            row = row.parent
   107	        }
   108	
   109	        val target = row ?: node
   110	        val bounds = Rect()
   111	        target.getBoundsInScreen(bounds)
   112	        if (bounds.isEmpty) return false
   113	
   114	        val path = Path().apply {
   115	            moveTo(bounds.exactCenterX(), bounds.exactCenterY())
   116	        }
   117	        val gesture = GestureDescription.Builder()
   118	            .addStroke(
   119	                GestureDescription.StrokeDescription(
   120	                    path, 0, TAP_DURATION_MS
   121	                )
   122	            )
   123	            .build()
   124	
   125	        return runCatching {
   126	            dispatchGesture(gesture, null, null)
   127	        }.getOrDefault(false)
   128	    }
   129	
   130	    companion object {
   131	        private const val TAG = "ShizukuWirelessAdb"
   132	        private const val SETTINGS_PACKAGE = "com.android.settings"
   133	        private const val WIRELESS_TITLE = "Wireless debugging"
   134	        private const val PAIRED_TITLE = "Paired devices"
   135	        private const val DEVICE_NAME = "shizuku"
   136	        private const val PREFS = "wireless_adb_unpair_navigation"
   137	        private const val REQUESTED = "requested_id"
   138	        private const val SEQUENCE = "request_sequence"
   139	        private const val SCAN_DELAY_MS = 300L
   140	        private const val TAP_DURATION_MS = 60L
   141	
   142	        fun isEnabled(context: Context): Boolean {
   143	            val enabled = Settings.Secure.getString(
   144	                context.contentResolver,
   145	                Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
   146	            ) ?: return false
   147	
   148	            val expected = ComponentName(
   149	                context,
   150	                WirelessAdbUnpairAccessibilityService::class.java
   151	            ).flattenToString()
   152	
   153	            return enabled.split(':').any {
   154	                it.equals(expected, ignoreCase = true)
   155	            }
   156	        }
   157	
   158	        fun requestNavigation(context: Context): Long {
   159	            val preferences =
   160	                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
   161	            val previous = preferences.getLong(SEQUENCE, 0L)
   162	            check(previous < Long.MAX_VALUE) {
   163	                "Wireless ADB navigation request sequence exhausted"
   164	            }
   165	
   166	            val requestId = previous + 1L
   167	            preferences.edit()
   168	                .putLong(SEQUENCE, requestId)
   169	                .putLong(REQUESTED, requestId)
   170	                .apply()
   171	            return requestId
   172	        }
   173	
   174	        fun cancelNavigation(context: Context, requestId: Long? = null) {
   175	            val preferences =
   176	                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
   177	            val currentRequest = preferences.getLong(REQUESTED, 0L)
   178	            if (requestId == null || currentRequest == requestId) {
   179	                preferences.edit().remove(REQUESTED).apply()
   180	            }
   181	        }
   182	
   183	        private fun pendingNavigationRequest(context: Context): Long? {
   184	            val requestId = context
   185	                .getSharedPreferences(PREFS, Context.MODE_PRIVATE)
   186	                .getLong(REQUESTED, 0L)
   187	            return requestId.takeIf { it > 0L }
   188	        }
   189	    }
   190	}

========== manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml ==========
     1	<?xml version="1.0" encoding="utf-8"?>
     2	<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
     3	    android:description="@string/wireless_adb_accessibility_description"
     4	    android:packageNames="com.android.settings"
     5	    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
     6	    android:accessibilityFeedbackType="feedbackGeneric"
     7	    android:notificationTimeout="100"
     8	    android:canRetrieveWindowContent="true"
     9	    android:canPerformGestures="true" />

===== CLASES DE RUNTIME Y COMPOSITION =====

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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	import androidx.annotation.NonNull;
     4	
     5	import java.util.Objects;
     6	
     7	import dev.dspaula.ext.features.network.NetworkTransportSelector;
     8	
     9	/** Routes each ADB candidate to the authenticator for its actual transport. */
    10	public final class CompositeAdbTransportAuthenticator
    11	        implements AdbTransportAuthenticator {
    12	
    13	    private final AdbTransportAuthenticator classic;
    14	    private final AdbTransportAuthenticator wireless;
    15	
    16	    public CompositeAdbTransportAuthenticator(
    17	            @NonNull AdbTransportAuthenticator classic,
    18	            @NonNull AdbTransportAuthenticator wireless) {
    19	        this.classic = Objects.requireNonNull(classic, "classic");
    20	        this.wireless = Objects.requireNonNull(wireless, "wireless");
    21	    }
    22	
    23	    @NonNull
    24	    @Override
    25	    public AuthenticatedAdbConnection authenticate(
    26	            @NonNull NetworkTransportSelector.Candidate candidate,
    27	            @NonNull android.os.CancellationSignal cancellationSignal)
    28	            throws AdbOperationException {
    29	
    30	        Objects.requireNonNull(candidate, "candidate");
    31	
    32	        switch (candidate.getTransport()) {
    33	            case TCP_CLASSIC:
    34	                return classic.authenticate(candidate, cancellationSignal);
    35	            case WIRELESS_TLS:
    36	                return wireless.authenticate(candidate, cancellationSignal);
    37	            default:
    38	                throw new AdbOperationException(
    39	                        "UNSUPPORTED_ADB_TRANSPORT",
    40	                        "The selected ADB transport is not supported.",
    41	                        false);
    42	        }
    43	    }
    44	}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	import android.os.CancellationSignal;
     4	
     5	import androidx.annotation.NonNull;
     6	
     7	import dev.dspaula.ext.features.network.NetworkTransportSelector;
     8	
     9	/**
    10	 * Authenticates an ADB transport candidate.
    11	 *
    12	 * <p>Implementations must complete the actual ADB authentication handshake.
    13	 * Endpoint reachability alone must never produce an authenticated connection.</p>
    14	 */
    15	public interface AdbTransportAuthenticator {
    16	
    17	    @NonNull
    18	    AuthenticatedAdbConnection authenticate(
    19	            @NonNull NetworkTransportSelector.Candidate candidate,
    20	            @NonNull CancellationSignal cancellationSignal)
    21	            throws AdbOperationException;
    22	}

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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	import android.os.CancellationSignal;
     4	
     5	import androidx.annotation.NonNull;
     6	
     7	import java.io.IOException;
     8	import java.net.InetSocketAddress;
     9	import java.net.Socket;
    10	import java.security.GeneralSecurityException;
    11	import java.util.Objects;
    12	
    13	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    14	import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
    15	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
    16	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
    17	import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;
    18	
    19	/**
    20	 * Performs the ADB classic TCP CNXN/AUTH handshake.
    21	 *
    22	 * Wireless TLS and A_STLS are deliberately not handled here.
    23	 */
    24	public final class SocketAdbTransportAuthenticator
    25	        implements AdbTransportAuthenticator {
    26	
    27	    private static final int DEFAULT_CONNECT_TIMEOUT_MILLIS = 5_000;
    28	    private static final int DEFAULT_READ_TIMEOUT_MILLIS = 30_000;
    29	    private static final String HOST_BANNER = "host::";
    30	
    31	    private final SharedAdbIdentity identity;
    32	    private final int connectTimeoutMillis;
    33	    private final int readTimeoutMillis;
    34	
    35	    public SocketAdbTransportAuthenticator(@NonNull SharedAdbIdentity identity) {
    36	        this(identity,
    37	                DEFAULT_CONNECT_TIMEOUT_MILLIS,
    38	                DEFAULT_READ_TIMEOUT_MILLIS);
    39	    }
    40	
    41	    public SocketAdbTransportAuthenticator(
    42	            @NonNull SharedAdbIdentity identity,
    43	            int connectTimeoutMillis,
    44	            int readTimeoutMillis) {
    45	        this.identity = Objects.requireNonNull(identity, "identity");
    46	        if (connectTimeoutMillis <= 0 || readTimeoutMillis <= 0) {
    47	            throw new IllegalArgumentException("Socket timeouts must be positive");
    48	        }
    49	        this.connectTimeoutMillis = connectTimeoutMillis;
    50	        this.readTimeoutMillis = readTimeoutMillis;
    51	    }
    52	
    53	    @NonNull
    54	    @Override
    55	    public AuthenticatedAdbConnection authenticate(
    56	            @NonNull NetworkTransportSelector.Candidate candidate,
    57	            @NonNull CancellationSignal cancellationSignal)
    58	            throws AdbOperationException {
    59	
    60	        Objects.requireNonNull(candidate, "candidate");
    61	        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
    62	
    63	        if (candidate.getTransport()
    64	                != NetworkTransportSelector.Transport.TCP_CLASSIC) {
    65	            throw new AdbOperationException(
    66	                    "WIRELESS_TLS_NOT_IMPLEMENTED",
    67	                    "This authenticator supports classic ADB TCP only.",
    68	                    true);
    69	        }
    70	
    71	        if (candidate.getHost().trim().isEmpty()
    72	                || candidate.getPort() < 1
    73	                || candidate.getPort() > 65535) {
    74	            throw new AdbOperationException(
    75	                    "INVALID_ADB_ENDPOINT",
    76	                    "The ADB TCP endpoint is invalid.",
    77	                    false);
    78	        }
    79	
    80	        Socket socket = new Socket();
    81	        CancellationSignal.OnCancelListener cancelListener = () -> {
    82	            try {
    83	                socket.close();
    84	            } catch (IOException ignored) {
    85	                // Cancellation must not propagate a checked socket exception.
    86	            }
    87	        };
    88	        boolean authenticated = false;
    89	
    90	        try {
    91	            cancellationSignal.throwIfCanceled();
    92	            cancellationSignal.setOnCancelListener(cancelListener);
    93	            cancellationSignal.throwIfCanceled();
    94	
    95	            socket.connect(
    96	                    new InetSocketAddress(candidate.getHost(), candidate.getPort()),
    97	                    connectTimeoutMillis);
    98	            socket.setSoTimeout(readTimeoutMillis);
    99	            socket.setTcpNoDelay(true);
   100	
   101	            AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
   102	            AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
   103	
   104	            writer.write(new AdbMessage(
   105	                    AdbProtocol.A_CNXN,
   106	                    AdbProtocol.A_VERSION,
   107	                    AdbProtocol.A_MAXDATA,
   108	                    HOST_BANNER));
   109	
   110	            AdbMessage response = readRequired(reader, cancellationSignal);
   111	
   112	            if (response.getCommand() == AdbProtocol.A_STLS) {
   113	                throw protocolFailure(
   114	                        "The endpoint requested A_STLS; classic TCP cannot accept a TLS upgrade.");
   115	            }
   116	
   117	            if (response.getCommand() == AdbProtocol.A_CNXN) {
   118	                int maxData = validateConnection(response);
   119	                authenticated = true;
   120	                return new SocketAuthenticatedAdbConnection(socket, maxData);
   121	            }
   122	
   123	            requireAuthToken(response);
   124	
   125	            byte[] signature;
   126	            try {
   127	                signature = identity.signToken(response.getData());
   128	            } catch (GeneralSecurityException exception) {
   129	                throw new AdbOperationException(
   130	                        "ADB_RSA_SIGNING_FAILED",
   131	                        "The ADB challenge could not be signed.",
   132	                        false,
   133	                        exception);
   134	            }
   135	
   136	            writer.write(new AdbMessage(
   137	                    AdbProtocol.A_AUTH,
   138	                    AdbProtocol.ADB_AUTH_SIGNATURE,
   139	                    0,
   140	                    signature));
   141	
   142	            response = readRequired(reader, cancellationSignal);
   143	
   144	            if (response.getCommand() == AdbProtocol.A_CNXN) {
   145	                int maxData = validateConnection(response);
   146	                authenticated = true;
   147	                return new SocketAuthenticatedAdbConnection(socket, maxData);
   148	            }
   149	
   150	            // A second TOKEN means the signature was not accepted. Send the
   151	            // public key so Android can display its authorization prompt.
   152	            requireAuthToken(response);
   153	            writer.write(new AdbMessage(
   154	                    AdbProtocol.A_AUTH,
   155	                    AdbProtocol.ADB_AUTH_RSAPUBLICKEY,
   156	                    0,
   157	                    identity.publicKeyForAuthentication()));
   158	
   159	            response = readRequired(reader, cancellationSignal);
   160	            if (response.getCommand() != AdbProtocol.A_CNXN) {
   161	                if (response.getCommand() == AdbProtocol.A_STLS) {
   162	                    throw protocolFailure(
   163	                            "Unexpected A_STLS during classic ADB authentication.");
   164	                }
   165	                throw protocolFailure(
   166	                        "The ADB peer did not confirm authentication with A_CNXN.");
   167	            }
   168	
   169	            int maxData = validateConnection(response);
   170	            authenticated = true;
   171	            return new SocketAuthenticatedAdbConnection(socket, maxData);
   172	
   173	        } catch (android.os.OperationCanceledException exception) {
   174	            throw new AdbOperationException(
   175	                    "ADB_AUTHENTICATION_CANCELLED",
   176	                    "ADB authentication was cancelled.",
   177	                    true,
   178	                    exception);
   179	        } catch (AdbOperationException exception) {
   180	            throw exception;
   181	        } catch (IOException exception) {
   182	            if (cancellationSignal.isCanceled()) {
   183	                throw new AdbOperationException(
   184	                        "ADB_AUTHENTICATION_CANCELLED",
   185	                        "ADB authentication was cancelled.",
   186	                        true,
   187	                        exception);
   188	            }
   189	            throw new AdbOperationException(
   190	                    "ADB_CONNECTION_FAILED",
   191	                    "Could not establish or complete the ADB TCP connection.",
   192	                    true,
   193	                    exception);
   194	        } finally {
   195	            cancellationSignal.setOnCancelListener(null);
   196	            if (!authenticated) {
   197	                try {
   198	                    socket.close();
   199	                } catch (IOException ignored) {
   200	                    // Preserve the authentication failure.
   201	                }
   202	            }
   203	        }
   204	    }
   205	
   206	    private static AdbMessage readRequired(
   207	            AdbPacketReader reader,
   208	            CancellationSignal cancellationSignal)
   209	            throws IOException, AdbOperationException {
   210	        cancellationSignal.throwIfCanceled();
   211	        AdbMessage message = reader.read();
   212	        cancellationSignal.throwIfCanceled();
   213	        if (message == null) {
   214	            throw new IOException("ADB peer closed the connection during handshake");
   215	        }
   216	        return message;
   217	    }
   218	
   219	    private static void requireAuthToken(AdbMessage message)
   220	            throws AdbOperationException {
   221	        if (message.getCommand() != AdbProtocol.A_AUTH
   222	                || message.getArg0() != AdbProtocol.ADB_AUTH_TOKEN
   223	                || message.getDataLength() == 0) {
   224	            throw protocolFailure(
   225	                    "Expected an ADB AUTH TOKEN challenge from the peer.");
   226	        }
   227	    }
   228	
   229	    private static int validateConnection(AdbMessage message)
   230	            throws AdbOperationException {
   231	        if (message.getArg0() <= 0 || message.getArg1() <= 0) {
   232	            throw protocolFailure("The ADB CNXN response contains invalid limits.");
   233	        }
   234	        return Math.min(message.getArg1(), AdbProtocol.A_MAXDATA);
   235	    }
   236	
   237	    private static AdbOperationException protocolFailure(String message) {
   238	        return new AdbOperationException(
   239	                "ADB_PROTOCOL_ERROR",
   240	                message,
   241	                false);
   242	    }
   243	}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	/**
     4	 * Describes an ADB authentication or server-launch failure.
     5	 */
     6	public final class AdbOperationException extends Exception {
     7	
     8	    private final String code;
     9	    private final boolean retryable;
    10	
    11	    public AdbOperationException(
    12	            String code,
    13	            String message,
    14	            boolean retryable) {
    15	        super(message);
    16	        if (code == null || code.trim().isEmpty()) {
    17	            throw new IllegalArgumentException("code must not be empty");
    18	        }
    19	        if (message == null || message.trim().isEmpty()) {
    20	            throw new IllegalArgumentException("message must not be empty");
    21	        }
    22	        this.code = code.trim();
    23	        this.retryable = retryable;
    24	    }
    25	
    26	    public AdbOperationException(
    27	            String code,
    28	            String message,
    29	            boolean retryable,
    30	            Throwable cause) {
    31	        super(message, cause);
    32	        if (code == null || code.trim().isEmpty()) {
    33	            throw new IllegalArgumentException("code must not be empty");
    34	        }
    35	        if (message == null || message.trim().isEmpty()) {
    36	            throw new IllegalArgumentException("message must not be empty");
    37	        }
    38	        this.code = code.trim();
    39	        this.retryable = retryable;
    40	    }
    41	
    42	    public String getCode() {
    43	        return code;
    44	    }
    45	
    46	    public boolean isRetryable() {
    47	        return retryable;
    48	    }
    49	}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java ==========
     1	package dev.dspaula.ext.runtime.start;
     2	
     3	import android.os.CancellationSignal;
     4	
     5	import androidx.annotation.NonNull;
     6	
     7	import dev.dspaula.ext.core.start.StartResult;
     8	
     9	/**
    10	 * Shared contract for executing a complete Shizuku server start operation.
    11	 *
    12	 * <p>The operation checks the current Binder state, evaluates compatibility
    13	 * and transport requirements, establishes an authenticated ADB connection,
    14	 * performs Wireless pairing when necessary, launches the server and confirms
    15	 * that its Binder becomes available.</p>
    16	 *
    17	 * <p>This is the common execution primitive for features that need to request
    18	 * a server start, including Autostart, Watchdog recovery and Automation.
    19	 * Those features retain ownership of their own triggers, policies,
    20	 * scheduling, limits and user preferences. They must invoke this operation
    21	 * rather than implement competing server-launch sequences.</p>
    22	 *
    23	 * <p>Network configuration and transport policy are consumed by the start
    24	 * implementation but are not owned or changed by this operation. When TCP
    25	 * mode is enabled, the last successfully authenticated TCP port may be tried
    26	 * after checking that its listener is still available and authenticating the
    27	 * connection again. A remembered port must never enable TCP or create a
    28	 * listener. If TCP is disabled, unavailable or authentication fails, the
    29	 * implementation proceeds to Wireless discovery.</p>
    30	 *
    31	 * <p>Wireless connections reuse the persisted shared RSA identity. Pairing
    32	 * is performed only when that identity is absent, unusable or rejected.
    33	 * The runtime obtains the pairing code through PairingCodeProvider; the
    34	 * application may provide automatic AccessibilityService capture or manual
    35	 * entry as a fallback. Runtime must not depend directly on the service or UI,
    36	 * open the system pairing screen, or grant accessibility permission.</p>
    37	 *
    38	 * <p>The operation does not own Autostart, Network, Watchdog or Automation
    39	 * policies, and does not perform update checks, downloads or installation.
    40	 * Compatibility checks required to execute a start belong to this operation;
    41	 * device-specific feature policy remains with the Compatibility feature.</p>
    42	 *
    43	 * <p>Implementations must use bounded timeouts and observe cancellation
    44	 * throughout the sequence. A temporarily unavailable pairing-code provider
    45	 * or pairing-code timeout must produce RETRYABLE_FAILURE with an appropriate
    46	 * OperationError, such as PAIRING_CODE_UNAVAILABLE. Explicit cancellation
    47	 * must return CANCELLED. A pending pairing interaction is not by itself a
    48	 * permanent failure.</p>
    49	 *
    50	 * <p>When using the shared ShizukuClient, implementations must register
    51	 * their state listener, re-check the current state after registration to
    52	 * avoid missing a Binder event, and remove the listener when the operation
    53	 * ends. They must not close the shared client.</p>
    54	 *
    55	 * <p>The operation executes synchronously on the calling worker thread.
    56	 * It must not perform unbounded waits or return a null result.</p>
    57	 */
    58	public interface ShizukuStartOperation {
    59	
    60	    /**
    61	     * Executes the complete start operation.
    62	     *
    63	     * @param cancellationSignal non-null signal used to request cancellation
    64	     * @return non-null outcome of the operation
    65	     */
    66	    @NonNull
    67	    StartResult execute(@NonNull CancellationSignal cancellationSignal);
    68	}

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

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	import static org.junit.Assert.assertArrayEquals;
     4	import static org.junit.Assert.assertEquals;
     5	import static org.junit.Assert.assertNotNull;
     6	import static org.junit.Assert.assertTrue;
     7	
     8	import android.os.CancellationSignal;
     9	
    10	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    11	import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
    12	import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder;
    13	import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
    14	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
    15	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
    16	import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;
    17	
    18	import java.net.ServerSocket;
    19	import java.net.Socket;
    20	import java.lang.reflect.Constructor;
    21	import java.security.KeyPair;
    22	import java.security.KeyPairGenerator;
    23	import java.security.Signature;
    24	import java.security.interfaces.RSAPublicKey;
    25	import java.security.spec.RSAKeyGenParameterSpec;
    26	
    27	import org.junit.Test;
    28	import org.junit.runner.RunWith;
    29	import org.robolectric.RobolectricTestRunner;
    30	import org.robolectric.annotation.Config;
    31	
    32	@RunWith(RobolectricTestRunner.class)
    33	@Config(sdk = 35)
    34	public class SocketAdbTransportAuthenticatorTest {
    35	
    36	    @Test
    37	    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
    38	        TestIdentity identity = newIdentity();
    39	        byte[] token = "adb-token-signature-path".getBytes("UTF-8");
    40	
    41	        try (ServerSocket server = new ServerSocket(0)) {
    42	            Thread peer = new Thread(() -> {
    43	                try (Socket socket = server.accept()) {
    44	                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
    45	                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
    46	
    47	                    AdbMessage hello = reader.read();
    48	                    assertEquals(AdbProtocol.A_CNXN, hello.getCommand());
    49	                    assertEquals(AdbProtocol.A_VERSION, hello.getArg0());
    50	
    51	                    writer.write(new AdbMessage(
    52	                            AdbProtocol.A_AUTH,
    53	                            AdbProtocol.ADB_AUTH_TOKEN,
    54	                            0,
    55	                            token));
    56	
    57	                    AdbMessage auth = reader.read();
    58	                    assertEquals(AdbProtocol.A_AUTH, auth.getCommand());
    59	                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, auth.getArg0());
    60	
    61	                    Signature verifier = Signature.getInstance("SHA1withRSA");
    62	                    verifier.initVerify(identity.getPublicKey());
    63	                    verifier.update(token);
    64	                    assertTrue(verifier.verify(auth.getData()));
    65	
    66	                    writer.write(connectionMessage());
    67	                } catch (Exception exception) {
    68	                    throw new AssertionError(exception);
    69	                }
    70	            });
    71	            peer.start();
    72	
    73	            AuthenticatedAdbConnection connection = authenticator(identity)
    74	                    .authenticate(candidate(server.getLocalPort()),
    75	                            new CancellationSignal());
    76	
    77	            assertNotNull(connection);
    78	            assertEquals(AdbProtocol.A_MAXDATA, connection.getMaxData());
    79	            assertNotNull(connection.getInputStream());
    80	            assertNotNull(connection.getOutputStream());
    81	            connection.close();
    82	            peer.join(5_000);
    83	            assertTrue(!peer.isAlive());
    84	        }
    85	    }
    86	
    87	    @Test
    88	    public void sendsPublicKeyAfterSignatureIsNotAccepted() throws Exception {
    89	        TestIdentity identity = newIdentity();
    90	        byte[] token = "adb-token-public-key-path".getBytes("UTF-8");
    91	        byte[] expectedPublicKey = identity.publicKeyForAuthentication();
    92	
    93	        try (ServerSocket server = new ServerSocket(0)) {
    94	            Thread peer = new Thread(() -> {
    95	                try (Socket socket = server.accept()) {
    96	                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
    97	                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
    98	
    99	                    assertEquals(AdbProtocol.A_CNXN, reader.read().getCommand());
   100	                    writer.write(new AdbMessage(
   101	                            AdbProtocol.A_AUTH,
   102	                            AdbProtocol.ADB_AUTH_TOKEN,
   103	                            0,
   104	                            token));
   105	
   106	                    AdbMessage signature = reader.read();
   107	                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, signature.getArg0());
   108	
   109	                    writer.write(new AdbMessage(
   110	                            AdbProtocol.A_AUTH,
   111	                            AdbProtocol.ADB_AUTH_TOKEN,
   112	                            0,
   113	                            token));
   114	
   115	                    AdbMessage publicKey = reader.read();
   116	                    assertEquals(AdbProtocol.A_AUTH, publicKey.getCommand());
   117	                    assertEquals(AdbProtocol.ADB_AUTH_RSAPUBLICKEY, publicKey.getArg0());
   118	                    assertArrayEquals(expectedPublicKey, publicKey.getData());
   119	
   120	                    writer.write(connectionMessage());
   121	                } catch (Exception exception) {
   122	                    throw new AssertionError(exception);
   123	                }
   124	            });
   125	            peer.start();
   126	
   127	            AuthenticatedAdbConnection connection = authenticator(identity)
   128	                    .authenticate(candidate(server.getLocalPort()),
   129	                            new CancellationSignal());
   130	
   131	            assertNotNull(connection);
   132	            connection.close();
   133	            peer.join(5_000);
   134	            assertTrue(!peer.isAlive());
   135	        }
   136	    }
   137	
   138	    private static AdbMessage connectionMessage() {
   139	        return new AdbMessage(
   140	                AdbProtocol.A_CNXN,
   141	                AdbProtocol.A_VERSION,
   142	                AdbProtocol.A_MAXDATA,
   143	                "device::");
   144	    }
   145	
   146	    private static SocketAdbTransportAuthenticator authenticator(
   147	            SharedAdbIdentity identity) {
   148	        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
   149	    }
   150	
   151	    private static NetworkTransportSelector.Candidate candidate(int port)
   152	            throws Exception {
   153	        Constructor<NetworkTransportSelector.Candidate> constructor =
   154	                NetworkTransportSelector.Candidate.class.getDeclaredConstructor(
   155	                        NetworkTransportSelector.Transport.class,
   156	                        String.class,
   157	                        int.class);
   158	        constructor.setAccessible(true);
   159	        return constructor.newInstance(
   160	                NetworkTransportSelector.Transport.TCP_CLASSIC,
   161	                "127.0.0.1",
   162	                port);
   163	    }
   164	
   165	    private static TestIdentity newIdentity() throws Exception {
   166	        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
   167	        generator.initialize(new RSAKeyGenParameterSpec(
   168	                2048,
   169	                RSAKeyGenParameterSpec.F4));
   170	        return new TestIdentity(generator.generateKeyPair());
   171	    }
   172	
   173	    private static final class TestIdentity implements SharedAdbIdentity {
   174	        private final KeyPair keyPair;
   175	
   176	        private TestIdentity(KeyPair keyPair) {
   177	            this.keyPair = keyPair;
   178	        }
   179	
   180	        @Override
   181	        public byte[] signToken(byte[] token) throws java.security.GeneralSecurityException {
   182	            Signature signer = Signature.getInstance("SHA1withRSA");
   183	            signer.initSign(keyPair.getPrivate());
   184	            signer.update(token);
   185	            return signer.sign();
   186	        }
   187	
   188	        @Override
   189	        public byte[] publicKeyForAuthentication() {
   190	            return AdbPublicKeyEncoder.encode(
   191	                    (RSAPublicKey) keyPair.getPublic(),
   192	                    "runtime-test");
   193	        }
   194	
   195	        private RSAPublicKey getPublicKey() {
   196	            return (RSAPublicKey) keyPair.getPublic();
   197	        }
   198	    }
   199	}

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java ==========
     1	package dev.dspaula.ext.runtime.start;
     2	
     3	import android.os.CancellationSignal;
     4	
     5	import androidx.annotation.NonNull;
     6	
     7	import org.junit.Test;
     8	
     9	import dev.dspaula.ext.core.start.StartResult;
    10	
    11	import static org.junit.Assert.assertSame;
    12	
    13	public class ShizukuStartOperationTest {
    14	
    15	    @Test
    16	    public void implementationReceivesCancellationSignalAndReturnsItsResult() {
    17	        CancellationSignal cancellationSignal = new CancellationSignal();
    18	        StartResult expected = StartResult.started();
    19	
    20	        ShizukuStartOperation operation = new ShizukuStartOperation() {
    21	            @Override
    22	            public StartResult execute(
    23	                    @NonNull CancellationSignal receivedSignal) {
    24	                assertSame(cancellationSignal, receivedSignal);
    25	                return expected;
    26	            }
    27	        };
    28	
    29	        assertSame(expected, operation.execute(cancellationSignal));
    30	    }
    31	}

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java ==========
     1	package dev.dspaula.ext.runtime.start;
     2	
     3	import android.content.Context;
     4	import android.content.ContextWrapper;
     5	import android.content.pm.PackageManager;
     6	import android.os.CancellationSignal;
     7	
     8	import org.junit.Test;
     9	import org.junit.runner.RunWith;
    10	import org.robolectric.RobolectricTestRunner;
    11	import org.robolectric.annotation.Config;
    12	
    13	import java.io.ByteArrayInputStream;
    14	import java.io.ByteArrayOutputStream;
    15	import java.io.InputStream;
    16	import java.io.OutputStream;
    17	import java.util.Collections;
    18	import java.util.List;
    19	
    20	import dev.dspaula.ext.core.start.StartResult;
    21	import dev.dspaula.ext.features.network.AdbMdnsDiscovery;
    22	import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
    23	import dev.dspaula.ext.features.network.NetworkAvailability;
    24	import dev.dspaula.ext.features.network.NetworkPreferences;
    25	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    26	import dev.dspaula.ext.features.network.TcpEndpointProbe;
    27	import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
    28	import dev.dspaula.ext.runtime.shizuku.ShizukuState;
    29	import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
    30	import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
    31	import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
    32	import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
    33	
    34	import static org.junit.Assert.*;
    35	
    36	@RunWith(RobolectricTestRunner.class)
    37	@Config(sdk = 35)
    38	public class NetworkShizukuStartOperationTest {
    39	
    40	    @Test
    41	    public void tcpStartsShizukuWhenNsdIsUnavailable() {
    42	        FakeClient client = new FakeClient();
    43	        FakeConnection connection = new FakeConnection();
    44	        FakeLauncher launcher = new FakeLauncher(client);
    45	
    46	        int[] persistedPort = {0};
    47	        int[] authenticationCount = {0};
    48	
    49	        NetworkPreferences preferences = new NetworkPreferences() {
    50	            @Override public boolean isTcpModeEnabled() { return true; }
    51	            @Override public void setTcpModeEnabled(boolean enabled) { }
    52	            @Override public int getLastAuthenticatedTcpPort() {
    53	                return 37123;
    54	            }
    55	            @Override public void setLastAuthenticatedTcpPort(int port) {
    56	                persistedPort[0] = port;
    57	            }
    58	            @Override public void clearLastAuthenticatedTcpPort() {
    59	                persistedPort[0] = 0;
    60	            }
    61	        };
    62	
    63	        AndroidNsdMdnsDiscovery unavailableNsd =
    64	                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());
    65	
    66	        NetworkTransportSelector selector = new NetworkTransportSelector(
    67	                preferences,
    68	                new NetworkAvailability() {
    69	                    @Override public boolean isNetworkAvailable() {
    70	                        return true;
    71	                    }
    72	                    @Override public boolean isWifiConnected() {
    73	                        return true;
    74	                    }
    75	                    @Override public boolean isMulticastDiscoveryAvailable() {
    76	                        return true;
    77	                    }
    78	                },
    79	                (host, port, timeout, signal) -> {
    80	                    assertEquals("127.0.0.1", host);
    81	                    assertEquals(37123, port);
    82	                    return true;
    83	                },
    84	                unavailableNsd);
    85	
    86	        NetworkShizukuStartOperation operation =
    87	                new NetworkShizukuStartOperation(
    88	                        client,
    89	                        selector,
    90	                        (candidate, signal) -> {
    91	                            authenticationCount[0]++;
    92	                            assertEquals(
    93	                                    NetworkTransportSelector.Transport.TCP_CLASSIC,
    94	                                    candidate.getTransport());
    95	                            assertEquals("127.0.0.1", candidate.getHost());
    96	                            assertEquals(37123, candidate.getPort());
    97	                            return connection;
    98	                        },
    99	                        launcher,
   100	                        "127.0.0.1");
   101	
   102	        StartResult result = operation.execute(new CancellationSignal());
   103	
   104	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   105	        assertEquals(1, authenticationCount[0]);
   106	        assertEquals(1, launcher.launchCount);
   107	        assertEquals(1, connection.closeCount);
   108	        assertEquals(37123, persistedPort[0]);
   109	        assertTrue(client.isBinderAlive());
   110	        assertEquals(0, client.listenerCount());
   111	    }
   112	
   113	    @Test
   114	    public void returnsStructuredRetryableFailureWhenNoTransportIsAvailable() {
   115	        FakeClient client = new FakeClient();
   116	        FakeLauncher launcher = new FakeLauncher(client);
   117	
   118	        NetworkPreferences preferences = new NetworkPreferences() {
   119	            @Override public boolean isTcpModeEnabled() { return false; }
   120	            @Override public void setTcpModeEnabled(boolean enabled) { }
   121	            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
   122	            @Override public void setLastAuthenticatedTcpPort(int port) { }
   123	            @Override public void clearLastAuthenticatedTcpPort() { }
   124	        };
   125	
   126	        AndroidNsdMdnsDiscovery unavailableNsd =
   127	                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());
   128	
   129	        NetworkTransportSelector selector = new NetworkTransportSelector(
   130	                preferences,
   131	                new NetworkAvailability() {
   132	                    @Override public boolean isNetworkAvailable() {
   133	                        return true;
   134	                    }
   135	                    @Override public boolean isWifiConnected() {
   136	                        return true;
   137	                    }
   138	                    @Override public boolean isMulticastDiscoveryAvailable() {
   139	                        return true;
   140	                    }
   141	                },
   142	                (host, port, timeout, signal) -> {
   143	                    fail("TCP probe must not run when TCP mode is disabled");
   144	                    return false;
   145	                },
   146	                unavailableNsd);
   147	
   148	        NetworkShizukuStartOperation operation =
   149	                new NetworkShizukuStartOperation(
   150	                        client,
   151	                        selector,
   152	                        (candidate, signal) -> {
   153	                            fail("Authentication must not run without candidates");
   154	                            return new FakeConnection();
   155	                        },
   156	                        launcher,
   157	                        "127.0.0.1");
   158	
   159	        StartResult result = operation.execute(new CancellationSignal());
   160	
   161	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   162	        assertNotNull(result.getError());
   163	        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
   164	        assertEquals(0, launcher.launchCount);
   165	        assertEquals(0, client.listenerCount());
   166	    }
   167	
   168	    private static final class ContextWithoutNsd extends ContextWrapper {
   169	
   170	        ContextWithoutNsd() {
   171	            super(null);
   172	        }
   173	
   174	        @Override
   175	        public Context getApplicationContext() {
   176	            return this;
   177	        }
   178	
   179	        @Override
   180	        public Object getSystemService(String name) {
   181	            return null;
   182	        }
   183	    }
   184	
   185	    @Test
   186	    public void launchesAndConfirmsBinderThenClosesConnection() {
   187	        FakeClient client = new FakeClient();
   188	        FakeConnection connection = new FakeConnection();
   189	        FakeLauncher launcher = new FakeLauncher(client);
   190	
   191	        NetworkShizukuStartOperation operation = createOperation(
   192	                client,
   193	                (candidate, signal) -> connection,
   194	                launcher);
   195	
   196	        StartResult result = operation.execute(new CancellationSignal());
   197	
   198	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   199	        assertEquals(1, launcher.launchCount);
   200	        assertEquals(1, connection.closeCount);
   201	        assertTrue(client.isBinderAlive());
   202	        assertEquals(0, client.listenerCount());
   203	        assertEquals("launch", launcher.lastEvent);
   204	    }
   205	
   206	    @Test
   207	    public void alreadyRunningDoesNotAuthenticateOrLaunch() {
   208	        FakeClient client = new FakeClient();
   209	        client.binderAlive = true;
   210	
   211	        FakeConnection connection = new FakeConnection();
   212	        FakeLauncher launcher = new FakeLauncher(client);
   213	
   214	        NetworkShizukuStartOperation operation = createOperation(
   215	                client,
   216	                (candidate, signal) -> {
   217	                    fail("Authentication must not run when Binder is alive");
   218	                    return connection;
   219	                },
   220	                launcher);
   221	
   222	        StartResult result = operation.execute(new CancellationSignal());
   223	
   224	        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
   225	        assertEquals(0, launcher.launchCount);
   226	        assertEquals(0, connection.closeCount);
   227	    }
   228	
   229	    @Test
   230	    public void authenticationFailureDoesNotLaunchOrPersistSuccessfulConnection() {
   231	        FakeClient client = new FakeClient();
   232	        FakeLauncher launcher = new FakeLauncher(client);
   233	
   234	        NetworkShizukuStartOperation operation = createOperation(
   235	                client,
   236	                (candidate, signal) -> {
   237	                    throw new AdbOperationException(
   238	                            "ADB_AUTH_FAILED", "Authentication rejected", true);
   239	                },
   240	                launcher);
   241	
   242	        StartResult result = operation.execute(new CancellationSignal());
   243	
   244	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   245	        assertEquals("ADB_AUTH_FAILED", result.getError().getCode());
   246	        assertEquals(0, launcher.launchCount);
   247	    }
   248	
   249	    @Test
   250	    public void cancelledOperationDoesNotStartClientOrAuthenticate() {
   251	        FakeClient client = new FakeClient();
   252	        FakeLauncher launcher = new FakeLauncher(client);
   253	        CancellationSignal cancellation = new CancellationSignal();
   254	        cancellation.cancel();
   255	
   256	        NetworkShizukuStartOperation operation = createOperation(
   257	                client,
   258	                (candidate, signal) -> {
   259	                    fail("Authentication must not run after cancellation");
   260	                    return new FakeConnection();
   261	                },
   262	                launcher);
   263	
   264	        StartResult result = operation.execute(cancellation);
   265	
   266	        assertEquals(StartResult.Status.CANCELLED, result.getStatus());
   267	        assertFalse(client.started);
   268	        assertEquals(0, launcher.launchCount);
   269	    }
   270	
   271	    @Test
   272	    public void launcherFailureClosesAuthenticatedConnection() {
   273	        FakeClient client = new FakeClient();
   274	        FakeConnection connection = new FakeConnection();
   275	
   276	        AdbServerLauncher failingLauncher = (authenticated, signal) -> {
   277	            assertSame(connection, authenticated);
   278	            throw new AdbOperationException(
   279	                    "ADB_SERVER_LAUNCH_FAILED", "Shell launch failed", true);
   280	        };
   281	
   282	        NetworkShizukuStartOperation operation = createOperation(
   283	                client,
   284	                (candidate, signal) -> connection,
   285	                failingLauncher);
   286	
   287	        StartResult result = operation.execute(new CancellationSignal());
   288	
   289	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   290	        assertEquals("ADB_SERVER_LAUNCH_FAILED", result.getError().getCode());
   291	        assertEquals(1, connection.closeCount);
   292	        assertFalse(client.isBinderAlive());
   293	        assertEquals(0, client.listenerCount());
   294	    }
   295	
   296	
   297	    @Test
   298	    public void tcpSuccessDoesNotPrepareOrDiscoverWireless() {
   299	        FakeClient client = new FakeClient();
   300	        FakeConnection connection = new FakeConnection();
   301	        FakeLauncher launcher = new FakeLauncher(client);
   302	        int[] prepareCount = {0};
   303	        int[] discoveryCount = {0};
   304	
   305	        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
   306	                Collections.singletonList(
   307	                        new AdbMdnsDiscovery.Endpoint("192.168.1.20", 37123)),
   308	                () -> discoveryCount[0]++);
   309	
   310	        NetworkTransportSelector selector = createSelector(
   311	                true, true, (host, port, timeout, signal) -> true, mdns);
   312	
   313	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   314	                client, selector,
   315	                (candidate, signal) -> {
   316	                    assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
   317	                            candidate.getTransport());
   318	                    return connection;
   319	                },
   320	                launcher, "127.0.0.1",
   321	                signal -> prepareCount[0]++);
   322	
   323	        StartResult result = operation.execute(new CancellationSignal());
   324	
   325	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   326	        assertEquals(0, prepareCount[0]);
   327	        assertEquals(0, discoveryCount[0]);
   328	        assertEquals(1, launcher.launchCount);
   329	        assertEquals(1, connection.closeCount);
   330	    }
   331	
   332	    @Test
   333	    public void tcpAuthenticationFailurePreparesThenFallsBackToWirelessTls() {
   334	        FakeClient client = new FakeClient();
   335	        FakeConnection connection = new FakeConnection();
   336	        FakeLauncher launcher = new FakeLauncher(client);
   337	        List<String> events = new java.util.ArrayList<>();
   338	
   339	        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
   340	                Collections.singletonList(
   341	                        new AdbMdnsDiscovery.Endpoint("192.168.1.30", 45678)),
   342	                () -> events.add("mdns"));
   343	
   344	        NetworkTransportSelector selector = createSelector(
   345	                true, true, (host, port, timeout, signal) -> true, mdns);
   346	
   347	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   348	                client, selector,
   349	                (candidate, signal) -> {
   350	                    if (candidate.getTransport()
   351	                            == NetworkTransportSelector.Transport.TCP_CLASSIC) {
   352	                        events.add("tcp-auth");
   353	                        throw new AdbOperationException(
   354	                                "ADB_AUTH_FAILED", "TCP authentication rejected", true);
   355	                    }
   356	
   357	                    events.add("wireless-auth");
   358	                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
   359	                            candidate.getTransport());
   360	                    assertEquals("192.168.1.30", candidate.getHost());
   361	                    assertEquals(45678, candidate.getPort());
   362	                    return connection;
   363	                },
   364	                launcher, "127.0.0.1",
   365	                signal -> events.add("prepare"));
   366	
   367	        StartResult result = operation.execute(new CancellationSignal());
   368	
   369	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   370	        assertEquals(4, events.size());
   371	        assertEquals("tcp-auth", events.get(0));
   372	        assertEquals("prepare", events.get(1));
   373	        assertEquals("mdns", events.get(2));
   374	        assertEquals("wireless-auth", events.get(3));
   375	        assertEquals(1, launcher.launchCount);
   376	        assertEquals(1, connection.closeCount);
   377	    }
   378	
   379	    @Test
   380	    public void unavailableLocalNetworkDoesNotPrepareOrDiscoverWireless() {
   381	        FakeClient client = new FakeClient();
   382	        FakeLauncher launcher = new FakeLauncher(client);
   383	        int[] prepareCount = {0};
   384	        int[] discoveryCount = {0};
   385	
   386	        NetworkTransportSelector selector = createSelector(
   387	                false, false,
   388	                (host, port, timeout, signal) -> {
   389	                    fail("TCP probe must not run when TCP mode is disabled");
   390	                    return false;
   391	                },
   392	                mdnsWithEndpoints(Collections.emptyList(),
   393	                        () -> discoveryCount[0]++));
   394	
   395	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   396	                client, selector,
   397	                (candidate, signal) -> {
   398	                    fail("No candidate should be authenticated");
   399	                    return new FakeConnection();
   400	                },
   401	                launcher, "127.0.0.1",
   402	                signal -> prepareCount[0]++);
   403	
   404	        StartResult result = operation.execute(new CancellationSignal());
   405	
   406	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   407	        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
   408	        assertEquals(0, prepareCount[0]);
   409	        assertEquals(0, discoveryCount[0]);
   410	        assertEquals(0, launcher.launchCount);
   411	    }
   412	
   413	    @Test
   414	    public void wirelessFallbackRunsWhenTcpHasNoCandidate() {
   415	        FakeClient client = new FakeClient();
   416	        FakeConnection connection = new FakeConnection();
   417	        FakeLauncher launcher = new FakeLauncher(client);
   418	        int[] prepareCount = {0};
   419	        int[] authenticationCount = {0};
   420	
   421	        NetworkTransportSelector selector = createSelector(
   422	                false, true,
   423	                (host, port, timeout, signal) -> false,
   424	                mdnsWithEndpoints(
   425	                        Collections.singletonList(
   426	                                new AdbMdnsDiscovery.Endpoint("192.168.1.40", 45679)),
   427	                        () -> { }));
   428	
   429	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   430	                client, selector,
   431	                (candidate, signal) -> {
   432	                    authenticationCount[0]++;
   433	                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
   434	                            candidate.getTransport());
   435	                    return connection;
   436	                },
   437	                launcher, "127.0.0.1",
   438	                signal -> prepareCount[0]++);
   439	
   440	        StartResult result = operation.execute(new CancellationSignal());
   441	
   442	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   443	        assertEquals(1, prepareCount[0]);
   444	        assertEquals(1, authenticationCount[0]);
   445	        assertEquals(1, launcher.launchCount);
   446	        assertEquals(1, connection.closeCount);
   447	    }
   448	
   449	    @Test
   450	    public void wirelessDiscoveryContinuesWhenPreparationFails() {
   451	        FakeClient client = new FakeClient();
   452	        FakeConnection connection = new FakeConnection();
   453	        FakeLauncher launcher = new FakeLauncher(client);
   454	        int[] discoveryCount = {0};
   455	
   456	        NetworkTransportSelector selector = createSelector(
   457	                false, true,
   458	                (host, port, timeout, signal) -> false,
   459	                mdnsWithEndpoints(
   460	                        Collections.singletonList(
   461	                                new AdbMdnsDiscovery.Endpoint("192.168.1.50", 45680)),
   462	                        () -> discoveryCount[0]++));
   463	
   464	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   465	                client, selector,
   466	                (candidate, signal) -> {
   467	                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
   468	                            candidate.getTransport());
   469	                    return connection;
   470	                },
   471	                launcher, "127.0.0.1",
   472	                signal -> {
   473	                    throw new AdbOperationException(
   474	                            "ADB_WIFI_ENABLE_FAILED", "Could not enable Wireless", true);
   475	                });
   476	
   477	        StartResult result = operation.execute(new CancellationSignal());
   478	
   479	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   480	        assertEquals(1, discoveryCount[0]);
   481	        assertEquals(1, launcher.launchCount);
   482	        assertEquals(1, connection.closeCount);
   483	    }
   484	
   485	    private static NetworkTransportSelector createSelector(
   486	            boolean tcpEnabled,
   487	            boolean wirelessAvailable,
   488	            TcpEndpointProbe probe,
   489	            AdbMdnsDiscovery mdns) {
   490	
   491	        NetworkPreferences preferences = new NetworkPreferences() {
   492	            @Override public boolean isTcpModeEnabled() { return tcpEnabled; }
   493	            @Override public void setTcpModeEnabled(boolean enabled) { }
   494	            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
   495	            @Override public void setLastAuthenticatedTcpPort(int port) { }
   496	            @Override public void clearLastAuthenticatedTcpPort() { }
   497	        };
   498	
   499	        NetworkAvailability availability = new NetworkAvailability() {
   500	            @Override public boolean isNetworkAvailable() {
   501	                return wirelessAvailable;
   502	            }
   503	            @Override public boolean isWifiConnected() {
   504	                return wirelessAvailable;
   505	            }
   506	            @Override public boolean isMulticastDiscoveryAvailable() {
   507	                return wirelessAvailable;
   508	            }
   509	        };
   510	
   511	        return new NetworkTransportSelector(preferences, availability, probe, mdns);
   512	    }
   513	
   514	    private static AdbMdnsDiscovery mdnsWithEndpoints(
   515	            List<AdbMdnsDiscovery.Endpoint> endpoints,
   516	            Runnable onConnectionDiscovery) {
   517	        return new AdbMdnsDiscovery() {
   518	            @Override
   519	            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
   520	                return Collections.emptyList();
   521	            }
   522	
   523	            @Override
   524	            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
   525	                onConnectionDiscovery.run();
   526	                return endpoints;
   527	            }
   528	        };
   529	    }
   530	
   531	    private static NetworkShizukuStartOperation createOperation(
   532	            FakeClient client,
   533	            AdbTransportAuthenticator authenticator,
   534	            AdbServerLauncher launcher) {
   535	
   536	        NetworkPreferences preferences = new NetworkPreferences() {
   537	            @Override public boolean isTcpModeEnabled() { return true; }
   538	            @Override public void setTcpModeEnabled(boolean enabled) { }
   539	            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
   540	            @Override public void setLastAuthenticatedTcpPort(int port) { }
   541	            @Override public void clearLastAuthenticatedTcpPort() { }
   542	        };
   543	
   544	        NetworkAvailability availability = new NetworkAvailability() {
   545	            @Override public boolean isNetworkAvailable() { return true; }
   546	            @Override public boolean isWifiConnected() { return true; }
   547	            @Override public boolean isMulticastDiscoveryAvailable() { return false; }
   548	        };
   549	
   550	        TcpEndpointProbe probe = (host, port, timeout, signal) -> true;
   551	
   552	        AdbMdnsDiscovery mdns = new AdbMdnsDiscovery() {
   553	            @Override
   554	            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
   555	                return Collections.emptyList();
   556	            }
   557	
   558	            @Override
   559	            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
   560	                return Collections.emptyList();
   561	            }
   562	        };
   563	
   564	        NetworkTransportSelector selector = new NetworkTransportSelector(
   565	                preferences, availability, probe, mdns);
   566	
   567	        return new NetworkShizukuStartOperation(
   568	                client, selector, authenticator, launcher, "127.0.0.1");
   569	    }
   570	
   571	    private static final class FakeClient implements ShizukuClient {
   572	        boolean started;
   573	        boolean binderAlive;
   574	        private ShizukuClient.Listener listener;
   575	
   576	        @Override public void start() { started = true; }
   577	        @Override public ShizukuState getState() {
   578	            return binderAlive ? ShizukuState.BINDER_ALIVE : ShizukuState.UNAVAILABLE;
   579	        }
   580	        @Override public boolean isBinderAlive() { return binderAlive; }
   581	        @Override public int checkSelfPermission() { return PackageManager.PERMISSION_DENIED; }
   582	        @Override public int getUid() { return -1; }
   583	        @Override public int getVersion() { return -1; }
   584	        @Override public void requestPermission(int requestCode) { }
   585	        @Override public boolean shouldShowRequestPermissionRationale() { return false; }
   586	
   587	        @Override
   588	        public void addListener(Listener listener) {
   589	            this.listener = listener;
   590	        }
   591	
   592	        @Override
   593	        public boolean removeListener(Listener listener) {
   594	            if (this.listener == listener) {
   595	                this.listener = null;
   596	                return true;
   597	            }
   598	            return false;
   599	        }
   600	
   601	        int listenerCount() {
   602	            return listener == null ? 0 : 1;
   603	        }
   604	
   605	        @Override public void close() { }
   606	    }
   607	
   608	    private static final class FakeConnection implements AuthenticatedAdbConnection {
   609	        int closeCount;
   610	
   611	        @Override public InputStream getInputStream() {
   612	            return new ByteArrayInputStream(new byte[0]);
   613	        }
   614	        @Override public OutputStream getOutputStream() {
   615	            return new ByteArrayOutputStream();
   616	        }
   617	        @Override public int getMaxData() { return 4096; }
   618	        @Override public void close() { closeCount++; }
   619	    }
   620	
   621	    private static final class FakeLauncher implements AdbServerLauncher {
   622	        final FakeClient client;
   623	        int launchCount;
   624	        String lastEvent;
   625	
   626	        FakeLauncher(FakeClient client) {
   627	            this.client = client;
   628	        }
   629	
   630	        @Override
   631	        public void launch(
   632	                AuthenticatedAdbConnection connection,
   633	                CancellationSignal signal) {
   634	            launchCount++;
   635	            lastEvent = "launch";
   636	            client.binderAlive = true;
   637	        }
   638	    }
   639	}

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

========== ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java ==========
     1	package dev.dspaula.ext.app;
     2	
     3	import android.content.Context;
     4	
     5	import androidx.work.Configuration;
     6	
     7	import org.junit.Test;
     8	import org.junit.runner.RunWith;
     9	import org.robolectric.RobolectricTestRunner;
    10	import org.robolectric.RuntimeEnvironment;
    11	import org.robolectric.annotation.Config;
    12	
    13	import static org.junit.Assert.assertNotNull;
    14	import static org.junit.Assert.assertSame;
    15	import static org.junit.Assert.assertThrows;
    16	
    17	@RunWith(RobolectricTestRunner.class)
    18	@Config(sdk = 35)
    19	public class ExtAppCompositionTest {
    20	
    21	    @Test
    22	    public void exposesConfigurationAndEnforcesInitializationContracts() {
    23	        Context context = RuntimeEnvironment.getApplication();
    24	
    25	        ExtAppComposition first = ExtAppComposition.getInstance(context);
    26	        ExtAppComposition second = ExtAppComposition.getInstance(context);
    27	
    28	        assertSame(first, second);
    29	
    30	        Configuration configuration =
    31	                ExtAppComposition.createWorkManagerConfiguration(context);
    32	
    33	        assertNotNull(configuration);
    34	        assertNotNull(configuration.getWorkerFactory());
    35	
    36	        assertThrows(
    37	                IllegalStateException.class,
    38	                first::getRuntime
    39	        );
    40	
    41	        assertThrows(
    42	                IllegalStateException.class,
    43	                first::getAutostartController
    44	        );
    45	
    46	        assertThrows(
    47	                NullPointerException.class,
    48	                () -> first.initialize(null)
    49	        );
    50	    }
    51	}

===== REFERENCIAS DE INTEGRACION Y TESTS =====
manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java
10:import dev.dspaula.ext.app.ExtAppComposition;
40:        ExtAppComposition composition =
41:                ExtAppComposition.getInstance(application);
43:        ShizukuRuntime runtime = composition.getRuntime();
49:        assertSame(runtime, composition.getRuntime());

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
21:public final class NetworkShizukuStartOperation implements ShizukuStartOperation {
34:    public NetworkShizukuStartOperation(
44:    public NetworkShizukuStartOperation(

ext/docs/adr/0003-autostart-posterior-al-reinicio.md
197:por el AccessibilityService de `ext/app/`. Runtime recibirá el código mediante
198:un contrato `PairingCodeProvider`, sin depender directamente del servicio de

ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md
125:4. Solicitar el código de seis dígitos mediante `PairingCodeProvider`.
126:   El proveedor utilizará la captura automática del `AccessibilityService`
155:- `AccessibilityService`: `ext/app/`.
160:El runtime recibirá el código mediante el contrato `PairingCodeProvider`,
161:sin depender directamente del AccessibilityService ni de clases de interfaz.
355:- Declaración del `AccessibilityService` propio para capturar el código de
439:   `PairingCodeProvider`, que utilizará captura automática de la aplicación
520:`AdbPairingClient`, el pairing Wireless automático, `AccessibilityService`
521:en `ext/app/` y la obtención del código mediante `PairingCodeProvider`.
563:- El pairing Wireless será automático mediante `AccessibilityService`,

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
194:                        "ADB_PAIRING_REQUIRED",
259:            if (normalized.contains("CERTIFICATE_UNKNOWN")
260:                    || normalized.contains("SSLV3_ALERT")) {

ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md
103:interacción mediante PairingCodeProvider también deberá estar acotada y
177:- AccessibilityService: pertenece a `ext/app/`; captura el código y no
208:AccessibilityService de `ext/app/`; la introducción manual será solo fallback.
209:Runtime recibirá el código mediante el contrato `PairingCodeProvider`,
260:La operación solicitará el código mediante `PairingCodeProvider` y continuará

ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md
206:| `NetworkShizukuStartOperationTest` | Inicio TCP sin NSD, resultado estructurado sin transportes, confirmación Binder, autenticación, cierre de conexión y cancelación |

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
33: * The runtime obtains the pairing code through PairingCodeProvider; the
34: * application may provide automatic AccessibilityService capture or manual

manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
3:import android.accessibilityservice.AccessibilityService
19:class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
150:                WirelessAdbUnpairAccessibilityService::class.java

manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
9:object ManagerAdbIdentity {

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
201:                val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key

ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
16:import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
96:                new NetworkShizukuStartOperation(

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
70:                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key

manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
2:import dev.dspaula.ext.app.ExtAppComposition
3:import moe.shizuku.manager.adb.ManagerAdbIdentity
21:        get() = ExtAppComposition.createWorkManagerConfiguration(this)
49:        ExtAppComposition.getInstance(this).initialize(ManagerAdbIdentity.key)

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
16:import dev.dspaula.ext.app.ExtAppComposition
45:        ExtAppComposition.getInstance(this)
175:                moe.shizuku.manager.adb.ManagerAdbIdentity.key

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
38:public class NetworkShizukuStartOperationTest {
86:        NetworkShizukuStartOperation operation =
87:                new NetworkShizukuStartOperation(
148:        NetworkShizukuStartOperation operation =
149:                new NetworkShizukuStartOperation(
191:        NetworkShizukuStartOperation operation = createOperation(
214:        NetworkShizukuStartOperation operation = createOperation(
234:        NetworkShizukuStartOperation operation = createOperation(
256:        NetworkShizukuStartOperation operation = createOperation(
282:        NetworkShizukuStartOperation operation = createOperation(
313:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
347:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
395:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
429:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
464:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
531:    private static NetworkShizukuStartOperation createOperation(
567:        return new NetworkShizukuStartOperation(

ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java
23:public final class ExtAppComposition {
28:    private static volatile ExtAppComposition instance;
40:    private ExtAppComposition(Context context) {
57:    public static ExtAppComposition getInstance(Context context) {
58:        ExtAppComposition current = instance;
60:            synchronized (ExtAppComposition.class) {
63:                    current = new ExtAppComposition(context);
165:                    "ExtAppComposition.initialize() has not been called"
171:    public synchronized ShizukuRuntime getRuntime() {

manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
6:import dev.dspaula.ext.app.ExtAppComposition
31:        val controller = ExtAppComposition.getInstance(context).getAutostartController()

ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java
18:                ExtAppComposition.getInstance(context)

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
197:                    moe.shizuku.manager.adb.ManagerAdbIdentity.key

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
37:import dev.dspaula.ext.app.ExtAppComposition
145:            val composition = ExtAppComposition.getInstance(this)
151:            val operation = composition.getRuntime().getStartOperation()

manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt
17:import dev.dspaula.ext.app.ExtAppComposition
62:        val autostartController = ExtAppComposition.getInstance(context).getAutostartController()

ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java
19:public class ExtAppCompositionTest {
25:        ExtAppComposition first = ExtAppComposition.getInstance(context);
26:        ExtAppComposition second = ExtAppComposition.getInstance(context);
31:                ExtAppComposition.createWorkManagerConfiguration(context);
38:                first::getRuntime

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
3:import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService
73:                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
96:                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)
133:                        WirelessAdbUnpairAccessibilityService.cancelNavigation(

manager/src/main/java/moe/shizuku/manager/utils/AppIconCache.kt
38:        val maxMemory = Runtime.getRuntime().maxMemory() / 1024
44:            Runtime.getRuntime().availableProcessors()

manager/src/main/AndroidManifest.xml
175:            android:name=".adb.WirelessAdbUnpairAccessibilityService"
180:                <action android:name="android.accessibilityservice.AccessibilityService" />
    ~/An/Shizuku_Molules    ext-experimental !27 ?13 
