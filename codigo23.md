PROJECT ROOT: /home/Fernando/Android/Shizuku_Molules
BRANCH: ext-experimental


====================================================================================================
FILE: ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java
====================================================================================================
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


====================================================================================================
FILE: ext/features/network/src/main/java/dev/dspaula/ext/features/network/AdbMdnsDiscovery.java
====================================================================================================
package dev.dspaula.ext.features.network;

import android.os.CancellationSignal;
import androidx.annotation.NonNull;

import java.util.List;

/**
 * Discovers ADB Wireless endpoints through mDNS.
 *
 * <p>Pairing and connection use different mDNS service types and must never
 * be treated as interchangeable endpoints.</p>
 *
 * <p>The implementation must preserve both host and port returned by mDNS.
 * It must not infer a port from a previous discovery or substitute a
 * remembered TCP port.</p>
 */
public interface AdbMdnsDiscovery {

    String SERVICE_PAIRING = "_adb-tls-pairing._tcp";
    String SERVICE_CONNECT = "_adb-tls-connect._tcp";

    /**
     * Discovers endpoints advertising the Wireless pairing service.
     *
     * <p>Discovery must use a bounded timeout and stop promptly when the
     * supplied cancellation signal is cancelled.</p>
     *
     * @return discovered pairing endpoints, possibly empty
     */
    @NonNull
    List<Endpoint> discoverPairingEndpoints(
            @NonNull CancellationSignal cancellationSignal);

    /**
     * Discovers endpoints advertising the authenticated Wireless connection
     * service.
     *
     * <p>Discovery must use a bounded timeout and stop promptly when the
     * supplied cancellation signal is cancelled.</p>
     *
     * @return discovered connection endpoints, possibly empty
     */
    @NonNull
    List<Endpoint> discoverConnectionEndpoints(
            @NonNull CancellationSignal cancellationSignal);

    /**
     * Complete network endpoint resolved through mDNS.
     */
    final class Endpoint {
        private final String host;
        private final int port;

        public Endpoint(@NonNull String host, int port) {
            if (host.trim().isEmpty()) {
                throw new IllegalArgumentException("Host must not be empty");
            }
            if (port < 1 || port > 65535) {
                throw new IllegalArgumentException("Invalid endpoint port");
            }

            this.host = host;
            this.port = port;
        }

        @NonNull
        public String getHost() {
            return host;
        }

        public int getPort() {
            return port;
        }

        @Override
        public boolean equals(Object other) {
            if (this == other) return true;
            if (!(other instanceof Endpoint)) return false;

            Endpoint endpoint = (Endpoint) other;
            return port == endpoint.port && host.equals(endpoint.host);
        }

        @Override
        public int hashCode() {
            return 31 * host.hashCode() + port;
        }
    }
}


====================================================================================================
FILE: ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportSelector.java
====================================================================================================
package dev.dspaula.ext.features.network;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Objects;

/**
 * Resolves eligible network endpoints in the required transport priority.
 *
 * <p>Classic TCP is considered first when explicitly enabled and its
 * remembered authenticated port still has a reachable listener.
 * Wireless TLS discovery is used as the fallback.</p>
 *
 * <p>Endpoint reachability is not ADB authentication. The caller must
 * authenticate every candidate before using it to launch the server.</p>
 */
public final class NetworkTransportSelector {

    public enum Transport {
        TCP_CLASSIC,
        WIRELESS_TLS
    }

    public static final class Candidate {
        private final Transport transport;
        private final String host;
        private final int port;

        private Candidate(Transport transport, String host, int port) {
            this.transport = transport;
            this.host = host;
            this.port = port;
        }

        @NonNull
        public Transport getTransport() {
            return transport;
        }

        @NonNull
        public String getHost() {
            return host;
        }

        public int getPort() {
            return port;
        }
    }

    private final NetworkPreferences preferences;
    private final TcpAuthenticationRecorder authenticationRecorder;
    private final NetworkAvailability availability;
    private final TcpEndpointProbe tcpProbe;
    private final AdbMdnsDiscovery mdnsDiscovery;

