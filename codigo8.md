❯ >....                                                                                                  printf '\n===== SETTINGS =====\n'
  cat manager/src/main/res/xml/settings.xml

  printf '\n===== SETTINGS IMPLEMENTATION =====\n'
  sed -n '1,1000p' manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt

  printf '\n===== BUILD CONFIGURATION =====\n'
  sed -n '1,400p' manager/build.gradle
  printf '\n===== STRINGS =====\n'
  for f in manager/src/main/res/values/strings.xml manager/src/main/res/values-es/strings.xml manager/src/main/res/values-pt-rBR/strings.xml; do
    [ -f "$f" ] || continue
    printf '\n===== %s =====\n' "$f"
    grep -in -E 'pair|wireless|accessibility|automatic|manual|emparej|pareamento|automático|accesibilidad' "$f"
  done

  printf '\n===== TESTS =====\n'
  find manager/src/test manager/src/androidTest -type f 2>/dev/null | sort
} 2>&1

===== REPOSITORY =====
/home/Fernando/Android/Shizuku_Molules
ext-experimental
 M .gitignore
 M api/api/src/main/java/rikka/shizuku/Shizuku.java
 M gradle.properties
 M manager/build.gradle
 M manager/src/main/AndroidManifest.xml
 M manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
 M manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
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

===== PAIRING AND ACCESSIBILITY SOURCES =====

===== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt =====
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
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.GlobalScope
import kotlinx.coroutines.launch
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
        private const val portKey = "paring_code"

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
        super.onDestroy()
        stopSearch()
    }

    private fun onStart(): Notification {
        startSearch()
        return searchingNotification
    }

    private fun onInput(code: String, port: Int): Notification {
        GlobalScope.launch(Dispatchers.IO) {
            val host = "127.0.0.1"

            val key = try {
                moe.shizuku.manager.adb.ManagerAdbIdentity.key
            } catch (e: Throwable) {
                e.printStackTrace()
                return@launch
            }

            AdbPairingClient(host, port, code, key).runCatching {
                start()
            }.onFailure {
                handleResult(false, it)
            }.onSuccess {
                handleResult(it, null)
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
                        addAction(retryNotificationAction)
                    }
                }*/
                .build()
        )
        stopSelf()
    }

    private val stopNotificationAction by unsafeLazy {
        val pendingIntent = PendingIntent.getService(
            this,
            stopRequestId,
            stopIntent(this),
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
                PendingIntent.FLAG_IMMUTABLE
            else
                0
        )

        Notification.Action.Builder(
            null,
            getString(R.string.notification_adb_pairing_stop_searching),
            pendingIntent
        )
            .build()
    }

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

===== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt =====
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

===== manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt =====
package moe.shizuku.manager.home

import android.annotation.SuppressLint
import android.app.Dialog
import android.content.ActivityNotFoundException
import android.content.Context
import android.content.Intent
import android.os.Build.VERSION_CODES
import android.os.Bundle
import android.provider.Settings
import android.view.Gravity
import android.view.LayoutInflater
import android.widget.Toast
import androidx.annotation.RequiresApi
import androidx.appcompat.app.AlertDialog
import androidx.core.view.isVisible
import androidx.core.widget.doAfterTextChanged
import androidx.fragment.app.DialogFragment
import androidx.fragment.app.FragmentManager
import androidx.lifecycle.LiveData
import androidx.lifecycle.MutableLiveData
import com.google.android.material.dialog.MaterialAlertDialogBuilder
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.GlobalScope
import kotlinx.coroutines.launch
import moe.shizuku.manager.R
import moe.shizuku.manager.adb.AdbPairingState
import moe.shizuku.manager.ShizukuSettings
import moe.shizuku.manager.adb.*
import moe.shizuku.manager.databinding.AdbPairDialogBinding
import rikka.lifecycle.viewModels
import java.net.ConnectException

@RequiresApi(VERSION_CODES.R)
class AdbPairDialogFragment : DialogFragment() {

    private lateinit var binding: AdbPairDialogBinding

    private val viewModel by viewModels { ViewModel(requireContext()) }

    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
        val context = requireContext()
        binding = AdbPairDialogBinding.inflate(LayoutInflater.from(context))

