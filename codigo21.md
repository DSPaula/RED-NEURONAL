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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java ==========
package dev.dspaula.ext.runtime;

import android.content.Context;

import androidx.annotation.NonNull;

import java.util.Objects;

import dev.dspaula.ext.features.network.AndroidNetworkAvailability;
import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.features.network.SharedPreferencesNetworkPreferences;
import dev.dspaula.ext.features.network.SocketTcpEndpointProbe;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuClientImpl;
import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;

/**
 * Creates the production runtime graph for Shizuku startup.
 *
 * The TCP host is deliberately explicit; this factory does not guess a
 * loopback address, interface address or remote endpoint.
 */
public final class ShizukuRuntimeFactory {

    private static final String NETWORK_PREFERENCES =
            SharedPreferencesNetworkPreferences.PREFERENCES_NAME;

    private ShizukuRuntimeFactory() {
        throw new AssertionError("No instances");
    }

    @NonNull
    public static ShizukuRuntime create(
            @NonNull Context context,
            @NonNull String tcpHost,
            @NonNull dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity identity) {

        Objects.requireNonNull(context, "context");
        Objects.requireNonNull(tcpHost, "tcpHost");
        Objects.requireNonNull(identity, "identity");

        if (tcpHost.trim().isEmpty()) {
            throw new IllegalArgumentException("tcpHost must not be empty");
        }

        Context applicationContext = context.getApplicationContext();
        if (applicationContext == null) {
            applicationContext = context;
        }

        NetworkTransportSelector transportSelector =
                    new NetworkTransportSelector(
                            new SharedPreferencesNetworkPreferences(
                                    applicationContext.getSharedPreferences(
                                            NETWORK_PREFERENCES,
                                            Context.MODE_PRIVATE)),
                            new AndroidNetworkAvailability(applicationContext),
                            new SocketTcpEndpointProbe(),
                            new AndroidNsdMdnsDiscovery(applicationContext));

        ShizukuClient shizukuClient = new ShizukuClientImpl();

        AdbTransportAuthenticator classicAuthenticator =
                new SocketAdbTransportAuthenticator(identity);

        AdbTransportAuthenticator wirelessAuthenticator;
        if (identity instanceof AdbTlsIdentity) {
            wirelessAuthenticator =
                    new SocketAdbWirelessTlsTransportAuthenticator(
                            (AdbTlsIdentity) identity);
        } else {
            wirelessAuthenticator = (candidate, signal) -> {
                throw new AdbOperationException(
                        "WIRELESS_TLS_IDENTITY_UNAVAILABLE",
                        "The configured ADB identity does not expose a Wireless TLS context.",
                        false);
            };
        }

        AdbTransportAuthenticator authenticator =
                new CompositeAdbTransportAuthenticator(
                        classicAuthenticator,
                        wirelessAuthenticator);

        ShizukuStartOperation startOperation =
                new NetworkShizukuStartOperation(
                        shizukuClient,
                        transportSelector,
                        authenticator,
                        new DefaultAdbServerLauncher(applicationContext),
                        tcpHost.trim(),
                        new AndroidWirelessDebuggingPreparer(applicationContext));

        return new ShizukuRuntime(shizukuClient, startOperation);
    }
}

========== ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java ==========
package dev.dspaula.ext.app;

import android.content.Context;
import android.content.SharedPreferences;

import androidx.annotation.NonNull;
import androidx.work.Configuration;

import dev.dspaula.ext.features.autostart.AutostartController;
import dev.dspaula.ext.features.autostart.AutostartExecutionGate;
import dev.dspaula.ext.features.autostart.AutostartOperationProvider;
import dev.dspaula.ext.features.autostart.AutostartWorker;
import dev.dspaula.ext.features.autostart.AutostartWorkerFactory;
import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
import dev.dspaula.ext.runtime.ShizukuRuntime;
import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuState;

public final class ExtAppComposition {

    private static final String TCP_HOST = "127.0.0.1";
    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";

    private static volatile ExtAppComposition instance;

    private final Context applicationContext;
    private final AutostartExecutionGate executionGate;
    private final AutostartOperationProvider operationProvider;
    private final AutostartWorkerFactory workerFactory;

    private ShizukuRuntime runtime;
    private SharedAdbIdentity adbIdentity;
    private AutostartController autostartController;
    private ShizukuClient.Listener binderListener;

    private ExtAppComposition(Context context) {
        applicationContext = context.getApplicationContext();
        executionGate = new AutostartExecutionGate();

        operationProvider = new AutostartOperationProvider() {
            @Override
            public ShizukuStartOperation getStartOperation() {
                return getOrCreateRuntime().getStartOperation();
            }
        };

        workerFactory = new AutostartWorkerFactory(
                operationProvider,
                executionGate
        );
    }

    public static ExtAppComposition getInstance(Context context) {
        ExtAppComposition current = instance;
        if (current == null) {
            synchronized (ExtAppComposition.class) {
                current = instance;
                if (current == null) {
                    current = new ExtAppComposition(context);
                    instance = current;
                }
            }
        }
        return current;
    }

    /**
     * Called by Application.getWorkManagerConfiguration().
     * Deliberately does not initialize the runtime or scheduler.
     */
    public static Configuration createWorkManagerConfiguration(Context context) {
        return new Configuration.Builder()
                .setWorkerFactory(getInstance(context).workerFactory)
                .build();
    }

    /**
     * Must be called from Application.onCreate(), after application settings
     * and the shared ADB identity have been initialized, before WorkManager
     * is first requested.
     */
    public synchronized void initialize(@NonNull SharedAdbIdentity identity) {
        if (adbIdentity == null) {
            adbIdentity = java.util.Objects.requireNonNull(identity, "identity");
        } else if (adbIdentity != identity) {
            throw new IllegalStateException("A different ADB identity was already supplied");
        }
        if (autostartController != null) {
            return;
        }

        ShizukuRuntime sharedRuntime = getOrCreateRuntime();

        SharedPreferences preferences = applicationContext.getSharedPreferences(
                AUTOSTART_PREFERENCES,
                Context.MODE_PRIVATE
        );

        SharedPreferencesAutostartPreferences autostartPreferences =
                new SharedPreferencesAutostartPreferences(preferences);

        WorkManagerAutostartScheduler scheduler =
                new WorkManagerAutostartScheduler(
                        applicationContext,
                        AutostartWorker.class
                );

        AutostartController controller = new AutostartController(
                autostartPreferences,
                scheduler,
                executionGate,
                new AndroidAutostartComponentController(applicationContext)
        );

        controller.reconcileComponentState();

        ShizukuClient.Listener listener = new ShizukuClient.Listener() {
            @Override
            public void onStateChanged(ShizukuState state) {
                if (sharedRuntime.getShizukuClient().isBinderAlive()) {
                    controller.onBinderAvailableExternally();
                } else {
                    executionGate.clearExternalBinderAvailable();
                }
            }

            @Override
            public void onPermissionResult(int requestCode, int grantResult) {
                // Permission state is consumed by ShizukuClient.
            }
        };

        ShizukuClient client = sharedRuntime.getShizukuClient();
        try {
            client.addListener(listener);
            client.start();

            // addListener() does not emit the current state.
            if (client.isBinderAlive()) {
                controller.onBinderAvailableExternally();
            }
        } catch (RuntimeException failure) {
            try {
                client.removeListener(listener);
            } catch (RuntimeException cleanupFailure) {
                if (cleanupFailure != failure) {
                    failure.addSuppressed(cleanupFailure);
                }
            }
            throw failure;
        }

        // Publish the initialized state only after startup succeeds.
        binderListener = listener;
        autostartController = controller;
    }

    public synchronized AutostartController getAutostartController() {
        if (autostartController == null) {
            throw new IllegalStateException(
                    "ExtAppComposition.initialize() has not been called"
            );
        }
        return autostartController;
    }

    public synchronized ShizukuRuntime getRuntime() {
        return getOrCreateRuntime();
    }

