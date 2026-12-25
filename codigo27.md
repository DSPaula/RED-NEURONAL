❯ cd /home/Fernando/Android/Shizuku_Molules || return 1

printf '\n===== 1. Identidad utilizada por ext:runtime =====\n'
rg -n -C 8 \
    'SharedAdbIdentity|publicKeyForAuthentication|SocketAdbTransportAuthenticator|AUTH_RSAPUBLICKEY' \
    ext manager/src/main

printf '\n===== 2. Identidad utilizada por Manager =====\n'
rg -n -C 6 \
    'ManagerAdbIdentity|PreferenceAdbKeyStore|adbPublicKey|class AdbKey|object AdbKey' \
    manager/src/main/java ext

printf '\n===== 3. Autenticación ADB y transporte =====\n'
rg -n -C 6 \
    'AdbProtocol\.AUTH|AUTH_TOKEN|AUTH_SIGNATURE|AUTH_RSAPUBLICKEY|publicKeyForAuthentication|authenticate|Authenticator' \
    ext/runtime manager/src/main/java

printf '\n===== 4. Archivos relevantes de ext:runtime =====\n'
rg --files ext/runtime | rg 'Identity|Authenticator|Adb|Transport|Starter'

===== 1. Identidad utilizada por ext:runtime =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SharedAdbIdentity.java
1-package dev.dspaula.ext.runtime.start.adb;
2-
3-import androidx.annotation.NonNull;
4-
5-import java.security.GeneralSecurityException;
6-
7-/** Shared ADB identity supplied by the application composition root. */
8:public interface SharedAdbIdentity {
9-    @NonNull
10-    byte[] signToken(@NonNull byte[] token) throws GeneralSecurityException;
11-
12-    @NonNull
13:    byte[] publicKeyForAuthentication();
14-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java
16-import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
17-import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;
18-
19-/**
20- * Performs the ADB classic TCP CNXN/AUTH handshake.
21- *
22- * Wireless TLS and A_STLS are deliberately not handled here.
23- */
24:public final class SocketAdbTransportAuthenticator
25-        implements AdbTransportAuthenticator {
26-
27-    private static final int DEFAULT_CONNECT_TIMEOUT_MILLIS = 5_000;
28-    private static final int DEFAULT_READ_TIMEOUT_MILLIS = 30_000;
29-    private static final String HOST_BANNER = "host::";
30-
31:    private final SharedAdbIdentity identity;
32-    private final int connectTimeoutMillis;
33-    private final int readTimeoutMillis;
34-
35:    public SocketAdbTransportAuthenticator(@NonNull SharedAdbIdentity identity) {
36-        this(identity,
37-                DEFAULT_CONNECT_TIMEOUT_MILLIS,
38-                DEFAULT_READ_TIMEOUT_MILLIS);
39-    }
40-
41:    public SocketAdbTransportAuthenticator(
42:            @NonNull SharedAdbIdentity identity,
43-            int connectTimeoutMillis,
44-            int readTimeoutMillis) {
45-        this.identity = Objects.requireNonNull(identity, "identity");
46-        if (connectTimeoutMillis <= 0 || readTimeoutMillis <= 0) {
47-            throw new IllegalArgumentException("Socket timeouts must be positive");
48-        }
49-        this.connectTimeoutMillis = connectTimeoutMillis;
50-        this.readTimeoutMillis = readTimeoutMillis;
--
147-                return new SocketAuthenticatedAdbConnection(socket, maxData);
148-            }
149-
150-            // A second TOKEN means the signature was not accepted. Send the
151-            // public key so Android can display its authorization prompt.
152-            requireAuthToken(response);
153-            writer.write(new AdbMessage(
154-                    AdbProtocol.A_AUTH,
155:                    AdbProtocol.ADB_AUTH_RSAPUBLICKEY,
156-                    0,
157:                    identity.publicKeyForAuthentication()));
158-
159-            response = readRequired(reader, cancellationSignal);
160-            if (response.getCommand() != AdbProtocol.A_CNXN) {
161-                if (response.getCommand() == AdbProtocol.A_STLS) {
162-                    throw protocolFailure(
163-                            "Unexpected A_STLS during classic ADB authentication.");
164-                }
165-                throw protocolFailure(

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbProtocol.java
15-    public static final int A_STLS = 0x534c5453;
16-
17-    public static final int A_VERSION = 0x01000000;
18-    public static final int A_MAXDATA = 4096;
19-    public static final int A_STLS_VERSION = 0x01000000;
20-
21-    public static final int ADB_AUTH_TOKEN = 1;
22-    public static final int ADB_AUTH_SIGNATURE = 2;
23:    public static final int ADB_AUTH_RSAPUBLICKEY = 3;
24-
25-    private AdbProtocol() {
26-        throw new AssertionError("No instances");
27-    }
28-}

manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
10-import androidx.annotation.RequiresApi
11-import androidx.core.content.edit
12-import org.bouncycastle.asn1.x500.X500Name
13-import org.bouncycastle.asn1.x509.SubjectPublicKeyInfo
14-import org.bouncycastle.cert.X509v3CertificateBuilder
15-import org.bouncycastle.operator.jcajce.JcaContentSignerBuilder
16-import rikka.core.ktx.unsafeLazy
17-import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity
18:import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity
19-import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder
20-import java.io.ByteArrayInputStream
21-import java.math.BigInteger
22-import java.net.Socket
23-import java.security.*
24-import java.security.cert.CertificateFactory
25-import java.security.cert.X509Certificate
26-import java.security.interfaces.RSAPrivateKey
--
35-import javax.crypto.spec.SecretKeySpec
36-import javax.net.ssl.SSLContext
37-import javax.net.ssl.SSLEngine
38-import javax.net.ssl.X509ExtendedKeyManager
39-import javax.net.ssl.X509ExtendedTrustManager
40-
41-private const val TAG = "AdbKey"
42-
43:class AdbKey(private val adbKeyStore: AdbKeyStore, name: String) : SharedAdbIdentity, AdbTlsIdentity {
44-
45-    companion object {
46-
47-        private const val ANDROID_KEYSTORE = "AndroidKeyStore"
48-        private const val ENCRYPTION_KEY_ALIAS = "_adbkey_encryption_key_"
49-        private const val ENCRYPTION_MODE_KEY = "adbkey_encryption_mode"
50-        private const val SOFTWARE_ENCRYPTION_KEY = "adbkey_software_key"
51-        private const val MODE_KEYSTORE = "keystore"
--
274-        } finally {
275-            encodedPrivateKey.fill(0)
276-        }
277-        return createdPrivateKey
278-    }
279-
280-    override fun signToken(token: ByteArray): ByteArray = sign(token)
281-
282:    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey
283-
284-    fun sign(data: ByteArray?): ByteArray {
285-        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
286-        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
287-        cipher.update(PADDING)
288-        return cipher.doFinal(data)
289-    }
290-

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
1-package moe.shizuku.manager.adb
2-
3-import android.util.Log
4:import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_RSAPUBLICKEY
5-import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_SIGNATURE
6-import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_TOKEN
7-import moe.shizuku.manager.adb.AdbProtocol.A_AUTH
8-import moe.shizuku.manager.adb.AdbProtocol.A_CLSE
9-import moe.shizuku.manager.adb.AdbProtocol.A_CNXN
10-import moe.shizuku.manager.adb.AdbProtocol.A_MAXDATA
11-import moe.shizuku.manager.adb.AdbProtocol.A_OKAY
12-import moe.shizuku.manager.adb.AdbProtocol.A_OPEN
--
67-
68-            message = read()
69-        } else if (message.command == A_AUTH) {
70-            if (message.command != A_AUTH && message.arg0 != ADB_AUTH_TOKEN) error("not A_AUTH ADB_AUTH_TOKEN")
71-            write(A_AUTH, ADB_AUTH_SIGNATURE, 0, key.sign(message.data))
72-
73-            message = read()
74-            if (message.command != A_CNXN) {
75:                write(A_AUTH, ADB_AUTH_RSAPUBLICKEY, 0, key.adbPublicKey)
76-                message = read()
77-            }
78-        }
79-
80-        if (message.command != A_CNXN) error("not A_CNXN")
81-    }
82-
83-    fun shellCommand(command: String, listener: ((ByteArray) -> Unit)?) {

manager/src/main/java/moe/shizuku/manager/adb/AdbProtocol.kt
13-
14-    const val A_VERSION = 0x01000000
15-    const val A_MAXDATA = 4096
16-
17-    const val A_STLS_VERSION = 0x01000000
18-
19-    const val ADB_AUTH_TOKEN = 1
20-    const val ADB_AUTH_SIGNATURE = 2
21:    const val ADB_AUTH_RSAPUBLICKEY = 3
22-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
17-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
18-import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
19-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
20-import dev.dspaula.ext.runtime.start.adb.PairingCodeProvider;
21-import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
22-import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
23-import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
24-import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
25:import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
26-import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;
27-
28-/**
29- * Creates the production runtime graph for Shizuku startup.
30- *
31- * The TCP host is deliberately explicit; this factory does not guess a
32- * loopback address, interface address or remote endpoint.
33- */
--
39-    private ShizukuRuntimeFactory() {
40-        throw new AssertionError("No instances");
41-    }
42-
43-    @NonNull
44-    public static ShizukuRuntime create(
45-            @NonNull Context context,
46-            @NonNull String tcpHost,
47:            @NonNull dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity identity) {
48-
49-        return create(context, tcpHost, identity, null);
50-    }
51-
52-    @NonNull
53-    public static ShizukuRuntime create(
54-            @NonNull Context context,
55-            @NonNull String tcpHost,
56:            @NonNull dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity identity,
57-            PairingCodeProvider pairingCodeProvider) {
58-
59-        Objects.requireNonNull(context, "context");
60-        Objects.requireNonNull(tcpHost, "tcpHost");
61-        Objects.requireNonNull(identity, "identity");
62-
63-        if (tcpHost.trim().isEmpty()) {
64-            throw new IllegalArgumentException("tcpHost must not be empty");
--
77-                                            Context.MODE_PRIVATE)),
78-                            new AndroidNetworkAvailability(applicationContext),
79-                            new SocketTcpEndpointProbe(),
80-                            new AndroidNsdMdnsDiscovery(applicationContext));
81-
82-        ShizukuClient shizukuClient = new ShizukuClientImpl();
83-
84-        AdbTransportAuthenticator classicAuthenticator =
85:                new SocketAdbTransportAuthenticator(identity);
86-
87-        AdbTransportAuthenticator wirelessAuthenticator;
88-        if (identity instanceof AdbTlsIdentity) {
89-            wirelessAuthenticator =
90-                    new SocketAdbWirelessTlsTransportAuthenticator(
91-                            (AdbTlsIdentity) identity);
92-        } else {
93-            wirelessAuthenticator = (candidate, signal) -> {

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java
3-import static org.junit.Assert.assertArrayEquals;
4-import static org.junit.Assert.assertEquals;
5-import static org.junit.Assert.assertNotNull;
6-import static org.junit.Assert.assertTrue;
7-
8-import android.os.CancellationSignal;
9-
10-import dev.dspaula.ext.features.network.NetworkTransportSelector;
11:import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
12-import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder;
13-import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
14-import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
15-import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
16-import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;
17-
18-import java.net.ServerSocket;
19-import java.net.Socket;
--
26-
27-import org.junit.Test;
28-import org.junit.runner.RunWith;
29-import org.robolectric.RobolectricTestRunner;
30-import org.robolectric.annotation.Config;
31-
32-@RunWith(RobolectricTestRunner.class)
33-@Config(sdk = 35)
34:public class SocketAdbTransportAuthenticatorTest {
35-
36-    @Test
37-    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
38-        TestIdentity identity = newIdentity();
39-        byte[] token = "adb-token-signature-path".getBytes("UTF-8");
40-
41-        try (ServerSocket server = new ServerSocket(0)) {
42-            Thread peer = new Thread(() -> {
--
83-            assertTrue(!peer.isAlive());
84-        }
85-    }
86-
87-    @Test
88-    public void sendsPublicKeyAfterSignatureIsNotAccepted() throws Exception {
89-        TestIdentity identity = newIdentity();
90-        byte[] token = "adb-token-public-key-path".getBytes("UTF-8");
91:        byte[] expectedPublicKey = identity.publicKeyForAuthentication();
92-
93-        try (ServerSocket server = new ServerSocket(0)) {
94-            Thread peer = new Thread(() -> {
95-                try (Socket socket = server.accept()) {
96-                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
97-                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
98-
99-                    assertEquals(AdbProtocol.A_CNXN, reader.read().getCommand());
--
109-                    writer.write(new AdbMessage(
110-                            AdbProtocol.A_AUTH,
111-                            AdbProtocol.ADB_AUTH_TOKEN,
112-                            0,
113-                            token));
114-
115-                    AdbMessage publicKey = reader.read();
116-                    assertEquals(AdbProtocol.A_AUTH, publicKey.getCommand());
117:                    assertEquals(AdbProtocol.ADB_AUTH_RSAPUBLICKEY, publicKey.getArg0());
118-                    assertArrayEquals(expectedPublicKey, publicKey.getData());
119-
120-                    writer.write(connectionMessage());
121-                } catch (Exception exception) {
122-                    throw new AssertionError(exception);
123-                }
124-            });
125-            peer.start();
--
138-    private static AdbMessage connectionMessage() {
139-        return new AdbMessage(
140-                AdbProtocol.A_CNXN,
141-                AdbProtocol.A_VERSION,
142-                AdbProtocol.A_MAXDATA,
143-                "device::");
144-    }
145-
146:    private static SocketAdbTransportAuthenticator authenticator(
147:            SharedAdbIdentity identity) {
148:        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
149-    }
150-
151-    private static NetworkTransportSelector.Candidate candidate(int port)
152-            throws Exception {
153-        Constructor<NetworkTransportSelector.Candidate> constructor =
154-                NetworkTransportSelector.Candidate.class.getDeclaredConstructor(
155-                        NetworkTransportSelector.Transport.class,
156-                        String.class,
--
165-    private static TestIdentity newIdentity() throws Exception {
166-        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
167-        generator.initialize(new RSAKeyGenParameterSpec(
168-                2048,
169-                RSAKeyGenParameterSpec.F4));
170-        return new TestIdentity(generator.generateKeyPair());
171-    }
172-
173:    private static final class TestIdentity implements SharedAdbIdentity {
174-        private final KeyPair keyPair;
175-
176-        private TestIdentity(KeyPair keyPair) {
177-            this.keyPair = keyPair;
178-        }
179-
180-        @Override
181-        public byte[] signToken(byte[] token) throws java.security.GeneralSecurityException {
182-            Signature signer = Signature.getInstance("SHA1withRSA");
183-            signer.initSign(keyPair.getPrivate());
184-            signer.update(token);
185-            return signer.sign();
186-        }
187-
188-        @Override
189:        public byte[] publicKeyForAuthentication() {
190-            return AdbPublicKeyEncoder.encode(
191-                    (RSAPublicKey) keyPair.getPublic(),
192-                    "runtime-test");
193-        }
194-
195-        private RSAPublicKey getPublicKey() {
196-            return (RSAPublicKey) keyPair.getPublic();
197-        }

ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md
201-
202-| Clase o componente | Cobertura relevante |
203-| --- | --- |
204-| `ShizukuRuntimeTest` | Cierre idempotente y reintento después de un fallo de cierre |
205-| `ShizukuClientImplTest` | Registro y eliminación de callbacks, cambios de Binder, permisos, recuperación y aislamiento de errores de listeners |
206-| `NetworkShizukuStartOperationTest` | Inicio TCP sin NSD, resultado estructurado sin transportes, confirmación Binder, autenticación, cierre de conexión y cancelación |
207-| `ShizukuStartOperationTest` | Propagación de la señal de cancelación y resultado de la operación |
208-| `DefaultAdbServerLauncherTest` | Comando de lanzamiento, rutas, escape de argumentos, cancelación y propiedad de la conexión |
209:| `SocketAdbTransportAuthenticatorTest` | Autenticación RSA mediante firma y envío de clave pública |
210-| `AdbIdentityTest` y `AdbPublicKeyEncoderTest` | Persistencia de identidad, protección frente a ciphertext modificado, estructura de clave ADB y validaciones |
211-| `AdbMessageTest`, `AdbPacketStreamTest` y `AdbStreamClientTest` | Codificación, límites, integridad, lectura fragmentada, handshake, identificadores y cancelación |
212-| `FeatureRegistryTest` | Registro, consulta, eliminación, concurrencia e inmutabilidad de snapshots |
213-
214-### 6.2. Resultado de ejecución
215-
216-La regresión conjunta de Network y Runtime se ejecutó con:
217-

ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java
11-import dev.dspaula.ext.features.autostart.AutostartOperationProvider;
12-import dev.dspaula.ext.features.autostart.AutostartWorker;
13-import dev.dspaula.ext.features.autostart.AutostartWorkerFactory;
14-import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
15-import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
16-import dev.dspaula.ext.runtime.ShizukuRuntime;
17-import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
18-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
19:import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
20-import dev.dspaula.ext.runtime.start.adb.PairingCodeProvider;
21-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
22-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
23-
24-public final class ExtAppComposition {
25-
26-    private static final String TCP_HOST = "127.0.0.1";
27-    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";
--
29-    private static volatile ExtAppComposition instance;
30-
31-    private final Context applicationContext;
32-    private final AutostartExecutionGate executionGate;
33-    private final AutostartOperationProvider operationProvider;
34-    private final AutostartWorkerFactory workerFactory;
35-
36-    private ShizukuRuntime runtime;
37:    private SharedAdbIdentity adbIdentity;
38-    private PairingCodeProvider pairingCodeProvider;
39-    private AutostartController autostartController;
40-    private ShizukuClient.Listener binderListener;
41-
42-    private ExtAppComposition(Context context) {
43-        applicationContext = context.getApplicationContext();
44-        executionGate = new AutostartExecutionGate();
45-
--
80-                .build();
81-    }
82-
83-    /**
84-     * Must be called from Application.onCreate(), after application settings
85-     * and the shared ADB identity have been initialized, before WorkManager
86-     * is first requested.
87-     */
88:    public void initialize(@NonNull SharedAdbIdentity identity) {
89-        initialize(identity, null);
90-    }
91-
92-    public synchronized void initialize(
93:            @NonNull SharedAdbIdentity identity,
94-            PairingCodeProvider pairingCodeProvider) {
95-        if (adbIdentity == null) {
96-            adbIdentity = java.util.Objects.requireNonNull(identity, "identity");
97-        } else if (adbIdentity != identity) {
98-            throw new IllegalStateException("A different ADB identity was already supplied");
99-        }
100-        if (this.pairingCodeProvider == null) {
101-            this.pairingCodeProvider = pairingCodeProvider;

===== 2. Identidad utilizada por Manager =====
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
37-import javax.net.ssl.SSLEngine
38-import javax.net.ssl.X509ExtendedKeyManager
39-import javax.net.ssl.X509ExtendedTrustManager
40-
41-private const val TAG = "AdbKey"
42-
43:class AdbKey(private val adbKeyStore: AdbKeyStore, name: String) : SharedAdbIdentity, AdbTlsIdentity {
44-
45-    companion object {
46-
47-        private const val ANDROID_KEYSTORE = "AndroidKeyStore"
48-        private const val ENCRYPTION_KEY_ALIAS = "_adbkey_encryption_key_"
49-        private const val ENCRYPTION_MODE_KEY = "adbkey_encryption_mode"
--
100-        ).build(signer)
101-        this.certificate = CertificateFactory.getInstance("X.509")
102-                .generateCertificate(ByteArrayInputStream(x509Certificate.encoded)) as X509Certificate
103-
104-    }
105-
106:    val adbPublicKey: ByteArray by unsafeLazy {
107-        AdbPublicKeyEncoder.encode(publicKey, name)
108-    }
109-
110-    private fun getOrCreateEncryptionKey(): Key {
111-        val hasStoredIdentity = adbKeyStore.get() != null
112-        val storedMode = adbKeyStore.getString(ENCRYPTION_MODE_KEY)
--
276-        }
277-        return createdPrivateKey
278-    }
279-
280-    override fun signToken(token: ByteArray): ByteArray = sign(token)
281-
282:    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey
283-
284-    fun sign(data: ByteArray?): ByteArray {
285-        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
286-        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
287-        cipher.update(PADDING)
288-        return cipher.doFinal(data)
--
377-
378-    fun getString(key: String): String?
379-
380-    fun putString(key: String, value: String)
381-}
382-
383:class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
384-
385-    private val preferenceKey = "adbkey"
386-
387-    override fun put(bytes: ByteArray) {
388-        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
389-        if (!preference.edit().putString(preferenceKey, encoded).commit()) {

manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
12-}
13-
14-class AdbInvalidPairingCodeException : AdbException()
15-
16-class AdbPairingProtocolException : AdbException()
17-
18:class AdbKeyException(cause: Throwable) : AdbException(cause)

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
69-        } else if (message.command == A_AUTH) {
70-            if (message.command != A_AUTH && message.arg0 != ADB_AUTH_TOKEN) error("not A_AUTH ADB_AUTH_TOKEN")
71-            write(A_AUTH, ADB_AUTH_SIGNATURE, 0, key.sign(message.data))
72-
73-            message = read()
74-            if (message.command != A_CNXN) {
75:                write(A_AUTH, ADB_AUTH_RSAPUBLICKEY, 0, key.adbPublicKey)
76-                message = read()
77-            }
78-        }
79-
80-        if (message.command != A_CNXN) error("not A_CNXN")
81-    }

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
193-        check(!closed) { "Pairing operation was cancelled." }
194-    }
195-
196-    private lateinit var inputStream: DataInputStream
197-    private lateinit var outputStream: DataOutputStream
198-
199:    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
200-    private lateinit var pairingContext: PairingContext
201-    private var state: State = State.Ready
202-
203-    fun start(): Boolean {
204-        check(startGuard.compareAndSet(false, true)) {
205-            "Pairing operation has already been started."

manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
3-import moe.shizuku.manager.ShizukuSettings
4-
5-/**
6- * Canonical Manager ADB identity.
7- * Uses the existing Manager preferences and Android Keystore alias.
8- */
9:object ManagerAdbIdentity {
10-    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
11-        AdbKey(
12:            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
13-            "shizuku"
14-        )
15-    }
16-}

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
195-            return workingNotification
196-        }
197-
198-        pairingJob = serviceScope.launch {
199-            var client: AdbPairingClient? = null
200-            try {
201:                val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
202-                currentCoroutineContext().ensureActive()
203-
204-                val pairingClient = AdbPairingClient("127.0.0.1", port, code, key)
205-                client = pairingClient
206-                activeClient = pairingClient
207-

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
64-        val pending = goAsync()
65-        CoroutineScope(Dispatchers.IO).launch {
66-            val latch = CountDownLatch(1)
67-            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
68-                if (port <= 0) return@AdbMdns
69-                try {
70:                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
71-                    val client = AdbClient("127.0.0.1", port, key)
72-                    client.connect()
73-                    client.shellCommand(Starter.internalCommand, null)
74-                    client.close()
75-                } catch (_: Exception) {
76-                }

manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
1-package moe.shizuku.manager
2-import dev.dspaula.ext.app.ExtAppComposition
3:import moe.shizuku.manager.adb.ManagerAdbIdentity
4-import moe.shizuku.manager.adb.AndroidPairingCodeProvider
5-import androidx.work.Configuration
6-
7-import android.app.Application
8-import android.content.Context
9-import android.os.Build
--
45-
46-    override fun onCreate() {
47-        super.onCreate()
48-        application = this
49-        init(this)
50-        ExtAppComposition.getInstance(this).initialize(
51:            ManagerAdbIdentity.key,
52:            AndroidPairingCodeProvider(ManagerAdbIdentity.key)
53-        )
54-    }
55-
56-}

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
169-    private fun startAdb(host: String, port: Int) {
170-        sb.append("Starting with wireless adb in port $port...").append('\n').append('\n')
171-        postResult()
172-
173-        GlobalScope.launch(Dispatchers.IO) {
174-            val key = try {
175:                moe.shizuku.manager.adb.ManagerAdbIdentity.key
176-            } catch (e: Throwable) {
177-                e.printStackTrace()
178-                sb.append('\n').append(Log.getStackTraceString(e))
179-
180-                postResult(AdbKeyException(e))
181-                return@launch

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
191-        if (pairingJob?.isActive == true) return
192-
193-        pairingJob = viewModelScope.launch(Dispatchers.IO) {
194-            var client: AdbPairingClient? = null
195-            try {
196-                val key = try {
197:                    moe.shizuku.manager.adb.ManagerAdbIdentity.key
198-                } catch (e: Throwable) {
199-                    throw AdbKeyException(e)
200-                }
201-
202-                currentCoroutineContext().ensureActive()
203-

===== 3. Autenticación ADB y transporte =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
16-import dev.dspaula.ext.core.start.StartResult;
17-import dev.dspaula.ext.features.network.AdbMdnsDiscovery;
18-import dev.dspaula.ext.features.network.NetworkTransportSelector;
19-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
20-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
21-import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
22:import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
23-import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
24-import dev.dspaula.ext.runtime.start.adb.PairingCodeProvider;
25-
26-/** Coordinates TCP, Wireless TLS pairing, server launch and Binder confirmation. */
27-public final class NetworkShizukuStartOperation
28-        implements CancellableShizukuStartOperation {
--
30-    private static final int TCP_PROBE_TIMEOUT_MILLIS = 2_000;
31-    private static final long BINDER_TIMEOUT_MILLIS = 15_000;
32-    private static final long BINDER_POLL_INTERVAL_MILLIS = 50;
33-
34-    private final ShizukuClient shizukuClient;
35-    private final NetworkTransportSelector transportSelector;
36:    private final AdbTransportAuthenticator authenticator;
37-    private final AdbServerLauncher serverLauncher;
38-    private final String tcpHost;
39-    private final WirelessDebuggingPreparer wirelessDebuggingPreparer;
40-    private final PairingCodeProvider pairingCodeProvider;
41-
42-    private final AtomicBoolean running = new AtomicBoolean(false);
--
45-    private final AtomicReference<AuthenticatedAdbConnection> activeConnection =
46-            new AtomicReference<>();
47-
48-    public NetworkShizukuStartOperation(
49-            @NonNull ShizukuClient shizukuClient,
50-            @NonNull NetworkTransportSelector transportSelector,
51:            @NonNull AdbTransportAuthenticator authenticator,
52-            @NonNull AdbServerLauncher serverLauncher,
53-            @NonNull String tcpHost) {
54-        this(shizukuClient, transportSelector, authenticator, serverLauncher,
55-                tcpHost, cancellationSignal -> { }, null);
56-    }
57-
58-    public NetworkShizukuStartOperation(
59-            @NonNull ShizukuClient shizukuClient,
60-            @NonNull NetworkTransportSelector transportSelector,
61:            @NonNull AdbTransportAuthenticator authenticator,
62-            @NonNull AdbServerLauncher serverLauncher,
63-            @NonNull String tcpHost,
64-            @NonNull WirelessDebuggingPreparer wirelessDebuggingPreparer) {
65-        this(shizukuClient, transportSelector, authenticator, serverLauncher,
66-                tcpHost, wirelessDebuggingPreparer, null);
67-    }
68-
69-    public NetworkShizukuStartOperation(
70-            @NonNull ShizukuClient shizukuClient,
71-            @NonNull NetworkTransportSelector transportSelector,
72:            @NonNull AdbTransportAuthenticator authenticator,
73-            @NonNull AdbServerLauncher serverLauncher,
74-            @NonNull String tcpHost,
75-            @NonNull WirelessDebuggingPreparer wirelessDebuggingPreparer,
76-            PairingCodeProvider pairingCodeProvider) {
77-        this.shizukuClient = Objects.requireNonNull(shizukuClient);
78-        this.transportSelector = Objects.requireNonNull(transportSelector);
--
184-            if (tcpOutcome.authenticationError != null) {
185-                return failure(tcpOutcome.authenticationError);
186-            }
187-
188-            return retryable(
189-                    "ADB_AUTHENTICATION_FAILED",
190:                    "No ADB transport could be authenticated.");
191-
192-        } catch (InterruptedException exception) {
193-            Thread.currentThread().interrupt();
194-            return StartResult.cancelled();
195-        } catch (OperationCanceledException exception) {
196-            return StartResult.cancelled();
--
213-
214-        for (NetworkTransportSelector.Candidate candidate : candidates) {
215-            signal.throwIfCanceled();
216-
217-            AuthenticatedAdbConnection connection;
218-            try {
219:                connection = authenticate(
220-                        candidate, signal, allowPairing, pairingAttempted);
221-            } catch (AdbOperationException exception) {
222-                if (signal.isCanceled()) {
223-                    return new AttemptOutcome(StartResult.cancelled(), null);
224-                }
225-                lastAuthenticationError = exception;
--
251-            }
252-        }
253-
254-        return new AttemptOutcome(null, lastAuthenticationError);
255-    }
256-
257:    private AuthenticatedAdbConnection authenticate(
258-            NetworkTransportSelector.Candidate candidate,
259-            CancellationSignal signal,
260-            boolean allowPairing,
261-            boolean[] pairingAttempted) throws AdbOperationException {
262-
263-        try {
264-            return Objects.requireNonNull(
265:                    authenticator.authenticate(candidate, signal),
266:                    "Authenticator returned a null connection");
267-        } catch (AdbOperationException firstFailure) {
268-            if (signal.isCanceled()) throw new OperationCanceledException();
269-
270-            if (!allowPairing
271-                    || pairingCodeProvider == null
272-                    || !"ADB_PAIRING_REQUIRED".equals(firstFailure.getCode())) {
--
319-                        true);
320-            }
321-
322-            // Exactly one TLS authentication retry after successful pairing.
323-            try {
324-                return Objects.requireNonNull(
325:                        authenticator.authenticate(candidate, signal),
326:                        "Authenticator returned a null connection");
327-            } catch (AdbOperationException retryFailure) {
328-                if (signal.isCanceled()) throw new OperationCanceledException();
329-                throw new AdbOperationException(
330-                        "ADB_PAIRING_RETRY_FAILED",
331-                        "Pairing completed, but Wireless TLS authentication still failed.",
332-                        retryFailure.isRetryable(),

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java
2-
3-import android.os.CancellationSignal;
4-
5-import androidx.annotation.NonNull;
6-
7-/**
8: * Launches the Shizuku server through an authenticated ADB connection.
9- */
10-public interface AdbServerLauncher {
11-
12-    void launch(
13-            @NonNull AuthenticatedAdbConnection connection,
14-            @NonNull CancellationSignal cancellationSignal)

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java
4-
5-import java.util.Objects;
6-
7-import dev.dspaula.ext.features.network.NetworkTransportSelector;
8-
9-/** Routes each ADB candidate to the authenticator for its actual transport. */
10:public final class CompositeAdbTransportAuthenticator
11:        implements AdbTransportAuthenticator {
12-
13:    private final AdbTransportAuthenticator classic;
14:    private final AdbTransportAuthenticator wireless;
15-
16:    public CompositeAdbTransportAuthenticator(
17:            @NonNull AdbTransportAuthenticator classic,
18:            @NonNull AdbTransportAuthenticator wireless) {
19-        this.classic = Objects.requireNonNull(classic, "classic");
20-        this.wireless = Objects.requireNonNull(wireless, "wireless");
21-    }
22-
23-    @NonNull
24-    @Override
25:    public AuthenticatedAdbConnection authenticate(
26-            @NonNull NetworkTransportSelector.Candidate candidate,
27-            @NonNull android.os.CancellationSignal cancellationSignal)
28-            throws AdbOperationException {
29-
30-        Objects.requireNonNull(candidate, "candidate");
31-
32-        switch (candidate.getTransport()) {
33-            case TCP_CLASSIC:
34:                return classic.authenticate(candidate, cancellationSignal);
35-            case WIRELESS_TLS:
36:                return wireless.authenticate(candidate, cancellationSignal);
37-            default:
38-                throw new AdbOperationException(
39-                        "UNSUPPORTED_ADB_TRANSPORT",
40-                        "The selected ADB transport is not supported.",
41-                        false);
42-        }

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java
7-import dev.dspaula.ext.features.network.NetworkTransportSelector;
8-
9-/**
10- * Authenticates an ADB transport candidate.
11- *
12- * <p>Implementations must complete the actual ADB authentication handshake.
13: * Endpoint reachability alone must never produce an authenticated connection.</p>
14- */
15:public interface AdbTransportAuthenticator {
16-
17-    @NonNull
18:    AuthenticatedAdbConnection authenticate(
19-            @NonNull NetworkTransportSelector.Candidate candidate,
20-            @NonNull CancellationSignal cancellationSignal)
21-            throws AdbOperationException;
22-}

manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
276-        }
277-        return createdPrivateKey
278-    }
279-
280-    override fun signToken(token: ByteArray): ByteArray = sign(token)
281-
282:    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey
283-
284-    fun sign(data: ByteArray?): ByteArray {
285-        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
286-        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
287-        cipher.update(PADDING)
288-        return cipher.doFinal(data)

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
25- * Implements the ADB Wireless TLS upgrade:
26- * A_CNXN -> A_STLS -> TLS handshake -> A_CNXN over TLS.
27- *
28- * Pairing is deliberately not performed here. The persistent client certificate
29- * must already have been authorized by the device's Wireless Debugging pairing flow.
30- */
31:public final class SocketAdbWirelessTlsTransportAuthenticator
32:        implements AdbTransportAuthenticator {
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
--
66-            return (SSLSocket) wrapped;
67-        };
68-    }
69-
70-    @NonNull
71-    @Override
72:    public AuthenticatedAdbConnection authenticate(
73-            @NonNull NetworkTransportSelector.Candidate candidate,
74-            @NonNull CancellationSignal cancellationSignal)
75-            throws AdbOperationException {
76-
77-        Objects.requireNonNull(candidate, "candidate");
78-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
--
102-                    "The discovered Wireless TLS endpoint is invalid.",
103-                    false);
104-        }
105-
106-        Socket socket = new Socket();
107-        SSLSocket tlsSocket = null;
108:        boolean authenticated = false;
109-
110-        CancellationSignal.OnCancelListener cancelListener = () -> closeQuietly(socket);
111-
112-        try {
113-            cancellationSignal.throwIfCanceled();
114-            cancellationSignal.setOnCancelListener(cancelListener);
--
151-            tlsSocket.setSoTimeout(READ_TIMEOUT_MILLIS);
152-            tlsSocket.setTcpNoDelay(true);
153-            tlsSocket.startHandshake();
154-
155-            cancellationSignal.throwIfCanceled();
156-
157:            // The authenticated ADB connection banner is inside the TLS channel.
158-            AdbPacketReader tlsReader =
159-                    new AdbPacketReader(tlsSocket.getInputStream());
160-
161-            response = readRequired(tlsReader, cancellationSignal);
162-
163-            if (response.getCommand() != AdbProtocol.A_CNXN) {
--
174-                    response.getArg1(),
175-                    AdbProtocol.A_MAXDATA);
176-
177-            AuthenticatedAdbConnection connection =
178-                    new SocketAuthenticatedAdbConnection(tlsSocket, maxData);
179-
180:            authenticated = true;
181-            return connection;
182-
183-        } catch (OperationCanceledException exception) {
184-            throw exception;
185-
186-        } catch (SSLException exception) {
--
212-                throw new OperationCanceledException(
213-                        "ADB Wireless TLS authentication was cancelled.");
214-            }
215-
216-            throw new AdbOperationException(
217-                    "ADB_TLS_CONNECTION_FAILED",
218:                    "Could not establish the authenticated Wireless TLS connection.",
219-                    true,
220-                    exception);
221-
222-        } finally {
223-            cancellationSignal.setOnCancelListener(null);
224-
225:            if (!authenticated) {
226-                if (tlsSocket != null) {
227-                    closeQuietly(tlsSocket);
228-                } else {
229-                    closeQuietly(socket);
230-                }
231-            }

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
1-package moe.shizuku.manager.adb
2-
3-import android.util.Log
4:import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_RSAPUBLICKEY
5:import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_SIGNATURE
6:import moe.shizuku.manager.adb.AdbProtocol.ADB_AUTH_TOKEN
7-import moe.shizuku.manager.adb.AdbProtocol.A_AUTH
8-import moe.shizuku.manager.adb.AdbProtocol.A_CLSE
9-import moe.shizuku.manager.adb.AdbProtocol.A_CNXN
10-import moe.shizuku.manager.adb.AdbProtocol.A_MAXDATA
11-import moe.shizuku.manager.adb.AdbProtocol.A_OKAY
12-import moe.shizuku.manager.adb.AdbProtocol.A_OPEN
--
64-            tlsInputStream = DataInputStream(tlsSocket.inputStream)
65-            tlsOutputStream = DataOutputStream(tlsSocket.outputStream)
66-            useTls = true
67-
68-            message = read()
69-        } else if (message.command == A_AUTH) {
70:            if (message.command != A_AUTH && message.arg0 != ADB_AUTH_TOKEN) error("not A_AUTH ADB_AUTH_TOKEN")
71:            write(A_AUTH, ADB_AUTH_SIGNATURE, 0, key.sign(message.data))
72-
73-            message = read()
74-            if (message.command != A_CNXN) {
75:                write(A_AUTH, ADB_AUTH_RSAPUBLICKEY, 0, key.adbPublicKey)
76-                message = read()
77-            }
78-        }
79-
80-        if (message.command != A_CNXN) error("not A_CNXN")
81-    }

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AuthenticatedAdbConnection.java
1-package dev.dspaula.ext.runtime.start.adb;
2-
3-import java.io.InputStream;
4-import java.io.OutputStream;
5-
6-/**
7: * An authenticated ADB transport whose socket remains open for server launch.
8- */
9-public interface AuthenticatedAdbConnection extends AutoCloseable {
10-
11-    InputStream getInputStream();
12-
13-    OutputStream getOutputStream();

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SharedAdbIdentity.java
7-/** Shared ADB identity supplied by the application composition root. */
8-public interface SharedAdbIdentity {
9-    @NonNull
10-    byte[] signToken(@NonNull byte[] token) throws GeneralSecurityException;
11-
12-    @NonNull
13:    byte[] publicKeyForAuthentication();
14-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java
10-import dev.dspaula.ext.runtime.start.adb.protocol.AdbStreamClient;
11-
12-import java.io.File;
13-import java.io.IOException;
14-import java.util.Objects;
15-
16:/** Launches the Shizuku server through an authenticated ADB shell stream. */
17-public final class DefaultAdbServerLauncher implements AdbServerLauncher {
18-
19-    private static final int LOCAL_STREAM_ID = 1;
20-    private static final String SHIZUKU_LIBRARY = "libshizuku.so";
21-
22-    private final Context context;

manager/src/main/java/moe/shizuku/manager/adb/AdbProtocol.kt
13-
14-    const val A_VERSION = 0x01000000
15-    const val A_MAXDATA = 4096
16-
17-    const val A_STLS_VERSION = 0x01000000
18-
19:    const val ADB_AUTH_TOKEN = 1
20:    const val ADB_AUTH_SIGNATURE = 2
21:    const val ADB_AUTH_RSAPUBLICKEY = 3
22-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java
18-
19-/**
20- * Performs the ADB classic TCP CNXN/AUTH handshake.
21- *
22- * Wireless TLS and A_STLS are deliberately not handled here.
23- */
24:public final class SocketAdbTransportAuthenticator
25:        implements AdbTransportAuthenticator {
26-
27-    private static final int DEFAULT_CONNECT_TIMEOUT_MILLIS = 5_000;
28-    private static final int DEFAULT_READ_TIMEOUT_MILLIS = 30_000;
29-    private static final String HOST_BANNER = "host::";
30-
31-    private final SharedAdbIdentity identity;
32-    private final int connectTimeoutMillis;
33-    private final int readTimeoutMillis;
34-
35:    public SocketAdbTransportAuthenticator(@NonNull SharedAdbIdentity identity) {
36-        this(identity,
37-                DEFAULT_CONNECT_TIMEOUT_MILLIS,
38-                DEFAULT_READ_TIMEOUT_MILLIS);
39-    }
40-
41:    public SocketAdbTransportAuthenticator(
42-            @NonNull SharedAdbIdentity identity,
43-            int connectTimeoutMillis,
44-            int readTimeoutMillis) {
45-        this.identity = Objects.requireNonNull(identity, "identity");
46-        if (connectTimeoutMillis <= 0 || readTimeoutMillis <= 0) {
47-            throw new IllegalArgumentException("Socket timeouts must be positive");
--
49-        this.connectTimeoutMillis = connectTimeoutMillis;
50-        this.readTimeoutMillis = readTimeoutMillis;
51-    }
52-
53-    @NonNull
54-    @Override
55:    public AuthenticatedAdbConnection authenticate(
56-            @NonNull NetworkTransportSelector.Candidate candidate,
57-            @NonNull CancellationSignal cancellationSignal)
58-            throws AdbOperationException {
59-
60-        Objects.requireNonNull(candidate, "candidate");
61-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
--
82-            try {
83-                socket.close();
84-            } catch (IOException ignored) {
85-                // Cancellation must not propagate a checked socket exception.
86-            }
87-        };
88:        boolean authenticated = false;
89-
90-        try {
91-            cancellationSignal.throwIfCanceled();
92-            cancellationSignal.setOnCancelListener(cancelListener);
93-            cancellationSignal.throwIfCanceled();
94-
--
113-                throw protocolFailure(
114-                        "The endpoint requested A_STLS; classic TCP cannot accept a TLS upgrade.");
115-            }
116-
117-            if (response.getCommand() == AdbProtocol.A_CNXN) {
118-                int maxData = validateConnection(response);
119:                authenticated = true;
120-                return new SocketAuthenticatedAdbConnection(socket, maxData);
121-            }
122-
123-            requireAuthToken(response);
124-
125-            byte[] signature;
--
132-                        false,
133-                        exception);
134-            }
135-
136-            writer.write(new AdbMessage(
137-                    AdbProtocol.A_AUTH,
138:                    AdbProtocol.ADB_AUTH_SIGNATURE,
139-                    0,
140-                    signature));
141-
142-            response = readRequired(reader, cancellationSignal);
143-
144-            if (response.getCommand() == AdbProtocol.A_CNXN) {
145-                int maxData = validateConnection(response);
146:                authenticated = true;
147-                return new SocketAuthenticatedAdbConnection(socket, maxData);
148-            }
149-
150-            // A second TOKEN means the signature was not accepted. Send the
151-            // public key so Android can display its authorization prompt.
152-            requireAuthToken(response);
153-            writer.write(new AdbMessage(
154-                    AdbProtocol.A_AUTH,
155:                    AdbProtocol.ADB_AUTH_RSAPUBLICKEY,
156-                    0,
157:                    identity.publicKeyForAuthentication()));
158-
159-            response = readRequired(reader, cancellationSignal);
160-            if (response.getCommand() != AdbProtocol.A_CNXN) {
161-                if (response.getCommand() == AdbProtocol.A_STLS) {
162-                    throw protocolFailure(
163-                            "Unexpected A_STLS during classic ADB authentication.");
164-                }
165-                throw protocolFailure(
166-                        "The ADB peer did not confirm authentication with A_CNXN.");
167-            }
168-
169-            int maxData = validateConnection(response);
170:            authenticated = true;
171-            return new SocketAuthenticatedAdbConnection(socket, maxData);
172-
173-        } catch (android.os.OperationCanceledException exception) {
174-            throw new AdbOperationException(
175-                    "ADB_AUTHENTICATION_CANCELLED",
176-                    "ADB authentication was cancelled.",
--
190-                    "ADB_CONNECTION_FAILED",
191-                    "Could not establish or complete the ADB TCP connection.",
192-                    true,
193-                    exception);
194-        } finally {
195-            cancellationSignal.setOnCancelListener(null);
196:            if (!authenticated) {
197-                try {
198-                    socket.close();
199-                } catch (IOException ignored) {
200-                    // Preserve the authentication failure.
201-                }
202-            }
--
216-        return message;
217-    }
218-
219-    private static void requireAuthToken(AdbMessage message)
220-            throws AdbOperationException {
221-        if (message.getCommand() != AdbProtocol.A_AUTH
222:                || message.getArg0() != AdbProtocol.ADB_AUTH_TOKEN
223-                || message.getDataLength() == 0) {
224-            throw protocolFailure(
225-                    "Expected an ADB AUTH TOKEN challenge from the peer.");
226-        }
227-    }
228-

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbProtocol.java
15-    public static final int A_STLS = 0x534c5453;
16-
17-    public static final int A_VERSION = 0x01000000;
18-    public static final int A_MAXDATA = 4096;
19-    public static final int A_STLS_VERSION = 0x01000000;
20-
21:    public static final int ADB_AUTH_TOKEN = 1;
22:    public static final int ADB_AUTH_SIGNATURE = 2;
23:    public static final int ADB_AUTH_RSAPUBLICKEY = 3;
24-
25-    private AdbProtocol() {
26-        throw new AssertionError("No instances");
27-    }
28-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient.java
3-import android.os.CancellationSignal;
4-import android.os.OperationCanceledException;
5-
6-import java.io.IOException;
7-import java.util.Objects;
8-
9:/** Executes one service over an authenticated ADB transport. */
10-public final class AdbStreamClient {
11-
12-    private final AdbPacketReader reader;
13-    private final AdbPacketWriter writer;
14-    private final int localId;
15-    private final int maxData;

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
7-import dev.dspaula.ext.core.start.StartResult;
8-
9-/**
10- * Shared contract for executing a complete Shizuku server start operation.
11- *
12- * <p>The operation checks the current Binder state, evaluates compatibility
13: * and transport requirements, establishes an authenticated ADB connection,
14- * performs Wireless pairing when necessary, launches the server and confirms
15- * that its Binder becomes available.</p>
16- *
17- * <p>This is the common execution primitive for features that need to request
18- * a server start, including Autostart, Watchdog recovery and Automation.
19- * Those features retain ownership of their own triggers, policies,
20- * scheduling, limits and user preferences. They must invoke this operation
21- * rather than implement competing server-launch sequences.</p>
22- *
23- * <p>Network configuration and transport policy are consumed by the start
24- * implementation but are not owned or changed by this operation. When TCP
25: * mode is enabled, the last successfully authenticated TCP port may be tried
26- * after checking that its listener is still available and authenticating the
27- * connection again. A remembered port must never enable TCP or create a
28- * listener. If TCP is disabled, unavailable or authentication fails, the
29- * implementation proceeds to Wireless discovery.</p>
30- *
31- * <p>Wireless connections reuse the persisted shared RSA identity. Pairing

ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
16-import dev.dspaula.ext.runtime.start.NetworkShizukuStartOperation;
17-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
18-import dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparer;
19-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
20-import dev.dspaula.ext.runtime.start.adb.PairingCodeProvider;
21-import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity;
22:import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
23:import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
24-import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
25:import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
26:import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;
27-
28-/**
29- * Creates the production runtime graph for Shizuku startup.
30- *
31- * The TCP host is deliberately explicit; this factory does not guess a
32- * loopback address, interface address or remote endpoint.
--
78-                            new AndroidNetworkAvailability(applicationContext),
79-                            new SocketTcpEndpointProbe(),
80-                            new AndroidNsdMdnsDiscovery(applicationContext));
81-
82-        ShizukuClient shizukuClient = new ShizukuClientImpl();
83-
84:        AdbTransportAuthenticator classicAuthenticator =
85:                new SocketAdbTransportAuthenticator(identity);
86-
87:        AdbTransportAuthenticator wirelessAuthenticator;
88-        if (identity instanceof AdbTlsIdentity) {
89:            wirelessAuthenticator =
90:                    new SocketAdbWirelessTlsTransportAuthenticator(
91-                            (AdbTlsIdentity) identity);
92-        } else {
93:            wirelessAuthenticator = (candidate, signal) -> {
94-                throw new AdbOperationException(
95-                        "WIRELESS_TLS_IDENTITY_UNAVAILABLE",
96-                        "The configured ADB identity does not expose a Wireless TLS context.",
97-                        false);
98-            };
99-        }
100-
101:        AdbTransportAuthenticator authenticator =
102:                new CompositeAdbTransportAuthenticator(
103:                        classicAuthenticator,
104:                        wirelessAuthenticator);
105-
106-        ShizukuStartOperation startOperation =
107-                new NetworkShizukuStartOperation(
108-                        shizukuClient,
109-                        transportSelector,
110-                        authenticator,

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
25-import dev.dspaula.ext.features.network.NetworkTransportSelector;
26-import dev.dspaula.ext.features.network.TcpEndpointProbe;
27-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
28-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
29-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
30-import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
31:import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
32-import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
33-import dev.dspaula.ext.runtime.start.adb.PairingCodeProvider;
34-
35-import static org.junit.Assert.*;
36-
37-@RunWith(RobolectricTestRunner.class)
--
271-
272-    @Test
273-    public void launcherFailureClosesAuthenticatedConnection() {
274-        FakeClient client = new FakeClient();
275-        FakeConnection connection = new FakeConnection();
276-
277:        AdbServerLauncher failingLauncher = (authenticated, signal) -> {
278:            assertSame(connection, authenticated);
279-            throw new AdbOperationException(
280-                    "ADB_SERVER_LAUNCH_FAILED", "Shell launch failed", true);
281-        };
282-
283-        NetworkShizukuStartOperation operation = createOperation(
284-                client,
--
393-                mdnsWithEndpoints(Collections.emptyList(),
394-                        () -> discoveryCount[0]++));
395-
396-        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
397-                client, selector,
398-                (candidate, signal) -> {
399:                    fail("No candidate should be authenticated");
400-                    return new FakeConnection();
401-                },
402-                launcher, "127.0.0.1",
403-                signal -> prepareCount[0]++);
404-
405-        StartResult result = operation.execute(new CancellationSignal());
--
805-            }
806-        };
807-    }
808-
809-    private static NetworkShizukuStartOperation createOperation(
810-            FakeClient client,
811:            AdbTransportAuthenticator authenticator,
812-            AdbServerLauncher launcher) {
813-
814-        NetworkPreferences preferences = new NetworkPreferences() {
815-            @Override public boolean isTcpModeEnabled() { return true; }
816-            @Override public void setTcpModeEnabled(boolean enabled) { }
817-            @Override public int getLastAuthenticatedTcpPort() { return 37123; }

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.java
137-    }
138-
139-    @Test
140-    public void writerProducesExactMessageBytes() throws Exception {
141-        AdbMessage message = new AdbMessage(
142-                AdbProtocol.A_AUTH,
143:                AdbProtocol.ADB_AUTH_TOKEN,
144-                0,
145-                new byte[] {11, 12, 13});
146-        ByteArrayOutputStream output = new ByteArrayOutputStream();
147-
148-        new AdbPacketWriter(output).write(message);
149-

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticatorTest.java
2-
3-import static org.junit.Assert.assertFalse;
4-import static org.junit.Assert.assertTrue;
5-
6-import org.junit.Test;
7-
8:public class SocketAdbWirelessTlsTransportAuthenticatorTest {
9-
10-    @Test
11-    public void recognizesSpecificCertificateAlerts() {
12:        assertTrue(SocketAdbWirelessTlsTransportAuthenticator
13-                .isCertificateUnknown(
14-                        new Exception("Received fatal alert: certificate_unknown")));
15:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
16-                .isCertificateUnknown(
17-                        new Exception("Received fatal alert: unknown_ca")));
18:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
19-                .isCertificateUnknown(
20-                        new Exception("Received fatal alert: bad_certificate")));
21:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
22-                .isCertificateUnknown(
23-                        new Exception("certificate_revoked")));
24-    }
25-
26-    @Test
27-    public void rejectsGenericTlsAlertsAsPairingEvidence() {
28:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
29-                .isCertificateUnknown(
30-                        new Exception("Received fatal alert: handshake_failure")));
31:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
32-                .isCertificateUnknown(
33-                        new Exception("SSLV3_ALERT_HANDSHAKE_FAILURE")));
34:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
35-                .isCertificateUnknown(
36-                        new Exception("Received fatal alert: internal_error")));
37:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
38-                .isCertificateUnknown(
39-                        new Exception("Connection reset during TLS handshake")));
40-    }
41-
42-    @Test
43-    public void recognizesCertificateAlertInCauseChain() {
44-        Exception cause = new Exception("unknown_ca");
45-        Exception outer = new Exception("TLS handshake failed", cause);
46-
47:        assertFalse(SocketAdbWirelessTlsTransportAuthenticator
48-                .isCertificateUnknown(outer));
49-    }
50-}

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java
28-import org.junit.runner.RunWith;
29-import org.robolectric.RobolectricTestRunner;
30-import org.robolectric.annotation.Config;
31-
32-@RunWith(RobolectricTestRunner.class)
33-@Config(sdk = 35)
34:public class SocketAdbTransportAuthenticatorTest {
35-
36-    @Test
37:    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
38-        TestIdentity identity = newIdentity();
39-        byte[] token = "adb-token-signature-path".getBytes("UTF-8");
40-
41-        try (ServerSocket server = new ServerSocket(0)) {
42-            Thread peer = new Thread(() -> {
43-                try (Socket socket = server.accept()) {
--
47-                    AdbMessage hello = reader.read();
48-                    assertEquals(AdbProtocol.A_CNXN, hello.getCommand());
49-                    assertEquals(AdbProtocol.A_VERSION, hello.getArg0());
50-
51-                    writer.write(new AdbMessage(
52-                            AdbProtocol.A_AUTH,
53:                            AdbProtocol.ADB_AUTH_TOKEN,
54-                            0,
55-                            token));
56-
57-                    AdbMessage auth = reader.read();
58-                    assertEquals(AdbProtocol.A_AUTH, auth.getCommand());
59:                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, auth.getArg0());
60-
61-                    Signature verifier = Signature.getInstance("SHA1withRSA");
62-                    verifier.initVerify(identity.getPublicKey());
63-                    verifier.update(token);
64-                    assertTrue(verifier.verify(auth.getData()));
65-
--
68-                    throw new AssertionError(exception);
69-                }
70-            });
71-            peer.start();
72-
73-            AuthenticatedAdbConnection connection = authenticator(identity)
74:                    .authenticate(candidate(server.getLocalPort()),
75-                            new CancellationSignal());
76-
77-            assertNotNull(connection);
78-            assertEquals(AdbProtocol.A_MAXDATA, connection.getMaxData());
79-            assertNotNull(connection.getInputStream());
80-            assertNotNull(connection.getOutputStream());
--
85-    }
86-
87-    @Test
88-    public void sendsPublicKeyAfterSignatureIsNotAccepted() throws Exception {
89-        TestIdentity identity = newIdentity();
90-        byte[] token = "adb-token-public-key-path".getBytes("UTF-8");
91:        byte[] expectedPublicKey = identity.publicKeyForAuthentication();
92-
93-        try (ServerSocket server = new ServerSocket(0)) {
94-            Thread peer = new Thread(() -> {
95-                try (Socket socket = server.accept()) {
96-                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
97-                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
98-
99-                    assertEquals(AdbProtocol.A_CNXN, reader.read().getCommand());
100-                    writer.write(new AdbMessage(
101-                            AdbProtocol.A_AUTH,
102:                            AdbProtocol.ADB_AUTH_TOKEN,
103-                            0,
104-                            token));
105-
106-                    AdbMessage signature = reader.read();
107:                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, signature.getArg0());
108-
109-                    writer.write(new AdbMessage(
110-                            AdbProtocol.A_AUTH,
111:                            AdbProtocol.ADB_AUTH_TOKEN,
112-                            0,
113-                            token));
114-
115-                    AdbMessage publicKey = reader.read();
116-                    assertEquals(AdbProtocol.A_AUTH, publicKey.getCommand());
117:                    assertEquals(AdbProtocol.ADB_AUTH_RSAPUBLICKEY, publicKey.getArg0());
118-                    assertArrayEquals(expectedPublicKey, publicKey.getData());
119-
120-                    writer.write(connectionMessage());
121-                } catch (Exception exception) {
122-                    throw new AssertionError(exception);
123-                }
124-            });
125-            peer.start();
126-
127-            AuthenticatedAdbConnection connection = authenticator(identity)
128:                    .authenticate(candidate(server.getLocalPort()),
129-                            new CancellationSignal());
130-
131-            assertNotNull(connection);
132-            connection.close();
133-            peer.join(5_000);
134-            assertTrue(!peer.isAlive());
--
140-                AdbProtocol.A_CNXN,
141-                AdbProtocol.A_VERSION,
142-                AdbProtocol.A_MAXDATA,
143-                "device::");
144-    }
145-
146:    private static SocketAdbTransportAuthenticator authenticator(
147-            SharedAdbIdentity identity) {
148:        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
149-    }
150-
151-    private static NetworkTransportSelector.Candidate candidate(int port)
152-            throws Exception {
153-        Constructor<NetworkTransportSelector.Candidate> constructor =
154-                NetworkTransportSelector.Candidate.class.getDeclaredConstructor(
--
183-            signer.initSign(keyPair.getPrivate());
184-            signer.update(token);
185-            return signer.sign();
186-        }
187-
188-        @Override
189:        public byte[] publicKeyForAuthentication() {
190-            return AdbPublicKeyEncoder.encode(
191-                    (RSAPublicKey) keyPair.getPublic(),
192-                    "runtime-test");
193-        }
194-
195-        private RSAPublicKey getPublicKey() {

===== 4. Archivos relevantes de ext:runtime =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTlsIdentity.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AuthenticatedAdbConnection.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SharedAdbIdentity.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticatorTest.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAuthenticatedAdbConnection.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessage.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketReader.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbProtocol.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketWriter.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoder.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/identity/AdbBase64.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.java
    ~/An/Shizuku_Molules    ext-experimental +1 !27 ?16 
