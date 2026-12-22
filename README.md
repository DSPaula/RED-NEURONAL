    ~/An/Shizuku_Molules    ext-experimental❯ >....
omeActivity.kt

printf '\n===== 4. HOME ADAPTER =====\n'
rg -n -C 14 'updateData|isRunning|serviceStatus|status.uid|Emparej|Pair|Start|Stop|Shizuku' \
  manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt

printf '\n===== 5. ESTADO Y PREFERENCIAS ADB =====\n'
rg -n -C 8 'AdbKey|AdbPaired|paired|pairing|Pairing|rotate|regenerate|delete|remove' \
  manager/src/main/java manager/src/main/java

printf '\n===== 6. OPERACIONES DE INICIO Y CIERRE =====\n'
rg -n -C 10 'Shizuku\.exit|stopShizuku|NetworkShizukuStartOperation|StartOperation|binderDead|binderReceived' \
  manager/src/main/java ext

===== 1. HOME VIEWMODEL =====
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

===== 2. SERVICE STATUS =====
     1	package moe.shizuku.manager.model
     2
     3	import rikka.shizuku.Shizuku
     4
     5	data class ServiceStatus(
     6	        val uid: Int = -1,
     7	        val apiVersion: Int = -1,
     8	        val patchVersion: Int = -1,
     9	        val seContext: String? = null,
    10	        val permission: Boolean = false
    11	) {
    12	    val isRunning: Boolean
    13	        get() = Shizuku.pingBinder()
    14	}

===== 3. HOME ACTIVITY =====
33-import rikka.recyclerview.fixEdgeEffect
34-import rikka.shizuku.Shizuku
35-import dev.dspaula.ext.app.ExtAppComposition
36-import dev.dspaula.ext.core.start.StartResult
37-
38-abstract class HomeActivity : AppBarActivity() {
39-
40-    private var networkStartInProgress = false
41-    private var networkStartCancellation: CancellationSignal? = null
42-    private var networkStartDialog: androidx.appcompat.app.AlertDialog? = null
43-
44-    private val binderReceivedListener = Shizuku.OnBinderReceivedListener {
45:        checkServerStatus()
46-        appsModel.load()
47-    }
48-
49-    private val binderDeadListener = Shizuku.OnBinderDeadListener {
50:        checkServerStatus()
51-    }
52-
53-    private val homeModel by viewModels { HomeViewModel() }
54-    private val appsModel by appsViewModel()
55-    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
56-
57:    override fun onCreate(savedInstanceState: Bundle?) {
58:        super.onCreate(savedInstanceState)
59-
60-        val binding = HomeActivityBinding.inflate(layoutInflater)
61-        setContentView(binding.root)
62-
63:        homeModel.serviceStatus.observe(this) {
64-            // Refresh the original Shizuku card whenever the Binder status is published.
65-            adapter.updateData()
66-
67-            if (it.status == Status.SUCCESS) {
68-                val status = it.data ?: return@observe
69-                if (status.isRunning && status.uid >= 0) {
70-                    ShizukuSettings.setLastLaunchMode(
71-                        if (status.uid == 0) {
72-                            ShizukuSettings.LaunchMethod.ROOT
73-                        } else {
74-                            ShizukuSettings.LaunchMethod.ADB
75-                        }
--
80-        appsModel.grantedCount.observe(this) {
81-            if (it.status == Status.SUCCESS) {
82-                adapter.updateData()
83-            }
84-        }
85-
86-        val recyclerView = binding.list
87-        recyclerView.adapter = adapter
88-        recyclerView.fixEdgeEffect()
89-        recyclerView.addItemSpacing(top = 4f, bottom = 4f, unit = TypedValue.COMPLEX_UNIT_DIP)
90-        recyclerView.addEdgeSpacing(top = 4f, bottom = 4f, left = 16f, right = 16f, unit = TypedValue.COMPLEX_UNIT_DIP)
91-
92:        Shizuku.addBinderReceivedListenerSticky(binderReceivedListener)
93:        Shizuku.addBinderDeadListener(binderDeadListener)
94-    }
95-
96:    override fun onResume() {
97:        super.onResume()
98:        checkServerStatus()
99-    }
100-
101:    private fun checkServerStatus() {
102-        homeModel.reload()
103-    }
104-
105-    override fun onDestroy() {
106-        networkStartCancellation?.cancel()
107-        networkStartDialog?.dismiss()
108-        networkStartCancellation = null
109-        networkStartDialog = null
110-        super.onDestroy()
111-        Shizuku.removeBinderReceivedListener(binderReceivedListener)
112-        Shizuku.removeBinderDeadListener(binderDeadListener)
113-    }
--
136-                .create()
137-
138-            networkStartDialog = dialog
139-            dialog.setOnCancelListener { signal.cancel() }
140-            dialog.show()
141-
142-            val job = lifecycleScope.launch {
143-                try {
144-                    val result = withContext(Dispatchers.IO) {
145-                        operation.execute(signal)
146-                    }
147-                    if (!isFinishing && !isDestroyed) {
148:                        showNetworkStartResult(result)
149-                    }
150-                } catch (e: CancellationException) {
151-                    signal.cancel()
152-                    throw e
153-                } catch (e: Throwable) {
154-                    if (!isFinishing && !isDestroyed) {
155-                        MaterialAlertDialogBuilder(this@HomeActivity)
156-                            .setTitle(R.string.experimental_network_start_title)
157-                            .setMessage(
158-                                getString(
159-                                    R.string.experimental_network_start_unexpected_error,
160-                                    e.message ?: e.javaClass.simpleName
--
192-                .setTitle(R.string.experimental_network_start_title)
193-                .setMessage(
194-                    getString(
195-                        R.string.experimental_network_start_unexpected_error,
196-                        e.message ?: e.javaClass.simpleName
197-                    )
198-                )
199-                .setPositiveButton(android.R.string.ok, null)
200-                .show()
201-        }
202-    }
203-
204:    private fun showNetworkStartResult(result: StartResult) {
205-        val message = when (result.status) {
206-            StartResult.Status.STARTED,
207-            StartResult.Status.ALREADY_RUNNING -> {
208-                // El resultado exitoso se refleja en la pantalla principal.
209-                // No se necesita una confirmación modal adicional.
210:                checkServerStatus()
211-                return
212-            }
213-
214-            StartResult.Status.RETRYABLE_FAILURE -> {
215-                val error = result.error
216-                getString(
217-                    R.string.experimental_network_start_retryable_error,
218-                    error.code,
219-                    error.message
220-                )
221-            }
222-
--
230-            }
231-
232-            StartResult.Status.CANCELLED -> return
233-        }
234-
235-        MaterialAlertDialogBuilder(this)
236-            .setTitle(R.string.experimental_network_start_title)
237-            .setMessage(message)
238-            .setPositiveButton(android.R.string.ok, null)
239-            .show()
240-    }
241-
242:    override fun onCreateOptionsMenu(menu: Menu): Boolean {
243-        menuInflater.inflate(R.menu.main, menu)
244-        return true
245-    }
246-
247-    override fun onOptionsItemSelected(item: MenuItem): Boolean {
248-        return when (item.itemId) {
249-            R.id.action_about -> {
250-                val binding = AboutDialogBinding.inflate(LayoutInflater.from(this), null, false)
251-                binding.sourceCode.movementMethod = LinkMovementMethod.getInstance()
252-                binding.sourceCode.text = getString(
253-                    R.string.about_view_source_code,
254-                    "<b><a href=\"https://github.com/RikkaApps/Shizuku\">GitHub</a></b>"

===== 4. HOME ADAPTER =====
1-package moe.shizuku.manager.home
2-
3-import android.os.Build
4-import moe.shizuku.manager.management.AppsViewModel
5-import moe.shizuku.manager.utils.EnvironmentUtils
6-import moe.shizuku.manager.utils.UserHandleCompat
7-import rikka.recyclerview.IdBasedRecyclerViewAdapter
8-import rikka.recyclerview.IndexCreatorPool
9:import rikka.shizuku.Shizuku
10-
11-class HomeAdapter(private val homeModel: HomeViewModel, private val appsModel: AppsViewModel) :
12-    IdBasedRecyclerViewAdapter(ArrayList()) {
13-
14-    init {
15:        updateData()
16-        setHasStableIds(true)
17-    }
18-
19-    companion object {
20-
21-        private const val ID_STATUS = 0L
22-        private const val ID_APPS = 1L
23-        private const val ID_TERMINAL = 2L
24-        private const val ID_START_ROOT = 3L
25-        private const val ID_START_WADB = 4L
26-        private const val ID_START_ADB = 5L
27-        private const val ID_LEARN_MORE = 6L
28-        private const val ID_ADB_PERMISSION_LIMITED = 7L
29-    }
30-
31-    override fun onCreateCreatorPool(): IndexCreatorPool {
32-        return IndexCreatorPool()
33-    }
34-
35:    fun updateData() {
36:        val status = homeModel.serviceStatus.value?.data ?: return
37-        val grantedCount = appsModel.grantedCount.value?.data ?: 0
38-        val adbPermission = status.permission
39:        val running = status.isRunning
40-        val isPrimaryUser = UserHandleCompat.myUserId() == 0
41-
42-        clear()
43-        addItem(ServerStatusViewHolder.CREATOR, status, ID_STATUS)
44-
45-        if (adbPermission) {
46-            addItem(ManageAppsViewHolder.CREATOR, status to grantedCount, ID_APPS)
47-            addItem(TerminalViewHolder.CREATOR, status, ID_TERMINAL)
48-        }
49-
50-        if (running && !adbPermission) {
51-            addItem(AdbPermissionLimitedViewHolder.CREATOR, status, ID_ADB_PERMISSION_LIMITED)
52-        }
53-
54-        if (isPrimaryUser) {
55-            val root = EnvironmentUtils.isRooted()
56:            val rootRestart = running && status.uid == 0
57-
58-            if (root) {
59:                addItem(StartRootViewHolder.CREATOR, rootRestart, ID_START_ROOT)
60-            }
61-
62-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R || EnvironmentUtils.getAdbTcpPort() > 0) {
63:                addItem(StartWirelessAdbViewHolder.CREATOR, null, ID_START_WADB)
64-            }
65-
66:            addItem(StartAdbViewHolder.CREATOR, null, ID_START_ADB)
67-
68-            if (!root) {
69:                addItem(StartRootViewHolder.CREATOR, rootRestart, ID_START_ROOT)
70-            }
71-        }
72-        addItem(LearnMoreViewHolder.CREATOR, null, ID_LEARN_MORE)
73-        notifyDataSetChanged()
74-    }
75-}

===== 5. ESTADO Y PREFERENCIAS ADB =====
manager/src/main/java/moe/shizuku/manager/ShizukuManagerProvider.kt
45-                                USER_SERVICE_ARG_TOKEN to token
46-                            ))
47-                            reply!!.putParcelable(EXTRA_BINDER, BinderContainer(Shizuku.getBinder()))
48-                        } catch (e: Throwable) {
49-                            LOGGER.e(e, "attachUserService $token")
50-                            reply = null
51-                        }
52-
53:                        Shizuku.removeBinderReceivedListener(this)
54-
55-                        countDownLatch.countDown()
56-                    }
57-                }
58-
59-                Shizuku.addBinderReceivedListenerSticky(listener, workerHandler)
60-
61-                return try {

manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
33-import javax.crypto.KeyGenerator
34-import javax.crypto.spec.GCMParameterSpec
35-import javax.crypto.spec.SecretKeySpec
36-import javax.net.ssl.SSLContext
37-import javax.net.ssl.SSLEngine
38-import javax.net.ssl.X509ExtendedKeyManager
39-import javax.net.ssl.X509ExtendedTrustManager
40-
41:private const val TAG = "AdbKey"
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
365-        sslContext.init(arrayOf(keyManager), arrayOf(trustManager), SecureRandom())
366-        sslContext
367-    }
368-
369-    @RequiresApi(Build.VERSION_CODES.R)
370-    override fun getTlsContext(): SSLContext = sslContext
371-}
372-
373:interface AdbKeyStore {
374-
375-    fun put(bytes: ByteArray)
376-
377-    fun get(): ByteArray?
378-
379-    fun getString(key: String): String?
380-
381-    fun putString(key: String, value: String)
382-}
383-
384:class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
385-
386-    private val preferenceKey = "adbkey"
387-
388-    override fun put(bytes: ByteArray) {
389-        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
390-        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
391-            throw IllegalStateException("Unable to persist encrypted ADB identity")
392-        }

manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
33-import javax.crypto.KeyGenerator
34-import javax.crypto.spec.GCMParameterSpec
35-import javax.crypto.spec.SecretKeySpec
36-import javax.net.ssl.SSLContext
37-import javax.net.ssl.SSLEngine
38-import javax.net.ssl.X509ExtendedKeyManager
39-import javax.net.ssl.X509ExtendedTrustManager
40-
41:private const val TAG = "AdbKey"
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
365-        sslContext.init(arrayOf(keyManager), arrayOf(trustManager), SecureRandom())
366-        sslContext
367-    }
368-
369-    @RequiresApi(Build.VERSION_CODES.R)
370-    override fun getTlsContext(): SSLContext = sslContext
371-}
372-
373:interface AdbKeyStore {
374-
375-    fun put(bytes: ByteArray)
376-
377-    fun get(): ByteArray?
378-
379-    fun getString(key: String): String?
380-
381-    fun putString(key: String, value: String)
382-}
383-
384:class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
385-
386-    private val preferenceKey = "adbkey"
387-
388-    override fun put(bytes: ByteArray) {
389-        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
390-        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
391-            throw IllegalStateException("Unable to persist encrypted ADB identity")
392-        }

manager/src/main/java/moe/shizuku/manager/management/ApplicationManagementActivity.kt
72-        })
73-
74-        Shizuku.addBinderDeadListener(binderDeadListener)
75-    }
76-
77-    override fun onDestroy() {
78-        super.onDestroy()
79-
80:        Shizuku.removeBinderDeadListener(binderDeadListener)
81-    }
82-
83-    override fun onResume() {
84-        super.onResume()
85-        adapter.notifyDataSetChanged()
86-    }
87-}

manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
6-open class AdbException : Exception {
7-
8-    constructor(message: String, cause: Throwable?) : super(message, cause)
9-    constructor(message: String) : super(message)
10-    constructor(cause: Throwable) : super(cause)
11-    constructor()
12-}
13-
14:class AdbInvalidPairingCodeException : AdbException()
15-
16:class AdbKeyException(cause: Throwable) : AdbException(cause)

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
37-
38-    private val viewModel by viewModels { ViewModel(requireContext()) }
39-
40-    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
41-        val context = requireContext()
42-        binding = AdbPairDialogBinding.inflate(LayoutInflater.from(context))
43-
44-        val builder = MaterialAlertDialogBuilder(context).apply {
45:            setTitle(R.string.dialog_adb_pairing_title)
46-            setView(binding.root)
47-            setNegativeButton(android.R.string.cancel, null)
48-            setPositiveButton(android.R.string.ok, null)
49-            setNeutralButton(R.string.development_settings, null)
50-        }
51-        val dialog = builder.create()
52-        dialog.setCanceledOnTouchOutside(false)
53-        dialog.setOnShowListener { onDialogShow(dialog) }
54-        return dialog
55-    }
56-
57-    private fun onDialogShow(dialog: AlertDialog) {
58:        binding.pairingCode.editText!!.doAfterTextChanged {
59:            binding.pairingCode.error = null
60-        }
61-
62:        binding.pairingCode.error = null
63-
64-        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
65-
66-        dialog.getButton(AlertDialog.BUTTON_NEUTRAL).setOnClickListener {
67-            val intent = Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS)
68-            intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
69-            intent.putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
70-            try {
--
81-                -1
82-            }
83-            if (port > 65535 || port < 1) {
84-                binding.port.isVisible = true
85-                binding.port.error = context.getString(R.string.dialog_adb_invalid_port)
86-                return@setOnClickListener
87-            }
88-
89:            val password = binding.pairingCode.editText!!.text.toString()
90-
91-            viewModel.run(port, password)
92-        }
93-
94-        viewModel.port.observe(this) {
95-            if (it == -1) {
96:                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
97-                binding.text1.isVisible = true
98:                binding.pairingCode.isVisible = false
99-                binding.port.editText!!.setText(it.toString())
100-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
101-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
102-            } else {
103:                dialog.setTitle(R.string.dialog_adb_pairing_title)
104-                binding.text1.isVisible = false
105:                binding.pairingCode.isVisible = true
106-                binding.port.editText!!.setText(it.toString())
107-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
108-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
109-            }
110-        }
111-    }
112-
113-    override fun onActivityCreated(savedInstanceState: Bundle?) {
--
116-        val context = requireContext()
117-        val inMultiScreenOrDisplay = (requireActivity().isInMultiWindowMode
118-                || (requireActivity().window?.decorView?.display?.displayId ?: -1) > 0)
119-
120-        binding.text1.isVisible = inMultiScreenOrDisplay
121-        binding.text2.isVisible = !inMultiScreenOrDisplay
122-
123-        if (inMultiScreenOrDisplay) {
124:            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
125-        } else {
126:            dialog?.setTitle(R.string.dialog_adb_pairing_title)
127-        }
128-
129-        viewModel.result.observe(this) {
130-            if (it == null) {
131-                dismissAllowingStateLoss()
132-            } else {
133-                when (it) {
134-                    is ConnectException -> {
135-                        binding.port.error = context.getString(R.string.cannot_connect_port)
136-                    }
137:                    is AdbInvalidPairingCodeException -> {
138:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
139-                    }
140:                    is AdbKeyException -> {
141-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
142-                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
143-                    }
144-                }
145-            }
146-        }
147-    }
148-
--
176-    fun run(port: Int, password: String) {
177-        GlobalScope.launch(Dispatchers.IO) {
178-            val host = "127.0.0.1"
179-
180-            val key = try {
181-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
182-            } catch (e: Throwable) {
183-                e.printStackTrace()
184:                _result.postValue(AdbKeyException(e))
185-                return@launch
186-            }
187-
188:            AdbPairingClient(host, port, password, key).runCatching {
189-                start()
190-            }.onFailure {
191-                _result.postValue(it)
192-                it.printStackTrace()
193-            }.onSuccess {
194-                if (it) {
195-                    _result.postValue(null)
196-                }

manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
6-open class AdbException : Exception {
7-
8-    constructor(message: String, cause: Throwable?) : super(message, cause)
9-    constructor(message: String) : super(message)
10-    constructor(cause: Throwable) : super(cause)
11-    constructor()
12-}
13-
14:class AdbInvalidPairingCodeException : AdbException()
15-
16:class AdbKeyException(cause: Throwable) : AdbException(cause)

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
10-import android.provider.Settings
11-import android.util.Log
12-import android.widget.Toast
13-import androidx.annotation.RequiresApi
14-import androidx.core.view.isGone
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
28-    override fun onCreate(savedInstanceState: Bundle?) {
29-        super.onCreate(savedInstanceState)
30-        val context = this
31-
32:        binding = AdbPairingTutorialActivityBinding.inflate(layoutInflater)
33-        setContentView(binding.root)
34-        supportActionBar?.setDisplayHomeAsUpEnabled(true)
35-
36-        notificationEnabled = isNotificationEnabled()
37-
38-        if (notificationEnabled) {
39:            startPairingService()
40-        }
41-
42-        binding.apply {
43-            syncNotificationEnabled()
44-
45-            if (DeviceCompatibility.isMiui()) {
46-                miui.isVisible = true
47-            }
--
77-            notificationDisabled.isGone = notificationEnabled
78-        }
79-    }
80-
81-    private fun isNotificationEnabled(): Boolean {
82-        val context = this
83-
84-        val nm = context.getSystemService(NotificationManager::class.java)
85:        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
86-        return nm.areNotificationsEnabled() &&
87-                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
88-    }
89-
90-    override fun onResume() {
91-        super.onResume()
92-
93-        val newNotificationEnabled = isNotificationEnabled()
94-        if (newNotificationEnabled != notificationEnabled) {
95-            notificationEnabled = newNotificationEnabled
96-            syncNotificationEnabled()
97-
98-            if (newNotificationEnabled) {
99:                startPairingService()
100-            }
101-        }
102-    }
103-
104:    private fun startPairingService() {
105:        val intent = AdbPairingService.startIntent(this)
106-        try {
107-            startForegroundService(intent)
108-        } catch (e: Throwable) {
109-            Log.e(AppConstants.TAG, "startForegroundService", e)
110-
111-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
112-                && e is ForegroundServiceStartNotAllowedException
113-            ) {

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
11-import kotlinx.coroutines.Dispatchers
12-import kotlinx.coroutines.GlobalScope
13-import kotlinx.coroutines.launch
14-import moe.shizuku.manager.AppConstants.EXTRA
15-import moe.shizuku.manager.R
16-import dev.dspaula.ext.app.ExtAppComposition
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.adb.AdbClient
19:import moe.shizuku.manager.adb.AdbKey
20:import moe.shizuku.manager.adb.AdbKeyException
21:import moe.shizuku.manager.adb.PreferenceAdbKeyStore
22-import moe.shizuku.manager.app.AppBarActivity
23-import moe.shizuku.manager.databinding.StarterActivityBinding
24-import rikka.lifecycle.Resource
25-import rikka.lifecycle.Status
26-import rikka.lifecycle.viewModels
27-import rikka.shizuku.Shizuku
28-import java.net.ConnectException
29-import javax.net.ssl.SSLProtocolException
--
57-        viewModel.output.observe(this) {
58-            val output = it.data!!.trim()
59-            if (output.endsWith("info: shizuku_starter exit with 0")) {
60-                viewModel.appendOutput("")
61-                viewModel.appendOutput("Waiting for service...")
62-
63-                Shizuku.addBinderReceivedListener(object : Shizuku.OnBinderReceivedListener {
64-                    override fun onBinderReceived() {
65:                        Shizuku.removeBinderReceivedListener(this)
66-                        viewModel.appendOutput("Service started, this window will be automatically closed in 3 seconds")
67-
68-                        window?.decorView?.postDelayed({
69-                            if (!isFinishing) finish()
70-                        }, 3000)
71-                    }
72-                })
73-            } else if (it.status == Status.ERROR) {
74-                var message = 0
75-                when (it.error) {
76:                    is AdbKeyException -> {
77-                        message = R.string.adb_error_key_store
78-                    }
79-                    is NotRootedException -> {
80-                        message = R.string.start_with_root_failed
81-                    }
82-                    is ConnectException -> {
83-                        message = R.string.cannot_connect_port
84-                    }
--
174-
175-        GlobalScope.launch(Dispatchers.IO) {
176-            val key = try {
177-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
178-            } catch (e: Throwable) {
179-                e.printStackTrace()
180-                sb.append('\n').append(Log.getStackTraceString(e))
181-
182:                postResult(AdbKeyException(e))
183-                return@launch
184-            }
185-
186-            AdbClient(host, port, key).runCatching {
187-                connect()
188-                shellCommand(Starter.internalCommand) {
189-                    sb.append(String(it))
190-                    postResult()

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
11-import kotlinx.coroutines.Dispatchers
12-import kotlinx.coroutines.GlobalScope
13-import kotlinx.coroutines.launch
14-import moe.shizuku.manager.AppConstants.EXTRA
15-import moe.shizuku.manager.R
16-import dev.dspaula.ext.app.ExtAppComposition
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.adb.AdbClient
19:import moe.shizuku.manager.adb.AdbKey
20:import moe.shizuku.manager.adb.AdbKeyException
21:import moe.shizuku.manager.adb.PreferenceAdbKeyStore
22-import moe.shizuku.manager.app.AppBarActivity
23-import moe.shizuku.manager.databinding.StarterActivityBinding
24-import rikka.lifecycle.Resource
25-import rikka.lifecycle.Status
26-import rikka.lifecycle.viewModels
27-import rikka.shizuku.Shizuku
28-import java.net.ConnectException
29-import javax.net.ssl.SSLProtocolException
--
57-        viewModel.output.observe(this) {
58-            val output = it.data!!.trim()
59-            if (output.endsWith("info: shizuku_starter exit with 0")) {
60-                viewModel.appendOutput("")
61-                viewModel.appendOutput("Waiting for service...")
62-
63-                Shizuku.addBinderReceivedListener(object : Shizuku.OnBinderReceivedListener {
64-                    override fun onBinderReceived() {
65:                        Shizuku.removeBinderReceivedListener(this)
66-                        viewModel.appendOutput("Service started, this window will be automatically closed in 3 seconds")
67-
68-                        window?.decorView?.postDelayed({
69-                            if (!isFinishing) finish()
70-                        }, 3000)
71-                    }
72-                })
73-            } else if (it.status == Status.ERROR) {
74-                var message = 0
75-                when (it.error) {
76:                    is AdbKeyException -> {
77-                        message = R.string.adb_error_key_store
78-                    }
79-                    is NotRootedException -> {
80-                        message = R.string.start_with_root_failed
81-                    }
82-                    is ConnectException -> {
83-                        message = R.string.cannot_connect_port
84-                    }
--
174-
175-        GlobalScope.launch(Dispatchers.IO) {
176-            val key = try {
177-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
178-            } catch (e: Throwable) {
179-                e.printStackTrace()
180-                sb.append('\n').append(Log.getStackTraceString(e))
181-
182:                postResult(AdbKeyException(e))
183-                return@launch
184-            }
185-
186-            AdbClient(host, port, key).runCatching {
187-                connect()
188-                shellCommand(Starter.internalCommand) {
189-                    sb.append(String(it))
190-                    postResult()

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
12-import com.topjohnwu.superuser.Shell
13-import kotlinx.coroutines.CoroutineScope
14-import kotlinx.coroutines.Dispatchers
15-import kotlinx.coroutines.launch
16-import moe.shizuku.manager.AppConstants
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.ShizukuSettings.LaunchMethod
19-import moe.shizuku.manager.adb.AdbClient
20:import moe.shizuku.manager.adb.AdbKey
21-import moe.shizuku.manager.adb.AdbMdns
22:import moe.shizuku.manager.adb.PreferenceAdbKeyStore
23-import moe.shizuku.manager.starter.Starter
24-import moe.shizuku.manager.utils.UserHandleCompat
25-import rikka.shizuku.Shizuku
26-import java.util.concurrent.CountDownLatch
27-import java.util.concurrent.TimeUnit
28-
29-class BootCompleteReceiver : BroadcastReceiver() {
30-

manager/src/main/java/moe/shizuku/manager/shell/Shell.java
18-        } else if (Shizuku.shouldShowRequestPermissionRationale()) {
19-            System.err.println("Permission denied");
20-            System.err.flush();
21-            System.exit(1);
22-        } else {
23-            Shizuku.addRequestPermissionResultListener(new Shizuku.OnRequestPermissionResultListener() {
24-                @Override
25-                public void onRequestPermissionResult(int requestCode, int grantResult) {
26:                    Shizuku.removeRequestPermissionResultListener(this);
27-
28-                    if (grantResult == PackageManager.PERMISSION_GRANTED) {
29-                        onGrantedRunnable.run();
30-                    } else {
31-                        System.err.println("Permission denied");
32-                        System.err.flush();
33-                        System.exit(1);
34-                    }

manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
120-        override fun onServiceResolved(nsdServiceInfo: NsdServiceInfo) {
121-            adbMdns.onServiceResolved(nsdServiceInfo)
122-        }
123-
124-    }
125-
126-    companion object {
127-        const val TLS_CONNECT = "_adb-tls-connect._tcp"
128:        const val TLS_PAIRING = "_adb-tls-pairing._tcp"
129-        const val TAG = "AdbMdns"
130-    }
131-}

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
103-    }
104-
105-    override fun onDestroy() {
106-        networkStartCancellation?.cancel()
107-        networkStartDialog?.dismiss()
108-        networkStartCancellation = null
109-        networkStartDialog = null
110-        super.onDestroy()
111:        Shizuku.removeBinderReceivedListener(binderReceivedListener)
112:        Shizuku.removeBinderDeadListener(binderDeadListener)
113-    }
114-
115-    private fun startNetworkExperimental() {
116-        if (networkStartInProgress) return
117-
118-        networkStartInProgress = true
119-        val signal = CancellationSignal()
120-        networkStartCancellation = signal

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
18-private const val kMinSupportedKeyHeaderVersion = 1.toByte()
19-private const val kMaxSupportedKeyHeaderVersion = 1.toByte()
20-private const val kMaxPeerInfoSize = 8192
21-private const val kMaxPayloadSize = kMaxPeerInfoSize * 2
22-
23-private const val kExportedKeyLabel = "adb-label\u0000"
24-private const val kExportedKeySize = 64
25-
26:private const val kPairingPacketHeaderSize = 6
27-
28-private class PeerInfo(
29-        val type: Byte,
30-        data: ByteArray) {
31-
32-    val data = ByteArray(kMaxPeerInfoSize - 1)
33-
34-    init {
--
63-            val type = buffer.get()
64-            val data = ByteArray(kMaxPeerInfoSize - 1)
65-            buffer.get(data)
66-            return PeerInfo(type, data)
67-        }
68-    }
69-}
70-
71:private class PairingPacketHeader(
72-        val version: Byte,
73-        val type: Byte,
74-        val payload: Int) {
75-
76-    enum class Type(val value: Byte) {
77-        SPAKE2_MSG(0.toByte()),
78-        PEER_INFO(1.toByte())
79-    }
80-
81-    fun writeTo(buffer: ByteBuffer) {
82-        buffer.run {
83-            put(version)
84-            put(type)
85-            putInt(payload)
86-        }
87-
88:        Log.d(TAG, "write PairingPacketHeader ${toStringShort()}")
89-    }
90-
91-    override fun toString(): String {
92:        return "PairingPacketHeader(${toStringShort()})"
93-    }
94-
95-    fun toStringShort(): String {
96-        return "version=${version.toInt()}, type=${type.toInt()}, payload=$payload"
97-    }
98-
99-    companion object {
100-
101:        fun readFrom(buffer: ByteBuffer): PairingPacketHeader? {
102-            val version = buffer.get()
103-            val type = buffer.get()
104-            val payload = buffer.int
105-
106-            if (version < kMinSupportedKeyHeaderVersion || version > kMaxSupportedKeyHeaderVersion) {
107:                Log.e(TAG, "PairingPacketHeader version mismatch (us=$kCurrentKeyHeaderVersion them=${version})")
108-                return null
109-            }
110-            if (type != Type.SPAKE2_MSG.value && type != Type.PEER_INFO.value) {
111:                Log.e(TAG, "Unknown PairingPacket type=${type}")
112-                return null
113-            }
114-            if (payload <= 0 || payload > kMaxPayloadSize) {
115-                Log.e(TAG, "header payload not within a safe payload size (size=${payload})")
116-                return null
117-            }
118-
119:            val header = PairingPacketHeader(version, type, payload)
120:            Log.d(TAG, "read PairingPacketHeader ${header.toStringShort()}")
121-            return header
122-        }
123-    }
124-}
125-
126:private class PairingContext private constructor(private val nativePtr: Long) {
127-
128-    val msg: ByteArray
129-
130-    init {
131-        msg = nativeMsg(nativePtr)
132-    }
133-
134-    fun initCipher(theirMsg: ByteArray) = nativeInitCipher(nativePtr, theirMsg)
--
146-    private external fun nativeEncrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?
147-
148-    private external fun nativeDecrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?
149-
150-    private external fun nativeDestroy(nativePtr: Long)
151-
152-    companion object {
153-
154:        fun create(password: ByteArray): PairingContext? {
155-            val nativePtr = nativeConstructor(true, password)
156:            return if (nativePtr != 0L) PairingContext(nativePtr) else null
157-        }
158-
159-        @JvmStatic
160-        private external fun nativeConstructor(isClient: Boolean, password: ByteArray): Long
161-    }
162-}
163-
164-@RequiresApi(Build.VERSION_CODES.R)
165:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
166-
167-    private enum class State {
168-        Ready,
169-        ExchangingMsgs,
170-        ExchangingPeerInfo,
171-        Stopped
172-    }
173-
174-    private lateinit var socket: Socket
175-    private lateinit var inputStream: DataInputStream
176-    private lateinit var outputStream: DataOutputStream
177-
178-    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
179:    private lateinit var pairingContext: PairingContext
180-    private var state: State = State.Ready
181-
182-    fun start(): Boolean {
183-        setupTlsConnection()
184-
185-        state = State.ExchangingMsgs
186-
187-        if (!doExchangeMsgs()) {
--
213-        outputStream = DataOutputStream(sslSocket.outputStream)
214-
215-        val pairCodeBytes = pairCode.toByteArray()
216-        val keyMaterial = Conscrypt.exportKeyingMaterial(sslSocket, kExportedKeyLabel, null, kExportedKeySize)
217-        val passwordBytes = ByteArray(pairCode.length + keyMaterial.size)
218-        pairCodeBytes.copyInto(passwordBytes)
219-        keyMaterial.copyInto(passwordBytes, pairCodeBytes.size)
220-
221:        val pairingContext = PairingContext.create(passwordBytes)
222:        checkNotNull(pairingContext) { "Unable to create PairingContext." }
223:        this.pairingContext = pairingContext
224-    }
225-
226:    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
227:        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
228-    }
229-
230:    private fun readHeader(): PairingPacketHeader? {
231:        val bytes = ByteArray(kPairingPacketHeaderSize)
232-        inputStream.readFully(bytes)
233-        val buffer = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN)
234:        return PairingPacketHeader.readFrom(buffer)
235-    }
236-
237:    private fun writeHeader(header: PairingPacketHeader, payload: ByteArray) {
238:        val buffer = ByteBuffer.allocate(kPairingPacketHeaderSize).order(ByteOrder.BIG_ENDIAN)
239-        header.writeTo(buffer)
240-
241-        outputStream.write(buffer.array())
242-        outputStream.write(payload)
243-        Log.d(TAG, "write payload, size=${payload.size}")
244-    }
245-
246-    private fun doExchangeMsgs(): Boolean {
247:        val msg = pairingContext.msg
248-        val size = msg.size
249-
250:        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
251-        writeHeader(ourHeader, msg)
252-
253-        val theirHeader = readHeader() ?: return false
254:        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false
255-
256-        val theirMessage = ByteArray(theirHeader.payload)
257-        inputStream.readFully(theirMessage)
258-
259:        if (!pairingContext.initCipher(theirMessage)) return false
260-        return true
261-    }
262-
263-    private fun doExchangePeerInfo(): Boolean {
264-        val buf = ByteBuffer.allocate(kMaxPeerInfoSize).order(ByteOrder.BIG_ENDIAN)
265-        peerInfo.writeTo(buf)
266-
267:        val outbuf = pairingContext.encrypt(buf.array()) ?: return false
268-
269:        val ourHeader = createHeader(PairingPacketHeader.Type.PEER_INFO, outbuf.size)
270-        writeHeader(ourHeader, outbuf)
271-
272-        val theirHeader = readHeader() ?: return false
273:        if (theirHeader.type != PairingPacketHeader.Type.PEER_INFO.value) return false
274-
275-        val theirMessage = ByteArray(theirHeader.payload)
276-        inputStream.readFully(theirMessage)
277-
278:        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
279-        if (decrypted.size != kMaxPeerInfoSize) {
280-            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
281-            return false
282-        }
283-        val theirPeerInfo = PeerInfo.readFrom(ByteBuffer.wrap(decrypted))
284-        Log.d(TAG, theirPeerInfo.toString())
285-        return true
286-    }
--
295-        } catch (e: Throwable) {
296-        }
297-        try {
298-            socket.close()
299-        } catch (e: Exception) {
300-        }
301-
302-        if (state != State.Ready) {
303:            pairingContext.destroy()
304-        }
305-    }
306-
307-    companion object {
308-
309-        init {
310-            System.loadLibrary("adb")
311-        }

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
21-import java.io.DataOutputStream
22-import java.net.Socket
23-import java.nio.ByteBuffer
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
35-    private var useTls = false
36-
37-    private lateinit var tlsSocket: SSLSocket

manager/src/main/java/moe/shizuku/manager/shell/ShellTutorialActivity.kt
38-                null,
39-                null,
40-                null
41-            )?.use {
42-                while (it.moveToNext()) {
43-                    val id = it.getString(0)
44-                    val name = it.getString(1)
45-                    if (name == SH_NAME || name == DEX_NAME) {
46:                        DocumentsContract.deleteDocument(cr, DocumentsContract.buildDocumentUriUsingTree(tree, id))
47-                    }
48-                }
49-            }
50-
51-            fun writeToDocument(name: String) {
52-                DocumentsContract.createDocument(contentResolver, doc, "application/octet-stream", name)?.runCatching {
53-                    cr.openOutputStream(this)?.let { assets.open(name).copyTo(it) }
54-                }

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
8-import android.view.LayoutInflater
9-import android.view.View
10-import android.view.ViewGroup
11-import androidx.annotation.RequiresApi
12-import androidx.core.view.isVisible
13-import androidx.fragment.app.FragmentActivity
14-import moe.shizuku.manager.Helps
15-import moe.shizuku.manager.R
16:import moe.shizuku.manager.adb.AdbPairingTutorialActivity
17-import moe.shizuku.manager.databinding.HomeItemContainerBinding
18-import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
19-import moe.shizuku.manager.ktx.toHtml
20-import moe.shizuku.manager.starter.StarterActivity
21-import moe.shizuku.manager.utils.CustomTabsHelper
22-import moe.shizuku.manager.utils.EnvironmentUtils
23-import rikka.core.content.asActivity
24-import rikka.html.text.HtmlCompat
--
83-            WadbNotEnabledDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
84-        }
85-    }
86-
87-    @RequiresApi(Build.VERSION_CODES.R)
88-    private fun onPairClicked(context: Context) {
89-        if ((context.display?.displayId ?: -1) > 0) {
90-            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
91:            // pairing dialog can be displayed simultaneously with Shizuku.
92-            // Input from notification is harder to use under this situation.
93-            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
94-        } else {
95:            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
96-        }
97-    }
98-}

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
10-import android.provider.Settings
11-import android.util.Log
12-import android.widget.Toast
13-import androidx.annotation.RequiresApi
14-import androidx.core.view.isGone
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
28-    override fun onCreate(savedInstanceState: Bundle?) {
29-        super.onCreate(savedInstanceState)
30-        val context = this
31-
32:        binding = AdbPairingTutorialActivityBinding.inflate(layoutInflater)
33-        setContentView(binding.root)
34-        supportActionBar?.setDisplayHomeAsUpEnabled(true)
35-
36-        notificationEnabled = isNotificationEnabled()
37-
38-        if (notificationEnabled) {
39:            startPairingService()
40-        }
41-
42-        binding.apply {
43-            syncNotificationEnabled()
44-
45-            if (DeviceCompatibility.isMiui()) {
46-                miui.isVisible = true
47-            }
--
77-            notificationDisabled.isGone = notificationEnabled
78-        }
79-    }
80-
81-    private fun isNotificationEnabled(): Boolean {
82-        val context = this
83-
84-        val nm = context.getSystemService(NotificationManager::class.java)
85:        val channel = nm.getNotificationChannel(AdbPairingService.notificationChannel)
86-        return nm.areNotificationsEnabled() &&
87-                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
88-    }
89-
90-    override fun onResume() {
91-        super.onResume()
92-
93-        val newNotificationEnabled = isNotificationEnabled()
94-        if (newNotificationEnabled != notificationEnabled) {
95-            notificationEnabled = newNotificationEnabled
96-            syncNotificationEnabled()
97-
98-            if (newNotificationEnabled) {
99:                startPairingService()
100-            }
101-        }
102-    }
103-
104:    private fun startPairingService() {
105:        val intent = AdbPairingService.startIntent(this)
106-        try {
107-            startForegroundService(intent)
108-        } catch (e: Throwable) {
109-            Log.e(AppConstants.TAG, "startForegroundService", e)
110-
111-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
112-                && e is ForegroundServiceStartNotAllowedException
113-            ) {

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
8-import android.view.LayoutInflater
9-import android.view.View
10-import android.view.ViewGroup
11-import androidx.annotation.RequiresApi
12-import androidx.core.view.isVisible
13-import androidx.fragment.app.FragmentActivity
14-import moe.shizuku.manager.Helps
15-import moe.shizuku.manager.R
16:import moe.shizuku.manager.adb.AdbPairingTutorialActivity
17-import moe.shizuku.manager.databinding.HomeItemContainerBinding
18-import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
19-import moe.shizuku.manager.ktx.toHtml
20-import moe.shizuku.manager.starter.StarterActivity
21-import moe.shizuku.manager.utils.CustomTabsHelper
22-import moe.shizuku.manager.utils.EnvironmentUtils
23-import rikka.core.content.asActivity
24-import rikka.html.text.HtmlCompat
--
83-            WadbNotEnabledDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
84-        }
85-    }
86-
87-    @RequiresApi(Build.VERSION_CODES.R)
88-    private fun onPairClicked(context: Context) {
89-        if ((context.display?.displayId ?: -1) > 0) {
90-            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
91:            // pairing dialog can be displayed simultaneously with Shizuku.
92-            // Input from notification is harder to use under this situation.
93-            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
94-        } else {
95:            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
96-        }
97-    }
98-}

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
21-import java.io.DataOutputStream
22-import java.net.Socket
23-import java.nio.ByteBuffer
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
35-    private var useTls = false
36-
37-    private lateinit var tlsSocket: SSLSocket

manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
2-
3-import moe.shizuku.manager.ShizukuSettings
4-
5-/**
6- * Canonical Manager ADB identity.
7- * Uses the existing Manager preferences and Android Keystore alias.
8- */
9-object ManagerAdbIdentity {
10:    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
11:        AdbKey(
12:            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
13-            "shizuku"
14-        )
15-    }
16-}

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
103-    }
104-
105-    override fun onDestroy() {
106-        networkStartCancellation?.cancel()
107-        networkStartDialog?.dismiss()
108-        networkStartCancellation = null
109-        networkStartDialog = null
110-        super.onDestroy()
111:        Shizuku.removeBinderReceivedListener(binderReceivedListener)
112:        Shizuku.removeBinderDeadListener(binderDeadListener)
113-    }
114-
115-    private fun startNetworkExperimental() {
116-        if (networkStartInProgress) return
117-
118-        networkStartInProgress = true
119-        val signal = CancellationSignal()
120-        networkStartCancellation = signal

manager/src/main/java/moe/shizuku/manager/utils/EmptySharedPreferencesImpl.java
95-        }
96-
97-        @Override
98-        public Editor putBoolean(String key, boolean value) {
99-            return this;
100-        }
101-
102-        @Override
103:        public Editor remove(String key) {
104-            return this;
105-        }
106-
107-        @Override
108-        public Editor clear() {
109-            return this;
110-        }
111-

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
13-import kotlinx.coroutines.GlobalScope
14-import kotlinx.coroutines.launch
15-import moe.shizuku.manager.R
16-import moe.shizuku.manager.ShizukuSettings
17-import rikka.core.ktx.unsafeLazy
18-import java.net.ConnectException
19-
20-@TargetApi(Build.VERSION_CODES.R)
21:class AdbPairingService : Service() {
22-
23-    companion object {
24-
25:        const val notificationChannel = "adb_pairing"
26-
27:        private const val tag = "AdbPairingService"
28-
29-        private const val notificationId = 1
30-        private const val replyRequestId = 1
31-        private const val stopRequestId = 2
32-        private const val retryRequestId = 3
33-        private const val startAction = "start"
34-        private const val stopAction = "stop"
35-        private const val replyAction = "reply"
36-        private const val remoteInputResultKey = "paring_code"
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
52-    private var adbMdns: AdbMdns? = null
53-
54-    private val observer = Observer<Int> { port ->
55:        Log.i(tag, "Pairing service port: $port")
56-        if (port <= 0) return@Observer
57-
58-        // Since the service could be killed before user finishing input,
59-        // we need to put the port into Intent
60-        val notification = createInputNotification(port)
61-
62-        getSystemService(NotificationManager::class.java).notify(notificationId, notification)
63-    }
--
65-    private var started = false
66-
67-    override fun onCreate() {
68-        super.onCreate()
69-
70-        getSystemService(NotificationManager::class.java).createNotificationChannel(
71-            NotificationChannel(
72-                notificationChannel,
73:                getString(R.string.notification_channel_adb_pairing),
74-                NotificationManager.IMPORTANCE_HIGH
75-            ).apply {
76-                setSound(null, null)
77-                setShowBadge(false)
78-                setAllowBubbles(false)
79-            })
80-    }
81-
--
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
156-            }.onFailure {
157-                handleResult(false, it)
158-            }.onSuccess {
159-                handleResult(it, null)
160-            }
161-        }
162-
--
167-        stopForeground(STOP_FOREGROUND_REMOVE)
168-
169-        val title: String
170-        val text: String?
171-
172-        if (success) {
173-            Log.i(tag, "Pair succeed")
174-
175:            title = getString(R.string.notification_adb_pairing_succeed_title)
176:            text = getString(R.string.notification_adb_pairing_succeed_text)
177-
178-            stopSearch()
179-        } else {
180:            title = getString(R.string.notification_adb_pairing_failed_title)
181-
182-            text = when (exception) {
183-                is ConnectException -> {
184-                    getString(R.string.cannot_connect_port)
185-                }
186:                is AdbInvalidPairingCodeException -> {
187-                    getString(R.string.paring_code_is_wrong)
188-                }
189:                is AdbKeyException -> {
190-                    getString(R.string.adb_error_key_store)
191-                }
192-                else -> {
193-                    exception?.let { Log.getStackTraceString(it) }
194-                }
195-            }
196-
197-            if (exception != null) {
--
226-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
227-                PendingIntent.FLAG_IMMUTABLE
228-            else
229-                0
230-        )
231-
232-        Notification.Action.Builder(
233-            null,
234:            getString(R.string.notification_adb_pairing_stop_searching),
235-            pendingIntent
236-        )
237-            .build()
238-    }
239-
240-    private val retryNotificationAction by unsafeLazy {
241-        val pendingIntent = PendingIntent.getService(
242-            this,
--
245-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
246-                PendingIntent.FLAG_IMMUTABLE
247-            else
248-                0
249-        )
250-
251-        Notification.Action.Builder(
252-            null,
253:            getString(R.string.notification_adb_pairing_retry),
254-            pendingIntent
255-        )
256-            .build()
257-    }
258-
259-    private val replyNotificationAction by unsafeLazy {
260-        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
261:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
262-            build()
263-        }
264-
265-        val pendingIntent = PendingIntent.getForegroundService(
266-            this,
267-            replyRequestId,
268-            replyIntent(this, -1),
269-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
270-                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
271-            else
272-                PendingIntent.FLAG_UPDATE_CURRENT
273-        )
274-
275-        Notification.Action.Builder(
276-            null,
277:            getString(R.string.notification_adb_pairing_input_paring_code),
278-            pendingIntent
279-        )
280-            .addRemoteInput(remoteInput)
281-            .build()
282-    }
283-
284-    private fun replyNotificationAction(port: Int): Notification.Action {
285-        // Ensure pending intent is created
--
297-
298-        return action
299-    }
300-
301-    private val searchingNotification by unsafeLazy {
302-        Notification.Builder(this, notificationChannel)
303-            .setColor(getColor(R.color.notification))
304-            .setSmallIcon(R.drawable.ic_system_icon)
305:            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
306-            .addAction(stopNotificationAction)
307-            .build()
308-    }
309-
310-    private fun createInputNotification(port: Int): Notification {
311-        return Notification.Builder(this, notificationChannel)
312-            .setColor(getColor(R.color.notification))
313:            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
314-            .setSmallIcon(R.drawable.ic_system_icon)
315-            .addAction(replyNotificationAction(port))
316-            .build()
317-    }
318-
319-    private val workingNotification by unsafeLazy {
320-        Notification.Builder(this, notificationChannel)
321-            .setColor(getColor(R.color.notification))
322:            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))
323-            .setSmallIcon(R.drawable.ic_system_icon)
324-            .build()
325-    }
326-
327-    override fun onBind(intent: Intent?): IBinder? {
328-        return null
329-    }
330-}

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
37-
38-    private val viewModel by viewModels { ViewModel(requireContext()) }
39-
40-    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
41-        val context = requireContext()
42-        binding = AdbPairDialogBinding.inflate(LayoutInflater.from(context))
43-
44-        val builder = MaterialAlertDialogBuilder(context).apply {
45:            setTitle(R.string.dialog_adb_pairing_title)
46-            setView(binding.root)
47-            setNegativeButton(android.R.string.cancel, null)
48-            setPositiveButton(android.R.string.ok, null)
49-            setNeutralButton(R.string.development_settings, null)
50-        }
51-        val dialog = builder.create()
52-        dialog.setCanceledOnTouchOutside(false)
53-        dialog.setOnShowListener { onDialogShow(dialog) }
54-        return dialog
55-    }
56-
57-    private fun onDialogShow(dialog: AlertDialog) {
58:        binding.pairingCode.editText!!.doAfterTextChanged {
59:            binding.pairingCode.error = null
60-        }
61-
62:        binding.pairingCode.error = null
63-
64-        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
65-
66-        dialog.getButton(AlertDialog.BUTTON_NEUTRAL).setOnClickListener {
67-            val intent = Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS)
68-            intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
69-            intent.putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
70-            try {
--
81-                -1
82-            }
83-            if (port > 65535 || port < 1) {
84-                binding.port.isVisible = true
85-                binding.port.error = context.getString(R.string.dialog_adb_invalid_port)
86-                return@setOnClickListener
87-            }
88-
89:            val password = binding.pairingCode.editText!!.text.toString()
90-
91-            viewModel.run(port, password)
92-        }
93-
94-        viewModel.port.observe(this) {
95-            if (it == -1) {
96:                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
97-                binding.text1.isVisible = true
98:                binding.pairingCode.isVisible = false
99-                binding.port.editText!!.setText(it.toString())
100-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
101-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
102-            } else {
103:                dialog.setTitle(R.string.dialog_adb_pairing_title)
104-                binding.text1.isVisible = false
105:                binding.pairingCode.isVisible = true
106-                binding.port.editText!!.setText(it.toString())
107-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
108-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
109-            }
110-        }
111-    }
112-
113-    override fun onActivityCreated(savedInstanceState: Bundle?) {
--
116-        val context = requireContext()
117-        val inMultiScreenOrDisplay = (requireActivity().isInMultiWindowMode
118-                || (requireActivity().window?.decorView?.display?.displayId ?: -1) > 0)
119-
120-        binding.text1.isVisible = inMultiScreenOrDisplay
121-        binding.text2.isVisible = !inMultiScreenOrDisplay
122-
123-        if (inMultiScreenOrDisplay) {
124:            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
125-        } else {
126:            dialog?.setTitle(R.string.dialog_adb_pairing_title)
127-        }
128-
129-        viewModel.result.observe(this) {
130-            if (it == null) {
131-                dismissAllowingStateLoss()
132-            } else {
133-                when (it) {
134-                    is ConnectException -> {
135-                        binding.port.error = context.getString(R.string.cannot_connect_port)
136-                    }
137:                    is AdbInvalidPairingCodeException -> {
138:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
139-                    }
140:                    is AdbKeyException -> {
141-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
142-                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
143-                    }
144-                }
145-            }
146-        }
147-    }
148-
--
176-    fun run(port: Int, password: String) {
177-        GlobalScope.launch(Dispatchers.IO) {
178-            val host = "127.0.0.1"
179-
180-            val key = try {
181-                moe.shizuku.manager.adb.ManagerAdbIdentity.key
182-            } catch (e: Throwable) {
183-                e.printStackTrace()
184:                _result.postValue(AdbKeyException(e))
185-                return@launch
186-            }
187-
188:            AdbPairingClient(host, port, password, key).runCatching {
189-                start()
190-            }.onFailure {
191-                _result.postValue(it)
192-                it.printStackTrace()
193-            }.onSuccess {
194-                if (it) {
195-                    _result.postValue(null)
196-                }

manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
120-        override fun onServiceResolved(nsdServiceInfo: NsdServiceInfo) {
121-            adbMdns.onServiceResolved(nsdServiceInfo)
122-        }
123-
124-    }
125-
126-    companion object {
127-        const val TLS_CONNECT = "_adb-tls-connect._tcp"
128:        const val TLS_PAIRING = "_adb-tls-pairing._tcp"
129-        const val TAG = "AdbMdns"
130-    }
131-}

manager/src/main/java/moe/shizuku/manager/utils/AppIconCache.kt
59-    }
60-
61-    private fun put(packageName: String, userId: Int, size: Int, bitmap: Bitmap) {
62-        if (get(packageName, userId, size) == null) {
63-            lruCache.put(Triple(packageName, userId, size), bitmap)
64-        }
65-    }
66-
67:    private fun remove(packageName: String, userId: Int, size: Int) {
68:        lruCache.remove(Triple(packageName, userId, size))
69-    }
70-
71-    @SuppressLint("NewApi")
72-    fun getOrLoadBitmap(context: Context, info: ApplicationInfo, userId: Int, size: Int): Bitmap? {
73-        val cachedBitmap = get(info.packageName, userId, size)
74-        if (cachedBitmap != null) {
75-            return cachedBitmap
76-        }

manager/src/main/java/moe/shizuku/manager/ShizukuManagerProvider.kt
45-                                USER_SERVICE_ARG_TOKEN to token
46-                            ))
47-                            reply!!.putParcelable(EXTRA_BINDER, BinderContainer(Shizuku.getBinder()))
48-                        } catch (e: Throwable) {
49-                            LOGGER.e(e, "attachUserService $token")
50-                            reply = null
51-                        }
52-
53:                        Shizuku.removeBinderReceivedListener(this)
54-
55-                        countDownLatch.countDown()
56-                    }
57-                }
58-
59-                Shizuku.addBinderReceivedListenerSticky(listener, workerHandler)
60-
61-                return try {

manager/src/main/java/moe/shizuku/manager/utils/EmptySharedPreferencesImpl.java
95-        }
96-
97-        @Override
98-        public Editor putBoolean(String key, boolean value) {
99-            return this;
100-        }
101-
102-        @Override
103:        public Editor remove(String key) {
104-            return this;
105-        }
106-
107-        @Override
108-        public Editor clear() {
109-            return this;
110-        }
111-