    private synchronized ShizukuRuntime getOrCreateRuntime() {
        if (runtime == null) {
            if (adbIdentity == null) {
                throw new IllegalStateException("ADB identity has not been supplied");
            }
            runtime = ShizukuRuntimeFactory.create(
                    applicationContext,
                    TCP_HOST,
                    adbIdentity
            );
        }
        return runtime;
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

========== manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt ==========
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

        // Refresh the authorization counter after returning from application management.
        if (Shizuku.pingBinder()) {
            appsModel.load(onlyCount = true)
        }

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

========== manager/src/main/AndroidManifest.xml ==========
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


        <service
            android:name=".adb.AdbPairingAccessibilityService"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
            android:exported="true">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/adb_pairing_accessibility" />
        </service>
</application>

</manifest>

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

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java ==========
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

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java ==========
package dev.dspaula.ext.runtime.start.adb;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertTrue;

import android.os.CancellationSignal;

import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

import java.net.ServerSocket;
import java.net.Socket;
import java.lang.reflect.Constructor;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.Signature;
import java.security.interfaces.RSAPublicKey;
import java.security.spec.RSAKeyGenParameterSpec;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class SocketAdbTransportAuthenticatorTest {

    @Test
    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
        TestIdentity identity = newIdentity();
        byte[] token = "adb-token-signature-path".getBytes("UTF-8");

        try (ServerSocket server = new ServerSocket(0)) {
            Thread peer = new Thread(() -> {
                try (Socket socket = server.accept()) {
                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

                    AdbMessage hello = reader.read();
                    assertEquals(AdbProtocol.A_CNXN, hello.getCommand());
                    assertEquals(AdbProtocol.A_VERSION, hello.getArg0());

                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage auth = reader.read();
                    assertEquals(AdbProtocol.A_AUTH, auth.getCommand());
                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, auth.getArg0());

                    Signature verifier = Signature.getInstance("SHA1withRSA");
                    verifier.initVerify(identity.getPublicKey());
                    verifier.update(token);
                    assertTrue(verifier.verify(auth.getData()));

                    writer.write(connectionMessage());
                } catch (Exception exception) {
                    throw new AssertionError(exception);
                }
            });
            peer.start();

            AuthenticatedAdbConnection connection = authenticator(identity)
                    .authenticate(candidate(server.getLocalPort()),
                            new CancellationSignal());

            assertNotNull(connection);
            assertEquals(AdbProtocol.A_MAXDATA, connection.getMaxData());
            assertNotNull(connection.getInputStream());
            assertNotNull(connection.getOutputStream());
            connection.close();
            peer.join(5_000);
            assertTrue(!peer.isAlive());
        }
    }

    @Test
    public void sendsPublicKeyAfterSignatureIsNotAccepted() throws Exception {
        TestIdentity identity = newIdentity();
        byte[] token = "adb-token-public-key-path".getBytes("UTF-8");
        byte[] expectedPublicKey = identity.publicKeyForAuthentication();

        try (ServerSocket server = new ServerSocket(0)) {
            Thread peer = new Thread(() -> {
                try (Socket socket = server.accept()) {
                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

                    assertEquals(AdbProtocol.A_CNXN, reader.read().getCommand());
                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage signature = reader.read();
                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, signature.getArg0());

                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage publicKey = reader.read();
                    assertEquals(AdbProtocol.A_AUTH, publicKey.getCommand());
                    assertEquals(AdbProtocol.ADB_AUTH_RSAPUBLICKEY, publicKey.getArg0());
                    assertArrayEquals(expectedPublicKey, publicKey.getData());

                    writer.write(connectionMessage());
                } catch (Exception exception) {
                    throw new AssertionError(exception);
                }
            });
            peer.start();

            AuthenticatedAdbConnection connection = authenticator(identity)
                    .authenticate(candidate(server.getLocalPort()),
                            new CancellationSignal());

            assertNotNull(connection);
            connection.close();
            peer.join(5_000);
            assertTrue(!peer.isAlive());
        }
    }

    private static AdbMessage connectionMessage() {
        return new AdbMessage(
                AdbProtocol.A_CNXN,
                AdbProtocol.A_VERSION,
                AdbProtocol.A_MAXDATA,
                "device::");
    }

    private static SocketAdbTransportAuthenticator authenticator(
            SharedAdbIdentity identity) {
        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
    }

    private static NetworkTransportSelector.Candidate candidate(int port)
            throws Exception {
        Constructor<NetworkTransportSelector.Candidate> constructor =
                NetworkTransportSelector.Candidate.class.getDeclaredConstructor(
                        NetworkTransportSelector.Transport.class,
                        String.class,
                        int.class);
        constructor.setAccessible(true);
        return constructor.newInstance(
                NetworkTransportSelector.Transport.TCP_CLASSIC,
                "127.0.0.1",
                port);
    }

    private static TestIdentity newIdentity() throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(new RSAKeyGenParameterSpec(
                2048,
                RSAKeyGenParameterSpec.F4));
        return new TestIdentity(generator.generateKeyPair());
    }

    private static final class TestIdentity implements SharedAdbIdentity {
        private final KeyPair keyPair;

        private TestIdentity(KeyPair keyPair) {
            this.keyPair = keyPair;
        }

        @Override
        public byte[] signToken(byte[] token) throws java.security.GeneralSecurityException {
            Signature signer = Signature.getInstance("SHA1withRSA");
            signer.initSign(keyPair.getPrivate());
            signer.update(token);
            return signer.sign();
        }

        @Override
        public byte[] publicKeyForAuthentication() {
            return AdbPublicKeyEncoder.encode(
                    (RSAPublicKey) keyPair.getPublic(),
                    "runtime-test");
        }

        private RSAPublicKey getPublicKey() {
            return (RSAPublicKey) keyPair.getPublic();
        }
    }
}
zsh: command not found: mapfile

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java ==========
package dev.dspaula.ext.runtime.start;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

import dev.dspaula.ext.core.start.StartResult;

/**
 * Shared contract for executing a complete Shizuku server start operation.
 *
 * <p>The operation checks the current Binder state, evaluates compatibility
 * and transport requirements, establishes an authenticated ADB connection,
 * performs Wireless pairing when necessary, launches the server and confirms
 * that its Binder becomes available.</p>
 *
 * <p>This is the common execution primitive for features that need to request
 * a server start, including Autostart, Watchdog recovery and Automation.
 * Those features retain ownership of their own triggers, policies,
 * scheduling, limits and user preferences. They must invoke this operation
 * rather than implement competing server-launch sequences.</p>
 *
 * <p>Network configuration and transport policy are consumed by the start
 * implementation but are not owned or changed by this operation. When TCP
 * mode is enabled, the last successfully authenticated TCP port may be tried
 * after checking that its listener is still available and authenticating the
 * connection again. A remembered port must never enable TCP or create a
 * listener. If TCP is disabled, unavailable or authentication fails, the
 * implementation proceeds to Wireless discovery.</p>
 *
 * <p>Wireless connections reuse the persisted shared RSA identity. Pairing
 * is performed only when that identity is absent, unusable or rejected.
 * The runtime obtains the pairing code through PairingCodeProvider; the
 * application may provide automatic AccessibilityService capture or manual
 * entry as a fallback. Runtime must not depend directly on the service or UI,
 * open the system pairing screen, or grant accessibility permission.</p>
 *
 * <p>The operation does not own Autostart, Network, Watchdog or Automation
 * policies, and does not perform update checks, downloads or installation.
 * Compatibility checks required to execute a start belong to this operation;
 * device-specific feature policy remains with the Compatibility feature.</p>
 *
 * <p>Implementations must use bounded timeouts and observe cancellation
 * throughout the sequence. A temporarily unavailable pairing-code provider
 * or pairing-code timeout must produce RETRYABLE_FAILURE with an appropriate
 * OperationError, such as PAIRING_CODE_UNAVAILABLE. Explicit cancellation
 * must return CANCELLED. A pending pairing interaction is not by itself a
 * permanent failure.</p>
 *
 * <p>When using the shared ShizukuClient, implementations must register
 * their state listener, re-check the current state after registration to
 * avoid missing a Binder event, and remove the listener when the operation
 * ends. They must not close the shared client.</p>
 *
 * <p>The operation executes synchronously on the calling worker thread.
 * It must not perform unbounded waits or return a null result.</p>
 */
public interface ShizukuStartOperation {

    /**
     * Executes the complete start operation.
     *
     * @param cancellationSignal non-null signal used to request cancellation
     * @return non-null outcome of the operation
     */
    @NonNull
    StartResult execute(@NonNull CancellationSignal cancellationSignal);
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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java ==========
package dev.dspaula.ext.runtime.start.adb;

/**
 * Describes an ADB authentication or server-launch failure.
 */
public final class AdbOperationException extends Exception {

    private final String code;
    private final boolean retryable;

