❯ >....                                                                                                
printf '\n========== PAIRING INTEGRATION ==========\n'
rg -n -C 4 'AdbPairingService|AdbPairingState|AdbPairingClient|ManagerAdbIdentity|paring_code|pairing_code' \
  manager ext --glob '*.kt' --glob '*.java' --glob '*.xml' 2>/dev/null

printf '\n========== ACCESSIBILITY SERVICES ==========\n'
rg -n -i -C 4 'accessibilityservice|AccessibilityService|BIND_ACCESSIBILITY_SERVICE|accessibility_service_config' \
  manager ext --glob '*.kt' --glob '*.java' --glob '*.xml' 2>/dev/null

printf '\n========== START OPERATION AND RECEIVERS ==========\n'
rg -n -C 4 'StartOperation|StartResult|StartStatus|ShizukuReceiverStarter|Starter\.internalCommand|BootCompleteReceiver' \
  manager ext --glob '*.kt' --glob '*.java' --glob '*.xml' 2>/dev/null

printf '\n========== RELEVANT SOURCE FILES ==========\n'
find manager/src/main ext -type f \( \
  -iname '*adb*' -o -iname '*start*' -o -iname '*home*' -o -iname '*boot*' \
  -o -iname '*accessibility*' \
\) 2>/dev/null | sort

