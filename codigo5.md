    ~/An/Shizuku_Molules    ext-experimental❯ >....                                           
printf '\n===== AUTO-START =====\n'
rg -n -C 14 'AdbClient|client.connect|shellCommand|onFailure|runCatching' \
  manager/src/main/java/moe/shizuku/manager/receiver \
  manager/src/main/java/moe/shizuku/manager

printf '\n===== COMPOSICIÓN DEL MÓDULO EXT =====\n'
rg -n -C 8 'NetworkShizukuStartOperation|SocketAdbWirelessTlsTransportAuthenticator|ExtAppComposition|networkStart' \
  manager/src/main/java ext

printf '\n===== ESTADO Y CONTRATO DE LA TARJETA =====\n'
sed -n '1,150p' manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
sed -n '1,130p' manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt

===== STARTER ACTIVITY: CONEXIÓN ADB =====
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
15-import moe.shizuku.manager.adb.AdbProtocol.A_VERSION
16-import moe.shizuku.manager.adb.AdbProtocol.A_WRTE
17-import moe.shizuku.manager.ktx.logd
18-import rikka.core.util.BuildUtils
19-import java.io.Closeable
20-import java.io.DataInputStream
21-import java.io.DataOutputStream
22-import java.net.Socket
23-import java.nio.ByteBuffer
24-import java.nio.ByteOrder
25-import javax.net.ssl.SSLSocket
26-
27:private const val TAG = "AdbClient"
28-
29:class AdbClient(private val host: String, private val port: Int, private val key: AdbKey) : Closeable {
30-
31-    private lateinit var socket: Socket
32-    private lateinit var plainInputStream: DataInputStream
33-    private lateinit var plainOutputStream: DataOutputStream
34-
35-    private var useTls = false
36-
37-    private lateinit var tlsSocket: SSLSocket
38-    private lateinit var tlsInputStream: DataInputStream
39-    private lateinit var tlsOutputStream: DataOutputStream
40-
41-    private val inputStream get() = if (useTls) tlsInputStream else plainInputStream
42-    private val outputStream get() = if (useTls) tlsOutputStream else plainOutputStream
43-
44:    fun connect() {
45-        socket = Socket(host, port)
46-        socket.tcpNoDelay = true
47-        plainInputStream = DataInputStream(socket.getInputStream())
48-        plainOutputStream = DataOutputStream(socket.getOutputStream())
49-
50-        write(A_CNXN, A_VERSION, A_MAXDATA, "host::")
51-
52-        var message = read()
53-        if (message.command == A_STLS) {
54-            if (!BuildUtils.atLeast29) {
55-                error("Connect to adb with TLS is not supported before Android 9")
56-            }

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
144-        GlobalScope.launch(Dispatchers.IO) {
145-            val host = "127.0.0.1"
146-
147-            val key = try {
148-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
149-            } catch (e: Throwable) {
150-                e.printStackTrace()
151-                return@launch
152-            }
153-
154-            AdbPairingClient(host, port, code, key).runCatching {
155-                start()
156:            }.onFailure {
157-                handleResult(false, it)
158:            }.onSuccess {
159-                handleResult(it, null)
160-            }
161-        }
162-
163-        return workingNotification
164-    }
165-
166-    private fun handleResult(success: Boolean, exception: Throwable?) {
167-        stopForeground(STOP_FOREGROUND_REMOVE)
168-
169-        val title: String
170-        val text: String?

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
7-import android.content.pm.PackageManager
8-import android.os.Build
9-import android.provider.Settings
10-import android.util.Log
11-import androidx.annotation.RequiresApi
12-import com.topjohnwu.superuser.Shell
13-import kotlinx.coroutines.CoroutineScope
14-import kotlinx.coroutines.Dispatchers
15-import kotlinx.coroutines.launch
16-import moe.shizuku.manager.AppConstants
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.ShizukuSettings.LaunchMethod
19:import moe.shizuku.manager.adb.AdbClient
20-import moe.shizuku.manager.adb.AdbKey
21-import moe.shizuku.manager.adb.AdbMdns
22-import moe.shizuku.manager.adb.PreferenceAdbKeyStore
23-import moe.shizuku.manager.starter.Starter
24-import moe.shizuku.manager.utils.UserHandleCompat
25-import rikka.shizuku.Shizuku
26-import java.util.concurrent.CountDownLatch
27-import java.util.concurrent.TimeUnit
28-
29-class BootCompleteReceiver : BroadcastReceiver() {
30-
31-    override fun onReceive(context: Context, intent: Intent) {
--
61-    private fun adbStart(context: Context) {
62-        val cr = context.contentResolver
63-        Settings.Global.putInt(cr, "adb_wifi_enabled", 1)
64-        Settings.Global.putInt(cr, Settings.Global.ADB_ENABLED, 1)
65-        Settings.Global.putLong(cr, "adb_allowed_connection_time", 0L)
66-        val pending = goAsync()
67-        CoroutineScope(Dispatchers.IO).launch {
68-            val latch = CountDownLatch(1)
69-            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
70-                if (port <= 0) return@AdbMdns
71-                try {
72-                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
73:                    val client = AdbClient("127.0.0.1", port, key)
74:                    client.connect()
75-                    client.shellCommand(Starter.internalCommand, null)
76-                    client.close()
77-                } catch (_: Exception) {
78-                }
79-                latch.countDown()
80-            }
81-            if (Settings.Global.getInt(cr, "adb_wifi_enabled", 0) == 1) {
82-                adbMdns.start()
83-                latch.await(3, TimeUnit.SECONDS)
84-                adbMdns.stop()
85-            }
86-            pending.finish()

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
6-import androidx.lifecycle.LiveData
7-import androidx.lifecycle.MutableLiveData
8-import com.google.android.material.dialog.MaterialAlertDialogBuilder
9-import com.topjohnwu.superuser.CallbackList
10-import com.topjohnwu.superuser.Shell
11-import kotlinx.coroutines.Dispatchers
12-import kotlinx.coroutines.GlobalScope
13-import kotlinx.coroutines.launch
14-import moe.shizuku.manager.AppConstants.EXTRA
15-import moe.shizuku.manager.R
16-import dev.dspaula.ext.app.ExtAppComposition
17-import moe.shizuku.manager.ShizukuSettings
18:import moe.shizuku.manager.adb.AdbClient
19-import moe.shizuku.manager.adb.AdbKey
20-import moe.shizuku.manager.adb.AdbKeyException
21-import moe.shizuku.manager.adb.PreferenceAdbKeyStore
22-import moe.shizuku.manager.app.AppBarActivity
23-import moe.shizuku.manager.databinding.StarterActivityBinding
24-import rikka.lifecycle.Resource
25-import rikka.lifecycle.Status
26-import rikka.lifecycle.viewModels
27-import rikka.shizuku.Shizuku
28-import java.net.ConnectException
29-import javax.net.ssl.SSLProtocolException
30-
--
109-private class ViewModel(context: Context, root: Boolean, host: String?, port: Int) : androidx.lifecycle.ViewModel() {
110-
111-    private val sb = StringBuilder()
112-    private val _output = MutableLiveData<Resource<StringBuilder>>()
113-
114-    val output = _output as LiveData<Resource<StringBuilder>>
115-
116-    init {
117-        try {
118-            if (root) {
119-                startRoot()
120-            } else {
121:                startAdb(host!!, port)
122-            }
123-        } catch (e: Throwable) {
124-            postResult(e)
125-        }
126-    }
127-
128-    fun appendOutput(line: String) {
129-        sb.appendLine(line)
130-        postResult()
131-    }
132-
133-    private fun postResult(throwable: Throwable? = null) {
--
159-                    sb.append(s).append('\n')
160-                    postResult()
161-                }
162-            }).submit {
163-                if (it.code != 0) {
164-                    sb.append('\n').append("Send this to developer may help solve the problem.")
165-                    postResult()
166-                }
167-            }
168-        }
169-    }
170-
171:    private fun startAdb(host: String, port: Int) {
172-        sb.append("Starting with wireless adb in port $port...").append('\n').append('\n')
173-        postResult()
174-
175-        GlobalScope.launch(Dispatchers.IO) {
176-            val key = try {
177-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
178-            } catch (e: Throwable) {
179-                e.printStackTrace()
180-                sb.append('\n').append(Log.getStackTraceString(e))
181-
182-                postResult(AdbKeyException(e))
183-                return@launch
184-            }
185-
186:            AdbClient(host, port, key).runCatching {
187:                connect()
188-                shellCommand(Starter.internalCommand) {
189-                    sb.append(String(it))
190-                    postResult()
191-                }
192-                close()
193:            }.onFailure {
194-                it.printStackTrace()
195-
196-                sb.append('\n').append(Log.getStackTraceString(it))
197-                postResult(it)
198-            }
199-        }
200-    }
201-}

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
179-            val host = "127.0.0.1"
180-
181-            val key = try {
182-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
183-            } catch (e: Throwable) {
184-                e.printStackTrace()
185-                _result.postValue(AdbKeyException(e))
186-                return@launch
187-            }
188-
189-            AdbPairingClient(host, port, password, key).runCatching {
190-                start()
191:            }.onFailure {
192-                _result.postValue(it)
193-                it.printStackTrace()
194:            }.onSuccess {
195-                if (it) {
196-                    AdbPairingState.setPaired(true)
197-                    _result.postValue(null)
198-                }
199-            }
200-        }
201-    }
202-
203-    override fun onCleared() {
204-        super.onCleared()
205-        adbMdns.stop()
206-    }