    public AdbOperationException(
            String code,
            String message,
            boolean retryable) {
        super(message);
        if (code == null || code.trim().isEmpty()) {
            throw new IllegalArgumentException("code must not be empty");
        }
        if (message == null || message.trim().isEmpty()) {
            throw new IllegalArgumentException("message must not be empty");
        }
        this.code = code.trim();
        this.retryable = retryable;
    }

    public AdbOperationException(
            String code,
            String message,
            boolean retryable,
            Throwable cause) {
        super(message, cause);
        if (code == null || code.trim().isEmpty()) {
            throw new IllegalArgumentException("code must not be empty");
        }
        if (message == null || message.trim().isEmpty()) {
            throw new IllegalArgumentException("message must not be empty");
        }
        this.code = code.trim();
        this.retryable = retryable;
    }

    public String getCode() {
        return code;
    }

    public boolean isRetryable() {
        return retryable;
    }
}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java ==========
package dev.dspaula.ext.runtime.start.adb;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

import dev.dspaula.ext.features.network.NetworkTransportSelector;

/**
 * Authenticates an ADB transport candidate.
 *
 * <p>Implementations must complete the actual ADB authentication handshake.
 * Endpoint reachability alone must never produce an authenticated connection.</p>
 */
public interface AdbTransportAuthenticator {

    @NonNull
    AuthenticatedAdbConnection authenticate(
            @NonNull NetworkTransportSelector.Candidate candidate,
            @NonNull CancellationSignal cancellationSignal)
            throws AdbOperationException;
}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java ==========
package dev.dspaula.ext.runtime.start.adb;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.Socket;
import java.security.GeneralSecurityException;
import java.util.Objects;

import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

/**
 * Performs the ADB classic TCP CNXN/AUTH handshake.
 *
 * Wireless TLS and A_STLS are deliberately not handled here.
 */
public final class SocketAdbTransportAuthenticator
        implements AdbTransportAuthenticator {

    private static final int DEFAULT_CONNECT_TIMEOUT_MILLIS = 5_000;
    private static final int DEFAULT_READ_TIMEOUT_MILLIS = 30_000;
    private static final String HOST_BANNER = "host::";

    private final SharedAdbIdentity identity;
    private final int connectTimeoutMillis;
    private final int readTimeoutMillis;

    public SocketAdbTransportAuthenticator(@NonNull SharedAdbIdentity identity) {
        this(identity,
                DEFAULT_CONNECT_TIMEOUT_MILLIS,
                DEFAULT_READ_TIMEOUT_MILLIS);
    }

    public SocketAdbTransportAuthenticator(
            @NonNull SharedAdbIdentity identity,
            int connectTimeoutMillis,
            int readTimeoutMillis) {
        this.identity = Objects.requireNonNull(identity, "identity");
        if (connectTimeoutMillis <= 0 || readTimeoutMillis <= 0) {
            throw new IllegalArgumentException("Socket timeouts must be positive");
        }
        this.connectTimeoutMillis = connectTimeoutMillis;
        this.readTimeoutMillis = readTimeoutMillis;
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
                != NetworkTransportSelector.Transport.TCP_CLASSIC) {
            throw new AdbOperationException(
                    "WIRELESS_TLS_NOT_IMPLEMENTED",
                    "This authenticator supports classic ADB TCP only.",
                    true);
        }

        if (candidate.getHost().trim().isEmpty()
                || candidate.getPort() < 1
                || candidate.getPort() > 65535) {
            throw new AdbOperationException(
                    "INVALID_ADB_ENDPOINT",
                    "The ADB TCP endpoint is invalid.",
                    false);
        }

        Socket socket = new Socket();
        CancellationSignal.OnCancelListener cancelListener = () -> {
            try {
                socket.close();
            } catch (IOException ignored) {
                // Cancellation must not propagate a checked socket exception.
            }
        };
        boolean authenticated = false;

        try {
            cancellationSignal.throwIfCanceled();
            cancellationSignal.setOnCancelListener(cancelListener);
            cancellationSignal.throwIfCanceled();

            socket.connect(
                    new InetSocketAddress(candidate.getHost(), candidate.getPort()),
                    connectTimeoutMillis);
            socket.setSoTimeout(readTimeoutMillis);
            socket.setTcpNoDelay(true);

            AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
            AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

            writer.write(new AdbMessage(
                    AdbProtocol.A_CNXN,
                    AdbProtocol.A_VERSION,
                    AdbProtocol.A_MAXDATA,
                    HOST_BANNER));

            AdbMessage response = readRequired(reader, cancellationSignal);

            if (response.getCommand() == AdbProtocol.A_STLS) {
                throw protocolFailure(
                        "The endpoint requested A_STLS; classic TCP cannot accept a TLS upgrade.");
            }

            if (response.getCommand() == AdbProtocol.A_CNXN) {
                int maxData = validateConnection(response);
                authenticated = true;
                return new SocketAuthenticatedAdbConnection(socket, maxData);
            }

            requireAuthToken(response);

            byte[] signature;
            try {
                signature = identity.signToken(response.getData());
            } catch (GeneralSecurityException exception) {
                throw new AdbOperationException(
                        "ADB_RSA_SIGNING_FAILED",
                        "The ADB challenge could not be signed.",
                        false,
                        exception);
            }

            writer.write(new AdbMessage(
                    AdbProtocol.A_AUTH,
                    AdbProtocol.ADB_AUTH_SIGNATURE,
                    0,
                    signature));

            response = readRequired(reader, cancellationSignal);

            if (response.getCommand() == AdbProtocol.A_CNXN) {
                int maxData = validateConnection(response);
                authenticated = true;
                return new SocketAuthenticatedAdbConnection(socket, maxData);
            }

            // A second TOKEN means the signature was not accepted. Send the
            // public key so Android can display its authorization prompt.
            requireAuthToken(response);
            writer.write(new AdbMessage(
                    AdbProtocol.A_AUTH,
                    AdbProtocol.ADB_AUTH_RSAPUBLICKEY,
                    0,
                    identity.publicKeyForAuthentication()));

            response = readRequired(reader, cancellationSignal);
            if (response.getCommand() != AdbProtocol.A_CNXN) {
                if (response.getCommand() == AdbProtocol.A_STLS) {
                    throw protocolFailure(
                            "Unexpected A_STLS during classic ADB authentication.");
                }
                throw protocolFailure(
                        "The ADB peer did not confirm authentication with A_CNXN.");
            }

            int maxData = validateConnection(response);
            authenticated = true;
            return new SocketAuthenticatedAdbConnection(socket, maxData);

        } catch (android.os.OperationCanceledException exception) {
            throw new AdbOperationException(
                    "ADB_AUTHENTICATION_CANCELLED",
                    "ADB authentication was cancelled.",
                    true,
                    exception);
        } catch (AdbOperationException exception) {
            throw exception;
        } catch (IOException exception) {
            if (cancellationSignal.isCanceled()) {
                throw new AdbOperationException(
                        "ADB_AUTHENTICATION_CANCELLED",
                        "ADB authentication was cancelled.",
                        true,
                        exception);
            }
            throw new AdbOperationException(
                    "ADB_CONNECTION_FAILED",
                    "Could not establish or complete the ADB TCP connection.",
                    true,
                    exception);
        } finally {
            cancellationSignal.setOnCancelListener(null);
            if (!authenticated) {
                try {
                    socket.close();
                } catch (IOException ignored) {
                    // Preserve the authentication failure.
                }
            }
        }
    }

    private static AdbMessage readRequired(
            AdbPacketReader reader,
            CancellationSignal cancellationSignal)
            throws IOException, AdbOperationException {
        cancellationSignal.throwIfCanceled();
        AdbMessage message = reader.read();
        cancellationSignal.throwIfCanceled();
        if (message == null) {
            throw new IOException("ADB peer closed the connection during handshake");
        }
        return message;
    }

    private static void requireAuthToken(AdbMessage message)
            throws AdbOperationException {
        if (message.getCommand() != AdbProtocol.A_AUTH
                || message.getArg0() != AdbProtocol.ADB_AUTH_TOKEN
                || message.getDataLength() == 0) {
            throw protocolFailure(
                    "Expected an ADB AUTH TOKEN challenge from the peer.");
        }
    }

    private static int validateConnection(AdbMessage message)
            throws AdbOperationException {
        if (message.getArg0() <= 0 || message.getArg1() <= 0) {
            throw protocolFailure("The ADB CNXN response contains invalid limits.");
        }
        return Math.min(message.getArg1(), AdbProtocol.A_MAXDATA);
    }

