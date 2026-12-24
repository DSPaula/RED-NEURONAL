❯ >....                                                                                                
        manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
    do
        if [[ -f "$f" ]]; then
            echo -e "\n===== $f ====="
            nl -ba "$f"
        fi
    done

    echo "===== RUNTIME SOURCES ====="
    rg -l "NetworkShizukuStartOperation|ShizukuRuntimeFactory|SocketAdbWirelessTlsTransportAuthenticator|AdbTransportAuthenticator|AdbOperationException|ShizukuStartOperation|ExtAppComposition|PairingCodeProvider" ext manager/src/main

    echo "===== RUNTIME IMPLEMENTATIONS ====="
    rg -n -C 5 "NetworkShizukuStartOperation|ShizukuRuntimeFactory|SocketAdbWirelessTlsTransportAuthenticator|AdbTransportAuthenticator|AdbOperationException|ShizukuStartOperation|ExtAppComposition|PairingCodeProvider" ext manager/src/main
} >> "$OUT" 2>&1

cat "$OUT"
===== GIT STATUS =====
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
===== PAIRING / MANAGER =====

===== manager/src/main/AndroidManifest.xml =====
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

===== manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt =====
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
===== RUNTIME SOURCES =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java
ext/docs/adr/0003-autostart-posterior-al-reinicio.md
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
===== RUNTIME IMPLEMENTATIONS =====
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-193-cliente TLS Wireless. Solo cuando no exista una identidad utilizable, haya
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-194-sido revocada o el dispositivo la rechace se iniciará el pairing.
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-195-
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-196-El pairing de primera versión será automático mediante la captura del código
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-197-por el AccessibilityService de `ext/app/`. Runtime recibirá el código mediante
ext/docs/adr/0003-autostart-posterior-al-reinicio.md:198:un contrato `PairingCodeProvider`, sin depender directamente del servicio de
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-199-accesibilidad ni de clases de interfaz. La introducción manual del código
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-200-será únicamente el fallback cuando la captura automática no esté habilitada
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-201-o falle. El usuario deberá abrir la pantalla de pairing del sistema.
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-202-
ext/docs/adr/0003-autostart-posterior-al-reinicio.md-203-Wireless necesita conectividad de red. El trabajo deberá esperar
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-3-import androidx.annotation.NonNull;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-4-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-5-import java.util.Objects;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-6-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-7-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java:8:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-9-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-10-/**
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-11- * Owns the lifecycle of the composed Shizuku runtime.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-12- */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-13-public final class ShizukuRuntime implements AutoCloseable {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-14-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-15-    private final ShizukuClient shizukuClient;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java:16:    private final ShizukuStartOperation startOperation;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-17-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-18-    private boolean closed;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-19-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-20-    ShizukuRuntime(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-21-            @NonNull ShizukuClient shizukuClient,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java:22:            @NonNull ShizukuStartOperation startOperation) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-23-        this.shizukuClient = Objects.requireNonNull(shizukuClient);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-24-        this.startOperation = Objects.requireNonNull(startOperation);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-25-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-26-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-27-    @NonNull
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-29-        ensureOpen();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-30-        return shizukuClient;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-31-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-32-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-33-    @NonNull
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java:34:    public ShizukuStartOperation getStartOperation() {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-35-        ensureOpen();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-36-        return startOperation;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-37-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-38-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java-39-    @Override
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-29-import org.robolectric.RobolectricTestRunner;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-30-import org.robolectric.annotation.Config;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-31-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-32-@RunWith(RobolectricTestRunner.class)
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-33-@Config(sdk = 35)
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java:34:public class SocketAdbTransportAuthenticatorTest {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-35-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-36-    @Test
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-37-    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-38-        TestIdentity identity = newIdentity();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-39-        byte[] token = "adb-token-signature-path".getBytes("UTF-8");
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-141-                AdbProtocol.A_VERSION,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-142-                AdbProtocol.A_MAXDATA,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-143-                "device::");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-144-    }
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-145-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java:146:    private static SocketAdbTransportAuthenticator authenticator(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-147-            SharedAdbIdentity identity) {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java:148:        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-149-    }
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-150-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-151-    private static NetworkTransportSelector.Candidate candidate(int port)
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-152-            throws Exception {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java-153-        Constructor<NetworkTransportSelector.Candidate> constructor =
--
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-120-1. Detectar que la identidad RSA compartida no existe, no es utilizable o
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-121-   es rechazada por el dispositivo para Wireless.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-122-2. Descubrir `_adb-tls-pairing._tcp` mediante mDNS.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-123-3. Esperar a que el usuario abra la pantalla de Android para emparejar un
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-124-   dispositivo mediante código.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md:125:4. Solicitar el código de seis dígitos mediante `PairingCodeProvider`.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-126-   El proveedor utilizará la captura automática del `AccessibilityService`
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-127-   o la entrada manual como fallback.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-128-5. Entregar el código obtenido al `AdbPairingClient`.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-129-6. Completar el handshake TLS de pairing, enviar el código e intercambiar
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-130-   la información pública de la identidad RSA compartida requerida por
--
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-155-- `AccessibilityService`: `ext/app/`.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-156-- La interfaz de captura y entrega del código pertenecerá a la aplicación.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-157-- El cliente de pairing no dependerá directamente de clases Android UI ni
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-158-  del servicio de accesibilidad.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-159-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md:160:El runtime recibirá el código mediante el contrato `PairingCodeProvider`,
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-161-sin depender directamente del AccessibilityService ni de clases de interfaz.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-162-El proveedor separará la obtención del código de su captura automática y de
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-163-la entrada manual. La espera tendrá un límite explícito y respetará la
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-164-cancelación de la operación.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-165-
--
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-421-La lista final de ABI soportadas se documentará a partir del APK real, no
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-422-únicamente de la configuración Gradle.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-423-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-424-## 9. Orquestación de la operación de inicio
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-425-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md:426:`ShizukuStartOperation` será responsable de coordinar el inicio completo:
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-427-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-428-1. Consultar si el Binder ya está disponible.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-429-2. Leer la configuración de transporte, incluido el modo TCP y el último
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-430-   puerto autenticado.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-431-3. Si TCP está habilitado, comprobar el listener del último puerto recordado
--
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-434-4. Si TCP no está disponible, descubrir `_adb-tls-connect._tcp` y conservar
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-435-   el host y puerto del endpoint.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-436-5. Reutilizar la identidad RSA compartida y persistida; si falta o es
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-437-   rechazada, descubrir `_adb-tls-pairing._tcp` y ejecutar el pairing.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-438-6. Si el pairing es necesario, obtener el código mediante
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md:439:   `PairingCodeProvider`, que utilizará captura automática de la aplicación
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-440-   o entrada manual como fallback.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-441-7. Si el pairing es necesario, completarlo y persistir la identidad
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-442-   compartida.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-443-8. Establecer la conexión ADB Wireless.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-444-9. Ejecutar el comando de inicio mediante `shell:`.
--
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-516-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-517-## 11. Relación con ADR 0004
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-518-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-519-ADR 0004 ya incluye en la primera versión el cliente ADB propio,
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-520-`AdbPairingClient`, el pairing Wireless automático, `AccessibilityService`
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md:521:en `ext/app/` y la obtención del código mediante `PairingCodeProvider`.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-522-También establece los contratos de la operación de inicio, la confirmación
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-523-del Binder, la cancelación, los timeouts y la clasificación de resultados.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-524-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-525-Este ADR complementa esas decisiones y concreta los aspectos que ADR 0004
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-526-delegó expresamente a este documento:
--
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-535-  independiente del servidor mediante `:ext:server`.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-536-- La aplicación independiente `:ext:app`, la identidad de paquete, la
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-537-  compatibilidad pública, la ABI y el empaquetado.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-538-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-539-ADR 0005 no sustituye los contratos de ADR 0004. Se mantienen sus decisiones
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md:540:sobre `StartResult`, `OperationError`, `ShizukuStartOperation`, confirmación
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-541-del Binder, cancelación, timeouts y clasificación de errores. Este documento
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-542-detalla la implementación ADB y la distribución del servidor dentro del
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-543-alcance que ADR 0004 le asignó.
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-544-
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md-545-El pairing automático no implica abrir automáticamente Wireless Debugging
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-10-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-11-import dev.dspaula.ext.core.result.OperationError;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-12-import dev.dspaula.ext.core.start.StartResult;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-13-import dev.dspaula.ext.features.network.NetworkTransportSelector;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-14-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:15:import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-16-import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:17:import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-18-import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-19-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-20-/** Coordinates transport selection, ADB authentication, server launch and Binder confirmation. */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:21:public final class NetworkShizukuStartOperation implements ShizukuStartOperation {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-22-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-23-    private static final int TCP_PROBE_TIMEOUT_MILLIS = 2_000;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-24-    private static final long BINDER_TIMEOUT_MILLIS = 15_000;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-25-    private static final long BINDER_POLL_INTERVAL_MILLIS = 50;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-26-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-27-    private final ShizukuClient shizukuClient;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-28-    private final NetworkTransportSelector transportSelector;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:29:    private final AdbTransportAuthenticator authenticator;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-30-    private final AdbServerLauncher serverLauncher;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-31-    private final String tcpHost;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-32-    private final WirelessDebuggingPreparer wirelessDebuggingPreparer;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-33-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:34:    public NetworkShizukuStartOperation(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-35-            @NonNull ShizukuClient shizukuClient,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-36-            @NonNull NetworkTransportSelector transportSelector,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:37:            @NonNull AdbTransportAuthenticator authenticator,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-38-            @NonNull AdbServerLauncher serverLauncher,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-39-            @NonNull String tcpHost) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-40-        this(shizukuClient, transportSelector, authenticator, serverLauncher,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-41-                tcpHost, cancellationSignal -> { });
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-42-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-43-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:44:    public NetworkShizukuStartOperation(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-45-            @NonNull ShizukuClient shizukuClient,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-46-            @NonNull NetworkTransportSelector transportSelector,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:47:            @NonNull AdbTransportAuthenticator authenticator,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-48-            @NonNull AdbServerLauncher serverLauncher,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-49-            @NonNull String tcpHost,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-50-            @NonNull WirelessDebuggingPreparer wirelessDebuggingPreparer) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-51-        this.shizukuClient = Objects.requireNonNull(shizukuClient);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-52-        this.transportSelector = Objects.requireNonNull(transportSelector);
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-85-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-86-            cancellationSignal.throwIfCanceled();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-87-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-88-            // Phase 2: prepare Wireless only when the local network qualifies
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-89-            // and classic TCP did not start Shizuku.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:90:            AdbOperationException preparationError = null;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-91-            if (transportSelector.isWirelessDiscoveryAvailable()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-92-                try {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-93-                    wirelessDebuggingPreparer.prepare(cancellationSignal);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:94:                } catch (AdbOperationException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-95-                    if (cancellationSignal.isCanceled()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-96-                        return StartResult.cancelled();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-97-                    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-98-                    preparationError = exception;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-99-                }
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-152-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-153-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-154-    private AttemptOutcome attemptCandidates(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-155-            List<NetworkTransportSelector.Candidate> candidates,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-156-            CancellationSignal cancellationSignal) throws InterruptedException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:157:        AdbOperationException lastAuthenticationError = null;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-158-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-159-        for (NetworkTransportSelector.Candidate candidate : candidates) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-160-            cancellationSignal.throwIfCanceled();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-161-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-162-            final AuthenticatedAdbConnection connection;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-163-            try {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-164-                connection = Objects.requireNonNull(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-165-                        authenticator.authenticate(candidate, cancellationSignal),
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-166-                        "Authenticator returned a null connection");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:167:            } catch (AdbOperationException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-168-                if (cancellationSignal.isCanceled()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-169-                    return new AttemptOutcome(StartResult.cancelled(), null);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-170-                }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-171-                lastAuthenticationError = exception;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-172-                continue;
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-182-                    return new AttemptOutcome(StartResult.started(), null);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-183-                }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-184-                return new AttemptOutcome(retryable(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-185-                        "BINDER_CONFIRMATION_TIMEOUT",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-186-                        "The server launch completed but its Binder was not confirmed."), null);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:187:            } catch (AdbOperationException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-188-                return new AttemptOutcome(failure(exception), null);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-189-            } finally {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-190-                try {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-191-                    connection.close();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-192-                } catch (RuntimeException ignored) {
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-198-        return new AttemptOutcome(null, lastAuthenticationError);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-199-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-200-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-201-    private static final class AttemptOutcome {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-202-        final StartResult result;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:203:        final AdbOperationException authenticationError;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-204-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:205:        AttemptOutcome(StartResult result, AdbOperationException authenticationError) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-206-            this.result = result;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-207-            this.authenticationError = authenticationError;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-208-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-209-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-210-
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-251-        } finally {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-252-            shizukuClient.removeListener(listener);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-253-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-254-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-255-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java:256:    private static StartResult failure(AdbOperationException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-257-        OperationError error = new OperationError(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-258-                exception.getCode(), exception.getMessage(), exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-259-        return exception.isRetryable()
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-260-                ? StartResult.retryableFailure(error)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java-261-                : StartResult.permanentFailure(error);
--
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-22-Se mantienen las siguientes responsabilidades:
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-23-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-24-- La aplicación es propietaria de la instancia compartida de
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-25-  ShizukuClient.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-26-- ShizukuClient observa el Binder y el estado de permisos.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md:27:- ShizukuStartOperation ejecuta una operación completa de inicio.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-28-- El componente Autostart decide cuándo solicitar el inicio.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-29-- WorkManager ejecuta el trabajo y administra los reintentos.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-30-- FeatureRegistry administra registros de features, no inicia ni activa
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-31-  operaciones.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-32-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md:33:ShizukuStartOperation no debe cerrar ni apropiarse del ciclo de vida
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-34-de la instancia compartida de ShizukuClient.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-35-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-36-## 2. Contrato StartResult
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-37-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-38-StartResult será un modelo inmutable ubicado en:
--
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-73-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-74-La clasificación entre fallo temporal y permanente corresponde a la
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-75-operación de inicio, con información suficiente para que WorkManager
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-76-decida si reintenta.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-77-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md:78:## 3. Contrato ShizukuStartOperation
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-79-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md:80:La interfaz ShizukuStartOperation pertenecerá a:
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-81-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-82-    ext/runtime/start/
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-83-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-84-Su responsabilidad será ejecutar una operación completa de inicio:
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-85-
--
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-98-CancellationSignal pertenece a Android; por tanto, este contrato se
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-99-ubica en runtime y no en core.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-100-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-101-La implementación podrá utilizar una operación bloqueante con timeouts
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-102-acotados, ejecutada en un hilo de trabajo de WorkManager. La espera de
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md:103:interacción mediante PairingCodeProvider también deberá estar acotada y
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-104-ser compatible con el tiempo máximo de ejecución del Worker. No se añadirá
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-105-infraestructura asíncrona adicional sin una necesidad demostrada.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-106-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-107-## 4. Confirmación de Binder
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-108-
--
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-204-TCP. El descubrimiento mDNS identifica un servicio; no establece la conexión
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-205-ADB ni inicia el servidor.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-206-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-207-El pairing automático utilizará la captura del código desde el
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-208-AccessibilityService de `ext/app/`; la introducción manual será solo fallback.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md:209:Runtime recibirá el código mediante el contrato `PairingCodeProvider`,
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-210-sin depender directamente del servicio de accesibilidad ni de clases UI.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-211-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-212-La conexión, autenticación y envío del comando corresponden al cliente ADB.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-213-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-214-### 6.3. Seguridad y robustez
--
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-255-del protocolo o una configuración inválida que el usuario deba corregir,
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-256-podrán producir PERMANENT_FAILURE.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-257-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-258-La necesidad de pairing no se clasificará por sí sola como un fallo
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-259-permanente: representa una interacción necesaria para continuar el inicio.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md:260:La operación solicitará el código mediante `PairingCodeProvider` y continuará
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-261-cuando lo reciba.
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-262-
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-263-La espera tendrá un límite explícito. Si el código no puede obtenerse dentro
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-264-de ese límite o el proveedor está temporalmente indisponible, la operación
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md-265-devolverá `RETRYABLE_FAILURE` con un `OperationError` cuyo código identifique
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-9-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-10-import androidx.annotation.NonNull;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-11-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-12-import java.util.Objects;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-13-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java:14:import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-15-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-16-/**
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-17- * Enables adb_wifi_enabled when needed.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-18- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-19- * It does not change development_settings_enabled, perform pairing,
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-41-        this.settings = Objects.requireNonNull(settings, "settings");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-42-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-43-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-44-    @Override
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-45-    public void prepare(@NonNull CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java:46:            throws AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-47-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-48-        cancellationSignal.throwIfCanceled();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-49-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-50-        int currentValue;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-51-        try {
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-63-            // that Wireless Debugging is off, so let mDNS discovery make its attempt.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-64-            if (!settings.readbackReliable()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-65-                return;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-66-            }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-67-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java:68:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-69-                    "WRITE_SECURE_SETTINGS_REQUIRED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-70-                    "Wireless Debugging is off and Manager cannot write adb_wifi_enabled. "
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-71-                            + "Grant android.permission.WRITE_SECURE_SETTINGS once.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-72-                    false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-73-        }
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-76-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-77-        final boolean written;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-78-        try {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-79-            written = settings.writeEnabled();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-80-        } catch (SecurityException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java:81:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-82-                    "WRITE_SECURE_SETTINGS_REQUIRED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-83-                    "Android refused the adb_wifi_enabled write. "
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-84-                            + "Grant android.permission.WRITE_SECURE_SETTINGS.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-85-                    false,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-86-                    exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-87-        } catch (RuntimeException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java:88:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-89-                    "ADB_WIFI_ENABLE_FAILED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-90-                    "Could not request Android Wireless Debugging.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-91-                    true,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-92-                    exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-93-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-94-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-95-        if (!written) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java:96:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-97-                    "ADB_WIFI_ENABLE_FAILED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-98-                    "Android did not accept the adb_wifi_enabled setting write.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-99-                    true);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-100-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-101-
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-106-            } catch (RuntimeException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-107-                afterWrite = -1;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-108-            }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-109-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-110-            if (afterWrite != 1) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java:111:                throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-112-                        "ADB_WIFI_ENABLE_REJECTED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-113-                        "Android did not keep Wireless Debugging enabled. "
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-114-                                + "Check that the current Wi-Fi network is authorized "
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-115-                                + "in the system Wireless Debugging settings.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java-116-                        true);
--
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-104-cada transporte son condiciones distintas. No deben combinarse en
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-105-una única condición global que descarte transportes independientes.
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-106-
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-107-### 3.3. Operación de inicio
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-108-
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md:109:`ShizukuStartOperation` conservará el contrato de ADR 0004.
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-110-
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-111-Si no existe un transporte utilizable, la operación devolverá un
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-112-`StartResult` estructurado con el `OperationError` correspondiente.
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-113-
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-114-La clasificación será específica del error:
--
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-201-
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-202-| Clase o componente | Cobertura relevante |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-203-| --- | --- |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-204-| `ShizukuRuntimeTest` | Cierre idempotente y reintento después de un fallo de cierre |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-205-| `ShizukuClientImplTest` | Registro y eliminación de callbacks, cambios de Binder, permisos, recuperación y aislamiento de errores de listeners |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md:206:| `NetworkShizukuStartOperationTest` | Inicio TCP sin NSD, resultado estructurado sin transportes, confirmación Binder, autenticación, cierre de conexión y cancelación |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md:207:| `ShizukuStartOperationTest` | Propagación de la señal de cancelación y resultado de la operación |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-208-| `DefaultAdbServerLauncherTest` | Comando de lanzamiento, rutas, escape de argumentos, cancelación y propiedad de la conexión |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md:209:| `SocketAdbTransportAuthenticatorTest` | Autenticación RSA mediante firma y envío de clave pública |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-210-| `AdbIdentityTest` y `AdbPublicKeyEncoderTest` | Persistencia de identidad, protección frente a ciphertext modificado, estructura de clave ADB y validaciones |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-211-| `AdbMessageTest`, `AdbPacketStreamTest` y `AdbStreamClientTest` | Codificación, límites, integridad, lectura fragmentada, handshake, identificadores y cancelación |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-212-| `FeatureRegistryTest` | Registro, consulta, eliminación, concurrencia e inmutabilidad de snapshots |
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-213-
ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md-214-### 6.2. Resultado de ejecución
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-2-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-3-import android.os.CancellationSignal;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-4-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-5-import androidx.annotation.NonNull;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-6-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java:7:import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-8-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-9-/** Prepares Android Wireless Debugging before the TLS mDNS discovery attempt. */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-10-public interface WirelessDebuggingPreparer {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-11-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-12-    void prepare(@NonNull CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java:13:            throws AdbOperationException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java-14-}
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-1-package dev.dspaula.ext.runtime.start;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-2-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-3-import android.os.CancellationSignal;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-4-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java:5:import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-6-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-7-import org.junit.Test;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-8-import org.junit.runner.RunWith;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-9-import org.robolectric.RobolectricTestRunner;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-10-import org.robolectric.annotation.Config;
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-31-    public void disabledSettingWithoutPermissionReturnsSpecificFailure() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-32-        FakeSettings settings = new FakeSettings();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-33-        settings.value = 0;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-34-        settings.permission = false;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-35-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java:36:        AdbOperationException error = assertThrows(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java:37:                AdbOperationException.class,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-38-                () -> new AndroidWirelessDebuggingPreparer(settings)
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-39-                        .prepare(new CancellationSignal()));
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-40-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-41-        assertEquals("WRITE_SECURE_SETTINGS_REQUIRED", error.getCode());
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-42-        assertEquals(0, settings.writeCount);
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-61-        settings.value = 0;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-62-        settings.permission = true;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-63-        settings.writeResult = true;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-64-        settings.changeValueOnWrite = false;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-65-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java:66:        AdbOperationException error = assertThrows(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java:67:                AdbOperationException.class,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-68-                () -> new AndroidWirelessDebuggingPreparer(settings)
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-69-                        .prepare(new CancellationSignal()));
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-70-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-71-        assertEquals("ADB_WIFI_ENABLE_REJECTED", error.getCode());
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java-72-    }
--
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-4-
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-5-/**
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-6- * Evaluates which network transports are eligible for a Shizuku start attempt.
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-7- *
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-8- * <p>This policy does not connect, authenticate, pair or launch the server.
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java:9: * The shared ShizukuStartOperation performs those operations.</p>
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-10- */
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-11-public final class NetworkTransportPolicy {
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-12-
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-13-    private NetworkTransportPolicy() {
ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java-14-        throw new AssertionError("No instances");
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-8-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-9-import dev.dspaula.ext.core.start.StartResult;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-10-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-11-import static org.junit.Assert.assertSame;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-12-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java:13:public class ShizukuStartOperationTest {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-14-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-15-    @Test
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-16-    public void implementationReceivesCancellationSignalAndReturnsItsResult() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-17-        CancellationSignal cancellationSignal = new CancellationSignal();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-18-        StartResult expected = StartResult.started();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-19-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java:20:        ShizukuStartOperation operation = new ShizukuStartOperation() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-21-            @Override
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-22-            public StartResult execute(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-23-                    @NonNull CancellationSignal receivedSignal) {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-24-                assertSame(cancellationSignal, receivedSignal);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java-25-                return expected;
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java-10-public interface AdbServerLauncher {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java-11-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java-12-    void launch(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java-13-            @NonNull AuthenticatedAdbConnection connection,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java-14-            @NonNull CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java:15:            throws AdbOperationException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java-16-}
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-11-import dev.dspaula.ext.features.network.NetworkTransportSelector;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-12-import dev.dspaula.ext.features.network.SharedPreferencesNetworkPreferences;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-13-import dev.dspaula.ext.features.network.SocketTcpEndpointProbe;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-14-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-15-import dev.dspaula.ext.runtime.shizuku.ShizukuClientImpl;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:16:import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:17:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-18-import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:19:import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-20-import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:21:import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:22:import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-23-import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:24:import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:25:import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-26-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-27-/**
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-28- * Creates the production runtime graph for Shizuku startup.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-29- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-30- * The TCP host is deliberately explicit; this factory does not guess a
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-31- * loopback address, interface address or remote endpoint.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-32- */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:33:public final class ShizukuRuntimeFactory {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-34-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-35-    private static final String NETWORK_PREFERENCES =
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-36-            SharedPreferencesNetworkPreferences.PREFERENCES_NAME;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-37-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:38:    private ShizukuRuntimeFactory() {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-39-        throw new AssertionError("No instances");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-40-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-41-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-42-    @NonNull
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-43-    public static ShizukuRuntime create(
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-68-                            new SocketTcpEndpointProbe(),
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-69-                            new AndroidNsdMdnsDiscovery(applicationContext));
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-70-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-71-        ShizukuClient shizukuClient = new ShizukuClientImpl();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-72-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:73:        AdbTransportAuthenticator classicAuthenticator =
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:74:                new SocketAdbTransportAuthenticator(identity);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-75-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:76:        AdbTransportAuthenticator wirelessAuthenticator;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-77-        if (identity instanceof AdbTlsIdentity) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-78-            wirelessAuthenticator =
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:79:                    new SocketAdbWirelessTlsTransportAuthenticator(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-80-                            (AdbTlsIdentity) identity);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-81-        } else {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-82-            wirelessAuthenticator = (candidate, signal) -> {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:83:                throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-84-                        "WIRELESS_TLS_IDENTITY_UNAVAILABLE",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-85-                        "The configured ADB identity does not expose a Wireless TLS context.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-86-                        false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-87-            };
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-88-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-89-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:90:        AdbTransportAuthenticator authenticator =
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:91:                new CompositeAdbTransportAuthenticator(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-92-                        classicAuthenticator,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-93-                        wirelessAuthenticator);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-94-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:95:        ShizukuStartOperation startOperation =
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java:96:                new NetworkShizukuStartOperation(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-97-                        shizukuClient,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-98-                        transportSelector,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-99-                        authenticator,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-100-                        new DefaultAdbServerLauncher(applicationContext),
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java-101-                        tcpHost.trim(),
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-5-import java.util.Objects;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-6-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-7-import dev.dspaula.ext.features.network.NetworkTransportSelector;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-8-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-9-/** Routes each ADB candidate to the authenticator for its actual transport. */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:10:public final class CompositeAdbTransportAuthenticator
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:11:        implements AdbTransportAuthenticator {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-12-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:13:    private final AdbTransportAuthenticator classic;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:14:    private final AdbTransportAuthenticator wireless;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-15-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:16:    public CompositeAdbTransportAuthenticator(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:17:            @NonNull AdbTransportAuthenticator classic,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:18:            @NonNull AdbTransportAuthenticator wireless) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-19-        this.classic = Objects.requireNonNull(classic, "classic");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-20-        this.wireless = Objects.requireNonNull(wireless, "wireless");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-21-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-22-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-23-    @NonNull
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-24-    @Override
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-25-    public AuthenticatedAdbConnection authenticate(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-26-            @NonNull NetworkTransportSelector.Candidate candidate,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-27-            @NonNull android.os.CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:28:            throws AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-29-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-30-        Objects.requireNonNull(candidate, "candidate");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-31-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-32-        switch (candidate.getTransport()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-33-            case TCP_CLASSIC:
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-34-                return classic.authenticate(candidate, cancellationSignal);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-35-            case WIRELESS_TLS:
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-36-                return wireless.authenticate(candidate, cancellationSignal);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-37-            default:
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java:38:                throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-39-                        "UNSUPPORTED_ADB_TRANSPORT",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-40-                        "The selected ADB transport is not supported.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-41-                        false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-42-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java-43-    }
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-10- * Authenticates an ADB transport candidate.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-11- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-12- * <p>Implementations must complete the actual ADB authentication handshake.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-13- * Endpoint reachability alone must never produce an authenticated connection.</p>
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-14- */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java:15:public interface AdbTransportAuthenticator {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-16-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-17-    @NonNull
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-18-    AuthenticatedAdbConnection authenticate(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-19-            @NonNull NetworkTransportSelector.Candidate candidate,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-20-            @NonNull CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java:21:            throws AdbOperationException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java-22-}
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-19-/**
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-20- * Performs the ADB classic TCP CNXN/AUTH handshake.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-21- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-22- * Wireless TLS and A_STLS are deliberately not handled here.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-23- */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:24:public final class SocketAdbTransportAuthenticator
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:25:        implements AdbTransportAuthenticator {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-26-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-27-    private static final int DEFAULT_CONNECT_TIMEOUT_MILLIS = 5_000;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-28-    private static final int DEFAULT_READ_TIMEOUT_MILLIS = 30_000;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-29-    private static final String HOST_BANNER = "host::";
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-30-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-31-    private final SharedAdbIdentity identity;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-32-    private final int connectTimeoutMillis;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-33-    private final int readTimeoutMillis;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-34-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:35:    public SocketAdbTransportAuthenticator(@NonNull SharedAdbIdentity identity) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-36-        this(identity,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-37-                DEFAULT_CONNECT_TIMEOUT_MILLIS,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-38-                DEFAULT_READ_TIMEOUT_MILLIS);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-39-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-40-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:41:    public SocketAdbTransportAuthenticator(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-42-            @NonNull SharedAdbIdentity identity,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-43-            int connectTimeoutMillis,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-44-            int readTimeoutMillis) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-45-        this.identity = Objects.requireNonNull(identity, "identity");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-46-        if (connectTimeoutMillis <= 0 || readTimeoutMillis <= 0) {
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-53-    @NonNull
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-54-    @Override
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-55-    public AuthenticatedAdbConnection authenticate(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-56-            @NonNull NetworkTransportSelector.Candidate candidate,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-57-            @NonNull CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:58:            throws AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-59-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-60-        Objects.requireNonNull(candidate, "candidate");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-61-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-62-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-63-        if (candidate.getTransport()
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-64-                != NetworkTransportSelector.Transport.TCP_CLASSIC) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:65:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-66-                    "WIRELESS_TLS_NOT_IMPLEMENTED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-67-                    "This authenticator supports classic ADB TCP only.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-68-                    true);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-69-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-70-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-71-        if (candidate.getHost().trim().isEmpty()
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-72-                || candidate.getPort() < 1
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-73-                || candidate.getPort() > 65535) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:74:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-75-                    "INVALID_ADB_ENDPOINT",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-76-                    "The ADB TCP endpoint is invalid.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-77-                    false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-78-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-79-
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-124-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-125-            byte[] signature;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-126-            try {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-127-                signature = identity.signToken(response.getData());
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-128-            } catch (GeneralSecurityException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:129:                throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-130-                        "ADB_RSA_SIGNING_FAILED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-131-                        "The ADB challenge could not be signed.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-132-                        false,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-133-                        exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-134-            }
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-169-            int maxData = validateConnection(response);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-170-            authenticated = true;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-171-            return new SocketAuthenticatedAdbConnection(socket, maxData);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-172-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-173-        } catch (android.os.OperationCanceledException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:174:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-175-                    "ADB_AUTHENTICATION_CANCELLED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-176-                    "ADB authentication was cancelled.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-177-                    true,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-178-                    exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:179:        } catch (AdbOperationException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-180-            throw exception;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-181-        } catch (IOException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-182-            if (cancellationSignal.isCanceled()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:183:                throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-184-                        "ADB_AUTHENTICATION_CANCELLED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-185-                        "ADB authentication was cancelled.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-186-                        true,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-187-                        exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-188-            }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:189:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-190-                    "ADB_CONNECTION_FAILED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-191-                    "Could not establish or complete the ADB TCP connection.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-192-                    true,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-193-                    exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-194-        } finally {
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-204-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-205-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-206-    private static AdbMessage readRequired(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-207-            AdbPacketReader reader,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-208-            CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:209:            throws IOException, AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-210-        cancellationSignal.throwIfCanceled();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-211-        AdbMessage message = reader.read();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-212-        cancellationSignal.throwIfCanceled();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-213-        if (message == null) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-214-            throw new IOException("ADB peer closed the connection during handshake");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-215-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-216-        return message;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-217-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-218-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-219-    private static void requireAuthToken(AdbMessage message)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:220:            throws AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-221-        if (message.getCommand() != AdbProtocol.A_AUTH
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-222-                || message.getArg0() != AdbProtocol.ADB_AUTH_TOKEN
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-223-                || message.getDataLength() == 0) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-224-            throw protocolFailure(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-225-                    "Expected an ADB AUTH TOKEN challenge from the peer.");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-226-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-227-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-228-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-229-    private static int validateConnection(AdbMessage message)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:230:            throws AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-231-        if (message.getArg0() <= 0 || message.getArg1() <= 0) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-232-            throw protocolFailure("The ADB CNXN response contains invalid limits.");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-233-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-234-        return Math.min(message.getArg1(), AdbProtocol.A_MAXDATA);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-235-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-236-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:237:    private static AdbOperationException protocolFailure(String message) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java:238:        return new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-239-                "ADB_PROTOCOL_ERROR",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-240-                message,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-241-                false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-242-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java-243-}
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-30-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-31-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-32-    @Override
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-33-    public void launch(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-34-            AuthenticatedAdbConnection connection,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java:35:            CancellationSignal cancellationSignal) throws AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-36-        Objects.requireNonNull(connection, "connection");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-37-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-38-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-39-        if (cancellationSignal.isCanceled()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-40-            throw new OperationCanceledException("ADB server launch canceled");
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-53-                // Server startup output is intentionally not retained.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-54-            });
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-55-        } catch (OperationCanceledException e) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-56-            throw e;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-57-        } catch (IOException | IllegalArgumentException e) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java:58:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-59-                    ERROR_CODE,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-60-                    "Unable to launch the Shizuku server through ADB",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-61-                    true,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-62-                    e);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java-63-        }
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-24-import dev.dspaula.ext.features.network.NetworkPreferences;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-25-import dev.dspaula.ext.features.network.NetworkTransportSelector;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-26-import dev.dspaula.ext.features.network.TcpEndpointProbe;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-27-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-28-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:29:import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-30-import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:31:import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-32-import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-33-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-34-import static org.junit.Assert.*;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-35-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-36-@RunWith(RobolectricTestRunner.class)
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-37-@Config(sdk = 35)
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:38:public class NetworkShizukuStartOperationTest {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-39-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-40-    @Test
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-41-    public void tcpStartsShizukuWhenNsdIsUnavailable() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-42-        FakeClient client = new FakeClient();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-43-        FakeConnection connection = new FakeConnection();
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-81-                    assertEquals(37123, port);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-82-                    return true;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-83-                },
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-84-                unavailableNsd);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-85-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:86:        NetworkShizukuStartOperation operation =
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:87:                new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-88-                        client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-89-                        selector,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-90-                        (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-91-                            authenticationCount[0]++;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-92-                            assertEquals(
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-143-                    fail("TCP probe must not run when TCP mode is disabled");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-144-                    return false;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-145-                },
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-146-                unavailableNsd);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-147-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:148:        NetworkShizukuStartOperation operation =
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:149:                new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-150-                        client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-151-                        selector,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-152-                        (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-153-                            fail("Authentication must not run without candidates");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-154-                            return new FakeConnection();
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-186-    public void launchesAndConfirmsBinderThenClosesConnection() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-187-        FakeClient client = new FakeClient();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-188-        FakeConnection connection = new FakeConnection();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-189-        FakeLauncher launcher = new FakeLauncher(client);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-190-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:191:        NetworkShizukuStartOperation operation = createOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-192-                client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-193-                (candidate, signal) -> connection,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-194-                launcher);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-195-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-196-        StartResult result = operation.execute(new CancellationSignal());
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-209-        client.binderAlive = true;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-210-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-211-        FakeConnection connection = new FakeConnection();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-212-        FakeLauncher launcher = new FakeLauncher(client);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-213-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:214:        NetworkShizukuStartOperation operation = createOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-215-                client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-216-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-217-                    fail("Authentication must not run when Binder is alive");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-218-                    return connection;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-219-                },
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-229-    @Test
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-230-    public void authenticationFailureDoesNotLaunchOrPersistSuccessfulConnection() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-231-        FakeClient client = new FakeClient();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-232-        FakeLauncher launcher = new FakeLauncher(client);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-233-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:234:        NetworkShizukuStartOperation operation = createOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-235-                client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-236-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:237:                    throw new AdbOperationException(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-238-                            "ADB_AUTH_FAILED", "Authentication rejected", true);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-239-                },
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-240-                launcher);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-241-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-242-        StartResult result = operation.execute(new CancellationSignal());
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-251-        FakeClient client = new FakeClient();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-252-        FakeLauncher launcher = new FakeLauncher(client);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-253-        CancellationSignal cancellation = new CancellationSignal();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-254-        cancellation.cancel();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-255-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:256:        NetworkShizukuStartOperation operation = createOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-257-                client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-258-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-259-                    fail("Authentication must not run after cancellation");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-260-                    return new FakeConnection();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-261-                },
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-273-        FakeClient client = new FakeClient();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-274-        FakeConnection connection = new FakeConnection();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-275-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-276-        AdbServerLauncher failingLauncher = (authenticated, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-277-            assertSame(connection, authenticated);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:278:            throw new AdbOperationException(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-279-                    "ADB_SERVER_LAUNCH_FAILED", "Shell launch failed", true);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-280-        };
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-281-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:282:        NetworkShizukuStartOperation operation = createOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-283-                client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-284-                (candidate, signal) -> connection,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-285-                failingLauncher);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-286-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-287-        StartResult result = operation.execute(new CancellationSignal());
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-308-                () -> discoveryCount[0]++);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-309-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-310-        NetworkTransportSelector selector = createSelector(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-311-                true, true, (host, port, timeout, signal) -> true, mdns);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-312-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:313:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-314-                client, selector,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-315-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-316-                    assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-317-                            candidate.getTransport());
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-318-                    return connection;
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-342-                () -> events.add("mdns"));
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-343-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-344-        NetworkTransportSelector selector = createSelector(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-345-                true, true, (host, port, timeout, signal) -> true, mdns);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-346-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:347:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-348-                client, selector,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-349-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-350-                    if (candidate.getTransport()
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-351-                            == NetworkTransportSelector.Transport.TCP_CLASSIC) {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-352-                        events.add("tcp-auth");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:353:                        throw new AdbOperationException(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-354-                                "ADB_AUTH_FAILED", "TCP authentication rejected", true);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-355-                    }
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-356-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-357-                    events.add("wireless-auth");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-358-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-390-                    return false;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-391-                },
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-392-                mdnsWithEndpoints(Collections.emptyList(),
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-393-                        () -> discoveryCount[0]++));
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-394-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:395:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-396-                client, selector,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-397-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-398-                    fail("No candidate should be authenticated");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-399-                    return new FakeConnection();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-400-                },
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-424-                mdnsWithEndpoints(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-425-                        Collections.singletonList(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-426-                                new AdbMdnsDiscovery.Endpoint("192.168.1.40", 45679)),
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-427-                        () -> { }));
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-428-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:429:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-430-                client, selector,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-431-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-432-                    authenticationCount[0]++;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-433-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-434-                            candidate.getTransport());
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-459-                mdnsWithEndpoints(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-460-                        Collections.singletonList(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-461-                                new AdbMdnsDiscovery.Endpoint("192.168.1.50", 45680)),
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-462-                        () -> discoveryCount[0]++));
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-463-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:464:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-465-                client, selector,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-466-                (candidate, signal) -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-467-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-468-                            candidate.getTransport());
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-469-                    return connection;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-470-                },
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-471-                launcher, "127.0.0.1",
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-472-                signal -> {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:473:                    throw new AdbOperationException(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-474-                            "ADB_WIFI_ENABLE_FAILED", "Could not enable Wireless", true);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-475-                });
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-476-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-477-        StartResult result = operation.execute(new CancellationSignal());
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-478-
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-526-                return endpoints;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-527-            }
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-528-        };
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-529-    }
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-530-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:531:    private static NetworkShizukuStartOperation createOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-532-            FakeClient client,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:533:            AdbTransportAuthenticator authenticator,
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-534-            AdbServerLauncher launcher) {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-535-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-536-        NetworkPreferences preferences = new NetworkPreferences() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-537-            @Override public boolean isTcpModeEnabled() { return true; }
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-538-            @Override public void setTcpModeEnabled(boolean enabled) { }
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-562-        };
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-563-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-564-        NetworkTransportSelector selector = new NetworkTransportSelector(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-565-                preferences, availability, probe, mdns);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-566-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java:567:        return new NetworkShizukuStartOperation(
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-568-                client, selector, authenticator, launcher, "127.0.0.1");
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-569-    }
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-570-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-571-    private static final class FakeClient implements ShizukuClient {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java-572-        boolean started;
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-2-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-3-import org.junit.Test;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-4-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-5-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-6-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java:7:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-8-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-9-import static org.junit.Assert.assertEquals;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-10-import static org.junit.Assert.assertNotNull;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-11-import static org.junit.Assert.assertSame;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-12-import static org.junit.Assert.fail;
--
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-15-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-16-    @Test
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-17-    public void failedCloseCanBeRetried() {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-18-        FakeShizukuClient client = new FakeShizukuClient();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-19-        client.failNextClose = true;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java:20:        ShizukuStartOperation operation = cancellation -> null;
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-21-        ShizukuRuntime runtime = new ShizukuRuntime(client, operation);
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-22-
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-23-        try {
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-24-            runtime.close();
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java-25-            fail("Expected close failure");
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-26- * A_CNXN -> A_STLS -> TLS handshake -> A_CNXN over TLS.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-27- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-28- * Pairing is deliberately not performed here. The persistent client certificate
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-29- * must already have been authorized by the device's Wireless Debugging pairing flow.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-30- */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:31:public final class SocketAdbWirelessTlsTransportAuthenticator
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:32:        implements AdbTransportAuthenticator {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-33-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-34-    private static final int CONNECT_TIMEOUT_MILLIS = 5_000;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-35-    private static final int READ_TIMEOUT_MILLIS = 30_000;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-36-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-37-    @FunctionalInterface
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-39-        SSLSocket create(Socket socket, String host, int port) throws IOException;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-40-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-41-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-42-    private final TlsSocketFactory tlsSocketFactory;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-43-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:44:    public SocketAdbWirelessTlsTransportAuthenticator(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-45-            @NonNull AdbTlsIdentity identity) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-46-        this(createFactory(identity));
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-47-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-48-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:49:    SocketAdbWirelessTlsTransportAuthenticator(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-50-            @NonNull TlsSocketFactory tlsSocketFactory) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-51-        this.tlsSocketFactory = Objects.requireNonNull(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-52-                tlsSocketFactory, "tlsSocketFactory");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-53-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-54-
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-70-    @NonNull
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-71-    @Override
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-72-    public AuthenticatedAdbConnection authenticate(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-73-            @NonNull NetworkTransportSelector.Candidate candidate,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-74-            @NonNull CancellationSignal cancellationSignal)
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:75:            throws AdbOperationException {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-76-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-77-        Objects.requireNonNull(candidate, "candidate");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-78-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-79-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-80-        if (candidate.getTransport()
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-81-                != NetworkTransportSelector.Transport.WIRELESS_TLS) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:82:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-83-                    "INVALID_ADB_TRANSPORT",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-84-                    "The Wireless TLS authenticator received a classic TCP candidate.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-85-                    false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-86-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-87-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-88-        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:89:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-90-                    "ADB_TLS_UNSUPPORTED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-91-                    "ADB Wireless TLS requires Android 11 or newer.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-92-                    false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-93-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-94-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-95-        String host = candidate.getHost();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-96-        int port = candidate.getPort();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-97-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-98-        if (host == null || host.trim().isEmpty()
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-99-                || port < 1 || port > 65535) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:100:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-101-                    "INVALID_ADB_ENDPOINT",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-102-                    "The discovered Wireless TLS endpoint is invalid.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-103-                    false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-104-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-105-
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-188-                throw new OperationCanceledException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-189-                        "ADB Wireless TLS authentication was cancelled.");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-190-            }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-191-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-192-            if (isCertificateUnknown(exception)) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:193:                throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-194-                        "ADB_PAIRING_REQUIRED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-195-                        "This device has not authorized this ADB identity. "
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-196-                                + "Complete Wireless Debugging pairing once.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-197-                        false,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-198-                        exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-199-            }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-200-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:201:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-202-                    "ADB_TLS_HANDSHAKE_FAILED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-203-                    "The Wireless TLS handshake failed.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-204-                    true,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-205-                    exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-206-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:207:        } catch (AdbOperationException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-208-            throw exception;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-209-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-210-        } catch (IOException exception) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-211-            if (cancellationSignal.isCanceled()) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-212-                throw new OperationCanceledException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-213-                        "ADB Wireless TLS authentication was cancelled.");
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-214-            }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-215-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:216:            throw new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-217-                    "ADB_TLS_CONNECTION_FAILED",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-218-                    "Could not establish the authenticated Wireless TLS connection.",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-219-                    true,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-220-                    exception);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-221-
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-262-            }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-263-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-264-        return false;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-265-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-266-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:267:    private static AdbOperationException protocolFailure(String message) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java:268:        return new AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-269-                "ADB_TLS_PROTOCOL_ERROR",
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-270-                message,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-271-                false);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-272-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java-273-
--
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-12-import dev.dspaula.ext.features.autostart.AutostartWorker;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-13-import dev.dspaula.ext.features.autostart.AutostartWorkerFactory;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-14-import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-15-import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-16-import dev.dspaula.ext.runtime.ShizukuRuntime;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:17:import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:18:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-19-import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-20-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-21-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-22-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:23:public final class ExtAppComposition {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-24-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-25-    private static final String TCP_HOST = "127.0.0.1";
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-26-    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-27-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:28:    private static volatile ExtAppComposition instance;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-29-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-30-    private final Context applicationContext;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-31-    private final AutostartExecutionGate executionGate;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-32-    private final AutostartOperationProvider operationProvider;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-33-    private final AutostartWorkerFactory workerFactory;
--
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-35-    private ShizukuRuntime runtime;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-36-    private SharedAdbIdentity adbIdentity;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-37-    private AutostartController autostartController;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-38-    private ShizukuClient.Listener binderListener;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-39-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:40:    private ExtAppComposition(Context context) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-41-        applicationContext = context.getApplicationContext();
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-42-        executionGate = new AutostartExecutionGate();
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-43-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-44-        operationProvider = new AutostartOperationProvider() {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-45-            @Override
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:46:            public ShizukuStartOperation getStartOperation() {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-47-                return getOrCreateRuntime().getStartOperation();
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-48-            }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-49-        };
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-50-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-51-        workerFactory = new AutostartWorkerFactory(
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-52-                operationProvider,
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-53-                executionGate
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-54-        );
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-55-    }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-56-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:57:    public static ExtAppComposition getInstance(Context context) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:58:        ExtAppComposition current = instance;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-59-        if (current == null) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:60:            synchronized (ExtAppComposition.class) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-61-                current = instance;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-62-                if (current == null) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:63:                    current = new ExtAppComposition(context);
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-64-                    instance = current;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-65-                }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-66-            }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-67-        }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-68-        return current;
--
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-160-    }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-161-
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-162-    public synchronized AutostartController getAutostartController() {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-163-        if (autostartController == null) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-164-            throw new IllegalStateException(
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:165:                    "ExtAppComposition.initialize() has not been called"
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-166-            );
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-167-        }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-168-        return autostartController;
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-169-    }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-170-
--
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-175-    private synchronized ShizukuRuntime getOrCreateRuntime() {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-176-        if (runtime == null) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-177-            if (adbIdentity == null) {
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-178-                throw new IllegalStateException("ADB identity has not been supplied");
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-179-            }
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java:180:            runtime = ShizukuRuntimeFactory.create(
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-181-                    applicationContext,
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-182-                    TCP_HOST,
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-183-                    adbIdentity
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-184-            );
ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java-185-        }
--
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-13-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-14-    private final BootHandler bootHandler;
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-15-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-16-    public AutostartBootReceiver() {
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-17-        this((context, userUnlocked) ->
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java:18:                ExtAppComposition.getInstance(context)
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-19-                        .getAutostartController()
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-20-                        .onBootCompleted(userUnlocked));
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-21-    }
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-22-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-23-    AutostartBootReceiver(BootHandler bootHandler) {
--
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-1-package moe.shizuku.manager.home
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-2-
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-3-import android.content.Context
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-4-import android.util.Log
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-5-import com.google.android.material.dialog.MaterialAlertDialogBuilder
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt:6:import dev.dspaula.ext.app.ExtAppComposition
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-7-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-8-import moe.shizuku.manager.adb.AdbPairingState
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-9-import rikka.shizuku.Shizuku
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-10-
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-11-/**
--
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-26-            .setNegativeButton(android.R.string.cancel, null)
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-27-            .show()
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-28-    }
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-29-
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-30-    private fun stop(context: Context) {
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt:31:        val controller = ExtAppComposition.getInstance(context).getAutostartController()
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-32-
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-33-        try {
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-34-            // Persist suppression before asking the running server to exit.
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-35-            controller.onManualStop(System.currentTimeMillis())
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-36-        } catch (e: Throwable) {
--
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-12-import android.widget.FrameLayout
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-13-import androidx.appcompat.app.AppCompatDelegate
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-14-import androidx.preference.*
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-15-import androidx.recyclerview.widget.RecyclerView
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-16-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt:17:import dev.dspaula.ext.app.ExtAppComposition
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-18-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-19-import moe.shizuku.manager.app.ThemeHelper
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-20-import moe.shizuku.manager.app.ThemeHelper.KEY_BLACK_NIGHT_THEME
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-21-import moe.shizuku.manager.app.ThemeHelper.KEY_USE_SYSTEM_COLOR
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-22-import moe.shizuku.manager.ktx.toHtml
--
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-57-        startupPreference = findPreference("startup")!!
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-58-        translationPreference = findPreference("translation")!!
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-59-        translationContributorsPreference = findPreference("translation_contributors")!!
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-60-        useSystemColorPreference = findPreference(KEY_USE_SYSTEM_COLOR)!!
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-61-
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt:62:        val autostartController = ExtAppComposition.getInstance(context).getAutostartController()
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-63-        val userManager = context.getSystemService(UserManager::class.java)
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-64-
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-65-        startOnBootPreference.isChecked = autostartController.isAutostartEnabled()
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-66-        startOnBootPreference.onPreferenceChangeListener =
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt-67-            Preference.OnPreferenceChangeListener { _: Preference?, newValue: Any ->
--
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-1-package moe.shizuku.manager
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt:2:import dev.dspaula.ext.app.ExtAppComposition
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-3-import moe.shizuku.manager.adb.ManagerAdbIdentity
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-4-import androidx.work.Configuration
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-5-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-6-import android.app.Application
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-7-import android.content.Context
--
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-16-lateinit var application: ShizukuApplication
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-17-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-18-class ShizukuApplication : Application(), Configuration.Provider {
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-19-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-20-    override val workManagerConfiguration: Configuration
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt:21:        get() = ExtAppComposition.createWorkManagerConfiguration(this)
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-22-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-23-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-24-    companion object {
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-25-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-26-        init {
--
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-44-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-45-    override fun onCreate() {
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-46-        super.onCreate()
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-47-        application = this
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-48-        init(this)
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt:49:        ExtAppComposition.getInstance(this).initialize(ManagerAdbIdentity.key)
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-50-    }
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-51-
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt-52-}
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-12-import java.util.Objects;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-13-import java.util.concurrent.atomic.AtomicBoolean;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-14-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-15-import dev.dspaula.ext.core.result.OperationError;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-16-import dev.dspaula.ext.core.start.StartResult;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java:17:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-18-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-19-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-20- * Executes one bounded Autostart attempt on a WorkManager background thread.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-21- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-22- * The operation is supplied by the application-owned runtime. This Worker
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-81-            if (stopRequested.get() || isStopped()) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-82-                signal.cancel();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-83-                return Result.failure();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-84-            }
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-85-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java:86:            ShizukuStartOperation operation = Objects.requireNonNull(
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-87-                    operationProvider.getStartOperation(),
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-88-                    "Autostart operation provider returned null");
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-89-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-90-            StartResult startResult = Objects.requireNonNull(
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-91-                    operation.execute(signal),
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java:92:                    "ShizukuStartOperation returned null");
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-93-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-94-            if (isStopped() || stopRequested.get() || signal.isCanceled()
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-95-                    || startResult.getStatus() == StartResult.Status.CANCELLED) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-96-                if (!isStopped()) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-97-                    WorkManager.getInstance(getApplicationContext())
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-1-package dev.dspaula.ext.runtime.start.adb;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-2-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-3-/**
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-4- * Describes an ADB authentication or server-launch failure.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-5- */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java:6:public final class AdbOperationException extends Exception {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-7-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-8-    private final String code;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-9-    private final boolean retryable;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-10-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java:11:    public AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-12-            String code,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-13-            String message,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-14-            boolean retryable) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-15-        super(message);
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-16-        if (code == null || code.trim().isEmpty()) {
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-21-        }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-22-        this.code = code.trim();
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-23-        this.retryable = retryable;
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-24-    }
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-25-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java:26:    public AdbOperationException(
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-27-            String code,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-28-            String message,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-29-            boolean retryable,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-30-            Throwable cause) {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java-31-        super(message, cause);
--
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-14-import static org.junit.Assert.assertSame;
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-15-import static org.junit.Assert.assertThrows;
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-16-
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-17-@RunWith(RobolectricTestRunner.class)
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-18-@Config(sdk = 35)
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java:19:public class ExtAppCompositionTest {
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-20-
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-21-    @Test
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-22-    public void exposesConfigurationAndEnforcesInitializationContracts() {
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-23-        Context context = RuntimeEnvironment.getApplication();
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-24-
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java:25:        ExtAppComposition first = ExtAppComposition.getInstance(context);
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java:26:        ExtAppComposition second = ExtAppComposition.getInstance(context);
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-27-
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-28-        assertSame(first, second);
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-29-
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-30-        Configuration configuration =
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java:31:                ExtAppComposition.createWorkManagerConfiguration(context);
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-32-
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-33-        assertNotNull(configuration);
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-34-        assertNotNull(configuration.getWorkerFactory());
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-35-
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java-36-        assertThrows(
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-1-package dev.dspaula.ext.features.autostart;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-2-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-3-import androidx.annotation.NonNull;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-4-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java:5:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-6-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-7-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-8- * Supplies the application-owned Shizuku start operation.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-9- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-10- * The provider must return the operation belonging to the shared runtime.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-11- * It must not create or close a runtime for an individual Worker.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-12- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-13-public interface AutostartOperationProvider {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-14-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-15-    @NonNull
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java:16:    ShizukuStartOperation getStartOperation();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-17-}
--
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-11-import kotlinx.coroutines.Dispatchers
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-12-import kotlinx.coroutines.GlobalScope
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-13-import kotlinx.coroutines.launch
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-14-import moe.shizuku.manager.AppConstants.EXTRA
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-15-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt:16:import dev.dspaula.ext.app.ExtAppComposition
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-17-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-18-import moe.shizuku.manager.adb.AdbClient
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-19-import moe.shizuku.manager.adb.AdbKeyException
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-20-import moe.shizuku.manager.app.AppBarActivity
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-21-import moe.shizuku.manager.databinding.StarterActivityBinding
--
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-40-    }
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-41-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-42-    override fun onCreate(savedInstanceState: Bundle?) {
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-43-        super.onCreate(savedInstanceState)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-44-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt:45:        ExtAppComposition.getInstance(this)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-46-            .getAutostartController()
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-47-            .onManualStartRequested()
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-48-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-49-        supportActionBar?.setDisplayHomeAsUpEnabled(true)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-50-        supportActionBar?.setHomeAsUpIndicator(R.drawable.ic_close_24)
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-28- * listener. If TCP is disabled, unavailable or authentication fails, the
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-29- * implementation proceeds to Wireless discovery.</p>
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-30- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-31- * <p>Wireless connections reuse the persisted shared RSA identity. Pairing
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-32- * is performed only when that identity is absent, unusable or rejected.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java:33: * The runtime obtains the pairing code through PairingCodeProvider; the
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-34- * application may provide automatic AccessibilityService capture or manual
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-35- * entry as a fallback. Runtime must not depend directly on the service or UI,
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-36- * open the system pairing screen, or grant accessibility permission.</p>
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-37- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-38- * <p>The operation does not own Autostart, Network, Watchdog or Automation
--
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-53- * ends. They must not close the shared client.</p>
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-54- *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-55- * <p>The operation executes synchronously on the calling worker thread.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-56- * It must not perform unbounded waits or return a null result.</p>
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-57- */
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java:58:public interface ShizukuStartOperation {
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-59-
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-60-    /**
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-61-     * Executes the complete start operation.
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-62-     *
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java-63-     * @param cancellationSignal non-null signal used to request cancellation
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-5-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-6- * Policy contract for starting Shizuku automatically after device boot.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-7- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-8- * <p>This policy belongs to Autostart. It does not execute ADB operations,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-9- * launch the server or observe Binder state. The feature delegates the actual
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java:10: * start sequence to the shared ShizukuStartOperation contract.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-11- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-12- * <p>Autostart is evaluated only after BOOT_COMPLETED and user unlock.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-13- * A manual stop suppresses automatic starts across subsequent reboots.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-14- * Explicitly enabling Autostart again must clear the manual-stop marker.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-15- *
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-87-     * Determines whether the result of a start attempt permits another retry.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-88-     *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-89-     * <p>Only RETRYABLE_FAILURE may be retried. Successful outcomes,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-90-     * permanent failures and explicit cancellations terminate the cycle.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-91-     *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java:92:     * @param status result status returned by ShizukuStartOperation
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-93-     * @param completedAttempts number of attempts already executed
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-94-     */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-95-    public static boolean shouldRetry(
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-96-            StartResult.Status status,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-97-            int completedAttempts) {
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-4-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-5-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-6- * Coordinates Autostart preferences, boot events and persistent scheduling.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-7- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-8- * <p>Server startup and retry execution belong to the scheduled Worker,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java:9: * which delegates startup to the shared ShizukuStartOperation.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-10- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-11-public final class AutostartController {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-12-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-13-    private final AutostartPreferences preferences;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-14-    private final AutostartScheduler scheduler;
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-21-import java.util.UUID;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-22-import java.util.concurrent.CountDownLatch;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-23-import java.util.concurrent.TimeUnit;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-24-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-25-import dev.dspaula.ext.core.start.StartResult;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java:26:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-27-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-28-import static org.junit.Assert.*;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-29-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-30-@RunWith(RobolectricTestRunner.class)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-31-@Config(sdk = 35)
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-37-    @Before
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-38-    public void setUp() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-39-        context = RuntimeEnvironment.getApplication();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-40-    }
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-41-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java:42:    private void initialize(ShizukuStartOperation operation) {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-43-        AutostartWorkerFactory factory = new AutostartWorkerFactory(
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-44-                () -> operation);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-45-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-46-        Configuration configuration = new Configuration.Builder()
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-47-                .setWorkerFactory(factory)
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-102-    public void externalCancellationPropagatesToOperationSignal()
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-103-            throws Exception {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-104-        CountDownLatch operationStarted = new CountDownLatch(1);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-105-        CountDownLatch signalCancelled = new CountDownLatch(1);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-106-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java:107:        ShizukuStartOperation operation = signal -> {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-108-            operationStarted.countDown();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-109-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-110-            while (!signal.isCanceled()) {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-111-                try {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-112-                    Thread.sleep(10);
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-32-import rikka.lifecycle.viewModels
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-33-import rikka.recyclerview.addEdgeSpacing
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-34-import rikka.recyclerview.addItemSpacing
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-35-import rikka.recyclerview.fixEdgeEffect
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-36-import rikka.shizuku.Shizuku
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:37:import dev.dspaula.ext.app.ExtAppComposition
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-38-import dev.dspaula.ext.core.start.StartResult
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-39-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-40-abstract class HomeActivity : AppBarActivity() {
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-41-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-42-    private var networkStartInProgress = false
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-140-        networkStartInProgress = true
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-141-        val signal = CancellationSignal()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-142-        networkStartCancellation = signal
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-143-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-144-        try {
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:145:            val composition = ExtAppComposition.getInstance(this)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-146-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-147-            // Una solicitud manual elimina la supresión por parada manual
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-148-            // y cancela cualquier trabajo automático pendiente.
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-149-            composition.getAutostartController().onManualStartRequested()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-150-
    ~/An/Shizuku_Molules    ext-experimental !27 ?13  
