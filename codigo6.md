❯ >....                                                                                                
t.java

printf '\n===== SERVER LAUNCHER TESTS =====\n'
sed -n '1,380p' ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java

printf '\n===== RUNTIME TESTS =====\n'
sed -n '1,300p' ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java

printf '\n===== ALL START OPERATION CALL SITES =====\n'
rg -n -C 4 'getStartOperation\(\)|\.execute\(.*CancellationSignal|startOperation\.execute|ShizukuStartOperation' ext manager

printf '\n===== AUTOSTART EXECUTION GATE =====\n'
rg -n -C 5 'tryBeginOperation|finishOperation|class AutostartExecutionGate|EXTERNAL_BINDER_AVAILABLE' ext/features/autostart/src/main

printf '\n===== STARTER PROTOCOL AND CANCELLATION =====\n'
rg -n -C 5 'starter|shell:|exec:|OperationCanceledException|throwIfCanceled|setOnCancelListener|read\(|write\(' ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb

===== DEFAULT ADB SERVER LAUNCHER =====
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

===== AUTHENTICATED CONNECTION =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AuthenticatedAdbConnection.java
5-
6-/**
7- * An authenticated ADB transport whose socket remains open for server launch.
8- */
9:public interface AuthenticatedAdbConnection extends AutoCloseable {
10-
11-    InputStream getInputStream();
12-
13-    OutputStream getOutputStream();
14-
15-    int getMaxData();
16-
17-    @Override
18:    void close();
19-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAuthenticatedAdbConnection.java
9-
10-/**
11- * Owns the socket and streams after a successful ADB authentication handshake.
12- */
13:public final class SocketAuthenticatedAdbConnection
14-        implements AuthenticatedAdbConnection {
15-
16-    private final Socket socket;
17-    private final InputStream input;
--
45-        return maxData;
46-    }
47-
48-    @Override
49:    public void close() {
50-        if (closed.compareAndSet(false, true)) {
51-            try {
52-                socket.close();
53-            } catch (IOException ignored) {

===== CLASSIC TCP AUTHENTICATOR =====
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

===== WIRELESS TLS AUTHENTICATOR =====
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

===== START OPERATION TESTS =====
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


===== SERVER LAUNCHER TESTS =====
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

===== RUNTIME TESTS =====
package dev.dspaula.ext.runtime;

import org.junit.Test;

import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
import dev.dspaula.ext.runtime.shizuku.ShizukuState;
import dev.dspaula.ext.runtime.start.ShizukuStartOperation;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertSame;
import static org.junit.Assert.fail;

public class ShizukuRuntimeTest {

    @Test
    public void failedCloseCanBeRetried() {
        FakeShizukuClient client = new FakeShizukuClient();
        client.failNextClose = true;
        ShizukuStartOperation operation = cancellation -> null;
        ShizukuRuntime runtime = new ShizukuRuntime(client, operation);

        try {
            runtime.close();
            fail("Expected close failure");
        } catch (IllegalStateException expected) {
            assertEquals("close failed", expected.getMessage());
        }

        assertSame(client, runtime.getShizukuClient());
        assertSame(operation, runtime.getStartOperation());
        assertEquals(1, client.closeCalls);

        runtime.close();

        assertEquals(2, client.closeCalls);
        assertAccessRejected(runtime);
    }

    @Test
    public void successfulCloseIsIdempotent() {
        FakeShizukuClient client = new FakeShizukuClient();
        ShizukuRuntime runtime = new ShizukuRuntime(
                client, cancellation -> null);

        runtime.close();
        runtime.close();

        assertEquals(1, client.closeCalls);
        assertAccessRejected(runtime);
    }

    private static void assertAccessRejected(ShizukuRuntime runtime) {
        try {
            runtime.getShizukuClient();
            fail("Expected closed runtime to reject access");
        } catch (IllegalStateException expected) {
            assertNotNull(expected.getMessage());
        }

        try {
            runtime.getStartOperation();
            fail("Expected closed runtime to reject access");
        } catch (IllegalStateException expected) {
            assertNotNull(expected.getMessage());
        }
    }

    private static final class FakeShizukuClient implements ShizukuClient {

        int closeCalls;
        boolean failNextClose;

        @Override
        public void start() {
        }

        @Override
        public ShizukuState getState() {
            return ShizukuState.UNAVAILABLE;
        }

        @Override
        public boolean isBinderAlive() {
            return false;
        }

        @Override
        public int checkSelfPermission() {
            return -1;
        }

        @Override
        public int getUid() {
            return -1;
        }

        @Override
        public int getVersion() {
            return -1;
        }

        @Override
        public void requestPermission(int requestCode) {
        }

        @Override
        public boolean shouldShowRequestPermissionRationale() {
            return false;
        }

        @Override
        public void addListener(Listener listener) {
        }

        @Override
        public boolean removeListener(Listener listener) {
            return false;
        }

        @Override
        public void close() {
            closeCalls++;
            if (failNextClose) {
                failNextClose = false;
                throw new IllegalStateException("close failed");
            }
        }
    }
}

===== ALL START OPERATION CALL SITES =====
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md
422-únicamente de la configuración Gradle.
423-
424-## 9. Orquestación de la operación de inicio
425-
426:`ShizukuStartOperation` será responsable de coordinar el inicio completo:
427-
428-1. Consultar si el Binder ya está disponible.
429-2. Leer la configuración de transporte, incluido el modo TCP y el último
430-   puerto autenticado.
--
536-- La aplicación independiente `:ext:app`, la identidad de paquete, la
537-  compatibilidad pública, la ABI y el empaquetado.
538-
539-ADR 0005 no sustituye los contratos de ADR 0004. Se mantienen sus decisiones
540:sobre `StartResult`, `OperationError`, `ShizukuStartOperation`, confirmación
541-del Binder, cancelación, timeouts y clasificación de errores. Este documento
542-detalla la implementación ADB y la distribución del servidor dentro del
543-alcance que ADR 0004 le asignó.
544-

ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java
4-
5-import java.util.Objects;
6-
7-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
8:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
9-
10-/**
11- * Owns the lifecycle of the composed Shizuku runtime.
12- */
13-public final class ShizukuRuntime implements AutoCloseable {
14-
15-    private final ShizukuClient shizukuClient;
16:    private final ShizukuStartOperation startOperation;
17-
18-    private boolean closed;
19-
20-    ShizukuRuntime(
21-            @NonNull ShizukuClient shizukuClient,
22:            @NonNull ShizukuStartOperation startOperation) {
23-        this.shizukuClient = Objects.requireNonNull(shizukuClient);
24-        this.startOperation = Objects.requireNonNull(startOperation);
25-    }
26-
--
30-        return shizukuClient;
31-    }
32-
33-    @NonNull
34:    public ShizukuStartOperation getStartOperation() {
35-        ensureOpen();
36-        return startOperation;
37-    }
38-

ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md
23-
24-- La aplicación es propietaria de la instancia compartida de
25-  ShizukuClient.
26-- ShizukuClient observa el Binder y el estado de permisos.
27:- ShizukuStartOperation ejecuta una operación completa de inicio.
28-- El componente Autostart decide cuándo solicitar el inicio.
29-- WorkManager ejecuta el trabajo y administra los reintentos.
30-- FeatureRegistry administra registros de features, no inicia ni activa
31-  operaciones.
32-
33:ShizukuStartOperation no debe cerrar ni apropiarse del ciclo de vida
34-de la instancia compartida de ShizukuClient.
35-
36-## 2. Contrato StartResult
37-
--
74-La clasificación entre fallo temporal y permanente corresponde a la
75-operación de inicio, con información suficiente para que WorkManager
76-decida si reintenta.
77-
78:## 3. Contrato ShizukuStartOperation
79-
80:La interfaz ShizukuStartOperation pertenecerá a:
81-
82-    ext/runtime/start/
83-
84-Su responsabilidad será ejecutar una operación completa de inicio:

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
17-import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
18-import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
19-
20-/** Coordinates transport selection, ADB authentication, server launch and Binder confirmation. */
21:public final class NetworkShizukuStartOperation implements ShizukuStartOperation {
22-
23-    private static final int TCP_PROBE_TIMEOUT_MILLIS = 2_000;
24-    private static final long BINDER_TIMEOUT_MILLIS = 15_000;
25-    private static final long BINDER_POLL_INTERVAL_MILLIS = 50;
--
30-    private final AdbServerLauncher serverLauncher;
31-    private final String tcpHost;
32-    private final WirelessDebuggingPreparer wirelessDebuggingPreparer;
33-
34:    public NetworkShizukuStartOperation(
35-            @NonNull ShizukuClient shizukuClient,
36-            @NonNull NetworkTransportSelector transportSelector,
37-            @NonNull AdbTransportAuthenticator authenticator,
38-            @NonNull AdbServerLauncher serverLauncher,
--
40-        this(shizukuClient, transportSelector, authenticator, serverLauncher,
41-                tcpHost, cancellationSignal -> { });
42-    }
43-
44:    public NetworkShizukuStartOperation(
45-            @NonNull ShizukuClient shizukuClient,
46-            @NonNull NetworkTransportSelector transportSelector,
47-            @NonNull AdbTransportAuthenticator authenticator,
48-            @NonNull AdbServerLauncher serverLauncher,

ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java
14-import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
15-import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
16-import dev.dspaula.ext.runtime.ShizukuRuntime;
17-import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
18:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
19-import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
20-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
21-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
22-
--
42-        executionGate = new AutostartExecutionGate();
43-
44-        operationProvider = new AutostartOperationProvider() {
45-            @Override
46:            public ShizukuStartOperation getStartOperation() {
47:                return getOrCreateRuntime().getStartOperation();
48-            }
49-        };
50-
51-        workerFactory = new AutostartWorkerFactory(

ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md
105-una única condición global que descarte transportes independientes.
106-
107-### 3.3. Operación de inicio
108-
109:`ShizukuStartOperation` conservará el contrato de ADR 0004.
110-
111-Si no existe un transporte utilizable, la operación devolverá un
112-`StartResult` estructurado con el `OperationError` correspondiente.
113-
--
202-| Clase o componente | Cobertura relevante |
203-| --- | --- |
204-| `ShizukuRuntimeTest` | Cierre idempotente y reintento después de un fallo de cierre |
205-| `ShizukuClientImplTest` | Registro y eliminación de callbacks, cambios de Binder, permisos, recuperación y aislamiento de errores de listeners |
206:| `NetworkShizukuStartOperationTest` | Inicio TCP sin NSD, resultado estructurado sin transportes, confirmación Binder, autenticación, cierre de conexión y cancelación |
207:| `ShizukuStartOperationTest` | Propagación de la señal de cancelación y resultado de la operación |
208-| `DefaultAdbServerLauncherTest` | Comando de lanzamiento, rutas, escape de argumentos, cancelación y propiedad de la conexión |
209-| `SocketAdbTransportAuthenticatorTest` | Autenticación RSA mediante firma y envío de clave pública |
210-| `AdbIdentityTest` y `AdbPublicKeyEncoderTest` | Persistencia de identidad, protección frente a ciphertext modificado, estructura de clave ADB y validaciones |
211-| `AdbMessageTest`, `AdbPacketStreamTest` y `AdbStreamClientTest` | Codificación, límites, integridad, lectura fragmentada, handshake, identificadores y cancelación |

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
54- *
55- * <p>The operation executes synchronously on the calling worker thread.
56- * It must not perform unbounded waits or return a null result.</p>
57- */
58:public interface ShizukuStartOperation {
59-
60-    /**
61-     * Executes the complete start operation.
62-     *

ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java
5-/**
6- * Evaluates which network transports are eligible for a Shizuku start attempt.
7- *
8- * <p>This policy does not connect, authenticate, pair or launch the server.
9: * The shared ShizukuStartOperation performs those operations.</p>
10- */
11-public final class NetworkTransportPolicy {
12-
13-    private NetworkTransportPolicy() {

ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
12-import dev.dspaula.ext.features.network.SharedPreferencesNetworkPreferences;
13-import dev.dspaula.ext.features.network.SocketTcpEndpointProbe;
14-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
15-import dev.dspaula.ext.runtime.shizuku.ShizukuClientImpl;
16:import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
17:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
18-import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
19-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
20-import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
21-import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
--
91-                new CompositeAdbTransportAuthenticator(
92-                        classicAuthenticator,
93-                        wirelessAuthenticator);
94-
95:        ShizukuStartOperation startOperation =
96:                new NetworkShizukuStartOperation(
97-                        shizukuClient,
98-                        transportSelector,
99-                        authenticator,
100-                        new DefaultAdbServerLauncher(applicationContext),

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
141-            // Una solicitud manual elimina la supresión por parada manual
142-            // y cancela cualquier trabajo automático pendiente.
143-            composition.getAutostartController().onManualStartRequested()
144-
145:            val operation = composition.getRuntime().getStartOperation()
146-            val dialog = MaterialAlertDialogBuilder(this)
147-                .setTitle(R.string.experimental_network_start_title)
148-                .setMessage(R.string.experimental_network_start_progress)
149-                .setNegativeButton(android.R.string.cancel) { _, _ ->

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
9-import dev.dspaula.ext.core.start.StartResult;
10-
11-import static org.junit.Assert.assertSame;
12-
13:public class ShizukuStartOperationTest {
14-
15-    @Test
16-    public void implementationReceivesCancellationSignalAndReturnsItsResult() {
17-        CancellationSignal cancellationSignal = new CancellationSignal();
18-        StartResult expected = StartResult.started();
19-
20:        ShizukuStartOperation operation = new ShizukuStartOperation() {
21-            @Override
22-            public StartResult execute(
23-                    @NonNull CancellationSignal receivedSignal) {
24-                assertSame(cancellationSignal, receivedSignal);

ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java
3-import org.junit.Test;
4-
5-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
6-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
7:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
8-
9-import static org.junit.Assert.assertEquals;
10-import static org.junit.Assert.assertNotNull;
11-import static org.junit.Assert.assertSame;
--
16-    @Test
17-    public void failedCloseCanBeRetried() {
18-        FakeShizukuClient client = new FakeShizukuClient();
19-        client.failNextClose = true;
20:        ShizukuStartOperation operation = cancellation -> null;
21-        ShizukuRuntime runtime = new ShizukuRuntime(client, operation);
22-
23-        try {
24-            runtime.close();
--
27-            assertEquals("close failed", expected.getMessage());
28-        }
29-
30-        assertSame(client, runtime.getShizukuClient());
31:        assertSame(operation, runtime.getStartOperation());
32-        assertEquals(1, client.closeCalls);
33-
34-        runtime.close();
35-
--
58-            assertNotNull(expected.getMessage());
59-        }
60-
61-        try {
62:            runtime.getStartOperation();
63-            fail("Expected closed runtime to reject access");
64-        } catch (IllegalStateException expected) {
65-            assertNotNull(expected.getMessage());
66-        }

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java
5-/**
6- * Coordinates Autostart preferences, boot events and persistent scheduling.
7- *
8- * <p>Server startup and retry execution belong to the scheduled Worker,
9: * which delegates startup to the shared ShizukuStartOperation.</p>
10- */
11-public final class AutostartController {
12-
13-    private final AutostartPreferences preferences;

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java
13-import java.util.concurrent.atomic.AtomicBoolean;
14-
15-import dev.dspaula.ext.core.result.OperationError;
16-import dev.dspaula.ext.core.start.StartResult;
17:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
18-
19-/**
20- * Executes one bounded Autostart attempt on a WorkManager background thread.
21- *
--
82-                signal.cancel();
83-                return Result.failure();
84-            }
85-
86:            ShizukuStartOperation operation = Objects.requireNonNull(
87:                    operationProvider.getStartOperation(),
88-                    "Autostart operation provider returned null");
89-
90-            StartResult startResult = Objects.requireNonNull(
91-                    operation.execute(signal),
92:                    "ShizukuStartOperation returned null");
93-
94-            if (isStopped() || stopRequested.get() || signal.isCanceled()
95-                    || startResult.getStatus() == StartResult.Status.CANCELLED) {
96-                if (!isStopped()) {

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java
1-package dev.dspaula.ext.features.autostart;
2-
3-import androidx.annotation.NonNull;
4-
5:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
6-
7-/**
8- * Supplies the application-owned Shizuku start operation.
9- *
--
12- */
13-public interface AutostartOperationProvider {
14-
15-    @NonNull
16:    ShizukuStartOperation getStartOperation();
17-}

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
34-import static org.junit.Assert.*;
35-
36-@RunWith(RobolectricTestRunner.class)
37-@Config(sdk = 35)
38:public class NetworkShizukuStartOperationTest {
39-
40-    @Test
41-    public void tcpStartsShizukuWhenNsdIsUnavailable() {
42-        FakeClient client = new FakeClient();
--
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
--
98-                        },
99-                        launcher,
100-                        "127.0.0.1");
101-
102:        StartResult result = operation.execute(new CancellationSignal());
103-
104-        assertEquals(StartResult.Status.STARTED, result.getStatus());
105-        assertEquals(1, authenticationCount[0]);
106-        assertEquals(1, launcher.launchCount);
--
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
--
155-                        },
156-                        launcher,
157-                        "127.0.0.1");
158-
159:        StartResult result = operation.execute(new CancellationSignal());
160-
161-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
162-        assertNotNull(result.getError());
163-        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
--
187-        FakeClient client = new FakeClient();
188-        FakeConnection connection = new FakeConnection();
189-        FakeLauncher launcher = new FakeLauncher(client);
190-
191:        NetworkShizukuStartOperation operation = createOperation(
192-                client,
193-                (candidate, signal) -> connection,
194-                launcher);
195-
196:        StartResult result = operation.execute(new CancellationSignal());
197-
198-        assertEquals(StartResult.Status.STARTED, result.getStatus());
199-        assertEquals(1, launcher.launchCount);
200-        assertEquals(1, connection.closeCount);
--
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
222:        StartResult result = operation.execute(new CancellationSignal());
223-
224-        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
225-        assertEquals(0, launcher.launchCount);
226-        assertEquals(0, connection.closeCount);
--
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
242:        StartResult result = operation.execute(new CancellationSignal());
243-
244-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
245-        assertEquals("ADB_AUTH_FAILED", result.getError().getCode());
246-        assertEquals(0, launcher.launchCount);
--
252-        FakeLauncher launcher = new FakeLauncher(client);
253-        CancellationSignal cancellation = new CancellationSignal();
254-        cancellation.cancel();
255-
256:        NetworkShizukuStartOperation operation = createOperation(
257-                client,
258-                (candidate, signal) -> {
259-                    fail("Authentication must not run after cancellation");
260-                    return new FakeConnection();
--
278-            throw new AdbOperationException(
279-                    "ADB_SERVER_LAUNCH_FAILED", "Shell launch failed", true);
280-        };
281-
282:        NetworkShizukuStartOperation operation = createOperation(
283-                client,
284-                (candidate, signal) -> connection,
285-                failingLauncher);
286-
287:        StartResult result = operation.execute(new CancellationSignal());
288-
289-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
290-        assertEquals("ADB_SERVER_LAUNCH_FAILED", result.getError().getCode());
291-        assertEquals(1, connection.closeCount);
--
309-
310-        NetworkTransportSelector selector = createSelector(
311-                true, true, (host, port, timeout, signal) -> true, mdns);
312-
313:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
314-                client, selector,
315-                (candidate, signal) -> {
316-                    assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
317-                            candidate.getTransport());
--
319-                },
320-                launcher, "127.0.0.1",
321-                signal -> prepareCount[0]++);
322-
323:        StartResult result = operation.execute(new CancellationSignal());
324-
325-        assertEquals(StartResult.Status.STARTED, result.getStatus());
326-        assertEquals(0, prepareCount[0]);
327-        assertEquals(0, discoveryCount[0]);
--
343-
344-        NetworkTransportSelector selector = createSelector(
345-                true, true, (host, port, timeout, signal) -> true, mdns);
346-
347:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
348-                client, selector,
349-                (candidate, signal) -> {
350-                    if (candidate.getTransport()
351-                            == NetworkTransportSelector.Transport.TCP_CLASSIC) {
--
363-                },
364-                launcher, "127.0.0.1",
365-                signal -> events.add("prepare"));
366-
367:        StartResult result = operation.execute(new CancellationSignal());
368-
369-        assertEquals(StartResult.Status.STARTED, result.getStatus());
370-        assertEquals(4, events.size());
371-        assertEquals("tcp-auth", events.get(0));
--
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
404:        StartResult result = operation.execute(new CancellationSignal());
405-
406-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
407-        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
408-        assertEquals(0, prepareCount[0]);
--
425-                        Collections.singletonList(
426-                                new AdbMdnsDiscovery.Endpoint("192.168.1.40", 45679)),
427-                        () -> { }));
428-
429:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
430-                client, selector,
431-                (candidate, signal) -> {
432-                    authenticationCount[0]++;
433-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
--
436-                },
437-                launcher, "127.0.0.1",
438-                signal -> prepareCount[0]++);
439-
440:        StartResult result = operation.execute(new CancellationSignal());
441-
442-        assertEquals(StartResult.Status.STARTED, result.getStatus());
443-        assertEquals(1, prepareCount[0]);
444-        assertEquals(1, authenticationCount[0]);
--
460-                        Collections.singletonList(
461-                                new AdbMdnsDiscovery.Endpoint("192.168.1.50", 45680)),
462-                        () -> discoveryCount[0]++));
463-
464:        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
465-                client, selector,
466-                (candidate, signal) -> {
467-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
468-                            candidate.getTransport());
--
473-                    throw new AdbOperationException(
474-                            "ADB_WIFI_ENABLE_FAILED", "Could not enable Wireless", true);
475-                });
476-
477:        StartResult result = operation.execute(new CancellationSignal());
478-
479-        assertEquals(StartResult.Status.STARTED, result.getStatus());
480-        assertEquals(1, discoveryCount[0]);
481-        assertEquals(1, launcher.launchCount);
--
527-            }
528-        };
529-    }
530-
531:    private static NetworkShizukuStartOperation createOperation(
532-            FakeClient client,
533-            AdbTransportAuthenticator authenticator,
534-            AdbServerLauncher launcher) {
535-
--
563-
564-        NetworkTransportSelector selector = new NetworkTransportSelector(
565-                preferences, availability, probe, mdns);
566-
567:        return new NetworkShizukuStartOperation(
568-                client, selector, authenticator, launcher, "127.0.0.1");
569-    }
570-
571-    private static final class FakeClient implements ShizukuClient {

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java
6- * Policy contract for starting Shizuku automatically after device boot.
7- *
8- * <p>This policy belongs to Autostart. It does not execute ADB operations,
9- * launch the server or observe Binder state. The feature delegates the actual
10: * start sequence to the shared ShizukuStartOperation contract.</p>
11- *
12- * <p>Autostart is evaluated only after BOOT_COMPLETED and user unlock.
13- * A manual stop suppresses automatic starts across subsequent reboots.
14- * Explicitly enabling Autostart again must clear the manual-stop marker.</p>
--
88-     *
89-     * <p>Only RETRYABLE_FAILURE may be retried. Successful outcomes,
90-     * permanent failures and explicit cancellations terminate the cycle.</p>
91-     *
92:     * @param status result status returned by ShizukuStartOperation
93-     * @param completedAttempts number of attempts already executed
94-     */
95-    public static boolean shouldRetry(
96-            StartResult.Status status,

ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
22-import java.util.concurrent.CountDownLatch;
23-import java.util.concurrent.TimeUnit;
24-
25-import dev.dspaula.ext.core.start.StartResult;
26:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
27-
28-import static org.junit.Assert.*;
29-
30-@RunWith(RobolectricTestRunner.class)
--
38-    public void setUp() {
39-        context = RuntimeEnvironment.getApplication();
40-    }
41-
42:    private void initialize(ShizukuStartOperation operation) {
43-        AutostartWorkerFactory factory = new AutostartWorkerFactory(
44-                () -> operation);
45-
46-        Configuration configuration = new Configuration.Builder()
--
103-            throws Exception {
104-        CountDownLatch operationStarted = new CountDownLatch(1);
105-        CountDownLatch signalCancelled = new CountDownLatch(1);
106-
107:        ShizukuStartOperation operation = signal -> {
108-            operationStarted.countDown();
109-
110-            while (!signal.isCanceled()) {
111-                try {

===== AUTOSTART EXECUTION GATE =====
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java
61-            signal.cancel();
62-            return Result.failure();
63-        }
64-
65-        AutostartExecutionGate.Decision decision =
66:                executionGate.tryBeginOperation();
67-
68:        if (decision == AutostartExecutionGate.Decision.EXTERNAL_BINDER_AVAILABLE) {
69-            return Result.success();
70-        }
71-
72-        if (decision == AutostartExecutionGate.Decision.OPERATION_IN_PROGRESS) {
73-            StartResult busy = StartResult.retryableFailure(
--
100-                return Result.failure();
101-            }
102-
103-            return mapResult(startResult, getRunAttemptCount());
104-        } finally {
105:            executionGate.finishOperation();
106-        }
107-    }
108-
109-    @Override
110-    public void onStopped() {

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java
5- * availability.
6- *
7- * <p>The application composition must inject the same instance into the
8- * controller and WorkerFactory.</p>
9- */
10:public final class AutostartExecutionGate {
11-
12-    public enum Decision {
13-        START,
14:        EXTERNAL_BINDER_AVAILABLE,
15-        OPERATION_IN_PROGRESS
16-    }
17-
18-    private boolean operationRunning;
19-    private boolean externalBinderAvailable;
20-
21:    public synchronized Decision tryBeginOperation() {
22-        if (externalBinderAvailable) {
23:            return Decision.EXTERNAL_BINDER_AVAILABLE;
24-        }
25-
26-        if (operationRunning) {
27-            return Decision.OPERATION_IN_PROGRESS;
28-        }
29-
30-        operationRunning = true;
31-        return Decision.START;
32-    }
33-
34:    public synchronized void finishOperation() {
35-        operationRunning = false;
36-    }
37-
38-    /**
39-     * Marks Binder as externally available only when no own startup

===== STARTER PROTOCOL AND CANCELLATION =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
1-package dev.dspaula.ext.runtime.start.adb;
2-
3-import android.os.Build;
4-import android.os.CancellationSignal;
5:import android.os.OperationCanceledException;
6-
7-import androidx.annotation.NonNull;
8-
9-import java.io.IOException;
10-import java.net.InetSocketAddress;
--
108-        boolean authenticated = false;
109-
110-        CancellationSignal.OnCancelListener cancelListener = () -> closeQuietly(socket);
111-
112-        try {
113:            cancellationSignal.throwIfCanceled();
114:            cancellationSignal.setOnCancelListener(cancelListener);
115:            cancellationSignal.throwIfCanceled();
116-
117-            socket.connect(
118-                    new InetSocketAddress(host, port),
119-                    CONNECT_TIMEOUT_MILLIS);
120-            socket.setSoTimeout(READ_TIMEOUT_MILLIS);
--
124-                    new AdbPacketReader(socket.getInputStream());
125-            AdbPacketWriter plainWriter =
126-                    new AdbPacketWriter(socket.getOutputStream());
127-
128-            // Initial ADB greeting. The wireless daemon answers with A_STLS.
129:            plainWriter.write(new AdbMessage(
130-                    AdbProtocol.A_CNXN,
131-                    AdbProtocol.A_VERSION,
132-                    AdbProtocol.A_MAXDATA,
133-                    "host::"));
134-
--
139-                throw protocolFailure(
140-                        "The Wireless TLS endpoint did not request an A_STLS upgrade.");
141-            }
142-
143-            // Accept the TLS upgrade before wrapping the existing TCP socket.
144:            plainWriter.write(new AdbMessage(
145-                    AdbProtocol.A_STLS,
146-                    AdbProtocol.A_STLS_VERSION,
147-                    0,
148-                    new byte[0]));
149-
150-            tlsSocket = tlsSocketFactory.create(socket, host, port);
151-            tlsSocket.setSoTimeout(READ_TIMEOUT_MILLIS);
152-            tlsSocket.setTcpNoDelay(true);
153-            tlsSocket.startHandshake();
154-
155:            cancellationSignal.throwIfCanceled();
156-
157-            // The authenticated ADB connection banner is inside the TLS channel.
158-            AdbPacketReader tlsReader =
159-                    new AdbPacketReader(tlsSocket.getInputStream());
160-
--
178-                    new SocketAuthenticatedAdbConnection(tlsSocket, maxData);
179-
180-            authenticated = true;
181-            return connection;
182-
183:        } catch (OperationCanceledException exception) {
184-            throw exception;
185-
186-        } catch (SSLException exception) {
187-            if (cancellationSignal.isCanceled()) {
188:                throw new OperationCanceledException(
189-                        "ADB Wireless TLS authentication was cancelled.");
190-            }
191-
192-            if (isCertificateUnknown(exception)) {
193-                throw new AdbOperationException(
--
207-        } catch (AdbOperationException exception) {
208-            throw exception;
209-
210-        } catch (IOException exception) {
211-            if (cancellationSignal.isCanceled()) {
212:                throw new OperationCanceledException(
213-                        "ADB Wireless TLS authentication was cancelled.");
214-            }
215-
216-            throw new AdbOperationException(
217-                    "ADB_TLS_CONNECTION_FAILED",
218-                    "Could not establish the authenticated Wireless TLS connection.",
219-                    true,
220-                    exception);
221-
222-        } finally {
223:            cancellationSignal.setOnCancelListener(null);
224-
225-            if (!authenticated) {
226-                if (tlsSocket != null) {
227-                    closeQuietly(tlsSocket);
228-                } else {
--
233-    }
234-
235-    private static AdbMessage readRequired(
236-            AdbPacketReader reader,
237-            CancellationSignal cancellationSignal) throws IOException {
238:        cancellationSignal.throwIfCanceled();
239-
240:        AdbMessage message = reader.read();
241-
242:        cancellationSignal.throwIfCanceled();
243-
244-        if (message == null) {
245-            throw new IOException("ADB peer closed the connection during TLS negotiation");
246-        }
247-        return message;

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java
1-package dev.dspaula.ext.runtime.start.adb;
2-
3-import android.content.Context;
4-import android.content.pm.ApplicationInfo;
5-import android.os.CancellationSignal;
6:import android.os.OperationCanceledException;
7-
8-import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
9-import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
10-import dev.dspaula.ext.runtime.start.adb.protocol.AdbStreamClient;
11-
--
35-            CancellationSignal cancellationSignal) throws AdbOperationException {
36-        Objects.requireNonNull(connection, "connection");
37-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
38-
39-        if (cancellationSignal.isCanceled()) {
40:            throw new OperationCanceledException("ADB server launch canceled");
41-        }
42-
43-        String service = buildService(context.getApplicationInfo());
44-
45-        try {
--
50-                    connection.getMaxData());
51-
52-            stream.execute(service, cancellationSignal, data -> {
53-                // Server startup output is intentionally not retained.
54-            });
55:        } catch (OperationCanceledException e) {
56-            throw e;
57-        } catch (IOException | IllegalArgumentException e) {
58-            throw new AdbOperationException(
59-                    ERROR_CODE,
60-                    "Unable to launch the Shizuku server through ADB",
--
74-        }
75-
76-        String library = new File(
77-                applicationInfo.nativeLibraryDir, SHIZUKU_LIBRARY).getAbsolutePath();
78-
79:        return "shell:" + shellQuote(library)
80-                + " --apk=" + shellQuote(applicationInfo.sourceDir);
81-    }
82-
83-    private static String shellQuote(String value) {
84-        return "'" + value.replace("'", "'\\''") + "'";

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java
86-            }
87-        };
88-        boolean authenticated = false;
89-
90-        try {
91:            cancellationSignal.throwIfCanceled();
92:            cancellationSignal.setOnCancelListener(cancelListener);
93:            cancellationSignal.throwIfCanceled();
94-
95-            socket.connect(
96-                    new InetSocketAddress(candidate.getHost(), candidate.getPort()),
97-                    connectTimeoutMillis);
98-            socket.setSoTimeout(readTimeoutMillis);
99-            socket.setTcpNoDelay(true);
100-
101-            AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
102-            AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
103-
104:            writer.write(new AdbMessage(
105-                    AdbProtocol.A_CNXN,
106-                    AdbProtocol.A_VERSION,
107-                    AdbProtocol.A_MAXDATA,
108-                    HOST_BANNER));
109-
--
131-                        "The ADB challenge could not be signed.",
132-                        false,
133-                        exception);
134-            }
135-
136:            writer.write(new AdbMessage(
137-                    AdbProtocol.A_AUTH,
138-                    AdbProtocol.ADB_AUTH_SIGNATURE,
139-                    0,
140-                    signature));
141-
--
148-            }
149-
150-            // A second TOKEN means the signature was not accepted. Send the
151-            // public key so Android can display its authorization prompt.
152-            requireAuthToken(response);
153:            writer.write(new AdbMessage(
154-                    AdbProtocol.A_AUTH,
155-                    AdbProtocol.ADB_AUTH_RSAPUBLICKEY,
156-                    0,
157-                    identity.publicKeyForAuthentication()));
158-
--
168-
169-            int maxData = validateConnection(response);
170-            authenticated = true;
171-            return new SocketAuthenticatedAdbConnection(socket, maxData);
172-
173:        } catch (android.os.OperationCanceledException exception) {
174-            throw new AdbOperationException(
175-                    "ADB_AUTHENTICATION_CANCELLED",
176-                    "ADB authentication was cancelled.",
177-                    true,
178-                    exception);
--
190-                    "ADB_CONNECTION_FAILED",
191-                    "Could not establish or complete the ADB TCP connection.",
192-                    true,
193-                    exception);
194-        } finally {
195:            cancellationSignal.setOnCancelListener(null);
196-            if (!authenticated) {
197-                try {
198-                    socket.close();
199-                } catch (IOException ignored) {
200-                    // Preserve the authentication failure.
--
205-
206-    private static AdbMessage readRequired(
207-            AdbPacketReader reader,
208-            CancellationSignal cancellationSignal)
209-            throws IOException, AdbOperationException {
210:        cancellationSignal.throwIfCanceled();
211:        AdbMessage message = reader.read();
212:        cancellationSignal.throwIfCanceled();
213-        if (message == null) {
214-            throw new IOException("ADB peer closed the connection during handshake");
215-        }
216-        return message;
217-    }

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketReader.java
19-
20-    public AdbPacketReader(InputStream input) {
21-        this.input = Objects.requireNonNull(input, "input");
22-    }
23-
24:    public AdbMessage read() throws IOException {
25-        byte[] header = new byte[AdbMessage.HEADER_LENGTH];
26-
27:        int first = input.read();
28-        if (first == -1) {
29-            return null;
30-        }
31-        header[0] = (byte) first;
32-
--
68-            int length,
69-            String part) throws IOException {
70-
71-        int total = 0;
72-        while (total < length) {
73:            int count = input.read(destination, offset + total, length - total);
74-            if (count == -1) {
75-                throw new EOFException(
76-                        "Truncated " + part + ": received " + total
77-                                + " of " + length + " bytes");
78-            }
79-            if (count == 0) {
80:                int value = input.read();
81-                if (value == -1) {
82-                    throw new EOFException(
83-                            "Truncated " + part + ": received " + total
84-                                    + " of " + length + " bytes");
85-                }

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient.java
1-package dev.dspaula.ext.runtime.start.adb.protocol;
2-
3-import android.os.CancellationSignal;
4:import android.os.OperationCanceledException;
5-
6-import java.io.IOException;
7-import java.util.Objects;
8-
9-/** Executes one service over an authenticated ADB transport. */
--
42-        if (service.isEmpty() || service.indexOf('\0') >= 0) {
43-            throw new IllegalArgumentException("Invalid ADB service name");
44-        }
45-        checkCanceled(cancellationSignal);
46-
47:        writer.write(new AdbMessage(AdbProtocol.A_OPEN, localId, 0, service));
48-
49-        int remoteId = 0;
50-        boolean opened = false;
51-        while (true) {
52-            checkCanceled(cancellationSignal);
53:            AdbMessage message = reader.read();
54-            if (message == null) {
55-                throw new IOException("ADB transport closed before stream completion");
56-            }
57-
58-            int command = message.getCommand();
--
74-                byte[] data = message.getData();
75-                if (data.length > maxData) {
76-                    throw new IOException("ADB stream packet exceeds negotiated maxData");
77-                }
78-                outputListener.onOutput(data);
79:                writer.write(new AdbMessage(
80-                        AdbProtocol.A_OKAY, localId, remoteId, new byte[0]));
81-                continue;
82-            }
83-
84-            if (command == AdbProtocol.A_CLSE) {
85-                if (message.getArg0() <= 0 || message.getArg1() != localId
86-                        || (opened && message.getArg0() != remoteId)) {
87-                    throw new IOException("Unexpected ADB CLSE packet");
88-                }
89:                writer.write(new AdbMessage(
90-                        AdbProtocol.A_CLSE, localId, message.getArg0(), new byte[0]));
91-                return;
92-            }
93-
94-            throw new IOException("Unexpected ADB stream command: 0x"
--
96-        }
97-    }
98-
99-    private static void checkCanceled(CancellationSignal signal) {
100-        if (signal.isCanceled()) {
101:            throw new OperationCanceledException("ADB stream operation canceled");
102-        }
103-    }
104-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketWriter.java
15-
16-    public AdbPacketWriter(OutputStream output) {
17-        this.output = Objects.requireNonNull(output, "output");
18-    }
19-
20:    public synchronized void write(AdbMessage message) throws IOException {
21-        Objects.requireNonNull(message, "message");
22-
23-        if (!message.isValid()) {
24-            throw new IOException("Refusing to write an invalid ADB message");
25-        }
26-
27:        output.write(message.toByteArray());
28-        output.flush();
29-    }
30-}
    ~/An/Shizuku_Molules    ext-experimental !24 ?13  