    private static AdbOperationException protocolFailure(String message) {
        return new AdbOperationException(
                "ADB_PROTOCOL_ERROR",
                message,
                false);
    }
}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java ==========
package dev.dspaula.ext.runtime.start.adb;

import androidx.annotation.NonNull;

import java.util.Objects;

import dev.dspaula.ext.features.network.NetworkTransportSelector;

/** Routes each ADB candidate to the authenticator for its actual transport. */
public final class CompositeAdbTransportAuthenticator
        implements AdbTransportAuthenticator {

    private final AdbTransportAuthenticator classic;
    private final AdbTransportAuthenticator wireless;

    public CompositeAdbTransportAuthenticator(
            @NonNull AdbTransportAuthenticator classic,
            @NonNull AdbTransportAuthenticator wireless) {
        this.classic = Objects.requireNonNull(classic, "classic");
        this.wireless = Objects.requireNonNull(wireless, "wireless");
    }

    @NonNull
    @Override
    public AuthenticatedAdbConnection authenticate(
            @NonNull NetworkTransportSelector.Candidate candidate,
            @NonNull android.os.CancellationSignal cancellationSignal)
            throws AdbOperationException {

        Objects.requireNonNull(candidate, "candidate");

        switch (candidate.getTransport()) {
            case TCP_CLASSIC:
                return classic.authenticate(candidate, cancellationSignal);
            case WIRELESS_TLS:
                return wireless.authenticate(candidate, cancellationSignal);
            default:
                throw new AdbOperationException(
                        "UNSUPPORTED_ADB_TRANSPORT",
                        "The selected ADB transport is not supported.",
                        false);
        }
    }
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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java ==========
package dev.dspaula.ext.runtime;

import android.content.Context;

import androidx.annotation.NonNull;

import java.util.Objects;

import dev.dspaula.ext.features.network.AndroidNetworkAvailability;
import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.features.network.SharedPreferencesNetworkPreferences;
import dev.dspaula.ext.features.network.SocketTcpEndpointProbe;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuClientImpl;
import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;

/**
 * Creates the production runtime graph for Shizuku startup.
 *
 * The TCP host is deliberately explicit; this factory does not guess a
 * loopback address, interface address or remote endpoint.
 */
public final class ShizukuRuntimeFactory {

    private static final String NETWORK_PREFERENCES =
            SharedPreferencesNetworkPreferences.PREFERENCES_NAME;

    private ShizukuRuntimeFactory() {
        throw new AssertionError("No instances");
    }

    @NonNull
    public static ShizukuRuntime create(
            @NonNull Context context,
            @NonNull String tcpHost,
            @NonNull dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity identity) {

        Objects.requireNonNull(context, "context");
        Objects.requireNonNull(tcpHost, "tcpHost");
        Objects.requireNonNull(identity, "identity");

        if (tcpHost.trim().isEmpty()) {
            throw new IllegalArgumentException("tcpHost must not be empty");
        }

        Context applicationContext = context.getApplicationContext();
        if (applicationContext == null) {
            applicationContext = context;
        }

        NetworkTransportSelector transportSelector =
                    new NetworkTransportSelector(
                            new SharedPreferencesNetworkPreferences(
                                    applicationContext.getSharedPreferences(
                                            NETWORK_PREFERENCES,
                                            Context.MODE_PRIVATE)),
                            new AndroidNetworkAvailability(applicationContext),
                            new SocketTcpEndpointProbe(),
                            new AndroidNsdMdnsDiscovery(applicationContext));

        ShizukuClient shizukuClient = new ShizukuClientImpl();

        AdbTransportAuthenticator classicAuthenticator =
                new SocketAdbTransportAuthenticator(identity);

        AdbTransportAuthenticator wirelessAuthenticator;
        if (identity instanceof AdbTlsIdentity) {
            wirelessAuthenticator =
                    new SocketAdbWirelessTlsTransportAuthenticator(
                            (AdbTlsIdentity) identity);
        } else {
            wirelessAuthenticator = (candidate, signal) -> {
                throw new AdbOperationException(
                        "WIRELESS_TLS_IDENTITY_UNAVAILABLE",
                        "The configured ADB identity does not expose a Wireless TLS context.",
                        false);
            };
        }

        AdbTransportAuthenticator authenticator =
                new CompositeAdbTransportAuthenticator(
                        classicAuthenticator,
                        wirelessAuthenticator);

        ShizukuStartOperation startOperation =
                new NetworkShizukuStartOperation(
                        shizukuClient,
                        transportSelector,
                        authenticator,
                        new DefaultAdbServerLauncher(applicationContext),
                        tcpHost.trim(),
                        new AndroidWirelessDebuggingPreparer(applicationContext));

        return new ShizukuRuntime(shizukuClient, startOperation);
    }
}

========== ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java ==========
package dev.dspaula.ext.app;

import android.content.Context;
import android.content.SharedPreferences;

import androidx.annotation.NonNull;
import androidx.work.Configuration;

import dev.dspaula.ext.features.autostart.AutostartController;
import dev.dspaula.ext.features.autostart.AutostartExecutionGate;
import dev.dspaula.ext.features.autostart.AutostartOperationProvider;
import dev.dspaula.ext.features.autostart.AutostartWorker;
import dev.dspaula.ext.features.autostart.AutostartWorkerFactory;
import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
import dev.dspaula.ext.runtime.ShizukuRuntime;
import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuState;

public final class ExtAppComposition {

    private static final String TCP_HOST = "127.0.0.1";
    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";

    private static volatile ExtAppComposition instance;

    private final Context applicationContext;
    private final AutostartExecutionGate executionGate;
    private final AutostartOperationProvider operationProvider;
    private final AutostartWorkerFactory workerFactory;

    private ShizukuRuntime runtime;
    private SharedAdbIdentity adbIdentity;
    private AutostartController autostartController;
    private ShizukuClient.Listener binderListener;

    private ExtAppComposition(Context context) {
        applicationContext = context.getApplicationContext();
        executionGate = new AutostartExecutionGate();

        operationProvider = new AutostartOperationProvider() {
            @Override
            public ShizukuStartOperation getStartOperation() {
                return getOrCreateRuntime().getStartOperation();
            }
        };

        workerFactory = new AutostartWorkerFactory(
                operationProvider,
                executionGate
        );
    }

    public static ExtAppComposition getInstance(Context context) {
        ExtAppComposition current = instance;
        if (current == null) {
            synchronized (ExtAppComposition.class) {
                current = instance;
                if (current == null) {
                    current = new ExtAppComposition(context);
                    instance = current;
                }
            }
        }
        return current;
    }

    /**
     * Called by Application.getWorkManagerConfiguration().
     * Deliberately does not initialize the runtime or scheduler.
     */
    public static Configuration createWorkManagerConfiguration(Context context) {
        return new Configuration.Builder()
                .setWorkerFactory(getInstance(context).workerFactory)
                .build();
    }

    /**
     * Must be called from Application.onCreate(), after application settings
     * and the shared ADB identity have been initialized, before WorkManager
     * is first requested.
     */
    public synchronized void initialize(@NonNull SharedAdbIdentity identity) {
        if (adbIdentity == null) {
            adbIdentity = java.util.Objects.requireNonNull(identity, "identity");
        } else if (adbIdentity != identity) {
            throw new IllegalStateException("A different ADB identity was already supplied");
        }
        if (autostartController != null) {
            return;
        }

        ShizukuRuntime sharedRuntime = getOrCreateRuntime();

        SharedPreferences preferences = applicationContext.getSharedPreferences(
                AUTOSTART_PREFERENCES,
                Context.MODE_PRIVATE
        );

        SharedPreferencesAutostartPreferences autostartPreferences =
                new SharedPreferencesAutostartPreferences(preferences);

        WorkManagerAutostartScheduler scheduler =
                new WorkManagerAutostartScheduler(
                        applicationContext,
                        AutostartWorker.class
                );

        AutostartController controller = new AutostartController(
                autostartPreferences,
                scheduler,
                executionGate,
                new AndroidAutostartComponentController(applicationContext)
        );

        controller.reconcileComponentState();

        ShizukuClient.Listener listener = new ShizukuClient.Listener() {
            @Override
            public void onStateChanged(ShizukuState state) {
                if (sharedRuntime.getShizukuClient().isBinderAlive()) {
                    controller.onBinderAvailableExternally();
                } else {
                    executionGate.clearExternalBinderAvailable();
                }
            }

            @Override
            public void onPermissionResult(int requestCode, int grantResult) {
                // Permission state is consumed by ShizukuClient.
            }
        };

        ShizukuClient client = sharedRuntime.getShizukuClient();
        try {
            client.addListener(listener);
            client.start();

            // addListener() does not emit the current state.
            if (client.isBinderAlive()) {
                controller.onBinderAvailableExternally();
            }
        } catch (RuntimeException failure) {
            try {
                client.removeListener(listener);
            } catch (RuntimeException cleanupFailure) {
                if (cleanupFailure != failure) {
                    failure.addSuppressed(cleanupFailure);
                }
            }
            throw failure;
        }

        // Publish the initialized state only after startup succeeds.
        binderListener = listener;
        autostartController = controller;
    }

    public synchronized AutostartController getAutostartController() {
        if (autostartController == null) {
            throw new IllegalStateException(
                    "ExtAppComposition.initialize() has not been called"
            );
        }
        return autostartController;
    }

    public synchronized ShizukuRuntime getRuntime() {
        return getOrCreateRuntime();
    }

    private synchronized ShizukuRuntime getOrCreateRuntime() {
        if (runtime == null) {
            if (adbIdentity == null) {
                throw new IllegalStateException("ADB identity has not been supplied");
            }
            runtime = ShizukuRuntimeFactory.create(
                    applicationContext,
                    TCP_HOST,
                    adbIdentity
            );
        }
        return runtime;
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

========== manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt ==========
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

        // Refresh the authorization counter after returning from application management.
        if (Shizuku.pingBinder()) {
            appsModel.load(onlyCount = true)
        }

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

========== manager/src/main/AndroidManifest.xml ==========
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


        <service
            android:name=".adb.AdbPairingAccessibilityService"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
            android:exported="true">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/adb_pairing_accessibility" />
        </service>
</application>

</manifest>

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

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java ==========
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

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java ==========
package dev.dspaula.ext.runtime.start.adb;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertTrue;

import android.os.CancellationSignal;

import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

import java.net.ServerSocket;
import java.net.Socket;
import java.lang.reflect.Constructor;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.Signature;
import java.security.interfaces.RSAPublicKey;
import java.security.spec.RSAKeyGenParameterSpec;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class SocketAdbTransportAuthenticatorTest {

    @Test
    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
        TestIdentity identity = newIdentity();
        byte[] token = "adb-token-signature-path".getBytes("UTF-8");

        try (ServerSocket server = new ServerSocket(0)) {
            Thread peer = new Thread(() -> {
                try (Socket socket = server.accept()) {
                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

                    AdbMessage hello = reader.read();
                    assertEquals(AdbProtocol.A_CNXN, hello.getCommand());
                    assertEquals(AdbProtocol.A_VERSION, hello.getArg0());

                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage auth = reader.read();
                    assertEquals(AdbProtocol.A_AUTH, auth.getCommand());
                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, auth.getArg0());

                    Signature verifier = Signature.getInstance("SHA1withRSA");
                    verifier.initVerify(identity.getPublicKey());
                    verifier.update(token);
                    assertTrue(verifier.verify(auth.getData()));

                    writer.write(connectionMessage());
                } catch (Exception exception) {
                    throw new AssertionError(exception);
                }
            });
            peer.start();

            AuthenticatedAdbConnection connection = authenticator(identity)
                    .authenticate(candidate(server.getLocalPort()),
                            new CancellationSignal());

            assertNotNull(connection);
            assertEquals(AdbProtocol.A_MAXDATA, connection.getMaxData());
            assertNotNull(connection.getInputStream());
            assertNotNull(connection.getOutputStream());
            connection.close();
            peer.join(5_000);
            assertTrue(!peer.isAlive());
        }
    }

    @Test
    public void sendsPublicKeyAfterSignatureIsNotAccepted() throws Exception {
        TestIdentity identity = newIdentity();
        byte[] token = "adb-token-public-key-path".getBytes("UTF-8");
        byte[] expectedPublicKey = identity.publicKeyForAuthentication();

        try (ServerSocket server = new ServerSocket(0)) {
            Thread peer = new Thread(() -> {
                try (Socket socket = server.accept()) {
                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

                    assertEquals(AdbProtocol.A_CNXN, reader.read().getCommand());
                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage signature = reader.read();
                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, signature.getArg0());

                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage publicKey = reader.read();
                    assertEquals(AdbProtocol.A_AUTH, publicKey.getCommand());
                    assertEquals(AdbProtocol.ADB_AUTH_RSAPUBLICKEY, publicKey.getArg0());
                    assertArrayEquals(expectedPublicKey, publicKey.getData());

                    writer.write(connectionMessage());
                } catch (Exception exception) {
                    throw new AssertionError(exception);
                }
            });
            peer.start();

            AuthenticatedAdbConnection connection = authenticator(identity)
                    .authenticate(candidate(server.getLocalPort()),
                            new CancellationSignal());

            assertNotNull(connection);
            connection.close();
            peer.join(5_000);
            assertTrue(!peer.isAlive());
        }
    }

    private static AdbMessage connectionMessage() {
        return new AdbMessage(
                AdbProtocol.A_CNXN,
                AdbProtocol.A_VERSION,
                AdbProtocol.A_MAXDATA,
                "device::");
    }

    private static SocketAdbTransportAuthenticator authenticator(
            SharedAdbIdentity identity) {
        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
    }

    private static NetworkTransportSelector.Candidate candidate(int port)
            throws Exception {
        Constructor<NetworkTransportSelector.Candidate> constructor =
                NetworkTransportSelector.Candidate.class.getDeclaredConstructor(
                        NetworkTransportSelector.Transport.class,
                        String.class,
                        int.class);
        constructor.setAccessible(true);
        return constructor.newInstance(
                NetworkTransportSelector.Transport.TCP_CLASSIC,
                "127.0.0.1",
                port);
    }

    private static TestIdentity newIdentity() throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(new RSAKeyGenParameterSpec(
                2048,
                RSAKeyGenParameterSpec.F4));
        return new TestIdentity(generator.generateKeyPair());
    }

    private static final class TestIdentity implements SharedAdbIdentity {
        private final KeyPair keyPair;

        private TestIdentity(KeyPair keyPair) {
            this.keyPair = keyPair;
        }

        @Override
        public byte[] signToken(byte[] token) throws java.security.GeneralSecurityException {
            Signature signer = Signature.getInstance("SHA1withRSA");
            signer.initSign(keyPair.getPrivate());
            signer.update(token);
            return signer.sign();
        }

        @Override
        public byte[] publicKeyForAuthentication() {
            return AdbPublicKeyEncoder.encode(
                    (RSAPublicKey) keyPair.getPublic(),
                    "runtime-test");
        }

        private RSAPublicKey getPublicKey() {
            return (RSAPublicKey) keyPair.getPublic();
        }
    }
}
zsh: command not found: mapfile

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java ==========
package dev.dspaula.ext.runtime.start;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