        val builder = MaterialAlertDialogBuilder(context).apply {
            setTitle(R.string.dialog_adb_pairing_title)
            setView(binding.root)
            setNegativeButton(android.R.string.cancel, null)
            setPositiveButton(android.R.string.ok, null)
            setNeutralButton(R.string.development_settings, null)
        }
        val dialog = builder.create()
        dialog.setCanceledOnTouchOutside(false)
        dialog.setOnShowListener { onDialogShow(dialog) }
        return dialog
    }

    private fun onDialogShow(dialog: AlertDialog) {
        binding.pairingCode.editText!!.doAfterTextChanged {
            binding.pairingCode.error = null
        }

        binding.pairingCode.error = null

        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false

        dialog.getButton(AlertDialog.BUTTON_NEUTRAL).setOnClickListener {
            val intent = Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS)
            intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
            intent.putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
            try {
                it.context.startActivity(intent)
            } catch (e: ActivityNotFoundException) {
            }
        }

        dialog.getButton(AlertDialog.BUTTON_POSITIVE).setOnClickListener {
            val context = it.context
            val port = try {
                binding.port.editText!!.text.toString().toInt()
            } catch (e: Exception) {
                -1
            }
            if (port > 65535 || port < 1) {
                binding.port.isVisible = true
                binding.port.error = context.getString(R.string.dialog_adb_invalid_port)
                return@setOnClickListener
            }

            val password = binding.pairingCode.editText!!.text.toString()

            viewModel.run(port, password)
        }

        viewModel.port.observe(this) {
            if (it == -1) {
                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
                binding.text1.isVisible = true
                binding.pairingCode.isVisible = false
                binding.port.editText!!.setText(it.toString())
                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
            } else {
                dialog.setTitle(R.string.dialog_adb_pairing_title)
                binding.text1.isVisible = false
                binding.pairingCode.isVisible = true
                binding.port.editText!!.setText(it.toString())
                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
            }
        }
    }

    override fun onActivityCreated(savedInstanceState: Bundle?) {
        super.onActivityCreated(savedInstanceState)

        val context = requireContext()
        val inMultiScreenOrDisplay = (requireActivity().isInMultiWindowMode
                || (requireActivity().window?.decorView?.display?.displayId ?: -1) > 0)

        binding.text1.isVisible = inMultiScreenOrDisplay
        binding.text2.isVisible = !inMultiScreenOrDisplay

        if (inMultiScreenOrDisplay) {
            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
        } else {
            dialog?.setTitle(R.string.dialog_adb_pairing_title)
        }

        viewModel.result.observe(this) {
            if (it == null) {
                dismissAllowingStateLoss()
            } else {
                when (it) {
                    is ConnectException -> {
                        binding.port.error = context.getString(R.string.cannot_connect_port)
                    }
                    is AdbInvalidPairingCodeException -> {
                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
                    }
                    is AdbKeyException -> {
                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
                    }
                }
            }
        }
    }

    fun show(fragmentManager: FragmentManager) {
        if (fragmentManager.isStateSaved) return
        show(fragmentManager, javaClass.simpleName)
    }

    override fun getDialog(): AlertDialog? {
        return super.getDialog() as AlertDialog?
    }
}

@SuppressLint("NewApi")
private class ViewModel(context: Context) : androidx.lifecycle.ViewModel() {

    private val _result = MutableLiveData<Throwable?>()
    val result = _result as LiveData<Throwable?>

    private val _port = MutableLiveData<Int>()
    val port = _port as LiveData<Int>

    private val adbMdns: AdbMdns = AdbMdns(context, AdbMdns.TLS_PAIRING) {
        _port.postValue(it)
    }

    init {
        adbMdns.start()
    }

    fun run(port: Int, password: String) {
        GlobalScope.launch(Dispatchers.IO) {
            val host = "127.0.0.1"

            val key = try {
                moe.shizuku.manager.adb.ManagerAdbIdentity.key
            } catch (e: Throwable) {
                e.printStackTrace()
                _result.postValue(AdbKeyException(e))
                return@launch
            }

            AdbPairingClient(host, port, password, key).runCatching {
                start()
            }.onFailure {
                _result.postValue(it)
                it.printStackTrace()
            }.onSuccess {
                if (it) {
                    AdbPairingState.setPaired(true)
                    _result.postValue(null)
                }
            }
        }
    }

    override fun onCleared() {
        super.onCleared()
        adbMdns.stop()
    }
}

===== manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt =====
package moe.shizuku.manager.home