===== CLIENTE ADB LEGACY: ERRORES TLS =====
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
1-package moe.shizuku.manager.adb
2-
3-import android.util.Log
4-import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_RSAPUBLICKEY
5-import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_SIGNATURE
6-import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_TOKEN
7-import moe.shizuku.manager.adb.AdbProtocol.A_AUTH
8-import moe.shizuku.manager.adb.AdbProtocol.A_CLSE
9:import moe.shizuku.manager.adb.AdbProtocol.A_CNXN
10-import moe.shizuku.manager.adb.AdbProtocol.A_MAXDATA
11-import moe.shizuku.manager.adb.AdbProtocol.A_OKAY
12-import moe.shizuku.manager.adb.AdbProtocol.A_OPEN
13:import moe.shizuku.manager.adb.AdbProtocol.A_STLS
14:import moe.shizuku.manager.adb.AdbProtocol.A_STLS_VERSION
15-import moe.shizuku.manager.adb.AdbProtocol.A_VERSION
16-import moe.shizuku.manager.adb.AdbProtocol.A_WRTE
17-import moe.shizuku.manager.ktx.logd
18-import rikka.core.util.BuildUtils
19-import java.io.Closeable
20-import java.io.DataInputStream
21-import java.io.DataOutputStream
22-import java.net.Socket
23-import java.nio.ByteBuffer
24-import java.nio.ByteOrder
--
34-
35-    private var useTls = false
36-
37-    private lateinit var tlsSocket: SSLSocket
38-    private lateinit var tlsInputStream: DataInputStream
39-    private lateinit var tlsOutputStream: DataOutputStream
40-
41-    private val inputStream get() = if (useTls) tlsInputStream else plainInputStream
42-    private val outputStream get() = if (useTls) tlsOutputStream else plainOutputStream
43-
44:    fun connect() {
45-        socket = Socket(host, port)
46-        socket.tcpNoDelay = true
47-        plainInputStream = DataInputStream(socket.getInputStream())
48-        plainOutputStream = DataOutputStream(socket.getOutputStream())
49-
50:        write(A_CNXN, A_VERSION, A_MAXDATA, "host::")
51-
52-        var message = read()
53:        if (message.command == A_STLS) {
54-            if (!BuildUtils.atLeast29) {
55-                error("Connect to adb with TLS is not supported before Android 9")
56-            }
57:            write(A_STLS, A_STLS_VERSION, 0)
58-
59-            val sslContext = key.sslContext
60-            tlsSocket = sslContext.socketFactory.createSocket(socket, host, port, true) as SSLSocket
61:            tlsSocket.startHandshake()
62-            Log.d(TAG, "Handshake succeeded.")
63-
64-            tlsInputStream = DataInputStream(tlsSocket.inputStream)
65-            tlsOutputStream = DataOutputStream(tlsSocket.outputStream)
66-            useTls = true
67-
68-            message = read()
69-        } else if (message.command == A_AUTH) {
70-            if (message.command != A_AUTH && message.arg0 != ADB_AUTH_TOKEN) error("not A_AUTH ADB_AUTH_TOKEN")
71-            write(A_AUTH, ADB_AUTH_SIGNATURE, 0, key.sign(message.data))
72-
73-            message = read()
74:            if (message.command != A_CNXN) {
75-                write(A_AUTH, ADB_AUTH_RSAPUBLICKEY, 0, key.adbPublicKey)
76-                message = read()
77-            }
78-        }
79-
80:        if (message.command != A_CNXN) error("not A_CNXN")
81-    }
82-
83-    fun shellCommand(command: String, listener: ((ByteArray) -> Unit)?) {
84-        val localId = 1
85-        write(A_OPEN, localId, 0, "shell:$command")
86-
87-        var message = read()
88-        when (message.command) {
89-            A_OKAY -> {
90-                while (true) {

manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
1-package moe.shizuku.manager.adb
2-
3-import android.content.Context
4-import android.net.nsd.NsdManager
5-import android.net.nsd.NsdServiceInfo
6-import android.os.Build
7-import android.util.Log
8-import androidx.annotation.RequiresApi
9-import androidx.lifecycle.Observer
10:import java.io.IOException
11-import java.net.InetSocketAddress
12-import java.net.NetworkInterface
13-import java.net.ServerSocket
14-
15-@RequiresApi(Build.VERSION_CODES.R)
16-class AdbMdns(
17-    context: Context, private val serviceType: String,
18-    private val observer: Observer<Int>
19-) {
20-
--
69-            serviceName = resolvedService.serviceName
70-            observer.onChanged(resolvedService.port)
71-        }
72-    }
73-
74-    private fun isPortAvailable(port: Int) = try {
75-        ServerSocket().use {
76-            it.bind(InetSocketAddress("127.0.0.1", port), 1)
77-            false
78-        }
79:    } catch (e: IOException) {
80-        true
81-    }
82-
83-    internal class DiscoveryListener(private val adbMdns: AdbMdns) : NsdManager.DiscoveryListener {
84-        override fun onDiscoveryStarted(serviceType: String) {
85-            Log.v(TAG, "onDiscoveryStarted: $serviceType")
86-
87-            adbMdns.onDiscoveryStart()
88-        }
89-

manager/src/main/java/moe/shizuku/manager/adb/AdbMessage.kt
1-package moe.shizuku.manager.adb
2-
3-import moe.shizuku.manager.adb.AdbProtocol.A_AUTH
4-import moe.shizuku.manager.adb.AdbProtocol.A_CLSE
5:import moe.shizuku.manager.adb.AdbProtocol.A_CNXN
6-import moe.shizuku.manager.adb.AdbProtocol.A_OKAY
7-import moe.shizuku.manager.adb.AdbProtocol.A_OPEN
8:import moe.shizuku.manager.adb.AdbProtocol.A_STLS
9-import moe.shizuku.manager.adb.AdbProtocol.A_SYNC
10-import moe.shizuku.manager.adb.AdbProtocol.A_WRTE
11-import java.nio.ByteBuffer
12-import java.nio.ByteOrder
13-
14-class AdbMessage(
15-        val command: Int,
16-        val arg0: Int,
17-        val arg1: Int,
18-        val data_length: Int,
--
93-        return result
94-    }
95-
96-    override fun toString(): String {
97-        return "AdbMessage(${toStringShort()})"
98-    }
99-
100-    fun toStringShort(): String {
101-        val commandString = when (command) {
102-            A_SYNC -> "A_SYNC"
103:            A_CNXN -> "A_CNXN"
104-            A_AUTH -> "A_AUTH"
105-            A_OPEN -> "A_OPEN"
106-            A_OKAY -> "A_OKAY"
107-            A_CLSE -> "A_CLSE"
108-            A_WRTE -> "A_WRTE"
109:            A_STLS -> "A_STLS"
110-            else -> command.toString()
111-        }
112-        return "command=$commandString, arg0=$arg0, arg1=$arg1, data_length=$data_length, data_crc32=$data_crc32, magic=$magic, data=${data?.contentToString()}"
113-    }
114-
115-    companion object {
116-
117-        const val HEADER_LENGTH = 24
118-
119-

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
199-        state = State.Stopped
200-        return true
201-    }
202-
203-    private fun setupTlsConnection() {
204-        socket = Socket(host, port)
205-        socket.tcpNoDelay = true
206-
207-        val sslContext = key.sslContext
208-        val sslSocket = sslContext.socketFactory.createSocket(socket, host, port, true) as SSLSocket
209:        sslSocket.startHandshake()
210-        Log.d(TAG, "Handshake succeeded.")
211-
212-        inputStream = DataInputStream(sslSocket.inputStream)
213-        outputStream = DataOutputStream(sslSocket.outputStream)
214-
215-        val pairCodeBytes = pairCode.toByteArray()
216-        val keyMaterial = Conscrypt.exportKeyingMaterial(sslSocket, kExportedKeyLabel, null, kExportedKeySize)
217-        val passwordBytes = ByteArray(pairCode.length + keyMaterial.size)
218-        pairCodeBytes.copyInto(passwordBytes)
219-        keyMaterial.copyInto(passwordBytes, pairCodeBytes.size)

manager/src/main/java/moe/shizuku/manager/adb/AdbProtocol.kt
1-package moe.shizuku.manager.adb
2-
3-object AdbProtocol {
4-
5-    const val A_SYNC = 0x434e5953
6:    const val A_CNXN = 0x4e584e43
7-    const val A_AUTH = 0x48545541
8-    const val A_OPEN = 0x4e45504f
9-    const val A_OKAY = 0x59414b4f
10-    const val A_CLSE = 0x45534c43
11-    const val A_WRTE = 0x45545257
12:    const val A_STLS = 0x534C5453
13-
14-    const val A_VERSION = 0x01000000
15-    const val A_MAXDATA = 4096
16-
17:    const val A_STLS_VERSION = 0x01000000
18-
19-    const val ADB_AUTH_TOKEN = 1
20-    const val ADB_AUTH_SIGNATURE = 2
21-    const val ADB_AUTH_RSAPUBLICKEY = 3
22-}

===== AUTO-START =====
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
5-import android.content.Context
6-import android.content.Intent
7-import android.content.pm.PackageManager
8-import android.os.Build
9-import android.provider.Settings
10-import android.util.Log
11-import androidx.annotation.RequiresApi
12-import com.topjohnwu.superuser.Shell
13-import kotlinx.coroutines.CoroutineScope
14-import kotlinx.coroutines.Dispatchers
15-import kotlinx.coroutines.launch
16-import moe.shizuku.manager.AppConstants
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.ShizukuSettings.LaunchMethod
19:import moe.shizuku.manager.adb.AdbClient
20-import moe.shizuku.manager.adb.AdbKey
21-import moe.shizuku.manager.adb.AdbMdns
22-import moe.shizuku.manager.adb.PreferenceAdbKeyStore
23-import moe.shizuku.manager.starter.Starter
24-import moe.shizuku.manager.utils.UserHandleCompat
25-import rikka.shizuku.Shizuku
26-import java.util.concurrent.CountDownLatch
27-import java.util.concurrent.TimeUnit
28-
29-class BootCompleteReceiver : BroadcastReceiver() {
30-
31-    override fun onReceive(context: Context, intent: Intent) {
32-        if (Intent.ACTION_LOCKED_BOOT_COMPLETED != intent.action
33-            && Intent.ACTION_BOOT_COMPLETED != intent.action) {
--
59-
60-    @RequiresApi(Build.VERSION_CODES.TIRAMISU)
61-    private fun adbStart(context: Context) {
62-        val cr = context.contentResolver
63-        Settings.Global.putInt(cr, "adb_wifi_enabled", 1)
64-        Settings.Global.putInt(cr, Settings.Global.ADB_ENABLED, 1)
65-        Settings.Global.putLong(cr, "adb_allowed_connection_time", 0L)
66-        val pending = goAsync()
67-        CoroutineScope(Dispatchers.IO).launch {
68-            val latch = CountDownLatch(1)
69-            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
70-                if (port <= 0) return@AdbMdns
71-                try {
72-                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
73:                    val client = AdbClient("127.0.0.1", port, key)
74:                    client.connect()
75:                    client.shellCommand(Starter.internalCommand, null)
76-                    client.close()
77-                } catch (_: Exception) {
78-                }
79-                latch.countDown()
80-            }
81-            if (Settings.Global.getInt(cr, "adb_wifi_enabled", 0) == 1) {
82-                adbMdns.start()
83-                latch.await(3, TimeUnit.SECONDS)
84-                adbMdns.stop()
85-            }
86-            pending.finish()
87-        }
88-    }
89-}

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
4-import android.os.Bundle
5-import android.util.Log
6-import androidx.lifecycle.LiveData
7-import androidx.lifecycle.MutableLiveData
8-import com.google.android.material.dialog.MaterialAlertDialogBuilder
9-import com.topjohnwu.superuser.CallbackList
10-import com.topjohnwu.superuser.Shell
11-import kotlinx.coroutines.Dispatchers
12-import kotlinx.coroutines.GlobalScope
13-import kotlinx.coroutines.launch
14-import moe.shizuku.manager.AppConstants.EXTRA
15-import moe.shizuku.manager.R
16-import dev.dspaula.ext.app.ExtAppComposition
17-import moe.shizuku.manager.ShizukuSettings
18:import moe.shizuku.manager.adb.AdbClient
19-import moe.shizuku.manager.adb.AdbKey
20-import moe.shizuku.manager.adb.AdbKeyException
21-import moe.shizuku.manager.adb.PreferenceAdbKeyStore
22-import moe.shizuku.manager.app.AppBarActivity
23-import moe.shizuku.manager.databinding.StarterActivityBinding
24-import rikka.lifecycle.Resource
25-import rikka.lifecycle.Status
26-import rikka.lifecycle.viewModels
27-import rikka.shizuku.Shizuku
28-import java.net.ConnectException
29-import javax.net.ssl.SSLProtocolException
30-
31-private class NotRootedException : Exception()
32-
--
172-        sb.append("Starting with wireless adb in port $port...").append('\n').append('\n')
173-        postResult()
174-
175-        GlobalScope.launch(Dispatchers.IO) {
176-            val key = try {
177-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
178-            } catch (e: Throwable) {
179-                e.printStackTrace()
180-                sb.append('\n').append(Log.getStackTraceString(e))
181-
182-                postResult(AdbKeyException(e))
183-                return@launch
184-            }
185-
186:            AdbClient(host, port, key).runCatching {
187-                connect()
188:                shellCommand(Starter.internalCommand) {
189-                    sb.append(String(it))
190-                    postResult()
191-                }
192-                close()
193:            }.onFailure {
194-                it.printStackTrace()
195-
196-                sb.append('\n').append(Log.getStackTraceString(it))
197-                postResult(it)
198-            }
199-        }
200-    }
201-}

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
13-import moe.shizuku.manager.adb.AdbProtocol.A_STLS
14-import moe.shizuku.manager.adb.AdbProtocol.A_STLS_VERSION
15-import moe.shizuku.manager.adb.AdbProtocol.A_VERSION
16-import moe.shizuku.manager.adb.AdbProtocol.A_WRTE
17-import moe.shizuku.manager.ktx.logd
18-import rikka.core.util.BuildUtils
19-import java.io.Closeable
20-import java.io.DataInputStream
21-import java.io.DataOutputStream
22-import java.net.Socket
23-import java.nio.ByteBuffer
24-import java.nio.ByteOrder
25-import javax.net.ssl.SSLSocket
26-
27:private const val TAG = "AdbClient"
28-
29:class AdbClient(private val host: String, private val port: Int, private val key: AdbKey) : Closeable {
30-
31-    private lateinit var socket: Socket
32-    private lateinit var plainInputStream: DataInputStream
33-    private lateinit var plainOutputStream: DataOutputStream
34-
35-    private var useTls = false
36-
37-    private lateinit var tlsSocket: SSLSocket
38-    private lateinit var tlsInputStream: DataInputStream
39-    private lateinit var tlsOutputStream: DataOutputStream
40-
41-    private val inputStream get() = if (useTls) tlsInputStream else plainInputStream
42-    private val outputStream get() = if (useTls) tlsOutputStream else plainOutputStream
43-
--
69-        } else if (message.command == A_AUTH) {
70-            if (message.command != A_AUTH && message.arg0 != ADB_AUTH_TOKEN) error("not A_AUTH ADB_AUTH_TOKEN")
71-            write(A_AUTH, ADB_AUTH_SIGNATURE, 0, key.sign(message.data))
72-
73-            message = read()
74-            if (message.command != A_CNXN) {
75-                write(A_AUTH, ADB_AUTH_RSAPUBLICKEY, 0, key.adbPublicKey)
76-                message = read()
77-            }
78-        }
79-
80-        if (message.command != A_CNXN) error("not A_CNXN")
81-    }
82-
83:    fun shellCommand(command: String, listener: ((ByteArray) -> Unit)?) {
84-        val localId = 1
85-        write(A_OPEN, localId, 0, "shell:$command")
86-
87-        var message = read()
88-        when (message.command) {
89-            A_OKAY -> {
90-                while (true) {
91-                    message = read()
92-                    val remoteId = message.arg0
93-                    if (message.command == A_WRTE) {
94-                        if (message.data_length > 0) {
95-                            listener?.invoke(message.data!!)
96-                        }
97-                        write(A_OKAY, localId, remoteId)

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
175-    }
176-
177-    fun run(port: Int, password: String) {
178-        GlobalScope.launch(Dispatchers.IO) {
179-            val host = "127.0.0.1"
180-
181-            val key = try {
182-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
183-            } catch (e: Throwable) {
184-                e.printStackTrace()
185-                _result.postValue(AdbKeyException(e))
186-                return@launch
187-            }
188-
189:            AdbPairingClient(host, port, password, key).runCatching {
190-                start()
191:            }.onFailure {
192-                _result.postValue(it)
193-                it.printStackTrace()
194-            }.onSuccess {
195-                if (it) {
196-                    AdbPairingState.setPaired(true)
197-                    _result.postValue(null)
198-                }
199-            }
200-        }
201-    }
202-
203-    override fun onCleared() {
204-        super.onCleared()
205-        adbMdns.stop()

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
140-        return searchingNotification
141-    }
142-
143-    private fun onInput(code: String, port: Int): Notification {
144-        GlobalScope.launch(Dispatchers.IO) {
145-            val host = "127.0.0.1"
146-
147-            val key = try {
148-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
149-            } catch (e: Throwable) {
150-                e.printStackTrace()
151-                return@launch
152-            }
153-
154:            AdbPairingClient(host, port, code, key).runCatching {
155-                start()
156:            }.onFailure {
157-                handleResult(false, it)
158-            }.onSuccess {
159-                handleResult(it, null)
160-            }
161-        }
162-
163-        return workingNotification
164-    }
165-
166-    private fun handleResult(success: Boolean, exception: Throwable?) {
167-        stopForeground(STOP_FOREGROUND_REMOVE)
168-
169-        val title: String
170-        val text: String?

manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
101-
102-        viewModelScope.launch(Dispatchers.IO) {
103-            val status = try {
104-                load()
105-            } catch (e: CancellationException) {
106-                throw e
107-            } catch (e: Throwable) {
108-                LOGGER.w(e, "loadServiceStatus")
109-
110-                /*
111-                 * Preserve the live-server state even if a supplementary
112-                 * metadata request unexpectedly fails.
113-                 */
114-                if (Shizuku.pingBinder()) {
115:                    val uid = runCatching { Shizuku.getUid() }.getOrDefault(-1)
116-                    ServiceStatus(uid)
117-                } else {
118-                    ServiceStatus()
119-                }
120-            }
121-
122-            if (generation == reloadGeneration.get()) {
123-                _serviceStatus.postValue(Resource.success(status))
124-            }
125-        }
126-    }
127-}

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
5-import android.content.Context
6-import android.content.Intent
7-import android.content.pm.PackageManager
8-import android.os.Build
9-import android.provider.Settings
10-import android.util.Log
11-import androidx.annotation.RequiresApi
12-import com.topjohnwu.superuser.Shell
13-import kotlinx.coroutines.CoroutineScope
14-import kotlinx.coroutines.Dispatchers
15-import kotlinx.coroutines.launch
16-import moe.shizuku.manager.AppConstants
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.ShizukuSettings.LaunchMethod
19:import moe.shizuku.manager.adb.AdbClient
20-import moe.shizuku.manager.adb.AdbKey
21-import moe.shizuku.manager.adb.AdbMdns
22-import moe.shizuku.manager.adb.PreferenceAdbKeyStore
23-import moe.shizuku.manager.starter.Starter
24-import moe.shizuku.manager.utils.UserHandleCompat
25-import rikka.shizuku.Shizuku
26-import java.util.concurrent.CountDownLatch
27-import java.util.concurrent.TimeUnit
28-
29-class BootCompleteReceiver : BroadcastReceiver() {
30-
31-    override fun onReceive(context: Context, intent: Intent) {
32-        if (Intent.ACTION_LOCKED_BOOT_COMPLETED != intent.action
33-            && Intent.ACTION_BOOT_COMPLETED != intent.action) {
--
59-
60-    @RequiresApi(Build.VERSION_CODES.TIRAMISU)
61-    private fun adbStart(context: Context) {
62-        val cr = context.contentResolver
63-        Settings.Global.putInt(cr, "adb_wifi_enabled", 1)
64-        Settings.Global.putInt(cr, Settings.Global.ADB_ENABLED, 1)
65-        Settings.Global.putLong(cr, "adb_allowed_connection_time", 0L)
66-        val pending = goAsync()
67-        CoroutineScope(Dispatchers.IO).launch {
68-            val latch = CountDownLatch(1)
69-            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
70-                if (port <= 0) return@AdbMdns
71-                try {
72-                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
73:                    val client = AdbClient("127.0.0.1", port, key)
74:                    client.connect()
75:                    client.shellCommand(Starter.internalCommand, null)
76-                    client.close()
77-                } catch (_: Exception) {
78-                }
79-                latch.countDown()
80-            }
81-            if (Settings.Global.getInt(cr, "adb_wifi_enabled", 0) == 1) {
82-                adbMdns.start()
83-                latch.await(3, TimeUnit.SECONDS)
84-                adbMdns.stop()
85-            }
86-            pending.finish()
87-        }
88-    }
89-}

manager/src/main/java/moe/shizuku/manager/shell/ShellTutorialActivity.kt
38-                null,
39-                null,
40-                null
41-            )?.use {
42-                while (it.moveToNext()) {
43-                    val id = it.getString(0)
44-                    val name = it.getString(1)
45-                    if (name == SH_NAME || name == DEX_NAME) {
46-                        DocumentsContract.deleteDocument(cr, DocumentsContract.buildDocumentUriUsingTree(tree, id))
47-                    }
48-                }
49-            }
50-
51-            fun writeToDocument(name: String) {
52:                DocumentsContract.createDocument(contentResolver, doc, "application/octet-stream", name)?.runCatching {
53-                    cr.openOutputStream(this)?.let { assets.open(name).copyTo(it) }
54-                }
55-            }
56-
57-            writeToDocument(SH_NAME)
58-            writeToDocument(DEX_NAME)
59-        }
60-
61-    override fun onCreate(savedInstanceState: Bundle?) {
62-        super.onCreate(savedInstanceState)
63-
64-        val binding = TerminalTutorialActivityBinding.inflate(layoutInflater)
65-        setContentView(binding.root)
66-

===== COMPOSICIÓN DEL MÓDULO EXT =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
13-import dev.dspaula.ext.features.network.NetworkTransportSelector;
14-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
15-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
16-import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
17-import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
18-import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
19-
20-/** Coordinates transport selection, ADB authentication, server launch and Binder confirmation. */
21:public final class NetworkShizukuStartOperation implements ShizukuStartOperation {
22-
23-    private static final int TCP_PROBE_TIMEOUT_MILLIS = 2_000;
24-    private static final long BINDER_TIMEOUT_MILLIS = 15_000;
25-    private static final long BINDER_POLL_INTERVAL_MILLIS = 50;
26-
27-    private final ShizukuClient shizukuClient;
28-    private final NetworkTransportSelector transportSelector;
29-    private final AdbTransportAuthenticator authenticator;
30-    private final AdbServerLauncher serverLauncher;
31-    private final String tcpHost;
32-    private final WirelessDebuggingPreparer wirelessDebuggingPreparer;
33-
34:    public NetworkShizukuStartOperation(
35-            @NonNull ShizukuClient shizukuClient,
36-            @NonNull NetworkTransportSelector transportSelector,
37-            @NonNull AdbTransportAuthenticator authenticator,
38-            @NonNull AdbServerLauncher serverLauncher,
39-            @NonNull String tcpHost) {
40-        this(shizukuClient, transportSelector, authenticator, serverLauncher,
41-                tcpHost, cancellationSignal -> { });
42-    }
43-
44:    public NetworkShizukuStartOperation(
45-            @NonNull ShizukuClient shizukuClient,
46-            @NonNull NetworkTransportSelector transportSelector,
47-            @NonNull AdbTransportAuthenticator authenticator,
48-            @NonNull AdbServerLauncher serverLauncher,
49-            @NonNull String tcpHost,
50-            @NonNull WirelessDebuggingPreparer wirelessDebuggingPreparer) {
51-        this.shizukuClient = Objects.requireNonNull(shizukuClient);
52-        this.transportSelector = Objects.requireNonNull(transportSelector);

ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
8-
9-import dev.dspaula.ext.features.network.AndroidNetworkAvailability;
10-import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
11-import dev.dspaula.ext.features.network.NetworkTransportSelector;
12-import dev.dspaula.ext.features.network.SharedPreferencesNetworkPreferences;
13-import dev.dspaula.ext.features.network.SocketTcpEndpointProbe;
14-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
15-import dev.dspaula.ext.runtime.shizuku.ShizukuClientImpl;
16:import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
17-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
18-import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
19-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
20-import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
21-import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
22-import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
23-import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
24-import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
25:import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;
26-
27-/**
28- * Creates the production runtime graph for Shizuku startup.
29- *
30- * The TCP host is deliberately explicit; this factory does not guess a
31- * loopback address, interface address or remote endpoint.
32- */
33-public final class ShizukuRuntimeFactory {
--
71-        ShizukuClient shizukuClient = new ShizukuClientImpl();
72-
73-        AdbTransportAuthenticator classicAuthenticator =
74-                new SocketAdbTransportAuthenticator(identity);
75-
76-        AdbTransportAuthenticator wirelessAuthenticator;
77-        if (identity instanceof AdbTlsIdentity) {
78-            wirelessAuthenticator =
79:                    new SocketAdbWirelessTlsTransportAuthenticator(
80-                            (AdbTlsIdentity) identity);
81-        } else {
82-            wirelessAuthenticator = (candidate, signal) -> {
83-                throw new AdbOperationException(
84-                        "WIRELESS_TLS_IDENTITY_UNAVAILABLE",
85-                        "The configured ADB identity does not expose a Wireless TLS context.",
86-                        false);
87-            };
88-        }
89-
90-        AdbTransportAuthenticator authenticator =
91-                new CompositeAdbTransportAuthenticator(
92-                        classicAuthenticator,
93-                        wirelessAuthenticator);
94-
95-        ShizukuStartOperation startOperation =
96:                new NetworkShizukuStartOperation(
97-                        shizukuClient,
98-                        transportSelector,
99-                        authenticator,
100-                        new DefaultAdbServerLauncher(applicationContext),
101-                        tcpHost.trim(),
102-                        new AndroidWirelessDebuggingPreparer(applicationContext));
103-
104-        return new ShizukuRuntime(shizukuClient, startOperation);

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
23-
24-/**
25- * Implements the ADB Wireless TLS upgrade:
26- * A_CNXN -> A_STLS -> TLS handshake -> A_CNXN over TLS.
27- *
28- * Pairing is deliberately not performed here. The persistent client certificate
29- * must already have been authorized by the device's Wireless Debugging pairing flow.
30- */
31:public final class SocketAdbWirelessTlsTransportAuthenticator
32-        implements AdbTransportAuthenticator {
33-
34-    private static final int CONNECT_TIMEOUT_MILLIS = 5_000;
35-    private static final int READ_TIMEOUT_MILLIS = 30_000;
36-
37-    @FunctionalInterface
38-    interface TlsSocketFactory {
39-        SSLSocket create(Socket socket, String host, int port) throws IOException;
40-    }
41-
42-    private final TlsSocketFactory tlsSocketFactory;
43-
44:    public SocketAdbWirelessTlsTransportAuthenticator(
45-            @NonNull AdbTlsIdentity identity) {
46-        this(createFactory(identity));
47-    }
48-
49:    SocketAdbWirelessTlsTransportAuthenticator(
50-            @NonNull TlsSocketFactory tlsSocketFactory) {
51-        this.tlsSocketFactory = Objects.requireNonNull(
52-                tlsSocketFactory, "tlsSocketFactory");
53-    }
54-
55-    private static TlsSocketFactory createFactory(AdbTlsIdentity identity) {
56-        Objects.requireNonNull(identity, "identity");
57-

ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md
198-| `TcpAuthenticationRecorderTest` | Rechazo de puertos inválidos y persistencia después de autenticación correcta |
199-
200-**Runtime — 70 pruebas**
201-
202-| Clase o componente | Cobertura relevante |
203-| --- | --- |
204-| `ShizukuRuntimeTest` | Cierre idempotente y reintento después de un fallo de cierre |
205-| `ShizukuClientImplTest` | Registro y eliminación de callbacks, cambios de Binder, permisos, recuperación y aislamiento de errores de listeners |
206:| `NetworkShizukuStartOperationTest` | Inicio TCP sin NSD, resultado estructurado sin transportes, confirmación Binder, autenticación, cierre de conexión y cancelación |
207-| `ShizukuStartOperationTest` | Propagación de la señal de cancelación y resultado de la operación |
208-| `DefaultAdbServerLauncherTest` | Comando de lanzamiento, rutas, escape de argumentos, cancelación y propiedad de la conexión |
209-| `SocketAdbTransportAuthenticatorTest` | Autenticación RSA mediante firma y envío de clave pública |
210-| `AdbIdentityTest` y `AdbPublicKeyEncoderTest` | Persistencia de identidad, protección frente a ciphertext modificado, estructura de clave ADB y validaciones |
211-| `AdbMessageTest`, `AdbPacketStreamTest` y `AdbStreamClientTest` | Codificación, límites, integridad, lectura fragmentada, handshake, identificadores y cancelación |
212-| `FeatureRegistryTest` | Registro, consulta, eliminación, concurrencia e inmutabilidad de snapshots |
213-
214-### 6.2. Resultado de ejecución

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
8-import com.google.android.material.dialog.MaterialAlertDialogBuilder
9-import com.topjohnwu.superuser.CallbackList
10-import com.topjohnwu.superuser.Shell
11-import kotlinx.coroutines.Dispatchers
12-import kotlinx.coroutines.GlobalScope
13-import kotlinx.coroutines.launch
14-import moe.shizuku.manager.AppConstants.EXTRA
15-import moe.shizuku.manager.R
16:import dev.dspaula.ext.app.ExtAppComposition
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.adb.AdbClient
19-import moe.shizuku.manager.adb.AdbKey
20-import moe.shizuku.manager.adb.AdbKeyException
21-import moe.shizuku.manager.adb.PreferenceAdbKeyStore
22-import moe.shizuku.manager.app.AppBarActivity
23-import moe.shizuku.manager.databinding.StarterActivityBinding
24-import rikka.lifecycle.Resource
--
39-            intent.getStringExtra(EXTRA_HOST),
40-            intent.getIntExtra(EXTRA_PORT, 0)
41-        )
42-    }
43-
44-    override fun onCreate(savedInstanceState: Bundle?) {
45-        super.onCreate(savedInstanceState)
46-
47:        ExtAppComposition.getInstance(this)
48-            .getAutostartController()
49-            .onManualStartRequested()
50-
51-        supportActionBar?.setDisplayHomeAsUpEnabled(true)
52-        supportActionBar?.setHomeAsUpIndicator(R.drawable.ic_close_24)
53-
54-        val binding = StarterActivityBinding.inflate(layoutInflater)
55-        setContentView(binding.root)

ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java
15-import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
16-import dev.dspaula.ext.runtime.ShizukuRuntime;
17-import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
18-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
19-import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
20-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
21-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
22-
23:public final class ExtAppComposition {
24-
25-    private static final String TCP_HOST = "127.0.0.1";
26-    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";
27-
28:    private static volatile ExtAppComposition instance;
29-
30-    private final Context applicationContext;
31-    private final AutostartExecutionGate executionGate;
32-    private final AutostartOperationProvider operationProvider;
33-    private final AutostartWorkerFactory workerFactory;
34-
35-    private ShizukuRuntime runtime;
36-    private SharedAdbIdentity adbIdentity;
37-    private AutostartController autostartController;
38-    private ShizukuClient.Listener binderListener;
39-
40:    private ExtAppComposition(Context context) {
41-        applicationContext = context.getApplicationContext();
42-        executionGate = new AutostartExecutionGate();
43-
44-        operationProvider = new AutostartOperationProvider() {
45-            @Override
46-            public ShizukuStartOperation getStartOperation() {
47-                return getOrCreateRuntime().getStartOperation();
48-            }
49-        };
50-
51-        workerFactory = new AutostartWorkerFactory(
52-                operationProvider,
53-                executionGate
54-        );
55-    }
56-
57:    public static ExtAppComposition getInstance(Context context) {
58:        ExtAppComposition current = instance;
59-        if (current == null) {
60:            synchronized (ExtAppComposition.class) {
61-                current = instance;
62-                if (current == null) {
63:                    current = new ExtAppComposition(context);
64-                    instance = current;
65-                }
66-            }
67-        }
68-        return current;
69-    }
70-
71-    /**
--
141-        if (client.isBinderAlive()) {
142-            autostartController.onBinderAvailableExternally();
143-        }
144-    }
145-
146-    public synchronized AutostartController getAutostartController() {
147-        if (autostartController == null) {
148-            throw new IllegalStateException(
149:                    "ExtAppComposition.initialize() has not been called"
150-            );
151-        }
152-        return autostartController;
153-    }
154-
155-    public synchronized ShizukuRuntime getRuntime() {
156-        return getOrCreateRuntime();
157-    }

manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
1-package moe.shizuku.manager
2:import dev.dspaula.ext.app.ExtAppComposition
3-import moe.shizuku.manager.adb.ManagerAdbIdentity
4-import androidx.work.Configuration
5-
6-import android.app.Application
7-import android.content.Context
8-import android.os.Build
9-import androidx.appcompat.app.AppCompatDelegate
10-import com.topjohnwu.superuser.Shell
--
13-import rikka.core.util.BuildUtils.atLeast30
14-import rikka.material.app.LocaleDelegate
15-
16-lateinit var application: ShizukuApplication
17-
18-class ShizukuApplication : Application(), Configuration.Provider {
19-
20-    override val workManagerConfiguration: Configuration
21:        get() = ExtAppComposition.createWorkManagerConfiguration(this)
22-
23-
24-    companion object {
25-
26-        init {
27-            logd("ShizukuApplication", "init")
28-
29-            Shell.setDefaultBuilder(Shell.Builder.create().setFlags(Shell.FLAG_REDIRECT_STDERR))
--
41-        LocaleDelegate.defaultLocale = ShizukuSettings.getLocale()
42-        AppCompatDelegate.setDefaultNightMode(ShizukuSettings.getNightMode())
43-    }
44-
45-    override fun onCreate() {
46-        super.onCreate()
47-        application = this
48-        init(this)
49:        ExtAppComposition.getInstance(this).initialize(ManagerAdbIdentity.key)
50-    }
51-
52-}

ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java
10-    interface BootHandler {
11-        void onBootCompleted(Context context, boolean userUnlocked);
12-    }
13-
14-    private final BootHandler bootHandler;
15-
16-    public AutostartBootReceiver() {
17-        this((context, userUnlocked) ->
18:                ExtAppComposition.getInstance(context)
19-                        .getAutostartController()
20-                        .onBootCompleted(userUnlocked));
21-    }
22-
23-    AutostartBootReceiver(BootHandler bootHandler) {
24-        this.bootHandler = java.util.Objects.requireNonNull(bootHandler);
25-    }
26-

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
29-import moe.shizuku.manager.utils.AppIconCache
30-import rikka.core.ktx.unsafeLazy
31-import rikka.lifecycle.Status
32-import rikka.lifecycle.viewModels
33-import rikka.recyclerview.addEdgeSpacing
34-import rikka.recyclerview.addItemSpacing
35-import rikka.recyclerview.fixEdgeEffect
36-import rikka.shizuku.Shizuku
37:import dev.dspaula.ext.app.ExtAppComposition
38-import dev.dspaula.ext.core.start.StartResult
39-
40-abstract class HomeActivity : AppBarActivity() {
41-
42:    private var networkStartInProgress = false
43:    private var networkStartCancellation: CancellationSignal? = null
44:    private var networkStartDialog: androidx.appcompat.app.AlertDialog? = null
45-
46-    private val binderReceivedListener = Shizuku.OnBinderReceivedListener {
47-        checkServerStatus()
48-        appsModel.load()
49-        invalidateOptionsMenu()
50-    }
51-
52-    private val binderDeadListener = Shizuku.OnBinderDeadListener {
--
113-        invalidateOptionsMenu()
114-    }
115-
116-    private fun checkServerStatus() {
117-        homeModel.reload()
118-    }
119-
120-    override fun onDestroy() {
121:        networkStartCancellation?.cancel()
122:        networkStartDialog?.dismiss()
123:        networkStartCancellation = null
124:        networkStartDialog = null
125-        pairingPreferences.unregisterOnSharedPreferenceChangeListener(pairingPreferenceListener)
126-        super.onDestroy()
127-        Shizuku.removeBinderReceivedListener(binderReceivedListener)
128-        Shizuku.removeBinderDeadListener(binderDeadListener)
129-    }
130-
131-    private fun startNetworkExperimental() {
132:        if (networkStartInProgress) return
133-
134:        networkStartInProgress = true
135-        val signal = CancellationSignal()
136:        networkStartCancellation = signal
137-
138-        try {
139:            val composition = ExtAppComposition.getInstance(this)
140-
141-            // Una solicitud manual elimina la supresión por parada manual
142-            // y cancela cualquier trabajo automático pendiente.
143-            composition.getAutostartController().onManualStartRequested()
144-
145-            val operation = composition.getRuntime().getStartOperation()
146-            val dialog = MaterialAlertDialogBuilder(this)
147-                .setTitle(R.string.experimental_network_start_title)
148-                .setMessage(R.string.experimental_network_start_progress)
149-                .setNegativeButton(android.R.string.cancel) { _, _ ->
150-                    signal.cancel()
151-                }
152-                .create()
153-
154:            networkStartDialog = dialog
155-            dialog.setOnCancelListener { signal.cancel() }
156-            dialog.show()
157-
158-            val job = lifecycleScope.launch {
159-                try {
160-                    val result = withContext(Dispatchers.IO) {
161-                        operation.execute(signal)
162-                    }
--
176-                                    e.message ?: e.javaClass.simpleName
177-                                )
178-                            )
179-                            .setPositiveButton(android.R.string.ok, null)
180-                            .show()
181-                    }
182-                } finally {
183-                    dialog.dismiss()
184:                    if (networkStartDialog === dialog) {
185:                        networkStartDialog = null
186-                    }
187:                    if (networkStartCancellation === signal) {
188:                        networkStartCancellation = null
189-                    }
190:                    networkStartInProgress = false
191-                }
192-            }
193-
194-            // Una cancelación del lifecycle también interrumpe el socket
195-            // y las esperas de la operación de inicio.
196-            job.invokeOnCompletion { cause ->
197-                if (cause is CancellationException) {
198-                    signal.cancel()
199-                }
200-            }
201-        } catch (e: Throwable) {
202:            networkStartInProgress = false
203:            networkStartCancellation = null
204:            networkStartDialog?.dismiss()
205:            networkStartDialog = null
206-
207-            MaterialAlertDialogBuilder(this)
208-                .setTitle(R.string.experimental_network_start_title)
209-                .setMessage(
210-                    getString(
211-                        R.string.experimental_network_start_unexpected_error,
212-                        e.message ?: e.javaClass.simpleName
213-                    )

manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
1-package moe.shizuku.manager.home
2-
3-import android.content.Context
4-import android.util.Log
5-import com.google.android.material.dialog.MaterialAlertDialogBuilder
6:import dev.dspaula.ext.app.ExtAppComposition
7-import moe.shizuku.manager.R
8-import moe.shizuku.manager.adb.AdbPairingState
9-import rikka.shizuku.Shizuku
10-
11-/**
12- * Shared manual-stop flow for the home card and the options menu.
13- */
14-object ShizukuStopAction {
--
23-            .setPositiveButton(android.R.string.ok) { _, _ ->
24-                stop(context)
25-            }
26-            .setNegativeButton(android.R.string.cancel, null)
27-            .show()
28-    }
29-
30-    private fun stop(context: Context) {
31:        val controller = ExtAppComposition.getInstance(context).getAutostartController()
32-
33-        try {
34-            // Persist suppression before asking the running server to exit.
35-            controller.onManualStop(System.currentTimeMillis())
36-        } catch (e: Throwable) {
37-            Log.e(TAG, "Could not record the manual-stop request", e)
38-            return
39-        }

manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt
9-import android.util.TypedValue
10-import android.view.LayoutInflater
11-import android.view.ViewGroup
12-import android.widget.FrameLayout
13-import androidx.appcompat.app.AppCompatDelegate
14-import androidx.preference.*
15-import androidx.recyclerview.widget.RecyclerView
16-import moe.shizuku.manager.R
17:import dev.dspaula.ext.app.ExtAppComposition
18-import moe.shizuku.manager.ShizukuSettings
19-import moe.shizuku.manager.app.ThemeHelper
20-import moe.shizuku.manager.app.ThemeHelper.KEY_BLACK_NIGHT_THEME
21-import moe.shizuku.manager.app.ThemeHelper.KEY_USE_SYSTEM_COLOR
22-import moe.shizuku.manager.ktx.toHtml
23-import moe.shizuku.manager.utils.CustomTabsHelper
24-import rikka.core.util.ResourceUtils
25-import rikka.material.app.LocaleDelegate
--
54-        nightModePreference = findPreference(KEY_NIGHT_MODE)!!
55-        blackNightThemePreference = findPreference(KEY_BLACK_NIGHT_THEME)!!
56-        startOnBootPreference = findPreference("autostart_enabled")!!
57-        startupPreference = findPreference("startup")!!
58-        translationPreference = findPreference("translation")!!
59-        translationContributorsPreference = findPreference("translation_contributors")!!
60-        useSystemColorPreference = findPreference(KEY_USE_SYSTEM_COLOR)!!
61-
62:        val autostartController = ExtAppComposition.getInstance(context).getAutostartController()
63-        val userManager = context.getSystemService(UserManager::class.java)
64-
65-        startOnBootPreference.isChecked = autostartController.isAutostartEnabled()
66-        startOnBootPreference.onPreferenceChangeListener =
67-            Preference.OnPreferenceChangeListener { _: Preference?, newValue: Any ->
68-                if (newValue is Boolean) {
69-                    autostartController.setAutostartEnabled(newValue, userManager.isUserUnlocked)
70-                    true

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
30-import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
31-import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
32-import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
33-
34-import static org.junit.Assert.*;
35-
36-@RunWith(RobolectricTestRunner.class)
37-@Config(sdk = 35)
38:public class NetworkShizukuStartOperationTest {
39-
40-    @Test
41-    public void tcpStartsShizukuWhenNsdIsUnavailable() {
42-        FakeClient client = new FakeClient();
43-        FakeConnection connection = new FakeConnection();
44-        FakeLauncher launcher = new FakeLauncher(client);
45-
46-        int[] persistedPort = {0};
--
78-                },
79-                (host, port, timeout, signal) -> {
80-                    assertEquals("127.0.0.1", host);
81-                    assertEquals(37123, port);
82-                    return true;
83-                },
84-                unavailableNsd);
85-
86:        NetworkShizukuStartOperation operation =
87:                new NetworkShizukuStartOperation(
88-                        client,
89-                        selector,
90-                        (candidate, signal) -> {
91-                            authenticationCount[0]++;
92-                            assertEquals(
93-                                    NetworkTransportSelector.Transport.TCP_CLASSIC,
94-                                    candidate.getTransport());
95-                            assertEquals("127.0.0.1", candidate.getHost());
--
140-                    }
141-                },
142-                (host, port, timeout, signal) -> {
143-                    fail("TCP probe must not run when TCP mode is disabled");
144-                    return false;
145-                },
146-                unavailableNsd);
147-
148:        NetworkShizukuStartOperation operation =
149:                new NetworkShizukuStartOperation(
150-                        client,
151-                        selector,
152-                        (candidate, signal) -> {
153-                            fail("Authentication must not run without candidates");
154-                            return new FakeConnection();
155-                        },
156-                        launcher,
157-                        "127.0.0.1");
--
183-    }
184-
185-    @Test
186-    public void launchesAndConfirmsBinderThenClosesConnection() {
187-        FakeClient client = new FakeClient();
188-        FakeConnection connection = new FakeConnection();
189-        FakeLauncher launcher = new FakeLauncher(client);
190-
191:        NetworkShizukuStartOperation operation = createOperation(
192-                client,
193-                (candidate, signal) -> connection,
194-                launcher);
195-
196-        StartResult result = operation.execute(new CancellationSignal());
197-
198-        assertEquals(StartResult.Status.STARTED, result.getStatus());
199-        assertEquals(1, launcher.launchCount);
--
206-    @Test
207-    public void alreadyRunningDoesNotAuthenticateOrLaunch() {
208-        FakeClient client = new FakeClient();
209-        client.binderAlive = true;
210-
211-        FakeConnection connection = new FakeConnection();
212-        FakeLauncher launcher = new FakeLauncher(client);
213-
214:        NetworkShizukuStartOperation operation = createOperation(
215-                client,
216-                (candidate, signal) -> {
217-                    fail("Authentication must not run when Binder is alive");
218-                    return connection;
219-                },
220-                launcher);
221-
222-        StartResult result = operation.execute(new CancellationSignal());
--
226-        assertEquals(0, connection.closeCount);
227-    }
228-
229-    @Test
230-    public void authenticationFailureDoesNotLaunchOrPersistSuccessfulConnection() {
231-        FakeClient client = new FakeClient();
232-        FakeLauncher launcher = new FakeLauncher(client);
233-
234:        NetworkShizukuStartOperation operation = createOperation(
235-                client,
236-                (candidate, signal) -> {
237-                    throw new AdbOperationException(
238-                            "ADB_AUTH_FAILED", "Authentication rejected", true);
239-                },
240-                launcher);
241-
242-        StartResult result = operation.execute(new CancellationSignal());
--
248-
249-    @Test
250-    public void cancelledOperationDoesNotStartClientOrAuthenticate() {
251-        FakeClient client = new FakeClient();
252-        FakeLauncher launcher = new FakeLauncher(client);
253-        CancellationSignal cancellation = new CancellationSignal();
254-        cancellation.cancel();
255-
256:        NetworkShizukuStartOperation operation = createOperation(
257-                client,
258-                (candidate, signal) -> {
259-                    fail("Authentication must not run after cancellation");
260-                    return new FakeConnection();
261-                },
262-                launcher);
263-
264-        StartResult result = operation.execute(cancellation);
--
274-        FakeConnection connection = new FakeConnection();
275-
276-        AdbServerLauncher failingLauncher = (authenticated, signal) -> {
277-            assertSame(connection, authenticated);
278-            throw new AdbOperationException(
279-                    "ADB_SERVER_LAUNCH_FAILED", "Shell launch failed", true);
280-        };
281-
282:        NetworkShizukuStartOperation operation = createOperation(
283-                client,
284-                (candidate, signal) -> connection,
285-                failingLauncher);
286-
287-        StartResult result = operation.execute(new CancellationSignal());
288-
289-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
290-        assertEquals("ADB_SERVER_LAUNCH_FAILED", result.getError().getCode());
--
305-        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
306-                Collections.singletonList(
307-                        new AdbMdnsDiscovery.Endpoint("192.168.1.20", 37123)),
308-                () -> discoveryCount[0]++);
309-
310-        NetworkTransportSelector selector = createSelector(
311-                true, true, (host, port, timeout, signal) -> true, mdns);
312-
313:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
314-                client, selector,
315-                (candidate, signal) -> {
316-                    assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
317-                            candidate.getTransport());
318-                    return connection;
319-                },
320-                launcher, "127.0.0.1",
321-                signal -> prepareCount[0]++);
--
339-        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
340-                Collections.singletonList(
341-                        new AdbMdnsDiscovery.Endpoint("192.168.1.30", 45678)),
342-                () -> events.add("mdns"));
343-
344-        NetworkTransportSelector selector = createSelector(
345-                true, true, (host, port, timeout, signal) -> true, mdns);
346-
347:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
348-                client, selector,
349-                (candidate, signal) -> {
350-                    if (candidate.getTransport()
351-                            == NetworkTransportSelector.Transport.TCP_CLASSIC) {
352-                        events.add("tcp-auth");
353-                        throw new AdbOperationException(
354-                                "ADB_AUTH_FAILED", "TCP authentication rejected", true);
355-                    }
--
387-                false, false,
388-                (host, port, timeout, signal) -> {
389-                    fail("TCP probe must not run when TCP mode is disabled");
390-                    return false;
391-                },
392-                mdnsWithEndpoints(Collections.emptyList(),
393-                        () -> discoveryCount[0]++));
394-
395:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
396-                client, selector,
397-                (candidate, signal) -> {
398-                    fail("No candidate should be authenticated");
399-                    return new FakeConnection();
400-                },
401-                launcher, "127.0.0.1",
402-                signal -> prepareCount[0]++);
403-
--
421-        NetworkTransportSelector selector = createSelector(
422-                false, true,
423-                (host, port, timeout, signal) -> false,
424-                mdnsWithEndpoints(
425-                        Collections.singletonList(
426-                                new AdbMdnsDiscovery.Endpoint("192.168.1.40", 45679)),
427-                        () -> { }));
428-
429:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
430-                client, selector,
431-                (candidate, signal) -> {
432-                    authenticationCount[0]++;
433-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
434-                            candidate.getTransport());
435-                    return connection;
436-                },
437-                launcher, "127.0.0.1",
--
456-        NetworkTransportSelector selector = createSelector(
457-                false, true,
458-                (host, port, timeout, signal) -> false,
459-                mdnsWithEndpoints(
460-                        Collections.singletonList(
461-                                new AdbMdnsDiscovery.Endpoint("192.168.1.50", 45680)),
462-                        () -> discoveryCount[0]++));
463-
464:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
465-                client, selector,
466-                (candidate, signal) -> {
467-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
468-                            candidate.getTransport());
469-                    return connection;
470-                },
471-                launcher, "127.0.0.1",
472-                signal -> {
--
523-            @Override
524-            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
525-                onConnectionDiscovery.run();
526-                return endpoints;
527-            }
528-        };
529-    }
530-
531:    private static NetworkShizukuStartOperation createOperation(
532-            FakeClient client,
533-            AdbTransportAuthenticator authenticator,
534-            AdbServerLauncher launcher) {
535-
536-        NetworkPreferences preferences = new NetworkPreferences() {
537-            @Override public boolean isTcpModeEnabled() { return true; }
538-            @Override public void setTcpModeEnabled(boolean enabled) { }
539-            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
--
559-            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
560-                return Collections.emptyList();
561-            }
562-        };
563-
564-        NetworkTransportSelector selector = new NetworkTransportSelector(
565-                preferences, availability, probe, mdns);
566-
567:        return new NetworkShizukuStartOperation(
568-                client, selector, authenticator, launcher, "127.0.0.1");
569-    }
570-
571-    private static final class FakeClient implements ShizukuClient {
572-        boolean started;
573-        boolean binderAlive;
574-        private ShizukuClient.Listener listener;
575-

===== ESTADO Y CONTRATO DE LA TARJETA =====
package moe.shizuku.manager.home

import moe.shizuku.manager.adb.AdbPairingState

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
                if (AdbPairingState.isPaired()) {
                    v.context.startActivity(Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS))
                    AdbPairingState.setPaired(false)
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
            if (state.paired) R.string.adb_unpair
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
package moe.shizuku.manager.home

import android.os.Build
import moe.shizuku.manager.adb.AdbPairingState
import moe.shizuku.manager.management.AppsViewModel
import moe.shizuku.manager.utils.EnvironmentUtils
import moe.shizuku.manager.utils.UserHandleCompat
import rikka.recyclerview.IdBasedRecyclerViewAdapter
import rikka.recyclerview.IndexCreatorPool
import rikka.lifecycle.Status
import rikka.shizuku.Shizuku

class HomeAdapter(private val homeModel: HomeViewModel, private val appsModel: AppsViewModel) :
    IdBasedRecyclerViewAdapter(ArrayList()) {

    init {
        updateData()
        setHasStableIds(true)
    }

    companion object {

        private const val ID_STATUS = 0L
        private const val ID_APPS = 1L
        private const val ID_TERMINAL = 2L
        private const val ID_START_ROOT = 3L
        private const val ID_START_WADB = 4L
        private const val ID_START_ADB = 5L
        private const val ID_LEARN_MORE = 6L
        private const val ID_ADB_PERMISSION_LIMITED = 7L
    }

    override fun onCreateCreatorPool(): IndexCreatorPool {
        return IndexCreatorPool()
    }

    fun updateData() {
        val result = homeModel.serviceStatus.value
        val status = if (result?.status == Status.SUCCESS) result.data else null

        clear()
        if (status == null) {
            notifyDataSetChanged()
            return
        }

        val grantedCount = appsModel.grantedCount.value?.data ?: 0
        val adbPermission = status.permission
        val running = status.isRunning
        val isPrimaryUser = UserHandleCompat.myUserId() == 0

        addItem(ServerStatusViewHolder.CREATOR, status, ID_STATUS)

        if (adbPermission) {
            addItem(ManageAppsViewHolder.CREATOR, status to grantedCount, ID_APPS)
            addItem(TerminalViewHolder.CREATOR, status, ID_TERMINAL)
        }

        if (running && !adbPermission) {
            addItem(AdbPermissionLimitedViewHolder.CREATOR, status, ID_ADB_PERMISSION_LIMITED)
        }

        if (isPrimaryUser) {
            val wirelessAdbAvailable =
                Build.VERSION.SDK_INT >= Build.VERSION_CODES.R ||
                    EnvironmentUtils.getAdbTcpPort() > 0

            // Keep this card visible while running so its main button can stop Shizuku.
            if (running || wirelessAdbAvailable) {
                addItem(
                    StartWirelessAdbViewHolder.CREATOR,
                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
                    ID_START_WADB
                )
            }

            if (!running) {
                val root = EnvironmentUtils.isRooted()

                if (root) {
                    addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
                }

                addItem(StartAdbViewHolder.CREATOR, null, ID_START_ADB)

                if (!root) {
                    addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
                }
            }
        }

        addItem(LearnMoreViewHolder.CREATOR, null, ID_LEARN_MORE)
        notifyDataSetChanged()
    }
}
    ~/An/Shizuku_Molules    ext-experimental !23 ?11     