    public NetworkTransportSelector(
            @NonNull NetworkPreferences preferences,
            @NonNull NetworkAvailability availability,
            @NonNull TcpEndpointProbe tcpProbe,
            @NonNull AdbMdnsDiscovery mdnsDiscovery) {
        this.preferences = Objects.requireNonNull(preferences);
        this.authenticationRecorder =
                new TcpAuthenticationRecorder(this.preferences);
        this.availability = Objects.requireNonNull(availability);
        this.tcpProbe = Objects.requireNonNull(tcpProbe);
        this.mdnsDiscovery = Objects.requireNonNull(mdnsDiscovery);
    }

    /** Whether a local transport currently qualifies for Wireless mDNS discovery. */
    public boolean isWirelessDiscoveryAvailable() {
        return NetworkTransportPolicy.shouldDiscoverWireless(availability);
    }

    /**
     * Records a TCP endpoint after the caller has successfully completed
     * the ADB authentication handshake.
     *
     * <p>Call this only after authentication succeeds, never after a
     * reachability probe or an unsuccessful handshake.</p>
     */
    public void onAuthenticationSucceeded(@NonNull Candidate candidate) {
        Objects.requireNonNull(candidate, "candidate");

        if (candidate.getTransport() == Transport.TCP_CLASSIC) {
            authenticationRecorder.onAuthenticationSucceeded(candidate.getPort());
        }
    }

    /**
     * Resolves candidates in TCP-first, Wireless-fallback order.
     *
     * @param tcpHost host used by the classic TCP endpoint
     * @param tcpTimeoutMillis bounded TCP listener probe timeout
     * @param cancellationSignal operation cancellation signal
     */
    @NonNull
    public List<Candidate> resolveTcpCandidates(
            @NonNull String tcpHost,
            int tcpTimeoutMillis,
            @NonNull CancellationSignal cancellationSignal) {
        validateArguments(tcpHost, tcpTimeoutMillis, cancellationSignal);
        cancellationSignal.throwIfCanceled();

        List<Candidate> candidates = new ArrayList<>();
        if (NetworkTransportPolicy.shouldAttemptTcp(preferences)) {
            int port = preferences.getLastAuthenticatedTcpPort();
            if (tcpProbe.isListenerReachable(
                    tcpHost, port, tcpTimeoutMillis, cancellationSignal)) {
                candidates.add(new Candidate(
                        Transport.TCP_CLASSIC, tcpHost, port));
            }
        }
        cancellationSignal.throwIfCanceled();
        return Collections.unmodifiableList(candidates);
    }

    @NonNull
    public List<Candidate> resolveWirelessCandidates(
            @NonNull CancellationSignal cancellationSignal) {
        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
        cancellationSignal.throwIfCanceled();

        List<Candidate> candidates = new ArrayList<>();
        if (isWirelessDiscoveryAvailable()) {
            for (AdbMdnsDiscovery.Endpoint endpoint :
                    mdnsDiscovery.discoverConnectionEndpoints(cancellationSignal)) {
                candidates.add(new Candidate(
                        Transport.WIRELESS_TLS,
                        endpoint.getHost(),
                        endpoint.getPort()));
            }
        }

        cancellationSignal.throwIfCanceled();
        return Collections.unmodifiableList(candidates);
    }

    /**
     * Resolves both transports in priority order without preparing Wireless
     * Debugging. Runtime orchestration may use the split methods to prepare
     * Wireless only after classic TCP has been attempted.
     */
    @NonNull
    public List<Candidate> resolveCandidates(
            @NonNull String tcpHost,
            int tcpTimeoutMillis,
            @NonNull CancellationSignal cancellationSignal) {
        List<Candidate> candidates = new ArrayList<>(
                resolveTcpCandidates(tcpHost, tcpTimeoutMillis, cancellationSignal));
        candidates.addAll(resolveWirelessCandidates(cancellationSignal));
        return Collections.unmodifiableList(candidates);
    }

    private static void validateArguments(
            String tcpHost,
            int tcpTimeoutMillis,
            CancellationSignal cancellationSignal) {
        Objects.requireNonNull(tcpHost, "tcpHost");
        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
        if (tcpHost.trim().isEmpty()) {
            throw new IllegalArgumentException("TCP host must not be empty");
        }
        if (tcpTimeoutMillis <= 0) {
            throw new IllegalArgumentException("TCP timeout must be positive");
        }
    }

