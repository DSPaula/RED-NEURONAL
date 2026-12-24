===== PAIRING SERVICE (REST) =====

    private val retryNotificationAction by unsafeLazy {
        val pendingIntent = PendingIntent.getService(
            this,
            retryRequestId,
            startIntent(this),
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
                PendingIntent.FLAG_IMMUTABLE
            else
                0
        )

        Notification.Action.Builder(
            null,
            getString(R.string.notification_adb_pairing_retry),
            pendingIntent
        )
            .build()
    }

    private val replyNotificationAction by unsafeLazy {
        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
            build()
        }

        val pendingIntent = PendingIntent.getForegroundService(
            this,
            replyRequestId,
            replyIntent(this, -1),
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
            else
                PendingIntent.FLAG_UPDATE_CURRENT
        )

        Notification.Action.Builder(
            null,
            getString(R.string.notification_adb_pairing_input_paring_code),
            pendingIntent
        )
            .addRemoteInput(remoteInput)
            .build()
    }

    private fun replyNotificationAction(port: Int): Notification.Action {
        // Ensure pending intent is created
        val action = replyNotificationAction

        PendingIntent.getForegroundService(
            this,
            replyRequestId,
            replyIntent(this, port),
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
            else
                PendingIntent.FLAG_UPDATE_CURRENT
        )

        return action
    }

    private val searchingNotification by unsafeLazy {
        Notification.Builder(this, notificationChannel)
            .setColor(getColor(R.color.notification))
            .setSmallIcon(R.drawable.ic_system_icon)
            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
            .addAction(stopNotificationAction)
            .build()
    }

    private fun createInputNotification(port: Int): Notification {
        return Notification.Builder(this, notificationChannel)
            .setColor(getColor(R.color.notification))
            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
            .setSmallIcon(R.drawable.ic_system_icon)
            .addAction(replyNotificationAction(port))
            .build()
    }

    private val workingNotification by unsafeLazy {
        Notification.Builder(this, notificationChannel)
            .setColor(getColor(R.color.notification))
            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))
            .setSmallIcon(R.drawable.ic_system_icon)
            .build()
    }

    override fun onBind(intent: Intent?): IBinder? {
        return null
    }
}

===== EXISTING ACCESSIBILITY SERVICE =====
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
 * One-shot navigation to the details of the paired device named "shizuku".
 *
 * The service only receives events from com.android.settings and only acts
 * after an explicit request from the Unpair button.
 *
 * It never invokes Forget or any unpair API. The user performs that action.
 */
class WirelessAdbUnpairAccessibilityService : AccessibilityService() {

    private val handler = Handler(Looper.getMainLooper())
    private var lastHandledRequestId = 0L