import android.content.DialogInterface
import android.content.Intent
import android.content.SharedPreferences
import android.os.Bundle
import android.os.CancellationSignal
import android.os.Process
import android.text.method.LinkMovementMethod
import android.util.TypedValue
import android.view.LayoutInflater
import android.view.Menu
import android.view.MenuItem
import androidx.lifecycle.lifecycleScope
import com.google.android.material.dialog.MaterialAlertDialogBuilder
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import moe.shizuku.manager.R
import moe.shizuku.manager.adb.AdbPairingState
import moe.shizuku.manager.ShizukuSettings
import moe.shizuku.manager.app.AppBarActivity
import moe.shizuku.manager.databinding.AboutDialogBinding
import moe.shizuku.manager.databinding.HomeActivityBinding
import moe.shizuku.manager.ktx.toHtml
import moe.shizuku.manager.management.appsViewModel
import moe.shizuku.manager.settings.SettingsActivity
import moe.shizuku.manager.utils.AppIconCache
import rikka.core.ktx.unsafeLazy
import rikka.lifecycle.Status
import rikka.lifecycle.viewModels
import rikka.recyclerview.addEdgeSpacing
import rikka.recyclerview.addItemSpacing
import rikka.recyclerview.fixEdgeEffect
import rikka.shizuku.Shizuku
import dev.dspaula.ext.app.ExtAppComposition
import dev.dspaula.ext.core.start.StartResult

abstract class HomeActivity : AppBarActivity() {

    private var networkStartInProgress = false
    private var networkStartCancellation: CancellationSignal? = null
    private var networkStartDialog: androidx.appcompat.app.AlertDialog? = null

    private val binderReceivedListener = Shizuku.OnBinderReceivedListener {
        checkServerStatus()
        appsModel.load()
        invalidateOptionsMenu()
    }

    private val binderDeadListener = Shizuku.OnBinderDeadListener {
        // Pairing state is independent of the Shizuku Binder lifecycle.
        checkServerStatus()
        invalidateOptionsMenu()
    }

    private val homeModel by viewModels { HomeViewModel() }
    private val appsModel by appsViewModel()
    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
    private val pairingPreferences by lazy { ShizukuSettings.getPreferences() }
    private val pairingPreferenceListener =
        SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
            if (key == AdbPairingState.KEY_PAIRED) {
                adapter.updateData()
            }
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val binding = HomeActivityBinding.inflate(layoutInflater)
        setContentView(binding.root)

        homeModel.serviceStatus.observe(this) {
            // Refresh the original Shizuku card whenever the Binder status is published.
            adapter.updateData()
            invalidateOptionsMenu()

            if (it.status == Status.SUCCESS) {
                val status = it.data ?: return@observe
                if (status.isRunning && status.uid >= 0) {
                    ShizukuSettings.setLastLaunchMode(
                        if (status.uid == 0) {
                            ShizukuSettings.LaunchMethod.ROOT
                        } else {
                            ShizukuSettings.LaunchMethod.ADB
                        }
                    )
                }
            }
        }
        appsModel.grantedCount.observe(this) {
            if (it.status == Status.SUCCESS) {
                adapter.updateData()
            }
        }

        val recyclerView = binding.list
        recyclerView.adapter = adapter
        pairingPreferences.registerOnSharedPreferenceChangeListener(pairingPreferenceListener)
        recyclerView.fixEdgeEffect()
        recyclerView.addItemSpacing(top = 4f, bottom = 4f, unit = TypedValue.COMPLEX_UNIT_DIP)
        recyclerView.addEdgeSpacing(top = 4f, bottom = 4f, left = 16f, right = 16f, unit = TypedValue.COMPLEX_UNIT_DIP)

