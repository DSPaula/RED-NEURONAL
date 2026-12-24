
========== FECHA Y REPOSITORIO ==========
2026-12-24T15:59:47-03:00
/home/Fernando/Android/Shizuku_Molules
ext-experimental
8c183702 2026-12-19 13:37:54 -0300 docs: record successful SD Maid SE integration test

========== ESTADO GIT ==========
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
 .gitignore                                         |   2 +
 api/api/src/main/java/rikka/shizuku/Shizuku.java   |   1 +
 gradle.properties                                  |   1 +
 manager/build.gradle                               |   6 +
 manager/src/main/AndroidManifest.xml               |  37 ++--
 .../java/moe/shizuku/manager/ShizukuApplication.kt |  10 +-
 .../java/moe/shizuku/manager/adb/AdbException.kt   |   2 +
 .../main/java/moe/shizuku/manager/adb/AdbKey.kt    | 241 ++++++++++++++-------
 .../moe/shizuku/manager/adb/AdbPairingClient.kt    | 149 +++++++++----
 .../moe/shizuku/manager/adb/AdbPairingService.kt   | 102 +++++++--
 .../shizuku/manager/home/AdbPairDialogFragment.kt  |  70 ++++--
 .../java/moe/shizuku/manager/home/HomeActivity.kt  | 197 +++++++++++++++--
 .../java/moe/shizuku/manager/home/HomeAdapter.kt   |  44 +++-
 .../java/moe/shizuku/manager/home/HomeViewModel.kt |  94 ++++++--
 .../manager/home/StartWirelessAdbViewHolder.kt     | 121 ++++++++++-
 .../moe/shizuku/manager/model/ServiceStatus.kt     |   2 +-
 .../manager/receiver/BootCompleteReceiver.kt       |   5 +-
 .../shizuku/manager/settings/SettingsFragment.kt   |  17 +-
 .../moe/shizuku/manager/starter/StarterActivity.kt |   9 +-
 manager/src/main/jni/adb_pairing.cpp               |   5 +
 .../main/res/layout/home_start_wireless_adb.xml    |   2 +-
 manager/src/main/res/menu/main.xml                 |  10 +-
 manager/src/main/res/values-es/strings.xml         |  23 +-
 manager/src/main/res/values-pt-rBR/strings.xml     |   7 +-
 manager/src/main/res/values/strings.xml            |  24 +-
 manager/src/main/res/xml/settings.xml              |   3 +-
 settings.gradle                                    |  14 +-
 27 files changed, 939 insertions(+), 259 deletions(-)

========== ARCHIVOS RELACIONADOS ==========
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/WirelessDebuggingPreparer.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/CompositeAdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbTlsIdentity.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AuthenticatedAdbConnection.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SharedAdbIdentity.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncher.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticator.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessage.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketReader.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbProtocol.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClient.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketWriter.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAuthenticatedAdbConnection.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoder.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/identity/AdbBase64.java
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/AdbOperationException.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest.java
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbMessage.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbProtocol.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
ext/runtime/src/test/java/dev/dspaula/ext/runtime/registry/FeatureRegistryTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md
ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md
manager/src/main/java/moe/shizuku/manager/starter/Starter.kt
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
manager/src/main/java/moe/shizuku/manager/home/LearnMoreViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/AdbPermissionLimitedViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt
manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
manager/src/main/java/moe/shizuku/manager/home/ServerStatusViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
manager/src/main/java/moe/shizuku/manager/home/TerminalViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/StartAdbViewHolder.kt
manager/src/main/java/moe/shizuku/manager/home/WadbNotEnabledDialogFragment.kt
manager/src/main/java/moe/shizuku/manager/home/StartRootViewHolder.kt
ext/core/src/test/java/dev/dspaula/ext/core/start/StartResultTest.java
ext/core/src/test/java/dev/dspaula/ext/core/result/OperationErrorTest.java
ext/core/src/test/java/dev/dspaula/ext/core/result/OperationResultTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureStateTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/ExtFeatureTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureDescriptorTest.java
manager/src/main/jni/adb_pairing.h
manager/src/main/jni/adb_pairing.cpp
manager/src/main/jni/starter.cpp
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java
ext/features/network/src/main/java/dev/dspaula/ext/features/network/AdbMdnsDiscovery.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/NetworkTransportSelectorTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNetworkAvailabilityTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/TcpAuthenticationRecorderTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryModernTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryLegacyTest.java
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java
manager/src/main/res/drawable/ic_adb_24dp.xml
manager/src/main/res/color/home_card_foreground_color.xml
manager/src/main/res/color/home_card_background_color.xml
manager/src/main/res/drawable/ic_wadb_24.xml
manager/src/main/res/drawable/home_card_foreground.xml
manager/src/main/res/layout/home_terminal.xml
manager/src/main/res/layout/home_start_wireless_adb.xml
manager/src/main/res/layout/home_item_container.xml
manager/src/main/res/layout/home_activity.xml
manager/src/main/res/layout/starter_activity.xml
manager/src/main/res/layout/home_start_adb.xml
manager/src/main/res/layout/home_manage_apps_item.xml
manager/src/main/res/layout/home_extra_step_required.xml
manager/src/main/res/layout/home_learn_more.xml
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
manager/src/main/res/layout/adb_dialog.xml
manager/src/main/res/layout/home_start_root.xml
manager/src/main/res/layout/home_server_status.xml
manager/src/main/res/layout/adb_pair_dialog.xml
manager/src/main/res/color-night/home_card_foreground_color.xml
manager/src/main/res/color-night/home_card_background_color.xml
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt
manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java

========== IMPLEMENTACIÓN ACTUAL ==========


========== FILE: ext/runtime/src/main/AndroidManifest.xml ==========
     1	<manifest xmlns:android="http://schemas.android.com/apk/res/android" >
     2	    <uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
     3	</manifest>


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java ==========
     1	package dev.dspaula.ext.runtime;
     2	
     3	import org.junit.Test;
     4	
     5	import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
     6	import dev.dspaula.ext.runtime.shizuku.ShizukuState;
     7	import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
     8	
     9	import static org.junit.Assert.assertEquals;
    10	import static org.junit.Assert.assertNotNull;
    11	import static org.junit.Assert.assertSame;
    12	import static org.junit.Assert.fail;
    13	
    14	public class ShizukuRuntimeTest {
    15	
    16	    @Test
    17	    public void failedCloseCanBeRetried() {
    18	        FakeShizukuClient client = new FakeShizukuClient();
    19	        client.failNextClose = true;
    20	        ShizukuStartOperation operation = cancellation -> null;
    21	        ShizukuRuntime runtime = new ShizukuRuntime(client, operation);
    22	
    23	        try {
    24	            runtime.close();
    25	            fail("Expected close failure");
    26	        } catch (IllegalStateException expected) {
    27	            assertEquals("close failed", expected.getMessage());
    28	        }
    29	
    30	        assertSame(client, runtime.getShizukuClient());
    31	        assertSame(operation, runtime.getStartOperation());
    32	        assertEquals(1, client.closeCalls);
    33	
    34	        runtime.close();
    35	
    36	        assertEquals(2, client.closeCalls);
    37	        assertAccessRejected(runtime);
    38	    }
    39	
    40	    @Test
    41	    public void successfulCloseIsIdempotent() {
    42	        FakeShizukuClient client = new FakeShizukuClient();
    43	        ShizukuRuntime runtime = new ShizukuRuntime(
    44	                client, cancellation -> null);
    45	
    46	        runtime.close();
    47	        runtime.close();
    48	
    49	        assertEquals(1, client.closeCalls);
    50	        assertAccessRejected(runtime);
    51	    }
    52	
    53	    private static void assertAccessRejected(ShizukuRuntime runtime) {
    54	        try {
    55	            runtime.getShizukuClient();
    56	            fail("Expected closed runtime to reject access");
    57	        } catch (IllegalStateException expected) {
    58	            assertNotNull(expected.getMessage());
    59	        }
    60	
    61	        try {
    62	            runtime.getStartOperation();
    63	            fail("Expected closed runtime to reject access");
    64	        } catch (IllegalStateException expected) {
    65	            assertNotNull(expected.getMessage());
    66	        }
    67	    }
    68	
    69	    private static final class FakeShizukuClient implements ShizukuClient {
    70	
    71	        int closeCalls;
    72	        boolean failNextClose;
    73	
    74	        @Override
    75	        public void start() {
    76	        }
    77	
    78	        @Override
    79	        public ShizukuState getState() {
    80	            return ShizukuState.UNAVAILABLE;
    81	        }
    82	
    83	        @Override
    84	        public boolean isBinderAlive() {
    85	            return false;
    86	        }
    87	
    88	        @Override
    89	        public int checkSelfPermission() {
    90	            return -1;
    91	        }
    92	
    93	        @Override
    94	        public int getUid() {
    95	            return -1;
    96	        }
    97	
    98	        @Override
    99	        public int getVersion() {
   100	            return -1;
   101	        }
   102	
   103	        @Override
   104	        public void requestPermission(int requestCode) {
   105	        }
   106	
   107	        @Override
   108	        public boolean shouldShowRequestPermissionRationale() {
   109	            return false;
   110	        }
   111	
   112	        @Override
   113	        public void addListener(Listener listener) {
   114	        }
   115	
   116	        @Override
   117	        public boolean removeListener(Listener listener) {
   118	            return false;
   119	        }
   120	
   121	        @Override
   122	        public void close() {
   123	            closeCalls++;
   124	            if (failNextClose) {
   125	                failNextClose = false;
   126	                throw new IllegalStateException("close failed");
   127	            }
   128	        }
   129	    }
   130	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/registry/FeatureRegistryTest.java ==========
     1	package dev.dspaula.ext.runtime.registry;
     2	
     3	import dev.dspaula.ext.core.feature.ExtFeature;
     4	import dev.dspaula.ext.core.feature.FeatureDescriptor;
     5	import dev.dspaula.ext.core.feature.FeatureState;
     6	
     7	import org.junit.Test;
     8	
     9	import java.util.List;
    10	import java.util.Optional;
    11	import java.util.concurrent.CountDownLatch;
    12	import java.util.concurrent.atomic.AtomicInteger;
    13	
    14	import static org.junit.Assert.*;
    15	
    16	public class FeatureRegistryTest {
    17	
    18	    private static final class TestFeature implements ExtFeature {
    19	
    20	        private final FeatureDescriptor descriptor;
    21	
    22	        TestFeature(String id) {
    23	            descriptor = new FeatureDescriptor(
    24	                    id, id, "Test feature", "1.0.0"
    25	            );
    26	        }
    27	
    28	        @Override
    29	        public FeatureDescriptor getDescriptor() {
    30	            return descriptor;
    31	        }
    32	
    33	        @Override
    34	        public FeatureState getState() {
    35	            return FeatureState.DISABLED;
    36	        }
    37	    }
    38	
    39	    @Test
    40	    public void shouldRegisterAndRetrieveFeature() {
    41	        FeatureRegistry registry = new FeatureRegistry();
    42	        TestFeature feature = new TestFeature("autostart");
    43	
    44	        assertTrue(registry.register(feature).isSuccessful());
    45	        assertEquals(1, registry.size());
    46	        assertSame(feature, registry.getFeature("autostart").orElseThrow());
    47	    }
    48	
    49	    @Test
    50	    public void shouldRejectDuplicateFeatureId() {
    51	        FeatureRegistry registry = new FeatureRegistry();
    52	
    53	        assertTrue(registry.register(new TestFeature("autostart"))
    54	                .isSuccessful());
    55	
    56	        var duplicateResult = registry.register(
    57	                new TestFeature("autostart")
    58	        );
    59	
    60	        assertTrue(duplicateResult.isFailure());
    61	        assertEquals(
    62	                "FEATURE_ALREADY_REGISTERED",
    63	                duplicateResult.getError().getCode()
    64	        );
    65	        assertEquals(1, registry.size());
    66	    }
    67	
    68	    @Test
    69	    public void shouldAllowDifferentFeatureIds() {
    70	        FeatureRegistry registry = new FeatureRegistry();
    71	
    72	        assertTrue(registry.register(new TestFeature("autostart"))
    73	                .isSuccessful());
    74	        assertTrue(registry.register(new TestFeature("watchdog"))
    75	                .isSuccessful());
    76	
    77	        assertEquals(2, registry.size());
    78	    }
    79	
    80	    @Test
    81	    public void shouldReturnEmptyWhenFeatureDoesNotExist() {
    82	        FeatureRegistry registry = new FeatureRegistry();
    83	
    84	        Optional<ExtFeature> result = registry.getFeature("missing");
    85	
    86	        assertFalse(result.isPresent());
    87	    }
    88	
    89	    @Test
    90	    public void shouldUnregisterFeature() {
    91	        FeatureRegistry registry = new FeatureRegistry();
    92	
    93	        registry.register(new TestFeature("autostart"));
    94	
    95	        assertTrue(registry.unregister("autostart").isSuccessful());
    96	        assertTrue(registry.isEmpty());
    97	        assertTrue(registry.getFeature("autostart").isEmpty());
    98	    }
    99	
   100	    @Test
   101	    public void shouldReportWhenUnregisteringUnknownFeature() {
   102	        FeatureRegistry registry = new FeatureRegistry();
   103	
   104	        var result = registry.unregister("missing");
   105	
   106	        assertTrue(result.isFailure());
   107	        assertEquals(
   108	                "FEATURE_NOT_REGISTERED",
   109	                result.getError().getCode()
   110	        );
   111	    }
   112	
   113	    @Test
   114	    public void shouldReturnImmutableSnapshot() {
   115	        FeatureRegistry registry = new FeatureRegistry();
   116	        registry.register(new TestFeature("autostart"));
   117	
   118	        List<ExtFeature> snapshot = registry.getFeatures();
   119	
   120	        assertEquals(1, snapshot.size());
   121	        assertThrows(
   122	                UnsupportedOperationException.class,
   123	                () -> snapshot.add(new TestFeature("watchdog"))
   124	        );
   125	
   126	        registry.register(new TestFeature("watchdog"));
   127	
   128	        assertEquals(1, snapshot.size());
   129	        assertEquals(2, registry.getFeatures().size());
   130	    }
   131	
   132	    @Test
   133	    public void shouldHandleConcurrentRegistrationOfSameId() throws Exception {
   134	        FeatureRegistry registry = new FeatureRegistry();
   135	        int threadCount = 10;
   136	
   137	        CountDownLatch ready = new CountDownLatch(threadCount);
   138	        CountDownLatch start = new CountDownLatch(1);
   139	        AtomicInteger successes = new AtomicInteger();
   140	        AtomicInteger failures = new AtomicInteger();
   141	
   142	        Thread[] threads = new Thread[threadCount];
   143	
   144	        for (int i = 0; i < threadCount; i++) {
   145	            threads[i] = new Thread(() -> {
   146	                ready.countDown();
   147	
   148	                try {
   149	                    start.await();
   150	
   151	                    if (registry.register(new TestFeature("autostart"))
   152	                            .isSuccessful()) {
   153	                        successes.incrementAndGet();
   154	                    } else {
   155	                        failures.incrementAndGet();
   156	                    }
   157	                } catch (InterruptedException exception) {
   158	                    Thread.currentThread().interrupt();
   159	                    failures.incrementAndGet();
   160	                }
   161	            });
   162	
   163	            threads[i].start();
   164	        }
   165	
   166	        ready.await();
   167	        start.countDown();
   168	
   169	        for (Thread thread : threads) {
   170	            thread.join();
   171	        }
   172	
   173	        assertEquals(1, successes.get());
   174	        assertEquals(threadCount - 1, failures.get());
   175	        assertEquals(1, registry.size());
   176	    }
   177	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest.java ==========
     1	package dev.dspaula.ext.runtime.shizuku;
     2	
     3	import android.content.pm.PackageManager;
     4	import android.os.RemoteException;
     5	
     6	import org.junit.Test;
     7	
     8	import java.util.concurrent.atomic.AtomicInteger;
     9	
    10	import dev.dspaula.ext.runtime.shizuku.internal.ShizukuApi;
    11	import rikka.shizuku.Shizuku;
    12	
    13	import static org.junit.Assert.assertEquals;
    14	import static org.junit.Assert.assertFalse;
    15	import static org.junit.Assert.assertNotNull;
    16	import static org.junit.Assert.assertThrows;
    17	import static org.junit.Assert.assertTrue;
    18	
    19	public class ShizukuClientImplTest {
    20	
    21	    @Test
    22	    public void startResolvesGrantedPermissionAndNotifiesStateChange() {
    23	        FakeShizukuApi api = new FakeShizukuApi();
    24	        api.permission = PackageManager.PERMISSION_GRANTED;
    25	
    26	        ShizukuClientImpl client = new ShizukuClientImpl(api);
    27	        AtomicInteger notifications = new AtomicInteger();
    28	
    29	        client.addListener(new RecordingListener() {
    30	            @Override
    31	            public void onStateChanged(ShizukuState state) {
    32	                assertEquals(ShizukuState.READY, state);
    33	                notifications.incrementAndGet();
    34	            }
    35	        });
    36	
    37	        client.start();
    38	
    39	        assertEquals(ShizukuState.READY, client.getState());
    40	        assertEquals(1, notifications.get());
    41	
    42	        client.start();
    43	        assertEquals(1, notifications.get());
    44	    }
    45	
    46	    @Test
    47	    public void binderDeathAndRecoveryUpdateState() {
    48	        FakeShizukuApi api = new FakeShizukuApi();
    49	        api.permission = PackageManager.PERMISSION_GRANTED;
    50	
    51	        ShizukuClientImpl client = new ShizukuClientImpl(api);
    52	        client.start();
    53	        assertEquals(ShizukuState.READY, client.getState());
    54	
    55	        api.alive = false;
    56	        api.fireBinderDead();
    57	        assertEquals(ShizukuState.UNAVAILABLE, client.getState());
    58	
    59	        api.replaceBinder();
    60	        api.alive = true;
    61	        api.fireBinderReceived();
    62	        assertEquals(ShizukuState.READY, client.getState());
    63	    }
    64	
    65	    @Test
    66	    public void replacedBinderDuringPermissionCheckDoesNotPublishStaleState() {
    67	        FakeShizukuApi api = new FakeShizukuApi();
    68	        api.permission = PackageManager.PERMISSION_DENIED;
    69	
    70	        ShizukuClientImpl client = new ShizukuClientImpl(api);
    71	        client.start();
    72	        assertEquals(ShizukuState.PERMISSION_DENIED, client.getState());
    73	
    74	        api.permission = PackageManager.PERMISSION_GRANTED;
    75	        api.onPermissionCheck = api::replaceBinder;
    76	        api.fireBinderReceived();
    77	
    78	        assertEquals(ShizukuState.PERMISSION_DENIED, client.getState());
    79	
    80	        api.onPermissionCheck = null;
    81	        api.fireBinderReceived();
    82	        assertEquals(ShizukuState.READY, client.getState());
    83	    }
    84	
    85	    @Test
    86	    public void remoteExceptionIsClassifiedAsBinderAliveWhenBinderRemainsAlive() {
    87	        FakeShizukuApi api = new FakeShizukuApi();
    88	        api.permissionFailure = new IllegalStateException(
    89	                "Remote call failed", new RemoteException("Binder transaction failed"));
    90	
    91	        ShizukuClientImpl client = new ShizukuClientImpl(api);
    92	        client.start();
    93	
    94	        assertEquals(ShizukuState.BINDER_ALIVE, client.getState());
    95	    }
    96	
    97	    @Test
    98	    public void unrelatedRuntimeExceptionIsNotSwallowed() {
    99	        FakeShizukuApi api = new FakeShizukuApi();
   100	        api.permissionFailure = new IllegalArgumentException("Programming error");
   101	
   102	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   103	
   104	        assertThrows(IllegalArgumentException.class, client::start);
   105	    }
   106	
   107	    @Test
   108	    public void closeRemovesCallbacksAndPreventsFurtherNotifications() {
   109	        FakeShizukuApi api = new FakeShizukuApi();
   110	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   111	        AtomicInteger notifications = new AtomicInteger();
   112	
   113	        client.addListener(new RecordingListener() {
   114	            @Override
   115	            public void onStateChanged(ShizukuState state) {
   116	                notifications.incrementAndGet();
   117	            }
   118	        });
   119	
   120	        client.start();
   121	        assertEquals(1, notifications.get());
   122	
   123	        client.close();
   124	        client.close();
   125	
   126	        assertEquals(1, api.removedBinderReceived);
   127	        assertEquals(1, api.removedBinderDead);
   128	        assertEquals(1, api.removedPermissionResult);
   129	
   130	        api.fireBinderReceived();
   131	        api.fireBinderDead();
   132	        api.firePermissionResult(7, PackageManager.PERMISSION_GRANTED);
   133	
   134	        assertEquals(1, notifications.get());
   135	        assertEquals(ShizukuState.UNAVAILABLE, client.getState());
   136	        assertThrows(IllegalStateException.class, client::start);
   137	        assertThrows(IllegalStateException.class,
   138	                () -> client.addListener(new RecordingListener() {}));
   139	    }
   140	
   141	    @Test
   142	    public void startRollsBackOnlySuccessfullyRegisteredCallbacksAndCanRetry() {
   143	        FakeShizukuApi api = new FakeShizukuApi();
   144	        api.failAddPermissionResultOnce = true;
   145	
   146	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   147	
   148	        assertThrows(IllegalStateException.class, client::start);
   149	
   150	        assertEquals(1, api.addedBinderDead);
   151	        assertEquals(1, api.addedPermissionResult);
   152	        assertEquals(0, api.addedBinderReceived);
   153	
   154	        assertEquals(1, api.removeAttemptsBinderDead);
   155	        assertEquals(0, api.removeAttemptsPermissionResult);
   156	        assertEquals(0, api.removeAttemptsBinderReceived);
   157	
   158	        client.start();
   159	
   160	        assertEquals(2, api.addedBinderDead);
   161	        assertEquals(2, api.addedPermissionResult);
   162	        assertEquals(1, api.addedBinderReceived);
   163	        assertEquals(ShizukuState.PERMISSION_DENIED, client.getState());
   164	
   165	        client.close();
   166	    }
   167	
   168	    @Test
   169	    public void closeAttemptsAllRemovalsAndRetriesOnlyFailedRemoval() {
   170	        FakeShizukuApi api = new FakeShizukuApi();
   171	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   172	        client.start();
   173	
   174	        api.failRemoveBinderReceivedOnce = true;
   175	
   176	        assertThrows(IllegalStateException.class, client::close);
   177	
   178	        assertEquals(1, api.removeAttemptsBinderReceived);
   179	        assertEquals(1, api.removeAttemptsBinderDead);
   180	        assertEquals(1, api.removeAttemptsPermissionResult);
   181	
   182	        assertEquals(1, api.removedBinderDead);
   183	        assertEquals(1, api.removedPermissionResult);
   184	        assertEquals(0, api.removedBinderReceived);
   185	        assertEquals(ShizukuState.UNAVAILABLE, client.getState());
   186	
   187	        client.close();
   188	        client.close();
   189	
   190	        assertEquals(2, api.removeAttemptsBinderReceived);
   191	        assertEquals(1, api.removeAttemptsBinderDead);
   192	        assertEquals(1, api.removeAttemptsPermissionResult);
   193	        assertEquals(1, api.removedBinderReceived);
   194	    }
   195	
   196	    @Test
   197	    public void closeWithoutStartDoesNotRemoveUnregisteredCallbacks() {
   198	        FakeShizukuApi api = new FakeShizukuApi();
   199	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   200	
   201	        client.close();
   202	        client.close();
   203	
   204	        assertEquals(0, api.removeAttemptsBinderReceived);
   205	        assertEquals(0, api.removeAttemptsBinderDead);
   206	        assertEquals(0, api.removeAttemptsPermissionResult);
   207	    }
   208	
   209	    @Test
   210	    public void listenerAddedAfterStartReceivesOnlyFutureChanges() {
   211	        FakeShizukuApi api = new FakeShizukuApi();
   212	        api.alive = false;
   213	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   214	        client.start();
   215	
   216	        AtomicInteger notifications = new AtomicInteger();
   217	        RecordingListener listener = new RecordingListener() {
   218	            @Override
   219	            public void onStateChanged(ShizukuState state) {
   220	                notifications.incrementAndGet();
   221	            }
   222	        };
   223	
   224	        client.addListener(listener);
   225	        assertEquals(0, notifications.get());
   226	        assertEquals(ShizukuState.UNAVAILABLE, client.getState());
   227	
   228	        api.replaceBinder();
   229	        api.alive = true;
   230	        api.fireBinderReceived();
   231	
   232	        assertEquals(1, notifications.get());
   233	        assertTrue(client.removeListener(listener));
   234	        assertFalse(client.removeListener(listener));
   235	    }
   236	
   237	    @Test
   238	    public void listenerFailureDoesNotPreventOtherListeners() {
   239	        FakeShizukuApi api = new FakeShizukuApi();
   240	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   241	        AtomicInteger notifications = new AtomicInteger();
   242	
   243	        client.addListener(new RecordingListener() {
   244	            @Override
   245	            public void onStateChanged(ShizukuState state) {
   246	                throw new IllegalStateException("Listener failure");
   247	            }
   248	        });
   249	        client.addListener(new RecordingListener() {
   250	            @Override
   251	            public void onStateChanged(ShizukuState state) {
   252	                notifications.incrementAndGet();
   253	            }
   254	        });
   255	
   256	        client.start();
   257	
   258	        assertEquals(1, notifications.get());
   259	    }
   260	
   261	    @Test
   262	    public void permissionResultIsForwarded() {
   263	        FakeShizukuApi api = new FakeShizukuApi();
   264	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   265	        AtomicInteger requestCode = new AtomicInteger(-1);
   266	        AtomicInteger grantResult = new AtomicInteger(-1);
   267	
   268	        client.addListener(new RecordingListener() {
   269	            @Override
   270	            public void onPermissionResult(int request, int result) {
   271	                requestCode.set(request);
   272	                grantResult.set(result);
   273	            }
   274	        });
   275	
   276	        client.start();
   277	        api.firePermissionResult(42, PackageManager.PERMISSION_GRANTED);
   278	
   279	        assertEquals(42, requestCode.get());
   280	        assertEquals(PackageManager.PERMISSION_GRANTED, grantResult.get());
   281	    }
   282	
   283	    @Test
   284	    public void publicOperationsDelegateToShizukuApi() {
   285	        FakeShizukuApi api = new FakeShizukuApi();
   286	        api.uid = 2000;
   287	        api.version = 13;
   288	        api.rationale = true;
   289	
   290	        ShizukuClientImpl client = new ShizukuClientImpl(api);
   291	
   292	        assertTrue(client.isBinderAlive());
   293	        assertEquals(PackageManager.PERMISSION_DENIED, client.checkSelfPermission());
   294	        assertEquals(2000, client.getUid());
   295	        assertEquals(13, client.getVersion());
   296	        assertTrue(client.shouldShowRequestPermissionRationale());
   297	
   298	        client.requestPermission(91);
   299	        assertEquals(91, api.requestedCode);
   300	    }
   301	
   302	    private abstract static class RecordingListener implements ShizukuClient.Listener {
   303	        @Override
   304	        public void onStateChanged(ShizukuState state) {
   305	        }
   306	
   307	        @Override
   308	        public void onPermissionResult(int requestCode, int grantResult) {
   309	        }
   310	    }
   311	
   312	    private static final class FakeShizukuApi implements ShizukuApi {
   313	
   314	        private Object binderToken = new Object();
   315	        private boolean alive = true;
   316	        private int permission = PackageManager.PERMISSION_DENIED;
   317	        private int uid = 1000;
   318	        private int version = 13;
   319	        private boolean rationale;
   320	        private int requestedCode = -1;
   321	
   322	        private RuntimeException permissionFailure;
   323	        private Runnable onPermissionCheck;
   324	
   325	        private boolean failAddPermissionResultOnce;
   326	        private boolean failRemoveBinderReceivedOnce;
   327	
   328	        private int addedBinderDead;
   329	        private int addedPermissionResult;
   330	        private int addedBinderReceived;
   331	
   332	        private int removeAttemptsBinderReceived;
   333	        private int removeAttemptsBinderDead;
   334	        private int removeAttemptsPermissionResult;
   335	
   336	        private Shizuku.OnBinderReceivedListener binderReceivedListener;
   337	        private Shizuku.OnBinderDeadListener binderDeadListener;
   338	        private Shizuku.OnRequestPermissionResultListener permissionResultListener;
   339	
   340	        private int removedBinderReceived;
   341	        private int removedBinderDead;
   342	        private int removedPermissionResult;
   343	
   344	        @Override
   345	        public Object getBinderToken() {
   346	            return binderToken;
   347	        }
   348	
   349	        @Override
   350	        public boolean pingBinder() {
   351	            return alive;
   352	        }
   353	
   354	        @Override
   355	        public int checkSelfPermission() {
   356	            if (onPermissionCheck != null) {
   357	                onPermissionCheck.run();
   358	            }
   359	            if (permissionFailure != null) {
   360	                throw permissionFailure;
   361	            }
   362	            return permission;
   363	        }
   364	
   365	        @Override
   366	        public int getUid() {
   367	            return uid;
   368	        }
   369	
   370	        @Override
   371	        public int getVersion() {
   372	            return version;
   373	        }
   374	
   375	        @Override
   376	        public void requestPermission(int requestCode) {
   377	            requestedCode = requestCode;
   378	        }
   379	
   380	        @Override
   381	        public boolean shouldShowRequestPermissionRationale() {
   382	            return rationale;
   383	        }
   384	
   385	        @Override
   386	        public void addBinderReceivedListener(
   387	                Shizuku.OnBinderReceivedListener listener) {
   388	            addedBinderReceived++;
   389	            binderReceivedListener = listener;
   390	        }
   391	
   392	        @Override
   393	        public void removeBinderReceivedListener(
   394	                Shizuku.OnBinderReceivedListener listener) {
   395	            removeAttemptsBinderReceived++;
   396	            if (failRemoveBinderReceivedOnce) {
   397	                failRemoveBinderReceivedOnce = false;
   398	                throw new IllegalStateException("Simulated removal failure");
   399	            }
   400	            if (binderReceivedListener == listener) {
   401	                binderReceivedListener = null;
   402	                removedBinderReceived++;
   403	            }
   404	        }
   405	
   406	        @Override
   407	        public void addBinderDeadListener(Shizuku.OnBinderDeadListener listener) {
   408	            addedBinderDead++;
   409	            binderDeadListener = listener;
   410	        }
   411	
   412	        @Override
   413	        public void removeBinderDeadListener(Shizuku.OnBinderDeadListener listener) {
   414	            removeAttemptsBinderDead++;
   415	            if (binderDeadListener == listener) {
   416	                binderDeadListener = null;
   417	                removedBinderDead++;
   418	            }
   419	        }
   420	
   421	        @Override
   422	        public void addRequestPermissionResultListener(
   423	                Shizuku.OnRequestPermissionResultListener listener) {
   424	            addedPermissionResult++;
   425	            if (failAddPermissionResultOnce) {
   426	                failAddPermissionResultOnce = false;
   427	                throw new IllegalStateException("Simulated registration failure");
   428	            }
   429	            permissionResultListener = listener;
   430	        }
   431	
   432	        @Override
   433	        public void removeRequestPermissionResultListener(
   434	                Shizuku.OnRequestPermissionResultListener listener) {
   435	            removeAttemptsPermissionResult++;
   436	            if (permissionResultListener == listener) {
   437	                permissionResultListener = null;
   438	                removedPermissionResult++;
   439	            }
   440	        }
   441	
   442	        private void replaceBinder() {
   443	            binderToken = new Object();
   444	        }
   445	
   446	        private void fireBinderReceived() {
   447	            if (binderReceivedListener != null) {
   448	                binderReceivedListener.onBinderReceived();
   449	            }
   450	        }
   451	
   452	        private void fireBinderDead() {
   453	            if (binderDeadListener != null) {
   454	                binderDeadListener.onBinderDead();
   455	            }
   456	        }
   457	
   458	        private void firePermissionResult(int requestCode, int grantResult) {
   459	            if (permissionResultListener != null) {
   460	                permissionResultListener.onRequestPermissionResult(
   461	                        requestCode, grantResult);
   462	            }
   463	        }
   464	    }
   465	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java ==========
     1	package dev.dspaula.ext.runtime.start;
     2	
     3	import android.os.CancellationSignal;
     4	
     5	import androidx.annotation.NonNull;
     6	
     7	import org.junit.Test;
     8	
     9	import dev.dspaula.ext.core.start.StartResult;
    10	
    11	import static org.junit.Assert.assertSame;
    12	
    13	public class ShizukuStartOperationTest {
    14	
    15	    @Test
    16	    public void implementationReceivesCancellationSignalAndReturnsItsResult() {
    17	        CancellationSignal cancellationSignal = new CancellationSignal();
    18	        StartResult expected = StartResult.started();
    19	
    20	        ShizukuStartOperation operation = new ShizukuStartOperation() {
    21	            @Override
    22	            public StartResult execute(
    23	                    @NonNull CancellationSignal receivedSignal) {
    24	                assertSame(cancellationSignal, receivedSignal);
    25	                return expected;
    26	            }
    27	        };
    28	
    29	        assertSame(expected, operation.execute(cancellationSignal));
    30	    }
    31	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java ==========
     1	package dev.dspaula.ext.runtime.start;
     2	
     3	import android.content.Context;
     4	import android.content.ContextWrapper;
     5	import android.content.pm.PackageManager;
     6	import android.os.CancellationSignal;
     7	
     8	import org.junit.Test;
     9	import org.junit.runner.RunWith;
    10	import org.robolectric.RobolectricTestRunner;
    11	import org.robolectric.annotation.Config;
    12	
    13	import java.io.ByteArrayInputStream;
    14	import java.io.ByteArrayOutputStream;
    15	import java.io.InputStream;
    16	import java.io.OutputStream;
    17	import java.util.Collections;
    18	import java.util.List;
    19	
    20	import dev.dspaula.ext.core.start.StartResult;
    21	import dev.dspaula.ext.features.network.AdbMdnsDiscovery;
    22	import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
    23	import dev.dspaula.ext.features.network.NetworkAvailability;
    24	import dev.dspaula.ext.features.network.NetworkPreferences;
    25	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    26	import dev.dspaula.ext.features.network.TcpEndpointProbe;
    27	import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
    28	import dev.dspaula.ext.runtime.shizuku.ShizukuState;
    29	import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
    30	import dev.dspaula.ext.runtime.start.adb.AdbServerLauncher;
    31	import dev.dspaula.ext.runtime.start.adb.AdbTransportAuthenticator;
    32	import dev.dspaula.ext.runtime.start.adb.AuthenticatedAdbConnection;
    33	
    34	import static org.junit.Assert.*;
    35	
    36	@RunWith(RobolectricTestRunner.class)
    37	@Config(sdk = 35)
    38	public class NetworkShizukuStartOperationTest {
    39	
    40	    @Test
    41	    public void tcpStartsShizukuWhenNsdIsUnavailable() {
    42	        FakeClient client = new FakeClient();
    43	        FakeConnection connection = new FakeConnection();
    44	        FakeLauncher launcher = new FakeLauncher(client);
    45	
    46	        int[] persistedPort = {0};
    47	        int[] authenticationCount = {0};
    48	
    49	        NetworkPreferences preferences = new NetworkPreferences() {
    50	            @Override public boolean isTcpModeEnabled() { return true; }
    51	            @Override public void setTcpModeEnabled(boolean enabled) { }
    52	            @Override public int getLastAuthenticatedTcpPort() {
    53	                return 37123;
    54	            }
    55	            @Override public void setLastAuthenticatedTcpPort(int port) {
    56	                persistedPort[0] = port;
    57	            }
    58	            @Override public void clearLastAuthenticatedTcpPort() {
    59	                persistedPort[0] = 0;
    60	            }
    61	        };
    62	
    63	        AndroidNsdMdnsDiscovery unavailableNsd =
    64	                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());
    65	
    66	        NetworkTransportSelector selector = new NetworkTransportSelector(
    67	                preferences,
    68	                new NetworkAvailability() {
    69	                    @Override public boolean isNetworkAvailable() {
    70	                        return true;
    71	                    }
    72	                    @Override public boolean isWifiConnected() {
    73	                        return true;
    74	                    }
    75	                    @Override public boolean isMulticastDiscoveryAvailable() {
    76	                        return true;
    77	                    }
    78	                },
    79	                (host, port, timeout, signal) -> {
    80	                    assertEquals("127.0.0.1", host);
    81	                    assertEquals(37123, port);
    82	                    return true;
    83	                },
    84	                unavailableNsd);
    85	
    86	        NetworkShizukuStartOperation operation =
    87	                new NetworkShizukuStartOperation(
    88	                        client,
    89	                        selector,
    90	                        (candidate, signal) -> {
    91	                            authenticationCount[0]++;
    92	                            assertEquals(
    93	                                    NetworkTransportSelector.Transport.TCP_CLASSIC,
    94	                                    candidate.getTransport());
    95	                            assertEquals("127.0.0.1", candidate.getHost());
    96	                            assertEquals(37123, candidate.getPort());
    97	                            return connection;
    98	                        },
    99	                        launcher,
   100	                        "127.0.0.1");
   101	
   102	        StartResult result = operation.execute(new CancellationSignal());
   103	
   104	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   105	        assertEquals(1, authenticationCount[0]);
   106	        assertEquals(1, launcher.launchCount);
   107	        assertEquals(1, connection.closeCount);
   108	        assertEquals(37123, persistedPort[0]);
   109	        assertTrue(client.isBinderAlive());
   110	        assertEquals(0, client.listenerCount());
   111	    }
   112	
   113	    @Test
   114	    public void returnsStructuredRetryableFailureWhenNoTransportIsAvailable() {
   115	        FakeClient client = new FakeClient();
   116	        FakeLauncher launcher = new FakeLauncher(client);
   117	
   118	        NetworkPreferences preferences = new NetworkPreferences() {
   119	            @Override public boolean isTcpModeEnabled() { return false; }
   120	            @Override public void setTcpModeEnabled(boolean enabled) { }
   121	            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
   122	            @Override public void setLastAuthenticatedTcpPort(int port) { }
   123	            @Override public void clearLastAuthenticatedTcpPort() { }
   124	        };
   125	
   126	        AndroidNsdMdnsDiscovery unavailableNsd =
   127	                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());
   128	
   129	        NetworkTransportSelector selector = new NetworkTransportSelector(
   130	                preferences,
   131	                new NetworkAvailability() {
   132	                    @Override public boolean isNetworkAvailable() {
   133	                        return true;
   134	                    }
   135	                    @Override public boolean isWifiConnected() {
   136	                        return true;
   137	                    }
   138	                    @Override public boolean isMulticastDiscoveryAvailable() {
   139	                        return true;
   140	                    }
   141	                },
   142	                (host, port, timeout, signal) -> {
   143	                    fail("TCP probe must not run when TCP mode is disabled");
   144	                    return false;
   145	                },
   146	                unavailableNsd);
   147	
   148	        NetworkShizukuStartOperation operation =
   149	                new NetworkShizukuStartOperation(
   150	                        client,
   151	                        selector,
   152	                        (candidate, signal) -> {
   153	                            fail("Authentication must not run without candidates");
   154	                            return new FakeConnection();
   155	                        },
   156	                        launcher,
   157	                        "127.0.0.1");
   158	
   159	        StartResult result = operation.execute(new CancellationSignal());
   160	
   161	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   162	        assertNotNull(result.getError());
   163	        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
   164	        assertEquals(0, launcher.launchCount);
   165	        assertEquals(0, client.listenerCount());
   166	    }
   167	
   168	    private static final class ContextWithoutNsd extends ContextWrapper {
   169	
   170	        ContextWithoutNsd() {
   171	            super(null);
   172	        }
   173	
   174	        @Override
   175	        public Context getApplicationContext() {
   176	            return this;
   177	        }
   178	
   179	        @Override
   180	        public Object getSystemService(String name) {
   181	            return null;
   182	        }
   183	    }
   184	
   185	    @Test
   186	    public void launchesAndConfirmsBinderThenClosesConnection() {
   187	        FakeClient client = new FakeClient();
   188	        FakeConnection connection = new FakeConnection();
   189	        FakeLauncher launcher = new FakeLauncher(client);
   190	
   191	        NetworkShizukuStartOperation operation = createOperation(
   192	                client,
   193	                (candidate, signal) -> connection,
   194	                launcher);
   195	
   196	        StartResult result = operation.execute(new CancellationSignal());
   197	
   198	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   199	        assertEquals(1, launcher.launchCount);
   200	        assertEquals(1, connection.closeCount);
   201	        assertTrue(client.isBinderAlive());
   202	        assertEquals(0, client.listenerCount());
   203	        assertEquals("launch", launcher.lastEvent);
   204	    }
   205	
   206	    @Test
   207	    public void alreadyRunningDoesNotAuthenticateOrLaunch() {
   208	        FakeClient client = new FakeClient();
   209	        client.binderAlive = true;
   210	
   211	        FakeConnection connection = new FakeConnection();
   212	        FakeLauncher launcher = new FakeLauncher(client);
   213	
   214	        NetworkShizukuStartOperation operation = createOperation(
   215	                client,
   216	                (candidate, signal) -> {
   217	                    fail("Authentication must not run when Binder is alive");
   218	                    return connection;
   219	                },
   220	                launcher);
   221	
   222	        StartResult result = operation.execute(new CancellationSignal());
   223	
   224	        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
   225	        assertEquals(0, launcher.launchCount);
   226	        assertEquals(0, connection.closeCount);
   227	    }
   228	
   229	    @Test
   230	    public void authenticationFailureDoesNotLaunchOrPersistSuccessfulConnection() {
   231	        FakeClient client = new FakeClient();
   232	        FakeLauncher launcher = new FakeLauncher(client);
   233	
   234	        NetworkShizukuStartOperation operation = createOperation(
   235	                client,
   236	                (candidate, signal) -> {
   237	                    throw new AdbOperationException(
   238	                            "ADB_AUTH_FAILED", "Authentication rejected", true);
   239	                },
   240	                launcher);
   241	
   242	        StartResult result = operation.execute(new CancellationSignal());
   243	
   244	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   245	        assertEquals("ADB_AUTH_FAILED", result.getError().getCode());
   246	        assertEquals(0, launcher.launchCount);
   247	    }
   248	
   249	    @Test
   250	    public void cancelledOperationDoesNotStartClientOrAuthenticate() {
   251	        FakeClient client = new FakeClient();
   252	        FakeLauncher launcher = new FakeLauncher(client);
   253	        CancellationSignal cancellation = new CancellationSignal();
   254	        cancellation.cancel();
   255	
   256	        NetworkShizukuStartOperation operation = createOperation(
   257	                client,
   258	                (candidate, signal) -> {
   259	                    fail("Authentication must not run after cancellation");
   260	                    return new FakeConnection();
   261	                },
   262	                launcher);
   263	
   264	        StartResult result = operation.execute(cancellation);
   265	
   266	        assertEquals(StartResult.Status.CANCELLED, result.getStatus());
   267	        assertFalse(client.started);
   268	        assertEquals(0, launcher.launchCount);
   269	    }
   270	
   271	    @Test
   272	    public void launcherFailureClosesAuthenticatedConnection() {
   273	        FakeClient client = new FakeClient();
   274	        FakeConnection connection = new FakeConnection();
   275	
   276	        AdbServerLauncher failingLauncher = (authenticated, signal) -> {
   277	            assertSame(connection, authenticated);
   278	            throw new AdbOperationException(
   279	                    "ADB_SERVER_LAUNCH_FAILED", "Shell launch failed", true);
   280	        };
   281	
   282	        NetworkShizukuStartOperation operation = createOperation(
   283	                client,
   284	                (candidate, signal) -> connection,
   285	                failingLauncher);
   286	
   287	        StartResult result = operation.execute(new CancellationSignal());
   288	
   289	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   290	        assertEquals("ADB_SERVER_LAUNCH_FAILED", result.getError().getCode());
   291	        assertEquals(1, connection.closeCount);
   292	        assertFalse(client.isBinderAlive());
   293	        assertEquals(0, client.listenerCount());
   294	    }
   295	
   296	
   297	    @Test
   298	    public void tcpSuccessDoesNotPrepareOrDiscoverWireless() {
   299	        FakeClient client = new FakeClient();
   300	        FakeConnection connection = new FakeConnection();
   301	        FakeLauncher launcher = new FakeLauncher(client);
   302	        int[] prepareCount = {0};
   303	        int[] discoveryCount = {0};
   304	
   305	        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
   306	                Collections.singletonList(
   307	                        new AdbMdnsDiscovery.Endpoint("192.168.1.20", 37123)),
   308	                () -> discoveryCount[0]++);
   309	
   310	        NetworkTransportSelector selector = createSelector(
   311	                true, true, (host, port, timeout, signal) -> true, mdns);
   312	
   313	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   314	                client, selector,
   315	                (candidate, signal) -> {
   316	                    assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
   317	                            candidate.getTransport());
   318	                    return connection;
   319	                },
   320	                launcher, "127.0.0.1",
   321	                signal -> prepareCount[0]++);
   322	
   323	        StartResult result = operation.execute(new CancellationSignal());
   324	
   325	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   326	        assertEquals(0, prepareCount[0]);
   327	        assertEquals(0, discoveryCount[0]);
   328	        assertEquals(1, launcher.launchCount);
   329	        assertEquals(1, connection.closeCount);
   330	    }
   331	
   332	    @Test
   333	    public void tcpAuthenticationFailurePreparesThenFallsBackToWirelessTls() {
   334	        FakeClient client = new FakeClient();
   335	        FakeConnection connection = new FakeConnection();
   336	        FakeLauncher launcher = new FakeLauncher(client);
   337	        List<String> events = new java.util.ArrayList<>();
   338	
   339	        AdbMdnsDiscovery mdns = mdnsWithEndpoints(
   340	                Collections.singletonList(
   341	                        new AdbMdnsDiscovery.Endpoint("192.168.1.30", 45678)),
   342	                () -> events.add("mdns"));
   343	
   344	        NetworkTransportSelector selector = createSelector(
   345	                true, true, (host, port, timeout, signal) -> true, mdns);
   346	
   347	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   348	                client, selector,
   349	                (candidate, signal) -> {
   350	                    if (candidate.getTransport()
   351	                            == NetworkTransportSelector.Transport.TCP_CLASSIC) {
   352	                        events.add("tcp-auth");
   353	                        throw new AdbOperationException(
   354	                                "ADB_AUTH_FAILED", "TCP authentication rejected", true);
   355	                    }
   356	
   357	                    events.add("wireless-auth");
   358	                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
   359	                            candidate.getTransport());
   360	                    assertEquals("192.168.1.30", candidate.getHost());
   361	                    assertEquals(45678, candidate.getPort());
   362	                    return connection;
   363	                },
   364	                launcher, "127.0.0.1",
   365	                signal -> events.add("prepare"));
   366	
   367	        StartResult result = operation.execute(new CancellationSignal());
   368	
   369	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   370	        assertEquals(4, events.size());
   371	        assertEquals("tcp-auth", events.get(0));
   372	        assertEquals("prepare", events.get(1));
   373	        assertEquals("mdns", events.get(2));
   374	        assertEquals("wireless-auth", events.get(3));
   375	        assertEquals(1, launcher.launchCount);
   376	        assertEquals(1, connection.closeCount);
   377	    }
   378	
   379	    @Test
   380	    public void unavailableLocalNetworkDoesNotPrepareOrDiscoverWireless() {
   381	        FakeClient client = new FakeClient();
   382	        FakeLauncher launcher = new FakeLauncher(client);
   383	        int[] prepareCount = {0};
   384	        int[] discoveryCount = {0};
   385	
   386	        NetworkTransportSelector selector = createSelector(
   387	                false, false,
   388	                (host, port, timeout, signal) -> {
   389	                    fail("TCP probe must not run when TCP mode is disabled");
   390	                    return false;
   391	                },
   392	                mdnsWithEndpoints(Collections.emptyList(),
   393	                        () -> discoveryCount[0]++));
   394	
   395	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   396	                client, selector,
   397	                (candidate, signal) -> {
   398	                    fail("No candidate should be authenticated");
   399	                    return new FakeConnection();
   400	                },
   401	                launcher, "127.0.0.1",
   402	                signal -> prepareCount[0]++);
   403	
   404	        StartResult result = operation.execute(new CancellationSignal());
   405	
   406	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
   407	        assertEquals("NO_ADB_ENDPOINT", result.getError().getCode());
   408	        assertEquals(0, prepareCount[0]);
   409	        assertEquals(0, discoveryCount[0]);
   410	        assertEquals(0, launcher.launchCount);
   411	    }
   412	
   413	    @Test
   414	    public void wirelessFallbackRunsWhenTcpHasNoCandidate() {
   415	        FakeClient client = new FakeClient();
   416	        FakeConnection connection = new FakeConnection();
   417	        FakeLauncher launcher = new FakeLauncher(client);
   418	        int[] prepareCount = {0};
   419	        int[] authenticationCount = {0};
   420	
   421	        NetworkTransportSelector selector = createSelector(
   422	                false, true,
   423	                (host, port, timeout, signal) -> false,
   424	                mdnsWithEndpoints(
   425	                        Collections.singletonList(
   426	                                new AdbMdnsDiscovery.Endpoint("192.168.1.40", 45679)),
   427	                        () -> { }));
   428	
   429	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   430	                client, selector,
   431	                (candidate, signal) -> {
   432	                    authenticationCount[0]++;
   433	                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
   434	                            candidate.getTransport());
   435	                    return connection;
   436	                },
   437	                launcher, "127.0.0.1",
   438	                signal -> prepareCount[0]++);
   439	
   440	        StartResult result = operation.execute(new CancellationSignal());
   441	
   442	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   443	        assertEquals(1, prepareCount[0]);
   444	        assertEquals(1, authenticationCount[0]);
   445	        assertEquals(1, launcher.launchCount);
   446	        assertEquals(1, connection.closeCount);
   447	    }
   448	
   449	    @Test
   450	    public void wirelessDiscoveryContinuesWhenPreparationFails() {
   451	        FakeClient client = new FakeClient();
   452	        FakeConnection connection = new FakeConnection();
   453	        FakeLauncher launcher = new FakeLauncher(client);
   454	        int[] discoveryCount = {0};
   455	
   456	        NetworkTransportSelector selector = createSelector(
   457	                false, true,
   458	                (host, port, timeout, signal) -> false,
   459	                mdnsWithEndpoints(
   460	                        Collections.singletonList(
   461	                                new AdbMdnsDiscovery.Endpoint("192.168.1.50", 45680)),
   462	                        () -> discoveryCount[0]++));
   463	
   464	        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
   465	                client, selector,
   466	                (candidate, signal) -> {
   467	                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
   468	                            candidate.getTransport());
   469	                    return connection;
   470	                },
   471	                launcher, "127.0.0.1",
   472	                signal -> {
   473	                    throw new AdbOperationException(
   474	                            "ADB_WIFI_ENABLE_FAILED", "Could not enable Wireless", true);
   475	                });
   476	
   477	        StartResult result = operation.execute(new CancellationSignal());
   478	
   479	        assertEquals(StartResult.Status.STARTED, result.getStatus());
   480	        assertEquals(1, discoveryCount[0]);
   481	        assertEquals(1, launcher.launchCount);
   482	        assertEquals(1, connection.closeCount);
   483	    }
   484	
   485	    private static NetworkTransportSelector createSelector(
   486	            boolean tcpEnabled,
   487	            boolean wirelessAvailable,
   488	            TcpEndpointProbe probe,
   489	            AdbMdnsDiscovery mdns) {
   490	
   491	        NetworkPreferences preferences = new NetworkPreferences() {
   492	            @Override public boolean isTcpModeEnabled() { return tcpEnabled; }
   493	            @Override public void setTcpModeEnabled(boolean enabled) { }
   494	            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
   495	            @Override public void setLastAuthenticatedTcpPort(int port) { }
   496	            @Override public void clearLastAuthenticatedTcpPort() { }
   497	        };
   498	
   499	        NetworkAvailability availability = new NetworkAvailability() {
   500	            @Override public boolean isNetworkAvailable() {
   501	                return wirelessAvailable;
   502	            }
   503	            @Override public boolean isWifiConnected() {
   504	                return wirelessAvailable;
   505	            }
   506	            @Override public boolean isMulticastDiscoveryAvailable() {
   507	                return wirelessAvailable;
   508	            }
   509	        };
   510	
   511	        return new NetworkTransportSelector(preferences, availability, probe, mdns);
   512	    }
   513	
   514	    private static AdbMdnsDiscovery mdnsWithEndpoints(
   515	            List<AdbMdnsDiscovery.Endpoint> endpoints,
   516	            Runnable onConnectionDiscovery) {
   517	        return new AdbMdnsDiscovery() {
   518	            @Override
   519	            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
   520	                return Collections.emptyList();
   521	            }
   522	
   523	            @Override
   524	            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
   525	                onConnectionDiscovery.run();
   526	                return endpoints;
   527	            }
   528	        };
   529	    }
   530	
   531	    private static NetworkShizukuStartOperation createOperation(
   532	            FakeClient client,
   533	            AdbTransportAuthenticator authenticator,
   534	            AdbServerLauncher launcher) {
   535	
   536	        NetworkPreferences preferences = new NetworkPreferences() {
   537	            @Override public boolean isTcpModeEnabled() { return true; }
   538	            @Override public void setTcpModeEnabled(boolean enabled) { }
   539	            @Override public int getLastAuthenticatedTcpPort() { return 37123; }
   540	            @Override public void setLastAuthenticatedTcpPort(int port) { }
   541	            @Override public void clearLastAuthenticatedTcpPort() { }
   542	        };
   543	
   544	        NetworkAvailability availability = new NetworkAvailability() {
   545	            @Override public boolean isNetworkAvailable() { return true; }
   546	            @Override public boolean isWifiConnected() { return true; }
   547	            @Override public boolean isMulticastDiscoveryAvailable() { return false; }
   548	        };
   549	
   550	        TcpEndpointProbe probe = (host, port, timeout, signal) -> true;
   551	
   552	        AdbMdnsDiscovery mdns = new AdbMdnsDiscovery() {
   553	            @Override
   554	            public List<Endpoint> discoverPairingEndpoints(CancellationSignal signal) {
   555	                return Collections.emptyList();
   556	            }
   557	
   558	            @Override
   559	            public List<Endpoint> discoverConnectionEndpoints(CancellationSignal signal) {
   560	                return Collections.emptyList();
   561	            }
   562	        };
   563	
   564	        NetworkTransportSelector selector = new NetworkTransportSelector(
   565	                preferences, availability, probe, mdns);
   566	
   567	        return new NetworkShizukuStartOperation(
   568	                client, selector, authenticator, launcher, "127.0.0.1");
   569	    }
   570	
   571	    private static final class FakeClient implements ShizukuClient {
   572	        boolean started;
   573	        boolean binderAlive;
   574	        private ShizukuClient.Listener listener;
   575	
   576	        @Override public void start() { started = true; }
   577	        @Override public ShizukuState getState() {
   578	            return binderAlive ? ShizukuState.BINDER_ALIVE : ShizukuState.UNAVAILABLE;
   579	        }
   580	        @Override public boolean isBinderAlive() { return binderAlive; }
   581	        @Override public int checkSelfPermission() { return PackageManager.PERMISSION_DENIED; }
   582	        @Override public int getUid() { return -1; }
   583	        @Override public int getVersion() { return -1; }
   584	        @Override public void requestPermission(int requestCode) { }
   585	        @Override public boolean shouldShowRequestPermissionRationale() { return false; }
   586	
   587	        @Override
   588	        public void addListener(Listener listener) {
   589	            this.listener = listener;
   590	        }
   591	
   592	        @Override
   593	        public boolean removeListener(Listener listener) {
   594	            if (this.listener == listener) {
   595	                this.listener = null;
   596	                return true;
   597	            }
   598	            return false;
   599	        }
   600	
   601	        int listenerCount() {
   602	            return listener == null ? 0 : 1;
   603	        }
   604	
   605	        @Override public void close() { }
   606	    }
   607	
   608	    private static final class FakeConnection implements AuthenticatedAdbConnection {
   609	        int closeCount;
   610	
   611	        @Override public InputStream getInputStream() {
   612	            return new ByteArrayInputStream(new byte[0]);
   613	        }
   614	        @Override public OutputStream getOutputStream() {
   615	            return new ByteArrayOutputStream();
   616	        }
   617	        @Override public int getMaxData() { return 4096; }
   618	        @Override public void close() { closeCount++; }
   619	    }
   620	
   621	    private static final class FakeLauncher implements AdbServerLauncher {
   622	        final FakeClient client;
   623	        int launchCount;
   624	        String lastEvent;
   625	
   626	        FakeLauncher(FakeClient client) {
   627	            this.client = client;
   628	        }
   629	
   630	        @Override
   631	        public void launch(
   632	                AuthenticatedAdbConnection connection,
   633	                CancellationSignal signal) {
   634	            launchCount++;
   635	            lastEvent = "launch";
   636	            client.binderAlive = true;
   637	        }
   638	    }
   639	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java ==========
     1	package dev.dspaula.ext.runtime.start;
     2	
     3	import android.os.CancellationSignal;
     4	
     5	import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
     6	
     7	import org.junit.Test;
     8	import org.junit.runner.RunWith;
     9	import org.robolectric.RobolectricTestRunner;
    10	import org.robolectric.annotation.Config;
    11	
    12	import static org.junit.Assert.*;
    13	
    14	@RunWith(RobolectricTestRunner.class)
    15	@Config(sdk = 35)
    16	public class AndroidWirelessDebuggingPreparerTest {
    17	
    18	    @Test
    19	    public void alreadyEnabledDoesNotRequireSecureSettingsPermission() throws Exception {
    20	        FakeSettings settings = new FakeSettings();
    21	        settings.value = 1;
    22	        settings.permission = false;
    23	
    24	        new AndroidWirelessDebuggingPreparer(settings)
    25	                .prepare(new CancellationSignal());
    26	
    27	        assertEquals(0, settings.writeCount);
    28	    }
    29	
    30	    @Test
    31	    public void disabledSettingWithoutPermissionReturnsSpecificFailure() {
    32	        FakeSettings settings = new FakeSettings();
    33	        settings.value = 0;
    34	        settings.permission = false;
    35	
    36	        AdbOperationException error = assertThrows(
    37	                AdbOperationException.class,
    38	                () -> new AndroidWirelessDebuggingPreparer(settings)
    39	                        .prepare(new CancellationSignal()));
    40	
    41	        assertEquals("WRITE_SECURE_SETTINGS_REQUIRED", error.getCode());
    42	        assertEquals(0, settings.writeCount);
    43	    }
    44	
    45	    @Test
    46	    public void writesAndVerifiesWirelessDebuggingWhenPermissionExists() throws Exception {
    47	        FakeSettings settings = new FakeSettings();
    48	        settings.value = 0;
    49	        settings.permission = true;
    50	
    51	        new AndroidWirelessDebuggingPreparer(settings)
    52	                .prepare(new CancellationSignal());
    53	
    54	        assertEquals(1, settings.writeCount);
    55	        assertEquals(1, settings.value);
    56	    }
    57	
    58	    @Test
    59	    public void reportsWhenAndroidDoesNotKeepTheSettingEnabled() {
    60	        FakeSettings settings = new FakeSettings();
    61	        settings.value = 0;
    62	        settings.permission = true;
    63	        settings.writeResult = true;
    64	        settings.changeValueOnWrite = false;
    65	
    66	        AdbOperationException error = assertThrows(
    67	                AdbOperationException.class,
    68	                () -> new AndroidWirelessDebuggingPreparer(settings)
    69	                        .prepare(new CancellationSignal()));
    70	
    71	        assertEquals("ADB_WIFI_ENABLE_REJECTED", error.getCode());
    72	    }
    73	
    74	    private static final class FakeSettings
    75	            implements AndroidWirelessDebuggingPreparer.SettingsAccess {
    76	
    77	        int value;
    78	        int writeCount;
    79	        boolean permission;
    80	        boolean writeResult = true;
    81	        boolean changeValueOnWrite = true;
    82	
    83	        @Override public int readValue() { return value; }
    84	        @Override public boolean canWrite() { return permission; }
    85	        @Override public boolean readbackReliable() { return true; }
    86	
    87	        @Override
    88	        public boolean writeEnabled() {
    89	            writeCount++;
    90	            if (writeResult && changeValueOnWrite) value = 1;
    91	            return writeResult;
    92	        }
    93	    }
    94	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	import static org.junit.Assert.assertArrayEquals;
     4	import static org.junit.Assert.assertEquals;
     5	import static org.junit.Assert.assertNotNull;
     6	import static org.junit.Assert.assertTrue;
     7	
     8	import android.os.CancellationSignal;
     9	
    10	import dev.dspaula.ext.features.network.NetworkTransportSelector;
    11	import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
    12	import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder;
    13	import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
    14	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
    15	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
    16	import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;
    17	
    18	import java.net.ServerSocket;
    19	import java.net.Socket;
    20	import java.lang.reflect.Constructor;
    21	import java.security.KeyPair;
    22	import java.security.KeyPairGenerator;
    23	import java.security.Signature;
    24	import java.security.interfaces.RSAPublicKey;
    25	import java.security.spec.RSAKeyGenParameterSpec;
    26	
    27	import org.junit.Test;
    28	import org.junit.runner.RunWith;
    29	import org.robolectric.RobolectricTestRunner;
    30	import org.robolectric.annotation.Config;
    31	
    32	@RunWith(RobolectricTestRunner.class)
    33	@Config(sdk = 35)
    34	public class SocketAdbTransportAuthenticatorTest {
    35	
    36	    @Test
    37	    public void authenticatesWhenRsaSignatureIsAccepted() throws Exception {
    38	        TestIdentity identity = newIdentity();
    39	        byte[] token = "adb-token-signature-path".getBytes("UTF-8");
    40	
    41	        try (ServerSocket server = new ServerSocket(0)) {
    42	            Thread peer = new Thread(() -> {
    43	                try (Socket socket = server.accept()) {
    44	                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
    45	                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
    46	
    47	                    AdbMessage hello = reader.read();
    48	                    assertEquals(AdbProtocol.A_CNXN, hello.getCommand());
    49	                    assertEquals(AdbProtocol.A_VERSION, hello.getArg0());
    50	
    51	                    writer.write(new AdbMessage(
    52	                            AdbProtocol.A_AUTH,
    53	                            AdbProtocol.ADB_AUTH_TOKEN,
    54	                            0,
    55	                            token));
    56	
    57	                    AdbMessage auth = reader.read();
    58	                    assertEquals(AdbProtocol.A_AUTH, auth.getCommand());
    59	                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, auth.getArg0());
    60	
    61	                    Signature verifier = Signature.getInstance("SHA1withRSA");
    62	                    verifier.initVerify(identity.getPublicKey());
    63	                    verifier.update(token);
    64	                    assertTrue(verifier.verify(auth.getData()));
    65	
    66	                    writer.write(connectionMessage());
    67	                } catch (Exception exception) {
    68	                    throw new AssertionError(exception);
    69	                }
    70	            });
    71	            peer.start();
    72	
    73	            AuthenticatedAdbConnection connection = authenticator(identity)
    74	                    .authenticate(candidate(server.getLocalPort()),
    75	                            new CancellationSignal());
    76	
    77	            assertNotNull(connection);
    78	            assertEquals(AdbProtocol.A_MAXDATA, connection.getMaxData());
    79	            assertNotNull(connection.getInputStream());
    80	            assertNotNull(connection.getOutputStream());
    81	            connection.close();
    82	            peer.join(5_000);
    83	            assertTrue(!peer.isAlive());
    84	        }
    85	    }
    86	
    87	    @Test
    88	    public void sendsPublicKeyAfterSignatureIsNotAccepted() throws Exception {
    89	        TestIdentity identity = newIdentity();
    90	        byte[] token = "adb-token-public-key-path".getBytes("UTF-8");
    91	        byte[] expectedPublicKey = identity.publicKeyForAuthentication();
    92	
    93	        try (ServerSocket server = new ServerSocket(0)) {
    94	            Thread peer = new Thread(() -> {
    95	                try (Socket socket = server.accept()) {
    96	                    AdbPacketReader reader = new AdbPacketReader(socket.getInputStream());
    97	                    AdbPacketWriter writer = new AdbPacketWriter(socket.getOutputStream());
    98	
    99	                    assertEquals(AdbProtocol.A_CNXN, reader.read().getCommand());
   100	                    writer.write(new AdbMessage(
   101	                            AdbProtocol.A_AUTH,
   102	                            AdbProtocol.ADB_AUTH_TOKEN,
   103	                            0,
   104	                            token));
   105	
   106	                    AdbMessage signature = reader.read();
   107	                    assertEquals(AdbProtocol.ADB_AUTH_SIGNATURE, signature.getArg0());
   108	
   109	                    writer.write(new AdbMessage(
   110	                            AdbProtocol.A_AUTH,
   111	                            AdbProtocol.ADB_AUTH_TOKEN,
   112	                            0,
   113	                            token));
   114	
   115	                    AdbMessage publicKey = reader.read();
   116	                    assertEquals(AdbProtocol.A_AUTH, publicKey.getCommand());
   117	                    assertEquals(AdbProtocol.ADB_AUTH_RSAPUBLICKEY, publicKey.getArg0());
   118	                    assertArrayEquals(expectedPublicKey, publicKey.getData());
   119	
   120	                    writer.write(connectionMessage());
   121	                } catch (Exception exception) {
   122	                    throw new AssertionError(exception);
   123	                }
   124	            });
   125	            peer.start();
   126	
   127	            AuthenticatedAdbConnection connection = authenticator(identity)
   128	                    .authenticate(candidate(server.getLocalPort()),
   129	                            new CancellationSignal());
   130	
   131	            assertNotNull(connection);
   132	            connection.close();
   133	            peer.join(5_000);
   134	            assertTrue(!peer.isAlive());
   135	        }
   136	    }
   137	
   138	    private static AdbMessage connectionMessage() {
   139	        return new AdbMessage(
   140	                AdbProtocol.A_CNXN,
   141	                AdbProtocol.A_VERSION,
   142	                AdbProtocol.A_MAXDATA,
   143	                "device::");
   144	    }
   145	
   146	    private static SocketAdbTransportAuthenticator authenticator(
   147	            SharedAdbIdentity identity) {
   148	        return new SocketAdbTransportAuthenticator(identity, 2_000, 5_000);
   149	    }
   150	
   151	    private static NetworkTransportSelector.Candidate candidate(int port)
   152	            throws Exception {
   153	        Constructor<NetworkTransportSelector.Candidate> constructor =
   154	                NetworkTransportSelector.Candidate.class.getDeclaredConstructor(
   155	                        NetworkTransportSelector.Transport.class,
   156	                        String.class,
   157	                        int.class);
   158	        constructor.setAccessible(true);
   159	        return constructor.newInstance(
   160	                NetworkTransportSelector.Transport.TCP_CLASSIC,
   161	                "127.0.0.1",
   162	                port);
   163	    }
   164	
   165	    private static TestIdentity newIdentity() throws Exception {
   166	        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
   167	        generator.initialize(new RSAKeyGenParameterSpec(
   168	                2048,
   169	                RSAKeyGenParameterSpec.F4));
   170	        return new TestIdentity(generator.generateKeyPair());
   171	    }
   172	
   173	    private static final class TestIdentity implements SharedAdbIdentity {
   174	        private final KeyPair keyPair;
   175	
   176	        private TestIdentity(KeyPair keyPair) {
   177	            this.keyPair = keyPair;
   178	        }
   179	
   180	        @Override
   181	        public byte[] signToken(byte[] token) throws java.security.GeneralSecurityException {
   182	            Signature signer = Signature.getInstance("SHA1withRSA");
   183	            signer.initSign(keyPair.getPrivate());
   184	            signer.update(token);
   185	            return signer.sign();
   186	        }
   187	
   188	        @Override
   189	        public byte[] publicKeyForAuthentication() {
   190	            return AdbPublicKeyEncoder.encode(
   191	                    (RSAPublicKey) keyPair.getPublic(),
   192	                    "runtime-test");
   193	        }
   194	
   195	        private RSAPublicKey getPublicKey() {
   196	            return (RSAPublicKey) keyPair.getPublic();
   197	        }
   198	    }
   199	}


========== FILE: manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.util.Base64
     4	import org.junit.Assert.*
     5	import org.junit.Test
     6	import org.junit.runner.RunWith
     7	import androidx.test.ext.junit.runners.AndroidJUnit4
     8	import java.math.BigInteger
     9	import java.security.GeneralSecurityException
    10	import java.security.KeyFactory
    11	import javax.crypto.Cipher
    12	import java.security.interfaces.RSAPublicKey
    13	import java.security.spec.RSAPublicKeySpec
    14	
    15	@RunWith(AndroidJUnit4::class)
    16	class AdbKeyTest {
    17	
    18	    @Test
    19	    fun identitySurvivesReconstructionAndSignsTokens() {
    20	        val store = MemoryAdbKeyStore().apply {
    21	            putString(MODE_KEY, MODE_SOFTWARE)
    22	        }
    23	
    24	        val first = AdbKey(store, "device@test")
    25	        val publicKeyBefore = first.publicKeyForAuthentication()
    26	        val challenge = "adb-auth-token-test".toByteArray(Charsets.UTF_8)
    27	        val token = java.security.MessageDigest.getInstance("SHA-1").digest(challenge)
    28	        val signature = first.signToken(token)
    29	
    30	        assertNotNull(store.get())
    31	        assertNotNull(store.getString(SOFTWARE_KEY))
    32	        assertEquals(MODE_SOFTWARE, store.getString(MODE_KEY))
    33	
    34	        val restored = AdbKey(store, "device@test")
    35	        assertArrayEquals(publicKeyBefore, restored.publicKeyForAuthentication())
    36	
    37	        val verifier = java.security.Signature.getInstance("SHA1withRSA")
    38	        verifier.initVerify(decodeAdbPublicKey(publicKeyBefore))
    39	        verifier.update(challenge)
    40	        assertTrue(verifier.verify(signature))
    41	    }
    42	
    43	    @Test
    44	    fun modifiedCiphertextIsRejectedWithoutReplacingIdentity() {
    45	        val store = MemoryAdbKeyStore().apply {
    46	            putString(MODE_KEY, MODE_SOFTWARE)
    47	        }
    48	        AdbKey(store, "device@test")
    49	
    50	        val original = requireNotNull(store.get())
    51	        assertTrue(original.size > 28)
    52	
    53	        val corrupted = original.copyOf().also {
    54	            it[it.lastIndex] = (it.last().toInt() xor 1).toByte()
    55	        }
    56	        store.put(corrupted)
    57	
    58	        assertThrows(GeneralSecurityException::class.java) {
    59	            AdbKey(store, "device@test")
    60	        }
    61	        assertArrayEquals(corrupted, store.get())
    62	    }
    63	
    64	    @Test
    65	    fun missingSoftwareEncryptionKeyDoesNotReplaceStoredIdentity() {
    66	        val store = MemoryAdbKeyStore().apply {
    67	            putString(MODE_KEY, MODE_SOFTWARE)
    68	            put(byteArrayOf(1, 2, 3, 4))
    69	        }
    70	        val before = store.get()
    71	
    72	        assertThrows(GeneralSecurityException::class.java) {
    73	            AdbKey(store, "device@test")
    74	        }
    75	        assertArrayEquals(before, store.get())
    76	    }
    77	
    78	    private fun decodeAdbPublicKey(encoded: ByteArray): RSAPublicKey {
    79	        val base64 = encoded.toString(Charsets.US_ASCII).substringBefore(' ')
    80	        val binary = Base64.decode(base64, Base64.NO_WRAP)
    81	        require(binary.size == 524)
    82	
    83	        fun littleEndianInteger(offset: Int, size: Int): BigInteger =
    84	            BigInteger(1, binary.copyOfRange(offset, offset + size).reversedArray())
    85	
    86	        val modulus = littleEndianInteger(8, 256)
    87	        val exponent = BigInteger.valueOf(readLittleEndianInt(binary, 520).toLong())
    88	
    89	        return KeyFactory.getInstance("RSA").generatePublic(
    90	            RSAPublicKeySpec(modulus, exponent)
    91	        ) as RSAPublicKey
    92	    }
    93	
    94	    private fun readLittleEndianInt(bytes: ByteArray, offset: Int): Int =
    95	        (bytes[offset].toInt() and 0xff) or
    96	            ((bytes[offset + 1].toInt() and 0xff) shl 8) or
    97	            ((bytes[offset + 2].toInt() and 0xff) shl 16) or
    98	            ((bytes[offset + 3].toInt() and 0xff) shl 24)
    99	
   100	    private class MemoryAdbKeyStore : AdbKeyStore {
   101	        private var ciphertext: ByteArray? = null
   102	        private val strings = mutableMapOf<String, String>()
   103	
   104	        override fun put(bytes: ByteArray) {
   105	            ciphertext = bytes.copyOf()
   106	        }
   107	
   108	        override fun get(): ByteArray? = ciphertext?.copyOf()
   109	
   110	        override fun getString(key: String): String? = strings[key]
   111	
   112	        override fun putString(key: String, value: String) {
   113	            strings[key] = value
   114	        }
   115	    }
   116	
   117	    private companion object {
   118	        const val MODE_KEY = "adbkey_encryption_mode"
   119	        const val SOFTWARE_KEY = "adbkey_software_key"
   120	        const val MODE_SOFTWARE = "software"
   121	    }
   122	}


========== FILE: manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java ==========
     1	package moe.shizuku.manager;
     2	
     3	import android.content.Context;
     4	
     5	import androidx.test.ext.junit.runners.AndroidJUnit4;
     6	import androidx.test.platform.app.InstrumentationRegistry;
     7	import androidx.work.Configuration;
     8	import androidx.work.WorkManager;
     9	
    10	import dev.dspaula.ext.app.ExtAppComposition;
    11	import dev.dspaula.ext.runtime.ShizukuRuntime;
    12	import dev.dspaula.ext.features.autostart.AutostartController;
    13	
    14	import org.junit.Test;
    15	import org.junit.runner.RunWith;
    16	
    17	import static org.junit.Assert.assertNotNull;
    18	import static org.junit.Assert.assertSame;
    19	import static org.junit.Assert.assertTrue;
    20	
    21	@RunWith(AndroidJUnit4.class)
    22	public class ExtAppInitializationTest {
    23	
    24	    @Test
    25	    public void applicationInitializesSharedRuntimeAndWorkManager() {
    26	        Context context = InstrumentationRegistry
    27	                .getInstrumentation()
    28	                .getTargetContext();
    29	
    30	        Context applicationContext = context.getApplicationContext();
    31	
    32	        assertTrue(
    33	                "The target application must be ShizukuApplication",
    34	                applicationContext instanceof ShizukuApplication
    35	        );
    36	
    37	        ShizukuApplication application =
    38	                (ShizukuApplication) applicationContext;
    39	
    40	        ExtAppComposition composition =
    41	                ExtAppComposition.getInstance(application);
    42	
    43	        ShizukuRuntime runtime = composition.getRuntime();
    44	        AutostartController controller =
    45	                composition.getAutostartController();
    46	
    47	        assertNotNull(runtime);
    48	        assertNotNull(controller);
    49	        assertSame(runtime, composition.getRuntime());
    50	        assertSame(controller, composition.getAutostartController());
    51	
    52	        Configuration configuration =
    53	                application.getWorkManagerConfiguration();
    54	
    55	        assertNotNull(configuration);
    56	        assertNotNull(configuration.getWorkerFactory());
    57	        assertNotNull(WorkManager.getInstance(application));
    58	    }
    59	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.java ==========
     1	package dev.dspaula.ext.runtime.start.adb.protocol;
     2	
     3	import static org.junit.Assert.assertArrayEquals;
     4	import static org.junit.Assert.assertEquals;
     5	import static org.junit.Assert.assertNull;
     6	import static org.junit.Assert.assertThrows;
     7	import static org.junit.Assert.assertTrue;
     8	
     9	import java.io.ByteArrayInputStream;
    10	import java.io.ByteArrayOutputStream;
    11	import java.io.EOFException;
    12	import java.io.IOException;
    13	import java.io.InputStream;
    14	import java.util.Arrays;
    15	
    16	import org.junit.Test;
    17	
    18	public class AdbPacketStreamTest {
    19	
    20	    @Test
    21	    public void writerAndReaderRoundTrip() throws Exception {
    22	        AdbMessage expected = new AdbMessage(
    23	                AdbProtocol.A_WRTE, 7, 9, new byte[] {1, 2, 3, 4});
    24	        ByteArrayOutputStream output = new ByteArrayOutputStream();
    25	
    26	        new AdbPacketWriter(output).write(expected);
    27	
    28	        AdbMessage actual = new AdbPacketReader(
    29	                new ByteArrayInputStream(output.toByteArray())).read();
    30	
    31	        assertEquals(expected, actual);
    32	    }
    33	
    34	    @Test
    35	    public void readerReturnsNullOnCleanEof() throws Exception {
    36	        AdbPacketReader reader = new AdbPacketReader(
    37	                new ByteArrayInputStream(new byte[0]));
    38	
    39	        assertNull(reader.read());
    40	    }
    41	
    42	    @Test
    43	    public void readerRejectsTruncatedHeader() {
    44	        byte[] packet = new byte[AdbMessage.HEADER_LENGTH - 1];
    45	
    46	        assertThrows(
    47	                EOFException.class,
    48	                () -> new AdbPacketReader(new ByteArrayInputStream(packet)).read());
    49	    }
    50	
    51	    @Test
    52	    public void readerRejectsTruncatedPayload() throws Exception {
    53	        AdbMessage message = new AdbMessage(
    54	                AdbProtocol.A_WRTE, 1, 2, new byte[] {10, 20, 30});
    55	        byte[] complete = message.toByteArray();
    56	        byte[] truncated = Arrays.copyOf(complete, complete.length - 1);
    57	
    58	        assertThrows(
    59	                EOFException.class,
    60	                () -> new AdbPacketReader(
    61	                        new ByteArrayInputStream(truncated)).read());
    62	    }
    63	
    64	    @Test
    65	    public void readerSupportsFragmentedInput() throws Exception {
    66	        AdbMessage expected = new AdbMessage(
    67	                AdbProtocol.A_CNXN, 1, 2, "host::features=shell_v2");
    68	        byte[] packet = expected.toByteArray();
    69	
    70	        InputStream fragmented = new ByteArrayInputStream(packet) {
    71	            @Override
    72	            public synchronized int read(byte[] bytes, int offset, int length) {
    73	                return super.read(bytes, offset, Math.min(length, 3));
    74	            }
    75	        };
    76	
    77	        assertEquals(expected, new AdbPacketReader(fragmented).read());
    78	    }
    79	
    80	    @Test
    81	    public void readerRejectsInvalidMagicBeforeReadingPayload() throws Exception {
    82	        byte[] packet = new AdbMessage(
    83	                AdbProtocol.A_WRTE, 0, 0, new byte[] {1}).toByteArray();
    84	        packet[20] ^= 1;
    85	
    86	        assertThrows(
    87	                IOException.class,
    88	                () -> new AdbPacketReader(
    89	                        new ByteArrayInputStream(packet)).read());
    90	    }
    91	
    92	    @Test
    93	    public void readerRejectsInvalidChecksum() throws Exception {
    94	        byte[] packet = new AdbMessage(
    95	                AdbProtocol.A_WRTE, 0, 0, new byte[] {1, 2}).toByteArray();
    96	        packet[AdbMessage.HEADER_LENGTH] ^= 1;
    97	
    98	        assertThrows(
    99	                IOException.class,
   100	                () -> new AdbPacketReader(
   101	                        new ByteArrayInputStream(packet)).read());
   102	    }
   103	
   104	    @Test
   105	    public void readerRejectsPayloadAboveMaximum() throws Exception {
   106	        byte[] packet = new AdbMessage(
   107	                AdbProtocol.A_WRTE, 0, 0, new byte[0]).toByteArray();
   108	
   109	        packet[12] = (byte) (AdbProtocol.A_MAXDATA + 1);
   110	        packet[13] = 0;
   111	        packet[14] = 0;
   112	        packet[15] = 0;
   113	
   114	        assertThrows(
   115	                IOException.class,
   116	                () -> new AdbPacketReader(
   117	                        new ByteArrayInputStream(packet)).read());
   118	    }
   119	
   120	    @Test
   121	    public void readerCanReadConsecutivePackets() throws Exception {
   122	        AdbMessage first = new AdbMessage(AdbProtocol.A_OKAY, 1, 2, new byte[0]);
   123	        AdbMessage second = new AdbMessage(
   124	                AdbProtocol.A_WRTE, 3, 4, new byte[] {5, 6});
   125	
   126	        ByteArrayOutputStream output = new ByteArrayOutputStream();
   127	        AdbPacketWriter writer = new AdbPacketWriter(output);
   128	        writer.write(first);
   129	        writer.write(second);
   130	
   131	        AdbPacketReader reader = new AdbPacketReader(
   132	                new ByteArrayInputStream(output.toByteArray()));
   133	
   134	        assertEquals(first, reader.read());
   135	        assertEquals(second, reader.read());
   136	        assertNull(reader.read());
   137	    }
   138	
   139	    @Test
   140	    public void writerProducesExactMessageBytes() throws Exception {
   141	        AdbMessage message = new AdbMessage(
   142	                AdbProtocol.A_AUTH,
   143	                AdbProtocol.ADB_AUTH_TOKEN,
   144	                0,
   145	                new byte[] {11, 12, 13});
   146	        ByteArrayOutputStream output = new ByteArrayOutputStream();
   147	
   148	        new AdbPacketWriter(output).write(message);
   149	
   150	        assertArrayEquals(message.toByteArray(), output.toByteArray());
   151	        assertTrue(output.size() > AdbMessage.HEADER_LENGTH);
   152	    }
   153	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java ==========
     1	package dev.dspaula.ext.runtime.start.adb.protocol;
     2	
     3	import static org.junit.Assert.assertArrayEquals;
     4	import static org.junit.Assert.assertEquals;
     5	import static org.junit.Assert.assertThrows;
     6	
     7	import android.os.CancellationSignal;
     8	import android.os.OperationCanceledException;
     9	
    10	import org.junit.Test;
    11	import org.junit.runner.RunWith;
    12	import org.robolectric.RobolectricTestRunner;
    13	import org.robolectric.annotation.Config;
    14	
    15	import java.io.ByteArrayInputStream;
    16	import java.io.ByteArrayOutputStream;
    17	import java.io.IOException;
    18	import java.util.ArrayList;
    19	import java.util.List;
    20	
    21	@RunWith(RobolectricTestRunner.class)
    22	@Config(sdk = 35)
    23	public class AdbStreamClientTest {
    24	
    25	    private static final int LOCAL_ID = 1;
    26	    private static final int REMOTE_ID = 7;
    27	
    28	    @Test
    29	    public void opensServiceConsumesOutputAndCompletesCloseHandshake() throws Exception {
    30	        byte[] incoming = packets(
    31	                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID, new byte[0]),
    32	                new AdbMessage(AdbProtocol.A_WRTE, REMOTE_ID, LOCAL_ID, new byte[]{1, 2}),
    33	                new AdbMessage(AdbProtocol.A_WRTE, REMOTE_ID, LOCAL_ID, new byte[]{3}),
    34	                new AdbMessage(AdbProtocol.A_CLSE, REMOTE_ID, LOCAL_ID, new byte[0]));
    35	        ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
    36	        List<byte[]> output = new ArrayList<>();
    37	
    38	        client(incoming, outgoing).execute("shell:id",
    39	                new CancellationSignal(), output::add);
    40	
    41	        assertEquals(2, output.size());
    42	        assertArrayEquals(new byte[]{1, 2}, output.get(0));
    43	        assertArrayEquals(new byte[]{3}, output.get(1));
    44	
    45	        List<AdbMessage> sent = decodePackets(outgoing.toByteArray());
    46	        assertEquals(4, sent.size());
    47	        assertEquals(AdbProtocol.A_OPEN, sent.get(0).getCommand());
    48	        assertEquals(LOCAL_ID, sent.get(0).getArg0());
    49	        assertArrayEquals("shell:id\0".getBytes(
    50	                java.nio.charset.StandardCharsets.UTF_8), sent.get(0).getData());
    51	        assertEquals(AdbProtocol.A_OKAY, sent.get(1).getCommand());
    52	        assertEquals(AdbProtocol.A_OKAY, sent.get(2).getCommand());
    53	        assertEquals(AdbProtocol.A_CLSE, sent.get(3).getCommand());
    54	        assertEquals(REMOTE_ID, sent.get(3).getArg1());
    55	    }
    56	
    57	    @Test
    58	    public void rejectsUnexpectedRemoteIdentifiers() throws Exception {
    59	        byte[] incoming = packets(
    60	                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID + 1, new byte[0]));
    61	        AdbStreamClient stream = client(incoming, new ByteArrayOutputStream());
    62	        assertThrows(IOException.class, () -> stream.execute(
    63	                "shell:id", new CancellationSignal(), data -> { }));
    64	    }
    65	
    66	    @Test
    67	    public void rejectsUnexpectedPacketsAfterOpening() throws Exception {
    68	        byte[] incoming = packets(
    69	                new AdbMessage(AdbProtocol.A_OKAY, REMOTE_ID, LOCAL_ID, new byte[0]),
    70	                new AdbMessage(AdbProtocol.A_CNXN, 1, 4096, new byte[0]));
    71	        AdbStreamClient stream = client(incoming, new ByteArrayOutputStream());
    72	        assertThrows(IOException.class, () -> stream.execute(
    73	                "shell:id", new CancellationSignal(), data -> { }));
    74	    }
    75	
    76	    @Test
    77	    public void cancellationPreventsOpeningStream() {
    78	        CancellationSignal cancellation = new CancellationSignal();
    79	        cancellation.cancel();
    80	        ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
    81	        AdbStreamClient stream = client(new byte[0], outgoing);
    82	        assertThrows(OperationCanceledException.class,
    83	                () -> stream.execute("shell:id", cancellation, data -> { }));
    84	        assertEquals(0, outgoing.size());
    85	    }
    86	
    87	    private static AdbStreamClient client(byte[] incoming, ByteArrayOutputStream outgoing) {
    88	        return new AdbStreamClient(
    89	                new AdbPacketReader(new ByteArrayInputStream(incoming)),
    90	                new AdbPacketWriter(outgoing), LOCAL_ID, 4096);
    91	    }
    92	
    93	    private static byte[] packets(AdbMessage... messages) throws IOException {
    94	        ByteArrayOutputStream output = new ByteArrayOutputStream();
    95	        AdbPacketWriter writer = new AdbPacketWriter(output);
    96	        for (AdbMessage message : messages) {
    97	            writer.write(message);
    98	        }
    99	        return output.toByteArray();
   100	    }
   101	
   102	    private static List<AdbMessage> decodePackets(byte[] bytes) throws IOException {
   103	        AdbPacketReader reader = new AdbPacketReader(new ByteArrayInputStream(bytes));
   104	        List<AdbMessage> messages = new ArrayList<>();
   105	        AdbMessage message;
   106	        while ((message = reader.read()) != null) {
   107	            messages.add(message);
   108	        }
   109	        return messages;
   110	    }
   111	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.java ==========
     1	package dev.dspaula.ext.runtime.start.adb.protocol;
     2	
     3	import org.junit.Test;
     4	
     5	import java.nio.ByteBuffer;
     6	import java.nio.ByteOrder;
     7	import java.util.Arrays;
     8	
     9	import static org.junit.Assert.assertArrayEquals;
    10	import static org.junit.Assert.assertEquals;
    11	import static org.junit.Assert.assertFalse;
    12	import static org.junit.Assert.assertNotEquals;
    13	import static org.junit.Assert.assertThrows;
    14	import static org.junit.Assert.assertTrue;
    15	
    16	public class AdbMessageTest {
    17	
    18	    @Test
    19	    public void encodesHeaderUsingLittleEndianOrder() {
    20	        AdbMessage message = new AdbMessage(
    21	                AdbProtocol.A_CNXN, 0x11223344, 0x55667788, new byte[0]);
    22	
    23	        byte[] encoded = message.toByteArray();
    24	        ByteBuffer header = ByteBuffer.wrap(encoded).order(ByteOrder.LITTLE_ENDIAN);
    25	
    26	        assertEquals(AdbProtocol.A_CNXN, header.getInt());
    27	        assertEquals(0x11223344, header.getInt());
    28	        assertEquals(0x55667788, header.getInt());
    29	        assertEquals(0, header.getInt());
    30	        assertEquals(0, header.getInt());
    31	        assertEquals(AdbProtocol.A_CNXN ^ 0xffffffff, header.getInt());
    32	        assertEquals(AdbMessage.HEADER_LENGTH, encoded.length);
    33	    }
    34	
    35	    @Test
    36	    public void roundTripsMessageWithPayload() {
    37	        byte[] payload = new byte[] {0, 1, 127, (byte) 0x80, (byte) 0xff};
    38	        AdbMessage original = new AdbMessage(AdbProtocol.A_AUTH, 1, 2, payload);
    39	
    40	        AdbMessage decoded = AdbMessage.fromByteArray(original.toByteArray());
    41	
    42	        assertEquals(original, decoded);
    43	        assertArrayEquals(payload, decoded.getData());
    44	        assertTrue(decoded.isValid());
    45	    }
    46	
    47	    @Test
    48	    public void checksumUsesUnsignedByteSum() {
    49	        byte[] payload = new byte[] {1, (byte) 0x80, (byte) 0xff};
    50	
    51	        assertEquals(1 + 128 + 255, AdbMessage.checksum(payload));
    52	    }
    53	
    54	    @Test
    55	    public void stringPayloadIsUtf8AndNullTerminated() {
    56	        AdbMessage message = new AdbMessage(AdbProtocol.A_OPEN, 1, 0, "shell:");
    57	
    58	        assertArrayEquals(
    59	                new byte[] {'s', 'h', 'e', 'l', 'l', ':', 0},
    60	                message.getData());
    61	    }
    62	
    63	    @Test
    64	    public void rejectsTruncatedHeader() {
    65	        assertThrows(
    66	                IllegalArgumentException.class,
    67	                () -> AdbMessage.fromByteArray(new byte[AdbMessage.HEADER_LENGTH - 1]));
    68	    }
    69	
    70	    @Test
    71	    public void rejectsNegativePayloadLength() {
    72	        byte[] packet = new byte[AdbMessage.HEADER_LENGTH];
    73	        ByteBuffer.wrap(packet).order(ByteOrder.LITTLE_ENDIAN)
    74	                .putInt(AdbProtocol.A_CNXN)
    75	                .putInt(0)
    76	                .putInt(0)
    77	                .putInt(-1)
    78	                .putInt(0)
    79	                .putInt(AdbProtocol.A_CNXN ^ 0xffffffff);
    80	
    81	        assertThrows(
    82	                IllegalArgumentException.class,
    83	                () -> AdbMessage.fromByteArray(packet));
    84	    }
    85	
    86	    @Test
    87	    public void rejectsPayloadLargerThanProtocolMaximum() {
    88	        byte[] packet = new byte[AdbMessage.HEADER_LENGTH];
    89	        ByteBuffer.wrap(packet).order(ByteOrder.LITTLE_ENDIAN)
    90	                .putInt(AdbProtocol.A_CNXN)
    91	                .putInt(0)
    92	                .putInt(0)
    93	                .putInt(AdbProtocol.A_MAXDATA + 1)
    94	                .putInt(0)
    95	                .putInt(AdbProtocol.A_CNXN ^ 0xffffffff);
    96	
    97	        assertThrows(
    98	                IllegalArgumentException.class,
    99	                () -> AdbMessage.fromByteArray(packet));
   100	    }
   101	
   102	    @Test
   103	    public void rejectsIncorrectMagic() {
   104	        byte[] packet = new AdbMessage(
   105	                AdbProtocol.A_CNXN, 0, 0, new byte[0]).toByteArray();
   106	        packet[20] ^= 1;
   107	
   108	        assertThrows(
   109	                IllegalArgumentException.class,
   110	                () -> AdbMessage.fromByteArray(packet));
   111	    }
   112	
   113	    @Test
   114	    public void rejectsIncorrectPayloadChecksum() {
   115	        byte[] packet = new AdbMessage(
   116	                AdbProtocol.A_WRTE, 1, 2, new byte[] {10, 20}).toByteArray();
   117	        packet[24] ^= 1;
   118	
   119	        assertThrows(
   120	                IllegalArgumentException.class,
   121	                () -> AdbMessage.fromByteArray(packet));
   122	    }
   123	
   124	    @Test
   125	    public void rejectsTrailingBytes() {
   126	        byte[] packet = Arrays.copyOf(
   127	                new AdbMessage(AdbProtocol.A_CNXN, 0, 0, new byte[0]).toByteArray(),
   128	                AdbMessage.HEADER_LENGTH + 1);
   129	
   130	        assertThrows(
   131	                IllegalArgumentException.class,
   132	                () -> AdbMessage.fromByteArray(packet));
   133	    }
   134	
   135	    @Test
   136	    public void constructorDefensivelyCopiesPayload() {
   137	        byte[] payload = new byte[] {1, 2, 3};
   138	        AdbMessage message = new AdbMessage(AdbProtocol.A_WRTE, 0, 0, payload);
   139	
   140	        payload[0] = 99;
   141	        byte[] returned = message.getData();
   142	        returned[1] = 99;
   143	
   144	        assertArrayEquals(new byte[] {1, 2, 3}, message.getData());
   145	        assertTrue(message.isValid());
   146	    }
   147	
   148	    @Test
   149	    public void rejectsPayloadAboveMaximumInConstructor() {
   150	        assertThrows(
   151	                IllegalArgumentException.class,
   152	                () -> new AdbMessage(
   153	                        AdbProtocol.A_WRTE,
   154	                        0,
   155	                        0,
   156	                        new byte[AdbProtocol.A_MAXDATA + 1]));
   157	    }
   158	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java ==========
     1	package dev.dspaula.ext.runtime.start.adb;
     2	
     3	import static org.junit.Assert.assertEquals;
     4	import static org.junit.Assert.assertThrows;
     5	
     6	import android.content.pm.ApplicationInfo;
     7	import android.os.CancellationSignal;
     8	import android.os.OperationCanceledException;
     9	
    10	import org.junit.Test;
    11	import org.junit.runner.RunWith;
    12	import org.robolectric.RobolectricTestRunner;
    13	import org.robolectric.RuntimeEnvironment;
    14	import org.robolectric.annotation.Config;
    15	
    16	import dev.dspaula.ext.runtime.start.adb.protocol.AdbMessage;
    17	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketReader;
    18	import dev.dspaula.ext.runtime.start.adb.protocol.AdbPacketWriter;
    19	import dev.dspaula.ext.runtime.start.adb.protocol.AdbProtocol;
    20	
    21	import java.io.ByteArrayInputStream;
    22	import java.io.ByteArrayOutputStream;
    23	import java.io.IOException;
    24	import java.nio.charset.StandardCharsets;
    25	
    26	@RunWith(RobolectricTestRunner.class)
    27	@Config(sdk = 35)
    28	public class DefaultAdbServerLauncherTest {
    29	
    30	    @Test
    31	    public void buildsExpectedShellService() {
    32	        ApplicationInfo info = new ApplicationInfo();
    33	        info.nativeLibraryDir = "/data/app/lib";
    34	        info.sourceDir = "/data/app/base.apk";
    35	
    36	        assertEquals(
    37	                "shell:'/data/app/lib/libshizuku.so' --apk='/data/app/base.apk'",
    38	                DefaultAdbServerLauncher.buildService(info));
    39	    }
    40	
    41	    @Test
    42	    public void escapesSingleQuotesInPaths() {
    43	        ApplicationInfo info = new ApplicationInfo();
    44	        info.nativeLibraryDir = "/data/app/user's lib";
    45	        info.sourceDir = "/data/app/user's base.apk";
    46	
    47	        assertEquals(
    48	                "shell:'/data/app/user'\\''s lib/libshizuku.so'"
    49	                        + " --apk='/data/app/user'\\''s base.apk'",
    50	                DefaultAdbServerLauncher.buildService(info));
    51	    }
    52	
    53	    @Test
    54	    public void rejectsMissingApplicationPaths() {
    55	        ApplicationInfo info = new ApplicationInfo();
    56	        info.nativeLibraryDir = "/data/app/lib";
    57	
    58	        assertThrows(
    59	                IllegalArgumentException.class,
    60	                () -> DefaultAdbServerLauncher.buildService(info));
    61	    }
    62	
    63	    @Test
    64	    public void launchesThroughAuthenticatedConnectionWithoutClosingIt() throws Exception {
    65	        byte[] incoming = packets(
    66	                new AdbMessage(AdbProtocol.A_OKAY, 7, 1, new byte[0]),
    67	                new AdbMessage(AdbProtocol.A_CLSE, 7, 1, new byte[0]));
    68	
    69	        FakeConnection connection = new FakeConnection(incoming);
    70	        ApplicationInfo applicationInfo =
    71	                RuntimeEnvironment.getApplication().getApplicationInfo();
    72	        applicationInfo.nativeLibraryDir = "/data/local/tmp";
    73	        applicationInfo.sourceDir = "/data/app/base.apk";
    74	
    75	        DefaultAdbServerLauncher launcher =
    76	                new DefaultAdbServerLauncher(RuntimeEnvironment.getApplication());
    77	
    78	        launcher.launch(connection, new CancellationSignal());
    79	
    80	        assertEquals(false, connection.closed);
    81	
    82	        AdbPacketReader reader = new AdbPacketReader(
    83	                new ByteArrayInputStream(connection.outgoing.toByteArray()));
    84	        AdbMessage open = reader.read();
    85	        AdbMessage close = reader.read();
    86	
    87	        assertEquals(AdbProtocol.A_OPEN, open.getCommand());
    88	        assertEquals(
    89	                "shell:" + quote("/data/local/tmp/libshizuku.so")
    90	                        + " --apk=" + quote("/data/app/base.apk"),
    91	                new String(open.getData(), 0, open.getData().length - 1,
    92	                        StandardCharsets.UTF_8));
    93	        assertEquals(AdbProtocol.A_CLSE, close.getCommand());
    94	    }
    95	
    96	    @Test
    97	    public void cancellationDoesNotOpenStream() {
    98	        FakeConnection connection = new FakeConnection(new byte[0]);
    99	        CancellationSignal cancellation = new CancellationSignal();
   100	        cancellation.cancel();
   101	
   102	        DefaultAdbServerLauncher launcher =
   103	                new DefaultAdbServerLauncher(RuntimeEnvironment.getApplication());
   104	
   105	        assertThrows(
   106	                OperationCanceledException.class,
   107	                () -> launcher.launch(connection, cancellation));
   108	        assertEquals(0, connection.outgoing.size());
   109	        assertEquals(false, connection.closed);
   110	    }
   111	
   112	    private static String quote(String value) {
   113	        return "'" + value.replace("'", "'\\''") + "'";
   114	    }
   115	
   116	    private static byte[] packets(AdbMessage... messages) throws IOException {
   117	        ByteArrayOutputStream output = new ByteArrayOutputStream();
   118	        AdbPacketWriter writer = new AdbPacketWriter(output);
   119	        for (AdbMessage message : messages) {
   120	            writer.write(message);
   121	        }
   122	        return output.toByteArray();
   123	    }
   124	
   125	    private static final class FakeConnection implements AuthenticatedAdbConnection {
   126	        final ByteArrayOutputStream outgoing = new ByteArrayOutputStream();
   127	        final ByteArrayInputStream incoming;
   128	        boolean closed;
   129	
   130	        FakeConnection(byte[] input) {
   131	            incoming = new ByteArrayInputStream(input);
   132	        }
   133	
   134	        @Override
   135	        public ByteArrayInputStream getInputStream() {
   136	            return incoming;
   137	        }
   138	
   139	        @Override
   140	        public ByteArrayOutputStream getOutputStream() {
   141	            return outgoing;
   142	        }
   143	
   144	        @Override
   145	        public int getMaxData() {
   146	            return AdbProtocol.A_MAXDATA;
   147	        }
   148	
   149	        @Override
   150	        public void close() {
   151	            closed = true;
   152	        }
   153	    }
   154	}


========== FILE: ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.java ==========
     1	package dev.dspaula.ext.runtime.start.adb.identity;
     2	
     3	import static org.junit.Assert.assertEquals;
     4	import static org.junit.Assert.assertArrayEquals;
     5	import static org.junit.Assert.assertTrue;
     6	
     7	import java.util.Base64;
     8	
     9	import java.math.BigInteger;
    10	import java.nio.ByteBuffer;
    11	import java.nio.ByteOrder;
    12	import java.nio.charset.StandardCharsets;
    13	import java.security.KeyPair;
    14	import java.security.KeyPairGenerator;
    15	import java.security.interfaces.RSAPublicKey;
    16	import java.security.spec.RSAKeyGenParameterSpec;
    17	
    18	import org.junit.Test;
    19	
    20	public class AdbPublicKeyEncoderTest {
    21	
    22	    @Test
    23	    public void encodesAndroidAdbPublicKeyStructure() throws Exception {
    24	        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
    25	        generator.initialize(new RSAKeyGenParameterSpec(
    26	                2048,
    27	                RSAKeyGenParameterSpec.F4));
    28	        RSAPublicKey publicKey = (RSAPublicKey) generator.generateKeyPair().getPublic();
    29	
    30	        byte[] encoded = AdbPublicKeyEncoder.encode(publicKey, "device@test");
    31	        String value = new String(encoded, StandardCharsets.UTF_8);
    32	        int separator = value.indexOf(' ');
    33	
    34	        assertTrue(separator > 0);
    35	        assertTrue(value.endsWith("device@test\0"));
    36	
    37	        byte[] raw = Base64.getDecoder().decode(value.substring(0, separator));
    38	        assertEquals(AdbPublicKeyEncoder.ENCODED_KEY_SIZE, raw.length);
    39	
    40	        ByteBuffer buffer = ByteBuffer.wrap(raw).order(ByteOrder.LITTLE_ENDIAN);
    41	        assertEquals(64, buffer.getInt());
    42	
    43	        long n0inv = Integer.toUnsignedLong(buffer.getInt());
    44	        BigInteger modulus = readLittleEndianInteger(buffer);
    45	        BigInteger rr = readLittleEndianInteger(buffer);
    46	        long exponent = Integer.toUnsignedLong(buffer.getInt());
    47	
    48	        BigInteger radix = BigInteger.ONE.shiftLeft(32);
    49	        assertEquals(publicKey.getModulus(), modulus);
    50	        assertEquals(BigInteger.ONE.shiftLeft(4096).mod(modulus), rr);
    51	        assertEquals(65537L, exponent);
    52	        assertEquals(
    53	                BigInteger.ONE.negate().mod(radix),
    54	                BigInteger.valueOf(n0inv)
    55	                        .multiply(modulus.mod(radix))
    56	                        .mod(radix));
    57	    }
    58	
    59	    @Test
    60	    public void rejectsNon2048BitKeys() throws Exception {
    61	        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
    62	        generator.initialize(1024);
    63	        RSAPublicKey publicKey = (RSAPublicKey) generator.generateKeyPair().getPublic();
    64	
    65	        org.junit.Assert.assertThrows(
    66	                IllegalArgumentException.class,
    67	                () -> AdbPublicKeyEncoder.encode(publicKey, "device"));
    68	    }
    69	
    70	    @Test
    71	    public void rejectsInvalidComment() throws Exception {
    72	        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
    73	        generator.initialize(2048);
    74	        RSAPublicKey publicKey = (RSAPublicKey) generator.generateKeyPair().getPublic();
    75	
    76	        org.junit.Assert.assertThrows(
    77	                IllegalArgumentException.class,
    78	                () -> AdbPublicKeyEncoder.encode(publicKey, "bad\ncomment"));
    79	    }
    80	
    81	
    82	    @Test
    83	    public void base64EncoderMatchesRfc4648Vectors() {
    84	        assertArrayEquals("".getBytes(StandardCharsets.US_ASCII),
    85	                AdbBase64.encode(new byte[0]));
    86	        assertArrayEquals("Zg==".getBytes(StandardCharsets.US_ASCII),
    87	                AdbBase64.encode("f".getBytes(StandardCharsets.US_ASCII)));
    88	        assertArrayEquals("Zm8=".getBytes(StandardCharsets.US_ASCII),
    89	                AdbBase64.encode("fo".getBytes(StandardCharsets.US_ASCII)));
    90	        assertArrayEquals("Zm9v".getBytes(StandardCharsets.US_ASCII),
    91	                AdbBase64.encode("foo".getBytes(StandardCharsets.US_ASCII)));
    92	        assertArrayEquals("Zm9vYg==".getBytes(StandardCharsets.US_ASCII),
    93	                AdbBase64.encode("foob".getBytes(StandardCharsets.US_ASCII)));
    94	        assertArrayEquals("Zm9vYmE=".getBytes(StandardCharsets.US_ASCII),
    95	                AdbBase64.encode("fooba".getBytes(StandardCharsets.US_ASCII)));
    96	        assertArrayEquals("Zm9vYmFy".getBytes(StandardCharsets.US_ASCII),
    97	                AdbBase64.encode("foobar".getBytes(StandardCharsets.US_ASCII)));
    98	    }
    99	
   100	    private static BigInteger readLittleEndianInteger(ByteBuffer buffer) {
   101	        BigInteger value = BigInteger.ZERO;
   102	        for (int i = 0; i < AdbPublicKeyEncoder.MODULUS_SIZE_WORDS; i++) {
   103	            long word = Integer.toUnsignedLong(buffer.getInt());
   104	            value = value.add(BigInteger.valueOf(word).shiftLeft(i * 32));
   105	        }
   106	        return value;
   107	    }
   108	
   109	}


========== FILE: ext/app/src/main/AndroidManifest.xml ==========
     1	<manifest xmlns:android="http://schemas.android.com/apk/res/android">
     2	
     3	    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
     4	
     5	    <application>
     6	        <receiver
     7	            android:name="dev.dspaula.ext.app.AutostartBootReceiver"
     8	            android:directBootAware="false"
     9	            android:enabled="false"
    10	            android:exported="false">
    11	            <intent-filter>
    12	                <action android:name="android.intent.action.BOOT_COMPLETED" />
    13	            </intent-filter>
    14	        </receiver>
    15	    </application>
    16	
    17	</manifest>


========== FILE: ext/core/src/test/java/dev/dspaula/ext/core/start/StartResultTest.java ==========
     1	package dev.dspaula.ext.core.start;
     2	
     3	import org.junit.Test;
     4	
     5	import dev.dspaula.ext.core.result.OperationError;
     6	
     7	import static org.junit.Assert.assertEquals;
     8	import static org.junit.Assert.assertNull;
     9	import static org.junit.Assert.assertSame;
    10	
    11	public class StartResultTest {
    12	
    13	    @Test
    14	    public void startedHasNoError() {
    15	        StartResult result = StartResult.started();
    16	
    17	        assertEquals(StartResult.Status.STARTED, result.getStatus());
    18	        assertNull(result.getError());
    19	    }
    20	
    21	    @Test
    22	    public void alreadyRunningHasNoError() {
    23	        StartResult result = StartResult.alreadyRunning();
    24	
    25	        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
    26	        assertNull(result.getError());
    27	    }
    28	
    29	    @Test
    30	    public void retryableFailurePreservesError() {
    31	        OperationError error = new OperationError("ADB_TIMEOUT", "ADB timed out");
    32	
    33	        StartResult result = StartResult.retryableFailure(error);
    34	
    35	        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
    36	        assertSame(error, result.getError());
    37	    }
    38	
    39	    @Test
    40	    public void permanentFailurePreservesError() {
    41	        OperationError error = new OperationError("INVALID_CONFIG", "Invalid configuration");
    42	
    43	        StartResult result = StartResult.permanentFailure(error);
    44	
    45	        assertEquals(StartResult.Status.PERMANENT_FAILURE, result.getStatus());
    46	        assertSame(error, result.getError());
    47	    }
    48	
    49	    @Test
    50	    public void cancelledIsNotAnOperationalFailure() {
    51	        StartResult result = StartResult.cancelled();
    52	
    53	        assertEquals(StartResult.Status.CANCELLED, result.getStatus());
    54	        assertNull(result.getError());
    55	    }
    56	
    57	    @Test(expected = NullPointerException.class)
    58	    public void retryableFailureRequiresError() {
    59	        StartResult.retryableFailure(null);
    60	    }
    61	
    62	    @Test(expected = NullPointerException.class)
    63	    public void permanentFailureRequiresError() {
    64	        StartResult.permanentFailure(null);
    65	    }
    66	}


========== FILE: ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureStateTest.java ==========
     1	package dev.dspaula.ext.core.feature;
     2	
     3	import org.junit.Test;
     4	
     5	import static org.junit.Assert.assertEquals;
     6	
     7	public class FeatureStateTest {
     8	
     9	    @Test
    10	    public void shouldExposeAllExpectedStates() {
    11	        assertEquals(6, FeatureState.values().length);
    12	
    13	        assertEquals(FeatureState.DISABLED, FeatureState.valueOf("DISABLED"));
    14	        assertEquals(FeatureState.ENABLED, FeatureState.valueOf("ENABLED"));
    15	        assertEquals(FeatureState.STARTING, FeatureState.valueOf("STARTING"));
    16	        assertEquals(FeatureState.RUNNING, FeatureState.valueOf("RUNNING"));
    17	        assertEquals(FeatureState.STOPPING, FeatureState.valueOf("STOPPING"));
    18	        assertEquals(FeatureState.ERROR, FeatureState.valueOf("ERROR"));
    19	    }
    20	}


========== FILE: ext/core/src/test/java/dev/dspaula/ext/core/feature/ExtFeatureTest.java ==========
     1	package dev.dspaula.ext.core.feature;
     2	
     3	import org.junit.Test;
     4	
     5	import static org.junit.Assert.assertEquals;
     6	import static org.junit.Assert.assertNotNull;
     7	
     8	public class ExtFeatureTest {
     9	
    10	    private static final class TestFeature implements ExtFeature {
    11	
    12	        private final FeatureDescriptor descriptor = new FeatureDescriptor(
    13	                "test.feature",
    14	                "Test Feature",
    15	                "Feature used to validate the ExtFeature contract",
    16	                "1.0.0"
    17	        );
    18	
    19	        @Override
    20	        public FeatureDescriptor getDescriptor() {
    21	            return descriptor;
    22	        }
    23	
    24	        @Override
    25	        public FeatureState getState() {
    26	            return FeatureState.DISABLED;
    27	        }
    28	    }
    29	
    30	    @Test
    31	    public void shouldExposeDescriptorAndInitialState() {
    32	        ExtFeature feature = new TestFeature();
    33	
    34	        assertNotNull(feature.getDescriptor());
    35	        assertEquals("test.feature", feature.getDescriptor().getId());
    36	        assertEquals(FeatureState.DISABLED, feature.getState());
    37	    }
    38	}


========== FILE: ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureDescriptorTest.java ==========
     1	package dev.dspaula.ext.core.feature;
     2	
     3	import org.junit.Test;
     4	
     5	import static org.junit.Assert.assertEquals;
     6	import static org.junit.Assert.assertNotEquals;
     7	import static org.junit.Assert.assertNotNull;
     8	import static org.junit.Assert.assertThrows;
     9	
    10	public class FeatureDescriptorTest {
    11	
    12	    @Test
    13	    public void shouldCreateDescriptorWithExpectedValues() {
    14	        FeatureDescriptor descriptor = new FeatureDescriptor(
    15	                "autostart",
    16	                "Auto Start",
    17	                "Starts the service automatically",
    18	                "1.0.0"
    19	        );
    20	
    21	        assertEquals("autostart", descriptor.getId());
    22	        assertEquals("Auto Start", descriptor.getName());
    23	        assertEquals("Starts the service automatically",
    24	                descriptor.getDescription());
    25	        assertEquals("1.0.0", descriptor.getVersion());
    26	    }
    27	
    28	    @Test
    29	    public void shouldTrimTextValues() {
    30	        FeatureDescriptor descriptor = new FeatureDescriptor(
    31	                " autostart ",
    32	                " Auto Start ",
    33	                " Automatic startup ",
    34	                " 1.0.0 "
    35	        );
    36	
    37	        assertEquals("autostart", descriptor.getId());
    38	        assertEquals("Auto Start", descriptor.getName());
    39	        assertEquals("Automatic startup", descriptor.getDescription());
    40	        assertEquals("1.0.0", descriptor.getVersion());
    41	    }
    42	
    43	    @Test
    44	    public void shouldRejectNullValues() {
    45	        assertThrows(NullPointerException.class,
    46	                () -> new FeatureDescriptor(null, "Name", "Description", "1.0"));
    47	
    48	        assertThrows(NullPointerException.class,
    49	                () -> new FeatureDescriptor("id", null, "Description", "1.0"));
    50	
    51	        assertThrows(NullPointerException.class,
    52	                () -> new FeatureDescriptor("id", "Name", null, "1.0"));
    53	
    54	        assertThrows(NullPointerException.class,
    55	                () -> new FeatureDescriptor("id", "Name", "Description", null));
    56	    }
    57	
    58	    @Test
    59	    public void shouldRejectBlankValues() {
    60	        assertThrows(IllegalArgumentException.class,
    61	                () -> new FeatureDescriptor(" ", "Name", "Description", "1.0"));
    62	
    63	        assertThrows(IllegalArgumentException.class,
    64	                () -> new FeatureDescriptor("id", " ", "Description", "1.0"));
    65	
    66	        assertThrows(IllegalArgumentException.class,
    67	                () -> new FeatureDescriptor("id", "Name", "\t", "1.0"));
    68	
    69	        assertThrows(IllegalArgumentException.class,
    70	                () -> new FeatureDescriptor("id", "Name", "Description", ""));
    71	    }
    72	
    73	    @Test
    74	    public void shouldUseIdForEquality() {
    75	        FeatureDescriptor first = new FeatureDescriptor(
    76	                "autostart", "Auto Start", "Description A", "1.0.0"
    77	        );
    78	
    79	        FeatureDescriptor second = new FeatureDescriptor(
    80	                "autostart", "Different Name", "Description B", "2.0.0"
    81	        );
    82	
    83	        FeatureDescriptor third = new FeatureDescriptor(
    84	                "watchdog", "Watchdog", "Description", "1.0.0"
    85	        );
    86	
    87	        assertEquals(first, second);
    88	        assertEquals(first.hashCode(), second.hashCode());
    89	        assertNotEquals(first, third);
    90	    }
    91	
    92	    @Test
    93	    public void shouldProvideStringRepresentation() {
    94	        FeatureDescriptor descriptor = new FeatureDescriptor(
    95	                "autostart", "Auto Start", "Description", "1.0.0"
    96	        );
    97	
    98	        assertNotNull(descriptor.toString());
    99	    }
   100	}


========== FILE: ext/core/src/test/java/dev/dspaula/ext/core/result/OperationErrorTest.java ==========
     1	package dev.dspaula.ext.core.result;
     2	
     3	import org.junit.Test;
     4	
     5	import static org.junit.Assert.assertEquals;
     6	import static org.junit.Assert.assertNull;
     7	import static org.junit.Assert.assertSame;
     8	
     9	public class OperationErrorTest {
    10	
    11	    @Test
    12	    public void shouldPreserveCodeAndMessage() {
    13	        OperationError error = new OperationError(
    14	                "SHIZUKU_UNAVAILABLE",
    15	                "Shizuku is not available"
    16	        );
    17	
    18	        assertEquals("SHIZUKU_UNAVAILABLE", error.getCode());
    19	        assertEquals("Shizuku is not available", error.getMessage());
    20	        assertNull(error.getCause());
    21	    }
    22	
    23	    @Test
    24	    public void shouldPreserveCause() {
    25	        RuntimeException cause = new RuntimeException("Binder failure");
    26	
    27	        OperationError error = new OperationError(
    28	                "BINDER_ERROR",
    29	                "Binder operation failed",
    30	                cause
    31	        );
    32	
    33	        assertEquals("BINDER_ERROR", error.getCode());
    34	        assertEquals("Binder operation failed", error.getMessage());
    35	        assertSame(cause, error.getCause());
    36	    }
    37	
    38	    @Test
    39	    public void shouldTrimCodeAndMessage() {
    40	        OperationError error = new OperationError(
    41	                "  NETWORK_ERROR  ",
    42	                "  Connection failed  "
    43	        );
    44	
    45	        assertEquals("NETWORK_ERROR", error.getCode());
    46	        assertEquals("Connection failed", error.getMessage());
    47	    }
    48	
    49	    @Test(expected = NullPointerException.class)
    50	    public void shouldRejectNullCode() {
    51	        new OperationError(null, "Error");
    52	    }
    53	
    54	    @Test(expected = IllegalArgumentException.class)
    55	    public void shouldRejectBlankCode() {
    56	        new OperationError("   ", "Error");
    57	    }
    58	
    59	    @Test(expected = NullPointerException.class)
    60	    public void shouldRejectNullMessage() {
    61	        new OperationError("ERROR", null);
    62	    }
    63	
    64	    @Test(expected = IllegalArgumentException.class)
    65	    public void shouldRejectBlankMessage() {
    66	        new OperationError("ERROR", "   ");
    67	    }
    68	}


========== FILE: ext/core/src/test/java/dev/dspaula/ext/core/result/OperationResultTest.java ==========
     1	package dev.dspaula.ext.core.result;
     2	
     3	import org.junit.Test;
     4	
     5	import static org.junit.Assert.assertFalse;
     6	import static org.junit.Assert.assertNull;
     7	import static org.junit.Assert.assertSame;
     8	import static org.junit.Assert.assertTrue;
     9	
    10	public class OperationResultTest {
    11	
    12	    @Test
    13	    public void shouldRepresentSuccessfulOperation() {
    14	        OperationResult result = OperationResult.success();
    15	
    16	        assertTrue(result.isSuccessful());
    17	        assertFalse(result.isFailure());
    18	        assertNull(result.getError());
    19	    }
    20	
    21	    @Test
    22	    public void shouldRepresentFailedOperation() {
    23	        OperationError error = new OperationError(
    24	                "BINDER_ERROR",
    25	                "Binder operation failed"
    26	        );
    27	
    28	        OperationResult result = OperationResult.failure(error);
    29	
    30	        assertFalse(result.isSuccessful());
    31	        assertTrue(result.isFailure());
    32	        assertSame(error, result.getError());
    33	    }
    34	
    35	    @Test(expected = NullPointerException.class)
    36	    public void shouldRejectFailureWithoutError() {
    37	        OperationResult.failure(null);
    38	    }
    39	}


========== FILE: ext/features/network/src/main/AndroidManifest.xml ==========
     1	<manifest xmlns:android="http://schemas.android.com/apk/res/android">
     2	    <uses-permission android:name="android.permission.INTERNET" />
     3	    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
     4	    <uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
     5	</manifest>


========== FILE: ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java ==========
     1	package dev.dspaula.ext.app;
     2	
     3	import android.content.Context;
     4	
     5	import androidx.work.Configuration;
     6	
     7	import org.junit.Test;
     8	import org.junit.runner.RunWith;
     9	import org.robolectric.RobolectricTestRunner;
    10	import org.robolectric.RuntimeEnvironment;
    11	import org.robolectric.annotation.Config;
    12	
    13	import static org.junit.Assert.assertNotNull;
    14	import static org.junit.Assert.assertSame;
    15	import static org.junit.Assert.assertThrows;
    16	
    17	@RunWith(RobolectricTestRunner.class)
    18	@Config(sdk = 35)
    19	public class ExtAppCompositionTest {
    20	
    21	    @Test
    22	    public void exposesConfigurationAndEnforcesInitializationContracts() {
    23	        Context context = RuntimeEnvironment.getApplication();
    24	
    25	        ExtAppComposition first = ExtAppComposition.getInstance(context);
    26	        ExtAppComposition second = ExtAppComposition.getInstance(context);
    27	
    28	        assertSame(first, second);
    29	
    30	        Configuration configuration =
    31	                ExtAppComposition.createWorkManagerConfiguration(context);
    32	
    33	        assertNotNull(configuration);
    34	        assertNotNull(configuration.getWorkerFactory());
    35	
    36	        assertThrows(
    37	                IllegalStateException.class,
    38	                first::getRuntime
    39	        );
    40	
    41	        assertThrows(
    42	                IllegalStateException.class,
    43	                first::getAutostartController
    44	        );
    45	
    46	        assertThrows(
    47	                NullPointerException.class,
    48	                () -> first.initialize(null)
    49	        );
    50	    }
    51	}


========== FILE: ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java ==========
     1	package dev.dspaula.ext.app;
     2	
     3	import android.content.Context;
     4	import android.content.Intent;
     5	import android.os.UserManager;
     6	
     7	import org.junit.Before;
     8	import org.junit.Test;
     9	import org.junit.runner.RunWith;
    10	import org.robolectric.RobolectricTestRunner;
    11	import org.robolectric.RuntimeEnvironment;
    12	import org.robolectric.Shadows;
    13	import org.robolectric.annotation.Config;
    14	
    15	import static org.junit.Assert.assertEquals;
    16	import static org.junit.Assert.assertFalse;
    17	import static org.junit.Assert.assertTrue;
    18	
    19	@RunWith(RobolectricTestRunner.class)
    20	@Config(sdk = 35)
    21	public class AutostartBootReceiverTest {
    22	
    23	    private Context context;
    24	    private UserManager userManager;
    25	    private int calls;
    26	    private boolean receivedUnlocked;
    27	
    28	    @Before
    29	    public void setUp() {
    30	        context = RuntimeEnvironment.getApplication();
    31	        userManager = (UserManager) context.getSystemService(Context.USER_SERVICE);
    32	        calls = 0;
    33	        receivedUnlocked = false;
    34	    }
    35	
    36	    private AutostartBootReceiver newReceiver() {
    37	        return new AutostartBootReceiver((receivedContext, userUnlocked) -> {
    38	            assertEquals(context, receivedContext);
    39	            calls++;
    40	            receivedUnlocked = userUnlocked;
    41	        });
    42	    }
    43	
    44	    @Test
    45	    public void bootCompletedDelegatesWhenUserIsUnlocked() {
    46	        Shadows.shadowOf(userManager).setUserUnlocked(true);
    47	
    48	        newReceiver().onReceive(
    49	                context,
    50	                new Intent(Intent.ACTION_BOOT_COMPLETED)
    51	        );
    52	
    53	        assertEquals(1, calls);
    54	        assertTrue(receivedUnlocked);
    55	    }
    56	
    57	    @Test
    58	    public void bootCompletedDelegatesWhenUserIsLocked() {
    59	        Shadows.shadowOf(userManager).setUserUnlocked(false);
    60	
    61	        newReceiver().onReceive(
    62	                context,
    63	                new Intent(Intent.ACTION_BOOT_COMPLETED)
    64	        );
    65	
    66	        assertEquals(1, calls);
    67	        assertFalse(receivedUnlocked);
    68	    }
    69	
    70	    @Test
    71	    public void unrelatedActionIsIgnored() {
    72	        newReceiver().onReceive(context, new Intent("example.UNRELATED"));
    73	
    74	        assertEquals(0, calls);
    75	    }
    76	
    77	    @Test
    78	    public void nullIntentIsIgnored() {
    79	        newReceiver().onReceive(context, null);
    80	
    81	        assertEquals(0, calls);
    82	    }
    83	}


========== FILE: ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java ==========
     1	package dev.dspaula.ext.app;
     2	
     3	import android.content.ComponentName;
     4	import android.content.Context;
     5	import android.content.pm.PackageManager;
     6	
     7	import org.junit.Before;
     8	import org.junit.Test;
     9	import org.junit.runner.RunWith;
    10	import org.robolectric.RobolectricTestRunner;
    11	import org.robolectric.RuntimeEnvironment;
    12	import org.robolectric.annotation.Config;
    13	
    14	import static org.junit.Assert.assertEquals;
    15	
    16	@RunWith(RobolectricTestRunner.class)
    17	@Config(sdk = 35)
    18	public class AndroidAutostartComponentControllerTest {
    19	
    20	    private Context context;
    21	    private PackageManager packageManager;
    22	    private ComponentName receiver;
    23	    private AndroidAutostartComponentController controller;
    24	
    25	    @Before
    26	    public void setUp() {
    27	        context = RuntimeEnvironment.getApplication();
    28	        packageManager = context.getPackageManager();
    29	        receiver = new ComponentName(context, AutostartBootReceiver.class);
    30	        controller = new AndroidAutostartComponentController(context);
    31	    }
    32	
    33	    @Test
    34	    public void enablingAutostartEnablesBootReceiver() {
    35	        controller.setEnabled(true);
    36	
    37	        assertEquals(
    38	                PackageManager.COMPONENT_ENABLED_STATE_ENABLED,
    39	                packageManager.getComponentEnabledSetting(receiver)
    40	        );
    41	    }
    42	
    43	    @Test
    44	    public void disablingAutostartDisablesBootReceiver() {
    45	        controller.setEnabled(true);
    46	        controller.setEnabled(false);
    47	
    48	        assertEquals(
    49	                PackageManager.COMPONENT_ENABLED_STATE_DISABLED,
    50	                packageManager.getComponentEnabledSetting(receiver)
    51	        );
    52	    }
    53	
    54	    @Test
    55	    public void reconciliationCanRestorePersistedEnabledState() {
    56	        controller.setEnabled(false);
    57	
    58	        AndroidAutostartComponentController recreatedController =
    59	                new AndroidAutostartComponentController(context);
    60	
    61	        recreatedController.setEnabled(true);
    62	
    63	        assertEquals(
    64	                PackageManager.COMPONENT_ENABLED_STATE_ENABLED,
    65	                packageManager.getComponentEnabledSetting(receiver)
    66	        );
    67	    }
    68	
    69	    @Test
    70	    public void repeatedEnableAndDisableCallsRemainConsistent() {
    71	        controller.setEnabled(true);
    72	        controller.setEnabled(true);
    73	
    74	        assertEquals(
    75	                PackageManager.COMPONENT_ENABLED_STATE_ENABLED,
    76	                packageManager.getComponentEnabledSetting(receiver)
    77	        );
    78	
    79	        controller.setEnabled(false);
    80	        controller.setEnabled(false);
    81	
    82	        assertEquals(
    83	                PackageManager.COMPONENT_ENABLED_STATE_DISABLED,
    84	                packageManager.getComponentEnabledSetting(receiver)
    85	        );
    86	    }
    87	}


========== FILE: ext/features/autostart/src/main/AndroidManifest.xml ==========
     1	<manifest xmlns:android="http://schemas.android.com/apk/res/android" />


========== FILE: ext/features/network/src/main/java/dev/dspaula/ext/features/network/AdbMdnsDiscovery.java ==========
     1	package dev.dspaula.ext.features.network;
     2	
     3	import android.os.CancellationSignal;
     4	import androidx.annotation.NonNull;
     5	
     6	import java.util.List;
     7	
     8	/**
     9	 * Discovers ADB Wireless endpoints through mDNS.
    10	 *
    11	 * <p>Pairing and connection use different mDNS service types and must never
    12	 * be treated as interchangeable endpoints.</p>
    13	 *
    14	 * <p>The implementation must preserve both host and port returned by mDNS.
    15	 * It must not infer a port from a previous discovery or substitute a
    16	 * remembered TCP port.</p>
    17	 */
    18	public interface AdbMdnsDiscovery {
    19	
    20	    String SERVICE_PAIRING = "_adb-tls-pairing._tcp";
    21	    String SERVICE_CONNECT = "_adb-tls-connect._tcp";
    22	
    23	    /**
    24	     * Discovers endpoints advertising the Wireless pairing service.
    25	     *
    26	     * <p>Discovery must use a bounded timeout and stop promptly when the
    27	     * supplied cancellation signal is cancelled.</p>
    28	     *
    29	     * @return discovered pairing endpoints, possibly empty
    30	     */
    31	    @NonNull
    32	    List<Endpoint> discoverPairingEndpoints(
    33	            @NonNull CancellationSignal cancellationSignal);
    34	
    35	    /**
    36	     * Discovers endpoints advertising the authenticated Wireless connection
    37	     * service.
    38	     *
    39	     * <p>Discovery must use a bounded timeout and stop promptly when the
    40	     * supplied cancellation signal is cancelled.</p>
    41	     *
    42	     * @return discovered connection endpoints, possibly empty
    43	     */
    44	    @NonNull
    45	    List<Endpoint> discoverConnectionEndpoints(
    46	            @NonNull CancellationSignal cancellationSignal);
    47	
    48	    /**
    49	     * Complete network endpoint resolved through mDNS.
    50	     */
    51	    final class Endpoint {
    52	        private final String host;
    53	        private final int port;
    54	
    55	        public Endpoint(@NonNull String host, int port) {
    56	            if (host.trim().isEmpty()) {
    57	                throw new IllegalArgumentException("Host must not be empty");
    58	            }
    59	            if (port < 1 || port > 65535) {
    60	                throw new IllegalArgumentException("Invalid endpoint port");
    61	            }
    62	
    63	            this.host = host;
    64	            this.port = port;
    65	        }
    66	
    67	        @NonNull
    68	        public String getHost() {
    69	            return host;
    70	        }
    71	
    72	        public int getPort() {
    73	            return port;
    74	        }
    75	
    76	        @Override
    77	        public boolean equals(Object other) {
    78	            if (this == other) return true;
    79	            if (!(other instanceof Endpoint)) return false;
    80	
    81	            Endpoint endpoint = (Endpoint) other;
    82	            return port == endpoint.port && host.equals(endpoint.host);
    83	        }
    84	
    85	        @Override
    86	        public int hashCode() {
    87	            return 31 * host.hashCode() + port;
    88	        }
    89	    }
    90	}


========== FILE: ext/features/network/src/test/java/dev/dspaula/ext/features/network/NetworkTransportSelectorTest.java ==========
     1	package dev.dspaula.ext.features.network;
     2	
     3	import android.os.CancellationSignal;
     4	
     5	import org.junit.Test;
     6	import org.junit.runner.RunWith;
     7	import org.robolectric.RobolectricTestRunner;
     8	import org.robolectric.annotation.Config;
     9	
    10	import java.util.ArrayList;
    11	import java.util.Arrays;
    12	import java.util.Collections;
    13	import java.util.List;
    14	
    15	import static org.junit.Assert.*;
    16	
    17	@RunWith(RobolectricTestRunner.class)
    18	@Config(sdk = 35)
    19	public class NetworkTransportSelectorTest {
    20	
    21	    @Test
    22	    public void tcpCandidatePrecedesWirelessCandidates() {
    23	        FakePreferences preferences = new FakePreferences(true, 37123);
    24	        FakeAvailability availability = new FakeAvailability(true, true);
    25	        FakeProbe probe = new FakeProbe(true);
    26	        FakeMdns mdns = new FakeMdns(
    27	                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
    28	
    29	        NetworkTransportSelector selector =
    30	                new NetworkTransportSelector(preferences, availability, probe, mdns);
    31	
    32	        List<NetworkTransportSelector.Candidate> candidates =
    33	                selector.resolveCandidates("192.168.1.10", 1500, new CancellationSignal());
    34	
    35	        assertEquals(2, candidates.size());
    36	        assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
    37	                candidates.get(0).getTransport());
    38	        assertEquals("192.168.1.10", candidates.get(0).getHost());
    39	        assertEquals(37123, candidates.get(0).getPort());
    40	        assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
    41	                candidates.get(1).getTransport());
    42	        assertEquals("192.168.1.20", candidates.get(1).getHost());
    43	        assertEquals(42111, candidates.get(1).getPort());
    44	        assertEquals(Arrays.asList("tcp-probe", "wireless-discovery"), events);
    45	    }
    46	
    47	    @Test
    48	    public void unreachableTcpFallsBackToWireless() {
    49	        FakePreferences preferences = new FakePreferences(true, 37123);
    50	        FakeAvailability availability = new FakeAvailability(true, true);
    51	        FakeProbe probe = new FakeProbe(false);
    52	        FakeMdns mdns = new FakeMdns(
    53	                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
    54	
    55	        NetworkTransportSelector selector =
    56	                new NetworkTransportSelector(preferences, availability, probe, mdns);
    57	
    58	        List<NetworkTransportSelector.Candidate> candidates =
    59	                selector.resolveCandidates("192.168.1.10", 1500, new CancellationSignal());
    60	
    61	        assertEquals(1, candidates.size());
    62	        assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
    63	                candidates.get(0).getTransport());
    64	        assertEquals(Arrays.asList("tcp-probe", "wireless-discovery"), events);
    65	    }
    66	
    67	    @Test
    68	    public void disabledTcpDoesNotProbeRememberedPort() {
    69	        FakePreferences preferences = new FakePreferences(false, 37123);
    70	        FakeAvailability availability = new FakeAvailability(true, true);
    71	        FakeProbe probe = new FakeProbe(true);
    72	        FakeMdns mdns = new FakeMdns(
    73	                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
    74	
    75	        NetworkTransportSelector selector =
    76	                new NetworkTransportSelector(preferences, availability, probe, mdns);
    77	
    78	        List<NetworkTransportSelector.Candidate> candidates =
    79	                selector.resolveCandidates("192.168.1.10", 1500, new CancellationSignal());
    80	
    81	        assertEquals(1, candidates.size());
    82	        assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
    83	                candidates.get(0).getTransport());
    84	        assertEquals(Collections.singletonList("wireless-discovery"), events);
    85	        assertEquals(0, probe.callCount);
    86	    }
    87	
    88	    @Test
    89	    public void cancellationDuringTcpProbePreventsWirelessDiscovery() {
    90	        FakePreferences preferences = new FakePreferences(true, 37123);
    91	        FakeMdns mdns = new FakeMdns();
    92	        CancellationSignal cancellationSignal = new CancellationSignal();
    93	
    94	        FakeProbe probe = new FakeProbe(true) {
    95	            @Override
    96	            public boolean isListenerReachable(
    97	                    String host, int port, int timeoutMillis,
    98	                    CancellationSignal signal) {
    99	                callCount++;
   100	                events.add("tcp-probe");
   101	                cancellationSignal.cancel();
   102	                return true;
   103	            }
   104	        };
   105	
   106	        NetworkTransportSelector selector = new NetworkTransportSelector(
   107	                preferences,
   108	                new FakeAvailability(true, true),
   109	                probe,
   110	                mdns);
   111	
   112	        assertThrows(
   113	                android.os.OperationCanceledException.class,
   114	                () -> selector.resolveCandidates(
   115	                        "192.168.1.10", 1500, cancellationSignal));
   116	
   117	        assertEquals(1, probe.callCount);
   118	        assertEquals(0, mdns.connectionDiscoveryCount);
   119	        assertEquals(0, mdns.pairingDiscoveryCount);
   120	    }
   121	
   122	    @Test
   123	    public void cancelledOperationDoesNotProbeOrDiscover() {
   124	        FakePreferences preferences = new FakePreferences(true, 37123);
   125	        FakeProbe probe = new FakeProbe(true);
   126	        FakeMdns mdns = new FakeMdns();
   127	
   128	        NetworkTransportSelector selector = new NetworkTransportSelector(
   129	                preferences,
   130	                new FakeAvailability(true, true),
   131	                probe,
   132	                mdns);
   133	
   134	        CancellationSignal cancellationSignal = new CancellationSignal();
   135	        cancellationSignal.cancel();
   136	
   137	        assertThrows(
   138	                android.os.OperationCanceledException.class,
   139	                () -> selector.resolveCandidates(
   140	                        "192.168.1.10", 1500, cancellationSignal));
   141	
   142	        assertEquals(0, probe.callCount);
   143	        assertEquals(0, mdns.connectionDiscoveryCount);
   144	        assertEquals(0, mdns.pairingDiscoveryCount);
   145	    }
   146	
   147	    @Test
   148	    public void unavailableMulticastSkipsWirelessDiscovery() {
   149	        FakePreferences preferences = new FakePreferences(false, 37123);
   150	        FakeMdns mdns = new FakeMdns(
   151	                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
   152	
   153	        NetworkTransportSelector selector = new NetworkTransportSelector(
   154	                preferences,
   155	                new FakeAvailability(true, false),
   156	                new FakeProbe(true),
   157	                mdns);
   158	
   159	        List<NetworkTransportSelector.Candidate> candidates =
   160	                selector.resolveCandidates(
   161	                        "192.168.1.10", 1500, new CancellationSignal());
   162	
   163	        assertTrue(candidates.isEmpty());
   164	        assertEquals(0, mdns.connectionDiscoveryCount);
   165	        assertEquals(0, mdns.pairingDiscoveryCount);
   166	    }
   167	
   168	    @Test
   169	    public void connectionResolutionNeverUsesPairingDiscovery() {
   170	        FakePreferences preferences = new FakePreferences(false, 37123);
   171	        FakeMdns mdns = new FakeMdns(
   172	                new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111));
   173	
   174	        NetworkTransportSelector selector = new NetworkTransportSelector(
   175	                preferences,
   176	                new FakeAvailability(true, true),
   177	                new FakeProbe(false),
   178	                mdns);
   179	
   180	        selector.resolveCandidates(
   181	                "192.168.1.10", 1500, new CancellationSignal());
   182	
   183	        assertEquals(1, mdns.connectionDiscoveryCount);
   184	        assertEquals(0, mdns.pairingDiscoveryCount);
   185	    }
   186	
   187	    @Test
   188	    public void resolvingCandidatesDoesNotPersistTcpPort() {
   189	        FakePreferences preferences = new FakePreferences(true, 37123);
   190	        NetworkTransportSelector selector = new NetworkTransportSelector(
   191	                preferences,
   192	                new FakeAvailability(false, false),
   193	                new FakeProbe(true),
   194	                new FakeMdns());
   195	
   196	        List<NetworkTransportSelector.Candidate> candidates =
   197	                selector.resolveCandidates("192.168.1.10", 1500, new CancellationSignal());
   198	
   199	        assertEquals(1, candidates.size());
   200	        assertEquals(0, preferences.writeCount);
   201	        assertEquals(37123, preferences.lastAuthenticatedPort);
   202	    }
   203	
   204	    @Test
   205	    public void authenticationCallbackPersistsOnlyTcpCandidate() {
   206	        FakePreferences preferences = new FakePreferences(true, 37123);
   207	        NetworkTransportSelector selector = new NetworkTransportSelector(
   208	                preferences,
   209	                new FakeAvailability(false, false),
   210	                new FakeProbe(true),
   211	                new FakeMdns());
   212	
   213	        NetworkTransportSelector.Candidate tcp =
   214	                selector.resolveCandidates(
   215	                        "192.168.1.10", 1500, new CancellationSignal()).get(0);
   216	
   217	        selector.onAuthenticationSucceeded(tcp);
   218	
   219	        assertEquals(37123, preferences.lastAuthenticatedPort);
   220	        assertEquals(1, preferences.writeCount);
   221	    }
   222	
   223	    @Test
   224	    public void wirelessAuthenticationDoesNotPersistTcpPort() {
   225	        FakePreferences preferences = new FakePreferences(false, 37123);
   226	        NetworkTransportSelector selector = new NetworkTransportSelector(
   227	                preferences,
   228	                new FakeAvailability(true, true),
   229	                new FakeProbe(false),
   230	                new FakeMdns(
   231	                        new AdbMdnsDiscovery.Endpoint("192.168.1.20", 42111)));
   232	
   233	        NetworkTransportSelector.Candidate wireless =
   234	                selector.resolveCandidates(
   235	                        "192.168.1.10", 1500, new CancellationSignal()).get(0);
   236	
   237	        selector.onAuthenticationSucceeded(wireless);
   238	
   239	        assertEquals(37123, preferences.lastAuthenticatedPort);
   240	        assertEquals(0, preferences.writeCount);
   241	    }
   242	
   243	    private static final List<String> events = new ArrayList<>();
   244	
   245	    private static final class FakePreferences implements NetworkPreferences {
   246	        private final boolean tcpEnabled;
   247	        int lastAuthenticatedPort;
   248	        int writeCount;
   249	
   250	        FakePreferences(boolean tcpEnabled, int port) {
   251	            this.tcpEnabled = tcpEnabled;
   252	            this.lastAuthenticatedPort = port;
   253	            events.clear();
   254	        }
   255	
   256	        @Override public boolean isTcpModeEnabled() { return tcpEnabled; }
   257	        @Override public void setTcpModeEnabled(boolean enabled) { }
   258	        @Override public int getLastAuthenticatedTcpPort() {
   259	            return lastAuthenticatedPort;
   260	        }
   261	        @Override public void setLastAuthenticatedTcpPort(int port) {
   262	            lastAuthenticatedPort = port;
   263	            writeCount++;
   264	        }
   265	        @Override public void clearLastAuthenticatedTcpPort() {
   266	            lastAuthenticatedPort = 0;
   267	        }
   268	    }
   269	
   270	    private static final class FakeAvailability implements NetworkAvailability {
   271	        private final boolean network;
   272	        private final boolean multicast;
   273	
   274	        FakeAvailability(boolean network, boolean multicast) {
   275	            this.network = network;
   276	            this.multicast = multicast;
   277	        }
   278	
   279	        @Override public boolean isNetworkAvailable() { return network; }
   280	        @Override public boolean isWifiConnected() { return network; }
   281	        @Override public boolean isMulticastDiscoveryAvailable() { return multicast; }
   282	    }
   283	
   284	    private static class FakeProbe implements TcpEndpointProbe {
   285	        private final boolean reachable;
   286	        int callCount;
   287	
   288	        FakeProbe(boolean reachable) {
   289	            this.reachable = reachable;
   290	        }
   291	
   292	        @Override
   293	        public boolean isListenerReachable(
   294	                String host, int port, int timeoutMillis,
   295	                CancellationSignal cancellationSignal) {
   296	            callCount++;
   297	            events.add("tcp-probe");
   298	            return reachable;
   299	        }
   300	    }
   301	
   302	    private static final class FakeMdns implements AdbMdnsDiscovery {
   303	        private final List<Endpoint> endpoints;
   304	        int connectionDiscoveryCount;
   305	        int pairingDiscoveryCount;
   306	
   307	        FakeMdns(Endpoint... endpoints) {
   308	            this.endpoints = Arrays.asList(endpoints);
   309	        }
   310	
   311	        @Override
   312	        public List<Endpoint> discoverPairingEndpoints(
   313	                CancellationSignal cancellationSignal) {
   314	            pairingDiscoveryCount++;
   315	            return Collections.emptyList();
   316	        }
   317	
   318	        @Override
   319	        public List<Endpoint> discoverConnectionEndpoints(
   320	                CancellationSignal cancellationSignal) {
   321	            connectionDiscoveryCount++;
   322	            events.add("wireless-discovery");
   323	            return endpoints;
   324	        }
   325	    }
   326	}


========== FILE: ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNetworkAvailabilityTest.java ==========
     1	package dev.dspaula.ext.features.network;
     2	
     3	import android.content.Context;
     4	import android.net.ConnectivityManager;
     5	import android.net.Network;
     6	import android.net.NetworkCapabilities;
     7	import android.net.NetworkInfo;
     8	
     9	import org.junit.Before;
    10	import org.junit.Test;
    11	import org.junit.runner.RunWith;
    12	import org.robolectric.RobolectricTestRunner;
    13	import org.robolectric.RuntimeEnvironment;
    14	import org.robolectric.annotation.Config;
    15	import org.robolectric.shadows.ShadowConnectivityManager;
    16	import org.robolectric.shadows.ShadowNetworkInfo;
    17	
    18	import static org.junit.Assert.*;
    19	
    20	@RunWith(RobolectricTestRunner.class)
    21	@Config(sdk = 35)
    22	public class AndroidNetworkAvailabilityTest {
    23	
    24	    private ConnectivityManager connectivityManager;
    25	    private ShadowConnectivityManager shadowConnectivityManager;
    26	    private AndroidNetworkAvailability availability;
    27	
    28	    @Before
    29	    public void setUp() {
    30	        Context context = RuntimeEnvironment.getApplication();
    31	        connectivityManager =
    32	                (ConnectivityManager) context.getSystemService(
    33	                        Context.CONNECTIVITY_SERVICE);
    34	        shadowConnectivityManager =
    35	                org.robolectric.Shadows.shadowOf(connectivityManager);
    36	        shadowConnectivityManager.clearAllNetworks();
    37	
    38	        availability = new AndroidNetworkAvailability(context);
    39	    }
    40	
    41	    @Test
    42	    public void wifiWithoutInternetIsAvailableForLocalDiscovery() {
    43	        addNetwork(
    44	                101,
    45	                NetworkCapabilities.TRANSPORT_WIFI);
    46	
    47	        assertTrue(availability.isNetworkAvailable());
    48	        assertTrue(availability.isWifiConnected());
    49	        assertTrue(availability.isMulticastDiscoveryAvailable());
    50	    }
    51	
    52	    @Test
    53	    public void ethernetWithoutInternetIsAvailableForLocalDiscovery() {
    54	        addNetwork(
    55	                102,
    56	                NetworkCapabilities.TRANSPORT_ETHERNET);
    57	
    58	        assertTrue(availability.isNetworkAvailable());
    59	        assertFalse(availability.isWifiConnected());
    60	        assertTrue(availability.isMulticastDiscoveryAvailable());
    61	    }
    62	
    63	    @Test
    64	    public void vpnDoesNotHideAvailableWifiTransport() {
    65	        addNetwork(
    66	                103,
    67	                NetworkCapabilities.TRANSPORT_WIFI);
    68	        addNetwork(
    69	                104,
    70	                NetworkCapabilities.TRANSPORT_VPN);
    71	
    72	        assertTrue(availability.isNetworkAvailable());
    73	        assertTrue(availability.isWifiConnected());
    74	        assertTrue(availability.isMulticastDiscoveryAvailable());
    75	    }
    76	
    77	    @Test
    78	    public void vpnAloneDoesNotEnableWirelessDiscovery() {
    79	        addNetwork(
    80	                105,
    81	                NetworkCapabilities.TRANSPORT_VPN);
    82	
    83	        assertFalse(availability.isNetworkAvailable());
    84	        assertFalse(availability.isWifiConnected());
    85	        assertFalse(availability.isMulticastDiscoveryAvailable());
    86	    }
    87	
    88	    private void addNetwork(int networkId, int transport) {
    89	        Network network = org.robolectric.shadows.ShadowNetwork.newInstance(networkId);
    90	        NetworkInfo networkInfo = ShadowNetworkInfo.newInstance(
    91	                NetworkInfo.DetailedState.CONNECTED,
    92	                ConnectivityManager.TYPE_WIFI,
    93	                0,
    94	                true,
    95	                NetworkInfo.State.CONNECTED);
    96	
    97	        shadowConnectivityManager.addNetwork(network, networkInfo);
    98	
    99	        NetworkCapabilities capabilities =
   100	                org.robolectric.shadows.ShadowNetworkCapabilities.newInstance();
   101	        org.robolectric.Shadows.shadowOf(capabilities).addTransportType(transport);
   102	
   103	        shadowConnectivityManager.setNetworkCapabilities(
   104	                network,
   105	                capabilities);
   106	    }
   107	}


========== FILE: ext/features/network/src/test/java/dev/dspaula/ext/features/network/TcpAuthenticationRecorderTest.java ==========
     1	package dev.dspaula.ext.features.network;
     2	
     3	import org.junit.Test;
     4	
     5	import static org.junit.Assert.assertEquals;
     6	import static org.junit.Assert.assertThrows;
     7	
     8	public class TcpAuthenticationRecorderTest {
     9	
    10	    @Test
    11	    public void authenticationSuccessPersistsAuthenticatedPort() {
    12	        FakeNetworkPreferences preferences = new FakeNetworkPreferences();
    13	        TcpAuthenticationRecorder recorder =
    14	                new TcpAuthenticationRecorder(preferences);
    15	
    16	        recorder.onAuthenticationSucceeded(37123);
    17	
    18	        assertEquals(37123, preferences.lastAuthenticatedPort);
    19	        assertEquals(1, preferences.writeCount);
    20	    }
    21	
    22	    @Test
    23	    public void invalidPortIsRejectedWithoutPersistence() {
    24	        FakeNetworkPreferences preferences = new FakeNetworkPreferences();
    25	        TcpAuthenticationRecorder recorder =
    26	                new TcpAuthenticationRecorder(preferences);
    27	
    28	        assertThrows(
    29	                IllegalArgumentException.class,
    30	                () -> recorder.onAuthenticationSucceeded(0)
    31	        );
    32	        assertThrows(
    33	                IllegalArgumentException.class,
    34	                () -> recorder.onAuthenticationSucceeded(65536)
    35	        );
    36	
    37	        assertEquals(-1, preferences.lastAuthenticatedPort);
    38	        assertEquals(0, preferences.writeCount);
    39	    }
    40	
    41	    private static final class FakeNetworkPreferences
    42	            implements NetworkPreferences {
    43	
    44	        int lastAuthenticatedPort = -1;
    45	        int writeCount;
    46	
    47	        @Override
    48	        public boolean isTcpModeEnabled() {
    49	            return false;
    50	        }
    51	
    52	        @Override
    53	        public void setTcpModeEnabled(boolean enabled) {
    54	        }
    55	
    56	        @Override
    57	        public int getLastAuthenticatedTcpPort() {
    58	            return lastAuthenticatedPort;
    59	        }
    60	
    61	        @Override
    62	        public void setLastAuthenticatedTcpPort(int port) {
    63	            lastAuthenticatedPort = port;
    64	            writeCount++;
    65	        }
    66	
    67	        @Override
    68	        public void clearLastAuthenticatedTcpPort() {
    69	            lastAuthenticatedPort = -1;
    70	        }
    71	    }
    72	}


========== FILE: ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryModernTest.java ==========
     1	package dev.dspaula.ext.features.network;
     2	
     3	import android.content.Context;
     4	import android.net.nsd.NsdManager;
     5	import android.net.nsd.NsdServiceInfo;
     6	import android.os.CancellationSignal;
     7	
     8	import org.junit.Test;
     9	import org.junit.runner.RunWith;
    10	import org.robolectric.RobolectricTestRunner;
    11	import org.robolectric.Shadows;
    12	import org.robolectric.annotation.Config;
    13	import org.robolectric.shadows.ShadowNsdManager;
    14	
    15	import java.net.InetAddress;
    16	import java.net.InetSocketAddress;
    17	import java.net.ServerSocket;
    18	import java.util.List;
    19	import java.util.concurrent.CountDownLatch;
    20	import java.util.concurrent.TimeUnit;
    21	import java.util.concurrent.atomic.AtomicReference;
    22	
    23	import static org.junit.Assert.assertEquals;
    24	import static org.junit.Assert.assertNotNull;
    25	import static org.junit.Assert.assertTrue;
    26	
    27	@RunWith(RobolectricTestRunner.class)
    28	@Config(sdk = 34)
    29	public class AndroidNsdMdnsDiscoveryModernTest {
    30	
    31	    private static final String SERVICE_TYPE = "_adb-tls-connect._tcp";
    32	
    33	    @Test
    34	    public void android14AcceptsCanonicalServiceTypeAndUsesSequentialResolver()
    35	            throws Exception {
    36	        Context context = org.robolectric.RuntimeEnvironment.getApplication();
    37	        NsdManager nsdManager =
    38	                (NsdManager) context.getSystemService(Context.NSD_SERVICE);
    39	        ShadowNsdManager shadow = Shadows.shadowOf(nsdManager);
    40	
    41	        AndroidNsdMdnsDiscovery discovery =
    42	                new AndroidNsdMdnsDiscovery(context);
    43	
    44	        AtomicReference<List<AdbMdnsDiscovery.Endpoint>> result =
    45	                new AtomicReference<>();
    46	        AtomicReference<Throwable> failure = new AtomicReference<>();
    47	        CountDownLatch finished = new CountDownLatch(1);
    48	
    49	        Thread worker = new Thread(() -> {
    50	            try {
    51	                result.set(discovery.discoverConnectionEndpoints(
    52	                        new CancellationSignal()));
    53	            } catch (Throwable throwable) {
    54	                failure.set(throwable);
    55	            } finally {
    56	                finished.countDown();
    57	            }
    58	        });
    59	        worker.start();
    60	
    61	        NsdManager.DiscoveryListener discoveryListener =
    62	                awaitDiscoveryListener(shadow);
    63	
    64	        /*
    65	         * Android may return the canonical service type with a trailing dot.
    66	         * This must not be rejected by a literal string comparison.
    67	         */
    68	        NsdServiceInfo discovered = new NsdServiceInfo();
    69	        discovered.setServiceName("adb-test");
    70	        discovered.setServiceType(SERVICE_TYPE + ".");
    71	
    72	        discoveryListener.onServiceFound(discovered);
    73	
    74	        List<NsdManager.ResolveListener> callbacks =
    75	                shadow.getResolveListeners(discovered);
    76	        assertNotNull(callbacks);
    77	        assertEquals(1, callbacks.size());
    78	
    79	        InetAddress loopback = InetAddress.getByName("127.0.0.1");
    80	
    81	        try (ServerSocket listening = new ServerSocket()) {
    82	            listening.bind(new InetSocketAddress(loopback, 0), 1);
    83	
    84	            NsdServiceInfo resolved = new NsdServiceInfo();
    85	            resolved.setServiceName("adb-test");
    86	            resolved.setServiceType(SERVICE_TYPE + ".");
    87	            resolved.setHost(loopback);
    88	            resolved.setPort(listening.getLocalPort());
    89	
    90	            callbacks.get(0).onServiceResolved(resolved);
    91	
    92	            // End the bounded discovery window without waiting 15 seconds.
    93	            discoveryListener.onDiscoveryStopped(SERVICE_TYPE);
    94	
    95	            assertTrue("Discovery did not finish",
    96	                    finished.await(3, TimeUnit.SECONDS));
    97	            worker.join(1000);
    98	
    99	            if (failure.get() != null) {
   100	                throw new AssertionError("Discovery failed", failure.get());
   101	            }
   102	
   103	            assertNotNull(result.get());
   104	            assertEquals(1, result.get().size());
   105	            assertEquals(
   106	                    new AdbMdnsDiscovery.Endpoint(
   107	                            "127.0.0.1", listening.getLocalPort()),
   108	                    result.get().get(0));
   109	            assertTrue("Worker thread did not finish", !worker.isAlive());
   110	        }
   111	    }
   112	
   113	    private static NsdManager.DiscoveryListener awaitDiscoveryListener(
   114	            ShadowNsdManager shadow) throws InterruptedException {
   115	        long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(3);
   116	
   117	        while (System.nanoTime() < deadline) {
   118	            List<NsdManager.DiscoveryListener> listeners =
   119	                    shadow.getDiscoveryListeners(SERVICE_TYPE);
   120	            if (listeners != null && !listeners.isEmpty()) {
   121	                return listeners.get(0);
   122	            }
   123	            Thread.sleep(10);
   124	        }
   125	
   126	        throw new AssertionError("NSD discovery listener was not registered");
   127	    }
   128	}


========== FILE: ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryTest.java ==========
     1	package dev.dspaula.ext.features.network;
     2	
     3	import android.content.Context;
     4	import android.content.ContextWrapper;
     5	import android.os.CancellationSignal;
     6	import android.os.OperationCanceledException;
     7	
     8	import org.junit.Test;
     9	import org.junit.runner.RunWith;
    10	import org.robolectric.RobolectricTestRunner;
    11	import org.robolectric.annotation.Config;
    12	
    13	import java.util.List;
    14	
    15	import static org.junit.Assert.assertTrue;
    16	import static org.junit.Assert.fail;
    17	
    18	@RunWith(RobolectricTestRunner.class)
    19	@Config(sdk = 35)
    20	public class AndroidNsdMdnsDiscoveryTest {
    21	
    22	    @Test
    23	    public void endpointsUseHostAndPortForEquality() {
    24	        AdbMdnsDiscovery.Endpoint first =
    25	                new AdbMdnsDiscovery.Endpoint("192.168.1.10", 37123);
    26	        AdbMdnsDiscovery.Endpoint same =
    27	                new AdbMdnsDiscovery.Endpoint("192.168.1.10", 37123);
    28	        AdbMdnsDiscovery.Endpoint differentPort =
    29	                new AdbMdnsDiscovery.Endpoint("192.168.1.10", 37124);
    30	        AdbMdnsDiscovery.Endpoint differentHost =
    31	                new AdbMdnsDiscovery.Endpoint("192.168.1.11", 37123);
    32	
    33	        org.junit.Assert.assertEquals(first, same);
    34	        org.junit.Assert.assertEquals(first.hashCode(), same.hashCode());
    35	        org.junit.Assert.assertNotEquals(first, differentPort);
    36	        org.junit.Assert.assertNotEquals(first, differentHost);
    37	    }
    38	
    39	    @Test
    40	    public void missingNsdReturnsEmptyPairingAndConnectionResults() {
    41	        AndroidNsdMdnsDiscovery discovery =
    42	                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());
    43	
    44	        List<AdbMdnsDiscovery.Endpoint> pairing =
    45	                discovery.discoverPairingEndpoints(new CancellationSignal());
    46	        List<AdbMdnsDiscovery.Endpoint> connection =
    47	                discovery.discoverConnectionEndpoints(new CancellationSignal());
    48	
    49	        assertTrue(pairing.isEmpty());
    50	        assertTrue(connection.isEmpty());
    51	    }
    52	
    53	    @Test
    54	    public void cancellationIsPropagatedWhenNsdIsMissing() {
    55	        AndroidNsdMdnsDiscovery discovery =
    56	                new AndroidNsdMdnsDiscovery(new ContextWithoutNsd());
    57	        CancellationSignal cancellationSignal = new CancellationSignal();
    58	        cancellationSignal.cancel();
    59	
    60	        try {
    61	            discovery.discoverConnectionEndpoints(cancellationSignal);
    62	            fail("Expected OperationCanceledException");
    63	        } catch (OperationCanceledException expected) {
    64	            // Expected: cancellation takes precedence over missing NSD.
    65	        }
    66	    }
    67	
    68	    private static final class ContextWithoutNsd extends ContextWrapper {
    69	
    70	        ContextWithoutNsd() {
    71	            super(null);
    72	        }
    73	
    74	        @Override
    75	        public Context getApplicationContext() {
    76	            return this;
    77	        }
    78	
    79	        @Override
    80	        public Object getSystemService(String name) {
    81	            return null;
    82	        }
    83	    }
    84	}


========== FILE: ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryLegacyTest.java ==========
     1	package dev.dspaula.ext.features.network;
     2	
     3	import android.content.Context;
     4	import android.net.nsd.NsdManager;
     5	import android.net.nsd.NsdServiceInfo;
     6	import android.os.CancellationSignal;
     7	
     8	import org.junit.Test;
     9	import org.junit.runner.RunWith;
    10	import org.robolectric.RobolectricTestRunner;
    11	import org.robolectric.Shadows;
    12	import org.robolectric.annotation.Config;
    13	import org.robolectric.shadows.ShadowNsdManager;
    14	
    15	import java.net.InetAddress;
    16	import java.net.InetSocketAddress;
    17	import java.net.ServerSocket;
    18	import java.util.List;
    19	import java.util.concurrent.CountDownLatch;
    20	import java.util.concurrent.TimeUnit;
    21	import java.util.concurrent.atomic.AtomicReference;
    22	
    23	import static org.junit.Assert.assertEquals;
    24	import static org.junit.Assert.assertNotNull;
    25	import static org.junit.Assert.assertNotSame;
    26	import static org.junit.Assert.assertTrue;
    27	
    28	@RunWith(RobolectricTestRunner.class)
    29	@Config(sdk = 33)
    30	public class AndroidNsdMdnsDiscoveryLegacyTest {
    31	
    32	    @Test
    33	    public void legacyResolutionsAreSerializedAndQueueContinues() throws Exception {
    34	        Context context = org.robolectric.RuntimeEnvironment.getApplication();
    35	        NsdManager nsdManager =
    36	                (NsdManager) context.getSystemService(Context.NSD_SERVICE);
    37	        ShadowNsdManager shadow = Shadows.shadowOf(nsdManager);
    38	
    39	        AndroidNsdMdnsDiscovery discovery =
    40	                new AndroidNsdMdnsDiscovery(context);
    41	
    42	        AtomicReference<List<AdbMdnsDiscovery.Endpoint>> result =
    43	                new AtomicReference<>();
    44	        AtomicReference<Throwable> failure = new AtomicReference<>();
    45	        CountDownLatch finished = new CountDownLatch(1);
    46	
    47	        Thread worker = new Thread(() -> {
    48	            try {
    49	                result.set(discovery.discoverConnectionEndpoints(
    50	                        new CancellationSignal()));
    51	            } catch (Throwable throwable) {
    52	                failure.set(throwable);
    53	            } finally {
    54	                finished.countDown();
    55	            }
    56	        });
    57	        worker.start();
    58	
    59	        NsdManager.DiscoveryListener discoveryListener =
    60	                awaitDiscoveryListener(shadow);
    61	
    62	        NsdServiceInfo first = service("adb-first", false);
    63	        NsdServiceInfo second = service("adb-second", true);
    64	
    65	        discoveryListener.onServiceFound(first);
    66	        discoveryListener.onServiceFound(second);
    67	
    68	        List<NsdManager.ResolveListener> firstListeners =
    69	                shadow.getResolveListeners(first);
    70	        assertNotNull(firstListeners);
    71	        assertEquals(1, firstListeners.size());
    72	
    73	        /*
    74	         * Only the first service may be resolving. The second one must
    75	         * remain queued until the first callback finishes.
    76	         */
    77	        List<NsdManager.ResolveListener> secondBefore =
    78	                shadow.getResolveListeners(second);
    79	        assertTrue(secondBefore == null || secondBefore.isEmpty());
    80	
    81	        InetAddress loopback = InetAddress.getByName("127.0.0.1");
    82	
    83	        try (ServerSocket firstListening = new ServerSocket();
    84	             ServerSocket secondListening = new ServerSocket()) {
    85	            firstListening.bind(new InetSocketAddress(loopback, 0), 1);
    86	            secondListening.bind(new InetSocketAddress(loopback, 0), 1);
    87	
    88	            NsdManager.ResolveListener firstListener = firstListeners.get(0);
    89	
    90	            NsdServiceInfo firstResolved = service("adb-first", false);
    91	            firstResolved.setHost(loopback);
    92	            firstResolved.setPort(firstListening.getLocalPort());
    93	
    94	            firstListener.onServiceResolved(firstResolved);
    95	
    96	            List<NsdManager.ResolveListener> secondListeners =
    97	                    awaitResolveListener(shadow, second);
    98	            assertNotNull(secondListeners);
    99	            assertEquals(1, secondListeners.size());
   100	
   101	            NsdManager.ResolveListener secondListener = secondListeners.get(0);
   102	            assertNotSame(firstListener, secondListener);
   103	
   104	            NsdServiceInfo secondResolved = service("adb-second", true);
   105	            secondResolved.setHost(loopback);
   106	            secondResolved.setPort(secondListening.getLocalPort());
   107	
   108	            secondListener.onServiceResolved(secondResolved);
   109	
   110	            discoveryListener.onDiscoveryStopped(
   111	                    AdbMdnsDiscovery.SERVICE_CONNECT);
   112	
   113	            assertTrue("Discovery did not finish",
   114	                    finished.await(3, TimeUnit.SECONDS));
   115	            worker.join(1000);
   116	
   117	            if (failure.get() != null) {
   118	                throw new AssertionError("Discovery failed", failure.get());
   119	            }
   120	
   121	            assertNotNull(result.get());
   122	            assertEquals(2, result.get().size());
   123	            assertTrue(result.get().contains(
   124	                    new AdbMdnsDiscovery.Endpoint(
   125	                            "127.0.0.1", firstListening.getLocalPort())));
   126	            assertTrue(result.get().contains(
   127	                    new AdbMdnsDiscovery.Endpoint(
   128	                            "127.0.0.1", secondListening.getLocalPort())));
   129	            assertTrue("Worker thread did not finish", !worker.isAlive());
   130	        }
   131	    }
   132	
   133	    private static NsdServiceInfo service(String name, boolean canonicalType) {
   134	        NsdServiceInfo info = new NsdServiceInfo();
   135	        info.setServiceName(name);
   136	        info.setServiceType(
   137	                canonicalType
   138	                        ? AdbMdnsDiscovery.SERVICE_CONNECT + "."
   139	                        : AdbMdnsDiscovery.SERVICE_CONNECT);
   140	        return info;
   141	    }
   142	
   143	    private static NsdManager.DiscoveryListener awaitDiscoveryListener(
   144	            ShadowNsdManager shadow) throws InterruptedException {
   145	        long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(3);
   146	
   147	        while (System.nanoTime() < deadline) {
   148	            List<NsdManager.DiscoveryListener> listeners =
   149	                    shadow.getDiscoveryListeners(
   150	                            AdbMdnsDiscovery.SERVICE_CONNECT);
   151	            if (listeners != null && !listeners.isEmpty()) {
   152	                return listeners.get(0);
   153	            }
   154	            Thread.sleep(10);
   155	        }
   156	
   157	        throw new AssertionError("NSD discovery listener was not registered");
   158	    }
   159	
   160	    private static List<NsdManager.ResolveListener> awaitResolveListener(
   161	            ShadowNsdManager shadow,
   162	            NsdServiceInfo service) throws InterruptedException {
   163	        long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(3);
   164	
   165	        while (System.nanoTime() < deadline) {
   166	            List<NsdManager.ResolveListener> listeners =
   167	                    shadow.getResolveListeners(service);
   168	            if (listeners != null && !listeners.isEmpty()) {
   169	                return listeners;
   170	            }
   171	            Thread.sleep(10);
   172	        }
   173	
   174	        throw new AssertionError(
   175	                "Queued NSD service was not resolved: " + service.getServiceName());
   176	    }
   177	}


========== FILE: manager/src/main/AndroidManifest.xml ==========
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


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.annotation.SuppressLint
     4	import android.content.SharedPreferences
     5	import android.os.Build
     6	import android.security.keystore.KeyGenParameterSpec
     7	import android.security.keystore.KeyProperties
     8	import android.util.Base64
     9	import android.util.Log
    10	import androidx.annotation.RequiresApi
    11	import androidx.core.content.edit
    12	import org.bouncycastle.asn1.x500.X500Name
    13	import org.bouncycastle.asn1.x509.SubjectPublicKeyInfo
    14	import org.bouncycastle.cert.X509v3CertificateBuilder
    15	import org.bouncycastle.operator.jcajce.JcaContentSignerBuilder
    16	import rikka.core.ktx.unsafeLazy
    17	import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity
    18	import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity
    19	import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder
    20	import java.io.ByteArrayInputStream
    21	import java.math.BigInteger
    22	import java.net.Socket
    23	import java.security.*
    24	import java.security.cert.CertificateFactory
    25	import java.security.cert.X509Certificate
    26	import java.security.interfaces.RSAPrivateKey
    27	import java.security.interfaces.RSAPublicKey
    28	import java.security.spec.PKCS8EncodedKeySpec
    29	import java.security.spec.RSAKeyGenParameterSpec
    30	import java.security.spec.RSAPublicKeySpec
    31	import java.util.*
    32	import javax.crypto.Cipher
    33	import javax.crypto.KeyGenerator
    34	import javax.crypto.spec.GCMParameterSpec
    35	import javax.crypto.spec.SecretKeySpec
    36	import javax.net.ssl.SSLContext
    37	import javax.net.ssl.SSLEngine
    38	import javax.net.ssl.X509ExtendedKeyManager
    39	import javax.net.ssl.X509ExtendedTrustManager
    40	
    41	private const val TAG = "AdbKey"
    42	
    43	class AdbKey(private val adbKeyStore: AdbKeyStore, name: String) : SharedAdbIdentity, AdbTlsIdentity {
    44	
    45	    companion object {
    46	
    47	        private const val ANDROID_KEYSTORE = "AndroidKeyStore"
    48	        private const val ENCRYPTION_KEY_ALIAS = "_adbkey_encryption_key_"
    49	        private const val ENCRYPTION_MODE_KEY = "adbkey_encryption_mode"
    50	        private const val SOFTWARE_ENCRYPTION_KEY = "adbkey_software_key"
    51	        private const val MODE_KEYSTORE = "keystore"
    52	        private const val MODE_SOFTWARE = "software"
    53	        private const val TRANSFORMATION = "AES/GCM/NoPadding"
    54	
    55	        private const val IV_SIZE_IN_BYTES = 12
    56	        private const val TAG_SIZE_IN_BYTES = 16
    57	
    58	        private val PADDING = byteArrayOf(
    59	                0x00, 0x01, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    60	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    61	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    62	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    63	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    64	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    65	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    66	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    67	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    68	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    69	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    70	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    71	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    72	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    73	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    74	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1,
    75	                -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, -1, 0x00,
    76	                0x30, 0x21, 0x30, 0x09, 0x06, 0x05, 0x2b, 0x0e, 0x03, 0x02, 0x1a, 0x05, 0x00,
    77	                0x04, 0x14)
    78	    }
    79	
    80	    private val encryptionKey: Key
    81	
    82	    private val privateKey: RSAPrivateKey
    83	    private val publicKey: RSAPublicKey
    84	    private val certificate: X509Certificate
    85	
    86	    init {
    87	        this.encryptionKey = getOrCreateEncryptionKey() ?: error("Failed to generate encryption key with AndroidKeyManager.")
    88	
    89	        this.privateKey = getOrCreatePrivateKey()
    90	        this.publicKey = KeyFactory.getInstance("RSA").generatePublic(RSAPublicKeySpec(privateKey.modulus, RSAKeyGenParameterSpec.F4)) as RSAPublicKey
    91	
    92	        val signer = JcaContentSignerBuilder("SHA256withRSA").build(privateKey)
    93	        val x509Certificate = X509v3CertificateBuilder(X500Name("CN=00"),
    94	                BigInteger.ONE,
    95	                Date(0),
    96	                Date(2461449600 * 1000),
    97	                Locale.ROOT,
    98	                X500Name("CN=00"),
    99	                SubjectPublicKeyInfo.getInstance(publicKey.encoded)
   100	        ).build(signer)
   101	        this.certificate = CertificateFactory.getInstance("X.509")
   102	                .generateCertificate(ByteArrayInputStream(x509Certificate.encoded)) as X509Certificate
   103	
   104	    }
   105	
   106	    val adbPublicKey: ByteArray by unsafeLazy {
   107	        AdbPublicKeyEncoder.encode(publicKey, name)
   108	    }
   109	
   110	    private fun getOrCreateEncryptionKey(): Key {
   111	        val hasStoredIdentity = adbKeyStore.get() != null
   112	        val storedMode = adbKeyStore.getString(ENCRYPTION_MODE_KEY)
   113	
   114	        if (storedMode == MODE_KEYSTORE) {
   115	            return getAndroidKeystoreKey(createIfMissing = !hasStoredIdentity)
   116	        }
   117	        if (storedMode == MODE_SOFTWARE) {
   118	            return getSoftwareEncryptionKey(hasStoredIdentity)
   119	        }
   120	        if (storedMode != null) {
   121	            throw GeneralSecurityException("Unknown stored ADB encryption mode")
   122	        }
   123	
   124	        // Legacy Manager identities used this alias. Require the original
   125	        // key; never generate a replacement for existing ciphertext.
   126	        if (hasStoredIdentity) {
   127	            val key = getAndroidKeystoreKey(createIfMissing = false)
   128	            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
   129	            return key
   130	        }
   131	
   132	        // Only a new identity may fall back to software encryption.
   133	        val key = try {
   134	            getAndroidKeystoreKey(createIfMissing = true)
   135	        } catch (exception: Exception) {
   136	            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_SOFTWARE)
   137	            return getSoftwareEncryptionKey(hasStoredIdentity = false)
   138	        }
   139	
   140	        // Do not turn a metadata persistence failure into a software fallback.
   141	        adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
   142	        return key
   143	    }
   144	
   145	    private fun getAndroidKeystoreKey(createIfMissing: Boolean): Key {
   146	        val keyStore = KeyStore.getInstance(ANDROID_KEYSTORE)
   147	        keyStore.load(null)
   148	
   149	        val existing = keyStore.getKey(ENCRYPTION_KEY_ALIAS, null)
   150	        if (existing != null) {
   151	            if (existing !is javax.crypto.SecretKey) {
   152	                throw GeneralSecurityException("ADB encryption alias is not an AES secret key")
   153	            }
   154	            return existing
   155	        }
   156	
   157	        if (!createIfMissing) {
   158	            throw GeneralSecurityException(
   159	                "Android Keystore ADB encryption key is missing; refusing to replace the stored identity"
   160	            )
   161	        }
   162	
   163	        val parameterSpec = KeyGenParameterSpec.Builder(
   164	            ENCRYPTION_KEY_ALIAS,
   165	            KeyProperties.PURPOSE_DECRYPT or KeyProperties.PURPOSE_ENCRYPT
   166	        )
   167	            .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
   168	            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
   169	            .setKeySize(256)
   170	            .build()
   171	        val keyGenerator = KeyGenerator.getInstance(
   172	            KeyProperties.KEY_ALGORITHM_AES,
   173	            ANDROID_KEYSTORE
   174	        )
   175	        keyGenerator.init(parameterSpec)
   176	        return keyGenerator.generateKey()
   177	    }
   178	
   179	    private fun getSoftwareEncryptionKey(hasStoredIdentity: Boolean): Key {
   180	        val encoded = adbKeyStore.getString(SOFTWARE_ENCRYPTION_KEY)
   181	        if (encoded != null) {
   182	            val bytes = try {
   183	                Base64.decode(encoded, Base64.NO_WRAP)
   184	            } catch (exception: IllegalArgumentException) {
   185	                throw GeneralSecurityException("Stored software ADB encryption key is invalid", exception)
   186	            }
   187	            if (bytes.size != 32) {
   188	                bytes.fill(0)
   189	                throw GeneralSecurityException("Stored software ADB encryption key has an invalid size")
   190	            }
   191	            return try {
   192	                SecretKeySpec(bytes, "AES")
   193	            } finally {
   194	                bytes.fill(0)
   195	            }
   196	        }
   197	
   198	        if (hasStoredIdentity) {
   199	            throw GeneralSecurityException(
   200	                "Software ADB encryption key is missing; refusing to replace the stored identity"
   201	            )
   202	        }
   203	
   204	        val bytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
   205	        try {
   206	            adbKeyStore.putString(
   207	                SOFTWARE_ENCRYPTION_KEY,
   208	                Base64.encodeToString(bytes, Base64.NO_WRAP)
   209	            )
   210	            return SecretKeySpec(bytes, "AES")
   211	        } finally {
   212	            bytes.fill(0)
   213	        }
   214	    }
   215	
   216	    private fun encrypt(plaintext: ByteArray, aad: ByteArray?): ByteArray? {
   217	        if (plaintext.size > Int.MAX_VALUE - IV_SIZE_IN_BYTES - TAG_SIZE_IN_BYTES) {
   218	            return null
   219	        }
   220	        val ciphertext = ByteArray(IV_SIZE_IN_BYTES + plaintext.size + TAG_SIZE_IN_BYTES)
   221	        val cipher = Cipher.getInstance(TRANSFORMATION)
   222	        cipher.init(Cipher.ENCRYPT_MODE, encryptionKey)
   223	        cipher.updateAAD(aad)
   224	        cipher.doFinal(plaintext, 0, plaintext.size, ciphertext, IV_SIZE_IN_BYTES)
   225	        System.arraycopy(cipher.iv, 0, ciphertext, 0, IV_SIZE_IN_BYTES)
   226	        return ciphertext
   227	    }
   228	
   229	    private fun decrypt(ciphertext: ByteArray, aad: ByteArray?): ByteArray? {
   230	        if (ciphertext.size < IV_SIZE_IN_BYTES + TAG_SIZE_IN_BYTES) {
   231	            return null
   232	        }
   233	        val params = GCMParameterSpec(8 * TAG_SIZE_IN_BYTES, ciphertext, 0, IV_SIZE_IN_BYTES)
   234	        val cipher = Cipher.getInstance(TRANSFORMATION)
   235	        cipher.init(Cipher.DECRYPT_MODE, encryptionKey, params)
   236	        cipher.updateAAD(aad)
   237	        return cipher.doFinal(ciphertext, IV_SIZE_IN_BYTES, ciphertext.size - IV_SIZE_IN_BYTES)
   238	    }
   239	
   240	    private fun getOrCreatePrivateKey(): RSAPrivateKey {
   241	        var privateKey: RSAPrivateKey? = null
   242	
   243	        val aad = ByteArray(16)
   244	        "adbkey".toByteArray().copyInto(aad)
   245	
   246	        val ciphertext = adbKeyStore.get()
   247	        if (ciphertext != null) {
   248	            val plaintext = decrypt(ciphertext, aad)
   249	                ?: throw GeneralSecurityException("Stored ADB identity ciphertext is invalid")
   250	            try {
   251	                val keyFactory = KeyFactory.getInstance("RSA")
   252	                return keyFactory.generatePrivate(
   253	                    PKCS8EncodedKeySpec(plaintext)
   254	                ) as RSAPrivateKey
   255	            } catch (exception: Exception) {
   256	                throw GeneralSecurityException(
   257	                    "Stored ADB identity cannot be recovered; refusing to replace it",
   258	                    exception
   259	                )
   260	            } finally {
   261	                plaintext.fill(0)
   262	            }
   263	        }
   264	
   265	        val keyPairGenerator = KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_RSA)
   266	        keyPairGenerator.initialize(RSAKeyGenParameterSpec(2048, RSAKeyGenParameterSpec.F4))
   267	        val generated = keyPairGenerator.generateKeyPair()
   268	        val createdPrivateKey = generated.private as RSAPrivateKey
   269	        val encodedPrivateKey = createdPrivateKey.encoded
   270	        try {
   271	            val encrypted = encrypt(encodedPrivateKey, aad)
   272	                ?: throw GeneralSecurityException("Unable to encrypt the new ADB identity")
   273	            adbKeyStore.put(encrypted)
   274	        } finally {
   275	            encodedPrivateKey.fill(0)
   276	        }
   277	        return createdPrivateKey
   278	    }
   279	
   280	    override fun signToken(token: ByteArray): ByteArray = sign(token)
   281	
   282	    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey
   283	
   284	    fun sign(data: ByteArray?): ByteArray {
   285	        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
   286	        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
   287	        cipher.update(PADDING)
   288	        return cipher.doFinal(data)
   289	    }
   290	
   291	    private val keyManager
   292	        get() = object : X509ExtendedKeyManager() {
   293	            private val alias = "key"
   294	
   295	            override fun chooseClientAlias(keyTypes: Array<out String>, issuers: Array<out Principal>?, socket: Socket?): String? {
   296	                Log.d(TAG, "chooseClientAlias: keyType=${keyTypes.contentToString()}, issuers=${issuers?.contentToString()}")
   297	                for (keyType in keyTypes) {
   298	                    if (keyType == "RSA") return alias
   299	                }
   300	                return null
   301	            }
   302	
   303	            override fun getCertificateChain(alias: String?): Array<X509Certificate>? {
   304	                Log.d(TAG, "getCertificateChain: alias=$alias")
   305	                return if (alias == this.alias) arrayOf(certificate) else null
   306	            }
   307	
   308	            override fun getPrivateKey(alias: String?): PrivateKey? {
   309	                Log.d(TAG, "getPrivateKey: alias=$alias")
   310	                return if (alias == this.alias) privateKey else null
   311	            }
   312	
   313	            override fun getClientAliases(keyType: String?, issuers: Array<out Principal>?): Array<String>? {
   314	                return null
   315	            }
   316	
   317	            override fun getServerAliases(keyType: String, issuers: Array<out Principal>?): Array<String>? {
   318	                return null
   319	            }
   320	
   321	            override fun chooseServerAlias(keyType: String, issuers: Array<out Principal>?, socket: Socket?): String? {
   322	                return null
   323	            }
   324	        }
   325	
   326	
   327	    private val trustManager
   328	        get() =
   329	            @RequiresApi(Build.VERSION_CODES.R)
   330	            object : X509ExtendedTrustManager() {
   331	
   332	                @SuppressLint("TrustAllX509TrustManager")
   333	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
   334	                }
   335	
   336	                @SuppressLint("TrustAllX509TrustManager")
   337	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
   338	                }
   339	
   340	                @SuppressLint("TrustAllX509TrustManager")
   341	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?) {
   342	                }
   343	
   344	                @SuppressLint("TrustAllX509TrustManager")
   345	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
   346	                }
   347	
   348	                @SuppressLint("TrustAllX509TrustManager")
   349	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
   350	                }
   351	
   352	                @SuppressLint("TrustAllX509TrustManager")
   353	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?) {
   354	                }
   355	
   356	                override fun getAcceptedIssuers(): Array<X509Certificate> {
   357	                    return emptyArray()
   358	                }
   359	            }
   360	
   361	    @delegate:RequiresApi(Build.VERSION_CODES.R)
   362	    val sslContext: SSLContext by unsafeLazy {
   363	        val sslContext = SSLContext.getInstance("TLSv1.3")
   364	        sslContext.init(arrayOf(keyManager), arrayOf(trustManager), SecureRandom())
   365	        sslContext
   366	    }
   367	
   368	    @RequiresApi(Build.VERSION_CODES.R)
   369	    override fun getTlsContext(): SSLContext = sslContext
   370	}
   371	
   372	interface AdbKeyStore {
   373	
   374	    fun put(bytes: ByteArray)
   375	
   376	    fun get(): ByteArray?
   377	
   378	    fun getString(key: String): String?
   379	
   380	    fun putString(key: String, value: String)
   381	}
   382	
   383	class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
   384	
   385	    private val preferenceKey = "adbkey"
   386	
   387	    override fun put(bytes: ByteArray) {
   388	        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
   389	        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
   390	            throw IllegalStateException("Unable to persist encrypted ADB identity")
   391	        }
   392	    }
   393	
   394	    override fun get(): ByteArray? {
   395	        if (!preference.contains(preferenceKey)) return null
   396	        val encoded = preference.getString(preferenceKey, null)
   397	            ?: throw GeneralSecurityException("Stored ADB identity is invalid")
   398	        return Base64.decode(encoded, Base64.NO_WRAP)
   399	    }
   400	
   401	    override fun getString(key: String): String? = preference.getString(key, null)
   402	
   403	    override fun putString(key: String, value: String) {
   404	        if (!preference.edit().putString(key, value).commit()) {
   405	            throw IllegalStateException("Unable to persist ADB identity metadata")
   406	        }
   407	    }
   408	}


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt ==========
     1	package moe.shizuku.manager.adb
     2	
     3	import android.app.AppOpsManager
     4	import android.app.ForegroundServiceStartNotAllowedException
     5	import android.app.NotificationManager
     6	import android.content.ActivityNotFoundException
     7	import android.content.Intent
     8	import android.os.Build
     9	import android.os.Bundle
    10	import android.provider.Settings
    11	import android.util.Log
    12	import android.widget.Toast
    13	import androidx.annotation.RequiresApi
    14	import androidx.core.view.isGone
    15	import androidx.core.view.isVisible
    16	import moe.shizuku.manager.AppConstants
    17	import moe.shizuku.manager.app.AppBarActivity
    18	import moe.shizuku.manager.databinding.AdbPairingTutorialActivityBinding
    19	import rikka.compatibility.DeviceCompatibility
    20	
    21	@RequiresApi(Build.VERSION_CODES.R)
    22	class AdbPairingTutorialActivity : AppBarActivity() {
    23	
    24	    private lateinit var binding: AdbPairingTutorialActivityBinding
    25	
    26	    private var notificationEnabled: Boolean = false
    27	
    28	    override fun onCreate(savedInstanceState: Bundle?) {
    29	        super.onCreate(savedInstanceState)
    30	        val context = this
    31	
    32	        binding = AdbPairingTutorialActivityBinding.inflate(layoutInflater)
    33	        setContentView(binding.root)
    34	        supportActionBar?.setDisplayHomeAsUpEnabled(true)
    35	
    36	        notificationEnabled = isNotificationEnabled()
    37	
    38	        if (notificationEnabled) {
    39	            startPairingService()
    40	        }
    41	
    42	        binding.apply {
    43	            syncNotificationEnabled()
    44	
    45	            if (DeviceCompatibility.isMiui()) {
    46	                miui.isVisible = true
    47	            }
    48	
    49	            developerOptions.setOnClickListener {
    50	                val intent = Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS)
    51	                intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
    52	                intent.putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
    53	                try {
    54	                    context.startActivity(intent)
    55	                } catch (e: ActivityNotFoundException) {
    56	                }
    57	            }
    58	
    59	            notificationOptions.setOnClickListener {
    60	                val intent = Intent(Settings.ACTION_APP_NOTIFICATION_SETTINGS)
    61	                intent.putExtra(Settings.EXTRA_APP_PACKAGE, context.packageName)
    62	                try {
    63	                    context.startActivity(intent)
    64	                } catch (e: ActivityNotFoundException) {
    65	                }
    66	            }
    67	        }
    68	    }
    69	
    70	    private fun syncNotificationEnabled() {
    71	        binding.apply {
    72	            step1.isVisible = notificationEnabled
    73	            step2.isVisible = notificationEnabled
    74	            step3.isVisible = notificationEnabled
    75	            network.isVisible = notificationEnabled
    76	            notification.isVisible = notificationEnabled
    77	            notificationDisabled.isGone = notificationEnabled
    78	        }
    79	    }
    80	
    81	    private fun isNotificationEnabled(): Boolean {
    82	        val context = this
    83	
    84	        val nm = context.getSystemService(NotificationManager::class.java)
    85	        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
    86	        return nm.areNotificationsEnabled() &&
    87	                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
    88	    }
    89	
    90	    override fun onResume() {
    91	        super.onResume()
    92	
    93	        val newNotificationEnabled = isNotificationEnabled()
    94	        if (newNotificationEnabled != notificationEnabled) {
    95	            notificationEnabled = newNotificationEnabled
    96	            syncNotificationEnabled()
    97	
    98	            if (newNotificationEnabled) {
    99	                startPairingService()
   100	            }
   101	        }
   102	    }
   103	
   104	    private fun startPairingService() {
   105	        val intent = AdbPairingService.startIntent(this)
   106	        try {
   107	            startForegroundService(intent)
   108	        } catch (e: Throwable) {
   109	            Log.e(AppConstants.TAG, "startForegroundService", e)
   110	
   111	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
   112	                && e is ForegroundServiceStartNotAllowedException
   113	            ) {
   114	                val mode = getSystemService(AppOpsManager::class.java)
   115	                    .noteOpNoThrow("android:start_foreground", android.os.Process.myUid(), packageName, null, null)
   116	                if (mode == AppOpsManager.MODE_ERRORED) {
   117	                    Toast.makeText(this, "OP_START_FOREGROUND is denied. What are you doing?", Toast.LENGTH_LONG).show()
   118	                }
   119	                startService(intent)
   120	            }
   121	        }
   122	    }
   123	}


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt ==========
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


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt ==========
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


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt ==========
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


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt ==========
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


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt ==========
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


========== FILE: manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt ==========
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


========== FILE: ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java ==========
     1	package dev.dspaula.ext.features.autostart;
     2	
     3	import org.junit.Test;
     4	
     5	import static org.junit.Assert.*;
     6	
     7	public class AutostartExecutionGateTest {
     8	
     9	    @Test
    10	    public void externalBinderPreventsPendingOperation() {
    11	        AutostartExecutionGate gate = new AutostartExecutionGate();
    12	
    13	        assertTrue(gate.markExternalBinderAvailable());
    14	        assertEquals(
    15	                AutostartExecutionGate.Decision.EXTERNAL_BINDER_AVAILABLE,
    16	                gate.tryBeginOperation());
    17	        assertFalse(gate.isOperationRunning());
    18	    }
    19	
    20	    @Test
    21	    public void externalBinderDoesNotInterruptRunningOperation() {
    22	        AutostartExecutionGate gate = new AutostartExecutionGate();
    23	
    24	        assertEquals(
    25	                AutostartExecutionGate.Decision.START,
    26	                gate.tryBeginOperation());
    27	
    28	        assertFalse(gate.markExternalBinderAvailable());
    29	        assertTrue(gate.isOperationRunning());
    30	        assertFalse(gate.isExternalBinderAvailable());
    31	
    32	        gate.finishOperation();
    33	
    34	        assertEquals(
    35	                AutostartExecutionGate.Decision.START,
    36	                gate.tryBeginOperation());
    37	        gate.finishOperation();
    38	    }
    39	
    40	    @Test
    41	    public void onlyOneOperationCanRunAtATime() {
    42	        AutostartExecutionGate gate = new AutostartExecutionGate();
    43	
    44	        assertEquals(
    45	                AutostartExecutionGate.Decision.START,
    46	                gate.tryBeginOperation());
    47	        assertEquals(
    48	                AutostartExecutionGate.Decision.OPERATION_IN_PROGRESS,
    49	                gate.tryBeginOperation());
    50	
    51	        gate.finishOperation();
    52	
    53	        assertEquals(
    54	                AutostartExecutionGate.Decision.START,
    55	                gate.tryBeginOperation());
    56	        gate.finishOperation();
    57	    }
    58	
    59	    @Test
    60	    public void explicitStartCanClearExternalBinderState() {
    61	        AutostartExecutionGate gate = new AutostartExecutionGate();
    62	
    63	        assertTrue(gate.markExternalBinderAvailable());
    64	        gate.clearExternalBinderAvailable();
    65	
    66	        assertEquals(
    67	                AutostartExecutionGate.Decision.START,
    68	                gate.tryBeginOperation());
    69	        gate.finishOperation();
    70	    }
    71	}


========== FILE: ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java ==========
     1	package dev.dspaula.ext.features.autostart;
     2	
     3	import android.content.Context;
     4	import android.content.SharedPreferences;
     5	
     6	import org.junit.Before;
     7	import org.junit.Test;
     8	import org.junit.runner.RunWith;
     9	import org.robolectric.RobolectricTestRunner;
    10	import org.robolectric.RuntimeEnvironment;
    11	import org.robolectric.annotation.Config;
    12	
    13	import static org.junit.Assert.assertEquals;
    14	import static org.junit.Assert.assertFalse;
    15	import static org.junit.Assert.assertTrue;
    16	import static org.junit.Assert.fail;
    17	
    18	@RunWith(RobolectricTestRunner.class)
    19	@Config(sdk = 35)
    20	public class SharedPreferencesAutostartPreferencesTest {
    21	
    22	    private SharedPreferencesAutostartPreferences preferences;
    23	    private SharedPreferences storage;
    24	
    25	    @Before
    26	    public void setUp() {
    27	        Context context = RuntimeEnvironment.getApplication();
    28	        storage = context.getSharedPreferences(
    29	                SharedPreferencesAutostartPreferences.PREFERENCES_NAME,
    30	                Context.MODE_PRIVATE);
    31	        storage.edit().clear().commit();
    32	
    33	        preferences = new SharedPreferencesAutostartPreferences(storage);
    34	    }
    35	
    36	    @Test
    37	    public void defaultsToDisabledWithoutManualStop() {
    38	        assertFalse(preferences.isAutostartEnabled());
    39	        assertEquals(0L, preferences.getManualStopAtMillis());
    40	    }
    41	
    42	    @Test
    43	    public void enablingAutostartClearsManualStopAtomically() {
    44	        preferences.recordManualStop(123456L);
    45	
    46	        preferences.setAutostartEnabled(true);
    47	
    48	        assertTrue(preferences.isAutostartEnabled());
    49	        assertEquals(0L, preferences.getManualStopAtMillis());
    50	    }
    51	
    52	    @Test
    53	    public void disablingAutostartDoesNotCreateOrClearManualStop() {
    54	        preferences.recordManualStop(123456L);
    55	
    56	        preferences.setAutostartEnabled(false);
    57	
    58	        assertFalse(preferences.isAutostartEnabled());
    59	        assertEquals(123456L, preferences.getManualStopAtMillis());
    60	    }
    61	
    62	    @Test
    63	    public void recordsAndClearsManualStop() {
    64	        preferences.recordManualStop(987654L);
    65	        assertEquals(987654L, preferences.getManualStopAtMillis());
    66	
    67	        preferences.clearManualStop();
    68	
    69	        assertEquals(0L, preferences.getManualStopAtMillis());
    70	    }
    71	
    72	    @Test
    73	    public void rejectsNonPositiveManualStopTimestamp() {
    74	        for (long timestamp : new long[]{0L, -1L}) {
    75	            try {
    76	                preferences.recordManualStop(timestamp);
    77	                fail("Expected IllegalArgumentException");
    78	            } catch (IllegalArgumentException expected) {
    79	                // Expected.
    80	            }
    81	        }
    82	    }
    83	
    84	    @Test
    85	    public void persistsValuesAcrossInstances() {
    86	        preferences.setAutostartEnabled(true);
    87	        preferences.recordManualStop(456789L);
    88	
    89	        SharedPreferencesAutostartPreferences restored =
    90	                new SharedPreferencesAutostartPreferences(storage);
    91	
    92	        assertTrue(restored.isAutostartEnabled());
    93	        assertEquals(456789L, restored.getManualStopAtMillis());
    94	    }
    95	}


========== FILE: ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java ==========
     1	package dev.dspaula.ext.features.autostart;
     2	
     3	import android.content.Context;
     4	
     5	import androidx.work.BackoffPolicy;
     6	import androidx.work.WorkInfo;
     7	import androidx.work.WorkManager;
     8	import androidx.work.Worker;
     9	import androidx.work.WorkerParameters;
    10	import androidx.work.testing.WorkManagerTestInitHelper;
    11	
    12	import org.junit.After;
    13	import org.junit.Before;
    14	import org.junit.Test;
    15	import org.junit.runner.RunWith;
    16	import org.robolectric.RobolectricTestRunner;
    17	import org.robolectric.RuntimeEnvironment;
    18	import org.robolectric.annotation.Config;
    19	
    20	import java.util.List;
    21	import java.util.UUID;
    22	import java.util.concurrent.TimeUnit;
    23	
    24	import static org.junit.Assert.*;
    25	
    26	@RunWith(RobolectricTestRunner.class)
    27	@Config(sdk = 35)
    28	public class WorkManagerAutostartSchedulerTest {
    29	
    30	    private Context context;
    31	    private WorkManager workManager;
    32	    private WorkManagerAutostartScheduler scheduler;
    33	
    34	    public static class TestWorker extends Worker {
    35	        public TestWorker(Context context, WorkerParameters parameters) {
    36	            super(context, parameters);
    37	        }
    38	
    39	        @Override
    40	        public Result doWork() {
    41	            return Result.retry();
    42	        }
    43	    }
    44	
    45	    @Before
    46	    public void setUp() {
    47	        context = RuntimeEnvironment.getApplication();
    48	        WorkManagerTestInitHelper.initializeTestWorkManager(context);
    49	        workManager = WorkManager.getInstance(context);
    50	        scheduler = new WorkManagerAutostartScheduler(
    51	                context, TestWorker.class);
    52	    }
    53	
    54	    @After
    55	    public void tearDown() throws Exception {
    56	        if (workManager != null) {
    57	            try {
    58	                workManager.cancelAllWork().getResult().get(5, TimeUnit.SECONDS);
    59	            } finally {
    60	                WorkManagerTestInitHelper.closeWorkDatabase();
    61	            }
    62	        }
    63	    }
    64	
    65	    private List<WorkInfo> uniqueWork() throws Exception {
    66	        return workManager.getWorkInfosForUniqueWork(
    67	                AutostartPolicy.UNIQUE_WORK_NAME).get(5, TimeUnit.SECONDS);
    68	    }
    69	
    70	    @Test
    71	    public void keepDoesNotReplaceExistingUniqueWork() throws Exception {
    72	        scheduler.enqueueUniqueStart();
    73	        List<WorkInfo> first = uniqueWork();
    74	        assertEquals(1, first.size());
    75	        UUID originalId = first.get(0).getId();
    76	
    77	        scheduler.enqueueUniqueStart();
    78	        List<WorkInfo> second = uniqueWork();
    79	
    80	        assertEquals(1, second.size());
    81	        assertEquals(originalId, second.get(0).getId());
    82	    }
    83	
    84	    @Test
    85	    public void replaceCreatesNewUniqueWork() throws Exception {
    86	        scheduler.enqueueUniqueStart();
    87	
    88	        List<WorkInfo> first = uniqueWork();
    89	        assertEquals(1, first.size());
    90	        UUID originalId = first.get(0).getId();
    91	
    92	        scheduler.enqueueExplicitStart();
    93	
    94	        List<WorkInfo> replaced = uniqueWork();
    95	
    96	        assertEquals("REPLACE debe dejar una sola cadena de trabajo",
    97	                1, replaced.size());
    98	        assertNotEquals("REPLACE debe generar un nuevo trabajo",
    99	                originalId, replaced.get(0).getId());
   100	    }
   101	
   102	    @Test
   103	    public void cancelPendingStartCancelsUniqueWork() throws Exception {
   104	        scheduler.enqueueUniqueStart();
   105	        scheduler.cancelPendingStart();
   106	
   107	        List<WorkInfo> infos = uniqueWork();
   108	
   109	        assertFalse(infos.isEmpty());
   110	        assertTrue(infos.stream().allMatch(
   111	                info -> info.getState() == WorkInfo.State.CANCELLED));
   112	    }
   113	
   114	    @Test
   115	    public void requestUsesExponentialBackoffStartingAtOneMinute() {
   116	        androidx.work.OneTimeWorkRequest request =
   117	                WorkManagerAutostartScheduler.createRequest(TestWorker.class);
   118	
   119	        assertEquals(BackoffPolicy.EXPONENTIAL,
   120	                request.getWorkSpec().backoffPolicy);
   121	        assertEquals(60_000L,
   122	                request.getWorkSpec().backoffDelayDuration);
   123	        assertEquals(AutostartPolicy.retryDelayMillis(0),
   124	                request.getWorkSpec().backoffDelayDuration);
   125	    }
   126	}


========== FILE: ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java ==========
     1	package dev.dspaula.ext.features.autostart;
     2	
     3	import android.content.Context;
     4	import android.os.CancellationSignal;
     5	
     6	import androidx.annotation.NonNull;
     7	import androidx.work.Configuration;
     8	import androidx.work.OneTimeWorkRequest;
     9	import androidx.work.WorkInfo;
    10	import androidx.work.WorkManager;
    11	import androidx.work.testing.WorkManagerTestInitHelper;
    12	
    13	import org.junit.After;
    14	import org.junit.Before;
    15	import org.junit.Test;
    16	import org.junit.runner.RunWith;
    17	import org.robolectric.RobolectricTestRunner;
    18	import org.robolectric.RuntimeEnvironment;
    19	import org.robolectric.annotation.Config;
    20	
    21	import java.util.UUID;
    22	import java.util.concurrent.CountDownLatch;
    23	import java.util.concurrent.TimeUnit;
    24	
    25	import dev.dspaula.ext.core.start.StartResult;
    26	import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
    27	
    28	import static org.junit.Assert.*;
    29	
    30	@RunWith(RobolectricTestRunner.class)
    31	@Config(sdk = 35)
    32	public class AutostartWorkerIntegrationTest {
    33	
    34	    private Context context;
    35	    private WorkManager workManager;
    36	
    37	    @Before
    38	    public void setUp() {
    39	        context = RuntimeEnvironment.getApplication();
    40	    }
    41	
    42	    private void initialize(ShizukuStartOperation operation) {
    43	        AutostartWorkerFactory factory = new AutostartWorkerFactory(
    44	                () -> operation);
    45	
    46	        Configuration configuration = new Configuration.Builder()
    47	                .setWorkerFactory(factory)
    48	                .build();
    49	
    50	        WorkManagerTestInitHelper.initializeTestWorkManager(
    51	                context,
    52	                configuration,
    53	                WorkManagerTestInitHelper.ExecutorsMode.LEGACY_OVERRIDE_WITH_SYNCHRONOUS_EXECUTORS);
    54	
    55	        workManager = WorkManager.getInstance(context);
    56	    }
    57	
    58	    @After
    59	    public void tearDown() throws Exception {
    60	        if (workManager != null) {
    61	            workManager.cancelAllWork()
    62	                    .getResult()
    63	                    .get(10, TimeUnit.SECONDS);
    64	            WorkManagerTestInitHelper.closeWorkDatabase();
    65	        }
    66	    }
    67	
    68	    private WorkInfo awaitTerminalState(UUID id) throws Exception {
    69	        long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(10);
    70	
    71	        while (System.nanoTime() < deadline) {
    72	            WorkInfo info = workManager.getWorkInfoById(id)
    73	                    .get(2, TimeUnit.SECONDS);
    74	
    75	            if (info != null && info.getState().isFinished()) {
    76	                return info;
    77	            }
    78	
    79	            Thread.sleep(20);
    80	        }
    81	
    82	        fail("El Worker no alcanzó un estado terminal dentro del límite");
    83	        throw new AssertionError("Unreachable");
    84	    }
    85	
    86	    @Test
    87	    public void operationCancellationProducesCancelledWorkState()
    88	            throws Exception {
    89	        initialize(signal -> StartResult.cancelled());
    90	
    91	        OneTimeWorkRequest request =
    92	                new OneTimeWorkRequest.Builder(AutostartWorker.class).build();
    93	
    94	        workManager.enqueue(request).getResult().get(5, TimeUnit.SECONDS);
    95	
    96	        WorkInfo result = awaitTerminalState(request.getId());
    97	
    98	        assertEquals(WorkInfo.State.CANCELLED, result.getState());
    99	    }
   100	
   101	    @Test
   102	    public void externalCancellationPropagatesToOperationSignal()
   103	            throws Exception {
   104	        CountDownLatch operationStarted = new CountDownLatch(1);
   105	        CountDownLatch signalCancelled = new CountDownLatch(1);
   106	
   107	        ShizukuStartOperation operation = signal -> {
   108	            operationStarted.countDown();
   109	
   110	            while (!signal.isCanceled()) {
   111	                try {
   112	                    Thread.sleep(10);
   113	                } catch (InterruptedException exception) {
   114	                    Thread.currentThread().interrupt();
   115	                    break;
   116	                }
   117	            }
   118	
   119	            if (signal.isCanceled()) {
   120	                signalCancelled.countDown();
   121	            }
   122	
   123	            return StartResult.cancelled();
   124	        };
   125	
   126	        initialize(operation);
   127	
   128	        OneTimeWorkRequest request =
   129	                new OneTimeWorkRequest.Builder(AutostartWorker.class).build();
   130	
   131	        workManager.enqueue(request).getResult().get(5, TimeUnit.SECONDS);
   132	
   133	        assertTrue("La operación no comenzó",
   134	                operationStarted.await(5, TimeUnit.SECONDS));
   135	
   136	        workManager.cancelWorkById(request.getId())
   137	                .getResult()
   138	                .get(5, TimeUnit.SECONDS);
   139	
   140	        assertTrue("onStopped() no propagó CancellationSignal",
   141	                signalCancelled.await(5, TimeUnit.SECONDS));
   142	
   143	        WorkInfo result = awaitTerminalState(request.getId());
   144	
   145	        assertEquals(WorkInfo.State.CANCELLED, result.getState());
   146	    }
   147	}


========== FILE: ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java ==========
     1	package dev.dspaula.ext.features.autostart;
     2	
     3	import org.junit.Before;
     4	import org.junit.Test;
     5	
     6	import static org.junit.Assert.*;
     7	
     8	public class AutostartControllerTest {
     9	
    10	    private FakePreferences preferences;
    11	    private FakeScheduler scheduler;
    12	    private FakeComponentController componentController;
    13	    private AutostartController controller;
    14	
    15	    @Before
    16	    public void setUp() {
    17	        preferences = new FakePreferences();
    18	        scheduler = new FakeScheduler();
    19	        componentController = new FakeComponentController();
    20	        controller = new AutostartController(
    21	                preferences, scheduler, new AutostartExecutionGate(),
    22	                componentController);
    23	    }
    24	
    25	    @Test
    26	    public void bootBeforeUserUnlockDoesNotSchedule() {
    27	        preferences.enabled = true;
    28	
    29	        controller.onBootCompleted(false);
    30	
    31	        assertEquals(0, scheduler.uniqueEnqueues);
    32	    }
    33	
    34	    @Test
    35	    public void unlockedBootSchedulesWhenEnabledWithoutManualStop() {
    36	        preferences.enabled = true;
    37	
    38	        controller.onBootCompleted(true);
    39	
    40	        assertEquals(1, scheduler.uniqueEnqueues);
    41	    }
    42	
    43	    @Test
    44	    public void manualStopSuppressesBootScheduling() {
    45	        preferences.enabled = true;
    46	        preferences.manualStopAt = 123456L;
    47	
    48	        controller.onBootCompleted(true);
    49	
    50	        assertEquals(0, scheduler.uniqueEnqueues);
    51	    }
    52	
    53	    @Test
    54	    public void disabledAutostartDoesNotScheduleAfterBoot() {
    55	        preferences.enabled = false;
    56	
    57	        controller.onBootCompleted(true);
    58	
    59	        assertEquals(0, scheduler.uniqueEnqueues);
    60	    }
    61	
    62	    @Test
    63	    public void disablingAutostartCancelsPendingWork() {
    64	        controller.setAutostartEnabled(false, true);
    65	
    66	        assertFalse(preferences.enabled);
    67	        assertEquals(1, scheduler.cancellations);
    68	        assertEquals(0, scheduler.uniqueEnqueues);
    69	    }
    70	
    71	    @Test
    72	    public void enablingAutostartAfterUnlockSchedulesWork() {
    73	        preferences.manualStopAt = 123456L;
    74	
    75	        controller.setAutostartEnabled(true, true);
    76	
    77	        assertTrue(preferences.enabled);
    78	        assertEquals(0L, preferences.manualStopAt);
    79	        assertEquals(1, scheduler.uniqueEnqueues);
    80	    }
    81	
    82	    @Test
    83	    public void explicitStartClearsManualStopAndReplacesWork() {
    84	        preferences.manualStopAt = 123456L;
    85	
    86	        controller.onExplicitStart();
    87	
    88	        assertEquals(0L, preferences.manualStopAt);
    89	        assertEquals(1, scheduler.explicitEnqueues);
    90	    }
    91	
    92	    @Test
    93	    public void manualStopPersistsTimestampAndCancelsWork() {
    94	        controller.onManualStop(987654L);
    95	
    96	        assertEquals(987654L, preferences.manualStopAt);
    97	        assertEquals(1, scheduler.cancellations);
    98	    }
    99	
   100	    @Test
   101	    public void externalBinderClearsManualStopAndCancelsPendingWorkWhenNoOperationIsRunning() {
   102	        AutostartExecutionGate gate = new AutostartExecutionGate();
   103	        AutostartController sharedController =
   104	                new AutostartController(preferences, scheduler, gate);
   105	        preferences.manualStopAt = 123456L;
   106	
   107	        sharedController.onBinderAvailableExternally();
   108	
   109	        assertEquals(0L, preferences.manualStopAt);
   110	        assertEquals(1, scheduler.cancellations);
   111	        assertTrue(gate.isExternalBinderAvailable());
   112	    }
   113	
   114	    @Test
   115	    public void externalBinderClearsManualStopWithoutCancelingOwnRunningOperation() {
   116	        AutostartExecutionGate gate = new AutostartExecutionGate();
   117	        AutostartController sharedController =
   118	                new AutostartController(preferences, scheduler, gate);
   119	        preferences.manualStopAt = 123456L;
   120	
   121	        assertEquals(
   122	                AutostartExecutionGate.Decision.START,
   123	                gate.tryBeginOperation());
   124	
   125	        sharedController.onBinderAvailableExternally();
   126	
   127	        assertEquals(0L, preferences.manualStopAt);
   128	        assertEquals(0, scheduler.cancellations);
   129	        assertTrue(gate.isOperationRunning());
   130	
   131	        gate.finishOperation();
   132	    }
   133	
   134	    @Test
   135	    public void failedManualStopClearsOnlySuppression() {
   136	        AutostartExecutionGate gate = new AutostartExecutionGate();
   137	        AutostartController sharedController = new AutostartController(
   138	                preferences, scheduler, gate, componentController);
   139	        preferences.manualStopAt = 123456L;
   140	        assertTrue(gate.markExternalBinderAvailable());
   141	
   142	        sharedController.onManualStop(987654L);
   143	        sharedController.onManualStopRequestFailed();
   144	
   145	        assertEquals(0L, preferences.manualStopAt);
   146	        assertTrue(gate.isExternalBinderAvailable());
   147	        assertEquals(1, scheduler.cancellations);
   148	        assertEquals(0, scheduler.uniqueEnqueues);
   149	        assertEquals(0, scheduler.explicitEnqueues);
   150	    }
   151	
   152	    @Test
   153	    public void manualStopRejectsNonPositiveTimestamp() {
   154	        assertThrows(
   155	                IllegalArgumentException.class,
   156	                () -> controller.onManualStop(0L));
   157	
   158	        assertEquals(0L, preferences.manualStopAt);
   159	        assertEquals(0, scheduler.cancellations);
   160	    }
   161	
   162	    @Test
   163	    public void reconcileComponentStateRestoresPersistedPreference() {
   164	        preferences.enabled = true;
   165	        controller.reconcileComponentState();
   166	        assertTrue(componentController.lastEnabled);
   167	        assertEquals(1, componentController.calls);
   168	    }
   169	
   170	    @Test
   171	    public void reconcileComponentStateDisablesReceiverWhenPreferenceIsOff() {
   172	        preferences.enabled = false;
   173	        controller.reconcileComponentState();
   174	        assertFalse(componentController.lastEnabled);
   175	        assertEquals(1, componentController.calls);
   176	    }
   177	
   178	    @Test
   179	    public void enablingBeforeUserUnlockDoesNotScheduleWork() {
   180	        preferences.manualStopAt = 123456L;
   181	        controller.setAutostartEnabled(true, false);
   182	        assertTrue(preferences.enabled);
   183	        assertEquals(0L, preferences.manualStopAt);
   184	        assertTrue(componentController.lastEnabled);
   185	        assertEquals(0, scheduler.uniqueEnqueues);
   186	    }
   187	
   188	    @Test
   189	    public void manualStartClearsSuppressionAndExternalBinderState() {
   190	        AutostartExecutionGate gate = new AutostartExecutionGate();
   191	        AutostartController sharedController = new AutostartController(
   192	                preferences, scheduler, gate, componentController);
   193	        preferences.manualStopAt = 123456L;
   194	        assertTrue(gate.markExternalBinderAvailable());
   195	
   196	        sharedController.onManualStartRequested();
   197	
   198	        assertEquals(0L, preferences.manualStopAt);
   199	        assertFalse(gate.isExternalBinderAvailable());
   200	        assertEquals(1, scheduler.cancellations);
   201	        assertEquals(0, scheduler.uniqueEnqueues);
   202	        assertEquals(0, scheduler.explicitEnqueues);
   203	    }
   204	
   205	    @Test
   206	    public void enabledStateReflectsPersistedPreference() {
   207	        preferences.enabled = true;
   208	        assertTrue(controller.isAutostartEnabled());
   209	        preferences.enabled = false;
   210	        assertFalse(controller.isAutostartEnabled());
   211	    }
   212	
   213	    @Test
   214	    public void enablingAutostartUpdatesReceiverEvenWhenUserIsLocked() {
   215	        controller.setAutostartEnabled(true, false);
   216	        assertTrue(componentController.lastEnabled);
   217	        assertEquals(1, componentController.calls);
   218	    }
   219	
   220	    private static final class FakeComponentController
   221	            implements AutostartComponentController {
   222	        boolean lastEnabled;
   223	        int calls;
   224	
   225	        @Override
   226	        public void setEnabled(boolean enabled) {
   227	            lastEnabled = enabled;
   228	            calls++;
   229	        }
   230	    }
   231	
   232	    private static final class FakePreferences
   233	            implements AutostartPreferences {
   234	
   235	        boolean enabled;
   236	        long manualStopAt;
   237	
   238	        @Override
   239	        public boolean isAutostartEnabled() {
   240	            return enabled;
   241	        }
   242	
   243	        @Override
   244	        public void setAutostartEnabled(boolean enabled) {
   245	            this.enabled = enabled;
   246	            if (enabled) {
   247	                manualStopAt = 0L;
   248	            }
   249	        }
   250	
   251	        @Override
   252	        public long getManualStopAtMillis() {
   253	            return manualStopAt;
   254	        }
   255	
   256	        @Override
   257	        public void recordManualStop(long timestampMillis) {
   258	            if (timestampMillis <= 0L) {
   259	                throw new IllegalArgumentException();
   260	            }
   261	            manualStopAt = timestampMillis;
   262	        }
   263	
   264	        @Override
   265	        public void clearManualStop() {
   266	            manualStopAt = 0L;
   267	        }
   268	    }
   269	
   270	    private static final class FakeScheduler
   271	            implements AutostartScheduler {
   272	
   273	        int uniqueEnqueues;
   274	        int explicitEnqueues;
   275	        int cancellations;
   276	
   277	        @Override
   278	        public void enqueueUniqueStart() {
   279	            uniqueEnqueues++;
   280	        }
   281	
   282	        @Override
   283	        public void enqueueExplicitStart() {
   284	            explicitEnqueues++;
   285	        }
   286	
   287	        @Override
   288	        public void cancelPendingStart() {
   289	            cancellations++;
   290	        }
   291	    }
   292	}


========== FILE: ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java ==========
     1	package dev.dspaula.ext.features.autostart;
     2	
     3	import androidx.work.ListenableWorker;
     4	
     5	import org.junit.Test;
     6	
     7	import dev.dspaula.ext.core.result.OperationError;
     8	import dev.dspaula.ext.core.start.StartResult;
     9	
    10	import static org.junit.Assert.assertEquals;
    11	import static org.junit.Assert.assertThrows;
    12	
    13	public class AutostartWorkerTest {
    14	
    15	    @Test
    16	    public void startedAndAlreadyRunningReturnSuccess() {
    17	        assertEquals(
    18	                "Success",
    19	                AutostartWorker.mapResult(StartResult.started(), 0)
    20	                        .getClass().getSimpleName());
    21	
    22	        assertEquals(
    23	                "Success",
    24	                AutostartWorker.mapResult(StartResult.alreadyRunning(), 0)
    25	                        .getClass().getSimpleName());
    26	    }
    27	
    28	    @Test
    29	    public void retryableFailureRetriesOnlyFiveTimes() {
    30	        OperationError error = new OperationError(
    31	                "ADB_UNAVAILABLE",
    32	                "ADB endpoint is unavailable");
    33	
    34	        StartResult retryable = StartResult.retryableFailure(error);
    35	
    36	        for (int attempt = 0; attempt < AutostartPolicy.MAX_RETRIES; attempt++) {
    37	            ListenableWorker.Result result =
    38	                    AutostartWorker.mapResult(retryable, attempt);
    39	
    40	            assertEquals(
    41	                    "Retry at attempt " + attempt,
    42	                    "Retry",
    43	                    result.getClass().getSimpleName());
    44	        }
    45	
    46	        ListenableWorker.Result exhausted =
    47	                AutostartWorker.mapResult(
    48	                        retryable,
    49	                        AutostartPolicy.MAX_RETRIES);
    50	
    51	        assertEquals("Failure", exhausted.getClass().getSimpleName());
    52	        assertEquals(
    53	                "ADB_UNAVAILABLE",
    54	                exhausted.getOutputData().getString(
    55	                        AutostartWorker.OUTPUT_ERROR_CODE));
    56	        assertEquals(
    57	                "ADB endpoint is unavailable",
    58	                exhausted.getOutputData().getString(
    59	                        AutostartWorker.OUTPUT_ERROR_MESSAGE));
    60	    }
    61	
    62	    @Test
    63	    public void permanentFailurePreservesErrorDetails() {
    64	        StartResult permanent = StartResult.permanentFailure(
    65	                new OperationError("INVALID_CONFIGURATION", "Invalid ADB configuration"));
    66	
    67	        ListenableWorker.Result result =
    68	                AutostartWorker.mapResult(permanent, 0);
    69	
    70	        assertEquals("Failure", result.getClass().getSimpleName());
    71	        assertEquals(
    72	                "INVALID_CONFIGURATION",
    73	                result.getOutputData().getString(
    74	                        AutostartWorker.OUTPUT_ERROR_CODE));
    75	        assertEquals(
    76	                "Invalid ADB configuration",
    77	                result.getOutputData().getString(
    78	                        AutostartWorker.OUTPUT_ERROR_MESSAGE));
    79	    }
    80	
    81	    @Test
    82	    public void cancelledMustNotBecomeAnOrdinaryWorkerResult() {
    83	        assertThrows(
    84	                IllegalArgumentException.class,
    85	                () -> AutostartWorker.mapResult(
    86	                        StartResult.cancelled(),
    87	                        0));
    88	    }
    89	}


========== FILE: manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt ==========
     1	package moe.shizuku.manager.receiver
     2	
     3	import android.Manifest.permission.WRITE_SECURE_SETTINGS
     4	import android.content.BroadcastReceiver
     5	import android.content.Context
     6	import android.content.Intent
     7	import android.content.pm.PackageManager
     8	import android.os.Build
     9	import android.provider.Settings
    10	import android.util.Log
    11	import androidx.annotation.RequiresApi
    12	import com.topjohnwu.superuser.Shell
    13	import kotlinx.coroutines.CoroutineScope
    14	import kotlinx.coroutines.Dispatchers
    15	import kotlinx.coroutines.launch
    16	import moe.shizuku.manager.AppConstants
    17	import moe.shizuku.manager.ShizukuSettings
    18	import moe.shizuku.manager.ShizukuSettings.LaunchMethod
    19	import moe.shizuku.manager.adb.AdbClient
    20	import moe.shizuku.manager.adb.AdbMdns
    21	import moe.shizuku.manager.starter.Starter
    22	import moe.shizuku.manager.utils.UserHandleCompat
    23	import rikka.shizuku.Shizuku
    24	import java.util.concurrent.CountDownLatch
    25	import java.util.concurrent.TimeUnit
    26	
    27	class BootCompleteReceiver : BroadcastReceiver() {
    28	
    29	    override fun onReceive(context: Context, intent: Intent) {
    30	        if (Intent.ACTION_LOCKED_BOOT_COMPLETED != intent.action
    31	            && Intent.ACTION_BOOT_COMPLETED != intent.action) {
    32	            return
    33	        }
    34	
    35	        if (UserHandleCompat.myUserId() > 0 || Shizuku.pingBinder()) return
    36	
    37	        if (ShizukuSettings.getLastLaunchMode() == LaunchMethod.ROOT) {
    38	            rootStart(context)
    39	        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU // https://r.android.com/2128832
    40	            && context.checkSelfPermission(WRITE_SECURE_SETTINGS) == PackageManager.PERMISSION_GRANTED
    41	            && ShizukuSettings.getLastLaunchMode() == LaunchMethod.ADB) {
    42	            adbStart(context)
    43	        } else {
    44	            Log.w(AppConstants.TAG, "No support start on boot")
    45	        }
    46	    }
    47	
    48	    private fun rootStart(context: Context) {
    49	        if (!Shell.getShell().isRoot) {
    50	            //NotificationHelper.notify(context, AppConstants.NOTIFICATION_ID_STATUS, AppConstants.NOTIFICATION_CHANNEL_STATUS, R.string.notification_service_start_no_root)
    51	            Shell.getCachedShell()?.close()
    52	            return
    53	        }
    54	
    55	        Shell.cmd(Starter.internalCommand).exec()
    56	    }
    57	
    58	    @RequiresApi(Build.VERSION_CODES.TIRAMISU)
    59	    private fun adbStart(context: Context) {
    60	        val cr = context.contentResolver
    61	        Settings.Global.putInt(cr, "adb_wifi_enabled", 1)
    62	        Settings.Global.putInt(cr, Settings.Global.ADB_ENABLED, 1)
    63	        Settings.Global.putLong(cr, "adb_allowed_connection_time", 0L)
    64	        val pending = goAsync()
    65	        CoroutineScope(Dispatchers.IO).launch {
    66	            val latch = CountDownLatch(1)
    67	            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
    68	                if (port <= 0) return@AdbMdns
    69	                try {
    70	                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
    71	                    val client = AdbClient("127.0.0.1", port, key)
    72	                    client.connect()
    73	                    client.shellCommand(Starter.internalCommand, null)
    74	                    client.close()
    75	                } catch (_: Exception) {
    76	                }
    77	                latch.countDown()
    78	            }
    79	            if (Settings.Global.getInt(cr, "adb_wifi_enabled", 0) == 1) {
    80	                adbMdns.start()
    81	                latch.await(3, TimeUnit.SECONDS)
    82	                adbMdns.stop()
    83	            }
    84	            pending.finish()
    85	        }
    86	    }
    87	}


========== FILE: manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.content.DialogInterface
     4	import android.content.Intent
     5	import android.content.SharedPreferences
     6	import android.os.Bundle
     7	import android.os.CancellationSignal
     8	import android.os.Process
     9	import android.text.method.LinkMovementMethod
    10	import android.util.TypedValue
    11	import android.view.LayoutInflater
    12	import android.view.Menu
    13	import android.view.MenuItem
    14	import androidx.lifecycle.lifecycleScope
    15	import com.google.android.material.dialog.MaterialAlertDialogBuilder
    16	import kotlinx.coroutines.CancellationException
    17	import kotlinx.coroutines.Dispatchers
    18	import kotlinx.coroutines.launch
    19	import kotlinx.coroutines.withContext
    20	import moe.shizuku.manager.R
    21	import moe.shizuku.manager.adb.AdbPairingState
    22	import moe.shizuku.manager.ShizukuSettings
    23	import moe.shizuku.manager.app.AppBarActivity
    24	import moe.shizuku.manager.databinding.AboutDialogBinding
    25	import moe.shizuku.manager.databinding.HomeActivityBinding
    26	import moe.shizuku.manager.ktx.toHtml
    27	import moe.shizuku.manager.management.appsViewModel
    28	import moe.shizuku.manager.settings.SettingsActivity
    29	import moe.shizuku.manager.utils.AppIconCache
    30	import rikka.core.ktx.unsafeLazy
    31	import rikka.lifecycle.Status
    32	import rikka.lifecycle.viewModels
    33	import rikka.recyclerview.addEdgeSpacing
    34	import rikka.recyclerview.addItemSpacing
    35	import rikka.recyclerview.fixEdgeEffect
    36	import rikka.shizuku.Shizuku
    37	import dev.dspaula.ext.app.ExtAppComposition
    38	import dev.dspaula.ext.core.start.StartResult
    39	
    40	abstract class HomeActivity : AppBarActivity() {
    41	
    42	    private var networkStartInProgress = false
    43	    private var networkStartCancellation: CancellationSignal? = null
    44	    private var networkStartDialog: androidx.appcompat.app.AlertDialog? = null
    45	
    46	    private val binderReceivedListener = Shizuku.OnBinderReceivedListener {
    47	        checkServerStatus()
    48	        appsModel.load()
    49	        invalidateOptionsMenu()
    50	    }
    51	
    52	    private val binderDeadListener = Shizuku.OnBinderDeadListener {
    53	        // Pairing state is independent of the Shizuku Binder lifecycle.
    54	        checkServerStatus()
    55	        invalidateOptionsMenu()
    56	    }
    57	
    58	    private val homeModel by viewModels { HomeViewModel() }
    59	    private val appsModel by appsViewModel()
    60	    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
    61	    private val pairingPreferences by lazy { ShizukuSettings.getPreferences() }
    62	    private val pairingPreferenceListener =
    63	        SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
    64	            if (key == AdbPairingState.KEY_PAIRED) {
    65	                adapter.updateData()
    66	            }
    67	        }
    68	
    69	    override fun onCreate(savedInstanceState: Bundle?) {
    70	        super.onCreate(savedInstanceState)
    71	
    72	        val binding = HomeActivityBinding.inflate(layoutInflater)
    73	        setContentView(binding.root)
    74	
    75	        homeModel.serviceStatus.observe(this) {
    76	            // Refresh the original Shizuku card whenever the Binder status is published.
    77	            adapter.updateData()
    78	            invalidateOptionsMenu()
    79	
    80	            if (it.status == Status.SUCCESS) {
    81	                val status = it.data ?: return@observe
    82	                if (status.isRunning && status.uid >= 0) {
    83	                    ShizukuSettings.setLastLaunchMode(
    84	                        if (status.uid == 0) {
    85	                            ShizukuSettings.LaunchMethod.ROOT
    86	                        } else {
    87	                            ShizukuSettings.LaunchMethod.ADB
    88	                        }
    89	                    )
    90	                }
    91	            }
    92	        }
    93	        appsModel.grantedCount.observe(this) {
    94	            if (it.status == Status.SUCCESS) {
    95	                adapter.updateData()
    96	            }
    97	        }
    98	
    99	        val recyclerView = binding.list
   100	        recyclerView.adapter = adapter
   101	        pairingPreferences.registerOnSharedPreferenceChangeListener(pairingPreferenceListener)
   102	        recyclerView.fixEdgeEffect()
   103	        recyclerView.addItemSpacing(top = 4f, bottom = 4f, unit = TypedValue.COMPLEX_UNIT_DIP)
   104	        recyclerView.addEdgeSpacing(top = 4f, bottom = 4f, left = 16f, right = 16f, unit = TypedValue.COMPLEX_UNIT_DIP)
   105	
   106	        Shizuku.addBinderReceivedListenerSticky(binderReceivedListener)
   107	        Shizuku.addBinderDeadListener(binderDeadListener)
   108	    }
   109	
   110	    override fun onResume() {
   111	        super.onResume()
   112	        checkServerStatus()
   113	
   114	        // Refresh the authorization counter after returning from application management.
   115	        if (Shizuku.pingBinder()) {
   116	            appsModel.load(onlyCount = true)
   117	        }
   118	
   119	        invalidateOptionsMenu()
   120	    }
   121	
   122	    private fun checkServerStatus() {
   123	        homeModel.reload()
   124	    }
   125	
   126	    override fun onDestroy() {
   127	        networkStartCancellation?.cancel()
   128	        networkStartDialog?.dismiss()
   129	        networkStartCancellation = null
   130	        networkStartDialog = null
   131	        pairingPreferences.unregisterOnSharedPreferenceChangeListener(pairingPreferenceListener)
   132	        super.onDestroy()
   133	        Shizuku.removeBinderReceivedListener(binderReceivedListener)
   134	        Shizuku.removeBinderDeadListener(binderDeadListener)
   135	    }
   136	
   137	    private fun startNetworkExperimental() {
   138	        if (networkStartInProgress) return
   139	
   140	        networkStartInProgress = true
   141	        val signal = CancellationSignal()
   142	        networkStartCancellation = signal
   143	
   144	        try {
   145	            val composition = ExtAppComposition.getInstance(this)
   146	
   147	            // Una solicitud manual elimina la supresión por parada manual
   148	            // y cancela cualquier trabajo automático pendiente.
   149	            composition.getAutostartController().onManualStartRequested()
   150	
   151	            val operation = composition.getRuntime().getStartOperation()
   152	            val dialog = MaterialAlertDialogBuilder(this)
   153	                .setTitle(R.string.experimental_network_start_title)
   154	                .setMessage(R.string.experimental_network_start_progress)
   155	                .setNegativeButton(android.R.string.cancel) { _, _ ->
   156	                    signal.cancel()
   157	                }
   158	                .create()
   159	
   160	            networkStartDialog = dialog
   161	            dialog.setOnCancelListener { signal.cancel() }
   162	            dialog.show()
   163	
   164	            val job = lifecycleScope.launch {
   165	                try {
   166	                    val result = withContext(Dispatchers.IO) {
   167	                        operation.execute(signal)
   168	                    }
   169	                    if (!isFinishing && !isDestroyed) {
   170	                        showNetworkStartResult(result)
   171	                    }
   172	                } catch (e: CancellationException) {
   173	                    signal.cancel()
   174	                    throw e
   175	                } catch (e: Throwable) {
   176	                    if (!isFinishing && !isDestroyed) {
   177	                        MaterialAlertDialogBuilder(this@HomeActivity)
   178	                            .setTitle(R.string.experimental_network_start_title)
   179	                            .setMessage(
   180	                                getString(
   181	                                    R.string.experimental_network_start_unexpected_error,
   182	                                    e.message ?: e.javaClass.simpleName
   183	                                )
   184	                            )
   185	                            .setPositiveButton(android.R.string.ok, null)
   186	                            .show()
   187	                    }
   188	                } finally {
   189	                    dialog.dismiss()
   190	                    if (networkStartDialog === dialog) {
   191	                        networkStartDialog = null
   192	                    }
   193	                    if (networkStartCancellation === signal) {
   194	                        networkStartCancellation = null
   195	                    }
   196	                    networkStartInProgress = false
   197	                }
   198	            }
   199	
   200	            // Una cancelación del lifecycle también interrumpe el socket
   201	            // y las esperas de la operación de inicio.
   202	            job.invokeOnCompletion { cause ->
   203	                if (cause is CancellationException) {
   204	                    signal.cancel()
   205	                }
   206	            }
   207	        } catch (e: Throwable) {
   208	            networkStartInProgress = false
   209	            networkStartCancellation = null
   210	            networkStartDialog?.dismiss()
   211	            networkStartDialog = null
   212	
   213	            MaterialAlertDialogBuilder(this)
   214	                .setTitle(R.string.experimental_network_start_title)
   215	                .setMessage(
   216	                    getString(
   217	                        R.string.experimental_network_start_unexpected_error,
   218	                        e.message ?: e.javaClass.simpleName
   219	                    )
   220	                )
   221	                .setPositiveButton(android.R.string.ok, null)
   222	                .show()
   223	        }
   224	    }
   225	
   226	    private fun showNetworkStartResult(result: StartResult) {
   227	        val message = when (result.status) {
   228	            StartResult.Status.STARTED,
   229	            StartResult.Status.ALREADY_RUNNING -> {
   230	                // El resultado exitoso se refleja en la pantalla principal.
   231	                // No se necesita una confirmación modal adicional.
   232	                checkServerStatus()
   233	                return
   234	            }
   235	
   236	            StartResult.Status.RETRYABLE_FAILURE -> {
   237	                val error = result.error
   238	                getString(
   239	                    R.string.experimental_network_start_retryable_error,
   240	                    error.code,
   241	                    error.message
   242	                )
   243	            }
   244	
   245	            StartResult.Status.PERMANENT_FAILURE -> {
   246	                val error = result.error
   247	                getString(
   248	                    R.string.experimental_network_start_permanent_error,
   249	                    error.code,
   250	                    error.message
   251	                )
   252	            }
   253	
   254	            StartResult.Status.CANCELLED -> return
   255	        }
   256	
   257	        MaterialAlertDialogBuilder(this)
   258	            .setTitle(R.string.experimental_network_start_title)
   259	            .setMessage(message)
   260	            .setPositiveButton(android.R.string.ok, null)
   261	            .show()
   262	    }
   263	
   264	    override fun onCreateOptionsMenu(menu: Menu): Boolean {
   265	        menuInflater.inflate(R.menu.main, menu)
   266	        return true
   267	    }
   268	
   269	    override fun onOptionsItemSelected(item: MenuItem): Boolean {
   270	        return when (item.itemId) {
   271	            R.id.action_about -> {
   272	                val binding = AboutDialogBinding.inflate(LayoutInflater.from(this), null, false)
   273	                binding.sourceCode.movementMethod = LinkMovementMethod.getInstance()
   274	                binding.sourceCode.text = getString(
   275	                    R.string.about_view_source_code,
   276	                    "<b><a href=\"https://github.com/RikkaApps/Shizuku\">GitHub</a></b>"
   277	                ).toHtml()
   278	                binding.icon.setImageBitmap(
   279	                    AppIconCache.getOrLoadBitmap(
   280	                        this,
   281	                        applicationInfo,
   282	                        Process.myUid() / 100000,
   283	                        resources.getDimensionPixelOffset(R.dimen.default_app_icon_size)
   284	                    )
   285	                )
   286	                binding.versionName.text = packageManager.getPackageInfo(packageName, 0).versionName
   287	                MaterialAlertDialogBuilder(this)
   288	                    .setView(binding.root)
   289	                    .show()
   290	                true
   291	            }
   292	            R.id.action_network_start -> {
   293	                startNetworkExperimental()
   294	                true
   295	            }
   296	            R.id.action_settings -> {
   297	                startActivity(Intent(this, SettingsActivity::class.java))
   298	                true
   299	            }
   300	            else -> super.onOptionsItemSelected(item)
   301	        }
   302	    }
   303	
   304	}


========== FILE: manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService
     4	
     5	import android.content.Context
     6	import android.content.ComponentName
     7	import rikka.shizuku.Shizuku
     8	
     9	import android.content.Intent
    10	import android.os.Build
    11	import android.os.SystemProperties
    12	import android.provider.Settings
    13	import android.text.method.LinkMovementMethod
    14	import android.view.LayoutInflater
    15	import android.view.View
    16	import android.view.ViewGroup
    17	import androidx.annotation.RequiresApi
    18	import androidx.core.view.isVisible
    19	import androidx.fragment.app.FragmentActivity
    20	import moe.shizuku.manager.Helps
    21	import moe.shizuku.manager.R
    22	import moe.shizuku.manager.adb.AdbPairingTutorialActivity
    23	import moe.shizuku.manager.databinding.HomeItemContainerBinding
    24	import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
    25	import moe.shizuku.manager.ktx.toHtml
    26	import moe.shizuku.manager.starter.StarterActivity
    27	import moe.shizuku.manager.utils.CustomTabsHelper
    28	import moe.shizuku.manager.utils.EnvironmentUtils
    29	import rikka.core.content.asActivity
    30	import rikka.html.text.HtmlCompat
    31	import rikka.recyclerview.BaseViewHolder
    32	import rikka.recyclerview.BaseViewHolder.Creator
    33	import java.net.Inet4Address
    34	
    35	
    36	data class WirelessAdbUiState(
    37	    val running: Boolean,
    38	    val paired: Boolean
    39	)
    40	
    41	
    42	class StartWirelessAdbViewHolder(
    43	    private val binding: HomeStartWirelessAdbBinding,
    44	    root: View
    45	) :
    46	    BaseViewHolder<WirelessAdbUiState>(root) {
    47	
    48	    companion object {
    49	        val CREATOR = Creator<WirelessAdbUiState> { inflater: LayoutInflater, parent: ViewGroup? ->
    50	            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
    51	            val inner = HomeStartWirelessAdbBinding.inflate(inflater, outer.root, true)
    52	            StartWirelessAdbViewHolder(inner, outer.root)
    53	        }
    54	    }
    55	
    56	    init {
    57	        binding.button1.setOnClickListener { v: View ->
    58	            if (Shizuku.pingBinder()) {
    59	                ShizukuStopAction.show(v.context)
    60	            } else {
    61	                onAdbClicked(v.context)
    62	            }
    63	        }
    64	
    65	        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    66	            binding.button3.setOnClickListener { v: View ->
    67	                CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_ANDROID11.get())
    68	            }
    69	            binding.button2.setOnClickListener { v: View ->
    70	                if (data?.running == true) {
    71	                    val context = v.context
    72	
    73	                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
    74	                        runCatching {
    75	                            context.startActivity(
    76	                                Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
    77	                                    flags = Intent.FLAG_ACTIVITY_NEW_TASK
    78	                                }
    79	                            )
    80	                        }.onFailure { error ->
    81	                            android.util.Log.e(
    82	                                "ShizukuWirelessAdb",
    83	                                "Unable to open Accessibility settings",
    84	                                error
    85	                            )
    86	                        }
    87	                        android.widget.Toast.makeText(
    88	                            context,
    89	                            R.string.wireless_adb_accessibility_enable_hint,
    90	                            android.widget.Toast.LENGTH_LONG
    91	                        ).show()
    92	                        return@setOnClickListener
    93	                    }
    94	
    95	                    val navigationRequest =
    96	                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)
    97	
    98	                    val tileIntent = Intent(
    99	                        "android.service.quicksettings.action.QS_TILE_PREFERENCES"
   100	                    ).apply {
   101	                        setPackage("com.android.settings")
   102	                        putExtra(
   103	                            Intent.EXTRA_COMPONENT_NAME,
   104	                            ComponentName(
   105	                                "com.android.settings",
   106	                                "com.android.settings.development.qstile.DevelopmentTiles\$WirelessDebugging"
   107	                            )
   108	                        )
   109	                        flags = Intent.FLAG_ACTIVITY_NEW_TASK or
   110	                            Intent.FLAG_ACTIVITY_NO_HISTORY or
   111	                            Intent.FLAG_ACTIVITY_CLEAR_TASK or
   112	                            Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS
   113	                    }
   114	
   115	                    val fallbackIntent = Intent(
   116	                        Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS
   117	                    ).apply {
   118	                        putExtra(
   119	                            ":settings:fragment_args_key",
   120	                            "toggle_adb_wireless"
   121	                        )
   122	                        flags = Intent.FLAG_ACTIVITY_NEW_TASK or
   123	                            Intent.FLAG_ACTIVITY_NO_HISTORY or
   124	                            Intent.FLAG_ACTIVITY_CLEAR_TASK or
   125	                            Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS
   126	                    }
   127	
   128	                    runCatching {
   129	                        context.startActivity(tileIntent)
   130	                    }.recoverCatching {
   131	                        context.startActivity(fallbackIntent)
   132	                    }.onFailure { error ->
   133	                        WirelessAdbUnpairAccessibilityService.cancelNavigation(
   134	                            context, navigationRequest
   135	                        )
   136	                        android.util.Log.e(
   137	                            "ShizukuWirelessAdb",
   138	                            "Unable to open Wireless debugging",
   139	                            error
   140	                        )
   141	                    }
   142	                } else {
   143	                    onPairClicked(v.context)
   144	                }
   145	            }
   146	            binding.text1.movementMethod = LinkMovementMethod.getInstance()
   147	            binding.text1.text = context.getString(R.string.home_wireless_adb_description)
   148	                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
   149	        } else {
   150	            binding.text1.text = context.getString(R.string.home_wireless_adb_description_pre_11)
   151	                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
   152	            binding.button2.isVisible = false
   153	            binding.button3.isVisible = false
   154	        }
   155	    }
   156	
   157	    override fun onBind() {
   158	        val state = data ?: return
   159	
   160	        binding.button1.setText(
   161	            if (state.running) R.string.home_wireless_adb_button_stop
   162	            else R.string.home_root_button_start
   163	        )
   164	        binding.button1.setIconResource(
   165	            if (state.running) R.drawable.ic_server_stop_24dp
   166	            else R.drawable.ic_server_start_24dp
   167	        )
   168	        binding.button2.setText(
   169	            if (state.running) R.string.adb_unpair
   170	            else R.string.adb_pair
   171	        )
   172	    }
   173	
   174	    private fun onAdbClicked(context: Context) {
   175	        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
   176	            AdbDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
   177	            return
   178	        }
   179	
   180	        val port = EnvironmentUtils.getAdbTcpPort()
   181	        if (port > 0) {
   182	            val host = "127.0.0.1"
   183	            val intent = Intent(context, StarterActivity::class.java).apply {
   184	                putExtra(StarterActivity.EXTRA_IS_ROOT, false)
   185	                putExtra(StarterActivity.EXTRA_HOST, host)
   186	                putExtra(StarterActivity.EXTRA_PORT, port)
   187	            }
   188	            context.startActivity(intent)
   189	        } else {
   190	            WadbNotEnabledDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
   191	        }
   192	    }
   193	
   194	    @RequiresApi(Build.VERSION_CODES.R)
   195	    private fun onPairClicked(context: Context) {
   196	        if ((context.display?.displayId ?: -1) > 0) {
   197	            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
   198	            // pairing dialog can be displayed simultaneously with Shizuku.
   199	            // Input from notification is harder to use under this situation.
   200	            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
   201	        } else {
   202	            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
   203	        }
   204	    }
   205	}


========== FILE: manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.os.Build
     4	import moe.shizuku.manager.adb.AdbPairingState
     5	import moe.shizuku.manager.management.AppsViewModel
     6	import moe.shizuku.manager.utils.EnvironmentUtils
     7	import moe.shizuku.manager.utils.UserHandleCompat
     8	import rikka.recyclerview.IdBasedRecyclerViewAdapter
     9	import rikka.recyclerview.IndexCreatorPool
    10	import rikka.lifecycle.Status
    11	import rikka.shizuku.Shizuku
    12	
    13	class HomeAdapter(private val homeModel: HomeViewModel, private val appsModel: AppsViewModel) :
    14	    IdBasedRecyclerViewAdapter(ArrayList()) {
    15	
    16	    init {
    17	        updateData()
    18	        setHasStableIds(true)
    19	    }
    20	
    21	    companion object {
    22	
    23	        private const val ID_STATUS = 0L
    24	        private const val ID_APPS = 1L
    25	        private const val ID_TERMINAL = 2L
    26	        private const val ID_START_ROOT = 3L
    27	        private const val ID_START_WADB = 4L
    28	        private const val ID_START_ADB = 5L
    29	        private const val ID_LEARN_MORE = 6L
    30	        private const val ID_ADB_PERMISSION_LIMITED = 7L
    31	    }
    32	
    33	    override fun onCreateCreatorPool(): IndexCreatorPool {
    34	        return IndexCreatorPool()
    35	    }
    36	
    37	    fun updateData() {
    38	        val result = homeModel.serviceStatus.value
    39	        val status = if (result?.status == Status.SUCCESS) result.data else null
    40	
    41	        clear()
    42	        if (status == null) {
    43	            notifyDataSetChanged()
    44	            return
    45	        }
    46	
    47	        val grantedCount = appsModel.grantedCount.value?.data ?: 0
    48	        val adbPermission = status.permission
    49	        val running = status.isRunning
    50	        val isPrimaryUser = UserHandleCompat.myUserId() == 0
    51	
    52	        addItem(ServerStatusViewHolder.CREATOR, status, ID_STATUS)
    53	
    54	        if (adbPermission) {
    55	            addItem(ManageAppsViewHolder.CREATOR, status to grantedCount, ID_APPS)
    56	            addItem(TerminalViewHolder.CREATOR, status, ID_TERMINAL)
    57	        }
    58	
    59	        if (running && !adbPermission) {
    60	            addItem(AdbPermissionLimitedViewHolder.CREATOR, status, ID_ADB_PERMISSION_LIMITED)
    61	        }
    62	
    63	        if (isPrimaryUser) {
    64	            val wirelessAdbAvailable =
    65	                Build.VERSION.SDK_INT >= Build.VERSION_CODES.R ||
    66	                    EnvironmentUtils.getAdbTcpPort() > 0
    67	
    68	            // Keep this card visible while running so its main button can stop Shizuku.
    69	            if (running || wirelessAdbAvailable) {
    70	                addItem(
    71	                    StartWirelessAdbViewHolder.CREATOR,
    72	                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
    73	                    ID_START_WADB
    74	                )
    75	            }
    76	
    77	            if (!running) {
    78	                val root = EnvironmentUtils.isRooted()
    79	
    80	                if (root) {
    81	                    addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
    82	                }
    83	
    84	                addItem(StartAdbViewHolder.CREATOR, null, ID_START_ADB)
    85	
    86	                if (!root) {
    87	                    addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
    88	                }
    89	            }
    90	        }
    91	
    92	        addItem(LearnMoreViewHolder.CREATOR, null, ID_LEARN_MORE)
    93	        notifyDataSetChanged()
    94	    }
    95	}


========== FILE: manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.annotation.SuppressLint
     4	import android.app.Dialog
     5	import android.content.ActivityNotFoundException
     6	import android.content.Context
     7	import android.content.Intent
     8	import android.os.Build.VERSION_CODES
     9	import android.os.Bundle
    10	import android.provider.Settings
    11	import android.view.Gravity
    12	import android.view.LayoutInflater
    13	import android.util.Log
    14	import android.widget.Toast
    15	import androidx.annotation.RequiresApi
    16	import androidx.appcompat.app.AlertDialog
    17	import androidx.core.view.isVisible
    18	import androidx.core.widget.doAfterTextChanged
    19	import androidx.fragment.app.DialogFragment
    20	import androidx.fragment.app.FragmentManager
    21	import androidx.lifecycle.LiveData
    22	import androidx.lifecycle.MutableLiveData
    23	import com.google.android.material.dialog.MaterialAlertDialogBuilder
    24	import kotlinx.coroutines.CancellationException
    25	import kotlinx.coroutines.Dispatchers
    26	import kotlinx.coroutines.Job
    27	import kotlinx.coroutines.currentCoroutineContext
    28	import kotlinx.coroutines.ensureActive
    29	import kotlinx.coroutines.launch
    30	import androidx.lifecycle.viewModelScope
    31	import moe.shizuku.manager.R
    32	import moe.shizuku.manager.adb.AdbPairingState
    33	import moe.shizuku.manager.ShizukuSettings
    34	import moe.shizuku.manager.adb.*
    35	import moe.shizuku.manager.databinding.AdbPairDialogBinding
    36	import rikka.lifecycle.viewModels
    37	import java.net.ConnectException
    38	
    39	@RequiresApi(VERSION_CODES.R)
    40	class AdbPairDialogFragment : DialogFragment() {
    41	
    42	    private lateinit var binding: AdbPairDialogBinding
    43	
    44	    private val viewModel by viewModels { ViewModel(requireContext()) }
    45	
    46	    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
    47	        val context = requireContext()
    48	        binding = AdbPairDialogBinding.inflate(LayoutInflater.from(context))
    49	
    50	        val builder = MaterialAlertDialogBuilder(context).apply {
    51	            setTitle(R.string.dialog_adb_pairing_title)
    52	            setView(binding.root)
    53	            setNegativeButton(android.R.string.cancel, null)
    54	            setPositiveButton(android.R.string.ok, null)
    55	            setNeutralButton(R.string.development_settings, null)
    56	        }
    57	        val dialog = builder.create()
    58	        dialog.setCanceledOnTouchOutside(false)
    59	        dialog.setOnShowListener { onDialogShow(dialog) }
    60	        return dialog
    61	    }
    62	
    63	    private fun onDialogShow(dialog: AlertDialog) {
    64	        binding.pairingCode.editText!!.doAfterTextChanged {
    65	            binding.pairingCode.error = null
    66	        }
    67	
    68	        binding.pairingCode.error = null
    69	
    70	        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
    71	
    72	        dialog.getButton(AlertDialog.BUTTON_NEUTRAL).setOnClickListener {
    73	            val intent = Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS)
    74	            intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
    75	            intent.putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
    76	            try {
    77	                it.context.startActivity(intent)
    78	            } catch (e: ActivityNotFoundException) {
    79	            }
    80	        }
    81	
    82	        dialog.getButton(AlertDialog.BUTTON_POSITIVE).setOnClickListener {
    83	            val context = it.context
    84	            val port = try {
    85	                binding.port.editText!!.text.toString().toInt()
    86	            } catch (e: Exception) {
    87	                -1
    88	            }
    89	            if (port > 65535 || port < 1) {
    90	                binding.port.isVisible = true
    91	                binding.port.error = context.getString(R.string.dialog_adb_invalid_port)
    92	                return@setOnClickListener
    93	            }
    94	
    95	            val password = binding.pairingCode.editText!!.text.toString()
    96	
    97	            viewModel.run(port, password)
    98	        }
    99	
   100	        viewModel.port.observe(this) {
   101	            if (it == -1) {
   102	                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
   103	                binding.text1.isVisible = true
   104	                binding.pairingCode.isVisible = false
   105	                binding.port.editText!!.setText(it.toString())
   106	                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
   107	                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
   108	            } else {
   109	                dialog.setTitle(R.string.dialog_adb_pairing_title)
   110	                binding.text1.isVisible = false
   111	                binding.pairingCode.isVisible = true
   112	                binding.port.editText!!.setText(it.toString())
   113	                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
   114	                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
   115	            }
   116	        }
   117	    }
   118	
   119	    override fun onActivityCreated(savedInstanceState: Bundle?) {
   120	        super.onActivityCreated(savedInstanceState)
   121	
   122	        val context = requireContext()
   123	        val inMultiScreenOrDisplay = (requireActivity().isInMultiWindowMode
   124	                || (requireActivity().window?.decorView?.display?.displayId ?: -1) > 0)
   125	
   126	        binding.text1.isVisible = inMultiScreenOrDisplay
   127	        binding.text2.isVisible = !inMultiScreenOrDisplay
   128	
   129	        if (inMultiScreenOrDisplay) {
   130	            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
   131	        } else {
   132	            dialog?.setTitle(R.string.dialog_adb_pairing_title)
   133	        }
   134	
   135	        viewModel.result.observe(this) {
   136	            if (it == null) {
   137	                dismissAllowingStateLoss()
   138	            } else {
   139	                when (it) {
   140	                    is ConnectException -> {
   141	                        binding.port.error = context.getString(R.string.cannot_connect_port)
   142	                    }
   143	                    is AdbInvalidPairingCodeException -> {
   144	                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
   145	                    }
   146	                    is AdbPairingProtocolException -> {
   147	                        binding.pairingCode.error = context.getString(R.string.dialog_adb_pairing_failed)
   148	                    }
   149	                    is AdbKeyException -> {
   150	                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
   151	                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
   152	                    }
   153	                }
   154	            }
   155	        }
   156	    }
   157	
   158	    fun show(fragmentManager: FragmentManager) {
   159	        if (fragmentManager.isStateSaved) return
   160	        show(fragmentManager, javaClass.simpleName)
   161	    }
   162	
   163	    override fun getDialog(): AlertDialog? {
   164	        return super.getDialog() as AlertDialog?
   165	    }
   166	}
   167	
   168	@SuppressLint("NewApi")
   169	private class ViewModel(context: Context) : androidx.lifecycle.ViewModel() {
   170	
   171	    private val _result = MutableLiveData<Throwable?>()
   172	    val result = _result as LiveData<Throwable?>
   173	
   174	    private val _port = MutableLiveData<Int>()
   175	    val port = _port as LiveData<Int>
   176	
   177	    private val adbMdns: AdbMdns = AdbMdns(context, AdbMdns.TLS_PAIRING) {
   178	        _port.postValue(it)
   179	    }
   180	
   181	    @Volatile
   182	    private var activeClient: AdbPairingClient? = null
   183	
   184	    private var pairingJob: Job? = null
   185	
   186	    init {
   187	        adbMdns.start()
   188	    }
   189	
   190	    fun run(port: Int, password: String) {
   191	        if (pairingJob?.isActive == true) return
   192	
   193	        pairingJob = viewModelScope.launch(Dispatchers.IO) {
   194	            var client: AdbPairingClient? = null
   195	            try {
   196	                val key = try {
   197	                    moe.shizuku.manager.adb.ManagerAdbIdentity.key
   198	                } catch (e: Throwable) {
   199	                    throw AdbKeyException(e)
   200	                }
   201	
   202	                currentCoroutineContext().ensureActive()
   203	
   204	                val pairingClient = AdbPairingClient("127.0.0.1", port, password, key)
   205	                client = pairingClient
   206	                activeClient = pairingClient
   207	
   208	                val success = pairingClient.use {
   209	                    currentCoroutineContext().ensureActive()
   210	                    it.start()
   211	                }
   212	
   213	                currentCoroutineContext().ensureActive()
   214	                if (success) {
   215	                    AdbPairingState.setPaired(true)
   216	                    _result.postValue(null)
   217	                } else {
   218	                    _result.postValue(AdbPairingProtocolException())
   219	                }
   220	            } catch (e: CancellationException) {
   221	                throw e
   222	            } catch (e: Throwable) {
   223	                _result.postValue(e)
   224	                Log.w("AdbPairDialog", "Pairing failed.", e)
   225	            } finally {
   226	                if (activeClient === client) {
   227	                    activeClient = null
   228	                }
   229	            }
   230	        }
   231	    }
   232	
   233	    override fun onCleared() {
   234	        activeClient?.close()
   235	        pairingJob?.cancel()
   236	        adbMdns.stop()
   237	        super.onCleared()
   238	    }
   239	}


========== FILE: manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.content.pm.PackageManager
     4	import androidx.lifecycle.LiveData
     5	import androidx.lifecycle.MutableLiveData
     6	import androidx.lifecycle.ViewModel
     7	import androidx.lifecycle.viewModelScope
     8	import java.util.concurrent.atomic.AtomicLong
     9	import kotlinx.coroutines.CancellationException
    10	import kotlinx.coroutines.Dispatchers
    11	import kotlinx.coroutines.launch
    12	import moe.shizuku.manager.BuildConfig
    13	import moe.shizuku.manager.Manifest
    14	import moe.shizuku.manager.model.ServiceStatus
    15	import moe.shizuku.manager.utils.Logger.LOGGER
    16	import moe.shizuku.manager.utils.ShizukuSystemApis
    17	import rikka.lifecycle.Resource
    18	import rikka.shizuku.Shizuku
    19	
    20	class HomeViewModel : ViewModel() {
    21	
    22	    private val _serviceStatus = MutableLiveData<Resource<ServiceStatus>>()
    23	    val serviceStatus = _serviceStatus as LiveData<Resource<ServiceStatus>>
    24	
    25	    /*
    26	     * A Binder callback and a successful start can request refreshes close
    27	     * together. Only the newest request may publish its result.
    28	     */
    29	    private val reloadGeneration = AtomicLong(0L)
    30	
    31	    private fun load(): ServiceStatus {
    32	        if (!Shizuku.pingBinder()) {
    33	            return ServiceStatus()
    34	        }
    35	
    36	        val uid = try {
    37	            Shizuku.getUid()
    38	        } catch (tr: Throwable) {
    39	            LOGGER.w(tr, "getUid")
    40	            -1
    41	        }
    42	
    43	        val apiVersion = try {
    44	            Shizuku.getVersion()
    45	        } catch (tr: Throwable) {
    46	            LOGGER.w(tr, "getVersion")
    47	            -1
    48	        }
    49	
    50	        val patchVersion = try {
    51	            Shizuku.getServerPatchVersion().let {
    52	                if (it < 0) 0 else it
    53	            }
    54	        } catch (tr: Throwable) {
    55	            LOGGER.w(tr, "getServerPatchVersion")
    56	            0
    57	        }
    58	
    59	        val seContext = if (apiVersion >= 6) {
    60	            try {
    61	                Shizuku.getSELinuxContext()
    62	            } catch (tr: Throwable) {
    63	                LOGGER.w(tr, "getSELinuxContext")
    64	                null
    65	            }
    66	        } else null
    67	
    68	        val permissionTest = try {
    69	            Shizuku.checkRemotePermission(
    70	                "android.permission.GRANT_RUNTIME_PERMISSIONS"
    71	            ) == PackageManager.PERMISSION_GRANTED
    72	        } catch (tr: Throwable) {
    73	            LOGGER.w(tr, "checkRemotePermission")
    74	            false
    75	        }
    76	
    77	        /*
    78	         * This remote system API check is diagnostic. Its failure must not
    79	         * hide a live Shizuku Binder from the home screen.
    80	         */
    81	        try {
    82	            ShizukuSystemApis.checkPermission(
    83	                Manifest.permission.API_V23,
    84	                BuildConfig.APPLICATION_ID,
    85	                0
    86	            )
    87	        } catch (tr: Throwable) {
    88	            LOGGER.w(tr, "checkPermission")
    89	        }
    90	
    91	        // The Binder may have died while the metadata was being collected.
    92	        return if (Shizuku.pingBinder()) {
    93	            ServiceStatus(uid, apiVersion, patchVersion, seContext, permissionTest)
    94	        } else {
    95	            ServiceStatus()
    96	        }
    97	    }
    98	
    99	    fun reload() {
   100	        val generation = reloadGeneration.incrementAndGet()
   101	
   102	        viewModelScope.launch(Dispatchers.IO) {
   103	            val status = try {
   104	                load()
   105	            } catch (e: CancellationException) {
   106	                throw e
   107	            } catch (e: Throwable) {
   108	                LOGGER.w(e, "loadServiceStatus")
   109	
   110	                /*
   111	                 * Preserve the live-server state even if a supplementary
   112	                 * metadata request unexpectedly fails.
   113	                 */
   114	                if (Shizuku.pingBinder()) {
   115	                    val uid = runCatching { Shizuku.getUid() }.getOrDefault(-1)
   116	                    ServiceStatus(uid)
   117	                } else {
   118	                    ServiceStatus()
   119	                }
   120	            }
   121	
   122	            if (generation == reloadGeneration.get()) {
   123	                _serviceStatus.postValue(Resource.success(status))
   124	            }
   125	        }
   126	    }
   127	}


========== FILE: manager/src/main/java/moe/shizuku/manager/starter/Starter.kt ==========
     1	package moe.shizuku.manager.starter
     2	
     3	import moe.shizuku.manager.application
     4	import java.io.File
     5	
     6	object Starter {
     7	
     8	    private val starterFile = File(application.applicationInfo.nativeLibraryDir, "libshizuku.so")
     9	
    10	    val userCommand: String = starterFile.absolutePath
    11	
    12	    val adbCommand = "adb shell $userCommand"
    13	
    14	    val internalCommand = "$userCommand --apk=${application.applicationInfo.sourceDir}"
    15	}


========== FILE: manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt ==========
     1	package moe.shizuku.manager.starter
     2	
     3	import android.content.Context
     4	import android.os.Bundle
     5	import android.util.Log
     6	import androidx.lifecycle.LiveData
     7	import androidx.lifecycle.MutableLiveData
     8	import com.google.android.material.dialog.MaterialAlertDialogBuilder
     9	import com.topjohnwu.superuser.CallbackList
    10	import com.topjohnwu.superuser.Shell
    11	import kotlinx.coroutines.Dispatchers
    12	import kotlinx.coroutines.GlobalScope
    13	import kotlinx.coroutines.launch
    14	import moe.shizuku.manager.AppConstants.EXTRA
    15	import moe.shizuku.manager.R
    16	import dev.dspaula.ext.app.ExtAppComposition
    17	import moe.shizuku.manager.ShizukuSettings
    18	import moe.shizuku.manager.adb.AdbClient
    19	import moe.shizuku.manager.adb.AdbKeyException
    20	import moe.shizuku.manager.app.AppBarActivity
    21	import moe.shizuku.manager.databinding.StarterActivityBinding
    22	import rikka.lifecycle.Resource
    23	import rikka.lifecycle.Status
    24	import rikka.lifecycle.viewModels
    25	import rikka.shizuku.Shizuku
    26	import java.net.ConnectException
    27	import javax.net.ssl.SSLProtocolException
    28	
    29	private class NotRootedException : Exception()
    30	
    31	class StarterActivity : AppBarActivity() {
    32	
    33	    private val viewModel by viewModels {
    34	        ViewModel(
    35	            this,
    36	            intent.getBooleanExtra(EXTRA_IS_ROOT, true),
    37	            intent.getStringExtra(EXTRA_HOST),
    38	            intent.getIntExtra(EXTRA_PORT, 0)
    39	        )
    40	    }
    41	
    42	    override fun onCreate(savedInstanceState: Bundle?) {
    43	        super.onCreate(savedInstanceState)
    44	
    45	        ExtAppComposition.getInstance(this)
    46	            .getAutostartController()
    47	            .onManualStartRequested()
    48	
    49	        supportActionBar?.setDisplayHomeAsUpEnabled(true)
    50	        supportActionBar?.setHomeAsUpIndicator(R.drawable.ic_close_24)
    51	
    52	        val binding = StarterActivityBinding.inflate(layoutInflater)
    53	        setContentView(binding.root)
    54	
    55	        viewModel.output.observe(this) {
    56	            val output = it.data!!.trim()
    57	            if (output.endsWith("info: shizuku_starter exit with 0")) {
    58	                viewModel.appendOutput("")
    59	                viewModel.appendOutput("Waiting for service...")
    60	
    61	                Shizuku.addBinderReceivedListener(object : Shizuku.OnBinderReceivedListener {
    62	                    override fun onBinderReceived() {
    63	                        Shizuku.removeBinderReceivedListener(this)
    64	                        viewModel.appendOutput("Service started, this window will be automatically closed in 3 seconds")
    65	
    66	                        window?.decorView?.postDelayed({
    67	                            if (!isFinishing) finish()
    68	                        }, 3000)
    69	                    }
    70	                })
    71	            } else if (it.status == Status.ERROR) {
    72	                var message = 0
    73	                when (it.error) {
    74	                    is AdbKeyException -> {
    75	                        message = R.string.adb_error_key_store
    76	                    }
    77	                    is NotRootedException -> {
    78	                        message = R.string.start_with_root_failed
    79	                    }
    80	                    is ConnectException -> {
    81	                        message = R.string.cannot_connect_port
    82	                    }
    83	                    is SSLProtocolException -> {
    84	                        message = R.string.adb_pair_required
    85	                    }
    86	                }
    87	
    88	                if (message != 0) {
    89	                    MaterialAlertDialogBuilder(this)
    90	                        .setMessage(message)
    91	                        .setPositiveButton(android.R.string.ok, null)
    92	                        .show()
    93	                }
    94	            }
    95	            binding.text1.text = output
    96	        }
    97	    }
    98	
    99	    companion object {
   100	
   101	        const val EXTRA_IS_ROOT = "$EXTRA.IS_ROOT"
   102	        const val EXTRA_HOST = "$EXTRA.HOST"
   103	        const val EXTRA_PORT = "$EXTRA.PORT"
   104	    }
   105	}
   106	
   107	private class ViewModel(context: Context, root: Boolean, host: String?, port: Int) : androidx.lifecycle.ViewModel() {
   108	
   109	    private val sb = StringBuilder()
   110	    private val _output = MutableLiveData<Resource<StringBuilder>>()
   111	
   112	    val output = _output as LiveData<Resource<StringBuilder>>
   113	
   114	    init {
   115	        try {
   116	            if (root) {
   117	                startRoot()
   118	            } else {
   119	                startAdb(host!!, port)
   120	            }
   121	        } catch (e: Throwable) {
   122	            postResult(e)
   123	        }
   124	    }
   125	
   126	    fun appendOutput(line: String) {
   127	        sb.appendLine(line)
   128	        postResult()
   129	    }
   130	
   131	    private fun postResult(throwable: Throwable? = null) {
   132	        if (throwable == null)
   133	            _output.postValue(Resource.success(sb))
   134	        else
   135	            _output.postValue(Resource.error(throwable, sb))
   136	    }
   137	
   138	    private fun startRoot() {
   139	        sb.append("Starting with root...").append('\n').append('\n')
   140	        postResult()
   141	
   142	        GlobalScope.launch(Dispatchers.IO) {
   143	            if (!Shell.getShell().isRoot) {
   144	                Shell.getCachedShell()?.close()
   145	                sb.append('\n').append("Can't open root shell, try again...").append('\n')
   146	
   147	                postResult()
   148	                if (!Shell.getShell().isRoot) {
   149	                    sb.append('\n').append("Still not :(").append('\n')
   150	                    postResult(NotRootedException())
   151	                    return@launch
   152	                }
   153	            }
   154	
   155	            Shell.cmd(Starter.internalCommand).to(object : CallbackList<String?>() {
   156	                override fun onAddElement(s: String?) {
   157	                    sb.append(s).append('\n')
   158	                    postResult()
   159	                }
   160	            }).submit {
   161	                if (it.code != 0) {
   162	                    sb.append('\n').append("Send this to developer may help solve the problem.")
   163	                    postResult()
   164	                }
   165	            }
   166	        }
   167	    }
   168	
   169	    private fun startAdb(host: String, port: Int) {
   170	        sb.append("Starting with wireless adb in port $port...").append('\n').append('\n')
   171	        postResult()
   172	
   173	        GlobalScope.launch(Dispatchers.IO) {
   174	            val key = try {
   175	                moe.shizuku.manager.adb.ManagerAdbIdentity.key
   176	            } catch (e: Throwable) {
   177	                e.printStackTrace()
   178	                sb.append('\n').append(Log.getStackTraceString(e))
   179	
   180	                postResult(AdbKeyException(e))
   181	                return@launch
   182	            }
   183	
   184	            AdbClient(host, port, key).runCatching {
   185	                connect()
   186	                shellCommand(Starter.internalCommand) {
   187	                    sb.append(String(it))
   188	                    postResult()
   189	                }
   190	                close()
   191	            }.onFailure {
   192	                it.printStackTrace()
   193	
   194	                sb.append('\n').append(Log.getStackTraceString(it))
   195	                postResult(it)
   196	            }
   197	        }
   198	    }
   199	}


========== FILE: manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml ==========
     1	<?xml version="1.0" encoding="utf-8"?>
     2	<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
     3	    android:description="@string/wireless_adb_accessibility_description"
     4	    android:packageNames="com.android.settings"
     5	    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
     6	    android:accessibilityFeedbackType="feedbackGeneric"
     7	    android:notificationTimeout="100"
     8	    android:canRetrieveWindowContent="true"
     9	    android:canPerformGestures="true" />

========== REFERENCIAS DE PAIRING Y AUTORIZACIÓN ==========
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-12-import java.security.interfaces.RSAPublicKey
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-13-import java.security.spec.RSAPublicKeySpec
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-14-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-15-@RunWith(AndroidJUnit4::class)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:16:class AdbKeyTest {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-17-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-18-    @Test
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-19-    fun identitySurvivesReconstructionAndSignsTokens() {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:20:        val store = MemoryAdbKeyStore().apply {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-21-            putString(MODE_KEY, MODE_SOFTWARE)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-22-        }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-23-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:24:        val first = AdbKey(store, "device@test")
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:25:        val publicKeyBefore = first.publicKeyForAuthentication()
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-26-        val challenge = "adb-auth-token-test".toByteArray(Charsets.UTF_8)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-27-        val token = java.security.MessageDigest.getInstance("SHA-1").digest(challenge)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-28-        val signature = first.signToken(token)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-29-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-30-        assertNotNull(store.get())
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-31-        assertNotNull(store.getString(SOFTWARE_KEY))
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-32-        assertEquals(MODE_SOFTWARE, store.getString(MODE_KEY))
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-33-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:34:        val restored = AdbKey(store, "device@test")
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:35:        assertArrayEquals(publicKeyBefore, restored.publicKeyForAuthentication())
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-36-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-37-        val verifier = java.security.Signature.getInstance("SHA1withRSA")
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-38-        verifier.initVerify(decodeAdbPublicKey(publicKeyBefore))
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-39-        verifier.update(challenge)
--
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-41-    }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-42-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-43-    @Test
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-44-    fun modifiedCiphertextIsRejectedWithoutReplacingIdentity() {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:45:        val store = MemoryAdbKeyStore().apply {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-46-            putString(MODE_KEY, MODE_SOFTWARE)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-47-        }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:48:        AdbKey(store, "device@test")
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-49-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-50-        val original = requireNotNull(store.get())
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-51-        assertTrue(original.size > 28)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-52-
--
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-55-        }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-56-        store.put(corrupted)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-57-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-58-        assertThrows(GeneralSecurityException::class.java) {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:59:            AdbKey(store, "device@test")
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-60-        }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-61-        assertArrayEquals(corrupted, store.get())
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-62-    }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-63-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-64-    @Test
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-65-    fun missingSoftwareEncryptionKeyDoesNotReplaceStoredIdentity() {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:66:        val store = MemoryAdbKeyStore().apply {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-67-            putString(MODE_KEY, MODE_SOFTWARE)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-68-            put(byteArrayOf(1, 2, 3, 4))
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-69-        }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-70-        val before = store.get()
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-71-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-72-        assertThrows(GeneralSecurityException::class.java) {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:73:            AdbKey(store, "device@test")
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-74-        }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-75-        assertArrayEquals(before, store.get())
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-76-    }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-77-
--
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-96-            ((bytes[offset + 1].toInt() and 0xff) shl 8) or
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-97-            ((bytes[offset + 2].toInt() and 0xff) shl 16) or
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-98-            ((bytes[offset + 3].toInt() and 0xff) shl 24)
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-99-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:100:    private class MemoryAdbKeyStore : AdbKeyStore {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-101-        private var ciphertext: ByteArray? = null
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-102-        private val strings = mutableMapOf<String, String>()
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-103-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-104-        override fun put(bytes: ByteArray) {
--
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-114-        }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-115-    }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-116-
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-117-    private companion object {
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:118:        const val MODE_KEY = "adbkey_encryption_mode"
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt:119:        const val SOFTWARE_KEY = "adbkey_software_key"
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-120-        const val MODE_SOFTWARE = "software"
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-121-    }
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt-122-}
--
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-20-         */
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-21-        private inline val RESULT_CANCELED get() = Activity.RESULT_CANCELED
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-22-
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-23-        /**
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt:24:         * Activity result: error, such as manager app itself not authorized.
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-25-         */
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-26-        private const val RESULT_ERROR = 1
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-27-    }
manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt-28-
--
manager/src/main/jni/adb_pairing.cpp-6-#include <sys/system_properties.h>
manager/src/main/jni/adb_pairing.cpp-7-#include <openssl/curve25519.h>
manager/src/main/jni/adb_pairing.cpp-8-#include <openssl/hkdf.h>
manager/src/main/jni/adb_pairing.cpp-9-#include <openssl/evp.h>
manager/src/main/jni/adb_pairing.cpp:10:#include "adb_pairing.h"
manager/src/main/jni/adb_pairing.cpp-11-
manager/src/main/jni/adb_pairing.cpp-12-#define LOG_TAG "AdbPairClient"
manager/src/main/jni/adb_pairing.cpp-13-
manager/src/main/jni/adb_pairing.cpp-14-#include "logging.h"
manager/src/main/jni/adb_pairing.cpp-15-
manager/src/main/jni/adb_pairing.cpp-16-// ---------------------------------------------------------
manager/src/main/jni/adb_pairing.cpp-17-
manager/src/main/jni/adb_pairing.cpp:18:static constexpr spake2_role_t kClientRole = spake2_role_alice;
manager/src/main/jni/adb_pairing.cpp:19:static constexpr spake2_role_t kServerRole = spake2_role_bob;
manager/src/main/jni/adb_pairing.cpp-20-
manager/src/main/jni/adb_pairing.cpp-21-static const uint8_t kClientName[] = "adb pair client";
manager/src/main/jni/adb_pairing.cpp-22-static const uint8_t kServerName[] = "adb pair server";
manager/src/main/jni/adb_pairing.cpp-23-
manager/src/main/jni/adb_pairing.cpp-24-static constexpr size_t kHkdfKeyLength = 16;
manager/src/main/jni/adb_pairing.cpp-25-
manager/src/main/jni/adb_pairing.cpp:26:struct PairingContextNative {
manager/src/main/jni/adb_pairing.cpp:27:    SPAKE2_CTX *spake2_ctx;
manager/src/main/jni/adb_pairing.cpp:28:    uint8_t key[SPAKE2_MAX_MSG_SIZE];
manager/src/main/jni/adb_pairing.cpp-29-    size_t key_size;
manager/src/main/jni/adb_pairing.cpp-30-
manager/src/main/jni/adb_pairing.cpp-31-    EVP_AEAD_CTX *aes_ctx;
manager/src/main/jni/adb_pairing.cpp-32-    uint64_t dec_sequence;
manager/src/main/jni/adb_pairing.cpp-33-    uint64_t enc_sequence;
manager/src/main/jni/adb_pairing.cpp-34-};
manager/src/main/jni/adb_pairing.cpp-35-
manager/src/main/jni/adb_pairing.cpp:36:static jlong PairingContext_Constructor(JNIEnv *env, jclass clazz, jboolean isClient, jbyteArray jPassword) {
manager/src/main/jni/adb_pairing.cpp:37:    spake2_role_t spake_role;
manager/src/main/jni/adb_pairing.cpp-38-    const uint8_t *my_name;
manager/src/main/jni/adb_pairing.cpp-39-    const uint8_t *their_name;
manager/src/main/jni/adb_pairing.cpp-40-    size_t my_len;
manager/src/main/jni/adb_pairing.cpp-41-    size_t their_len;
manager/src/main/jni/adb_pairing.cpp-42-
manager/src/main/jni/adb_pairing.cpp-43-    if (isClient) {
manager/src/main/jni/adb_pairing.cpp:44:        spake_role = kClientRole;
manager/src/main/jni/adb_pairing.cpp-45-        my_name = kClientName;
manager/src/main/jni/adb_pairing.cpp-46-        my_len = sizeof(kClientName);
manager/src/main/jni/adb_pairing.cpp-47-        their_name = kServerName;
manager/src/main/jni/adb_pairing.cpp-48-        their_len = sizeof(kServerName);
manager/src/main/jni/adb_pairing.cpp-49-    } else {
manager/src/main/jni/adb_pairing.cpp:50:        spake_role = kServerRole;
manager/src/main/jni/adb_pairing.cpp-51-        my_name = kServerName;
manager/src/main/jni/adb_pairing.cpp-52-        my_len = sizeof(kServerName);
manager/src/main/jni/adb_pairing.cpp-53-        their_name = kClientName;
manager/src/main/jni/adb_pairing.cpp-54-        their_len = sizeof(kClientName);
manager/src/main/jni/adb_pairing.cpp-55-    }
manager/src/main/jni/adb_pairing.cpp-56-
manager/src/main/jni/adb_pairing.cpp:57:    auto spake2_ctx = SPAKE2_CTX_new(spake_role, my_name, my_len, their_name, their_len);
manager/src/main/jni/adb_pairing.cpp:58:    if (spake2_ctx == nullptr) {
manager/src/main/jni/adb_pairing.cpp:59:        LOGE("Unable to create a SPAKE2 context.");
manager/src/main/jni/adb_pairing.cpp-60-        return 0;
manager/src/main/jni/adb_pairing.cpp-61-    }
manager/src/main/jni/adb_pairing.cpp-62-
manager/src/main/jni/adb_pairing.cpp-63-    auto pswd_size = env->GetArrayLength(jPassword);
manager/src/main/jni/adb_pairing.cpp-64-    auto pswd = env->GetByteArrayElements(jPassword, nullptr);
manager/src/main/jni/adb_pairing.cpp-65-
manager/src/main/jni/adb_pairing.cpp-66-    size_t key_size = 0;
manager/src/main/jni/adb_pairing.cpp:67:    uint8_t key[SPAKE2_MAX_MSG_SIZE];
manager/src/main/jni/adb_pairing.cpp:68:    int status = SPAKE2_generate_msg(spake2_ctx, key, &key_size, SPAKE2_MAX_MSG_SIZE, (uint8_t *) pswd, pswd_size);
manager/src/main/jni/adb_pairing.cpp-69-    if (status != 1 || key_size == 0) {
manager/src/main/jni/adb_pairing.cpp:70:        LOGE("Unable to generate the SPAKE2 public key.");
manager/src/main/jni/adb_pairing.cpp-71-
manager/src/main/jni/adb_pairing.cpp-72-        env->ReleaseByteArrayElements(jPassword, pswd, 0);
manager/src/main/jni/adb_pairing.cpp:73:        SPAKE2_CTX_free(spake2_ctx);
manager/src/main/jni/adb_pairing.cpp-74-        return 0;
manager/src/main/jni/adb_pairing.cpp-75-    }
manager/src/main/jni/adb_pairing.cpp-76-    env->ReleaseByteArrayElements(jPassword, pswd, 0);
manager/src/main/jni/adb_pairing.cpp-77-
manager/src/main/jni/adb_pairing.cpp:78:    auto ctx = (PairingContextNative *) malloc(sizeof(PairingContextNative));
manager/src/main/jni/adb_pairing.cpp-79-    if (ctx == nullptr) {
manager/src/main/jni/adb_pairing.cpp:80:        LOGE("Unable to allocate a pairing context.");
manager/src/main/jni/adb_pairing.cpp:81:        SPAKE2_CTX_free(spake2_ctx);
manager/src/main/jni/adb_pairing.cpp-82-        return 0;
manager/src/main/jni/adb_pairing.cpp-83-    }
manager/src/main/jni/adb_pairing.cpp:84:    memset(ctx, 0, sizeof(PairingContextNative));
manager/src/main/jni/adb_pairing.cpp:85:    ctx->spake2_ctx = spake2_ctx;
manager/src/main/jni/adb_pairing.cpp:86:    memcpy(ctx->key, key, SPAKE2_MAX_MSG_SIZE);
manager/src/main/jni/adb_pairing.cpp-87-    ctx->key_size = key_size;
manager/src/main/jni/adb_pairing.cpp-88-    return (jlong) ctx;
manager/src/main/jni/adb_pairing.cpp-89-}
manager/src/main/jni/adb_pairing.cpp-90-
manager/src/main/jni/adb_pairing.cpp:91:static jbyteArray PairingContext_Msg(JNIEnv *env, jobject obj, jlong ptr) {
manager/src/main/jni/adb_pairing.cpp:92:    auto ctx = (PairingContextNative *) ptr;
manager/src/main/jni/adb_pairing.cpp-93-    jbyteArray our_msg = env->NewByteArray(ctx->key_size);
manager/src/main/jni/adb_pairing.cpp-94-    env->SetByteArrayRegion(our_msg, 0, ctx->key_size, (jbyte *) ctx->key);
manager/src/main/jni/adb_pairing.cpp-95-    return our_msg;
manager/src/main/jni/adb_pairing.cpp-96-}
manager/src/main/jni/adb_pairing.cpp-97-
manager/src/main/jni/adb_pairing.cpp:98:static jboolean PairingContext_InitCipher(JNIEnv *env, jobject obj, jlong ptr, jbyteArray jTheirMsg) {
manager/src/main/jni/adb_pairing.cpp-99-    auto res = JNI_TRUE;
manager/src/main/jni/adb_pairing.cpp-100-
manager/src/main/jni/adb_pairing.cpp:101:    auto ctx = (PairingContextNative *) ptr;
manager/src/main/jni/adb_pairing.cpp:102:    auto spake2_ctx = ctx->spake2_ctx;
manager/src/main/jni/adb_pairing.cpp-103-    auto their_msg_size = env->GetArrayLength(jTheirMsg);
manager/src/main/jni/adb_pairing.cpp-104-
manager/src/main/jni/adb_pairing.cpp:105:    if (their_msg_size > SPAKE2_MAX_MSG_SIZE) {
manager/src/main/jni/adb_pairing.cpp:106:        LOGE("their_msg size [%d] greater then max size [%d].", their_msg_size, SPAKE2_MAX_MSG_SIZE);
manager/src/main/jni/adb_pairing.cpp-107-        return JNI_FALSE;
manager/src/main/jni/adb_pairing.cpp-108-    }
manager/src/main/jni/adb_pairing.cpp-109-
manager/src/main/jni/adb_pairing.cpp-110-    auto their_msg = env->GetByteArrayElements(jTheirMsg, nullptr);
manager/src/main/jni/adb_pairing.cpp-111-
manager/src/main/jni/adb_pairing.cpp-112-    size_t key_material_len = 0;
manager/src/main/jni/adb_pairing.cpp:113:    uint8_t key_material[SPAKE2_MAX_KEY_SIZE];
manager/src/main/jni/adb_pairing.cpp:114:    int status = SPAKE2_process_msg(spake2_ctx, key_material, &key_material_len,
manager/src/main/jni/adb_pairing.cpp-115-                                    sizeof(key_material), (uint8_t *) their_msg, their_msg_size);
manager/src/main/jni/adb_pairing.cpp-116-
manager/src/main/jni/adb_pairing.cpp-117-    env->ReleaseByteArrayElements(jTheirMsg, their_msg, 0);
manager/src/main/jni/adb_pairing.cpp-118-
--
manager/src/main/jni/adb_pairing.cpp-122-    }
manager/src/main/jni/adb_pairing.cpp-123-
manager/src/main/jni/adb_pairing.cpp-124-    // --------
manager/src/main/jni/adb_pairing.cpp-125-    uint8_t key[kHkdfKeyLength];
manager/src/main/jni/adb_pairing.cpp:126:    uint8_t info[] = "adb pairing_auth aes-128-gcm key";
manager/src/main/jni/adb_pairing.cpp-127-
manager/src/main/jni/adb_pairing.cpp-128-    status = HKDF(key, sizeof(key), EVP_sha256(), key_material, key_material_len, nullptr, 0, info,
manager/src/main/jni/adb_pairing.cpp-129-                  sizeof(info) - 1);
manager/src/main/jni/adb_pairing.cpp-130-    if (status != 1) {
--
manager/src/main/jni/adb_pairing.cpp-141-
manager/src/main/jni/adb_pairing.cpp-142-    return res;
manager/src/main/jni/adb_pairing.cpp-143-}
manager/src/main/jni/adb_pairing.cpp-144-
manager/src/main/jni/adb_pairing.cpp:145:static jbyteArray PairingContext_Encrypt(JNIEnv *env, jobject obj, jlong ptr, jbyteArray jIn) {
manager/src/main/jni/adb_pairing.cpp:146:    auto ctx = (PairingContextNative *) ptr;
manager/src/main/jni/adb_pairing.cpp-147-    auto aes_ctx = ctx->aes_ctx;
manager/src/main/jni/adb_pairing.cpp-148-
manager/src/main/jni/adb_pairing.cpp-149-    auto in = env->GetByteArrayElements(jIn, nullptr);
manager/src/main/jni/adb_pairing.cpp-150-    auto in_size = env->GetArrayLength(jIn);
--
manager/src/main/jni/adb_pairing.cpp-172-    env->SetByteArrayRegion(jOut, 0, written_sz, (jbyte *) out);
manager/src/main/jni/adb_pairing.cpp-173-    return jOut;
manager/src/main/jni/adb_pairing.cpp-174-}
manager/src/main/jni/adb_pairing.cpp-175-
manager/src/main/jni/adb_pairing.cpp:176:static jbyteArray PairingContext_Decrypt(JNIEnv *env, jobject obj, jlong ptr, jbyteArray jIn) {
manager/src/main/jni/adb_pairing.cpp:177:    auto ctx = (PairingContextNative *) ptr;
manager/src/main/jni/adb_pairing.cpp-178-    auto aes_ctx = ctx->aes_ctx;
manager/src/main/jni/adb_pairing.cpp-179-
manager/src/main/jni/adb_pairing.cpp-180-    auto in = env->GetByteArrayElements(jIn, nullptr);
manager/src/main/jni/adb_pairing.cpp-181-    auto in_size = env->GetArrayLength(jIn);
--
manager/src/main/jni/adb_pairing.cpp-203-    env->SetByteArrayRegion(jOut, 0, written_sz, (jbyte *) out);
manager/src/main/jni/adb_pairing.cpp-204-    return jOut;
manager/src/main/jni/adb_pairing.cpp-205-}
manager/src/main/jni/adb_pairing.cpp-206-
manager/src/main/jni/adb_pairing.cpp:207:static void PairingContext_Destroy(JNIEnv *env, jobject obj, jlong ptr) {
manager/src/main/jni/adb_pairing.cpp:208:    auto ctx = (PairingContextNative *) ptr;
manager/src/main/jni/adb_pairing.cpp:209:    SPAKE2_CTX_free(ctx->spake2_ctx);
manager/src/main/jni/adb_pairing.cpp-210-    if (ctx->aes_ctx) EVP_AEAD_CTX_free(ctx->aes_ctx);
manager/src/main/jni/adb_pairing.cpp-211-    free(ctx);
manager/src/main/jni/adb_pairing.cpp-212-}
manager/src/main/jni/adb_pairing.cpp-213-
--
manager/src/main/jni/adb_pairing.cpp-218-
manager/src/main/jni/adb_pairing.cpp-219-    if (vm->GetEnv((void **) &env, JNI_VERSION_1_6) != JNI_OK)
manager/src/main/jni/adb_pairing.cpp-220-        return -1;
manager/src/main/jni/adb_pairing.cpp-221-
manager/src/main/jni/adb_pairing.cpp:222:    JNINativeMethod methods_PairingContext[] = {
manager/src/main/jni/adb_pairing.cpp:223:            {"nativeConstructor", "(Z[B)J",  (void *) PairingContext_Constructor},
manager/src/main/jni/adb_pairing.cpp:224:            {"nativeMsg",         "(J)[B",   (void *) PairingContext_Msg},
manager/src/main/jni/adb_pairing.cpp:225:            {"nativeInitCipher",  "(J[B)Z",  (void *) PairingContext_InitCipher},
manager/src/main/jni/adb_pairing.cpp:226:            {"nativeEncrypt",     "(J[B)[B", (void *) PairingContext_Encrypt},
manager/src/main/jni/adb_pairing.cpp:227:            {"nativeDecrypt",     "(J[B)[B", (void *) PairingContext_Decrypt},
manager/src/main/jni/adb_pairing.cpp:228:            {"nativeDestroy",     "(J)V",    (void *) PairingContext_Destroy},
manager/src/main/jni/adb_pairing.cpp-229-    };
manager/src/main/jni/adb_pairing.cpp-230-
manager/src/main/jni/adb_pairing.cpp:231:    env->RegisterNatives(env->FindClass("moe/shizuku/manager/adb/PairingContext"), methods_PairingContext,
manager/src/main/jni/adb_pairing.cpp:232:                         sizeof(methods_PairingContext) / sizeof(JNINativeMethod));
manager/src/main/jni/adb_pairing.cpp-233-
manager/src/main/jni/adb_pairing.cpp-234-    return JNI_VERSION_1_6;
manager/src/main/jni/adb_pairing.cpp-235-}
--
manager/src/main/jni/CMakeLists.txt-30-            COMMAND ${CMAKE_STRIP} --remove-section=.comment "${CMAKE_LIBRARY_OUTPUT_DIRECTORY}/libshizuku.so")
manager/src/main/jni/CMakeLists.txt-31-endif ()
manager/src/main/jni/CMakeLists.txt-32-
manager/src/main/jni/CMakeLists.txt-33-add_library(adb SHARED
manager/src/main/jni/CMakeLists.txt:34:        adb_pairing.cpp misc.cpp)
manager/src/main/jni/CMakeLists.txt-35-
manager/src/main/jni/CMakeLists.txt-36-target_link_libraries(adb log boringssl::crypto_static cxx::cxx)
manager/src/main/jni/CMakeLists.txt-37-
manager/src/main/jni/CMakeLists.txt-38-if (NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-13-import org.bouncycastle.asn1.x509.SubjectPublicKeyInfo
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-14-import org.bouncycastle.cert.X509v3CertificateBuilder
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-15-import org.bouncycastle.operator.jcajce.JcaContentSignerBuilder
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-16-import rikka.core.ktx.unsafeLazy
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:17:import dev.dspaula.ext.runtime.start.adb.AdbTlsIdentity
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-18-import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-19-import dev.dspaula.ext.runtime.start.adb.identity.AdbPublicKeyEncoder
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-20-import java.io.ByteArrayInputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-21-import java.math.BigInteger
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-37-import javax.net.ssl.SSLEngine
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-38-import javax.net.ssl.X509ExtendedKeyManager
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-39-import javax.net.ssl.X509ExtendedTrustManager
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-40-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:41:private const val TAG = "AdbKey"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-42-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:43:class AdbKey(private val adbKeyStore: AdbKeyStore, name: String) : SharedAdbIdentity, AdbTlsIdentity {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-44-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-45-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-46-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-47-        private const val ANDROID_KEYSTORE = "AndroidKeyStore"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:48:        private const val ENCRYPTION_KEY_ALIAS = "_adbkey_encryption_key_"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:49:        private const val ENCRYPTION_MODE_KEY = "adbkey_encryption_mode"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:50:        private const val SOFTWARE_ENCRYPTION_KEY = "adbkey_software_key"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-51-        private const val MODE_KEYSTORE = "keystore"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-52-        private const val MODE_SOFTWARE = "software"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-53-        private const val TRANSFORMATION = "AES/GCM/NoPadding"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-54-
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-107-        AdbPublicKeyEncoder.encode(publicKey, name)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-108-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-109-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-110-    private fun getOrCreateEncryptionKey(): Key {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:111:        val hasStoredIdentity = adbKeyStore.get() != null
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:112:        val storedMode = adbKeyStore.getString(ENCRYPTION_MODE_KEY)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-113-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-114-        if (storedMode == MODE_KEYSTORE) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-115-            return getAndroidKeystoreKey(createIfMissing = !hasStoredIdentity)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-116-        }
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-124-        // Legacy Manager identities used this alias. Require the original
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-125-        // key; never generate a replacement for existing ciphertext.
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-126-        if (hasStoredIdentity) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-127-            val key = getAndroidKeystoreKey(createIfMissing = false)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:128:            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-129-            return key
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-130-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-131-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-132-        // Only a new identity may fall back to software encryption.
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-133-        val key = try {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-134-            getAndroidKeystoreKey(createIfMissing = true)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-135-        } catch (exception: Exception) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:136:            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_SOFTWARE)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-137-            return getSoftwareEncryptionKey(hasStoredIdentity = false)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-138-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-139-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-140-        // Do not turn a metadata persistence failure into a software fallback.
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:141:        adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-142-        return key
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-143-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-144-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-145-    private fun getAndroidKeystoreKey(createIfMissing: Boolean): Key {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-176-        return keyGenerator.generateKey()
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-177-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-178-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-179-    private fun getSoftwareEncryptionKey(hasStoredIdentity: Boolean): Key {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:180:        val encoded = adbKeyStore.getString(SOFTWARE_ENCRYPTION_KEY)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-181-        if (encoded != null) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-182-            val bytes = try {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-183-                Base64.decode(encoded, Base64.NO_WRAP)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-184-            } catch (exception: IllegalArgumentException) {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-202-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-203-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-204-        val bytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-205-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:206:            adbKeyStore.putString(
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-207-                SOFTWARE_ENCRYPTION_KEY,
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-208-                Base64.encodeToString(bytes, Base64.NO_WRAP)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-209-            )
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-210-            return SecretKeySpec(bytes, "AES")
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-240-    private fun getOrCreatePrivateKey(): RSAPrivateKey {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-241-        var privateKey: RSAPrivateKey? = null
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-242-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-243-        val aad = ByteArray(16)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:244:        "adbkey".toByteArray().copyInto(aad)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-245-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:246:        val ciphertext = adbKeyStore.get()
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-247-        if (ciphertext != null) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-248-            val plaintext = decrypt(ciphertext, aad)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-249-                ?: throw GeneralSecurityException("Stored ADB identity ciphertext is invalid")
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-250-            try {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-269-        val encodedPrivateKey = createdPrivateKey.encoded
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-270-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-271-            val encrypted = encrypt(encodedPrivateKey, aad)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-272-                ?: throw GeneralSecurityException("Unable to encrypt the new ADB identity")
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:273:            adbKeyStore.put(encrypted)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-274-        } finally {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-275-            encodedPrivateKey.fill(0)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-276-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-277-        return createdPrivateKey
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-278-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-279-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-280-    override fun signToken(token: ByteArray): ByteArray = sign(token)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-281-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:282:    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-283-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-284-    fun sign(data: ByteArray?): ByteArray {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-285-        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-286-        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-368-    @RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-369-    override fun getTlsContext(): SSLContext = sslContext
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-370-}
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-371-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:372:interface AdbKeyStore {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-373-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-374-    fun put(bytes: ByteArray)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-375-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-376-    fun get(): ByteArray?
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-379-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-380-    fun putString(key: String, value: String)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-381-}
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-382-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:383:class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-384-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:385:    private val preferenceKey = "adbkey"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-386-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-387-    override fun put(bytes: ByteArray) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-388-        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-389-        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-10-    constructor(cause: Throwable) : super(cause)
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-11-    constructor()
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-12-}
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-13-
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt:14:class AdbInvalidPairingCodeException : AdbException()
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-15-
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt:16:class AdbPairingProtocolException : AdbException()
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-17-
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt:18:class AdbKeyException(cause: Throwable) : AdbException(cause)
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-14-import androidx.core.view.isGone
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-15-import androidx.core.view.isVisible
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-16-import moe.shizuku.manager.AppConstants
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-17-import moe.shizuku.manager.app.AppBarActivity
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:18:import moe.shizuku.manager.databinding.AdbPairingTutorialActivityBinding
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-19-import rikka.compatibility.DeviceCompatibility
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-20-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-21-@RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:22:class AdbPairingTutorialActivity : AppBarActivity() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-23-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:24:    private lateinit var binding: AdbPairingTutorialActivityBinding
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-25-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-26-    private var notificationEnabled: Boolean = false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-27-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-28-    override fun onCreate(savedInstanceState: Bundle?) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-29-        super.onCreate(savedInstanceState)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-30-        val context = this
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-31-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:32:        binding = AdbPairingTutorialActivityBinding.inflate(layoutInflater)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-33-        setContentView(binding.root)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-34-        supportActionBar?.setDisplayHomeAsUpEnabled(true)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-35-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-36-        notificationEnabled = isNotificationEnabled()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-37-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-38-        if (notificationEnabled) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:39:            startPairingService()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-40-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-41-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-42-        binding.apply {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-43-            syncNotificationEnabled()
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-81-    private fun isNotificationEnabled(): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-82-        val context = this
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-83-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-84-        val nm = context.getSystemService(NotificationManager::class.java)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:85:        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-86-        return nm.areNotificationsEnabled() &&
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-87-                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-88-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-89-
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-95-            notificationEnabled = newNotificationEnabled
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-96-            syncNotificationEnabled()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-97-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-98-            if (newNotificationEnabled) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:99:                startPairingService()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-100-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-101-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-102-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-103-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:104:    private fun startPairingService() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt:105:        val intent = AdbPairingService.startIntent(this)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-106-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-107-            startForegroundService(intent)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-108-        } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt-109-            Log.e(AppConstants.TAG, "startForegroundService", e)
--
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-1-package moe.shizuku.manager.adb
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-2-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:3:import android.accessibilityservice.AccessibilityService
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:4:import android.accessibilityservice.GestureDescription
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-5-import android.content.ComponentName
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-6-import android.content.Context
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-7-import android.graphics.Path
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-8-import android.graphics.Rect
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-9-import android.os.Handler
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-10-import android.os.Looper
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-11-import android.provider.Settings
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:12:import android.view.accessibility.AccessibilityEvent
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:13:import android.view.accessibility.AccessibilityNodeInfo
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-14-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-15-/**
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:16: * Opens the details of the paired device named "shizuku".
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-17- * The user completes the Forget action manually.
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-18- */
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:19:class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-20-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-21-    private val handler = Handler(Looper.getMainLooper())
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-22-    private var lastHandledRequestId = 0L
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-23-
--
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-26-            ?: return@Runnable
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-27-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-28-        if (requestId <= lastHandledRequestId) return@Runnable
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-29-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:30:        val root = runCatching { rootInActiveWindow }.getOrNull()
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-31-            ?: return@Runnable
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-32-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-33-        if (root.packageName?.toString() != SETTINGS_PACKAGE) {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-34-            return@Runnable
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-35-        }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-36-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-37-        // Keep the original direct-page detection.
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-38-        if (!hasExact(root, WIRELESS_TITLE) ||
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:39:            !hasExact(root, PAIRED_TITLE)
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-40-        ) {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-41-            return@Runnable
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-42-        }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-43-
--
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-48-            lastHandledRequestId = requestId
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-49-            cancelNavigation(this, requestId)
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-50-            android.util.Log.i(
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-51-                TAG,
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:52:                "Opened paired device details; request=$requestId"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-53-            )
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-54-        }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-55-    }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-56-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:57:    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-58-        if (event == null) return
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-59-        val requestId = pendingNavigationRequest(this) ?: return
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-60-        if (requestId <= lastHandledRequestId) return
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-61-        if (event.packageName?.toString() != SETTINGS_PACKAGE) return
--
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-73-        super.onDestroy()
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-74-    }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-75-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-76-    private fun hasExact(
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:77:        node: AccessibilityNodeInfo,
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-78-        expected: String
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-79-    ): Boolean = findExact(node, expected) != null
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-80-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-81-    private fun findExact(
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:82:        node: AccessibilityNodeInfo,
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-83-        expected: String
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:84:    ): AccessibilityNodeInfo? {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-85-        if (!node.isVisibleToUser) return null
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-86-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-87-        val text = node.text?.toString()?.trim()
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-88-        val description = node.contentDescription?.toString()?.trim()
--
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-99-        }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-100-        return null
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-101-    }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-102-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:103:    private fun tapRow(node: AccessibilityNodeInfo): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:104:        var row: AccessibilityNodeInfo? = node
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-105-        while (row != null && !row.isClickable) {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-106-            row = row.parent
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-107-        }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-108-
--
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-122-            )
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-123-            .build()
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-124-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-125-        return runCatching {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:126:            dispatchGesture(gesture, null, null)
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-127-        }.getOrDefault(false)
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-128-    }
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-129-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-130-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-131-        private const val TAG = "ShizukuWirelessAdb"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-132-        private const val SETTINGS_PACKAGE = "com.android.settings"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-133-        private const val WIRELESS_TITLE = "Wireless debugging"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:134:        private const val PAIRED_TITLE = "Paired devices"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-135-        private const val DEVICE_NAME = "shizuku"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:136:        private const val PREFS = "wireless_adb_unpair_navigation"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-137-        private const val REQUESTED = "requested_id"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-138-        private const val SEQUENCE = "request_sequence"
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-139-        private const val SCAN_DELAY_MS = 300L
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-140-        private const val TAP_DURATION_MS = 60L
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-141-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-142-        fun isEnabled(context: Context): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-143-            val enabled = Settings.Secure.getString(
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-144-                context.contentResolver,
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:145:                Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-146-            ) ?: return false
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-147-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-148-            val expected = ComponentName(
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-149-                context,
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt:150:                WirelessAdbUnpairAccessibilityService::class.java
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-151-            ).flattenToString()
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-152-
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-153-            return enabled.split(':').any {
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt-154-                it.equals(expected, ignoreCase = true)
--
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-25-import javax.net.ssl.SSLSocket
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-26-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-27-private const val TAG = "AdbClient"
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-28-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt:29:class AdbClient(private val host: String, private val port: Int, private val key: AdbKey) : Closeable {
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-30-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-31-    private lateinit var socket: Socket
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-32-    private lateinit var plainInputStream: DataInputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-33-    private lateinit var plainOutputStream: DataOutputStream
--
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-15-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-16-import dev.dspaula.ext.app.ExtAppComposition
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-17-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-18-import moe.shizuku.manager.adb.AdbClient
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt:19:import moe.shizuku.manager.adb.AdbKeyException
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-20-import moe.shizuku.manager.app.AppBarActivity
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-21-import moe.shizuku.manager.databinding.StarterActivityBinding
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-22-import rikka.lifecycle.Resource
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-23-import rikka.lifecycle.Status
--
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-70-                })
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-71-            } else if (it.status == Status.ERROR) {
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-72-                var message = 0
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-73-                when (it.error) {
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt:74:                    is AdbKeyException -> {
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-75-                        message = R.string.adb_error_key_store
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-76-                    }
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-77-                    is NotRootedException -> {
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-78-                        message = R.string.start_with_root_failed
--
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-176-            } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-177-                e.printStackTrace()
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-178-                sb.append('\n').append(Log.getStackTraceString(e))
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-179-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt:180:                postResult(AdbKeyException(e))
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-181-                return@launch
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-182-            }
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-183-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-184-            AdbClient(host, port, key).runCatching {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-12-import java.net.NetworkInterface
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-13-import java.net.ServerSocket
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-14-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-15-@RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:16:class AdbMdns(
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-17-    context: Context, private val serviceType: String,
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-18-    private val observer: Observer<Int>
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-19-) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-20-
--
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-79-    } catch (e: IOException) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-80-        true
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-81-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-82-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:83:    internal class DiscoveryListener(private val adbMdns: AdbMdns) : NsdManager.DiscoveryListener {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-84-        override fun onDiscoveryStarted(serviceType: String) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-85-            Log.v(TAG, "onDiscoveryStarted: $serviceType")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-86-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:87:            adbMdns.onDiscoveryStart()
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-88-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-89-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-90-        override fun onStartDiscoveryFailed(serviceType: String, errorCode: Int) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-91-            Log.v(TAG, "onStartDiscoveryFailed: $serviceType, $errorCode")
--
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-93-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-94-        override fun onDiscoveryStopped(serviceType: String) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-95-            Log.v(TAG, "onDiscoveryStopped: $serviceType")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-96-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:97:            adbMdns.onDiscoveryStop()
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-98-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-99-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-100-        override fun onStopDiscoveryFailed(serviceType: String, errorCode: Int) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-101-            Log.v(TAG, "onStopDiscoveryFailed: $serviceType, $errorCode")
--
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-103-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-104-        override fun onServiceFound(serviceInfo: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-105-            Log.v(TAG, "onServiceFound: ${serviceInfo.serviceName}")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-106-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:107:            adbMdns.onServiceFound(serviceInfo)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-108-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-109-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-110-        override fun onServiceLost(serviceInfo: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-111-            Log.v(TAG, "onServiceLost: ${serviceInfo.serviceName}")
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-112-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:113:            adbMdns.onServiceLost(serviceInfo)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-114-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-115-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-116-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:117:    internal class ResolveListener(private val adbMdns: AdbMdns) : NsdManager.ResolveListener {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-118-        override fun onResolveFailed(nsdServiceInfo: NsdServiceInfo, i: Int) {}
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-119-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-120-        override fun onServiceResolved(nsdServiceInfo: NsdServiceInfo) {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:121:            adbMdns.onServiceResolved(nsdServiceInfo)
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-122-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-123-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-124-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-125-
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-126-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:127:        const val TLS_CONNECT = "_adb-tls-connect._tcp"
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:128:        const val TLS_PAIRING = "_adb-tls-pairing._tcp"
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt:129:        const val TAG = "AdbMdns"
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-130-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt-131-}
--
manager/src/main/res/values-b+es+419/strings.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/values-b+es+419/strings.xml-2-<resources>
manager/src/main/res/values-b+es+419/strings.xml-3-    <string name="paring_code_is_wrong">El código de emparejamiento es incorrecto.</string>
manager/src/main/res/values-b+es+419/strings.xml:4:    <string name="dialog_adb_pairing_paring_code">Código de emparejamiento</string>
manager/src/main/res/values-b+es+419/strings.xml:5:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
manager/src/main/res/values-b+es+419/strings.xml:6:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
manager/src/main/res/values-b+es+419/strings.xml-7-    <string name="dialog_adb_discovery_message">Habilite \"Depuración inalámbrica\" en \"Opciones de desarrollador\". La \"depuración inalámbrica\" se desactiva automáticamente cuando cambia la red.
manager/src/main/res/values-b+es+419/strings.xml-8-\n
manager/src/main/res/values-b+es+419/strings.xml-9-\nTenga en cuenta que no desactive las \"Opciones de desarrollador\" o la \"Depuración USB\", o Shizuku se detendrá.</string>
manager/src/main/res/values-b+es+419/strings.xml-10-    <string name="home_status_service_version_update">Versión %2$s, %1$s&lt;br&gt;Vuelva a empezar para actualizar a la versión %3$s</string>
manager/src/main/res/values-b+es+419/strings.xml-11-    <string name="dialog_requesting_legacy_button_open_shizuku">Abrir Shizuku</string>
manager/src/main/res/values-b+es+419/strings.xml-12-    <string name="action_about">Acerca de</string>
manager/src/main/res/values-b+es+419/strings.xml-13-    <string name="development_settings">Opciones de desarrollador</string>
manager/src/main/res/values-b+es+419/strings.xml:14:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
manager/src/main/res/values-b+es+419/strings.xml:15:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
manager/src/main/res/values-b+es+419/strings.xml-16-    <string name="dialog_adb_invalid_port">El puerto es un número entero comprendido entre 1 y 65535.</string>
manager/src/main/res/values-b+es+419/strings.xml-17-    <string name="dialog_adb_port">Puerto</string>
manager/src/main/res/values-b+es+419/strings.xml-18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
manager/src/main/res/values-b+es+419/strings.xml-19-    <string name="home_wireless_adb_title">Iniciar desde depuración inalámbrica</string>
--
manager/src/main/res/values-b+es+419/strings.xml-43-    <string name="settings_user_interface">Apariencia</string>
manager/src/main/res/values-b+es+419/strings.xml-44-    <string name="settings_language">Idioma</string>
manager/src/main/res/values-b+es+419/strings.xml-45-    <string name="settings_title">Configuraciones</string>
manager/src/main/res/values-b+es+419/strings.xml-46-    <string name="home_learn_more_title">Aprende sobre Shizuku</string>
manager/src/main/res/values-b+es+419/strings.xml:47:    <string name="home_app_management_view_authorized_apps">Toque para administrar aplicaciones autorizadas</string>
manager/src/main/res/values-b+es+419/strings.xml-48-    <string name="home_app_management_title">Gestión de aplicaciones</string>
manager/src/main/res/values-b+es+419/strings.xml-49-    <string name="home_root_button_restart">Reiniciar</string>
manager/src/main/res/values-b+es+419/strings.xml-50-    <string name="home_root_button_start">Iniciar</string>
manager/src/main/res/values-b+es+419/strings.xml-51-    <string name="home_root_title">Iniciar (para dispositivos root)</string>
--
manager/src/main/res/values-b+es+419/strings.xml-65-    <string name="notification_service_start_no_root">No se ha podido solicitar el permiso de root.</string>
manager/src/main/res/values-b+es+419/strings.xml-66-    <string name="notification_channel_service_status">Estado de inicio del servicio</string>
manager/src/main/res/values-b+es+419/strings.xml-67-    <string name="dialog_stop_message">El servicio de Shizuku se detendrá.</string>
manager/src/main/res/values-b+es+419/strings.xml-68-    <string name="settings_startup">Inicio</string>
manager/src/main/res/values-b+es+419/strings.xml:69:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-b+es+419/strings.xml-70-        <item quantity="one">Aplicación %d autorizada</item>
manager/src/main/res/values-b+es+419/strings.xml-71-        <item quantity="other">Aplicaciones %d autorizadas</item>
manager/src/main/res/values-b+es+419/strings.xml-72-    </plurals>
manager/src/main/res/values-b+es+419/strings.xml-73-    <string name="home_root_description_sui">Si estás usando Magisk, puedes probar %1$s. Para los usuarios root, eventualmente reemplazará a Shizuku. Tenga en cuenta que las aplicaciones existentes deben cambiar un poco para utilizar %2$s.</string>
--
manager/src/main/res/values-b+es+419/strings.xml-82-    <string name="start_with_root_failed">No se puede iniciar el servicio porque el permiso de root no está concedido o este dispositivo no está rooteado.</string>
manager/src/main/res/values-b+es+419/strings.xml-83-    <string name="app_management_dialog_adb_is_limited_message">Es muy posible que el fabricante de tu dispositivo limite el permiso de adb.&lt;p&gt;Puede que haya una solución para tu sistema en &lt;b&gt;&lt;a href=\"%1$s\"&gt;este documento&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-b+es+419/strings.xml-84-    <string name="dialog_legacy_not_support_message">El Shizuku heredado está obsoleto desde marzo de 2019. Además, el Shizuku heredado no funciona en los sistemas Android más nuevos.&lt;p&gt;Por favor, pide al desarrollador de &lt;b&gt;%1$s&lt;/b&gt; que se actualice.</string>
manager/src/main/res/values-b+es+419/strings.xml-85-    <string name="home_root_description">Además, Shizuku puede iniciarse automáticamente al arrancar. Si no es así, por favor compruebe si su sistema o herramientas de terceros han restringido Shizuku.&lt;br&gt;Puede consultar %s.</string>
manager/src/main/res/values-b+es+419/strings.xml:86:    <string name="dialog_adb_pairing_message">Por favor, inicie el emparejamiento mediante los siguientes pasos: \"Opciones de desarrollador\" - \"Depuración inalámbrica\" - \"Emparejar el dispositivo con el código de emparejamiento\".
manager/src/main/res/values-b+es+419/strings.xml-87-\n
manager/src/main/res/values-b+es+419/strings.xml-88-\nUna vez iniciado el proceso de emparejamiento, podrá introducir el código de emparejamiento.</string>
manager/src/main/res/values-b+es+419/strings.xml:89:    <string name="adb_pairing">‎Emparejamiento‎</string>
manager/src/main/res/values-b+es+419/strings.xml-90-    <string name="settings_translation_summary">Ayúdanos a traducir %s a tu idioma</string>
manager/src/main/res/values-b+es+419/strings.xml-91-    <string name="terminal_tutorial_3_description">Algunos consejos: conceda permiso de ejecución a %1$s y agréguelo a %2$s , podrá usar %1$s directamente.</string>
manager/src/main/res/values-b+es+419/strings.xml-92-    <string name="terminal_tutorial_3">Finalmente, mueva los archivos a un lugar donde su aplicación de terminal pueda acceder, podrá usar %1$s para ejecutar comandos a través de Shizuku.</string>
manager/src/main/res/values-b+es+419/strings.xml-93-    <string name="terminal_tutorial_2_description">Por ejemplo, si desea usar Shizuku en %1$s, debe reemplazar %2$s con %3$s (%4$s es el nombre del paquete de %1$s).</string>
--
manager/src/main/res/values-b+es+419/strings.xml-99-    <string name="home_terminal_title">Utilice Shizuku en apps de terminal</string>
manager/src/main/res/values-b+es+419/strings.xml-100-    <string name="home_terminal_description">Ejecute comandos a través de Shizuku en las aplicaciones de terminal que le gusten</string>
manager/src/main/res/values-b+es+419/strings.xml-101-    <string name="terminal_tutorial_1">Primero, exporte archivos a cualquier lugar que desee. Encontrará dos archivos,%1$s y %2$s.</string>
manager/src/main/res/values-b+es+419/strings.xml-102-    <string name="rish_description">Con %1$s, en cualquier aplicación de terminal, puede conectarse e interactuar con el shell que ejecuta Shizuku. &lt;p&gt;Acerca del uso detallado %1$s, toca para ver el documento.</string>
manager/src/main/res/values-b+es+419/strings.xml:103:    <string name="adb_pairing_tutorial_content_notification">Shizuku te enviará una notificación para completar la vinculación</string>
manager/src/main/res/values-b+es+419/strings.xml-104-    <string name="home_wireless_adb_description">A partir de Android 11 o menor, puedes activar la opción de depuración inalámbrica y ejecutar Shizuku desde tu dispositivo, sin necesidad de conectar a una computadora.&lt;p&gt;Por favor revisa la primera guía de paso a paso.</string>
manager/src/main/res/values-b+es+419/strings.xml-105-    <string name="home_wireless_adb_view_guide_button">Guía paso a paso</string>
manager/src/main/res/values-b+es+419/strings.xml:106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digita el código en la notificación para completar el emparejamiento.</string>
manager/src/main/res/values-b+es+419/strings.xml:107:    <string name="notification_adb_pairing_input_paring_code">Ingresar código de emparejamiento</string>
manager/src/main/res/values-b+es+419/strings.xml:108:    <string name="adb_pairing_tutorial_title">Vincula Shizuku con tu dispositivo</string>
manager/src/main/res/values-b+es+419/strings.xml-109-    <string name="home_wireless_adb_description_pre_11">Versiones anteriores a Android 11, es necesario conectar a una computadora para activar la depuración inalámbrica.</string>
manager/src/main/res/values-b+es+419/strings.xml-110-    <string name="notification_settings">Opciones de Notificacion</string>
manager/src/main/res/values-b+es+419/strings.xml:111:    <string name="notification_adb_pairing_failed_title">¡Hubo un problema al emparejar!</string>
manager/src/main/res/values-b+es+419/strings.xml:112:    <string name="notification_adb_pairing_retry">Reintentar</string>
manager/src/main/res/values-b+es+419/strings.xml:113:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notificación from Shizuku. Please allow Shizuku to post notifications.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.</string>
manager/src/main/res/values-b+es+419/strings.xml-114-</resources>
--
manager/src/main/res/values-pt-rBR/strings.xml-45-    <string name="app_management_dialog_adb_is_limited_message">É bem provável que o fabricante do seu dispositivo limite a permissão do ADB.&lt;p&gt;Pode haver uma solução para seu sistema &lt;b&gt;&lt;a href=\"%1$s\"&gt;neste documento&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-pt-rBR/strings.xml-46-    <string name="app_management_dialog_adb_is_limited_title">A permissão do ADB é limitada</string>
manager/src/main/res/values-pt-rBR/strings.xml-47-    <string name="home_learn_more_description">Aprenda a desenvolver com Shizuku</string>
manager/src/main/res/values-pt-rBR/strings.xml-48-    <string name="home_learn_more_title">Aprenda sobre Shizuku</string>
manager/src/main/res/values-pt-rBR/strings.xml:49:    <string name="home_app_management_view_authorized_apps">Toque para gerenciar os aplicativos autorizados</string>
manager/src/main/res/values-pt-rBR/strings.xml:50:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-pt-rBR/strings.xml-51-        <item quantity="one">%d aplicativo autorizado</item>
manager/src/main/res/values-pt-rBR/strings.xml-52-        <item quantity="other">%d aplicativos autorizados</item>
manager/src/main/res/values-pt-rBR/strings.xml-53-    </plurals>
manager/src/main/res/values-pt-rBR/strings.xml-54-    <string name="home_app_management_title">Gerenciador de aplicativos</string>
--
manager/src/main/res/values-pt-rBR/strings.xml-60-    <string name="development_settings">Opções do Desenvolvedor</string>
manager/src/main/res/values-pt-rBR/strings.xml-61-    <string name="adb_pair_required">Execute o primeiro passo de pareamento.</string>
manager/src/main/res/values-pt-rBR/strings.xml-62-    <string name="adb_error_key_store">Incapaz de gerar a chave para a Depuração via Wireless.
manager/src/main/res/values-pt-rBR/strings.xml-63-\nIsso pode ocorrer porque o mecanismo que armazena as chaves deste aparelho está quebrado.</string>
manager/src/main/res/values-pt-rBR/strings.xml:64:    <string name="adb_pairing_requires_multi_window_reason">O sistema necessita da caixa de diálogo de pareamento sempre visível. Usar o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
manager/src/main/res/values-pt-rBR/strings.xml:65:    <string name="adb_pairing_requires_multi_window">Primeiramente, ative o modo de janela dividida, por favor.</string>
manager/src/main/res/values-pt-rBR/strings.xml:66:    <string name="dialog_adb_pairing_message">Comece o pareamento seguindo às etapas: \"Opções do Desenvolvedor\" → \"Depuração por Wi-Fi\" → \"Parear aparelho usando um código de pareamento\".
manager/src/main/res/values-pt-rBR/strings.xml-67-\n
manager/src/main/res/values-pt-rBR/strings.xml-68-\nApós o início do pareamento, você poderá colocar o código de pareamento gerado.</string>
manager/src/main/res/values-pt-rBR/strings.xml-69-    <string name="dialog_wireless_adb_not_enabled">A Depuração via Wireless não está ativada.
manager/src/main/res/values-pt-rBR/strings.xml-70-\nObserve que, antes do Android 11, para habilitar a Depuração via Wireless a conexão com um computador é obrigatória.</string>
manager/src/main/res/values-pt-rBR/strings.xml-71-    <string name="cannot_connect_port">Não é possível conectar ao serviço de Depuração via Wireless.</string>
manager/src/main/res/values-pt-rBR/strings.xml-72-    <string name="paring_code_is_wrong">O código de pareamento está errado.</string>
manager/src/main/res/values-pt-rBR/strings.xml:73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:74:    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:75:    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
manager/src/main/res/values-pt-rBR/strings.xml:76:    <string name="adb_pairing">Vinculando</string>
manager/src/main/res/values-pt-rBR/strings.xml:77:    <string name="adb_unpair">Desvincular</string>
manager/src/main/res/values-pt-rBR/strings.xml-78-    <string name="dialog_adb_port">Porta</string>
manager/src/main/res/values-pt-rBR/strings.xml-79-    <string name="dialog_adb_invalid_port">A porta é um número inteiro que varia de 1 a 65535.</string>
manager/src/main/res/values-pt-rBR/strings.xml-80-    <string name="dialog_adb_discovery_message">Por favor, ative \"Depuração via Wireless\" ou \"Depuração via Wi-Fi\" nas \"Opções do Desenvolvedor\". A Depuração via Wireless é, automaticamente, desativada ao trocar de rede.
manager/src/main/res/values-pt-rBR/strings.xml-81-\n
--
manager/src/main/res/values-pt-rBR/strings.xml-100-    <string name="home_terminal_description">Executar comandos pelo Shizuku no seu app de terminal preferido</string>
manager/src/main/res/values-pt-rBR/strings.xml-101-    <string name="terminal_tutorial_1">Primeiro, exporte os arquivos para onde quiser. Serão dois arquivos: %1$s e %2$s.</string>
manager/src/main/res/values-pt-rBR/strings.xml-102-    <string name="home_terminal_title">Usar o Shizuku em apps de terminal</string>
manager/src/main/res/values-pt-rBR/strings.xml-103-    <string name="rish_description">Com %1$s, em qualquer aplicativo de terminal, você pode se conectar e interagir com o shell executado pelo Shizuku. &lt;p&gt; Sobre o uso detalhado %1$s, toque para ver o documento.</string>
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
manager/src/main/res/values-pt-rBR/strings.xml-115-    <string name="home_wireless_adb_description">No Android 11 ou superior, você pode ativar a Depuração via Wireless e iniciar o Shizuku diretamente do seu dispositivo, sem se conectar a um computador. &lt;p&gt; Primeiro, consulte esse guia passo a passo.</string>
manager/src/main/res/values-pt-rBR/strings.xml-116-    <string name="home_wireless_adb_description_pre_11">Antes do Android 11, é necessário conectar-se a um computador para habilitar a Depuração via Wireless.</string>
manager/src/main/res/values-pt-rBR/strings.xml-117-    <string name="home_wireless_adb_view_guide_button">Guia passo a passo</string>
manager/src/main/res/values-pt-rBR/strings.xml:118:    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
manager/src/main/res/values-pt-rBR/strings.xml-119-    <string name="notification_settings">Opções de notificações</string>
manager/src/main/res/values-pt-rBR/strings.xml:120:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
manager/src/main/res/values-pt-rBR/strings.xml:121:    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
manager/src/main/res/values-pt-rBR/strings.xml:122:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:123:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
manager/src/main/res/values-pt-rBR/strings.xml:124:    <string name="notification_adb_pairing_retry">Tentar novamente</string>
manager/src/main/res/values-pt-rBR/strings.xml:125:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
manager/src/main/res/values-pt-rBR/strings.xml:126:    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
manager/src/main/res/values-pt-rBR/strings.xml:127:    <string name="adb_pairing_tutorial_content_miui_2">‎Caso contrário, você pode não conseguir inserir o código de paring a partir da notificação.</string>
manager/src/main/res/values-pt-rBR/strings.xml:128:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão da rede.</string>
manager/src/main/res/values-pt-rBR/strings.xml-129-    <string name="settings_use_system_color">Usar tema do sistema</string>
manager/src/main/res/values-pt-rBR/strings.xml-130-    <string name="home_adb_is_limited_title">Você precisa de um passo adicional</string>
manager/src/main/res/values-pt-rBR/strings.xml-131-    <string name="home_app_management_empty">Apps que solicitaram ou declararam acesso ao Shizuku aparecerão aqui.</string>
manager/src/main/res/values-pt-rBR/strings.xml-132-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, tente desativar e reativar a \"Depuração por Wi-Fi\" se não parar de ficar procurando.</string>
--
manager/src/main/res/values-pt-rBR/strings.xml-136-\n
manager/src/main/res/values-pt-rBR/strings.xml-137-\nPode ser necessário reiniciar o Shizuku para que a operação tenha efeito.</string>
manager/src/main/res/values-pt-rBR/strings.xml-138-
manager/src/main/res/values-pt-rBR/strings.xml-139-    <string name="adb_pair">Vincular</string>
manager/src/main/res/values-pt-rBR/strings.xml:140:    <string name="adb_paired">Vinculado</string>
manager/src/main/res/values-pt-rBR/strings.xml:141:    <string name="dialog_adb_pairing_failed">Não foi possível concluir o pareamento. Verifique o código e tente novamente.</string>
manager/src/main/res/values-pt-rBR/strings.xml-142-</resources>
--
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-4-import android.util.Log
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-5-import com.google.android.material.dialog.MaterialAlertDialogBuilder
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-6-import dev.dspaula.ext.app.ExtAppComposition
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-7-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt:8:import moe.shizuku.manager.adb.AdbPairingState
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-9-import rikka.shizuku.Shizuku
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-10-
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-11-/**
manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt-12- * Shared manual-stop flow for the home card and the options menu.
--
manager/src/main/res/values-ang/strings.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/values-ang/strings.xml-2-<resources>
manager/src/main/res/values-ang/strings.xml:3:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-ang/strings.xml-4-        <item quantity="one">Webmaster araçlan</item>
manager/src/main/res/values-ang/strings.xml-5-        <item quantity="other"></item>
manager/src/main/res/values-ang/strings.xml-6-    </plurals>
manager/src/main/res/values-ang/strings.xml-7-    <string name="notification_service_start_failed">Webmaster araçlan</string>
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-23-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-24-private const val kExportedKeyLabel = "adb-label\u0000"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-25-private const val kExportedKeySize = 64
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-26-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:27:private const val kPairingPacketHeaderSize = 6
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-28-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-29-private class PeerInfo(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-30-        val type: Byte,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-31-        data: ByteArray) {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-68-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-69-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-70-}
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-71-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:72:private class PairingPacketHeader(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-73-        val version: Byte,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-74-        val type: Byte,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-75-        val payload: Int) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-76-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-77-    enum class Type(val value: Byte) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:78:        SPAKE2_MSG(0.toByte()),
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-79-        PEER_INFO(1.toByte())
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-80-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-81-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-82-    fun writeTo(buffer: ByteBuffer) {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-85-            put(type)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-86-            putInt(payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-87-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-88-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:89:        Log.d(TAG, "write PairingPacketHeader ${toStringShort()}")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-90-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-91-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-92-    override fun toString(): String {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:93:        return "PairingPacketHeader(${toStringShort()})"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-94-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-95-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-96-    fun toStringShort(): String {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-97-        return "version=${version.toInt()}, type=${type.toInt()}, payload=$payload"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-98-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-99-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-100-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-101-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:102:        fun readFrom(buffer: ByteBuffer): PairingPacketHeader? {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-103-            val version = buffer.get()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-104-            val type = buffer.get()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-105-            val payload = buffer.int
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-106-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-107-            if (version < kMinSupportedKeyHeaderVersion || version > kMaxSupportedKeyHeaderVersion) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:108:                Log.e(TAG, "PairingPacketHeader version mismatch (us=$kCurrentKeyHeaderVersion them=${version})")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-109-                return null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-110-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:111:            if (type != Type.SPAKE2_MSG.value && type != Type.PEER_INFO.value) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:112:                Log.e(TAG, "Unknown PairingPacket type=${type}")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-113-                return null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-114-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-115-            if (payload <= 0 || payload > kMaxPayloadSize) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-116-                Log.e(TAG, "header payload not within a safe payload size (size=${payload})")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-117-                return null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-118-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-119-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:120:            val header = PairingPacketHeader(version, type, payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:121:            Log.d(TAG, "read PairingPacketHeader ${header.toStringShort()}")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-122-            return header
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-123-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-124-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-125-}
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-126-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:127:private class PairingContext private constructor(private val nativePtr: Long) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-128-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-129-    val msg: ByteArray
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-130-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-131-    init {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-160-    private external fun nativeDestroy(nativePtr: Long)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-161-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-162-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-163-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:164:        fun create(password: ByteArray): PairingContext? {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-165-            val nativePtr = nativeConstructor(true, password)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:166:            return if (nativePtr != 0L) PairingContext(nativePtr) else null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-167-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-168-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-169-        @JvmStatic
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-170-        private external fun nativeConstructor(isClient: Boolean, password: ByteArray): Long
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-171-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-172-}
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-173-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-174-@RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:175:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-176-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-177-    private enum class State {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-178-        Ready,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-179-        ExchangingMsgs,
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-189-    private val readTimeoutMs = 15_000
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-190-    private val startGuard = AtomicBoolean(false)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-191-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-192-    private fun checkActive() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:193:        check(!closed) { "Pairing operation was cancelled." }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-194-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-195-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-196-    private lateinit var inputStream: DataInputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-197-    private lateinit var outputStream: DataOutputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-198-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-199-    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:200:    private lateinit var pairingContext: PairingContext
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-201-    private var state: State = State.Ready
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-202-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-203-    fun start(): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-204-        check(startGuard.compareAndSet(false, true)) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:205:            "Pairing operation has already been started."
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-206-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-207-        checkActive()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-208-        return try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-209-            setupTlsConnection()
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-219-            checkActive()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-220-            true
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-221-        } finally {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-222-            state = State.Stopped
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:223:            destroyPairingContext()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-224-            closeTransport()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-225-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-226-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-227-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-228-    private fun setupTlsConnection() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-229-        checkActive()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:230:        require(port in 1..65535) { "Invalid pairing port." }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:231:        require(pairCode.matches(Regex("\\d{6}"))) { "Pairing code must contain six digits." }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-232-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-233-        val tcp = Socket()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-234-        socket = tcp
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-235-        checkActive()
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-250-        Log.d(TAG, "Handshake succeeded.")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-251-        inputStream = DataInputStream(ssl.inputStream)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-252-        outputStream = DataOutputStream(ssl.outputStream)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-253-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:254:        val pairCodeBytes = pairCode.toByteArray(Charsets.UTF_8)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-255-        var keyMaterial: ByteArray? = null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-256-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-257-            val exported = Conscrypt.exportKeyingMaterial(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-258-                ssl, kExportedKeyLabel, null, kExportedKeySize
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-259-            )
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-260-            keyMaterial = exported
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-261-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:262:            val passwordBytes = ByteArray(pairCodeBytes.size + exported.size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-263-            try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:264:                pairCodeBytes.copyInto(passwordBytes)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:265:                exported.copyInto(passwordBytes, pairCodeBytes.size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:266:                val context = PairingContext.create(passwordBytes)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:267:                checkNotNull(context) { "Unable to create PairingContext." }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:268:                pairingContext = context
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-269-            } finally {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-270-                passwordBytes.fill(0)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-271-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-272-        } finally {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:273:            pairCodeBytes.fill(0)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-274-            keyMaterial?.fill(0)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-275-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-276-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-277-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:278:    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:279:        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-280-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-281-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:282:    private fun readHeader(): PairingPacketHeader? {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-283-        checkActive()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:284:        val bytes = ByteArray(kPairingPacketHeaderSize)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-285-        inputStream.readFully(bytes)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-286-        val buffer = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:287:        return PairingPacketHeader.readFrom(buffer)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-288-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-289-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:290:    private fun writeHeader(header: PairingPacketHeader, payload: ByteArray) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-291-        checkActive()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:292:        val buffer = ByteBuffer.allocate(kPairingPacketHeaderSize).order(ByteOrder.BIG_ENDIAN)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-293-        header.writeTo(buffer)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-294-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-295-        outputStream.write(buffer.array())
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-296-        outputStream.write(payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-297-        Log.d(TAG, "write payload, size=${payload.size}")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-298-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-299-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-300-    private fun doExchangeMsgs(): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:301:        val msg = pairingContext.msg
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-302-        val size = msg.size
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-303-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:304:        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-305-        writeHeader(ourHeader, msg)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-306-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-307-        val theirHeader = readHeader() ?: return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:308:        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-309-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-310-        val theirMessage = ByteArray(theirHeader.payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-311-        inputStream.readFully(theirMessage)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-312-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:313:        if (!pairingContext.initCipher(theirMessage)) return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-314-        return true
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-315-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-316-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-317-    private fun doExchangePeerInfo(): Boolean {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-318-        val buf = ByteBuffer.allocate(kMaxPeerInfoSize).order(ByteOrder.BIG_ENDIAN)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-319-        peerInfo.writeTo(buf)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-320-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:321:        val outbuf = pairingContext.encrypt(buf.array()) ?: return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-322-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:323:        val ourHeader = createHeader(PairingPacketHeader.Type.PEER_INFO, outbuf.size)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-324-        writeHeader(ourHeader, outbuf)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-325-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-326-        val theirHeader = readHeader() ?: return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:327:        if (theirHeader.type != PairingPacketHeader.Type.PEER_INFO.value) return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-328-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-329-        val theirMessage = ByteArray(theirHeader.payload)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-330-        inputStream.readFully(theirMessage)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-331-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:332:        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-333-        if (decrypted.size != kMaxPeerInfoSize) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-334-            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-335-            return false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-336-        }
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-348-        try { sslSocket?.close() } catch (_: Exception) { }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-349-        try { socket?.close() } catch (_: Exception) { }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-350-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-351-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:352:    private fun destroyPairingContext() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:353:        if (::pairingContext.isInitialized) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-354-            try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:355:                pairingContext.destroy()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-356-            } catch (e: Exception) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:357:                Log.w(TAG, "Unable to destroy pairing context cleanly.", e)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-358-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-359-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-360-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-361-
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-2-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-3-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-4-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-5-/**
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt:6: * UI-only pairing indicator. Does not modify ADB keys or system authorization.
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-7- */
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt:8:object AdbPairingState {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-9-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt:10:    const val KEY_PAIRED = "adb_pairing_visual_paired"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-11-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt:12:    fun isPaired(): Boolean =
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt:13:        ShizukuSettings.getPreferences().getBoolean(KEY_PAIRED, false)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-14-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt:15:    fun setPaired(paired: Boolean) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-16-        ShizukuSettings.getPreferences()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-17-            .edit()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt:18:            .putBoolean(KEY_PAIRED, paired)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-19-            .apply()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-20-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt-21-}
--
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-6- * Canonical Manager ADB identity.
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-7- * Uses the existing Manager preferences and Android Keystore alias.
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-8- */
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-9-object ManagerAdbIdentity {
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt:10:    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt:11:        AdbKey(
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt:12:            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-13-            "shizuku"
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-14-        )
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-15-    }
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-16-}
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-28-import kotlinx.coroutines.ensureActive
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-29-import kotlinx.coroutines.launch
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-30-import androidx.lifecycle.viewModelScope
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-31-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:32:import moe.shizuku.manager.adb.AdbPairingState
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-33-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-34-import moe.shizuku.manager.adb.*
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-35-import moe.shizuku.manager.databinding.AdbPairDialogBinding
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-36-import rikka.lifecycle.viewModels
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-47-        val context = requireContext()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-48-        binding = AdbPairDialogBinding.inflate(LayoutInflater.from(context))
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-49-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-50-        val builder = MaterialAlertDialogBuilder(context).apply {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:51:            setTitle(R.string.dialog_adb_pairing_title)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-52-            setView(binding.root)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-53-            setNegativeButton(android.R.string.cancel, null)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-54-            setPositiveButton(android.R.string.ok, null)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-55-            setNeutralButton(R.string.development_settings, null)
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-60-        return dialog
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-61-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-62-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-63-    private fun onDialogShow(dialog: AlertDialog) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:64:        binding.pairingCode.editText!!.doAfterTextChanged {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:65:            binding.pairingCode.error = null
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-66-        }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-67-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:68:        binding.pairingCode.error = null
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-69-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-70-        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-71-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-72-        dialog.getButton(AlertDialog.BUTTON_NEUTRAL).setOnClickListener {
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-91-                binding.port.error = context.getString(R.string.dialog_adb_invalid_port)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-92-                return@setOnClickListener
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-93-            }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-94-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:95:            val password = binding.pairingCode.editText!!.text.toString()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-96-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-97-            viewModel.run(port, password)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-98-        }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-99-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-100-        viewModel.port.observe(this) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-101-            if (it == -1) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:102:                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-103-                binding.text1.isVisible = true
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:104:                binding.pairingCode.isVisible = false
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-105-                binding.port.editText!!.setText(it.toString())
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-106-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-107-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-108-            } else {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:109:                dialog.setTitle(R.string.dialog_adb_pairing_title)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-110-                binding.text1.isVisible = false
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:111:                binding.pairingCode.isVisible = true
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-112-                binding.port.editText!!.setText(it.toString())
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-113-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-114-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-115-            }
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-126-        binding.text1.isVisible = inMultiScreenOrDisplay
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-127-        binding.text2.isVisible = !inMultiScreenOrDisplay
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-128-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-129-        if (inMultiScreenOrDisplay) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:130:            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-131-        } else {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:132:            dialog?.setTitle(R.string.dialog_adb_pairing_title)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-133-        }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-134-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-135-        viewModel.result.observe(this) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-136-            if (it == null) {
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-139-                when (it) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-140-                    is ConnectException -> {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-141-                        binding.port.error = context.getString(R.string.cannot_connect_port)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-142-                    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:143:                    is AdbInvalidPairingCodeException -> {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:144:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-145-                    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:146:                    is AdbPairingProtocolException -> {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:147:                        binding.pairingCode.error = context.getString(R.string.dialog_adb_pairing_failed)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-148-                    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:149:                    is AdbKeyException -> {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-150-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-151-                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-152-                    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-153-                }
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-173-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-174-    private val _port = MutableLiveData<Int>()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-175-    val port = _port as LiveData<Int>
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-176-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:177:    private val adbMdns: AdbMdns = AdbMdns(context, AdbMdns.TLS_PAIRING) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-178-        _port.postValue(it)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-179-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-180-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-181-    @Volatile
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:182:    private var activeClient: AdbPairingClient? = null
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-183-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:184:    private var pairingJob: Job? = null
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-185-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-186-    init {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:187:        adbMdns.start()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-188-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-189-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-190-    fun run(port: Int, password: String) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:191:        if (pairingJob?.isActive == true) return
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-192-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:193:        pairingJob = viewModelScope.launch(Dispatchers.IO) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:194:            var client: AdbPairingClient? = null
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-195-            try {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-196-                val key = try {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-197-                    moe.shizuku.manager.adb.ManagerAdbIdentity.key
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-198-                } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:199:                    throw AdbKeyException(e)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-200-                }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-201-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-202-                currentCoroutineContext().ensureActive()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-203-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:204:                val pairingClient = AdbPairingClient("127.0.0.1", port, password, key)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:205:                client = pairingClient
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:206:                activeClient = pairingClient
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-207-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:208:                val success = pairingClient.use {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-209-                    currentCoroutineContext().ensureActive()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-210-                    it.start()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-211-                }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-212-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-213-                currentCoroutineContext().ensureActive()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-214-                if (success) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:215:                    AdbPairingState.setPaired(true)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-216-                    _result.postValue(null)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-217-                } else {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:218:                    _result.postValue(AdbPairingProtocolException())
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-219-                }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-220-            } catch (e: CancellationException) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-221-                throw e
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-222-            } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-223-                _result.postValue(e)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:224:                Log.w("AdbPairDialog", "Pairing failed.", e)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-225-            } finally {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-226-                if (activeClient === client) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-227-                    activeClient = null
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-228-                }
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-231-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-232-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-233-    override fun onCleared() {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-234-        activeClient?.close()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:235:        pairingJob?.cancel()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:236:        adbMdns.stop()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-237-        super.onCleared()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-238-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-239-}
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-1-package moe.shizuku.manager.home
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-2-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:3:import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-4-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-5-import android.content.Context
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-6-import android.content.ComponentName
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-7-import rikka.shizuku.Shizuku
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-18-import androidx.core.view.isVisible
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-19-import androidx.fragment.app.FragmentActivity
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-20-import moe.shizuku.manager.Helps
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-21-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:22:import moe.shizuku.manager.adb.AdbPairingTutorialActivity
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-23-import moe.shizuku.manager.databinding.HomeItemContainerBinding
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-24-import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-25-import moe.shizuku.manager.ktx.toHtml
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-26-import moe.shizuku.manager.starter.StarterActivity
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-34-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-35-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-36-data class WirelessAdbUiState(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-37-    val running: Boolean,
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:38:    val paired: Boolean
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-39-)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-40-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-41-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-42-class StartWirelessAdbViewHolder(
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-69-            binding.button2.setOnClickListener { v: View ->
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-70-                if (data?.running == true) {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-71-                    val context = v.context
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-72-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:73:                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-74-                        runCatching {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-75-                            context.startActivity(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:76:                                Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-77-                                    flags = Intent.FLAG_ACTIVITY_NEW_TASK
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-78-                                }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-79-                            )
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-80-                        }.onFailure { error ->
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-81-                            android.util.Log.e(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-82-                                "ShizukuWirelessAdb",
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:83:                                "Unable to open Accessibility settings",
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-84-                                error
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-85-                            )
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-86-                        }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-87-                        android.widget.Toast.makeText(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-88-                            context,
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:89:                            R.string.wireless_adb_accessibility_enable_hint,
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-90-                            android.widget.Toast.LENGTH_LONG
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-91-                        ).show()
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-92-                        return@setOnClickListener
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-93-                    }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-94-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-95-                    val navigationRequest =
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:96:                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-97-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-98-                    val tileIntent = Intent(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-99-                        "android.service.quicksettings.action.QS_TILE_PREFERENCES"
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-100-                    ).apply {
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-129-                        context.startActivity(tileIntent)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-130-                    }.recoverCatching {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-131-                        context.startActivity(fallbackIntent)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-132-                    }.onFailure { error ->
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:133:                        WirelessAdbUnpairAccessibilityService.cancelNavigation(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-134-                            context, navigationRequest
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-135-                        )
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-136-                        android.util.Log.e(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-137-                            "ShizukuWirelessAdb",
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-165-            if (state.running) R.drawable.ic_server_stop_24dp
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-166-            else R.drawable.ic_server_start_24dp
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-167-        )
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-168-        binding.button2.setText(
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:169:            if (state.running) R.string.adb_unpair
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-170-            else R.string.adb_pair
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-171-        )
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-172-    }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-173-
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-194-    @RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-195-    private fun onPairClicked(context: Context) {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-196-        if ((context.display?.displayId ?: -1) > 0) {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-197-            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:198:            // pairing dialog can be displayed simultaneously with Shizuku.
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-199-            // Input from notification is harder to use under this situation.
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-200-            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-201-        } else {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:202:            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-203-        }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-204-    }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-205-}
--
manager/src/main/res/values-fil/strings.xml-22-    <string name="home_adb_is_limited_title">May mga karagdagang hakbang kang dapat gawin</string>
manager/src/main/res/values-fil/strings.xml-23-    <string name="home_learn_more_description">Matuto kung paano mag-develop gamit ang Shizuku</string>
manager/src/main/res/values-fil/strings.xml-24-    <string name="home_learn_more_title">Matuto Pa Tungkol sa Shizuku</string>
manager/src/main/res/values-fil/strings.xml-25-    <string name="home_app_management_empty">Lalabas dito ang mga app na hiniling o idineklara ang Shizuku.</string>
manager/src/main/res/values-fil/strings.xml:26:    <string name="home_app_management_view_authorized_apps">Pindutin para pamahalaan ang mga awtorisadong app</string>
manager/src/main/res/values-fil/strings.xml:27:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-fil/strings.xml-28-        <item quantity="one">%d aplikasyon ang awtorisado</item>
manager/src/main/res/values-fil/strings.xml-29-        <item quantity="other">%d na aplikasyon ang awtorisado</item>
manager/src/main/res/values-fil/strings.xml-30-    </plurals>
manager/src/main/res/values-fil/strings.xml-31-    <string name="home_app_management_title">Pamamahala sa aplikasyon</string>
--
manager/src/main/res/values-fil/strings.xml-33-    <string name="home_root_button_start">Simulan</string>
manager/src/main/res/values-fil/strings.xml-34-    <string name="home_root_description_sui">Kung gumagamit ka ng Magisk, subukan mo ang %1$s. Para sa mga may root, dahan-dahan nitong papalitan ang Shizuku. Tandaan, may kaunting pagbabagong kakailanganin ang mga kasalukuyang app para gamitin ang %2$s.</string>
manager/src/main/res/values-fil/strings.xml-35-    <string name="home_root_description">Pwede ring awtomatikong masimulan ang Shizuku pagka-boot. Kung hindi, maaaring nilimitahan ng iyong sistema o ng third-party na kagamitan ang Shizuku.&lt;br&gt;Sumangguni sa %s.</string>
manager/src/main/res/values-fil/strings.xml-36-    <string name="home_root_title">Simulan (para sa mga device na may root)</string>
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
manager/src/main/res/values-fil/strings.xml-48-    <string name="notification_settings">Mga opsyon sa notipikasyon</string>
manager/src/main/res/values-fil/strings.xml-49-    <string name="development_settings">Mga opsyon ng developer</string>
manager/src/main/res/values-fil/strings.xml-50-    <string name="adb_pair_required">Sundin muna ang mga hakbang sa pagpapares.</string>
manager/src/main/res/values-fil/strings.xml-51-    <string name="adb_error_key_store">Hindi makagawa ng susi para sa wireless na pag-debug.
manager/src/main/res/values-fil/strings.xml-52-\nMaaaring sira ang mekanismo ng KeyStore ng device na ito.</string>
manager/src/main/res/values-fil/strings.xml:53:    <string name="adb_pairing_requires_multi_window_reason">Kailangan ng sistemang laging makita ang diyalogo ng pagpapares, kaya split-screen mode lang ang paraan para makita ang app na ito at ang diyalogo ng sistema nang sabay.</string>
manager/src/main/res/values-fil/strings.xml:54:    <string name="adb_pairing_requires_multi_window">Pumunta muna sa split-screen (multi-window) mode.</string>
manager/src/main/res/values-fil/strings.xml:55:    <string name="dialog_adb_pairing_message">Mangyaring simulan ang pagpapares, pumunta sa: \"Mga opsyon ng developer\" - \"Wireless na pag-debug\" - \"Pinapares ang device gamit ang code ng pagpapares\".
manager/src/main/res/values-fil/strings.xml-56-\n
manager/src/main/res/values-fil/strings.xml-57-\nMailalagay mo ang code ng pagpapares pagkatapos magsimula ang proseso ng pagpapares.</string>
manager/src/main/res/values-fil/strings.xml-58-    <string name="dialog_wireless_adb_not_enabled">Hindi nakabukas ang wireless na pag-debug.
manager/src/main/res/values-fil/strings.xml-59-\nTandaan, kailangang kumonekta sa kompyuter para mabuksan ang wireless na pag-debug sa Android 10 pababa.</string>
manager/src/main/res/values-fil/strings.xml-60-    <string name="cannot_connect_port">Hindi makakonekta sa serbisyo ng wireless na pag-debug.</string>
manager/src/main/res/values-fil/strings.xml-61-    <string name="paring_code_is_wrong">Mali ang code ng pagpapares.</string>
manager/src/main/res/values-fil/strings.xml:62:    <string name="dialog_adb_pairing_paring_code">Code ng pagpapares</string>
manager/src/main/res/values-fil/strings.xml:63:    <string name="dialog_adb_pairing_discovery">Hinahanap ang serbisyo ng pagpapares</string>
manager/src/main/res/values-fil/strings.xml:64:    <string name="dialog_adb_pairing_title">Makipagpares sa device</string>
manager/src/main/res/values-fil/strings.xml:65:    <string name="adb_pairing">Pagpapares</string>
manager/src/main/res/values-fil/strings.xml-66-    <string name="dialog_adb_invalid_port">Ang port ay isang integer mula 1 hanggang 65535.</string>
manager/src/main/res/values-fil/strings.xml-67-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-fil/strings.xml-68-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Mangyaring patayin at buksan ulit ang \"Wireless na pag-debug\" kung sige lang ito sa paghahanap.</string>
manager/src/main/res/values-fil/strings.xml-69-    <string name="dialog_adb_discovery_message">Buksan ang \"Wireless na pag-debug\" sa \"Mga opsyon ng developer\". Awtomatikong namamatay ang \"Wireless na pag-debug\" kapag may nagbago sa network.
--
manager/src/main/res/values-fil/strings.xml-85-    <string name="home_status_service_version">Bersyon %2$s, %1$s</string>
manager/src/main/res/values-fil/strings.xml-86-    <string name="home_status_service_not_running">Hindi tumatakbo ang %1$s</string>
manager/src/main/res/values-fil/strings.xml-87-    <string name="home_status_service_is_running">Tumatakbo ang %1$s</string>
manager/src/main/res/values-fil/strings.xml-88-    <string name="translation_contributors">\@Cyndaquissshhh (Hosted Weblate)</string>
manager/src/main/res/values-fil/strings.xml:89:    <string name="notification_adb_pairing_failed_title">Nagkaproblema sa pagpapares</string>
manager/src/main/res/values-fil/strings.xml:90:    <string name="notification_adb_pairing_succeed_text">Masisimulan mo na ngayon ang serbisyo ng Shizuku.</string>
manager/src/main/res/values-fil/strings.xml:91:    <string name="notification_adb_pairing_succeed_title">Matagumpay na nakapagpares</string>
manager/src/main/res/values-fil/strings.xml:92:    <string name="notification_adb_pairing_working_title">Kasalukuyang nagpapares</string>
manager/src/main/res/values-fil/strings.xml:93:    <string name="notification_adb_pairing_stop_searching">Ihinto ang paghahanap</string>
manager/src/main/res/values-fil/strings.xml:94:    <string name="notification_adb_pairing_service_found_title">Nakahanap ng serbisyo sa pagpapares</string>
manager/src/main/res/values-fil/strings.xml:95:    <string name="notification_adb_pairing_searching_for_service_title">Naghahanap ng serbisyo sa pagpapares</string>
manager/src/main/res/values-fil/strings.xml-96-    <string name="notification_service_start_no_root">Hindi nakakuha ng pahintulot sa root.</string>
manager/src/main/res/values-fil/strings.xml:97:    <string name="notification_adb_pairing_input_paring_code">Ilagay ang code ng pagpapares</string>
manager/src/main/res/values-fil/strings.xml:98:    <string name="notification_channel_adb_pairing">Pagpapares ng wireless na pag-debug</string>
manager/src/main/res/values-fil/strings.xml-99-    <string name="notification_working">Inaasikaso…</string>
manager/src/main/res/values-fil/strings.xml-100-    <string name="notification_service_start_failed">Nagkaproblema sa pagsisimula ng serbisyo ng Shizuku.</string>
manager/src/main/res/values-fil/strings.xml-101-    <string name="notification_service_starting">Nagsisimula ang serbisyo ng Shizuku…</string>
manager/src/main/res/values-fil/strings.xml-102-    <string name="notification_channel_service_status">Estado sa pagbubukas ng serbisyo</string>
--
manager/src/main/res/values-fil/strings.xml-121-    <string name="grant_dialog_button_allow_always">Laging payagan</string>
manager/src/main/res/values-fil/strings.xml-122-    <string name="permission_warning_template">Payagan ang <b>%1$s</b> na %2$s\?</string>
manager/src/main/res/values-fil/strings.xml-123-    <string name="permission_description">Payagan ang app na gamitin ang Shizuku.</string>
manager/src/main/res/values-fil/strings.xml-124-    <string name="permission_label">ma-access ang Shizuku</string>
manager/src/main/res/values-fil/strings.xml:125:    <string name="notification_adb_pairing_retry">Subukan ulit</string>
manager/src/main/res/values-fil/strings.xml-126-    <string name="starter">Panimula</string>
manager/src/main/res/values-fil/strings.xml-127-    <string name="start_with_root_failed">Hindi masimulan ang serbisyo sapagkat walang pahintulot sa root o hindi na-root ang device na ito.</string>
manager/src/main/res/values-fil/strings.xml-128-    <string name="dialog_cannot_open_browser_title">Hindi mabuksan ang browser</string>
manager/src/main/res/values-fil/strings.xml-129-    <string name="toast_copied_to_clipboard">Nakopya sa clipboard ang
--
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-45-            )
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-46-        } else {
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-47-            itemView.isEnabled = true
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-48-            title.text = context.resources.getQuantityString(
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt:49:                R.plurals.home_app_management_authorized_apps_count,
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-50-                data.second,
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-51-                data.second
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-52-            )
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt:53:            summary.text = context.getString(R.string.home_app_management_view_authorized_apps)
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-54-        }
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-55-    }
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-56-
manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt-57-    override fun onClick(v: View) {
--
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-1-package moe.shizuku.manager.home
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-2-
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-3-import android.os.Build
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt:4:import moe.shizuku.manager.adb.AdbPairingState
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-5-import moe.shizuku.manager.management.AppsViewModel
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-6-import moe.shizuku.manager.utils.EnvironmentUtils
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-7-import moe.shizuku.manager.utils.UserHandleCompat
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-8-import rikka.recyclerview.IdBasedRecyclerViewAdapter
--
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-68-            // Keep this card visible while running so its main button can stop Shizuku.
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-69-            if (running || wirelessAdbAvailable) {
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-70-                addItem(
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-71-                    StartWirelessAdbViewHolder.CREATOR,
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt:72:                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-73-                    ID_START_WADB
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-74-                )
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-75-            }
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt-76-
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-25-import rikka.core.ktx.unsafeLazy
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-26-import java.net.ConnectException
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-27-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-28-@TargetApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:29:class AdbPairingService : Service() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-30-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-31-    companion object {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-32-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:33:        const val notificationChannel = "adb_pairing"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-34-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:35:        private const val tag = "AdbPairingService"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-36-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-37-        private const val notificationId = 1
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-38-        private const val replyRequestId = 1
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-39-        private const val stopRequestId = 2
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-40-        private const val retryRequestId = 3
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-41-        private const val startAction = "start"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-42-        private const val stopAction = "stop"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-43-        private const val replyAction = "reply"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:44:        private const val remoteInputResultKey = "paring_code"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:45:        private const val portKey = "pairing_port"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-46-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-47-        fun startIntent(context: Context): Intent {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:48:            return Intent(context, AdbPairingService::class.java).setAction(startAction)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-49-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-50-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-51-        private fun stopIntent(context: Context): Intent {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:52:            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-53-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-54-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-55-        private fun replyIntent(context: Context, port: Int): Intent {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:56:            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-57-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-58-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-59-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-60-    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-61-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-62-    @Volatile
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:63:    private var pairingJob: Job? = null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-64-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-65-    @Volatile
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:66:    private var activeClient: AdbPairingClient? = null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-67-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:68:    private var adbMdns: AdbMdns? = null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-69-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-70-    private val observer = Observer<Int> { port ->
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:71:        Log.i(tag, "Pairing service port: $port")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-72-        if (port <= 0) return@Observer
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-73-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-74-        // Since the service could be killed before user finishing input,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-75-        // we need to put the port into Intent
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-85-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-86-        getSystemService(NotificationManager::class.java).createNotificationChannel(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-87-            NotificationChannel(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-88-                notificationChannel,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:89:                getString(R.string.notification_channel_adb_pairing),
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-90-                NotificationManager.IMPORTANCE_HIGH
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-91-            ).apply {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-92-                setSound(null, null)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-93-                setShowBadge(false)
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-100-            startAction -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-101-                onStart()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-102-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-103-            replyAction -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:104:                val code = RemoteInput.getResultsFromIntent(intent)?.getCharSequence(remoteInputResultKey) ?: ""
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-105-                val port = intent.getIntExtra(portKey, -1)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-106-                if (port != -1) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-107-                    onInput(code.toString(), port)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-108-                } else {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-148-        stopAfterForegroundServiceTimeout(startId, "foreground service type=$fgsType")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-149-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-150-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-151-    private fun stopAfterForegroundServiceTimeout(startId: Int, reason: String) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:152:        Log.w(tag, "Foreground service timeout reached ($reason); stopping pairing.")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-153-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-154-        try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-155-            stopSearch()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-156-        } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:157:            Log.w(tag, "Unable to stop mDNS discovery during timeout.", e)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-158-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-159-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-160-        activeClient?.close()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:161:        pairingJob?.cancel()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-162-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-163-        stopForeground(STOP_FOREGROUND_REMOVE)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-164-        stopSelf(startId)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-165-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-166-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-167-    private fun startSearch() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-168-        if (started) return
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-169-        started = true
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:170:        adbMdns = AdbMdns(this, AdbMdns.TLS_PAIRING, observer).apply { start() }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-171-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-172-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-173-    private fun stopSearch() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-174-        if (!started) return
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-175-        started = false
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:176:        adbMdns?.stop()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-177-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-178-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-179-    override fun onDestroy() {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-180-        activeClient?.close()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:181:        pairingJob?.cancel()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-182-        serviceScope.cancel()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-183-        stopSearch()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-184-        super.onDestroy()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-185-    }
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-189-        return searchingNotification
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-190-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-191-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-192-    private fun onInput(code: String, port: Int): Notification {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:193:        if (pairingJob?.isActive == true) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:194:            Log.w(tag, "Ignoring duplicate pairing request.")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-195-            return workingNotification
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-196-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-197-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:198:        pairingJob = serviceScope.launch {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:199:            var client: AdbPairingClient? = null
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-200-            try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-201-                val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-202-                currentCoroutineContext().ensureActive()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-203-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:204:                val pairingClient = AdbPairingClient("127.0.0.1", port, code, key)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:205:                client = pairingClient
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:206:                activeClient = pairingClient
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-207-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:208:                val success = pairingClient.use {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-209-                    currentCoroutineContext().ensureActive()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-210-                    it.start()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-211-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-212-
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-237-        val text: String?
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-238-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-239-        if (success) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-240-            Log.i(tag, "Pair succeed")
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:241:            AdbPairingState.setPaired(true)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-242-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:243:            title = getString(R.string.notification_adb_pairing_succeed_title)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:244:            text = getString(R.string.notification_adb_pairing_succeed_text)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-245-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-246-            stopSearch()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-247-        } else {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:248:            title = getString(R.string.notification_adb_pairing_failed_title)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-249-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-250-            text = when (exception) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-251-                is ConnectException -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-252-                    getString(R.string.cannot_connect_port)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-253-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:254:                is AdbInvalidPairingCodeException -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-255-                    getString(R.string.paring_code_is_wrong)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-256-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:257:                is AdbKeyException -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-258-                    getString(R.string.adb_error_key_store)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-259-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-260-                else -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-261-                    exception?.let { Log.getStackTraceString(it) }
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-298-        )
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-299-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-300-        Notification.Action.Builder(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-301-            null,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:302:            getString(R.string.notification_adb_pairing_stop_searching),
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-303-            pendingIntent
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-304-        )
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-305-            .build()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-306-    }
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-317-        )
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-318-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-319-        Notification.Action.Builder(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-320-            null,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:321:            getString(R.string.notification_adb_pairing_retry),
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-322-            pendingIntent
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-323-        )
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-324-            .build()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-325-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-326-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-327-    private val replyNotificationAction by unsafeLazy {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:328:        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:329:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-330-            build()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-331-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-332-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-333-        val pendingIntent = PendingIntent.getForegroundService(
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-341-        )
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-342-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-343-        Notification.Action.Builder(
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-344-            null,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:345:            getString(R.string.notification_adb_pairing_input_paring_code),
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-346-            pendingIntent
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-347-        )
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:348:            .addRemoteInput(remoteInput)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-349-            .build()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-350-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-351-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-352-    private fun replyNotificationAction(port: Int): Notification.Action {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-369-    private val searchingNotification by unsafeLazy {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-370-        Notification.Builder(this, notificationChannel)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-371-            .setColor(getColor(R.color.notification))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-372-            .setSmallIcon(R.drawable.ic_system_icon)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:373:            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-374-            .addAction(stopNotificationAction)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-375-            .build()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-376-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-377-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-378-    private fun createInputNotification(port: Int): Notification {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-379-        return Notification.Builder(this, notificationChannel)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-380-            .setColor(getColor(R.color.notification))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:381:            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-382-            .setSmallIcon(R.drawable.ic_system_icon)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-383-            .addAction(replyNotificationAction(port))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-384-            .build()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-385-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-386-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-387-    private val workingNotification by unsafeLazy {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-388-        Notification.Builder(this, notificationChannel)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-389-            .setColor(getColor(R.color.notification))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:390:            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-391-            .setSmallIcon(R.drawable.ic_system_icon)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-392-            .build()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-393-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-394-
--
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-15-import androidx.fragment.app.FragmentManager
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-16-import androidx.lifecycle.MutableLiveData
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-17-import com.google.android.material.dialog.MaterialAlertDialogBuilder
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-18-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt:19:import moe.shizuku.manager.adb.AdbMdns
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-20-import moe.shizuku.manager.databinding.AdbDialogBinding
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-21-import moe.shizuku.manager.starter.StarterActivity
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-22-import moe.shizuku.manager.utils.EnvironmentUtils
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-23-
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-24-@RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-25-class AdbDialogFragment : DialogFragment() {
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-26-
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-27-    private lateinit var binding: AdbDialogBinding
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt:28:    private lateinit var adbMdns: AdbMdns
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-29-    private val port = MutableLiveData<Int>()
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-30-
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-31-    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-32-        val context = requireContext()
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-33-        binding = AdbDialogBinding.inflate(layoutInflater)
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt:34:        adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) {
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-35-            port.postValue(it)
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-36-        }
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-37-
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-38-        val port = EnvironmentUtils.getAdbTcpPort()
--
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-54-    }
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-55-
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-56-    override fun onDismiss(dialog: DialogInterface) {
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-57-        super.onDismiss(dialog)
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt:58:        adbMdns.stop()
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-59-    }
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-60-
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-61-    private fun onDialogShow(dialog: AlertDialog) {
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt:62:        adbMdns.start()
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-63-        val context = dialog.context
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-64-        if (context.checkSelfPermission(WRITE_SECURE_SETTINGS) == PackageManager.PERMISSION_GRANTED) {
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-65-            val cr = context.contentResolver
manager/src/main/java/moe/shizuku/manager/home/AdbDialogFragment.kt-66-            Settings.Global.putInt(cr, "adb_wifi_enabled", 1)
--
manager/src/main/res/values-fa/strings.xml-26-    <string name="dialog_adb_discovery_message">لطفاً \"اشکال‌زدایی بی‌سیم\" را در \"گزینه‌های توسعه دهنده\" فعال کنید. وقتی شبکه تغییر می‌کند، \"اشکال‌زدایی بی‌سیم\" به‌طور خودکار غیرفعال می‌شود.\n\nتوجه داشته باشید، \"گزینه‌های توسعه دهنده\" یا \"اشکال‌زدایی USB\" را غیرفعال نکنید، در غیر این صورت Shizuku متوقف خواهد شد.</string>
manager/src/main/res/values-fa/strings.xml-27-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">لطفاً در صورتی که به جستجو ادامه داد \"اشکال‌زدایی بی‌سیم\" را غیرفعال و فعال کنید.</string>
manager/src/main/res/values-fa/strings.xml-28-    <string name="dialog_adb_port">درگاه</string>
manager/src/main/res/values-fa/strings.xml-29-    <string name="dialog_adb_invalid_port">درگاه یک عدد صحیح از ۱ تا ۶۵۵۳۵ است.</string>
manager/src/main/res/values-fa/strings.xml:30:    <string name="adb_pairing">مرتبط کردن</string>
manager/src/main/res/values-fa/strings.xml:31:    <string name="dialog_adb_pairing_title">مرتبط کردن با دستگاه</string>
manager/src/main/res/values-fa/strings.xml:32:    <string name="dialog_adb_pairing_discovery">جستجوی خدمات مرتبط کردن</string>
manager/src/main/res/values-fa/strings.xml:33:    <string name="dialog_adb_pairing_paring_code">رمز مرتبط کردن</string>
manager/src/main/res/values-fa/strings.xml-34-    <string name="paring_code_is_wrong">رمز مرتبط کردن اشتباه است.</string>
manager/src/main/res/values-fa/strings.xml-35-    <string name="cannot_connect_port">نمی توان به خدمات اشکال زدایی بی‌سیم متصل شد.</string>
manager/src/main/res/values-fa/strings.xml-36-    <string name="dialog_wireless_adb_not_enabled">اشکال‌زدایی بی‌سیم فعال نیست.\nتوجه داشته باشید، قبل از اندروید ۱۱، برای فعال کردن اشکال‌زدایی بی‌سیم، اتصال به رایانه ضروری است.</string>
manager/src/main/res/values-fa/strings.xml:37:    <string name="dialog_adb_pairing_message">لطفاً مرتبط کردن را با مراحل زیر شروع کنید: \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" - \"مرتبط کردن دستگاه با استفاده از رمز مرتبط سازی\".\n\nپس از شروع فرآیند جفت‌سازی، می‌توانید رمز جفت‌سازی را وارد کنید.</string>
manager/src/main/res/values-fa/strings.xml:38:    <string name="adb_pairing_requires_multi_window">لطفاً ابتدا وارد حالت تقسیم صفحه (چند پنجره) شوید.</string>
manager/src/main/res/values-fa/strings.xml:39:    <string name="adb_pairing_requires_multi_window_reason">دستگاه نیاز دارد گفتگوی جفت‌سازی همیشه قابل مشاهده باشد، استفاده از حالت تقسیم صفحه تنها راهی است که به این برنامه و گفتگوی دستگاه اجازه می‌دهد همزمان قابل مشاهده باشند.</string>
manager/src/main/res/values-fa/strings.xml-40-    <string name="adb_error_key_store">قادر به تولید کلید برای اشکال زدایی بی‌سیم نیست.\nاین ممکن است به این دلیل باشد که ساز و برگ KeyStore این دستگاه خراب است.</string>
manager/src/main/res/values-fa/strings.xml-41-    <string name="adb_pair_required">لطفاً ابتدا مرحله مرتبط کردن را طی کنید.</string>
manager/src/main/res/values-fa/strings.xml-42-    <string name="development_settings">گزینه های توسعه دهنده</string>
manager/src/main/res/values-fa/strings.xml-43-    <string name="notification_settings">گزینه های اعلان</string>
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
manager/src/main/res/values-fa/strings.xml-55-    <!-- Home - Root -->
manager/src/main/res/values-fa/strings.xml-56-    <string name="home_root_title"><![CDATA[راه‌اندازی (برای دستگاه‌هایی با دسترسی ریشه)]]></string>
manager/src/main/res/values-fa/strings.xml-57-    <string name="home_root_description"><![CDATA[علاوه بر این، Shizuku می تواند به طور خودکار هنگام راه‌اندازی دستگاه راه اندازی شود. اگر نه، لطفاً بررسی کنید که آیا سیستم شما یا ابزارهای شخص ثالث Shizuku را محدود کرده است.<br>می توانید به %s مراجعه کنید.]]></string>
manager/src/main/res/values-fa/strings.xml-58-    <string name="home_root_description_sui"><![CDATA[اگر از Magisk استفاده می‌کنید، می‌توانید %1$s را امتحان کنید. برای کاربران دارای امتیازات ریشه، در نهایت جایگزین Shizuku خواهد شد. توجه داشته باشید، برنامه‌های موجود برای استفاده از %2$s باید کمی تغییر کنند.]]></string>
manager/src/main/res/values-fa/strings.xml-59-    <string name="home_root_button_start">راه‌اندازی</string>
manager/src/main/res/values-fa/strings.xml-60-    <string name="home_root_button_restart">راه‌اندازی مجدد</string>
manager/src/main/res/values-fa/strings.xml-61-    <!-- Home - Application management -->
manager/src/main/res/values-fa/strings.xml-62-    <string name="home_app_management_title">مدیریت برنامه</string>
manager/src/main/res/values-fa/strings.xml:63:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-fa/strings.xml-64-        <item quantity="one"><![CDATA[%d برنامه مجاز]]></item>
manager/src/main/res/values-fa/strings.xml-65-        <item quantity="other"><![CDATA[%d برنامه مجاز]]></item>
manager/src/main/res/values-fa/strings.xml-66-    </plurals>
manager/src/main/res/values-fa/strings.xml:67:    <string name="home_app_management_view_authorized_apps"><![CDATA[برای مدیریت برنامه های مجاز ضربه بزنید]]></string>
manager/src/main/res/values-fa/strings.xml-68-    <string name="home_app_management_empty">برنامه‌هایی که Shizuku را درخواست کرده یا اعلام کرده‌اند در اینجا نشان داده می‌شوند.</string>
manager/src/main/res/values-fa/strings.xml-69-    <!-- Home - Learn more -->
manager/src/main/res/values-fa/strings.xml-70-    <string name="home_learn_more_title">یادگیری Shizuku</string>
manager/src/main/res/values-fa/strings.xml-71-    <string name="home_learn_more_description">یاد بگیرید که چگونه با Shizuku توسعه دهید</string>
--
manager/src/main/res/values-fa/strings.xml-114-    <string name="notification_service_starting">خدمات Shizuku شروع می شود…</string>
manager/src/main/res/values-fa/strings.xml-115-    <string name="notification_service_start_failed">راه‌اندازی خدمات Shizuku ناموفق بود.</string>
manager/src/main/res/values-fa/strings.xml-116-    <string name="notification_service_start_no_root">درخواست مجوز دسترسی ریشه (روت) انجام نشد.</string>
manager/src/main/res/values-fa/strings.xml-117-    <string name="notification_working">در حال کار کردن…</string>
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
manager/src/main/res/values-fa/strings.xml-128-    <!-- Permission related, appears in system permission UI -->
manager/src/main/res/values-fa/strings.xml-129-    <string name="permission_group_label" translatable="false">Shizuku</string>
manager/src/main/res/values-fa/strings.xml-130-    <string name="permission_group_description" translatable="false">@string/permission_label</string>
manager/src/main/res/values-fa/strings.xml-131-    <string name="permission_label">دسترسی Shizuku</string>
--
manager/src/main/res/values-zh-rCN/strings.xml-20-    <string name="dialog_legacy_not_support_message"><![CDATA[旧式 Shizuku 已于 2019 年 3 月被弃用。此外，旧式 Shizuku 无法在较新版本的 Android 系统上工作。<p>请要求 <b>%1$s</b> 的开发者进行更新。]]></string>
manager/src/main/res/values-zh-rCN/strings.xml-21-    <string name="dialog_requesting_legacy_title">%1$s 正在请求旧式 Shizuku</string>
manager/src/main/res/values-zh-rCN/strings.xml-22-    <string name="dialog_requesting_legacy_message"><![CDATA[<b>%1$s</b> 支持现代 Shizuku，但它正在请求旧式 Shizuku。这可能是因为 Shizuku 没有运行，请在 Shizuku 应用内检查。<p>旧式 Shizuku 已于 2019 年 3 月被弃用。]]></string>
manager/src/main/res/values-zh-rCN/strings.xml-23-    <string name="home_app_management_title">应用管理</string>
manager/src/main/res/values-zh-rCN/strings.xml:24:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-zh-rCN/strings.xml-25-        <item quantity="other"><![CDATA[已授权 %d 个应用]]></item>
manager/src/main/res/values-zh-rCN/strings.xml-26-    </plurals>
manager/src/main/res/values-zh-rCN/strings.xml:27:    <string name="home_app_management_view_authorized_apps">点按以管理授权的应用</string>
manager/src/main/res/values-zh-rCN/strings.xml-28-    <string name="toast_copied_to_clipboard">%s\n已被复制到剪贴板。</string>
manager/src/main/res/values-zh-rCN/strings.xml-29-    <string name="dialog_requesting_legacy_button_open_shizuku">打开 Shizuku</string>
manager/src/main/res/values-zh-rCN/strings.xml-30-    <string name="action_about">关于</string>
manager/src/main/res/values-zh-rCN/strings.xml-31-    <string name="about_view_source_code"><![CDATA[在 %s 查看源码]]></string>
--
manager/src/main/res/values-zh-rCN/strings.xml-53-    <string name="translation_contributors"/>
manager/src/main/res/values-zh-rCN/strings.xml-54-    <string name="settings_translation">参与翻译</string>
manager/src/main/res/values-zh-rCN/strings.xml-55-    <string name="settings_translation_summary">帮助我们将 %s 翻译至您的语言</string>
manager/src/main/res/values-zh-rCN/strings.xml-56-    <string name="dialog_adb_port">端口号</string>
manager/src/main/res/values-zh-rCN/strings.xml:57:    <string name="adb_pairing">配对</string>
manager/src/main/res/values-zh-rCN/strings.xml:58:    <string name="dialog_adb_pairing_title">与设备配对</string>
manager/src/main/res/values-zh-rCN/strings.xml:59:    <string name="dialog_adb_pairing_paring_code">配对码</string>
manager/src/main/res/values-zh-rCN/strings.xml-60-    <string name="starter">启动程序</string>
manager/src/main/res/values-zh-rCN/strings.xml-61-    <string name="dialog_adb_invalid_port">端口号是一个 1 至 65535 的整数。</string>
manager/src/main/res/values-zh-rCN/strings.xml-62-    <string name="home_wireless_adb_title"><![CDATA[通过无线调试启动]]></string>
manager/src/main/res/values-zh-rCN/strings.xml-63-    <string name="home_wireless_adb_description"><![CDATA[在 Android 11 或更高版本上，您可以直接从您的设备启用无线调试并启动 Shizuku，无需连接到计算机。<p>请先查看分步骤指南。]]></string>
manager/src/main/res/values-zh-rCN/strings.xml-64-    <string name="action_stop">停止 Shizuku</string>
manager/src/main/res/values-zh-rCN/strings.xml-65-    <string name="dialog_stop_message">Shizuku 服务将被停止。</string>
manager/src/main/res/values-zh-rCN/strings.xml-66-    <string name="paring_code_is_wrong">配对码错误。</string>
manager/src/main/res/values-zh-rCN/strings.xml-67-    <string name="cannot_connect_port">无法连接至无线调试服务。</string>
manager/src/main/res/values-zh-rCN/strings.xml:68:    <string name="adb_pairing_requires_multi_window">请先进入分屏（多窗口）模式。</string>
manager/src/main/res/values-zh-rCN/strings.xml-69-    <string name="adb_error_key_store">无法为无线调试生成密钥。\n这可能是因为此设备上的 KeyStore 机制已损坏。</string>
manager/src/main/res/values-zh-rCN/strings.xml-70-    <string name="adb_pair_required">请先进行配对步骤。</string>
manager/src/main/res/values-zh-rCN/strings.xml:71:    <string name="adb_pairing_requires_multi_window_reason">系统要求配对对话框始终可见，使用分屏模式是使此应用和系统对话框同时可见的唯一方法。</string>
manager/src/main/res/values-zh-rCN/strings.xml-72-    <string name="dialog_adb_discovery">正在搜索无线调试服务</string>
manager/src/main/res/values-zh-rCN/strings.xml-73-    <string name="dialog_adb_discovery_message">请在“开发者选项”中启用“无线调试”功能。当网络变化时“无线调试”会被自动禁用。
manager/src/main/res/values-zh-rCN/strings.xml-74-\n
manager/src/main/res/values-zh-rCN/strings.xml-75-\n注意：请不要禁用“开发者选项”或“USB 调试”，否则 Shizuku 会被停止。</string>
manager/src/main/res/values-zh-rCN/strings.xml-76-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">如果一直搜索，请尝试禁用并启用“无线调试”。</string>
manager/src/main/res/values-zh-rCN/strings.xml:77:    <string name="dialog_adb_pairing_discovery">正在搜索配对服务</string>
manager/src/main/res/values-zh-rCN/strings.xml-78-    <string name="dialog_wireless_adb_not_enabled">无线调试未启用。
manager/src/main/res/values-zh-rCN/strings.xml-79-\n请注意，在 Android 11 之前，要启用无线调试必须连接电脑。</string>
manager/src/main/res/values-zh-rCN/strings.xml:80:    <string name="dialog_adb_pairing_message">请跟随下面的步骤开始配对：“开发者选项” - “无线调试” - “使用配对码配对设备”。
manager/src/main/res/values-zh-rCN/strings.xml-81-\n
manager/src/main/res/values-zh-rCN/strings.xml-82-\n配对过程开始后，您将能够输入配对码。</string>
manager/src/main/res/values-zh-rCN/strings.xml-83-    <string name="development_settings">开发者选项</string>
manager/src/main/res/values-zh-rCN/strings.xml-84-    <string name="home_root_description_sui"><![CDATA[如果您正在使用 Magisk，可以尝试 %1$s。对于 root 用户，它将最终取代 Shizuku。注意，已有的应用需要一点点修改来使用 %2$s。]]></string>
--
manager/src/main/res/values-zh-rCN/strings.xml-99-    <string name="rish_description"><![CDATA[
manager/src/main/res/values-zh-rCN/strings.xml-100-通过 %1$s，您可以在任何终端应用中连接到由 Shizuku 运行的 shell 并与之交互。
manager/src/main/res/values-zh-rCN/strings.xml-101-<p>有关 %1$s 的具体使用方式，点按以阅读文档。
manager/src/main/res/values-zh-rCN/strings.xml-102-]]></string>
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
manager/src/main/res/values-zh-rCN/strings.xml-118-    <string name="notification_settings">通知设置</string>
manager/src/main/res/values-zh-rCN/strings.xml:119:    <string name="adb_pairing_tutorial_content_miui">MIUI 用户可能需要在系统设置中从“通知管理”-“通知显示设置”将通知样式切换为“原生样式”。</string>
manager/src/main/res/values-zh-rCN/strings.xml:120:    <string name="adb_pairing_tutorial_content_miui_2">否则，您可能会无法从通知输入配对码。</string>
manager/src/main/res/values-zh-rCN/strings.xml:121:    <string name="adb_pairing_tutorial_content_notification">一条来自 Shizuku 的通知将帮助您完成配对。</string>
manager/src/main/res/values-zh-rCN/strings.xml:122:    <string name="adb_pairing_tutorial_content_left_is_clickable">请注意，“无线调试”选项的左侧是可点击的，点按它将打开一个新的页面。仅打开右侧的开关是错误的。</string>
manager/src/main/res/values-zh-rCN/strings.xml-123-    <string name="home_wireless_adb_description_pre_11"><![CDATA[在 Android 11 之前，需要连接到计算机才能启用无线调试。]]></string>
manager/src/main/res/values-zh-rCN/strings.xml-124-    <string name="home_wireless_adb_view_guide_button">分步骤指南</string>
manager/src/main/res/values-zh-rCN/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要访问本地网络。它由网络权限控制。</string>
manager/src/main/res/values-zh-rCN/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系统（例如 MIUI）不允许应用在不可见时访问网络，即使应用已按标准使用前台服务。请在此类系统上为 Shizuku 禁用电池优化功能。</string>
manager/src/main/res/values-zh-rCN/strings.xml-127-    <string name="settings_use_system_color">使用系统主题颜色</string>
manager/src/main/res/values-zh-rCN/strings.xml-128-    <string name="home_app_management_empty">已请求或声明 Shizuku 的应用程序将显示在此处。</string>
manager/src/main/res/values-zh-rCN/strings.xml-129-    <string name="home_adb_is_limited_title">您需要进行额外的步骤</string>
manager/src/main/res/values-zh-rCN/strings.xml-130-    <string name="home_adb_is_limited_description">您的设备制造商限制了 adb 的权限，使用 Shizuku 的应用无法正常工作。\n\n通常，在“开发者选项”中调整一些选项即可解除此限制。请阅读帮助来了解具体的操作方式。\n\n您可能需要重新启动 Shizuku 以使操作生效。</string>
--
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-16-import moe.shizuku.manager.AppConstants
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-17-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-18-import moe.shizuku.manager.ShizukuSettings.LaunchMethod
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-19-import moe.shizuku.manager.adb.AdbClient
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt:20:import moe.shizuku.manager.adb.AdbMdns
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-21-import moe.shizuku.manager.starter.Starter
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-22-import moe.shizuku.manager.utils.UserHandleCompat
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-23-import rikka.shizuku.Shizuku
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-24-import java.util.concurrent.CountDownLatch
--
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-63-        Settings.Global.putLong(cr, "adb_allowed_connection_time", 0L)
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-64-        val pending = goAsync()
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-65-        CoroutineScope(Dispatchers.IO).launch {
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-66-            val latch = CountDownLatch(1)
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt:67:            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt:68:                if (port <= 0) return@AdbMdns
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-69-                try {
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-70-                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-71-                    val client = AdbClient("127.0.0.1", port, key)
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-72-                    client.connect()
--
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-76-                }
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-77-                latch.countDown()
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-78-            }
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-79-            if (Settings.Global.getInt(cr, "adb_wifi_enabled", 0) == 1) {
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt:80:                adbMdns.start()
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-81-                latch.await(3, TimeUnit.SECONDS)
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt:82:                adbMdns.stop()
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-83-            }
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-84-            pending.finish()
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-85-        }
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt-86-    }
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-17-import kotlinx.coroutines.Dispatchers
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-18-import kotlinx.coroutines.launch
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-19-import kotlinx.coroutines.withContext
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-20-import moe.shizuku.manager.R
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:21:import moe.shizuku.manager.adb.AdbPairingState
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-22-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-23-import moe.shizuku.manager.app.AppBarActivity
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-24-import moe.shizuku.manager.databinding.AboutDialogBinding
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-25-import moe.shizuku.manager.databinding.HomeActivityBinding
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-49-        invalidateOptionsMenu()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-50-    }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-51-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-52-    private val binderDeadListener = Shizuku.OnBinderDeadListener {
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:53:        // Pairing state is independent of the Shizuku Binder lifecycle.
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-54-        checkServerStatus()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-55-        invalidateOptionsMenu()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-56-    }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-57-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-58-    private val homeModel by viewModels { HomeViewModel() }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-59-    private val appsModel by appsViewModel()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-60-    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:61:    private val pairingPreferences by lazy { ShizukuSettings.getPreferences() }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:62:    private val pairingPreferenceListener =
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-63-        SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:64:            if (key == AdbPairingState.KEY_PAIRED) {
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-65-                adapter.updateData()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-66-            }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-67-        }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-68-
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-97-        }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-98-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-99-        val recyclerView = binding.list
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-100-        recyclerView.adapter = adapter
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:101:        pairingPreferences.registerOnSharedPreferenceChangeListener(pairingPreferenceListener)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-102-        recyclerView.fixEdgeEffect()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-103-        recyclerView.addItemSpacing(top = 4f, bottom = 4f, unit = TypedValue.COMPLEX_UNIT_DIP)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-104-        recyclerView.addEdgeSpacing(top = 4f, bottom = 4f, left = 16f, right = 16f, unit = TypedValue.COMPLEX_UNIT_DIP)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-105-
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-127-        networkStartCancellation?.cancel()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-128-        networkStartDialog?.dismiss()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-129-        networkStartCancellation = null
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-130-        networkStartDialog = null
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:131:        pairingPreferences.unregisterOnSharedPreferenceChangeListener(pairingPreferenceListener)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-132-        super.onDestroy()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-133-        Shizuku.removeBinderReceivedListener(binderReceivedListener)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-134-        Shizuku.removeBinderDeadListener(binderDeadListener)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-135-    }
--
manager/src/main/res/layout/home_start_root.xml-16-        <ImageView
manager/src/main/res/layout/home_start_root.xml-17-            android:id="@android:id/icon"
manager/src/main/res/layout/home_start_root.xml-18-            style="@style/CardIcon"
manager/src/main/res/layout/home_start_root.xml-19-            android:duplicateParentState="true"
manager/src/main/res/layout/home_start_root.xml:20:            android:importantForAccessibility="no"
manager/src/main/res/layout/home_start_root.xml-21-            android:src="@drawable/ic_root_24dp" />
manager/src/main/res/layout/home_start_root.xml-22-
manager/src/main/res/layout/home_start_root.xml-23-        <TextView
manager/src/main/res/layout/home_start_root.xml-24-            android:id="@android:id/title"
--
manager/src/main/res/layout/home_terminal.xml-9-    <ImageView
manager/src/main/res/layout/home_terminal.xml-10-        android:id="@android:id/icon"
manager/src/main/res/layout/home_terminal.xml-11-        style="@style/CardIcon"
manager/src/main/res/layout/home_terminal.xml-12-        android:duplicateParentState="true"
manager/src/main/res/layout/home_terminal.xml:13:        android:importantForAccessibility="no"
manager/src/main/res/layout/home_terminal.xml-14-        android:src="@drawable/ic_terminal_24" />
manager/src/main/res/layout/home_terminal.xml-15-
manager/src/main/res/layout/home_terminal.xml-16-    <LinearLayout
manager/src/main/res/layout/home_terminal.xml-17-        android:layout_width="match_parent"
--
manager/src/main/res/layout/home_start_adb.xml-14-        <ImageView
manager/src/main/res/layout/home_start_adb.xml-15-            android:id="@android:id/icon"
manager/src/main/res/layout/home_start_adb.xml-16-            style="@style/CardIcon"
manager/src/main/res/layout/home_start_adb.xml-17-            android:duplicateParentState="true"
manager/src/main/res/layout/home_start_adb.xml:18:            android:importantForAccessibility="no"
manager/src/main/res/layout/home_start_adb.xml-19-            android:src="@drawable/ic_adb_24dp" />
manager/src/main/res/layout/home_start_adb.xml-20-
manager/src/main/res/layout/home_start_adb.xml-21-        <TextView
manager/src/main/res/layout/home_start_adb.xml-22-            style="@style/CardTitle"
--
manager/src/main/res/layout/home_server_status.xml-10-    <ImageView
manager/src/main/res/layout/home_server_status.xml-11-        android:id="@android:id/icon"
manager/src/main/res/layout/home_server_status.xml-12-        style="@style/CardIcon"
manager/src/main/res/layout/home_server_status.xml-13-        android:duplicateParentState="true"
manager/src/main/res/layout/home_server_status.xml:14:        android:importantForAccessibility="no"
manager/src/main/res/layout/home_server_status.xml-15-        android:src="@drawable/ic_server_error_24dp" />
manager/src/main/res/layout/home_server_status.xml-16-
manager/src/main/res/layout/home_server_status.xml-17-    <LinearLayout
manager/src/main/res/layout/home_server_status.xml-18-        android:layout_width="match_parent"
--
manager/src/main/res/values-th/strings.xml-15-    <string name="grant_dialog_button_allow_always">อนุญาตเสมอ</string>
manager/src/main/res/values-th/strings.xml-16-    <string name="permission_warning_template">อนุญาต <b>%1$s</b> ให้ %2$s ไหม\?</string>
manager/src/main/res/values-th/strings.xml-17-    <string name="permission_description">อนุญาตให้แอปใช้งาน Shizuku</string>
manager/src/main/res/values-th/strings.xml-18-    <string name="permission_label">เข้าถึง Shizuku</string>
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
manager/src/main/res/values-th/strings.xml-29-    <string name="notification_working">กำลังทำงาน…</string>
manager/src/main/res/values-th/strings.xml-30-    <string name="notification_service_start_no_root">ล้มเหลวในการขอการอนุญาตรูท</string>
manager/src/main/res/values-th/strings.xml-31-    <string name="notification_service_start_failed">ล้มเหลวในการเริ่มบริการ Shizuku</string>
manager/src/main/res/values-th/strings.xml-32-    <string name="notification_service_starting">บริการ Shizuku กำลังเริ่มต้น…</string>
--
manager/src/main/res/values-th/strings.xml-63-    <string name="app_management_dialog_adb_is_limited_message">เป็นไปได้สูงที่ผู้ผลิตอุปกรณ์ของคุณจะจำกัดการอนุญาตของ adb &lt;p&gt;อาจมีวิธีแก้ไขสำหรับอุปกรณ์ของคุณใน&lt;b&gt;&lt;a href=\"%1$s\"&gt;เอกสารนี้&lt;/a&gt;&lt;/b&gt;</string>
manager/src/main/res/values-th/strings.xml-64-    <string name="app_management_dialog_adb_is_limited_title">การอนุญาตของ adb นั้นจำกัด</string>
manager/src/main/res/values-th/strings.xml-65-    <string name="home_learn_more_description">เรียนรู้การพัฒนาเพื่อใช้ร่วมกันกับ Shizuku</string>
manager/src/main/res/values-th/strings.xml-66-    <string name="home_learn_more_title">เรียนรู้ Shizuku</string>
manager/src/main/res/values-th/strings.xml:67:    <string name="home_app_management_view_authorized_apps">แตะเพื่อจัดการแอปที่ได้รับอนุญาต</string>
manager/src/main/res/values-th/strings.xml:68:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-th/strings.xml-69-        <item quantity="other">อนุญาตแล้ว %d แอปพลิเคชัน</item>
manager/src/main/res/values-th/strings.xml-70-    </plurals>
manager/src/main/res/values-th/strings.xml-71-    <string name="home_app_management_title">การจัดการแอปพลิเคชัน</string>
manager/src/main/res/values-th/strings.xml-72-    <string name="home_root_button_restart">เริ่มใหม่</string>
manager/src/main/res/values-th/strings.xml-73-    <string name="home_root_button_start">เริ่ม</string>
manager/src/main/res/values-th/strings.xml-74-    <string name="home_root_description_sui">หากคุณกำลังใช้ Magisk สามารถลองใช้ %1$s สำหรับผู้ใช้งานรูท จะเป็นตัวที่ใช้แทนที่ Shizuku แต่โปรดทราบว่า แอปพลิเคชันที่มีอยู่จำเป็นต้องเปลี่ยนเล็กน้อยให้ไปใช้ %2$s</string>
manager/src/main/res/values-th/strings.xml-75-    <string name="home_root_description">นอกจากนี้ Shizuku ยังสามารถเริ่มอัตโนมัติเมื่ออุปกรณ์ถูกเปิด หากไม่ โปรดตรวจสอบอุปกรณ์หรือเครื่องมือภายนอกที่จำกัดการเข้าถึงของ Shizuku&lt;br&gt;หรือดูตาม %s</string>
manager/src/main/res/values-th/strings.xml-76-    <string name="home_root_title">เริ่ม (สำหรับอุปกรณ์ที่รูทแล้ว)</string>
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
manager/src/main/res/values-th/strings.xml-88-    <string name="notification_settings">ตัวเลือกการแจ้งเตือน</string>
manager/src/main/res/values-th/strings.xml-89-    <string name="development_settings">ตัวเลือกสำหรับนักพัฒนาแอป</string>
manager/src/main/res/values-th/strings.xml-90-    <string name="adb_pair_required">โปรดทำขั้นตอนการจับคู่ก่อน</string>
manager/src/main/res/values-th/strings.xml-91-    <string name="adb_error_key_store">ไม่สามารถสร้างรหัสเพื่อเชื่อมต่อการแก้ไขข้อบกพร่องผ่าน Wi-Fi
manager/src/main/res/values-th/strings.xml-92-\nอาจเป็นเพราะกลไกการจัดเก็บรหัสของอุปกรณ์เสียหาย</string>
manager/src/main/res/values-th/strings.xml:93:    <string name="adb_pairing_requires_multi_window_reason">ระบบจำเป็นจะต้องให้มีหน้าต่างรหัสการจับคู่แสดงอยู่ตลอดเวลา ใช้โหมดแนกหน้าจอเป็นหนทางเดียวที่จะปล่อยแอปและหน้าต่างของระบบแสดงพร้อมกันในเวลาเดียวกัน</string>
manager/src/main/res/values-th/strings.xml:94:    <string name="adb_pairing_requires_multi_window">โปรดเข้าสู่โหมดแยกหน้าจอ (หลายหน้าต่าง) ก่อน</string>
manager/src/main/res/values-th/strings.xml-95-    <string name="paring_code_is_wrong">รหัสการจับคู่ไม่ถูกต้อง</string>
manager/src/main/res/values-th/strings.xml:96:    <string name="dialog_adb_pairing_paring_code">รหัสการจับคู่</string>
manager/src/main/res/values-th/strings.xml:97:    <string name="dialog_adb_pairing_message">โปรดเริ่มจับคู่ตามขั้นตอนนี้: \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" - \"จับคู่อุปกรณ์ด้วยรหัสการจับคู่\"
manager/src/main/res/values-th/strings.xml-98-\n
manager/src/main/res/values-th/strings.xml-99-\nหลังจากเริ่มกระบวนการจับคู่ จะสามารถป้อนรหัสการจับคู่</string>
manager/src/main/res/values-th/strings.xml-100-    <string name="home_wireless_adb_description_pre_11">หาก Android เป็นรุ่นที่เก่ากว่า 11 นั้นจำเป็นต้องเชื่อมต่อกับคอมพิวเตอร์เพื่อเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
manager/src/main/res/values-th/strings.xml-101-    <string name="dialog_wireless_adb_not_enabled">การแก้ไขข้อบกพร่องผ่าน Wi-Fi ไม่ถูกเปิดไว้
manager/src/main/res/values-th/strings.xml-102-\nหมายเหตุ หาก Android เป็นรุ่นที่เก่ากว่า 11 การจะเปิดการแก้ไขข้อบกพร่องผ่าน Wi-Fi จำเป็นต้องมีการเชื่อมต่อกับคอมพิวเตอร์</string>
manager/src/main/res/values-th/strings.xml-103-    <string name="cannot_connect_port">ไม่สามารถเชื่อมต่อกับบริการการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
manager/src/main/res/values-th/strings.xml:104:    <string name="dialog_adb_pairing_discovery">กำลังค้นหาบริการจับคู่</string>
manager/src/main/res/values-th/strings.xml:105:    <string name="dialog_adb_pairing_title">จับคู่กับอุปกรณ์</string>
manager/src/main/res/values-th/strings.xml:106:    <string name="adb_pairing">จับคู่</string>
manager/src/main/res/values-th/strings.xml-107-    <string name="dialog_adb_invalid_port">พอร์ตคือเลขจำนวนเต็ม ค่าตั้งแต่ 1 ถึง 65535</string>
manager/src/main/res/values-th/strings.xml-108-    <string name="dialog_adb_port">พอร์ต</string>
manager/src/main/res/values-th/strings.xml-109-    <string name="dialog_adb_discovery_message">โปรดเปิดใช้งาน \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" ใน \"ตัวเลือกสำหรับนักพัฒนาแอป\" \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" จะถูกปิดโดยอัตโนมัติเมื่อเปลี่ยนเครือข่าย
manager/src/main/res/values-th/strings.xml-110-\n
--
manager/src/main/res/layout/home_manage_apps_item.xml-7-    <ImageView
manager/src/main/res/layout/home_manage_apps_item.xml-8-        android:id="@android:id/icon"
manager/src/main/res/layout/home_manage_apps_item.xml-9-        style="@style/CardIcon"
manager/src/main/res/layout/home_manage_apps_item.xml-10-        android:duplicateParentState="true"
manager/src/main/res/layout/home_manage_apps_item.xml:11:        android:importantForAccessibility="no"
manager/src/main/res/layout/home_manage_apps_item.xml-12-        android:src="@drawable/ic_settings_outline_24dp" />
manager/src/main/res/layout/home_manage_apps_item.xml-13-
manager/src/main/res/layout/home_manage_apps_item.xml-14-    <LinearLayout
manager/src/main/res/layout/home_manage_apps_item.xml-15-        android:layout_width="match_parent"
--
manager/src/main/res/layout/home_manage_apps_item.xml-23-            style="@style/CardTitle"
manager/src/main/res/layout/home_manage_apps_item.xml-24-            android:layout_width="match_parent"
manager/src/main/res/layout/home_manage_apps_item.xml-25-            android:layout_height="wrap_content"
manager/src/main/res/layout/home_manage_apps_item.xml-26-            android:duplicateParentState="true"
manager/src/main/res/layout/home_manage_apps_item.xml:27:            android:text="@string/home_app_management_view_authorized_apps" />
manager/src/main/res/layout/home_manage_apps_item.xml-28-
manager/src/main/res/layout/home_manage_apps_item.xml-29-        <TextView
manager/src/main/res/layout/home_manage_apps_item.xml-30-            android:id="@android:id/text2"
manager/src/main/res/layout/home_manage_apps_item.xml-31-            style="@style/CardSummary"
manager/src/main/res/layout/home_manage_apps_item.xml-32-            android:layout_width="match_parent"
manager/src/main/res/layout/home_manage_apps_item.xml-33-            android:layout_height="wrap_content"
manager/src/main/res/layout/home_manage_apps_item.xml-34-            android:duplicateParentState="true"
manager/src/main/res/layout/home_manage_apps_item.xml:35:            android:text="@string/home_app_management_view_authorized_apps" />
manager/src/main/res/layout/home_manage_apps_item.xml-36-
manager/src/main/res/layout/home_manage_apps_item.xml-37-    </LinearLayout>
manager/src/main/res/layout/home_manage_apps_item.xml-38-
manager/src/main/res/layout/home_manage_apps_item.xml-39-</LinearLayout>
--
manager/src/main/res/values-ko/strings.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/values-ko/strings.xml-2-<resources>
manager/src/main/res/values-ko/strings.xml:3:    <string name="dialog_adb_pairing_message">\"개발자 옵션\" - \"무선 디버깅\" - \"페어링 코드로 기기 페어링\" 순으로 페어링을 시작해주세요.
manager/src/main/res/values-ko/strings.xml-4-\n
manager/src/main/res/values-ko/strings.xml-5-\n페어링이 시작되면, 페어링 코드를 입력할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:6:    <string name="adb_pairing_requires_multi_window_reason">시스템에서 페어링 대화 상자를 항상 표시하도록 해야합니다. 화면 분할을 사용하는 것이 앱과 시스템 대화 상자를 동시에 표시할 수 있는 유일한 방법입니다.</string>
manager/src/main/res/values-ko/strings.xml-7-    <string name="home_status_service_not_running">%1$s가 실행 중이 아닙니다</string>
manager/src/main/res/values-ko/strings.xml-8-    <string name="translation_contributors">&lt;a href=https://github.com/Kimjio&gt;Kimjio&lt;/a&gt;</string>
manager/src/main/res/values-ko/strings.xml-9-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* 몇 가지 다른 참고 사항이 있으므로, 도움말을 먼저 확인하세요.</string>
manager/src/main/res/values-ko/strings.xml-10-    <string name="home_adb_button_view_help">도움말 읽기</string>
--
manager/src/main/res/values-ko/strings.xml-12-    <string name="home_adb_dialog_view_command_copy_button">복사</string>
manager/src/main/res/values-ko/strings.xml-13-    <string name="home_adb_dialog_view_command_button_send">보내기</string>
manager/src/main/res/values-ko/strings.xml-14-    <string name="home_wireless_adb_title">무선 디버깅으로 시작</string>
manager/src/main/res/values-ko/strings.xml-15-    <string name="dialog_adb_discovery">무선 디버깅 서비스 검색 중</string>
manager/src/main/res/values-ko/strings.xml:16:    <string name="adb_pairing_requires_multi_window">먼저 화면 분할 (멀티 윈도우) 모드로 진입하세요.</string>
manager/src/main/res/values-ko/strings.xml-17-    <string name="adb_error_key_store">무선 디버깅을 위한 키를 생성할 수 없습니다.
manager/src/main/res/values-ko/strings.xml-18-\n기기의 KeyStore 메커니즘 손상이 원인일 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml-19-    <string name="dialog_adb_port">포트 번호</string>
manager/src/main/res/values-ko/strings.xml-20-    <string name="dialog_adb_invalid_port">포트 번호는 1에서 65535 사이의 정수입니다.</string>
manager/src/main/res/values-ko/strings.xml:21:    <string name="adb_pairing">페어링</string>
manager/src/main/res/values-ko/strings.xml:22:    <string name="dialog_adb_pairing_title">기기와 페어링</string>
manager/src/main/res/values-ko/strings.xml:23:    <string name="dialog_adb_pairing_paring_code">페어링 코드</string>
manager/src/main/res/values-ko/strings.xml-24-    <string name="paring_code_is_wrong">페어링 코드가 올바르지 않습니다.</string>
manager/src/main/res/values-ko/strings.xml-25-    <string name="cannot_connect_port">무선 디버깅 서비스에 연결할 수 없습니다.</string>
manager/src/main/res/values-ko/strings.xml:26:    <string name="dialog_adb_pairing_discovery">페어링 서비스 검색 중</string>
manager/src/main/res/values-ko/strings.xml-27-    <string name="adb_pair_required">페어링 단계를 먼저 진행하세요.</string>
manager/src/main/res/values-ko/strings.xml-28-    <string name="development_settings">개발자 옵션</string>
manager/src/main/res/values-ko/strings.xml-29-    <string name="home_root_title">시작 (루팅된 기기용)</string>
manager/src/main/res/values-ko/strings.xml-30-    <string name="home_root_description">Shizuku는 부팅 시 자동으로 시작됩니다. 그렇지 않을 경우, 시스템 또는 제 3자 도구에서 Shizuku를 제한하고 있는지 확인하세요.&lt;br&gt;%s를 참조할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml-31-    <string name="home_root_button_start">시작</string>
manager/src/main/res/values-ko/strings.xml-32-    <string name="home_root_button_restart">재시작</string>
manager/src/main/res/values-ko/strings.xml-33-    <string name="home_app_management_title">어플리케이션 관리</string>
manager/src/main/res/values-ko/strings.xml:34:    <string name="home_app_management_view_authorized_apps">탭하여 인증된 앱 관리</string>
manager/src/main/res/values-ko/strings.xml:35:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-ko/strings.xml-36-        <item quantity="other">%d개 앱 인증됨</item>
manager/src/main/res/values-ko/strings.xml-37-    </plurals>
manager/src/main/res/values-ko/strings.xml-38-    <string name="home_learn_more_title">Shizuku 알아보기</string>
manager/src/main/res/values-ko/strings.xml-39-    <string name="settings_title">설정</string>
--
manager/src/main/res/values-ko/strings.xml-84-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt;가 최신 Shizuku를 지원하지만, 구형 Shizuku를 요청하고 있습니다. Shizuku가 실행 중이지 않아서 발생할 수 있으니 Shizuku 앱에서 확인하세요.&lt;p&gt;구형 Shizuku는 2019년 3월 부터 지원이 중단되었습니다.</string>
manager/src/main/res/values-ko/strings.xml-85-    <string name="grant_dialog_button_allow_always">항상 허용</string>
manager/src/main/res/values-ko/strings.xml-86-    <string name="grant_dialog_button_deny">거부</string>
manager/src/main/res/values-ko/strings.xml-87-    <string name="permission_warning_template"><b>%1$s</b>을(를) %2$s에 허용하시겠습니까\?</string>
manager/src/main/res/values-ko/strings.xml:88:    <string name="adb_pairing_tutorial_content_notification">Shizuku의 알림이 페어링을 완료하는 데 도움이 될 수도 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:89:    <string name="adb_pairing_tutorial_content_enter_pairing_code">알림에 코드를 입력하면 페어링이 완료됩니다.</string>
manager/src/main/res/values-ko/strings.xml:90:    <string name="adb_pairing_tutorial_content_miui">MIUI 사용자는 시스템 설정의 \"알림\" - \"알림 창\"에서 알림 스타일을 \"Android\"로 전환해야 합니다.</string>
manager/src/main/res/values-ko/strings.xml:91:    <string name="adb_pairing_tutorial_content_miui_2">그렇지 않으면 알림에서 페어링 코드를 입력하지 못할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml-92-    <string name="terminal_tutorial_1_description">선택한 폴더에 같은 이름의 파일이 있으면 삭제됩니다.
manager/src/main/res/values-ko/strings.xml-93-\n
manager/src/main/res/values-ko/strings.xml-94-\n내보내기 기능은 SAF(Storage Access Framework)를 사용합니다. MIUI가 SAF의 기능을 중단시키는 것으로 보고되었습니다. MIUI를 사용하는 경우 Shizuku의 apk에서 파일을 추출하거나 GitHub에서 다운로드해야 할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml-95-    <string name="terminal_export_files">파일 내보내기</string>
manager/src/main/res/values-ko/strings.xml:96:    <string name="notification_adb_pairing_searching_for_service_title">페어링 서비스 검색중</string>
manager/src/main/res/values-ko/strings.xml:97:    <string name="notification_adb_pairing_failed_title">페어링 실패</string>
manager/src/main/res/values-ko/strings.xml-98-    <string name="permission_description">앱이 Shizuku를 사용하도록 허용합니다.</string>
manager/src/main/res/values-ko/strings.xml-99-    <string name="terminal_tutorial_2_description">예를 들어, %1$s에서 Shizuku를 사용하려면 %2$s를 %3$s로 바꿔야 합니다(%4$s는 %1$s의 패키지 이름입니다).</string>
manager/src/main/res/values-ko/strings.xml-100-    <string name="rish_description">%1$s를 사용하면 모든 터미널 앱에서 Shizuku가 실행하는 셸에 연결하고 상호 작용할 수 있습니다. &lt;p&gt;자세한 사용법 %1$s에 대해 문서를 보려면 탭하세요.</string>
manager/src/main/res/values-ko/strings.xml-101-    <string name="terminal_tutorial_2">그런 다음 텍스트 편집기를 사용하여 %1$s을 열고 편집하십시오.</string>
manager/src/main/res/values-ko/strings.xml-102-    <string name="terminal_tutorial_3">마지막으로 터미널 앱이 액세스할 수 있는 위치로 파일을 이동하면 %1$s를 사용하여 Shizuku를 통해 명령을 실행할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml-103-    <string name="terminal_tutorial_3_description">몇 가지 팁: %1$s에 실행 권한을 부여하고 %2$s에 추가하면 %1$s를 직접 사용할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:104:    <string name="notification_channel_adb_pairing">무선 디버깅 페어링</string>
manager/src/main/res/values-ko/strings.xml:105:    <string name="notification_adb_pairing_input_paring_code">페어링 코드 입력</string>
manager/src/main/res/values-ko/strings.xml:106:    <string name="adb_pairing_tutorial_title">기기와 Shizuku 페어링</string>
manager/src/main/res/values-ko/strings.xml:107:    <string name="notification_adb_pairing_working_title">페어링 진행 중</string>
manager/src/main/res/values-ko/strings.xml:108:    <string name="notification_adb_pairing_succeed_title">페어링 성공</string>
manager/src/main/res/values-ko/strings.xml:109:    <string name="notification_adb_pairing_succeed_text">지금 Shizuku 서비스를 시작할 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:110:    <string name="adb_pairing_tutorial_content_steps">\"개발자 옵션\" - \"무선 디버깅\"을 선택합니다. \"페어링 코드로 장치 페어링\"을 탭하면 6자리 코드가 표시됩니다.</string>
manager/src/main/res/values-ko/strings.xml-111-    <string name="home_wireless_adb_description">Android 11 또는 그 이상 버전에서는 컴퓨터에 연결하지 않아도 무선 디버깅을 활성화하하여 기기에서 직접 Shizuku를 시작할 수 있습니다.&lt;p&gt;단계별 가이드를 먼저 확인하세요.</string>
manager/src/main/res/values-ko/strings.xml-112-    <string name="home_wireless_adb_description_pre_11">Android 11 이전에서는 무선 디버깅을 활성화하기 위해 컴퓨터에 연결해야 합니다.</string>
manager/src/main/res/values-ko/strings.xml-113-    <string name="home_wireless_adb_view_guide_button">단계별 가이드</string>
manager/src/main/res/values-ko/strings.xml:114:    <string name="adb_pairing_tutorial_content_finish">Shizuku로 돌아가서 Shizuku를 시작하세요.</string>
manager/src/main/res/values-ko/strings.xml:115:    <string name="notification_adb_pairing_service_found_title">페어링 서비스를 찾았습니다</string>
manager/src/main/res/values-ko/strings.xml:116:    <string name="notification_adb_pairing_stop_searching">검색 중지</string>
manager/src/main/res/values-ko/strings.xml:117:    <string name="notification_adb_pairing_retry">재시도</string>
manager/src/main/res/values-ko/strings.xml-118-    <string name="notification_settings">알림 옵션</string>
manager/src/main/res/values-ko/strings.xml:119:    <string name="adb_pairing_tutorial_content_notification_blocked">페어링 프로세스에서는 Shizuku의 알림과 상호 작용해야 합니다. Shizuku가 알림을 게시하도록 허용하십시오.</string>
manager/src/main/res/values-ko/strings.xml-120-    <string name="home_root_description_sui">Magisk를 사용하는 경우 %1$s 을 사용해 볼 수 있습니다. 루팅 사용자의 경우 결국 Shizuku를 대체하게 됩니다. %2$s를 사용하려면 기존 어플리케이션을 약간 변경해야 합니다.</string>
manager/src/main/res/values-ko/strings.xml-121-    <string name="home_terminal_title">터미널에서 Shizuku 사용</string>
manager/src/main/res/values-ko/strings.xml-122-    <string name="home_terminal_description">좋아하는 터미널 앱에서 Shizuku를 통해 명령 실행</string>
manager/src/main/res/values-ko/strings.xml-123-    <string name="terminal_tutorial_1">먼저 원하는 곳으로 파일을 내보냅니다. %1$s 및 %2$s의 두 파일을 찾을 수 있습니다.</string>
manager/src/main/res/values-ko/strings.xml:124:    <string name="adb_pairing_tutorial_content_left_is_clickable">\"무선 디버깅\" 옵션의 왼쪽 부분을 클릭할 수 있으며, 탭하면 새 페이지가 열립니다. 오른쪽의 스위치를 켜는 것만으로는 올바르지 않습니다.</string>
manager/src/main/res/values-ko/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku는 로컬 네트워크에 액세스해야 합니다. 네트워크 권한에 의해 제어됩니다.</string>
manager/src/main/res/values-ko/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">일부 시스템(예: MIUI)은 앱이 포그라운드 서비스를 표준으로 사용하더라도 앱이 보이지 않을 때 네트워크에 액세스하는 것을 허용하지 않습니다. 이러한 시스템에서 Shizuku의 배터리 최적화 기능을 비활성화하세요.</string>
manager/src/main/res/values-ko/strings.xml-127-    <string name="home_adb_is_limited_description">디바이스 제조업체에서 ADB 권한을 제한하여 Shizuku를 사용하는 앱이 제대로 작동하지 않습니다.
manager/src/main/res/values-ko/strings.xml-128-\n
manager/src/main/res/values-ko/strings.xml-129-\n일반적으로 \'개발자 옵션\'에서 일부 옵션을 조정하여 이 제한을 해제할 수 있습니다. 자세한 방법은 도움말을 참조하세요.
manager/src/main/res/values-ko/strings.xml-130-\n
--
manager/src/main/res/layout/about_dialog.xml-9-    <ImageView
manager/src/main/res/layout/about_dialog.xml-10-        android:id="@android:id/icon"
manager/src/main/res/layout/about_dialog.xml-11-        android:layout_width="40dp"
manager/src/main/res/layout/about_dialog.xml-12-        android:layout_height="40dp"
manager/src/main/res/layout/about_dialog.xml:13:        android:importantForAccessibility="no"
manager/src/main/res/layout/about_dialog.xml-14-        tools:src="@drawable/ic_launcher" />
manager/src/main/res/layout/about_dialog.xml-15-
manager/src/main/res/layout/about_dialog.xml-16-    <LinearLayout
manager/src/main/res/layout/about_dialog.xml-17-        android:layout_width="wrap_content"
--
manager/src/main/res/values-ar/strings.xml-13-    <string name="dialog_adb_discovery_message">يرجى تمكين \"التصحيح اللاسلكي\" في \"خيارات المطور\". \"تصحيح لاسلكي\" يتم تعطيلها عندما تتغير الشبكة تلقائيا.
manager/src/main/res/values-ar/strings.xml-14-\n
manager/src/main/res/values-ar/strings.xml-15-\n ملاحظة، لا تعطل \"خيارات المطور\" أو \"تصحيح USB\"، أو سيتم إيقاف شيزوكو</string>
manager/src/main/res/values-ar/strings.xml-16-    <string name="dialog_adb_port">المنفذ</string>
manager/src/main/res/values-ar/strings.xml:17:    <string name="adb_pairing">الاقتران</string>
manager/src/main/res/values-ar/strings.xml-18-    <string name="home_adb_dialog_view_command_message">font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* هناك بعض الاعتبارات الأخرى، يرجى تأكيد أنك قرأت التعليمات أولا.</string>
manager/src/main/res/values-ar/strings.xml-19-    <string name="home_wireless_adb_title">البدء باستخدام التصحيح اللاسلكي</string>
manager/src/main/res/values-ar/strings.xml-20-    <string name="home_wireless_adb_description">على أندرويد 11 وما فوق ، يمكنك تفعيل التصحيح اللاسلكي وبدء Shizuku مباشرة من جهازك ، دون الاحتياج إتصال بالكمبيوتر.&lt;p&gt;يرجى الإطلاع أولاً على التعليمات المفصلة خطوة بخطوة.</string>
manager/src/main/res/values-ar/strings.xml-21-    <string name="dialog_adb_discovery">البحث عن خدمة التصحيح اللاسلكي</string>
manager/src/main/res/values-ar/strings.xml-22-    <string name="dialog_adb_invalid_port">المنفذ هو عدد صحيح يتراوح من 1 إلى 65535.</string>
manager/src/main/res/values-ar/strings.xml-23-    <string name="home_wireless_adb_view_guide_button">‌دليل خطوة بخطوة</string>
manager/src/main/res/values-ar/strings.xml:24:    <string name="dialog_adb_pairing_title">إقران مع الجهاز</string>
manager/src/main/res/values-ar/strings.xml-25-    <string name="home_wireless_adb_description_pre_11">على الأجهزة الأقدم من إصدار الأندرويد 11 ، يلزم الاتصال بجهاز كمبيوتر لتمكين المعالجة/التصحيح اللاسلكي.</string>
manager/src/main/res/values-ar/strings.xml:26:    <string name="dialog_adb_pairing_discovery">جاري البحث على جهاز للإتصال</string>
manager/src/main/res/values-ar/strings.xml-27-    <string name="translation_contributors">‮المشاركين في الترجمة</string>
manager/src/main/res/values-ar/strings.xml-28-    <string name="settings_startup">بدء</string>
manager/src/main/res/values-ar/strings.xml-29-    <string name="settings_black_night_theme_summary">استخدم سمة السواد النقيّ إذ الوضع الليلي الذي بالجهاز مفعل</string>
manager/src/main/res/values-ar/strings.xml-30-    <string name="settings_black_night_theme">وضع السواد النقيّ</string>
--
manager/src/main/res/values-ar/strings.xml-54-    <string name="home_adb_is_limited_title">أنت بحاجة إلى اتخاذ خطوة إضافية</string>
manager/src/main/res/values-ar/strings.xml-55-    <string name="home_learn_more_description">تعلم كيف تطور مع Shizuku</string>
manager/src/main/res/values-ar/strings.xml-56-    <string name="home_learn_more_title">معلومات عن Shizuku</string>
manager/src/main/res/values-ar/strings.xml-57-    <string name="home_app_management_empty">ستظهر هنا التطبيقات التي تتطلب Shizuku.</string>
manager/src/main/res/values-ar/strings.xml:58:    <string name="home_app_management_view_authorized_apps">انقر لإدارة التطبيقات المصرح بها</string>
manager/src/main/res/values-ar/strings.xml:59:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-ar/strings.xml-60-        <item quantity="zero">تطبيق %d معتمد</item>
manager/src/main/res/values-ar/strings.xml-61-        <item quantity="one">تطبيقات %d معتمدة</item>
manager/src/main/res/values-ar/strings.xml-62-        <item quantity="two">تطبيقات %d معتمدة</item>
manager/src/main/res/values-ar/strings.xml-63-        <item quantity="few">تطبيقات %d معتمدة</item>
--
manager/src/main/res/values-ar/strings.xml-70-    <string name="home_root_description_sui">إذا كنت تستخدم Magisk ، فيمكنك تجربة %1$s. بالنسبة لمستخدمي الجذر (الروت) ، سيحل في مكان Shizuku. ملاحظة ، تحتاج التطبيقات الحالية إلى التغيير بسيط لاستخدام %2$s.</string>
manager/src/main/res/values-ar/strings.xml-71-    <string name="home_root_description">بالإضافة إلى ذلك ، يمكن بدء تشغيل Shizuku تلقائياً عند حالة التشغيل بعد القفل. إذا لم يكن الأمر كذلك ، فيرجى التحقق مما إذا كان نظامك أو أدوات الجهات الخارجية (تطبيقات خارجية) قد حد أو عطل Shizuku.
manager/src/main/res/values-ar/strings.xml-72-\n&lt;br&gt; يمكنك الرجوع إلى %s.</string>
manager/src/main/res/values-ar/strings.xml-73-    <string name="home_root_title">ابدأ (للأجهزة المجذرة)</string>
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
manager/src/main/res/values-ar/strings.xml-85-    <string name="notification_settings">إعداد الإشعارات</string>
manager/src/main/res/values-ar/strings.xml-86-    <string name="development_settings">خيارات للمطور</string>
manager/src/main/res/values-ar/strings.xml-87-    <string name="adb_pair_required">يرجى المرور بخطوة الاقتران أولاً.</string>
manager/src/main/res/values-ar/strings.xml-88-    <string name="adb_error_key_store">تعذر إنشاء مفتاح لتصحيح الأخطاء اللاسلكية.
manager/src/main/res/values-ar/strings.xml-89-\nقد يكون هذا بسبب تعطل آلية KeyStore لهذا الجهاز.</string>
manager/src/main/res/values-ar/strings.xml:90:    <string name="adb_pairing_requires_multi_window_reason">يتطلب النظام أن يكون مربع حوار الاقتران مرئيًا دائمًا ، واستخدام وضع تقسيم الشاشة هو الطريقة الوحيدة للسماح لهذا التطبيق ومربع حوار النظام بالظهور في نفس الوقت.</string>
manager/src/main/res/values-ar/strings.xml:91:    <string name="adb_pairing_requires_multi_window">الرجاء إدخال وضع تقسيم الشاشة (متعدد النوافذ) أولاً.</string>
manager/src/main/res/values-ar/strings.xml:92:    <string name="dialog_adb_pairing_message">يرجى بدء الاقتران بالخطوات التالية: \"خيارات المطور\" - \"التصحيح اللاسلكي\" - \"إقران الجهاز باستخدام رمز الاقتران\".
manager/src/main/res/values-ar/strings.xml-93-\n
manager/src/main/res/values-ar/strings.xml-94-\nبعد بدء عملية الاقتران ، ستتمكن من إدخال رمز الاقتران.</string>
manager/src/main/res/values-ar/strings.xml-95-    <string name="dialog_wireless_adb_not_enabled">التصحيح اللاسلكي غير ممكّن.
manager/src/main/res/values-ar/strings.xml-96-\nملاحظة ، قبل Android 11 ، لتمكين التصحيح اللاسلكي ، يجب أن يكون الاتصال بالكمبيوتر أمرًا ضروريًا.</string>
manager/src/main/res/values-ar/strings.xml-97-    <string name="cannot_connect_port">لا يمكن الاتصال بخدمة تصحيح الأخطاء اللاسلكية.</string>
manager/src/main/res/values-ar/strings.xml-98-    <string name="paring_code_is_wrong">رمز الاقتران خاطئ.</string>
manager/src/main/res/values-ar/strings.xml:99:    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
manager/src/main/res/values-ar/strings.xml-100-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">يرجى محاولة تعطيل \"التصحيح اللاسلكي\" وتمكينه إذا استمر في البحث.</string>
manager/src/main/res/values-ar/strings.xml-101-    <string name="dialog_stop_message">سيتم إيقاف خدمة Shizuku.</string>
manager/src/main/res/values-ar/strings.xml-102-    <string name="action_stop">إيقاف Shizuku</string>
manager/src/main/res/values-ar/strings.xml-103-    <string name="notification_service_starting">بدأت خدمة Shizuku…</string>
manager/src/main/res/values-ar/strings.xml:104:    <string name="notification_adb_pairing_service_found_title">تم العثور على خدمة الاقتران</string>
manager/src/main/res/values-ar/strings.xml-105-    <string name="permission_label">الوصول إلى Shizuku</string>
manager/src/main/res/values-ar/strings.xml-106-    <string name="permission_description">اسمح للتطبيق باستخدام Shizuku.</string>
manager/src/main/res/values-ar/strings.xml-107-    <string name="permission_warning_template">هل تريد السماح لـ <b>%1$s</b> بـ %2$s؟</string>
manager/src/main/res/values-ar/strings.xml-108-    <string name="dialog_requesting_legacy_button_open_shizuku">افتح Shizuku</string>
manager/src/main/res/values-ar/strings.xml-109-    <string name="settings_start_on_boot">ابدأ عند التشغيل من حالة القفل (تحتاج جذر/روت)</string>
manager/src/main/res/values-ar/strings.xml-110-    <string name="action_about">حول</string>
manager/src/main/res/values-ar/strings.xml:111:    <string name="notification_adb_pairing_succeed_title">تم الاقتران بنجاح</string>
manager/src/main/res/values-ar/strings.xml-112-    <string name="dialog_requesting_legacy_message">يحتوي &lt;b&gt; %1$s &lt;/b&gt; على دعم Shizuku الحديث ، لكنه يتطلب شيزوكو القديم. قد يكون هذا بسبب عدم تشغيل Shizuku ، يرجى التحقق في تطبيق Shizuku. &lt;p&gt; تم إيقاف Legacy Shizuku منذ آذار (مارس) 2019.</string>
manager/src/main/res/values-ar/strings.xml-113-    <string name="settings_translation_summary">ساعدنا في ترجمة %s إلى لغتك</string>
manager/src/main/res/values-ar/strings.xml-114-    <string name="settings_start_on_boot_summary">بالنسبة للأجهزة المجذرة (تستخدم الروت) ، يمكن لـShizuku البدء تلقائيًا عند التشغيل من حالة القفل</string>
manager/src/main/res/values-ar/strings.xml-115-    <string name="settings_use_system_color">استخدم لون سمة النظام</string>
manager/src/main/res/values-ar/strings.xml-116-    <string name="notification_service_start_no_root">فشل في طلب إذن الجذر (الروت).</string>
manager/src/main/res/values-ar/strings.xml:117:    <string name="notification_adb_pairing_searching_for_service_title">البحث عن خدمة الاقتران</string>
manager/src/main/res/values-ar/strings.xml:118:    <string name="notification_adb_pairing_succeed_text">يمكنك بدء خدمة Shizuku الآن.</string>
manager/src/main/res/values-ar/strings.xml-119-    <string name="toast_copied_to_clipboard_with_text">تم نسخ <b>%s</b> إلى الحافظة.</string>
manager/src/main/res/values-ar/strings.xml-120-    <string name="notification_channel_service_status">بدء حالة الخدمة</string>
manager/src/main/res/values-ar/strings.xml-121-    <string name="notification_service_start_failed">فشل بدء تشغيل خدمة Shizuku.</string>
manager/src/main/res/values-ar/strings.xml-122-    <string name="notification_working">يعمل…</string>
--
manager/src/main/res/values-ar/strings.xml-125-    <string name="dialog_legacy_not_support_message">تم إهمال Legacy Shizuku منذ آذار (مارس) 2019. أيضًا ، لا يعمل Shizuku القديم على أنظمة Android الأحدث. &lt;p&gt; يُرجى مطالبة مطور &lt;b&gt; %1$s &lt;/b&gt; بالتحديث.</string>
manager/src/main/res/values-ar/strings.xml-126-    <string name="settings_translation_contributors">المساهمون في الترجمة</string>
manager/src/main/res/values-ar/strings.xml-127-    <string name="settings_translation">شارك في الترجمة</string>
manager/src/main/res/values-ar/strings.xml-128-    <string name="about_view_source_code">عرض التعليمات البرمجية المصدر في %s</string>
manager/src/main/res/values-ar/strings.xml:129:    <string name="notification_channel_adb_pairing">اقتران التصحيح/العلاج اللاسلكي</string>
manager/src/main/res/values-ar/strings.xml:130:    <string name="notification_adb_pairing_input_paring_code">أدخل رمز الاقتران</string>
manager/src/main/res/values-ar/strings.xml:131:    <string name="notification_adb_pairing_stop_searching">توقف عن البحث</string>
manager/src/main/res/values-ar/strings.xml:132:    <string name="notification_adb_pairing_working_title">الاقتران قيد التقدم</string>
manager/src/main/res/values-ar/strings.xml:133:    <string name="notification_adb_pairing_failed_title">فشل الاقتران</string>
manager/src/main/res/values-ar/strings.xml:134:    <string name="notification_adb_pairing_retry">أعد المحاولة</string>
manager/src/main/res/values-ar/strings.xml-135-    <string name="grant_dialog_button_allow_always">السماح في كل وقت</string>
manager/src/main/res/values-ar/strings.xml-136-    <string name="grant_dialog_button_deny">منع</string>
manager/src/main/res/values-ar/strings.xml-137-    <string name="starter">مفتاح التشغيل</string>
manager/src/main/res/values-ar/strings.xml-138-    <string name="dialog_cannot_open_browser_title">لا يمكن بدء المتصفح</string>
--
manager/src/main/res/layout/confirmation_dialog.xml-10-    <ImageView
manager/src/main/res/layout/confirmation_dialog.xml-11-        android:layout_width="24dp"
manager/src/main/res/layout/confirmation_dialog.xml-12-        android:layout_height="24dp"
manager/src/main/res/layout/confirmation_dialog.xml-13-        android:layout_gravity="center"
manager/src/main/res/layout/confirmation_dialog.xml:14:        android:importantForAccessibility="no"
manager/src/main/res/layout/confirmation_dialog.xml-15-        android:src="@drawable/ic_system_icon"
manager/src/main/res/layout/confirmation_dialog.xml-16-        android:tint="?android:colorAccent"
manager/src/main/res/layout/confirmation_dialog.xml-17-        android:tintMode="src_in" />
manager/src/main/res/layout/confirmation_dialog.xml-18-
--
manager/src/main/AndroidManifest.xml-91-        <activity
manager/src/main/AndroidManifest.xml-92-            android:name=".management.ApplicationManagementActivity"
manager/src/main/AndroidManifest.xml-93-            android:label="@string/home_app_management_title" />
manager/src/main/AndroidManifest.xml-94-        <activity
manager/src/main/AndroidManifest.xml:95:            android:name=".adb.AdbPairingTutorialActivity"
manager/src/main/AndroidManifest.xml:96:            android:label="@string/adb_pairing" />
manager/src/main/AndroidManifest.xml-97-        <activity
manager/src/main/AndroidManifest.xml-98-            android:name=".shell.ShellTutorialActivity"
manager/src/main/AndroidManifest.xml-99-            android:label="@string/home_terminal_title" />
manager/src/main/AndroidManifest.xml-100-        <activity
--
manager/src/main/AndroidManifest.xml-146-            </intent-filter>
manager/src/main/AndroidManifest.xml-147-        </activity>
manager/src/main/AndroidManifest.xml-148-
manager/src/main/AndroidManifest.xml-149-        <service
manager/src/main/AndroidManifest.xml:150:            android:name=".adb.AdbPairingService"
manager/src/main/AndroidManifest.xml-151-            android:enabled="true"
manager/src/main/AndroidManifest.xml-152-            android:exported="false"
manager/src/main/AndroidManifest.xml-153-            android:foregroundServiceType="shortService" />
manager/src/main/AndroidManifest.xml-154-
--
manager/src/main/AndroidManifest.xml-171-            android:exported="true"
manager/src/main/AndroidManifest.xml-172-            android:multiprocess="false"
manager/src/main/AndroidManifest.xml-173-            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
manager/src/main/AndroidManifest.xml-174-            <service
manager/src/main/AndroidManifest.xml:175:            android:name=".adb.WirelessAdbUnpairAccessibilityService"
manager/src/main/AndroidManifest.xml:176:            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
manager/src/main/AndroidManifest.xml-177-            android:exported="true"
manager/src/main/AndroidManifest.xml:178:            android:label="@string/wireless_adb_accessibility_label">
manager/src/main/AndroidManifest.xml-179-            <intent-filter>
manager/src/main/AndroidManifest.xml:180:                <action android:name="android.accessibilityservice.AccessibilityService" />
manager/src/main/AndroidManifest.xml-181-            </intent-filter>
manager/src/main/AndroidManifest.xml-182-            <meta-data
manager/src/main/AndroidManifest.xml:183:                android:name="android.accessibilityservice"
manager/src/main/AndroidManifest.xml:184:                android:resource="@xml/wireless_adb_unpair_accessibility" />
manager/src/main/AndroidManifest.xml-185-        </service>
manager/src/main/AndroidManifest.xml-186-
manager/src/main/AndroidManifest.xml-187-</application>
manager/src/main/AndroidManifest.xml-188-
--
manager/src/main/res/layout/terminal_tutorial_activity.xml-31-                android:layout_width="wrap_content"
manager/src/main/res/layout/terminal_tutorial_activity.xml-32-                android:layout_height="wrap_content"
manager/src/main/res/layout/terminal_tutorial_activity.xml-33-                android:layout_marginStart="-8dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-34-                android:layout_marginTop="4dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml:35:                android:importantForAccessibility="no"
manager/src/main/res/layout/terminal_tutorial_activity.xml-36-                android:src="@drawable/ic_help_outline_24dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-37-                android:tint="?colorOnSecondaryContainer"
manager/src/main/res/layout/terminal_tutorial_activity.xml-38-                android:tintMode="src_in" />
manager/src/main/res/layout/terminal_tutorial_activity.xml-39-
--
manager/src/main/res/layout/terminal_tutorial_activity.xml-59-
manager/src/main/res/layout/terminal_tutorial_activity.xml-60-            <ImageView
manager/src/main/res/layout/terminal_tutorial_activity.xml-61-                android:layout_width="32dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-62-                android:layout_height="32dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml:63:                android:importantForAccessibility="no"
manager/src/main/res/layout/terminal_tutorial_activity.xml-64-                android:padding="4dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-65-                android:layout_marginStart="8dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-66-                android:src="@drawable/ic_numeric_1_circle_outline_24"
manager/src/main/res/layout/terminal_tutorial_activity.xml-67-                android:tint="?android:textColorSecondary"
--
manager/src/main/res/layout/terminal_tutorial_activity.xml-112-
manager/src/main/res/layout/terminal_tutorial_activity.xml-113-            <ImageView
manager/src/main/res/layout/terminal_tutorial_activity.xml-114-                android:layout_width="32dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-115-                android:layout_height="32dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml:116:                android:importantForAccessibility="no"
manager/src/main/res/layout/terminal_tutorial_activity.xml-117-                android:padding="4dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-118-                android:layout_marginStart="8dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-119-                android:src="@drawable/ic_numeric_2_circle_outline_24"
manager/src/main/res/layout/terminal_tutorial_activity.xml-120-                android:tint="?android:textColorSecondary"
--
manager/src/main/res/layout/terminal_tutorial_activity.xml-155-
manager/src/main/res/layout/terminal_tutorial_activity.xml-156-            <ImageView
manager/src/main/res/layout/terminal_tutorial_activity.xml-157-                android:layout_width="32dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-158-                android:layout_height="32dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml:159:                android:importantForAccessibility="no"
manager/src/main/res/layout/terminal_tutorial_activity.xml-160-                android:padding="4dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-161-                android:layout_marginStart="8dp"
manager/src/main/res/layout/terminal_tutorial_activity.xml-162-                android:src="@drawable/ic_numeric_3_circle_outline_24"
manager/src/main/res/layout/terminal_tutorial_activity.xml-163-                android:tint="?android:textColorSecondary"
--
manager/src/main/res/layout/adb_pair_dialog.xml-22-            android:id="@android:id/text1"
manager/src/main/res/layout/adb_pair_dialog.xml-23-            android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pair_dialog.xml-24-            android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pair_dialog.xml-25-            android:lineSpacingExtra="2sp"
manager/src/main/res/layout/adb_pair_dialog.xml:26:            android:text="@string/dialog_adb_pairing_message" />
manager/src/main/res/layout/adb_pair_dialog.xml-27-
manager/src/main/res/layout/adb_pair_dialog.xml-28-        <LinearLayout
manager/src/main/res/layout/adb_pair_dialog.xml-29-            android:id="@android:id/text2"
manager/src/main/res/layout/adb_pair_dialog.xml-30-            android:layout_width="match_parent"
--
manager/src/main/res/layout/adb_pair_dialog.xml-35-                android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pair_dialog.xml-36-                android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pair_dialog.xml-37-                android:drawableTint="?colorSafe"
manager/src/main/res/layout/adb_pair_dialog.xml-38-                android:drawableTintMode="src_in"
manager/src/main/res/layout/adb_pair_dialog.xml:39:                android:text="@string/adb_pairing_requires_multi_window"
manager/src/main/res/layout/adb_pair_dialog.xml-40-                android:textColor="?colorSafe" />
manager/src/main/res/layout/adb_pair_dialog.xml-41-
manager/src/main/res/layout/adb_pair_dialog.xml-42-            <TextView
manager/src/main/res/layout/adb_pair_dialog.xml-43-                android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pair_dialog.xml-44-                android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pair_dialog.xml-45-                android:layout_marginTop="8dp"
manager/src/main/res/layout/adb_pair_dialog.xml-46-                android:lineSpacingExtra="2sp"
manager/src/main/res/layout/adb_pair_dialog.xml:47:                android:text="@string/adb_pairing_requires_multi_window_reason" />
manager/src/main/res/layout/adb_pair_dialog.xml-48-
manager/src/main/res/layout/adb_pair_dialog.xml-49-        </LinearLayout>
manager/src/main/res/layout/adb_pair_dialog.xml-50-
manager/src/main/res/layout/adb_pair_dialog.xml-51-        <com.google.android.material.textfield.TextInputLayout
manager/src/main/res/layout/adb_pair_dialog.xml:52:            android:id="@+id/pairing_code"
manager/src/main/res/layout/adb_pair_dialog.xml-53-            style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
manager/src/main/res/layout/adb_pair_dialog.xml-54-            android:layout_width="match_parent"
manager/src/main/res/layout/adb_pair_dialog.xml-55-            android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pair_dialog.xml:56:            android:hint="@string/dialog_adb_pairing_paring_code"
manager/src/main/res/layout/adb_pair_dialog.xml-57-            android:visibility="gone"
manager/src/main/res/layout/adb_pair_dialog.xml-58-            tools:visibility="visible">
manager/src/main/res/layout/adb_pair_dialog.xml-59-
manager/src/main/res/layout/adb_pair_dialog.xml-60-            <com.google.android.material.textfield.TextInputEditText
--
manager/src/main/res/layout/home_extra_step_required.xml-16-            android:id="@android:id/icon"
manager/src/main/res/layout/home_extra_step_required.xml-17-            style="@style/CardIcon"
manager/src/main/res/layout/home_extra_step_required.xml-18-            android:backgroundTint="?colorOnErrorContainer"
manager/src/main/res/layout/home_extra_step_required.xml-19-            android:duplicateParentState="true"
manager/src/main/res/layout/home_extra_step_required.xml:20:            android:importantForAccessibility="no"
manager/src/main/res/layout/home_extra_step_required.xml-21-            android:src="@drawable/ic_warning_24"
manager/src/main/res/layout/home_extra_step_required.xml-22-            android:tint="?colorErrorContainer" />
manager/src/main/res/layout/home_extra_step_required.xml-23-
manager/src/main/res/layout/home_extra_step_required.xml-24-        <LinearLayout
--
manager/src/main/res/layout/home_start_wireless_adb.xml-16-        <ImageView
manager/src/main/res/layout/home_start_wireless_adb.xml-17-            android:id="@android:id/icon"
manager/src/main/res/layout/home_start_wireless_adb.xml-18-            style="@style/CardIcon"
manager/src/main/res/layout/home_start_wireless_adb.xml-19-            android:duplicateParentState="true"
manager/src/main/res/layout/home_start_wireless_adb.xml:20:            android:importantForAccessibility="no"
manager/src/main/res/layout/home_start_wireless_adb.xml-21-            android:src="@drawable/ic_wadb_24" />
manager/src/main/res/layout/home_start_wireless_adb.xml-22-
manager/src/main/res/layout/home_start_wireless_adb.xml-23-        <TextView
manager/src/main/res/layout/home_start_wireless_adb.xml-24-            style="@style/CardTitle"
--
manager/src/main/res/values-el/strings.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/values-el/strings.xml-2-<resources>
manager/src/main/res/values-el/strings.xml-3-    <string name="cannot_connect_port">Δεν είναι δυνατή η σύνδεση με την υπηρεσία ασύρματου εντοπισμού σφαλμάτων.</string>
manager/src/main/res/values-el/strings.xml-4-    <string name="paring_code_is_wrong">Ο κωδικός σύζευξης είναι εσφαλμένος.</string>
manager/src/main/res/values-el/strings.xml:5:    <string name="dialog_adb_pairing_paring_code">Κωδικός σύζευξης</string>
manager/src/main/res/values-el/strings.xml:6:    <string name="dialog_adb_pairing_discovery">Αναζήτηση για υπηρεσία σύζευξης</string>
manager/src/main/res/values-el/strings.xml:7:    <string name="dialog_adb_pairing_title">Σύζευξη με συσκευή</string>
manager/src/main/res/values-el/strings.xml:8:    <string name="adb_pairing">Σύζευξη</string>
manager/src/main/res/values-el/strings.xml-9-    <string name="dialog_adb_invalid_port">Η θύρα είναι ένας ακέραιος αριθμός μεταξύ 1 και 65535.</string>
manager/src/main/res/values-el/strings.xml-10-    <string name="dialog_adb_discovery">Αναζήτηση για υπηρεσία ασύρματου εντοπισμού σφαλμάτων</string>
manager/src/main/res/values-el/strings.xml-11-    <string name="home_wireless_adb_view_guide_button">Αναλυτικός οδηγός</string>
manager/src/main/res/values-el/strings.xml-12-    <string name="home_wireless_adb_description_pre_11">Πριν από το Android 11, είναι απαραίτητη η σύνδεση με έναν υπολογιστή για την ενεργοποίηση του ασύρματου εντοπισμού σφαλμάτων.</string>
--
manager/src/main/res/values-ja/strings.xml-10-    <string name="home_adb_title">コンピュータに接続して開始する</string>
manager/src/main/res/values-ja/strings.xml-11-    <string name="grant_dialog_button_deny">許可しない</string>
manager/src/main/res/values-ja/strings.xml-12-    <string name="grant_dialog_button_allow_always">常に許可</string>
manager/src/main/res/values-ja/strings.xml-13-    <string name="permission_warning_template">&lt;b&gt;%1$s&lt;/b&gt; に「%2$s」を許可しますか？</string>
manager/src/main/res/values-ja/strings.xml:14:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-ja/strings.xml-15-        <item quantity="other">承認された %d 個のアプリケーション</item>
manager/src/main/res/values-ja/strings.xml-16-    </plurals>
manager/src/main/res/values-ja/strings.xml-17-    <string name="dialog_requesting_legacy_title">%1$s は古いバージョンのShizukuを要求しています</string>
manager/src/main/res/values-ja/strings.xml-18-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt;は最新のShizukuをサポートしていますが、古いバージョンのShizukuを要求しています。これは、Shizukuが実行されていない可能性があります。Shizukuアプリで確認してください。&lt;p&gt;古いバージョンのShizukuは2019年3月から非推奨となっています。</string>
--
manager/src/main/res/values-ja/strings.xml-27-    <string name="terminal_tutorial_1">まず、ファイルを任意の場所にエクスポートします。%1$sと%2$sの2つのファイルがあります。</string>
manager/src/main/res/values-ja/strings.xml-28-    <string name="home_terminal_title">ターミナルアプリで「Shizuku」を利用する</string>
manager/src/main/res/values-ja/strings.xml-29-    <string name="home_terminal_description">Shizukuを介して、好きなターミナルアプリでコマンドを実行する</string>
manager/src/main/res/values-ja/strings.xml-30-    <string name="home_app_management_title">アプリケーション管理</string>
manager/src/main/res/values-ja/strings.xml:31:    <string name="home_app_management_view_authorized_apps">タップで許可されたアプリを管理</string>
manager/src/main/res/values-ja/strings.xml-32-    <string name="home_learn_more_title">Shizukuについて学ぶ</string>
manager/src/main/res/values-ja/strings.xml-33-    <string name="home_root_button_start">開始</string>
manager/src/main/res/values-ja/strings.xml-34-    <string name="home_root_button_restart">再起動</string>
manager/src/main/res/values-ja/strings.xml-35-    <string name="home_root_description">また、起動時にShizukuを自動的に起動することもできます。もし、起動しない場合は、システムやサードパーティのツールがShizukuを制限していないか確認してください。&lt;br&gt;一部古い情報ですが%sを参考にしてください。</string>
manager/src/main/res/values-ja/strings.xml-36-    <string name="adb_pair_required">まずはペアリングの手順を行ってください。</string>
manager/src/main/res/values-ja/strings.xml-37-    <string name="development_settings">開発者向けオプション</string>
manager/src/main/res/values-ja/strings.xml-38-    <string name="home_root_title">開始(Root化された端末の場合のみ)</string>
manager/src/main/res/values-ja/strings.xml:39:    <string name="adb_pairing_requires_multi_window_reason">システムではペアリングダイアログが常に表示されている必要があり、このアプリとシステムダイアログを同時に表示させるには、分割画面を使用するしかありません。</string>
manager/src/main/res/values-ja/strings.xml-40-    <string name="adb_error_key_store">ワイヤレスデバッグ用のキーを生成できません。
manager/src/main/res/values-ja/strings.xml-41-\nこれは、お使いのデバイスのキーストアの仕組みが壊れているためと思われます。</string>
manager/src/main/res/values-ja/strings.xml:42:    <string name="adb_pairing_requires_multi_window">最初に分割画面（マルチウィンドウ）モードに入ってください。</string>
manager/src/main/res/values-ja/strings.xml-43-    <string name="dialog_wireless_adb_not_enabled">ワイヤレスデバッグが有効になっていません。
manager/src/main/res/values-ja/strings.xml-44-\nなお、Android 11以前のバージョンでは、ワイヤレスデバッグを有効化するためには、コンピューターの接続が必要です。</string>
manager/src/main/res/values-ja/strings.xml:45:    <string name="dialog_adb_pairing_message">以下の手順でペアリングを開始してください。「開発者向けオプション」＞「ワイヤレスデバッグ」＞「ペア設定コードによるデバイスのペアの設定」を選択します。
manager/src/main/res/values-ja/strings.xml-46-\n
manager/src/main/res/values-ja/strings.xml-47-\nペアリング処理が開始されると、ペアリングコードの入力が可能になります。</string>
manager/src/main/res/values-ja/strings.xml:48:    <string name="dialog_adb_pairing_discovery">ペアリングサービスの検索</string>
manager/src/main/res/values-ja/strings.xml:49:    <string name="dialog_adb_pairing_paring_code">ペアリングコード</string>
manager/src/main/res/values-ja/strings.xml-50-    <string name="paring_code_is_wrong">ペアリングコードが間違っています。</string>
manager/src/main/res/values-ja/strings.xml-51-    <string name="cannot_connect_port">ワイヤレスデバッグサービスに接続することができません。</string>
manager/src/main/res/values-ja/strings.xml-52-    <string name="dialog_adb_port">ポート</string>
manager/src/main/res/values-ja/strings.xml-53-    <string name="dialog_adb_invalid_port">ポートは1から65535までの整数です。</string>
manager/src/main/res/values-ja/strings.xml:54:    <string name="adb_pairing">ペアリング</string>
manager/src/main/res/values-ja/strings.xml:55:    <string name="dialog_adb_pairing_title">デバイスとのペアリング</string>
manager/src/main/res/values-ja/strings.xml-56-    <string name="dialog_adb_discovery">ワイヤレスデバッグサービスの検索</string>
manager/src/main/res/values-ja/strings.xml-57-    <string name="home_adb_dialog_view_command_button_send">送信</string>
manager/src/main/res/values-ja/strings.xml-58-    <string name="home_wireless_adb_title">ワイヤレスデバッグで開始</string>
manager/src/main/res/values-ja/strings.xml-59-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* 他にもいくつか注意点がありますので、まずはヘルプを読んで確認してください。</string>
--
manager/src/main/res/values-ja/strings.xml-102-    <string name="home_wireless_adb_description">Android 11以上ではワイヤレスデバッグを有効にして、コンピュータに接続することなくデバイスから直接Shizukuを起動できます。&lt;p&gt;詳しくはガイドをご覧ください。</string>
manager/src/main/res/values-ja/strings.xml-103-    <string name="notification_settings">通知オプション</string>
manager/src/main/res/values-ja/strings.xml-104-    <string name="home_wireless_adb_description_pre_11">Android 11以前では、ワイヤレスデバッグを有効にするためにパソコンとの接続が必要です。</string>
manager/src/main/res/values-ja/strings.xml-105-    <string name="home_wireless_adb_view_guide_button">ガイド</string>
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
manager/src/main/res/values-ja/strings.xml-123-    <string name="settings_use_system_color">システムテーマカラー</string>
manager/src/main/res/values-ja/strings.xml-124-    <string name="home_adb_is_limited_title">もう一段階行う必要がある</string>
manager/src/main/res/values-ja/strings.xml-125-    <string name="home_app_management_empty">Shizukuを権限をリクエストしたアプリはここに表示されます。</string>
manager/src/main/res/values-ja/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">一部のシステム（MIUIなど）では、アプリが標準でフォアグラウンドサービスを使用していても、アプリが表示されていないときはネットワークにアクセスすることを許可しないようになっています。そのようなシステムでは、Shizukuのバッテリー最適化機能を無効にしてください。</string>
manager/src/main/res/values-ja/strings.xml:127:    <string name="adb_pairing_tutorial_content_network">Shizukuはローカルネットワークにアクセスする必要があります。ネットワーク権限で管理されています。</string>
manager/src/main/res/values-ja/strings.xml:128:    <string name="adb_pairing_tutorial_content_left_is_clickable">なお、「ワイヤレスデバッグ」オプションの左側はクリック可能で、タップすると新しいページが表示されます。右側のスイッチだけをオンにするのは誤りです。</string>
manager/src/main/res/values-ja/strings.xml:129:    <string name="adb_pairing_tutorial_content_miui_2">場合によっては、通知からペアリングコードを入力できないことがあります。</string>
manager/src/main/res/values-ja/strings.xml-130-    <string name="home_adb_is_limited_description">お使いの端末製造元は adb 権限を制限しており､ Shizuku を使用するアプリは正しく動作しません。
manager/src/main/res/values-ja/strings.xml-131-\n
manager/src/main/res/values-ja/strings.xml-132-\n通常､ この制限は「開発者向けオプション」のいくつかの項目を調整することで解除できます。これを行う方法の詳細については､ ヘルプをお読みください。
manager/src/main/res/values-ja/strings.xml-133-\n
--
manager/src/main/res/layout/app_list_empty.xml-10-
manager/src/main/res/layout/app_list_empty.xml-11-    <ImageView
manager/src/main/res/layout/app_list_empty.xml-12-        android:layout_width="48dp"
manager/src/main/res/layout/app_list_empty.xml-13-        android:layout_height="48dp"
manager/src/main/res/layout/app_list_empty.xml:14:        android:importantForAccessibility="no"
manager/src/main/res/layout/app_list_empty.xml-15-        android:src="@drawable/ic_help_outline_24dp"
manager/src/main/res/layout/app_list_empty.xml-16-        android:tint="?colorOnSurface"
manager/src/main/res/layout/app_list_empty.xml-17-        android:tintMode="src_in" />
manager/src/main/res/layout/app_list_empty.xml-18-
--
manager/src/main/res/values-de/strings.xml-18-    <string name="action_about">Über</string>
manager/src/main/res/values-de/strings.xml-19-    <string name="action_stop">Shizuku anhalten</string>
manager/src/main/res/values-de/strings.xml-20-    <string name="settings_black_night_theme_summary">Das rein schwarze Thema verwenden, wenn der Nachtmodus aktiviert ist</string>
manager/src/main/res/values-de/strings.xml-21-    <string name="settings_black_night_theme">Schwarzes Thema</string>
manager/src/main/res/values-de/strings.xml:22:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-de/strings.xml-23-        <item quantity="one">%d autorisierte App</item>
manager/src/main/res/values-de/strings.xml-24-        <item quantity="other">%d autorisierte Apps</item>
manager/src/main/res/values-de/strings.xml-25-    </plurals>
manager/src/main/res/values-de/strings.xml-26-    <string name="dialog_wireless_adb_not_enabled">Kabelloses Debugging ist nicht aktiviert.
manager/src/main/res/values-de/strings.xml-27-\nHinweis: Vor Android 11 ist für die Aktivierung des kabellosen Debugging eine Computerverbindung erforderlich.</string>
manager/src/main/res/values-de/strings.xml-28-    <string name="home_root_description">Außerdem kann Shizuku beim Booten automatisch gestartet werden. Wenn nicht, überprüfen Sie bitte, ob Ihr System oder Tools von Drittanbietern Shizuku eingeschränkt haben.&lt;br&gt;Sie können auf %s verweisen.</string>
manager/src/main/res/values-de/strings.xml-29-    <string name="development_settings">Entwickleroptionen</string>
manager/src/main/res/values-de/strings.xml:30:    <string name="adb_pairing_requires_multi_window">Bitte zuerst in den Modus \"Geteilter Bildschirm\" (Mehrfenster) gehen.</string>
manager/src/main/res/values-de/strings.xml-31-    <string name="dialog_adb_discovery_message">Bitte \"Wireless Debugging\" in den \"Entwickleroptionen\" aktivieren. \"Wireless Debugging\" wird automatisch deaktiviert, wenn sich das Netzwerk ändert.
manager/src/main/res/values-de/strings.xml-32-\n
manager/src/main/res/values-de/strings.xml-33-\nHinweis: \"Entwickleroptionen\" oder \"USB-Debugging\" nicht deaktivieren, sonst wird Shizuku gestoppt.</string>
manager/src/main/res/values-de/strings.xml-34-    <string name="grant_dialog_button_deny">Verweigern</string>
--
manager/src/main/res/values-de/strings.xml-38-    <string name="notification_service_start_failed">Shizuku-Dienst starten fehlgeschlagen.</string>
manager/src/main/res/values-de/strings.xml-39-    <string name="notification_channel_service_status">Status des Dienststarts</string>
manager/src/main/res/values-de/strings.xml-40-    <string name="app_management_dialog_adb_is_limited_message">Es ist sehr wahrscheinlich, dass Ihr Gerätehersteller die Berechtigung von adb einschränkt. &lt;p&gt;Vielleicht finden Sie in &lt;b&gt;&lt;a href=\"%1$s\"&gt;diesem Dokument&lt;/a&gt;&lt;/b&gt; eine Lösung für Ihr System.</string>
manager/src/main/res/values-de/strings.xml-41-    <string name="home_root_description_sui">Wenn Sie Magisk verwenden, können Sie %1$s ausprobieren. Für Root-Nutzer wird es irgendwann Shizuku ersetzen. Beachten Sie, dass bestehende Apps ein wenig geändert werden müssen, um %2$s zu verwenden.</string>
manager/src/main/res/values-de/strings.xml:42:    <string name="adb_pairing">Kopplung</string>
manager/src/main/res/values-de/strings.xml-43-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-de/strings.xml-44-    <string name="dialog_requesting_legacy_button_open_shizuku">Shizuku öffnen</string>
manager/src/main/res/values-de/strings.xml-45-    <string name="dialog_requesting_legacy_title">%1$s bittet um Legacy Shizuku</string>
manager/src/main/res/values-de/strings.xml-46-    <string name="dialog_legacy_not_support_message">Legacy Shizuku ist seit März 2019 veraltet. Außerdem funktioniert Legacy Shizuku nicht auf neueren Android-Systemen.&lt;p&gt;Bitte bitten Sie den Entwickler von &lt;b&gt;%1$s&lt;/b&gt; es zu aktualisieren.</string>
--
manager/src/main/res/values-de/strings.xml-69-    <string name="settings_title">Einstellungen</string>
manager/src/main/res/values-de/strings.xml-70-    <string name="app_management_item_summary_requires_root">* erfordert, dass Shizuku mit Root läuft</string>
manager/src/main/res/values-de/strings.xml-71-    <string name="home_learn_more_description">Lernen Sie, wie Apps mit Shizuku entwickelt werden</string>
manager/src/main/res/values-de/strings.xml-72-    <string name="home_learn_more_title">Shizuku kennenlernen</string>
manager/src/main/res/values-de/strings.xml:73:    <string name="home_app_management_view_authorized_apps">Tippen, um autorisierte Apps zu verwalten</string>
manager/src/main/res/values-de/strings.xml-74-    <string name="home_app_management_title">App-Verwaltung</string>
manager/src/main/res/values-de/strings.xml-75-    <string name="home_root_button_restart">Neustart</string>
manager/src/main/res/values-de/strings.xml-76-    <string name="home_root_button_start">Start</string>
manager/src/main/res/values-de/strings.xml-77-    <string name="home_root_title">Start (für gerootete Geräte)</string>
manager/src/main/res/values-de/strings.xml-78-    <string name="adb_pair_required">Bitte zuerst den Kopplungschritt durchführen.</string>
manager/src/main/res/values-de/strings.xml-79-    <string name="adb_error_key_store">Schlüssel für kabelloses Debugging kann nicht generiert werden.
manager/src/main/res/values-de/strings.xml-80-\nDies kann daran liegen, dass der KeyStore-Mechanismus dieses Geräts defekt ist.</string>
manager/src/main/res/values-de/strings.xml:81:    <string name="adb_pairing_requires_multi_window_reason">Der Kopplungsdialog muss immer sichtbar sein. Den Split-Screen Modus zu benutzen, ist der einzige Weg diese App und den Systemdialog zur selben Zeit sichtbar zu lassen.</string>
manager/src/main/res/values-de/strings.xml:82:    <string name="dialog_adb_pairing_paring_code">Kopplungscode</string>
manager/src/main/res/values-de/strings.xml-83-    <string name="paring_code_is_wrong">Kopplungscode ist falsch.</string>
manager/src/main/res/values-de/strings.xml:84:    <string name="dialog_adb_pairing_message">Bitte die Kopplung mit den folgenden Schritten straten: \"Entwickleroptionen\" - \"Kabelloses Debugging\" - \"Gerät mit Pairing-Code koppeln\".
manager/src/main/res/values-de/strings.xml-85-\n
manager/src/main/res/values-de/strings.xml:86:\nNachdem der Kopplungsrozess gestartet wurde, können Sie den Pairing-Code eingeben.</string>
manager/src/main/res/values-de/strings.xml-87-    <string name="cannot_connect_port">Verbindung zum kabellosen Debugging-Dienst nicht möglich.</string>
manager/src/main/res/values-de/strings.xml:88:    <string name="dialog_adb_pairing_discovery">Nach Kopplungsdienst suchen</string>
manager/src/main/res/values-de/strings.xml:89:    <string name="dialog_adb_pairing_title">Mit Gerät koppeln</string>
manager/src/main/res/values-de/strings.xml-90-    <string name="dialog_adb_invalid_port">Port ist eine ganze Zahl zwischen 0 und 65536.</string>
manager/src/main/res/values-de/strings.xml-91-    <string name="terminal_tutorial_3">Zum Schluss verschieben Sie die Dateien an einen Ort, auf den Ihre Terminal-App zugreifen kann, damit Sie mit %1$s Befehle über Shizuku ausführen können.</string>
manager/src/main/res/values-de/strings.xml-92-    <string name="terminal_tutorial_2_description">Wenn Sie beispielsweise Shizuku in %1$s verwenden möchten, sollten Sie %2$s durch %3$s ersetzen (%4$s ist der Paketname von %1$s).</string>
manager/src/main/res/values-de/strings.xml-93-    <string name="terminal_tutorial_2">Dann einen beliebigen Texteditor verwenden, um %1$s zu öffnen und zu bearbeiten.</string>
--
manager/src/main/res/values-de/strings.xml-99-    <string name="home_terminal_description">Befehle über Shizuku in Terminal-Apps ausführen, die Sie mögen</string>
manager/src/main/res/values-de/strings.xml-100-    <string name="home_terminal_title">Shizuku in Terminal-Apps verwenden</string>
manager/src/main/res/values-de/strings.xml-101-    <string name="terminal_tutorial_3_description">Einige Tipps: %1$s die Ausführungsberechtigung erteilen und zu %2$s hinzufügen, dann können Sie %1$s direkt verwenden.</string>
manager/src/main/res/values-de/strings.xml-102-    <string name="home_wireless_adb_description">Unter Android 11 oder höher können Sie Wireless Debugging aktivieren und Shizuku direkt von Ihrem Gerät aus starten, ohne eine Verbindung zu einem Computer herzustellen.&lt;p&gt;Bitte zuerst die Schritt-für-Schritt-Anleitung ansehen.</string>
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
manager/src/main/res/values-de/strings.xml-118-    <string name="home_wireless_adb_description_pre_11">Vor Android 11 ist eine Verbindung zu einem Computer erforderlich, um Wireless Debugging zu aktivieren.</string>
manager/src/main/res/values-de/strings.xml-119-    <string name="home_wireless_adb_view_guide_button">Schritt-für-Schritt-Anleitung</string>
manager/src/main/res/values-de/strings.xml:120:    <string name="adb_pairing_tutorial_content_miui">MIUI-Nutzer müssen in den Systemeinstellungen unter \"Benachrichtigung\" - \"Benachrichtigungsleiste\" möglicherweise den Benachrichtigungsstil auf \"Android\" umstellen.</string>
manager/src/main/res/values-de/strings.xml:121:    <string name="adb_pairing_tutorial_content_finish">Zurück zu Shizuku und Shizuku starten.</string>
manager/src/main/res/values-de/strings.xml-122-    <string name="rish_description">Mit %1$s können Sie in jeder Terminal-App eine Verbindung zur Shell von Shizuku herstellen und mit ihr interagieren. &lt;p&gt;Zur detaillierten Verwendung von %1$s tippen, um das Dokument anzuzeigen.</string>
manager/src/main/res/values-de/strings.xml:123:    <string name="adb_pairing_tutorial_content_notification_blocked">Für den Kopplungssprozess müssen Sie mit einer Benachrichtigung von Shizuku interagieren. Bitte Shizuku erlauben, Benachrichtigungen zu posten.</string>
manager/src/main/res/values-de/strings.xml-124-    <string name="notification_settings">Benachrichtigungsoptionen</string>
manager/src/main/res/values-de/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku muss auf das lokale Netzwerk zugreifen. Dies wird durch die Netzwerkberechtigung gesteuert.</string>
manager/src/main/res/values-de/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Einige Systeme (z. B. MIUI) verbieten Apps den Netzwerkzugriff, wenn sie nicht sichtbar sind, selbst wenn die App standardmäßig einen Vordergrunddienst verwendet. Bitte auf solchen Systemen die Akku-Optimierungsfunktionen für Shizuku deaktivieren.</string>
manager/src/main/res/values-de/strings.xml-127-    <string name="settings_use_system_color">Verwende Farbe des Systemdesigns</string>
manager/src/main/res/values-de/strings.xml-128-    <string name="home_adb_is_limited_description">Ihr Gerätehersteller hat ADB-Berechtigungen eingeschränkt. Dadurch werden Apps, die Shizuku verwenden, nicht ordnungsgemäß funktionieren.
manager/src/main/res/values-de/strings.xml-129-\n
manager/src/main/res/values-de/strings.xml-130-\nMeist kann diese Einschränkung aufgehoben werden, wenn bestimmte Einstellungen in den \"Entwicklereinstellungen\" angepasst werden. Bitte lesen Sie die Hilfeseite, um mehr darüber zu erfahren.
manager/src/main/res/values-de/strings.xml-131-\n
manager/src/main/res/values-de/strings.xml-132-\nEventuell müssen Sie Shizuku neustarten, damit die Änderungen angewandt werden.</string>
manager/src/main/res/values-de/strings.xml-133-    <string name="home_adb_is_limited_title">Sie müssen einen zusätzlichen Schritt durchführen</string>
manager/src/main/res/values-de/strings.xml-134-    <string name="home_app_management_empty">Apps, die Shizuku angefordert oder deklariert haben, werden hier angezeigt.</string>
manager/src/main/res/values-de/strings.xml:135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Bitte beachte, dass der linke Teil der \"Wireless debugging\"-Option anklickbar ist; wird es angetippt öffnet es eine neue Seite. Lediglich den Schalter auf der rechten Seite umzulegen ist falsch.</string>
manager/src/main/res/values-de/strings.xml-136-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Bitte versuche \"Wireless debugging\" aus- und einzuschalten, falls es weiterhin sucht.</string>
manager/src/main/res/values-de/strings.xml-137-</resources>
--
manager/src/main/res/layout/home_learn_more.xml-7-    <ImageView
manager/src/main/res/layout/home_learn_more.xml-8-        android:id="@android:id/icon"
manager/src/main/res/layout/home_learn_more.xml-9-        style="@style/CardIcon"
manager/src/main/res/layout/home_learn_more.xml-10-        android:duplicateParentState="true"
manager/src/main/res/layout/home_learn_more.xml:11:        android:importantForAccessibility="no"
manager/src/main/res/layout/home_learn_more.xml-12-        android:src="@drawable/ic_learn_more_24dp" />
manager/src/main/res/layout/home_learn_more.xml-13-
manager/src/main/res/layout/home_learn_more.xml-14-    <LinearLayout
manager/src/main/res/layout/home_learn_more.xml-15-        android:layout_width="match_parent"
--
manager/src/main/res/values-ms/strings.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/values-ms/strings.xml-2-<resources>
manager/src/main/res/values-ms/strings.xml-3-    <string name="home_status_service_version">Versi %2$s, %1$s</string>
manager/src/main/res/values-ms/strings.xml-4-    <string name="home_status_service_not_running">%1$s tidak berjalan</string>
manager/src/main/res/values-ms/strings.xml:5:    <string name="adb_pairing_requires_multi_window_reason">Sistem memerlukan dialog berpasangan sentiasa kelihatan, menggunakan mod skrin pisah ialah satu-satunya cara untuk membolehkan apl dan dialog sistem ini kelihatan serentak.</string>
manager/src/main/res/values-ms/strings.xml-6-    <string name="home_adb_dialog_view_command_button_send">Hantar</string>
manager/src/main/res/values-ms/strings.xml-7-    <string name="home_adb_dialog_view_command_copy_button">Salin</string>
manager/src/main/res/values-ms/strings.xml-8-</resources>
--
manager/src/main/res/values-fr/strings.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/values-fr/strings.xml-2-<resources>
manager/src/main/res/values-fr/strings.xml-3-    <string name="translation_contributors">tclement0922</string>
manager/src/main/res/values-fr/strings.xml-4-    <string name="paring_code_is_wrong">Le code d\'association n\'est pas le bon.</string>
manager/src/main/res/values-fr/strings.xml:5:    <string name="dialog_adb_pairing_discovery">Recherche du service d\'association</string>
manager/src/main/res/values-fr/strings.xml:6:    <string name="dialog_adb_pairing_title">Associer avec l\'appareil</string>
manager/src/main/res/values-fr/strings.xml:7:    <string name="adb_pairing">Association</string>
manager/src/main/res/values-fr/strings.xml-8-    <string name="home_adb_description">Pour les appareils sans root, vous avez besoin d\'utiliser adb pour démarrer Shizuku (requiert la connexion à un ordinateur). Ce processus doit être répété à chaque fois que l\'appareil est redémarré. Merci de <b><a href="%1$s">lire l\'aide</a></b>.</string>
manager/src/main/res/values-fr/strings.xml-9-    <string name="dialog_requesting_legacy_button_open_shizuku">Ouvrir Shizuku</string>
manager/src/main/res/values-fr/strings.xml-10-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; supporte les versions récentes de Shizuku, mais demande l\'accès à l\'ancien Shizuku. C\'est peut être parce que Shizuku n\'est pas en cours de fonctionnement, merci de vérifier dans l\'appli Shizuku.&lt;p&gt;L\'ancien Shizuku est obsolète depuis mars 2019.</string>
manager/src/main/res/values-fr/strings.xml-11-    <string name="dialog_requesting_legacy_title">%1$s requiert l\'ancien Shizuku</string>
--
manager/src/main/res/values-fr/strings.xml-21-    <string name="grant_dialog_button_allow_always">Autoriser tout le temps</string>
manager/src/main/res/values-fr/strings.xml-22-    <string name="permission_warning_template">Autoriser <b>%1$s</b> à %2$s \?</string>
manager/src/main/res/values-fr/strings.xml-23-    <string name="permission_description">Autorise l\'appli à utiliser Shizuku.</string>
manager/src/main/res/values-fr/strings.xml-24-    <string name="permission_label">accéder à Shizuku</string>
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
manager/src/main/res/values-fr/strings.xml-35-    <string name="notification_working">Chargement…</string>
manager/src/main/res/values-fr/strings.xml-36-    <string name="notification_service_start_no_root">Impossible de demander la permission root.</string>
manager/src/main/res/values-fr/strings.xml-37-    <string name="notification_service_start_failed">Le démarrage du service de Shizuku a échoué.</string>
manager/src/main/res/values-fr/strings.xml-38-    <string name="notification_service_starting">Le service Shizuku démarre…</string>
--
manager/src/main/res/values-fr/strings.xml-68-    <string name="app_management_dialog_adb_is_limited_message">Il est fortement possible que le fabricant de votre appareil limite la permission de adb.&lt;p&gt;Il pourrait avoir une solution pour votre système dans &lt;b&gt;&lt;a href=\"%1$s\"&gt;ce document&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-fr/strings.xml-69-    <string name="app_management_dialog_adb_is_limited_title">La permission de adb est limitée</string>
manager/src/main/res/values-fr/strings.xml-70-    <string name="home_learn_more_description">Apprenez comment développer avec Shizuku</string>
manager/src/main/res/values-fr/strings.xml-71-    <string name="home_learn_more_title">Apprendre Shizuku</string>
manager/src/main/res/values-fr/strings.xml:72:    <string name="home_app_management_view_authorized_apps">Appuyez pour gérer les applis autorisées</string>
manager/src/main/res/values-fr/strings.xml:73:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-fr/strings.xml-74-        <item quantity="one">%d application autorisée</item>
manager/src/main/res/values-fr/strings.xml-75-        <item quantity="other">%d applications autorisées</item>
manager/src/main/res/values-fr/strings.xml-76-    </plurals>
manager/src/main/res/values-fr/strings.xml-77-    <string name="home_app_management_title">Gestion d\'application</string>
--
manager/src/main/res/values-fr/strings.xml-79-    <string name="home_root_button_start">Démarrer</string>
manager/src/main/res/values-fr/strings.xml-80-    <string name="home_root_description_sui">Si vous utilisez Magisk, vous pouvez essayer %1$s. Pour les utilisateurs root, il pourrait éventuellement remplacer Shizuku. Note, les applications existantes nécessiteraient de changer un petit peu pour utiliser %2$s.</string>
manager/src/main/res/values-fr/strings.xml-81-    <string name="home_root_description">De plus, Shizuku peut être démarré automatiquement au démarrage. Si non, merci de vérifier si votre système ou un outil tiers a restreint Shizuku. &lt;br&gt;Vous pouvez vous référer à %s.</string>
manager/src/main/res/values-fr/strings.xml-82-    <string name="home_root_title">Démarrer (pour les appareils rootés)</string>
manager/src/main/res/values-fr/strings.xml:83:    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
manager/src/main/res/values-fr/strings.xml:84:    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
manager/src/main/res/values-fr/strings.xml:85:    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
manager/src/main/res/values-fr/strings.xml:86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
manager/src/main/res/values-fr/strings.xml:87:    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
manager/src/main/res/values-fr/strings.xml:88:    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
manager/src/main/res/values-fr/strings.xml:89:    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
manager/src/main/res/values-fr/strings.xml-90-    <string name="notification_settings">Options des notifications</string>
manager/src/main/res/values-fr/strings.xml-91-    <string name="development_settings">Options pour les développeurs</string>
manager/src/main/res/values-fr/strings.xml-92-    <string name="adb_pair_required">Merci d\'aller à l\'étape d\'association d\'abord.</string>
manager/src/main/res/values-fr/strings.xml-93-    <string name="adb_error_key_store">Impossible de générer une clé pour le débogage sans fil.\nCela peut être dû au fait que le mécanisme du magasin de clés de l\'appareil est cassé.</string>
manager/src/main/res/values-fr/strings.xml:94:    <string name="adb_pairing_requires_multi_window_reason">Le système nécessite que la fenêtre d\'association soit toujours visible, l\'utilisation du mode écran partagé est la seule manière de laisser cette appli et la fenêtre système visibles au même moment.</string>
manager/src/main/res/values-fr/strings.xml:95:    <string name="adb_pairing_requires_multi_window">Merci d\'activer le mode écran partagé (mode multi-fenêtres) d\'abord.</string>
manager/src/main/res/values-fr/strings.xml:96:    <string name="dialog_adb_pairing_message">Merci de démarrer l\'association en suivant les étapes suivantes : \"Options pour les développeurs\" - \"Débogage sans fil\" - \"Associer avec un code d\'association\".\n\nAprès que le processus d\'association ai démarré, vous serez capable d\'entrer le code d\'association.</string>
manager/src/main/res/values-fr/strings.xml-97-    <string name="dialog_wireless_adb_not_enabled">Le débogage sans fil n\'est pas activé.\nNote, avant Android 11, pour activer le débogage sans fil, la connexion à un ordinateur est requise.</string>
manager/src/main/res/values-fr/strings.xml-98-    <string name="cannot_connect_port">Impossible de se connecter au service de débogage sans fil.</string>
manager/src/main/res/values-fr/strings.xml:99:    <string name="dialog_adb_pairing_paring_code">Code d\'association</string>
manager/src/main/res/values-fr/strings.xml-100-    <string name="dialog_adb_invalid_port">Le port est un entier compris entre 1 et 65535.</string>
manager/src/main/res/values-fr/strings.xml-101-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-fr/strings.xml-102-    <string name="dialog_adb_discovery_message">Merci d\'activer \"Débogage sans fil\" dans les \"Options pour les développeurs\". Le paramètre \"Débogage sans fil\" est automatiquement désactivé quand la connexion réseau change.\n\nNote, ne pas désactiver les \"Options pour les développeurs\" ou le \"Débogage USB\", ou Shizuku sera arrêté.</string>
manager/src/main/res/values-fr/strings.xml-103-    <string name="dialog_adb_discovery">Recherche du service de débogage sans fil</string>
--
manager/src/main/res/values-fr/strings.xml-114-    <string name="home_status_service_not_running">%1$s est arrêté</string>
manager/src/main/res/values-fr/strings.xml-115-    <string name="home_status_service_version">Version %2$s, %1$s</string>
manager/src/main/res/values-fr/strings.xml-116-    <string name="home_status_service_version_update">Version %2$s, %1$s&lt;br&gt;Relancez pour mettre à jour vers la version %3$s</string>
manager/src/main/res/values-fr/strings.xml-117-    <string name="home_adb_title">Démarrer par connection à un ordinateur</string>
manager/src/main/res/values-fr/strings.xml:118:    <string name="adb_pairing_tutorial_content_miui_2">Sinon, vous ne pourrez peut-être pas saisir le code d\'association depuis la notification.</string>
manager/src/main/res/values-fr/strings.xml:119:    <string name="adb_pairing_tutorial_content_network">Shizuku requiert l\'accès au réseau local. C\'est contrôlé par l\'autorisation réseau.</string>
manager/src/main/res/values-fr/strings.xml:120:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Certains systèmes (tels que MIUI) interdisent aux applis d\'accéder au réseau quand elles ne sont pas visibles, même si l\'appli utilise un service de premier plan comme standard. Merci de désactiver l\'optimisation de la batterie pour Shizuku sur de tels systèmes.</string>
manager/src/main/res/values-fr/strings.xml-121-    <string name="settings_use_system_color">Utiliser la couleur du thème système</string>
manager/src/main/res/values-fr/strings.xml:122:    <string name="adb_pairing_tutorial_content_left_is_clickable">Veuillez noter que la partie gauche de l\'option \"Débogage sans fil\" est clickable, la tapper va ouvrir une nouvelle page. Seulement activer le commutateur à droite est incorrect.</string>
manager/src/main/res/values-fr/strings.xml-123-    <string name="home_adb_is_limited_description">Le fabricant de votre appareil a restreint les permissions adb et les applis utilisant Shizuku ne fonctionneront pas bien.
manager/src/main/res/values-fr/strings.xml-124-\n
manager/src/main/res/values-fr/strings.xml-125-\nGénéralement, cette limitation peut être levée en ajustant certaines options dans les \"Options développeur\". Merci de lire l\'aide pour des détails sur la façon de procéder.
manager/src/main/res/values-fr/strings.xml-126-\n
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-33-                android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-34-                android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-35-                android:layout_marginStart="-8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-36-                android:layout_marginTop="4dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:37:                android:importantForAccessibility="no"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-38-                android:src="@drawable/ic_outline_notifications_active_24"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-39-                android:tint="?colorOnSecondaryContainer"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-40-                android:tintMode="src_in" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-41-
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-49-                <TextView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-50-                    style="@style/TerminalTutorialText"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-51-                    android:layout_width="match_parent"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-52-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:53:                    android:text="@string/adb_pairing_tutorial_content_notification"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-54-                    android:textAppearance="?textAppearanceBodyMedium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-55-                    android:textColor="?colorOnSecondaryContainer" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-56-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-57-            </LinearLayout>
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-70-                android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-71-                android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-72-                android:layout_marginStart="-8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-73-                android:layout_marginTop="4dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:74:                android:importantForAccessibility="no"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-75-                android:src="@drawable/ic_outline_info_24"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-76-                android:tint="?colorOnErrorContainer"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-77-                android:tintMode="src_in" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-78-
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-86-                <TextView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-87-                    android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-88-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-89-                    android:lineSpacingExtra="2sp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:90:                    android:text="@string/adb_pairing_tutorial_content_notification_blocked"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-91-                    android:textAppearance="?textAppearanceBodyMedium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-92-                    android:textColor="?colorOnErrorContainer" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-93-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-94-                <com.google.android.material.button.MaterialButton
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-129-                android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-130-                android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-131-                android:layout_marginStart="-8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-132-                android:layout_marginTop="4dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:133:                android:importantForAccessibility="no"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-134-                android:src="@drawable/ic_help_outline_24dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-135-                android:tint="?colorOnSecondaryContainer"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-136-                android:tintMode="src_in" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-137-
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-146-                    style="@style/TerminalTutorialText"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-147-                    android:layout_width="match_parent"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-148-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-149-                    android:duplicateParentState="true"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:150:                    android:text="@string/adb_pairing_tutorial_content_network"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-151-                    android:textAppearance="?textAppearanceBodyMedium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-152-                    android:textColor="?colorOnSecondaryContainer" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-153-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-154-                <TextView
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-157-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-158-                    android:layout_marginTop="8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-159-                    android:duplicateParentState="true"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-160-                    android:fontFamily="sans-serif-medium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:161:                    android:text="@string/adb_pairing_tutorial_content_network_limation_not_foreground"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-162-                    android:textAppearance="?textAppearanceBodyMedium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-163-                    android:textColor="?colorOnSecondaryContainer" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-164-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-165-            </LinearLayout>
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-178-                android:layout_width="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-179-                android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-180-                android:layout_marginStart="-8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-181-                android:layout_marginTop="4dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:182:                android:importantForAccessibility="no"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-183-                android:src="@drawable/ic_warning_24"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-184-                android:tint="?colorOnErrorContainer"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-185-                android:tintMode="src_in" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-186-
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-195-                    style="@style/TerminalTutorialText"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-196-                    android:layout_width="match_parent"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-197-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-198-                    android:duplicateParentState="true"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:199:                    android:text="@string/adb_pairing_tutorial_content_miui"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-200-                    android:textAppearance="?textAppearanceBodyMedium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-201-                    android:textColor="?colorOnErrorContainer" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-202-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-203-                <TextView
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-206-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-207-                    android:layout_marginTop="8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-208-                    android:duplicateParentState="true"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-209-                    android:fontFamily="sans-serif-medium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:210:                    android:text="@string/adb_pairing_tutorial_content_miui_2"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-211-                    android:textAppearance="?textAppearanceBodyMedium"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-212-                    android:textColor="?colorOnErrorContainer" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-213-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-214-            </LinearLayout>
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-227-            <ImageView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-228-                android:layout_width="32dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-229-                android:layout_height="32dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-230-                android:layout_marginStart="8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:231:                android:importantForAccessibility="no"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-232-                android:padding="4dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-233-                android:src="@drawable/ic_numeric_1_circle_outline_24"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-234-                android:tint="?android:textColorSecondary"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-235-                android:tintMode="src_in" />
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-246-                <TextView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-247-                    style="@style/TerminalTutorialText"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-248-                    android:layout_width="match_parent"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-249-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:250:                    android:text="@string/adb_pairing_tutorial_content_steps" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-251-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-252-                <TextView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-253-                    style="@style/TerminalTutorialText"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-254-                    android:layout_width="match_parent"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-255-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-256-                    android:layout_marginTop="8sp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:257:                    android:text="@string/adb_pairing_tutorial_content_left_is_clickable"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-258-                    android:textColor="?colorError" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-259-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-260-                <Button
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-261-                    android:id="@+id/developer_options"
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-281-            <ImageView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-282-                android:layout_width="32dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-283-                android:layout_height="32dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-284-                android:layout_marginStart="8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:285:                android:importantForAccessibility="no"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-286-                android:padding="4dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-287-                android:src="@drawable/ic_numeric_2_circle_outline_24"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-288-                android:tint="?android:textColorSecondary"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-289-                android:tintMode="src_in" />
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-298-                <TextView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-299-                    style="@style/TerminalTutorialText"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-300-                    android:layout_width="match_parent"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-301-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:302:                    android:text="@string/adb_pairing_tutorial_content_enter_pairing_code" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-303-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-304-            </LinearLayout>
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-305-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-306-        </LinearLayout>
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-315-            <ImageView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-316-                android:layout_width="32dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-317-                android:layout_height="32dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-318-                android:layout_marginStart="8dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:319:                android:importantForAccessibility="no"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-320-                android:padding="4dp"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-321-                android:src="@drawable/ic_numeric_3_circle_outline_24"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-322-                android:tint="?android:textColorSecondary"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-323-                android:tintMode="src_in" />
--
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-332-                <TextView
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-333-                    style="@style/TerminalTutorialText"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-334-                    android:layout_width="match_parent"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-335-                    android:layout_height="wrap_content"
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml:336:                    android:text="@string/adb_pairing_tutorial_content_finish" />
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-337-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-338-            </LinearLayout>
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-339-
manager/src/main/res/layout/adb_pairing_tutorial_activity.xml-340-        </LinearLayout>
--
manager/src/main/res/values-it/strings.xml-17-    <string name="dialog_adb_discovery_message">Abilita \"Debug Wireless\" in \"Opzioni Sviluppatore\". \"Debug Wireless\" viene automaticamente disabilitato quando la rete cambia.
manager/src/main/res/values-it/strings.xml-18-\n
manager/src/main/res/values-it/strings.xml-19-\nNota, non disabilitare \"Opzioni Sviluppatore\" o \"Debug USB\", altrimenti Shizuku verrà interrotto.</string>
manager/src/main/res/values-it/strings.xml-20-    <string name="dialog_adb_port">Porta</string>
manager/src/main/res/values-it/strings.xml:21:    <string name="adb_pairing">Accoppiamento</string>
manager/src/main/res/values-it/strings.xml:22:    <string name="dialog_adb_pairing_title">Accoppia con il dispositivo</string>
manager/src/main/res/values-it/strings.xml:23:    <string name="dialog_adb_pairing_discovery">Ricerca del servizio di accoppiamento</string>
manager/src/main/res/values-it/strings.xml:24:    <string name="dialog_adb_pairing_paring_code">Codice di accoppiamento</string>
manager/src/main/res/values-it/strings.xml-25-    <string name="paring_code_is_wrong">Il codice di accoppiamento è sbagliato.</string>
manager/src/main/res/values-it/strings.xml-26-    <string name="cannot_connect_port">Impossibile connettersi al servizio di debug wireless.</string>
manager/src/main/res/values-it/strings.xml:27:    <string name="adb_pairing_requires_multi_window">Entra prima nella modalità schermo diviso (multi-finestra).</string>
manager/src/main/res/values-it/strings.xml:28:    <string name="adb_pairing_requires_multi_window_reason">Il sistema richiede che la finestra di dialogo di accoppiamento sia sempre visibile, l\'utilizzo della modalità schermo diviso è l\'unico modo per rendere visibili contemporaneamente l\'app e la finestra di dialogo di sistema.</string>
manager/src/main/res/values-it/strings.xml-29-    <string name="adb_error_key_store">Impossibile generare la chiave per il debug wireless.
manager/src/main/res/values-it/strings.xml-30-\nCiò potrebbe essere dovuto ad un malfunzionamento del meccanismo di KeyStore di questo dispositivo.</string>
manager/src/main/res/values-it/strings.xml-31-    <string name="adb_pair_required">Esegui prima la fase di accoppiamento.</string>
manager/src/main/res/values-it/strings.xml-32-    <string name="development_settings">Modalitá sviluppatore</string>
manager/src/main/res/values-it/strings.xml:33:    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
manager/src/main/res/values-it/strings.xml:34:    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
manager/src/main/res/values-it/strings.xml:35:    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
manager/src/main/res/values-it/strings.xml:36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
manager/src/main/res/values-it/strings.xml:37:    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
manager/src/main/res/values-it/strings.xml:38:    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
manager/src/main/res/values-it/strings.xml:39:    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
manager/src/main/res/values-it/strings.xml-40-    <string name="home_root_title">Avvia (per dispositivi rootati)</string>
manager/src/main/res/values-it/strings.xml-41-    <string name="home_adb_button_view_command">Visualizza comando</string>
manager/src/main/res/values-it/strings.xml-42-    <string name="dialog_adb_discovery">Ricerca del servizio di Debug Wireless</string>
manager/src/main/res/values-it/strings.xml-43-    <string name="dialog_adb_invalid_port">La porta è un numero intero compreso tra 1 e 65535.</string>
manager/src/main/res/values-it/strings.xml-44-    <string name="dialog_wireless_adb_not_enabled">Il debug wireless non è abilitato.
manager/src/main/res/values-it/strings.xml-45-\nNota, per versioni precedenti ad Android 11, per abilitare il debug wireless, è necessaria la connessione al computer.</string>
manager/src/main/res/values-it/strings.xml:46:    <string name="dialog_adb_pairing_message">Inizia l\'accoppiamento con i seguenti passaggi: \"Opzioni sviluppatore\" - \"Debug wireless\" - \"Accoppiamento del dispositivo tramite codice di associazione\".
manager/src/main/res/values-it/strings.xml-47-\n
manager/src/main/res/values-it/strings.xml-48-\nDopo l\'avvio del processo di accoppiamento, potrai inserire il codice.</string>
manager/src/main/res/values-it/strings.xml-49-    <string name="notification_settings">Opzioni di notifica</string>
manager/src/main/res/values-it/strings.xml:50:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Alcuni sistemi (come MIUI) non consentono alle app di accedere alla rete quando queste non sono visibili, anche se l\'app utilizza il servizio in primo piano come standard. Disattiva le funzioni di ottimizzazione della batteria per Shizuku su tali sistemi.</string>
manager/src/main/res/values-it/strings.xml:51:    <string name="adb_pairing_tutorial_content_miui_2">In caso contrario, potresti non essere in grado di inserire il codice di accoppiamento dalla notifica.</string>
manager/src/main/res/values-it/strings.xml-52-    <string name="home_root_description">Inoltre, Shizuku può essere avviato automaticamente all\'avvio. In caso contrario, controlla se il tuo sistema o l\'opzione app esterne hanno limitato Shizuku.&lt;br&gt;Puoi fare riferimento a %s.</string>
manager/src/main/res/values-it/strings.xml-53-    <string name="home_root_button_start">Avvia</string>
manager/src/main/res/values-it/strings.xml-54-    <string name="home_root_description_sui">Se stai usando Magisk, puoi provare %1$s. Per gli utenti root, alla fine sostituirà Shizuku. Nota, le applicazioni esistenti devono essere leggermente modificate per poter usare %2$s.</string>
manager/src/main/res/values-it/strings.xml-55-    <string name="home_root_button_restart">Riavvia</string>
manager/src/main/res/values-it/strings.xml-56-    <string name="home_app_management_title">Gestione dell\'applicazione</string>
manager/src/main/res/values-it/strings.xml:57:    <string name="adb_pairing_tutorial_content_network">Shizuku ha bisogno di accedere alla rete locale. È controllato dal permesso di rete.</string>
manager/src/main/res/values-it/strings.xml-58-    <string name="terminal_tutorial_1">Per primo, esporta i files ovunque tu voglia, %1$s e %2$s.</string>
manager/src/main/res/values-it/strings.xml-59-    <string name="terminal_export_files">Esporta files</string>
manager/src/main/res/values-it/strings.xml-60-    <string name="terminal_tutorial_2">Poi usa un qualsiasi editore testi per aprire e modificare %1$s.</string>
manager/src/main/res/values-it/strings.xml-61-    <string name="terminal_tutorial_1_description">Se esistono files con lo stesso nome nella cartella selezionata, saranno cancellati.
manager/src/main/res/values-it/strings.xml-62-\n
manager/src/main/res/values-it/strings.xml-63-\nLa funzione di esportazione usa SAF (Storage Access Framework). Si segnala che MIUI impedisce la funzione SAF. Se utilizzate MIUI, dovrete probabilmente estrarre il file dall\'apk Shizuku o scaricarlo da GitHub.</string>
manager/src/main/res/values-it/strings.xml-64-    <string name="home_terminal_description">Esegui comandi attraverso Shizuku nelle apps terminale che desiderate</string>
manager/src/main/res/values-it/strings.xml:65:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-it/strings.xml-66-        <item quantity="one">%d applicazione autorizzata</item>
manager/src/main/res/values-it/strings.xml-67-        <item quantity="many">%d applicazioni autorizzate</item>
manager/src/main/res/values-it/strings.xml-68-        <item quantity="other">%d applicazioni autorizzate</item>
manager/src/main/res/values-it/strings.xml-69-    </plurals>
manager/src/main/res/values-it/strings.xml:70:    <string name="home_app_management_view_authorized_apps">Premere per gestire le app autorizzate</string>
manager/src/main/res/values-it/strings.xml-71-    <string name="app_management_dialog_adb_is_limited_title">Il permesso di adb è limitato</string>
manager/src/main/res/values-it/strings.xml-72-    <string name="app_management_dialog_adb_is_limited_message">È molto probabile che il fabbricante del tuo dispositivo limiti i permessi di adb.&lt;p&gt;Ci potrebbe essere una soluzione per il vostro dispositivo in &lt;b&gt;&lt;a href=\"%1$s\"&gt;questo documento&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-it/strings.xml-73-    <string name="app_management_item_summary_requires_root">* richiede Shizuku in modalità root</string>
manager/src/main/res/values-it/strings.xml-74-    <string name="home_learn_more_title">Impara Shizuku</string>
--
manager/src/main/res/values-it/strings.xml-77-    <string name="translation_contributors">Dany-coder778, xDonatello, cladiotto</string>
manager/src/main/res/values-it/strings.xml-78-    <string name="action_stop">Interrompi Shizuku</string>
manager/src/main/res/values-it/strings.xml-79-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; ha il supporto al Shizuku moderno, ma sta richiedendo Shizuku legacy. Questo potrebbe essere perché Shizuku non è in esecuzione, controlla nell\'app Shizuku.&lt;p&gt;Shizuku legacy è stato deprecato a marzo 2019.</string>
manager/src/main/res/values-it/strings.xml-80-    <string name="dialog_requesting_legacy_button_open_shizuku">Apri Shizuku</string>
manager/src/main/res/values-it/strings.xml:81:    <string name="adb_pairing_tutorial_content_left_is_clickable">Tieni presente che la parte a sinistra dell\'opzione \"Debug wireless\" è selezionabile, toccandola si aprirà una nuova pagina. Solo la pressione dell\'interruttore a destra non è corretta.</string>
manager/src/main/res/values-it/strings.xml-82-    <string name="settings_title">Impostazioni</string>
manager/src/main/res/values-it/strings.xml-83-    <string name="settings_language">Lingua</string>
manager/src/main/res/values-it/strings.xml-84-    <string name="settings_black_night_theme_summary">Usa il tema nero puro se la modalità notte è abilitata</string>
manager/src/main/res/values-it/strings.xml-85-    <string name="settings_translation">Partecipa alla traduzione</string>
--
manager/src/main/res/values-it/strings.xml-91-    <string name="dialog_requesting_legacy_title">%1$s sta richiedendo Shizuku legacy</string>
manager/src/main/res/values-it/strings.xml-92-    <string name="permission_warning_template">Consentire a <b>%1$s</b> di %2$s\?</string>
manager/src/main/res/values-it/strings.xml-93-    <string name="toast_copied_to_clipboard_with_text"><b>%s</b> è stato copiato negli appunti.</string>
manager/src/main/res/values-it/strings.xml-94-    <string name="rish_description">Con %1$s, in qualsiasi app terminale, puoi connetterti e interagire con la shell eseguita da Shizuku. &lt;p&gt;Per info sull\'utilizzo dettagliato di %1$s, tocca per visualizzare il documento.</string>
manager/src/main/res/values-it/strings.xml:95:    <string name="notification_adb_pairing_searching_for_service_title">Ricerca del servizio di accoppiamento</string>
manager/src/main/res/values-it/strings.xml-96-    <string name="terminal_tutorial_2_description">Ad esempio, se vuoi utilizzare Shizuku in %1$s, devi sostituire %2$s con %3$s (%4$s è il nome del pacchetto di %1$s).</string>
manager/src/main/res/values-it/strings.xml-97-    <string name="terminal_tutorial_3">Infine, sposta i file in un punto in cui l\'app del terminale può accedere, così sarai in grado di utilizzare %1$s per eseguire comandi tramite Shizuku.</string>
manager/src/main/res/values-it/strings.xml-98-    <string name="terminal_tutorial_3_description">Alcuni suggerimenti: concedi il permesso di esecuzione a %1$s e aggiungilo a %2$s, così potrai utilizzare %1$s direttamente.</string>
manager/src/main/res/values-it/strings.xml-99-    <string name="settings_user_interface">Aspetto</string>
--
manager/src/main/res/values-it/strings.xml-109-    <string name="dialog_stop_message">Il servizio Shizuku verrà interrotto.</string>
manager/src/main/res/values-it/strings.xml-110-    <string name="notification_service_start_failed">Avvio del servizio Shizuku non riuscito.</string>
manager/src/main/res/values-it/strings.xml-111-    <string name="notification_service_start_no_root">Impossibile richiedere i permessi di root.</string>
manager/src/main/res/values-it/strings.xml-112-    <string name="notification_working">Esecuzione…</string>
manager/src/main/res/values-it/strings.xml:113:    <string name="notification_adb_pairing_succeed_text">Ora puoi avviare il servizio Shizuku.</string>
manager/src/main/res/values-it/strings.xml:114:    <string name="notification_adb_pairing_retry">Riprova</string>
manager/src/main/res/values-it/strings.xml-115-    <string name="permission_label">accesso Shizuku</string>
manager/src/main/res/values-it/strings.xml-116-    <string name="permission_description">Consenti all\'app di usare Shizuku.</string>
manager/src/main/res/values-it/strings.xml-117-    <string name="grant_dialog_button_deny">Nega</string>
manager/src/main/res/values-it/strings.xml-118-    <string name="starter">Accensione</string>
manager/src/main/res/values-it/strings.xml:119:    <string name="notification_channel_adb_pairing">Accoppiamento debug wireless</string>
manager/src/main/res/values-it/strings.xml:120:    <string name="notification_adb_pairing_input_paring_code">Inserire codice di associazione</string>
manager/src/main/res/values-it/strings.xml:121:    <string name="notification_adb_pairing_service_found_title">Servizio di accoppiamento trovato</string>
manager/src/main/res/values-it/strings.xml:122:    <string name="notification_adb_pairing_stop_searching">Interrompi la ricerca</string>
manager/src/main/res/values-it/strings.xml:123:    <string name="notification_adb_pairing_working_title">Accoppiamento in corso</string>
manager/src/main/res/values-it/strings.xml:124:    <string name="notification_adb_pairing_succeed_title">Accoppiato con successo</string>
manager/src/main/res/values-it/strings.xml:125:    <string name="notification_adb_pairing_failed_title">Accoppiamento non riuscito</string>
manager/src/main/res/values-it/strings.xml-126-    <string name="start_with_root_failed">Impossibile avviare il servizio poiché i permessi di root non sono stati concessi o questo dispositivo non è rootato.</string>
manager/src/main/res/values-it/strings.xml-127-    <string name="dialog_cannot_open_browser_title">Impossibile avviare il browser</string>
manager/src/main/res/values-it/strings.xml-128-    <string name="dialog_legacy_not_support_title">%1$s non supporta il moderno Shizuku</string>
manager/src/main/res/values-it/strings.xml-129-    <string name="dialog_legacy_not_support_message">Shizuku legacy è stato deprecato a marzo 2019. Inoltre, Shizuku legacy non funziona sui sistemi Android più recenti.&lt;p&gt;Chiedi allo sviluppatore&lt;b&gt;%1$s&lt;/b&gt; di aggiornare.</string>
--
manager/src/main/res/values-es-rCL/strings.xml-12-    <string name="home_status_service_is_running">%1$s está activo</string>
manager/src/main/res/values-es-rCL/strings.xml-13-    <string name="dialog_requesting_legacy_button_open_shizuku">Abrir Shizuku</string>
manager/src/main/res/values-es-rCL/strings.xml-14-    <string name="action_about">Acerca de</string>
manager/src/main/res/values-es-rCL/strings.xml-15-    <string name="development_settings">Opciones de desarrollador</string>
manager/src/main/res/values-es-rCL/strings.xml:16:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
manager/src/main/res/values-es-rCL/strings.xml:17:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
manager/src/main/res/values-es-rCL/strings.xml-18-    <string name="dialog_adb_invalid_port">El puerto es un número entero comprendido entre 1 y 65535.</string>
manager/src/main/res/values-es-rCL/strings.xml-19-    <string name="dialog_adb_port">Puerto</string>
manager/src/main/res/values-es-rCL/strings.xml-20-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
manager/src/main/res/values-es-rCL/strings.xml-21-    <string name="home_adb_title">Empiece por conectarse a su computador</string>
--
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml:2:<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml:3:    android:description="@string/wireless_adb_accessibility_description"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-4-    android:packageNames="com.android.settings"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml:5:    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml:6:    android:accessibilityFeedbackType="feedbackGeneric"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-7-    android:notificationTimeout="100"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-8-    android:canRetrieveWindowContent="true"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-9-    android:canPerformGestures="true" />
--
manager/src/main/res/values-pt/strings.xml-18-    <string name="grant_dialog_button_allow_always">Permitir o tempo todo</string>
manager/src/main/res/values-pt/strings.xml-19-    <string name="permission_warning_template">Permitir <b>%1$s</b> a %2$s\?</string>
manager/src/main/res/values-pt/strings.xml-20-    <string name="permission_description">Permita que o aplicativo use o Shizuku.</string>
manager/src/main/res/values-pt/strings.xml-21-    <string name="permission_label">Acessar Shizuku</string>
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
manager/src/main/res/values-pt/strings.xml-32-    <string name="notification_working">Trabalhando…</string>
manager/src/main/res/values-pt/strings.xml-33-    <string name="notification_service_start_no_root">Falha ao solicitar permissão de root.</string>
manager/src/main/res/values-pt/strings.xml-34-    <string name="notification_service_start_failed">Falha ao iniciar o serviço Shizuku.</string>
manager/src/main/res/values-pt/strings.xml-35-    <string name="notification_service_starting">O serviço de Shizuku está começando…</string>
--
manager/src/main/res/values-pt/strings.xml-63-    <string name="app_management_dialog_adb_is_limited_message">É altamente possível que o fabricante do seu dispositivo limite a permissão do adb.&lt;p&gt;Pode haver uma solução para o seu sistema &lt;b&gt;&lt;a href=\"%1$s\"&gt;neste documento&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-pt/strings.xml-64-    <string name="app_management_dialog_adb_is_limited_title">A permissão do adb é limitada</string>
manager/src/main/res/values-pt/strings.xml-65-    <string name="home_learn_more_description">Aprenda a desenvolver com Shizuku</string>
manager/src/main/res/values-pt/strings.xml-66-    <string name="home_learn_more_title">Aprender sobre Shizuku</string>
manager/src/main/res/values-pt/strings.xml:67:    <string name="home_app_management_view_authorized_apps">Toque para gerenciar aplicativos autorizados</string>
manager/src/main/res/values-pt/strings.xml:68:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-pt/strings.xml-69-        <item quantity="one">%d aplicativo autorizado</item>
manager/src/main/res/values-pt/strings.xml-70-        <item quantity="many">%d aplicativos autorizados</item>
manager/src/main/res/values-pt/strings.xml-71-        <item quantity="other">%d aplicativos autorizados</item>
manager/src/main/res/values-pt/strings.xml-72-    </plurals>
--
manager/src/main/res/values-pt/strings.xml-75-    <string name="home_root_button_start">Iniciar</string>
manager/src/main/res/values-pt/strings.xml-76-    <string name="home_root_description_sui">Se você estiver usando Magisk, você pode tentar %1$s. Para usuários root, ele substituirá o Shizuku. Observe que os aplicativos existentes precisam mudar um pouco para usar %2$s.</string>
manager/src/main/res/values-pt/strings.xml-77-    <string name="home_root_description">Além disso, o Shizuku pode ser iniciado automaticamente na inicialização. Caso contrário, verifique se o seu sistema ou ferramentas de terceiros restringiram o Shizuku.&lt;br&gt;Você pode consultar %s.</string>
manager/src/main/res/values-pt/strings.xml-78-    <string name="home_root_title">Iniciar (para dispositivos com root)</string>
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
manager/src/main/res/values-pt/strings.xml-90-    <string name="notification_settings">Opções de notificação</string>
manager/src/main/res/values-pt/strings.xml-91-    <string name="development_settings">Opções do desenvolvedor</string>
manager/src/main/res/values-pt/strings.xml-92-    <string name="adb_pair_required">Por favor, passe primeiro pela etapa de emparelhamento.</string>
manager/src/main/res/values-pt/strings.xml-93-    <string name="adb_error_key_store">Não é possível gerar a chave para depuração sem fio.
manager/src/main/res/values-pt/strings.xml-94-\nIsso pode ser porque o mecanismo KeyStore deste dispositivo está quebrado.</string>
manager/src/main/res/values-pt/strings.xml:95:    <string name="adb_pairing_requires_multi_window_reason">O sistema requer a caixa de diálogo de emparelhamento sempre visível, usando o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
manager/src/main/res/values-pt/strings.xml:96:    <string name="adb_pairing_requires_multi_window">Por favor, entre primeiro no modo de tela dividida (várias janelas).</string>
manager/src/main/res/values-pt/strings.xml:97:    <string name="dialog_adb_pairing_message">Inicie o emparelhamento seguindo as seguintes etapas: \"Opções do desenvolvedor\" - \"Depuração sem fio\" - \"Emparelhando o dispositivo usando o código de emparelhamento\".
manager/src/main/res/values-pt/strings.xml-98-\n
manager/src/main/res/values-pt/strings.xml-99-\nApós o início do processo de emparelhamento, você poderá inserir o código de emparelhamento.</string>
manager/src/main/res/values-pt/strings.xml-100-    <string name="dialog_wireless_adb_not_enabled">A depuração sem fio não está habilitada.
manager/src/main/res/values-pt/strings.xml-101-\nObserve que, antes do Android 11, para habilitar a depuração sem fio, a conexão com o computador é obrigatória.</string>
manager/src/main/res/values-pt/strings.xml-102-    <string name="cannot_connect_port">Não é possível conectar ao serviço de depuração sem fio.</string>
manager/src/main/res/values-pt/strings.xml-103-    <string name="paring_code_is_wrong">O código de emparelhamento está errado.</string>
manager/src/main/res/values-pt/strings.xml:104:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
manager/src/main/res/values-pt/strings.xml:105:    <string name="dialog_adb_pairing_discovery">Procurando serviço de pareamento</string>
manager/src/main/res/values-pt/strings.xml:106:    <string name="dialog_adb_pairing_title">Emparelhar com dispositivo</string>
manager/src/main/res/values-pt/strings.xml:107:    <string name="adb_pairing">Emparelhamento</string>
manager/src/main/res/values-pt/strings.xml-108-    <string name="dialog_adb_invalid_port">Porta é um número inteiro que varia de 1 a 65535.</string>
manager/src/main/res/values-pt/strings.xml-109-    <string name="dialog_adb_port">Porta</string>
manager/src/main/res/values-pt/strings.xml-110-    <string name="dialog_adb_discovery_message">Ative \"Depuração sem fio\" em \"Opções do desenvolvedor\". A \"depuração sem fio\" é desabilitada automaticamente quando a rede muda.
manager/src/main/res/values-pt/strings.xml-111-\n
--
manager/src/main/res/values-ro/strings.xml-14-    <string name="home_wireless_adb_view_guide_button">Ghidul pas cu pas</string>
manager/src/main/res/values-ro/strings.xml-15-    <string name="dialog_adb_discovery">Se caută serviciul de depanare fără fir</string>
manager/src/main/res/values-ro/strings.xml-16-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-ro/strings.xml-17-    <string name="dialog_adb_invalid_port">Portul este un număr întreg cuprins între 1 și 65535.</string>
manager/src/main/res/values-ro/strings.xml:18:    <string name="dialog_adb_pairing_title">Asociază cu dispozitivul</string>
manager/src/main/res/values-ro/strings.xml:19:    <string name="dialog_adb_pairing_discovery">Se caută serviciul de asociere</string>
manager/src/main/res/values-ro/strings.xml-20-    <string name="paring_code_is_wrong">Codul de asociere este greșit.</string>
manager/src/main/res/values-ro/strings.xml:21:    <string name="dialog_adb_pairing_paring_code">Cod de asociere</string>
manager/src/main/res/values-ro/strings.xml:22:    <string name="adb_pairing">Asociere</string>
manager/src/main/res/values-ro/strings.xml-23-    <string name="cannot_connect_port">Nu se poate conecta la serviciul de depanare wireless.</string>
manager/src/main/res/values-ro/strings.xml-24-    <string name="adb_error_key_store">Nu se poate genera cheia pentru depanarea wireless.
manager/src/main/res/values-ro/strings.xml-25-\nAcest lucru se poate datora faptului că mecanismul KeyStore al acestui dispozitiv este defect.</string>
manager/src/main/res/values-ro/strings.xml-26-    <string name="adb_pair_required">Parcurge mai întâi procesul de asociere.</string>
manager/src/main/res/values-ro/strings.xml-27-    <string name="development_settings">Opțiuni dezvoltator</string>
manager/src/main/res/values-ro/strings.xml-28-    <string name="notification_settings">Opțiuni de notificare</string>
manager/src/main/res/values-ro/strings.xml:29:    <string name="adb_pairing_tutorial_title">Asociază Shizuku cu acest dispozitiv</string>
manager/src/main/res/values-ro/strings.xml:30:    <string name="adb_pairing_tutorial_content_notification">O notificare de la Shizuku te va ajuta să finalizezi asocierea.</string>
manager/src/main/res/values-ro/strings.xml:31:    <string name="adb_pairing_tutorial_content_miui">Este posibil ca utilizatorii MIUI să fie nevoiți să schimbe stilul de notificare la „Android” în „Notificări” - „Panou de notificare” în setările sistemului.</string>
manager/src/main/res/values-ro/strings.xml:32:    <string name="adb_pairing_tutorial_content_miui_2">În caz contrar, este posibil să nu poți introduce codul de asociere din notificare.</string>
manager/src/main/res/values-ro/strings.xml:33:    <string name="adb_pairing_tutorial_content_finish">Înapoi la Shizuku și pornește Shizuku.</string>
manager/src/main/res/values-ro/strings.xml:34:    <string name="adb_pairing_tutorial_content_network">Shizuku trebuie să acceseze rețeaua locală. Este controlat de permisiunea de rețea.</string>
manager/src/main/res/values-ro/strings.xml-35-    <string name="home_root_title">Pornire (pentru dispozitive root-ate)</string>
manager/src/main/res/values-ro/strings.xml-36-    <string name="home_root_description">În plus, Shizuku poate fi pornit automat la pornire. Dacă nu, verifică dacă sistemul sau instrumente terțe au restricționat Shizuku.&lt;br&gt;Poți consulta %s.</string>
manager/src/main/res/values-ro/strings.xml-37-    <string name="home_root_description_sui">Dacă utilizezi Magisk, poți încerca %1$s. Pentru utilizatorii root, acesta va înlocui în cele din urmă Shizuku. Reține că aplicațiile existente trebuie să se modifice puțin pentru a fi utilizate %2$s.</string>
manager/src/main/res/values-ro/strings.xml-38-    <string name="home_root_button_start">Pornire</string>
manager/src/main/res/values-ro/strings.xml-39-    <string name="home_root_button_restart">Repornire</string>
manager/src/main/res/values-ro/strings.xml-40-    <string name="home_app_management_title">Gestionare aplicație</string>
manager/src/main/res/values-ro/strings.xml:41:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-ro/strings.xml-42-        <item quantity="one">%d aplicație autorizată</item>
manager/src/main/res/values-ro/strings.xml-43-        <item quantity="few">%d aplicații autorizate</item>
manager/src/main/res/values-ro/strings.xml-44-        <item quantity="other">%d aplicații autorizate</item>
manager/src/main/res/values-ro/strings.xml-45-    </plurals>
manager/src/main/res/values-ro/strings.xml:46:    <string name="home_app_management_view_authorized_apps">Atinge pentru a gestiona aplicațiile autorizate</string>
manager/src/main/res/values-ro/strings.xml-47-    <string name="home_learn_more_title">Învață Shizuku</string>
manager/src/main/res/values-ro/strings.xml-48-    <string name="app_management_dialog_adb_is_limited_title">Permisiunea adb este limitată</string>
manager/src/main/res/values-ro/strings.xml-49-    <string name="app_management_item_summary_requires_root">* necesită Shizuku să rulează cu root</string>
manager/src/main/res/values-ro/strings.xml-50-    <string name="home_terminal_title">Utilizează Shizuku în aplicații terminale</string>
--
manager/src/main/res/values-ro/strings.xml-71-    <string name="notification_service_starting">Serviciul Shizuku pornește…</string>
manager/src/main/res/values-ro/strings.xml-72-    <string name="notification_service_start_failed">Pornirea serviciului Shizuku a eșuat.</string>
manager/src/main/res/values-ro/strings.xml-73-    <string name="notification_service_start_no_root">Nu s-a putut solicita permisiunea root.</string>
manager/src/main/res/values-ro/strings.xml-74-    <string name="notification_working">Se lucrează…</string>
manager/src/main/res/values-ro/strings.xml:75:    <string name="notification_adb_pairing_input_paring_code">Introdu codul de asociere</string>
manager/src/main/res/values-ro/strings.xml:76:    <string name="notification_adb_pairing_searching_for_service_title">Se caută serviciul de asociere</string>
manager/src/main/res/values-ro/strings.xml:77:    <string name="notification_adb_pairing_service_found_title">S-a găsit serviciul de asociere</string>
manager/src/main/res/values-ro/strings.xml:78:    <string name="notification_adb_pairing_working_title">Asociere în curs</string>
manager/src/main/res/values-ro/strings.xml:79:    <string name="notification_adb_pairing_succeed_title">Asociere reușită</string>
manager/src/main/res/values-ro/strings.xml:80:    <string name="notification_adb_pairing_failed_title">Asocierea eșuată</string>
manager/src/main/res/values-ro/strings.xml:81:    <string name="notification_adb_pairing_retry">Încearcă din nou</string>
manager/src/main/res/values-ro/strings.xml-82-    <string name="permission_label">accesare Shizuku</string>
manager/src/main/res/values-ro/strings.xml-83-    <string name="permission_description">Permite aplicației să folosească Shizuku.</string>
manager/src/main/res/values-ro/strings.xml-84-    <string name="permission_warning_template">Permiți <b>%1$s</b> să %2$s\?</string>
manager/src/main/res/values-ro/strings.xml-85-    <string name="grant_dialog_button_allow_always">Permite tot timpul</string>
--
manager/src/main/res/values-ro/strings.xml-102-\n
manager/src/main/res/values-ro/strings.xml-103-\nReține, nu dezactiva „Opțiuni dezvoltator” sau „Depanare USB”, altfel Shizuku va fi oprit.</string>
manager/src/main/res/values-ro/strings.xml-104-    <string name="dialog_wireless_adb_not_enabled">Depanarea wireless nu este activată.
manager/src/main/res/values-ro/strings.xml-105-\nReține că înainte de Android 11, pentru a activa depanarea wireless, conexiunea la computer este o necesitate.</string>
manager/src/main/res/values-ro/strings.xml:106:    <string name="dialog_adb_pairing_message">Începe asocierea prin următorii pași: „Opțiuni dezvoltator” - „Depanare wireless” - „Asocierea dispozitivului folosind codul de asociere”.
manager/src/main/res/values-ro/strings.xml-107-\n
manager/src/main/res/values-ro/strings.xml-108-\nDupă începerea procesului de asociere, vei putea introduce codul de asociere.</string>
manager/src/main/res/values-ro/strings.xml:109:    <string name="adb_pairing_requires_multi_window">Intră mai întâi în modul ecran divizat (ferestre multiple).</string>
manager/src/main/res/values-ro/strings.xml:110:    <string name="adb_pairing_requires_multi_window_reason">Sistemul necesită dialogul de asociere întotdeauna vizibil, utilizarea modului ecran divizat este singura modalitate de a lăsa această aplicație și dialogul de sistem vizibile în același timp.</string>
manager/src/main/res/values-ro/strings.xml:111:    <string name="adb_pairing_tutorial_content_steps">Accesează „Opțiuni dezvoltator” - „Depanare wireless”. Atinge „Asociere dispozitiv cu codul de asociere”, vei vedea un cod din șase cifre.</string>
manager/src/main/res/values-ro/strings.xml:112:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introdu codul în notificare pentru a finaliza asocierea.</string>
manager/src/main/res/values-ro/strings.xml:113:    <string name="adb_pairing_tutorial_content_notification_blocked">Procesul de asociere necesită să interacționarea cu o notificare de la Shizuku. Permite lui Shizuku să afișeze notificări.</string>
manager/src/main/res/values-ro/strings.xml:114:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Unele sisteme (cum ar fi MIUI) nu permit aplicațiilor să acceseze rețeaua atunci când nu sunt vizibile, chiar dacă aplicația folosește serviciul din prim-plan ca standard. Dezactivarea funcțiilor de optimizare a bateriei pentru Shizuku pe astfel de sisteme este necesară.</string>
manager/src/main/res/values-ro/strings.xml-115-    <string name="home_learn_more_description">Află cum să dezvolți cu Shizuku</string>
manager/src/main/res/values-ro/strings.xml-116-    <string name="app_management_dialog_adb_is_limited_message">Este foarte posibil ca producătorul dispozitivului să limiteze permisiunea adb.&lt;p&gt;Este posibil să existe o soluție pentru acest sistem în &lt;b&gt;&lt;a href=\"%1$s\"&gt;acest document&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-ro/strings.xml-117-    <string name="terminal_tutorial_1_description">Dacă există fișiere cu același nume în dosarul selectat, acestea vor fi șterse.
manager/src/main/res/values-ro/strings.xml-118-\n
--
manager/src/main/res/values-ro/strings.xml-121-    <string name="terminal_tutorial_3_description">Câteva sfaturi: acordă permisiunea de execuție pentru %1$s și adaugă la %2$s, vei putea folosi %1$s direct.</string>
manager/src/main/res/values-ro/strings.xml-122-    <string name="rish_description">Cu %1$s, în orice aplicație de terminal, vei putea conecta și interacționa cu shell-urile rulate de Shizuku. &lt;p&gt;Despre utilizarea detaliată %1$s, atinge pentru a vizualiza documentul.</string>
manager/src/main/res/values-ro/strings.xml-123-    <string name="settings_translation_contributors">Colaboratori de traduceri</string>
manager/src/main/res/values-ro/strings.xml-124-    <string name="settings_start_on_boot_summary">Pentru dispozitivele root-ate, Shizuku poate porni automat la pornire</string>
manager/src/main/res/values-ro/strings.xml:125:    <string name="notification_channel_adb_pairing">Asociere prin depanare fără fir</string>
manager/src/main/res/values-ro/strings.xml:126:    <string name="notification_adb_pairing_stop_searching">Oprire căutare</string>
manager/src/main/res/values-ro/strings.xml:127:    <string name="notification_adb_pairing_succeed_text">Poți porni serviciul Shizuku acum.</string>
manager/src/main/res/values-ro/strings.xml-128-    <string name="start_with_root_failed">Nu se poate porni serviciul deoarece permisiunea root nu este acordată sau acest dispozitiv nu este root-at.</string>
manager/src/main/res/values-ro/strings.xml:129:    <string name="adb_pairing_tutorial_content_left_is_clickable">Reține că partea din stânga a opțiunii \"Depanare fără fir\" este click-abilă, apăsarea acesteia va deschide o pagina nouă. Este incorect să pornești doar comutatorul din dreapta.</string>
manager/src/main/res/values-ro/strings.xml-130-    <string name="home_app_management_empty">Aplicațiile care au solicitat sau au declarat Shizuku se vor afișa aici.</string>
manager/src/main/res/values-ro/strings.xml-131-    <string name="home_adb_is_limited_description">Producătorul dispozitivului are permisiuni adb limitate, iar aplicațiile care folosesc Shizuku nu vor funcționa corect. 
manager/src/main/res/values-ro/strings.xml-132-\n
manager/src/main/res/values-ro/strings.xml-133-\nDe obicei, această limitare poate fi ridicată prin ajustarea unor opțiuni din „Opțiuni pentru dezvoltatori”. Citește ajutorul pentru detalii despre cum să faci acest lucru.
--
manager/src/main/res/values-ru/strings.xml-34-    <string name="app_management_dialog_adb_is_limited_message">Возможно, что производитель вашего устройства ограничивает доступ к adb.&lt;p&gt;Решение для вашей системы может быть описано &lt;b&gt;&lt;a href=\"%1$s\"&gt;здесь&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-ru/strings.xml-35-    <string name="app_management_dialog_adb_is_limited_title">Доступ к adb ограничен</string>
manager/src/main/res/values-ru/strings.xml-36-    <string name="home_learn_more_description">Узнайте, как начать разрабатывать с Shizuku</string>
manager/src/main/res/values-ru/strings.xml-37-    <string name="home_learn_more_title">Узнать больше о Shizuku</string>
manager/src/main/res/values-ru/strings.xml:38:    <string name="home_app_management_view_authorized_apps">Нажмите для управления списком допущенных приложений</string>
manager/src/main/res/values-ru/strings.xml:39:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-ru/strings.xml-40-        <item quantity="one">Доступно для %d приложения</item>
manager/src/main/res/values-ru/strings.xml-41-        <item quantity="few">Доступно для %d приложений</item>
manager/src/main/res/values-ru/strings.xml-42-        <item quantity="many">Доступно для %d приложений</item>
manager/src/main/res/values-ru/strings.xml-43-        <item quantity="other">Доступно для %d приложений</item>
--
manager/src/main/res/values-ru/strings.xml-50-    <string name="development_settings">Параметры разработчика</string>
manager/src/main/res/values-ru/strings.xml-51-    <string name="adb_pair_required">Пожалуйста, сперва пройдите процедуру сопряжения.</string>
manager/src/main/res/values-ru/strings.xml-52-    <string name="adb_error_key_store">Не удалось сгенерировать ключ для отладки по Wi-Fi.
manager/src/main/res/values-ru/strings.xml-53-\nВозможно, что механизм KeyStore у данного устройства нерабочий.</string>
manager/src/main/res/values-ru/strings.xml:54:    <string name="adb_pairing_requires_multi_window_reason">Системе нужно постоянно видеть диалоговое окно сопряжения, и многооконный режим – это единственный способ вывести на экран и это приложение, и системное окно одновременно.</string>
manager/src/main/res/values-ru/strings.xml:55:    <string name="adb_pairing_requires_multi_window">Пожалуйста, сначала активируйте режим разделения экрана (многооконный режим).</string>
manager/src/main/res/values-ru/strings.xml:56:    <string name="dialog_adb_pairing_message">Пожалуйста, для подключения выполните следующие шаги: «Для разработчиков» – «Отладка по Wi-Fi» – «Подключиться к устройству, используя код».
manager/src/main/res/values-ru/strings.xml-57-\n
manager/src/main/res/values-ru/strings.xml-58-\nПосле начала процесса вы сможете ввести код подключения.</string>
manager/src/main/res/values-ru/strings.xml-59-    <string name="dialog_wireless_adb_not_enabled">Отладка по Wi-Fi не включена.
manager/src/main/res/values-ru/strings.xml-60-\nВнимание: на системах старше Android 11 для включения этой отладки необходимо соединение с компьютером.</string>
manager/src/main/res/values-ru/strings.xml-61-    <string name="cannot_connect_port">Не удается подключиться к службе отладки по Wi-Fi.</string>
manager/src/main/res/values-ru/strings.xml-62-    <string name="paring_code_is_wrong">Неверный код сопряжения.</string>
manager/src/main/res/values-ru/strings.xml:63:    <string name="dialog_adb_pairing_paring_code">Код сопряжения</string>
manager/src/main/res/values-ru/strings.xml:64:    <string name="dialog_adb_pairing_discovery">Поиск службы соединения</string>
manager/src/main/res/values-ru/strings.xml:65:    <string name="dialog_adb_pairing_title">Сопряжение с устройством</string>
manager/src/main/res/values-ru/strings.xml:66:    <string name="adb_pairing">Сопряжение</string>
manager/src/main/res/values-ru/strings.xml-67-    <string name="dialog_adb_invalid_port">Порт – это целое число в диапазоне от 1 до 65535.</string>
manager/src/main/res/values-ru/strings.xml-68-    <string name="dialog_adb_port">Порт</string>
manager/src/main/res/values-ru/strings.xml-69-    <string name="dialog_adb_discovery_message">Пожалуйста, включите пункт «Отладка по Wi-Fi» в меню «Для разработчиков». «Отладка по Wi-Fi» автоматически отключается при изменении сети.
manager/src/main/res/values-ru/strings.xml-70-\n
--
manager/src/main/res/values-ru/strings.xml-101-    <string name="terminal_tutorial_1">Сначала экспортируйте файлы в любое место на свое усмотрение. Там появятся два файла: %1$s и %2$s.</string>
manager/src/main/res/values-ru/strings.xml-102-    <string name="home_terminal_description">Запуск команд через Shizuku прямиком из любимых приложений-терминалов</string>
manager/src/main/res/values-ru/strings.xml-103-    <string name="home_terminal_title">Применение Shizuku в эмуляторах терминала</string>
manager/src/main/res/values-ru/strings.xml-104-    <string name="home_wireless_adb_description">На Android 11 или выше Вы можете включить отладку по Wi-Fi без дополнительного ПО, без подключения к компьютеру. Пожалуйста, сперва просмотрите инструкцию</string>
manager/src/main/res/values-ru/strings.xml:105:    <string name="adb_pairing_tutorial_content_miui">На оболочке MIUI может потребоваться сменить параметр в пункте системных настроек «Уведомления» – «Стиль уведомлений» на «Android».</string>
manager/src/main/res/values-ru/strings.xml:106:    <string name="adb_pairing_tutorial_content_steps">Перейдите в «Параметры разработчика» – «Отладка по Wi-Fi». Нажмите на «Сопряжение устройства с помощью кода сопряжения» и увидите шестизначный код.</string>
manager/src/main/res/values-ru/strings.xml:107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введите код в уведомление для завершения процедуры сопряжения.</string>
manager/src/main/res/values-ru/strings.xml:108:    <string name="adb_pairing_tutorial_content_notification">Уведомление от Shizuku поможет завершить процедуру сопряжения.</string>
manager/src/main/res/values-ru/strings.xml-109-    <string name="rish_description">Посредством %1$s из любого приложения-терминала можно подключаться и взаимодействовать с shell, запущенной Shizuku. &lt;p&gt;Нажмите здесь для просмотра инструкции по работе с %1$s.</string>
manager/src/main/res/values-ru/strings.xml:110:    <string name="notification_adb_pairing_working_title">Выполняется сопряжение</string>
manager/src/main/res/values-ru/strings.xml:111:    <string name="notification_adb_pairing_succeed_title">Сопряжение выполнено</string>
manager/src/main/res/values-ru/strings.xml:112:    <string name="notification_adb_pairing_succeed_text">Теперь можете запустить службу Shizuku.</string>
manager/src/main/res/values-ru/strings.xml:113:    <string name="notification_adb_pairing_failed_title">Не удалось выполнить сопряжение</string>
manager/src/main/res/values-ru/strings.xml:114:    <string name="notification_adb_pairing_retry">Повторить попытку</string>
manager/src/main/res/values-ru/strings.xml:115:    <string name="adb_pairing_tutorial_title">Сопряжение Shizuku с вашим устройством</string>
manager/src/main/res/values-ru/strings.xml-116-    <string name="home_wireless_adb_description_pre_11">"Для отладки по Wi-Fi в Android до 11 версии  потребуется соединения с компьютером."</string>
manager/src/main/res/values-ru/strings.xml-117-    <string name="home_wireless_adb_view_guide_button">Пошаговая инструкция</string>
manager/src/main/res/values-ru/strings.xml-118-    <string name="notification_settings">Настройки уведомлений</string>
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
manager/src/main/res/values-ru/strings.xml-129-    <string name="settings_use_system_color">Палитра цветов из системы</string>
manager/src/main/res/values-ru/strings.xml:130:    <string name="adb_pairing_tutorial_content_left_is_clickable">Обратите внимание, что левая часть опции \"Беспроводная отладка\" является кликабельной, нажатие на нее открывает новую страницу. Нажатие только на переключатель (справа) является неправильным.</string>
manager/src/main/res/values-ru/strings.xml-131-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Попробуй выключить и снова включить \"Отладка по Wi-Fi\", если поиск продолжается.</string>
manager/src/main/res/values-ru/strings.xml-132-    <string name="home_app_management_empty">Приложения, которые запросили или задекларировали использование Shizuku будут отображаться здесь.</string>
manager/src/main/res/values-ru/strings.xml-133-    <string name="home_adb_is_limited_description">Производитель вашего устройства ограничил права ADB, приложения использующие Shizuku будут работать не корректно.
manager/src/main/res/values-ru/strings.xml-134-\n
--
manager/src/main/res/values-zh-rTW/strings.xml-20-    <string name="dialog_legacy_not_support_message">舊式 Shizuku 已於 2019 年 3 月被棄用。此外，舊式 Shizuku 無法在較新版本的 Android 系統上工作。&lt;p&gt;請要求 &lt;b&gt;%1$s&lt;/b&gt; 的開發人員進行更新。</string>
manager/src/main/res/values-zh-rTW/strings.xml-21-    <string name="dialog_requesting_legacy_title">%1$s 正在要求舊版 Shizuku</string>
manager/src/main/res/values-zh-rTW/strings.xml-22-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; 支援現代 Shizuku，但它正在要求舊版 Shizuku。這可能是因為 Shizuku 未在執行，請在 Shizuku 應用程式內檢查。&lt;p&gt;舊版 Shizuku 已於 2019 年 3 月被棄用。</string>
manager/src/main/res/values-zh-rTW/strings.xml-23-    <string name="home_app_management_title">應用程式管理</string>
manager/src/main/res/values-zh-rTW/strings.xml:24:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-zh-rTW/strings.xml-25-        <item quantity="other">已授權 %d 個應用程式</item>
manager/src/main/res/values-zh-rTW/strings.xml-26-    </plurals>
manager/src/main/res/values-zh-rTW/strings.xml:27:    <string name="home_app_management_view_authorized_apps">輕觸以管理已授權的應用程式</string>
manager/src/main/res/values-zh-rTW/strings.xml-28-    <string name="toast_copied_to_clipboard">%s
manager/src/main/res/values-zh-rTW/strings.xml-29-\n已複製到剪貼簿。</string>
manager/src/main/res/values-zh-rTW/strings.xml-30-    <string name="dialog_requesting_legacy_button_open_shizuku">開啟 Shizuku</string>
manager/src/main/res/values-zh-rTW/strings.xml-31-    <string name="action_about">關於</string>
--
manager/src/main/res/values-zh-rTW/strings.xml-56-    <string name="settings_translation_summary">協助我們將 %s 翻譯至您的語言</string>
manager/src/main/res/values-zh-rTW/strings.xml-57-    <string name="dialog_stop_message">Shizuku 服務將被停止。</string>
manager/src/main/res/values-zh-rTW/strings.xml-58-    <string name="dialog_adb_port">通訊埠</string>
manager/src/main/res/values-zh-rTW/strings.xml-59-    <string name="dialog_adb_invalid_port">通訊埠是一個 1 至 65535 的整數。</string>
manager/src/main/res/values-zh-rTW/strings.xml:60:    <string name="dialog_adb_pairing_paring_code">配對碼</string>
manager/src/main/res/values-zh-rTW/strings.xml-61-    <string name="home_wireless_adb_title">透過無線偵錯啟動</string>
manager/src/main/res/values-zh-rTW/strings.xml-62-    <string name="home_wireless_adb_description">在 Android 11 或更高版本上，您可以直接從您的裝置啟用無線偵錯並啟動 Shizuku，無須與電腦連線。&lt;p&gt;請先檢視分步驟指南。</string>
manager/src/main/res/values-zh-rTW/strings.xml:63:    <string name="dialog_adb_pairing_title">與裝置配對</string>
manager/src/main/res/values-zh-rTW/strings.xml-64-    <string name="paring_code_is_wrong">配對碼錯誤。</string>
manager/src/main/res/values-zh-rTW/strings.xml-65-    <string name="cannot_connect_port">無法連線至無線偵錯服務。</string>
manager/src/main/res/values-zh-rTW/strings.xml:66:    <string name="adb_pairing_requires_multi_window">請先進入「分割畫面」(多視窗) 模式。</string>
manager/src/main/res/values-zh-rTW/strings.xml-67-    <string name="adb_error_key_store">無法為無線偵錯產生金鑰。
manager/src/main/res/values-zh-rTW/strings.xml-68-\n這可能是因為此裝置上的 KeyStore 機制已損壞。</string>
manager/src/main/res/values-zh-rTW/strings.xml-69-    <string name="adb_pair_required">請先進行配對步驟。</string>
manager/src/main/res/values-zh-rTW/strings.xml-70-    <string name="action_stop">停止 Shizuku</string>
manager/src/main/res/values-zh-rTW/strings.xml:71:    <string name="adb_pairing">配對</string>
manager/src/main/res/values-zh-rTW/strings.xml-72-    <string name="starter">啟動器</string>
manager/src/main/res/values-zh-rTW/strings.xml-73-    <string name="dialog_adb_discovery">正在尋找無線偵錯服務</string>
manager/src/main/res/values-zh-rTW/strings.xml:74:    <string name="dialog_adb_pairing_discovery">正在尋找配對服務</string>
manager/src/main/res/values-zh-rTW/strings.xml-75-    <string name="dialog_adb_discovery_message">請在「開發人員選項」中啟用「無線偵錯」功能。在切換網路時，「無線偵錯」會自動停用。
manager/src/main/res/values-zh-rTW/strings.xml-76-\n
manager/src/main/res/values-zh-rTW/strings.xml-77-\n注意：請不要停用「開發人員選項」或「USB 偵錯」，否則 Shizuku 會被停止。</string>
manager/src/main/res/values-zh-rTW/strings.xml-78-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">如果一直搜尋，請嘗試停用並啟用「無線偵錯」。</string>
manager/src/main/res/values-zh-rTW/strings.xml-79-    <string name="dialog_wireless_adb_not_enabled">無線偵錯未啟用。
manager/src/main/res/values-zh-rTW/strings.xml-80-\n請注意，在 Android 11 之前，要啟用無線偵錯必須先與電腦連線。</string>
manager/src/main/res/values-zh-rTW/strings.xml:81:    <string name="dialog_adb_pairing_message">請跟隨下面的步驟開始配對：「開發人員選項」 - 「無線偵錯」- 「使用配對碼配對裝置」。
manager/src/main/res/values-zh-rTW/strings.xml-82-\n
manager/src/main/res/values-zh-rTW/strings.xml-83-\n配對過程開始後，您將能夠輸入配對碼。</string>
manager/src/main/res/values-zh-rTW/strings.xml:84:    <string name="adb_pairing_requires_multi_window_reason">系統要求配對對話方塊始終可見，使用「分割畫面」模式是使此應用程式和系統對話方塊同時可見的唯一方法。</string>
manager/src/main/res/values-zh-rTW/strings.xml-85-    <string name="development_settings">開發人員選項</string>
manager/src/main/res/values-zh-rTW/strings.xml-86-    <string name="home_root_description_sui">如果您正在使用 Magisk，可以嘗試 %1$s。對於 Root 使用者，它將最終取代 Shizuku。注意，已有的應用程式需要一點點修改來使用 %2$s。</string>
manager/src/main/res/values-zh-rTW/strings.xml-87-    <string name="settings_start_on_boot_summary">對於已 Root 裝置，Shizuku 可以在開機時自動啟動</string>
manager/src/main/res/values-zh-rTW/strings.xml-88-    <string name="settings_start_on_boot">在開機時啟動 (Root)</string>
--
manager/src/main/res/values-zh-rTW/strings.xml-100-    <string name="terminal_tutorial_2_description">例如，如果要在 %1$s 中使用 Shizuku，則應將 %2$s 取代為 %3$s (%4$s 是 %1$s 的套件名稱)。</string>
manager/src/main/res/values-zh-rTW/strings.xml-101-    <string name="terminal_tutorial_3">最後，將檔案移至終端機應用程式可以存取的位置，您便可使用 %1$s 來透過 Shizuku 執行命令。</string>
manager/src/main/res/values-zh-rTW/strings.xml-102-    <string name="terminal_tutorial_3_description">一些技巧：將執行權限授予 %1$s 並將其新增到 %2$s，您就能直接使用 %1$s。</string>
manager/src/main/res/values-zh-rTW/strings.xml-103-    <string name="rish_description">透過 %1$s，您可以在任何終端機應用程式中連線到由 Shizuku 執行的 shell 並與之互動。 &lt;p&gt;有關 %1$s 的具體使用方式，請輕觸以檢視文件。</string>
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
manager/src/main/res/values-zh-rTW/strings.xml-118-    <string name="notification_settings">通知設定</string>
manager/src/main/res/values-zh-rTW/strings.xml:119:    <string name="adb_pairing_tutorial_content_miui">MIUI 使用者可能需要在系統設定中從「通知管理」-「通知顯示設定」將通知樣式切換為「原生樣式」。</string>
manager/src/main/res/values-zh-rTW/strings.xml:120:    <string name="adb_pairing_tutorial_content_miui_2">否則，您可能會無法從通知輸入配對碼。</string>
manager/src/main/res/values-zh-rTW/strings.xml:121:    <string name="adb_pairing_tutorial_content_notification">一則來自 Shizuku 的通知將協助您完成配對。</string>
manager/src/main/res/values-zh-rTW/strings.xml:122:    <string name="adb_pairing_tutorial_content_left_is_clickable">請注意，「無線偵錯」選項的左側是可點選的，輕觸它將開啟一個新的頁面。僅開啟右側的開關是錯誤的。</string>
manager/src/main/res/values-zh-rTW/strings.xml-123-    <string name="home_wireless_adb_description_pre_11">在 Android 11 之前，必須與電腦連線才能啟用無線偵錯。</string>
manager/src/main/res/values-zh-rTW/strings.xml-124-    <string name="home_wireless_adb_view_guide_button">分步驟指南</string>
manager/src/main/res/values-zh-rTW/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要存取本機網路。它由網路權限控制。</string>
manager/src/main/res/values-zh-rTW/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系統 (例如 MIUI) 不允許應用程式在不可見時存取網路，即使應用程式已按標準使用前景服務。請在此類系統上為 Shizuku 停用電池效能最佳化功能。</string>
manager/src/main/res/values-zh-rTW/strings.xml-127-    <string name="settings_use_system_color">使用系統主題色彩</string>
manager/src/main/res/values-zh-rTW/strings.xml:128:    <string name="adb_pairing_tutorial_content_finish">回到 Shizuku 並啟動 Shizuku。</string>
manager/src/main/res/values-zh-rTW/strings.xml-129-    <string name="home_app_management_empty">已要求或宣告 Shizuku 的應用程式將顯示在此處。</string>
manager/src/main/res/values-zh-rTW/strings.xml-130-    <string name="home_adb_is_limited_title">您需要進行額外的步驟</string>
manager/src/main/res/values-zh-rTW/strings.xml-131-    <string name="home_adb_is_limited_description">您的裝置製造商限制了 ADB 的權限，使用 Shizuku 的應用程式無法正常運作。
manager/src/main/res/values-zh-rTW/strings.xml-132-\n
--
manager/src/main/res/values-id/strings.xml-4-    <string name="home_adb_description">Untuk perangkat tanpa akses root, Anda harus menggunakan adb untuk memulai Shizuku (perlu terhubung dengan komputer). Proses ini harus diulang setiap kali perangkat di-restart. Harap <b><a href="%1$s">baca dokumentasi</a></b> untuk info lebih lanjut.</string>
manager/src/main/res/values-id/strings.xml-5-    <string name="dialog_adb_discovery_message">Harap aktifkan \"Debug Nirkabel (Wireless Debugging)\" pada \"Pilihan Pengembang (Developer Option)\". Opsi \"Debug Nirkabel\" akan nonaktif otomatis saat koneksi berubah.
manager/src/main/res/values-id/strings.xml-6-\n
manager/src/main/res/values-id/strings.xml-7-\nSebagai catatan, jangan nonaktifkan \"Pilihan Pengembang\" atau \"Debug USB\", karena Shizuku akan terhenti.</string>
manager/src/main/res/values-id/strings.xml:8:    <string name="dialog_adb_pairing_message">Harap mulai penyambungan melalui langkah berikut: \"Pilihan Pengembang\" – \"Debug Nirkabel\" – \"Sambungkan perangkat dengan kode penghubung\".
manager/src/main/res/values-id/strings.xml-9-\n
manager/src/main/res/values-id/strings.xml-10-\nSetelah penyambungan dimulai, Anda akan diminta untuk memasukkan kode penghubung.</string>
manager/src/main/res/values-id/strings.xml:11:    <string name="adb_pairing_requires_multi_window_reason">Sistem mengharuskan dialog penyambungan untuk selalu terlihat, hal ini hanya bisa diakali dengan mode layar pisah (split-screen) untuk membuat Shizuku dan dialog sistem muncul secara bersamaan.</string>
manager/src/main/res/values-id/strings.xml-12-    <string name="home_root_description">Sebagai tambahan, Shizuku bisa dimulai secara otomatis saat perangkat dimulai. Kalau hal ini tak bisa dilakukan, harap cek apakah sistem Anda atau aplikasi pihak-ketiga telah membatasi Shizuku.&lt;br&gt;Lebih lanjut, cek %s.</string>
manager/src/main/res/values-id/strings.xml-13-    <string name="home_learn_more_description">Pelajari cara mengembangkan dengan Shizuku</string>
manager/src/main/res/values-id/strings.xml-14-    <string name="terminal_tutorial_1">Pertama, Ekspor file ke tempat mana pun yang Anda mau. Anda akan mendapatkan dua file, yaitu %1$s dan %2$s.</string>
manager/src/main/res/values-id/strings.xml-15-    <string name="terminal_tutorial_1_description">Jika ada file bernama sama pada folder tersebut, maka file tersebut akan ditimpa.
--
manager/src/main/res/values-id/strings.xml-35-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-id/strings.xml-36-    <string name="dialog_adb_invalid_port">Port adalah integer antara 1 sampai 65535.</string>
manager/src/main/res/values-id/strings.xml-37-    <string name="dialog_wireless_adb_not_enabled">Debug nirkabel belum diaktifkan.
manager/src/main/res/values-id/strings.xml-38-\nSebagai catatan, Anda harus terhubung ke komputer untuk mengaktifkan debug nirkabel pada perangkat sebelum Android 11.</string>
manager/src/main/res/values-id/strings.xml:39:    <string name="adb_pairing">Sambungkan</string>
manager/src/main/res/values-id/strings.xml:40:    <string name="dialog_adb_pairing_title">Sambungkan dengan perangkat</string>
manager/src/main/res/values-id/strings.xml:41:    <string name="dialog_adb_pairing_discovery">Mencari layanan penyambung</string>
manager/src/main/res/values-id/strings.xml:42:    <string name="dialog_adb_pairing_paring_code">Kode penghubung</string>
manager/src/main/res/values-id/strings.xml-43-    <string name="paring_code_is_wrong">Kode penghubung tidak sesuai.</string>
manager/src/main/res/values-id/strings.xml-44-    <string name="cannot_connect_port">Gagal menyambungkan ke layanan debug nirkabel.</string>
manager/src/main/res/values-id/strings.xml:45:    <string name="adb_pairing_requires_multi_window">Harap pindah ke mode layar pisah (split-screen) terlebih dahulu.</string>
manager/src/main/res/values-id/strings.xml-46-    <string name="adb_error_key_store">Gagal membuat kunci untuk debug nirkabel.
manager/src/main/res/values-id/strings.xml-47-\nHal ini bisa terjadi karena mekanisme KeyStore pada perangkat ini mengalami kerusakan.</string>
manager/src/main/res/values-id/strings.xml-48-    <string name="adb_pair_required">Harap lakukan penyambungan terlebih dahulu.</string>
manager/src/main/res/values-id/strings.xml-49-    <string name="development_settings">Pilihan pengembang</string>
--
manager/src/main/res/values-id/strings.xml-51-    <string name="home_root_description_sui">Jika Anda menggunakan Magisk, Anda bisa coba %1$s. Untuk pengguna root, hal ini perlahan akan menggantikan Shizuku. Sebagai catatan, aplikasi yang sudah ada harus disesuaikan sedikit untuk menggunakan %2$s.</string>
manager/src/main/res/values-id/strings.xml-52-    <string name="home_root_button_start">Mulai</string>
manager/src/main/res/values-id/strings.xml-53-    <string name="home_root_button_restart">Mulai ulang</string>
manager/src/main/res/values-id/strings.xml-54-    <string name="home_app_management_title">Manajemen Aplikasi</string>
manager/src/main/res/values-id/strings.xml:55:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-id/strings.xml-56-        <item quantity="other">%d aplikasi terdaftar</item>
manager/src/main/res/values-id/strings.xml-57-    </plurals>
manager/src/main/res/values-id/strings.xml:58:    <string name="home_app_management_view_authorized_apps">Ketuk untuk mengatur aplikasi terdaftar</string>
manager/src/main/res/values-id/strings.xml-59-    <string name="home_learn_more_title">Pelajari Shizuku</string>
manager/src/main/res/values-id/strings.xml-60-    <string name="app_management_dialog_adb_is_limited_title">Izin adb terbatas</string>
manager/src/main/res/values-id/strings.xml-61-    <string name="app_management_dialog_adb_is_limited_message">Kemungkinan besar merk perangkat Anda membatasi perizinan adb.&lt;p&gt;Solusi untuk perangkat Anda mungkin ada pada &lt;b&gt;&lt;a href=\"%1$s\"&gt;dokumentasi ini&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-id/strings.xml-62-    <string name="app_management_item_summary_requires_root">* Shizuku harus dijalankan dengan root</string>
--
manager/src/main/res/values-id/strings.xml-99-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; memiliki dukungan Shizuku modern, namun meminta akses Shizuku kuno. Hal ini bisa terjadi karena Shizuku tidak aktif, harap periksa di aplikasi Shizuku. &lt;p&gt;Shizuku Kuno sudah dihentikan sejak Maret 2019.</string>
manager/src/main/res/values-id/strings.xml-100-    <string name="dialog_requesting_legacy_button_open_shizuku">Buka Shizuku</string>
manager/src/main/res/values-id/strings.xml-101-    <string name="rish_description">Dengan %1$s, di aplikasi terminal mana pun, Anda dapat terhubung dan berinteraksi dengan shell yang dijalankan oleh Shizuku. &lt;p&gt;Tentang detail penggunaan %1$s, ketuk untuk melihat dokumen.</string>
manager/src/main/res/values-id/strings.xml-102-    <string name="home_wireless_adb_description_pre_11">Sebelum Android 11, koneksi ke komputer diperlukan untuk mengaktifkan debug Nirkabel.</string>
manager/src/main/res/values-id/strings.xml:103:    <string name="adb_pairing_tutorial_content_miui">Pengguna MIUI mungkin perlu mengubah gaya pemberitahuan ke \"Android\" dari \"Pemberitahuan\" - \"Bayangan pemberitahuan\" di pengaturan sistem.</string>
manager/src/main/res/values-id/strings.xml-104-    <string name="home_wireless_adb_description">Pada Android 11 atau yang lebih baru, Anda dapat mengaktifkan debug Nirkabel dan memulai Shizuku langsung dari perangkat Anda, tanpa menyambungkan ke komputer.&lt;p&gt;Silakan lihat panduan langkah demi langkah terlebih dahulu.</string>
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
manager/src/main/res/values-id/strings.xml-119-    <string name="notification_settings">Pengaturan notifikasi</string>
manager/src/main/res/values-id/strings.xml:120:    <string name="adb_pairing_tutorial_content_notification_blocked">Proses penyambungan membutuhkan Anda untuk berinteraksi dengan notifikasi dari Shizuku. Mohon izinkan Shizuku untuk mengirim pemberitahuan.</string>
manager/src/main/res/values-id/strings.xml-121-    <string name="home_wireless_adb_view_guide_button">Panduan langkah demi langkah</string>
manager/src/main/res/values-id/strings.xml:122:    <string name="adb_pairing_tutorial_content_finish">Kembali ke Shizuku dan mulai Shizuku.</string>
manager/src/main/res/values-id/strings.xml:123:    <string name="adb_pairing_tutorial_content_left_is_clickable">Harap dicatat, bagian kiri dari opsi \"Debug nirkabel \" dapat diklik, mengetuknya akan membuka halaman baru. Hanya menyalakan sakelar di sebelah kanan yang salah.</string>
manager/src/main/res/values-id/strings.xml:124:    <string name="adb_pairing_tutorial_content_miui_2">Jika tidak, Anda mungkin tidak dapat memasukan kode penyandingan dari notifikasi.</string>
manager/src/main/res/values-id/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku membutuhkan akses ke jaringan lokal. Itu dikontrol oleh izin jaringan.</string>
manager/src/main/res/values-id/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Beberapa sistem (seperti MIUI) melarang aplikasi untuk mengakses jaringan ketika tidak terlihat, bahkan jika aplikasi berjalan dilatar depan. Tolong matikan fitur optimisasi baterai untuk Shizuku pada sistem tersebut.</string>
manager/src/main/res/values-id/strings.xml-127-    <string name="settings_use_system_color">Gunakan tema warna sistem</string>
manager/src/main/res/values-id/strings.xml-128-    <string name="home_adb_is_limited_description">Produsen perangkat Anda telah membatasi izin adb dan aplikasi yang menggunakan Shizuku tidak akan berfungsi dengan baik.
manager/src/main/res/values-id/strings.xml-129-\n
manager/src/main/res/values-id/strings.xml-130-\nBiasanya, batasan ini dapat dihilangkan dengan menyesuaikan beberapa opsi di \"Opsi pengembang\". Silakan baca bantuan untuk detail tentang cara melakukan ini.
--
manager/src/main/res/values-ca/strings.xml-5-\nTingueu en compte que no desactiveu les \"Opcions de desenvolupador\" ni la \"depuració USB\", o Shizuku s\'aturarà.</string>
manager/src/main/res/values-ca/strings.xml-6-    <string name="home_wireless_adb_description_pre_11">Abans d\'Android 11, cal connectar-se a un ordinador per habilitar la depuració sense fil.</string>
manager/src/main/res/values-ca/strings.xml-7-    <string name="dialog_requesting_legacy_button_open_shizuku">Obre Shizuku</string>
manager/src/main/res/values-ca/strings.xml-8-    <string name="paring_code_is_wrong">El codi de vinculació és incorrecte.</string>
manager/src/main/res/values-ca/strings.xml:9:    <string name="dialog_adb_pairing_paring_code">Codi d\'aparellament</string>
manager/src/main/res/values-ca/strings.xml:10:    <string name="dialog_adb_pairing_discovery">S\'està buscant el servei d\'aparellament</string>
manager/src/main/res/values-ca/strings.xml:11:    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
manager/src/main/res/values-ca/strings.xml:12:    <string name="adb_pairing">Maridatge</string>
manager/src/main/res/values-ca/strings.xml-13-    <string name="dialog_adb_invalid_port">El port és un nombre enter que va de l\'1 al 65535.</string>
manager/src/main/res/values-ca/strings.xml-14-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Si us plau, proveu de desactivar i activar \"Depuració sense fil\" si continua cercant.</string>
manager/src/main/res/values-ca/strings.xml-15-    <string name="dialog_adb_discovery">Cercant servei de depuració sense fil</string>
manager/src/main/res/values-ca/strings.xml-16-    <string name="home_wireless_adb_view_guide_button">Guia pas a pas</string>
--
manager/src/main/res/values-cs/strings.xml-38-    <string name="app_management_dialog_adb_is_limited_message">Je vysoce možné, že výrobce vašeho zařízení omezuje oprávnění adb. &lt;p&gt; V &lt;b&gt; &lt;a href=\"%1$s\"&gt; tomto dokumentu &lt;/a&gt; &lt;/b&gt; může být pro váš systém řešení.</string>
manager/src/main/res/values-cs/strings.xml-39-    <string name="app_management_dialog_adb_is_limited_title">Oprávnění adb je omezené</string>
manager/src/main/res/values-cs/strings.xml-40-    <string name="home_learn_more_description">Naučte se, jak vyvíjet aplikace s pomocí Shizuku</string>
manager/src/main/res/values-cs/strings.xml-41-    <string name="home_learn_more_title">Naučte se Shizuku</string>
manager/src/main/res/values-cs/strings.xml:42:    <string name="home_app_management_view_authorized_apps">Klepnutím můžete spravovat autorizované aplikace</string>
manager/src/main/res/values-cs/strings.xml:43:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-cs/strings.xml-44-        <item quantity="one">Autorizovaná %d aplikace</item>
manager/src/main/res/values-cs/strings.xml-45-        <item quantity="few">Autorizováno %d aplikací</item>
manager/src/main/res/values-cs/strings.xml-46-        <item quantity="other">Autorizovány %d aplikace</item>
manager/src/main/res/values-cs/strings.xml-47-    </plurals>
--
manager/src/main/res/values-cs/strings.xml-58-    <string name="development_settings">Developer options</string>
manager/src/main/res/values-cs/strings.xml-59-    <string name="adb_pair_required">Nejprve projděte krok párování.</string>
manager/src/main/res/values-cs/strings.xml-60-    <string name="adb_error_key_store">Nelze vygenerovat klíč pro bezdrátové ladění.
manager/src/main/res/values-cs/strings.xml-61-\nMůže to být proto, že je narušen mechanismus úložiště klíčů tohoto zařízení.</string>
manager/src/main/res/values-cs/strings.xml:62:    <string name="adb_pairing_requires_multi_window_reason">Systém vyžaduje, aby bylo dialogové okno párování vždy viditelné, použití režimu rozdělené obrazovky je jediný způsob, jak nechat tuto aplikaci a systémový dialog viditelný současně.</string>
manager/src/main/res/values-cs/strings.xml:63:    <string name="adb_pairing_requires_multi_window">Nejprve prosím přejděte do režimu rozdělené obrazovky (více oken).</string>
manager/src/main/res/values-cs/strings.xml:64:    <string name="dialog_adb_pairing_message">Začněte párovat podle následujících kroků: „Možnosti pro vývojáře“ - „Bezdrátové ladění“ - „Párování zařízení pomocí párovacího kódu“.
manager/src/main/res/values-cs/strings.xml-65-\n
manager/src/main/res/values-cs/strings.xml-66-\nPo zahájení procesu párování budete moci zadat párovací kód.</string>
manager/src/main/res/values-cs/strings.xml-67-    <string name="dialog_wireless_adb_not_enabled">Bezdrátové ladění není povoleno.
manager/src/main/res/values-cs/strings.xml-68-\nPřed povolením systému Android 11 je pro povolení bezdrátového ladění nutné připojení k počítači.</string>
--
manager/src/main/res/values-cs/strings.xml-71-    <string name="dialog_adb_discovery_message">Povolte „Bezdrátové ladění“ v „Možnosti pro vývojáře“. „Bezdrátové ladění“ je při změně sítě automaticky deaktivováno.
manager/src/main/res/values-cs/strings.xml-72-\n
manager/src/main/res/values-cs/strings.xml-73-\nNezapínejte „Možnosti pro vývojáře“ nebo „Ladění USB“, jinak bude Shizuku zastaven.</string>
manager/src/main/res/values-cs/strings.xml-74-    <string name="paring_code_is_wrong">Chybný kód pro párování.</string>
manager/src/main/res/values-cs/strings.xml:75:    <string name="dialog_adb_pairing_paring_code">Kód pro párování</string>
manager/src/main/res/values-cs/strings.xml:76:    <string name="dialog_adb_pairing_discovery">Hledání zařízení pro párování</string>
manager/src/main/res/values-cs/strings.xml:77:    <string name="dialog_adb_pairing_title">Párovat se zařízením</string>
manager/src/main/res/values-cs/strings.xml:78:    <string name="adb_pairing">Párování</string>
manager/src/main/res/values-cs/strings.xml-79-    <string name="dialog_adb_invalid_port">Port je číslo od 1 do 65535.</string>
manager/src/main/res/values-cs/strings.xml-80-    <string name="home_adb_dialog_view_command_copy_button">Kopírovat</string>
manager/src/main/res/values-cs/strings.xml-81-    <string name="translation_contributors">JohanyXcz, konggdev</string>
manager/src/main/res/values-cs/strings.xml-82-    <string name="dialog_adb_discovery">Hledání služby bezdrátového ladění</string>
--
manager/src/main/res/values-cs/strings.xml-90-    <string name="grant_dialog_button_allow_always">Povolit vždy</string>
manager/src/main/res/values-cs/strings.xml-91-    <string name="permission_warning_template">Povolit aplikaci &lt;/b&gt;%1$s&lt;/b&gt; %2$s\?</string>
manager/src/main/res/values-cs/strings.xml-92-    <string name="home_terminal_title">Použít Shizuku v terminálových aplikacích</string>
manager/src/main/res/values-cs/strings.xml-93-    <string name="home_terminal_description">Spouštějte příkazy přes Shizuku v terminálových aplikacích které máte rádi</string>
manager/src/main/res/values-cs/strings.xml:94:    <string name="adb_pairing_tutorial_title">Spárovat Shizuku s vaším zařízením</string>
manager/src/main/res/values-cs/strings.xml:95:    <string name="adb_pairing_tutorial_content_steps">Otevřete \"Vývojářská Nastavení\" - \"Bezdrátové ladění\". Klikněte na \"Spárovat zařízení s párovacím kódem\", uvidíte šesti-místný kód.</string>
manager/src/main/res/values-cs/strings.xml:96:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Zadejte ten kód do oznámení aby jste dokončili párování.</string>
manager/src/main/res/values-cs/strings.xml:97:    <string name="adb_pairing_tutorial_content_miui_2">Jinak, možná nebudete moct zadat párovací kód do oznámení.</string>
manager/src/main/res/values-cs/strings.xml-98-    <string name="home_wireless_adb_description_pre_11">Před Androidem 11, připojení k počítači je vyžadováno k povolení Bezdrátového Ladění.</string>
manager/src/main/res/values-cs/strings.xml-99-    <string name="home_wireless_adb_view_guide_button">Návod krok-za-krokem</string>
manager/src/main/res/values-cs/strings.xml-100-    <string name="notification_settings">Nastavení oznámení</string>
manager/src/main/res/values-cs/strings.xml-101-    <string name="settings_use_system_color">Použít systémovou barvu motivu</string>
--
manager/src/main/res/values-cs/strings.xml-104-    <string name="terminal_tutorial_2">Pak, použijte jakýkoliv textový editor k otevření a upravení %1$s.</string>
manager/src/main/res/values-cs/strings.xml-105-    <string name="terminal_tutorial_2_description">Jako příklad, pokud chcete použít Shizuku v %1$su, musíte změnit %2$s na %3$s (%4$s je jméno balíčku %1$su).</string>
manager/src/main/res/values-cs/strings.xml-106-    <string name="terminal_tutorial_3">Nakonec, přesuňte ty soubory někam kde k nim vaše terminálová aplikace může přistupovat a budete moci používat %1$s aby jste pouštěli příkazy přes Shizuku.</string>
manager/src/main/res/values-cs/strings.xml-107-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Prosím zkuste zakázat a znovu povolit \"Bezdrátové ladění\" pokud nepřestává hledat.</string>
manager/src/main/res/values-cs/strings.xml:108:    <string name="notification_channel_adb_pairing">Párování bezdrátového ladění</string>
manager/src/main/res/values-cs/strings.xml:109:    <string name="notification_adb_pairing_input_paring_code">Vložte párovací kód</string>
manager/src/main/res/values-cs/strings.xml:110:    <string name="notification_adb_pairing_service_found_title">Párovací služba nalezena</string>
manager/src/main/res/values-cs/strings.xml:111:    <string name="notification_adb_pairing_working_title">Párování probíhá</string>
manager/src/main/res/values-cs/strings.xml:112:    <string name="notification_adb_pairing_stop_searching">Přestaňte hledat</string>
manager/src/main/res/values-cs/strings.xml:113:    <string name="notification_adb_pairing_succeed_title">Párování bylo úspěšné</string>
manager/src/main/res/values-cs/strings.xml:114:    <string name="notification_adb_pairing_succeed_text">Nyní můžete spustit službu Shizuku.</string>
manager/src/main/res/values-cs/strings.xml:115:    <string name="notification_adb_pairing_failed_title">Párování selhalo</string>
manager/src/main/res/values-cs/strings.xml:116:    <string name="notification_adb_pairing_retry">Zkusit znovu</string>
manager/src/main/res/values-cs/strings.xml-117-    <string name="home_wireless_adb_description">Na verzi Android 11 nebo vyšší můžete povolit Bezdrátové ladění a spustit Shizuku přímo z vašeho zařízení, bez připojení k počítači. Přečtěte si prosím prvně návod krok-za-krokem před spuštěním.</string>
manager/src/main/res/values-cs/strings.xml:118:    <string name="adb_pairing_tutorial_content_notification">Notifikace od Shizuku vám pomůže dokončit párování.</string>
manager/src/main/res/values-cs/strings.xml:119:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces párování vyžaduje interakci s oznámením od Shizuku. Prosím povolte Shizuku posílat oznámení.</string>
manager/src/main/res/values-cs/strings.xml-120-    <string name="home_root_description_sui">Pokud používáte Magisk můžete zkusit %1$s. Pro uživatele s rootem to eventuálně nahradí Shizuku. Existující aplikace musí být trochu změněny aby mohly používat %2$s.</string>
manager/src/main/res/values-cs/strings.xml:121:    <string name="adb_pairing_tutorial_content_finish">Běžte zpátky do Shizuku a spusťte Shizuku.</string>
manager/src/main/res/values-cs/strings.xml:122:    <string name="adb_pairing_tutorial_content_network">Shizuku potřebuje přístup k lokální síti, který je spravován oprávněním k síti.</string>
manager/src/main/res/values-cs/strings.xml:123:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Některé systémy (například MIUI) nepovolují aplikacím přístup k síti když nejsou viditelné, i když používají služby na popředí. Prosím zakažte optimalizace baterie na takových systémech.</string>
manager/src/main/res/values-cs/strings.xml-124-    <string name="home_adb_is_limited_title">Je třeba udělat jeden krok navíc</string>
manager/src/main/res/values-cs/strings.xml-125-    <string name="home_adb_is_limited_description">Výrobce vašeho zařízení omezil přístup k adb a aplikace používající Shizuku by kvůli tomu nefungovaly správně.
manager/src/main/res/values-cs/strings.xml-126-\n
manager/src/main/res/values-cs/strings.xml-127-\nToto omezení může většinou být zakázáno pouze změněním některých možností ve \"Vývojářských Nastaveních\". Prosím přečtěte si stránku podpory pro informace jak toto udělat.
manager/src/main/res/values-cs/strings.xml-128-\n
manager/src/main/res/values-cs/strings.xml-129-\nMožná budete muset restartovat Shizuku pro tuto operaci aby měla efekt.</string>
manager/src/main/res/values-cs/strings.xml:130:    <string name="adb_pairing_tutorial_content_miui">Uživatelé MIUI možná budou muset přepnout styl oznámení na \"Android\" z \"Oznámení\" - \"Lišta Oznámení\" v nastavení systému.</string>
manager/src/main/res/values-cs/strings.xml-131-    <string name="terminal_tutorial_1_description">Pokir jsou be vybrané složce soubory se stejným jménem budou smazány.
manager/src/main/res/values-cs/strings.xml-132-\n
manager/src/main/res/values-cs/strings.xml-133-\nFunkce exportu používá SAF (Storage Access Framework - \"Rámcový přístup k úložišti\"). Je nahlašováno že MIUI rozbíjí funkce SAF. Pokud používáte MIUI, možná budete muset extraktovat ty soubory z apk Shizuku nebo je stáhnout z GitHubu.</string>
manager/src/main/res/values-cs/strings.xml:134:    <string name="notification_adb_pairing_searching_for_service_title">Hledání párovací služby</string>
manager/src/main/res/values-cs/strings.xml:135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Prosím pamatujte, levá strana možnosti \"Bezdrátové ladění\" se dá rozkliknout, což otevře novou stranu. Pouhé přepnutí přepínače napravo je nesprávné.</string>
manager/src/main/res/values-cs/strings.xml-136-</resources>
--
manager/src/main/res/values/strings.xml-30-    <string name="dialog_adb_discovery_message">Please enable \"Wireless debugging\" in \"Developer options\". \"Wireless debugging\" is automatically disabled when network changes.\n\nNote, do not disable \"Developer options\" or \"USB debugging\", or Shizuku will be stopped.</string>
manager/src/main/res/values/strings.xml-31-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Please try to disable and enable \"Wireless debugging\" if it keeps searching.</string>
manager/src/main/res/values/strings.xml-32-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values/strings.xml-33-    <string name="dialog_adb_invalid_port">Port is an integer ranging from 1 to 65535.</string>
manager/src/main/res/values/strings.xml:34:    <string name="adb_pairing">Linking</string>
manager/src/main/res/values/strings.xml:35:    <string name="adb_paired">Linked</string>
manager/src/main/res/values/strings.xml:36:    <string name="adb_unpair">Unlink</string>
manager/src/main/res/values/strings.xml:37:    <string name="dialog_adb_pairing_title">Pair with device</string>
manager/src/main/res/values/strings.xml:38:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
manager/src/main/res/values/strings.xml:39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
manager/src/main/res/values/strings.xml:40:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
manager/src/main/res/values/strings.xml-41-    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
manager/src/main/res/values/strings.xml-42-    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
manager/src/main/res/values/strings.xml:43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
manager/src/main/res/values/strings.xml:44:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
manager/src/main/res/values/strings.xml:45:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
manager/src/main/res/values/strings.xml-46-    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
manager/src/main/res/values/strings.xml:47:    <string name="adb_pair_required">Please go through the pairing step first.</string>
manager/src/main/res/values/strings.xml-48-    <string name="development_settings">Developer options</string>
manager/src/main/res/values/strings.xml-49-    <string name="notification_settings">Notification options</string>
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
manager/src/main/res/values/strings.xml-61-
manager/src/main/res/values/strings.xml-62-    <!-- Home - Root -->
manager/src/main/res/values/strings.xml-63-    <string name="home_root_title"><![CDATA[Start (for rooted devices)]]></string>
manager/src/main/res/values/strings.xml-64-    <string name="home_root_description"><![CDATA[In addition, Shizuku can be started automatically on boot. If not, please check if your system or third-party tools have restricted Shizuku.<br>You can refer to %s.]]></string>
--
manager/src/main/res/values/strings.xml-68-    <string name="home_root_button_restart">Restart</string>
manager/src/main/res/values/strings.xml-69-
manager/src/main/res/values/strings.xml-70-    <!-- Home - Application management -->
manager/src/main/res/values/strings.xml-71-    <string name="home_app_management_title">Application management</string>
manager/src/main/res/values/strings.xml:72:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values/strings.xml:73:        <item quantity="one"><![CDATA[Authorized %d application]]></item>
manager/src/main/res/values/strings.xml:74:        <item quantity="other"><![CDATA[Authorized %d applications]]></item>
manager/src/main/res/values/strings.xml-75-    </plurals>
manager/src/main/res/values/strings.xml:76:    <string name="home_app_management_view_authorized_apps"><![CDATA[Tap to manage authorized apps]]></string>
manager/src/main/res/values/strings.xml-77-    <string name="home_app_management_empty">Apps that has requested or declared Shizuku will show here.</string>
manager/src/main/res/values/strings.xml-78-
manager/src/main/res/values/strings.xml-79-    <!-- Home - Learn more -->
manager/src/main/res/values/strings.xml-80-    <string name="home_learn_more_title">Learn Shizuku</string>
--
manager/src/main/res/values/strings.xml-131-    <string name="notification_service_starting">Shizuku service is starting…</string>
manager/src/main/res/values/strings.xml-132-    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
manager/src/main/res/values/strings.xml-133-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
manager/src/main/res/values/strings.xml-134-    <string name="notification_working">Working…</string>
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
manager/src/main/res/values/strings.xml-145-
manager/src/main/res/values/strings.xml-146-    <!-- Permission related, appears in system permission UI -->
manager/src/main/res/values/strings.xml-147-    <string name="permission_group_label" translatable="false">Shizuku</string>
manager/src/main/res/values/strings.xml-148-    <string name="permission_group_description" translatable="false">@string/permission_label</string>
--
manager/src/main/res/values/strings.xml-183-    <string name="home_stop_description">The Shizuku service is active. You can stop it here.</string>
manager/src/main/res/values/strings.xml-184-    <string name="home_stop_button">Stop Shizuku</string>
manager/src/main/res/values/strings.xml-185-
manager/src/main/res/values/strings.xml-186-    <string name="adb_pair">Link</string>
manager/src/main/res/values/strings.xml:187:    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
manager/src/main/res/values/strings.xml:188:    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
manager/src/main/res/values/strings.xml:189:    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>
manager/src/main/res/values/strings.xml:190:    <string name="dialog_adb_pairing_failed">Pairing could not be completed. Check the pairing code and try again.</string>
manager/src/main/res/values/strings.xml-191-</resources>
--
manager/src/main/res/values-eo/strings.xml-4-    <string name="settings_user_interface">Aspekto</string>
manager/src/main/res/values-eo/strings.xml-5-    <string name="settings_language">Lingvo</string>
manager/src/main/res/values-eo/strings.xml-6-    <string name="settings_title">Agordoj</string>
manager/src/main/res/values-eo/strings.xml-7-    <string name="home_learn_more_title">Lerni Shizuku</string>
manager/src/main/res/values-eo/strings.xml:8:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-eo/strings.xml-9-        <item quantity="one">Rajtigis %d aplikaĵon</item>
manager/src/main/res/values-eo/strings.xml-10-        <item quantity="other">Rajtigis %d aplikaĵojn</item>
manager/src/main/res/values-eo/strings.xml-11-    </plurals>
manager/src/main/res/values-eo/strings.xml-12-    <string name="home_root_button_start">Komenci</string>
--
manager/src/main/res/values-hy/strings.xml-34-    <string name="app_management_dialog_adb_is_limited_message">Շատ հնարավոր է, որ Ձեր սարքի արտադրողը սահմանափակել է adb-ի թույլտվությունները։ &lt;p&gt;Հնարավոր լուծումները գտեք &lt;b&gt;&lt;a href=\"%1$s\"&gt;այստեղ&lt;/a&gt;&lt;/b&gt;։</string>
manager/src/main/res/values-hy/strings.xml-35-    <string name="app_management_dialog_adb_is_limited_title">Adb-ի թույլտվությունները սահմանափակված են</string>
manager/src/main/res/values-hy/strings.xml-36-    <string name="home_learn_more_description">Սովորեք ծրագրավորել Shizuku-ով կամ Shizuku-ն ուրիշ ծրագրերի հետ օգտագործել</string>
manager/src/main/res/values-hy/strings.xml-37-    <string name="home_learn_more_title">Սովորել Shizuku</string>
manager/src/main/res/values-hy/strings.xml:38:    <string name="home_app_management_view_authorized_apps">Սեղմեք, որպեսզի վավերացված ծրագրերը տիրապետելու համար</string>
manager/src/main/res/values-hy/strings.xml:39:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-hy/strings.xml-40-        <item quantity="one">Վավերացված է %d ծրագիր</item>
manager/src/main/res/values-hy/strings.xml-41-        <item quantity="other">Վավերացված է %d ծրագիր</item>
manager/src/main/res/values-hy/strings.xml-42-    </plurals>
manager/src/main/res/values-hy/strings.xml-43-    <string name="home_app_management_title">Ծրագրերի տիրապետում</string>
--
manager/src/main/res/values-hy/strings.xml-47-    <string name="development_settings">Ծրագրավորողի կարգավորումներ</string>
manager/src/main/res/values-hy/strings.xml-48-    <string name="adb_pair_required">Խնդրում ենք սկզբում կատարել զուգելու քայլերը։</string>
manager/src/main/res/values-hy/strings.xml-49-    <string name="adb_error_key_store">Չստացվեց բանակի ստանալ անլար կարգաբերման համար։
manager/src/main/res/values-hy/strings.xml-50-\nՀնարավոր է, որ այս սարքի KeyStore մեխանիզմը փչացել է։</string>
manager/src/main/res/values-hy/strings.xml:51:    <string name="adb_pairing_requires_multi_window_reason">Համակարգին անհրաժեշտ է որ զուգման պատուհանը միշտ երևա։ Էկրանի կիսման ռեժիմը միակ միջոցն է որ այս ծրագիրը և զուգման պատուհանը միաժամանակ երևան։</string>
manager/src/main/res/values-hy/strings.xml:52:    <string name="adb_pairing_requires_multi_window">Սկզբում միացրեք էկրանի կիսման ռեժիմը։</string>
manager/src/main/res/values-hy/strings.xml:53:    <string name="dialog_adb_pairing_message">Սկսեք զուգելը հետևյալ քայլերով. «Ծրագրավորողի կարգավորումներ» - «Անլար կարգաբերում» - «Զուգել սարքը զուգվելու կոդով»։
manager/src/main/res/values-hy/strings.xml-54-\n
manager/src/main/res/values-hy/strings.xml-55-\nԶուգվելու պրոցեսի սկսվելուց հետո դուք կկարողանաք ներմուծել զուգվելու կոդը։</string>
manager/src/main/res/values-hy/strings.xml-56-    <string name="dialog_wireless_adb_not_enabled">Անլար կարգաբերումը միացված չէ։
manager/src/main/res/values-hy/strings.xml-57-\nAndroid 11-ից առաջ անլար կարգաբերման համար անհրաժեշտ է համակարգչային կապ։</string>
manager/src/main/res/values-hy/strings.xml-58-    <string name="cannot_connect_port">Հնարավոր չէ կպնել անլար կարգաբերման ծառայությանը։</string>
manager/src/main/res/values-hy/strings.xml-59-    <string name="paring_code_is_wrong">Զուգելու կոդը սխալ է։</string>
manager/src/main/res/values-hy/strings.xml:60:    <string name="dialog_adb_pairing_title">Զուգել սարքի հետ</string>
manager/src/main/res/values-hy/strings.xml:61:    <string name="dialog_adb_pairing_discovery">Որոնվում է զուգելու ծառայությունը</string>
manager/src/main/res/values-hy/strings.xml:62:    <string name="dialog_adb_pairing_paring_code">Զուգելու կոդ</string>
manager/src/main/res/values-hy/strings.xml:63:    <string name="adb_pairing">Զուգավորում</string>
manager/src/main/res/values-hy/strings.xml-64-    <string name="dialog_adb_invalid_port">Պոռտը թիվ է 1-ի և 65535-ի միջև։</string>
manager/src/main/res/values-hy/strings.xml-65-    <string name="dialog_adb_port">Պոռտ</string>
manager/src/main/res/values-hy/strings.xml-66-    <string name="dialog_adb_discovery_message">Խնդրում ենք միացնել «Անլար կարգաբերում»-ը «Ծրագրավորողի կարգավորումներ»-ի մեջ։ «Անլար կարգաբերում»-ը ավտոմատացված ձևով անջատվում է ցանցի փոփոխման ժամանակ։
manager/src/main/res/values-hy/strings.xml-67-\n
--
manager/src/main/res/values-hu/strings.xml-25-    <string name="dialog_adb_discovery">Vezeték nélküli hibakereső szolgáltatás keresése</string>
manager/src/main/res/values-hu/strings.xml-26-    <string name="dialog_adb_discovery_message">Engedélyezze a \"Vezeték nélküli hibakeresés\"t a \"Fejlesztői lehetőségek\"nél. A \"Vezeték nélküli hibakeresés\" hálózatváltáskor auto. le van tiltva.\n\nMegj.: ne tiltsa le a \"Fejlesztői lehetőségek\"et vagy az \"USB hibakeresés\"t, ekkor a Shizuku le fog állni.</string>
manager/src/main/res/values-hu/strings.xml-27-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-hu/strings.xml-28-    <string name="dialog_adb_invalid_port">A port egy 1 és 65535 közötti egész szám.</string>
manager/src/main/res/values-hu/strings.xml:29:    <string name="adb_pairing">Párosítás</string>
manager/src/main/res/values-hu/strings.xml:30:    <string name="dialog_adb_pairing_title">Párosítás a készülékkel</string>
manager/src/main/res/values-hu/strings.xml:31:    <string name="dialog_adb_pairing_discovery">Párosítási szolgáltatás keresése</string>
manager/src/main/res/values-hu/strings.xml:32:    <string name="dialog_adb_pairing_paring_code">Párosítási kód</string>
manager/src/main/res/values-hu/strings.xml-33-    <string name="paring_code_is_wrong">Hibás a párosítási kód.</string>
manager/src/main/res/values-hu/strings.xml-34-    <string name="cannot_connect_port">Nem lehet csatlakozni a vezeték nélküli hibakereső szolgáltatáshoz.</string>
manager/src/main/res/values-hu/strings.xml-35-    <string name="dialog_wireless_adb_not_enabled">Vezeték nélküli hibakeresés nincs engedélyezve.\nNe feledje, hogy az Android 11 előtt a vezeték nélküli hibakeresés engedélyezéséhez számítógépes csatlakozásra van szükség.</string>
manager/src/main/res/values-hu/strings.xml:36:    <string name="dialog_adb_pairing_message">Kezdje el a párosítást a következő lépésekkel: \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" - \"Eszköz párosítása párosítási kóddal\".\n\nA párosítási folyamat megkezdése után beírhatja a párosítási kódot.</string>
manager/src/main/res/values-hu/strings.xml:37:    <string name="adb_pairing_requires_multi_window">Kérjük, először lépjen az osztott képernyős (több ablakos) módba.</string>
manager/src/main/res/values-hu/strings.xml:38:    <string name="adb_pairing_requires_multi_window_reason">A rendszer megköveteli, hogy a párosítási párbeszédpanel mindig látható legyen, az osztott képernyős mód az egyetlen módja annak, hogy ez az alkalmazás és a rendszer párbeszédpanel egyszerre látható legyen.</string>
manager/src/main/res/values-hu/strings.xml-39-    <string name="adb_error_key_store">Nem sikerült létrehozni a kulcsot a vezeték nélküli hibakereséshez.\nEz azért lehet, mert az eszköz KeyStore mechanizmusa meghibásodott.</string>
manager/src/main/res/values-hu/strings.xml-40-    <string name="adb_pair_required">Kérjük először végezze el a párosítási lépést.</string>
manager/src/main/res/values-hu/strings.xml-41-    <string name="development_settings">Fejlesztői lehetőségek</string>
manager/src/main/res/values-hu/strings.xml-42-    <string name="notification_settings">Értesítési lehetőségek</string>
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
manager/src/main/res/values-hu/strings.xml-54-    <!-- Home - Root -->
manager/src/main/res/values-hu/strings.xml-55-    <string name="home_root_title">Indítás (rootolt eszközökhöz)</string>
manager/src/main/res/values-hu/strings.xml-56-    <string name="home_root_description"><![CDATA[Ezenkívül a Shizuku automatikusan elindítható rendszerindításkor. Ha nem, ellenőrizze, hogy rendszere vagy harmadik féltől származó eszközei nem korlátozták-e a Shizukut.<br>A következőre hivatkozhat: %s.]]></string>
manager/src/main/res/values-hu/strings.xml-57-    <string name="home_root_description_sui"><![CDATA[Ha Magisk-et használ, megpróbálhatja a %1$s-t. A root felhasználók számára végül felváltja a Shizukut. Megj.: a meglévő alkalmazásokat kissé módosítani kell a %2$s használatához.]]></string>
manager/src/main/res/values-hu/strings.xml-58-    <string name="home_root_button_start">Indítás</string>
manager/src/main/res/values-hu/strings.xml-59-    <string name="home_root_button_restart">Újraindítás</string>
manager/src/main/res/values-hu/strings.xml-60-    <!-- Home - Application management -->
manager/src/main/res/values-hu/strings.xml-61-    <string name="home_app_management_title">Alkalmazáskezelés</string>
manager/src/main/res/values-hu/strings.xml:62:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-hu/strings.xml-63-        <item quantity="one"><![CDATA[%d app engedélyezett]]></item>
manager/src/main/res/values-hu/strings.xml-64-        <item quantity="other"><![CDATA[%d app engedélyezett]]></item>
manager/src/main/res/values-hu/strings.xml-65-    </plurals>
manager/src/main/res/values-hu/strings.xml:66:    <string name="home_app_management_view_authorized_apps"><![CDATA[Érintse meg az engedélyezett alkalmazások kezeléséhez]]></string>
manager/src/main/res/values-hu/strings.xml-67-    <string name="home_app_management_empty">Itt jelennek meg azok az alkalmazások, amelyek Shizukut kértek vagy bejelentettek.</string>
manager/src/main/res/values-hu/strings.xml-68-    <!-- Home - Learn more -->
manager/src/main/res/values-hu/strings.xml-69-    <string name="home_learn_more_title">Tanulja a Shizukut</string>
manager/src/main/res/values-hu/strings.xml-70-    <string name="home_learn_more_description">Tanuljon meg fejlődni a Shizukuval</string>
--
manager/src/main/res/values-hu/strings.xml-113-    <string name="notification_service_starting">A Shizuku szolgáltatás indul…</string>
manager/src/main/res/values-hu/strings.xml-114-    <string name="notification_service_start_failed">A Shizuku szolgáltatás indítása nem sikerült.</string>
manager/src/main/res/values-hu/strings.xml-115-    <string name="notification_service_start_no_root">Nem sikerült root engedélyt kérni.</string>
manager/src/main/res/values-hu/strings.xml-116-    <string name="notification_working">Dolgozom…</string>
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
manager/src/main/res/values-hu/strings.xml-127-    <!-- Permission related, appears in system permission UI -->
manager/src/main/res/values-hu/strings.xml-128-    <string name="permission_group_label" translatable="false">Shizuku</string>
manager/src/main/res/values-hu/strings.xml-129-    <string name="permission_group_description" translatable="false">@string/permission_label</string>
manager/src/main/res/values-hu/strings.xml-130-    <string name="permission_label">Shizuku hozzáférés</string>
--
manager/src/main/res/values-tr/strings.xml-3-    <string name="dialog_wireless_adb_not_enabled">Kablosuz hata ayıklama etkin değil.
manager/src/main/res/values-tr/strings.xml-4-\nNot, Android 11’den önce kablosuz hata ayıklamayı etkinleştirmek için bilgisayar bağlantısının şart olduğunu unutmayın.</string>
manager/src/main/res/values-tr/strings.xml-5-    <string name="cannot_connect_port">Kablosuz hata ayıklama hizmeti bağlanamıyor.</string>
manager/src/main/res/values-tr/strings.xml-6-    <string name="paring_code_is_wrong">Eşleme kodu yanlış.</string>
manager/src/main/res/values-tr/strings.xml:7:    <string name="dialog_adb_pairing_paring_code">Eşleşme kodu</string>
manager/src/main/res/values-tr/strings.xml:8:    <string name="dialog_adb_pairing_discovery">Eşleştirme servisi aranıyor</string>
manager/src/main/res/values-tr/strings.xml:9:    <string name="dialog_adb_pairing_title">Cihazla eşleş</string>
manager/src/main/res/values-tr/strings.xml:10:    <string name="adb_pairing">Eşleştiriliyor</string>
manager/src/main/res/values-tr/strings.xml-11-    <string name="dialog_adb_invalid_port">Port 1 ile 65535 arasında değişen bir tamsayıdır.</string>
manager/src/main/res/values-tr/strings.xml-12-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-tr/strings.xml-13-    <string name="dialog_adb_discovery_message">Lütfen \"Geliştirici seçenekleri\"nde \"Kablosuz hata ayıklama\"yı etkinleştirin. Ağ değiştiğinde \"kablosuz hata ayıklama\" otomatik olarak devre dışı bırakılır.
manager/src/main/res/values-tr/strings.xml-14-\n
--
manager/src/main/res/values-tr/strings.xml-25-    <string name="home_status_service_version_update">Sürüm %2$s, %1$s&lt;br&gt;Sürüm %3$s, güncelleştirmek için yeniden başlatın</string>
manager/src/main/res/values-tr/strings.xml-26-    <string name="home_status_service_version">Sürüm %2$s, %1$s</string>
manager/src/main/res/values-tr/strings.xml-27-    <string name="home_status_service_not_running">%1$s çalışmıyor</string>
manager/src/main/res/values-tr/strings.xml-28-    <string name="home_status_service_is_running">%1$s çalışıyor</string>
manager/src/main/res/values-tr/strings.xml:29:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-tr/strings.xml-30-        <item quantity="one">Yetkilendirilmiş %d tane uygulama</item>
manager/src/main/res/values-tr/strings.xml-31-        <item quantity="other">Yetkilendirilmiş %d tane uygulama</item>
manager/src/main/res/values-tr/strings.xml-32-    </plurals>
manager/src/main/res/values-tr/strings.xml-33-    <string name="home_app_management_title">Uygulama yönetimi</string>
--
manager/src/main/res/values-tr/strings.xml-38-    <string name="development_settings">Geliştirici seçenekleri</string>
manager/src/main/res/values-tr/strings.xml-39-    <string name="adb_pair_required">Lütfen önce eşleştirme adımını uygulayın.</string>
manager/src/main/res/values-tr/strings.xml-40-    <string name="adb_error_key_store">Kablosuz hata ayıklama için anahtar üretilemiyor.
manager/src/main/res/values-tr/strings.xml-41-\nBunun nedeni, bu aygıtın KeyStore mekanizmasının bozuk olması olabilir.</string>
manager/src/main/res/values-tr/strings.xml:42:    <string name="adb_pairing_requires_multi_window_reason">Sistem, eşleştirme iletişim kutusunun her zaman görünür olmasını zorunda kılıyor; bölünmüş ekran modunu kullanmak, bu uygulamanın ve sistem iletişim kutusunun aynı anda görünür olmasını sağlamanın tek yoludur.</string>
manager/src/main/res/values-tr/strings.xml:43:    <string name="adb_pairing_requires_multi_window">Lütfen önce bölünmüş ekran (çoklu pencere) moduna girin.</string>
manager/src/main/res/values-tr/strings.xml:44:    <string name="dialog_adb_pairing_message">Lütfen aşağıdaki adımları izleyerek eşleştirme işlemine başlayın: \"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" - \"Cihazı eşleme kodu kullanarak eşleştir\".
manager/src/main/res/values-tr/strings.xml-45-\n
manager/src/main/res/values-tr/strings.xml-46-\nEşleştirme işlemi başladıktan sonra eşleştirme kodunu girebilirsiniz.</string>
manager/src/main/res/values-tr/strings.xml-47-    <string name="translation_contributors">İlker Binzet (ilker.binzet@gmail.com)
manager/src/main/res/values-tr/strings.xml-48-\nUmut Songur (umutsongur19@gmail.com)
--
manager/src/main/res/values-tr/strings.xml-81-    <string name="app_management_dialog_adb_is_limited_message">Cihaz üreticinizin adb iznini sınırlaması son derece olasıdır. &lt;p&gt;Bu belgede&lt;b&gt;&lt;a href=\"%1$s\"&gt;sisteminiz için bir çözüm olabilir&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-tr/strings.xml-82-    <string name="app_management_dialog_adb_is_limited_title">ADB’nin izni sınırlıdır</string>
manager/src/main/res/values-tr/strings.xml-83-    <string name="home_learn_more_description">Shizuku ile nasıl uygulama geliştireceğinizi öğrenin</string>
manager/src/main/res/values-tr/strings.xml-84-    <string name="home_learn_more_title">Daha fazlasını öğren</string>
manager/src/main/res/values-tr/strings.xml:85:    <string name="home_app_management_view_authorized_apps">Yetkilendirilmiş uygulamaları yönetmek için dokunun</string>
manager/src/main/res/values-tr/strings.xml-86-    <string name="settings_start_on_boot_summary">Rootlu cihazlar için, Shizuku sistem açılışı sırasında otomatik olarak başlayabilir</string>
manager/src/main/res/values-tr/strings.xml-87-    <string name="settings_start_on_boot">Sistem açılışında başlat (root)</string>
manager/src/main/res/values-tr/strings.xml-88-    <string name="grant_dialog_button_allow_always">Her zaman izin ver</string>
manager/src/main/res/values-tr/strings.xml-89-    <string name="grant_dialog_button_deny">Reddet</string>
manager/src/main/res/values-tr/strings.xml-90-    <string name="permission_warning_template"><b>%1$s</b> uygulamasına %2$s için izin verilsin mi\?</string>
manager/src/main/res/values-tr/strings.xml-91-    <string name="terminal_tutorial_3_description">Bazı ipuçları: %1$s’e yürütme izni verin ve %2$s’a ekleyin, %1$s’i doğrudan kullanabileceksiniz.</string>
manager/src/main/res/values-tr/strings.xml-92-    <string name="home_wireless_adb_description">Android 11 ve üzeri sürümlerde, Kablosuz hata ayıklama ve Shizuku\'yu cihazınızdan bir bilgisayara bağlanmadan direkt aktif edebilirsiniz.&lt;p&gt;Lütfen öncelikle adım adım kılavuz\'u inceleyin.</string>
manager/src/main/res/values-tr/strings.xml:93:    <string name="adb_pairing_tutorial_content_miui">MIUI kullanıcılarının sistem ayarlarında \"Bildirim\" - \"Bildirim gölgesi\"nden bildirim stilini \"Android\" olarak değiştirmeleri gerekebilir.</string>
manager/src/main/res/values-tr/strings.xml-94-    <string name="home_terminal_title">Shizuku’yu terminal uygulamalarında kullanın</string>
manager/src/main/res/values-tr/strings.xml-95-    <string name="home_terminal_description">Sevdiğiniz terminal uygulamalarında Shizuku aracılığıyla komutları çalıştırın</string>
manager/src/main/res/values-tr/strings.xml-96-    <string name="terminal_tutorial_1">İlk olarak, dosyaları istediğiniz yere dışa aktarın. İki dosya bulacaksınız, %1$s ve %2$s.</string>
manager/src/main/res/values-tr/strings.xml-97-    <string name="terminal_tutorial_1_description">Seçilen klasörde aynı ada sahip dosyalar varsa bunlar silinecektir.
manager/src/main/res/values-tr/strings.xml-98-\n
manager/src/main/res/values-tr/strings.xml-99-\nDışa aktarma işlevi SAF’yi (Depolama Erişim Çerçevesi) kullanır. MIUI’ın SAF işlevlerini bozduğu bildirildi. MIUI kullanıyorsanız, dosyayı Shizuku’nun apk’sinden çıkarmanız veya GitHub’dan indirmeniz gerekebilir.</string>
manager/src/main/res/values-tr/strings.xml-100-    <string name="terminal_export_files">Dosyaları dışa aktar</string>
manager/src/main/res/values-tr/strings.xml:101:    <string name="adb_pairing_tutorial_content_notification">Shizuku’dan bir bildirim eşleştirmeyi tamamlamanıza yardım edecek.</string>
manager/src/main/res/values-tr/strings.xml:102:    <string name="adb_pairing_tutorial_content_steps">\"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" girin. \"Cihazı eşleştirme kodu ile eşleştir\"e dokunun, altı haneli bir kod göreceksiniz.</string>
manager/src/main/res/values-tr/strings.xml:103:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Eşleştirmeyi tamamlamak için kodu bildirime girin.</string>
manager/src/main/res/values-tr/strings.xml-104-    <string name="rish_description">%1$s ile herhangi bir terminal uygulamasında Shizuku\'nun shell run\'larına bağlanabilir ve bunlarla etkileşim kurabilirsiniz. &lt;p&gt;%1$s ayrıntılı kullanımı hakkında, belgeyi görüntülemek için dokunun.</string>
manager/src/main/res/values-tr/strings.xml:105:    <string name="adb_pairing_tutorial_title">Shizuku’yu cihazınızla eşleştirin</string>
manager/src/main/res/values-tr/strings.xml-106-    <string name="home_root_description_sui">Magisk kullanıyorsanız, %1$s’yi deneyebilirsiniz. Kök kullanıcıları için sonunda Shizuku’nun yerini alacak. %2$s’yi kullanmak için mevcut uygulamaların biraz değişmesi gerektiğini unutmayın.</string>
manager/src/main/res/values-tr/strings.xml-107-    <string name="notification_settings">Bildirim seçenekleri</string>
manager/src/main/res/values-tr/strings.xml:108:    <string name="adb_pairing_tutorial_content_notification_blocked">Eşleştirme işlemi, Shizuku\'dan gelen bir bildirimle etkileşim kurmanızı gerektirir. Lütfen Shizuku\'nun bildirim göndermesine izin verin.</string>
manager/src/main/res/values-tr/strings.xml-109-    <string name="terminal_tutorial_2">Ardından, %1$s’i açıp düzenlemek için herhangi bir metin düzenleyiciyi kullanın.</string>
manager/src/main/res/values-tr/strings.xml-110-    <string name="terminal_tutorial_2_description">Örneğin, Shizuku\'yu %1$s içinde kullanmak istiyorsanız, %2$s\'yi %3$s ile değiştirmelisiniz (%4$s, %1$s paketinin adıdır).</string>
manager/src/main/res/values-tr/strings.xml-111-    <string name="terminal_tutorial_3">Son olarak, dosyaları terminal uygulamanızın erişebileceği bir yere taşıyın, Shizuku aracılığıyla komutları çalıştırmak için %1$s kullanabileceksiniz.</string>
manager/src/main/res/values-tr/strings.xml-112-    <string name="home_wireless_adb_description_pre_11">Android 11 ve önceki sürümlerde, Kablosuz hata ayıklama’yı aktif etmek için bir bilgisayara bağlanmak gereklidir.</string>
manager/src/main/res/values-tr/strings.xml-113-    <string name="home_wireless_adb_view_guide_button">Adım adım kılavuz</string>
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
manager/src/main/res/values-tr/strings.xml-125-    <string name="permission_description">Uygulamanın Shizuku’yu kullanmasına izin verin.</string>
manager/src/main/res/values-tr/strings.xml:126:    <string name="adb_pairing_tutorial_content_miui_2">Aksi takdirde, bildirimden eşleştirme kodunu giremeyebilirsiniz.</string>
manager/src/main/res/values-tr/strings.xml:127:    <string name="adb_pairing_tutorial_content_network">Shizuku’nun yerel ağa erişmesi gerekiyor. Ağ izni tarafından kontrol edilir.</string>
manager/src/main/res/values-tr/strings.xml:128:    <string name="adb_pairing_tutorial_content_left_is_clickable">Lütfen, \"Kablosuz hata ayıklama\" seçeneğinin sol kısmının tıklanabilir olduğunu, dokunulduğunda yeni bir sayfa açılacağını unutmayın. Yalnızca sağdaki düğmeyi açmak yanlıştır.</string>
manager/src/main/res/values-tr/strings.xml:129:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Bazı sistemler (MIUI gibi), uygulama standart olarak ön plan hizmetini kullansa bile, arka planda çalıştıklarında ağa erişmesine izin vermez. Lütfen bu tür sistemlerde Shizuku için pil optimizasyon özelliklerini devre dışı bırakın.</string>
manager/src/main/res/values-tr/strings.xml-130-    <string name="settings_use_system_color">Sistem tema rengini kullan</string>
manager/src/main/res/values-tr/strings.xml-131-    <string name="home_adb_is_limited_title">Fazladan bi adım daha yapmanız gerekiyor</string>
manager/src/main/res/values-tr/strings.xml-132-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Eğer sürekli arıyorsa lütfen \"Wireless Debugging\" ayarını kapatıp açmayı deneyin.</string>
manager/src/main/res/values-tr/strings.xml-133-    <string name="home_app_management_empty">Shizuku iznine ihtiyaç duyan uygulamalar burada gösterilir.</string>
--
manager/src/main/res/values-sl/strings.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/values-sl/strings.xml-2-<resources>
manager/src/main/res/values-sl/strings.xml:3:    <string name="notification_adb_pairing_succeed_title">Seznanitev uspešna</string>
manager/src/main/res/values-sl/strings.xml:4:    <string name="notification_adb_pairing_working_title">Seznanitev v teku</string>
manager/src/main/res/values-sl/strings.xml:5:    <string name="notification_adb_pairing_stop_searching">Ustavi iskanje</string>
manager/src/main/res/values-sl/strings.xml:6:    <string name="notification_adb_pairing_service_found_title">Storitev za seznanjanje najdena</string>
manager/src/main/res/values-sl/strings.xml:7:    <string name="notification_adb_pairing_searching_for_service_title">Iskanje storitve za seznanjanje</string>
manager/src/main/res/values-sl/strings.xml:8:    <string name="notification_adb_pairing_input_paring_code">Vnesite seznantitveno kodo</string>
manager/src/main/res/values-sl/strings.xml:9:    <string name="notification_channel_adb_pairing">Seznanjanje brezžičnega razhroščevanja</string>
manager/src/main/res/values-sl/strings.xml-10-    <string name="notification_working">V teku…</string>
manager/src/main/res/values-sl/strings.xml-11-    <string name="notification_service_start_no_root">Neuspešna zahteva za root dovoljenje.</string>
manager/src/main/res/values-sl/strings.xml-12-    <string name="notification_service_start_failed">Zagon storitve Shizuku ni uspel.</string>
manager/src/main/res/values-sl/strings.xml-13-    <string name="notification_service_starting">Storitev Shizuku se zaganja…</string>
--
manager/src/main/res/values-sl/strings.xml-19-    <string name="settings_use_system_color">Uporabi sistemsko barvo teme</string>
manager/src/main/res/values-sl/strings.xml-20-    <string name="settings_start_on_boot_summary">Za naprave z rootom, se lahko Shizuku zažene avtomatsko na zagonu</string>
manager/src/main/res/values-sl/strings.xml-21-    <string name="settings_start_on_boot">Zaženi na zagonu (root)</string>
manager/src/main/res/values-sl/strings.xml-22-    <string name="settings_translation_summary">Pomagajte nam prevajati %s v vaš jezik</string>
manager/src/main/res/values-sl/strings.xml:23:    <string name="dialog_adb_pairing_message">Prosimo, začnite z seznanitvijo po teh korakih: \"Nastavitve za razvijalce\" - \"Seznanjanje naprave z seznantitveno kodo\".
manager/src/main/res/values-sl/strings.xml-24-\n
manager/src/main/res/values-sl/strings.xml-25-\nKo se proces seznanjanja začne, boste lahko vnesli kodo za seznanitev.</string>
manager/src/main/res/values-sl/strings.xml-26-    <string name="dialog_wireless_adb_not_enabled">Brezžično razhroščevanje ni omogočeno.
manager/src/main/res/values-sl/strings.xml-27-\nPozor! Pred Androidom 11, je za omogočanje brezžičnega razhroščevanja potreben računalnik.</string>
manager/src/main/res/values-sl/strings.xml-28-    <string name="cannot_connect_port">Povezava z storitvijo za brezžično razhroščevanje se ne more vzpostaviti.</string>
manager/src/main/res/values-sl/strings.xml-29-    <string name="paring_code_is_wrong">Koda za seznanitev je napačna.</string>
manager/src/main/res/values-sl/strings.xml:30:    <string name="dialog_adb_pairing_paring_code">Koda za seznanitev</string>
manager/src/main/res/values-sl/strings.xml:31:    <string name="dialog_adb_pairing_discovery">Iskanje storitve za seznanjanje</string>
manager/src/main/res/values-sl/strings.xml:32:    <string name="dialog_adb_pairing_title">Seznani z napravo</string>
manager/src/main/res/values-sl/strings.xml:33:    <string name="adb_pairing">Seznanjanje</string>
manager/src/main/res/values-sl/strings.xml-34-    <string name="dialog_adb_invalid_port">Vrata so število v obsegu od 1 do 65535.</string>
manager/src/main/res/values-sl/strings.xml-35-    <string name="home_adb_description">Za naprave brez root-a, potrebujete adb, da zaženete Shizuku (potrebna je računalniška povezava). Ta proces je potrebno ponoviti vsakič, ko se naprava ponovno zažene. Prosimo <b><a href="%1$s">preberite pomoč</a></b>.</string>
manager/src/main/res/values-sl/strings.xml-36-    <string name="dialog_adb_port">Vrata</string>
manager/src/main/res/values-sl/strings.xml-37-    <string name="dialog_adb_discovery_message">Prosimo omogočite \"Brezžično razhroščevanje\" v \"Nastavitvah za razvijalce\". \"Brezžično razhroščevanje\" je avtomatsko onemogočeno, ko se spremeni omrežje.
--
manager/src/main/res/values-sr/strings.xml-18-    <string name="home_status_service_version_update">Verzija %2$s, %1$s&lt;br&gt;Počni ispočetka zbog ažuriranja na verziju%3$s</string>
manager/src/main/res/values-sr/strings.xml-19-    <string name="home_status_service_version">Verzija %2$s, %1$s</string>
manager/src/main/res/values-sr/strings.xml-20-    <string name="home_status_service_not_running">%1$s se ne izvršava</string>
manager/src/main/res/values-sr/strings.xml-21-    <string name="home_status_service_is_running">%1$s se izvršava</string>
manager/src/main/res/values-sr/strings.xml:22:    <string name="dialog_adb_pairing_title">Upari sa uređajem</string>
manager/src/main/res/values-sr/strings.xml:23:    <string name="dialog_adb_pairing_discovery">Traženje uređaja za uparivanje</string>
manager/src/main/res/values-sr/strings.xml:24:    <string name="dialog_adb_pairing_paring_code">Kód za uparivanje</string>
manager/src/main/res/values-sr/strings.xml-25-    <string name="paring_code_is_wrong">Kód za uparivanje je pogrešan.</string>
manager/src/main/res/values-sr/strings.xml-26-    <string name="cannot_connect_port">Nemoguće je povezivanje sa uslugom bežičnog otklanjanje grešaka.</string>
manager/src/main/res/values-sr/strings.xml-27-    <string name="dialog_wireless_adb_not_enabled">Bežično otklanjanje grešaka nije omogućeno.
manager/src/main/res/values-sr/strings.xml-28-\nPrimedba: Pre Android-a 11, omogućavanje bežičnog otklanjanja grešaka bilo je uslovljeno postojanjem konekcije sa računarom.</string>
manager/src/main/res/values-sr/strings.xml:29:    <string name="dialog_adb_pairing_message">"Molim Vas, započnite proces uparivanja prateći sledeće korake: \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\" - \"Uparivanje  uređaja pomoću kóda za uparivanje\".
manager/src/main/res/values-sr/strings.xml-30-\n
manager/src/main/res/values-sr/strings.xml-31-\nNakon uspešno izvršenog početka procesa uparivanja, moći ćete da unesete kód za uparivanje."</string>
manager/src/main/res/values-sr/strings.xml:32:    <string name="adb_pairing_requires_multi_window">Molim Vas, najpre izaberite režim podeljenog ekrana, odnosno režim više prozora.</string>
manager/src/main/res/values-sr/strings.xml-33-    <string name="adb_error_key_store">Neuspešno generisanje ključa za bežično otklanjanje grešaka.
manager/src/main/res/values-sr/strings.xml-34-\nOvo je možda iz razloga što je mehanizam skladišta ključeva ovog uređaja neispravan.</string>
manager/src/main/res/values-sr/strings.xml-35-    <string name="adb_pair_required">Molim Vas, najpre prođite kroz korake za uparivanje uređaja.</string>
manager/src/main/res/values-sr/strings.xml-36-    <string name="development_settings">Razvojne opcije programera</string>
manager/src/main/res/values-sr/strings.xml-37-    <string name="notification_settings">Opcije obaveštenja</string>
manager/src/main/res/values-sr/strings.xml:38:    <string name="adb_pairing_tutorial_title">Uparite Shizuku sa Vašim uređajem</string>
manager/src/main/res/values-sr/strings.xml:39:    <string name="adb_pairing_tutorial_content_notification">Notifikacija iz Shizuku aplikacije će Vam pomoći da dovršite uparivanje.</string>
manager/src/main/res/values-sr/strings.xml:40:    <string name="adb_pairing_tutorial_content_steps">Otvorite sekciju \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\". Dodirnite \"Uparivanje uređaja pomoću kóda za uparivanje\" i pojaviće Vam se 6-cifreni kód.</string>
manager/src/main/res/values-sr/strings.xml-41-</resources>
--
manager/src/main/res/values-es/strings.xml-15-    <string name="home_adb_dialog_view_command_button_send">Enviar</string>
manager/src/main/res/values-es/strings.xml-16-    <string name="home_wireless_adb_title">Iniciar vía Depuración inalámbrica</string>
manager/src/main/res/values-es/strings.xml-17-    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
manager/src/main/res/values-es/strings.xml-18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
manager/src/main/res/values-es/strings.xml:19:    <string name="adb_pairing">Vinculando</string>
manager/src/main/res/values-es/strings.xml:20:    <string name="adb_paired">Vinculado</string>
manager/src/main/res/values-es/strings.xml:21:    <string name="adb_unpair">Desvincular</string>
manager/src/main/res/values-es/strings.xml-22-    <string name="home_root_title">Iniciar (dispositivo rooteado)</string>
manager/src/main/res/values-es/strings.xml-23-    <string name="home_root_description_sui">Si esta usando Magisk, puedes probar %1$s. Para usuarios de root, esto eventualmente reemplazará Shizuku. Nota, aplicaciones existentes necesitan cambiar un poco para usar %2$s.</string>
manager/src/main/res/values-es/strings.xml-24-    <string name="home_root_button_start">Iniciar</string>
manager/src/main/res/values-es/strings.xml-25-    <string name="home_wireless_adb_button_stop">Detener</string>
manager/src/main/res/values-es/strings.xml-26-    <string name="home_root_button_restart">Reiniciar</string>
manager/src/main/res/values-es/strings.xml-27-    <string name="home_app_management_title">Gestión de aplicaciones</string>
manager/src/main/res/values-es/strings.xml:28:    <string name="home_app_management_view_authorized_apps">Toque para administrar aplicaciones autorizadas</string>
manager/src/main/res/values-es/strings.xml-29-    <string name="home_learn_more_description">Aprende a desarrollar con Shizuku</string>
manager/src/main/res/values-es/strings.xml-30-    <string name="app_management_item_summary_requires_root">* requiere que Shizuku se ejecute con root</string>
manager/src/main/res/values-es/strings.xml-31-    <string name="app_management_dialog_adb_is_limited_message">Es muy posible que el fabricante de su dispositivo haya limitado el permiso de ADB.&lt;p&gt;Puede que encuentre una solución para su sistema en &lt;b&gt;&lt;a href=\"%1$s\"&gt;este documento&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-es/strings.xml-32-    <string name="home_adb_is_limited_description">El fabricante de su dispositivo ha restringido los permisos ADB y las aplicaciones que usan Shizuku no funcionarán correctamente.
--
manager/src/main/res/values-es/strings.xml-36-\nTal vez necesite reiniciar Shizuku para que la operación surta efecto.</string>
manager/src/main/res/values-es/strings.xml-37-    <string name="home_terminal_title">Usar Shizuku en la consola de comandos</string>
manager/src/main/res/values-es/strings.xml-38-    <string name="home_terminal_description">Ejecute comandos atravez de Shizuku en las aplicaciones de terminal que mas le gusten</string>
manager/src/main/res/values-es/strings.xml-39-    <string name="home_adb_is_limited_title">Necesitas dar un paso más</string>
manager/src/main/res/values-es/strings.xml:40:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
manager/src/main/res/values-es/strings.xml:41:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:42:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
manager/src/main/res/values-es/strings.xml-43-    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
manager/src/main/res/values-es/strings.xml-44-    <string name="cannot_connect_port">No se pudo conectar al servicio de depuración inalámbrica.</string>
manager/src/main/res/values-es/strings.xml:45:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
manager/src/main/res/values-es/strings.xml:46:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
manager/src/main/res/values-es/strings.xml-47-    <string name="adb_error_key_store">No fue posible generar la clave de la depuración inalámbrica.
manager/src/main/res/values-es/strings.xml-48-\nEsto podría ser a causa de que el mecanismo de almacenamiento de claves (KeyStore) de este dispositivo este roto.</string>
manager/src/main/res/values-es/strings.xml-49-    <string name="adb_pair_required">Por favor, ve al paso de emparejamiento primero.</string>
manager/src/main/res/values-es/strings.xml-50-    <string name="development_settings">Opciones para desarrolladores</string>
manager/src/main/res/values-es/strings.xml-51-    <string name="notification_settings">Opciones de notificación</string>
manager/src/main/res/values-es/strings.xml:52:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
manager/src/main/res/values-es/strings.xml:53:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
manager/src/main/res/values-es/strings.xml:54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
manager/src/main/res/values-es/strings.xml:55:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
manager/src/main/res/values-es/strings.xml:56:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
manager/src/main/res/values-es/strings.xml:57:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
manager/src/main/res/values-es/strings.xml:58:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
manager/src/main/res/values-es/strings.xml-59-    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
manager/src/main/res/values-es/strings.xml-60-    <string name="dialog_adb_discovery_message">Por favor activa \"Depuración inalámbrica\" en \"Opciones de Desarrollador\". \" Depuración inalámbrica\" se desactiva automáticamente cuando la red cambia.
manager/src/main/res/values-es/strings.xml-61-\n
manager/src/main/res/values-es/strings.xml-62-\nNota, no deshabilite las \"Opciones de Desarrollador\" o \"Depuración USB\", de lo contrario, Shizuku se detendrá.</string>
manager/src/main/res/values-es/strings.xml-63-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, intente deshabilitar y volver a habilitar \"Depuración inalámbrica\" si es que no deja de seguir en búsqueda.</string>
manager/src/main/res/values-es/strings.xml-64-    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
manager/src/main/res/values-es/strings.xml-65-\nNota, versiones anteriores a Android 11, para habilitar depuración inalámbrica, la conexión a una computadora es requerida.</string>
manager/src/main/res/values-es/strings.xml:66:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
manager/src/main/res/values-es/strings.xml-67-\n
manager/src/main/res/values-es/strings.xml-68-\nDespués de que el proceso de vinculación empiece, usted podrá introducir el código de sincronización\".</string>
manager/src/main/res/values-es/strings.xml:69:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
manager/src/main/res/values-es/strings.xml:70:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
manager/src/main/res/values-es/strings.xml:71:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
manager/src/main/res/values-es/strings.xml:72:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
manager/src/main/res/values-es/strings.xml-73-    <string name="home_root_description">Además, Shizuku puede iniciarse automáticamente al arrancar el sistema. Si no es así, por favor compruebe si su sistema o si herramientas de terceros no han restringido Shizuku. &lt;br&gt;Puede consultar en %s.</string>
manager/src/main/res/values-es/strings.xml-74-    <string name="home_learn_more_title">Aprenda sobre Shizuku</string>
manager/src/main/res/values-es/strings.xml-75-    <string name="app_management_dialog_adb_is_limited_title">El permiso de ADB es limitado</string>
manager/src/main/res/values-es/strings.xml-76-    <string name="settings_translation">Participar en la traducción</string>
--
manager/src/main/res/values-es/strings.xml-96-    <string name="grant_dialog_button_allow_always">Permitir siempre</string>
manager/src/main/res/values-es/strings.xml-97-    <string name="permission_warning_template">Permitir <b>%1$s</b> en %2$s\?</string>
manager/src/main/res/values-es/strings.xml-98-    <string name="permission_description">Permitir que la aplicación use Shizuku.</string>
manager/src/main/res/values-es/strings.xml-99-    <string name="permission_label">acceso Shizuku</string>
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
manager/src/main/res/values-es/strings.xml-110-    <string name="notification_working">En proceso…</string>
manager/src/main/res/values-es/strings.xml-111-    <string name="notification_service_start_no_root">Fallo al pedir permisos root.</string>
manager/src/main/res/values-es/strings.xml-112-    <string name="notification_service_start_failed">El inicio del servicio Shizuku a fallado.</string>
manager/src/main/res/values-es/strings.xml-113-    <string name="notification_service_starting">El servicio Shizuku está iniciandose…</string>
--
manager/src/main/res/values-es/strings.xml-129-    <string name="terminal_tutorial_2">Luego, use cualquier editor de texto para abrir y editar %1$s.</string>
manager/src/main/res/values-es/strings.xml-130-    <string name="terminal_export_files">Exportar archivos</string>
manager/src/main/res/values-es/strings.xml-131-    <string name="terminal_tutorial_1">Primero, exporte archivos a cualquier lugar que desee. Encontrará dos archivos, %1$s y %2$s.</string>
manager/src/main/res/values-es/strings.xml-132-    <string name="home_app_management_empty">Las aplicaciones que han solicitado o declarado Shizuku se mostrarán aquí.</string>
manager/src/main/res/values-es/strings.xml:133:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-es/strings.xml-134-        <item quantity="one">Autorizado el %d de la aplicacion</item>
manager/src/main/res/values-es/strings.xml-135-        <item quantity="many">Autorizadas %d aplicaciones</item>
manager/src/main/res/values-es/strings.xml-136-        <item quantity="other">Autorizadas %d aplicaciones</item>
manager/src/main/res/values-es/strings.xml-137-    </plurals>
--
manager/src/main/res/values-es/strings.xml-151-    <string name="home_stop_description">El servicio Shizuku está activo. Puedes detenerlo aquí.</string>
manager/src/main/res/values-es/strings.xml-152-    <string name="home_stop_button">Detener Shizuku</string>
manager/src/main/res/values-es/strings.xml-153-
manager/src/main/res/values-es/strings.xml-154-    <string name="adb_pair">Vincular</string>
manager/src/main/res/values-es/strings.xml:155:    <string name="dialog_adb_pairing_failed">No se pudo completar el emparejamiento. Comprueba el código e inténtalo de nuevo.</string>
manager/src/main/res/values-es/strings.xml-156-</resources>
--
manager/src/main/res/values-vi/strings.xml-14-\n
manager/src/main/res/values-vi/strings.xml-15-\nLưu ý, không vô hiệu hóa \"Tùy chọn nhà phát triển\" hoặc \"Gỡ lỗi USB\", nếu không Shizuku sẽ bị dừng.</string>
manager/src/main/res/values-vi/strings.xml-16-    <string name="dialog_adb_port">Cổng</string>
manager/src/main/res/values-vi/strings.xml-17-    <string name="dialog_adb_invalid_port">Cổng là một số nguyên nằm trong khoảng từ 1 đến 65535.</string>
manager/src/main/res/values-vi/strings.xml:18:    <string name="dialog_adb_pairing_title">Ghép nối với thiết bị</string>
manager/src/main/res/values-vi/strings.xml:19:    <string name="dialog_adb_pairing_discovery">Đang tìm kiếm dịch vụ ghép nối</string>
manager/src/main/res/values-vi/strings.xml:20:    <string name="dialog_adb_pairing_paring_code">Mã ghép nối</string>
manager/src/main/res/values-vi/strings.xml:21:    <string name="adb_pairing">Ghép nối</string>
manager/src/main/res/values-vi/strings.xml:22:    <string name="adb_pairing_requires_multi_window">Vui lòng vào chế độ chia đôi màn hình (đa cửa sổ) trước.</string>
manager/src/main/res/values-vi/strings.xml:23:    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
manager/src/main/res/values-vi/strings.xml-24-    <string name="home_root_title">Bắt đầu (cho các thiết bị đã root)</string>
manager/src/main/res/values-vi/strings.xml-25-    <string name="home_root_button_start">Bắt đầu</string>
manager/src/main/res/values-vi/strings.xml-26-    <string name="home_root_button_restart">Khởi động lại</string>
manager/src/main/res/values-vi/strings.xml:27:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-vi/strings.xml-28-        <item quantity="other">Đã ủy quyền %d ứng dụng</item>
manager/src/main/res/values-vi/strings.xml-29-    </plurals>
manager/src/main/res/values-vi/strings.xml:30:    <string name="home_app_management_view_authorized_apps">Nhấn để quản lý các ứng dụng được ủy quyền</string>
manager/src/main/res/values-vi/strings.xml-31-    <string name="home_root_description_sui">Nếu bạn đang sử dụng Magisk, bạn có thể thử %1$s. Đối với người dùng root, nó cuối cùng sẽ thay thế Shizuku. Lưu ý, các ứng dụng hiện có cần thay đổi một chút để sử dụng %2$s.</string>
manager/src/main/res/values-vi/strings.xml-32-    <string name="adb_error_key_store">Không thể tạo khóa để gỡ lỗi không dây.
manager/src/main/res/values-vi/strings.xml-33-\nĐiều này có thể do cơ chế KeyStore của thiết bị này bị hỏng.</string>
manager/src/main/res/values-vi/strings.xml-34-    <string name="adb_pair_required">Vui lòng thực hiện bước ghép nối trước.</string>
--
manager/src/main/res/values-vi/strings.xml-88-    <string name="paring_code_is_wrong">Mã ghép nối sai.</string>
manager/src/main/res/values-vi/strings.xml-89-    <string name="cannot_connect_port">Không thể kết nối với dịch vụ gỡ lỗi không dây.</string>
manager/src/main/res/values-vi/strings.xml-90-    <string name="dialog_wireless_adb_not_enabled">Gỡ lỗi không dây không được kích hoạt.
manager/src/main/res/values-vi/strings.xml-91-\nLưu ý, trước Android 11, để kích hoạt tính năng gỡ lỗi không dây, kết nối máy tính là điều bắt buộc.</string>
manager/src/main/res/values-vi/strings.xml:92:    <string name="dialog_adb_pairing_message">Vui lòng bắt đầu ghép nối theo các bước sau: \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi không dây\" - \"Ghép nối thiết bị bằng mã ghép nối\".
manager/src/main/res/values-vi/strings.xml-93-\n
manager/src/main/res/values-vi/strings.xml-94-\nSau khi quá trình ghép nối bắt đầu, bạn sẽ có thể nhập mã ghép nối.</string>
manager/src/main/res/values-vi/strings.xml-95-    <string name="home_root_description">Ngoài ra, Shizuku có thể được khởi động tự động khi khởi động. Nếu không, vui lòng kiểm tra xem hệ thống của bạn hoặc các công cụ của bên thứ ba có hạn chế Shizuku hay không.&lt;br&gt;Bạn có thể tham khảo %s.</string>
manager/src/main/res/values-vi/strings.xml-96-    <string name="terminal_tutorial_1_description">Nếu có các tệp trùng tên trong thư mục đã chọn, chúng sẽ bị xóa.
--
manager/src/main/res/values-vi/strings.xml-99-    <string name="app_management_dialog_adb_is_limited_message">Rất có thể nhà sản xuất thiết bị của bạn giới hạn quyền của adb.&lt;p&gt;Có thể có giải pháp cho hệ thống của bạn trong &lt;b&gt;&lt;a href=\"%1$s\"&gt;tài liệu này&lt;/a&gt;&lt;/b&gt;.</string>
manager/src/main/res/values-vi/strings.xml-100-    <string name="terminal_tutorial_2_description">Ví dụ, nếu bạn muốn sử dụng Shizuku trong %1$s, bạn nên thay thế %2$s bằng %3$s (%4$s là tên gói của %1$s).</string>
manager/src/main/res/values-vi/strings.xml-101-    <string name="terminal_tutorial_3_description">Một số mẹo: cấp quyền thực thi cho %1$s và thêm quyền đó vào %2$s, bạn sẽ có thể sử dụng %1$s trực tiếp.</string>
manager/src/main/res/values-vi/strings.xml-102-    <string name="home_wireless_adb_description_pre_11">Trước Android 11, kết nối với máy tính là yêu cầu bắt buộc để bật Gỡ lỗi không dây.</string>
manager/src/main/res/values-vi/strings.xml:103:    <string name="notification_adb_pairing_stop_searching">Dừng tìm kiếm</string>
manager/src/main/res/values-vi/strings.xml:104:    <string name="adb_pairing_tutorial_content_miui">Người dùng MIUI có thể cần chuyển kiểu thông báo sang \"Android\" từ \"Thông báo\" - \"Bóng thông báo\" trong cài đặt hệ thống.</string>
manager/src/main/res/values-vi/strings.xml:105:    <string name="notification_adb_pairing_succeed_text">Bạn có thể khởi động dịch vụ Shizuku ngay bây giờ.</string>
manager/src/main/res/values-vi/strings.xml:106:    <string name="notification_adb_pairing_failed_title">Ghép nối thất bại</string>
manager/src/main/res/values-vi/strings.xml:107:    <string name="notification_adb_pairing_retry">Thử lại</string>
manager/src/main/res/values-vi/strings.xml:108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Nhập mã vào thông báo để hoàn tất quá trình ghép nối.</string>
manager/src/main/res/values-vi/strings.xml:109:    <string name="adb_pairing_tutorial_content_notification">Một thông báo từ Shizuku sẽ giúp bạn hoàn thành việc ghép nối.</string>
manager/src/main/res/values-vi/strings.xml:110:    <string name="adb_pairing_tutorial_content_steps">Nhập \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi qua Wi-Fi\". Nhấn vào \"Ghép nối thiết bị bằng mã ghép nối\", bạn sẽ thấy một mã gồm sáu chữ số.</string>
manager/src/main/res/values-vi/strings.xml:111:    <string name="adb_pairing_tutorial_title">Ghép nối Shizuku với thiết bị của bạn</string>
manager/src/main/res/values-vi/strings.xml-112-    <string name="notification_settings">Tùy chọn thông báo</string>
manager/src/main/res/values-vi/strings.xml:113:    <string name="adb_pairing_tutorial_content_notification_blocked">Quá trình ghép nối cần bạn tương tác với thông báo từ Shizuku. Vui lòng cho phép Shizuku đăng thông báo.</string>
manager/src/main/res/values-vi/strings.xml:114:    <string name="notification_channel_adb_pairing">Ghép nối gỡ lỗi qua Wi-Fi</string>
manager/src/main/res/values-vi/strings.xml:115:    <string name="notification_adb_pairing_input_paring_code">Nhập mã ghép nối</string>
manager/src/main/res/values-vi/strings.xml-116-    <string name="home_wireless_adb_view_guide_button">Hướng dẫn từng bước</string>
manager/src/main/res/values-vi/strings.xml:117:    <string name="adb_pairing_tutorial_content_finish">Quay lại với Shizuku và khởi động Shizuku.</string>
manager/src/main/res/values-vi/strings.xml:118:    <string name="notification_adb_pairing_searching_for_service_title">Đang tìm kiếm dịch vụ ghép nối</string>
manager/src/main/res/values-vi/strings.xml:119:    <string name="notification_adb_pairing_service_found_title">Đã tìm thấy dịch vụ ghép nối</string>
manager/src/main/res/values-vi/strings.xml:120:    <string name="notification_adb_pairing_working_title">Đang trong quá trình ghép nối</string>
manager/src/main/res/values-vi/strings.xml:121:    <string name="notification_adb_pairing_succeed_title">Ghép nối thành công</string>
manager/src/main/res/values-vi/strings.xml-122-    <string name="home_wireless_adb_description">Trên Android 11 trở lên, bạn có thể bật tính năng Gỡ lỗi không dây và khởi động Shizuku trực tiếp từ thiết bị của mình mà không cần kết nối với máy tính.&lt;p&gt;Vui lòng xem hướng dẫn từng bước trước.</string>
manager/src/main/res/values-vi/strings.xml:123:    <string name="adb_pairing_tutorial_content_miui_2">Nếu không, bạn có thể không nhập được mã ghép nối từ thông báo.</string>
manager/src/main/res/values-vi/strings.xml:124:    <string name="adb_pairing_tutorial_content_left_is_clickable">Xin lưu ý, phần bên trái của tùy chọn \"Gỡ lỗi không dây\" có thể nhấn được, nhấn vào nó sẽ mở ra một trang mới. Chỉ điều chỉnh công tắc ở bên phải là không chính xác.</string>
manager/src/main/res/values-vi/strings.xml:125:    <string name="adb_pairing_tutorial_content_network">Shizuku cần truy cập mạng cục bộ. Nó được kiểm soát bởi sự cho phép của mạng.</string>
manager/src/main/res/values-vi/strings.xml:126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Một số hệ thống (chẳng hạn như MIUI) không cho phép ứng dụng truy cập mạng khi chúng không hiển thị, ngay cả khi ứng dụng sử dụng dịch vụ nền trước làm tiêu chuẩn. Vui lòng tắt các tính năng tối ưu hóa pin cho Shizuku trên các hệ thống như vậy.</string>
manager/src/main/res/values-vi/strings.xml-127-    <string name="settings_use_system_color">Sử dụng màu chủ đề hệ thống</string>
manager/src/main/res/values-vi/strings.xml-128-    <string name="home_app_management_empty">Các ứng dụng đã yêu cầu hoặc khai báo Shizuku sẽ hiển thị ở đây.</string>
manager/src/main/res/values-vi/strings.xml-129-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Vui lòng thử tắt và bật \"Gỡ lỗi không dây\" nếu nó tiếp tục tìm kiếm.</string>
manager/src/main/res/values-vi/strings.xml-130-</resources>
--
manager/src/main/res/values-uk/strings.xml-35-    <string name="home_adb_description">Для пристроїв без root потрібно використовувати ADB для запуску Shizuku (потрібне підключення до комп’ютера). Цей процес потрібно повторювати кожного разу, коли пристрій перезавантажується. Будь ласка, <b><a href="%1$s">прочитайте довідку</a></b>.</string>
manager/src/main/res/values-uk/strings.xml-36-    <string name="home_adb_title">Почніть з підключення до ПК</string>
manager/src/main/res/values-uk/strings.xml-37-    <string name="home_root_title"><![CDATA[Запустіть службу з root доступом]]></string>
manager/src/main/res/values-uk/strings.xml-38-    <string name="toast_copied_to_clipboard_with_text"><b>%s</b> скопійовано в буфер обміну.</string>
manager/src/main/res/values-uk/strings.xml:39:    <string name="home_app_management_view_authorized_apps"><![CDATA[Натисніть для перегляду авторизованих додатків]]></string>
manager/src/main/res/values-uk/strings.xml-40-    <string name="home_adb_dialog_view_command_message"><![CDATA[<font face="monospace">%1$s</font><br><br>* Є деякі інші міркування, будь ласка, підтвердьте, що ви прочитали довідку спочатку.]]></string>
manager/src/main/res/values-uk/strings.xml-41-    <string name="toast_copied_to_clipboard">%s
manager/src/main/res/values-uk/strings.xml-42-\nскопійовано в буфер обміну.</string>
manager/src/main/res/values-uk/strings.xml-43-    <string name="translation_contributors">Nederlands, vitalitk</string>
manager/src/main/res/values-uk/strings.xml-44-    <string name="grant_dialog_button_allow_always">Завжди дозволяти</string>
manager/src/main/res/values-uk/strings.xml-45-    <string name="grant_dialog_button_deny">Заборонити</string>
manager/src/main/res/values-uk/strings.xml-46-    <string name="permission_warning_template">Дозволити додатку <b>%1$s</b> таке: %2$s\?</string>
manager/src/main/res/values-uk/strings.xml-47-    <string name="home_wireless_adb_title">Запуск за допомогою налагоджування через Wi-Fi</string>
manager/src/main/res/values-uk/strings.xml:48:    <string name="adb_pairing_tutorial_content_notification">Повідомлення від Shizuku допоможе вам закінчити парування.</string>
manager/src/main/res/values-uk/strings.xml:49:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введіть код в повідомленні щоб завершити парування.</string>
manager/src/main/res/values-uk/strings.xml:50:    <string name="adb_pairing_tutorial_title">Парувати Shizuku з вашим пристроєм</string>
manager/src/main/res/values-uk/strings.xml-51-    <string name="notification_settings">Налаштування повідомлень</string>
manager/src/main/res/values-uk/strings.xml:52:    <string name="adb_pairing_tutorial_content_notification_blocked">Процес парування потребує, щоб ви взаємодіяли із сповіщенням від Shizuku. Будь ласка, дозвольте Shizuku публікувати сповіщення.</string>
manager/src/main/res/values-uk/strings.xml-53-    <string name="home_wireless_adb_description">Починаючи з Android 11 та вище, ви можете ввімкнути налагодження через WiFi та запустити Shizuku прямо з вашого пристрою, не під\'єднуючись до комп\'ютеру.&lt;p&gt;Будь ласка, спочатку перегляньте інструкцію.</string>
manager/src/main/res/values-uk/strings.xml-54-    <string name="home_wireless_adb_view_guide_button">Покрокова інструкція</string>
manager/src/main/res/values-uk/strings.xml-55-    <string name="dialog_adb_discovery">Пошук сервісу бездротового налагодження</string>
manager/src/main/res/values-uk/strings.xml-56-    <string name="dialog_adb_discovery_message">Будь ласка, увімкніть \"Налагодження через Wi-Fi\" в \"Параметрах розробника\". \"Налагодження через Wi-Fi\" автоматично вимикається при зміні мереж.
manager/src/main/res/values-uk/strings.xml-57-\n
manager/src/main/res/values-uk/strings.xml-58-\nЗверніть увагу, не вимикайте \"Параметри розробника\" чи \"Налагодження USB\", інакше Shizuku буде зупинено.</string>
manager/src/main/res/values-uk/strings.xml-59-    <string name="dialog_adb_port">Порт</string>
manager/src/main/res/values-uk/strings.xml-60-    <string name="dialog_adb_invalid_port">Порт – це ціле число від 1 до 65535.</string>
manager/src/main/res/values-uk/strings.xml:61:    <string name="adb_pairing">Парування</string>
manager/src/main/res/values-uk/strings.xml:62:    <string name="dialog_adb_pairing_title">Спарувати з пристроєм</string>
manager/src/main/res/values-uk/strings.xml:63:    <string name="dialog_adb_pairing_discovery">Пошук сервісу парування</string>
manager/src/main/res/values-uk/strings.xml:64:    <string name="dialog_adb_pairing_paring_code">Код парування</string>
manager/src/main/res/values-uk/strings.xml-65-    <string name="paring_code_is_wrong">Код парування неправильний.</string>
manager/src/main/res/values-uk/strings.xml-66-    <string name="cannot_connect_port">Неможливо під\'\'єднатися до сервісу бездротового налагодження.</string>
manager/src/main/res/values-uk/strings.xml-67-    <string name="dialog_wireless_adb_not_enabled">Налагодження через Wi-Fi не ввімкнено.
manager/src/main/res/values-uk/strings.xml-68-\nЗверніть увагу, до Android 11, щоб увімкнути налагодження через Wi-Fi, під\'\'єднання до ПК обов\'\'язкове.</string>
manager/src/main/res/values-uk/strings.xml:69:    <string name="dialog_adb_pairing_message">Будь ласка, почніть парування, виконавши такі кроки: \"Параметри розробника\" - \"Налагодження через Wi-Fi\" - \"Підключати пристрій за допомогою коду підключення\".
manager/src/main/res/values-uk/strings.xml-70-\n
manager/src/main/res/values-uk/strings.xml-71-\nПісля початку процесу парування, ви зможете ввести код парування.</string>
manager/src/main/res/values-uk/strings.xml:72:    <string name="adb_pairing_requires_multi_window">Спершу увійдіть в режим розділеного екрана (багатьох вікон).</string>
manager/src/main/res/values-uk/strings.xml:73:    <string name="adb_pairing_requires_multi_window_reason">Системі потрібно, щоб діалогове вікно парування завжди було видимим. Використання режиму розділеного екрана — єдиний спосіб, щоб ця програма та системне діалогове вікно були видимими одночасно.</string>
manager/src/main/res/values-uk/strings.xml-74-    <string name="adb_pair_required">Будь ласка, спочатку пройдіть етап парування.</string>
manager/src/main/res/values-uk/strings.xml-75-    <string name="development_settings">Параметри розробника</string>
manager/src/main/res/values-uk/strings.xml-76-    <string name="adb_error_key_store">Неможливо генерувати ключ для налагодження через Wi-Fi.
manager/src/main/res/values-uk/strings.xml-77-\nМожливо, механізм KeyStore цього пристрою зламаний.</string>
manager/src/main/res/values-uk/strings.xml:78:    <string name="adb_pairing_tutorial_content_steps">Зайдіть в \"Параметри розробника\" - \"Налагодження через Wi-Fi\". Натисніть на \"Підключати пристрій за допомогою коду підключення\", ви побачите шестизначний код.</string>
manager/src/main/res/values-uk/strings.xml-79-    <string name="terminal_export_files">Експортувати файли</string>
manager/src/main/res/values-uk/strings.xml-80-    <string name="starter">Запуск</string>
manager/src/main/res/values-uk/strings.xml:81:    <string name="adb_pairing_tutorial_content_miui">Користувачам MIUI, иожливо, доведеться змінити стіль сповіщень на \"Android\" із \"Сповіщення\" - \"Панель сповіщень\" в системних налаштуваннях.</string>
manager/src/main/res/values-uk/strings.xml-82-    <string name="settings_title">Налаштування</string>
manager/src/main/res/values-uk/strings.xml:83:    <string name="adb_pairing_tutorial_content_miui_2">В іншому випадку, ви, можливо, не зможете увести код парування з повідомлення.</string>
manager/src/main/res/values-uk/strings.xml-84-    <string name="home_terminal_title">Використовувати Shizuku в програмах терміналу</string>
manager/src/main/res/values-uk/strings.xml-85-    <string name="home_terminal_description">Виконуйте команди через Shizuku у програмах терміналу, які вам подобаються</string>
manager/src/main/res/values-uk/strings.xml-86-    <string name="terminal_tutorial_2">Тоді, використайте будь-який текстовий редактор та редагуйте %1$s.</string>
manager/src/main/res/values-uk/strings.xml-87-    <string name="terminal_tutorial_3">Нарешті, перемістіть файли туди, де програма терміналу матиме доступ до них, ви зможете використовувати %1$s для запуску команд через Shizuku.</string>
manager/src/main/res/values-uk/strings.xml-88-    <string name="settings_translation">Беріть участь у перекладі</string>
manager/src/main/res/values-uk/strings.xml-89-    <string name="settings_translation_summary">Допоможіть нам перекласти %s на вашу мову</string>
manager/src/main/res/values-uk/strings.xml:90:    <string name="notification_adb_pairing_succeed_title">Парування успішне</string>
manager/src/main/res/values-uk/strings.xml-91-    <string name="terminal_tutorial_1_description">Файли з такою ж назвою у вибраній папці буде видалено.
manager/src/main/res/values-uk/strings.xml-92-\n
manager/src/main/res/values-uk/strings.xml-93-\nФункція експорту використовує SAF (Storage Access Framework). Були скарги на те, що MIUI ламає функції SAF. Якщо ви користуєтесь MIUI, вам потрібно розпакувати файл з apk-файлу Shizuku або завантажити його з GitHub.</string>
manager/src/main/res/values-uk/strings.xml:94:    <string name="notification_adb_pairing_retry">Спробувати ще раз</string>
manager/src/main/res/values-uk/strings.xml:95:    <string name="notification_adb_pairing_failed_title">Парування невдале</string>
manager/src/main/res/values-uk/strings.xml-96-    <string name="action_stop">Зупинити Shizuku</string>
manager/src/main/res/values-uk/strings.xml-97-    <string name="dialog_stop_message">Сервіс Shizuku буде зупинено.</string>
manager/src/main/res/values-uk/strings.xml:98:    <string name="adb_pairing_tutorial_content_network">Shizuku потрібен доступ до локальної мережі. Це контролюється дозволом мережі.</string>
manager/src/main/res/values-uk/strings.xml:99:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Деякі системи (наприклад, MIUI) забороняють програмам доступ до мережі коли їх не видно, навіть якщо програма використовує фоновий сервіс за замовчуванням. Будь ласка, вимкніть оптимізацію батареї для Shizuku на таких системах.</string>
manager/src/main/res/values-uk/strings.xml-100-    <string name="settings_start_on_boot_summary">Для рутованих пристроїв, Shizuku має можливість автоматично запускатися при завантаженні системи</string>
manager/src/main/res/values-uk/strings.xml-101-    <string name="home_wireless_adb_description_pre_11">До Android 11, потрібно під\'єднатися до комп\'ютеру щоб ввімкнути налагодження через Wi-FI.</string>
manager/src/main/res/values-uk/strings.xml:102:    <string name="adb_pairing_tutorial_content_finish">Поверніться до Shizuku та запустіть Shizuku.</string>
manager/src/main/res/values-uk/strings.xml-103-    <string name="home_root_description">В додаток, Shizuku можна автоматично запустити при завантаженні. Якщо цього не трапляється, будь ласка, перевірте чи ваша не обмежили Shizuku система чи сторонні інструменти.&lt;br&gt;Ви можете переглянути більше на %s.</string>
manager/src/main/res/values-uk/strings.xml-104-    <string name="home_root_description_sui">Якщо ви користуєтесь Magisk, ви можете спробувати %1$s. Для користувачів root, він колись замінить Shizuku. Увага, існуючі програми мають трохи змінитися щоб можна було користуватися %2$s.</string>
manager/src/main/res/values-uk/strings.xml-105-    <string name="dialog_legacy_not_support_title">%1$s не підтримує сучасну версію Shizuku</string>
manager/src/main/res/values-uk/strings.xml-106-    <string name="dialog_requesting_legacy_title">%1$s просить стару версію Shizuku</string>
manager/src/main/res/values-uk/strings.xml-107-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; має підтримку нової версії Shizuku, але просить стару версію Shizuku. Це може трапитися тому, що Shizuku не запущено, будь ласка, перевірте у програмі Shizuku.&lt;p&gt;Підтримка старої версії Shizuku завершилася у березні 2019 року.</string>
manager/src/main/res/values-uk/strings.xml-108-    <string name="settings_use_system_color">Використовувати системний колір</string>
manager/src/main/res/values-uk/strings.xml:109:    <string name="notification_channel_adb_pairing">Парування для налагодження по Wi-Fi</string>
manager/src/main/res/values-uk/strings.xml:110:    <string name="notification_adb_pairing_input_paring_code">Уведіть код парування</string>
manager/src/main/res/values-uk/strings.xml:111:    <string name="notification_adb_pairing_searching_for_service_title">Пошук пристрою для парування</string>
manager/src/main/res/values-uk/strings.xml:112:    <string name="notification_adb_pairing_service_found_title">Сервіс парування знайдено</string>
manager/src/main/res/values-uk/strings.xml:113:    <string name="notification_adb_pairing_stop_searching">Зупинити пошук</string>
manager/src/main/res/values-uk/strings.xml:114:    <string name="notification_adb_pairing_working_title">Виконується створення пари</string>
manager/src/main/res/values-uk/strings.xml:115:    <string name="notification_adb_pairing_succeed_text">Тепер ви можете запустити сервіс Shizuku.</string>
manager/src/main/res/values-uk/strings.xml-116-    <string name="permission_description">Дозволити програмі використовувати Shizuku.</string>
manager/src/main/res/values-uk/strings.xml:117:    <string name="adb_pairing_tutorial_content_left_is_clickable">Зверніть увагу, на ліву частину \"Налагодження по Wi-Fi\" можна натиснути, при натисканні відкриється нова сторіна. Лише вмикати перемикач справа неправильно.</string>
manager/src/main/res/values-uk/strings.xml:118:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-uk/strings.xml-119-        <item quantity="one">Авторизовано %d програму</item>
manager/src/main/res/values-uk/strings.xml-120-        <item quantity="few">Авторизовано %d програми</item>
manager/src/main/res/values-uk/strings.xml-121-        <item quantity="many">Авторизовано %d програм</item>
manager/src/main/res/values-uk/strings.xml-122-        <item quantity="other">Авторизовано %d програм</item>
--
manager/src/main/res/values-pl/strings.xml-25-    <string name="development_settings">Opcje developerskie</string>
manager/src/main/res/values-pl/strings.xml-26-    <string name="adb_pair_required">Najpierw przejdż przez krok parowania.</string>
manager/src/main/res/values-pl/strings.xml-27-    <string name="cannot_connect_port">Nie można połączyć usługi bezprzewodowego debugowania.</string>
manager/src/main/res/values-pl/strings.xml-28-    <string name="paring_code_is_wrong">Kod parowania jest błędny.</string>
manager/src/main/res/values-pl/strings.xml:29:    <string name="dialog_adb_pairing_paring_code">Kod parowania</string>
manager/src/main/res/values-pl/strings.xml:30:    <string name="dialog_adb_pairing_discovery">Szukanie usługi parowania</string>
manager/src/main/res/values-pl/strings.xml:31:    <string name="dialog_adb_pairing_title">Sparuj z urządzeniem</string>
manager/src/main/res/values-pl/strings.xml:32:    <string name="adb_pairing">Parowanie</string>
manager/src/main/res/values-pl/strings.xml-33-    <string name="dialog_requesting_legacy_button_open_shizuku">Otwórz Shizuku</string>
manager/src/main/res/values-pl/strings.xml-34-    <string name="dialog_cannot_open_browser_title">Nie można uruchomić przeglądarki</string>
manager/src/main/res/values-pl/strings.xml-35-    <string name="start_with_root_failed">Nie można uruchomić usługi ponieważ nie przyznano uprawnień root lub urządzenie nie jest zrootowane.</string>
manager/src/main/res/values-pl/strings.xml:36:    <string name="home_app_management_view_authorized_apps">Kliknij aby zarządzać autoryzowanymi aplikacjami</string>
manager/src/main/res/values-pl/strings.xml-37-    <string name="home_app_management_title">Zarządzanie aplikacjami</string>
manager/src/main/res/values-pl/strings.xml-38-    <string name="home_root_button_restart">Restart</string>
manager/src/main/res/values-pl/strings.xml-39-    <string name="home_root_button_start">Start</string>
manager/src/main/res/values-pl/strings.xml-40-    <string name="translation_contributors">Gabriel Markowski, Piotr Pietrzak (YT:IeFHC233)</string>
--
manager/src/main/res/values-pl/strings.xml-56-    <string name="grant_dialog_button_deny">Odmów</string>
manager/src/main/res/values-pl/strings.xml-57-    <string name="permission_warning_template">Zezwolić aplikacji <b>%1$s</b> na %2$s\?</string>
manager/src/main/res/values-pl/strings.xml-58-    <string name="dialog_adb_invalid_port">Port to liczba całkowita z zakresu od 1 do 65535.</string>
manager/src/main/res/values-pl/strings.xml-59-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;*Jest jeszcze kilka innych kwestii. Potwierdź, że najpierw przeczytałeś pomoc.</string>
manager/src/main/res/values-pl/strings.xml:60:    <string name="adb_pairing_requires_multi_window_reason">System wymaga ciągle otwartego okna parowania, używanie trybu podzielonego ekranu jest jedyną opcją aby korzystać z aplikacji i okna parowania w jednej chwili.</string>
manager/src/main/res/values-pl/strings.xml-61-    <string name="terminal_export_files">Eksportuj pliki</string>
manager/src/main/res/values-pl/strings.xml:62:    <string name="dialog_adb_pairing_message">Proszę rozpocznij parowanie podejmując następujące czynności: \"Opcje dla programistów\" - \"Bezprzewodowe debugowanie\" - \"Sparuj urządzenie używając kodu parowania\".
manager/src/main/res/values-pl/strings.xml-63-\n
manager/src/main/res/values-pl/strings.xml-64-\nPo rozpoczęciu procesu parowania będziesz w stanie wpisać kod parowania.</string>
manager/src/main/res/values-pl/strings.xml:65:    <string name="adb_pairing_requires_multi_window">Proszę, uruchom najpierw tryb podzielonego ekranu.</string>
manager/src/main/res/values-pl/strings.xml-66-    <string name="settings_user_interface">Wygląd</string>
manager/src/main/res/values-pl/strings.xml-67-    <string name="home_root_description_sui">Jeśli używasz Magisk, możesz spróbować %1$s. Dla użytkowników roota, zamieni to Shizuku. Uwaga, istniejące aplikację muszą się dostosować by używać %2$s.</string>
manager/src/main/res/values-pl/strings.xml-68-    <string name="home_terminal_title">Używaj Shizuku w aplikacjach terminala</string>
manager/src/main/res/values-pl/strings.xml-69-    <string name="home_terminal_description">Uruchamiaj komendy przez Shizuku w aplikacjach terminala jakie lubisz</string>
manager/src/main/res/values-pl/strings.xml-70-    <string name="home_learn_more_description">Dowiedz się, jak programować za pomocą Shizuku</string>
manager/src/main/res/values-pl/strings.xml-71-    <string name="terminal_tutorial_1">Po pierwsze, Wyeksportuj pliki gdzie chcesz. Znajdziesz tam dwa pliki, %1$s i %2$s.</string>
manager/src/main/res/values-pl/strings.xml:72:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-pl/strings.xml-73-        <item quantity="one">Autoryzowano aplikację %d</item>
manager/src/main/res/values-pl/strings.xml-74-        <item quantity="few">Autoryzowano aplikacje: %d</item>
manager/src/main/res/values-pl/strings.xml-75-        <item quantity="many">Aktualizowano aplikacje: %d</item>
manager/src/main/res/values-pl/strings.xml-76-        <item quantity="other">Aktualizowano aplikacje: %d</item>
--
manager/src/main/res/values-pl/strings.xml-103-    <string name="rish_description">Z %1$s, w każdej aplikacji terminala, będziesz mógł połączyć się i wykonywać interakcje z shellem działającym w Shizuku.&lt;p&gt;O szczegółowym użyciu %1$s, dotknij by pokazać dokument.</string>
manager/src/main/res/values-pl/strings.xml-104-    <string name="dialog_legacy_not_support_message">Stare Shizuku utraciło wsparcie w marcu 2019 roku. Oraz stare Shizuku nie działa na nowszych wersjach Androida.&lt;p&gt;Poproś developera &lt;b&gt;%1$s&lt;/b&gt; o aktualizację.</string>
manager/src/main/res/values-pl/strings.xml-105-    <string name="home_wireless_adb_description">Od systemu Android w wersji 11 możesz używać debugowania za pomocą sieci Wifi i za pomocą tego uruchamiać Shizuku bezpośrednio z urządzenia, bez potrzeby podłączania do komputera.&lt;p&gt;Przejrzyj instrukcje krok po kroku żeby dowiedzieć się jak to skonfigurować.</string>
manager/src/main/res/values-pl/strings.xml-106-    <string name="home_wireless_adb_description_pre_11">Dla systemów Android w wersji 10 i starszej wymagane jest podłączenie do komputera w celu uruchomienia debugowania za pomocą sieci Wifi.</string>
manager/src/main/res/values-pl/strings.xml:107:    <string name="adb_pairing_tutorial_content_miui">Użytkownicy MIUI mogą potrzebować zmiany stylu powiadomień na \"Android\". Zmiana ta jest możliwa w menu ustawień systemu \"Powiadomienia\" - \"Styl powiadomień\".</string>
manager/src/main/res/values-pl/strings.xml:108:    <string name="notification_channel_adb_pairing">Parowanie debugowania bezprzewodowego</string>
manager/src/main/res/values-pl/strings.xml:109:    <string name="notification_adb_pairing_input_paring_code">Wprowadź kod parowania</string>
manager/src/main/res/values-pl/strings.xml:110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Wprowadź kod parowania w okienku powiadomienia aby ukończyć parowanie.</string>
manager/src/main/res/values-pl/strings.xml:111:    <string name="adb_pairing_tutorial_content_notification">Powiadomienie od Shizuku pomoże w dokończeniu parowania.</string>
manager/src/main/res/values-pl/strings.xml:112:    <string name="adb_pairing_tutorial_content_steps">Wejdź w menu \"Opcje programistyczne\" - \"Debugowanie bezprzewodowe\". Tapnij \"Sparuj urządzenie przy pomocy kodu parowania\" i zobaczysz 6-cio cyfrowy kod parowania.</string>
manager/src/main/res/values-pl/strings.xml:113:    <string name="notification_adb_pairing_retry">Ponów</string>
manager/src/main/res/values-pl/strings.xml:114:    <string name="notification_adb_pairing_failed_title">Parowanie nie powiodło się</string>
manager/src/main/res/values-pl/strings.xml:115:    <string name="adb_pairing_tutorial_title">Sparuj Shizuku ze swoim urządzeniem</string>
manager/src/main/res/values-pl/strings.xml-116-    <string name="home_wireless_adb_view_guide_button">Instrukcja krok po kroku</string>
manager/src/main/res/values-pl/strings.xml:117:    <string name="adb_pairing_tutorial_content_finish">Wróć do aplikacji Shizuku i uruchom Shizuku.</string>
manager/src/main/res/values-pl/strings.xml:118:    <string name="notification_adb_pairing_searching_for_service_title">Wyszukiwanie usługi parowania</string>
manager/src/main/res/values-pl/strings.xml:119:    <string name="notification_adb_pairing_service_found_title">Znaleziono usługę parowania</string>
manager/src/main/res/values-pl/strings.xml:120:    <string name="notification_adb_pairing_stop_searching">Przestań szukać</string>
manager/src/main/res/values-pl/strings.xml:121:    <string name="notification_adb_pairing_working_title">Parowanie w trakcie</string>
manager/src/main/res/values-pl/strings.xml:122:    <string name="notification_adb_pairing_succeed_title">Parowanie przebiegło pomyślnie</string>
manager/src/main/res/values-pl/strings.xml:123:    <string name="notification_adb_pairing_succeed_text">Możesz teraz wystartować usługę Shizuku.</string>
manager/src/main/res/values-pl/strings.xml-124-    <string name="notification_settings">Ustawienia powiadomień</string>
manager/src/main/res/values-pl/strings.xml:125:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces parowania wymaga twojej interakcji z powiadomieniem od Shizuku. Zezwol Shizuku na wyświetlanie powiadomień.</string>
manager/src/main/res/values-pl/strings.xml-126-    <string name="home_adb_is_limited_description">Producent Twojego urządzenia ograniczył uprawnienia adb, a aplikacje korzystające z Shizuku nie będą działać poprawnie.
manager/src/main/res/values-pl/strings.xml-127-\n
manager/src/main/res/values-pl/strings.xml-128-\nZwykle to ograniczenie można znieść, dostosowując niektóre opcje w „Opcjach programisty”. Przeczytaj pomoc, aby dowiedzieć się, jak to zrobić.
manager/src/main/res/values-pl/strings.xml-129-\n
manager/src/main/res/values-pl/strings.xml-130-\nMoże być konieczne ponowne uruchomienie Shizuku, aby operacja zaczęła obowiązywać.</string>
manager/src/main/res/values-pl/strings.xml-131-    <string name="home_adb_is_limited_title">Musisz zrobić dodatkowy krok</string>
manager/src/main/res/values-pl/strings.xml-132-    <string name="home_app_management_empty">Tutaj pojawią się aplikacje, które zażądały lub zadeklarowały Shizuku.</string>
manager/src/main/res/values-pl/strings.xml:133:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Niektóre systemy (takie jak MIUI) nie zezwalają aplikacjom na dostęp do sieci, gdy nie są one widoczne, nawet jeśli aplikacja standardowo korzysta z usługi pierwszego planu. Proszę wyłączyć funkcje optymalizacji baterii dla Shizuku w takich systemach.</string>
manager/src/main/res/values-pl/strings.xml:134:    <string name="adb_pairing_tutorial_content_network">Shizuku potrzebuje dostęp do sieci lokalnej. Jest kontrolowany przez pozwolenie sieciowe.</string>
manager/src/main/res/values-pl/strings.xml:135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Należy pamiętać, że lewą część opcji „Debugowanie sieci bezprzewodowej” można kliknąć, dotknięcie jej spowoduje otwarcie nowej strony. Jedynie włączenie przełącznika po prawej stronie jest nieprawidłowe.</string>
manager/src/main/res/values-pl/strings.xml:136:    <string name="adb_pairing_tutorial_content_miui_2">W przeciwnym razie wprowadzenie kodu parowania z powiadomienia może nie być możliwe.</string>
manager/src/main/res/values-pl/strings.xml-137-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Proszę spróbować wyłączyć i włączyć ponownie \"Debugowanie bezprzewodowe\" jeśli nadal szuka.</string>
manager/src/main/res/values-pl/strings.xml-138-    <string name="settings_use_system_color">Użyj systemowego motywu kolorystycznego</string>
manager/src/main/res/values-pl/strings.xml-139-</resources>
--
manager/src/main/res/values-az/strings.xml-17-    <string name="grant_dialog_button_allow_always">Hər zaman icazə ver</string>
manager/src/main/res/values-az/strings.xml-18-    <string name="permission_warning_template"><b>%1$s</b> - ya %2$s üçün icazə verilsin\?</string>
manager/src/main/res/values-az/strings.xml-19-    <string name="permission_description">Proqramın Shizukudan istifadə etməsinə icazə verin</string>
manager/src/main/res/values-az/strings.xml-20-    <string name="permission_label">Shizukuya daxil olun</string>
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
manager/src/main/res/values-az/strings.xml-31-    <string name="notification_working">İşləyir…</string>
manager/src/main/res/values-az/strings.xml-32-    <string name="notification_service_start_no_root">Root icazəsini tələb etmək alınmadı.</string>
manager/src/main/res/values-az/strings.xml-33-    <string name="notification_service_start_failed">Shizuku servisini başlatmaq mümkün olmadı</string>
manager/src/main/res/values-az/strings.xml-34-    <string name="notification_service_starting">Shizuku servisi başladılır…</string>
--
manager/src/main/res/values-az/strings.xml-65-    <string name="app_management_dialog_adb_is_limited_message">Çox güman ki, cihazınızın istehsalçısı adb icazəsini məhdudlaşdırır.&lt;p&gt;Sisteminiz üçün &lt;b&gt;&lt;a href=\"%1$s\"&gt;bu sənəddə&lt;/a&gt;&lt;/b&gt; həll yolu ola bilər.</string>
manager/src/main/res/values-az/strings.xml-66-    <string name="app_management_dialog_adb_is_limited_title">adb icazəsi məhduddur</string>
manager/src/main/res/values-az/strings.xml-67-    <string name="home_learn_more_description">Necə Shizuku dəstəkli proqram hazırlaya biləcəyinizi öyrənin və ya Shizuku dəstəkli proqramları əldə edin</string>
manager/src/main/res/values-az/strings.xml-68-    <string name="home_learn_more_title">Shizuku haqqında</string>
manager/src/main/res/values-az/strings.xml:69:    <string name="home_app_management_view_authorized_apps">İcazə verilmiş proqramları idarə etmək üçün toxunun</string>
manager/src/main/res/values-az/strings.xml:70:    <plurals name="home_app_management_authorized_apps_count">
manager/src/main/res/values-az/strings.xml-71-        <item quantity="one">İcazə verilmiş %d proqram</item>
manager/src/main/res/values-az/strings.xml-72-        <item quantity="other">İcazə verilmiş %d proqramlar</item>
manager/src/main/res/values-az/strings.xml-73-    </plurals>
manager/src/main/res/values-az/strings.xml-74-    <string name="home_app_management_title">tətbiqin idarə edilməsi</string>
--
manager/src/main/res/values-az/strings.xml-76-    <string name="home_root_button_start">Başlat</string>
manager/src/main/res/values-az/strings.xml-77-    <string name="home_root_description_sui">Magisk istifadə edirsinizsə, %1$s istifadə edə bilərsiniz. Root istifadəçiləri üçün o, nəticədə Shizuku əvəz edəcək. Qeyd edək ki, %2$s-dan istifadə etmək üçün mövcud proqramlar bir az dəyişməlidir.</string>
manager/src/main/res/values-az/strings.xml-78-    <string name="home_root_description">Bundan əlavə, Shizuku yüklənərkən avtomatik olaraq işə salına bilər. Əks-təqdirdə , sisteminizin və ya üçüncü tərəf alətlərin Shizuku-nu məhdudlaşdırıb-məhdudlaşdırdığını yoxlayın.&lt;br&gt;Siz %s-ə müraciət edə bilərsiniz.</string>
manager/src/main/res/values-az/strings.xml-79-    <string name="home_root_title">Başlat (root edilmiş cihazlar üçün)</string>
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
manager/src/main/res/values-az/strings.xml-91-    <string name="notification_settings">Bildiriş seçimləri</string>
manager/src/main/res/values-az/strings.xml-92-    <string name="development_settings">Tərtibatçı seçimləri</string>
manager/src/main/res/values-az/strings.xml-93-    <string name="adb_pair_required">Lütfən, əvvəlcə cütləşmə mərhələsini keçin.</string>
manager/src/main/res/values-az/strings.xml-94-    <string name="adb_error_key_store">Simsiz debaq üçün açar yaratmaq mümkün deyil.
manager/src/main/res/values-az/strings.xml-95-\nBunun səbəbi bu cihazın KeyStore mexanizminin xarab olması ola bilər.</string>
manager/src/main/res/values-az/strings.xml:96:    <string name="adb_pairing_requires_multi_window_reason">Sistem cütləşmə dialoqunun həmişə görünməsini tələb edir, bölünmüş ekran rejimindən istifadə bu proqram və sistem dialoqunun eyni vaxtda görünməsinə imkan verən yeganə yoldur.</string>
manager/src/main/res/values-az/strings.xml:97:    <string name="adb_pairing_requires_multi_window">Əvvəlcə bölünmüş ekran (çoxu pəncərə) rejiminə daxil olun.</string>
manager/src/main/res/values-az/strings.xml:98:    <string name="dialog_adb_pairing_message">Zəhmət olmasa, aşağıdakı addımlarla cütləşdirmə etməyə başlayın: \"Tərtibatçı Seçimləri\" - \"Simsiz debaq\" - \"Cütləşdirmə kodundan istifadə edərək cihazın cütləşdirilməsi\".
manager/src/main/res/values-az/strings.xml-99-\n
manager/src/main/res/values-az/strings.xml-100-\nCütləşdirmə prosesi başladıqdan sonra siz cütləşdirmə kodunu daxil edə biləcəksiniz</string>
manager/src/main/res/values-az/strings.xml-101-    <string name="dialog_wireless_adb_not_enabled">Simsiz debaq aktiv edilməyib.
manager/src/main/res/values-az/strings.xml-102-\nQeyd edək ki, Android 11-dən əvvəl simsiz debaqı aktivləşdirmək üçün kompüter bağlantısı mütləqdir.</string>
manager/src/main/res/values-az/strings.xml-103-    <string name="cannot_connect_port">Simsiz debaq cihazına qoşulmaq mümkün olmadı</string>
manager/src/main/res/values-az/strings.xml-104-    <string name="paring_code_is_wrong">Cütləşmə kodu yanlışdır</string>
manager/src/main/res/values-az/strings.xml:105:    <string name="dialog_adb_pairing_paring_code">Cütləşmə kodu</string>
manager/src/main/res/values-az/strings.xml:106:    <string name="dialog_adb_pairing_discovery">Cütləşdirmə servisi axtarılır</string>
manager/src/main/res/values-az/strings.xml:107:    <string name="dialog_adb_pairing_title">Cihaz ilə cütləşdir</string>
manager/src/main/res/values-az/strings.xml:108:    <string name="adb_pairing">Cütləşmə</string>
manager/src/main/res/values-az/strings.xml-109-    <string name="dialog_adb_invalid_port">Port 1 ilə 65535 arasında dəyişən tam ədəddir.</string>
manager/src/main/res/values-az/strings.xml-110-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values-az/strings.xml-111-    <string name="dialog_adb_discovery_message">Lütfən, \"Tərtibatçı seçimləri\"ndə \"Simsiz Debaq\" funksiyasını aktivləşdirin. Şəbəkə dəyişdikdə \"Simsiz Debaq\" avtomatik olaraq söndürülür.
manager/src/main/res/values-az/strings.xml-112-\n

========== CONFIGURACIÓN DE ACCESIBILIDAD ==========
manager/src/main/AndroidManifest.xml-171-            android:exported="true"
manager/src/main/AndroidManifest.xml-172-            android:multiprocess="false"
manager/src/main/AndroidManifest.xml-173-            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
manager/src/main/AndroidManifest.xml-174-            <service
manager/src/main/AndroidManifest.xml-175-            android:name=".adb.WirelessAdbUnpairAccessibilityService"
manager/src/main/AndroidManifest.xml:176:            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
manager/src/main/AndroidManifest.xml-177-            android:exported="true"
manager/src/main/AndroidManifest.xml-178-            android:label="@string/wireless_adb_accessibility_label">
manager/src/main/AndroidManifest.xml-179-            <intent-filter>
manager/src/main/AndroidManifest.xml-180-                <action android:name="android.accessibilityservice.AccessibilityService" />
manager/src/main/AndroidManifest.xml-181-            </intent-filter>
--
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-1-<?xml version="1.0" encoding="utf-8"?>
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-2-<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-3-    android:description="@string/wireless_adb_accessibility_description"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml:4:    android:packageNames="com.android.settings"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-5-    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-6-    android:accessibilityFeedbackType="feedbackGeneric"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml-7-    android:notificationTimeout="100"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml:8:    android:canRetrieveWindowContent="true"
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml:9:    android:canPerformGestures="true" />

========== TESTS Y RESULTADOS EXISTENTES ==========
manager/src/androidTest/java/moe/shizuku/manager/ExtAppInitializationTest.java
manager/src/androidTest/java/moe/shizuku/manager/adb/AdbKeyTest.kt
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryLegacyTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscoveryModernTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/TcpAuthenticationRecorderTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/AndroidNetworkAvailabilityTest.java
ext/features/network/src/test/java/dev/dspaula/ext/features/network/NetworkTransportSelectorTest.java
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java
ext/app/src/test/java/dev/dspaula/ext/app/ExtAppCompositionTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureDescriptorTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/ExtFeatureTest.java
ext/core/src/test/java/dev/dspaula/ext/core/feature/FeatureStateTest.java
ext/core/src/test/java/dev/dspaula/ext/core/result/OperationResultTest.java
ext/core/src/test/java/dev/dspaula/ext/core/result/OperationErrorTest.java
ext/core/src/test/java/dev/dspaula/ext/core/start/StartResultTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/registry/FeatureRegistryTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparerTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/identity/AdbPublicKeyEncoderTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/DefaultAdbServerLauncherTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbMessageTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbStreamClientTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/protocol/AdbPacketStreamTest.java
ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/adb/SocketAdbTransportAuthenticatorTest.java

========== DOCUMENTACIÓN Y DECISIONES ==========
./implementacion_de_Shizuku-Next-Idea-3
./Ejecucion_Idea-2
./Arquitectura_Activacion_Persistencia_Shizuku_Sin Root_idea-4
./arbol_del_proyecto_Idea-1
./futuras_versiones_ Integraciones_Idea-5

========== FIN DE AUDITORÍA ==========