import dev.dspaula.ext.core.start.StartResult;

/**
 * Shared contract for executing a complete Shizuku server start operation.
 *
 * <p>The operation checks the current Binder state, evaluates compatibility
 * and transport requirements, establishes an authenticated ADB connection,
 * performs Wireless pairing when necessary, launches the server and confirms
 * that its Binder becomes available.</p>
 *
 * <p>This is the common execution primitive for features that need to request
 * a server start, including Autostart, Watchdog recovery and Automation.
 * Those features retain ownership of their own triggers, policies,
 * scheduling, limits and user preferences. They must invoke this operation
 * rather than implement competing server-launch sequences.</p>
 *
 * <p>Network configuration and transport policy are consumed by the start
 * implementation but are not owned or changed by this operation. When TCP
 * mode is enabled, the last successfully authenticated TCP port may be tried
 * after checking that its listener is still available and authenticating the
 * connection again. A remembered port must never enable TCP or create a
 * listener. If TCP is disabled, unavailable or authentication fails, the
 * implementation proceeds to Wireless discovery.</p>
 *
 * <p>Wireless connections reuse the persisted shared RSA identity. Pairing
 * is performed only when that identity is absent, unusable or rejected.
 * The runtime obtains the pairing code through PairingCodeProvider; the
 * application may provide automatic AccessibilityService capture or manual
 * entry as a fallback. Runtime must not depend directly on the service or UI,
 * open the system pairing screen, or grant accessibility permission.</p>
 *
 * <p>The operation does not own Autostart, Network, Watchdog or Automation
 * policies, and does not perform update checks, downloads or installation.
 * Compatibility checks required to execute a start belong to this operation;
 * device-specific feature policy remains with the Compatibility feature.</p>
 *
 * <p>Implementations must use bounded timeouts and observe cancellation
 * throughout the sequence. A temporarily unavailable pairing-code provider
 * or pairing-code timeout must produce RETRYABLE_FAILURE with an appropriate
 * OperationError, such as PAIRING_CODE_UNAVAILABLE. Explicit cancellation
 * must return CANCELLED. A pending pairing interaction is not by itself a
 * permanent failure.</p>
 *
 * <p>When using the shared ShizukuClient, implementations must register
 * their state listener, re-check the current state after registration to
 * avoid missing a Binder event, and remove the listener when the operation
 * ends. They must not close the shared client.</p>
 *
 * <p>The operation executes synchronously on the calling worker thread.
 * It must not perform unbounded waits or return a null result.</p>
 */
