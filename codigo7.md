para facilitar una vez que tu identificas como implementar en lo nuestro usas el mismo codigo de next pero adaptando en lo nuestro las funcionalidades de contro y seguridad: ===== REPOSITORY =====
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

===== PAIRING / ACCESSIBILITY FILES =====
ext/app/src/main/AndroidManifest.xml
ext/features/network/src/main/AndroidManifest.xml
ext/runtime/src/main/AndroidManifest.xml
manager/src/main/AndroidManifest.xml
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
manager/src/main/res/values-fi/strings.xml
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
ext/features/autostart/src/main/AndroidManifest.xml
manager/src/main/res/values-ka/strings.xml
manager/src/main/res/values-da/strings.xml
manager/src/main/res/values-de/strings.xml
manager/src/main/res/values-zh-rCN/strings.xml
manager/src/main/res/values-b+es+419/strings.xml
manager/src/main/res/values-ro/strings.xml
manager/src/main/res/values-ko/strings.xml
manager/src/main/res/values-fil/strings.xml
manager/src/main/res/values-fr/strings.xml
manager/src/main/res/values-pl/strings.xml
manager/src/main/res/values-pt-rBR/strings.xml
manager/src/main/res/values-sr/strings.xml
manager/src/main/res/values-ckb/strings.xml
manager/src/main/res/values-id/strings.xml
manager/src/main/res/values-et/strings.xml
manager/src/main/res/values-el/strings.xml
manager/src/main/res/values-es/strings.xml
manager/src/main/res/values-ms/strings.xml
manager/src/main/res/values-or/strings.xml
manager/src/main/res/values-ta/strings.xml
manager/src/main/res/values-cs/strings.xml
manager/src/main/res/values-ur/strings.xml
manager/src/main/res/values-kn/strings.xml
manager/src/main/res/values/strings.xml
manager/src/main/res/values-ml/strings.xml
manager/src/main/res/values-ang/strings.xml
manager/src/main/res/values-he/strings.xml
manager/src/main/res/values-ru/strings.xml
manager/src/main/res/values-hy/strings.xml
manager/src/main/res/values-ug/strings.xml
manager/src/main/res/values-hi/strings.xml
manager/src/main/res/values-enm/strings.xml
manager/src/main/res/values-pt/strings.xml
manager/src/main/res/values-bn/strings.xml
manager/src/main/res/values-ca/strings.xml
manager/src/main/res/values-mk/strings.xml
manager/src/main/res/values-fa/strings.xml
manager/src/main/res/values-sk/strings.xml
manager/src/main/res/values-es-rCL/strings.xml
manager/src/main/res/values-vi/strings.xml
manager/src/main/res/values-sv/strings.xml
manager/src/main/res/values-te/strings.xml
manager/src/main/res/values-az/strings.xml
manager/src/main/res/values-it/strings.xml
manager/src/main/res/values-sl/strings.xml
manager/src/main/res/values-ar/strings.xml
manager/src/main/res/values-th/strings.xml
manager/src/main/res/values-bg/strings.xml
manager/src/main/res/values-eo/strings.xml
manager/src/main/res/values-lb/strings.xml
manager/src/main/res/values-hu/strings.xml
manager/src/main/res/values-hr/strings.xml
manager/src/main/res/values-ja/strings.xml
manager/src/main/res/values-km/strings.xml
manager/src/main/res/values-zh-rTW/strings.xml
manager/src/main/res/values-ars/strings.xml
manager/src/main/res/xml/settings.xml
manager/src/main/res/values-uk/strings.xml
manager/src/main/res/values-tr/strings.xml
manager/src/main/res/values-kk/strings.xml
manager/src/main/res/values-lv/strings.xml
manager/src/main/res/values-nl/strings.xml
manager/src/main/res/values-my/strings.xml

===== PAIRING REFERENCES =====
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
380-    fun putString(key: String, value: String)
381-}
382-
383:class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
384-
385-    private val preferenceKey = "adbkey"
386-

manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
11-    constructor()
12-}
13-
14:class AdbInvalidPairingCodeException : AdbException()
15-
16-class AdbKeyException(cause: Throwable) : AdbException(cause)

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
15-import androidx.core.view.isVisible
16-import moe.shizuku.manager.AppConstants
17-import moe.shizuku.manager.app.AppBarActivity
18:import moe.shizuku.manager.databinding.AdbPairingTutorialActivityBinding
19-import rikka.compatibility.DeviceCompatibility
20-
21-@RequiresApi(Build.VERSION_CODES.R)
22:class AdbPairingTutorialActivity : AppBarActivity() {
23-
24:    private lateinit var binding: AdbPairingTutorialActivityBinding
25-
26-    private var notificationEnabled: Boolean = false
27-
--
29-        super.onCreate(savedInstanceState)
30-        val context = this
31-
32:        binding = AdbPairingTutorialActivityBinding.inflate(layoutInflater)
33-        setContentView(binding.root)
34-        supportActionBar?.setDisplayHomeAsUpEnabled(true)
35-
--
82-        val context = this
83-
84-        val nm = context.getSystemService(NotificationManager::class.java)
85:        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
86-        return nm.areNotificationsEnabled() &&
87-                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
88-    }
--
102-    }
103-
104-    private fun startPairingService() {
105:        val intent = AdbPairingService.startIntent(this)
106-        try {
107-            startForegroundService(intent)
108-        } catch (e: Throwable) {

manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
1-package moe.shizuku.manager.adb
2-
3:import android.accessibilityservice.AccessibilityService
4:import android.accessibilityservice.GestureDescription
5-import android.content.ComponentName
6-import android.content.Context
7-import android.graphics.Path
--
20- *
21- * It never invokes Forget or any unpair API. The user performs that action.
22- */
23:class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
24-
25-    private val handler = Handler(Looper.getMainLooper())
26-    private var lastHandledRequestId = 0L
--
123-    companion object {
124-        private const val TAG = "ShizukuWirelessAdb"
125-        private const val SETTINGS_PACKAGE = "com.android.settings"
126:        private const val WIRELESS_TITLE = "Wireless debugging"
127-        private const val PAIRED_TITLE = "Paired devices"
128-        private const val DEVICE_NAME = "shizuku"
129-        private const val PREFS = "wireless_adb_unpair_navigation"
--
135-        fun isEnabled(context: Context): Boolean {
136-            val enabled = Settings.Secure.getString(
137-                context.contentResolver,
138:                Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
139-            ) ?: return false
140-
141-            val expected = ComponentName(
142-                context,
143:                WirelessAdbUnpairAccessibilityService::class.java
144-            ).flattenToString()
145-
146-            return enabled.split(':').any {

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
162-}
163-
164-@RequiresApi(Build.VERSION_CODES.R)
165:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
166-
167-    private enum class State {
168-        Ready,
--
275-        val theirMessage = ByteArray(theirHeader.payload)
276-        inputStream.readFully(theirMessage)
277-
278:        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
279-        if (decrypted.size != kMaxPeerInfoSize) {
280-            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
281-            return false

manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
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

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
18-import java.net.ConnectException
19-
20-@TargetApi(Build.VERSION_CODES.R)
21:class AdbPairingService : Service() {
22-
23-    companion object {
24-
25-        const val notificationChannel = "adb_pairing"
26-
27:        private const val tag = "AdbPairingService"
28-
29-        private const val notificationId = 1
30-        private const val replyRequestId = 1
--
37-        private const val portKey = "paring_code"
38-
39-        fun startIntent(context: Context): Intent {
40:            return Intent(context, AdbPairingService::class.java).setAction(startAction)
41-        }
42-
43-        private fun stopIntent(context: Context): Intent {
44:            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
45-        }
46-
47-        private fun replyIntent(context: Context, port: Int): Intent {
48:            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
49-        }
50-    }
51-
--
145-            val host = "127.0.0.1"
146-
147-            val key = try {
148:                moe.shizuku.manager.adb.ManagerAdbIdentity.key
149-            } catch (e: Throwable) {
150-                e.printStackTrace()
151-                return@launch
152-            }
153-
154:            AdbPairingClient(host, port, code, key).runCatching {
155-                start()
156-            }.onFailure {
157-                handleResult(false, it)
--
171-
172-        if (success) {
173-            Log.i(tag, "Pair succeed")
174:            AdbPairingState.setPaired(true)
175-
176-            title = getString(R.string.notification_adb_pairing_succeed_title)
177-            text = getString(R.string.notification_adb_pairing_succeed_text)
--
184-                is ConnectException -> {
185-                    getString(R.string.cannot_connect_port)
186-                }
187:                is AdbInvalidPairingCodeException -> {
188-                    getString(R.string.paring_code_is_wrong)
189-                }
190-                is AdbKeyException -> {

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
5-/**
6- * UI-only pairing indicator. Does not modify ADB keys or system authorization.
7- */
8:object AdbPairingState {
9-
10-    const val KEY_PAIRED = "adb_pairing_visual_paired"
11-

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
67-            val adbMdns = AdbMdns(context, AdbMdns.TLS_CONNECT) { port ->
68-                if (port <= 0) return@AdbMdns
69-                try {
70:                    val key = moe.shizuku.manager.adb.ManagerAdbIdentity.key
71-                    val client = AdbClient("127.0.0.1", port, key)
72-                    client.connect()
73-                    client.shellCommand(Starter.internalCommand, null)

manager/src/main/java/moe/shizuku/manager/Helps.java
36-
37-        ADB_PERMISSION.put("zh-CN", "https://shizuku.rikka.app/zh-hans/guide/setup/#%E9%80%9A%E8%BF%87%E6%97%A0%E7%BA%BF%E8%B0%83%E8%AF%95%E5%90%AF%E5%8A%A8-%E9%80%9A%E8%BF%87%E8%BF%9E%E6%8E%A5%E7%94%B5%E8%84%91%E5%90%AF%E5%8A%A8-adb-%E6%9D%83%E9%99%90%E5%8F%97%E9%99%90");
38-        ADB_PERMISSION.put("zh-TW", "https://shizuku.rikka.app/zh-hant/guide/setup/#%E9%80%8F%E9%81%8E%E7%84%A1%E7%B7%9A%E9%99%A4%E9%8C%AF%E5%95%9F%E5%8B%95-%E9%80%8F%E9%81%8E%E9%80%A3%E7%B7%9A%E9%9B%BB%E8%85%A6%E5%95%9F%E5%8B%95-adb-%E6%AC%8A%E9%99%90%E5%8F%97%E9%99%90");
39:        ADB_PERMISSION.put("en", "https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging-start-by-connecting-to-a-computer-the-permission-of-adb-is-limited");
40-
41-        SUI.put("en", "https://github.com/RikkaApps/Sui");
42-

manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
1-package moe.shizuku.manager
2-import dev.dspaula.ext.app.ExtAppComposition
3:import moe.shizuku.manager.adb.ManagerAdbIdentity
4-import androidx.work.Configuration
5-
6-import android.app.Application
--
46-        super.onCreate()
47-        application = this
48-        init(this)
49:        ExtAppComposition.getInstance(this).initialize(ManagerAdbIdentity.key)
50-    }
51-
52-}

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
172-
173-        GlobalScope.launch(Dispatchers.IO) {
174-            val key = try {
175:                moe.shizuku.manager.adb.ManagerAdbIdentity.key
176-            } catch (e: Throwable) {
177-                e.printStackTrace()
178-                sb.append('\n').append(Log.getStackTraceString(e))

manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
5-import com.google.android.material.dialog.MaterialAlertDialogBuilder
6-import dev.dspaula.ext.app.ExtAppComposition
7-import moe.shizuku.manager.R
8:import moe.shizuku.manager.adb.AdbPairingState
9-import rikka.shizuku.Shizuku
10-
11-/**

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
24-import kotlinx.coroutines.GlobalScope
25-import kotlinx.coroutines.launch
26-import moe.shizuku.manager.R
27:import moe.shizuku.manager.adb.AdbPairingState
28-import moe.shizuku.manager.ShizukuSettings
29-import moe.shizuku.manager.adb.*
30-import moe.shizuku.manager.databinding.AdbPairDialogBinding
--
56-    }
57-
58-    private fun onDialogShow(dialog: AlertDialog) {
59:        binding.pairingCode.editText!!.doAfterTextChanged {
60:            binding.pairingCode.error = null
61-        }
62-
63:        binding.pairingCode.error = null
64-
65-        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
66-
--
87-                return@setOnClickListener
88-            }
89-
90:            val password = binding.pairingCode.editText!!.text.toString()
91-
92-            viewModel.run(port, password)
93-        }
--
96-            if (it == -1) {
97-                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
98-                binding.text1.isVisible = true
99:                binding.pairingCode.isVisible = false
100-                binding.port.editText!!.setText(it.toString())
101-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
102-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
103-            } else {
104-                dialog.setTitle(R.string.dialog_adb_pairing_title)
105-                binding.text1.isVisible = false
106:                binding.pairingCode.isVisible = true
107-                binding.port.editText!!.setText(it.toString())
108-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
109-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
--
135-                    is ConnectException -> {
136-                        binding.port.error = context.getString(R.string.cannot_connect_port)
137-                    }
138:                    is AdbInvalidPairingCodeException -> {
139:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
140-                    }
141-                    is AdbKeyException -> {
142-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
--
179-            val host = "127.0.0.1"
180-
181-            val key = try {
182:                moe.shizuku.manager.adb.ManagerAdbIdentity.key
183-            } catch (e: Throwable) {
184-                e.printStackTrace()
185-                _result.postValue(AdbKeyException(e))
186-                return@launch
187-            }
188-
189:            AdbPairingClient(host, port, password, key).runCatching {
190-                start()
191-            }.onFailure {
192-                _result.postValue(it)
193-                it.printStackTrace()
194-            }.onSuccess {
195-                if (it) {
196:                    AdbPairingState.setPaired(true)
197-                    _result.postValue(null)
198-                }
199-            }

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
18-import kotlinx.coroutines.launch
19-import kotlinx.coroutines.withContext
20-import moe.shizuku.manager.R
21:import moe.shizuku.manager.adb.AdbPairingState
22-import moe.shizuku.manager.ShizukuSettings
23-import moe.shizuku.manager.app.AppBarActivity
24-import moe.shizuku.manager.databinding.AboutDialogBinding
--
61-    private val pairingPreferences by lazy { ShizukuSettings.getPreferences() }
62-    private val pairingPreferenceListener =
63-        SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
64:            if (key == AdbPairingState.KEY_PAIRED) {
65-                adapter.updateData()
66-            }
67-        }

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
1-package moe.shizuku.manager.home
2-
3:import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService
4-
5-import android.content.Context
6-import rikka.shizuku.Shizuku
--
18-import androidx.fragment.app.FragmentActivity
19-import moe.shizuku.manager.Helps
20-import moe.shizuku.manager.R
21:import moe.shizuku.manager.adb.AdbPairingTutorialActivity
22-import moe.shizuku.manager.databinding.HomeItemContainerBinding
23-import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
24-import moe.shizuku.manager.ktx.toHtml
--
69-                if (data?.running == true) {
70-                    val context = v.context
71-
72:                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
73-                        runCatching {
74-                            context.startActivity(
75-                                Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
--
92-                    }
93-
94-                    val navigationRequest =
95:                        WirelessAdbUnpairAccessibilityService.requestNavigation(context)
96-
97-                    val packageName = "com.android.settings"
98-                    val tileIntent = Intent(
--
103-                            Intent.EXTRA_COMPONENT_NAME,
104-                            android.content.ComponentName(
105-                                packageName,
106:                                "com.android.settings.development.qstile.DevelopmentTiles\$WirelessDebugging"
107-                            )
108-                        )
109-                        flags = Intent.FLAG_ACTIVITY_NEW_TASK or
--
127-                    }.recoverCatching {
128-                        context.startActivity(fallbackIntent)
129-                    }.onFailure { error ->
130:                        WirelessAdbUnpairAccessibilityService.cancelNavigation(
131-                            context, navigationRequest
132-                        )
133-                        android.util.Log.e(
134-                            "ShizukuWirelessAdb",
135:                            "Unable to open Wireless debugging settings",
136-                            error
137-                        )
138-                    }
--
196-            // Input from notification is harder to use under this situation.
197-            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
198-        } else {
199:            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
200-        }
201-    }
202-}

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
1-package moe.shizuku.manager.home
2-
3-import android.os.Build
4:import moe.shizuku.manager.adb.AdbPairingState
5-import moe.shizuku.manager.management.AppsViewModel
6-import moe.shizuku.manager.utils.EnvironmentUtils
7-import moe.shizuku.manager.utils.UserHandleCompat
--
69-            if (running || wirelessAdbAvailable) {
70-                addItem(
71-                    StartWirelessAdbViewHolder.CREATOR,
72:                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
73-                    ID_START_WADB
74-                )
75-            }

manager/src/main/AndroidManifest.xml
92-            android:name=".management.ApplicationManagementActivity"
93-            android:label="@string/home_app_management_title" />
94-        <activity
95:            android:name=".adb.AdbPairingTutorialActivity"
96-            android:label="@string/adb_pairing" />
97-        <activity
98-            android:name=".shell.ShellTutorialActivity"
--
147-        </activity>
148-
149-        <service
150:            android:name=".adb.AdbPairingService"
151-            android:enabled="true"
152-            android:exported="false"
153-            android:foregroundServiceType="shortService" />
--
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

manager/src/main/res/values-ro/strings.xml
109-    <string name="adb_pairing_requires_multi_window">Intră mai întâi în modul ecran divizat (ferestre multiple).</string>
110-    <string name="adb_pairing_requires_multi_window_reason">Sistemul necesită dialogul de asociere întotdeauna vizibil, utilizarea modului ecran divizat este singura modalitate de a lăsa această aplicație și dialogul de sistem vizibile în același timp.</string>
111-    <string name="adb_pairing_tutorial_content_steps">Accesează „Opțiuni dezvoltator” - „Depanare wireless”. Atinge „Asociere dispozitiv cu codul de asociere”, vei vedea un cod din șase cifre.</string>
112:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introdu codul în notificare pentru a finaliza asocierea.</string>
113-    <string name="adb_pairing_tutorial_content_notification_blocked">Procesul de asociere necesită să interacționarea cu o notificare de la Shizuku. Permite lui Shizuku să afișeze notificări.</string>
114-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Unele sisteme (cum ar fi MIUI) nu permit aplicațiilor să acceseze rețeaua atunci când nu sunt vizibile, chiar dacă aplicația folosește serviciul din prim-plan ca standard. Dezactivarea funcțiilor de optimizare a bateriei pentru Shizuku pe astfel de sisteme este necesară.</string>
115-    <string name="home_learn_more_description">Află cum să dezvolți cu Shizuku</string>
--
134-\n
135-\nPoate fi necesar să repornești Shizuku pentru ca operațiunea să intre în vigoare.</string>
136-    <string name="home_adb_is_limited_title">Trebuie să faci un pas suplimentar</string>
137:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Încearcă să dezactivezi și să activezi „Depanare fără fir” dacă caută în continuare.</string>
138-</resources>

manager/src/main/res/values-fr/strings.xml
83-    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
84-    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
85-    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
87-    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
88-    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
89-    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
--
127-\nVous devrez sûrement redémarrer Shizuku pour que l\'opération prenne effet.</string>
128-    <string name="home_adb_is_limited_title">Une étape supplémentaire est nécessaire</string>
129-    <string name="home_app_management_empty">Les applications qui ont demandé ou déclaré l\'accès à Shizuku apparaîtront ici.</string>
130:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Merci d\'essayer de désactiver et de réactiver le \"Débogage sans-fil\" si ça continue à chercher.</string>
131-</resources>

manager/src/main/res/values-pt-rBR/strings.xml
105-    <string name="adb_pairing_tutorial_content_miui">Os usuários da MIUI podem precisar mudar o estilo de notificação de \"MIUI\" para \"Android\". Para isso, acesse \"Configurações\", em seguida toque em \"Notificações\", em seguida toque em \"Área de Notificação\". Se você não usa MIUI, ignore isso.</string>
106-    <string name="notification_adb_pairing_succeed_title">Pareamento concluído</string>
107-    <string name="adb_pairing_tutorial_content_steps">Acesse as \"Opções do desenvolvedor\", em seguida \"Depuração por Wi-Fi\". Toque em \"Parear o dispositivo com código de pareamento\", você verá um código de seis dígitos.</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código de 6 dígitos na notificação para concluir o pareamento.</string>
109-    <string name="adb_pairing_tutorial_content_notification">Uma notificação do Shizuku ajudará você a concluir o pareamento.</string>
110-    <string name="notification_adb_pairing_service_found_title">Serviço de pareamento encontrado</string>
111-    <string name="notification_adb_pairing_stop_searching">Parar de procurar</string>
--
129-    <string name="settings_use_system_color">Usar tema do sistema</string>
130-    <string name="home_adb_is_limited_title">Você precisa de um passo adicional</string>
131-    <string name="home_app_management_empty">Apps que solicitaram ou declararam acesso ao Shizuku aparecerão aqui.</string>
132:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, tente desativar e reativar a \"Depuração por Wi-Fi\" se não parar de ficar procurando.</string>
133-    <string name="home_adb_is_limited_description">O fabricante do seu dispositivo restringiu as permissões ADB e os apps que usam o Shizuku não funcionarão corretamente.
134-\n
135-\nNormalmente, essa limitação pode ser eliminada ajustando algumas opções nas “Opções do desenvolvedor”. Por favor, leia a ajuda para obter detalhes sobre como fazer isso.
--
137-\nPode ser necessário reiniciar o Shizuku para que a operação tenha efeito.</string>
138-
139-    <string name="adb_pair">Vincular</string>
140:    <string name="adb_paired">Vinculado</string>
141-</resources>

manager/src/main/res/values-fa/strings.xml
24-    <!-- Adb -->
25-    <string name="dialog_adb_discovery">جستجوی خدمات اشکال زدایی بی‌سیم</string>
26-    <string name="dialog_adb_discovery_message">لطفاً \"اشکال‌زدایی بی‌سیم\" را در \"گزینه‌های توسعه دهنده\" فعال کنید. وقتی شبکه تغییر می‌کند، \"اشکال‌زدایی بی‌سیم\" به‌طور خودکار غیرفعال می‌شود.\n\nتوجه داشته باشید، \"گزینه‌های توسعه دهنده\" یا \"اشکال‌زدایی USB\" را غیرفعال نکنید، در غیر این صورت Shizuku متوقف خواهد شد.</string>
27:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">لطفاً در صورتی که به جستجو ادامه داد \"اشکال‌زدایی بی‌سیم\" را غیرفعال و فعال کنید.</string>
28-    <string name="dialog_adb_port">درگاه</string>
29-    <string name="dialog_adb_invalid_port">درگاه یک عدد صحیح از ۱ تا ۶۵۵۳۵ است.</string>
30-    <string name="adb_pairing">مرتبط کردن</string>
--
44-    <string name="adb_pairing_tutorial_title">برنامه Shizuku را با دستگاه خود مرتبط کنید</string>
45-    <string name="adb_pairing_tutorial_content_notification">یک اعلان از Shizuku به شما امکان می دهد مرتبط کردن را تکمیل کنید.</string>
46-    <string name="adb_pairing_tutorial_content_steps">وارد \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" شوید.  روی \"مرتبط کردن دستگاه با رمز مرتبط‌سازی\" ضربه بزنید، یک رمز شش رقمی خواهید دید.</string>
47:    <string name="adb_pairing_tutorial_content_enter_pairing_code">برای تکمیل مرتبط سازی، رمز شش رقمی را در اعلان وارد کنید.</string>
48-    <string name="adb_pairing_tutorial_content_notification_blocked">فرآیند مرتبط شدن به شما نیاز دارد که با اعلان Shizuku تعامل داشته باشید. لطفاً به Shizuku اجازه دهید تا اعلان‌ها را ارسال کند.</string>
49-    <string name="adb_pairing_tutorial_content_miui">کاربران MIUI ممکن است نیاز داشته باشند که در تنظیمات دستگاه، سبک اعلان را به \"اندروید\" از \"اعلان ها\" - \"سایه اعلان\" تغییر دهند.</string>
50-    <string name="adb_pairing_tutorial_content_miui_2">در غیر این صورت، ممکن است نتوانید رمز مرتبط سازی را از اعلان وارد کنید.</string>

manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
299-                    style="@style/TerminalTutorialText"
300-                    android:layout_width="match_parent"
301-                    android:layout_height="wrap_content"
302:                    android:text="@string/adb_pairing_tutorial_content_enter_pairing_code" />
303-
304-            </LinearLayout>
305-

manager/src/main/res/layout/adb_dialog.xml
29-            android:textAppearance="?textAppearanceBodyMedium"
30-            android:layout_marginTop="16sp"
31-            android:textStyle="bold"
32:            android:text="@string/dialog_adb_discovery_message_toggle_wireless_debugging" />
33-
34-    </LinearLayout>
35-

manager/src/main/res/values-ar/strings.xml
78-    <string name="adb_pairing_tutorial_content_miui_2">بخلاف ذلك ، قد لا تتمكن من إدخال رمز الاقتران من الإشعار.</string>
79-    <string name="adb_pairing_tutorial_content_miui">قد يحتاج مستخدمو MIUI إلى تبديل نمط الإعلام إلى \"Android\" من \"Notification\" - \"Notification Shade\" في إعدادات النظام.</string>
80-    <string name="adb_pairing_tutorial_content_notification_blocked">تحتاج عملية الاقتران إلى التفاعل مع إشعار من Shizuku. يرجى السماح لشيزوكو بنشر الإخطارات.</string>
81:    <string name="adb_pairing_tutorial_content_enter_pairing_code">أدخل الرمز في إشعار Shizuku المرسل لإكمال الاقتران.</string>
82-    <string name="adb_pairing_tutorial_content_steps">أدخل \"خيارات المطور\" - \"التصحيح اللاسلكي\". انقر على \"إقران الجهاز برمز الإقران\" ، وسترى رمزًا مكونًا من ستة أرقام.</string>
83-    <string name="adb_pairing_tutorial_content_notification">سيساعدك إشعار من Shizuku على إكمال الاقتران.</string>
84-    <string name="adb_pairing_tutorial_title">قم بإقران Shizuku بجهازك</string>
--
97-    <string name="cannot_connect_port">لا يمكن الاتصال بخدمة تصحيح الأخطاء اللاسلكية.</string>
98-    <string name="paring_code_is_wrong">رمز الاقتران خاطئ.</string>
99-    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
100:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">يرجى محاولة تعطيل \"التصحيح اللاسلكي\" وتمكينه إذا استمر في البحث.</string>
101-    <string name="dialog_stop_message">سيتم إيقاف خدمة Shizuku.</string>
102-    <string name="action_stop">إيقاف Shizuku</string>
103-    <string name="notification_service_starting">بدأت خدمة Shizuku…</string>

manager/src/main/res/layout/adb_pair_dialog.xml
49-        </LinearLayout>
50-
51-        <com.google.android.material.textfield.TextInputLayout
52:            android:id="@+id/pairing_code"
53-            style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
54-            android:layout_width="match_parent"
55-            android:layout_height="wrap_content"

manager/src/main/res/values-ja/strings.xml
107-    <string name="notification_adb_pairing_succeed_title">ペアリングしました</string>
108-    <string name="adb_pairing_tutorial_content_steps">「開発者向けオプション」&gt;「ワイヤレスデバック」を選択し、「ペア設定コードによるデバイスのペア設定」をタップすると、6桁のコードが表示されます。</string>
109-    <string name="adb_pairing_tutorial_content_notification">Shizukuからの通知でペアリングが完了します。</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">通知にコードを入力してペアリングします。</string>
111-    <string name="adb_pairing_tutorial_content_miui">MIUIユーザーはシステムの設定から「通知」→「通知のシェード」から通知スタイルを「Android」に変更する必要がある場合があります。</string>
112-    <string name="notification_channel_adb_pairing">ワイヤレスデバックペアリング</string>
113-    <string name="notification_adb_pairing_input_paring_code">ペアリングコードを入力</string>
--
132-\n通常､ この制限は「開発者向けオプション」のいくつかの項目を調整することで解除できます。これを行う方法の詳細については､ ヘルプをお読みください。
133-\n
134-\n操作を有効にするために､ Shizukuを再起動する必要がある場合があります。</string>
135:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">検索され続ける場合は、「ワイヤレスデバッグ」の無効化と有効化をしてみてください。</string>
136-</resources>

manager/src/main/res/values-th/strings.xml
81-    <string name="adb_pairing_tutorial_content_miui_2">ไม่เช่นนั้นจะไม่สามารถป้อนรหัสการจับคู่ลงในการแจ้งเตือน</string>
82-    <string name="adb_pairing_tutorial_content_miui">ผู้ใช้ MIUI อาจจำเป็นต้องเปลี่ยนสไตล์การแจ้งเตือนเป็น \"Android\" ใน \"การแจ้งเตือน\" -\"เฉดการแจ้งเตือน\" ในการตั้งค่าของระบบ</string>
83-    <string name="adb_pairing_tutorial_content_notification_blocked">กระบวนการจับคู่จำเป็นต้องมีการป้อนข้อมูลลงในการแจ้งเตือนของ Shizuku โปรดอนุญาตให้ Shizuku ส่งการแจ้งเตือน</string>
84:    <string name="adb_pairing_tutorial_content_enter_pairing_code">ป้อนรหัสลงไปในการแจ้งเตือนเพื่อเสร็จสิ้นการจับคู่</string>
85-    <string name="adb_pairing_tutorial_content_steps">เข้าไปยัง \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" แตะ \"จับคู่อุปกรณ์ผ่านรหัสการจับคู่\" ก็จะพบกับรหัสหกตัว</string>
86-    <string name="adb_pairing_tutorial_content_notification">การแจ้งเตือนจาก Shizuku จะช่วยให้เสร็จสิ้นกระบวนการจับคู่</string>
87-    <string name="adb_pairing_tutorial_title">จับคู่ Shizuku กับอุปกรณ์</string>
--
132-\nคุณอาจต้องรีสตาร์ท Shizuku เพื่อให้การดำเนินการมีผล</string>
133-    <string name="home_adb_is_limited_title">คุณต้องทำขั้นตอนเพิ่มเติม</string>
134-    <string name="home_app_management_empty">แอปที่ขอร้องหรือขอใช้ Shizuku จะแสดงที่นี่</string>
135:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">โปรดลองปิดและเปิดใช้งาน \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" ใหม่ หากระบบยังคงค้นหาอยู่</string>
136-</resources>

manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml
1-<?xml version="1.0" encoding="utf-8"?>
2:<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
3-    android:description="@string/wireless_adb_accessibility_description"
4-    android:packageNames="com.android.settings"
5-    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"

manager/src/main/res/values-zh-rTW/strings.xml
75-    <string name="dialog_adb_discovery_message">請在「開發人員選項」中啟用「無線偵錯」功能。在切換網路時，「無線偵錯」會自動停用。
76-\n
77-\n注意：請不要停用「開發人員選項」或「USB 偵錯」，否則 Shizuku 會被停止。</string>
78:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">如果一直搜尋，請嘗試停用並啟用「無線偵錯」。</string>
79-    <string name="dialog_wireless_adb_not_enabled">無線偵錯未啟用。
80-\n請注意，在 Android 11 之前，要啟用無線偵錯必須先與電腦連線。</string>
81-    <string name="dialog_adb_pairing_message">請跟隨下面的步驟開始配對：「開發人員選項」 - 「無線偵錯」- 「使用配對碼配對裝置」。
--
103-    <string name="rish_description">透過 %1$s，您可以在任何終端機應用程式中連線到由 Shizuku 執行的 shell 並與之互動。 &lt;p&gt;有關 %1$s 的具體使用方式，請輕觸以檢視文件。</string>
104-    <string name="adb_pairing_tutorial_title">將 Shizuku 與您的裝置配對</string>
105-    <string name="adb_pairing_tutorial_content_steps">進入「開發人員選項」-「無線偵錯」。輕觸「使用配對碼配對裝置」，您將看到一個六位數字代碼。</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中輸入代碼來完成配對。</string>
107-    <string name="notification_channel_adb_pairing">無線偵錯配對</string>
108-    <string name="notification_adb_pairing_input_paring_code">輸入配對碼</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">正在尋找配對服務</string>

manager/src/main/res/values-id/strings.xml
2-<resources>
3-    <string name="home_status_service_version_update">Versi %2$s, %1$s &lt;br&gt; Mulai ulang untuk upgrade ke versi %3$s</string>
4-    <string name="home_adb_description">Untuk perangkat tanpa akses root, Anda harus menggunakan adb untuk memulai Shizuku (perlu terhubung dengan komputer). Proses ini harus diulang setiap kali perangkat di-restart. Harap <b><a href="%1$s">baca dokumentasi</a></b> untuk info lebih lanjut.</string>
5:    <string name="dialog_adb_discovery_message">Harap aktifkan \"Debug Nirkabel (Wireless Debugging)\" pada \"Pilihan Pengembang (Developer Option)\". Opsi \"Debug Nirkabel\" akan nonaktif otomatis saat koneksi berubah.
6-\n
7-\nSebagai catatan, jangan nonaktifkan \"Pilihan Pengembang\" atau \"Debug USB\", karena Shizuku akan terhenti.</string>
8-    <string name="dialog_adb_pairing_message">Harap mulai penyambungan melalui langkah berikut: \"Pilihan Pengembang\" – \"Debug Nirkabel\" – \"Sambungkan perangkat dengan kode penghubung\".
--
104-    <string name="home_wireless_adb_description">Pada Android 11 atau yang lebih baru, Anda dapat mengaktifkan debug Nirkabel dan memulai Shizuku langsung dari perangkat Anda, tanpa menyambungkan ke komputer.&lt;p&gt;Silakan lihat panduan langkah demi langkah terlebih dahulu.</string>
105-    <string name="adb_pairing_tutorial_content_notification">Notifikasi dari Shizuku akan membantu Anda untuk menyelesaikan pemasangan.</string>
106-    <string name="adb_pairing_tutorial_content_steps">Masuk \"Opsi developer\" - \"Debug nirkabel\". Sentuh \"Sambungkan perangkat dengan kode penghubung\", Anda akan melihat enam digit kode.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Masukkan kode pada notifikasi untuk menyelesaikan penyambungan.</string>
108-    <string name="notification_channel_adb_pairing">Pemasangan debug nirkabel</string>
109-    <string name="notification_adb_pairing_input_paring_code">Masukkan kode penyambungan</string>
110-    <string name="notification_adb_pairing_searching_for_service_title">Mencari layanan penyambungan</string>
--
132-\nAnda mungkin perlu memulai ulang Shizuku agar operasi dapat diterapkan.</string>
133-    <string name="home_adb_is_limited_title">Anda perlu mengambil langkah ekstra</string>
134-    <string name="home_app_management_empty">Aplikasi yang telah meminta atau mendeklarasikan Shizuku akan ditampilkan di sini.</string>
135:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Coba untuk matikan dan hidupkan kembali \"Debug nirkabel\" jika terus mencari.</string>
136-</resources>

manager/src/main/res/values-tr/strings.xml
100-    <string name="terminal_export_files">Dosyaları dışa aktar</string>
101-    <string name="adb_pairing_tutorial_content_notification">Shizuku’dan bir bildirim eşleştirmeyi tamamlamanıza yardım edecek.</string>
102-    <string name="adb_pairing_tutorial_content_steps">\"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" girin. \"Cihazı eşleştirme kodu ile eşleştir\"e dokunun, altı haneli bir kod göreceksiniz.</string>
103:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Eşleştirmeyi tamamlamak için kodu bildirime girin.</string>
104-    <string name="rish_description">%1$s ile herhangi bir terminal uygulamasında Shizuku\'nun shell run\'larına bağlanabilir ve bunlarla etkileşim kurabilirsiniz. &lt;p&gt;%1$s ayrıntılı kullanımı hakkında, belgeyi görüntülemek için dokunun.</string>
105-    <string name="adb_pairing_tutorial_title">Shizuku’yu cihazınızla eşleştirin</string>
106-    <string name="home_root_description_sui">Magisk kullanıyorsanız, %1$s’yi deneyebilirsiniz. Kök kullanıcıları için sonunda Shizuku’nun yerini alacak. %2$s’yi kullanmak için mevcut uygulamaların biraz değişmesi gerektiğini unutmayın.</string>
--
129-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Bazı sistemler (MIUI gibi), uygulama standart olarak ön plan hizmetini kullansa bile, arka planda çalıştıklarında ağa erişmesine izin vermez. Lütfen bu tür sistemlerde Shizuku için pil optimizasyon özelliklerini devre dışı bırakın.</string>
130-    <string name="settings_use_system_color">Sistem tema rengini kullan</string>
131-    <string name="home_adb_is_limited_title">Fazladan bi adım daha yapmanız gerekiyor</string>
132:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Eğer sürekli arıyorsa lütfen \"Wireless Debugging\" ayarını kapatıp açmayı deneyin.</string>
133-    <string name="home_app_management_empty">Shizuku iznine ihtiyaç duyan uygulamalar burada gösterilir.</string>
134-    <string name="home_adb_is_limited_description">Cihaz üreticiniz adb izinlerini kısıtladığı için Shizuku kullanan uygulamalar düzgün çalışmayacaktır. 
135-\n 

manager/src/main/res/values-uk/strings.xml
46-    <string name="permission_warning_template">Дозволити додатку <b>%1$s</b> таке: %2$s\?</string>
47-    <string name="home_wireless_adb_title">Запуск за допомогою налагоджування через Wi-Fi</string>
48-    <string name="adb_pairing_tutorial_content_notification">Повідомлення від Shizuku допоможе вам закінчити парування.</string>
49:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введіть код в повідомленні щоб завершити парування.</string>
50-    <string name="adb_pairing_tutorial_title">Парувати Shizuku з вашим пристроєм</string>
51-    <string name="notification_settings">Налаштування повідомлень</string>
52-    <string name="adb_pairing_tutorial_content_notification_blocked">Процес парування потребує, щоб ви взаємодіяли із сповіщенням від Shizuku. Будь ласка, дозвольте Shizuku публікувати сповіщення.</string>
--
135-\n
136-\nМожливо потрібно буде перезапустити Shizuku.</string>
137-    <string name="home_adb_is_limited_title">Потрібен ще один крок</string>
138:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Будь ласка, спробуйте вимкнути та увімкнути \"Налагодження через Wi-Fi\", якщо пошук продовжується.</string>
139-</resources>

manager/src/main/res/values/strings.xml
20-    <string name="home_adb_dialog_view_command_button_send">Send</string>
21-
22-    <!-- Home - Wireless Adb -->
23:    <string name="home_wireless_adb_title"><![CDATA[Start via Wireless debugging]]></string>
24:    <string name="home_wireless_adb_description"><![CDATA[On Android 11 or above, you can enable Wireless debugging and start Shizuku directly from your device, without connecting to a computer.<p>Please view the step-by-step guide first.]]></string>
25:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Before Android 11, connecting to a computer is required to enable Wireless debugging.]]></string>
26-    <string name="home_wireless_adb_view_guide_button">Step-by-step guide</string>
27-
28-    <!-- Adb -->
29:    <string name="dialog_adb_discovery">Searching for wireless debugging service</string>
30:    <string name="dialog_adb_discovery_message">Please enable \"Wireless debugging\" in \"Developer options\". \"Wireless debugging\" is automatically disabled when network changes.\n\nNote, do not disable \"Developer options\" or \"USB debugging\", or Shizuku will be stopped.</string>
31:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Please try to disable and enable \"Wireless debugging\" if it keeps searching.</string>
32-    <string name="dialog_adb_port">Port</string>
33-    <string name="dialog_adb_invalid_port">Port is an integer ranging from 1 to 65535.</string>
34-    <string name="adb_pairing">Linking</string>
35:    <string name="adb_paired">Linked</string>
36-    <string name="adb_unpair">Unlink</string>
37-    <string name="dialog_adb_pairing_title">Pair with device</string>
38-    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
40:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
41:    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
42:    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
44-    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
45-    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
46:    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
47-    <string name="adb_pair_required">Please go through the pairing step first.</string>
48-    <string name="development_settings">Developer options</string>
49-    <string name="notification_settings">Notification options</string>
50-    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
51-    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
52:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
54-    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
55-    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
56-    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
57:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
58-    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
59-    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
60-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
--
132-    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
133-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
134-    <string name="notification_working">Working…</string>
135:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
136:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
137-    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
138-    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
139-    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
--
172-
173-    <string name="experimental_network_start_menu">Start via local network (experimental)</string>
174-    <string name="experimental_network_start_title">Experimental network start</string>
175:    <string name="experimental_network_start_progress">Discovering and connecting to wireless debugging…</string>
176-    <string name="experimental_network_start_started">Shizuku started successfully.</string>
177-    <string name="experimental_network_start_already_running">Shizuku is already running.</string>
178-    <string name="experimental_network_start_retryable_error">Temporary error (%1$s): %2$s</string>
--
184-    <string name="home_stop_button">Stop Shizuku</string>
185-
186-    <string name="adb_pair">Link</string>
187:    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
188:    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
189:    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>
190-</resources>

manager/src/main/res/values-hu/strings.xml
43-    <string name="adb_pairing_tutorial_title">Párosítsa a Shizukut készülékével</string>
44-    <string name="adb_pairing_tutorial_content_notification">A Shizuku értesítése segít a párosítás befejezésében.</string>
45-    <string name="adb_pairing_tutorial_content_steps">Lépjen a \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" menüpontra. Koppintson az \"Eszköz párosítása párosítási kóddal\" lehetőségre, és megjelenik egy hatjegyű kód.</string>
46:    <string name="adb_pairing_tutorial_content_enter_pairing_code">A párosítás befejezéséhez írja be az értesítésben lévő kódot.</string>
47-    <string name="adb_pairing_tutorial_content_notification_blocked">A párosítási folyamat során kapcsolatba kell lépni Shizuku értesítésével. Kérjük, engedélyezze a Shizukunak, hogy értesítéseket tegyen közzé.</string>
48-    <string name="adb_pairing_tutorial_content_miui">Előfordulhat, hogy a MIUI-felhasználóknak át kell váltaniuk az értesítési stílust \"Android\"-ra a \"Értesítés\" - \"Értesítési árnyék\" lehetőségről a rendszerbeállításokban.</string>
49-    <string name="adb_pairing_tutorial_content_miui_2">Ellenkező esetben előfordulhat, hogy nem tudja megadni a párosítási kódot az értesítésből.</string>
--
146-    <string name="dialog_requesting_legacy_title">%1$s az örökölt Shizukut kéri</string>
147-    <string name="dialog_requesting_legacy_message"><![CDATA[<b>%1$s</b> modern Shizuku támogatással rendelkezik, de az örökölt Shizukut kéri. Ez azért lehet, mert a Shizuku nem fut, ellenőrizze a Shizuku alkalmazást.<p>Az örökölt Shizuku 2019 márciusa óta elavult.]]></string>
148-    <string name="dialog_requesting_legacy_button_open_shizuku">Nyissa meg a Shizukut</string>
149:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Próbálja kikapcsolni majd engedélyezni a \"Vezeték nélküli hibakeresés\" opciót, ha továbbra is keres.</string>
150-</resources>

manager/src/main/res/values-az/strings.xml
84-    <string name="adb_pairing_tutorial_content_miui_2">Əks təqdirdə siz bildirişdə olan cütləşdirmə kodunu daxil edə bilməyəcəksiniz</string>
85-    <string name="adb_pairing_tutorial_content_miui">MIUI istifadəçiləri sistem parametrlərində bildiriş tərzini \"Bildiriş\" - \"Bildiriş kölgəsi\"ndən \"Android\"ə keçirməli ola bilərlər</string>
86-    <string name="adb_pairing_tutorial_content_notification_blocked">Cütləşmə prosesi Shizukudan gələn bildirişi görməyinizi tələb edir. Zəhmət olmasa, Shizuku-ya bildirişlər göndərməyə icazə verin.</string>
87:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Cütləşdirməni tamamlamaq üçün bildirişdəki kodu daxil edin</string>
88-    <string name="adb_pairing_tutorial_content_steps">\"Tərtibatçı seçimləri\" - \"Simsiz debaq\" daxil olun. \"Cihazı cütləşdirmə kodu ilə cütləşdir\" klikləyin, altı rəqəmli kod görəcəksiniz.</string>
89-    <string name="adb_pairing_tutorial_content_notification">Shizukudan gələn bildiriş cütləşdirməni tamamlamağınız üçün sizə kömək edə bilər</string>
90-    <string name="adb_pairing_tutorial_title">Shizuku-nu cihazınızla cütləşdirin</string>

manager/src/main/res/values-pt/strings.xml
83-    <string name="adb_pairing_tutorial_content_miui_2">Caso contrário, talvez você não consiga inserir o código de pareamento da notificação.</string>
84-    <string name="adb_pairing_tutorial_content_miui">Os usuários do MIUI podem precisar mudar o estilo de notificação para \"Android\" de \"Notificação\" - \"Sombra de notificação\" nas configurações do sistema.</string>
85-    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de emparelhamento precisa que você interaja com uma notificação de Shizuku. Por favor, permita que Shizuku mostre notificações.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código na notificação para concluir o emparelhamento.</string>
87-    <string name="adb_pairing_tutorial_content_steps">Digite \"Opções do desenvolvedor\" - \"Depuração sem fio\". Toque em \"Emparelhar dispositivo com código de emparelhamento\", você verá um código de seis dígitos.</string>
88-    <string name="adb_pairing_tutorial_content_notification">Uma notificação de Shizuku ajudará você a concluir o emparelhamento.</string>
89-    <string name="adb_pairing_tutorial_title">Emparelhe Shizuku com seu dispositivo</string>
--
134-\nPode ser necessário reiniciar o Shizuku para que a operação entre em vigor.</string>
135-    <string name="home_adb_is_limited_title">Você precisa dar um passo extra</string>
136-    <string name="home_app_management_empty">Os aplicativos que solicitaram ou declararem Shizuku serão exibidos aqui.</string>
137:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, tente desabilitar e habilitar \"Depuração sem fio\" se continuar procurando.</string>
138-</resources>

manager/src/main/res/values-pl/strings.xml
107-    <string name="adb_pairing_tutorial_content_miui">Użytkownicy MIUI mogą potrzebować zmiany stylu powiadomień na \"Android\". Zmiana ta jest możliwa w menu ustawień systemu \"Powiadomienia\" - \"Styl powiadomień\".</string>
108-    <string name="notification_channel_adb_pairing">Parowanie debugowania bezprzewodowego</string>
109-    <string name="notification_adb_pairing_input_paring_code">Wprowadź kod parowania</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Wprowadź kod parowania w okienku powiadomienia aby ukończyć parowanie.</string>
111-    <string name="adb_pairing_tutorial_content_notification">Powiadomienie od Shizuku pomoże w dokończeniu parowania.</string>
112-    <string name="adb_pairing_tutorial_content_steps">Wejdź w menu \"Opcje programistyczne\" - \"Debugowanie bezprzewodowe\". Tapnij \"Sparuj urządzenie przy pomocy kodu parowania\" i zobaczysz 6-cio cyfrowy kod parowania.</string>
113-    <string name="notification_adb_pairing_retry">Ponów</string>
--
134-    <string name="adb_pairing_tutorial_content_network">Shizuku potrzebuje dostęp do sieci lokalnej. Jest kontrolowany przez pozwolenie sieciowe.</string>
135-    <string name="adb_pairing_tutorial_content_left_is_clickable">Należy pamiętać, że lewą część opcji „Debugowanie sieci bezprzewodowej” można kliknąć, dotknięcie jej spowoduje otwarcie nowej strony. Jedynie włączenie przełącznika po prawej stronie jest nieprawidłowe.</string>
136-    <string name="adb_pairing_tutorial_content_miui_2">W przeciwnym razie wprowadzenie kodu parowania z powiadomienia może nie być możliwe.</string>
137:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Proszę spróbować wyłączyć i włączyć ponownie \"Debugowanie bezprzewodowe\" jeśli nadal szuka.</string>
138-    <string name="settings_use_system_color">Użyj systemowego motywu kolorystycznego</string>
139-</resources>

manager/src/main/res/values-ru/strings.xml
104-    <string name="home_wireless_adb_description">На Android 11 или выше Вы можете включить отладку по Wi-Fi без дополнительного ПО, без подключения к компьютеру. Пожалуйста, сперва просмотрите инструкцию</string>
105-    <string name="adb_pairing_tutorial_content_miui">На оболочке MIUI может потребоваться сменить параметр в пункте системных настроек «Уведомления» – «Стиль уведомлений» на «Android».</string>
106-    <string name="adb_pairing_tutorial_content_steps">Перейдите в «Параметры разработчика» – «Отладка по Wi-Fi». Нажмите на «Сопряжение устройства с помощью кода сопряжения» и увидите шестизначный код.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введите код в уведомление для завершения процедуры сопряжения.</string>
108-    <string name="adb_pairing_tutorial_content_notification">Уведомление от Shizuku поможет завершить процедуру сопряжения.</string>
109-    <string name="rish_description">Посредством %1$s из любого приложения-терминала можно подключаться и взаимодействовать с shell, запущенной Shizuku. &lt;p&gt;Нажмите здесь для просмотра инструкции по работе с %1$s.</string>
110-    <string name="notification_adb_pairing_working_title">Выполняется сопряжение</string>
--
128-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Некоторые системы (та же MIUI) не разрешают приложениям доступ к сети, когда они не на экране, даже если те в основе задействуют службу переднего плана. Пожалуйста, добавьте Shizuku в исключения алгоритмов оптимизации заряда батареи на таких системах.</string>
129-    <string name="settings_use_system_color">Палитра цветов из системы</string>
130-    <string name="adb_pairing_tutorial_content_left_is_clickable">Обратите внимание, что левая часть опции \"Беспроводная отладка\" является кликабельной, нажатие на нее открывает новую страницу. Нажатие только на переключатель (справа) является неправильным.</string>
131:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Попробуй выключить и снова включить \"Отладка по Wi-Fi\", если поиск продолжается.</string>
132-    <string name="home_app_management_empty">Приложения, которые запросили или задекларировали использование Shizuku будут отображаться здесь.</string>
133-    <string name="home_adb_is_limited_description">Производитель вашего устройства ограничил права ADB, приложения использующие Shizuku будут работать не корректно.
134-\n

manager/src/main/res/values-es/strings.xml
17-    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
19-    <string name="adb_pairing">Vinculando</string>
20:    <string name="adb_paired">Vinculado</string>
21-    <string name="adb_unpair">Desvincular</string>
22-    <string name="home_root_title">Iniciar (dispositivo rooteado)</string>
23-    <string name="home_root_description_sui">Si esta usando Magisk, puedes probar %1$s. Para usuarios de root, esto eventualmente reemplazará Shizuku. Nota, aplicaciones existentes necesitan cambiar un poco para usar %2$s.</string>
--
51-    <string name="notification_settings">Opciones de notificación</string>
52-    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
53-    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
55-    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
56-    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
57-    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
--
60-    <string name="dialog_adb_discovery_message">Por favor activa \"Depuración inalámbrica\" en \"Opciones de Desarrollador\". \" Depuración inalámbrica\" se desactiva automáticamente cuando la red cambia.
61-\n
62-\nNota, no deshabilite las \"Opciones de Desarrollador\" o \"Depuración USB\", de lo contrario, Shizuku se detendrá.</string>
63:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, intente deshabilitar y volver a habilitar \"Depuración inalámbrica\" si es que no deja de seguir en búsqueda.</string>
64-    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
65-\nNota, versiones anteriores a Android 11, para habilitar depuración inalámbrica, la conexión a una computadora es requerida.</string>
66-    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".

manager/src/main/res/values-b+es+419/strings.xml
103-    <string name="adb_pairing_tutorial_content_notification">Shizuku te enviará una notificación para completar la vinculación</string>
104-    <string name="home_wireless_adb_description">A partir de Android 11 o menor, puedes activar la opción de depuración inalámbrica y ejecutar Shizuku desde tu dispositivo, sin necesidad de conectar a una computadora.&lt;p&gt;Por favor revisa la primera guía de paso a paso.</string>
105-    <string name="home_wireless_adb_view_guide_button">Guía paso a paso</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digita el código en la notificación para completar el emparejamiento.</string>
107-    <string name="notification_adb_pairing_input_paring_code">Ingresar código de emparejamiento</string>
108-    <string name="adb_pairing_tutorial_title">Vincula Shizuku con tu dispositivo</string>
109-    <string name="home_wireless_adb_description_pre_11">Versiones anteriores a Android 11, es necesario conectar a una computadora para activar la depuración inalámbrica.</string>

manager/src/main/res/values-fil/strings.xml
41-    <string name="adb_pairing_tutorial_content_miui_2">Kung hindi mo ito gagawin, maaaring hindi mo mailalagay ang code ng pagpapares sa notipikasyon.</string>
42-    <string name="adb_pairing_tutorial_content_miui">Maaaring kailangan ng mga gumagamit ng MIUI na gawing \"Android\" ang estilo ng notipikasyon sa \"Notification\" - \"Notification shade\" sa system settings.</string>
43-    <string name="adb_pairing_tutorial_content_notification_blocked">Kailangan mong makisalamuha sa isang notipikasyon mula sa Shizuku para makumpleto ang proseso sa pagpapares. Mangyaring payagan ang Shizuku na magpadala ng mga notipikasyon.</string>
44:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Ilagay ang code sa notipikasyon para makumpleto ang pagpapares.</string>
45-    <string name="adb_pairing_tutorial_content_steps">Pumunta sa \"Mga opsyon ng developer\" - \"Wireless na pag-debug\". Pindutin ang \"Pinapares ang device gamit ang code ng pagpapares\", may anim-na-numerong code kang makikita.</string>
46-    <string name="adb_pairing_tutorial_content_notification">Tutulungan ka ng isang notipikasyon mula sa Shizuku na tapusin ang pagpapares.</string>
47-    <string name="adb_pairing_tutorial_title">Ipares ang Shizuku sa device mo</string>
--
65-    <string name="adb_pairing">Pagpapares</string>
66-    <string name="dialog_adb_invalid_port">Ang port ay isang integer mula 1 hanggang 65535.</string>
67-    <string name="dialog_adb_port">Port</string>
68:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Mangyaring patayin at buksan ulit ang \"Wireless na pag-debug\" kung sige lang ito sa paghahanap.</string>
69-    <string name="dialog_adb_discovery_message">Buksan ang \"Wireless na pag-debug\" sa \"Mga opsyon ng developer\". Awtomatikong namamatay ang \"Wireless na pag-debug\" kapag may nagbago sa network.
70-\n
71-\nTandaan, huwag patayin ang \"Mga opsyon ng developer\" o \"Pag-debug ng USB\", mahihinto ang Shizuku.</string>

manager/src/main/res/values-zh-rCN/strings.xml
73-    <string name="dialog_adb_discovery_message">请在“开发者选项”中启用“无线调试”功能。当网络变化时“无线调试”会被自动禁用。
74-\n
75-\n注意：请不要禁用“开发者选项”或“USB 调试”，否则 Shizuku 会被停止。</string>
76:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">如果一直搜索，请尝试禁用并启用“无线调试”。</string>
77-    <string name="dialog_adb_pairing_discovery">正在搜索配对服务</string>
78-    <string name="dialog_wireless_adb_not_enabled">无线调试未启用。
79-\n请注意，在 Android 11 之前，要启用无线调试必须连接电脑。</string>
--
102-]]></string>
103-    <string name="adb_pairing_tutorial_title">将 Shizuku 与您的设备配对</string>
104-    <string name="adb_pairing_tutorial_content_steps">进入“开发者选项”-“无线调试”。点按“使用配对码配对设备”，您将看到一个六位数字代码。</string>
105:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中输入代码来完成配对。</string>
106-    <string name="adb_pairing_tutorial_content_finish">返回到 Shizuku 并启动 Shizuku。</string>
107-    <string name="notification_channel_adb_pairing">无线调试配对</string>
108-    <string name="notification_adb_pairing_input_paring_code">输入配对码</string>

manager/src/main/res/values-ko/strings.xml
86-    <string name="grant_dialog_button_deny">거부</string>
87-    <string name="permission_warning_template"><b>%1$s</b>을(를) %2$s에 허용하시겠습니까\?</string>
88-    <string name="adb_pairing_tutorial_content_notification">Shizuku의 알림이 페어링을 완료하는 데 도움이 될 수도 있습니다.</string>
89:    <string name="adb_pairing_tutorial_content_enter_pairing_code">알림에 코드를 입력하면 페어링이 완료됩니다.</string>
90-    <string name="adb_pairing_tutorial_content_miui">MIUI 사용자는 시스템 설정의 \"알림\" - \"알림 창\"에서 알림 스타일을 \"Android\"로 전환해야 합니다.</string>
91-    <string name="adb_pairing_tutorial_content_miui_2">그렇지 않으면 알림에서 페어링 코드를 입력하지 못할 수 있습니다.</string>
92-    <string name="terminal_tutorial_1_description">선택한 폴더에 같은 이름의 파일이 있으면 삭제됩니다.
--
132-    <string name="settings_use_system_color">시스템 테마 색상 사용</string>
133-    <string name="home_adb_is_limited_title">추가 단계를 진행해야 합니다</string>
134-    <string name="home_app_management_empty">Shizuku에 요청 또는 선언한 앱들이 여기에 표시됩니다.</string>
135:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">\"무선 디버깅\"이 검색중으로 유지된다면 비활성화했다가 다시 활성화해 보세요.</string>
136-</resources>

manager/src/main/res/values-vi/strings.xml
105-    <string name="notification_adb_pairing_succeed_text">Bạn có thể khởi động dịch vụ Shizuku ngay bây giờ.</string>
106-    <string name="notification_adb_pairing_failed_title">Ghép nối thất bại</string>
107-    <string name="notification_adb_pairing_retry">Thử lại</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Nhập mã vào thông báo để hoàn tất quá trình ghép nối.</string>
109-    <string name="adb_pairing_tutorial_content_notification">Một thông báo từ Shizuku sẽ giúp bạn hoàn thành việc ghép nối.</string>
110-    <string name="adb_pairing_tutorial_content_steps">Nhập \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi qua Wi-Fi\". Nhấn vào \"Ghép nối thiết bị bằng mã ghép nối\", bạn sẽ thấy một mã gồm sáu chữ số.</string>
111-    <string name="adb_pairing_tutorial_title">Ghép nối Shizuku với thiết bị của bạn</string>
--
126-    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Một số hệ thống (chẳng hạn như MIUI) không cho phép ứng dụng truy cập mạng khi chúng không hiển thị, ngay cả khi ứng dụng sử dụng dịch vụ nền trước làm tiêu chuẩn. Vui lòng tắt các tính năng tối ưu hóa pin cho Shizuku trên các hệ thống như vậy.</string>
127-    <string name="settings_use_system_color">Sử dụng màu chủ đề hệ thống</string>
128-    <string name="home_app_management_empty">Các ứng dụng đã yêu cầu hoặc khai báo Shizuku sẽ hiển thị ở đây.</string>
129:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Vui lòng thử tắt và bật \"Gỡ lỗi không dây\" nếu nó tiếp tục tìm kiếm.</string>
130-</resources>

manager/src/main/res/values-it/strings.xml
33-    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
34-    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
35-    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
37-    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
38-    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
39-    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
--
134-\n
135-\nPotrebbe essere necessario riavviare Shizuku per rendere effettiva l\'operazione.</string>
136-    <string name="home_app_management_empty">Le app che hanno richiesto o dichiarato Shizuku verranno visualizzate qui</string>
137:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Prova a disabilitare e abilitare \"Debug Wireless\" se continua a cercare.</string>
138-</resources>

manager/src/main/res/values-de/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="dialog_adb_discovery">Nach kabellosem Debugging-Dienst suchen</string>
4:    <string name="home_wireless_adb_title">Über Wireless-Debugging starten</string>
5-    <string name="home_adb_dialog_view_command_button_send">Senden</string>
6-    <string name="home_adb_dialog_view_command_copy_button">Kopieren</string>
7-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* Es gibt noch einige andere Überlegungen, bitte vergewissern, dass Sie zuerst die Hilfe gelesen haben.</string>
--
28-    <string name="home_root_description">Außerdem kann Shizuku beim Booten automatisch gestartet werden. Wenn nicht, überprüfen Sie bitte, ob Ihr System oder Tools von Drittanbietern Shizuku eingeschränkt haben.&lt;br&gt;Sie können auf %s verweisen.</string>
29-    <string name="development_settings">Entwickleroptionen</string>
30-    <string name="adb_pairing_requires_multi_window">Bitte zuerst in den Modus \"Geteilter Bildschirm\" (Mehrfenster) gehen.</string>
31:    <string name="dialog_adb_discovery_message">Bitte \"Wireless Debugging\" in den \"Entwickleroptionen\" aktivieren. \"Wireless Debugging\" wird automatisch deaktiviert, wenn sich das Netzwerk ändert.
32-\n
33-\nHinweis: \"Entwickleroptionen\" oder \"USB-Debugging\" nicht deaktivieren, sonst wird Shizuku gestoppt.</string>
34-    <string name="grant_dialog_button_deny">Verweigern</string>
--
81-    <string name="adb_pairing_requires_multi_window_reason">Der Kopplungsdialog muss immer sichtbar sein. Den Split-Screen Modus zu benutzen, ist der einzige Weg diese App und den Systemdialog zur selben Zeit sichtbar zu lassen.</string>
82-    <string name="dialog_adb_pairing_paring_code">Kopplungscode</string>
83-    <string name="paring_code_is_wrong">Kopplungscode ist falsch.</string>
84:    <string name="dialog_adb_pairing_message">Bitte die Kopplung mit den folgenden Schritten straten: \"Entwickleroptionen\" - \"Kabelloses Debugging\" - \"Gerät mit Pairing-Code koppeln\".
85-\n
86:\nNachdem der Kopplungsrozess gestartet wurde, können Sie den Pairing-Code eingeben.</string>
87-    <string name="cannot_connect_port">Verbindung zum kabellosen Debugging-Dienst nicht möglich.</string>
88-    <string name="dialog_adb_pairing_discovery">Nach Kopplungsdienst suchen</string>
89-    <string name="dialog_adb_pairing_title">Mit Gerät koppeln</string>
--
99-    <string name="home_terminal_description">Befehle über Shizuku in Terminal-Apps ausführen, die Sie mögen</string>
100-    <string name="home_terminal_title">Shizuku in Terminal-Apps verwenden</string>
101-    <string name="terminal_tutorial_3_description">Einige Tipps: %1$s die Ausführungsberechtigung erteilen und zu %2$s hinzufügen, dann können Sie %1$s direkt verwenden.</string>
102:    <string name="home_wireless_adb_description">Unter Android 11 oder höher können Sie Wireless Debugging aktivieren und Shizuku direkt von Ihrem Gerät aus starten, ohne eine Verbindung zu einem Computer herzustellen.&lt;p&gt;Bitte zuerst die Schritt-für-Schritt-Anleitung ansehen.</string>
103-    <string name="notification_adb_pairing_service_found_title">Kopplungsdienst gefunden</string>
104-    <string name="adb_pairing_tutorial_title">Shizuku mit Ihrem Gerät koppeln</string>
105:    <string name="adb_pairing_tutorial_content_steps">\"Entwickleroptionen\" - \"Kabelloses Debugging\" wählen. Auf \"Gerät mit Pairing-Code koppeln\", ein sechsstelligen Code ist zusehen.</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Code aus der Benachrichtigung eingeben, um die Kopplung abzuschließen.</string>
107-    <string name="adb_pairing_tutorial_content_miui_2">Andernfalls können Sie den Kopplungscode möglicherweise nicht über die Meldung eingeben.</string>
108-    <string name="notification_adb_pairing_stop_searching">Suche beenden</string>
109-    <string name="notification_adb_pairing_searching_for_service_title">Nach Kopplungsdienst suchen</string>
--
115-    <string name="notification_adb_pairing_input_paring_code">Kopplungscode eingeben</string>
116-    <string name="notification_adb_pairing_working_title">Koppeln läuft</string>
117-    <string name="adb_pairing_tutorial_content_notification">Eine Benachrichtigung von Shizuku wird Ihnen helfen, die Kopplung abzuschließen.</string>
118:    <string name="home_wireless_adb_description_pre_11">Vor Android 11 ist eine Verbindung zu einem Computer erforderlich, um Wireless Debugging zu aktivieren.</string>
119-    <string name="home_wireless_adb_view_guide_button">Schritt-für-Schritt-Anleitung</string>
120-    <string name="adb_pairing_tutorial_content_miui">MIUI-Nutzer müssen in den Systemeinstellungen unter \"Benachrichtigung\" - \"Benachrichtigungsleiste\" möglicherweise den Benachrichtigungsstil auf \"Android\" umstellen.</string>
121-    <string name="adb_pairing_tutorial_content_finish">Zurück zu Shizuku und Shizuku starten.</string>
--
132-\nEventuell müssen Sie Shizuku neustarten, damit die Änderungen angewandt werden.</string>
133-    <string name="home_adb_is_limited_title">Sie müssen einen zusätzlichen Schritt durchführen</string>
134-    <string name="home_app_management_empty">Apps, die Shizuku angefordert oder deklariert haben, werden hier angezeigt.</string>
135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Bitte beachte, dass der linke Teil der \"Wireless debugging\"-Option anklickbar ist; wird es angetippt öffnet es eine neue Seite. Lediglich den Schalter auf der rechten Seite umzulegen ist falsch.</string>
136:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Bitte versuche \"Wireless debugging\" aus- und einzuschalten, falls es weiterhin sucht.</string>
137-</resources>

manager/src/main/res/values-cs/strings.xml
93-    <string name="home_terminal_description">Spouštějte příkazy přes Shizuku v terminálových aplikacích které máte rádi</string>
94-    <string name="adb_pairing_tutorial_title">Spárovat Shizuku s vaším zařízením</string>
95-    <string name="adb_pairing_tutorial_content_steps">Otevřete \"Vývojářská Nastavení\" - \"Bezdrátové ladění\". Klikněte na \"Spárovat zařízení s párovacím kódem\", uvidíte šesti-místný kód.</string>
96:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Zadejte ten kód do oznámení aby jste dokončili párování.</string>
97-    <string name="adb_pairing_tutorial_content_miui_2">Jinak, možná nebudete moct zadat párovací kód do oznámení.</string>
98-    <string name="home_wireless_adb_description_pre_11">Před Androidem 11, připojení k počítači je vyžadováno k povolení Bezdrátového Ladění.</string>
99-    <string name="home_wireless_adb_view_guide_button">Návod krok-za-krokem</string>
--
104-    <string name="terminal_tutorial_2">Pak, použijte jakýkoliv textový editor k otevření a upravení %1$s.</string>
105-    <string name="terminal_tutorial_2_description">Jako příklad, pokud chcete použít Shizuku v %1$su, musíte změnit %2$s na %3$s (%4$s je jméno balíčku %1$su).</string>
106-    <string name="terminal_tutorial_3">Nakonec, přesuňte ty soubory někam kde k nim vaše terminálová aplikace může přistupovat a budete moci používat %1$s aby jste pouštěli příkazy přes Shizuku.</string>
107:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Prosím zkuste zakázat a znovu povolit \"Bezdrátové ladění\" pokud nepřestává hledat.</string>
108-    <string name="notification_channel_adb_pairing">Párování bezdrátového ladění</string>
109-    <string name="notification_adb_pairing_input_paring_code">Vložte párovací kód</string>
110-    <string name="notification_adb_pairing_service_found_title">Párovací služba nalezena</string>

manager/src/main/res/values-ca/strings.xml
11-    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
12-    <string name="adb_pairing">Maridatge</string>
13-    <string name="dialog_adb_invalid_port">El port és un nombre enter que va de l\'1 al 65535.</string>
14:    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Si us plau, proveu de desactivar i activar \"Depuració sense fil\" si continua cercant.</string>
15-    <string name="dialog_adb_discovery">Cercant servei de depuració sense fil</string>
16-    <string name="home_wireless_adb_view_guide_button">Guia pas a pas</string>
17-    <string name="home_wireless_adb_title">Comenceu mitjançant la depuració sense fil</string>

===== ACCESSIBILITY SERVICE CONFIGURATIONS =====
manager/src/main/res/xml/settings.xml
manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml
manager/src/main/res/xml/backup_descriptor.xml
manager/src/main/res/xml/data_extraction_rules.xml
    ~/An/Shizuku_Molules    ext-experimental !24 ?13 
