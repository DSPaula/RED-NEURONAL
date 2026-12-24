===== ENVIRONMENT UTILS =====
package moe.shizuku.manager.utils

import android.app.UiModeManager
import android.content.Context
import android.content.res.Configuration
import android.os.SystemProperties
import java.io.File

object EnvironmentUtils {

    @JvmStatic
    fun isWatch(context: Context): Boolean {
        return (context.getSystemService(UiModeManager::class.java).currentModeType
                == Configuration.UI_MODE_TYPE_WATCH)
    }

    fun isRooted(): Boolean {
        return System.getenv("PATH")?.split(File.pathSeparatorChar)?.find { File("$it/su").exists() } != null
    }

    fun getAdbTcpPort(): Int {
        var port = SystemProperties.getInt("service.adb.tcp.port", -1)
        if (port == -1) port = SystemProperties.getInt("persist.adb.tcp.port", -1)
        return port
    }
}

===== PAIRING SERVICE =====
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

===== PAIRING CLIENT =====
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:165:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-166-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-167-    private enum class State {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-168-        Ready,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-169-        ExchangingMsgs,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-170-        ExchangingPeerInfo,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-171-        Stopped
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-172-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-173-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-174-    private lateinit var socket: Socket
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-175-    private lateinit var inputStream: DataInputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-176-    private lateinit var outputStream: DataOutputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-177-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-178-    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-179-    private lateinit var pairingContext: PairingContext
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-180-    private var state: State = State.Ready
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-181-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-182-    fun start(): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-183-        setupTlsConnection()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-184-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-185-        state = State.ExchangingMsgs
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-186-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-187-        if (!doExchangeMsgs()) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-188-            state = State.Stopped
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-189-            return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-190-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-191-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-192-        state = State.ExchangingPeerInfo
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-193-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-194-        if (!doExchangePeerInfo()) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-195-            state = State.Stopped
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-196-            return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-197-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-198-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-199-        state = State.Stopped
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-200-        return true
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-201-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-202-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-203-    private fun setupTlsConnection() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-204-        socket = Socket(host, port)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-205-        socket.tcpNoDelay = true
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-206-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-207-        val sslContext = key.sslContext
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-208-        val sslSocket = sslContext.socketFactory.createSocket(socket, host, port, true) as SSLSocket
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-209-        sslSocket.startHandshake()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-210-        Log.d(TAG, "Handshake succeeded.")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-211-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-212-        inputStream = DataInputStream(sslSocket.inputStream)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-213-        outputStream = DataOutputStream(sslSocket.outputStream)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-214-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-215-        val pairCodeBytes = pairCode.toByteArray()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-216-        val keyMaterial = Conscrypt.exportKeyingMaterial(sslSocket, kExportedKeyLabel, null, kExportedKeySize)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-217-        val passwordBytes = ByteArray(pairCode.length + keyMaterial.size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-218-        pairCodeBytes.copyInto(passwordBytes)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-219-        keyMaterial.copyInto(passwordBytes, pairCodeBytes.size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-220-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-221-        val pairingContext = PairingContext.create(passwordBytes)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-222-        checkNotNull(pairingContext) { "Unable to create PairingContext." }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-223-        this.pairingContext = pairingContext
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-224-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-225-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-226-    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-227-        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-228-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-229-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-230-    private fun readHeader(): PairingPacketHeader? {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-231-        val bytes = ByteArray(kPairingPacketHeaderSize)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-232-        inputStream.readFully(bytes)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-233-        val buffer = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-234-        return PairingPacketHeader.readFrom(buffer)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-235-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-236-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-237-    private fun writeHeader(header: PairingPacketHeader, payload: ByteArray) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-238-        val buffer = ByteBuffer.allocate(kPairingPacketHeaderSize).order(ByteOrder.BIG_ENDIAN)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-239-        header.writeTo(buffer)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-240-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-241-        outputStream.write(buffer.array())
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-242-        outputStream.write(payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-243-        Log.d(TAG, "write payload, size=${payload.size}")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-244-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-245-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-246-    private fun doExchangeMsgs(): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-247-        val msg = pairingContext.msg
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-248-        val size = msg.size
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-249-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-250-        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-251-        writeHeader(ourHeader, msg)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-252-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-253-        val theirHeader = readHeader() ?: return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-254-        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-255-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-256-        val theirMessage = ByteArray(theirHeader.payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-257-        inputStream.readFully(theirMessage)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-258-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-259-        if (!pairingContext.initCipher(theirMessage)) return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-260-        return true
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-261-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-262-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-263-    private fun doExchangePeerInfo(): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-264-        val buf = ByteBuffer.allocate(kMaxPeerInfoSize).order(ByteOrder.BIG_ENDIAN)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-265-        peerInfo.writeTo(buf)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-266-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-267-        val outbuf = pairingContext.encrypt(buf.array()) ?: return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-268-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-269-        val ourHeader = createHeader(PairingPacketHeader.Type.PEER_INFO, outbuf.size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-270-        writeHeader(ourHeader, outbuf)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-271-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-272-        val theirHeader = readHeader() ?: return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-273-        if (theirHeader.type != PairingPacketHeader.Type.PEER_INFO.value) return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-274-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-275-        val theirMessage = ByteArray(theirHeader.payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-276-        inputStream.readFully(theirMessage)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-277-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-278-        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-279-        if (decrypted.size != kMaxPeerInfoSize) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-280-            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-281-            return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-282-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-283-        val theirPeerInfo = PeerInfo.readFrom(ByteBuffer.wrap(decrypted))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-284-        Log.d(TAG, theirPeerInfo.toString())
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-285-        return true
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-286-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-287-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-288-    override fun close() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-289-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-290-            inputStream.close()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-291-        } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-292-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-293-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-294-            outputStream.close()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-295-        } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-296-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-297-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-298-            socket.close()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-299-        } catch (e: Exception) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-300-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-301-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-302-        if (state != State.Ready) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-303-            pairingContext.destroy()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-304-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-305-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-306-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-307-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-308-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-309-        init {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-310-            System.loadLibrary("adb")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-311-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-312-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-313-        @JvmStatic
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-314-        external fun available(): Boolean
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-315-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-316-}

===== MDNS IMPLEMENTATION =====
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:16:class AdbMdns(
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-17-    context: Context, private val serviceType: String,
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-18-    private val observer: Observer<Int>
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-19-) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-20-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-21-    private var registered = false
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-22-    private var running = false
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-23-    private var serviceName: String? = null
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-24-    private val listener = DiscoveryListener(this)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-25-    private val nsdManager: NsdManager = context.getSystemService(NsdManager::class.java)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-26-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-27-    fun start() {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-28-        if (running) return
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-29-        running = true
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-30-        if (!registered) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-31-            nsdManager.discoverServices(serviceType, NsdManager.PROTOCOL_DNS_SD, listener)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-32-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-33-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-34-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-35-    fun stop() {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-36-        if (!running) return
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-37-        running = false
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-38-        if (registered) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-39-            nsdManager.stopServiceDiscovery(listener)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-40-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-41-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-42-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-43-    private fun onDiscoveryStart() {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-44-        registered = true
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-45-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-46-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-47-    private fun onDiscoveryStop() {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-48-        registered = false
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-49-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-50-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-51-    private fun onServiceFound(info: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-52-        nsdManager.resolveService(info, ResolveListener(this))
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-53-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-54-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-55-    private fun onServiceLost(info: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-56-        if (info.serviceName == serviceName) observer.onChanged(-1)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-57-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-58-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-59-    private fun onServiceResolved(resolvedService: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-60-        if (running && NetworkInterface.getNetworkInterfaces()
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-61-                .asSequence()
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-62-                .any { networkInterface ->
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-63-                    networkInterface.inetAddresses
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-64-                        .asSequence()
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-65-                        .any { resolvedService.host.hostAddress == it.hostAddress }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-66-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-67-            && isPortAvailable(resolvedService.port)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-68-        ) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-69-            serviceName = resolvedService.serviceName
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-70-            observer.onChanged(resolvedService.port)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-71-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-72-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-73-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-74-    private fun isPortAvailable(port: Int) = try {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-75-        ServerSocket().use {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-76-            it.bind(InetSocketAddress("127.0.0.1", port), 1)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-77-            false
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-78-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-79-    } catch (e: IOException) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-80-        true
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-81-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-82-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-83-    internal class DiscoveryListener(private val adbMdns: AdbMdns) : NsdManager.DiscoveryListener {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-84-        override fun onDiscoveryStarted(serviceType: String) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-85-            Log.v(TAG, "onDiscoveryStarted: $serviceType")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-86-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-87-            adbMdns.onDiscoveryStart()
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-88-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-89-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-90-        override fun onStartDiscoveryFailed(serviceType: String, errorCode: Int) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-91-            Log.v(TAG, "onStartDiscoveryFailed: $serviceType, $errorCode")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-92-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-93-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-94-        override fun onDiscoveryStopped(serviceType: String) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-95-            Log.v(TAG, "onDiscoveryStopped: $serviceType")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-96-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-97-            adbMdns.onDiscoveryStop()
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-98-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-99-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-100-        override fun onStopDiscoveryFailed(serviceType: String, errorCode: Int) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-101-            Log.v(TAG, "onStopDiscoveryFailed: $serviceType, $errorCode")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-102-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-103-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-104-        override fun onServiceFound(serviceInfo: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-105-            Log.v(TAG, "onServiceFound: ${serviceInfo.serviceName}")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-106-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-107-            adbMdns.onServiceFound(serviceInfo)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-108-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-109-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-110-        override fun onServiceLost(serviceInfo: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-111-            Log.v(TAG, "onServiceLost: ${serviceInfo.serviceName}")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-112-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-113-            adbMdns.onServiceLost(serviceInfo)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-114-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-115-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-116-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-117-    internal class ResolveListener(private val adbMdns: AdbMdns) : NsdManager.ResolveListener {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-118-        override fun onResolveFailed(nsdServiceInfo: NsdServiceInfo, i: Int) {}
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-119-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-120-        override fun onServiceResolved(nsdServiceInfo: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-121-            adbMdns.onServiceResolved(nsdServiceInfo)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-122-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-123-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-124-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-125-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-126-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-127-        const val TLS_CONNECT = "_adb-tls-connect._tcp"
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-128-        const val TLS_PAIRING = "_adb-tls-pairing._tcp"
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-129-        const val TAG = "AdbMdns"
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-130-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-131-}

===== PAIRING TUTORIAL =====
package moe.shizuku.manager.adb

import android.app.AppOpsManager
import android.app.ForegroundServiceStartNotAllowedException
import android.app.NotificationManager
import android.content.ActivityNotFoundException
import android.content.Intent
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.util.Log
import android.widget.Toast
import androidx.annotation.RequiresApi
import androidx.core.view.isGone
import androidx.core.view.isVisible
import moe.shizuku.manager.AppConstants
import moe.shizuku.manager.app.AppBarActivity
import moe.shizuku.manager.databinding.AdbPairingTutorialActivityBinding
import rikka.compatibility.DeviceCompatibility

@RequiresApi(Build.VERSION_CODES.R)
class AdbPairingTutorialActivity : AppBarActivity() {

    private lateinit var binding: AdbPairingTutorialActivityBinding

    private var notificationEnabled: Boolean = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val context = this

        binding = AdbPairingTutorialActivityBinding.inflate(layoutInflater)
        setContentView(binding.root)
        supportActionBar?.setDisplayHomeAsUpEnabled(true)

        notificationEnabled = isNotificationEnabled()

        if (notificationEnabled) {
            startPairingService()
        }

        binding.apply {
            syncNotificationEnabled()

            if (DeviceCompatibility.isMiui()) {
                miui.isVisible = true
            }

            developerOptions.setOnClickListener {
                val intent = Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS)
                intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
                intent.putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
                try {
                    context.startActivity(intent)
                } catch (e: ActivityNotFoundException) {
                }
            }

            notificationOptions.setOnClickListener {
                val intent = Intent(Settings.ACTION_APP_NOTIFICATION_SETTINGS)
                intent.putExtra(Settings.EXTRA_APP_PACKAGE, context.packageName)
                try {
                    context.startActivity(intent)
                } catch (e: ActivityNotFoundException) {
                }
            }
        }
    }

    private fun syncNotificationEnabled() {
        binding.apply {
            step1.isVisible = notificationEnabled
            step2.isVisible = notificationEnabled
            step3.isVisible = notificationEnabled
            network.isVisible = notificationEnabled
            notification.isVisible = notificationEnabled
            notificationDisabled.isGone = notificationEnabled
        }
    }

    private fun isNotificationEnabled(): Boolean {
        val context = this

        val nm = context.getSystemService(NotificationManager::class.java)
        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
        return nm.areNotificationsEnabled() &&
                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
    }

    override fun onResume() {
        super.onResume()

        val newNotificationEnabled = isNotificationEnabled()
        if (newNotificationEnabled != notificationEnabled) {
            notificationEnabled = newNotificationEnabled
            syncNotificationEnabled()

            if (newNotificationEnabled) {
                startPairingService()
            }
        }
    }

    private fun startPairingService() {
        val intent = AdbPairingService.startIntent(this)
        try {
            startForegroundService(intent)
        } catch (e: Throwable) {
            Log.e(AppConstants.TAG, "startForegroundService", e)

            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
                && e is ForegroundServiceStartNotAllowedException
            ) {
                val mode = getSystemService(AppOpsManager::class.java)
                    .noteOpNoThrow("android:start_foreground", android.os.Process.myUid(), packageName, null, null)
                if (mode == AppOpsManager.MODE_ERRORED) {
                    Toast.makeText(this, "OP_START_FOREGROUND is denied. What are you doing?", Toast.LENGTH_LONG).show()
                }
                startService(intent)
            }
        }
    }
}

===== PAIRING DIALOG =====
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

===== SETTINGS UI =====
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

===== MANIFEST SERVICES AND PERMISSIONS =====
1-<?xml version="1.0" encoding="utf-8"?>
2-<manifest xmlns:android="http://schemas.android.com/apk/res/android"
3-    xmlns:tools="http://schemas.android.com/tools">
4-
5-    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
6-    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
7-    <uses-permission android:name="android.permission.INTERNET" />
8:    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
9-    <uses-permission
10:        android:name="android.permission.WRITE_SECURE_SETTINGS"
11-        tools:ignore="ProtectedPermissions" />
12-
13-    <uses-feature
14-        android:name="android.software.leanback"
15-        android:required="false" />
16-    <uses-feature
17-        android:name="android.hardware.touchscreen"
18-        android:required="false" />
19-
20-    <permission-group
21-        android:name="moe.shizuku.manager.permission-group.API"
22-        android:description="@string/permission_group_description"
23-        android:icon="@drawable/ic_system_icon"
24-        android:label="@string/permission_group_label" />
25-
26-    <permission
27-        android:name="moe.shizuku.manager.permission.MANAGER"
28-        android:protectionLevel="signature" />
29-    <uses-permission android:name="moe.shizuku.manager.permission.MANAGER" />
30-
31-    <permission
32-        android:name="moe.shizuku.manager.permission.API_V23"
33-        android:description="@string/permission_description"
34-        android:icon="@drawable/ic_system_icon"
35-        android:label="@string/permission_label"
36-        android:permissionGroup="moe.shizuku.manager.permission-group.API"
37-        android:protectionLevel="dangerous" />
38-    <uses-permission
39-        android:name="moe.shizuku.manager.permission.API_V23"
40-        tools:node="remove" />
41-
42-    <permission
43-        android:name="${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION"
44-        android:protectionLevel="signature"
45-        tools:node="remove" />
--
135-        </activity>
136-        <activity
137-            android:name=".legacy.LegacyIsNotSupportedActivity"
138-            android:excludeFromRecents="true"
139-            android:exported="true"
140-            android:permission="moe.shizuku.manager.permission.API"
141-            android:theme="@style/GrantPermissions">
142-            <intent-filter>
143-                <action android:name="${applicationId}.intent.action.REQUEST_AUTHORIZATION" />
144-
145-                <category android:name="android.intent.category.DEFAULT" />
146-            </intent-filter>
147-        </activity>
148-
149-        <service
150:            android:name=".adb.AdbPairingService"
151-            android:enabled="true"
152-            android:exported="false"
153-            android:foregroundServiceType="shortService" />
154-
155-        <receiver
156-            android:name=".receiver.ShizukuReceiver"
157-            android:directBootAware="true"
158-            android:enabled="true"
159-            android:exported="true"
160-            tools:ignore="ExportedReceiver">
161-            <intent-filter>
162-                <action android:name="rikka.shizuku.intent.action.REQUEST_BINDER" />
163-            </intent-filter>
164-        </receiver>
165-
166-        <provider
167-            android:name=".ShizukuManagerProvider"
168-            android:authorities="${applicationId}.shizuku"
169-            android:directBootAware="true"
170-            android:enabled="true"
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
181-            </intent-filter>
182-            <meta-data
183-                android:name="android.accessibilityservice"
184-                android:resource="@xml/wireless_adb_unpair_accessibility" />
185-        </service>
186-
187-</application>
188-
189-</manifest>

===== ACCESSIBILITY CONFIG =====
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/wireless_adb_accessibility_description"
    android:packageNames="com.android.settings"
    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:notificationTimeout="100"
    android:canRetrieveWindowContent="true"
    android:canPerformGestures="true" />

===== APPLICATION INITIALIZATION =====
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

===== ACCESSIBILITY AND PAIRING STRINGS =====
23:    <string name="home_wireless_adb_title"><![CDATA[Start via Wireless debugging]]></string>
24:    <string name="home_wireless_adb_description"><![CDATA[On Android 11 or above, you can enable Wireless debugging and start Shizuku directly from your device, without connecting to a computer.<p>Please view the step-by-step guide first.]]></string>
25:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Before Android 11, connecting to a computer is required to enable Wireless debugging.]]></string>
26:    <string name="home_wireless_adb_view_guide_button">Step-by-step guide</string>
34:    <string name="adb_pairing">Linking</string>
35:    <string name="adb_paired">Linked</string>
37:    <string name="dialog_adb_pairing_title">Pair with device</string>
38:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
40:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
42:    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
44:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
45:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
47:    <string name="adb_pair_required">Please go through the pairing step first.</string>
49:    <string name="notification_settings">Notification options</string>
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
67:    <string name="home_wireless_adb_button_stop">Stop</string>
129:    <!-- Notification -->
130:    <string name="notification_channel_service_status">Service start status</string>
131:    <string name="notification_service_starting">Shizuku service is starting…</string>
132:    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
133:    <string name="notification_service_start_no_root">Failed to request root permission.</string>
134:    <string name="notification_working">Working…</string>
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
187:    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
188:    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
189:    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>

===== EXISTING TESTS =====
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt
manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java

===== CURRENT BRANCH AND STATUS =====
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
    ~/An/Shizuku_Molules    ext-experimental !24 ?13    