    /**
     * Resolves Wireless ADB pairing endpoints independently from connect endpoints.
     */
    public java.util.List<AdbMdnsDiscovery.Endpoint> resolvePairingCandidates(
            android.os.CancellationSignal signal) {
        signal.throwIfCanceled();
        return mdnsDiscovery.discoverPairingEndpoints(signal);
    }

}


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java
====================================================================================================
package dev.dspaula.ext.runtime;

import androidx.annotation.NonNull;

import java.util.Objects;

import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;

/**
 * Owns the lifecycle of the composed Shizuku runtime.
 */
public final class ShizukuRuntime implements AutoCloseable {

    private final ShizukuClient shizukuClient;
    private final ShizukuStartOperation startOperation;

    private boolean closed;

    ShizukuRuntime(
            @NonNull ShizukuClient shizukuClient,
            @NonNull ShizukuStartOperation startOperation) {
        this.shizukuClient = Objects.requireNonNull(shizukuClient);
        this.startOperation = Objects.requireNonNull(startOperation);
    }

    @NonNull
    public ShizukuClient getShizukuClient() {
        ensureOpen();
        return shizukuClient;
    }

    @NonNull
    public ShizukuStartOperation getStartOperation() {
        ensureOpen();
        return startOperation;
    }

    @Override
    public synchronized void close() {
        if (closed) {
            return;
        }

        shizukuClient.close();
        closed = true;
    }

    private synchronized void ensureOpen() {
        if (closed) {
            throw new IllegalStateException("ShizukuRuntime is closed");
        }
    }
}


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
====================================================================================================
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


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/CancellableShizukuStartOperation.java
====================================================================================================
package dev.dspaula.ext.runtime.start;

/** A start operation that can be cancelled by its owning runtime. */
public interface CancellableShizukuStartOperation extends ShizukuStartOperation {
    void cancel();
}


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
====================================================================================================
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


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java
====================================================================================================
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


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java
====================================================================================================
package dev.dspaula.ext.runtime.start.adb;

import android.os.CancellationSignal;

import androidx.annotation.NonNull;

/**
 * Launches the Shizuku server through an authenticated ADB connection.
 */
public interface AdbServerLauncher {

    void launch(
            @NonNull AuthenticatedAdbConnection connection,
            @NonNull CancellationSignal cancellationSignal)
            throws AdbOperationException;
}


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java
====================================================================================================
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


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java
====================================================================================================
package dev.dspaula.ext.runtime.start.adb;

import android.content.Context;
import android.content.pm.ApplicationInfo;
import android.os.CancellationSignal;
import android.os.OperationCanceledException;

import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbStreamClient;

import java.io.File;
import java.io.IOException;
import java.util.Objects;

/** Launches the Shizuku server through an authenticated ADB shell stream. */
public final class DefaultAdbServerLauncher implements AdbServerLauncher {

    private static final int LOCAL_STREAM_ID = 1;
    private static final String SHIZUKU_LIBRARY = "libshizuku.so";
    private static final String ERROR_CODE = "ADB_SERVER_LAUNCH_FAILED";

    private final Context context;

    public DefaultAdbServerLauncher(Context context) {
        this.context = Objects.requireNonNull(context, "context").getApplicationContext();
        if (this.context == null) {
            throw new IllegalArgumentException("Application context is unavailable");
        }
    }

    @Override
    public void launch(
            AuthenticatedAdbConnection connection,
            CancellationSignal cancellationSignal) throws AdbOperationException {
        Objects.requireNonNull(connection, "connection");
        Objects.requireNonNull(cancellationSignal, "cancellationSignal");

        if (cancellationSignal.isCanceled()) {
            throw new OperationCanceledException("ADB server launch canceled");
        }

        String service = buildService(context.getApplicationInfo());

        try {
            AdbStreamClient stream = new AdbStreamClient(
                    new AdbPacketReader(connection.getInputStream()),
                    new AdbPacketWriter(connection.getOutputStream()),
                    LOCAL_STREAM_ID,
                    connection.getMaxData());

            stream.execute(service, cancellationSignal, data -> {
                // Server startup output is intentionally not retained.
            });
        } catch (OperationCanceledException e) {
            throw e;
        } catch (IOException | IllegalArgumentException e) {
            throw new AdbOperationException(
                    ERROR_CODE,
                    "Unable to launch the Shizuku server through ADB",
                    true,
                    e);
        }
    }