========== AD B CLIENT CALL SITES ==========
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
212-                throw new OperationCanceledException(
213-                        "ADB Wireless TLS authentication was cancelled.");
214-            }
215-
216-            throw new AdbOperationException(
217:                    "ADB_TLS_CONNECTION_FAILED",
218-                    "Could not establish the authenticated Wireless TLS connection.",
219-                    true,
220-                    exception);
221-
222-        } finally {

ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportSelector.java
54-
55-    private final NetworkPreferences preferences;
56-    private final TcpAuthenticationRecorder authenticationRecorder;
57-    private final NetworkAvailability availability;
58-    private final TcpEndpointProbe tcpProbe;
59:    private final AdbMdnsDiscovery mdnsDiscovery;
60-
61-    public NetworkTransportSelector(
62-            @NonNull NetworkPreferences preferences,
63-            @NonNull NetworkAvailability availability,
64-            @NonNull TcpEndpointProbe tcpProbe,
65:            @NonNull AdbMdnsDiscovery mdnsDiscovery) {
66-        this.preferences = Objects.requireNonNull(preferences);
67-        this.authenticationRecorder =
68-                new TcpAuthenticationRecorder(this.preferences);
69-        this.availability = Objects.requireNonNull(availability);
70-        this.tcpProbe = Objects.requireNonNull(tcpProbe);
--
125-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
126-        cancellationSignal.throwIfCanceled();
127-
128-        List<Candidate> candidates = new ArrayList<>();
129-        if (isWirelessDiscoveryAvailable()) {
130:            for (AdbMdnsDiscovery.Endpoint endpoint :
131-                    mdnsDiscovery.discoverConnectionEndpoints(cancellationSignal)) {
132-                candidates.add(new Candidate(
133-                        Transport.WIRELESS_TLS,
134-                        endpoint.getHost(),
135-                        endpoint.getPort()));

ext/features/network/src/main/java/dev/dspaula/ext/features/network/AdbMdnsDiscovery.java
13- *
14- * <p>The implementation must preserve both host and port returned by mDNS.
15- * It must not infer a port from a previous discovery or substitute a
16- * remembered TCP port.</p>
17- */
18:public interface AdbMdnsDiscovery {
19-
20-    String SERVICE_PAIRING = "_adb-tls-pairing._tcp";
21-    String SERVICE_CONNECT = "_adb-tls-connect._tcp";
22-
23-    /**

ext/features/network/src/main/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscovery.java
37- * <p>Resolution is serialized to avoid losing services when Android
38- * refuses concurrent resolveService requests. Resolved endpoints are
39- * accepted only when their address belongs to this device and the
40- * advertised port is already occupied by a local listener.</p>
41- */
42:public final class AndroidNsdMdnsDiscovery implements AdbMdnsDiscovery {
43-
44:    private static final String TAG = "ShizukuAdbMdns";
45-
46-    /*
47-     * Shizuku-Next keeps discovery alive for a normal wireless start
48-     * rather than using a very short five-second window.
49-     */
--
95-        WifiManager.MulticastLock multicastLock = null;
96-
97-        if (wifiManager != null) {
98-            try {
99-                multicastLock = wifiManager.createMulticastLock(
100:                        "ShizukuExt:AdbMdnsDiscovery");
101-                multicastLock.setReferenceCounted(false);
102-                multicastLock.acquire();
103-            } catch (RuntimeException exception) {
104-                Log.w(TAG, "Could not acquire the multicast lock", exception);
105-                multicastLock = null;

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
172-    val result = _result as LiveData<Throwable?>
173-
174-    private val _port = MutableLiveData<Int>()
175-    val port = _port as LiveData<Int>
176-
177:    private val adbMdns: AdbMdns = AdbMdns(context, AdbMdns.TLS_PAIRING) {
178-        _port.postValue(it)
179-    }
180-
181-    @Volatile
182-    private var activeClient: AdbPairingClient? = null

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
24-import java.nio.ByteOrder
25-import javax.net.ssl.SSLSocket
26-
27-private const val TAG = "AdbClient"
28-
29:class AdbClient(private val host: String, private val port: Int, private val key: AdbKey) : Closeable {
30-
31-    private lateinit var socket: Socket
32-    private lateinit var plainInputStream: DataInputStream
33-    private lateinit var plainOutputStream: DataOutputStream
34-

ext/features/network/src/test/java/dev/dspaula/ext/features/network/NetworkTransportSelectorTest.java
22-    public void tcpCandidatePrecedesWirelessCandidates() {
23-        FakePreferences preferences = new FakePreferences(true, 37123);
24-        FakeAvailability availability = new FakeAvailability(true, true);
25-        FakeProbe probe = new FakeProbe(true);
26-        FakeMdns mdns = new FakeMdns(
27:                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
28-
29-        NetworkTransportSelector selector =
30-                new NetworkTransportSelector(preferences, availability, probe, mdns);
31-
32-        List<NetworkTransportSelector.Candidate> candidates =
--
48-    public void unreachableTcpFallsBackToWireless() {
49-        FakePreferences preferences = new FakePreferences(true, 37123);
50-        FakeAvailability availability = new FakeAvailability(true, true);
51-        FakeProbe probe = new FakeProbe(false);
52-        FakeMdns mdns = new FakeMdns(
53:                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
54-
55-        NetworkTransportSelector selector =
56-                new NetworkTransportSelector(preferences, availability, probe, mdns);
57-
58-        List<NetworkTransportSelector.Candidate> candidates =
--
68-    public void disabledTcpDoesNotProbeRememberedPort() {
69-        FakePreferences preferences = new FakePreferences(false, 37123);
70-        FakeAvailability availability = new FakeAvailability(true, true);
71-        FakeProbe probe = new FakeProbe(true);
72-        FakeMdns mdns = new FakeMdns(
73:                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
74-
75-        NetworkTransportSelector selector =
76-                new NetworkTransportSelector(preferences, availability, probe, mdns);
77-
78-        List<NetworkTransportSelector.Candidate> candidates =
--
146-
147-    @Test
148-    public void unavailableMulticastSkipsWirelessDiscovery() {
149-        FakePreferences preferences = new FakePreferences(false, 37123);
150-        FakeMdns mdns = new FakeMdns(
151:                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
152-
153-        NetworkTransportSelector selector = new NetworkTransportSelector(
154-                preferences,
155-                new FakeAvailability(true, false),
156-                new FakeProbe(true),
--
167-
168-    @Test
169-    public void connectionResolutionNeverUsesPairingDiscovery() {
170-        FakePreferences preferences = new FakePreferences(false, 37123);
171-        FakeMdns mdns = new FakeMdns(
172:                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
173-
174-        NetworkTransportSelector selector = new NetworkTransportSelector(
175-                preferences,
176-                new FakeAvailability(true, true),
177-                new FakeProbe(false),
--
226-        NetworkTransportSelector selector = new NetworkTransportSelector(
227-                preferences,
228-                new FakeAvailability(true, true),
229-                new FakeProbe(false),
230-                new FakeMdns(
231:                        new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111)));
232-
233-        NetworkTransportSelector.Candidate wireless =
234-                selector.resolveCandidates(
235-                        "192.168.1.10", 1500, new CancellationSignal()).get(0);
236-
--
297-            events.add("tcp-probe");
298-            return reachable;
299-        }
300-    }
301-
302:    private static final class FakeMdns implements AdbMdnsDiscovery {
303-        private final List<Endpoint> endpoints;
304-        int connectionDiscoveryCount;
305-        int pairingDiscoveryCount;
306-
307-        FakeMdns(Endpoint... endpoints) {

ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryModernTest.java
39-        ShadowNsdManager shadow = Shadows.shadowOf(nsdManager);
40-
41-        AndroidNsdMdnsDiscovery discovery =
42-                new AndroidNsdMdnsDiscovery(context);
43-
44:        AtomicReference<List<AdbMdnsDiscovery.Endpoint>> result =
45-                new AtomicReference<>();
46-        AtomicReference<Throwable> failure = new AtomicReference<>();
47-        CountDownLatch finished = new CountDownLatch(1);
48-
49-        Thread worker = new Thread(() -> {
--
101-            }
102-
103-            assertNotNull(result.get());
104-            assertEquals(1, result.get().size());
105-            assertEquals(
106:                    new AdbMdnsDiscovery.Endpoint(
107-                            "127.0.0.1", listening.getLocalPort()),
108-                    result.get().get(0));
109-            assertTrue("Worker thread did not finish", !worker.isAlive());
110-        }
111-    }

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
179-
180-                postResult(AdbKeyException(e))
181-                return@launch
182-            }
183-
184:            AdbClient(host, port, key).runCatching {
185-                connect()
186-                shellCommand(Starter.internalCommand) {
187-                    sb.append(String(it))
188-                    postResult()
189-                }

ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryTest.java
19-@Config(sdk = 35)
20-public class AndroidNsdMdnsDiscoveryTest {
21-
22-    @Test
23-    public void endpointsUseHostAndPortForEquality() {
24:        AdbMdnsDiscovery.Endpoint first =
25:                new AdbMdnsDiscovery.Endpoint("192.168.1.10", 37123);
26:        AdbMdnsDiscovery.Endpoint same =
27:                new AdbMdnsDiscovery.Endpoint("192.168.1.10", 37123);
28:        AdbMdnsDiscovery.Endpoint differentPort =
29:                new AdbMdnsDiscovery.Endpoint("192.168.1.10", 37124);
30:        AdbMdnsDiscovery.Endpoint differentHost =
31:                new AdbMdnsDiscovery.Endpoint("192.168.1.11", 37123);
32-
33-        org.junit.Assert.assertEquals(first, same);
34-        org.junit.Assert.assertEquals(first.hashCode(), same.hashCode());
35-        org.junit.Assert.assertNotEquals(first, differentPort);
36-        org.junit.Assert.assertNotEquals(first, differentHost);
--
39-    @Test
40-    public void missingNsdReturnsEmptyPairingAndConnectionResults() {
41-        AndroidNsdMdnsDiscovery discovery =
42-                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());
43-
44:        List<AdbMdnsDiscovery.Endpoint> pairing =
45-                discovery.discoverPairingEndpoints(new CancellationSignal());
46:        List<AdbMdnsDiscovery.Endpoint> connection =
47-                discovery.discoverConnectionEndpoints(new CancellationSignal());
48-
49-        assertTrue(pairing.isEmpty());
50-        assertTrue(connection.isEmpty());
51-    }

ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryLegacyTest.java
37-        ShadowNsdManager shadow = Shadows.shadowOf(nsdManager);
38-
39-        AndroidNsdMdnsDiscovery discovery =
40-                new AndroidNsdMdnsDiscovery(context);
41-
42:        AtomicReference<List<AdbMdnsDiscovery.Endpoint>> result =
43-                new AtomicReference<>();
44-        AtomicReference<Throwable> failure = new AtomicReference<>();
45-        CountDownLatch finished = new CountDownLatch(1);
46-
47-        Thread worker = new Thread(() -> {
--
106-            secondResolved.setPort(secondListening.getLocalPort());
107-
108-            secondListener.onServiceResolved(secondResolved);
109-
110-            discoveryListener.onDiscoveryStopped(
111:                    AdbMdnsDiscovery.SERVICE_CONNECT);
112-
113-            assertTrue("Discovery did not finish",
114-                    finished.await(3, TimeUnit.SECONDS));
115-            worker.join(1000);
116-
--
119-            }
120-
121-            assertNotNull(result.get());
122-            assertEquals(2, result.get().size());
123-            assertTrue(result.get().contains(
124:                    new AdbMdnsDiscovery.Endpoint(
125-                            "127.0.0.1", firstListening.getLocalPort())));
126-            assertTrue(result.get().contains(
127:                    new AdbMdnsDiscovery.Endpoint(
128-                            "127.0.0.1", secondListening.getLocalPort())));
129-            assertTrue("Worker thread did not finish", !worker.isAlive());
130-        }
131-    }
132-
133-    private static NsdServiceInfo service(String name, boolean canonicalType) {
134-        NsdServiceInfo info = new NsdServiceInfo();
135-        info.setServiceName(name);
136-        info.setServiceType(
137-                canonicalType
138:                        ? AdbMdnsDiscovery.SERVICE_CONNECT + "."
139:                        : AdbMdnsDiscovery.SERVICE_CONNECT);
140-        return info;
141-    }
142-
143-    private static NsdManager.DiscoveryListener awaitDiscoveryListener(
144-            ShadowNsdManager shadow) throws InterruptedException {
145-        long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(3);
146-
147-        while (System.nanoTime() < deadline) {
148-            List<NsdManager.DiscoveryListener> listeners =
149-                    shadow.getDiscoveryListeners(
150:                            AdbMdnsDiscovery.SERVICE_CONNECT);
151-            if (listeners != null && !listeners.isEmpty()) {
152-                return listeners.get(0);
153-            }
154-            Thread.sleep(10);
155-        }

manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
11-import java.net.InetSocketAddress
12-import java.net.NetworkInterface
13-import java.net.ServerSocket
14-
15-@RequiresApi(Build.VERSION_CODES.R)
16:class AdbMdns(
17-    context: Context, private val serviceType: String,
18-    private val observer: Observer<Int>
19-) {
20-
21-    private var registered = false
--
78-        }
79-    } catch (e: IOException) {
80-        true
81-    }
82-
83:    internal class DiscoveryListener(private val adbMdns: AdbMdns) : NsdManager.DiscoveryListener {
84-        override fun onDiscoveryStarted(serviceType: String) {
85-            Log.v(TAG, "onDiscoveryStarted: $serviceType")
86-
87-            adbMdns.onDiscoveryStart()
88-        }
--
112-
113-            adbMdns.onServiceLost(serviceInfo)
114-        }
115-    }
116-
117:    internal class ResolveListener(private val adbMdns: AdbMdns) : NsdManager.ResolveListener {
118-        override fun onResolveFailed(nsdServiceInfo: NsdServiceInfo, i: Int) {}
119-
120-        override fun onServiceResolved(nsdServiceInfo: NsdServiceInfo) {
121-            adbMdns.onServiceResolved(nsdServiceInfo)
122-        }
123-
124-    }
125-
126-    companion object {
127:        const val TLS_CONNECT = "_adb-tls-connect._tcp"
128-        const val TLS_PAIRING = "_adb-tls-pairing._tcp"
129:        const val TAG = "AdbMdns"
130-    }
131-}

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
16-import java.io.OutputStream;
17-import java.util.Collections;
18-import java.util.List;
19-
20-import dev.dspaula.ext.core.start.StartResult;
21:import dev.dspaula.ext.features.network.AdbMdnsDiscovery;
22-import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
23-import dev.dspaula.ext.features.network.NetworkAvailability;
24-import dev.dspaula.ext.features.network.NetworkPreferences;
25-import dev.dspaula.ext.features.network.NetworkTransportSelector;
26-import dev.dspaula.ext.features.network.TcpEndpointProbe;
--
300-        FakeConnection connection = new FakeConnection();
301-        FakeLauncher launcher = new FakeLauncher(client);
302-        int[] prepareCount = {0};
303-        int[] discoveryCount = {0};
304-
305:        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
306-                Collections.singletonList(
307:                        new AdbMdnsDiscovery.Endpoint("192.168.1.20", 37123)),
308-                () -> discoveryCount[0]++);
309-
310-        NetworkTransportSelector selector = createSelector(
311-                true, true, (host, port, timeout, signal) -> true, mdns);
312-
--
334-        FakeClient client = new FakeClient();
335-        FakeConnection connection = new FakeConnection();
336-        FakeLauncher launcher = new FakeLauncher(client);
337-        List<String> events = new java.util.ArrayList<>();
338-
339:        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
340-                Collections.singletonList(
341:                        new AdbMdnsDiscovery.Endpoint("192.168.1.30", 45678)),
342-                () -> events.add("mdns"));
343-
344-        NetworkTransportSelector selector = createSelector(
345-                true, true, (host, port, timeout, signal) -> true, mdns);
346-
--
421-        NetworkTransportSelector selector = createSelector(
422-                false, true,
423-                (host, port, timeout, signal) -> false,
424-                mdnsWithEndpoints(
425-                        Collections.singletonList(
426:                                new AdbMdnsDiscovery.Endpoint("192.168.1.40", 45679)),
427-                        () -> { }));
428-
429-        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
430-                client, selector,
431-                (candidate, signal) -> {
--
456-        NetworkTransportSelector selector = createSelector(
457-                false, true,
458-                (host, port, timeout, signal) -> false,
459-                mdnsWithEndpoints(
460-                        Collections.singletonList(
461:                                new AdbMdnsDiscovery.Endpoint("192.168.1.50", 45680)),
462-                        () -> discoveryCount[0]++));
463-
464-        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
465-                client, selector,
466-                (candidate, signal) -> {
--
484-
485-    private static NetworkTransportSelector createSelector(
486-            boolean tcpEnabled,
487-            boolean wirelessAvailable,
488-            TcpEndpointProbe probe,
489:            AdbMdnsDiscovery mdns) {
490-
491-        NetworkPreferences preferences = new NetworkPreferences() {
492-            @Override public boolean isTcpModeEnabled() { return tcpEnabled; }
493-            @Override public void setTcpModeEnabled(boolean enabled) { }
494-            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
--
509-        };
510-
511-        return new NetworkTransportSelector(preferences, availability, probe, mdns);
512-    }
513-
514:    private static AdbMdnsDiscovery mdnsWithEndpoints(
515:            List<AdbMdnsDiscovery.Endpoint> endpoints,
516-            Runnable onConnectionDiscovery) {
517:        return new AdbMdnsDiscovery() {
518-            @Override
519-            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
520-                return Collections.emptyList();
521-            }
522-
--
547-            @Override public boolean isMulticastDiscoveryAvailable() { return false; }
548-        };
549-
550-        TcpEndpointProbe probe = (host, port, timeout, signal) -> true;
551-
552:        AdbMdnsDiscovery mdns = new AdbMdnsDiscovery() {
553-            @Override
554-            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
555-                return Collections.emptyList();
556-            }
557-

manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt
14-import androidx.fragment.app.DialogFragment
15-import androidx.fragment.app.FragmentManager
16-import androidx.lifecycle.MutableLiveData
17-import com.google.android.material.dialog.MaterialAlertDialogBuilder
18-import moe.shizuku.manager.R
19:import moe.shizuku.manager.adb.AdbMdns
20-import moe.shizuku.manager.databinding.AdbDialogBinding
21-import moe.shizuku.manager.starter.StarterActivity
22-import moe.shizuku.manager.utils.EnvironmentUtils
23-
24-@RequiresApi(Build.VERSION_CODES.R)
25-class AdbDialogFragment : DialogFragment() {
26-
27-    private lateinit var binding: AdbDialogBinding
28:    private lateinit var adbMdns: AdbMdns
29-    private val port = MutableLiveData<Int>()
30-
31-    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
32-        val context = requireContext()
33-        binding = AdbDialogBinding.inflate(layoutInflater)
34:        adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) {
35-            port.postValue(it)
36-        }
37-
38-        val port = EnvironmentUtils.getAdbTcpPort()
39-

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
15-import kotlinx.coroutines.launch
16-import moe.shizuku.manager.AppConstants
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.ShizukuSettings.LaunchMethod
19-import moe.shizuku.manager.adb.AdbClient
20:import moe.shizuku.manager.adb.AdbMdns
21-import moe.shizuku.manager.starter.Starter
22-import moe.shizuku.manager.utils.UserHandleCompat
23-import rikka.shizuku.Shizuku
24-import java.util.concurrent.CountDownLatch
25-import java.util.concurrent.TimeUnit
--
62-        Settings.Global.putInt(cr, Settings.Global.ADB_ENABLED, 1)
63-        Settings.Global.putLong(cr, "adb_allowed_connection_time", 0L)
64-        val pending = goAsync()
65-        CoroutineScope(Dispatchers.IO).launch {
66-            val latch = CountDownLatch(1)
67:            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
68:                if (port <= 0) return@AdbMdns
69-                try {
70-                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
71:                    val client = AdbClient("127.0.0.1", port, key)
72:                    client.connect()
73-                    client.shellCommand(Starter.internalCommand, null)
74-                    client.close()
75-                } catch (_: Exception) {
76-                }
77-                latch.countDown()

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
63-    private var pairingJob: Job? = null
64-
65-    @Volatile
66-    private var activeClient: AdbPairingClient? = null
67-
68:    private var adbMdns: AdbMdns? = null
69-
70-    private val observer = Observer<Int> { port ->
71-        Log.i(tag, "Pairing service port: $port")
72-        if (port <= 0) return@Observer
73-
--
165-    }
166-
167-    private fun startSearch() {
168-        if (started) return
169-        started = true
170:        adbMdns = AdbMdns(this, AdbMdns.TLS_PAIRING, observer).apply { start() }
171-    }
172-
173-    private fun stopSearch() {
174-        if (!started) return
175-        started = false

========== PAIRING INTEGRATION ==========
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
81-    private fun isNotificationEnabled(): Boolean {
82-        val context = this
83-
84-        val nm = context.getSystemService(NotificationManager::class.java)
85:        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
86-        return nm.areNotificationsEnabled() &&
87-                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
88-    }
89-
--
101-        }
102-    }
103-
104-    private fun startPairingService() {
105:        val intent = AdbPairingService.startIntent(this)
106-        try {
107-            startForegroundService(intent)
108-        } catch (e: Throwable) {
109-            Log.e(AppConstants.TAG, "startForegroundService", e)

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
171-    }
172-}
173-
174-@RequiresApi(Build.VERSION_CODES.R)
175:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
176-
177-    private enum class State {
178-        Ready,
179-        ExchangingMsgs,

manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
5-/**
6- * Canonical Manager ADB identity.
7- * Uses the existing Manager preferences and Android Keystore alias.
8- */
9:object ManagerAdbIdentity {
10-    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
11-        AdbKey(
12-            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
13-            "shizuku"

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
25-import rikka.core.ktx.unsafeLazy
26-import java.net.ConnectException
27-
28-@TargetApi(Build.VERSION_CODES.R)
29:class AdbPairingService : Service() {
30-
31-    companion object {
32-
33-        const val notificationChannel = "adb_pairing"
34-
35:        private const val tag = "AdbPairingService"
36-
37-        private const val notificationId = 1
38-        private const val replyRequestId = 1
39-        private const val stopRequestId = 2
40-        private const val retryRequestId = 3
41-        private const val startAction = "start"
42-        private const val stopAction = "stop"
43-        private const val replyAction = "reply"
44:        private const val remoteInputResultKey = "paring_code"
45-        private const val portKey = "pairing_port"
46-
47-        fun startIntent(context: Context): Intent {
48:            return Intent(context, AdbPairingService::class.java).setAction(startAction)
49-        }
50-
51-        private fun stopIntent(context: Context): Intent {
52:            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
53-        }
54-
55-        private fun replyIntent(context: Context, port: Int): Intent {
56:            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
57-        }
58-    }
59-
60-    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
--
62-    @Volatile
63-    private var pairingJob: Job? = null
64-
65-    @Volatile
66:    private var activeClient: AdbPairingClient? = null
67-
68-    private var adbMdns: AdbMdns? = null
69-
70-    private val observer = Observer<Int> { port ->
--
195-            return workingNotification
196-        }
197-
198-        pairingJob = serviceScope.launch {
199:            var client: AdbPairingClient? = null
200-            try {
201:                val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
202-                currentCoroutineContext().ensureActive()
203-
204:                val pairingClient = AdbPairingClient("127.0.0.1", port, code, key)
205-                client = pairingClient
206-                activeClient = pairingClient
207-
208-                val success = pairingClient.use {
--
237-        val text: String?
238-
239-        if (success) {
240-            Log.i(tag, "Pair succeed")
241:            AdbPairingState.setPaired(true)
242-
243-            title = getString(R.string.notification_adb_pairing_succeed_title)
244-            text = getString(R.string.notification_adb_pairing_succeed_text)
245-
--
251-                is ConnectException -> {
252-                    getString(R.string.cannot_connect_port)
253-                }
254-                is AdbInvalidPairingCodeException -> {
255:                    getString(R.string.paring_code_is_wrong)
256-                }
257-                is AdbKeyException -> {
258-                    getString(R.string.adb_error_key_store)
259-                }
--
325-    }
326-
327-    private val replyNotificationAction by unsafeLazy {
328-        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
329:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
330-            build()
331-        }
332-
333-        val pendingIntent = PendingIntent.getForegroundService(
--
341-        )
342-
343-        Notification.Action.Builder(
344-            null,
345:            getString(R.string.notification_adb_pairing_input_paring_code),
346-            pendingIntent
347-        )
348-            .addRemoteInput(remoteInput)
349-            .build()

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
4-
5-/**
6- * UI-only pairing indicator. Does not modify ADB keys or system authorization.
7- */
8:object AdbPairingState {
9-
10-    const val KEY_PAIRED = "adb_pairing_visual_paired"
11-
12-    fun isPaired(): Boolean =

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
66-            val latch = CountDownLatch(1)
67-            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
68-                if (port <= 0) return@AdbMdns
69-                try {
70:                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
71-                    val client = AdbClient("127.0.0.1", port, key)
72-                    client.connect()
73-                    client.shellCommand(Starter.internalCommand, null)
74-                    client.close()

manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
1-package moe.shizuku.manager
2-import dev.dspaula.ext.app.ExtAppComposition
3:import moe.shizuku.manager.adb.ManagerAdbIdentity
4-import androidx.work.Configuration
5-
6-import android.app.Application
7-import android.content.Context
--
45-    override fun onCreate() {
46-        super.onCreate()
47-        application = this
48-        init(this)
49:        ExtAppComposition.getInstance(this).initialize(ManagerAdbIdentity.key)
50-    }
51-
52-}

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
171-        postResult()
172-
173-        GlobalScope.launch(Dispatchers.IO) {
174-            val key = try {
175:                moe.shizuku.manager.adb.ManagerAdbIdentity.key
176-            } catch (e: Throwable) {
177-                e.printStackTrace()
178-                sb.append('\n').append(Log.getStackTraceString(e))
179-

manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
4-import android.util.Log
5-import com.google.android.material.dialog.MaterialAlertDialogBuilder
6-import dev.dspaula.ext.app.ExtAppComposition
7-import moe.shizuku.manager.R
8:import moe.shizuku.manager.adb.AdbPairingState
9-import rikka.shizuku.Shizuku
10-
11-/**
12- * Shared manual-stop flow for the home card and the options menu.

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
28-import kotlinx.coroutines.ensureActive
29-import kotlinx.coroutines.launch
30-import androidx.lifecycle.viewModelScope
31-import moe.shizuku.manager.R
32:import moe.shizuku.manager.adb.AdbPairingState
33-import moe.shizuku.manager.ShizukuSettings
34-import moe.shizuku.manager.adb.*
35-import moe.shizuku.manager.databinding.AdbPairDialogBinding
36-import rikka.lifecycle.viewModels
--
140-                    is ConnectException -> {
141-                        binding.port.error = context.getString(R.string.cannot_connect_port)
142-                    }
143-                    is AdbInvalidPairingCodeException -> {
144:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
145-                    }
146-                    is AdbPairingProtocolException -> {
147-                        binding.pairingCode.error = context.getString(R.string.dialog_adb_pairing_failed)
148-                    }
--
178-        _port.postValue(it)
179-    }
180-
181-    @Volatile
182:    private var activeClient: AdbPairingClient? = null
183-
184-    private var pairingJob: Job? = null
185-
186-    init {
--
190-    fun run(port: Int, password: String) {
191-        if (pairingJob?.isActive == true) return
192-
193-        pairingJob = viewModelScope.launch(Dispatchers.IO) {
194:            var client: AdbPairingClient? = null
195-            try {
196-                val key = try {
197:                    moe.shizuku.manager.adb.ManagerAdbIdentity.key
198-                } catch (e: Throwable) {
199-                    throw AdbKeyException(e)
200-                }
201-
202-                currentCoroutineContext().ensureActive()
203-
204:                val pairingClient = AdbPairingClient("127.0.0.1", port, password, key)
205-                client = pairingClient
206-                activeClient = pairingClient
207-
208-                val success = pairingClient.use {
--
211-                }
212-
213-                currentCoroutineContext().ensureActive()
214-                if (success) {
215:                    AdbPairingState.setPaired(true)
216-                    _result.postValue(null)
217-                } else {
218-                    _result.postValue(AdbPairingProtocolException())
219-                }

manager/src/main/AndroidManifest.xml
146-            </intent-filter>
147-        </activity>
148-
149-        <service
150:            android:name=".adb.AdbPairingService"
151-            android:enabled="true"
152-            android:exported="false"
153-            android:foregroundServiceType="shortService" />
154-

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
17-import kotlinx.coroutines.Dispatchers
18-import kotlinx.coroutines.launch
19-import kotlinx.coroutines.withContext
20-import moe.shizuku.manager.R
21:import moe.shizuku.manager.adb.AdbPairingState
22-import moe.shizuku.manager.ShizukuSettings
23-import moe.shizuku.manager.app.AppBarActivity
24-import moe.shizuku.manager.databinding.AboutDialogBinding
25-import moe.shizuku.manager.databinding.HomeActivityBinding
--
60-    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
61-    private val pairingPreferences by lazy { ShizukuSettings.getPreferences() }
62-    private val pairingPreferenceListener =
63-        SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
64:            if (key == AdbPairingState.KEY_PAIRED) {
65-                adapter.updateData()
66-            }
67-        }
68-

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
1-package moe.shizuku.manager.home
2-
3-import android.os.Build
4:import moe.shizuku.manager.adb.AdbPairingState
5-import moe.shizuku.manager.management.AppsViewModel
6-import moe.shizuku.manager.utils.EnvironmentUtils
7-import moe.shizuku.manager.utils.UserHandleCompat
8-import rikka.recyclerview.IdBasedRecyclerViewAdapter
--
68-            // Keep this card visible while running so its main button can stop Shizuku.
69-            if (running || wirelessAdbAvailable) {
70-                addItem(
71-                    StartWirelessAdbViewHolder.CREATOR,
72:                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
73-                    ID_START_WADB
74-                )
75-            }
76-

manager/src/main/res/values-b+es+419/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3:    <string name="paring_code_is_wrong">El código de emparejamiento es incorrecto.</string>
4:    <string name="dialog_adb_pairing_paring_code">Código de emparejamiento</string>
5-    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
6-    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
7-    <string name="dialog_adb_discovery_message">Habilite \"Depuración inalámbrica\" en \"Opciones de desarrollador\". La \"depuración inalámbrica\" se desactiva automáticamente cuando cambia la red.
8-\n
--
102-    <string name="rish_description">Con %1$s, en cualquier aplicación de terminal, puede conectarse e interactuar con el shell que ejecuta Shizuku. &lt;p&gt;Acerca del uso detallado %1$s, toca para ver el documento.</string>
103-    <string name="adb_pairing_tutorial_content_notification">Shizuku te enviará una notificación para completar la vinculación</string>
104-    <string name="home_wireless_adb_description">A partir de Android 11 o menor, puedes activar la opción de depuración inalámbrica y ejecutar Shizuku desde tu dispositivo, sin necesidad de conectar a una computadora.&lt;p&gt;Por favor revisa la primera guía de paso a paso.</string>
105-    <string name="home_wireless_adb_view_guide_button">Guía paso a paso</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digita el código en la notificación para completar el emparejamiento.</string>
107:    <string name="notification_adb_pairing_input_paring_code">Ingresar código de emparejamiento</string>
108-    <string name="adb_pairing_tutorial_title">Vincula Shizuku con tu dispositivo</string>
109-    <string name="home_wireless_adb_description_pre_11">Versiones anteriores a Android 11, es necesario conectar a una computadora para activar la depuración inalámbrica.</string>
110-    <string name="notification_settings">Opciones de Notificacion</string>
111-    <string name="notification_adb_pairing_failed_title">¡Hubo un problema al emparejar!</string>

manager/src/main/res/values-de/strings.xml
78-    <string name="adb_pair_required">Bitte zuerst den Kopplungschritt durchführen.</string>
79-    <string name="adb_error_key_store">Schlüssel für kabelloses Debugging kann nicht generiert werden.
80-\nDies kann daran liegen, dass der KeyStore-Mechanismus dieses Geräts defekt ist.</string>
81-    <string name="adb_pairing_requires_multi_window_reason">Der Kopplungsdialog muss immer sichtbar sein. Den Split-Screen Modus zu benutzen, ist der einzige Weg diese App und den Systemdialog zur selben Zeit sichtbar zu lassen.</string>
82:    <string name="dialog_adb_pairing_paring_code">Kopplungscode</string>
83:    <string name="paring_code_is_wrong">Kopplungscode ist falsch.</string>
84-    <string name="dialog_adb_pairing_message">Bitte die Kopplung mit den folgenden Schritten straten: \"Entwickleroptionen\" - \"Kabelloses Debugging\" - \"Gerät mit Pairing-Code koppeln\".
85-\n
86-\nNachdem der Kopplungsrozess gestartet wurde, können Sie den Pairing-Code eingeben.</string>
87-    <string name="cannot_connect_port">Verbindung zum kabellosen Debugging-Dienst nicht möglich.</string>
--
102-    <string name="home_wireless_adb_description">Unter Android 11 oder höher können Sie Wireless Debugging aktivieren und Shizuku direkt von Ihrem Gerät aus starten, ohne eine Verbindung zu einem Computer herzustellen.&lt;p&gt;Bitte zuerst die Schritt-für-Schritt-Anleitung ansehen.</string>
103-    <string name="notification_adb_pairing_service_found_title">Kopplungsdienst gefunden</string>
104-    <string name="adb_pairing_tutorial_title">Shizuku mit Ihrem Gerät koppeln</string>
105-    <string name="adb_pairing_tutorial_content_steps">\"Entwickleroptionen\" - \"Kabelloses Debugging\" wählen. Auf \"Gerät mit Pairing-Code koppeln\", ein sechsstelligen Code ist zusehen.</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Code aus der Benachrichtigung eingeben, um die Kopplung abzuschließen.</string>
107-    <string name="adb_pairing_tutorial_content_miui_2">Andernfalls können Sie den Kopplungscode möglicherweise nicht über die Meldung eingeben.</string>
108-    <string name="notification_adb_pairing_stop_searching">Suche beenden</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">Nach Kopplungsdienst suchen</string>
110-    <string name="notification_adb_pairing_succeed_title">Erfolgreich gekoppelt</string>
111-    <string name="notification_adb_pairing_succeed_text">Sie können den Shizuku-Dienst jetzt starten.</string>
112-    <string name="notification_adb_pairing_failed_title">Koppeln fehlgeschlagen</string>
113-    <string name="notification_adb_pairing_retry">Wiederholen</string>
114-    <string name="notification_channel_adb_pairing">Kabellose Debugging-Kopplung</string>
115:    <string name="notification_adb_pairing_input_paring_code">Kopplungscode eingeben</string>
116-    <string name="notification_adb_pairing_working_title">Koppeln läuft</string>
117-    <string name="adb_pairing_tutorial_content_notification">Eine Benachrichtigung von Shizuku wird Ihnen helfen, die Kopplung abzuschließen.</string>
118-    <string name="home_wireless_adb_description_pre_11">Vor Android 11 ist eine Verbindung zu einem Computer erforderlich, um Wireless Debugging zu aktivieren.</string>
119-    <string name="home_wireless_adb_view_guide_button">Schritt-für-Schritt-Anleitung</string>

manager/src/main/res/values-pt-rBR/strings.xml
68-\nApós o início do pareamento, você poderá colocar o código de pareamento gerado.</string>
69-    <string name="dialog_wireless_adb_not_enabled">A Depuração via Wireless não está ativada.
70-\nObserve que, antes do Android 11, para habilitar a Depuração via Wireless a conexão com um computador é obrigatória.</string>
71-    <string name="cannot_connect_port">Não é possível conectar ao serviço de Depuração via Wireless.</string>
72:    <string name="paring_code_is_wrong">O código de pareamento está errado.</string>
73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
74-    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
75-    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
76-    <string name="adb_pairing">Vinculando</string>
77-    <string name="adb_unpair">Desvincular</string>
--
104-    <string name="notification_adb_pairing_failed_title">Falha no pareamento</string>
105-    <string name="adb_pairing_tutorial_content_miui">Os usuários da MIUI podem precisar mudar o estilo de notificação de \"MIUI\" para \"Android\". Para isso, acesse \"Configurações\", em seguida toque em \"Notificações\", em seguida toque em \"Área de Notificação\". Se você não usa MIUI, ignore isso.</string>
106-    <string name="notification_adb_pairing_succeed_title">Pareamento concluído</string>
107-    <string name="adb_pairing_tutorial_content_steps">Acesse as \"Opções do desenvolvedor\", em seguida \"Depuração por Wi-Fi\". Toque em \"Parear o dispositivo com código de pareamento\", você verá um código de seis dígitos.</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código de 6 dígitos na notificação para concluir o pareamento.</string>
109-    <string name="adb_pairing_tutorial_content_notification">Uma notificação do Shizuku ajudará você a concluir o pareamento.</string>
110-    <string name="notification_adb_pairing_service_found_title">Serviço de pareamento encontrado</string>
111-    <string name="notification_adb_pairing_stop_searching">Parar de procurar</string>
112-    <string name="notification_adb_pairing_working_title">Processando pareamento</string>
--
118-    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
119-    <string name="notification_settings">Opções de notificações</string>
120-    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
121-    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
122:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
123-    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
124-    <string name="notification_adb_pairing_retry">Tentar novamente</string>
125-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
126-    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>

manager/src/main/res/values-fil/strings.xml
40-    <string name="adb_pairing_tutorial_content_left_is_clickable">Tandaan, ang kaliwang bahagi ng \"Wireless na pag-debug\" ay napipindot, nagbubukas ito ng bagong pahina. Mali kung pipindutin mo lang ang switch sa kanan.</string>
41-    <string name="adb_pairing_tutorial_content_miui_2">Kung hindi mo ito gagawin, maaaring hindi mo mailalagay ang code ng pagpapares sa notipikasyon.</string>
42-    <string name="adb_pairing_tutorial_content_miui">Maaaring kailangan ng mga gumagamit ng MIUI na gawing \"Android\" ang estilo ng notipikasyon sa \"Notification\" - \"Notification shade\" sa system settings.</string>
43-    <string name="adb_pairing_tutorial_content_notification_blocked">Kailangan mong makisalamuha sa isang notipikasyon mula sa Shizuku para makumpleto ang proseso sa pagpapares. Mangyaring payagan ang Shizuku na magpadala ng mga notipikasyon.</string>
44:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Ilagay ang code sa notipikasyon para makumpleto ang pagpapares.</string>
45-    <string name="adb_pairing_tutorial_content_steps">Pumunta sa \"Mga opsyon ng developer\" - \"Wireless na pag-debug\". Pindutin ang \"Pinapares ang device gamit ang code ng pagpapares\", may anim-na-numerong code kang makikita.</string>
46-    <string name="adb_pairing_tutorial_content_notification">Tutulungan ka ng isang notipikasyon mula sa Shizuku na tapusin ang pagpapares.</string>
47-    <string name="adb_pairing_tutorial_title">Ipares ang Shizuku sa device mo</string>
48-    <string name="notification_settings">Mga opsyon sa notipikasyon</string>
--
57-\nMailalagay mo ang code ng pagpapares pagkatapos magsimula ang proseso ng pagpapares.</string>
58-    <string name="dialog_wireless_adb_not_enabled">Hindi nakabukas ang wireless na pag-debug.
59-\nTandaan, kailangang kumonekta sa kompyuter para mabuksan ang wireless na pag-debug sa Android 10 pababa.</string>
60-    <string name="cannot_connect_port">Hindi makakonekta sa serbisyo ng wireless na pag-debug.</string>
61:    <string name="paring_code_is_wrong">Mali ang code ng pagpapares.</string>
62:    <string name="dialog_adb_pairing_paring_code">Code ng pagpapares</string>
63-    <string name="dialog_adb_pairing_discovery">Hinahanap ang serbisyo ng pagpapares</string>
64-    <string name="dialog_adb_pairing_title">Makipagpares sa device</string>
65-    <string name="adb_pairing">Pagpapares</string>
66-    <string name="dialog_adb_invalid_port">Ang port ay isang integer mula 1 hanggang 65535.</string>
--
93-    <string name="notification_adb_pairing_stop_searching">Ihinto ang paghahanap</string>
94-    <string name="notification_adb_pairing_service_found_title">Nakahanap ng serbisyo sa pagpapares</string>
95-    <string name="notification_adb_pairing_searching_for_service_title">Naghahanap ng serbisyo sa pagpapares</string>
96-    <string name="notification_service_start_no_root">Hindi nakakuha ng pahintulot sa root.</string>
97:    <string name="notification_adb_pairing_input_paring_code">Ilagay ang code ng pagpapares</string>
98-    <string name="notification_channel_adb_pairing">Pagpapares ng wireless na pag-debug</string>
99-    <string name="notification_working">Inaasikaso…</string>
100-    <string name="notification_service_start_failed">Nagkaproblema sa pagsisimula ng serbisyo ng Shizuku.</string>
101-    <string name="notification_service_starting">Nagsisimula ang serbisyo ng Shizuku…</string>

manager/src/main/res/values-ro/strings.xml
16-    <string name="dialog_adb_port">Port</string>
17-    <string name="dialog_adb_invalid_port">Portul este un număr întreg cuprins între 1 și 65535.</string>
18-    <string name="dialog_adb_pairing_title">Asociază cu dispozitivul</string>
19-    <string name="dialog_adb_pairing_discovery">Se caută serviciul de asociere</string>
20:    <string name="paring_code_is_wrong">Codul de asociere este greșit.</string>
21:    <string name="dialog_adb_pairing_paring_code">Cod de asociere</string>
22-    <string name="adb_pairing">Asociere</string>
23-    <string name="cannot_connect_port">Nu se poate conecta la serviciul de depanare wireless.</string>
24-    <string name="adb_error_key_store">Nu se poate genera cheia pentru depanarea wireless.
25-\nAcest lucru se poate datora faptului că mecanismul KeyStore al acestui dispozitiv este defect.</string>
--
71-    <string name="notification_service_starting">Serviciul Shizuku pornește…</string>
72-    <string name="notification_service_start_failed">Pornirea serviciului Shizuku a eșuat.</string>
73-    <string name="notification_service_start_no_root">Nu s-a putut solicita permisiunea root.</string>
74-    <string name="notification_working">Se lucrează…</string>
75:    <string name="notification_adb_pairing_input_paring_code">Introdu codul de asociere</string>
76-    <string name="notification_adb_pairing_searching_for_service_title">Se caută serviciul de asociere</string>
77-    <string name="notification_adb_pairing_service_found_title">S-a găsit serviciul de asociere</string>
78-    <string name="notification_adb_pairing_working_title">Asociere în curs</string>
79-    <string name="notification_adb_pairing_succeed_title">Asociere reușită</string>
--
108-\nDupă începerea procesului de asociere, vei putea introduce codul de asociere.</string>
109-    <string name="adb_pairing_requires_multi_window">Intră mai întâi în modul ecran divizat (ferestre multiple).</string>
110-    <string name="adb_pairing_requires_multi_window_reason">Sistemul necesită dialogul de asociere întotdeauna vizibil, utilizarea modului ecran divizat este singura modalitate de a lăsa această aplicație și dialogul de sistem vizibile în același timp.</string>
111-    <string name="adb_pairing_tutorial_content_steps">Accesează „Opțiuni dezvoltator” - „Depanare wireless”. Atinge „Asociere dispozitiv cu codul de asociere”, vei vedea un cod din șase cifre.</string>
112:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introdu codul în notificare pentru a finaliza asocierea.</string>
113-    <string name="adb_pairing_tutorial_content_notification_blocked">Procesul de asociere necesită să interacționarea cu o notificare de la Shizuku. Permite lui Shizuku să afișeze notificări.</string>
114-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Unele sisteme (cum ar fi MIUI) nu permit aplicațiilor să acceseze rețeaua atunci când nu sunt vizibile, chiar dacă aplicația folosește serviciul din prim-plan ca standard. Dezactivarea funcțiilor de optimizare a bateriei pentru Shizuku pe astfel de sisteme este necesară.</string>
115-    <string name="home_learn_more_description">Află cum să dezvolți cu Shizuku</string>
116-    <string name="app_management_dialog_adb_is_limited_message">Este foarte posibil ca producătorul dispozitivului să limiteze permisiunea adb.&lt;p&gt;Este posibil să existe o soluție pentru acest sistem în &lt;b&gt;&lt;a href=\"%1$s\"&gt;acest document&lt;/a&gt;&lt;/b&gt;.</string>

manager/src/main/res/values-zh-rCN/strings.xml
55-    <string name="settings_translation_summary">帮助我们将 %s 翻译至您的语言</string>
56-    <string name="dialog_adb_port">端口号</string>
57-    <string name="adb_pairing">配对</string>
58-    <string name="dialog_adb_pairing_title">与设备配对</string>
59:    <string name="dialog_adb_pairing_paring_code">配对码</string>
60-    <string name="starter">启动程序</string>
61-    <string name="dialog_adb_invalid_port">端口号是一个 1 至 65535 的整数。</string>
62-    <string name="home_wireless_adb_title"><![CDATA[通过无线调试启动]]></string>
63-    <string name="home_wireless_adb_description"><![CDATA[在 Android 11 或更高版本上，您可以直接从您的设备启用无线调试并启动 Shizuku，无需连接到计算机。<p>请先查看分步骤指南。]]></string>
64-    <string name="action_stop">停止 Shizuku</string>
65-    <string name="dialog_stop_message">Shizuku 服务将被停止。</string>
66:    <string name="paring_code_is_wrong">配对码错误。</string>
67-    <string name="cannot_connect_port">无法连接至无线调试服务。</string>
68-    <string name="adb_pairing_requires_multi_window">请先进入分屏（多窗口）模式。</string>
69-    <string name="adb_error_key_store">无法为无线调试生成密钥。\n这可能是因为此设备上的 KeyStore 机制已损坏。</string>
70-    <string name="adb_pair_required">请先进行配对步骤。</string>
--
101-<p>有关 %1$s 的具体使用方式，点按以阅读文档。
102-]]></string>
103-    <string name="adb_pairing_tutorial_title">将 Shizuku 与您的设备配对</string>
104-    <string name="adb_pairing_tutorial_content_steps">进入“开发者选项”-“无线调试”。点按“使用配对码配对设备”，您将看到一个六位数字代码。</string>
105:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中输入代码来完成配对。</string>
106-    <string name="adb_pairing_tutorial_content_finish">返回到 Shizuku 并启动 Shizuku。</string>
107-    <string name="notification_channel_adb_pairing">无线调试配对</string>
108:    <string name="notification_adb_pairing_input_paring_code">输入配对码</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">正在搜索配对服务</string>
110-    <string name="notification_adb_pairing_service_found_title">已找到配对服务</string>
111-    <string name="notification_adb_pairing_stop_searching">停止搜索</string>
112-    <string name="notification_adb_pairing_working_title">正在进行配对</string>

manager/src/main/res/values-fa/strings.xml
29-    <string name="dialog_adb_invalid_port">درگاه یک عدد صحیح از ۱ تا ۶۵۵۳۵ است.</string>
30-    <string name="adb_pairing">مرتبط کردن</string>
31-    <string name="dialog_adb_pairing_title">مرتبط کردن با دستگاه</string>
32-    <string name="dialog_adb_pairing_discovery">جستجوی خدمات مرتبط کردن</string>
33:    <string name="dialog_adb_pairing_paring_code">رمز مرتبط کردن</string>
34:    <string name="paring_code_is_wrong">رمز مرتبط کردن اشتباه است.</string>
35-    <string name="cannot_connect_port">نمی توان به خدمات اشکال زدایی بی‌سیم متصل شد.</string>
36-    <string name="dialog_wireless_adb_not_enabled">اشکال‌زدایی بی‌سیم فعال نیست.\nتوجه داشته باشید، قبل از اندروید ۱۱، برای فعال کردن اشکال‌زدایی بی‌سیم، اتصال به رایانه ضروری است.</string>
37-    <string name="dialog_adb_pairing_message">لطفاً مرتبط کردن را با مراحل زیر شروع کنید: \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" - \"مرتبط کردن دستگاه با استفاده از رمز مرتبط سازی\".\n\nپس از شروع فرآیند جفت‌سازی، می‌توانید رمز جفت‌سازی را وارد کنید.</string>
38-    <string name="adb_pairing_requires_multi_window">لطفاً ابتدا وارد حالت تقسیم صفحه (چند پنجره) شوید.</string>
--
43-    <string name="notification_settings">گزینه های اعلان</string>
44-    <string name="adb_pairing_tutorial_title">برنامه Shizuku را با دستگاه خود مرتبط کنید</string>
45-    <string name="adb_pairing_tutorial_content_notification">یک اعلان از Shizuku به شما امکان می دهد مرتبط کردن را تکمیل کنید.</string>
46-    <string name="adb_pairing_tutorial_content_steps">وارد \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" شوید.  روی \"مرتبط کردن دستگاه با رمز مرتبط‌سازی\" ضربه بزنید، یک رمز شش رقمی خواهید دید.</string>
47:    <string name="adb_pairing_tutorial_content_enter_pairing_code">برای تکمیل مرتبط سازی، رمز شش رقمی را در اعلان وارد کنید.</string>
48-    <string name="adb_pairing_tutorial_content_notification_blocked">فرآیند مرتبط شدن به شما نیاز دارد که با اعلان Shizuku تعامل داشته باشید. لطفاً به Shizuku اجازه دهید تا اعلان‌ها را ارسال کند.</string>
49-    <string name="adb_pairing_tutorial_content_miui">کاربران MIUI ممکن است نیاز داشته باشند که در تنظیمات دستگاه، سبک اعلان را به \"اندروید\" از \"اعلان ها\" - \"سایه اعلان\" تغییر دهند.</string>
50-    <string name="adb_pairing_tutorial_content_miui_2">در غیر این صورت، ممکن است نتوانید رمز مرتبط سازی را از اعلان وارد کنید.</string>
51-    <string name="adb_pairing_tutorial_content_left_is_clickable">لطفاً توجه داشته باشید، قسمت سمت راست گزینه \"اشکال زدایی بی‌سیم\" قابل لمس است، با ضربه زدن روی آن صفحه جدیدی باز می شود. فقط روشن کردن دکمه سمت چپ کافی نیست.</string>
--
115-    <string name="notification_service_start_failed">راه‌اندازی خدمات Shizuku ناموفق بود.</string>
116-    <string name="notification_service_start_no_root">درخواست مجوز دسترسی ریشه (روت) انجام نشد.</string>
117-    <string name="notification_working">در حال کار کردن…</string>
118-    <string name="notification_channel_adb_pairing">مرتبط سازی اشکال‌زدایی بی‌سیم</string>
119:    <string name="notification_adb_pairing_input_paring_code">وارد کردن رمز مرتبط سازی</string>
120-    <string name="notification_adb_pairing_searching_for_service_title">جستجوی خدمات مرتبط سازی</string>
121-    <string name="notification_adb_pairing_service_found_title">خدمات مرتبط سازی پیدا شد</string>
122-    <string name="notification_adb_pairing_stop_searching">توقف جستجو</string>
123-    <string name="notification_adb_pairing_working_title">مرتبط سازی در حال انجام است</string>

manager/src/main/res/values-vi/strings.xml
16-    <string name="dialog_adb_port">Cổng</string>
17-    <string name="dialog_adb_invalid_port">Cổng là một số nguyên nằm trong khoảng từ 1 đến 65535.</string>
18-    <string name="dialog_adb_pairing_title">Ghép nối với thiết bị</string>
19-    <string name="dialog_adb_pairing_discovery">Đang tìm kiếm dịch vụ ghép nối</string>
20:    <string name="dialog_adb_pairing_paring_code">Mã ghép nối</string>
21-    <string name="adb_pairing">Ghép nối</string>
22-    <string name="adb_pairing_requires_multi_window">Vui lòng vào chế độ chia đôi màn hình (đa cửa sổ) trước.</string>
23-    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
24-    <string name="home_root_title">Bắt đầu (cho các thiết bị đã root)</string>
--
84-    <string name="translation_contributors">The Primal Pea, ngatngay</string>
85-    <string name="home_status_service_version_update">Phiên bản %2$s, %1$s&lt;br&gt;Bắt đầu lại để cập nhật lên phiên bản %3$s</string>
86-    <string name="home_adb_description">Đối với thiết bị không có root, bạn cần sử dụng adb để khởi động Shizuku (yêu cầu kết nối máy tính). Quá trình này cần được lặp lại mỗi khi thiết bị được khởi động lại. Vui lòng <b><a href="%1$s">đọc phần trợ giúp</a></b>.</string>
87-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* Có một số cân nhắc khác, vui lòng xác nhận rằng bạn đã đọc phần trợ giúp trước.</string>
88:    <string name="paring_code_is_wrong">Mã ghép nối sai.</string>
89-    <string name="cannot_connect_port">Không thể kết nối với dịch vụ gỡ lỗi không dây.</string>
90-    <string name="dialog_wireless_adb_not_enabled">Gỡ lỗi không dây không được kích hoạt.
91-\nLưu ý, trước Android 11, để kích hoạt tính năng gỡ lỗi không dây, kết nối máy tính là điều bắt buộc.</string>
92-    <string name="dialog_adb_pairing_message">Vui lòng bắt đầu ghép nối theo các bước sau: \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi không dây\" - \"Ghép nối thiết bị bằng mã ghép nối\".
--
104-    <string name="adb_pairing_tutorial_content_miui">Người dùng MIUI có thể cần chuyển kiểu thông báo sang \"Android\" từ \"Thông báo\" - \"Bóng thông báo\" trong cài đặt hệ thống.</string>
105-    <string name="notification_adb_pairing_succeed_text">Bạn có thể khởi động dịch vụ Shizuku ngay bây giờ.</string>
106-    <string name="notification_adb_pairing_failed_title">Ghép nối thất bại</string>
107-    <string name="notification_adb_pairing_retry">Thử lại</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Nhập mã vào thông báo để hoàn tất quá trình ghép nối.</string>
109-    <string name="adb_pairing_tutorial_content_notification">Một thông báo từ Shizuku sẽ giúp bạn hoàn thành việc ghép nối.</string>
110-    <string name="adb_pairing_tutorial_content_steps">Nhập \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi qua Wi-Fi\". Nhấn vào \"Ghép nối thiết bị bằng mã ghép nối\", bạn sẽ thấy một mã gồm sáu chữ số.</string>
111-    <string name="adb_pairing_tutorial_title">Ghép nối Shizuku với thiết bị của bạn</string>
112-    <string name="notification_settings">Tùy chọn thông báo</string>
113-    <string name="adb_pairing_tutorial_content_notification_blocked">Quá trình ghép nối cần bạn tương tác với thông báo từ Shizuku. Vui lòng cho phép Shizuku đăng thông báo.</string>
114-    <string name="notification_channel_adb_pairing">Ghép nối gỡ lỗi qua Wi-Fi</string>
115:    <string name="notification_adb_pairing_input_paring_code">Nhập mã ghép nối</string>
116-    <string name="home_wireless_adb_view_guide_button">Hướng dẫn từng bước</string>
117-    <string name="adb_pairing_tutorial_content_finish">Quay lại với Shizuku và khởi động Shizuku.</string>
118-    <string name="notification_adb_pairing_searching_for_service_title">Đang tìm kiếm dịch vụ ghép nối</string>
119-    <string name="notification_adb_pairing_service_found_title">Đã tìm thấy dịch vụ ghép nối</string>

manager/src/main/res/values-th/strings.xml
23-    <string name="notification_adb_pairing_working_title">กำลังจับคู่</string>
24-    <string name="notification_adb_pairing_stop_searching">หยุดค้นหา</string>
25-    <string name="notification_adb_pairing_service_found_title">พบบริการการจับคู่</string>
26-    <string name="notification_adb_pairing_searching_for_service_title">กำลังค้นหาบริการการจับคู่</string>
27:    <string name="notification_adb_pairing_input_paring_code">ป้อนรหัสการจับคู่</string>
28-    <string name="notification_channel_adb_pairing">การจับคู่การแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
29-    <string name="notification_working">กำลังทำงาน…</string>
30-    <string name="notification_service_start_no_root">ล้มเหลวในการขอการอนุญาตรูท</string>
31-    <string name="notification_service_start_failed">ล้มเหลวในการเริ่มบริการ Shizuku</string>
--
80-    <string name="adb_pairing_tutorial_content_left_is_clickable">โปรดให้ทราบว่า ส่วนด้านซ้ายของตัวเลือก \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" สามารถกดได้ เมื่อแตะแล้วจะเปิดหน้าใหม่ขึ้นมา การแค่เปิดสวิตช์ที่ด้านขวาอย่างเดียวนั้นไม่ถูกต้อง</string>
81-    <string name="adb_pairing_tutorial_content_miui_2">ไม่เช่นนั้นจะไม่สามารถป้อนรหัสการจับคู่ลงในการแจ้งเตือน</string>
82-    <string name="adb_pairing_tutorial_content_miui">ผู้ใช้ MIUI อาจจำเป็นต้องเปลี่ยนสไตล์การแจ้งเตือนเป็น \"Android\" ใน \"การแจ้งเตือน\" -\"เฉดการแจ้งเตือน\" ในการตั้งค่าของระบบ</string>
83-    <string name="adb_pairing_tutorial_content_notification_blocked">กระบวนการจับคู่จำเป็นต้องมีการป้อนข้อมูลลงในการแจ้งเตือนของ Shizuku โปรดอนุญาตให้ Shizuku ส่งการแจ้งเตือน</string>
84:    <string name="adb_pairing_tutorial_content_enter_pairing_code">ป้อนรหัสลงไปในการแจ้งเตือนเพื่อเสร็จสิ้นการจับคู่</string>
85-    <string name="adb_pairing_tutorial_content_steps">เข้าไปยัง \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" แตะ \"จับคู่อุปกรณ์ผ่านรหัสการจับคู่\" ก็จะพบกับรหัสหกตัว</string>
86-    <string name="adb_pairing_tutorial_content_notification">การแจ้งเตือนจาก Shizuku จะช่วยให้เสร็จสิ้นกระบวนการจับคู่</string>
87-    <string name="adb_pairing_tutorial_title">จับคู่ Shizuku กับอุปกรณ์</string>
88-    <string name="notification_settings">ตัวเลือกการแจ้งเตือน</string>
--
91-    <string name="adb_error_key_store">ไม่สามารถสร้างรหัสเพื่อเชื่อมต่อการแก้ไขข้อบกพร่องผ่าน Wi-Fi
92-\nอาจเป็นเพราะกลไกการจัดเก็บรหัสของอุปกรณ์เสียหาย</string>
93-    <string name="adb_pairing_requires_multi_window_reason">ระบบจำเป็นจะต้องให้มีหน้าต่างรหัสการจับคู่แสดงอยู่ตลอดเวลา ใช้โหมดแนกหน้าจอเป็นหนทางเดียวที่จะปล่อยแอปและหน้าต่างของระบบแสดงพร้อมกันในเวลาเดียวกัน</string>
94-    <string name="adb_pairing_requires_multi_window">โปรดเข้าสู่โหมดแยกหน้าจอ (หลายหน้าต่าง) ก่อน</string>
95:    <string name="paring_code_is_wrong">รหัสการจับคู่ไม่ถูกต้อง</string>
96:    <string name="dialog_adb_pairing_paring_code">รหัสการจับคู่</string>
97-    <string name="dialog_adb_pairing_message">โปรดเริ่มจับคู่ตามขั้นตอนนี้: \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" - \"จับคู่อุปกรณ์ด้วยรหัสการจับคู่\"
98-\n
99-\nหลังจากเริ่มกระบวนการจับคู่ จะสามารถป้อนรหัสการจับคู่</string>
100-    <string name="home_wireless_adb_description_pre_11">หาก Android เป็นรุ่นที่เก่ากว่า 11 นั้นจำเป็นต้องเชื่อมต่อกับคอมพิวเตอร์เพื่อเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>

manager/src/main/res/values-sr/strings.xml
20-    <string name="home_status_service_not_running">%1$s se ne izvršava</string>
21-    <string name="home_status_service_is_running">%1$s se izvršava</string>
22-    <string name="dialog_adb_pairing_title">Upari sa uređajem</string>
23-    <string name="dialog_adb_pairing_discovery">Traženje uređaja za uparivanje</string>
24:    <string name="dialog_adb_pairing_paring_code">Kód za uparivanje</string>
25:    <string name="paring_code_is_wrong">Kód za uparivanje je pogrešan.</string>
26-    <string name="cannot_connect_port">Nemoguće je povezivanje sa uslugom bežičnog otklanjanje grešaka.</string>
27-    <string name="dialog_wireless_adb_not_enabled">Bežično otklanjanje grešaka nije omogućeno.
28-\nPrimedba: Pre Android-a 11, omogućavanje bežičnog otklanjanja grešaka bilo je uslovljeno postojanjem konekcije sa računarom.</string>
29-    <string name="dialog_adb_pairing_message">"Molim Vas, započnite proces uparivanja prateći sledeće korake: \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\" - \"Uparivanje  uređaja pomoću kóda za uparivanje\".

manager/src/main/res/values-es/strings.xml
38-    <string name="home_terminal_description">Ejecute comandos atravez de Shizuku en las aplicaciones de terminal que mas le gusten</string>
39-    <string name="home_adb_is_limited_title">Necesitas dar un paso más</string>
40-    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
41-    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
42:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
43:    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
44-    <string name="cannot_connect_port">No se pudo conectar al servicio de depuración inalámbrica.</string>
45-    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
46-    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
47-    <string name="adb_error_key_store">No fue posible generar la clave de la depuración inalámbrica.
--
50-    <string name="development_settings">Opciones para desarrolladores</string>
51-    <string name="notification_settings">Opciones de notificación</string>
52-    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
53-    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
55-    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
56-    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
57-    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
58-    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
--
104-    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
105-    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
106-    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
107-    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
108:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
109-    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
110-    <string name="notification_working">En proceso…</string>
111-    <string name="notification_service_start_no_root">Fallo al pedir permisos root.</string>
112-    <string name="notification_service_start_failed">El inicio del servicio Shizuku a fallado.</string>

manager/src/main/res/values-uk/strings.xml
45-    <string name="grant_dialog_button_deny">Заборонити</string>
46-    <string name="permission_warning_template">Дозволити додатку <b>%1$s</b> таке: %2$s\?</string>
47-    <string name="home_wireless_adb_title">Запуск за допомогою налагоджування через Wi-Fi</string>
48-    <string name="adb_pairing_tutorial_content_notification">Повідомлення від Shizuku допоможе вам закінчити парування.</string>
49:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введіть код в повідомленні щоб завершити парування.</string>
50-    <string name="adb_pairing_tutorial_title">Парувати Shizuku з вашим пристроєм</string>
51-    <string name="notification_settings">Налаштування повідомлень</string>
52-    <string name="adb_pairing_tutorial_content_notification_blocked">Процес парування потребує, щоб ви взаємодіяли із сповіщенням від Shizuku. Будь ласка, дозвольте Shizuku публікувати сповіщення.</string>
53-    <string name="home_wireless_adb_description">Починаючи з Android 11 та вище, ви можете ввімкнути налагодження через WiFi та запустити Shizuku прямо з вашого пристрою, не під\'єднуючись до комп\'ютеру.&lt;p&gt;Будь ласка, спочатку перегляньте інструкцію.</string>
--
60-    <string name="dialog_adb_invalid_port">Порт – це ціле число від 1 до 65535.</string>
61-    <string name="adb_pairing">Парування</string>
62-    <string name="dialog_adb_pairing_title">Спарувати з пристроєм</string>
63-    <string name="dialog_adb_pairing_discovery">Пошук сервісу парування</string>
64:    <string name="dialog_adb_pairing_paring_code">Код парування</string>
65:    <string name="paring_code_is_wrong">Код парування неправильний.</string>
66-    <string name="cannot_connect_port">Неможливо під\'\'єднатися до сервісу бездротового налагодження.</string>
67-    <string name="dialog_wireless_adb_not_enabled">Налагодження через Wi-Fi не ввімкнено.
68-\nЗверніть увагу, до Android 11, щоб увімкнути налагодження через Wi-Fi, під\'\'єднання до ПК обов\'\'язкове.</string>
69-    <string name="dialog_adb_pairing_message">Будь ласка, почніть парування, виконавши такі кроки: \"Параметри розробника\" - \"Налагодження через Wi-Fi\" - \"Підключати пристрій за допомогою коду підключення\".
--
106-    <string name="dialog_requesting_legacy_title">%1$s просить стару версію Shizuku</string>
107-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; має підтримку нової версії Shizuku, але просить стару версію Shizuku. Це може трапитися тому, що Shizuku не запущено, будь ласка, перевірте у програмі Shizuku.&lt;p&gt;Підтримка старої версії Shizuku завершилася у березні 2019 року.</string>
108-    <string name="settings_use_system_color">Використовувати системний колір</string>
109-    <string name="notification_channel_adb_pairing">Парування для налагодження по Wi-Fi</string>
110:    <string name="notification_adb_pairing_input_paring_code">Уведіть код парування</string>
111-    <string name="notification_adb_pairing_searching_for_service_title">Пошук пристрою для парування</string>
112-    <string name="notification_adb_pairing_service_found_title">Сервіс парування знайдено</string>
113-    <string name="notification_adb_pairing_stop_searching">Зупинити пошук</string>
114-    <string name="notification_adb_pairing_working_title">Виконується створення пари</string>

manager/src/main/res/values-az/strings.xml
25-    <string name="notification_adb_pairing_working_title">Axtarış davam edir</string>
26-    <string name="notification_adb_pairing_stop_searching">Axtarışı dayandırın</string>
27-    <string name="notification_adb_pairing_service_found_title">Qoşulma xidməti tapıldı</string>
28-    <string name="notification_adb_pairing_searching_for_service_title">Qoşulma xidməti axtarılır</string>
29:    <string name="notification_adb_pairing_input_paring_code">Cütləşmə kodunu daxil edin</string>
30-    <string name="notification_channel_adb_pairing">Simsiz debaq qoşulur...</string>
31-    <string name="notification_working">İşləyir…</string>
32-    <string name="notification_service_start_no_root">Root icazəsini tələb etmək alınmadı.</string>
33-    <string name="notification_service_start_failed">Shizuku servisini başlatmaq mümkün olmadı</string>
--
83-    <string name="adb_pairing_tutorial_content_left_is_clickable">Nəzərə alın ki, \"Simsiz debaq\" seçiminin sol hissəsi tıklana bilər, ona toxunmaq yeni səhifə açacaq. Yalnız sağdakı açara basmaq düzgün deyil.</string>
84-    <string name="adb_pairing_tutorial_content_miui_2">Əks təqdirdə siz bildirişdə olan cütləşdirmə kodunu daxil edə bilməyəcəksiniz</string>
85-    <string name="adb_pairing_tutorial_content_miui">MIUI istifadəçiləri sistem parametrlərində bildiriş tərzini \"Bildiriş\" - \"Bildiriş kölgəsi\"ndən \"Android\"ə keçirməli ola bilərlər</string>
86-    <string name="adb_pairing_tutorial_content_notification_blocked">Cütləşmə prosesi Shizukudan gələn bildirişi görməyinizi tələb edir. Zəhmət olmasa, Shizuku-ya bildirişlər göndərməyə icazə verin.</string>
87:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Cütləşdirməni tamamlamaq üçün bildirişdəki kodu daxil edin</string>
88-    <string name="adb_pairing_tutorial_content_steps">\"Tərtibatçı seçimləri\" - \"Simsiz debaq\" daxil olun. \"Cihazı cütləşdirmə kodu ilə cütləşdir\" klikləyin, altı rəqəmli kod görəcəksiniz.</string>
89-    <string name="adb_pairing_tutorial_content_notification">Shizukudan gələn bildiriş cütləşdirməni tamamlamağınız üçün sizə kömək edə bilər</string>
90-    <string name="adb_pairing_tutorial_title">Shizuku-nu cihazınızla cütləşdirin</string>
91-    <string name="notification_settings">Bildiriş seçimləri</string>
--
100-\nCütləşdirmə prosesi başladıqdan sonra siz cütləşdirmə kodunu daxil edə biləcəksiniz</string>
101-    <string name="dialog_wireless_adb_not_enabled">Simsiz debaq aktiv edilməyib.
102-\nQeyd edək ki, Android 11-dən əvvəl simsiz debaqı aktivləşdirmək üçün kompüter bağlantısı mütləqdir.</string>
103-    <string name="cannot_connect_port">Simsiz debaq cihazına qoşulmaq mümkün olmadı</string>
104:    <string name="paring_code_is_wrong">Cütləşmə kodu yanlışdır</string>
105:    <string name="dialog_adb_pairing_paring_code">Cütləşmə kodu</string>
106-    <string name="dialog_adb_pairing_discovery">Cütləşdirmə servisi axtarılır</string>
107-    <string name="dialog_adb_pairing_title">Cihaz ilə cütləşdir</string>
108-    <string name="adb_pairing">Cütləşmə</string>
109-    <string name="dialog_adb_invalid_port">Port 1 ilə 65535 arasında dəyişən tam ədəddir.</string>

manager/src/main/res/values-fr/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="translation_contributors">tclement0922</string>
4:    <string name="paring_code_is_wrong">Le code d\'association n\'est pas le bon.</string>
5-    <string name="dialog_adb_pairing_discovery">Recherche du service d\'association</string>
6-    <string name="dialog_adb_pairing_title">Associer avec l\'appareil</string>
7-    <string name="adb_pairing">Association</string>
8-    <string name="home_adb_description">Pour les appareils sans root, vous avez besoin d\'utiliser adb pour démarrer Shizuku (requiert la connexion à un ordinateur). Ce processus doit être répété à chaque fois que l\'appareil est redémarré. Merci de <b><a href="%1$s">lire l\'aide</a></b>.</string>
--
29-    <string name="notification_adb_pairing_working_title">Association en cours</string>
30-    <string name="notification_adb_pairing_stop_searching">Arrêter de chercher</string>
31-    <string name="notification_adb_pairing_service_found_title">Service d\'association trouvé</string>
32-    <string name="notification_adb_pairing_searching_for_service_title">Recherche du service d\'association</string>
33:    <string name="notification_adb_pairing_input_paring_code">Entrer le code d\'association</string>
34-    <string name="notification_channel_adb_pairing">Association du débogage sans fil</string>
35-    <string name="notification_working">Chargement…</string>
36-    <string name="notification_service_start_no_root">Impossible de demander la permission root.</string>
37-    <string name="notification_service_start_failed">Le démarrage du service de Shizuku a échoué.</string>
--
82-    <string name="home_root_title">Démarrer (pour les appareils rootés)</string>
83-    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
84-    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
85-    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
87-    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
88-    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
89-    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
90-    <string name="notification_settings">Options des notifications</string>
--
95-    <string name="adb_pairing_requires_multi_window">Merci d\'activer le mode écran partagé (mode multi-fenêtres) d\'abord.</string>
96-    <string name="dialog_adb_pairing_message">Merci de démarrer l\'association en suivant les étapes suivantes : \"Options pour les développeurs\" - \"Débogage sans fil\" - \"Associer avec un code d\'association\".\n\nAprès que le processus d\'association ai démarré, vous serez capable d\'entrer le code d\'association.</string>
97-    <string name="dialog_wireless_adb_not_enabled">Le débogage sans fil n\'est pas activé.\nNote, avant Android 11, pour activer le débogage sans fil, la connexion à un ordinateur est requise.</string>
98-    <string name="cannot_connect_port">Impossible de se connecter au service de débogage sans fil.</string>
99:    <string name="dialog_adb_pairing_paring_code">Code d\'association</string>
100-    <string name="dialog_adb_invalid_port">Le port est un entier compris entre 1 et 65535.</string>
101-    <string name="dialog_adb_port">Port</string>
102-    <string name="dialog_adb_discovery_message">Merci d\'activer \"Débogage sans fil\" dans les \"Options pour les développeurs\". Le paramètre \"Débogage sans fil\" est automatiquement désactivé quand la connexion réseau change.\n\nNote, ne pas désactiver les \"Options pour les développeurs\" ou le \"Débogage USB\", ou Shizuku sera arrêté.</string>
103-    <string name="dialog_adb_discovery">Recherche du service de débogage sans fil</string>

manager/src/main/res/values-hu/strings.xml
28-    <string name="dialog_adb_invalid_port">A port egy 1 és 65535 közötti egész szám.</string>
29-    <string name="adb_pairing">Párosítás</string>
30-    <string name="dialog_adb_pairing_title">Párosítás a készülékkel</string>
31-    <string name="dialog_adb_pairing_discovery">Párosítási szolgáltatás keresése</string>
32:    <string name="dialog_adb_pairing_paring_code">Párosítási kód</string>
33:    <string name="paring_code_is_wrong">Hibás a párosítási kód.</string>
34-    <string name="cannot_connect_port">Nem lehet csatlakozni a vezeték nélküli hibakereső szolgáltatáshoz.</string>
35-    <string name="dialog_wireless_adb_not_enabled">Vezeték nélküli hibakeresés nincs engedélyezve.\nNe feledje, hogy az Android 11 előtt a vezeték nélküli hibakeresés engedélyezéséhez számítógépes csatlakozásra van szükség.</string>
36-    <string name="dialog_adb_pairing_message">Kezdje el a párosítást a következő lépésekkel: \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" - \"Eszköz párosítása párosítási kóddal\".\n\nA párosítási folyamat megkezdése után beírhatja a párosítási kódot.</string>
37-    <string name="adb_pairing_requires_multi_window">Kérjük, először lépjen az osztott képernyős (több ablakos) módba.</string>
--
42-    <string name="notification_settings">Értesítési lehetőségek</string>
43-    <string name="adb_pairing_tutorial_title">Párosítsa a Shizukut készülékével</string>
44-    <string name="adb_pairing_tutorial_content_notification">A Shizuku értesítése segít a párosítás befejezésében.</string>
45-    <string name="adb_pairing_tutorial_content_steps">Lépjen a \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" menüpontra. Koppintson az \"Eszköz párosítása párosítási kóddal\" lehetőségre, és megjelenik egy hatjegyű kód.</string>
46:    <string name="adb_pairing_tutorial_content_enter_pairing_code">A párosítás befejezéséhez írja be az értesítésben lévő kódot.</string>
47-    <string name="adb_pairing_tutorial_content_notification_blocked">A párosítási folyamat során kapcsolatba kell lépni Shizuku értesítésével. Kérjük, engedélyezze a Shizukunak, hogy értesítéseket tegyen közzé.</string>
48-    <string name="adb_pairing_tutorial_content_miui">Előfordulhat, hogy a MIUI-felhasználóknak át kell váltaniuk az értesítési stílust \"Android\"-ra a \"Értesítés\" - \"Értesítési árnyék\" lehetőségről a rendszerbeállításokban.</string>
49-    <string name="adb_pairing_tutorial_content_miui_2">Ellenkező esetben előfordulhat, hogy nem tudja megadni a párosítási kódot az értesítésből.</string>
50-    <string name="adb_pairing_tutorial_content_left_is_clickable">Felhívjuk figyelmét, hogy a \"Vezeték nélküli hibakeresés\" opció bal oldali része kattintható, rákattintva egy új oldal nyílik meg. A jobb oldali kapcsoló bekapcsolása helytelen.</string>
--
114-    <string name="notification_service_start_failed">A Shizuku szolgáltatás indítása nem sikerült.</string>
115-    <string name="notification_service_start_no_root">Nem sikerült root engedélyt kérni.</string>
116-    <string name="notification_working">Dolgozom…</string>
117-    <string name="notification_channel_adb_pairing">Vezeték nélküli hibakeresés pairing</string>
118:    <string name="notification_adb_pairing_input_paring_code">Írja be a párosítási kódot</string>
119-    <string name="notification_adb_pairing_searching_for_service_title">Párosítási szolgáltatás keresése</string>
120-    <string name="notification_adb_pairing_service_found_title">Párosítási szolgáltatás található</string>
121-    <string name="notification_adb_pairing_stop_searching">A keresés leállítása</string>
122-    <string name="notification_adb_pairing_working_title">A párosítás folyamatban</string>

manager/src/main/res/values-el/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="cannot_connect_port">Δεν είναι δυνατή η σύνδεση με την υπηρεσία ασύρματου εντοπισμού σφαλμάτων.</string>
4:    <string name="paring_code_is_wrong">Ο κωδικός σύζευξης είναι εσφαλμένος.</string>
5:    <string name="dialog_adb_pairing_paring_code">Κωδικός σύζευξης</string>
6-    <string name="dialog_adb_pairing_discovery">Αναζήτηση για υπηρεσία σύζευξης</string>
7-    <string name="dialog_adb_pairing_title">Σύζευξη με συσκευή</string>
8-    <string name="adb_pairing">Σύζευξη</string>
9-    <string name="dialog_adb_invalid_port">Η θύρα είναι ένας ακέραιος αριθμός μεταξύ 1 και 65535.</string>

manager/src/main/res/values-ar/strings.xml
77-    <string name="adb_pairing_tutorial_content_left_is_clickable">يرجى ملاحظة أن الجزء الأيسر من خيار \"التصحيح اللاسلكي\" قابل للنقر عليه ، وسيؤدي النقر عليه إلى فتح صفحة جديدة. تفعيل \"التصحيح اللاسلكي\" من المفتاح الأيمن قد يكون غير صحيح.</string>
78-    <string name="adb_pairing_tutorial_content_miui_2">بخلاف ذلك ، قد لا تتمكن من إدخال رمز الاقتران من الإشعار.</string>
79-    <string name="adb_pairing_tutorial_content_miui">قد يحتاج مستخدمو MIUI إلى تبديل نمط الإعلام إلى \"Android\" من \"Notification\" - \"Notification Shade\" في إعدادات النظام.</string>
80-    <string name="adb_pairing_tutorial_content_notification_blocked">تحتاج عملية الاقتران إلى التفاعل مع إشعار من Shizuku. يرجى السماح لشيزوكو بنشر الإخطارات.</string>
81:    <string name="adb_pairing_tutorial_content_enter_pairing_code">أدخل الرمز في إشعار Shizuku المرسل لإكمال الاقتران.</string>
82-    <string name="adb_pairing_tutorial_content_steps">أدخل \"خيارات المطور\" - \"التصحيح اللاسلكي\". انقر على \"إقران الجهاز برمز الإقران\" ، وسترى رمزًا مكونًا من ستة أرقام.</string>
83-    <string name="adb_pairing_tutorial_content_notification">سيساعدك إشعار من Shizuku على إكمال الاقتران.</string>
84-    <string name="adb_pairing_tutorial_title">قم بإقران Shizuku بجهازك</string>
85-    <string name="notification_settings">إعداد الإشعارات</string>
--
94-\nبعد بدء عملية الاقتران ، ستتمكن من إدخال رمز الاقتران.</string>
95-    <string name="dialog_wireless_adb_not_enabled">التصحيح اللاسلكي غير ممكّن.
96-\nملاحظة ، قبل Android 11 ، لتمكين التصحيح اللاسلكي ، يجب أن يكون الاتصال بالكمبيوتر أمرًا ضروريًا.</string>
97-    <string name="cannot_connect_port">لا يمكن الاتصال بخدمة تصحيح الأخطاء اللاسلكية.</string>
98:    <string name="paring_code_is_wrong">رمز الاقتران خاطئ.</string>
99:    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
100-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">يرجى محاولة تعطيل \"التصحيح اللاسلكي\" وتمكينه إذا استمر في البحث.</string>
101-    <string name="dialog_stop_message">سيتم إيقاف خدمة Shizuku.</string>
102-    <string name="action_stop">إيقاف Shizuku</string>
103-    <string name="notification_service_starting">بدأت خدمة Shizuku…</string>
--
126-    <string name="settings_translation_contributors">المساهمون في الترجمة</string>
127-    <string name="settings_translation">شارك في الترجمة</string>
128-    <string name="about_view_source_code">عرض التعليمات البرمجية المصدر في %s</string>
129-    <string name="notification_channel_adb_pairing">اقتران التصحيح/العلاج اللاسلكي</string>
130:    <string name="notification_adb_pairing_input_paring_code">أدخل رمز الاقتران</string>
131-    <string name="notification_adb_pairing_stop_searching">توقف عن البحث</string>
132-    <string name="notification_adb_pairing_working_title">الاقتران قيد التقدم</string>
133-    <string name="notification_adb_pairing_failed_title">فشل الاقتران</string>
134-    <string name="notification_adb_pairing_retry">أعد المحاولة</string>

manager/src/main/res/values-it/strings.xml
20-    <string name="dialog_adb_port">Porta</string>
21-    <string name="adb_pairing">Accoppiamento</string>
22-    <string name="dialog_adb_pairing_title">Accoppia con il dispositivo</string>
23-    <string name="dialog_adb_pairing_discovery">Ricerca del servizio di accoppiamento</string>
24:    <string name="dialog_adb_pairing_paring_code">Codice di accoppiamento</string>
25:    <string name="paring_code_is_wrong">Il codice di accoppiamento è sbagliato.</string>
26-    <string name="cannot_connect_port">Impossibile connettersi al servizio di debug wireless.</string>
27-    <string name="adb_pairing_requires_multi_window">Entra prima nella modalità schermo diviso (multi-finestra).</string>
28-    <string name="adb_pairing_requires_multi_window_reason">Il sistema richiede che la finestra di dialogo di accoppiamento sia sempre visibile, l\'utilizzo della modalità schermo diviso è l\'unico modo per rendere visibili contemporaneamente l\'app e la finestra di dialogo di sistema.</string>
29-    <string name="adb_error_key_store">Impossibile generare la chiave per il debug wireless.
--
32-    <string name="development_settings">Modalitá sviluppatore</string>
33-    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
34-    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
35-    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
37-    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
38-    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
39-    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
40-    <string name="home_root_title">Avvia (per dispositivi rootati)</string>
--
116-    <string name="permission_description">Consenti all\'app di usare Shizuku.</string>
117-    <string name="grant_dialog_button_deny">Nega</string>
118-    <string name="starter">Accensione</string>
119-    <string name="notification_channel_adb_pairing">Accoppiamento debug wireless</string>
120:    <string name="notification_adb_pairing_input_paring_code">Inserire codice di associazione</string>
121-    <string name="notification_adb_pairing_service_found_title">Servizio di accoppiamento trovato</string>
122-    <string name="notification_adb_pairing_stop_searching">Interrompi la ricerca</string>
123-    <string name="notification_adb_pairing_working_title">Accoppiamento in corso</string>
124-    <string name="notification_adb_pairing_succeed_title">Accoppiato con successo</string>

manager/src/main/res/values-zh-rTW/strings.xml
56-    <string name="settings_translation_summary">協助我們將 %s 翻譯至您的語言</string>
57-    <string name="dialog_stop_message">Shizuku 服務將被停止。</string>
58-    <string name="dialog_adb_port">通訊埠</string>
59-    <string name="dialog_adb_invalid_port">通訊埠是一個 1 至 65535 的整數。</string>
60:    <string name="dialog_adb_pairing_paring_code">配對碼</string>
61-    <string name="home_wireless_adb_title">透過無線偵錯啟動</string>
62-    <string name="home_wireless_adb_description">在 Android 11 或更高版本上，您可以直接從您的裝置啟用無線偵錯並啟動 Shizuku，無須與電腦連線。&lt;p&gt;請先檢視分步驟指南。</string>
63-    <string name="dialog_adb_pairing_title">與裝置配對</string>
64:    <string name="paring_code_is_wrong">配對碼錯誤。</string>
65-    <string name="cannot_connect_port">無法連線至無線偵錯服務。</string>
66-    <string name="adb_pairing_requires_multi_window">請先進入「分割畫面」(多視窗) 模式。</string>
67-    <string name="adb_error_key_store">無法為無線偵錯產生金鑰。
68-\n這可能是因為此裝置上的 KeyStore 機制已損壞。</string>
--
102-    <string name="terminal_tutorial_3_description">一些技巧：將執行權限授予 %1$s 並將其新增到 %2$s，您就能直接使用 %1$s。</string>
103-    <string name="rish_description">透過 %1$s，您可以在任何終端機應用程式中連線到由 Shizuku 執行的 shell 並與之互動。 &lt;p&gt;有關 %1$s 的具體使用方式，請輕觸以檢視文件。</string>
104-    <string name="adb_pairing_tutorial_title">將 Shizuku 與您的裝置配對</string>
105-    <string name="adb_pairing_tutorial_content_steps">進入「開發人員選項」-「無線偵錯」。輕觸「使用配對碼配對裝置」，您將看到一個六位數字代碼。</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中輸入代碼來完成配對。</string>
107-    <string name="notification_channel_adb_pairing">無線偵錯配對</string>
108:    <string name="notification_adb_pairing_input_paring_code">輸入配對碼</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">正在尋找配對服務</string>
110-    <string name="notification_adb_pairing_service_found_title">已找到配對服務</string>
111-    <string name="notification_adb_pairing_stop_searching">停止尋找</string>
112-    <string name="notification_adb_pairing_working_title">正在進行配對</string>

manager/src/main/res/values-tr/strings.xml
2-<resources>
3-    <string name="dialog_wireless_adb_not_enabled">Kablosuz hata ayıklama etkin değil.
4-\nNot, Android 11’den önce kablosuz hata ayıklamayı etkinleştirmek için bilgisayar bağlantısının şart olduğunu unutmayın.</string>
5-    <string name="cannot_connect_port">Kablosuz hata ayıklama hizmeti bağlanamıyor.</string>
6:    <string name="paring_code_is_wrong">Eşleme kodu yanlış.</string>
7:    <string name="dialog_adb_pairing_paring_code">Eşleşme kodu</string>
8-    <string name="dialog_adb_pairing_discovery">Eşleştirme servisi aranıyor</string>
9-    <string name="dialog_adb_pairing_title">Cihazla eşleş</string>
10-    <string name="adb_pairing">Eşleştiriliyor</string>
11-    <string name="dialog_adb_invalid_port">Port 1 ile 65535 arasında değişen bir tamsayıdır.</string>
--
99-\nDışa aktarma işlevi SAF’yi (Depolama Erişim Çerçevesi) kullanır. MIUI’ın SAF işlevlerini bozduğu bildirildi. MIUI kullanıyorsanız, dosyayı Shizuku’nun apk’sinden çıkarmanız veya GitHub’dan indirmeniz gerekebilir.</string>
100-    <string name="terminal_export_files">Dosyaları dışa aktar</string>
101-    <string name="adb_pairing_tutorial_content_notification">Shizuku’dan bir bildirim eşleştirmeyi tamamlamanıza yardım edecek.</string>
102-    <string name="adb_pairing_tutorial_content_steps">\"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" girin. \"Cihazı eşleştirme kodu ile eşleştir\"e dokunun, altı haneli bir kod göreceksiniz.</string>
103:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Eşleştirmeyi tamamlamak için kodu bildirime girin.</string>
104-    <string name="rish_description">%1$s ile herhangi bir terminal uygulamasında Shizuku\'nun shell run\'larına bağlanabilir ve bunlarla etkileşim kurabilirsiniz. &lt;p&gt;%1$s ayrıntılı kullanımı hakkında, belgeyi görüntülemek için dokunun.</string>
105-    <string name="adb_pairing_tutorial_title">Shizuku’yu cihazınızla eşleştirin</string>
106-    <string name="home_root_description_sui">Magisk kullanıyorsanız, %1$s’yi deneyebilirsiniz. Kök kullanıcıları için sonunda Shizuku’nun yerini alacak. %2$s’yi kullanmak için mevcut uygulamaların biraz değişmesi gerektiğini unutmayın.</string>
107-    <string name="notification_settings">Bildirim seçenekleri</string>
--
112-    <string name="home_wireless_adb_description_pre_11">Android 11 ve önceki sürümlerde, Kablosuz hata ayıklama’yı aktif etmek için bir bilgisayara bağlanmak gereklidir.</string>
113-    <string name="home_wireless_adb_view_guide_button">Adım adım kılavuz</string>
114-    <string name="adb_pairing_tutorial_content_finish">Shizuku\'ya geri dönün ve Shizuku\'yu başlatın.</string>
115-    <string name="notification_channel_adb_pairing">Kablosuz hata ayıklama eşleştirmesi</string>
116:    <string name="notification_adb_pairing_input_paring_code">Eşleştirme kodunu girin</string>
117-    <string name="notification_adb_pairing_searching_for_service_title">Eşleştirme hizmeti aranıyor</string>
118-    <string name="notification_adb_pairing_service_found_title">Eşleştirme hizmeti bulundu</string>
119-    <string name="notification_adb_pairing_stop_searching">Aramayı durdur</string>
120-    <string name="notification_adb_pairing_working_title">Eşleştirme devam ediyor</string>

manager/src/main/res/values-sl/strings.xml
4-    <string name="notification_adb_pairing_working_title">Seznanitev v teku</string>
5-    <string name="notification_adb_pairing_stop_searching">Ustavi iskanje</string>
6-    <string name="notification_adb_pairing_service_found_title">Storitev za seznanjanje najdena</string>
7-    <string name="notification_adb_pairing_searching_for_service_title">Iskanje storitve za seznanjanje</string>
8:    <string name="notification_adb_pairing_input_paring_code">Vnesite seznantitveno kodo</string>
9-    <string name="notification_channel_adb_pairing">Seznanjanje brezžičnega razhroščevanja</string>
10-    <string name="notification_working">V teku…</string>
11-    <string name="notification_service_start_no_root">Neuspešna zahteva za root dovoljenje.</string>
12-    <string name="notification_service_start_failed">Zagon storitve Shizuku ni uspel.</string>
--
25-\nKo se proces seznanjanja začne, boste lahko vnesli kodo za seznanitev.</string>
26-    <string name="dialog_wireless_adb_not_enabled">Brezžično razhroščevanje ni omogočeno.
27-\nPozor! Pred Androidom 11, je za omogočanje brezžičnega razhroščevanja potreben računalnik.</string>
28-    <string name="cannot_connect_port">Povezava z storitvijo za brezžično razhroščevanje se ne more vzpostaviti.</string>
29:    <string name="paring_code_is_wrong">Koda za seznanitev je napačna.</string>
30:    <string name="dialog_adb_pairing_paring_code">Koda za seznanitev</string>
31-    <string name="dialog_adb_pairing_discovery">Iskanje storitve za seznanjanje</string>
32-    <string name="dialog_adb_pairing_title">Seznani z napravo</string>
33-    <string name="adb_pairing">Seznanjanje</string>
34-    <string name="dialog_adb_invalid_port">Vrata so število v obsegu od 1 do 65535.</string>

manager/src/main/res/values-ko/strings.xml
19-    <string name="dialog_adb_port">포트 번호</string>
20-    <string name="dialog_adb_invalid_port">포트 번호는 1에서 65535 사이의 정수입니다.</string>
21-    <string name="adb_pairing">페어링</string>
22-    <string name="dialog_adb_pairing_title">기기와 페어링</string>
23:    <string name="dialog_adb_pairing_paring_code">페어링 코드</string>
24:    <string name="paring_code_is_wrong">페어링 코드가 올바르지 않습니다.</string>
25-    <string name="cannot_connect_port">무선 디버깅 서비스에 연결할 수 없습니다.</string>
26-    <string name="dialog_adb_pairing_discovery">페어링 서비스 검색 중</string>
27-    <string name="adb_pair_required">페어링 단계를 먼저 진행하세요.</string>
28-    <string name="development_settings">개발자 옵션</string>
--
85-    <string name="grant_dialog_button_allow_always">항상 허용</string>
86-    <string name="grant_dialog_button_deny">거부</string>
87-    <string name="permission_warning_template"><b>%1$s</b>을(를) %2$s에 허용하시겠습니까\?</string>
88-    <string name="adb_pairing_tutorial_content_notification">Shizuku의 알림이 페어링을 완료하는 데 도움이 될 수도 있습니다.</string>
89:    <string name="adb_pairing_tutorial_content_enter_pairing_code">알림에 코드를 입력하면 페어링이 완료됩니다.</string>
90-    <string name="adb_pairing_tutorial_content_miui">MIUI 사용자는 시스템 설정의 \"알림\" - \"알림 창\"에서 알림 스타일을 \"Android\"로 전환해야 합니다.</string>
91-    <string name="adb_pairing_tutorial_content_miui_2">그렇지 않으면 알림에서 페어링 코드를 입력하지 못할 수 있습니다.</string>
92-    <string name="terminal_tutorial_1_description">선택한 폴더에 같은 이름의 파일이 있으면 삭제됩니다.
93-\n
--
101-    <string name="terminal_tutorial_2">그런 다음 텍스트 편집기를 사용하여 %1$s을 열고 편집하십시오.</string>
102-    <string name="terminal_tutorial_3">마지막으로 터미널 앱이 액세스할 수 있는 위치로 파일을 이동하면 %1$s를 사용하여 Shizuku를 통해 명령을 실행할 수 있습니다.</string>
103-    <string name="terminal_tutorial_3_description">몇 가지 팁: %1$s에 실행 권한을 부여하고 %2$s에 추가하면 %1$s를 직접 사용할 수 있습니다.</string>
104-    <string name="notification_channel_adb_pairing">무선 디버깅 페어링</string>
105:    <string name="notification_adb_pairing_input_paring_code">페어링 코드 입력</string>
106-    <string name="adb_pairing_tutorial_title">기기와 Shizuku 페어링</string>
107-    <string name="notification_adb_pairing_working_title">페어링 진행 중</string>
108-    <string name="notification_adb_pairing_succeed_title">페어링 성공</string>
109-    <string name="notification_adb_pairing_succeed_text">지금 Shizuku 서비스를 시작할 수 있습니다.</string>

manager/src/main/res/values-ja/strings.xml
45-    <string name="dialog_adb_pairing_message">以下の手順でペアリングを開始してください。「開発者向けオプション」＞「ワイヤレスデバッグ」＞「ペア設定コードによるデバイスのペアの設定」を選択します。
46-\n
47-\nペアリング処理が開始されると、ペアリングコードの入力が可能になります。</string>
48-    <string name="dialog_adb_pairing_discovery">ペアリングサービスの検索</string>
49:    <string name="dialog_adb_pairing_paring_code">ペアリングコード</string>
50:    <string name="paring_code_is_wrong">ペアリングコードが間違っています。</string>
51-    <string name="cannot_connect_port">ワイヤレスデバッグサービスに接続することができません。</string>
52-    <string name="dialog_adb_port">ポート</string>
53-    <string name="dialog_adb_invalid_port">ポートは1から65535までの整数です。</string>
54-    <string name="adb_pairing">ペアリング</string>
--
106-    <string name="notification_adb_pairing_working_title">ペアリング中</string>
107-    <string name="notification_adb_pairing_succeed_title">ペアリングしました</string>
108-    <string name="adb_pairing_tutorial_content_steps">「開発者向けオプション」&gt;「ワイヤレスデバック」を選択し、「ペア設定コードによるデバイスのペア設定」をタップすると、6桁のコードが表示されます。</string>
109-    <string name="adb_pairing_tutorial_content_notification">Shizukuからの通知でペアリングが完了します。</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">通知にコードを入力してペアリングします。</string>
111-    <string name="adb_pairing_tutorial_content_miui">MIUIユーザーはシステムの設定から「通知」→「通知のシェード」から通知スタイルを「Android」に変更する必要がある場合があります。</string>
112-    <string name="notification_channel_adb_pairing">ワイヤレスデバックペアリング</string>
113:    <string name="notification_adb_pairing_input_paring_code">ペアリングコードを入力</string>
114-    <string name="notification_adb_pairing_searching_for_service_title">ペアリングサービスを探しています</string>
115-    <string name="notification_adb_pairing_stop_searching">探すことを停止しています</string>
116-    <string name="notification_adb_pairing_succeed_text">Shizukuサービスをスタートさせられます。</string>
117-    <string name="notification_adb_pairing_failed_title">ペアリングに失敗しました</string>

manager/src/main/res/values-pl/strings.xml
24-    <string name="home_root_title">Start (dla urządzeń zrootowanych)</string>
25-    <string name="development_settings">Opcje developerskie</string>
26-    <string name="adb_pair_required">Najpierw przejdż przez krok parowania.</string>
27-    <string name="cannot_connect_port">Nie można połączyć usługi bezprzewodowego debugowania.</string>
28:    <string name="paring_code_is_wrong">Kod parowania jest błędny.</string>
29:    <string name="dialog_adb_pairing_paring_code">Kod parowania</string>
30-    <string name="dialog_adb_pairing_discovery">Szukanie usługi parowania</string>
31-    <string name="dialog_adb_pairing_title">Sparuj z urządzeniem</string>
32-    <string name="adb_pairing">Parowanie</string>
33-    <string name="dialog_requesting_legacy_button_open_shizuku">Otwórz Shizuku</string>
--
105-    <string name="home_wireless_adb_description">Od systemu Android w wersji 11 możesz używać debugowania za pomocą sieci Wifi i za pomocą tego uruchamiać Shizuku bezpośrednio z urządzenia, bez potrzeby podłączania do komputera.&lt;p&gt;Przejrzyj instrukcje krok po kroku żeby dowiedzieć się jak to skonfigurować.</string>
106-    <string name="home_wireless_adb_description_pre_11">Dla systemów Android w wersji 10 i starszej wymagane jest podłączenie do komputera w celu uruchomienia debugowania za pomocą sieci Wifi.</string>
107-    <string name="adb_pairing_tutorial_content_miui">Użytkownicy MIUI mogą potrzebować zmiany stylu powiadomień na \"Android\". Zmiana ta jest możliwa w menu ustawień systemu \"Powiadomienia\" - \"Styl powiadomień\".</string>
108-    <string name="notification_channel_adb_pairing">Parowanie debugowania bezprzewodowego</string>
109:    <string name="notification_adb_pairing_input_paring_code">Wprowadź kod parowania</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Wprowadź kod parowania w okienku powiadomienia aby ukończyć parowanie.</string>
111-    <string name="adb_pairing_tutorial_content_notification">Powiadomienie od Shizuku pomoże w dokończeniu parowania.</string>
112-    <string name="adb_pairing_tutorial_content_steps">Wejdź w menu \"Opcje programistyczne\" - \"Debugowanie bezprzewodowe\". Tapnij \"Sparuj urządzenie przy pomocy kodu parowania\" i zobaczysz 6-cio cyfrowy kod parowania.</string>
113-    <string name="notification_adb_pairing_retry">Ponów</string>
114-    <string name="notification_adb_pairing_failed_title">Parowanie nie powiodło się</string>

manager/src/main/res/values-pt/strings.xml
26-    <string name="notification_adb_pairing_working_title">Emparelhamento em progresso</string>
27-    <string name="notification_adb_pairing_stop_searching">Parar pesquisa</string>
28-    <string name="notification_adb_pairing_service_found_title">Serviço de emparelhamento encontrado</string>
29-    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
30:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
31-    <string name="notification_channel_adb_pairing">Emparelhamento de depuração sem fio</string>
32-    <string name="notification_working">Trabalhando…</string>
33-    <string name="notification_service_start_no_root">Falha ao solicitar permissão de root.</string>
34-    <string name="notification_service_start_failed">Falha ao iniciar o serviço Shizuku.</string>
--
82-    <string name="adb_pairing_tutorial_content_left_is_clickable">Observe que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocar nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
83-    <string name="adb_pairing_tutorial_content_miui_2">Caso contrário, talvez você não consiga inserir o código de pareamento da notificação.</string>
84-    <string name="adb_pairing_tutorial_content_miui">Os usuários do MIUI podem precisar mudar o estilo de notificação para \"Android\" de \"Notificação\" - \"Sombra de notificação\" nas configurações do sistema.</string>
85-    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de emparelhamento precisa que você interaja com uma notificação de Shizuku. Por favor, permita que Shizuku mostre notificações.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código na notificação para concluir o emparelhamento.</string>
87-    <string name="adb_pairing_tutorial_content_steps">Digite \"Opções do desenvolvedor\" - \"Depuração sem fio\". Toque em \"Emparelhar dispositivo com código de emparelhamento\", você verá um código de seis dígitos.</string>
88-    <string name="adb_pairing_tutorial_content_notification">Uma notificação de Shizuku ajudará você a concluir o emparelhamento.</string>
89-    <string name="adb_pairing_tutorial_title">Emparelhe Shizuku com seu dispositivo</string>
90-    <string name="notification_settings">Opções de notificação</string>
--
99-\nApós o início do processo de emparelhamento, você poderá inserir o código de emparelhamento.</string>
100-    <string name="dialog_wireless_adb_not_enabled">A depuração sem fio não está habilitada.
101-\nObserve que, antes do Android 11, para habilitar a depuração sem fio, a conexão com o computador é obrigatória.</string>
102-    <string name="cannot_connect_port">Não é possível conectar ao serviço de depuração sem fio.</string>
103:    <string name="paring_code_is_wrong">O código de emparelhamento está errado.</string>
104:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
105-    <string name="dialog_adb_pairing_discovery">Procurando serviço de pareamento</string>
106-    <string name="dialog_adb_pairing_title">Emparelhar com dispositivo</string>
107-    <string name="adb_pairing">Emparelhamento</string>
108-    <string name="dialog_adb_invalid_port">Porta é um número inteiro que varia de 1 a 65535.</string>

manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
298-                <TextView
299-                    style="@style/TerminalTutorialText"
300-                    android:layout_width="match_parent"
301-                    android:layout_height="wrap_content"
302:                    android:text="@string/adb_pairing_tutorial_content_enter_pairing_code" />
303-
304-            </LinearLayout>
305-
306-        </LinearLayout>

manager/src/main/res/values-cs/strings.xml
70-    <string name="dialog_adb_port">Port</string>
71-    <string name="dialog_adb_discovery_message">Povolte „Bezdrátové ladění“ v „Možnosti pro vývojáře“. „Bezdrátové ladění“ je při změně sítě automaticky deaktivováno.
72-\n
73-\nNezapínejte „Možnosti pro vývojáře“ nebo „Ladění USB“, jinak bude Shizuku zastaven.</string>
74:    <string name="paring_code_is_wrong">Chybný kód pro párování.</string>
75:    <string name="dialog_adb_pairing_paring_code">Kód pro párování</string>
76-    <string name="dialog_adb_pairing_discovery">Hledání zařízení pro párování</string>
77-    <string name="dialog_adb_pairing_title">Párovat se zařízením</string>
78-    <string name="adb_pairing">Párování</string>
79-    <string name="dialog_adb_invalid_port">Port je číslo od 1 do 65535.</string>
--
92-    <string name="home_terminal_title">Použít Shizuku v terminálových aplikacích</string>
93-    <string name="home_terminal_description">Spouštějte příkazy přes Shizuku v terminálových aplikacích které máte rádi</string>
94-    <string name="adb_pairing_tutorial_title">Spárovat Shizuku s vaším zařízením</string>
95-    <string name="adb_pairing_tutorial_content_steps">Otevřete \"Vývojářská Nastavení\" - \"Bezdrátové ladění\". Klikněte na \"Spárovat zařízení s párovacím kódem\", uvidíte šesti-místný kód.</string>
96:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Zadejte ten kód do oznámení aby jste dokončili párování.</string>
97-    <string name="adb_pairing_tutorial_content_miui_2">Jinak, možná nebudete moct zadat párovací kód do oznámení.</string>
98-    <string name="home_wireless_adb_description_pre_11">Před Androidem 11, připojení k počítači je vyžadováno k povolení Bezdrátového Ladění.</string>
99-    <string name="home_wireless_adb_view_guide_button">Návod krok-za-krokem</string>
100-    <string name="notification_settings">Nastavení oznámení</string>
--
105-    <string name="terminal_tutorial_2_description">Jako příklad, pokud chcete použít Shizuku v %1$su, musíte změnit %2$s na %3$s (%4$s je jméno balíčku %1$su).</string>
106-    <string name="terminal_tutorial_3">Nakonec, přesuňte ty soubory někam kde k nim vaše terminálová aplikace může přistupovat a budete moci používat %1$s aby jste pouštěli příkazy přes Shizuku.</string>
107-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Prosím zkuste zakázat a znovu povolit \"Bezdrátové ladění\" pokud nepřestává hledat.</string>
108-    <string name="notification_channel_adb_pairing">Párování bezdrátového ladění</string>
109:    <string name="notification_adb_pairing_input_paring_code">Vložte párovací kód</string>
110-    <string name="notification_adb_pairing_service_found_title">Párovací služba nalezena</string>
111-    <string name="notification_adb_pairing_working_title">Párování probíhá</string>
112-    <string name="notification_adb_pairing_stop_searching">Přestaňte hledat</string>
113-    <string name="notification_adb_pairing_succeed_title">Párování bylo úspěšné</string>

manager/src/main/res/values-ca/strings.xml
4-\n
5-\nTingueu en compte que no desactiveu les \"Opcions de desenvolupador\" ni la \"depuració USB\", o Shizuku s\'aturarà.</string>
6-    <string name="home_wireless_adb_description_pre_11">Abans d\'Android 11, cal connectar-se a un ordinador per habilitar la depuració sense fil.</string>
7-    <string name="dialog_requesting_legacy_button_open_shizuku">Obre Shizuku</string>
8:    <string name="paring_code_is_wrong">El codi de vinculació és incorrecte.</string>
9:    <string name="dialog_adb_pairing_paring_code">Codi d\'aparellament</string>
10-    <string name="dialog_adb_pairing_discovery">S\'està buscant el servei d\'aparellament</string>
11-    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
12-    <string name="adb_pairing">Maridatge</string>
13-    <string name="dialog_adb_invalid_port">El port és un nombre enter que va de l\'1 al 65535.</string>

manager/src/main/res/values/strings.xml
35-    <string name="adb_paired">Linked</string>
36-    <string name="adb_unpair">Unlink</string>
37-    <string name="dialog_adb_pairing_title">Pair with device</string>
38-    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
40:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
41-    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
42-    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
43-    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
44-    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
--
49-    <string name="notification_settings">Notification options</string>
50-    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
51-    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
52-    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
54-    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
55-    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
56-    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
57-    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
--
132-    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
133-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
134-    <string name="notification_working">Working…</string>
135-    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
136:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
137-    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
138-    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
139-    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
140-    <string name="notification_adb_pairing_working_title">Pairing in progress</string>

manager/src/main/res/values-id/strings.xml
38-\nSebagai catatan, Anda harus terhubung ke komputer untuk mengaktifkan debug nirkabel pada perangkat sebelum Android 11.</string>
39-    <string name="adb_pairing">Sambungkan</string>
40-    <string name="dialog_adb_pairing_title">Sambungkan dengan perangkat</string>
41-    <string name="dialog_adb_pairing_discovery">Mencari layanan penyambung</string>
42:    <string name="dialog_adb_pairing_paring_code">Kode penghubung</string>
43:    <string name="paring_code_is_wrong">Kode penghubung tidak sesuai.</string>
44-    <string name="cannot_connect_port">Gagal menyambungkan ke layanan debug nirkabel.</string>
45-    <string name="adb_pairing_requires_multi_window">Harap pindah ke mode layar pisah (split-screen) terlebih dahulu.</string>
46-    <string name="adb_error_key_store">Gagal membuat kunci untuk debug nirkabel.
47-\nHal ini bisa terjadi karena mekanisme KeyStore pada perangkat ini mengalami kerusakan.</string>
--
103-    <string name="adb_pairing_tutorial_content_miui">Pengguna MIUI mungkin perlu mengubah gaya pemberitahuan ke \"Android\" dari \"Pemberitahuan\" - \"Bayangan pemberitahuan\" di pengaturan sistem.</string>
104-    <string name="home_wireless_adb_description">Pada Android 11 atau yang lebih baru, Anda dapat mengaktifkan debug Nirkabel dan memulai Shizuku langsung dari perangkat Anda, tanpa menyambungkan ke komputer.&lt;p&gt;Silakan lihat panduan langkah demi langkah terlebih dahulu.</string>
105-    <string name="adb_pairing_tutorial_content_notification">Notifikasi dari Shizuku akan membantu Anda untuk menyelesaikan pemasangan.</string>
106-    <string name="adb_pairing_tutorial_content_steps">Masuk \"Opsi developer\" - \"Debug nirkabel\". Sentuh \"Sambungkan perangkat dengan kode penghubung\", Anda akan melihat enam digit kode.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Masukkan kode pada notifikasi untuk menyelesaikan penyambungan.</string>
108-    <string name="notification_channel_adb_pairing">Pemasangan debug nirkabel</string>
109:    <string name="notification_adb_pairing_input_paring_code">Masukkan kode penyambungan</string>
110-    <string name="notification_adb_pairing_searching_for_service_title">Mencari layanan penyambungan</string>
111-    <string name="notification_adb_pairing_service_found_title">Layanan penyambungan ditemukan</string>
112-    <string name="notification_adb_pairing_stop_searching">Berhenti mencari</string>
113-    <string name="notification_adb_pairing_succeed_text">Anda dapat memulai layanan Shizuku sekarang.</string>

manager/src/main/res/values-ru/strings.xml
58-\nПосле начала процесса вы сможете ввести код подключения.</string>
59-    <string name="dialog_wireless_adb_not_enabled">Отладка по Wi-Fi не включена.
60-\nВнимание: на системах старше Android 11 для включения этой отладки необходимо соединение с компьютером.</string>
61-    <string name="cannot_connect_port">Не удается подключиться к службе отладки по Wi-Fi.</string>
62:    <string name="paring_code_is_wrong">Неверный код сопряжения.</string>
63:    <string name="dialog_adb_pairing_paring_code">Код сопряжения</string>
64-    <string name="dialog_adb_pairing_discovery">Поиск службы соединения</string>
65-    <string name="dialog_adb_pairing_title">Сопряжение с устройством</string>
66-    <string name="adb_pairing">Сопряжение</string>
67-    <string name="dialog_adb_invalid_port">Порт – это целое число в диапазоне от 1 до 65535.</string>
--
103-    <string name="home_terminal_title">Применение Shizuku в эмуляторах терминала</string>
104-    <string name="home_wireless_adb_description">На Android 11 или выше Вы можете включить отладку по Wi-Fi без дополнительного ПО, без подключения к компьютеру. Пожалуйста, сперва просмотрите инструкцию</string>
105-    <string name="adb_pairing_tutorial_content_miui">На оболочке MIUI может потребоваться сменить параметр в пункте системных настроек «Уведомления» – «Стиль уведомлений» на «Android».</string>
106-    <string name="adb_pairing_tutorial_content_steps">Перейдите в «Параметры разработчика» – «Отладка по Wi-Fi». Нажмите на «Сопряжение устройства с помощью кода сопряжения» и увидите шестизначный код.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введите код в уведомление для завершения процедуры сопряжения.</string>
108-    <string name="adb_pairing_tutorial_content_notification">Уведомление от Shizuku поможет завершить процедуру сопряжения.</string>
109-    <string name="rish_description">Посредством %1$s из любого приложения-терминала можно подключаться и взаимодействовать с shell, запущенной Shizuku. &lt;p&gt;Нажмите здесь для просмотра инструкции по работе с %1$s.</string>
110-    <string name="notification_adb_pairing_working_title">Выполняется сопряжение</string>
111-    <string name="notification_adb_pairing_succeed_title">Сопряжение выполнено</string>
--
118-    <string name="notification_settings">Настройки уведомлений</string>
119-    <string name="adb_pairing_tutorial_content_notification_blocked">Процедура сопряжения подразумевает взаимодействие с уведомлением от Shizuku. Для продолжения выдайте Shizuku разрешение на показ уведомлений.</string>
120-    <string name="adb_pairing_tutorial_content_finish">Вернитесь в приложение Shizuku и запустите его.</string>
121-    <string name="notification_channel_adb_pairing">Сопряжение с отладкой по Wi-Fi</string>
122:    <string name="notification_adb_pairing_input_paring_code">Введите код подключения</string>
123-    <string name="notification_adb_pairing_searching_for_service_title">Ожидание службы сопряжения</string>
124-    <string name="notification_adb_pairing_service_found_title">Служба найдена</string>
125-    <string name="notification_adb_pairing_stop_searching">Прекратить поиск</string>
126-    <string name="adb_pairing_tutorial_content_miui_2">Иначе вы, вероятнее всего, не сможете ввести код сопряжения из уведомления.</string>

manager/src/main/res/values-hy/strings.xml
55-\nԶուգվելու պրոցեսի սկսվելուց հետո դուք կկարողանաք ներմուծել զուգվելու կոդը։</string>
56-    <string name="dialog_wireless_adb_not_enabled">Անլար կարգաբերումը միացված չէ։
57-\nAndroid 11-ից առաջ անլար կարգաբերման համար անհրաժեշտ է համակարգչային կապ։</string>
58-    <string name="cannot_connect_port">Հնարավոր չէ կպնել անլար կարգաբերման ծառայությանը։</string>
59:    <string name="paring_code_is_wrong">Զուգելու կոդը սխալ է։</string>
60-    <string name="dialog_adb_pairing_title">Զուգել սարքի հետ</string>
61-    <string name="dialog_adb_pairing_discovery">Որոնվում է զուգելու ծառայությունը</string>
62:    <string name="dialog_adb_pairing_paring_code">Զուգելու կոդ</string>
63-    <string name="adb_pairing">Զուգավորում</string>
64-    <string name="dialog_adb_invalid_port">Պոռտը թիվ է 1-ի և 65535-ի միջև։</string>
65-    <string name="dialog_adb_port">Պոռտ</string>
66-    <string name="dialog_adb_discovery_message">Խնդրում ենք միացնել «Անլար կարգաբերում»-ը «Ծրագրավորողի կարգավորումներ»-ի մեջ։ «Անլար կարգաբերում»-ը ավտոմատացված ձևով անջատվում է ցանցի փոփոխման ժամանակ։

manager/src/main/res/layout/adb_pair_dialog.xml
48-
49-        </LinearLayout>
50-
51-        <com.google.android.material.textfield.TextInputLayout
52:            android:id="@+id/pairing_code"
53-            style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
54-            android:layout_width="match_parent"
55-            android:layout_height="wrap_content"
56:            android:hint="@string/dialog_adb_pairing_paring_code"
57-            android:visibility="gone"
58-            tools:visibility="visible">
59-
60-            <com.google.android.material.textfield.TextInputEditText

========== ACCESSIBILITY SERVICES ==========
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
30- *
31- * <p>Wireless connections reuse the persisted shared RSA identity. Pairing
32- * is performed only when that identity is absent, unusable or rejected.
33- * The runtime obtains the pairing code through PairingCodeProvider; the
34: * application may provide automatic AccessibilityService capture or manual
35- * entry as a fallback. Runtime must not depend directly on the service or UI,
36- * open the system pairing screen, or grant accessibility permission.</p>
37- *
38- * <p>The operation does not own Autostart, Network, Watchdog or Automation

manager/src/main/AndroidManifest.xml
171-            android:exported="true"
172-            android:multiprocess="false"
173-            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
174-            <service
175:            android:name=".adb.WirelessAdbUnpairAccessibilityService"
176:            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
177-            android:exported="true"
178-            android:label="@string/wireless_adb_accessibility_label">
179-            <intent-filter>
180:                <action android:name="android.accessibilityservice.AccessibilityService" />
181-            </intent-filter>
182-            <meta-data
183:                android:name="android.accessibilityservice"
184-                android:resource="@xml/wireless_adb_unpair_accessibility" />
185-        </service>
186-
187-</application>

manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
1-package moe.shizuku.manager.adb
2-
3:import android.accessibilityservice.AccessibilityService
4:import android.accessibilityservice.GestureDescription
5-import android.content.ComponentName
6-import android.content.Context
7-import android.graphics.Path
8-import android.graphics.Rect
--
15-/**
16- * Opens the details of the paired device named "shizuku".
17- * The user completes the Forget action manually.
18- */
19:class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
20-
21-    private val handler = Handler(Looper.getMainLooper())
22-    private var lastHandledRequestId = 0L
23-
--
146-            ) ?: return false
147-
148-            val expected = ComponentName(
149-                context,
150:                WirelessAdbUnpairAccessibilityService::class.java
151-            ).flattenToString()
152-
153-            return enabled.split(':').any {
154-                it.equals(expected, ignoreCase = true)

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
1-package moe.shizuku.manager.home
2-
3:import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService
4-
5-import android.content.Context
6-import android.content.ComponentName
7-import rikka.shizuku.Shizuku
--
69-            binding.button2.setOnClickListener { v: View ->
70-                if (data?.running == true) {
71-                    val context = v.context
72-
73:                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
74-                        runCatching {
75-                            context.startActivity(
76-                                Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
77-                                    flags = Intent.FLAG_ACTIVITY_NEW_TASK
--
92-                        return@setOnClickListener
93-                    }
94-
95-                    val navigationRequest =
96:                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)
97-
98-                    val tileIntent = Intent(
99-                        "android.service.quicksettings.action.QS_TILE_PREFERENCES"
100-                    ).apply {
--
129-                        context.startActivity(tileIntent)
130-                    }.recoverCatching {
131-                        context.startActivity(fallbackIntent)
132-                    }.onFailure { error ->
133:                        WirelessAdbUnpairAccessibilityService.cancelNavigation(
134-                            context, navigationRequest
135-                        )
136-                        android.util.Log.e(
137-                            "ShizukuWirelessAdb",

========== START OPERATION AND RECEIVERS ==========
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

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
3-import android.os.CancellationSignal;
4-
5-import androidx.annotation.NonNull;
6-
7:import dev.dspaula.ext.core.start.StartResult;
8-
9-/**
10- * Shared contract for executing a complete Shizuku server start operation.
11- *
--
54- *
55- * <p>The operation executes synchronously on the calling worker thread.
56- * It must not perform unbounded waits or return a null result.</p>
57- */
58:public interface ShizukuStartOperation {
59-
60-    /**
61-     * Executes the complete start operation.
62-     *
63-     * @param cancellationSignal non-null signal used to request cancellation
64-     * @return non-null outcome of the operation
65-     */
66-    @NonNull
67:    StartResult execute(@NonNull CancellationSignal cancellationSignal);
68-}

ext/core/src/main/java/dev/dspaula/ext/core/start/StartResult.java
9- *
10- * <p>Failure results must contain an error. Successful and cancelled
11- * results must not contain one.</p>
12- */
13:public final class StartResult {
14-
15-    public enum Status {
16-        STARTED,
17-        ALREADY_RUNNING,
--
22-
23-    private final Status status;
24-    private final OperationError error;
25-
26:    private StartResult(Status status, OperationError error) {
27-        this.status = Objects.requireNonNull(status, "status");
28-
29-        if ((status == Status.RETRYABLE_FAILURE
30-                || status == Status.PERMANENT_FAILURE) && error == null) {
--
41-
42-        this.error = error;
43-    }
44-
45:    public static StartResult started() {
46:        return new StartResult(Status.STARTED, null);
47-    }
48-
49:    public static StartResult alreadyRunning() {
50:        return new StartResult(Status.ALREADY_RUNNING, null);
51-    }
52-
53:    public static StartResult retryableFailure(OperationError error) {
54:        return new StartResult(
55-                Status.RETRYABLE_FAILURE,
56-                Objects.requireNonNull(error, "error"));
57-    }
58-
59:    public static StartResult permanentFailure(OperationError error) {
60:        return new StartResult(
61-                Status.PERMANENT_FAILURE,
62-                Objects.requireNonNull(error, "error"));
63-    }
64-
--
67-     *
68-     * <p>Cancellation is not an operational failure and therefore carries
69-     * no OperationError.</p>
70-     */
71:    public static StartResult cancelled() {
72:        return new StartResult(Status.CANCELLED, null);
73-    }
74-
75-    public Status getStatus() {
76-        return status;

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
8-import java.util.List;
9-import java.util.Objects;
10-
11-import dev.dspaula.ext.core.result.OperationError;
12:import dev.dspaula.ext.core.start.StartResult;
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
--
61-    }
62-
63-    @NonNull
64-    @Override
65:    public StartResult execute(@NonNull CancellationSignal cancellationSignal) {
66-        Objects.requireNonNull(cancellationSignal, "cancellationSignal");
67-
68-        try {
69-            cancellationSignal.throwIfCanceled();
70-            shizukuClient.start();
71-
72-            if (shizukuClient.isBinderAlive()) {
73:                return StartResult.alreadyRunning();
74-            }
75-
76-            // Phase 1: classic TCP. No Wireless Debugging setting is touched here.
77-            List<NetworkTransportSelector.Candidate> tcpCandidates =
--
92-                try {
93-                    wirelessDebuggingPreparer.prepare(cancellationSignal);
94-                } catch (AdbOperationException exception) {
95-                    if (cancellationSignal.isCanceled()) {
96:                        return StartResult.cancelled();
97-                    }
98-                    preparationError = exception;
99-                }
100-            }
--
136-                    "No ADB transport could be authenticated.");
137-
138-        } catch (InterruptedException exception) {
139-            Thread.currentThread().interrupt();
140:            return StartResult.cancelled();
141-        } catch (android.os.OperationCanceledException exception) {
142:            return StartResult.cancelled();
143-        } catch (RuntimeException exception) {
144-            if (cancellationSignal.isCanceled()) {
145:                return StartResult.cancelled();
146-            }
147:            return StartResult.retryableFailure(new OperationError(
148-                    "START_OPERATION_ERROR",
149-                    "The Shizuku start operation failed unexpectedly.",
150-                    exception));
151-        }
--
165-                        authenticator.authenticate(candidate, cancellationSignal),
166-                        "Authenticator returned a null connection");
167-            } catch (AdbOperationException exception) {
168-                if (cancellationSignal.isCanceled()) {
169:                    return new AttemptOutcome(StartResult.cancelled(), null);
170-                }
171-                lastAuthenticationError = exception;
172-                continue;
173-            }
--
178-                serverLauncher.launch(connection, cancellationSignal);
179-                cancellationSignal.throwIfCanceled();
180-
181-                if (awaitBinder(cancellationSignal)) {
182:                    return new AttemptOutcome(StartResult.started(), null);
183-                }
184-                return new AttemptOutcome(retryable(
185-                        "BINDER_CONFIRMATION_TIMEOUT",
186-                        "The server launch completed but its Binder was not confirmed."), null);
--
198-        return new AttemptOutcome(null, lastAuthenticationError);
199-    }
200-
201-    private static final class AttemptOutcome {
202:        final StartResult result;
203-        final AdbOperationException authenticationError;
204-
205:        AttemptOutcome(StartResult result, AdbOperationException authenticationError) {
206-            this.result = result;
207-            this.authenticationError = authenticationError;
208-        }
209-    }
--
252-            shizukuClient.removeListener(listener);
253-        }
254-    }
255-
256:    private static StartResult failure(AdbOperationException exception) {
257-        OperationError error = new OperationError(
258-                exception.getCode(), exception.getMessage(), exception);
259-        return exception.isRetryable()
260:                ? StartResult.retryableFailure(error)
261:                : StartResult.permanentFailure(error);
262-    }
263-
264:    private static StartResult retryable(String code, String message) {
265:        return StartResult.retryableFailure(new OperationError(code, message));
266-    }
267-}

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
5-import androidx.annotation.NonNull;
6-
7-import org.junit.Test;
8-
9:import dev.dspaula.ext.core.start.StartResult;
10-
11-import static org.junit.Assert.assertSame;
12-
13:public class ShizukuStartOperationTest {
14-
15-    @Test
16-    public void implementationReceivesCancellationSignalAndReturnsItsResult() {
17-        CancellationSignal cancellationSignal = new CancellationSignal();
18:        StartResult expected = StartResult.started();
19-
20:        ShizukuStartOperation operation = new ShizukuStartOperation() {
21-            @Override
22:            public StartResult execute(
23-                    @NonNull CancellationSignal receivedSignal) {
24-                assertSame(cancellationSignal, receivedSignal);
25-                return expected;
26-            }

ext/core/src/test/java/dev/dspaula/ext/core/start/StartResultTest.java
7-import static org.junit.Assert.assertEquals;
8-import static org.junit.Assert.assertNull;
9-import static org.junit.Assert.assertSame;
10-
11:public class StartResultTest {
12-
13-    @Test
14-    public void startedHasNoError() {
15:        StartResult result = StartResult.started();
16-
17:        assertEquals(StartResult.Status.STARTED, result.getStatus());
18-        assertNull(result.getError());
19-    }
20-
21-    @Test
22-    public void alreadyRunningHasNoError() {
23:        StartResult result = StartResult.alreadyRunning();
24-
25:        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
26-        assertNull(result.getError());
27-    }
28-
29-    @Test
30-    public void retryableFailurePreservesError() {
31-        OperationError error = new OperationError("ADB_TIMEOUT", "ADB timed out");
32-
33:        StartResult result = StartResult.retryableFailure(error);
34-
35:        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
36-        assertSame(error, result.getError());
37-    }
38-
39-    @Test
40-    public void permanentFailurePreservesError() {
41-        OperationError error = new OperationError("INVALID_CONFIG", "Invalid configuration");
42-
43:        StartResult result = StartResult.permanentFailure(error);
44-
45:        assertEquals(StartResult.Status.PERMANENT_FAILURE, result.getStatus());
46-        assertSame(error, result.getError());
47-    }
48-
49-    @Test
50-    public void cancelledIsNotAnOperationalFailure() {
51:        StartResult result = StartResult.cancelled();
52-
53:        assertEquals(StartResult.Status.CANCELLED, result.getStatus());
54-        assertNull(result.getError());
55-    }
56-
57-    @Test(expected = NullPointerException.class)
58-    public void retryableFailureRequiresError() {
59:        StartResult.retryableFailure(null);
60-    }
61-
62-    @Test(expected = NullPointerException.class)
63-    public void permanentFailureRequiresError() {
64:        StartResult.permanentFailure(null);
65-    }
66-}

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

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
151-                    return@launch
152-                }
153-            }
154-
155:            Shell.cmd(Starter.internalCommand).to(object : CallbackList<String?>() {
156-                override fun onAddElement(s: String?) {
157-                    sb.append(s).append('\n')
158-                    postResult()
159-                }
--
182-            }
183-
184-            AdbClient(host, port, key).runCatching {
185-                connect()
186:                shellCommand(Starter.internalCommand) {
187-                    sb.append(String(it))
188-                    postResult()
189-                }
190-                close()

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

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
16-import java.io.OutputStream;
17-import java.util.Collections;
18-import java.util.List;
19-
20:import dev.dspaula.ext.core.start.StartResult;
21-import dev.dspaula.ext.features.network.AdbMdnsDiscovery;
22-import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
23-import dev.dspaula.ext.features.network.NetworkAvailability;
24-import dev.dspaula.ext.features.network.NetworkPreferences;
--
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
104:        assertEquals(StartResult.Status.STARTED, result.getStatus());
105-        assertEquals(1, authenticationCount[0]);
106-        assertEquals(1, launcher.launchCount);
107-        assertEquals(1, connection.closeCount);
108-        assertEquals(37123, persistedPort[0]);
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
161:        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
162-        assertNotNull(result.getError());
163-        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
164-        assertEquals(0, launcher.launchCount);
165-        assertEquals(0, client.listenerCount());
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
198:        assertEquals(StartResult.Status.STARTED, result.getStatus());
199-        assertEquals(1, launcher.launchCount);
200-        assertEquals(1, connection.closeCount);
201-        assertTrue(client.isBinderAlive());
202-        assertEquals(0, client.listenerCount());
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
224:        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
225-        assertEquals(0, launcher.launchCount);
226-        assertEquals(0, connection.closeCount);
227-    }
228-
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
244:        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
245-        assertEquals("ADB_AUTH_FAILED", result.getError().getCode());
246-        assertEquals(0, launcher.launchCount);
247-    }
248-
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
261-                },
262-                launcher);
263-
264:        StartResult result = operation.execute(cancellation);
265-
266:        assertEquals(StartResult.Status.CANCELLED, result.getStatus());
267-        assertFalse(client.started);
268-        assertEquals(0, launcher.launchCount);
269-    }
270-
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
289:        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
290-        assertEquals("ADB_SERVER_LAUNCH_FAILED", result.getError().getCode());
291-        assertEquals(1, connection.closeCount);
292-        assertFalse(client.isBinderAlive());
293-        assertEquals(0, client.listenerCount());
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
325:        assertEquals(StartResult.Status.STARTED, result.getStatus());
326-        assertEquals(0, prepareCount[0]);
327-        assertEquals(0, discoveryCount[0]);
328-        assertEquals(1, launcher.launchCount);
329-        assertEquals(1, connection.closeCount);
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
369:        assertEquals(StartResult.Status.STARTED, result.getStatus());
370-        assertEquals(4, events.size());
371-        assertEquals("tcp-auth", events.get(0));
372-        assertEquals("prepare", events.get(1));
373-        assertEquals("mdns", events.get(2));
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
406:        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
407-        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
408-        assertEquals(0, prepareCount[0]);
409-        assertEquals(0, discoveryCount[0]);
410-        assertEquals(0, launcher.launchCount);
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
442:        assertEquals(StartResult.Status.STARTED, result.getStatus());
443-        assertEquals(1, prepareCount[0]);
444-        assertEquals(1, authenticationCount[0]);
445-        assertEquals(1, launcher.launchCount);
446-        assertEquals(1, connection.closeCount);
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
479:        assertEquals(StartResult.Status.STARTED, result.getStatus());
480-        assertEquals(1, discoveryCount[0]);
481-        assertEquals(1, launcher.launchCount);
482-        assertEquals(1, connection.closeCount);
483-    }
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

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
23-import rikka.shizuku.Shizuku
24-import java.util.concurrent.CountDownLatch
25-import java.util.concurrent.TimeUnit
26-
27:class BootCompleteReceiver : BroadcastReceiver() {
28-
29-    override fun onReceive(context: Context, intent: Intent) {
30-        if (Intent.ACTION_LOCKED_BOOT_COMPLETED != intent.action
31-            && Intent.ACTION_BOOT_COMPLETED != intent.action) {
--
51-            Shell.getCachedShell()?.close()
52-            return
53-        }
54-
55:        Shell.cmd(Starter.internalCommand).exec()
56-    }
57-
58-    @RequiresApi(Build.VERSION_CODES.TIRAMISU)
59-    private fun adbStart(context: Context) {
--
69-                try {
70-                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
71-                    val client = AdbClient("127.0.0.1", port, key)
72-                    client.connect()
73:                    client.shellCommand(Starter.internalCommand, null)
74-                    client.close()
75-                } catch (_: Exception) {
76-                }
77-                latch.countDown()

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java
1-package dev.dspaula.ext.features.autostart;
2-
3:import dev.dspaula.ext.core.start.StartResult;
4-
5-/**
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
96:            StartResult.Status status,
97-            int completedAttempts) {
98:        return status == StartResult.Status.RETRYABLE_FAILURE
99-                && mayRetry(completedAttempts);
100-    }
101-
102-    /**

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
12-import java.util.Objects;
13-import java.util.concurrent.atomic.AtomicBoolean;
14-
15-import dev.dspaula.ext.core.result.OperationError;
16:import dev.dspaula.ext.core.start.StartResult;
17:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
18-
19-/**
20- * Executes one bounded Autostart attempt on a WorkManager background thread.
21- *
--
69-            return Result.success();
70-        }
71-
72-        if (decision == AutostartExecutionGate.Decision.OPERATION_IN_PROGRESS) {
73:            StartResult busy = StartResult.retryableFailure(
74-                    new OperationError(
75-                            "AUTOSTART_OPERATION_IN_PROGRESS",
76-                            "Another Autostart operation is already running"));
77-            return mapResult(busy, getRunAttemptCount());
--
82-                signal.cancel();
83-                return Result.failure();
84-            }
85-
86:            ShizukuStartOperation operation = Objects.requireNonNull(
87:                    operationProvider.getStartOperation(),
88-                    "Autostart operation provider returned null");
89-
90:            StartResult startResult = Objects.requireNonNull(
91-                    operation.execute(signal),
92:                    "ShizukuStartOperation returned null");
93-
94-            if (isStopped() || stopRequested.get() || signal.isCanceled()
95:                    || startResult.getStatus() == StartResult.Status.CANCELLED) {
96-                if (!isStopped()) {
97-                    WorkManager.getInstance(getApplicationContext())
98-                            .cancelWorkById(getId());
99-                }
--
122-     * Maps non-cancellation outcomes to WorkManager results.
123-     *
124-     * @param runAttemptCount WorkManager's zero-based attempt count
125-     */
126:    static Result mapResult(StartResult startResult, int runAttemptCount) {
127-        Objects.requireNonNull(startResult, "startResult");
128-
129-        switch (startResult.getStatus()) {
130-            case STARTED:
--
151-                        "Unsupported start result: " + startResult.getStatus());
152-        }
153-    }
154-
155:    private static Result failure(StartResult startResult) {
156-        Data.Builder output = new Data.Builder();
157-
158-        if (startResult.getError() != null) {
159-            output.putString(

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
34-import rikka.recyclerview.addItemSpacing
35-import rikka.recyclerview.fixEdgeEffect
36-import rikka.shizuku.Shizuku
37-import dev.dspaula.ext.app.ExtAppComposition
38:import dev.dspaula.ext.core.start.StartResult
39-
40-abstract class HomeActivity : AppBarActivity() {
41-
42-    private var networkStartInProgress = false
--
147-            // Una solicitud manual elimina la supresión por parada manual
148-            // y cancela cualquier trabajo automático pendiente.
149-            composition.getAutostartController().onManualStartRequested()
150-
151:            val operation = composition.getRuntime().getStartOperation()
152-            val dialog = MaterialAlertDialogBuilder(this)
153-                .setTitle(R.string.experimental_network_start_title)
154-                .setMessage(R.string.experimental_network_start_progress)
155-                .setNegativeButton(android.R.string.cancel) { _, _ ->
--
166-                    val result = withContext(Dispatchers.IO) {
167-                        operation.execute(signal)
168-                    }
169-                    if (!isFinishing && !isDestroyed) {
170:                        showNetworkStartResult(result)
171-                    }
172-                } catch (e: CancellationException) {
173-                    signal.cancel()
174-                    throw e
--
222-                .show()
223-        }
224-    }
225-
226:    private fun showNetworkStartResult(result: StartResult) {
227-        val message = when (result.status) {
228:            StartResult.Status.STARTED,
229:            StartResult.Status.ALREADY_RUNNING -> {
230-                // El resultado exitoso se refleja en la pantalla principal.
231-                // No se necesita una confirmación modal adicional.
232-                checkServerStatus()
233-                return
234-            }
235-
236:            StartResult.Status.RETRYABLE_FAILURE -> {
237-                val error = result.error
238-                getString(
239-                    R.string.experimental_network_start_retryable_error,
240-                    error.code,
241-                    error.message
242-                )
243-            }
244-
245:            StartResult.Status.PERMANENT_FAILURE -> {
246-                val error = result.error
247-                getString(
248-                    R.string.experimental_network_start_permanent_error,
249-                    error.code,
250-                    error.message
251-                )
252-            }
253-
254:            StartResult.Status.CANCELLED -> return
255-        }
256-
257-        MaterialAlertDialogBuilder(this)
258-            .setTitle(R.string.experimental_network_start_title)

ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
21-import java.util.UUID;
22-import java.util.concurrent.CountDownLatch;
23-import java.util.concurrent.TimeUnit;
24-
25:import dev.dspaula.ext.core.start.StartResult;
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
85-
86-    @Test
87-    public void operationCancellationProducesCancelledWorkState()
88-            throws Exception {
89:        initialize(signal -> StartResult.cancelled());
90-
91-        OneTimeWorkRequest request =
92-                new OneTimeWorkRequest.Builder(AutostartWorker.class).build();
93-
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
--
119-            if (signal.isCanceled()) {
120-                signalCancelled.countDown();
121-            }
122-
123:            return StartResult.cancelled();
124-        };
125-
126-        initialize(operation);
127-

ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java
4-
5-import org.junit.Test;
6-
7-import dev.dspaula.ext.core.result.OperationError;
8:import dev.dspaula.ext.core.start.StartResult;
9-
10-import static org.junit.Assert.assertEquals;
11-import static org.junit.Assert.assertThrows;
12-
--
15-    @Test
16-    public void startedAndAlreadyRunningReturnSuccess() {
17-        assertEquals(
18-                "Success",
19:                AutostartWorker.mapResult(StartResult.started(), 0)
20-                        .getClass().getSimpleName());
21-
22-        assertEquals(
23-                "Success",
24:                AutostartWorker.mapResult(StartResult.alreadyRunning(), 0)
25-                        .getClass().getSimpleName());
26-    }
27-
28-    @Test
--
30-        OperationError error = new OperationError(
31-                "ADB_UNAVAILABLE",
32-                "ADB endpoint is unavailable");
33-
34:        StartResult retryable = StartResult.retryableFailure(error);
35-
36-        for (int attempt = 0; attempt < AutostartPolicy.MAX_RETRIES; attempt++) {
37-            ListenableWorker.Result result =
38-                    AutostartWorker.mapResult(retryable, attempt);
--
60-    }
61-
62-    @Test
63-    public void permanentFailurePreservesErrorDetails() {
64:        StartResult permanent = StartResult.permanentFailure(
65-                new OperationError("INVALID_CONFIGURATION", "Invalid ADB configuration"));
66-
67-        ListenableWorker.Result result =
68-                AutostartWorker.mapResult(permanent, 0);
--
82-    public void cancelledMustNotBecomeAnOrdinaryWorkerResult() {
83-        assertThrows(
84-                IllegalArgumentException.class,
85-                () -> AutostartWorker.mapResult(
86:                        StartResult.cancelled(),
87-                        0));
88-    }
89-}

========== RELEVANT SOURCE FILES ==========
ext/app/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/app/AndroidAutostartComponentController.class
ext/app/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/app/AutostartBootReceiver$BootHandler.class
ext/app/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/app/AutostartBootReceiver.class
ext/app/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.class
ext/app/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/app/AutostartBootReceiverTest.class
ext/app/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.app.AndroidAutostartComponentControllerTest.html
ext/app/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.app.AutostartBootReceiverTest.html
ext/app/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.app.AndroidAutostartComponentControllerTest.xml
ext/app/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.app.AutostartBootReceiverTest.xml
ext/app/build/tmp/compileDebugJavaWithJavac/compileTransaction/stash-dir/AutostartBootReceiver$BootHandler.class.uniqueId4
ext/app/build/tmp/compileDebugJavaWithJavac/compileTransaction/stash-dir/AutostartBootReceiver.class.uniqueId3
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java
ext/core/build/classes/java/main/dev/dspaula/ext/core/start/StartResult$Status.class
ext/core/build/classes/java/main/dev/dspaula/ext/core/start/StartResult.class
ext/core/build/classes/java/test/dev/dspaula/ext/core/start/StartResultTest.class
ext/core/build/reports/tests/test/classes/dev.dspaula.ext.core.start.StartResultTest.html
ext/core/build/reports/tests/test/packages/dev.dspaula.ext.core.start.html
ext/core/build/test-results/test/TEST-dev.dspaula.ext.core.start.StartResultTest.xml
ext/core/src/main/java/dev/dspaula/ext/core/start/StartResult.java
ext/core/src/test/java/dev/dspaula/ext/core/start/StartResultTest.java
ext/docs/adr/0003-autostart-posterior-al-reinicio.md
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartComponentController.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartController.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartExecutionGate$Decision.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartExecutionGate.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartOperationProvider.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartPolicy.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartPreferences.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartScheduler.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartWorker$1.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartWorker.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.class
ext/features/autostart/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest$FakeComponentController.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest$FakePreferences.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest$FakeScheduler.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartControllerTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/AutostartWorkerTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest$TestWorker.class
ext/features/autostart/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.class
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartControllerTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartExecutionGateTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartWorkerIntegrationTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.AutostartWorkerTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferencesTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.features.autostart.WorkManagerAutostartSchedulerTest.html
ext/features/autostart/build/reports/tests/testDebugUnitTest/packages/dev.dspaula.ext.features.autostart.html
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartControllerTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartExecutionGateTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartWorkerIntegrationTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartWorkerTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferencesTest.xml
ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.WorkManagerAutostartSchedulerTest.xml
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java
ext/features/network/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/network/AdbMdnsDiscovery$Endpoint.class
ext/features/network/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/features/network/AdbMdnsDiscovery.class
ext/features/network/src/main/java/dev/dspaula/ext/features/network/AdbMdnsDiscovery.java
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/AdbOperationException.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/AdbTlsIdentity.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/AuthenticatedAdbConnection.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator$1.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/identity/AdbBase64.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoder.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessage.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketReader.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketWriter.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbProtocol.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient$OutputListener.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SharedAdbIdentity.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator$TlsSocketFactory.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAuthenticatedAdbConnection.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation$1.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation$AttemptOutcome.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.class
ext/runtime/build/intermediates/javac/debug/compileDebugJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperation.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest$FakeConnection.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest$1.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest$TestIdentity.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$10.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$1.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$2.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$3.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$4.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$5.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$6.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$7.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$8.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$9.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$ContextWithoutNsd.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$FakeClient.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$FakeConnection.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest$FakeLauncher.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest$1.class
ext/runtime/build/intermediates/javac/debugUnitTest/compileDebugUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.class
ext/runtime/build/intermediates/javac/release/compileReleaseJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperation.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest$1.class
ext/runtime/build/intermediates/javac/releaseUnitTest/compileReleaseUnitTestJavaWithJavac/classes/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.class
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncherTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoderTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.protocol.AdbMessageTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketStreamTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.protocol.AdbStreamClientTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticatorTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparerTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.NetworkShizukuStartOperationTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/classes/dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.html
ext/runtime/build/reports/tests/testDebugUnitTest/packages/dev.dspaula.ext.runtime.start.adb.html
ext/runtime/build/reports/tests/testDebugUnitTest/packages/dev.dspaula.ext.runtime.start.adb.identity.html
ext/runtime/build/reports/tests/testDebugUnitTest/packages/dev.dspaula.ext.runtime.start.adb.protocol.html
ext/runtime/build/reports/tests/testDebugUnitTest/packages/dev.dspaula.ext.runtime.start.html
ext/runtime/build/reports/tests/testReleaseUnitTest/classes/dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.html
ext/runtime/build/reports/tests/testReleaseUnitTest/packages/dev.dspaula.ext.runtime.start.html
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncherTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoderTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.protocol.AdbMessageTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketStreamTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.protocol.AdbStreamClientTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticatorTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.AndroidWirelessDebuggingPreparerTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.NetworkShizukuStartOperationTest.xml
ext/runtime/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.xml
ext/runtime/build/test-results/testReleaseUnitTest/TEST-dev.dspaula.ext.runtime.start.ShizukuStartOperationTest.xml
ext/runtime/build/tmp/compileDebugJavaWithJavac/compileTransaction/stash-dir/AdbIdentity.class.uniqueId0
ext/runtime/build/tmp/compileDebugJavaWithJavac/compileTransaction/stash-dir/AdbKeyStore.class.uniqueId1
ext/runtime/build/tmp/compileDebugJavaWithJavac/compileTransaction/stash-dir/SharedPreferencesAdbKeyStore.class.uniqueId2
ext/runtime/build/tmp/compileDebugUnitTestJavaWithJavac/compileTransaction/stash-dir/AdbIdentityTest$MemoryAdbKeyStore.class.uniqueId0
ext/runtime/build/tmp/compileDebugUnitTestJavaWithJavac/compileTransaction/stash-dir/AdbIdentityTest.class.uniqueId1
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTlsIdentity.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AuthenticatedAdbConnection.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/identity/AdbBase64.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoder.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessage.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketReader.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketWriter.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbProtocol.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SharedAdbIdentity.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAuthenticatedAdbConnection.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbMessage.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbProtocol.kt
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
manager/src/main/java/moe/shizuku/manager/home/AdbPermissionLimitedViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
manager/src/main/java/moe/shizuku/manager/home/StartAdbViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/StartRootViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/WadbNotEnabledDialogFragment.kt
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
manager/src/main/java/moe/shizuku/manager/starter/Starter.kt
manager/src/main/jni/adb_pairing.cpp
manager/src/main/jni/adb_pairing.h
manager/src/main/jni/starter.cpp
manager/src/main/res/color/home_card_background_color.xml
manager/src/main/res/color/home_card_foreground_color.xml
manager/src/main/res/color-night/home_card_background_color.xml
manager/src/main/res/color-night/home_card_foreground_color.xml
manager/src/main/res/drawable/home_card_foreground.xml
manager/src/main/res/drawable/ic_adb_24dp.xml
manager/src/main/res/drawable/ic_server_restart.xml
manager/src/main/res/drawable/ic_server_start_24dp.xml
manager/src/main/res/drawable/ic_wadb_24.xml
manager/src/main/res/layout/adb_dialog.xml
manager/src/main/res/layout/adb_pair_dialog.xml
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
manager/src/main/res/layout/home_activity.xml
manager/src/main/res/layout/home_extra_step_required.xml
manager/src/main/res/layout/home_item_container.xml
manager/src/main/res/layout/home_learn_more.xml
manager/src/main/res/layout/home_manage_apps_item.xml
manager/src/main/res/layout/home_server_status.xml
manager/src/main/res/layout/home_start_adb.xml
manager/src/main/res/layout/home_start_root.xml
manager/src/main/res/layout/home_start_wireless_adb.xml
manager/src/main/res/layout/home_terminal.xml
manager/src/main/res/layout/starter_activity.xml
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml
    ~/An/Shizuku_Molules    ext-experimental !27 ?13  