        Shizuku.addBinderReceivedListenerSticky(binderReceivedListener)
        Shizuku.addBinderDeadListener(binderDeadListener)
    }

    override fun onResume() {
        super.onResume()
        checkServerStatus()
        invalidateOptionsMenu()
    }

    private fun checkServerStatus() {
        homeModel.reload()
    }

    override fun onDestroy() {
        networkStartCancellation?.cancel()
        networkStartDialog?.dismiss()
        networkStartCancellation = null
        networkStartDialog = null
        pairingPreferences.unregisterOnSharedPreferenceChangeListener(pairingPreferenceListener)
        super.onDestroy()
        Shizuku.removeBinderReceivedListener(binderReceivedListener)
        Shizuku.removeBinderDeadListener(binderDeadListener)
    }

    private fun startNetworkExperimental() {
        if (networkStartInProgress) return

        networkStartInProgress = true
        val signal = CancellationSignal()
        networkStartCancellation = signal

        try {
            val composition = ExtAppComposition.getInstance(this)

            // Una solicitud manual elimina la supresión por parada manual
            // y cancela cualquier trabajo automático pendiente.
            composition.getAutostartController().onManualStartRequested()

            val operation = composition.getRuntime().getStartOperation()
            val dialog = MaterialAlertDialogBuilder(this)
                .setTitle(R.string.experimental_network_start_title)
                .setMessage(R.string.experimental_network_start_progress)
                .setNegativeButton(android.R.string.cancel) { _, _ ->
                    signal.cancel()
                }
                .create()

            networkStartDialog = dialog
            dialog.setOnCancelListener { signal.cancel() }
            dialog.show()

            val job = lifecycleScope.launch {
                try {
                    val result = withContext(Dispatchers.IO) {
                        operation.execute(signal)
                    }
                    if (!isFinishing && !isDestroyed) {
                        showNetworkStartResult(result)
                    }
                } catch (e: CancellationException) {
                    signal.cancel()
                    throw e
                } catch (e: Throwable) {
                    if (!isFinishing && !isDestroyed) {
                        MaterialAlertDialogBuilder(this@HomeActivity)
                            .setTitle(R.string.experimental_network_start_title)
                            .setMessage(
                                getString(
                                    R.string.experimental_network_start_unexpected_error,
                                    e.message ?: e.javaClass.simpleName
                                )
                            )
                            .setPositiveButton(android.R.string.ok, null)
                            .show()
                    }
                } finally {
                    dialog.dismiss()
                    if (networkStartDialog === dialog) {
                        networkStartDialog = null
                    }
                    if (networkStartCancellation === signal) {
                        networkStartCancellation = null
                    }
                    networkStartInProgress = false
                }
            }

            // Una cancelación del lifecycle también interrumpe el socket
            // y las esperas de la operación de inicio.
            job.invokeOnCompletion { cause ->
                if (cause is CancellationException) {
                    signal.cancel()
                }
            }
        } catch (e: Throwable) {
            networkStartInProgress = false
            networkStartCancellation = null
            networkStartDialog?.dismiss()
            networkStartDialog = null

            MaterialAlertDialogBuilder(this)
                .setTitle(R.string.experimental_network_start_title)
                .setMessage(
                    getString(
                        R.string.experimental_network_start_unexpected_error,
                        e.message ?: e.javaClass.simpleName
                    )
                )
                .setPositiveButton(android.R.string.ok, null)
                .show()
        }
    }

    private fun showNetworkStartResult(result: StartResult) {
        val message = when (result.status) {
            StartResult.Status.STARTED,
            StartResult.Status.ALREADY_RUNNING -> {
                // El resultado exitoso se refleja en la pantalla principal.
                // No se necesita una confirmación modal adicional.
                checkServerStatus()
                return
            }

            StartResult.Status.RETRYABLE_FAILURE -> {
                val error = result.error
                getString(
                    R.string.experimental_network_start_retryable_error,
                    error.code,
                    error.message
                )
            }

            StartResult.Status.PERMANENT_FAILURE -> {
                val error = result.error
                getString(
                    R.string.experimental_network_start_permanent_error,
                    error.code,
                    error.message
                )
            }

            StartResult.Status.CANCELLED -> return
        }

        MaterialAlertDialogBuilder(this)
            .setTitle(R.string.experimental_network_start_title)
            .setMessage(message)
            .setPositiveButton(android.R.string.ok, null)
            .show()
    }

    override fun onCreateOptionsMenu(menu: Menu): Boolean {
        menuInflater.inflate(R.menu.main, menu)
        return true
    }

    override fun onOptionsItemSelected(item: MenuItem): Boolean {
        return when (item.itemId) {
            R.id.action_about -> {
                val binding = AboutDialogBinding.inflate(LayoutInflater.from(this), null, false)
                binding.sourceCode.movementMethod = LinkMovementMethod.getInstance()
                binding.sourceCode.text = getString(
                    R.string.about_view_source_code,
                    "<b><a href=\"https://github.com/RikkaApps/Shizuku\">GitHub</a></b>"
                ).toHtml()
                binding.icon.setImageBitmap(
                    AppIconCache.getOrLoadBitmap(
                        this,
                        applicationInfo,
                        Process.myUid() / 100000,
                        resources.getDimensionPixelOffset(R.dimen.default_app_icon_size)
                    )
                )
                binding.versionName.text = packageManager.getPackageInfo(packageName, 0).versionName
                MaterialAlertDialogBuilder(this)
                    .setView(binding.root)
                    .show()
                true
            }
            R.id.action_network_start -> {
                startNetworkExperimental()
                true
            }
            R.id.action_settings -> {
                startActivity(Intent(this, SettingsActivity::class.java))
                true
            }
            else -> super.onOptionsItemSelected(item)
        }
    }

}

===== manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt =====
package moe.shizuku.manager.home

import android.content.pm.PackageManager
import androidx.lifecycle.LiveData
import androidx.lifecycle.MutableLiveData
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import java.util.concurrent.atomic.AtomicLong
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import moe.shizuku.manager.BuildConfig
import moe.shizuku.manager.Manifest
import moe.shizuku.manager.model.ServiceStatus
import moe.shizuku.manager.utils.Logger.LOGGER
import moe.shizuku.manager.utils.ShizukuSystemApis
import rikka.lifecycle.Resource
import rikka.shizuku.Shizuku