    static String buildService(ApplicationInfo applicationInfo) {
        Objects.requireNonNull(applicationInfo, "applicationInfo");

        if (applicationInfo.nativeLibraryDir == null
                || applicationInfo.nativeLibraryDir.isEmpty()
                || applicationInfo.sourceDir == null
                || applicationInfo.sourceDir.isEmpty()) {
            throw new IllegalArgumentException("Application paths are unavailable");
        }

        String library = new File(
                applicationInfo.nativeLibraryDir, SHIZUKU_LIBRARY).getAbsolutePath();

        return "shell:" + shellQuote(library)
                + " --apk=" + shellQuote(applicationInfo.sourceDir);
    }

    private static String shellQuote(String value) {
        return "'" + value.replace("'", "'\\''") + "'";
    }
}


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/PairingCodeProvider.java
====================================================================================================
package dev.dspaula.ext.runtime.start.adb;

import android.os.CancellationSignal;
import androidx.annotation.NonNull;

/** Platform bridge for Wireless ADB pairing. */
public interface PairingCodeProvider {
    boolean pair(
            @NonNull String host,
            int port,
            @NonNull CancellationSignal cancellationSignal
    );
}


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
====================================================================================================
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


====================================================================================================
FILE: ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient.java
====================================================================================================
package dev.dspaula.ext.runtime.start.adb.protocol;

import android.os.CancellationSignal;
import android.os.OperationCanceledException;

import java.io.IOException;
import java.util.Objects;

/** Executes one service over an authenticated ADB transport. */
public final class AdbStreamClient {

    private final AdbPacketReader reader;
    private final AdbPacketWriter writer;
    private final int localId;
    private final int maxData;

    public AdbStreamClient(
            AdbPacketReader reader, AdbPacketWriter writer, int localId, int maxData) {
        this.reader = Objects.requireNonNull(reader, "reader");
        this.writer = Objects.requireNonNull(writer, "writer");
        if (localId <= 0) {
            throw new IllegalArgumentException("localId must be positive");
        }
        if (maxData <= 0 || maxData > AdbProtocol.A_MAXDATA) {
            throw new IllegalArgumentException("Invalid ADB maxData: " + maxData);
        }
        this.localId = localId;
        this.maxData = maxData;
    }

    public interface OutputListener {
        void onOutput(byte[] data) throws IOException;
    }

    public void execute(
            String service,
            CancellationSignal cancellationSignal,
            OutputListener outputListener) throws IOException {
        Objects.requireNonNull(service, "service");
        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
        Objects.requireNonNull(outputListener, "outputListener");
        if (service.isEmpty() || service.indexOf('\0') >= 0) {
            throw new IllegalArgumentException("Invalid ADB service name");
        }
        checkCanceled(cancellationSignal);

        writer.write(new AdbMessage(AdbProtocol.A_OPEN, localId, 0, service));

        int remoteId = 0;
        boolean opened = false;
        while (true) {
            checkCanceled(cancellationSignal);
            AdbMessage message = reader.read();
            if (message == null) {
                throw new IOException("ADB transport closed before stream completion");
            }

            int command = message.getCommand();
            if (command == AdbProtocol.A_OKAY) {
                if (opened || remoteId != 0 || message.getArg0() <= 0
                        || message.getArg1() != localId) {
                    throw new IOException("Unexpected ADB OKAY packet");
                }
                remoteId = message.getArg0();
                opened = true;
                continue;
            }

            if (command == AdbProtocol.A_WRTE) {
                if (!opened || message.getArg0() != remoteId
                        || message.getArg1() != localId) {
                    throw new IOException("Unexpected ADB WRTE packet");
                }
                byte[] data = message.getData();
                if (data.length > maxData) {
                    throw new IOException("ADB stream packet exceeds negotiated maxData");
                }
                outputListener.onOutput(data);
                writer.write(new AdbMessage(
                        AdbProtocol.A_OKAY, localId, remoteId, new byte[0]));
                continue;
            }

            if (command == AdbProtocol.A_CLSE) {
                if (message.getArg0() <= 0 || message.getArg1() != localId
                        || (opened && message.getArg0() != remoteId)) {
                    throw new IOException("Unexpected ADB CLSE packet");
                }
                writer.write(new AdbMessage(
                        AdbProtocol.A_CLSE, localId, message.getArg0(), new byte[0]));
                return;
            }

            throw new IOException("Unexpected ADB stream command: 0x"
                    + Integer.toHexString(command));
        }
    }