public interface ShizukuStartOperation {

    /**
     * Executes the complete start operation.
     *
     * @param cancellationSignal non-null signal used to request cancellation
     * @return non-null outcome of the operation
     */
    @NonNull
    StartResult execute(@NonNull CancellationSignal cancellationSignal);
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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java ==========
package dev.dspaula.ext.runtime.start.adb;

/**
 * Describes an ADB authentication or server-launch failure.
 */
public final class AdbOperationException extends Exception {

    private final String code;
    private final boolean retryable;

    public AdbOperationException(
            String code,
            String message,
            boolean retryable) {
        super(message);
        if (code == null || code.trim().isEmpty()) {
            throw new IllegalArgumentException("code must not be empty");
        }
        if (message == null || message.trim().isEmpty()) {
            throw new IllegalArgumentException("message must not be empty");
        }
        this.code = code.trim();
        this.retryable = retryable;
    }

    public AdbOperationException(
            String code,
            String message,
            boolean retryable,
            Throwable cause) {
        super(message, cause);
        if (code == null || code.trim().isEmpty()) {
            throw new IllegalArgumentException("code must not be empty");
        }
        if (message == null || message.trim().isEmpty()) {
            throw new IllegalArgumentException("message must not be empty");
        }
        this.code = code.trim();
        this.retryable = retryable;
    }

    public String getCode() {
        return code;
    }

    public boolean isRetryable() {
        return retryable;
    }
}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java ==========
package dev.dspaula.ext.runtime.start.adb;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

import dev.dspaula.ext.features.network.NetworkTransportSelector;

/**
 * Authenticates an ADB transport candidate.
 *
 * <p>Implementations must complete the actual ADB authentication handshake.
 * Endpoint reachability alone must never produce an authenticated connection.</p>
 */
public interface AdbTransportAuthenticator {

    @NonNull
    AuthenticatedAdbConnection authenticate(
            @NonNull NetworkTransportSelector.Candidate candidate,
            @NonNull CancellationSignal cancellationSignal)
            throws AdbOperationException;
}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java ==========
package dev.dspaula.ext.runtime.start.adb;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.Socket;
import java.security.GeneralSecurityException;
import java.util.Objects;

import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

/**
 * Performs the ADB classic TCP CNXN/AUTH handshake.
 *
 * Wireless TLS and A_STLS are deliberately not handled here.
 */
public final class SocketAdbTransportAuthenticator
        implements AdbTransportAuthenticator {

    private static final int DEFAULT_CONNECT_TIMEOUT_MILLIS = 5_000;
    private static final int DEFAULT_READ_TIMEOUT_MILLIS = 30_000;
    private static final String HOST_BANNER = "host::";

    private final SharedAdbIdentity identity;
    private final int connectTimeoutMillis;
    private final int readTimeoutMillis;

    public SocketAdbTransportAuthenticator(@NonNull SharedAdbIdentity identity) {
        this(identity,
                DEFAULT_CONNECT_TIMEOUT_MILLIS,
                DEFAULT_READ_TIMEOUT_MILLIS);
    }

    public SocketAdbTransportAuthenticator(
            @NonNull SharedAdbIdentity identity,
            int connectTimeoutMillis,
            int readTimeoutMillis) {
        this.identity = Objects.requireNonNull(identity, "identity");
        if (connectTimeoutMillis <= 0 || readTimeoutMillis <= 0) {
            throw new IllegalArgumentException("Socket timeouts must be positive");
        }
        this.connectTimeoutMillis = connectTimeoutMillis;
        this.readTimeoutMillis = readTimeoutMillis;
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
                != NetworkTransportSelector.Transport.TCP_CLASSIC) {
            throw new AdbOperationException(
                    "WIRELESS_TLS_NOT_IMPLEMENTED",
                    "This authenticator supports classic ADB TCP only.",
                    true);
        }

        if (candidate.getHost().trim().isEmpty()
                || candidate.getPort() < 1
                || candidate.getPort() > 65535) {
            throw new AdbOperationException(
                    "INVALID_ADB_ENDPOINT",
                    "The ADB TCP endpoint is invalid.",
                    false);
        }

        Socket socket = new Socket();
        CancellationSignal.OnCancelListener cancelListener = () -> {
            try {
                socket.close();
            } catch (IOException ignored) {
                // Cancellation must not propagate a checked socket exception.
            }
        };
        boolean authenticated = false;

        try {
            cancellationSignal.throwIfCanceled();
            cancellationSignal.setOnCancelListener(cancelListener);
            cancellationSignal.throwIfCanceled();

            socket.connect(
                    new InetSocketAddress(candidate.getHost(), candidate.getPort()),
                    connectTimeoutMillis);
            socket.setSoTimeout(readTimeoutMillis);
            socket.setTcpNoDelay(true);

            AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
            AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

            writer.write(new AdbMessage(
                    AdbProtocol.A_CNXN,
                    AdbProtocol.A_VERSION,
                    AdbProtocol.A_MAXDATA,
                    HOST_BANNER));

            AdbMessage response = readRequired(reader, cancellationSignal);

            if (response.getCommand() == AdbProtocol.A_STLS) {
                throw protocolFailure(
                        "The endpoint requested A_STLS; classic TCP cannot accept a TLS upgrade.");
            }

            if (response.getCommand() == AdbProtocol.A_CNXN) {
                int maxData = validateConnection(response);
                authenticated = true;
                return new SocketAuthenticatedAdbConnection(socket, maxData);
            }

            requireAuthToken(response);

            byte[] signature;
            try {
                signature = identity.signToken(response.getData());
            } catch (GeneralSecurityException exception) {
                throw new AdbOperationException(
                        "ADB_RSA_SIGNING_FAILED",
                        "The ADB challenge could not be signed.",
                        false,
                        exception);
            }

            writer.write(new AdbMessage(
                    AdbProtocol.A_AUTH,
                    AdbProtocol.ADB_AUTH_SIGNATURE,
                    0,
                    signature));

            response = readRequired(reader, cancellationSignal);

            if (response.getCommand() == AdbProtocol.A_CNXN) {
                int maxData = validateConnection(response);
                authenticated = true;
                return new SocketAuthenticatedAdbConnection(socket, maxData);
            }

            // A second TOKEN means the signature was not accepted. Send the
            // public key so Android can display its authorization prompt.
            requireAuthToken(response);
            writer.write(new AdbMessage(
                    AdbProtocol.A_AUTH,
                    AdbProtocol.ADB_AUTH_RSAPUBLICKEY,
                    0,
                    identity.publicKeyForAuthentication()));

            response = readRequired(reader, cancellationSignal);
            if (response.getCommand() != AdbProtocol.A_CNXN) {
                if (response.getCommand() == AdbProtocol.A_STLS) {
                    throw protocolFailure(
                            "Unexpected A_STLS during classic ADB authentication.");
                }
                throw protocolFailure(
                        "The ADB peer did not confirm authentication with A_CNXN.");
            }

            int maxData = validateConnection(response);
            authenticated = true;
            return new SocketAuthenticatedAdbConnection(socket, maxData);

        } catch (android.os.OperationCanceledException exception) {
            throw new AdbOperationException(
                    "ADB_AUTHENTICATION_CANCELLED",
                    "ADB authentication was cancelled.",
                    true,
                    exception);
        } catch (AdbOperationException exception) {
            throw exception;
        } catch (IOException exception) {
            if (cancellationSignal.isCanceled()) {
                throw new AdbOperationException(
                        "ADB_AUTHENTICATION_CANCELLED",
                        "ADB authentication was cancelled.",
                        true,
                        exception);
            }
            throw new AdbOperationException(
                    "ADB_CONNECTION_FAILED",
                    "Could not establish or complete the ADB TCP connection.",
                    true,
                    exception);
        } finally {
            cancellationSignal.setOnCancelListener(null);
            if (!authenticated) {
                try {
                    socket.close();
                } catch (IOException ignored) {
                    // Preserve the authentication failure.
                }
            }
        }
    }