class HomeViewModel : ViewModel() {

    private val _serviceStatus = MutableLiveData<Resource<ServiceStatus>>()
    val serviceStatus = _serviceStatus as LiveData<Resource<ServiceStatus>>

    /*
     * A Binder callback and a successful start can request refreshes close
     * together. Only the newest request may publish its result.
     */
    private val reloadGeneration = AtomicLong(0L)

    private fun load(): ServiceStatus {
        if (!Shizuku.pingBinder()) {
            return ServiceStatus()
        }

        val uid = try {
            Shizuku.getUid()
        } catch (tr: Throwable) {
            LOGGER.w(tr, "getUid")
            -1
        }

        val apiVersion = try {
            Shizuku.getVersion()
        } catch (tr: Throwable) {
            LOGGER.w(tr, "getVersion")
            -1
        }

        val patchVersion = try {
            Shizuku.getServerPatchVersion().let {
                if (it < 0) 0 else it
            }
        } catch (tr: Throwable) {
            LOGGER.w(tr, "getServerPatchVersion")
            0
        }

        val seContext = if (apiVersion >= 6) {
            try {
                Shizuku.getSELinuxContext()
            } catch (tr: Throwable) {
                LOGGER.w(tr, "getSELinuxContext")
                null
            }
        } else null

        val permissionTest = try {
            Shizuku.checkRemotePermission(
                "android.permission.GRANT_RUNTIME_PERMISSIONS"
            ) == PackageManager.PERMISSION_GRANTED
        } catch (tr: Throwable) {
            LOGGER.w(tr, "checkRemotePermission")
            false
        }

        /*
         * This remote system API check is diagnostic. Its failure must not
         * hide a live Shizuku Binder from the home screen.
         */
        try {
            ShizukuSystemApis.checkPermission(
                Manifest.permission.API_V23,
                BuildConfig.APPLICATION_ID,
                0
            )
        } catch (tr: Throwable) {
            LOGGER.w(tr, "checkPermission")
        }

        // The Binder may have died while the metadata was being collected.
        return if (Shizuku.pingBinder()) {
            ServiceStatus(uid, apiVersion, patchVersion, seContext, permissionTest)
        } else {
            ServiceStatus()
        }
    }

    fun reload() {
        val generation = reloadGeneration.incrementAndGet()

        viewModelScope.launch(Dispatchers.IO) {
            val status = try {
                load()
            } catch (e: CancellationException) {
                throw e
            } catch (e: Throwable) {
                LOGGER.w(e, "loadServiceStatus")

                /*
                 * Preserve the live-server state even if a supplementary
                 * metadata request unexpectedly fails.
                 */
                if (Shizuku.pingBinder()) {
                    val uid = runCatching { Shizuku.getUid() }.getOrDefault(-1)
                    ServiceStatus(uid)
                } else {
                    ServiceStatus()
                }
            }

            if (generation == reloadGeneration.get()) {
                _serviceStatus.postValue(Resource.success(status))
            }
        }
    }
}

===== manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt =====
package moe.shizuku.manager.home

import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService

import android.content.Context
import rikka.shizuku.Shizuku

import android.content.Intent
import android.os.Build
import android.os.SystemProperties
import android.provider.Settings
import android.text.method.LinkMovementMethod
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.annotation.RequiresApi
import androidx.core.view.isVisible
import androidx.fragment.app.FragmentActivity
import moe.shizuku.manager.Helps
import moe.shizuku.manager.R
import moe.shizuku.manager.adb.AdbPairingTutorialActivity
import moe.shizuku.manager.databinding.HomeItemContainerBinding
import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
import moe.shizuku.manager.ktx.toHtml
import moe.shizuku.manager.starter.StarterActivity
import moe.shizuku.manager.utils.CustomTabsHelper
import moe.shizuku.manager.utils.EnvironmentUtils
import rikka.core.content.asActivity
import rikka.html.text.HtmlCompat
import rikka.recyclerview.BaseViewHolder
import rikka.recyclerview.BaseViewHolder.Creator
import java.net.Inet4Address


data class WirelessAdbUiState(
    val running: Boolean,
    val paired: Boolean
)