    private static void checkCanceled(CancellationSignal signal) {
        if (signal.isCanceled()) {
            throw new OperationCanceledException("ADB stream operation canceled");
        }
    }
}


====================================================================================================
FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
====================================================================================================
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


====================================================================================================
FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java
====================================================================================================
package dev.dspaula.ext.runtime.start.adb;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertThrows;

import android.content.pm.ApplicationInfo;
import android.os.CancellationSignal;
import android.os.OperationCanceledException;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.RuntimeEnvironment;
import org.robolectric.annotation.Config;

import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class DefaultAdbServerLauncherTest {

    @Test
    public void buildsExpectedShellService() {
        ApplicationInfo info = new ApplicationInfo();
        info.nativeLibraryDir = "/data/app/lib";
        info.sourceDir = "/data/app/base.apk";

        assertEquals(
                "shell:'/data/app/lib/libshizuku.so' --apk='/data/app/base.apk'",
                DefaultAdbServerLauncher.buildService(info));
    }

    @Test
    public void escapesSingleQuotesInPaths() {
        ApplicationInfo info = new ApplicationInfo();
        info.nativeLibraryDir = "/data/app/user's lib";
        info.sourceDir = "/data/app/user's base.apk";

        assertEquals(
                "shell:'/data/app/user'\\''s lib/libshizuku.so'"
                        + " --apk='/data/app/user'\\''s base.apk'",
                DefaultAdbServerLauncher.buildService(info));
    }

    @Test
    public void rejectsMissingApplicationPaths() {
        ApplicationInfo info = new ApplicationInfo();
        info.nativeLibraryDir = "/data/app/lib";

        assertThrows(
                IllegalArgumentException.class,
                () -> DefaultAdbServerLauncher.buildService(info));
    }

    @Test
    public void launchesThroughAuthenticatedConnectionWithoutClosingIt() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, 7, 1, new byte[0]),
                new AdbMessage(AdbProtocol.A_CLSE, 7, 1, new byte[0]));

        FakeConnection connection = new FakeConnection(incoming);
        ApplicationInfo applicationInfo =
                RuntimeEnvironment.getApplication().getApplicationInfo();
        applicationInfo.nativeLibraryDir = "/data/local/tmp";
        applicationInfo.sourceDir = "/data/app/base.apk";

        DefaultAdbServerLauncher launcher =
                new DefaultAdbServerLauncher(RuntimeEnvironment.getApplication());

        launcher.launch(connection, new CancellationSignal());

        assertEquals(false, connection.closed);

        AdbPacketReader reader = new AdbPacketReader(
                new ByteArrayInputStream(connection.outgoing.toByteArray()));
        AdbMessage open = reader.read();
        AdbMessage close = reader.read();

        assertEquals(AdbProtocol.A_OPEN, open.getCommand());
        assertEquals(
                "shell:" + quote("/data/local/tmp/libshizuku.so")
                        + " --apk=" + quote("/data/app/base.apk"),
                new String(open.getData(), 0, open.getData().length - 1,
                        StandardCharsets.UTF_8));
        assertEquals(AdbProtocol.A_CLSE, close.getCommand());
    }

    @Test
    public void cancellationDoesNotOpenStream() {
        FakeConnection connection = new FakeConnection(new byte[0]);
        CancellationSignal cancellation = new CancellationSignal();
        cancellation.cancel();

        DefaultAdbServerLauncher launcher =
                new DefaultAdbServerLauncher(RuntimeEnvironment.getApplication());

        assertThrows(
                OperationCanceledException.class,
                () -> launcher.launch(connection, cancellation));
        assertEquals(0, connection.outgoing.size());
        assertEquals(false, connection.closed);
    }

    private static String quote(String value) {
        return "'" + value.replace("'", "'\\''") + "'";
    }

    private static byte[] packets(AdbMessage... messages) throws IOException {
        ByteArrayOutputStream output = new ByteArrayOutputStream();
        AdbPacketWriter writer = new AdbPacketWriter(output);
        for (AdbMessage message : messages) {
            writer.write(message);
        }
        return output.toByteArray();
    }

    private static final class FakeConnection implements AuthenticatedAdbConnection {
        final ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
        final ByteArrayInputStream incoming;
        boolean closed;

        FakeConnection(byte[] input) {
            incoming = new ByteArrayInputStream(input);
        }

        @Override
        public ByteArrayInputStream getInputStream() {
            return incoming;
        }

        @Override
        public ByteArrayOutputStream getOutputStream() {
            return outgoing;
        }

        @Override
        public int getMaxData() {
            return AdbProtocol.A_MAXDATA;
        }

        @Override
        public void close() {
            closed = true;
        }
    }
}