    private static AdbMessage readRequired(
            AdbPacketReader reader,
            CancellationSignal cancellationSignal)
            throws IOException, AdbOperationException {
        cancellationSignal.throwIfCanceled();
        AdbMessage message = reader.read();
        cancellationSignal.throwIfCanceled();
        if (message == null) {
            throw new IOException("ADB peer closed the connection during handshake");
        }
        return message;
    }

    private static void requireAuthToken(AdbMessage message)
            throws AdbOperationException {
        if (message.getCommand() != AdbProtocol.A_AUTH
                || message.getArg0() != AdbProtocol.ADB_AUTH_TOKEN
                || message.getDataLength() == 0) {
            throw protocolFailure(
                    "Expected an ADB AUTH TOKEN challenge from the peer.");
        }
    }

    private static int validateConnection(AdbMessage message)
            throws AdbOperationException {
        if (message.getArg0() <= 0 || message.getArg1() <= 0) {
            throw protocolFailure("The ADB CNXN response contains invalid limits.");
        }
        return Math.min(message.getArg1(), AdbProtocol.A_MAXDATA);
    }

    private static AdbOperationException protocolFailure(String message) {
        return new AdbOperationException(
                "ADB_PROTOCOL_ERROR",
                message,
                false);
    }
}

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java ==========
package dev.dspaula.ext.runtime.start.adb;

import androidx.annotation.NonNull;

import java.util.Objects;

import dev.dspaula.ext.features.network.NetworkTransportSelector;