class StartWirelessAdbViewHolder(
    private val binding: HomeStartWirelessAdbBinding,
    root: View
) :
    BaseViewHolder<WirelessAdbUiState>(root) {

    companion object {
        val CREATOR = Creator<WirelessAdbUiState> { inflater: LayoutInflater, parent: ViewGroup? ->
            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
            val inner = HomeStartWirelessAdbBinding.inflate(inflater, outer.root, true)
            StartWirelessAdbViewHolder(inner, outer.root)
        }
    }

    init {
        binding.button1.setOnClickListener { v: View ->
            if (Shizuku.pingBinder()) {
                ShizukuStopAction.show(v.context)
            } else {
                onAdbClicked(v.context)
            }
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            binding.button3.setOnClickListener { v: View ->
                CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_ANDROID11.get())
            }
            binding.button2.setOnClickListener { v: View ->
                if (data?.running == true) {
                    val context = v.context

                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
                        runCatching {
                            context.startActivity(
                                Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
                                    flags = Intent.FLAG_ACTIVITY_NEW_TASK
                                }
                            )
                        }.onFailure { error ->
                            android.util.Log.e(
                                "ShizukuWirelessAdb",
                                "Unable to open Accessibility settings",
                                error
                            )
                        }
                        android.widget.Toast.makeText(
                            context,
                            R.string.wireless_adb_accessibility_enable_hint,
                            android.widget.Toast.LENGTH_LONG
                        ).show()
                        return@setOnClickListener
                    }

                    val navigationRequest =
                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)

                    val packageName = "com.android.settings"
                    val tileIntent = Intent(
                        "android.service.quicksettings.action.QS_TILE_PREFERENCES"
                    ).apply {
                        setPackage(packageName)
                        putExtra(
                            Intent.EXTRA_COMPONENT_NAME,
                            android.content.ComponentName(
                                packageName,
                                "com.android.settings.development.qstile.DevelopmentTiles\$WirelessDebugging"
                            )
                        )
                        flags = Intent.FLAG_ACTIVITY_NEW_TASK or
                            Intent.FLAG_ACTIVITY_NO_HISTORY or
                            Intent.FLAG_ACTIVITY_CLEAR_TASK or
                            Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS
                    }

                    val fallbackIntent = Intent(
                        Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS
                    ).apply {
                        putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
                        flags = Intent.FLAG_ACTIVITY_NEW_TASK or
                            Intent.FLAG_ACTIVITY_NO_HISTORY or
                            Intent.FLAG_ACTIVITY_CLEAR_TASK or
                            Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS
                    }

                    runCatching {
                        context.startActivity(tileIntent)
                    }.recoverCatching {
                        context.startActivity(fallbackIntent)
                    }.onFailure { error ->
                        WirelessAdbUnpairAccessibilityService.cancelNavigation(
                            context, navigationRequest
                        )
                        android.util.Log.e(
                            "ShizukuWirelessAdb",
                            "Unable to open Wireless debugging settings",
                            error
                        )
                    }
                } else {
                    onPairClicked(v.context)
                }
            }
            binding.text1.movementMethod = LinkMovementMethod.getInstance()
            binding.text1.text = context.getString(R.string.home_wireless_adb_description)
                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
        } else {
            binding.text1.text = context.getString(R.string.home_wireless_adb_description_pre_11)
                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
            binding.button2.isVisible = false
            binding.button3.isVisible = false
        }
    }

    override fun onBind() {
        val state = data ?: return

        binding.button1.setText(
            if (state.running) R.string.home_wireless_adb_button_stop
            else R.string.home_root_button_start
        )
        binding.button1.setIconResource(
            if (state.running) R.drawable.ic_server_stop_24dp
            else R.drawable.ic_server_start_24dp
        )
        binding.button2.setText(
            if (state.running) R.string.adb_unpair
            else R.string.adb_pair
        )
    }

    private fun onAdbClicked(context: Context) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            AdbDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
            return
        }

        val port = EnvironmentUtils.getAdbTcpPort()
        if (port > 0) {
            val host = "127.0.0.1"
            val intent = Intent(context, StarterActivity::class.java).apply {
                putExtra(StarterActivity.EXTRA_IS_ROOT, false)
                putExtra(StarterActivity.EXTRA_HOST, host)
                putExtra(StarterActivity.EXTRA_PORT, port)
            }
            context.startActivity(intent)
        } else {
            WadbNotEnabledDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
        }
    }

    @RequiresApi(Build.VERSION_CODES.R)
    private fun onPairClicked(context: Context) {
        if ((context.display?.displayId ?: -1) > 0) {
            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
            // pairing dialog can be displayed simultaneously with Shizuku.
            // Input from notification is harder to use under this situation.
            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
        } else {
            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
        }
    }
}

===== manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt =====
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

===== ACCESSIBILITY XML =====

===== manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml =====
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/wireless_adb_accessibility_description"
    android:packageNames="com.android.settings"
    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:notificationTimeout="100"
    android:canRetrieveWindowContent="true"
    android:canPerformGestures="true" />