====================================================================================================
FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java
====================================================================================================
package dev.dspaula.ext.runtime.start.adb.protocol;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertThrows;

import android.os.CancellationSignal;
import android.os.OperationCanceledException;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 35)
public class AdbStreamClientTest {

    private static final int LOCAL_ID = 1;
    private static final int REMOTE_ID = 7;

    @Test
    public void opensServiceConsumesOutputAndCompletesCloseHandshake() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID, new byte[0]),
                new AdbMessage(AdbProtocol.A_WRTE, REMOTE_ID, LOCAL_ID, new byte[]{1, 2}),
                new AdbMessage(AdbProtocol.A_WRTE, REMOTE_ID, LOCAL_ID, new byte[]{3}),
                new AdbMessage(AdbProtocol.A_CLSE, REMOTE_ID, LOCAL_ID, new byte[0]));
        ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
        List<byte[]> output = new ArrayList<>();

        client(incoming, outgoing).execute("shell:id",
                new CancellationSignal(), output::add);

        assertEquals(2, output.size());
        assertArrayEquals(new byte[]{1, 2}, output.get(0));
        assertArrayEquals(new byte[]{3}, output.get(1));

        List<AdbMessage> sent = decodePackets(outgoing.toByteArray());
        assertEquals(4, sent.size());
        assertEquals(AdbProtocol.A_OPEN, sent.get(0).getCommand());
        assertEquals(LOCAL_ID, sent.get(0).getArg0());
        assertArrayEquals("shell:id\0".getBytes(
                java.nio.charset.StandardCharsets.UTF_8), sent.get(0).getData());
        assertEquals(AdbProtocol.A_OKAY, sent.get(1).getCommand());
        assertEquals(AdbProtocol.A_OKAY, sent.get(2).getCommand());
        assertEquals(AdbProtocol.A_CLSE, sent.get(3).getCommand());
        assertEquals(REMOTE_ID, sent.get(3).getArg1());
    }

    @Test
    public void rejectsUnexpectedRemoteIdentifiers() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID + 1, new byte[0]));
        AdbStreamClient stream = client(incoming, new ByteArrayOutputStream());
        assertThrows(IOException.class, () -> stream.execute(
                "shell:id", new CancellationSignal(), data -> { }));
    }

    @Test
    public void rejectsUnexpectedPacketsAfterOpening() throws Exception {
        byte[] incoming = packets(
                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID, new byte[0]),
                new AdbMessage(AdbProtocol.A_CNXN, 1, 4096, new byte[0]));
        AdbStreamClient stream = client(incoming, new ByteArrayOutputStream());
        assertThrows(IOException.class, () -> stream.execute(
                "shell:id", new CancellationSignal(), data -> { }));
    }

    @Test
    public void cancellationPreventsOpeningStream() {
        CancellationSignal cancellation = new CancellationSignal();
        cancellation.cancel();
        ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
        AdbStreamClient stream = client(new byte[0], outgoing);
        assertThrows(OperationCanceledException.class,
                () -> stream.execute("shell:id", cancellation, data -> { }));
        assertEquals(0, outgoing.size());
    }

    private static AdbStreamClient client(byte[] incoming, ByteArrayOutputStream outgoing) {
        return new AdbStreamClient(
                new AdbPacketReader(new ByteArrayInputStream(incoming)),
                new AdbPacketWriter(outgoing), LOCAL_ID, 4096);
    }

    private static byte[] packets(AdbMessage... messages) throws IOException {
        ByteArrayOutputStream output = new ByteArrayOutputStream();
        AdbPacketWriter writer = new AdbPacketWriter(output);
        for (AdbMessage message : messages) {
            writer.write(message);
        }
        return output.toByteArray();
    }

    private static List<AdbMessage> decodePackets(byte[] bytes) throws IOException {
        AdbPacketReader reader = new AdbPacketReader(new ByteArrayInputStream(bytes));
        List<AdbMessage> messages = new ArrayList<>();
        AdbMessage message;
        while ((message = reader.read()) != null) {
            messages.add(message);
        }
        return messages;
    }
}