manager/src/main/java/moe/shizuku/manager/authorization/RequestPermissionActivity.kt
64-    }
65-
66-    private fun waitForBinder(): Boolean {
67-        val countDownLatch = CountDownLatch(1)
68-
69-        val listener = object : Shizuku.OnBinderReceivedListener {
70-            override fun onBinderReceived() {
71-                countDownLatch.countDown()
72:                Shizuku.removeBinderReceivedListener(this)
73-            }
74-        }
75-
76-        Shizuku.addBinderReceivedListenerSticky(listener, workerHandler)
77-
78-        return try {
79-            countDownLatch.await(5, TimeUnit.SECONDS)
80-            true

manager/src/main/java/moe/shizuku/manager/utils/AppIconCache.kt
59-    }
60-
61-    private fun put(packageName: String, userId: Int, size: Int, bitmap: Bitmap) {
62-        if (get(packageName, userId, size) == null) {
63-            lruCache.put(Triple(packageName, userId, size), bitmap)
64-        }
65-    }
66-
67:    private fun remove(packageName: String, userId: Int, size: Int) {
68:        lruCache.remove(Triple(packageName, userId, size))
69-    }
70-
71-    @SuppressLint("NewApi")
72-    fun getOrLoadBitmap(context: Context, info: ApplicationInfo, userId: Int, size: Int): Bitmap? {
73-        val cachedBitmap = get(info.packageName, userId, size)
74-        if (cachedBitmap != null) {
75-            return cachedBitmap
76-        }

manager/src/main/java/moe/shizuku/manager/shell/Shell.java
18-        } else if (Shizuku.shouldShowRequestPermissionRationale()) {
19-            System.err.println("Permission denied");
20-            System.err.flush();
21-            System.exit(1);
22-        } else {
23-            Shizuku.addRequestPermissionResultListener(new Shizuku.OnRequestPermissionResultListener() {
24-                @Override
25-                public void onRequestPermissionResult(int requestCode, int grantResult) {
26:                    Shizuku.removeRequestPermissionResultListener(this);
27-
28-                    if (grantResult == PackageManager.PERMISSION_GRANTED) {
29-                        onGrantedRunnable.run();
30-                    } else {
31-                        System.err.println("Permission denied");
32-                        System.err.flush();
33-                        System.exit(1);
34-                    }

manager/src/main/java/moe/shizuku/manager/management/ApplicationManagementActivity.kt
72-        })
73-
74-        Shizuku.addBinderDeadListener(binderDeadListener)
75-    }
76-
77-    override fun onDestroy() {
78-        super.onDestroy()
79-
80:        Shizuku.removeBinderDeadListener(binderDeadListener)
81-    }
82-
83-    override fun onResume() {
84-        super.onResume()
85-        adapter.notifyDataSetChanged()
86-    }
87-}

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
18-private const val kMinSupportedKeyHeaderVersion = 1.toByte()
19-private const val kMaxSupportedKeyHeaderVersion = 1.toByte()
20-private const val kMaxPeerInfoSize = 8192
21-private const val kMaxPayloadSize = kMaxPeerInfoSize * 2
22-
23-private const val kExportedKeyLabel = "adb-label\u0000"
24-private const val kExportedKeySize = 64
25-
26:private const val kPairingPacketHeaderSize = 6
27-
28-private class PeerInfo(
29-        val type: Byte,
30-        data: ByteArray) {
31-
32-    val data = ByteArray(kMaxPeerInfoSize - 1)
33-
34-    init {
--
63-            val type = buffer.get()
64-            val data = ByteArray(kMaxPeerInfoSize - 1)
65-            buffer.get(data)
66-            return PeerInfo(type, data)
67-        }
68-    }
69-}
70-
71:private class PairingPacketHeader(
72-        val version: Byte,
73-        val type: Byte,
74-        val payload: Int) {
75-
76-    enum class Type(val value: Byte) {
77-        SPAKE2_MSG(0.toByte()),
78-        PEER_INFO(1.toByte())
79-    }
80-
81-    fun writeTo(buffer: ByteBuffer) {
82-        buffer.run {
83-            put(version)
84-            put(type)
85-            putInt(payload)
86-        }
87-
88:        Log.d(TAG, "write PairingPacketHeader ${toStringShort()}")
89-    }
90-
91-    override fun toString(): String {
92:        return "PairingPacketHeader(${toStringShort()})"
93-    }
94-
95-    fun toStringShort(): String {
96-        return "version=${version.toInt()}, type=${type.toInt()}, payload=$payload"
97-    }
98-
99-    companion object {
100-
101:        fun readFrom(buffer: ByteBuffer): PairingPacketHeader? {
102-            val version = buffer.get()
103-            val type = buffer.get()
104-            val payload = buffer.int
105-
106-            if (version < kMinSupportedKeyHeaderVersion || version > kMaxSupportedKeyHeaderVersion) {
107:                Log.e(TAG, "PairingPacketHeader version mismatch (us=$kCurrentKeyHeaderVersion them=${version})")
108-                return null
109-            }
110-            if (type != Type.SPAKE2_MSG.value && type != Type.PEER_INFO.value) {
111:                Log.e(TAG, "Unknown PairingPacket type=${type}")
112-                return null
113-            }
114-            if (payload <= 0 || payload > kMaxPayloadSize) {
115-                Log.e(TAG, "header payload not within a safe payload size (size=${payload})")
116-                return null
117-            }
118-
119:            val header = PairingPacketHeader(version, type, payload)
120:            Log.d(TAG, "read PairingPacketHeader ${header.toStringShort()}")
121-            return header
122-        }
123-    }
124-}
125-
126:private class PairingContext private constructor(private val nativePtr: Long) {
127-
128-    val msg: ByteArray
129-
130-    init {
131-        msg = nativeMsg(nativePtr)
132-    }
133-
134-    fun initCipher(theirMsg: ByteArray) = nativeInitCipher(nativePtr, theirMsg)
--
146-    private external fun nativeEncrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?
147-
148-    private external fun nativeDecrypt(nativePtr: Long, inbuf: ByteArray): ByteArray?
149-
150-    private external fun nativeDestroy(nativePtr: Long)
151-
152-    companion object {
153-
154:        fun create(password: ByteArray): PairingContext? {
155-            val nativePtr = nativeConstructor(true, password)
156:            return if (nativePtr != 0L) PairingContext(nativePtr) else null
157-        }
158-
159-        @JvmStatic
160-        private external fun nativeConstructor(isClient: Boolean, password: ByteArray): Long
161-    }
162-}
163-
164-@RequiresApi(Build.VERSION_CODES.R)
165:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
166-
167-    private enum class State {
168-        Ready,
169-        ExchangingMsgs,
170-        ExchangingPeerInfo,
171-        Stopped
172-    }
173-
174-    private lateinit var socket: Socket
175-    private lateinit var inputStream: DataInputStream
176-    private lateinit var outputStream: DataOutputStream
177-
178-    private val peerInfo: PeerInfo = PeerInfo(PeerInfo.Type.ADB_RSA_PUB_KEY.value, key.adbPublicKey)
179:    private lateinit var pairingContext: PairingContext
180-    private var state: State = State.Ready
181-
182-    fun start(): Boolean {
183-        setupTlsConnection()
184-
185-        state = State.ExchangingMsgs
186-
187-        if (!doExchangeMsgs()) {
--
213-        outputStream = DataOutputStream(sslSocket.outputStream)
214-
215-        val pairCodeBytes = pairCode.toByteArray()
216-        val keyMaterial = Conscrypt.exportKeyingMaterial(sslSocket, kExportedKeyLabel, null, kExportedKeySize)
217-        val passwordBytes = ByteArray(pairCode.length + keyMaterial.size)
218-        pairCodeBytes.copyInto(passwordBytes)
219-        keyMaterial.copyInto(passwordBytes, pairCodeBytes.size)
220-
221:        val pairingContext = PairingContext.create(passwordBytes)
222:        checkNotNull(pairingContext) { "Unable to create PairingContext." }
223:        this.pairingContext = pairingContext
224-    }
225-
226:    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
227:        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
228-    }
229-
230:    private fun readHeader(): PairingPacketHeader? {
231:        val bytes = ByteArray(kPairingPacketHeaderSize)
232-        inputStream.readFully(bytes)
233-        val buffer = ByteBuffer.wrap(bytes).order(ByteOrder.BIG_ENDIAN)
234:        return PairingPacketHeader.readFrom(buffer)
235-    }
236-
237:    private fun writeHeader(header: PairingPacketHeader, payload: ByteArray) {
238:        val buffer = ByteBuffer.allocate(kPairingPacketHeaderSize).order(ByteOrder.BIG_ENDIAN)
239-        header.writeTo(buffer)
240-
241-        outputStream.write(buffer.array())
242-        outputStream.write(payload)
243-        Log.d(TAG, "write payload, size=${payload.size}")
244-    }
245-
246-    private fun doExchangeMsgs(): Boolean {
247:        val msg = pairingContext.msg
248-        val size = msg.size
249-
250:        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
251-        writeHeader(ourHeader, msg)
252-
253-        val theirHeader = readHeader() ?: return false
254:        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false
255-
256-        val theirMessage = ByteArray(theirHeader.payload)
257-        inputStream.readFully(theirMessage)
258-
259:        if (!pairingContext.initCipher(theirMessage)) return false
260-        return true
261-    }
262-
263-    private fun doExchangePeerInfo(): Boolean {
264-        val buf = ByteBuffer.allocate(kMaxPeerInfoSize).order(ByteOrder.BIG_ENDIAN)
265-        peerInfo.writeTo(buf)
266-
267:        val outbuf = pairingContext.encrypt(buf.array()) ?: return false
268-
269:        val ourHeader = createHeader(PairingPacketHeader.Type.PEER_INFO, outbuf.size)
270-        writeHeader(ourHeader, outbuf)
271-
272-        val theirHeader = readHeader() ?: return false
273:        if (theirHeader.type != PairingPacketHeader.Type.PEER_INFO.value) return false
274-
275-        val theirMessage = ByteArray(theirHeader.payload)
276-        inputStream.readFully(theirMessage)
277-
278:        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
279-        if (decrypted.size != kMaxPeerInfoSize) {
280-            Log.e(TAG, "Got size=${decrypted.size} PeerInfo.size=$kMaxPeerInfoSize")
281-            return false
282-        }
283-        val theirPeerInfo = PeerInfo.readFrom(ByteBuffer.wrap(decrypted))
284-        Log.d(TAG, theirPeerInfo.toString())
285-        return true
286-    }
--
295-        } catch (e: Throwable) {
296-        }
297-        try {
298-            socket.close()
299-        } catch (e: Exception) {
300-        }
301-
302-        if (state != State.Ready) {
303:            pairingContext.destroy()
304-        }
305-    }
306-
307-    companion object {
308-
309-        init {
310-            System.loadLibrary("adb")
311-        }

manager/src/main/java/moe/shizuku/manager/authorization/RequestPermissionActivity.kt
64-    }
65-
66-    private fun waitForBinder(): Boolean {
67-        val countDownLatch = CountDownLatch(1)
68-
69-        val listener = object : Shizuku.OnBinderReceivedListener {
70-            override fun onBinderReceived() {
71-                countDownLatch.countDown()
72:                Shizuku.removeBinderReceivedListener(this)
73-            }
74-        }
75-
76-        Shizuku.addBinderReceivedListenerSticky(listener, workerHandler)
77-
78-        return try {
79-            countDownLatch.await(5, TimeUnit.SECONDS)
80-            true

manager/src/main/java/moe/shizuku/manager/shell/ShellTutorialActivity.kt
38-                null,
39-                null,
40-                null
41-            )?.use {
42-                while (it.moveToNext()) {
43-                    val id = it.getString(0)
44-                    val name = it.getString(1)
45-                    if (name == SH_NAME || name == DEX_NAME) {
46:                        DocumentsContract.deleteDocument(cr, DocumentsContract.buildDocumentUriUsingTree(tree, id))
47-                    }
48-                }
49-            }
50-
51-            fun writeToDocument(name: String) {
52-                DocumentsContract.createDocument(contentResolver, doc, "application/octet-stream", name)?.runCatching {
53-                    cr.openOutputStream(this)?.let { assets.open(name).copyTo(it) }
54-                }

manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
2-
3-import moe.shizuku.manager.ShizukuSettings
4-
5-/**
6- * Canonical Manager ADB identity.
7- * Uses the existing Manager preferences and Android Keystore alias.
8- */
9-object ManagerAdbIdentity {
10:    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
11:        AdbKey(
12:            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
13-            "shizuku"
14-        )
15-    }
16-}

manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
12-import com.topjohnwu.superuser.Shell
13-import kotlinx.coroutines.CoroutineScope
14-import kotlinx.coroutines.Dispatchers
15-import kotlinx.coroutines.launch
16-import moe.shizuku.manager.AppConstants
17-import moe.shizuku.manager.ShizukuSettings
18-import moe.shizuku.manager.ShizukuSettings.LaunchMethod
19-import moe.shizuku.manager.adb.AdbClient
20:import moe.shizuku.manager.adb.AdbKey
21-import moe.shizuku.manager.adb.AdbMdns
22:import moe.shizuku.manager.adb.PreferenceAdbKeyStore
23-import moe.shizuku.manager.starter.Starter
24-import moe.shizuku.manager.utils.UserHandleCompat
25-import rikka.shizuku.Shizuku
26-import java.util.concurrent.CountDownLatch
27-import java.util.concurrent.TimeUnit
28-
29-class BootCompleteReceiver : BroadcastReceiver() {
30-

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
13-import kotlinx.coroutines.GlobalScope
14-import kotlinx.coroutines.launch
15-import moe.shizuku.manager.R
16-import moe.shizuku.manager.ShizukuSettings
17-import rikka.core.ktx.unsafeLazy
18-import java.net.ConnectException
19-
20-@TargetApi(Build.VERSION_CODES.R)
21:class AdbPairingService : Service() {
22-
23-    companion object {
24-
25:        const val notificationChannel = "adb_pairing"
26-
27:        private const val tag = "AdbPairingService"
28-
29-        private const val notificationId = 1
30-        private const val replyRequestId = 1
31-        private const val stopRequestId = 2
32-        private const val retryRequestId = 3
33-        private const val startAction = "start"
34-        private const val stopAction = "stop"
35-        private const val replyAction = "reply"
36-        private const val remoteInputResultKey = "paring_code"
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
52-    private var adbMdns: AdbMdns? = null
53-
54-    private val observer = Observer<Int> { port ->
55:        Log.i(tag, "Pairing service port: $port")
56-        if (port <= 0) return@Observer
57-
58-        // Since the service could be killed before user finishing input,
59-        // we need to put the port into Intent
60-        val notification = createInputNotification(port)
61-
62-        getSystemService(NotificationManager::class.java).notify(notificationId, notification)
63-    }
--
65-    private var started = false
66-
67-    override fun onCreate() {
68-        super.onCreate()
69-
70-        getSystemService(NotificationManager::class.java).createNotificationChannel(
71-            NotificationChannel(
72-                notificationChannel,
73:                getString(R.string.notification_channel_adb_pairing),
74-                NotificationManager.IMPORTANCE_HIGH
75-            ).apply {
76-                setSound(null, null)
77-                setShowBadge(false)
78-                setAllowBubbles(false)
79-            })
80-    }
81-
--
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
156-            }.onFailure {
157-                handleResult(false, it)
158-            }.onSuccess {
159-                handleResult(it, null)
160-            }
161-        }
162-
--
167-        stopForeground(STOP_FOREGROUND_REMOVE)
168-
169-        val title: String
170-        val text: String?
171-
172-        if (success) {
173-            Log.i(tag, "Pair succeed")
174-
175:            title = getString(R.string.notification_adb_pairing_succeed_title)
176:            text = getString(R.string.notification_adb_pairing_succeed_text)
177-
178-            stopSearch()
179-        } else {
180:            title = getString(R.string.notification_adb_pairing_failed_title)
181-
182-            text = when (exception) {
183-                is ConnectException -> {
184-                    getString(R.string.cannot_connect_port)
185-                }
186:                is AdbInvalidPairingCodeException -> {
187-                    getString(R.string.paring_code_is_wrong)
188-                }
189:                is AdbKeyException -> {
190-                    getString(R.string.adb_error_key_store)
191-                }
192-                else -> {
193-                    exception?.let { Log.getStackTraceString(it) }
194-                }
195-            }
196-
197-            if (exception != null) {
--
226-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
227-                PendingIntent.FLAG_IMMUTABLE
228-            else
229-                0
230-        )
231-
232-        Notification.Action.Builder(
233-            null,
234:            getString(R.string.notification_adb_pairing_stop_searching),
235-            pendingIntent
236-        )
237-            .build()
238-    }
239-
240-    private val retryNotificationAction by unsafeLazy {
241-        val pendingIntent = PendingIntent.getService(
242-            this,
--
245-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
246-                PendingIntent.FLAG_IMMUTABLE
247-            else
248-                0
249-        )
250-
251-        Notification.Action.Builder(
252-            null,
253:            getString(R.string.notification_adb_pairing_retry),
254-            pendingIntent
255-        )
256-            .build()
257-    }
258-
259-    private val replyNotificationAction by unsafeLazy {
260-        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
261:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
262-            build()
263-        }
264-
265-        val pendingIntent = PendingIntent.getForegroundService(
266-            this,
267-            replyRequestId,
268-            replyIntent(this, -1),
269-            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
270-                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
271-            else
272-                PendingIntent.FLAG_UPDATE_CURRENT
273-        )
274-
275-        Notification.Action.Builder(
276-            null,
277:            getString(R.string.notification_adb_pairing_input_paring_code),
278-            pendingIntent
279-        )
280-            .addRemoteInput(remoteInput)
281-            .build()
282-    }
283-
284-    private fun replyNotificationAction(port: Int): Notification.Action {
285-        // Ensure pending intent is created
--
297-
298-        return action
299-    }
300-
301-    private val searchingNotification by unsafeLazy {
302-        Notification.Builder(this, notificationChannel)
303-            .setColor(getColor(R.color.notification))
304-            .setSmallIcon(R.drawable.ic_system_icon)
305:            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
306-            .addAction(stopNotificationAction)
307-            .build()
308-    }
309-
310-    private fun createInputNotification(port: Int): Notification {
311-        return Notification.Builder(this, notificationChannel)
312-            .setColor(getColor(R.color.notification))
313:            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
314-            .setSmallIcon(R.drawable.ic_system_icon)
315-            .addAction(replyNotificationAction(port))
316-            .build()
317-    }
318-
319-    private val workingNotification by unsafeLazy {
320-        Notification.Builder(this, notificationChannel)
321-            .setColor(getColor(R.color.notification))
322:            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))
323-            .setSmallIcon(R.drawable.ic_system_icon)
324-            .build()
325-    }
326-
327-    override fun onBind(intent: Intent?): IBinder? {
328-        return null
329-    }
330-}