===== SETTINGS =====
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

===== BUILD CONFIGURATION =====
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

===== STRINGS =====

===== manager/src/main/res/values/strings.xml =====
22:    <!-- Home - Wireless Adb -->
23:    <string name="home_wireless_adb_title"><![CDATA[Start via Wireless debugging]]></string>
24:    <string name="home_wireless_adb_description"><![CDATA[On Android 11 or above, you can enable Wireless debugging and start Shizuku directly from your device, without connecting to a computer.<p>Please view the step-by-step guide first.]]></string>
25:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Before Android 11, connecting to a computer is required to enable Wireless debugging.]]></string>
26:    <string name="home_wireless_adb_view_guide_button">Step-by-step guide</string>
29:    <string name="dialog_adb_discovery">Searching for wireless debugging service</string>
30:    <string name="dialog_adb_discovery_message">Please enable \"Wireless debugging\" in \"Developer options\". \"Wireless debugging\" is automatically disabled when network changes.\n\nNote, do not disable \"Developer options\" or \"USB debugging\", or Shizuku will be stopped.</string>
31:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Please try to disable and enable \"Wireless debugging\" if it keeps searching.</string>
34:    <string name="adb_pairing">Linking</string>
35:    <string name="adb_paired">Linked</string>
36:    <string name="adb_unpair">Unlink</string>
37:    <string name="dialog_adb_pairing_title">Pair with device</string>
38:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
40:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
41:    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
42:    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
44:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
45:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
46:    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
47:    <string name="adb_pair_required">Please go through the pairing step first.</string>
50:    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
51:    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
52:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
54:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
55:    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
56:    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
57:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
58:    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
59:    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
60:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
64:    <string name="home_root_description"><![CDATA[In addition, Shizuku can be started automatically on boot. If not, please check if your system or third-party tools have restricted Shizuku.<br>You can refer to %s.]]></string>
67:    <string name="home_wireless_adb_button_stop">Stop</string>
118:    <string name="settings_start_on_boot_summary">For rooted devices, Shizuku is able to start automatically on boot</string>
135:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
136:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
137:    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
138:    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
139:    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
140:    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
141:    <string name="notification_adb_pairing_succeed_title">Pairing successful</string>
142:    <string name="notification_adb_pairing_succeed_text">You can start Shizuku service now.</string>
143:    <string name="notification_adb_pairing_failed_title">Pairing failed</string>
144:    <string name="notification_adb_pairing_retry">Retry</string>
175:    <string name="experimental_network_start_progress">Discovering and connecting to wireless debugging…</string>
186:    <string name="adb_pair">Link</string>
187:    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
188:    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
189:    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>

===== manager/src/main/res/values-es/strings.xml =====
9:    <string name="home_wireless_adb_description">En Android 11 o superior, se puede habilitar Depuración inalámbrica e iniciar Shizuku directamente desde el dispositivo sin la necesidad de una computadora.&lt;p&gt;Por favor revisa la Guía paso a paso.</string>
16:    <string name="home_wireless_adb_title">Iniciar vía Depuración inalámbrica</string>
17:    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
19:    <string name="adb_pairing">Vinculando</string>
20:    <string name="adb_paired">Vinculado</string>
21:    <string name="adb_unpair">Desvincular</string>
25:    <string name="home_wireless_adb_button_stop">Detener</string>
40:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
41:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
42:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
43:    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
45:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
46:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
49:    <string name="adb_pair_required">Por favor, ve al paso de emparejamiento primero.</string>
52:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
53:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
55:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
56:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
57:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
58:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
59:    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
63:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, intente deshabilitar y volver a habilitar \"Depuración inalámbrica\" si es que no deja de seguir en búsqueda.</string>
64:    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
66:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
69:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
70:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
71:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
72:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
100:    <string name="notification_adb_pairing_retry">Reintentar</string>
101:    <string name="notification_adb_pairing_failed_title">Fallo de emparejamiento</string>
102:    <string name="notification_adb_pairing_succeed_text">Puede iniciar el servicio Shizuku ahora.</string>
103:    <string name="notification_adb_pairing_succeed_title">Emparejado completo</string>
104:    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
105:    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
106:    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
107:    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
108:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
109:    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
154:    <string name="adb_pair">Vincular</string>