/** Routes each ADB candidate to the authenticator for its actual transport. */
public final class CompositeAdbTransportAuthenticator
        implements AdbTransportAuthenticator {

    private final AdbTransportAuthenticator classic;
    private final AdbTransportAuthenticator wireless;

    public CompositeAdbTransportAuthenticator(
            @NonNull AdbTransportAuthenticator classic,
            @NonNull AdbTransportAuthenticator wireless) {
        this.classic = Objects.requireNonNull(classic, "classic");
        this.wireless = Objects.requireNonNull(wireless, "wireless");
    }

    @NonNull
    @Override
    public AuthenticatedAdbConnection authenticate(
            @NonNull NetworkTransportSelector.Candidate candidate,
            @NonNull android.os.CancellationSignal cancellationSignal)
            throws AdbOperationException {

        Objects.requireNonNull(candidate, "candidate");

        switch (candidate.getTransport()) {
            case TCP_CLASSIC:
                return classic.authenticate(candidate, cancellationSignal);
            case WIRELESS_TLS:
                return wireless.authenticate(candidate, cancellationSignal);
            default:
                throw new AdbOperationException(
                        "UNSUPPORTED_ADB_TRANSPORT",
                        "The selected ADB transport is not supported.",
                        false);
        }
    }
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

========== ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java ==========
package dev.dspaula.ext.runtime;

import android.content.Context;

import androidx.annotation.NonNull;

import java.util.Objects;

import dev.dspaula.ext.features.network.AndroidNetworkAvailability;
import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.features.network.SharedPreferencesNetworkPreferences;
import dev.dspaula.ext.features.network.SocketTcpEndpointProbe;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuClientImpl;
import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;

/**
 * Creates the production runtime graph for Shizuku startup.
 *
 * The TCP host is deliberately explicit; this factory does not guess a
 * loopback address, interface address or remote endpoint.
 */
public final class ShizukuRuntimeFactory {

    private static final String NETWORK_PREFERENCES =
            SharedPreferencesNetworkPreferences.PREFERENCES_NAME;

    private ShizukuRuntimeFactory() {
        throw new AssertionError("No instances");
    }

    @NonNull
    public static ShizukuRuntime create(
            @NonNull Context context,
            @NonNull String tcpHost,
            @NonNull dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity identity) {

        Objects.requireNonNull(context, "context");
        Objects.requireNonNull(tcpHost, "tcpHost");
        Objects.requireNonNull(identity, "identity");

        if (tcpHost.trim().isEmpty()) {
            throw new IllegalArgumentException("tcpHost must not be empty");
        }

        Context applicationContext = context.getApplicationContext();
        if (applicationContext == null) {
            applicationContext = context;
        }

        NetworkTransportSelector transportSelector =
                    new NetworkTransportSelector(
                            new SharedPreferencesNetworkPreferences(
                                    applicationContext.getSharedPreferences(
                                            NETWORK_PREFERENCES,
                                            Context.MODE_PRIVATE)),
                            new AndroidNetworkAvailability(applicationContext),
                            new SocketTcpEndpointProbe(),
                            new AndroidNsdMdnsDiscovery(applicationContext));

        ShizukuClient shizukuClient = new ShizukuClientImpl();

        AdbTransportAuthenticator classicAuthenticator =
                new SocketAdbTransportAuthenticator(identity);

        AdbTransportAuthenticator wirelessAuthenticator;
        if (identity instanceof AdbTlsIdentity) {
            wirelessAuthenticator =
                    new SocketAdbWirelessTlsTransportAuthenticator(
                            (AdbTlsIdentity) identity);
        } else {
            wirelessAuthenticator = (candidate, signal) -> {
                throw new AdbOperationException(
                        "WIRELESS_TLS_IDENTITY_UNAVAILABLE",
                        "The configured ADB identity does not expose a Wireless TLS context.",
                        false);
            };
        }

        AdbTransportAuthenticator authenticator =
                new CompositeAdbTransportAuthenticator(
                        classicAuthenticator,
                        wirelessAuthenticator);

        ShizukuStartOperation startOperation =
                new NetworkShizukuStartOperation(
                        shizukuClient,
                        transportSelector,
                        authenticator,
                        new DefaultAdbServerLauncher(applicationContext),
                        tcpHost.trim(),
                        new AndroidWirelessDebuggingPreparer(applicationContext));

        return new ShizukuRuntime(shizukuClient, startOperation);
    }
}

========== ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java ==========
package dev.dspaula.ext.app;

import android.content.Context;
import android.content.SharedPreferences;

import androidx.annotation.NonNull;
import androidx.work.Configuration;

import dev.dspaula.ext.features.autostart.AutostartController;
import dev.dspaula.ext.features.autostart.AutostartExecutionGate;
import dev.dspaula.ext.features.autostart.AutostartOperationProvider;
import dev.dspaula.ext.features.autostart.AutostartWorker;
import dev.dspaula.ext.features.autostart.AutostartWorkerFactory;
import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
import dev.dspaula.ext.runtime.ShizukuRuntime;
import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuState;

public final class ExtAppComposition {

    private static final String TCP_HOST = "127.0.0.1";
    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";

    private static volatile ExtAppComposition instance;

    private final Context applicationContext;
    private final AutostartExecutionGate executionGate;
    private final AutostartOperationProvider operationProvider;
    private final AutostartWorkerFactory workerFactory;

    private ShizukuRuntime runtime;
    private SharedAdbIdentity adbIdentity;
    private AutostartController autostartController;
    private ShizukuClient.Listener binderListener;

    private ExtAppComposition(Context context) {
        applicationContext = context.getApplicationContext();
        executionGate = new AutostartExecutionGate();

        operationProvider = new AutostartOperationProvider() {
            @Override
            public ShizukuStartOperation getStartOperation() {
                return getOrCreateRuntime().getStartOperation();
            }
        };

        workerFactory = new AutostartWorkerFactory(
                operationProvider,
                executionGate
        );
    }

    public static ExtAppComposition getInstance(Context context) {
        ExtAppComposition current = instance;
        if (current == null) {
            synchronized (ExtAppComposition.class) {
                current = instance;
                if (current == null) {
                    current = new ExtAppComposition(context);
                    instance = current;
                }
            }
        }
        return current;
    }

    /**
     * Called by Application.getWorkManagerConfiguration().
     * Deliberately does not initialize the runtime or scheduler.
     */
    public static Configuration createWorkManagerConfiguration(Context context) {
        return new Configuration.Builder()
                .setWorkerFactory(getInstance(context).workerFactory)
                .build();
    }

    /**
     * Must be called from Application.onCreate(), after application settings
     * and the shared ADB identity have been initialized, before WorkManager
     * is first requested.
     */
    public synchronized void initialize(@NonNull SharedAdbIdentity identity) {
        if (adbIdentity == null) {
            adbIdentity = java.util.Objects.requireNonNull(identity, "identity");
        } else if (adbIdentity != identity) {
            throw new IllegalStateException("A different ADB identity was already supplied");
        }
        if (autostartController != null) {
            return;
        }

        ShizukuRuntime sharedRuntime = getOrCreateRuntime();

        SharedPreferences preferences = applicationContext.getSharedPreferences(
                AUTOSTART_PREFERENCES,
                Context.MODE_PRIVATE
        );

        SharedPreferencesAutostartPreferences autostartPreferences =
                new SharedPreferencesAutostartPreferences(preferences);

        WorkManagerAutostartScheduler scheduler =
                new WorkManagerAutostartScheduler(
                        applicationContext,
                        AutostartWorker.class
                );

        AutostartController controller = new AutostartController(
                autostartPreferences,
                scheduler,
                executionGate,
                new AndroidAutostartComponentController(applicationContext)
        );

        controller.reconcileComponentState();

        ShizukuClient.Listener listener = new ShizukuClient.Listener() {
            @Override
            public void onStateChanged(ShizukuState state) {
                if (sharedRuntime.getShizukuClient().isBinderAlive()) {
                    controller.onBinderAvailableExternally();
                } else {
                    executionGate.clearExternalBinderAvailable();
                }
            }

            @Override
            public void onPermissionResult(int requestCode, int grantResult) {
                // Permission state is consumed by ShizukuClient.
            }
        };

        ShizukuClient client = sharedRuntime.getShizukuClient();
        try {
            client.addListener(listener);
            client.start();

            // addListener() does not emit the current state.
            if (client.isBinderAlive()) {
                controller.onBinderAvailableExternally();
            }
        } catch (RuntimeException failure) {
            try {
                client.removeListener(listener);
            } catch (RuntimeException cleanupFailure) {
                if (cleanupFailure != failure) {
                    failure.addSuppressed(cleanupFailure);
                }
            }
            throw failure;
        }

        // Publish the initialized state only after startup succeeds.
        binderListener = listener;
        autostartController = controller;
    }

    public synchronized AutostartController getAutostartController() {
        if (autostartController == null) {
            throw new IllegalStateException(
                    "ExtAppComposition.initialize() has not been called"
            );
        }
        return autostartController;
    }

    public synchronized ShizukuRuntime getRuntime() {
        return getOrCreateRuntime();
    }

    private synchronized ShizukuRuntime getOrCreateRuntime() {
        if (runtime == null) {
            if (adbIdentity == null) {
                throw new IllegalStateException("ADB identity has not been supplied");
            }
            runtime = ShizukuRuntimeFactory.create(
                    applicationContext,
                    TCP_HOST,
                    adbIdentity
            );
        }
        return runtime;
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

========== manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt ==========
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

        // Refresh the authorization counter after returning from application management.
        if (Shizuku.pingBinder()) {
            appsModel.load(onlyCount = true)
        }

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

========== manager/src/main/AndroidManifest.xml ==========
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


        <service
            android:name=".adb.AdbPairingAccessibilityService"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
            android:exported="true">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/adb_pairing_accessibility" />
        </service>
</application>

</manifest>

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

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java ==========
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

========== ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java ==========
package dev.dspaula.ext.runtime.start.adb;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertTrue;

import android.os.CancellationSignal;

import dev.dspaula.ext.features.network.NetworkTransportSelector;
import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

import java.net.ServerSocket;
import java.net.Socket;
import java.lang.reflect.Constructor;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.Signature;
import java.security.interfaces.RSAPublicKey;
import java.security.spec.RSAKeyGenParameterSpec;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class SocketAdbTransportAuthenticatorTest {

    @Test
    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
        TestIdentity identity = newIdentity();
        byte[] token = "adb-token-signature-path".getBytes("UTF-8");

        try (ServerSocket server = new ServerSocket(0)) {
            Thread peer = new Thread(() -> {
                try (Socket socket = server.accept()) {
                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

                    AdbMessage hello = reader.read();
                    assertEquals(AdbProtocol.A_CNXN, hello.getCommand());
                    assertEquals(AdbProtocol.A_VERSION, hello.getArg0());

                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage auth = reader.read();
                    assertEquals(AdbProtocol.A_AUTH, auth.getCommand());
                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, auth.getArg0());

                    Signature verifier = Signature.getInstance("SHA1withRSA");
                    verifier.initVerify(identity.getPublicKey());
                    verifier.update(token);
                    assertTrue(verifier.verify(auth.getData()));

                    writer.write(connectionMessage());
                } catch (Exception exception) {
                    throw new AssertionError(exception);
                }
            });
            peer.start();

            AuthenticatedAdbConnection connection = authenticator(identity)
                    .authenticate(candidate(server.getLocalPort()),
                            new CancellationSignal());

            assertNotNull(connection);
            assertEquals(AdbProtocol.A_MAXDATA, connection.getMaxData());
            assertNotNull(connection.getInputStream());
            assertNotNull(connection.getOutputStream());
            connection.close();
            peer.join(5_000);
            assertTrue(!peer.isAlive());
        }
    }

    @Test
    public void sendsPublicKeyAfterSignatureIsNotAccepted() throws Exception {
        TestIdentity identity = newIdentity();
        byte[] token = "adb-token-public-key-path".getBytes("UTF-8");
        byte[] expectedPublicKey = identity.publicKeyForAuthentication();

        try (ServerSocket server = new ServerSocket(0)) {
            Thread peer = new Thread(() -> {
                try (Socket socket = server.accept()) {
                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());

                    assertEquals(AdbProtocol.A_CNXN, reader.read().getCommand());
                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage signature = reader.read();
                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, signature.getArg0());

                    writer.write(new AdbMessage(
                            AdbProtocol.A_AUTH,
                            AdbProtocol.ADB_AUTH_TOKEN,
                            0,
                            token));

                    AdbMessage publicKey = reader.read();
                    assertEquals(AdbProtocol.A_AUTH, publicKey.getCommand());
                    assertEquals(AdbProtocol.ADB_AUTH_RSAPUBLICKEY, publicKey.getArg0());
                    assertArrayEquals(expectedPublicKey, publicKey.getData());

                    writer.write(connectionMessage());
                } catch (Exception exception) {
                    throw new AssertionError(exception);
                }
            });
            peer.start();

            AuthenticatedAdbConnection connection = authenticator(identity)
                    .authenticate(candidate(server.getLocalPort()),
                            new CancellationSignal());

            assertNotNull(connection);
            connection.close();
            peer.join(5_000);
            assertTrue(!peer.isAlive());
        }
    }

    private static AdbMessage connectionMessage() {
        return new AdbMessage(
                AdbProtocol.A_CNXN,
                AdbProtocol.A_VERSION,
                AdbProtocol.A_MAXDATA,
                "device::");
    }

    private static SocketAdbTransportAuthenticator authenticator(
            SharedAdbIdentity identity) {
        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
    }

    private static NetworkTransportSelector.Candidate candidate(int port)
            throws Exception {
        Constructor<NetworkTransportSelector.Candidate> constructor =
                NetworkTransportSelector.Candidate.class.getDeclaredConstructor(
                        NetworkTransportSelector.Transport.class,
                        String.class,
                        int.class);
        constructor.setAccessible(true);
        return constructor.newInstance(
                NetworkTransportSelector.Transport.TCP_CLASSIC,
                "127.0.0.1",
                port);
    }

    private static TestIdentity newIdentity() throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(new RSAKeyGenParameterSpec(
                2048,
                RSAKeyGenParameterSpec.F4));
        return new TestIdentity(generator.generateKeyPair());
    }

    private static final class TestIdentity implements SharedAdbIdentity {
        private final KeyPair keyPair;

        private TestIdentity(KeyPair keyPair) {
            this.keyPair = keyPair;
        }

        @Override
        public byte[] signToken(byte[] token) throws java.security.GeneralSecurityException {
            Signature signer = Signature.getInstance("SHA1withRSA");
            signer.initSign(keyPair.getPrivate());
            signer.update(token);
            return signer.sign();
        }

        @Override
        public byte[] publicKeyForAuthentication() {
            return AdbPublicKeyEncoder.encode(
                    (RSAPublicKey) keyPair.getPublic(),
                    "runtime-test");
        }

        private RSAPublicKey getPublicKey() {
            return (RSAPublicKey) keyPair.getPublic();
        }
    }
}
    ~/An/Shizuku_Molules    ext-experimental !27 ?16  