===== 6. OPERACIONES DE INICIO Y CIERRE =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntime.java
1-package dev.dspaula.ext.runtime;
2-
3-import androidx.annotation.NonNull;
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
27-    @NonNull
28-    public ShizukuClient getShizukuClient() {
29-        ensureOpen();
30-        return shizukuClient;
31-    }
32-
33-    @NonNull
34:    public ShizukuStartOperation getStartOperation() {
35-        ensureOpen();
36-        return startOperation;
37-    }
38-
39-    @Override
40-    public synchronized void close() {
41-        if (closed) {
42-            return;
43-        }
44-

ext/docs/adr/0005-alcance-minimo-adb-y-lanzamiento-del-servidor.md
416-
417-Esta lista no implica que todas estén construidas o empaquetadas actualmente.
418-La compatibilidad efectiva se determinará mediante compilación e inspección
419-de los artefactos generados.
420-
421-La lista final de ABI soportadas se documentará a partir del APK real, no
422-únicamente de la configuración Gradle.
423-
424-## 9. Orquestación de la operación de inicio
425-
426:`ShizukuStartOperation` será responsable de coordinar el inicio completo:
427-
428-1. Consultar si el Binder ya está disponible.
429-2. Leer la configuración de transporte, incluido el modo TCP y el último
430-   puerto autenticado.
431-3. Si TCP está habilitado, comprobar el listener del último puerto recordado
432-   y completar la autenticación. Persistir el puerto solo tras autenticación
433-   satisfactoria.
434-4. Si TCP no está disponible, descubrir `_adb-tls-connect._tcp` y conservar
435-   el host y puerto del endpoint.
436-5. Reutilizar la identidad RSA compartida y persistida; si falta o es
--
530-- El uso de una identidad RSA compartida entre ADB clásico y Wireless,
531-  así como su persistencia y protección.
532-- Los transportes TCP clásico y Wireless TLS, los servicios mDNS y la
533-  selección del transporte.
534-- El comando de inicio, el Starter propio y la distribución y ejecución
535-  independiente del servidor mediante `:ext:server`.
536-- La aplicación independiente `:ext:app`, la identidad de paquete, la
537-  compatibilidad pública, la ABI y el empaquetado.
538-
539-ADR 0005 no sustituye los contratos de ADR 0004. Se mantienen sus decisiones
540:sobre `StartResult`, `OperationError`, `ShizukuStartOperation`, confirmación
541-del Binder, cancelación, timeouts y clasificación de errores. Este documento
542-detalla la implementación ADB y la distribución del servidor dentro del
543-alcance que ADR 0004 le asignó.
544-
545-El pairing automático no implica abrir automáticamente Wireless Debugging
546-ni conceder permisos de accesibilidad. El usuario debe habilitar el servicio
547-y abrir la pantalla de pairing del sistema.
548-
549-Las decisiones de autostart y política de reintentos permanecen definidas
550-por ADR 0003. Este ADR define el mecanismo ADB y el lanzamiento que utilizará

ext/docs/adr/0004-contratos-de-inicio-y-arquitectura-adb.md
17-vida de las features, Direct Boot, Watchdog, Root ni activación de otras
18-funciones.
19-
20-## 1. Separación de responsabilidades
21-
22-Se mantienen las siguientes responsabilidades:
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
38-StartResult será un modelo inmutable ubicado en:
39-
40-    ext/core/start/
41-
42-Representará el resultado de una operación de inicio mediante cinco
43-estados:
--
68-no un fallo operativo.
69-
70-El Javadoc de StartResult deberá documentar expresamente estas
71-invariantes. Los constructores o fábricas deberán impedir combinaciones
72-inconsistentes.
73-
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
85-
86-1. Comprobar si Binder ya está disponible.
87-2. Seleccionar el transporte disponible.
88-3. Establecer la conexión ADB.
89-4. Enviar el comando de inicio.
90-5. Confirmar la disponibilidad de Binder.

ext/docs/adr/0006-resiliencia-de-capacidades-opcionales.md
99-  hecho de existir.
100-- El último puerto TCP solo se persiste después de completar la
101-  autenticación ADB clásica.
102-
103-La disponibilidad de red, el estado de NSD y la disponibilidad de
104-cada transporte son condiciones distintas. No deben combinarse en
105-una única condición global que descarte transportes independientes.
106-
107-### 3.3. Operación de inicio
108-
109:`ShizukuStartOperation` conservará el contrato de ADR 0004.
110-
111-Si no existe un transporte utilizable, la operación devolverá un
112-`StartResult` estructurado con el `OperationError` correspondiente.
113-
114-La clasificación será específica del error:
115-
116-- Un fallo temporal de conectividad podrá producir
117-  `RETRYABLE_FAILURE`.
118-- Una incompatibilidad o configuración inválida que requiera
119-  intervención podrá producir `PERMANENT_FAILURE`.
--
196-| `AndroidNsdMdnsDiscoveryLegacyTest` | Listeners independientes para resoluciones heredadas |
197-| `NetworkTransportSelectorTest` | Prioridad TCP, fallback Wireless, cancelación, disponibilidad multicast, separación pairing/conexión y persistencia del puerto solo después de autenticar TCP |
198-| `TcpAuthenticationRecorderTest` | Rechazo de puertos inválidos y persistencia después de autenticación correcta |
199-
200-**Runtime — 70 pruebas**
201-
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
212-| `FeatureRegistryTest` | Registro, consulta, eliminación, concurrencia e inmutabilidad de snapshots |
213-
214-### 6.2. Resultado de ejecución
215-
216-La regresión conjunta de Network y Runtime se ejecutó con:
217-

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
11-import dev.dspaula.ext.core.result.OperationError;
12-import dev.dspaula.ext.core.start.StartResult;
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
53-        this.authenticator = Objects.requireNonNull(authenticator);
54-        this.serverLauncher = Objects.requireNonNull(serverLauncher);

ext/runtime/src/test/java/dev/dspaula/ext/runtime/ShizukuRuntimeTest.java
1-package dev.dspaula.ext.runtime;
2-
3-import org.junit.Test;
4-
5-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
6-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
7:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
8-
9-import static org.junit.Assert.assertEquals;
10-import static org.junit.Assert.assertNotNull;
11-import static org.junit.Assert.assertSame;
12-import static org.junit.Assert.fail;
13-
14-public class ShizukuRuntimeTest {
15-
16-    @Test
17-    public void failedCloseCanBeRetried() {
18-        FakeShizukuClient client = new FakeShizukuClient();
19-        client.failNextClose = true;
20:        ShizukuStartOperation operation = cancellation -> null;
21-        ShizukuRuntime runtime = new ShizukuRuntime(client, operation);
22-
23-        try {
24-            runtime.close();
25-            fail("Expected close failure");
26-        } catch (IllegalStateException expected) {
27-            assertEquals("close failed", expected.getMessage());
28-        }
29-
30-        assertSame(client, runtime.getShizukuClient());
31:        assertSame(operation, runtime.getStartOperation());
32-        assertEquals(1, client.closeCalls);
33-
34-        runtime.close();
35-
36-        assertEquals(2, client.closeCalls);
37-        assertAccessRejected(runtime);
38-    }
39-
40-    @Test
41-    public void successfulCloseIsIdempotent() {
--
52-
53-    private static void assertAccessRejected(ShizukuRuntime runtime) {
54-        try {
55-            runtime.getShizukuClient();
56-            fail("Expected closed runtime to reject access");
57-        } catch (IllegalStateException expected) {
58-            assertNotNull(expected.getMessage());
59-        }
60-
61-        try {
62:            runtime.getStartOperation();
63-            fail("Expected closed runtime to reject access");
64-        } catch (IllegalStateException expected) {
65-            assertNotNull(expected.getMessage());
66-        }
67-    }
68-
69-    private static final class FakeShizukuClient implements ShizukuClient {
70-
71-        int closeCalls;
72-        boolean failNextClose;

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/ShizukuStartOperationTest.java
3-import android.os.CancellationSignal;
4-
5-import androidx.annotation.NonNull;
6-
7-import org.junit.Test;
8-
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
25-                return expected;
26-            }
27-        };
28-
29-        assertSame(expected, operation.execute(cancellationSignal));
30-    }

ext/app/src/main/java/dev/dspaula/ext/app/ExtAppComposition.java
8-
9-import dev.dspaula.ext.features.autostart.AutostartController;
10-import dev.dspaula.ext.features.autostart.AutostartExecutionGate;
11-import dev.dspaula.ext.features.autostart.AutostartOperationProvider;
12-import dev.dspaula.ext.features.autostart.AutostartWorker;
13-import dev.dspaula.ext.features.autostart.AutostartWorkerFactory;
14-import dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferences;
15-import dev.dspaula.ext.features.autostart.WorkManagerAutostartScheduler;
16-import dev.dspaula.ext.runtime.ShizukuRuntime;
17-import dev.dspaula.ext.runtime.ShizukuRuntimeFactory;
18:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
19-import dev.dspaula.ext.runtime.start.adb.SharedAdbIdentity;
20-import dev.dspaula.ext.runtime.shizuku.ShizukuClient;
21-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
22-
23-public final class ExtAppComposition {
24-
25-    private static final String TCP_HOST = "127.0.0.1";
26-    private static final String AUTOSTART_PREFERENCES = "autostart_prefs";
27-
28-    private static volatile ExtAppComposition instance;
--
36-    private SharedAdbIdentity adbIdentity;
37-    private AutostartController autostartController;
38-    private ShizukuClient.Listener binderListener;
39-
40-    private ExtAppComposition(Context context) {
41-        applicationContext = context.getApplicationContext();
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
52-                operationProvider,
53-                executionGate
54-        );
55-    }
56-
57-    public static ExtAppComposition getInstance(Context context) {

ext/runtime/src/test/java/dev/dspaula/ext/runtime/shizuku/ShizukuClientImplTest.java
326-        private boolean failRemoveBinderReceivedOnce;
327-
328-        private int addedBinderDead;
329-        private int addedPermissionResult;
330-        private int addedBinderReceived;
331-
332-        private int removeAttemptsBinderReceived;
333-        private int removeAttemptsBinderDead;
334-        private int removeAttemptsPermissionResult;
335-
336:        private Shizuku.OnBinderReceivedListener binderReceivedListener;
337:        private Shizuku.OnBinderDeadListener binderDeadListener;
338-        private Shizuku.OnRequestPermissionResultListener permissionResultListener;
339-
340-        private int removedBinderReceived;
341-        private int removedBinderDead;
342-        private int removedPermissionResult;
343-
344-        @Override
345-        public Object getBinderToken() {
346-            return binderToken;
347-        }
--
379-
380-        @Override
381-        public boolean shouldShowRequestPermissionRationale() {
382-            return rationale;
383-        }
384-
385-        @Override
386-        public void addBinderReceivedListener(
387-                Shizuku.OnBinderReceivedListener listener) {
388-            addedBinderReceived++;
389:            binderReceivedListener = listener;
390-        }
391-
392-        @Override
393-        public void removeBinderReceivedListener(
394-                Shizuku.OnBinderReceivedListener listener) {
395-            removeAttemptsBinderReceived++;
396-            if (failRemoveBinderReceivedOnce) {
397-                failRemoveBinderReceivedOnce = false;
398-                throw new IllegalStateException("Simulated removal failure");
399-            }
400:            if (binderReceivedListener == listener) {
401:                binderReceivedListener = null;
402-                removedBinderReceived++;
403-            }
404-        }
405-
406-        @Override
407-        public void addBinderDeadListener(Shizuku.OnBinderDeadListener listener) {
408-            addedBinderDead++;
409:            binderDeadListener = listener;
410-        }
411-
412-        @Override
413-        public void removeBinderDeadListener(Shizuku.OnBinderDeadListener listener) {
414-            removeAttemptsBinderDead++;
415:            if (binderDeadListener == listener) {
416:                binderDeadListener = null;
417-                removedBinderDead++;
418-            }
419-        }
420-
421-        @Override
422-        public void addRequestPermissionResultListener(
423-                Shizuku.OnRequestPermissionResultListener listener) {
424-            addedPermissionResult++;
425-            if (failAddPermissionResultOnce) {
426-                failAddPermissionResultOnce = false;
--
437-                permissionResultListener = null;
438-                removedPermissionResult++;
439-            }
440-        }
441-
442-        private void replaceBinder() {
443-            binderToken = new Object();
444-        }
445-
446-        private void fireBinderReceived() {
447:            if (binderReceivedListener != null) {
448:                binderReceivedListener.onBinderReceived();
449-            }
450-        }
451-
452-        private void fireBinderDead() {
453:            if (binderDeadListener != null) {
454:                binderDeadListener.onBinderDead();
455-            }
456-        }
457-
458-        private void firePermissionResult(int requestCode, int grantResult) {
459-            if (permissionResultListener != null) {
460-                permissionResultListener.onRequestPermissionResult(
461-                        requestCode, grantResult);
462-            }
463-        }
464-    }

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
28-import dev.dspaula.ext.runtime.shizuku.ShizukuState;
29-import dev.dspaula.ext.runtime.start.adb.AdbOperationException;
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
47-        int[] authenticationCount = {0};
48-
--
76-                        return true;
77-                    }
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
96-                            assertEquals(37123, candidate.getPort());
97-                            return connection;
--
138-                    @Override public boolean isMulticastDiscoveryAvailable() {
139-                        return true;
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
158-
159-        StartResult result = operation.execute(new CancellationSignal());
--
181-            return null;
182-        }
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
200-        assertEquals(1, connection.closeCount);
201-        assertTrue(client.isBinderAlive());
--
204-    }
205-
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
223-
224-        assertEquals(StartResult.Status.ALREADY_RUNNING, result.getStatus());
225-        assertEquals(0, launcher.launchCount);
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
243-
244-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
--
246-        assertEquals(0, launcher.launchCount);
247-    }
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
265-
266-        assertEquals(StartResult.Status.CANCELLED, result.getStatus());
--
272-    public void launcherFailureClosesAuthenticatedConnection() {
273-        FakeClient client = new FakeClient();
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
291-        assertEquals(1, connection.closeCount);
292-        assertFalse(client.isBinderAlive());
--
303-        int[] discoveryCount = {0};
304-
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
322-
323-        StartResult result = operation.execute(new CancellationSignal());
--
337-        List<String> events = new java.util.ArrayList<>();
338-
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
356-
357-                    events.add("wireless-auth");
--
385-
386-        NetworkTransportSelector selector = createSelector(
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
404-        StartResult result = operation.execute(new CancellationSignal());
405-
--
419-        int[] authenticationCount = {0};
420-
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
438-                signal -> prepareCount[0]++);
439-
--
454-        int[] discoveryCount = {0};
455-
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
473-                    throw new AdbOperationException(
474-                            "ADB_WIFI_ENABLE_FAILED", "Could not enable Wireless", true);
--
521-            }
522-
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
540-            @Override public void setLastAuthenticatedTcpPort(int port) { }
541-            @Override public void clearLastAuthenticatedTcpPort() { }
--
557-
558-            @Override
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
576-        @Override public void start() { started = true; }
577-        @Override public ShizukuState getState() {

ext/features/network/src/main/java/dev/dspaula/ext/features/network/NetworkTransportPolicy.java
1-package dev.dspaula.ext.features.network;
2-
3-import java.util.Objects;
4-
5-/**
6- * Evaluates which network transports are eligible for a Shizuku start attempt.
7- *
8- * <p>This policy does not connect, authenticate, pair or launch the server.
9: * The shared ShizukuStartOperation performs those operations.</p>
10- */
11-public final class NetworkTransportPolicy {
12-
13-    private NetworkTransportPolicy() {
14-        throw new AssertionError("No instances");
15-    }
16-
17-    /**
18-     * TCP is eligible only when explicitly enabled and a previously
19-     * authenticated port is available. The caller must still verify that

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/ShizukuStartOperation.java
48- * permanent failure.</p>
49- *
50- * <p>When using the shared ShizukuClient, implementations must register
51- * their state listener, re-check the current state after registration to
52- * avoid missing a Binder event, and remove the listener when the operation
53- * ends. They must not close the shared client.</p>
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
67-    StartResult execute(@NonNull CancellationSignal cancellationSignal);
68-}

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
34-import rikka.shizuku.Shizuku
35-import dev.dspaula.ext.app.ExtAppComposition
36-import dev.dspaula.ext.core.start.StartResult
37-
38-abstract class HomeActivity : AppBarActivity() {
39-
40-    private var networkStartInProgress = false
41-    private var networkStartCancellation: CancellationSignal? = null
42-    private var networkStartDialog: androidx.appcompat.app.AlertDialog? = null
43-
44:    private val binderReceivedListener = Shizuku.OnBinderReceivedListener {
45-        checkServerStatus()
46-        appsModel.load()
47-    }
48-
49:    private val binderDeadListener = Shizuku.OnBinderDeadListener {
50-        checkServerStatus()
51-    }
52-
53-    private val homeModel by viewModels { HomeViewModel() }
54-    private val appsModel by appsViewModel()
55-    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
56-
57-    override fun onCreate(savedInstanceState: Bundle?) {
58-        super.onCreate(savedInstanceState)
59-
--
82-                adapter.updateData()
83-            }
84-        }
85-
86-        val recyclerView = binding.list
87-        recyclerView.adapter = adapter
88-        recyclerView.fixEdgeEffect()
89-        recyclerView.addItemSpacing(top = 4f, bottom = 4f, unit = TypedValue.COMPLEX_UNIT_DIP)
90-        recyclerView.addEdgeSpacing(top = 4f, bottom = 4f, left = 16f, right = 16f, unit = TypedValue.COMPLEX_UNIT_DIP)
91-
92:        Shizuku.addBinderReceivedListenerSticky(binderReceivedListener)
93:        Shizuku.addBinderDeadListener(binderDeadListener)
94-    }
95-
96-    override fun onResume() {
97-        super.onResume()
98-        checkServerStatus()
99-    }
100-
101-    private fun checkServerStatus() {
102-        homeModel.reload()
103-    }
104-
105-    override fun onDestroy() {
106-        networkStartCancellation?.cancel()
107-        networkStartDialog?.dismiss()
108-        networkStartCancellation = null
109-        networkStartDialog = null
110-        super.onDestroy()
111:        Shizuku.removeBinderReceivedListener(binderReceivedListener)
112:        Shizuku.removeBinderDeadListener(binderDeadListener)
113-    }
114-
115-    private fun startNetworkExperimental() {
116-        if (networkStartInProgress) return
117-
118-        networkStartInProgress = true
119-        val signal = CancellationSignal()
120-        networkStartCancellation = signal
121-
122-        try {
123-            val composition = ExtAppComposition.getInstance(this)
124-
125-            // Una solicitud manual elimina la supresión por parada manual
126-            // y cancela cualquier trabajo automático pendiente.
127-            composition.getAutostartController().onManualStartRequested()
128-
129:            val operation = composition.getRuntime().getStartOperation()
130-            val dialog = MaterialAlertDialogBuilder(this)
131-                .setTitle(R.string.experimental_network_start_title)
132-                .setMessage(R.string.experimental_network_start_progress)
133-                .setNegativeButton(android.R.string.cancel) { _, _ ->
134-                    signal.cancel()
135-                }
136-                .create()
137-
138-            networkStartDialog = dialog
139-            dialog.setOnCancelListener { signal.cancel() }
--
268-                true
269-            }
270-            R.id.action_stop -> {
271-                if (!Shizuku.pingBinder()) {
272-                    return true
273-                }
274-                MaterialAlertDialogBuilder(this)
275-                    .setMessage(R.string.dialog_stop_message)
276-                    .setPositiveButton(android.R.string.ok) { _: DialogInterface?, _: Int ->
277-                        try {
278:                            Shizuku.exit()
279-                            ExtAppComposition.getInstance(this)
280-                                .getAutostartController()
281-                                .onManualStop(System.currentTimeMillis())
282-                        } catch (e: Throwable) {
283-                        }
284-                    }
285-                    .setNegativeButton(android.R.string.cancel, null)
286-                    .show()
287-                true
288-            }

manager/src/main/java/moe/shizuku/manager/management/ApplicationManagementActivity.kt
14-import rikka.recyclerview.addEdgeSpacing
15-import rikka.recyclerview.fixEdgeEffect
16-import rikka.shizuku.Shizuku
17-import java.util.*
18-
19-class ApplicationManagementActivity : AppBarActivity() {
20-
21-    private val viewModel by appsViewModel()
22-    private val adapter = AppsAdapter()
23-
24:    private val binderDeadListener = Shizuku.OnBinderDeadListener {
25-        if (!isFinishing) {
26-            finish()
27-        }
28-    }
29-
30-    override fun onCreate(savedInstanceState: Bundle?) {
31-        super.onCreate(savedInstanceState)
32-
33-        if (!Shizuku.pingBinder()) {
34-            finish()
--
64-        recyclerView.adapter = adapter
65-        recyclerView.fixEdgeEffect()
66-        recyclerView.addEdgeSpacing(top = 8f, bottom = 8f, unit = TypedValue.COMPLEX_UNIT_DIP)
67-
68-        adapter.registerAdapterDataObserver(object : AdapterDataObserver() {
69-            override fun onItemRangeChanged(positionStart: Int, itemCount: Int, payload: Any?) {
70-                viewModel.load(true)
71-            }
72-        })
73-
74:        Shizuku.addBinderDeadListener(binderDeadListener)
75-    }
76-
77-    override fun onDestroy() {
78-        super.onDestroy()
79-
80:        Shizuku.removeBinderDeadListener(binderDeadListener)
81-    }
82-
83-    override fun onResume() {
84-        super.onResume()
85-        adapter.notifyDataSetChanged()
86-    }
87-}

ext/runtime/src/main/java/dev/dspaula/ext/runtime/shizuku/ShizukuClientImpl.java
20-    private final Object lifecycleLock = new Object();
21-    private final Object registrationLock = new Object();
22-    private final Set<Listener> listeners = new CopyOnWriteArraySet<>();
23-
24-    private volatile ShizukuState state = ShizukuState.UNAVAILABLE;
25-
26-    private boolean started;
27-    private boolean closed;
28-
29-    // Guarded by registrationLock; failed removals remain pending for retry.
30:    private boolean binderReceivedRegistered;
31:    private boolean binderDeadRegistered;
32-    private boolean permissionResultRegistered;
33-
34:    private final rikka.shizuku.Shizuku.OnBinderReceivedListener binderReceivedListener =
35-            this::refreshState;
36-
37:    private final rikka.shizuku.Shizuku.OnBinderDeadListener binderDeadListener =
38-            this::refreshState;
39-
40-    private final rikka.shizuku.Shizuku.OnRequestPermissionResultListener permissionResultListener =
41-            this::onPermissionResult;
42-
43-    public ShizukuClientImpl() {
44-        this(new ShizukuApiImpl());
45-    }
46-
47-    ShizukuClientImpl(ShizukuApi api) {
--
57-                }
58-
59-                if (started) {
60-                    return;
61-                }
62-
63-                started = true;
64-            }
65-
66-            try {
67:                if (!binderDeadRegistered) {
68:                    api.addBinderDeadListener(binderDeadListener);
69:                    binderDeadRegistered = true;
70-                }
71-
72-                if (!permissionResultRegistered) {
73-                    api.addRequestPermissionResultListener(permissionResultListener);
74-                    permissionResultRegistered = true;
75-                }
76-
77-                // Register sticky last: it may invoke its callback immediately.
78:                if (!binderReceivedRegistered) {
79:                    api.addBinderReceivedListener(binderReceivedListener);
80:                    binderReceivedRegistered = true;
81-                }
82-            } catch (RuntimeException exception) {
83-                synchronized (lifecycleLock) {
84-                    started = false;
85-                }
86-
87-                cleanupRegisteredCallbacks(exception);
88-                throw exception;
89-            }
90-        }
--
162-                throw failure;
163-            }
164-        }
165-    }
166-
167-    /**
168-     * Attempts every pending removal. Failed removals remain pending so a
169-     * subsequent close() call can retry them.
170-     */
171-    private RuntimeException cleanupRegisteredCallbacks(RuntimeException failure) {
172:        if (binderReceivedRegistered) {
173-            try {
174:                api.removeBinderReceivedListener(binderReceivedListener);
175:                binderReceivedRegistered = false;
176-            } catch (RuntimeException exception) {
177-                failure = accumulateFailure(failure, exception);
178-            }
179-        }
180-
181:        if (binderDeadRegistered) {
182-            try {
183:                api.removeBinderDeadListener(binderDeadListener);
184:                binderDeadRegistered = false;
185-            } catch (RuntimeException exception) {
186-                failure = accumulateFailure(failure, exception);
187-            }
188-        }
189-
190-        if (permissionResultRegistered) {
191-            try {
192-                api.removeRequestPermissionResultListener(permissionResultListener);
193-                permissionResultRegistered = false;
194-            } catch (RuntimeException exception) {

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java
7-import androidx.work.Data;
8-import androidx.work.WorkManager;
9-import androidx.work.Worker;
10-import androidx.work.WorkerParameters;
11-
12-import java.util.Objects;
13-import java.util.concurrent.atomic.AtomicBoolean;
14-
15-import dev.dspaula.ext.core.result.OperationError;
16-import dev.dspaula.ext.core.start.StartResult;
17:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
18-
19-/**
20- * Executes one bounded Autostart attempt on a WorkManager background thread.
21- *
22- * The operation is supplied by the application-owned runtime. This Worker
23- * never creates or closes ShizukuRuntime or ShizukuClient.
24- */
25-public final class AutostartWorker extends Worker {
26-
27-    public static final String OUTPUT_ERROR_CODE = "autostart.error.code";
--
76-                            "Another Autostart operation is already running"));
77-            return mapResult(busy, getRunAttemptCount());
78-        }
79-
80-        try {
81-            if (stopRequested.get() || isStopped()) {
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
97-                    WorkManager.getInstance(getApplicationContext())
98-                            .cancelWorkById(getId());
99-                }
100-                return Result.failure();
101-            }
102-

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java
1-package dev.dspaula.ext.features.autostart;
2-
3-import java.util.Objects;
4-
5-/**
6- * Coordinates Autostart preferences, boot events and persistent scheduling.
7- *
8- * <p>Server startup and retry execution belong to the scheduled Worker,
9: * which delegates startup to the shared ShizukuStartOperation.</p>
10- */
11-public final class AutostartController {
12-
13-    private final AutostartPreferences preferences;
14-    private final AutostartScheduler scheduler;
15-    private final AutostartExecutionGate executionGate;
16-    private final AutostartComponentController componentController;
17-
18-    public AutostartController(
19-            AutostartPreferences preferences,

ext/runtime/src/main/java/dev/dspaula/ext/runtime/ShizukuRuntimeFactory.java
6-
7-import java.util.Objects;
8-
9-import dev.dspaula.ext.features.network.AndroidNetworkAvailability;
10-import dev.dspaula.ext.features.network.AndroidNsdMdnsDiscovery;
11-import dev.dspaula.ext.features.network.NetworkTransportSelector;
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
22-import dev.dspaula.ext.runtime.start.adb.CompositeAdbTransportAuthenticator;
23-import dev.dspaula.ext.runtime.start.adb.DefaultAdbServerLauncher;
24-import dev.dspaula.ext.runtime.start.adb.SocketAdbTransportAuthenticator;
25-import dev.dspaula.ext.runtime.start.adb.SocketAdbWirelessTlsTransportAuthenticator;
26-
27-/**
--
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
95:        ShizukuStartOperation startOperation =
96:                new NetworkShizukuStartOperation(
97-                        shizukuClient,
98-                        transportSelector,
99-                        authenticator,
100-                        new DefaultAdbServerLauncher(applicationContext),
101-                        tcpHost.trim(),
102-                        new AndroidWirelessDebuggingPreparer(applicationContext));
103-
104-        return new ShizukuRuntime(shizukuClient, startOperation);
105-    }
106-}

ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java
1-package dev.dspaula.ext.features.autostart;
2-
3-import dev.dspaula.ext.core.start.StartResult;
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
15- *
16- * <p>Retry scheduling is bounded: one initial attempt followed by at most
17- * five retries, with exponential delays of 1, 2, 4, 8 and 16 minutes.
18- * Permanent failures and explicit cancellations must not be retried.</p>
19- */
20-public final class AutostartPolicy {
--
82-    public static boolean mayRetry(int completedAttempts) {
83-        return completedAttempts > 0 && completedAttempts < MAX_ATTEMPTS;
84-    }
85-
86-    /**
87-     * Determines whether the result of a start attempt permits another retry.
88-     *
89-     * <p>Only RETRYABLE_FAILURE may be retried. Successful outcomes,
90-     * permanent failures and explicit cancellations terminate the cycle.</p>
91-     *
92:     * @param status result status returned by ShizukuStartOperation
93-     * @param completedAttempts number of attempts already executed
94-     */
95-    public static boolean shouldRetry(
96-            StartResult.Status status,
97-            int completedAttempts) {
98-        return status == StartResult.Status.RETRYABLE_FAILURE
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
10- * The provider must return the operation belonging to the shared runtime.
11- * It must not create or close a runtime for an individual Worker.
12- */
13-public interface AutostartOperationProvider {
14-
15-    @NonNull
16:    ShizukuStartOperation getStartOperation();
17-}

ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
16-import org.junit.runner.RunWith;
17-import org.robolectric.RobolectricTestRunner;
18-import org.robolectric.RuntimeEnvironment;
19-import org.robolectric.annotation.Config;
20-
21-import java.util.UUID;
22-import java.util.concurrent.CountDownLatch;
23-import java.util.concurrent.TimeUnit;
24-
25-import dev.dspaula.ext.core.start.StartResult;
26:import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
27-
28-import static org.junit.Assert.*;
29-
30-@RunWith(RobolectricTestRunner.class)
31-@Config(sdk = 35)
32-public class AutostartWorkerIntegrationTest {
33-
34-    private Context context;
35-    private WorkManager workManager;
36-
37-    @Before
38-    public void setUp() {
39-        context = RuntimeEnvironment.getApplication();
40-    }
41-
42:    private void initialize(ShizukuStartOperation operation) {
43-        AutostartWorkerFactory factory = new AutostartWorkerFactory(
44-                () -> operation);
45-
46-        Configuration configuration = new Configuration.Builder()
47-                .setWorkerFactory(factory)
48-                .build();
49-
50-        WorkManagerTestInitHelper.initializeTestWorkManager(
51-                context,
52-                configuration,
--
97-
98-        assertEquals(WorkInfo.State.CANCELLED, result.getState());
99-    }
100-
101-    @Test
102-    public void externalCancellationPropagatesToOperationSignal()
103-            throws Exception {
104-        CountDownLatch operationStarted = new CountDownLatch(1);
105-        CountDownLatch signalCancelled = new CountDownLatch(1);
106-
107:        ShizukuStartOperation operation = signal -> {
108-            operationStarted.countDown();
109-
110-            while (!signal.isCanceled()) {
111-                try {
112-                    Thread.sleep(10);
113-                } catch (InterruptedException exception) {
114-                    Thread.currentThread().interrupt();
115-                    break;
116-                }
117-            }
    ~/An/Shizuku_Molules    ext-experimental !19 ?8 