===== manager/src/main/res/values-pt-rBR/strings.xml =====
33:    <string name="settings_start_on_boot_summary">Para dispositivos com acesso root, o Shizuku é capaz de abrir automaticamente na inicialização do sistema</string>
58:    <string name="home_root_description">Além disso, o Shizuku pode ser iniciado automaticamente ao ligar o aparelho. Caso contrário, verifique se o seu sistema ou ferramentas de terceiros restringem Shizuku.&lt;br&gt;Você pode se referir a %s.</string>
61:    <string name="adb_pair_required">Execute o primeiro passo de pareamento.</string>
62:    <string name="adb_error_key_store">Incapaz de gerar a chave para a Depuração via Wireless.
64:    <string name="adb_pairing_requires_multi_window_reason">O sistema necessita da caixa de diálogo de pareamento sempre visível. Usar o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
65:    <string name="adb_pairing_requires_multi_window">Primeiramente, ative o modo de janela dividida, por favor.</string>
66:    <string name="dialog_adb_pairing_message">Comece o pareamento seguindo às etapas: \"Opções do Desenvolvedor\" → \"Depuração por Wi-Fi\" → \"Parear aparelho usando um código de pareamento\".
68:\nApós o início do pareamento, você poderá colocar o código de pareamento gerado.</string>
69:    <string name="dialog_wireless_adb_not_enabled">A Depuração via Wireless não está ativada.
70:\nObserve que, antes do Android 11, para habilitar a Depuração via Wireless a conexão com um computador é obrigatória.</string>
71:    <string name="cannot_connect_port">Não é possível conectar ao serviço de Depuração via Wireless.</string>
72:    <string name="paring_code_is_wrong">O código de pareamento está errado.</string>
73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
74:    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
75:    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
76:    <string name="adb_pairing">Vinculando</string>
77:    <string name="adb_unpair">Desvincular</string>
80:    <string name="dialog_adb_discovery_message">Por favor, ative \"Depuração via Wireless\" ou \"Depuração via Wi-Fi\" nas \"Opções do Desenvolvedor\". A Depuração via Wireless é, automaticamente, desativada ao trocar de rede.
83:    <string name="dialog_adb_discovery">Procurando o serviço de Depuração via Wireless</string>
85:    <string name="home_wireless_adb_title">Começar pela Depuração via Wireless</string>
104:    <string name="notification_adb_pairing_failed_title">Falha no pareamento</string>
105:    <string name="adb_pairing_tutorial_content_miui">Os usuários da MIUI podem precisar mudar o estilo de notificação de \"MIUI\" para \"Android\". Para isso, acesse \"Configurações\", em seguida toque em \"Notificações\", em seguida toque em \"Área de Notificação\". Se você não usa MIUI, ignore isso.</string>
106:    <string name="notification_adb_pairing_succeed_title">Pareamento concluído</string>
107:    <string name="adb_pairing_tutorial_content_steps">Acesse as \"Opções do desenvolvedor\", em seguida \"Depuração por Wi-Fi\". Toque em \"Parear o dispositivo com código de pareamento\", você verá um código de seis dígitos.</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código de 6 dígitos na notificação para concluir o pareamento.</string>
109:    <string name="adb_pairing_tutorial_content_notification">Uma notificação do Shizuku ajudará você a concluir o pareamento.</string>
110:    <string name="notification_adb_pairing_service_found_title">Serviço de pareamento encontrado</string>
111:    <string name="notification_adb_pairing_stop_searching">Parar de procurar</string>
112:    <string name="notification_adb_pairing_working_title">Processando pareamento</string>
113:    <string name="notification_adb_pairing_succeed_text">Agora, você pode iniciar o serviço do Shizuku.</string>
114:    <string name="adb_pairing_tutorial_title">Parear Shizuku com seu dispositivo</string>
115:    <string name="home_wireless_adb_description">No Android 11 ou superior, você pode ativar a Depuração via Wireless e iniciar o Shizuku diretamente do seu dispositivo, sem se conectar a um computador. &lt;p&gt; Primeiro, consulte esse guia passo a passo.</string>
116:    <string name="home_wireless_adb_description_pre_11">Antes do Android 11, é necessário conectar-se a um computador para habilitar a Depuração via Wireless.</string>
117:    <string name="home_wireless_adb_view_guide_button">Guia passo a passo</string>
118:    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
120:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
121:    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
122:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
123:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
124:    <string name="notification_adb_pairing_retry">Tentar novamente</string>
125:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
126:    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
127:    <string name="adb_pairing_tutorial_content_miui_2">‎Caso contrário, você pode não conseguir inserir o código de paring a partir da notificação.</string>
128:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão da rede.</string>
132:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, tente desativar e reativar a \"Depuração por Wi-Fi\" se não parar de ficar procurando.</string>
139:    <string name="adb_pair">Vincular</string>
140:    <string name="adb_paired">Vinculado</string>

===== TESTS =====
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt
manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java
    ~/An/Shizuku_Molules    ext-experimental !24 ?13 