    private val scan = Runnable {
        val requestId = pendingNavigationRequest(this) ?: return@Runnable
        if (requestId <= lastHandledRequestId) return@Runnable

        val root = runCatching { rootInActiveWindow }.getOrNull()
            ?: return@Runnable

        if (root.packageName?.toString() != SETTINGS_PACKAGE) return@Runnable

        // Both markers must be present. A matching word elsewhere in Settings
        // is not sufficient to trigger interaction.
        if (findExact(root, WIRELESS_TITLE) == null ||
            findExact(root, PAIRED_TITLE) == null
        ) return@Runnable

        val device = findExact(root, DEVICE_NAME) ?: return@Runnable
        if (!device.isVisibleToUser) return@Runnable

        if (tapRow(device)) {
            lastHandledRequestId = requestId
            cancelNavigation(this, requestId)
            android.util.Log.i(
                TAG,
                "Opened details for paired device shizuku; request=$requestId"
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

    private fun findExact(
        node: AccessibilityNodeInfo,
        expected: String
    ): AccessibilityNodeInfo? {
        if (!node.isVisibleToUser) return null

        val text = node.text?.toString()?.trim()
        val description = node.contentDescription?.toString()?.trim()

        if (text.equals(expected, ignoreCase = true) ||
            description.equals(expected, ignoreCase = true)
        ) return node

        for (i in 0 until node.childCount) {
            val child = node.getChild(i) ?: continue
            findExact(child, expected)?.let { return it }
        }
        return null
    }

    private fun tapRow(node: AccessibilityNodeInfo): Boolean {
        // Find the preference row, not a switch or another control.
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
                GestureDescription.StrokeDescription(path, 0, TAP_DURATION_MS)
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
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/wireless_adb_accessibility_description"
    android:packageNames="com.android.settings"
    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:notificationTimeout="100"
    android:canRetrieveWindowContent="true"
    android:canPerformGestures="true" />

===== ADB PAIRING IMPLEMENTATION =====

--- manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt ---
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
        ADB_DEVICE_GUID(0.toByte()),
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
        msg = nativeMsg(nativePtr)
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

    private lateinit var socket: Socket
    private lateinit var inputStream: DataInputStream
    private lateinit var outputStream: DataOutputStream

    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
    private lateinit var pairingContext: PairingContext
    private var state: State = State.Ready

    fun start(): Boolean {
        setupTlsConnection()

        state = State.ExchangingMsgs

        if (!doExchangeMsgs()) {
            state = State.Stopped
            return false
        }

        state = State.ExchangingPeerInfo

        if (!doExchangePeerInfo()) {
            state = State.Stopped
            return false
        }

        state = State.Stopped
        return true
    }

    private fun setupTlsConnection() {
        socket = Socket(host, port)
        socket.tcpNoDelay = true

        val sslContext = key.sslContext
        val sslSocket = sslContext.socketFactory.createSocket(socket, host, port, true) as SSLSocket
        sslSocket.startHandshake()
        Log.d(TAG, "Handshake succeeded.")

        inputStream = DataInputStream(sslSocket.inputStream)
        outputStream = DataOutputStream(sslSocket.outputStream)

        val pairCodeBytes = pairCode.toByteArray()
        val keyMaterial = Conscrypt.exportKeyingMaterial(sslSocket, kExportedKeyLabel, null, kExportedKeySize)
        val passwordBytes = ByteArray(pairCode.length + keyMaterial.size)
        pairCodeBytes.copyInto(passwordBytes)
        keyMaterial.copyInto(passwordBytes, pairCodeBytes.size)

        val pairingContext = PairingContext.create(passwordBytes)
        checkNotNull(pairingContext) { "Unable to create PairingContext." }
        this.pairingContext = pairingContext
    }

    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
    }

    private fun readHeader(): PairingPacketHeader? {
        val bytes = ByteArray(kPairingPacketHeaderSize)
        inputStream.readFully(bytes)
        val buffer = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN)
        return PairingPacketHeader.readFrom(buffer)
    }

    private fun writeHeader(header: PairingPacketHeader, payload: ByteArray) {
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
        try {
            inputStream.close()
        } catch (e: Throwable) {
        }
        try {
            outputStream.close()
        } catch (e: Throwable) {
        }
        try {
            socket.close()
        } catch (e: Exception) {
        }

        if (state != State.Ready) {
            pairingContext.destroy()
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

--- manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt ---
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

--- manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt ---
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

--- manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt ---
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

--- manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt ---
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


===== SETTINGS XML =====
<?xml version="1.0" encoding="utf-8"?>
<PreferenceScreen xmlns:android="http://schemas.android.com/apk/res/android">

    <PreferenceCategory
        android:key="startup"
        android:title="@string/settings_startup">

        <rikka.material.preference.MaterialSwitchPreference
            android:key="autostart_enabled"
            android:persistent="false"
            android:summary="@string/settings_start_on_boot_summary"
            android:title="@string/settings_start_on_boot" />

    </PreferenceCategory>

    <PreferenceCategory android:title="@string/settings_language">

        <rikka.preference.SimpleMenuPreference
            android:defaultValue="SYSTEM"
            android:key="language"
            android:summary="%s"
            android:title="@string/settings_language" />

        <Preference
            style="?preferenceInformationStyle"
            android:key="translation_contributors"
            android:title="@string/settings_translation_contributors" />

        <Preference
            android:key="translation"
            android:title="@string/settings_translation" />

    </PreferenceCategory>

    <PreferenceCategory
        android:key="user_interface"
        android:title="@string/settings_user_interface">

        <moe.shizuku.manager.settings.IntegerSimpleMenuPreference
            android:entries="@array/night_mode"
            android:entryValues="@array/night_mode_value"
            android:key="night_mode"
            android:summary="%s"
            android:title="@string/dark_theme" />

        <rikka.material.preference.MaterialSwitchPreference
            android:key="black_night_theme"
            android:summary="@string/settings_black_night_theme_summary"
            android:title="@string/settings_black_night_theme" />

        <rikka.material.preference.MaterialSwitchPreference
            android:key="use_system_color"
            android:title="@string/settings_use_system_color" />

    </PreferenceCategory>

</PreferenceScreen>

===== SETTINGS IMPLEMENTATION =====
package moe.shizuku.manager.settings

import android.content.ComponentName
import android.content.Context
import android.os.Build
import android.os.UserManager
import android.os.Bundle
import android.text.TextUtils
import android.util.TypedValue
import android.view.LayoutInflater
import android.view.ViewGroup
import android.widget.FrameLayout
import androidx.appcompat.app.AppCompatDelegate
import androidx.preference.*
import androidx.recyclerview.widget.RecyclerView
import moe.shizuku.manager.R
import dev.dspaula.ext.app.ExtAppComposition
import moe.shizuku.manager.ShizukuSettings
import moe.shizuku.manager.app.ThemeHelper
import moe.shizuku.manager.app.ThemeHelper.KEY_BLACK_NIGHT_THEME
import moe.shizuku.manager.app.ThemeHelper.KEY_USE_SYSTEM_COLOR
import moe.shizuku.manager.ktx.toHtml
import moe.shizuku.manager.utils.CustomTabsHelper
import rikka.core.util.ResourceUtils
import rikka.material.app.LocaleDelegate
import rikka.recyclerview.addEdgeSpacing
import rikka.recyclerview.fixEdgeEffect
import rikka.shizuku.manager.ShizukuLocales
import rikka.widget.borderview.BorderRecyclerView
import java.util.*
import moe.shizuku.manager.ShizukuSettings.LANGUAGE as KEY_LANGUAGE
import moe.shizuku.manager.ShizukuSettings.NIGHT_MODE as KEY_NIGHT_MODE

class SettingsFragment : PreferenceFragmentCompat() {

    private lateinit var languagePreference: ListPreference
    private lateinit var nightModePreference: IntegerSimpleMenuPreference
    private lateinit var blackNightThemePreference: TwoStatePreference
    private lateinit var startOnBootPreference: TwoStatePreference
    private lateinit var startupPreference: PreferenceCategory
    private lateinit var translationPreference: Preference
    private lateinit var translationContributorsPreference: Preference
    private lateinit var useSystemColorPreference: TwoStatePreference

    override fun onCreatePreferences(savedInstanceState: Bundle?, rootKey: String?) {
        val context = requireContext()

        preferenceManager.setStorageDeviceProtected()
        preferenceManager.sharedPreferencesName = ShizukuSettings.NAME
        preferenceManager.sharedPreferencesMode = Context.MODE_PRIVATE
        setPreferencesFromResource(R.xml.settings, null)

        languagePreference = findPreference(KEY_LANGUAGE)!!
        nightModePreference = findPreference(KEY_NIGHT_MODE)!!
        blackNightThemePreference = findPreference(KEY_BLACK_NIGHT_THEME)!!
        startOnBootPreference = findPreference("autostart_enabled")!!
        startupPreference = findPreference("startup")!!
        translationPreference = findPreference("translation")!!
        translationContributorsPreference = findPreference("translation_contributors")!!
        useSystemColorPreference = findPreference(KEY_USE_SYSTEM_COLOR)!!

        val autostartController = ExtAppComposition.getInstance(context).getAutostartController()
        val userManager = context.getSystemService(UserManager::class.java)

        startOnBootPreference.isChecked = autostartController.isAutostartEnabled()
        startOnBootPreference.onPreferenceChangeListener =
            Preference.OnPreferenceChangeListener { _: Preference?, newValue: Any ->
                if (newValue is Boolean) {
                    autostartController.setAutostartEnabled(newValue, userManager.isUserUnlocked)
                    true
                } else false
            }
        languagePreference.onPreferenceChangeListener =
            Preference.OnPreferenceChangeListener { _: Preference?, newValue: Any ->
                if (newValue is String) {
                    val locale: Locale = if ("SYSTEM" == newValue) {
                        LocaleDelegate.systemLocale
                    } else {
                        Locale.forLanguageTag(newValue)
                    }
                    LocaleDelegate.defaultLocale = locale
                    activity?.recreate()
                }
                true
            }

        setupLocalePreference()

        nightModePreference.value = ShizukuSettings.getNightMode()
        nightModePreference.onPreferenceChangeListener =
            Preference.OnPreferenceChangeListener { _: Preference?, value: Any? ->
                if (value is Int) {
                    if (ShizukuSettings.getNightMode() != value) {
                        AppCompatDelegate.setDefaultNightMode(value)
                        activity?.recreate()
                    }
                }
                true
            }
        if (ShizukuSettings.getNightMode() != AppCompatDelegate.MODE_NIGHT_NO) {
            blackNightThemePreference.isChecked = ThemeHelper.isBlackNightTheme(context)
            blackNightThemePreference.onPreferenceChangeListener =
                Preference.OnPreferenceChangeListener { _: Preference?, _: Any? ->
                    if (ResourceUtils.isNightMode(context.resources.configuration)) {
                        activity?.recreate()
                    }
                    true
                }
        } else {
            blackNightThemePreference.isVisible = false
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            useSystemColorPreference.onPreferenceChangeListener =
                Preference.OnPreferenceChangeListener { _: Preference?, value: Any? ->
                    if (value is Boolean) {
                        if (ThemeHelper.isUsingSystemColor() != value) {
                            activity?.recreate()
                        }
                    }
                    true
                }
        } else {
            useSystemColorPreference.isVisible = false
        }

        translationPreference.summary =
            context.getString(R.string.settings_translation_summary, context.getString(R.string.app_name))
        translationPreference.setOnPreferenceClickListener {
            CustomTabsHelper.launchUrlOrCopy(context, context.getString(R.string.translation_url))
            true
        }

        val contributors = context.getString(R.string.translation_contributors).toHtml().toString()
        if (contributors.isNotBlank()) {
            translationContributorsPreference.summary = contributors
        } else {
            translationContributorsPreference.isVisible = false
        }
    }

    override fun onCreateRecyclerView(
        inflater: LayoutInflater,
        parent: ViewGroup,
        savedInstanceState: Bundle?
    ): RecyclerView {
        val recyclerView = super.onCreateRecyclerView(inflater, parent, savedInstanceState) as BorderRecyclerView
        recyclerView.fixEdgeEffect()
        recyclerView.addEdgeSpacing(bottom = 8f, unit = TypedValue.COMPLEX_UNIT_DIP)

        val lp = recyclerView.layoutParams
        if (lp is FrameLayout.LayoutParams) {
            lp.rightMargin = recyclerView.context.resources.getDimension(R.dimen.rd_activity_horizontal_margin).toInt()
            lp.leftMargin = lp.rightMargin
        }

        return recyclerView
    }

    private fun setupLocalePreference() {
        val localeTags = ShizukuLocales.LOCALES
        val displayLocaleTags = ShizukuLocales.DISPLAY_LOCALES

        languagePreference.entries = displayLocaleTags
        languagePreference.entryValues = localeTags

        val currentLocaleTag = languagePreference.value
        val currentLocaleIndex = localeTags.indexOf(currentLocaleTag)
        val currentLocale = ShizukuSettings.getLocale()
        val localizedLocales = mutableListOf<CharSequence>()

        for ((index, displayLocale) in displayLocaleTags.withIndex()) {
            if (index == 0) {
                localizedLocales.add(getString(R.string.follow_system))
                continue
            }

            val locale = Locale.forLanguageTag(displayLocale.toString())
            val localeName = if (!TextUtils.isEmpty(locale.script))
                locale.getDisplayScript(locale)
            else
                locale.getDisplayName(locale)

            val localizedLocaleName = if (!TextUtils.isEmpty(locale.script))
                locale.getDisplayScript(currentLocale)
            else
                locale.getDisplayName(currentLocale)

            localizedLocales.add(
                if (index != currentLocaleIndex) {
                    "$localeName<br><small>$localizedLocaleName<small>".toHtml()
                } else {
                    localizedLocaleName
                }
            )
        }

        languagePreference.entries = localizedLocales.toTypedArray()

        languagePreference.summary = when {
            TextUtils.isEmpty(currentLocaleTag) || "SYSTEM" == currentLocaleTag -> {
                getString(R.string.follow_system)
            }
            currentLocaleIndex != -1 -> {
                val localizedLocale = localizedLocales[currentLocaleIndex]
                val newLineIndex = localizedLocale.indexOf('\n')
                if (newLineIndex == -1) {
                    localizedLocale.toString()
                } else {
                    localizedLocale.subSequence(0, newLineIndex).toString()
                }
            }
            else -> {
                ""
            }
        }
    }
}
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:6:import android.content.SharedPreferences;
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:17:import moe.shizuku.manager.utils.EmptySharedPreferencesImpl;
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:22:public class ShizukuSettings {
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:29:    private static SharedPreferences sPreferences;
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:31:    public static SharedPreferences getPreferences() {
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:46:            public SharedPreferences getSharedPreferences(String name, int mode) {
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:48:                    return super.getSharedPreferences(name, mode);
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:50:                    // SharedPreferences in credential encrypted storage are not available until after user is unlocked
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:51:                    return new EmptySharedPreferencesImpl();
manager/src/main/java/moe/shizuku/manager/ShizukuSettings.java:62:                    .getSharedPreferences(NAME, Context.MODE_PRIVATE);
manager/src/main/java/moe/shizuku/manager/utils/EmptySharedPreferencesImpl.java:3:import android.content.SharedPreferences;
manager/src/main/java/moe/shizuku/manager/utils/EmptySharedPreferencesImpl.java:11:public class EmptySharedPreferencesImpl implements SharedPreferences {
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt:49:        preferenceManager.sharedPreferencesName = ShizukuSettings.NAME
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt:50:        preferenceManager.sharedPreferencesMode = Context.MODE_PRIVATE
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:5:import android.content.SharedPreferences
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:63:        SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:153:                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:171:                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:181:                .getSharedPreferences(PREFS, Context.MODE_PRIVATE)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:4:import android.content.SharedPreferences
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:383:class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {

===== MANIFEST =====
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission
        android:name="android.permission.WRITE_SECURE_SETTINGS"
        tools:ignore="ProtectedPermissions" />

    <uses-feature
        android:name="android.software.leanback"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.touchscreen"
        android:required="false" />

    <permission-group
        android:name="moe.shizuku.manager.permission-group.API"
        android:description="@string/permission_group_description"
        android:icon="@drawable/ic_system_icon"
        android:label="@string/permission_group_label" />

    <permission
        android:name="moe.shizuku.manager.permission.MANAGER"
        android:protectionLevel="signature" />
    <uses-permission android:name="moe.shizuku.manager.permission.MANAGER" />

    <permission
        android:name="moe.shizuku.manager.permission.API_V23"
        android:description="@string/permission_description"
        android:icon="@drawable/ic_system_icon"
        android:label="@string/permission_label"
        android:permissionGroup="moe.shizuku.manager.permission-group.API"
        android:protectionLevel="dangerous" />
    <uses-permission
        android:name="moe.shizuku.manager.permission.API_V23"
        tools:node="remove" />

    <permission
        android:name="${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION"
        android:protectionLevel="signature"
        tools:node="remove" />
    <uses-permission
        android:name="${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION"
        tools:node="remove" />

    <application
        android:name=".ShizukuApplication"
        android:allowBackup="true"
        android:autoRevokePermissions="allowed"
        android:banner="@drawable/ic_launcher"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:directBootAware="true"
        android:enableOnBackInvokedCallback="true"
        android:fullBackupContent="@xml/backup_descriptor"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:localeConfig="@xml/locales_config"
        android:supportsRtl="true"
        android:theme="@style/AppTheme"
        tools:ignore="GoogleAppIndexingWarning"
        tools:remove="android:appComponentFactory"
        tools:targetApi="33">
        <provider
            android:name="androidx.startup.InitializationProvider"
            android:authorities="${applicationId}.androidx-startup"
            android:exported="false"
            tools:node="merge">
            <meta-data
                android:name="androidx.work.WorkManagerInitializer"
                tools:node="remove" />
        </provider>

        <activity
            android:name=".MainActivity"
            android:banner="@mipmap/banner"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />

                <!-- 2023.08.03: Google play enforces that apps with LEANBACK_LAUNCHER Activity must be uploaded with App Bundle format, -->
                <!-- and possibly additional review steps. To avoid problems, remove it temporarily. -->
                <!--<category android:name="android.intent.category.LEANBACK_LAUNCHER" />-->
            </intent-filter>
        </activity>
        <activity
            android:name=".management.ApplicationManagementActivity"
            android:label="@string/home_app_management_title" />
        <activity
            android:name=".adb.AdbPairingTutorialActivity"
            android:label="@string/adb_pairing" />
        <activity
            android:name=".shell.ShellTutorialActivity"
            android:label="@string/home_terminal_title" />
        <activity
            android:name=".settings.SettingsActivity"
            android:exported="false"
            android:label="@string/settings_title">
            <intent-filter>
                <action android:name="android.intent.action.APPLICATION_PREFERENCES" />
            </intent-filter>
        </activity>
        <activity
            android:name=".starter.StarterActivity"
            android:label="@string/starter" />
        <activity
            android:name=".authorization.RequestPermissionActivity"
            android:directBootAware="true"
            android:excludeFromRecents="true"
            android:exported="true"
            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL"
            android:theme="@style/GrantPermissions">
            <intent-filter>
                <action android:name="${applicationId}.intent.action.REQUEST_PERMISSION" />

                <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>
        <activity
            android:name=".legacy.ShellRequestHandlerActivity"
            android:directBootAware="true"
            android:excludeFromRecents="true"
            android:exported="true"
            android:theme="@style/GrantPermissions">
            <intent-filter>
                <action android:name="rikka.shizuku.intent.action.REQUEST_BINDER" />

                <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>
        <activity
            android:name=".legacy.LegacyIsNotSupportedActivity"
            android:excludeFromRecents="true"
            android:exported="true"
            android:permission="moe.shizuku.manager.permission.API"
            android:theme="@style/GrantPermissions">
            <intent-filter>
                <action android:name="${applicationId}.intent.action.REQUEST_AUTHORIZATION" />

                <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>

        <service
            android:name=".adb.AdbPairingService"
            android:enabled="true"
            android:exported="false"
            android:foregroundServiceType="shortService" />

        <receiver
            android:name=".receiver.ShizukuReceiver"
            android:directBootAware="true"
            android:enabled="true"
            android:exported="true"
            tools:ignore="ExportedReceiver">
            <intent-filter>
                <action android:name="rikka.shizuku.intent.action.REQUEST_BINDER" />
            </intent-filter>
        </receiver>

        <provider
            android:name=".ShizukuManagerProvider"
            android:authorities="${applicationId}.shizuku"
            android:directBootAware="true"
            android:enabled="true"
            android:exported="true"
            android:multiprocess="false"
            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
            <service
            android:name=".adb.WirelessAdbUnpairAccessibilityService"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
            android:exported="true"
            android:label="@string/wireless_adb_accessibility_label">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/wireless_adb_unpair_accessibility" />
        </service>

</application>

</manifest>

===== GRADLE AND TEST CONFIGURATION =====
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
plugins {
    id("idea")
    id("com.android.application") apply false
    id("com.android.library") apply false
    id("org.jetbrains.kotlin.android") apply false
}

idea.module {
    excludeDirs += file('out')
}

subprojects {
    plugins.withId("com.android.base") {
        android {
            compileSdk = 36
            buildToolsVersion = "36.0.0"
            ndkVersion = "29.0.13113456"
            defaultConfig {
                minSdk = 24
                targetSdk = 36
            }
            compileOptions {
                sourceCompatibility = JavaVersion.VERSION_21
                targetCompatibility = JavaVersion.VERSION_21
            }
        }
    }
}

apply from: 'api/manifest.gradle'
def gitCommitId = 'git rev-parse --short HEAD'.execute([], project.rootDir).text.trim()
def gitCommitCount = Integer.parseInt('git rev-list --count HEAD'.execute([], project.rootDir).text.trim())
def baseVersionName = "${api_version_major}.6.0"
ext {
    versionCode = gitCommitCount
    versionName = "${baseVersionName}.r${gitCommitCount}.${gitCommitId}"
}
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt
manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java

===== PAIRING STRINGS (ALL LOCALES) =====
manager/src/main/res/values-ar/strings.xml:17:    <string name="adb_pairing">الاقتران</string>
manager/src/main/res/values-ar/strings.xml:24:    <string name="dialog_adb_pairing_title">إقران مع الجهاز</string>
manager/src/main/res/values-ar/strings.xml:26:    <string name="dialog_adb_pairing_discovery">جاري البحث على جهاز للإتصال</string>
manager/src/main/res/values-ar/strings.xml:74:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">بعض الأنظمة (مثل MIUI) لا تسمح للتطبيقات بالوصول إلى الشبكة عندما لا تكون مرئية ، حتى إذا كان التطبيق يستخدم الخدمة الأمامية كمعيار. يرجى تعطيل ميزات تحسين البطارية لـShizuku على هذه الأنظمة.</string>
manager/src/main/res/values-ar/strings.xml:75:    <string name="adb_pairing_tutorial_content_network">يحتاج Shizuku للوصول إلى الشبكة المحلية. يتم التحكم بها عن طريق إذن الشبكة.</string>
manager/src/main/res/values-ar/strings.xml:76:    <string name="adb_pairing_tutorial_content_finish">إرجع إلى Shizuku وقم بتشغيل Shizuku.</string>
manager/src/main/res/values-ar/strings.xml:77:    <string name="adb_pairing_tutorial_content_left_is_clickable">يرجى ملاحظة أن الجزء الأيسر من خيار \"التصحيح اللاسلكي\" قابل للنقر عليه ، وسيؤدي النقر عليه إلى فتح صفحة جديدة. تفعيل \"التصحيح اللاسلكي\" من المفتاح الأيمن قد يكون غير صحيح.</string>
manager/src/main/res/values-ar/strings.xml:78:    <string name="adb_pairing_tutorial_content_miui_2">بخلاف ذلك ، قد لا تتمكن من إدخال رمز الاقتران من الإشعار.</string>
manager/src/main/res/values-ar/strings.xml:79:    <string name="adb_pairing_tutorial_content_miui">قد يحتاج مستخدمو MIUI إلى تبديل نمط الإعلام إلى \"Android\" من \"Notification\" - \"Notification Shade\" في إعدادات النظام.</string>
manager/src/main/res/values-ar/strings.xml:80:    <string name="adb_pairing_tutorial_content_notification_blocked">تحتاج عملية الاقتران إلى التفاعل مع إشعار من Shizuku. يرجى السماح لشيزوكو بنشر الإخطارات.</string>
manager/src/main/res/values-ar/strings.xml:81:    <string name="adb_pairing_tutorial_content_enter_pairing_code">أدخل الرمز في إشعار Shizuku المرسل لإكمال الاقتران.</string>
manager/src/main/res/values-ar/strings.xml:82:    <string name="adb_pairing_tutorial_content_steps">أدخل \"خيارات المطور\" - \"التصحيح اللاسلكي\". انقر على \"إقران الجهاز برمز الإقران\" ، وسترى رمزًا مكونًا من ستة أرقام.</string>
manager/src/main/res/values-ar/strings.xml:83:    <string name="adb_pairing_tutorial_content_notification">سيساعدك إشعار من Shizuku على إكمال الاقتران.</string>
manager/src/main/res/values-ar/strings.xml:84:    <string name="adb_pairing_tutorial_title">قم بإقران Shizuku بجهازك</string>
manager/src/main/res/values-ar/strings.xml:90:    <string name="adb_pairing_requires_multi_window_reason">يتطلب النظام أن يكون مربع حوار الاقتران مرئيًا دائمًا ، واستخدام وضع تقسيم الشاشة هو الطريقة الوحيدة للسماح لهذا التطبيق ومربع حوار النظام بالظهور في نفس الوقت.</string>
manager/src/main/res/values-ar/strings.xml:91:    <string name="adb_pairing_requires_multi_window">الرجاء إدخال وضع تقسيم الشاشة (متعدد النوافذ) أولاً.</string>
manager/src/main/res/values-ar/strings.xml:92:    <string name="dialog_adb_pairing_message">يرجى بدء الاقتران بالخطوات التالية: \"خيارات المطور\" - \"التصحيح اللاسلكي\" - \"إقران الجهاز باستخدام رمز الاقتران\".
manager/src/main/res/values-ar/strings.xml:99:    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
manager/src/main/res/values-ar/strings.xml:104:    <string name="notification_adb_pairing_service_found_title">تم العثور على خدمة الاقتران</string>
manager/src/main/res/values-ar/strings.xml:111:    <string name="notification_adb_pairing_succeed_title">تم الاقتران بنجاح</string>
manager/src/main/res/values-ar/strings.xml:117:    <string name="notification_adb_pairing_searching_for_service_title">البحث عن خدمة الاقتران</string>
manager/src/main/res/values-ar/strings.xml:118:    <string name="notification_adb_pairing_succeed_text">يمكنك بدء خدمة Shizuku الآن.</string>
manager/src/main/res/values-ar/strings.xml:129:    <string name="notification_channel_adb_pairing">اقتران التصحيح/العلاج اللاسلكي</string>
manager/src/main/res/values-ar/strings.xml:130:    <string name="notification_adb_pairing_input_paring_code">أدخل رمز الاقتران</string>
manager/src/main/res/values-ar/strings.xml:131:    <string name="notification_adb_pairing_stop_searching">توقف عن البحث</string>
manager/src/main/res/values-ar/strings.xml:132:    <string name="notification_adb_pairing_working_title">الاقتران قيد التقدم</string>
manager/src/main/res/values-ar/strings.xml:133:    <string name="notification_adb_pairing_failed_title">فشل الاقتران</string>
manager/src/main/res/values-ar/strings.xml:134:    <string name="notification_adb_pairing_retry">أعد المحاولة</string>
manager/src/main/res/values-az/strings.xml:21:    <string name="notification_adb_pairing_retry">Yenidən cəhd edin</string>
manager/src/main/res/values-az/strings.xml:22:    <string name="notification_adb_pairing_failed_title">Qoşulma uğursuz oldu</string>
manager/src/main/res/values-az/strings.xml:23:    <string name="notification_adb_pairing_succeed_text">Siz indi Shizuku xidmətini başlata bilərsiniz.</string>
manager/src/main/res/values-az/strings.xml:24:    <string name="notification_adb_pairing_succeed_title">Qoşulma uğurludur</string>
manager/src/main/res/values-az/strings.xml:25:    <string name="notification_adb_pairing_working_title">Axtarış davam edir</string>
manager/src/main/res/values-az/strings.xml:26:    <string name="notification_adb_pairing_stop_searching">Axtarışı dayandırın</string>
manager/src/main/res/values-az/strings.xml:27:    <string name="notification_adb_pairing_service_found_title">Qoşulma xidməti tapıldı</string>
manager/src/main/res/values-az/strings.xml:28:    <string name="notification_adb_pairing_searching_for_service_title">Qoşulma xidməti axtarılır</string>
manager/src/main/res/values-az/strings.xml:29:    <string name="notification_adb_pairing_input_paring_code">Cütləşmə kodunu daxil edin</string>
manager/src/main/res/values-az/strings.xml:30:    <string name="notification_channel_adb_pairing">Simsiz debaq qoşulur...</string>
manager/src/main/res/values-az/strings.xml:80:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Bəzi sistemlər (məsələn, MIUI) proqramlar görünmədikdə şəbəkəyə daxil olmağa icazə vermir, hətta proqram standart olaraq ön plan xidmətindən istifadə edir. Zəhmət olmasa Shizuku üçün batareyanın optimallaşdırılması xüsusiyyətlərini deaktiv edin</string>
manager/src/main/res/values-az/strings.xml:81:    <string name="adb_pairing_tutorial_content_network">Shizuku lokal şəbəkəyə daxil olmalıdır. Şəbəkə icazəsi ilə idarə olunur.</string>
manager/src/main/res/values-az/strings.xml:82:    <string name="adb_pairing_tutorial_content_finish">Shizikuya geri dön və Shizikunu başlat</string>
manager/src/main/res/values-az/strings.xml:83:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nəzərə alın ki, \"Simsiz debaq\" seçiminin sol hissəsi tıklana bilər, ona toxunmaq yeni səhifə açacaq. Yalnız sağdakı açara basmaq düzgün deyil.</string>
manager/src/main/res/values-az/strings.xml:84:    <string name="adb_pairing_tutorial_content_miui_2">Əks təqdirdə siz bildirişdə olan cütləşdirmə kodunu daxil edə bilməyəcəksiniz</string>
manager/src/main/res/values-az/strings.xml:85:    <string name="adb_pairing_tutorial_content_miui">MIUI istifadəçiləri sistem parametrlərində bildiriş tərzini \"Bildiriş\" - \"Bildiriş kölgəsi\"ndən \"Android\"ə keçirməli ola bilərlər</string>
manager/src/main/res/values-az/strings.xml:86:    <string name="adb_pairing_tutorial_content_notification_blocked">Cütləşmə prosesi Shizukudan gələn bildirişi görməyinizi tələb edir. Zəhmət olmasa, Shizuku-ya bildirişlər göndərməyə icazə verin.</string>
manager/src/main/res/values-az/strings.xml:87:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Cütləşdirməni tamamlamaq üçün bildirişdəki kodu daxil edin</string>
manager/src/main/res/values-az/strings.xml:88:    <string name="adb_pairing_tutorial_content_steps">\"Tərtibatçı seçimləri\" - \"Simsiz debaq\" daxil olun. \"Cihazı cütləşdirmə kodu ilə cütləşdir\" klikləyin, altı rəqəmli kod görəcəksiniz.</string>
manager/src/main/res/values-az/strings.xml:89:    <string name="adb_pairing_tutorial_content_notification">Shizukudan gələn bildiriş cütləşdirməni tamamlamağınız üçün sizə kömək edə bilər</string>
manager/src/main/res/values-az/strings.xml:90:    <string name="adb_pairing_tutorial_title">Shizuku-nu cihazınızla cütləşdirin</string>
manager/src/main/res/values-az/strings.xml:96:    <string name="adb_pairing_requires_multi_window_reason">Sistem cütləşmə dialoqunun həmişə görünməsini tələb edir, bölünmüş ekran rejimindən istifadə bu proqram və sistem dialoqunun eyni vaxtda görünməsinə imkan verən yeganə yoldur.</string>
manager/src/main/res/values-az/strings.xml:97:    <string name="adb_pairing_requires_multi_window">Əvvəlcə bölünmüş ekran (çoxu pəncərə) rejiminə daxil olun.</string>
manager/src/main/res/values-az/strings.xml:98:    <string name="dialog_adb_pairing_message">Zəhmət olmasa, aşağıdakı addımlarla cütləşdirmə etməyə başlayın: \"Tərtibatçı Seçimləri\" - \"Simsiz debaq\" - \"Cütləşdirmə kodundan istifadə edərək cihazın cütləşdirilməsi\".
manager/src/main/res/values-az/strings.xml:105:    <string name="dialog_adb_pairing_paring_code">Cütləşmə kodu</string>
manager/src/main/res/values-az/strings.xml:106:    <string name="dialog_adb_pairing_discovery">Cütləşdirmə servisi axtarılır</string>
manager/src/main/res/values-az/strings.xml:107:    <string name="dialog_adb_pairing_title">Cihaz ilə cütləşdir</string>
manager/src/main/res/values-az/strings.xml:108:    <string name="adb_pairing">Cütləşmə</string>
manager/src/main/res/values-b+es+419/strings.xml:4:    <string name="dialog_adb_pairing_paring_code">Código de emparejamiento</string>
manager/src/main/res/values-b+es+419/strings.xml:5:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
manager/src/main/res/values-b+es+419/strings.xml:6:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
manager/src/main/res/values-b+es+419/strings.xml:14:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
manager/src/main/res/values-b+es+419/strings.xml:15:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
manager/src/main/res/values-b+es+419/strings.xml:86:    <string name="dialog_adb_pairing_message">Por favor, inicie el emparejamiento mediante los siguientes pasos: \"Opciones de desarrollador\" - \"Depuración inalámbrica\" - \"Emparejar el dispositivo con el código de emparejamiento\".
manager/src/main/res/values-b+es+419/strings.xml:89:    <string name="adb_pairing">‎Emparejamiento‎</string>
manager/src/main/res/values-b+es+419/strings.xml:103:    <string name="adb_pairing_tutorial_content_notification">Shizuku te enviará una notificación para completar la vinculación</string>
manager/src/main/res/values-b+es+419/strings.xml:106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digita el código en la notificación para completar el emparejamiento.</string>
manager/src/main/res/values-b+es+419/strings.xml:107:    <string name="notification_adb_pairing_input_paring_code">Ingresar código de emparejamiento</string>
manager/src/main/res/values-b+es+419/strings.xml:108:    <string name="adb_pairing_tutorial_title">Vincula Shizuku con tu dispositivo</string>
manager/src/main/res/values-b+es+419/strings.xml:111:    <string name="notification_adb_pairing_failed_title">¡Hubo un problema al emparejar!</string>
manager/src/main/res/values-b+es+419/strings.xml:112:    <string name="notification_adb_pairing_retry">Reintentar</string>
manager/src/main/res/values-b+es+419/strings.xml:113:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notificación from Shizuku. Please allow Shizuku to post notifications.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.</string>
manager/src/main/res/values-ca/strings.xml:9:    <string name="dialog_adb_pairing_paring_code">Codi d\'aparellament</string>
manager/src/main/res/values-ca/strings.xml:10:    <string name="dialog_adb_pairing_discovery">S\'està buscant el servei d\'aparellament</string>
manager/src/main/res/values-ca/strings.xml:11:    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
manager/src/main/res/values-ca/strings.xml:12:    <string name="adb_pairing">Maridatge</string>
manager/src/main/res/values-cs/strings.xml:62:    <string name="adb_pairing_requires_multi_window_reason">Systém vyžaduje, aby bylo dialogové okno párování vždy viditelné, použití režimu rozdělené obrazovky je jediný způsob, jak nechat tuto aplikaci a systémový dialog viditelný současně.</string>
manager/src/main/res/values-cs/strings.xml:63:    <string name="adb_pairing_requires_multi_window">Nejprve prosím přejděte do režimu rozdělené obrazovky (více oken).</string>
manager/src/main/res/values-cs/strings.xml:64:    <string name="dialog_adb_pairing_message">Začněte párovat podle následujících kroků: „Možnosti pro vývojáře“ - „Bezdrátové ladění“ - „Párování zařízení pomocí párovacího kódu“.
manager/src/main/res/values-cs/strings.xml:75:    <string name="dialog_adb_pairing_paring_code">Kód pro párování</string>
manager/src/main/res/values-cs/strings.xml:76:    <string name="dialog_adb_pairing_discovery">Hledání zařízení pro párování</string>
manager/src/main/res/values-cs/strings.xml:77:    <string name="dialog_adb_pairing_title">Párovat se zařízením</string>
manager/src/main/res/values-cs/strings.xml:78:    <string name="adb_pairing">Párování</string>
manager/src/main/res/values-cs/strings.xml:94:    <string name="adb_pairing_tutorial_title">Spárovat Shizuku s vaším zařízením</string>
manager/src/main/res/values-cs/strings.xml:95:    <string name="adb_pairing_tutorial_content_steps">Otevřete \"Vývojářská Nastavení\" - \"Bezdrátové ladění\". Klikněte na \"Spárovat zařízení s párovacím kódem\", uvidíte šesti-místný kód.</string>
manager/src/main/res/values-cs/strings.xml:96:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Zadejte ten kód do oznámení aby jste dokončili párování.</string>
manager/src/main/res/values-cs/strings.xml:97:    <string name="adb_pairing_tutorial_content_miui_2">Jinak, možná nebudete moct zadat párovací kód do oznámení.</string>
manager/src/main/res/values-cs/strings.xml:108:    <string name="notification_channel_adb_pairing">Párování bezdrátového ladění</string>
manager/src/main/res/values-cs/strings.xml:109:    <string name="notification_adb_pairing_input_paring_code">Vložte párovací kód</string>
manager/src/main/res/values-cs/strings.xml:110:    <string name="notification_adb_pairing_service_found_title">Párovací služba nalezena</string>
manager/src/main/res/values-cs/strings.xml:111:    <string name="notification_adb_pairing_working_title">Párování probíhá</string>
manager/src/main/res/values-cs/strings.xml:112:    <string name="notification_adb_pairing_stop_searching">Přestaňte hledat</string>
manager/src/main/res/values-cs/strings.xml:113:    <string name="notification_adb_pairing_succeed_title">Párování bylo úspěšné</string>
manager/src/main/res/values-cs/strings.xml:114:    <string name="notification_adb_pairing_succeed_text">Nyní můžete spustit službu Shizuku.</string>
manager/src/main/res/values-cs/strings.xml:115:    <string name="notification_adb_pairing_failed_title">Párování selhalo</string>
manager/src/main/res/values-cs/strings.xml:116:    <string name="notification_adb_pairing_retry">Zkusit znovu</string>
manager/src/main/res/values-cs/strings.xml:118:    <string name="adb_pairing_tutorial_content_notification">Notifikace od Shizuku vám pomůže dokončit párování.</string>
manager/src/main/res/values-cs/strings.xml:119:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces párování vyžaduje interakci s oznámením od Shizuku. Prosím povolte Shizuku posílat oznámení.</string>
manager/src/main/res/values-cs/strings.xml:121:    <string name="adb_pairing_tutorial_content_finish">Běžte zpátky do Shizuku a spusťte Shizuku.</string>
manager/src/main/res/values-cs/strings.xml:122:    <string name="adb_pairing_tutorial_content_network">Shizuku potřebuje přístup k lokální síti, který je spravován oprávněním k síti.</string>
manager/src/main/res/values-cs/strings.xml:123:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Některé systémy (například MIUI) nepovolují aplikacím přístup k síti když nejsou viditelné, i když používají služby na popředí. Prosím zakažte optimalizace baterie na takových systémech.</string>
manager/src/main/res/values-cs/strings.xml:130:    <string name="adb_pairing_tutorial_content_miui">Uživatelé MIUI možná budou muset přepnout styl oznámení na \"Android\" z \"Oznámení\" - \"Lišta Oznámení\" v nastavení systému.</string>
manager/src/main/res/values-cs/strings.xml:134:    <string name="notification_adb_pairing_searching_for_service_title">Hledání párovací služby</string>
manager/src/main/res/values-cs/strings.xml:135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Prosím pamatujte, levá strana možnosti \"Bezdrátové ladění\" se dá rozkliknout, což otevře novou stranu. Pouhé přepnutí přepínače napravo je nesprávné.</string>
manager/src/main/res/values-de/strings.xml:30:    <string name="adb_pairing_requires_multi_window">Bitte zuerst in den Modus \"Geteilter Bildschirm\" (Mehrfenster) gehen.</string>
manager/src/main/res/values-de/strings.xml:42:    <string name="adb_pairing">Kopplung</string>
manager/src/main/res/values-de/strings.xml:81:    <string name="adb_pairing_requires_multi_window_reason">Der Kopplungsdialog muss immer sichtbar sein. Den Split-Screen Modus zu benutzen, ist der einzige Weg diese App und den Systemdialog zur selben Zeit sichtbar zu lassen.</string>
manager/src/main/res/values-de/strings.xml:82:    <string name="dialog_adb_pairing_paring_code">Kopplungscode</string>
manager/src/main/res/values-de/strings.xml:84:    <string name="dialog_adb_pairing_message">Bitte die Kopplung mit den folgenden Schritten straten: \"Entwickleroptionen\" - \"Kabelloses Debugging\" - \"Gerät mit Pairing-Code koppeln\".
manager/src/main/res/values-de/strings.xml:86:\nNachdem der Kopplungsrozess gestartet wurde, können Sie den Pairing-Code eingeben.</string>
manager/src/main/res/values-de/strings.xml:88:    <string name="dialog_adb_pairing_discovery">Nach Kopplungsdienst suchen</string>
manager/src/main/res/values-de/strings.xml:89:    <string name="dialog_adb_pairing_title">Mit Gerät koppeln</string>
manager/src/main/res/values-de/strings.xml:103:    <string name="notification_adb_pairing_service_found_title">Kopplungsdienst gefunden</string>
manager/src/main/res/values-de/strings.xml:104:    <string name="adb_pairing_tutorial_title">Shizuku mit Ihrem Gerät koppeln</string>
manager/src/main/res/values-de/strings.xml:105:    <string name="adb_pairing_tutorial_content_steps">\"Entwickleroptionen\" - \"Kabelloses Debugging\" wählen. Auf \"Gerät mit Pairing-Code koppeln\", ein sechsstelligen Code ist zusehen.</string>
manager/src/main/res/values-de/strings.xml:106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Code aus der Benachrichtigung eingeben, um die Kopplung abzuschließen.</string>
manager/src/main/res/values-de/strings.xml:107:    <string name="adb_pairing_tutorial_content_miui_2">Andernfalls können Sie den Kopplungscode möglicherweise nicht über die Meldung eingeben.</string>
manager/src/main/res/values-de/strings.xml:108:    <string name="notification_adb_pairing_stop_searching">Suche beenden</string>
manager/src/main/res/values-de/strings.xml:109:    <string name="notification_adb_pairing_searching_for_service_title">Nach Kopplungsdienst suchen</string>
manager/src/main/res/values-de/strings.xml:110:    <string name="notification_adb_pairing_succeed_title">Erfolgreich gekoppelt</string>
manager/src/main/res/values-de/strings.xml:111:    <string name="notification_adb_pairing_succeed_text">Sie können den Shizuku-Dienst jetzt starten.</string>
manager/src/main/res/values-de/strings.xml:112:    <string name="notification_adb_pairing_failed_title">Koppeln fehlgeschlagen</string>
manager/src/main/res/values-de/strings.xml:113:    <string name="notification_adb_pairing_retry">Wiederholen</string>
manager/src/main/res/values-de/strings.xml:114:    <string name="notification_channel_adb_pairing">Kabellose Debugging-Kopplung</string>
manager/src/main/res/values-de/strings.xml:115:    <string name="notification_adb_pairing_input_paring_code">Kopplungscode eingeben</string>
manager/src/main/res/values-de/strings.xml:116:    <string name="notification_adb_pairing_working_title">Koppeln läuft</string>
manager/src/main/res/values-de/strings.xml:117:    <string name="adb_pairing_tutorial_content_notification">Eine Benachrichtigung von Shizuku wird Ihnen helfen, die Kopplung abzuschließen.</string>
manager/src/main/res/values-de/strings.xml:120:    <string name="adb_pairing_tutorial_content_miui">MIUI-Nutzer müssen in den Systemeinstellungen unter \"Benachrichtigung\" - \"Benachrichtigungsleiste\" möglicherweise den Benachrichtigungsstil auf \"Android\" umstellen.</string>
manager/src/main/res/values-de/strings.xml:121:    <string name="adb_pairing_tutorial_content_finish">Zurück zu Shizuku und Shizuku starten.</string>
manager/src/main/res/values-de/strings.xml:123:    <string name="adb_pairing_tutorial_content_notification_blocked">Für den Kopplungssprozess müssen Sie mit einer Benachrichtigung von Shizuku interagieren. Bitte Shizuku erlauben, Benachrichtigungen zu posten.</string>
manager/src/main/res/values-de/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku muss auf das lokale Netzwerk zugreifen. Dies wird durch die Netzwerkberechtigung gesteuert.</string>
manager/src/main/res/values-de/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Einige Systeme (z. B. MIUI) verbieten Apps den Netzwerkzugriff, wenn sie nicht sichtbar sind, selbst wenn die App standardmäßig einen Vordergrunddienst verwendet. Bitte auf solchen Systemen die Akku-Optimierungsfunktionen für Shizuku deaktivieren.</string>
manager/src/main/res/values-de/strings.xml:135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Bitte beachte, dass der linke Teil der \"Wireless debugging\"-Option anklickbar ist; wird es angetippt öffnet es eine neue Seite. Lediglich den Schalter auf der rechten Seite umzulegen ist falsch.</string>
manager/src/main/res/values-el/strings.xml:5:    <string name="dialog_adb_pairing_paring_code">Κωδικός σύζευξης</string>
manager/src/main/res/values-el/strings.xml:6:    <string name="dialog_adb_pairing_discovery">Αναζήτηση για υπηρεσία σύζευξης</string>
manager/src/main/res/values-el/strings.xml:7:    <string name="dialog_adb_pairing_title">Σύζευξη με συσκευή</string>
manager/src/main/res/values-el/strings.xml:8:    <string name="adb_pairing">Σύζευξη</string>
manager/src/main/res/values-es-rCL/strings.xml:16:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
manager/src/main/res/values-es-rCL/strings.xml:17:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
manager/src/main/res/values-es/strings.xml:19:    <string name="adb_pairing">Vinculando</string>
manager/src/main/res/values-es/strings.xml:40:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
manager/src/main/res/values-es/strings.xml:41:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:42:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:45:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
manager/src/main/res/values-es/strings.xml:46:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
manager/src/main/res/values-es/strings.xml:52:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
manager/src/main/res/values-es/strings.xml:53:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
manager/src/main/res/values-es/strings.xml:54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
manager/src/main/res/values-es/strings.xml:55:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
manager/src/main/res/values-es/strings.xml:56:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
manager/src/main/res/values-es/strings.xml:57:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
manager/src/main/res/values-es/strings.xml:58:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
manager/src/main/res/values-es/strings.xml:66:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
manager/src/main/res/values-es/strings.xml:69:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
manager/src/main/res/values-es/strings.xml:70:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
manager/src/main/res/values-es/strings.xml:71:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
manager/src/main/res/values-es/strings.xml:72:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
manager/src/main/res/values-es/strings.xml:100:    <string name="notification_adb_pairing_retry">Reintentar</string>
manager/src/main/res/values-es/strings.xml:101:    <string name="notification_adb_pairing_failed_title">Fallo de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:102:    <string name="notification_adb_pairing_succeed_text">Puede iniciar el servicio Shizuku ahora.</string>
manager/src/main/res/values-es/strings.xml:103:    <string name="notification_adb_pairing_succeed_title">Emparejado completo</string>
manager/src/main/res/values-es/strings.xml:104:    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
manager/src/main/res/values-es/strings.xml:105:    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
manager/src/main/res/values-es/strings.xml:106:    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:107:    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:108:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:109:    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
manager/src/main/res/values-fa/strings.xml:30:    <string name="adb_pairing">مرتبط کردن</string>
manager/src/main/res/values-fa/strings.xml:31:    <string name="dialog_adb_pairing_title">مرتبط کردن با دستگاه</string>
manager/src/main/res/values-fa/strings.xml:32:    <string name="dialog_adb_pairing_discovery">جستجوی خدمات مرتبط کردن</string>
manager/src/main/res/values-fa/strings.xml:33:    <string name="dialog_adb_pairing_paring_code">رمز مرتبط کردن</string>
manager/src/main/res/values-fa/strings.xml:37:    <string name="dialog_adb_pairing_message">لطفاً مرتبط کردن را با مراحل زیر شروع کنید: \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" - \"مرتبط کردن دستگاه با استفاده از رمز مرتبط سازی\".\n\nپس از شروع فرآیند جفت‌سازی، می‌توانید رمز جفت‌سازی را وارد کنید.</string>
manager/src/main/res/values-fa/strings.xml:38:    <string name="adb_pairing_requires_multi_window">لطفاً ابتدا وارد حالت تقسیم صفحه (چند پنجره) شوید.</string>
manager/src/main/res/values-fa/strings.xml:39:    <string name="adb_pairing_requires_multi_window_reason">دستگاه نیاز دارد گفتگوی جفت‌سازی همیشه قابل مشاهده باشد، استفاده از حالت تقسیم صفحه تنها راهی است که به این برنامه و گفتگوی دستگاه اجازه می‌دهد همزمان قابل مشاهده باشند.</string>
manager/src/main/res/values-fa/strings.xml:44:    <string name="adb_pairing_tutorial_title">برنامه Shizuku را با دستگاه خود مرتبط کنید</string>
manager/src/main/res/values-fa/strings.xml:45:    <string name="adb_pairing_tutorial_content_notification">یک اعلان از Shizuku به شما امکان می دهد مرتبط کردن را تکمیل کنید.</string>
manager/src/main/res/values-fa/strings.xml:46:    <string name="adb_pairing_tutorial_content_steps">وارد \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" شوید.  روی \"مرتبط کردن دستگاه با رمز مرتبط‌سازی\" ضربه بزنید، یک رمز شش رقمی خواهید دید.</string>
manager/src/main/res/values-fa/strings.xml:47:    <string name="adb_pairing_tutorial_content_enter_pairing_code">برای تکمیل مرتبط سازی، رمز شش رقمی را در اعلان وارد کنید.</string>
manager/src/main/res/values-fa/strings.xml:48:    <string name="adb_pairing_tutorial_content_notification_blocked">فرآیند مرتبط شدن به شما نیاز دارد که با اعلان Shizuku تعامل داشته باشید. لطفاً به Shizuku اجازه دهید تا اعلان‌ها را ارسال کند.</string>
manager/src/main/res/values-fa/strings.xml:49:    <string name="adb_pairing_tutorial_content_miui">کاربران MIUI ممکن است نیاز داشته باشند که در تنظیمات دستگاه، سبک اعلان را به \"اندروید\" از \"اعلان ها\" - \"سایه اعلان\" تغییر دهند.</string>
manager/src/main/res/values-fa/strings.xml:50:    <string name="adb_pairing_tutorial_content_miui_2">در غیر این صورت، ممکن است نتوانید رمز مرتبط سازی را از اعلان وارد کنید.</string>
manager/src/main/res/values-fa/strings.xml:51:    <string name="adb_pairing_tutorial_content_left_is_clickable">لطفاً توجه داشته باشید، قسمت سمت راست گزینه \"اشکال زدایی بی‌سیم\" قابل لمس است، با ضربه زدن روی آن صفحه جدیدی باز می شود. فقط روشن کردن دکمه سمت چپ کافی نیست.</string>
manager/src/main/res/values-fa/strings.xml:52:    <string name="adb_pairing_tutorial_content_finish">به Shizuku برگردید و Shizuku را راه‌اندازی کنید.</string>
manager/src/main/res/values-fa/strings.xml:53:    <string name="adb_pairing_tutorial_content_network">برنامه Shizuku نیاز به دسترسی به شبکه محلی دارد. زیرا توسط مجوز شبکه مدیریت می شود.</string>
manager/src/main/res/values-fa/strings.xml:54:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">برخی از دستگاه ها (مانند MIUI) به برنامه‌ها اجازه دسترسی به شبکه را زمانی که قابل مشاهده نیستند، نمی‌دهند، حتی اگر برنامه از خدمات پیش‌زمینه به‌عنوان استاندارد استفاده کند. لطفاً ویژگی‌های بهینه‌سازی باتری را برای Shizuku در چنین دستگاه‌هایی غیرفعال کنید.</string>
manager/src/main/res/values-fa/strings.xml:118:    <string name="notification_channel_adb_pairing">مرتبط سازی اشکال‌زدایی بی‌سیم</string>
manager/src/main/res/values-fa/strings.xml:119:    <string name="notification_adb_pairing_input_paring_code">وارد کردن رمز مرتبط سازی</string>
manager/src/main/res/values-fa/strings.xml:120:    <string name="notification_adb_pairing_searching_for_service_title">جستجوی خدمات مرتبط سازی</string>
manager/src/main/res/values-fa/strings.xml:121:    <string name="notification_adb_pairing_service_found_title">خدمات مرتبط سازی پیدا شد</string>
manager/src/main/res/values-fa/strings.xml:122:    <string name="notification_adb_pairing_stop_searching">توقف جستجو</string>
manager/src/main/res/values-fa/strings.xml:123:    <string name="notification_adb_pairing_working_title">مرتبط سازی در حال انجام است</string>
manager/src/main/res/values-fa/strings.xml:124:    <string name="notification_adb_pairing_succeed_title">مرتبط سازی با موفقیت انجام شد</string>
manager/src/main/res/values-fa/strings.xml:125:    <string name="notification_adb_pairing_succeed_text">اکنون می توانید خدمات Shizuku را راه اندازی کنید.</string>
manager/src/main/res/values-fa/strings.xml:126:    <string name="notification_adb_pairing_failed_title">مرتبط سازی انجام نشد</string>
manager/src/main/res/values-fa/strings.xml:127:    <string name="notification_adb_pairing_retry">سعی مجدد</string>
manager/src/main/res/values-fil/strings.xml:37:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Sa ilang sistema (tulad ng MIUI), hindi maa-access ng mga app ang network kapag hindi sila nakikita, kahit gumagamit ang app ng pangkaraniwang foreground na serbisyo. Patayin ang pag-optimize ng baterya para sa Shizuku sa mga sistemang iyon.</string>
manager/src/main/res/values-fil/strings.xml:38:    <string name="adb_pairing_tutorial_content_network">Kailangang ma-access ng Shizuku ang lokal na network. Kinokontrol ito ng pahintulot sa network.</string>
manager/src/main/res/values-fil/strings.xml:39:    <string name="adb_pairing_tutorial_content_finish">Bumalik sa Shizuku at simulan ang Shizuku.</string>
manager/src/main/res/values-fil/strings.xml:40:    <string name="adb_pairing_tutorial_content_left_is_clickable">Tandaan, ang kaliwang bahagi ng \"Wireless na pag-debug\" ay napipindot, nagbubukas ito ng bagong pahina. Mali kung pipindutin mo lang ang switch sa kanan.</string>
manager/src/main/res/values-fil/strings.xml:41:    <string name="adb_pairing_tutorial_content_miui_2">Kung hindi mo ito gagawin, maaaring hindi mo mailalagay ang code ng pagpapares sa notipikasyon.</string>
manager/src/main/res/values-fil/strings.xml:42:    <string name="adb_pairing_tutorial_content_miui">Maaaring kailangan ng mga gumagamit ng MIUI na gawing \"Android\" ang estilo ng notipikasyon sa \"Notification\" - \"Notification shade\" sa system settings.</string>
manager/src/main/res/values-fil/strings.xml:43:    <string name="adb_pairing_tutorial_content_notification_blocked">Kailangan mong makisalamuha sa isang notipikasyon mula sa Shizuku para makumpleto ang proseso sa pagpapares. Mangyaring payagan ang Shizuku na magpadala ng mga notipikasyon.</string>
manager/src/main/res/values-fil/strings.xml:44:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Ilagay ang code sa notipikasyon para makumpleto ang pagpapares.</string>
manager/src/main/res/values-fil/strings.xml:45:    <string name="adb_pairing_tutorial_content_steps">Pumunta sa \"Mga opsyon ng developer\" - \"Wireless na pag-debug\". Pindutin ang \"Pinapares ang device gamit ang code ng pagpapares\", may anim-na-numerong code kang makikita.</string>
manager/src/main/res/values-fil/strings.xml:46:    <string name="adb_pairing_tutorial_content_notification">Tutulungan ka ng isang notipikasyon mula sa Shizuku na tapusin ang pagpapares.</string>
manager/src/main/res/values-fil/strings.xml:47:    <string name="adb_pairing_tutorial_title">Ipares ang Shizuku sa device mo</string>
manager/src/main/res/values-fil/strings.xml:53:    <string name="adb_pairing_requires_multi_window_reason">Kailangan ng sistemang laging makita ang diyalogo ng pagpapares, kaya split-screen mode lang ang paraan para makita ang app na ito at ang diyalogo ng sistema nang sabay.</string>
manager/src/main/res/values-fil/strings.xml:54:    <string name="adb_pairing_requires_multi_window">Pumunta muna sa split-screen (multi-window) mode.</string>
manager/src/main/res/values-fil/strings.xml:55:    <string name="dialog_adb_pairing_message">Mangyaring simulan ang pagpapares, pumunta sa: \"Mga opsyon ng developer\" - \"Wireless na pag-debug\" - \"Pinapares ang device gamit ang code ng pagpapares\".
manager/src/main/res/values-fil/strings.xml:62:    <string name="dialog_adb_pairing_paring_code">Code ng pagpapares</string>
manager/src/main/res/values-fil/strings.xml:63:    <string name="dialog_adb_pairing_discovery">Hinahanap ang serbisyo ng pagpapares</string>
manager/src/main/res/values-fil/strings.xml:64:    <string name="dialog_adb_pairing_title">Makipagpares sa device</string>
manager/src/main/res/values-fil/strings.xml:65:    <string name="adb_pairing">Pagpapares</string>
manager/src/main/res/values-fil/strings.xml:89:    <string name="notification_adb_pairing_failed_title">Nagkaproblema sa pagpapares</string>
manager/src/main/res/values-fil/strings.xml:90:    <string name="notification_adb_pairing_succeed_text">Masisimulan mo na ngayon ang serbisyo ng Shizuku.</string>
manager/src/main/res/values-fil/strings.xml:91:    <string name="notification_adb_pairing_succeed_title">Matagumpay na nakapagpares</string>
manager/src/main/res/values-fil/strings.xml:92:    <string name="notification_adb_pairing_working_title">Kasalukuyang nagpapares</string>
manager/src/main/res/values-fil/strings.xml:93:    <string name="notification_adb_pairing_stop_searching">Ihinto ang paghahanap</string>
manager/src/main/res/values-fil/strings.xml:94:    <string name="notification_adb_pairing_service_found_title">Nakahanap ng serbisyo sa pagpapares</string>
manager/src/main/res/values-fil/strings.xml:95:    <string name="notification_adb_pairing_searching_for_service_title">Naghahanap ng serbisyo sa pagpapares</string>
manager/src/main/res/values-fil/strings.xml:97:    <string name="notification_adb_pairing_input_paring_code">Ilagay ang code ng pagpapares</string>
manager/src/main/res/values-fil/strings.xml:98:    <string name="notification_channel_adb_pairing">Pagpapares ng wireless na pag-debug</string>
manager/src/main/res/values-fil/strings.xml:125:    <string name="notification_adb_pairing_retry">Subukan ulit</string>
manager/src/main/res/values-fr/strings.xml:5:    <string name="dialog_adb_pairing_discovery">Recherche du service d\'association</string>
manager/src/main/res/values-fr/strings.xml:6:    <string name="dialog_adb_pairing_title">Associer avec l\'appareil</string>
manager/src/main/res/values-fr/strings.xml:7:    <string name="adb_pairing">Association</string>
manager/src/main/res/values-fr/strings.xml:25:    <string name="notification_adb_pairing_retry">Réessayer</string>
manager/src/main/res/values-fr/strings.xml:26:    <string name="notification_adb_pairing_failed_title">L\'association a échoué</string>
manager/src/main/res/values-fr/strings.xml:27:    <string name="notification_adb_pairing_succeed_text">Vous pouvez démarrer le service de Shizuku maintenant.</string>
manager/src/main/res/values-fr/strings.xml:28:    <string name="notification_adb_pairing_succeed_title">Association terminée</string>
manager/src/main/res/values-fr/strings.xml:29:    <string name="notification_adb_pairing_working_title">Association en cours</string>
manager/src/main/res/values-fr/strings.xml:30:    <string name="notification_adb_pairing_stop_searching">Arrêter de chercher</string>
manager/src/main/res/values-fr/strings.xml:31:    <string name="notification_adb_pairing_service_found_title">Service d\'association trouvé</string>
manager/src/main/res/values-fr/strings.xml:32:    <string name="notification_adb_pairing_searching_for_service_title">Recherche du service d\'association</string>
manager/src/main/res/values-fr/strings.xml:33:    <string name="notification_adb_pairing_input_paring_code">Entrer le code d\'association</string>
manager/src/main/res/values-fr/strings.xml:34:    <string name="notification_channel_adb_pairing">Association du débogage sans fil</string>
manager/src/main/res/values-fr/strings.xml:83:    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
manager/src/main/res/values-fr/strings.xml:84:    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
manager/src/main/res/values-fr/strings.xml:85:    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
manager/src/main/res/values-fr/strings.xml:86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
manager/src/main/res/values-fr/strings.xml:87:    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
manager/src/main/res/values-fr/strings.xml:88:    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
manager/src/main/res/values-fr/strings.xml:89:    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
manager/src/main/res/values-fr/strings.xml:94:    <string name="adb_pairing_requires_multi_window_reason">Le système nécessite que la fenêtre d\'association soit toujours visible, l\'utilisation du mode écran partagé est la seule manière de laisser cette appli et la fenêtre système visibles au même moment.</string>
manager/src/main/res/values-fr/strings.xml:95:    <string name="adb_pairing_requires_multi_window">Merci d\'activer le mode écran partagé (mode multi-fenêtres) d\'abord.</string>
manager/src/main/res/values-fr/strings.xml:96:    <string name="dialog_adb_pairing_message">Merci de démarrer l\'association en suivant les étapes suivantes : \"Options pour les développeurs\" - \"Débogage sans fil\" - \"Associer avec un code d\'association\".\n\nAprès que le processus d\'association ai démarré, vous serez capable d\'entrer le code d\'association.</string>
manager/src/main/res/values-fr/strings.xml:99:    <string name="dialog_adb_pairing_paring_code">Code d\'association</string>
manager/src/main/res/values-fr/strings.xml:118:    <string name="adb_pairing_tutorial_content_miui_2">Sinon, vous ne pourrez peut-être pas saisir le code d\'association depuis la notification.</string>
manager/src/main/res/values-fr/strings.xml:119:    <string name="adb_pairing_tutorial_content_network">Shizuku requiert l\'accès au réseau local. C\'est contrôlé par l\'autorisation réseau.</string>
manager/src/main/res/values-fr/strings.xml:120:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Certains systèmes (tels que MIUI) interdisent aux applis d\'accéder au réseau quand elles ne sont pas visibles, même si l\'appli utilise un service de premier plan comme standard. Merci de désactiver l\'optimisation de la batterie pour Shizuku sur de tels systèmes.</string>
manager/src/main/res/values-fr/strings.xml:122:    <string name="adb_pairing_tutorial_content_left_is_clickable">Veuillez noter que la partie gauche de l\'option \"Débogage sans fil\" est clickable, la tapper va ouvrir une nouvelle page. Seulement activer le commutateur à droite est incorrect.</string>
manager/src/main/res/values-hu/strings.xml:29:    <string name="adb_pairing">Párosítás</string>
manager/src/main/res/values-hu/strings.xml:30:    <string name="dialog_adb_pairing_title">Párosítás a készülékkel</string>
manager/src/main/res/values-hu/strings.xml:31:    <string name="dialog_adb_pairing_discovery">Párosítási szolgáltatás keresése</string>
manager/src/main/res/values-hu/strings.xml:32:    <string name="dialog_adb_pairing_paring_code">Párosítási kód</string>
manager/src/main/res/values-hu/strings.xml:36:    <string name="dialog_adb_pairing_message">Kezdje el a párosítást a következő lépésekkel: \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" - \"Eszköz párosítása párosítási kóddal\".\n\nA párosítási folyamat megkezdése után beírhatja a párosítási kódot.</string>
manager/src/main/res/values-hu/strings.xml:37:    <string name="adb_pairing_requires_multi_window">Kérjük, először lépjen az osztott képernyős (több ablakos) módba.</string>
manager/src/main/res/values-hu/strings.xml:38:    <string name="adb_pairing_requires_multi_window_reason">A rendszer megköveteli, hogy a párosítási párbeszédpanel mindig látható legyen, az osztott képernyős mód az egyetlen módja annak, hogy ez az alkalmazás és a rendszer párbeszédpanel egyszerre látható legyen.</string>
manager/src/main/res/values-hu/strings.xml:43:    <string name="adb_pairing_tutorial_title">Párosítsa a Shizukut készülékével</string>
manager/src/main/res/values-hu/strings.xml:44:    <string name="adb_pairing_tutorial_content_notification">A Shizuku értesítése segít a párosítás befejezésében.</string>
manager/src/main/res/values-hu/strings.xml:45:    <string name="adb_pairing_tutorial_content_steps">Lépjen a \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" menüpontra. Koppintson az \"Eszköz párosítása párosítási kóddal\" lehetőségre, és megjelenik egy hatjegyű kód.</string>
manager/src/main/res/values-hu/strings.xml:46:    <string name="adb_pairing_tutorial_content_enter_pairing_code">A párosítás befejezéséhez írja be az értesítésben lévő kódot.</string>
manager/src/main/res/values-hu/strings.xml:47:    <string name="adb_pairing_tutorial_content_notification_blocked">A párosítási folyamat során kapcsolatba kell lépni Shizuku értesítésével. Kérjük, engedélyezze a Shizukunak, hogy értesítéseket tegyen közzé.</string>
manager/src/main/res/values-hu/strings.xml:48:    <string name="adb_pairing_tutorial_content_miui">Előfordulhat, hogy a MIUI-felhasználóknak át kell váltaniuk az értesítési stílust \"Android\"-ra a \"Értesítés\" - \"Értesítési árnyék\" lehetőségről a rendszerbeállításokban.</string>
manager/src/main/res/values-hu/strings.xml:49:    <string name="adb_pairing_tutorial_content_miui_2">Ellenkező esetben előfordulhat, hogy nem tudja megadni a párosítási kódot az értesítésből.</string>
manager/src/main/res/values-hu/strings.xml:50:    <string name="adb_pairing_tutorial_content_left_is_clickable">Felhívjuk figyelmét, hogy a \"Vezeték nélküli hibakeresés\" opció bal oldali része kattintható, rákattintva egy új oldal nyílik meg. A jobb oldali kapcsoló bekapcsolása helytelen.</string>
manager/src/main/res/values-hu/strings.xml:51:    <string name="adb_pairing_tutorial_content_finish">Vissza és Shizuku elindítása.</string>
manager/src/main/res/values-hu/strings.xml:52:    <string name="adb_pairing_tutorial_content_network">A Shizukunak hozzá kell férnie a helyi hálózathoz. A hálózati engedély vezérli.</string>
manager/src/main/res/values-hu/strings.xml:53:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Egyes rendszerek (például a MIUI) nem engedélyezik az alkalmazások számára, hogy hozzáférjenek a hálózathoz ha nem láthatók, még akkor sem, ha az alkalmazás alapértelmezés szerint előtérbeli szolgáltatást használ. Kapcsolja ki a Shizuku akku optimalizálási funkcióit az ilyen rendszereken.</string>
manager/src/main/res/values-hu/strings.xml:117:    <string name="notification_channel_adb_pairing">Vezeték nélküli hibakeresés pairing</string>
manager/src/main/res/values-hu/strings.xml:118:    <string name="notification_adb_pairing_input_paring_code">Írja be a párosítási kódot</string>
manager/src/main/res/values-hu/strings.xml:119:    <string name="notification_adb_pairing_searching_for_service_title">Párosítási szolgáltatás keresése</string>
manager/src/main/res/values-hu/strings.xml:120:    <string name="notification_adb_pairing_service_found_title">Párosítási szolgáltatás található</string>
manager/src/main/res/values-hu/strings.xml:121:    <string name="notification_adb_pairing_stop_searching">A keresés leállítása</string>
manager/src/main/res/values-hu/strings.xml:122:    <string name="notification_adb_pairing_working_title">A párosítás folyamatban</string>
manager/src/main/res/values-hu/strings.xml:123:    <string name="notification_adb_pairing_succeed_title">A párosítás sikeres</string>
manager/src/main/res/values-hu/strings.xml:124:    <string name="notification_adb_pairing_succeed_text">Most elindíthatja a Shizuku szolgáltatást.</string>
manager/src/main/res/values-hu/strings.xml:125:    <string name="notification_adb_pairing_failed_title">A párosítás nem sikerült</string>
manager/src/main/res/values-hu/strings.xml:126:    <string name="notification_adb_pairing_retry">Újra</string>
manager/src/main/res/values-hy/strings.xml:51:    <string name="adb_pairing_requires_multi_window_reason">Համակարգին անհրաժեշտ է որ զուգման պատուհանը միշտ երևա։ Էկրանի կիսման ռեժիմը միակ միջոցն է որ այս ծրագիրը և զուգման պատուհանը միաժամանակ երևան։</string>
manager/src/main/res/values-hy/strings.xml:52:    <string name="adb_pairing_requires_multi_window">Սկզբում միացրեք էկրանի կիսման ռեժիմը։</string>
manager/src/main/res/values-hy/strings.xml:53:    <string name="dialog_adb_pairing_message">Սկսեք զուգելը հետևյալ քայլերով. «Ծրագրավորողի կարգավորումներ» - «Անլար կարգաբերում» - «Զուգել սարքը զուգվելու կոդով»։
manager/src/main/res/values-hy/strings.xml:60:    <string name="dialog_adb_pairing_title">Զուգել սարքի հետ</string>
manager/src/main/res/values-hy/strings.xml:61:    <string name="dialog_adb_pairing_discovery">Որոնվում է զուգելու ծառայությունը</string>
manager/src/main/res/values-hy/strings.xml:62:    <string name="dialog_adb_pairing_paring_code">Զուգելու կոդ</string>
manager/src/main/res/values-hy/strings.xml:63:    <string name="adb_pairing">Զուգավորում</string>
manager/src/main/res/values-id/strings.xml:8:    <string name="dialog_adb_pairing_message">Harap mulai penyambungan melalui langkah berikut: \"Pilihan Pengembang\" – \"Debug Nirkabel\" – \"Sambungkan perangkat dengan kode penghubung\".
manager/src/main/res/values-id/strings.xml:11:    <string name="adb_pairing_requires_multi_window_reason">Sistem mengharuskan dialog penyambungan untuk selalu terlihat, hal ini hanya bisa diakali dengan mode layar pisah (split-screen) untuk membuat Shizuku dan dialog sistem muncul secara bersamaan.</string>
manager/src/main/res/values-id/strings.xml:39:    <string name="adb_pairing">Sambungkan</string>
manager/src/main/res/values-id/strings.xml:40:    <string name="dialog_adb_pairing_title">Sambungkan dengan perangkat</string>
manager/src/main/res/values-id/strings.xml:41:    <string name="dialog_adb_pairing_discovery">Mencari layanan penyambung</string>
manager/src/main/res/values-id/strings.xml:42:    <string name="dialog_adb_pairing_paring_code">Kode penghubung</string>
manager/src/main/res/values-id/strings.xml:45:    <string name="adb_pairing_requires_multi_window">Harap pindah ke mode layar pisah (split-screen) terlebih dahulu.</string>
manager/src/main/res/values-id/strings.xml:103:    <string name="adb_pairing_tutorial_content_miui">Pengguna MIUI mungkin perlu mengubah gaya pemberitahuan ke \"Android\" dari \"Pemberitahuan\" - \"Bayangan pemberitahuan\" di pengaturan sistem.</string>
manager/src/main/res/values-id/strings.xml:105:    <string name="adb_pairing_tutorial_content_notification">Notifikasi dari Shizuku akan membantu Anda untuk menyelesaikan pemasangan.</string>
manager/src/main/res/values-id/strings.xml:106:    <string name="adb_pairing_tutorial_content_steps">Masuk \"Opsi developer\" - \"Debug nirkabel\". Sentuh \"Sambungkan perangkat dengan kode penghubung\", Anda akan melihat enam digit kode.</string>
manager/src/main/res/values-id/strings.xml:107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Masukkan kode pada notifikasi untuk menyelesaikan penyambungan.</string>
manager/src/main/res/values-id/strings.xml:108:    <string name="notification_channel_adb_pairing">Pemasangan debug nirkabel</string>
manager/src/main/res/values-id/strings.xml:109:    <string name="notification_adb_pairing_input_paring_code">Masukkan kode penyambungan</string>
manager/src/main/res/values-id/strings.xml:110:    <string name="notification_adb_pairing_searching_for_service_title">Mencari layanan penyambungan</string>
manager/src/main/res/values-id/strings.xml:111:    <string name="notification_adb_pairing_service_found_title">Layanan penyambungan ditemukan</string>
manager/src/main/res/values-id/strings.xml:112:    <string name="notification_adb_pairing_stop_searching">Berhenti mencari</string>
manager/src/main/res/values-id/strings.xml:113:    <string name="notification_adb_pairing_succeed_text">Anda dapat memulai layanan Shizuku sekarang.</string>
manager/src/main/res/values-id/strings.xml:114:    <string name="notification_adb_pairing_failed_title">Penyambungan gagal</string>
manager/src/main/res/values-id/strings.xml:115:    <string name="notification_adb_pairing_retry">Ulangi</string>
manager/src/main/res/values-id/strings.xml:116:    <string name="adb_pairing_tutorial_title">Pasangkan Shizuku dengan perangkat Anda</string>
manager/src/main/res/values-id/strings.xml:117:    <string name="notification_adb_pairing_working_title">Penyambungan dalam proses</string>
manager/src/main/res/values-id/strings.xml:118:    <string name="notification_adb_pairing_succeed_title">Penyambungan berhasil</string>
manager/src/main/res/values-id/strings.xml:120:    <string name="adb_pairing_tutorial_content_notification_blocked">Proses penyambungan membutuhkan Anda untuk berinteraksi dengan notifikasi dari Shizuku. Mohon izinkan Shizuku untuk mengirim pemberitahuan.</string>
manager/src/main/res/values-id/strings.xml:122:    <string name="adb_pairing_tutorial_content_finish">Kembali ke Shizuku dan mulai Shizuku.</string>
manager/src/main/res/values-id/strings.xml:123:    <string name="adb_pairing_tutorial_content_left_is_clickable">Harap dicatat, bagian kiri dari opsi \"Debug nirkabel \" dapat diklik, mengetuknya akan membuka halaman baru. Hanya menyalakan sakelar di sebelah kanan yang salah.</string>
manager/src/main/res/values-id/strings.xml:124:    <string name="adb_pairing_tutorial_content_miui_2">Jika tidak, Anda mungkin tidak dapat memasukan kode penyandingan dari notifikasi.</string>
manager/src/main/res/values-id/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku membutuhkan akses ke jaringan lokal. Itu dikontrol oleh izin jaringan.</string>
manager/src/main/res/values-id/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Beberapa sistem (seperti MIUI) melarang aplikasi untuk mengakses jaringan ketika tidak terlihat, bahkan jika aplikasi berjalan dilatar depan. Tolong matikan fitur optimisasi baterai untuk Shizuku pada sistem tersebut.</string>
manager/src/main/res/values-it/strings.xml:21:    <string name="adb_pairing">Accoppiamento</string>
manager/src/main/res/values-it/strings.xml:22:    <string name="dialog_adb_pairing_title">Accoppia con il dispositivo</string>
manager/src/main/res/values-it/strings.xml:23:    <string name="dialog_adb_pairing_discovery">Ricerca del servizio di accoppiamento</string>
manager/src/main/res/values-it/strings.xml:24:    <string name="dialog_adb_pairing_paring_code">Codice di accoppiamento</string>
manager/src/main/res/values-it/strings.xml:27:    <string name="adb_pairing_requires_multi_window">Entra prima nella modalità schermo diviso (multi-finestra).</string>
manager/src/main/res/values-it/strings.xml:28:    <string name="adb_pairing_requires_multi_window_reason">Il sistema richiede che la finestra di dialogo di accoppiamento sia sempre visibile, l\'utilizzo della modalità schermo diviso è l\'unico modo per rendere visibili contemporaneamente l\'app e la finestra di dialogo di sistema.</string>
manager/src/main/res/values-it/strings.xml:33:    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
manager/src/main/res/values-it/strings.xml:34:    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
manager/src/main/res/values-it/strings.xml:35:    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
manager/src/main/res/values-it/strings.xml:36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
manager/src/main/res/values-it/strings.xml:37:    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
manager/src/main/res/values-it/strings.xml:38:    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
manager/src/main/res/values-it/strings.xml:39:    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
manager/src/main/res/values-it/strings.xml:46:    <string name="dialog_adb_pairing_message">Inizia l\'accoppiamento con i seguenti passaggi: \"Opzioni sviluppatore\" - \"Debug wireless\" - \"Accoppiamento del dispositivo tramite codice di associazione\".
manager/src/main/res/values-it/strings.xml:50:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Alcuni sistemi (come MIUI) non consentono alle app di accedere alla rete quando queste non sono visibili, anche se l\'app utilizza il servizio in primo piano come standard. Disattiva le funzioni di ottimizzazione della batteria per Shizuku su tali sistemi.</string>
manager/src/main/res/values-it/strings.xml:51:    <string name="adb_pairing_tutorial_content_miui_2">In caso contrario, potresti non essere in grado di inserire il codice di accoppiamento dalla notifica.</string>
manager/src/main/res/values-it/strings.xml:57:    <string name="adb_pairing_tutorial_content_network">Shizuku ha bisogno di accedere alla rete locale. È controllato dal permesso di rete.</string>
manager/src/main/res/values-it/strings.xml:81:    <string name="adb_pairing_tutorial_content_left_is_clickable">Tieni presente che la parte a sinistra dell\'opzione \"Debug wireless\" è selezionabile, toccandola si aprirà una nuova pagina. Solo la pressione dell\'interruttore a destra non è corretta.</string>
manager/src/main/res/values-it/strings.xml:95:    <string name="notification_adb_pairing_searching_for_service_title">Ricerca del servizio di accoppiamento</string>
manager/src/main/res/values-it/strings.xml:113:    <string name="notification_adb_pairing_succeed_text">Ora puoi avviare il servizio Shizuku.</string>
manager/src/main/res/values-it/strings.xml:114:    <string name="notification_adb_pairing_retry">Riprova</string>
manager/src/main/res/values-it/strings.xml:119:    <string name="notification_channel_adb_pairing">Accoppiamento debug wireless</string>
manager/src/main/res/values-it/strings.xml:120:    <string name="notification_adb_pairing_input_paring_code">Inserire codice di associazione</string>
manager/src/main/res/values-it/strings.xml:121:    <string name="notification_adb_pairing_service_found_title">Servizio di accoppiamento trovato</string>
manager/src/main/res/values-it/strings.xml:122:    <string name="notification_adb_pairing_stop_searching">Interrompi la ricerca</string>
manager/src/main/res/values-it/strings.xml:123:    <string name="notification_adb_pairing_working_title">Accoppiamento in corso</string>
manager/src/main/res/values-it/strings.xml:124:    <string name="notification_adb_pairing_succeed_title">Accoppiato con successo</string>
manager/src/main/res/values-it/strings.xml:125:    <string name="notification_adb_pairing_failed_title">Accoppiamento non riuscito</string>
manager/src/main/res/values-ja/strings.xml:39:    <string name="adb_pairing_requires_multi_window_reason">システムではペアリングダイアログが常に表示されている必要があり、このアプリとシステムダイアログを同時に表示させるには、分割画面を使用するしかありません。</string>
manager/src/main/res/values-ja/strings.xml:42:    <string name="adb_pairing_requires_multi_window">最初に分割画面（マルチウィンドウ）モードに入ってください。</string>
manager/src/main/res/values-ja/strings.xml:45:    <string name="dialog_adb_pairing_message">以下の手順でペアリングを開始してください。「開発者向けオプション」＞「ワイヤレスデバッグ」＞「ペア設定コードによるデバイスのペアの設定」を選択します。
manager/src/main/res/values-ja/strings.xml:48:    <string name="dialog_adb_pairing_discovery">ペアリングサービスの検索</string>
manager/src/main/res/values-ja/strings.xml:49:    <string name="dialog_adb_pairing_paring_code">ペアリングコード</string>
manager/src/main/res/values-ja/strings.xml:54:    <string name="adb_pairing">ペアリング</string>
manager/src/main/res/values-ja/strings.xml:55:    <string name="dialog_adb_pairing_title">デバイスとのペアリング</string>
manager/src/main/res/values-ja/strings.xml:106:    <string name="notification_adb_pairing_working_title">ペアリング中</string>
manager/src/main/res/values-ja/strings.xml:107:    <string name="notification_adb_pairing_succeed_title">ペアリングしました</string>
manager/src/main/res/values-ja/strings.xml:108:    <string name="adb_pairing_tutorial_content_steps">「開発者向けオプション」&gt;「ワイヤレスデバック」を選択し、「ペア設定コードによるデバイスのペア設定」をタップすると、6桁のコードが表示されます。</string>
manager/src/main/res/values-ja/strings.xml:109:    <string name="adb_pairing_tutorial_content_notification">Shizukuからの通知でペアリングが完了します。</string>
manager/src/main/res/values-ja/strings.xml:110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">通知にコードを入力してペアリングします。</string>
manager/src/main/res/values-ja/strings.xml:111:    <string name="adb_pairing_tutorial_content_miui">MIUIユーザーはシステムの設定から「通知」→「通知のシェード」から通知スタイルを「Android」に変更する必要がある場合があります。</string>
manager/src/main/res/values-ja/strings.xml:112:    <string name="notification_channel_adb_pairing">ワイヤレスデバックペアリング</string>
manager/src/main/res/values-ja/strings.xml:113:    <string name="notification_adb_pairing_input_paring_code">ペアリングコードを入力</string>
manager/src/main/res/values-ja/strings.xml:114:    <string name="notification_adb_pairing_searching_for_service_title">ペアリングサービスを探しています</string>
manager/src/main/res/values-ja/strings.xml:115:    <string name="notification_adb_pairing_stop_searching">探すことを停止しています</string>
manager/src/main/res/values-ja/strings.xml:116:    <string name="notification_adb_pairing_succeed_text">Shizukuサービスをスタートさせられます。</string>
manager/src/main/res/values-ja/strings.xml:117:    <string name="notification_adb_pairing_failed_title">ペアリングに失敗しました</string>
manager/src/main/res/values-ja/strings.xml:118:    <string name="notification_adb_pairing_retry">再試行</string>
manager/src/main/res/values-ja/strings.xml:119:    <string name="adb_pairing_tutorial_title">お使いのデバイスとShizukuをペアリングする</string>
manager/src/main/res/values-ja/strings.xml:120:    <string name="adb_pairing_tutorial_content_notification_blocked">ペアリング手順はShizukuからの通知を操作する必要があります。Shizukuからの通知を許可してください。</string>
manager/src/main/res/values-ja/strings.xml:121:    <string name="adb_pairing_tutorial_content_finish">Shizukuに戻り、スタートします。</string>
manager/src/main/res/values-ja/strings.xml:122:    <string name="notification_adb_pairing_service_found_title">ペアリングサービスを見つけました</string>
manager/src/main/res/values-ja/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">一部のシステム（MIUIなど）では、アプリが標準でフォアグラウンドサービスを使用していても、アプリが表示されていないときはネットワークにアクセスすることを許可しないようになっています。そのようなシステムでは、Shizukuのバッテリー最適化機能を無効にしてください。</string>
manager/src/main/res/values-ja/strings.xml:127:    <string name="adb_pairing_tutorial_content_network">Shizukuはローカルネットワークにアクセスする必要があります。ネットワーク権限で管理されています。</string>
manager/src/main/res/values-ja/strings.xml:128:    <string name="adb_pairing_tutorial_content_left_is_clickable">なお、「ワイヤレスデバッグ」オプションの左側はクリック可能で、タップすると新しいページが表示されます。右側のスイッチだけをオンにするのは誤りです。</string>
manager/src/main/res/values-ja/strings.xml:129:    <string name="adb_pairing_tutorial_content_miui_2">場合によっては、通知からペアリングコードを入力できないことがあります。</string>
manager/src/main/res/values-ko/strings.xml:3:    <string name="dialog_adb_pairing_message">\"개발자 옵션\" - \"무선 디버깅\" - \"페어링 코드로 기기 페어링\" 순으로 페어링을 시작해주세요.
manager/src/main/res/values-ko/strings.xml:6:    <string name="adb_pairing_requires_multi_window_reason">시스템에서 페어링 대화 상자를 항상 표시하도록 해야합니다. 화면 분할을 사용하는 것이 앱과 시스템 대화 상자를 동시에 표시할 수 있는 유일한 방법입니다.</string>
manager/src/main/res/values-ko/strings.xml:16:    <string name="adb_pairing_requires_multi_window">먼저 화면 분할 (멀티 윈도우) 모드로 진입하세요.</string>
manager/src/main/res/values-ko/strings.xml:21:    <string name="adb_pairing">페어링</string>
manager/src/main/res/values-ko/strings.xml:22:    <string name="dialog_adb_pairing_title">기기와 페어링</string>
manager/src/main/res/values-ko/strings.xml:23:    <string name="dialog_adb_pairing_paring_code">페어링 코드</string>
manager/src/main/res/values-ko/strings.xml:26:    <string name="dialog_adb_pairing_discovery">페어링 서비스 검색 중</string>
manager/src/main/res/values-ko/strings.xml:88:    <string name="adb_pairing_tutorial_content_notification">Shizuku의 알림이 페어링을 완료하는 데 도움이 될 수도 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:89:    <string name="adb_pairing_tutorial_content_enter_pairing_code">알림에 코드를 입력하면 페어링이 완료됩니다.</string>
manager/src/main/res/values-ko/strings.xml:90:    <string name="adb_pairing_tutorial_content_miui">MIUI 사용자는 시스템 설정의 \"알림\" - \"알림 창\"에서 알림 스타일을 \"Android\"로 전환해야 합니다.</string>
manager/src/main/res/values-ko/strings.xml:91:    <string name="adb_pairing_tutorial_content_miui_2">그렇지 않으면 알림에서 페어링 코드를 입력하지 못할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:96:    <string name="notification_adb_pairing_searching_for_service_title">페어링 서비스 검색중</string>
manager/src/main/res/values-ko/strings.xml:97:    <string name="notification_adb_pairing_failed_title">페어링 실패</string>
manager/src/main/res/values-ko/strings.xml:104:    <string name="notification_channel_adb_pairing">무선 디버깅 페어링</string>
manager/src/main/res/values-ko/strings.xml:105:    <string name="notification_adb_pairing_input_paring_code">페어링 코드 입력</string>
manager/src/main/res/values-ko/strings.xml:106:    <string name="adb_pairing_tutorial_title">기기와 Shizuku 페어링</string>
manager/src/main/res/values-ko/strings.xml:107:    <string name="notification_adb_pairing_working_title">페어링 진행 중</string>
manager/src/main/res/values-ko/strings.xml:108:    <string name="notification_adb_pairing_succeed_title">페어링 성공</string>
manager/src/main/res/values-ko/strings.xml:109:    <string name="notification_adb_pairing_succeed_text">지금 Shizuku 서비스를 시작할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:110:    <string name="adb_pairing_tutorial_content_steps">\"개발자 옵션\" - \"무선 디버깅\"을 선택합니다. \"페어링 코드로 장치 페어링\"을 탭하면 6자리 코드가 표시됩니다.</string>
manager/src/main/res/values-ko/strings.xml:114:    <string name="adb_pairing_tutorial_content_finish">Shizuku로 돌아가서 Shizuku를 시작하세요.</string>
manager/src/main/res/values-ko/strings.xml:115:    <string name="notification_adb_pairing_service_found_title">페어링 서비스를 찾았습니다</string>
manager/src/main/res/values-ko/strings.xml:116:    <string name="notification_adb_pairing_stop_searching">검색 중지</string>
manager/src/main/res/values-ko/strings.xml:117:    <string name="notification_adb_pairing_retry">재시도</string>
manager/src/main/res/values-ko/strings.xml:119:    <string name="adb_pairing_tutorial_content_notification_blocked">페어링 프로세스에서는 Shizuku의 알림과 상호 작용해야 합니다. Shizuku가 알림을 게시하도록 허용하십시오.</string>
manager/src/main/res/values-ko/strings.xml:124:    <string name="adb_pairing_tutorial_content_left_is_clickable">\"무선 디버깅\" 옵션의 왼쪽 부분을 클릭할 수 있으며, 탭하면 새 페이지가 열립니다. 오른쪽의 스위치를 켜는 것만으로는 올바르지 않습니다.</string>
manager/src/main/res/values-ko/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku는 로컬 네트워크에 액세스해야 합니다. 네트워크 권한에 의해 제어됩니다.</string>
manager/src/main/res/values-ko/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">일부 시스템(예: MIUI)은 앱이 포그라운드 서비스를 표준으로 사용하더라도 앱이 보이지 않을 때 네트워크에 액세스하는 것을 허용하지 않습니다. 이러한 시스템에서 Shizuku의 배터리 최적화 기능을 비활성화하세요.</string>
manager/src/main/res/values-ms/strings.xml:5:    <string name="adb_pairing_requires_multi_window_reason">Sistem memerlukan dialog berpasangan sentiasa kelihatan, menggunakan mod skrin pisah ialah satu-satunya cara untuk membolehkan apl dan dialog sistem ini kelihatan serentak.</string>
manager/src/main/res/values-pl/strings.xml:29:    <string name="dialog_adb_pairing_paring_code">Kod parowania</string>
manager/src/main/res/values-pl/strings.xml:30:    <string name="dialog_adb_pairing_discovery">Szukanie usługi parowania</string>
manager/src/main/res/values-pl/strings.xml:31:    <string name="dialog_adb_pairing_title">Sparuj z urządzeniem</string>
manager/src/main/res/values-pl/strings.xml:32:    <string name="adb_pairing">Parowanie</string>
manager/src/main/res/values-pl/strings.xml:60:    <string name="adb_pairing_requires_multi_window_reason">System wymaga ciągle otwartego okna parowania, używanie trybu podzielonego ekranu jest jedyną opcją aby korzystać z aplikacji i okna parowania w jednej chwili.</string>
manager/src/main/res/values-pl/strings.xml:62:    <string name="dialog_adb_pairing_message">Proszę rozpocznij parowanie podejmując następujące czynności: \"Opcje dla programistów\" - \"Bezprzewodowe debugowanie\" - \"Sparuj urządzenie używając kodu parowania\".
manager/src/main/res/values-pl/strings.xml:65:    <string name="adb_pairing_requires_multi_window">Proszę, uruchom najpierw tryb podzielonego ekranu.</string>
manager/src/main/res/values-pl/strings.xml:107:    <string name="adb_pairing_tutorial_content_miui">Użytkownicy MIUI mogą potrzebować zmiany stylu powiadomień na \"Android\". Zmiana ta jest możliwa w menu ustawień systemu \"Powiadomienia\" - \"Styl powiadomień\".</string>
manager/src/main/res/values-pl/strings.xml:108:    <string name="notification_channel_adb_pairing">Parowanie debugowania bezprzewodowego</string>
manager/src/main/res/values-pl/strings.xml:109:    <string name="notification_adb_pairing_input_paring_code">Wprowadź kod parowania</string>
manager/src/main/res/values-pl/strings.xml:110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Wprowadź kod parowania w okienku powiadomienia aby ukończyć parowanie.</string>
manager/src/main/res/values-pl/strings.xml:111:    <string name="adb_pairing_tutorial_content_notification">Powiadomienie od Shizuku pomoże w dokończeniu parowania.</string>
manager/src/main/res/values-pl/strings.xml:112:    <string name="adb_pairing_tutorial_content_steps">Wejdź w menu \"Opcje programistyczne\" - \"Debugowanie bezprzewodowe\". Tapnij \"Sparuj urządzenie przy pomocy kodu parowania\" i zobaczysz 6-cio cyfrowy kod parowania.</string>
manager/src/main/res/values-pl/strings.xml:113:    <string name="notification_adb_pairing_retry">Ponów</string>
manager/src/main/res/values-pl/strings.xml:114:    <string name="notification_adb_pairing_failed_title">Parowanie nie powiodło się</string>
manager/src/main/res/values-pl/strings.xml:115:    <string name="adb_pairing_tutorial_title">Sparuj Shizuku ze swoim urządzeniem</string>
manager/src/main/res/values-pl/strings.xml:117:    <string name="adb_pairing_tutorial_content_finish">Wróć do aplikacji Shizuku i uruchom Shizuku.</string>
manager/src/main/res/values-pl/strings.xml:118:    <string name="notification_adb_pairing_searching_for_service_title">Wyszukiwanie usługi parowania</string>
manager/src/main/res/values-pl/strings.xml:119:    <string name="notification_adb_pairing_service_found_title">Znaleziono usługę parowania</string>
manager/src/main/res/values-pl/strings.xml:120:    <string name="notification_adb_pairing_stop_searching">Przestań szukać</string>
manager/src/main/res/values-pl/strings.xml:121:    <string name="notification_adb_pairing_working_title">Parowanie w trakcie</string>
manager/src/main/res/values-pl/strings.xml:122:    <string name="notification_adb_pairing_succeed_title">Parowanie przebiegło pomyślnie</string>
manager/src/main/res/values-pl/strings.xml:123:    <string name="notification_adb_pairing_succeed_text">Możesz teraz wystartować usługę Shizuku.</string>
manager/src/main/res/values-pl/strings.xml:125:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces parowania wymaga twojej interakcji z powiadomieniem od Shizuku. Zezwol Shizuku na wyświetlanie powiadomień.</string>
manager/src/main/res/values-pl/strings.xml:133:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Niektóre systemy (takie jak MIUI) nie zezwalają aplikacjom na dostęp do sieci, gdy nie są one widoczne, nawet jeśli aplikacja standardowo korzysta z usługi pierwszego planu. Proszę wyłączyć funkcje optymalizacji baterii dla Shizuku w takich systemach.</string>
manager/src/main/res/values-pl/strings.xml:134:    <string name="adb_pairing_tutorial_content_network">Shizuku potrzebuje dostęp do sieci lokalnej. Jest kontrolowany przez pozwolenie sieciowe.</string>
manager/src/main/res/values-pl/strings.xml:135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Należy pamiętać, że lewą część opcji „Debugowanie sieci bezprzewodowej” można kliknąć, dotknięcie jej spowoduje otwarcie nowej strony. Jedynie włączenie przełącznika po prawej stronie jest nieprawidłowe.</string>
manager/src/main/res/values-pl/strings.xml:136:    <string name="adb_pairing_tutorial_content_miui_2">W przeciwnym razie wprowadzenie kodu parowania z powiadomienia może nie być możliwe.</string>
manager/src/main/res/values-pt-rBR/strings.xml:64:    <string name="adb_pairing_requires_multi_window_reason">O sistema necessita da caixa de diálogo de pareamento sempre visível. Usar o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
manager/src/main/res/values-pt-rBR/strings.xml:65:    <string name="adb_pairing_requires_multi_window">Primeiramente, ative o modo de janela dividida, por favor.</string>
manager/src/main/res/values-pt-rBR/strings.xml:66:    <string name="dialog_adb_pairing_message">Comece o pareamento seguindo às etapas: \"Opções do Desenvolvedor\" → \"Depuração por Wi-Fi\" → \"Parear aparelho usando um código de pareamento\".
manager/src/main/res/values-pt-rBR/strings.xml:73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:74:    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:75:    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
manager/src/main/res/values-pt-rBR/strings.xml:76:    <string name="adb_pairing">Vinculando</string>
manager/src/main/res/values-pt-rBR/strings.xml:104:    <string name="notification_adb_pairing_failed_title">Falha no pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:105:    <string name="adb_pairing_tutorial_content_miui">Os usuários da MIUI podem precisar mudar o estilo de notificação de \"MIUI\" para \"Android\". Para isso, acesse \"Configurações\", em seguida toque em \"Notificações\", em seguida toque em \"Área de Notificação\". Se você não usa MIUI, ignore isso.</string>
manager/src/main/res/values-pt-rBR/strings.xml:106:    <string name="notification_adb_pairing_succeed_title">Pareamento concluído</string>
manager/src/main/res/values-pt-rBR/strings.xml:107:    <string name="adb_pairing_tutorial_content_steps">Acesse as \"Opções do desenvolvedor\", em seguida \"Depuração por Wi-Fi\". Toque em \"Parear o dispositivo com código de pareamento\", você verá um código de seis dígitos.</string>
manager/src/main/res/values-pt-rBR/strings.xml:108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código de 6 dígitos na notificação para concluir o pareamento.</string>
manager/src/main/res/values-pt-rBR/strings.xml:109:    <string name="adb_pairing_tutorial_content_notification">Uma notificação do Shizuku ajudará você a concluir o pareamento.</string>
manager/src/main/res/values-pt-rBR/strings.xml:110:    <string name="notification_adb_pairing_service_found_title">Serviço de pareamento encontrado</string>
manager/src/main/res/values-pt-rBR/strings.xml:111:    <string name="notification_adb_pairing_stop_searching">Parar de procurar</string>
manager/src/main/res/values-pt-rBR/strings.xml:112:    <string name="notification_adb_pairing_working_title">Processando pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:113:    <string name="notification_adb_pairing_succeed_text">Agora, você pode iniciar o serviço do Shizuku.</string>
manager/src/main/res/values-pt-rBR/strings.xml:114:    <string name="adb_pairing_tutorial_title">Parear Shizuku com seu dispositivo</string>
manager/src/main/res/values-pt-rBR/strings.xml:118:    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
manager/src/main/res/values-pt-rBR/strings.xml:120:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
manager/src/main/res/values-pt-rBR/strings.xml:121:    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
manager/src/main/res/values-pt-rBR/strings.xml:122:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:123:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:124:    <string name="notification_adb_pairing_retry">Tentar novamente</string>
manager/src/main/res/values-pt-rBR/strings.xml:125:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
manager/src/main/res/values-pt-rBR/strings.xml:126:    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
manager/src/main/res/values-pt-rBR/strings.xml:127:    <string name="adb_pairing_tutorial_content_miui_2">‎Caso contrário, você pode não conseguir inserir o código de paring a partir da notificação.</string>
manager/src/main/res/values-pt-rBR/strings.xml:128:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão da rede.</string>
manager/src/main/res/values-pt/strings.xml:22:    <string name="notification_adb_pairing_retry">Repetir</string>
manager/src/main/res/values-pt/strings.xml:23:    <string name="notification_adb_pairing_failed_title">Pareamento falhou</string>
manager/src/main/res/values-pt/strings.xml:24:    <string name="notification_adb_pairing_succeed_text">Você pode iniciar o serviço Shizuku agora.</string>
manager/src/main/res/values-pt/strings.xml:25:    <string name="notification_adb_pairing_succeed_title">Pareamento bem sucedido</string>
manager/src/main/res/values-pt/strings.xml:26:    <string name="notification_adb_pairing_working_title">Emparelhamento em progresso</string>
manager/src/main/res/values-pt/strings.xml:27:    <string name="notification_adb_pairing_stop_searching">Parar pesquisa</string>
manager/src/main/res/values-pt/strings.xml:28:    <string name="notification_adb_pairing_service_found_title">Serviço de emparelhamento encontrado</string>
manager/src/main/res/values-pt/strings.xml:29:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
manager/src/main/res/values-pt/strings.xml:30:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
manager/src/main/res/values-pt/strings.xml:31:    <string name="notification_channel_adb_pairing">Emparelhamento de depuração sem fio</string>
manager/src/main/res/values-pt/strings.xml:79:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Alguns sistemas (como o MIUI) não permitem que aplicativos acessem a rede quando não estiverem visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Desative os recursos de otimização de bateria para Shizuku sistemas.</string>
manager/src/main/res/values-pt/strings.xml:80:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão de rede.</string>
manager/src/main/res/values-pt/strings.xml:81:    <string name="adb_pairing_tutorial_content_finish">Volte ao Shizuku e inicie o Shizuku.</string>
manager/src/main/res/values-pt/strings.xml:82:    <string name="adb_pairing_tutorial_content_left_is_clickable">Observe que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocar nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
manager/src/main/res/values-pt/strings.xml:83:    <string name="adb_pairing_tutorial_content_miui_2">Caso contrário, talvez você não consiga inserir o código de pareamento da notificação.</string>
manager/src/main/res/values-pt/strings.xml:84:    <string name="adb_pairing_tutorial_content_miui">Os usuários do MIUI podem precisar mudar o estilo de notificação para \"Android\" de \"Notificação\" - \"Sombra de notificação\" nas configurações do sistema.</string>
manager/src/main/res/values-pt/strings.xml:85:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de emparelhamento precisa que você interaja com uma notificação de Shizuku. Por favor, permita que Shizuku mostre notificações.</string>
manager/src/main/res/values-pt/strings.xml:86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código na notificação para concluir o emparelhamento.</string>
manager/src/main/res/values-pt/strings.xml:87:    <string name="adb_pairing_tutorial_content_steps">Digite \"Opções do desenvolvedor\" - \"Depuração sem fio\". Toque em \"Emparelhar dispositivo com código de emparelhamento\", você verá um código de seis dígitos.</string>
manager/src/main/res/values-pt/strings.xml:88:    <string name="adb_pairing_tutorial_content_notification">Uma notificação de Shizuku ajudará você a concluir o emparelhamento.</string>
manager/src/main/res/values-pt/strings.xml:89:    <string name="adb_pairing_tutorial_title">Emparelhe Shizuku com seu dispositivo</string>
manager/src/main/res/values-pt/strings.xml:95:    <string name="adb_pairing_requires_multi_window_reason">O sistema requer a caixa de diálogo de emparelhamento sempre visível, usando o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
manager/src/main/res/values-pt/strings.xml:96:    <string name="adb_pairing_requires_multi_window">Por favor, entre primeiro no modo de tela dividida (várias janelas).</string>
manager/src/main/res/values-pt/strings.xml:97:    <string name="dialog_adb_pairing_message">Inicie o emparelhamento seguindo as seguintes etapas: \"Opções do desenvolvedor\" - \"Depuração sem fio\" - \"Emparelhando o dispositivo usando o código de emparelhamento\".
manager/src/main/res/values-pt/strings.xml:104:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
manager/src/main/res/values-pt/strings.xml:105:    <string name="dialog_adb_pairing_discovery">Procurando serviço de pareamento</string>
manager/src/main/res/values-pt/strings.xml:106:    <string name="dialog_adb_pairing_title">Emparelhar com dispositivo</string>
manager/src/main/res/values-pt/strings.xml:107:    <string name="adb_pairing">Emparelhamento</string>
manager/src/main/res/values-ro/strings.xml:18:    <string name="dialog_adb_pairing_title">Asociază cu dispozitivul</string>
manager/src/main/res/values-ro/strings.xml:19:    <string name="dialog_adb_pairing_discovery">Se caută serviciul de asociere</string>
manager/src/main/res/values-ro/strings.xml:21:    <string name="dialog_adb_pairing_paring_code">Cod de asociere</string>
manager/src/main/res/values-ro/strings.xml:22:    <string name="adb_pairing">Asociere</string>
manager/src/main/res/values-ro/strings.xml:29:    <string name="adb_pairing_tutorial_title">Asociază Shizuku cu acest dispozitiv</string>
manager/src/main/res/values-ro/strings.xml:30:    <string name="adb_pairing_tutorial_content_notification">O notificare de la Shizuku te va ajuta să finalizezi asocierea.</string>
manager/src/main/res/values-ro/strings.xml:31:    <string name="adb_pairing_tutorial_content_miui">Este posibil ca utilizatorii MIUI să fie nevoiți să schimbe stilul de notificare la „Android” în „Notificări” - „Panou de notificare” în setările sistemului.</string>
manager/src/main/res/values-ro/strings.xml:32:    <string name="adb_pairing_tutorial_content_miui_2">În caz contrar, este posibil să nu poți introduce codul de asociere din notificare.</string>
manager/src/main/res/values-ro/strings.xml:33:    <string name="adb_pairing_tutorial_content_finish">Înapoi la Shizuku și pornește Shizuku.</string>
manager/src/main/res/values-ro/strings.xml:34:    <string name="adb_pairing_tutorial_content_network">Shizuku trebuie să acceseze rețeaua locală. Este controlat de permisiunea de rețea.</string>
manager/src/main/res/values-ro/strings.xml:75:    <string name="notification_adb_pairing_input_paring_code">Introdu codul de asociere</string>
manager/src/main/res/values-ro/strings.xml:76:    <string name="notification_adb_pairing_searching_for_service_title">Se caută serviciul de asociere</string>
manager/src/main/res/values-ro/strings.xml:77:    <string name="notification_adb_pairing_service_found_title">S-a găsit serviciul de asociere</string>
manager/src/main/res/values-ro/strings.xml:78:    <string name="notification_adb_pairing_working_title">Asociere în curs</string>
manager/src/main/res/values-ro/strings.xml:79:    <string name="notification_adb_pairing_succeed_title">Asociere reușită</string>
manager/src/main/res/values-ro/strings.xml:80:    <string name="notification_adb_pairing_failed_title">Asocierea eșuată</string>
manager/src/main/res/values-ro/strings.xml:81:    <string name="notification_adb_pairing_retry">Încearcă din nou</string>
manager/src/main/res/values-ro/strings.xml:106:    <string name="dialog_adb_pairing_message">Începe asocierea prin următorii pași: „Opțiuni dezvoltator” - „Depanare wireless” - „Asocierea dispozitivului folosind codul de asociere”.
manager/src/main/res/values-ro/strings.xml:109:    <string name="adb_pairing_requires_multi_window">Intră mai întâi în modul ecran divizat (ferestre multiple).</string>
manager/src/main/res/values-ro/strings.xml:110:    <string name="adb_pairing_requires_multi_window_reason">Sistemul necesită dialogul de asociere întotdeauna vizibil, utilizarea modului ecran divizat este singura modalitate de a lăsa această aplicație și dialogul de sistem vizibile în același timp.</string>
manager/src/main/res/values-ro/strings.xml:111:    <string name="adb_pairing_tutorial_content_steps">Accesează „Opțiuni dezvoltator” - „Depanare wireless”. Atinge „Asociere dispozitiv cu codul de asociere”, vei vedea un cod din șase cifre.</string>
manager/src/main/res/values-ro/strings.xml:112:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introdu codul în notificare pentru a finaliza asocierea.</string>
manager/src/main/res/values-ro/strings.xml:113:    <string name="adb_pairing_tutorial_content_notification_blocked">Procesul de asociere necesită să interacționarea cu o notificare de la Shizuku. Permite lui Shizuku să afișeze notificări.</string>
manager/src/main/res/values-ro/strings.xml:114:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Unele sisteme (cum ar fi MIUI) nu permit aplicațiilor să acceseze rețeaua atunci când nu sunt vizibile, chiar dacă aplicația folosește serviciul din prim-plan ca standard. Dezactivarea funcțiilor de optimizare a bateriei pentru Shizuku pe astfel de sisteme este necesară.</string>
manager/src/main/res/values-ro/strings.xml:125:    <string name="notification_channel_adb_pairing">Asociere prin depanare fără fir</string>
manager/src/main/res/values-ro/strings.xml:126:    <string name="notification_adb_pairing_stop_searching">Oprire căutare</string>
manager/src/main/res/values-ro/strings.xml:127:    <string name="notification_adb_pairing_succeed_text">Poți porni serviciul Shizuku acum.</string>
manager/src/main/res/values-ro/strings.xml:129:    <string name="adb_pairing_tutorial_content_left_is_clickable">Reține că partea din stânga a opțiunii \"Depanare fără fir\" este click-abilă, apăsarea acesteia va deschide o pagina nouă. Este incorect să pornești doar comutatorul din dreapta.</string>
manager/src/main/res/values-ru/strings.xml:54:    <string name="adb_pairing_requires_multi_window_reason">Системе нужно постоянно видеть диалоговое окно сопряжения, и многооконный режим – это единственный способ вывести на экран и это приложение, и системное окно одновременно.</string>
manager/src/main/res/values-ru/strings.xml:55:    <string name="adb_pairing_requires_multi_window">Пожалуйста, сначала активируйте режим разделения экрана (многооконный режим).</string>
manager/src/main/res/values-ru/strings.xml:56:    <string name="dialog_adb_pairing_message">Пожалуйста, для подключения выполните следующие шаги: «Для разработчиков» – «Отладка по Wi-Fi» – «Подключиться к устройству, используя код».
manager/src/main/res/values-ru/strings.xml:63:    <string name="dialog_adb_pairing_paring_code">Код сопряжения</string>
manager/src/main/res/values-ru/strings.xml:64:    <string name="dialog_adb_pairing_discovery">Поиск службы соединения</string>
manager/src/main/res/values-ru/strings.xml:65:    <string name="dialog_adb_pairing_title">Сопряжение с устройством</string>
manager/src/main/res/values-ru/strings.xml:66:    <string name="adb_pairing">Сопряжение</string>
manager/src/main/res/values-ru/strings.xml:105:    <string name="adb_pairing_tutorial_content_miui">На оболочке MIUI может потребоваться сменить параметр в пункте системных настроек «Уведомления» – «Стиль уведомлений» на «Android».</string>
manager/src/main/res/values-ru/strings.xml:106:    <string name="adb_pairing_tutorial_content_steps">Перейдите в «Параметры разработчика» – «Отладка по Wi-Fi». Нажмите на «Сопряжение устройства с помощью кода сопряжения» и увидите шестизначный код.</string>
manager/src/main/res/values-ru/strings.xml:107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введите код в уведомление для завершения процедуры сопряжения.</string>
manager/src/main/res/values-ru/strings.xml:108:    <string name="adb_pairing_tutorial_content_notification">Уведомление от Shizuku поможет завершить процедуру сопряжения.</string>
manager/src/main/res/values-ru/strings.xml:110:    <string name="notification_adb_pairing_working_title">Выполняется сопряжение</string>
manager/src/main/res/values-ru/strings.xml:111:    <string name="notification_adb_pairing_succeed_title">Сопряжение выполнено</string>
manager/src/main/res/values-ru/strings.xml:112:    <string name="notification_adb_pairing_succeed_text">Теперь можете запустить службу Shizuku.</string>
manager/src/main/res/values-ru/strings.xml:113:    <string name="notification_adb_pairing_failed_title">Не удалось выполнить сопряжение</string>
manager/src/main/res/values-ru/strings.xml:114:    <string name="notification_adb_pairing_retry">Повторить попытку</string>
manager/src/main/res/values-ru/strings.xml:115:    <string name="adb_pairing_tutorial_title">Сопряжение Shizuku с вашим устройством</string>
manager/src/main/res/values-ru/strings.xml:119:    <string name="adb_pairing_tutorial_content_notification_blocked">Процедура сопряжения подразумевает взаимодействие с уведомлением от Shizuku. Для продолжения выдайте Shizuku разрешение на показ уведомлений.</string>
manager/src/main/res/values-ru/strings.xml:120:    <string name="adb_pairing_tutorial_content_finish">Вернитесь в приложение Shizuku и запустите его.</string>
manager/src/main/res/values-ru/strings.xml:121:    <string name="notification_channel_adb_pairing">Сопряжение с отладкой по Wi-Fi</string>
manager/src/main/res/values-ru/strings.xml:122:    <string name="notification_adb_pairing_input_paring_code">Введите код подключения</string>
manager/src/main/res/values-ru/strings.xml:123:    <string name="notification_adb_pairing_searching_for_service_title">Ожидание службы сопряжения</string>
manager/src/main/res/values-ru/strings.xml:124:    <string name="notification_adb_pairing_service_found_title">Служба найдена</string>
manager/src/main/res/values-ru/strings.xml:125:    <string name="notification_adb_pairing_stop_searching">Прекратить поиск</string>
manager/src/main/res/values-ru/strings.xml:126:    <string name="adb_pairing_tutorial_content_miui_2">Иначе вы, вероятнее всего, не сможете ввести код сопряжения из уведомления.</string>
manager/src/main/res/values-ru/strings.xml:127:    <string name="adb_pairing_tutorial_content_network">Shizuku требуется доступ к локальной сети. Он управляется сетевым разрешением.</string>
manager/src/main/res/values-ru/strings.xml:128:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Некоторые системы (та же MIUI) не разрешают приложениям доступ к сети, когда они не на экране, даже если те в основе задействуют службу переднего плана. Пожалуйста, добавьте Shizuku в исключения алгоритмов оптимизации заряда батареи на таких системах.</string>
manager/src/main/res/values-ru/strings.xml:130:    <string name="adb_pairing_tutorial_content_left_is_clickable">Обратите внимание, что левая часть опции \"Беспроводная отладка\" является кликабельной, нажатие на нее открывает новую страницу. Нажатие только на переключатель (справа) является неправильным.</string>
manager/src/main/res/values-sl/strings.xml:3:    <string name="notification_adb_pairing_succeed_title">Seznanitev uspešna</string>
manager/src/main/res/values-sl/strings.xml:4:    <string name="notification_adb_pairing_working_title">Seznanitev v teku</string>
manager/src/main/res/values-sl/strings.xml:5:    <string name="notification_adb_pairing_stop_searching">Ustavi iskanje</string>
manager/src/main/res/values-sl/strings.xml:6:    <string name="notification_adb_pairing_service_found_title">Storitev za seznanjanje najdena</string>
manager/src/main/res/values-sl/strings.xml:7:    <string name="notification_adb_pairing_searching_for_service_title">Iskanje storitve za seznanjanje</string>
manager/src/main/res/values-sl/strings.xml:8:    <string name="notification_adb_pairing_input_paring_code">Vnesite seznantitveno kodo</string>
manager/src/main/res/values-sl/strings.xml:9:    <string name="notification_channel_adb_pairing">Seznanjanje brezžičnega razhroščevanja</string>
manager/src/main/res/values-sl/strings.xml:23:    <string name="dialog_adb_pairing_message">Prosimo, začnite z seznanitvijo po teh korakih: \"Nastavitve za razvijalce\" - \"Seznanjanje naprave z seznantitveno kodo\".
manager/src/main/res/values-sl/strings.xml:30:    <string name="dialog_adb_pairing_paring_code">Koda za seznanitev</string>
manager/src/main/res/values-sl/strings.xml:31:    <string name="dialog_adb_pairing_discovery">Iskanje storitve za seznanjanje</string>
manager/src/main/res/values-sl/strings.xml:32:    <string name="dialog_adb_pairing_title">Seznani z napravo</string>
manager/src/main/res/values-sl/strings.xml:33:    <string name="adb_pairing">Seznanjanje</string>
manager/src/main/res/values-sr/strings.xml:22:    <string name="dialog_adb_pairing_title">Upari sa uređajem</string>
manager/src/main/res/values-sr/strings.xml:23:    <string name="dialog_adb_pairing_discovery">Traženje uređaja za uparivanje</string>
manager/src/main/res/values-sr/strings.xml:24:    <string name="dialog_adb_pairing_paring_code">Kód za uparivanje</string>
manager/src/main/res/values-sr/strings.xml:29:    <string name="dialog_adb_pairing_message">"Molim Vas, započnite proces uparivanja prateći sledeće korake: \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\" - \"Uparivanje  uređaja pomoću kóda za uparivanje\".
manager/src/main/res/values-sr/strings.xml:32:    <string name="adb_pairing_requires_multi_window">Molim Vas, najpre izaberite režim podeljenog ekrana, odnosno režim više prozora.</string>
manager/src/main/res/values-sr/strings.xml:38:    <string name="adb_pairing_tutorial_title">Uparite Shizuku sa Vašim uređajem</string>
manager/src/main/res/values-sr/strings.xml:39:    <string name="adb_pairing_tutorial_content_notification">Notifikacija iz Shizuku aplikacije će Vam pomoći da dovršite uparivanje.</string>
manager/src/main/res/values-sr/strings.xml:40:    <string name="adb_pairing_tutorial_content_steps">Otvorite sekciju \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\". Dodirnite \"Uparivanje uređaja pomoću kóda za uparivanje\" i pojaviće Vam se 6-cifreni kód.</string>
manager/src/main/res/values/strings.xml:34:    <string name="adb_pairing">Linking</string>
manager/src/main/res/values/strings.xml:37:    <string name="dialog_adb_pairing_title">Pair with device</string>
manager/src/main/res/values/strings.xml:38:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
manager/src/main/res/values/strings.xml:39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
manager/src/main/res/values/strings.xml:40:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
manager/src/main/res/values/strings.xml:43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
manager/src/main/res/values/strings.xml:44:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
manager/src/main/res/values/strings.xml:45:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
manager/src/main/res/values/strings.xml:47:    <string name="adb_pair_required">Please go through the pairing step first.</string>
manager/src/main/res/values/strings.xml:50:    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
manager/src/main/res/values/strings.xml:51:    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
manager/src/main/res/values/strings.xml:52:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
manager/src/main/res/values/strings.xml:53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
manager/src/main/res/values/strings.xml:54:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
manager/src/main/res/values/strings.xml:55:    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
manager/src/main/res/values/strings.xml:56:    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
manager/src/main/res/values/strings.xml:57:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
manager/src/main/res/values/strings.xml:58:    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
manager/src/main/res/values/strings.xml:59:    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
manager/src/main/res/values/strings.xml:60:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
manager/src/main/res/values/strings.xml:135:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
manager/src/main/res/values/strings.xml:136:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
manager/src/main/res/values/strings.xml:137:    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
manager/src/main/res/values/strings.xml:138:    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
manager/src/main/res/values/strings.xml:139:    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
manager/src/main/res/values/strings.xml:140:    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
manager/src/main/res/values/strings.xml:141:    <string name="notification_adb_pairing_succeed_title">Pairing successful</string>
manager/src/main/res/values/strings.xml:142:    <string name="notification_adb_pairing_succeed_text">You can start Shizuku service now.</string>
manager/src/main/res/values/strings.xml:143:    <string name="notification_adb_pairing_failed_title">Pairing failed</string>
manager/src/main/res/values/strings.xml:144:    <string name="notification_adb_pairing_retry">Retry</string>
manager/src/main/res/values/strings.xml:187:    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
manager/src/main/res/values/strings.xml:188:    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
manager/src/main/res/values/strings.xml:189:    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>
manager/src/main/res/values-th/strings.xml:19:    <string name="notification_adb_pairing_retry">ลองใหม่</string>
manager/src/main/res/values-th/strings.xml:20:    <string name="notification_adb_pairing_failed_title">การจับคู่ล้มเหลว</string>
manager/src/main/res/values-th/strings.xml:21:    <string name="notification_adb_pairing_succeed_text">สามารถเริ่มบริการ Shizuku ได้ทันที</string>
manager/src/main/res/values-th/strings.xml:22:    <string name="notification_adb_pairing_succeed_title">การจับคู่สำเร็จ</string>
manager/src/main/res/values-th/strings.xml:23:    <string name="notification_adb_pairing_working_title">กำลังจับคู่</string>
manager/src/main/res/values-th/strings.xml:24:    <string name="notification_adb_pairing_stop_searching">หยุดค้นหา</string>
manager/src/main/res/values-th/strings.xml:25:    <string name="notification_adb_pairing_service_found_title">พบบริการการจับคู่</string>
manager/src/main/res/values-th/strings.xml:26:    <string name="notification_adb_pairing_searching_for_service_title">กำลังค้นหาบริการการจับคู่</string>
manager/src/main/res/values-th/strings.xml:27:    <string name="notification_adb_pairing_input_paring_code">ป้อนรหัสการจับคู่</string>
manager/src/main/res/values-th/strings.xml:28:    <string name="notification_channel_adb_pairing">การจับคู่การแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
manager/src/main/res/values-th/strings.xml:77:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">บางระบบ (เช่น MIUI) จะไม่อนุญาตให้แอปเข้าถึงเครือข่ายเมื่อไม่แสดง แม้แอปจะใช้บริการเบื้องหน้าตามปกติ โปรดเปิดใช้งานการเพิ่มประสิทธิภาพแบตเตอรี่ของ Shizuku บนระบบที่เป็นเช่นนั้น</string>
manager/src/main/res/values-th/strings.xml:78:    <string name="adb_pairing_tutorial_content_network">Shizuku จำเป็นต้องเข้าถึงเครือข่ายท้องถิ่น ซึ่งกำลังควบคุมอยู่โดยการอนุญาตเครือข่าย</string>
manager/src/main/res/values-th/strings.xml:79:    <string name="adb_pairing_tutorial_content_finish">กลับไปที่ Shizuku เพื่อเริ่ม Shizuku</string>
manager/src/main/res/values-th/strings.xml:80:    <string name="adb_pairing_tutorial_content_left_is_clickable">โปรดให้ทราบว่า ส่วนด้านซ้ายของตัวเลือก \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" สามารถกดได้ เมื่อแตะแล้วจะเปิดหน้าใหม่ขึ้นมา การแค่เปิดสวิตช์ที่ด้านขวาอย่างเดียวนั้นไม่ถูกต้อง</string>
manager/src/main/res/values-th/strings.xml:81:    <string name="adb_pairing_tutorial_content_miui_2">ไม่เช่นนั้นจะไม่สามารถป้อนรหัสการจับคู่ลงในการแจ้งเตือน</string>
manager/src/main/res/values-th/strings.xml:82:    <string name="adb_pairing_tutorial_content_miui">ผู้ใช้ MIUI อาจจำเป็นต้องเปลี่ยนสไตล์การแจ้งเตือนเป็น \"Android\" ใน \"การแจ้งเตือน\" -\"เฉดการแจ้งเตือน\" ในการตั้งค่าของระบบ</string>
manager/src/main/res/values-th/strings.xml:83:    <string name="adb_pairing_tutorial_content_notification_blocked">กระบวนการจับคู่จำเป็นต้องมีการป้อนข้อมูลลงในการแจ้งเตือนของ Shizuku โปรดอนุญาตให้ Shizuku ส่งการแจ้งเตือน</string>
manager/src/main/res/values-th/strings.xml:84:    <string name="adb_pairing_tutorial_content_enter_pairing_code">ป้อนรหัสลงไปในการแจ้งเตือนเพื่อเสร็จสิ้นการจับคู่</string>
manager/src/main/res/values-th/strings.xml:85:    <string name="adb_pairing_tutorial_content_steps">เข้าไปยัง \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" แตะ \"จับคู่อุปกรณ์ผ่านรหัสการจับคู่\" ก็จะพบกับรหัสหกตัว</string>
manager/src/main/res/values-th/strings.xml:86:    <string name="adb_pairing_tutorial_content_notification">การแจ้งเตือนจาก Shizuku จะช่วยให้เสร็จสิ้นกระบวนการจับคู่</string>
manager/src/main/res/values-th/strings.xml:87:    <string name="adb_pairing_tutorial_title">จับคู่ Shizuku กับอุปกรณ์</string>
manager/src/main/res/values-th/strings.xml:93:    <string name="adb_pairing_requires_multi_window_reason">ระบบจำเป็นจะต้องให้มีหน้าต่างรหัสการจับคู่แสดงอยู่ตลอดเวลา ใช้โหมดแนกหน้าจอเป็นหนทางเดียวที่จะปล่อยแอปและหน้าต่างของระบบแสดงพร้อมกันในเวลาเดียวกัน</string>
manager/src/main/res/values-th/strings.xml:94:    <string name="adb_pairing_requires_multi_window">โปรดเข้าสู่โหมดแยกหน้าจอ (หลายหน้าต่าง) ก่อน</string>
manager/src/main/res/values-th/strings.xml:96:    <string name="dialog_adb_pairing_paring_code">รหัสการจับคู่</string>
manager/src/main/res/values-th/strings.xml:97:    <string name="dialog_adb_pairing_message">โปรดเริ่มจับคู่ตามขั้นตอนนี้: \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" - \"จับคู่อุปกรณ์ด้วยรหัสการจับคู่\"
manager/src/main/res/values-th/strings.xml:104:    <string name="dialog_adb_pairing_discovery">กำลังค้นหาบริการจับคู่</string>
manager/src/main/res/values-th/strings.xml:105:    <string name="dialog_adb_pairing_title">จับคู่กับอุปกรณ์</string>
manager/src/main/res/values-th/strings.xml:106:    <string name="adb_pairing">จับคู่</string>
manager/src/main/res/values-tr/strings.xml:7:    <string name="dialog_adb_pairing_paring_code">Eşleşme kodu</string>
manager/src/main/res/values-tr/strings.xml:8:    <string name="dialog_adb_pairing_discovery">Eşleştirme servisi aranıyor</string>
manager/src/main/res/values-tr/strings.xml:9:    <string name="dialog_adb_pairing_title">Cihazla eşleş</string>
manager/src/main/res/values-tr/strings.xml:10:    <string name="adb_pairing">Eşleştiriliyor</string>
manager/src/main/res/values-tr/strings.xml:42:    <string name="adb_pairing_requires_multi_window_reason">Sistem, eşleştirme iletişim kutusunun her zaman görünür olmasını zorunda kılıyor; bölünmüş ekran modunu kullanmak, bu uygulamanın ve sistem iletişim kutusunun aynı anda görünür olmasını sağlamanın tek yoludur.</string>
manager/src/main/res/values-tr/strings.xml:43:    <string name="adb_pairing_requires_multi_window">Lütfen önce bölünmüş ekran (çoklu pencere) moduna girin.</string>
manager/src/main/res/values-tr/strings.xml:44:    <string name="dialog_adb_pairing_message">Lütfen aşağıdaki adımları izleyerek eşleştirme işlemine başlayın: \"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" - \"Cihazı eşleme kodu kullanarak eşleştir\".
manager/src/main/res/values-tr/strings.xml:93:    <string name="adb_pairing_tutorial_content_miui">MIUI kullanıcılarının sistem ayarlarında \"Bildirim\" - \"Bildirim gölgesi\"nden bildirim stilini \"Android\" olarak değiştirmeleri gerekebilir.</string>
manager/src/main/res/values-tr/strings.xml:101:    <string name="adb_pairing_tutorial_content_notification">Shizuku’dan bir bildirim eşleştirmeyi tamamlamanıza yardım edecek.</string>
manager/src/main/res/values-tr/strings.xml:102:    <string name="adb_pairing_tutorial_content_steps">\"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" girin. \"Cihazı eşleştirme kodu ile eşleştir\"e dokunun, altı haneli bir kod göreceksiniz.</string>
manager/src/main/res/values-tr/strings.xml:103:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Eşleştirmeyi tamamlamak için kodu bildirime girin.</string>
manager/src/main/res/values-tr/strings.xml:105:    <string name="adb_pairing_tutorial_title">Shizuku’yu cihazınızla eşleştirin</string>
manager/src/main/res/values-tr/strings.xml:108:    <string name="adb_pairing_tutorial_content_notification_blocked">Eşleştirme işlemi, Shizuku\'dan gelen bir bildirimle etkileşim kurmanızı gerektirir. Lütfen Shizuku\'nun bildirim göndermesine izin verin.</string>
manager/src/main/res/values-tr/strings.xml:114:    <string name="adb_pairing_tutorial_content_finish">Shizuku\'ya geri dönün ve Shizuku\'yu başlatın.</string>
manager/src/main/res/values-tr/strings.xml:115:    <string name="notification_channel_adb_pairing">Kablosuz hata ayıklama eşleştirmesi</string>
manager/src/main/res/values-tr/strings.xml:116:    <string name="notification_adb_pairing_input_paring_code">Eşleştirme kodunu girin</string>
manager/src/main/res/values-tr/strings.xml:117:    <string name="notification_adb_pairing_searching_for_service_title">Eşleştirme hizmeti aranıyor</string>
manager/src/main/res/values-tr/strings.xml:118:    <string name="notification_adb_pairing_service_found_title">Eşleştirme hizmeti bulundu</string>
manager/src/main/res/values-tr/strings.xml:119:    <string name="notification_adb_pairing_stop_searching">Aramayı durdur</string>
manager/src/main/res/values-tr/strings.xml:120:    <string name="notification_adb_pairing_working_title">Eşleştirme devam ediyor</string>
manager/src/main/res/values-tr/strings.xml:121:    <string name="notification_adb_pairing_succeed_title">Eşleştirme başarılı</string>
manager/src/main/res/values-tr/strings.xml:122:    <string name="notification_adb_pairing_succeed_text">Shizuku hizmetini şimdi başlatabilirsiniz.</string>
manager/src/main/res/values-tr/strings.xml:123:    <string name="notification_adb_pairing_failed_title">Eşleştirme başarısız</string>
manager/src/main/res/values-tr/strings.xml:124:    <string name="notification_adb_pairing_retry">Yeniden dene</string>
manager/src/main/res/values-tr/strings.xml:126:    <string name="adb_pairing_tutorial_content_miui_2">Aksi takdirde, bildirimden eşleştirme kodunu giremeyebilirsiniz.</string>
manager/src/main/res/values-tr/strings.xml:127:    <string name="adb_pairing_tutorial_content_network">Shizuku’nun yerel ağa erişmesi gerekiyor. Ağ izni tarafından kontrol edilir.</string>
manager/src/main/res/values-tr/strings.xml:128:    <string name="adb_pairing_tutorial_content_left_is_clickable">Lütfen, \"Kablosuz hata ayıklama\" seçeneğinin sol kısmının tıklanabilir olduğunu, dokunulduğunda yeni bir sayfa açılacağını unutmayın. Yalnızca sağdaki düğmeyi açmak yanlıştır.</string>
manager/src/main/res/values-tr/strings.xml:129:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Bazı sistemler (MIUI gibi), uygulama standart olarak ön plan hizmetini kullansa bile, arka planda çalıştıklarında ağa erişmesine izin vermez. Lütfen bu tür sistemlerde Shizuku için pil optimizasyon özelliklerini devre dışı bırakın.</string>
manager/src/main/res/values-uk/strings.xml:48:    <string name="adb_pairing_tutorial_content_notification">Повідомлення від Shizuku допоможе вам закінчити парування.</string>
manager/src/main/res/values-uk/strings.xml:49:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введіть код в повідомленні щоб завершити парування.</string>
manager/src/main/res/values-uk/strings.xml:50:    <string name="adb_pairing_tutorial_title">Парувати Shizuku з вашим пристроєм</string>
manager/src/main/res/values-uk/strings.xml:52:    <string name="adb_pairing_tutorial_content_notification_blocked">Процес парування потребує, щоб ви взаємодіяли із сповіщенням від Shizuku. Будь ласка, дозвольте Shizuku публікувати сповіщення.</string>
manager/src/main/res/values-uk/strings.xml:61:    <string name="adb_pairing">Парування</string>
manager/src/main/res/values-uk/strings.xml:62:    <string name="dialog_adb_pairing_title">Спарувати з пристроєм</string>
manager/src/main/res/values-uk/strings.xml:63:    <string name="dialog_adb_pairing_discovery">Пошук сервісу парування</string>
manager/src/main/res/values-uk/strings.xml:64:    <string name="dialog_adb_pairing_paring_code">Код парування</string>
manager/src/main/res/values-uk/strings.xml:69:    <string name="dialog_adb_pairing_message">Будь ласка, почніть парування, виконавши такі кроки: \"Параметри розробника\" - \"Налагодження через Wi-Fi\" - \"Підключати пристрій за допомогою коду підключення\".
manager/src/main/res/values-uk/strings.xml:72:    <string name="adb_pairing_requires_multi_window">Спершу увійдіть в режим розділеного екрана (багатьох вікон).</string>
manager/src/main/res/values-uk/strings.xml:73:    <string name="adb_pairing_requires_multi_window_reason">Системі потрібно, щоб діалогове вікно парування завжди було видимим. Використання режиму розділеного екрана — єдиний спосіб, щоб ця програма та системне діалогове вікно були видимими одночасно.</string>
manager/src/main/res/values-uk/strings.xml:78:    <string name="adb_pairing_tutorial_content_steps">Зайдіть в \"Параметри розробника\" - \"Налагодження через Wi-Fi\". Натисніть на \"Підключати пристрій за допомогою коду підключення\", ви побачите шестизначний код.</string>
manager/src/main/res/values-uk/strings.xml:81:    <string name="adb_pairing_tutorial_content_miui">Користувачам MIUI, иожливо, доведеться змінити стіль сповіщень на \"Android\" із \"Сповіщення\" - \"Панель сповіщень\" в системних налаштуваннях.</string>
manager/src/main/res/values-uk/strings.xml:83:    <string name="adb_pairing_tutorial_content_miui_2">В іншому випадку, ви, можливо, не зможете увести код парування з повідомлення.</string>
manager/src/main/res/values-uk/strings.xml:90:    <string name="notification_adb_pairing_succeed_title">Парування успішне</string>
manager/src/main/res/values-uk/strings.xml:94:    <string name="notification_adb_pairing_retry">Спробувати ще раз</string>
manager/src/main/res/values-uk/strings.xml:95:    <string name="notification_adb_pairing_failed_title">Парування невдале</string>
manager/src/main/res/values-uk/strings.xml:98:    <string name="adb_pairing_tutorial_content_network">Shizuku потрібен доступ до локальної мережі. Це контролюється дозволом мережі.</string>
manager/src/main/res/values-uk/strings.xml:99:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Деякі системи (наприклад, MIUI) забороняють програмам доступ до мережі коли їх не видно, навіть якщо програма використовує фоновий сервіс за замовчуванням. Будь ласка, вимкніть оптимізацію батареї для Shizuku на таких системах.</string>
manager/src/main/res/values-uk/strings.xml:102:    <string name="adb_pairing_tutorial_content_finish">Поверніться до Shizuku та запустіть Shizuku.</string>
manager/src/main/res/values-uk/strings.xml:109:    <string name="notification_channel_adb_pairing">Парування для налагодження по Wi-Fi</string>
manager/src/main/res/values-uk/strings.xml:110:    <string name="notification_adb_pairing_input_paring_code">Уведіть код парування</string>
manager/src/main/res/values-uk/strings.xml:111:    <string name="notification_adb_pairing_searching_for_service_title">Пошук пристрою для парування</string>
manager/src/main/res/values-uk/strings.xml:112:    <string name="notification_adb_pairing_service_found_title">Сервіс парування знайдено</string>
manager/src/main/res/values-uk/strings.xml:113:    <string name="notification_adb_pairing_stop_searching">Зупинити пошук</string>
manager/src/main/res/values-uk/strings.xml:114:    <string name="notification_adb_pairing_working_title">Виконується створення пари</string>
manager/src/main/res/values-uk/strings.xml:115:    <string name="notification_adb_pairing_succeed_text">Тепер ви можете запустити сервіс Shizuku.</string>
manager/src/main/res/values-uk/strings.xml:117:    <string name="adb_pairing_tutorial_content_left_is_clickable">Зверніть увагу, на ліву частину \"Налагодження по Wi-Fi\" можна натиснути, при натисканні відкриється нова сторіна. Лише вмикати перемикач справа неправильно.</string>
manager/src/main/res/values-vi/strings.xml:18:    <string name="dialog_adb_pairing_title">Ghép nối với thiết bị</string>
manager/src/main/res/values-vi/strings.xml:19:    <string name="dialog_adb_pairing_discovery">Đang tìm kiếm dịch vụ ghép nối</string>
manager/src/main/res/values-vi/strings.xml:20:    <string name="dialog_adb_pairing_paring_code">Mã ghép nối</string>
manager/src/main/res/values-vi/strings.xml:21:    <string name="adb_pairing">Ghép nối</string>
manager/src/main/res/values-vi/strings.xml:22:    <string name="adb_pairing_requires_multi_window">Vui lòng vào chế độ chia đôi màn hình (đa cửa sổ) trước.</string>
manager/src/main/res/values-vi/strings.xml:23:    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
manager/src/main/res/values-vi/strings.xml:92:    <string name="dialog_adb_pairing_message">Vui lòng bắt đầu ghép nối theo các bước sau: \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi không dây\" - \"Ghép nối thiết bị bằng mã ghép nối\".
manager/src/main/res/values-vi/strings.xml:103:    <string name="notification_adb_pairing_stop_searching">Dừng tìm kiếm</string>
manager/src/main/res/values-vi/strings.xml:104:    <string name="adb_pairing_tutorial_content_miui">Người dùng MIUI có thể cần chuyển kiểu thông báo sang \"Android\" từ \"Thông báo\" - \"Bóng thông báo\" trong cài đặt hệ thống.</string>
manager/src/main/res/values-vi/strings.xml:105:    <string name="notification_adb_pairing_succeed_text">Bạn có thể khởi động dịch vụ Shizuku ngay bây giờ.</string>
manager/src/main/res/values-vi/strings.xml:106:    <string name="notification_adb_pairing_failed_title">Ghép nối thất bại</string>
manager/src/main/res/values-vi/strings.xml:107:    <string name="notification_adb_pairing_retry">Thử lại</string>
manager/src/main/res/values-vi/strings.xml:108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Nhập mã vào thông báo để hoàn tất quá trình ghép nối.</string>
manager/src/main/res/values-vi/strings.xml:109:    <string name="adb_pairing_tutorial_content_notification">Một thông báo từ Shizuku sẽ giúp bạn hoàn thành việc ghép nối.</string>
manager/src/main/res/values-vi/strings.xml:110:    <string name="adb_pairing_tutorial_content_steps">Nhập \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi qua Wi-Fi\". Nhấn vào \"Ghép nối thiết bị bằng mã ghép nối\", bạn sẽ thấy một mã gồm sáu chữ số.</string>
manager/src/main/res/values-vi/strings.xml:111:    <string name="adb_pairing_tutorial_title">Ghép nối Shizuku với thiết bị của bạn</string>
manager/src/main/res/values-vi/strings.xml:113:    <string name="adb_pairing_tutorial_content_notification_blocked">Quá trình ghép nối cần bạn tương tác với thông báo từ Shizuku. Vui lòng cho phép Shizuku đăng thông báo.</string>
manager/src/main/res/values-vi/strings.xml:114:    <string name="notification_channel_adb_pairing">Ghép nối gỡ lỗi qua Wi-Fi</string>
manager/src/main/res/values-vi/strings.xml:115:    <string name="notification_adb_pairing_input_paring_code">Nhập mã ghép nối</string>
manager/src/main/res/values-vi/strings.xml:117:    <string name="adb_pairing_tutorial_content_finish">Quay lại với Shizuku và khởi động Shizuku.</string>
manager/src/main/res/values-vi/strings.xml:118:    <string name="notification_adb_pairing_searching_for_service_title">Đang tìm kiếm dịch vụ ghép nối</string>
manager/src/main/res/values-vi/strings.xml:119:    <string name="notification_adb_pairing_service_found_title">Đã tìm thấy dịch vụ ghép nối</string>
manager/src/main/res/values-vi/strings.xml:120:    <string name="notification_adb_pairing_working_title">Đang trong quá trình ghép nối</string>
manager/src/main/res/values-vi/strings.xml:121:    <string name="notification_adb_pairing_succeed_title">Ghép nối thành công</string>
manager/src/main/res/values-vi/strings.xml:123:    <string name="adb_pairing_tutorial_content_miui_2">Nếu không, bạn có thể không nhập được mã ghép nối từ thông báo.</string>
manager/src/main/res/values-vi/strings.xml:124:    <string name="adb_pairing_tutorial_content_left_is_clickable">Xin lưu ý, phần bên trái của tùy chọn \"Gỡ lỗi không dây\" có thể nhấn được, nhấn vào nó sẽ mở ra một trang mới. Chỉ điều chỉnh công tắc ở bên phải là không chính xác.</string>
manager/src/main/res/values-vi/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku cần truy cập mạng cục bộ. Nó được kiểm soát bởi sự cho phép của mạng.</string>
manager/src/main/res/values-vi/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Một số hệ thống (chẳng hạn như MIUI) không cho phép ứng dụng truy cập mạng khi chúng không hiển thị, ngay cả khi ứng dụng sử dụng dịch vụ nền trước làm tiêu chuẩn. Vui lòng tắt các tính năng tối ưu hóa pin cho Shizuku trên các hệ thống như vậy.</string>
manager/src/main/res/values-zh-rCN/strings.xml:57:    <string name="adb_pairing">配对</string>
manager/src/main/res/values-zh-rCN/strings.xml:58:    <string name="dialog_adb_pairing_title">与设备配对</string>
manager/src/main/res/values-zh-rCN/strings.xml:59:    <string name="dialog_adb_pairing_paring_code">配对码</string>
manager/src/main/res/values-zh-rCN/strings.xml:68:    <string name="adb_pairing_requires_multi_window">请先进入分屏（多窗口）模式。</string>
manager/src/main/res/values-zh-rCN/strings.xml:71:    <string name="adb_pairing_requires_multi_window_reason">系统要求配对对话框始终可见，使用分屏模式是使此应用和系统对话框同时可见的唯一方法。</string>
manager/src/main/res/values-zh-rCN/strings.xml:77:    <string name="dialog_adb_pairing_discovery">正在搜索配对服务</string>
manager/src/main/res/values-zh-rCN/strings.xml:80:    <string name="dialog_adb_pairing_message">请跟随下面的步骤开始配对：“开发者选项” - “无线调试” - “使用配对码配对设备”。
manager/src/main/res/values-zh-rCN/strings.xml:103:    <string name="adb_pairing_tutorial_title">将 Shizuku 与您的设备配对</string>
manager/src/main/res/values-zh-rCN/strings.xml:104:    <string name="adb_pairing_tutorial_content_steps">进入“开发者选项”-“无线调试”。点按“使用配对码配对设备”，您将看到一个六位数字代码。</string>
manager/src/main/res/values-zh-rCN/strings.xml:105:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中输入代码来完成配对。</string>
manager/src/main/res/values-zh-rCN/strings.xml:106:    <string name="adb_pairing_tutorial_content_finish">返回到 Shizuku 并启动 Shizuku。</string>
manager/src/main/res/values-zh-rCN/strings.xml:107:    <string name="notification_channel_adb_pairing">无线调试配对</string>
manager/src/main/res/values-zh-rCN/strings.xml:108:    <string name="notification_adb_pairing_input_paring_code">输入配对码</string>
manager/src/main/res/values-zh-rCN/strings.xml:109:    <string name="notification_adb_pairing_searching_for_service_title">正在搜索配对服务</string>
manager/src/main/res/values-zh-rCN/strings.xml:110:    <string name="notification_adb_pairing_service_found_title">已找到配对服务</string>
manager/src/main/res/values-zh-rCN/strings.xml:111:    <string name="notification_adb_pairing_stop_searching">停止搜索</string>
manager/src/main/res/values-zh-rCN/strings.xml:112:    <string name="notification_adb_pairing_working_title">正在进行配对</string>
manager/src/main/res/values-zh-rCN/strings.xml:113:    <string name="notification_adb_pairing_succeed_title">配对成功</string>
manager/src/main/res/values-zh-rCN/strings.xml:114:    <string name="notification_adb_pairing_succeed_text">您现在可以启动 Shizuku 服务了。</string>
manager/src/main/res/values-zh-rCN/strings.xml:115:    <string name="notification_adb_pairing_failed_title">配对失败</string>
manager/src/main/res/values-zh-rCN/strings.xml:116:    <string name="notification_adb_pairing_retry">重试</string>
manager/src/main/res/values-zh-rCN/strings.xml:117:    <string name="adb_pairing_tutorial_content_notification_blocked">配对过程需要您与 Shizuku 的通知交互。请允许 Shizuku 发布通知。</string>
manager/src/main/res/values-zh-rCN/strings.xml:119:    <string name="adb_pairing_tutorial_content_miui">MIUI 用户可能需要在系统设置中从“通知管理”-“通知显示设置”将通知样式切换为“原生样式”。</string>
manager/src/main/res/values-zh-rCN/strings.xml:120:    <string name="adb_pairing_tutorial_content_miui_2">否则，您可能会无法从通知输入配对码。</string>
manager/src/main/res/values-zh-rCN/strings.xml:121:    <string name="adb_pairing_tutorial_content_notification">一条来自 Shizuku 的通知将帮助您完成配对。</string>
manager/src/main/res/values-zh-rCN/strings.xml:122:    <string name="adb_pairing_tutorial_content_left_is_clickable">请注意，“无线调试”选项的左侧是可点击的，点按它将打开一个新的页面。仅打开右侧的开关是错误的。</string>
manager/src/main/res/values-zh-rCN/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要访问本地网络。它由网络权限控制。</string>
manager/src/main/res/values-zh-rCN/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系统（例如 MIUI）不允许应用在不可见时访问网络，即使应用已按标准使用前台服务。请在此类系统上为 Shizuku 禁用电池优化功能。</string>
manager/src/main/res/values-zh-rTW/strings.xml:60:    <string name="dialog_adb_pairing_paring_code">配對碼</string>
manager/src/main/res/values-zh-rTW/strings.xml:63:    <string name="dialog_adb_pairing_title">與裝置配對</string>
manager/src/main/res/values-zh-rTW/strings.xml:66:    <string name="adb_pairing_requires_multi_window">請先進入「分割畫面」(多視窗) 模式。</string>
manager/src/main/res/values-zh-rTW/strings.xml:71:    <string name="adb_pairing">配對</string>
manager/src/main/res/values-zh-rTW/strings.xml:74:    <string name="dialog_adb_pairing_discovery">正在尋找配對服務</string>
manager/src/main/res/values-zh-rTW/strings.xml:81:    <string name="dialog_adb_pairing_message">請跟隨下面的步驟開始配對：「開發人員選項」 - 「無線偵錯」- 「使用配對碼配對裝置」。
manager/src/main/res/values-zh-rTW/strings.xml:84:    <string name="adb_pairing_requires_multi_window_reason">系統要求配對對話方塊始終可見，使用「分割畫面」模式是使此應用程式和系統對話方塊同時可見的唯一方法。</string>
manager/src/main/res/values-zh-rTW/strings.xml:104:    <string name="adb_pairing_tutorial_title">將 Shizuku 與您的裝置配對</string>
manager/src/main/res/values-zh-rTW/strings.xml:105:    <string name="adb_pairing_tutorial_content_steps">進入「開發人員選項」-「無線偵錯」。輕觸「使用配對碼配對裝置」，您將看到一個六位數字代碼。</string>
manager/src/main/res/values-zh-rTW/strings.xml:106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中輸入代碼來完成配對。</string>
manager/src/main/res/values-zh-rTW/strings.xml:107:    <string name="notification_channel_adb_pairing">無線偵錯配對</string>
manager/src/main/res/values-zh-rTW/strings.xml:108:    <string name="notification_adb_pairing_input_paring_code">輸入配對碼</string>
manager/src/main/res/values-zh-rTW/strings.xml:109:    <string name="notification_adb_pairing_searching_for_service_title">正在尋找配對服務</string>
manager/src/main/res/values-zh-rTW/strings.xml:110:    <string name="notification_adb_pairing_service_found_title">已找到配對服務</string>
manager/src/main/res/values-zh-rTW/strings.xml:111:    <string name="notification_adb_pairing_stop_searching">停止尋找</string>
manager/src/main/res/values-zh-rTW/strings.xml:112:    <string name="notification_adb_pairing_working_title">正在進行配對</string>
manager/src/main/res/values-zh-rTW/strings.xml:113:    <string name="notification_adb_pairing_succeed_title">配對成功</string>
manager/src/main/res/values-zh-rTW/strings.xml:114:    <string name="notification_adb_pairing_succeed_text">您現在可以啟動 Shizuku 服務了。</string>
manager/src/main/res/values-zh-rTW/strings.xml:115:    <string name="notification_adb_pairing_failed_title">配對失敗</string>
manager/src/main/res/values-zh-rTW/strings.xml:116:    <string name="notification_adb_pairing_retry">重試</string>
manager/src/main/res/values-zh-rTW/strings.xml:117:    <string name="adb_pairing_tutorial_content_notification_blocked">配對過程需要您與 Shizuku 的通知互動。請允許 Shizuku 發布通知。</string>
manager/src/main/res/values-zh-rTW/strings.xml:119:    <string name="adb_pairing_tutorial_content_miui">MIUI 使用者可能需要在系統設定中從「通知管理」-「通知顯示設定」將通知樣式切換為「原生樣式」。</string>
manager/src/main/res/values-zh-rTW/strings.xml:120:    <string name="adb_pairing_tutorial_content_miui_2">否則，您可能會無法從通知輸入配對碼。</string>
manager/src/main/res/values-zh-rTW/strings.xml:121:    <string name="adb_pairing_tutorial_content_notification">一則來自 Shizuku 的通知將協助您完成配對。</string>
manager/src/main/res/values-zh-rTW/strings.xml:122:    <string name="adb_pairing_tutorial_content_left_is_clickable">請注意，「無線偵錯」選項的左側是可點選的，輕觸它將開啟一個新的頁面。僅開啟右側的開關是錯誤的。</string>
manager/src/main/res/values-zh-rTW/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要存取本機網路。它由網路權限控制。</string>
manager/src/main/res/values-zh-rTW/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系統 (例如 MIUI) 不允許應用程式在不可見時存取網路，即使應用程式已按標準使用前景服務。請在此類系統上為 Shizuku 停用電池效能最佳化功能。</string>
manager/src/main/res/values-zh-rTW/strings.xml:128:    <string name="adb_pairing_tutorial_content_finish">回到 Shizuku 並啟動 Shizuku。</string>
    ~/An/Shizuku_Molules    ext-experimental !24 ?13 