====================================================================================================
FILE: manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
====================================================================================================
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


====================================================================================================
FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
====================================================================================================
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


====================================================================================================
FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
====================================================================================================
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


====================================================================================================
FILE: manager/src/main/java/moe/shizuku/manager/adb/AndroidPairingCodeProvider.kt
====================================================================================================
package moe.shizuku.manager.adb

import android.os.CancellationSignal
import java.util.concurrent.TimeUnit

class AndroidPairingCodeProvider {
    fun awaitPairingCode(signal: CancellationSignal): String? {
        if (signal.isCanceled) return null

        val session = AutomaticPairingCode.begin()
        signal.setOnCancelListener {
            AutomaticPairingCode.finish(session)
        }

        return try {
            session.await(90, TimeUnit.SECONDS)
        } finally {
            signal.setOnCancelListener(null)
            AutomaticPairingCode.finish(session)
        }
    }
}


====================================================================================================
FILE: manager/src/main/java/moe/shizuku/manager/adb/AutomaticPairingCode.kt
====================================================================================================
package moe.shizuku.manager.adb

import android.accessibilityservice.AccessibilityService
import android.view.accessibility.AccessibilityEvent
import android.view.accessibility.AccessibilityNodeInfo
import java.util.concurrent.CountDownLatch
import java.util.concurrent.TimeUnit
import java.util.concurrent.atomic.AtomicReference

class AutomaticPairingCode private constructor() {
    private val code = AtomicReference<String?>(null)
    private val latch = CountDownLatch(1)

    fun await(timeout: Long, unit: TimeUnit): String? {
        latch.await(timeout, unit)
        return code.get()
    }

    fun cancel() {
        code.set(null)
        latch.countDown()
    }

    internal fun publish(value: String) {
        if (value.matches(Regex("\\d{6}")) &&
            code.compareAndSet(null, value)) {
            latch.countDown()
        }
    }

    companion object {
        @Volatile private var active: AutomaticPairingCode? = null

        fun begin(): AutomaticPairingCode =
            AutomaticPairingCode().also { active = it }

        internal fun capture(value: String) {
            active?.publish(value)
        }

        fun finish(session: AutomaticPairingCode) {
            session.cancel()
            if (active === session) active = null
        }
    }
}

class AdbPairingAccessibilityService : AccessibilityService() {
    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        if (event?.packageName?.toString() != "com.android.settings") return

        val root = rootInActiveWindow ?: return
        try {
            scan(root)
        } finally {
            root.recycle()
        }
    }

    private fun scan(node: AccessibilityNodeInfo) {
        extract(node.text?.toString().orEmpty())
            ?.let(AutomaticPairingCode::capture)

        extract(node.contentDescription?.toString().orEmpty())
            ?.let(AutomaticPairingCode::capture)

        for (index in 0 until node.childCount) {
            val child = node.getChild(index) ?: continue
            try {
                scan(child)
            } finally {
                child.recycle()
            }
        }
    }

    private fun extract(value: String): String? =
        Regex("""(?<!\d)\d{6}(?!\d)""").find(value)?.value

    override fun onInterrupt() = Unit
}


====================================================================================================
FILE: manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
====================================================================================================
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


MISSING FILES:
none
