    ~/An/Shizuku_Molules    ext-experimental❯ >....                                           
do
  if [ -f "$f" ]; then
    printf '\n\n========== %s ==========\n' "$f"
    nl -ba "$f"
  else
    printf '\n\n========== NO EXISTE: %s ==========\n' "$f"
  fi
done

printf '\n\n========== REFERENCIAS DE EMPAREJAMIENTO Y ESTADO ==========\n'
rg -n 'Pair succeed|pairing|paired|onAdbClicked|onManualStop|action_stop|ID_STOP|StartWirelessAdbViewHolder|button1|button2' \
  manager/src/main/java/moe/shizuku/manager/home \ 
  manager/src/main/java/moe/shizuku/manager/adb \
  manager/src/main/res/values \
  manager/src/main/res/values-es


========== manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.content.Context
     4	import android.content.Intent
     5	import android.os.Build
     6	import android.os.SystemProperties
     7	import android.text.method.LinkMovementMethod
     8	import android.view.LayoutInflater
     9	import android.view.View
    10	import android.view.ViewGroup
    11	import androidx.annotation.RequiresApi
    12	import androidx.core.view.isVisible
    13	import androidx.fragment.app.FragmentActivity
    14	import moe.shizuku.manager.Helps
    15	import moe.shizuku.manager.R
    16	import moe.shizuku.manager.adb.AdbPairingTutorialActivity
    17	import moe.shizuku.manager.databinding.HomeItemContainerBinding
    18	import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
    19	import moe.shizuku.manager.ktx.toHtml
    20	import moe.shizuku.manager.starter.StarterActivity
    21	import moe.shizuku.manager.utils.CustomTabsHelper
    22	import moe.shizuku.manager.utils.EnvironmentUtils
    23	import rikka.core.content.asActivity
    24	import rikka.html.text.HtmlCompat
    25	import rikka.recyclerview.BaseViewHolder
    26	import rikka.recyclerview.BaseViewHolder.Creator
    27	import java.net.Inet4Address
    28	
    29	class StartWirelessAdbViewHolder(binding: HomeStartWirelessAdbBinding, root: View) :
    30	    BaseViewHolder<Any?>(root) {
    31	
    32	    companion object {
    33	        val CREATOR = Creator<Any> { inflater: LayoutInflater, parent: ViewGroup? ->
    34	            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
    35	            val inner = HomeStartWirelessAdbBinding.inflate(inflater, outer.root, true)
    36	            StartWirelessAdbViewHolder(inner, outer.root)
    37	        }
    38	    }
    39	
    40	    init {
    41	        binding.button1.setOnClickListener { v: View ->
    42	            onAdbClicked(v.context)
    43	        }
    44	
    45	        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    46	            binding.button3.setOnClickListener { v: View ->
    47	                CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_ANDROID11.get())
    48	            }
    49	            binding.button2.setOnClickListener { v: View ->
    50	                onPairClicked(v.context)
    51	            }
    52	            binding.text1.movementMethod = LinkMovementMethod.getInstance()
    53	            binding.text1.text = context.getString(R.string.home_wireless_adb_description)
    54	                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
    55	        } else {
    56	            binding.text1.text = context.getString(R.string.home_wireless_adb_description_pre_11)
    57	                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
    58	            binding.button2.isVisible = false
    59	            binding.button3.isVisible = false
    60	        }
    61	    }
    62	
    63	    override fun onBind(payloads: MutableList<Any>) {
    64	        super.onBind(payloads)
    65	    }
    66	
    67	    private fun onAdbClicked(context: Context) {
    68	        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    69	            AdbDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
    70	            return
    71	        }
    72	
    73	        val port = EnvironmentUtils.getAdbTcpPort()
    74	        if (port > 0) {
    75	            val host = "127.0.0.1"
    76	            val intent = Intent(context, StarterActivity::class.java).apply {
    77	                putExtra(StarterActivity.EXTRA_IS_ROOT, false)
    78	                putExtra(StarterActivity.EXTRA_HOST, host)
    79	                putExtra(StarterActivity.EXTRA_PORT, port)
    80	            }
    81	            context.startActivity(intent)
    82	        } else {
    83	            WadbNotEnabledDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
    84	        }
    85	    }
    86	
    87	    @RequiresApi(Build.VERSION_CODES.R)
    88	    private fun onPairClicked(context: Context) {
    89	        if ((context.display?.displayId ?: -1) > 0) {
    90	            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
    91	            // pairing dialog can be displayed simultaneously with Shizuku.
    92	            // Input from notification is harder to use under this situation.
    93	            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
    94	        } else {
    95	            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
    96	        }
    97	    }
    98	}


========== manager/src/main/java/moe/shizuku/manager/home/StartRootViewHolder.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.content.Intent
     4	import android.text.method.LinkMovementMethod
     5	import android.view.LayoutInflater
     6	import android.view.View
     7	import android.view.ViewGroup
     8	import androidx.appcompat.app.AlertDialog
     9	import moe.shizuku.manager.Helps
    10	import moe.shizuku.manager.R
    11	import moe.shizuku.manager.databinding.HomeItemContainerBinding
    12	import moe.shizuku.manager.databinding.HomeStartRootBinding
    13	import moe.shizuku.manager.ktx.toHtml
    14	import moe.shizuku.manager.starter.StarterActivity
    15	import rikka.html.text.HtmlCompat
    16	import rikka.recyclerview.BaseViewHolder
    17	import rikka.recyclerview.BaseViewHolder.Creator
    18	import rikka.shizuku.Shizuku
    19	
    20	class StartRootViewHolder(private val binding: HomeStartRootBinding, root: View) :
    21	    BaseViewHolder<Boolean>(root) {
    22	
    23	    companion object {
    24	        val CREATOR = Creator<Boolean> { inflater: LayoutInflater, parent: ViewGroup? ->
    25	            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
    26	            val inner = HomeStartRootBinding.inflate(inflater, outer.root, true)
    27	            StartRootViewHolder(inner, outer.root)
    28	        }
    29	    }
    30	
    31	    private inline val start get() = binding.button1
    32	    private inline val restart get() = binding.button2
    33	
    34	    private var alertDialog: AlertDialog? = null
    35	
    36	    init {
    37	        val listener = View.OnClickListener { v: View -> onStartClicked(v) }
    38	        start.setOnClickListener(listener)
    39	        restart.setOnClickListener(listener)
    40	        binding.text1.movementMethod = LinkMovementMethod.getInstance()
    41	    }
    42	
    43	    private fun onStartClicked(v: View) {
    44	        val context = v.context
    45	        val intent = Intent(context, StarterActivity::class.java).apply {
    46	            putExtra(StarterActivity.EXTRA_IS_ROOT, true)
    47	        }
    48	        context.startActivity(intent)
    49	    }
    50	
    51	    override fun onBind() {
    52	        start.isEnabled = true
    53	        restart.isEnabled = true
    54	        if (data!!) {
    55	            start.visibility = View.GONE
    56	            restart.visibility = View.VISIBLE
    57	        } else {
    58	            start.visibility = View.VISIBLE
    59	            restart.visibility = View.GONE
    60	        }
    61	
    62	        val sb = StringBuilder()
    63	            .append(
    64	                context.getString(
    65	                    R.string.home_root_description,
    66	                    "<b><a href=\"https://dontkillmyapp.com/\">Don\'t kill my app!</a></b>"
    67	                )
    68	            )
    69	        if (Shizuku.pingBinder()) {
    70	            sb.append("<p>").append(
    71	                context.getString(
    72	                    R.string.home_root_description_sui,
    73	                    "<b><a href=\"${Helps.SUI.get()}\">Sui</a></b>",
    74	                    "Sui"
    75	                )
    76	            )
    77	        }
    78	
    79	        binding.text1.text = sb.toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
    80	    }
    81	
    82	    override fun onRecycle() {
    83	        super.onRecycle()
    84	        alertDialog = null
    85	    }
    86	}


========== manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.os.Build
     4	import moe.shizuku.manager.management.AppsViewModel
     5	import moe.shizuku.manager.utils.EnvironmentUtils
     6	import moe.shizuku.manager.utils.UserHandleCompat
     7	import rikka.recyclerview.IdBasedRecyclerViewAdapter
     8	import rikka.recyclerview.IndexCreatorPool
     9	import rikka.lifecycle.Status
    10	import rikka.shizuku.Shizuku
    11	
    12	class HomeAdapter(private val homeModel: HomeViewModel, private val appsModel: AppsViewModel) :
    13	    IdBasedRecyclerViewAdapter(ArrayList()) {
    14	
    15	    init {
    16	        updateData()
    17	        setHasStableIds(true)
    18	    }
    19	
    20	    companion object {
    21	
    22	        private const val ID_STATUS = 0L
    23	        private const val ID_APPS = 1L
    24	        private const val ID_TERMINAL = 2L
    25	        private const val ID_START_ROOT = 3L
    26	        private const val ID_START_WADB = 4L
    27	        private const val ID_START_ADB = 5L
    28	        private const val ID_LEARN_MORE = 6L
    29	        private const val ID_ADB_PERMISSION_LIMITED = 7L
    30	        private const val ID_STOP = 8L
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
    63	        if (running) {
    64	            addItem(StopShizukuViewHolder.CREATOR, null, ID_STOP)
    65	        } else if (isPrimaryUser) {
    66	            val root = EnvironmentUtils.isRooted()
    67	
    68	            if (root) {
    69	                addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
    70	            }
    71	
    72	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R || EnvironmentUtils.getAdbTcpPort() > 0) {
    73	                addItem(StartWirelessAdbViewHolder.CREATOR, null, ID_START_WADB)
    74	            }
    75	
    76	            addItem(StartAdbViewHolder.CREATOR, null, ID_START_ADB)
    77	
    78	            if (!root) {
    79	                addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
    80	            }
    81	        }
    82	
    83	        addItem(LearnMoreViewHolder.CREATOR, null, ID_LEARN_MORE)
    84	        notifyDataSetChanged()
    85	    }
    86	}


========== manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.content.DialogInterface
     4	import android.content.Intent
     5	import android.os.Bundle
     6	import android.os.CancellationSignal
     7	import android.os.Process
     8	import android.text.method.LinkMovementMethod
     9	import android.util.TypedValue
    10	import android.view.LayoutInflater
    11	import android.view.Menu
    12	import android.view.MenuItem
    13	import androidx.lifecycle.lifecycleScope
    14	import com.google.android.material.dialog.MaterialAlertDialogBuilder
    15	import kotlinx.coroutines.CancellationException
    16	import kotlinx.coroutines.Dispatchers
    17	import kotlinx.coroutines.launch
    18	import kotlinx.coroutines.withContext
    19	import moe.shizuku.manager.R
    20	import moe.shizuku.manager.ShizukuSettings
    21	import moe.shizuku.manager.app.AppBarActivity
    22	import moe.shizuku.manager.databinding.AboutDialogBinding
    23	import moe.shizuku.manager.databinding.HomeActivityBinding
    24	import moe.shizuku.manager.ktx.toHtml
    25	import moe.shizuku.manager.management.appsViewModel
    26	import moe.shizuku.manager.settings.SettingsActivity
    27	import moe.shizuku.manager.utils.AppIconCache
    28	import rikka.core.ktx.unsafeLazy
    29	import rikka.lifecycle.Status
    30	import rikka.lifecycle.viewModels
    31	import rikka.recyclerview.addEdgeSpacing
    32	import rikka.recyclerview.addItemSpacing
    33	import rikka.recyclerview.fixEdgeEffect
    34	import rikka.shizuku.Shizuku
    35	import dev.dspaula.ext.app.ExtAppComposition
    36	import dev.dspaula.ext.core.start.StartResult
    37	
    38	abstract class HomeActivity : AppBarActivity() {
    39	
    40	    private var networkStartInProgress = false
    41	    private var networkStartCancellation: CancellationSignal? = null
    42	    private var networkStartDialog: androidx.appcompat.app.AlertDialog? = null
    43	
    44	    private val binderReceivedListener = Shizuku.OnBinderReceivedListener {
    45	        checkServerStatus()
    46	        appsModel.load()
    47	        invalidateOptionsMenu()
    48	    }
    49	
    50	    private val binderDeadListener = Shizuku.OnBinderDeadListener {
    51	        checkServerStatus()
    52	        invalidateOptionsMenu()
    53	    }
    54	
    55	    private val homeModel by viewModels { HomeViewModel() }
    56	    private val appsModel by appsViewModel()
    57	    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
    58	
    59	    override fun onCreate(savedInstanceState: Bundle?) {
    60	        super.onCreate(savedInstanceState)
    61	
    62	        val binding = HomeActivityBinding.inflate(layoutInflater)
    63	        setContentView(binding.root)
    64	
    65	        homeModel.serviceStatus.observe(this) {
    66	            // Refresh the original Shizuku card whenever the Binder status is published.
    67	            adapter.updateData()
    68	            invalidateOptionsMenu()
    69	
    70	            if (it.status == Status.SUCCESS) {
    71	                val status = it.data ?: return@observe
    72	                if (status.isRunning && status.uid >= 0) {
    73	                    ShizukuSettings.setLastLaunchMode(
    74	                        if (status.uid == 0) {
    75	                            ShizukuSettings.LaunchMethod.ROOT
    76	                        } else {
    77	                            ShizukuSettings.LaunchMethod.ADB
    78	                        }
    79	                    )
    80	                }
    81	            }
    82	        }
    83	        appsModel.grantedCount.observe(this) {
    84	            if (it.status == Status.SUCCESS) {
    85	                adapter.updateData()
    86	            }
    87	        }
    88	
    89	        val recyclerView = binding.list
    90	        recyclerView.adapter = adapter
    91	        recyclerView.fixEdgeEffect()
    92	        recyclerView.addItemSpacing(top = 4f, bottom = 4f, unit = TypedValue.COMPLEX_UNIT_DIP)
    93	        recyclerView.addEdgeSpacing(top = 4f, bottom = 4f, left = 16f, right = 16f, unit = TypedValue.COMPLEX_UNIT_DIP)
    94	
    95	        Shizuku.addBinderReceivedListenerSticky(binderReceivedListener)
    96	        Shizuku.addBinderDeadListener(binderDeadListener)
    97	    }
    98	
    99	    override fun onResume() {
   100	        super.onResume()
   101	        checkServerStatus()
   102	        invalidateOptionsMenu()
   103	    }
   104	
   105	    private fun checkServerStatus() {
   106	        homeModel.reload()
   107	    }
   108	
   109	    override fun onDestroy() {
   110	        networkStartCancellation?.cancel()
   111	        networkStartDialog?.dismiss()
   112	        networkStartCancellation = null
   113	        networkStartDialog = null
   114	        super.onDestroy()
   115	        Shizuku.removeBinderReceivedListener(binderReceivedListener)
   116	        Shizuku.removeBinderDeadListener(binderDeadListener)
   117	    }
   118	
   119	    private fun startNetworkExperimental() {
   120	        if (networkStartInProgress) return
   121	
   122	        networkStartInProgress = true
   123	        val signal = CancellationSignal()
   124	        networkStartCancellation = signal
   125	
   126	        try {
   127	            val composition = ExtAppComposition.getInstance(this)
   128	
   129	            // Una solicitud manual elimina la supresión por parada manual
   130	            // y cancela cualquier trabajo automático pendiente.
   131	            composition.getAutostartController().onManualStartRequested()
   132	
   133	            val operation = composition.getRuntime().getStartOperation()
   134	            val dialog = MaterialAlertDialogBuilder(this)
   135	                .setTitle(R.string.experimental_network_start_title)
   136	                .setMessage(R.string.experimental_network_start_progress)
   137	                .setNegativeButton(android.R.string.cancel) { _, _ ->
   138	                    signal.cancel()
   139	                }
   140	                .create()
   141	
   142	            networkStartDialog = dialog
   143	            dialog.setOnCancelListener { signal.cancel() }
   144	            dialog.show()
   145	
   146	            val job = lifecycleScope.launch {
   147	                try {
   148	                    val result = withContext(Dispatchers.IO) {
   149	                        operation.execute(signal)
   150	                    }
   151	                    if (!isFinishing && !isDestroyed) {
   152	                        showNetworkStartResult(result)
   153	                    }
   154	                } catch (e: CancellationException) {
   155	                    signal.cancel()
   156	                    throw e
   157	                } catch (e: Throwable) {
   158	                    if (!isFinishing && !isDestroyed) {
   159	                        MaterialAlertDialogBuilder(this@HomeActivity)
   160	                            .setTitle(R.string.experimental_network_start_title)
   161	                            .setMessage(
   162	                                getString(
   163	                                    R.string.experimental_network_start_unexpected_error,
   164	                                    e.message ?: e.javaClass.simpleName
   165	                                )
   166	                            )
   167	                            .setPositiveButton(android.R.string.ok, null)
   168	                            .show()
   169	                    }
   170	                } finally {
   171	                    dialog.dismiss()
   172	                    if (networkStartDialog === dialog) {
   173	                        networkStartDialog = null
   174	                    }
   175	                    if (networkStartCancellation === signal) {
   176	                        networkStartCancellation = null
   177	                    }
   178	                    networkStartInProgress = false
   179	                }
   180	            }
   181	
   182	            // Una cancelación del lifecycle también interrumpe el socket
   183	            // y las esperas de la operación de inicio.
   184	            job.invokeOnCompletion { cause ->
   185	                if (cause is CancellationException) {
   186	                    signal.cancel()
   187	                }
   188	            }
   189	        } catch (e: Throwable) {
   190	            networkStartInProgress = false
   191	            networkStartCancellation = null
   192	            networkStartDialog?.dismiss()
   193	            networkStartDialog = null
   194	
   195	            MaterialAlertDialogBuilder(this)
   196	                .setTitle(R.string.experimental_network_start_title)
   197	                .setMessage(
   198	                    getString(
   199	                        R.string.experimental_network_start_unexpected_error,
   200	                        e.message ?: e.javaClass.simpleName
   201	                    )
   202	                )
   203	                .setPositiveButton(android.R.string.ok, null)
   204	                .show()
   205	        }
   206	    }
   207	
   208	    private fun showNetworkStartResult(result: StartResult) {
   209	        val message = when (result.status) {
   210	            StartResult.Status.STARTED,
   211	            StartResult.Status.ALREADY_RUNNING -> {
   212	                // El resultado exitoso se refleja en la pantalla principal.
   213	                // No se necesita una confirmación modal adicional.
   214	                checkServerStatus()
   215	                return
   216	            }
   217	
   218	            StartResult.Status.RETRYABLE_FAILURE -> {
   219	                val error = result.error
   220	                getString(
   221	                    R.string.experimental_network_start_retryable_error,
   222	                    error.code,
   223	                    error.message
   224	                )
   225	            }
   226	
   227	            StartResult.Status.PERMANENT_FAILURE -> {
   228	                val error = result.error
   229	                getString(
   230	                    R.string.experimental_network_start_permanent_error,
   231	                    error.code,
   232	                    error.message
   233	                )
   234	            }
   235	
   236	            StartResult.Status.CANCELLED -> return
   237	        }
   238	
   239	        MaterialAlertDialogBuilder(this)
   240	            .setTitle(R.string.experimental_network_start_title)
   241	            .setMessage(message)
   242	            .setPositiveButton(android.R.string.ok, null)
   243	            .show()
   244	    }
   245	
   246	    override fun onCreateOptionsMenu(menu: Menu): Boolean {
   247	        menuInflater.inflate(R.menu.main, menu)
   248	        return true
   249	    }
   250	
   251	    override fun onPrepareOptionsMenu(menu: Menu): Boolean {
   252	        menu.findItem(R.id.action_stop)?.isVisible = Shizuku.pingBinder()
   253	        return super.onPrepareOptionsMenu(menu)
   254	    }
   255	
   256	    override fun onOptionsItemSelected(item: MenuItem): Boolean {
   257	        return when (item.itemId) {
   258	            R.id.action_about -> {
   259	                val binding = AboutDialogBinding.inflate(LayoutInflater.from(this), null, false)
   260	                binding.sourceCode.movementMethod = LinkMovementMethod.getInstance()
   261	                binding.sourceCode.text = getString(
   262	                    R.string.about_view_source_code,
   263	                    "<b><a href=\"https://github.com/RikkaApps/Shizuku\">GitHub</a></b>"
   264	                ).toHtml()
   265	                binding.icon.setImageBitmap(
   266	                    AppIconCache.getOrLoadBitmap(
   267	                        this,
   268	                        applicationInfo,
   269	                        Process.myUid() / 100000,
   270	                        resources.getDimensionPixelOffset(R.dimen.default_app_icon_size)
   271	                    )
   272	                )
   273	                binding.versionName.text = packageManager.getPackageInfo(packageName, 0).versionName
   274	                MaterialAlertDialogBuilder(this)
   275	                    .setView(binding.root)
   276	                    .show()
   277	                true
   278	            }
   279	            R.id.action_stop -> {
   280	                ShizukuStopAction.show(this)
   281	                true
   282	            }
   283	            R.id.action_network_start -> {
   284	                startNetworkExperimental()
   285	                true
   286	            }
   287	            R.id.action_settings -> {
   288	                startActivity(Intent(this, SettingsActivity::class.java))
   289	                true
   290	            }
   291	            else -> super.onOptionsItemSelected(item)
   292	        }
   293	    }
   294	
   295	}


========== manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt ==========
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


========== manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt ==========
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
    13	import android.widget.Toast
    14	import androidx.annotation.RequiresApi
    15	import androidx.appcompat.app.AlertDialog
    16	import androidx.core.view.isVisible
    17	import androidx.core.widget.doAfterTextChanged
    18	import androidx.fragment.app.DialogFragment
    19	import androidx.fragment.app.FragmentManager
    20	import androidx.lifecycle.LiveData
    21	import androidx.lifecycle.MutableLiveData
    22	import com.google.android.material.dialog.MaterialAlertDialogBuilder
    23	import kotlinx.coroutines.Dispatchers
    24	import kotlinx.coroutines.GlobalScope
    25	import kotlinx.coroutines.launch
    26	import moe.shizuku.manager.R
    27	import moe.shizuku.manager.ShizukuSettings
    28	import moe.shizuku.manager.adb.*
    29	import moe.shizuku.manager.databinding.AdbPairDialogBinding
    30	import rikka.lifecycle.viewModels
    31	import java.net.ConnectException
    32	
    33	@RequiresApi(VERSION_CODES.R)
    34	class AdbPairDialogFragment : DialogFragment() {
    35	
    36	    private lateinit var binding: AdbPairDialogBinding
    37	
    38	    private val viewModel by viewModels { ViewModel(requireContext()) }
    39	
    40	    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
    41	        val context = requireContext()
    42	        binding = AdbPairDialogBinding.inflate(LayoutInflater.from(context))
    43	
    44	        val builder = MaterialAlertDialogBuilder(context).apply {
    45	            setTitle(R.string.dialog_adb_pairing_title)
    46	            setView(binding.root)
    47	            setNegativeButton(android.R.string.cancel, null)
    48	            setPositiveButton(android.R.string.ok, null)
    49	            setNeutralButton(R.string.development_settings, null)
    50	        }
    51	        val dialog = builder.create()
    52	        dialog.setCanceledOnTouchOutside(false)
    53	        dialog.setOnShowListener { onDialogShow(dialog) }
    54	        return dialog
    55	    }
    56	
    57	    private fun onDialogShow(dialog: AlertDialog) {
    58	        binding.pairingCode.editText!!.doAfterTextChanged {
    59	            binding.pairingCode.error = null
    60	        }
    61	
    62	        binding.pairingCode.error = null
    63	
    64	        dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
    65	
    66	        dialog.getButton(AlertDialog.BUTTON_NEUTRAL).setOnClickListener {
    67	            val intent = Intent(Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS)
    68	            intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
    69	            intent.putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
    70	            try {
    71	                it.context.startActivity(intent)
    72	            } catch (e: ActivityNotFoundException) {
    73	            }
    74	        }
    75	
    76	        dialog.getButton(AlertDialog.BUTTON_POSITIVE).setOnClickListener {
    77	            val context = it.context
    78	            val port = try {
    79	                binding.port.editText!!.text.toString().toInt()
    80	            } catch (e: Exception) {
    81	                -1
    82	            }
    83	            if (port > 65535 || port < 1) {
    84	                binding.port.isVisible = true
    85	                binding.port.error = context.getString(R.string.dialog_adb_invalid_port)
    86	                return@setOnClickListener
    87	            }
    88	
    89	            val password = binding.pairingCode.editText!!.text.toString()
    90	
    91	            viewModel.run(port, password)
    92	        }
    93	
    94	        viewModel.port.observe(this) {
    95	            if (it == -1) {
    96	                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
    97	                binding.text1.isVisible = true
    98	                binding.pairingCode.isVisible = false
    99	                binding.port.editText!!.setText(it.toString())
   100	                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
   101	                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
   102	            } else {
   103	                dialog.setTitle(R.string.dialog_adb_pairing_title)
   104	                binding.text1.isVisible = false
   105	                binding.pairingCode.isVisible = true
   106	                binding.port.editText!!.setText(it.toString())
   107	                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
   108	                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
   109	            }
   110	        }
   111	    }
   112	
   113	    override fun onActivityCreated(savedInstanceState: Bundle?) {
   114	        super.onActivityCreated(savedInstanceState)
   115	
   116	        val context = requireContext()
   117	        val inMultiScreenOrDisplay = (requireActivity().isInMultiWindowMode
   118	                || (requireActivity().window?.decorView?.display?.displayId ?: -1) > 0)
   119	
   120	        binding.text1.isVisible = inMultiScreenOrDisplay
   121	        binding.text2.isVisible = !inMultiScreenOrDisplay
   122	
   123	        if (inMultiScreenOrDisplay) {
   124	            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
   125	        } else {
   126	            dialog?.setTitle(R.string.dialog_adb_pairing_title)
   127	        }
   128	
   129	        viewModel.result.observe(this) {
   130	            if (it == null) {
   131	                dismissAllowingStateLoss()
   132	            } else {
   133	                when (it) {
   134	                    is ConnectException -> {
   135	                        binding.port.error = context.getString(R.string.cannot_connect_port)
   136	                    }
   137	                    is AdbInvalidPairingCodeException -> {
   138	                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
   139	                    }
   140	                    is AdbKeyException -> {
   141	                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
   142	                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
   143	                    }
   144	                }
   145	            }
   146	        }
   147	    }
   148	
   149	    fun show(fragmentManager: FragmentManager) {
   150	        if (fragmentManager.isStateSaved) return
   151	        show(fragmentManager, javaClass.simpleName)
   152	    }
   153	
   154	    override fun getDialog(): AlertDialog? {
   155	        return super.getDialog() as AlertDialog?
   156	    }
   157	}
   158	
   159	@SuppressLint("NewApi")
   160	private class ViewModel(context: Context) : androidx.lifecycle.ViewModel() {
   161	
   162	    private val _result = MutableLiveData<Throwable?>()
   163	    val result = _result as LiveData<Throwable?>
   164	
   165	    private val _port = MutableLiveData<Int>()
   166	    val port = _port as LiveData<Int>
   167	
   168	    private val adbMdns: AdbMdns = AdbMdns(context, AdbMdns.TLS_PAIRING) {
   169	        _port.postValue(it)
   170	    }
   171	
   172	    init {
   173	        adbMdns.start()
   174	    }
   175	
   176	    fun run(port: Int, password: String) {
   177	        GlobalScope.launch(Dispatchers.IO) {
   178	            val host = "127.0.0.1"
   179	
   180	            val key = try {
   181	                moe.shizuku.manager.adb.ManagerAdbIdentity.key
   182	            } catch (e: Throwable) {
   183	                e.printStackTrace()
   184	                _result.postValue(AdbKeyException(e))
   185	                return@launch
   186	            }
   187	
   188	            AdbPairingClient(host, port, password, key).runCatching {
   189	                start()
   190	            }.onFailure {
   191	                _result.postValue(it)
   192	                it.printStackTrace()
   193	            }.onSuccess {
   194	                if (it) {
   195	                    _result.postValue(null)
   196	                }
   197	            }
   198	        }
   199	    }
   200	
   201	    override fun onCleared() {
   202	        super.onCleared()
   203	        adbMdns.stop()
   204	    }
   205	}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt ==========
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
    12	import kotlinx.coroutines.Dispatchers
    13	import kotlinx.coroutines.GlobalScope
    14	import kotlinx.coroutines.launch
    15	import moe.shizuku.manager.R
    16	import moe.shizuku.manager.ShizukuSettings
    17	import rikka.core.ktx.unsafeLazy
    18	import java.net.ConnectException
    19	
    20	@TargetApi(Build.VERSION_CODES.R)
    21	class AdbPairingService : Service() {
    22	
    23	    companion object {
    24	
    25	        const val notificationChannel = "adb_pairing"
    26	
    27	        private const val tag = "AdbPairingService"
    28	
    29	        private const val notificationId = 1
    30	        private const val replyRequestId = 1
    31	        private const val stopRequestId = 2
    32	        private const val retryRequestId = 3
    33	        private const val startAction = "start"
    34	        private const val stopAction = "stop"
    35	        private const val replyAction = "reply"
    36	        private const val remoteInputResultKey = "paring_code"
    37	        private const val portKey = "paring_code"
    38	
    39	        fun startIntent(context: Context): Intent {
    40	            return Intent(context, AdbPairingService::class.java).setAction(startAction)
    41	        }
    42	
    43	        private fun stopIntent(context: Context): Intent {
    44	            return Intent(context, AdbPairingService::class.java).setAction(stopAction)
    45	        }
    46	
    47	        private fun replyIntent(context: Context, port: Int): Intent {
    48	            return Intent(context, AdbPairingService::class.java).setAction(replyAction).putExtra(portKey, port)
    49	        }
    50	    }
    51	
    52	    private var adbMdns: AdbMdns? = null
    53	
    54	    private val observer = Observer<Int> { port ->
    55	        Log.i(tag, "Pairing service port: $port")
    56	        if (port <= 0) return@Observer
    57	
    58	        // Since the service could be killed before user finishing input,
    59	        // we need to put the port into Intent
    60	        val notification = createInputNotification(port)
    61	
    62	        getSystemService(NotificationManager::class.java).notify(notificationId, notification)
    63	    }
    64	
    65	    private var started = false
    66	
    67	    override fun onCreate() {
    68	        super.onCreate()
    69	
    70	        getSystemService(NotificationManager::class.java).createNotificationChannel(
    71	            NotificationChannel(
    72	                notificationChannel,
    73	                getString(R.string.notification_channel_adb_pairing),
    74	                NotificationManager.IMPORTANCE_HIGH
    75	            ).apply {
    76	                setSound(null, null)
    77	                setShowBadge(false)
    78	                setAllowBubbles(false)
    79	            })
    80	    }
    81	
    82	    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    83	        val notification = when (intent?.action) {
    84	            startAction -> {
    85	                onStart()
    86	            }
    87	            replyAction -> {
    88	                val code = RemoteInput.getResultsFromIntent(intent)?.getCharSequence(remoteInputResultKey) ?: ""
    89	                val port = intent.getIntExtra(portKey, -1)
    90	                if (port != -1) {
    91	                    onInput(code.toString(), port)
    92	                } else {
    93	                    onStart()
    94	                }
    95	            }
    96	            stopAction -> {
    97	                stopForeground(STOP_FOREGROUND_REMOVE)
    98	                stopSelf()
    99	                null
   100	            }
   101	            else -> {
   102	                return START_NOT_STICKY
   103	            }
   104	        }
   105	        if (notification != null) {
   106	            try {
   107	                startForeground(notificationId, notification,
   108	                    ServiceInfo.FOREGROUND_SERVICE_TYPE_MANIFEST)
   109	            } catch (e: Throwable) {
   110	                Log.e(tag, "startForeground failed", e)
   111	
   112	                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
   113	                    && e is ForegroundServiceStartNotAllowedException) {
   114	                    getSystemService(NotificationManager::class.java).notify(notificationId, notification)
   115	                }
   116	            }
   117	        }
   118	        return START_REDELIVER_INTENT
   119	    }
   120	
   121	    private fun startSearch() {
   122	        if (started) return
   123	        started = true
   124	        adbMdns = AdbMdns(this, AdbMdns.TLS_PAIRING, observer).apply { start() }
   125	    }
   126	
   127	    private fun stopSearch() {
   128	        if (!started) return
   129	        started = false
   130	        adbMdns?.stop()
   131	    }
   132	
   133	    override fun onDestroy() {
   134	        super.onDestroy()
   135	        stopSearch()
   136	    }
   137	
   138	    private fun onStart(): Notification {
   139	        startSearch()
   140	        return searchingNotification
   141	    }
   142	
   143	    private fun onInput(code: String, port: Int): Notification {
   144	        GlobalScope.launch(Dispatchers.IO) {
   145	            val host = "127.0.0.1"
   146	
   147	            val key = try {
   148	                moe.shizuku.manager.adb.ManagerAdbIdentity.key
   149	            } catch (e: Throwable) {
   150	                e.printStackTrace()
   151	                return@launch
   152	            }
   153	
   154	            AdbPairingClient(host, port, code, key).runCatching {
   155	                start()
   156	            }.onFailure {
   157	                handleResult(false, it)
   158	            }.onSuccess {
   159	                handleResult(it, null)
   160	            }
   161	        }
   162	
   163	        return workingNotification
   164	    }
   165	
   166	    private fun handleResult(success: Boolean, exception: Throwable?) {
   167	        stopForeground(STOP_FOREGROUND_REMOVE)
   168	
   169	        val title: String
   170	        val text: String?
   171	
   172	        if (success) {
   173	            Log.i(tag, "Pair succeed")
   174	
   175	            title = getString(R.string.notification_adb_pairing_succeed_title)
   176	            text = getString(R.string.notification_adb_pairing_succeed_text)
   177	
   178	            stopSearch()
   179	        } else {
   180	            title = getString(R.string.notification_adb_pairing_failed_title)
   181	
   182	            text = when (exception) {
   183	                is ConnectException -> {
   184	                    getString(R.string.cannot_connect_port)
   185	                }
   186	                is AdbInvalidPairingCodeException -> {
   187	                    getString(R.string.paring_code_is_wrong)
   188	                }
   189	                is AdbKeyException -> {
   190	                    getString(R.string.adb_error_key_store)
   191	                }
   192	                else -> {
   193	                    exception?.let { Log.getStackTraceString(it) }
   194	                }
   195	            }
   196	
   197	            if (exception != null) {
   198	                Log.w(tag, "Pair failed", exception)
   199	            } else {
   200	                Log.w(tag, "Pair failed")
   201	            }
   202	        }
   203	
   204	        getSystemService(NotificationManager::class.java).notify(
   205	            notificationId,
   206	            Notification.Builder(this, notificationChannel)
   207	                .setColor(getColor(R.color.notification))
   208	                .setSmallIcon(R.drawable.ic_system_icon)
   209	                .setContentTitle(title)
   210	                .setContentText(text)
   211	                /*.apply {
   212	                    if (!success) {
   213	                        addAction(retryNotificationAction)
   214	                    }
   215	                }*/
   216	                .build()
   217	        )
   218	        stopSelf()
   219	    }
   220	
   221	    private val stopNotificationAction by unsafeLazy {
   222	        val pendingIntent = PendingIntent.getService(
   223	            this,
   224	            stopRequestId,
   225	            stopIntent(this),
   226	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   227	                PendingIntent.FLAG_IMMUTABLE
   228	            else
   229	                0
   230	        )
   231	
   232	        Notification.Action.Builder(
   233	            null,
   234	            getString(R.string.notification_adb_pairing_stop_searching),
   235	            pendingIntent
   236	        )
   237	            .build()
   238	    }
   239	
   240	    private val retryNotificationAction by unsafeLazy {
   241	        val pendingIntent = PendingIntent.getService(
   242	            this,
   243	            retryRequestId,
   244	            startIntent(this),
   245	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   246	                PendingIntent.FLAG_IMMUTABLE
   247	            else
   248	                0
   249	        )
   250	
   251	        Notification.Action.Builder(
   252	            null,
   253	            getString(R.string.notification_adb_pairing_retry),
   254	            pendingIntent
   255	        )
   256	            .build()
   257	    }
   258	
   259	    private val replyNotificationAction by unsafeLazy {
   260	        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
   261	            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
   262	            build()
   263	        }
   264	
   265	        val pendingIntent = PendingIntent.getForegroundService(
   266	            this,
   267	            replyRequestId,
   268	            replyIntent(this, -1),
   269	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   270	                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
   271	            else
   272	                PendingIntent.FLAG_UPDATE_CURRENT
   273	        )
   274	
   275	        Notification.Action.Builder(
   276	            null,
   277	            getString(R.string.notification_adb_pairing_input_paring_code),
   278	            pendingIntent
   279	        )
   280	            .addRemoteInput(remoteInput)
   281	            .build()
   282	    }
   283	
   284	    private fun replyNotificationAction(port: Int): Notification.Action {
   285	        // Ensure pending intent is created
   286	        val action = replyNotificationAction
   287	
   288	        PendingIntent.getForegroundService(
   289	            this,
   290	            replyRequestId,
   291	            replyIntent(this, port),
   292	            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S)
   293	                PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
   294	            else
   295	                PendingIntent.FLAG_UPDATE_CURRENT
   296	        )
   297	
   298	        return action
   299	    }
   300	
   301	    private val searchingNotification by unsafeLazy {
   302	        Notification.Builder(this, notificationChannel)
   303	            .setColor(getColor(R.color.notification))
   304	            .setSmallIcon(R.drawable.ic_system_icon)
   305	            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
   306	            .addAction(stopNotificationAction)
   307	            .build()
   308	    }
   309	
   310	    private fun createInputNotification(port: Int): Notification {
   311	        return Notification.Builder(this, notificationChannel)
   312	            .setColor(getColor(R.color.notification))
   313	            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
   314	            .setSmallIcon(R.drawable.ic_system_icon)
   315	            .addAction(replyNotificationAction(port))
   316	            .build()
   317	    }
   318	
   319	    private val workingNotification by unsafeLazy {
   320	        Notification.Builder(this, notificationChannel)
   321	            .setColor(getColor(R.color.notification))
   322	            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))
   323	            .setSmallIcon(R.drawable.ic_system_icon)
   324	            .build()
   325	    }
   326	
   327	    override fun onBind(intent: Intent?): IBinder? {
   328	        return null
   329	    }
   330	}


========== manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt ==========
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
   104	        Log.d(TAG, privateKey.toString())
   105	    }
   106	
   107	    val adbPublicKey: ByteArray by unsafeLazy {
   108	        AdbPublicKeyEncoder.encode(publicKey, name)
   109	    }
   110	
   111	    private fun getOrCreateEncryptionKey(): Key {
   112	        val hasStoredIdentity = adbKeyStore.get() != null
   113	        val storedMode = adbKeyStore.getString(ENCRYPTION_MODE_KEY)
   114	
   115	        if (storedMode == MODE_KEYSTORE) {
   116	            return getAndroidKeystoreKey(createIfMissing = !hasStoredIdentity)
   117	        }
   118	        if (storedMode == MODE_SOFTWARE) {
   119	            return getSoftwareEncryptionKey(hasStoredIdentity)
   120	        }
   121	        if (storedMode != null) {
   122	            throw GeneralSecurityException("Unknown stored ADB encryption mode")
   123	        }
   124	
   125	        // Legacy Manager identities used this alias. Require the original
   126	        // key; never generate a replacement for existing ciphertext.
   127	        if (hasStoredIdentity) {
   128	            val key = getAndroidKeystoreKey(createIfMissing = false)
   129	            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
   130	            return key
   131	        }
   132	
   133	        // Only a new identity may fall back to software encryption.
   134	        val key = try {
   135	            getAndroidKeystoreKey(createIfMissing = true)
   136	        } catch (exception: Exception) {
   137	            adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_SOFTWARE)
   138	            return getSoftwareEncryptionKey(hasStoredIdentity = false)
   139	        }
   140	
   141	        // Do not turn a metadata persistence failure into a software fallback.
   142	        adbKeyStore.putString(ENCRYPTION_MODE_KEY, MODE_KEYSTORE)
   143	        return key
   144	    }
   145	
   146	    private fun getAndroidKeystoreKey(createIfMissing: Boolean): Key {
   147	        val keyStore = KeyStore.getInstance(ANDROID_KEYSTORE)
   148	        keyStore.load(null)
   149	
   150	        val existing = keyStore.getKey(ENCRYPTION_KEY_ALIAS, null)
   151	        if (existing != null) {
   152	            if (existing !is javax.crypto.SecretKey) {
   153	                throw GeneralSecurityException("ADB encryption alias is not an AES secret key")
   154	            }
   155	            return existing
   156	        }
   157	
   158	        if (!createIfMissing) {
   159	            throw GeneralSecurityException(
   160	                "Android Keystore ADB encryption key is missing; refusing to replace the stored identity"
   161	            )
   162	        }
   163	
   164	        val parameterSpec = KeyGenParameterSpec.Builder(
   165	            ENCRYPTION_KEY_ALIAS,
   166	            KeyProperties.PURPOSE_DECRYPT or KeyProperties.PURPOSE_ENCRYPT
   167	        )
   168	            .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
   169	            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
   170	            .setKeySize(256)
   171	            .build()
   172	        val keyGenerator = KeyGenerator.getInstance(
   173	            KeyProperties.KEY_ALGORITHM_AES,
   174	            ANDROID_KEYSTORE
   175	        )
   176	        keyGenerator.init(parameterSpec)
   177	        return keyGenerator.generateKey()
   178	    }
   179	
   180	    private fun getSoftwareEncryptionKey(hasStoredIdentity: Boolean): Key {
   181	        val encoded = adbKeyStore.getString(SOFTWARE_ENCRYPTION_KEY)
   182	        if (encoded != null) {
   183	            val bytes = try {
   184	                Base64.decode(encoded, Base64.NO_WRAP)
   185	            } catch (exception: IllegalArgumentException) {
   186	                throw GeneralSecurityException("Stored software ADB encryption key is invalid", exception)
   187	            }
   188	            if (bytes.size != 32) {
   189	                bytes.fill(0)
   190	                throw GeneralSecurityException("Stored software ADB encryption key has an invalid size")
   191	            }
   192	            return try {
   193	                SecretKeySpec(bytes, "AES")
   194	            } finally {
   195	                bytes.fill(0)
   196	            }
   197	        }
   198	
   199	        if (hasStoredIdentity) {
   200	            throw GeneralSecurityException(
   201	                "Software ADB encryption key is missing; refusing to replace the stored identity"
   202	            )
   203	        }
   204	
   205	        val bytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
   206	        try {
   207	            adbKeyStore.putString(
   208	                SOFTWARE_ENCRYPTION_KEY,
   209	                Base64.encodeToString(bytes, Base64.NO_WRAP)
   210	            )
   211	            return SecretKeySpec(bytes, "AES")
   212	        } finally {
   213	            bytes.fill(0)
   214	        }
   215	    }
   216	
   217	    private fun encrypt(plaintext: ByteArray, aad: ByteArray?): ByteArray? {
   218	        if (plaintext.size > Int.MAX_VALUE - IV_SIZE_IN_BYTES - TAG_SIZE_IN_BYTES) {
   219	            return null
   220	        }
   221	        val ciphertext = ByteArray(IV_SIZE_IN_BYTES + plaintext.size + TAG_SIZE_IN_BYTES)
   222	        val cipher = Cipher.getInstance(TRANSFORMATION)
   223	        cipher.init(Cipher.ENCRYPT_MODE, encryptionKey)
   224	        cipher.updateAAD(aad)
   225	        cipher.doFinal(plaintext, 0, plaintext.size, ciphertext, IV_SIZE_IN_BYTES)
   226	        System.arraycopy(cipher.iv, 0, ciphertext, 0, IV_SIZE_IN_BYTES)
   227	        return ciphertext
   228	    }
   229	
   230	    private fun decrypt(ciphertext: ByteArray, aad: ByteArray?): ByteArray? {
   231	        if (ciphertext.size < IV_SIZE_IN_BYTES + TAG_SIZE_IN_BYTES) {
   232	            return null
   233	        }
   234	        val params = GCMParameterSpec(8 * TAG_SIZE_IN_BYTES, ciphertext, 0, IV_SIZE_IN_BYTES)
   235	        val cipher = Cipher.getInstance(TRANSFORMATION)
   236	        cipher.init(Cipher.DECRYPT_MODE, encryptionKey, params)
   237	        cipher.updateAAD(aad)
   238	        return cipher.doFinal(ciphertext, IV_SIZE_IN_BYTES, ciphertext.size - IV_SIZE_IN_BYTES)
   239	    }
   240	
   241	    private fun getOrCreatePrivateKey(): RSAPrivateKey {
   242	        var privateKey: RSAPrivateKey? = null
   243	
   244	        val aad = ByteArray(16)
   245	        "adbkey".toByteArray().copyInto(aad)
   246	
   247	        val ciphertext = adbKeyStore.get()
   248	        if (ciphertext != null) {
   249	            val plaintext = decrypt(ciphertext, aad)
   250	                ?: throw GeneralSecurityException("Stored ADB identity ciphertext is invalid")
   251	            try {
   252	                val keyFactory = KeyFactory.getInstance("RSA")
   253	                return keyFactory.generatePrivate(
   254	                    PKCS8EncodedKeySpec(plaintext)
   255	                ) as RSAPrivateKey
   256	            } catch (exception: Exception) {
   257	                throw GeneralSecurityException(
   258	                    "Stored ADB identity cannot be recovered; refusing to replace it",
   259	                    exception
   260	                )
   261	            } finally {
   262	                plaintext.fill(0)
   263	            }
   264	        }
   265	
   266	        val keyPairGenerator = KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_RSA)
   267	        keyPairGenerator.initialize(RSAKeyGenParameterSpec(2048, RSAKeyGenParameterSpec.F4))
   268	        val generated = keyPairGenerator.generateKeyPair()
   269	        val createdPrivateKey = generated.private as RSAPrivateKey
   270	        val encodedPrivateKey = createdPrivateKey.encoded
   271	        try {
   272	            val encrypted = encrypt(encodedPrivateKey, aad)
   273	                ?: throw GeneralSecurityException("Unable to encrypt the new ADB identity")
   274	            adbKeyStore.put(encrypted)
   275	        } finally {
   276	            encodedPrivateKey.fill(0)
   277	        }
   278	        return createdPrivateKey
   279	    }
   280	
   281	    override fun signToken(token: ByteArray): ByteArray = sign(token)
   282	
   283	    override fun publicKeyForAuthentication(): ByteArray = adbPublicKey
   284	
   285	    fun sign(data: ByteArray?): ByteArray {
   286	        val cipher = Cipher.getInstance("RSA/ECB/NoPadding")
   287	        cipher.init(Cipher.ENCRYPT_MODE, privateKey)
   288	        cipher.update(PADDING)
   289	        return cipher.doFinal(data)
   290	    }
   291	
   292	    private val keyManager
   293	        get() = object : X509ExtendedKeyManager() {
   294	            private val alias = "key"
   295	
   296	            override fun chooseClientAlias(keyTypes: Array<out String>, issuers: Array<out Principal>?, socket: Socket?): String? {
   297	                Log.d(TAG, "chooseClientAlias: keyType=${keyTypes.contentToString()}, issuers=${issuers?.contentToString()}")
   298	                for (keyType in keyTypes) {
   299	                    if (keyType == "RSA") return alias
   300	                }
   301	                return null
   302	            }
   303	
   304	            override fun getCertificateChain(alias: String?): Array<X509Certificate>? {
   305	                Log.d(TAG, "getCertificateChain: alias=$alias")
   306	                return if (alias == this.alias) arrayOf(certificate) else null
   307	            }
   308	
   309	            override fun getPrivateKey(alias: String?): PrivateKey? {
   310	                Log.d(TAG, "getPrivateKey: alias=$alias")
   311	                return if (alias == this.alias) privateKey else null
   312	            }
   313	
   314	            override fun getClientAliases(keyType: String?, issuers: Array<out Principal>?): Array<String>? {
   315	                return null
   316	            }
   317	
   318	            override fun getServerAliases(keyType: String, issuers: Array<out Principal>?): Array<String>? {
   319	                return null
   320	            }
   321	
   322	            override fun chooseServerAlias(keyType: String, issuers: Array<out Principal>?, socket: Socket?): String? {
   323	                return null
   324	            }
   325	        }
   326	
   327	
   328	    private val trustManager
   329	        get() =
   330	            @RequiresApi(Build.VERSION_CODES.R)
   331	            object : X509ExtendedTrustManager() {
   332	
   333	                @SuppressLint("TrustAllX509TrustManager")
   334	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
   335	                }
   336	
   337	                @SuppressLint("TrustAllX509TrustManager")
   338	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
   339	                }
   340	
   341	                @SuppressLint("TrustAllX509TrustManager")
   342	                override fun checkClientTrusted(chain: Array<out X509Certificate>?, authType: String?) {
   343	                }
   344	
   345	                @SuppressLint("TrustAllX509TrustManager")
   346	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, socket: Socket?) {
   347	                }
   348	
   349	                @SuppressLint("TrustAllX509TrustManager")
   350	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?, engine: SSLEngine?) {
   351	                }
   352	
   353	                @SuppressLint("TrustAllX509TrustManager")
   354	                override fun checkServerTrusted(chain: Array<out X509Certificate>?, authType: String?) {
   355	                }
   356	
   357	                override fun getAcceptedIssuers(): Array<X509Certificate> {
   358	                    return emptyArray()
   359	                }
   360	            }
   361	
   362	    @delegate:RequiresApi(Build.VERSION_CODES.R)
   363	    val sslContext: SSLContext by unsafeLazy {
   364	        val sslContext = SSLContext.getInstance("TLSv1.3")
   365	        sslContext.init(arrayOf(keyManager), arrayOf(trustManager), SecureRandom())
   366	        sslContext
   367	    }
   368	
   369	    @RequiresApi(Build.VERSION_CODES.R)
   370	    override fun getTlsContext(): SSLContext = sslContext
   371	}
   372	
   373	interface AdbKeyStore {
   374	
   375	    fun put(bytes: ByteArray)
   376	
   377	    fun get(): ByteArray?
   378	
   379	    fun getString(key: String): String?
   380	
   381	    fun putString(key: String, value: String)
   382	}
   383	
   384	class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
   385	
   386	    private val preferenceKey = "adbkey"
   387	
   388	    override fun put(bytes: ByteArray) {
   389	        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
   390	        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
   391	            throw IllegalStateException("Unable to persist encrypted ADB identity")
   392	        }
   393	    }
   394	
   395	    override fun get(): ByteArray? {
   396	        if (!preference.contains(preferenceKey)) return null
   397	        val encoded = preference.getString(preferenceKey, null)
   398	            ?: throw GeneralSecurityException("Stored ADB identity is invalid")
   399	        return Base64.decode(encoded, Base64.NO_WRAP)
   400	    }
   401	
   402	    override fun getString(key: String): String? = preference.getString(key, null)
   403	
   404	    override fun putString(key: String, value: String) {
   405	        if (!preference.edit().putString(key, value).commit()) {
   406	            throw IllegalStateException("Unable to persist ADB identity metadata")
   407	        }
   408	    }
   409	}


========== manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt ==========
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


========== manager/src/main/java/moe/shizuku/manager/model/ServiceStatus.kt ==========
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


========== manager/src/main/res/layout/home_start_wireless_adb.xml ==========
     1	<?xml version="1.0" encoding="utf-8"?>
     2	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
     3	    xmlns:app="http://schemas.android.com/apk/res-auto"
     4	    xmlns:tools="http://schemas.android.com/tools"
     5	    style="?homeCardStyle"
     6	    android:layout_width="match_parent"
     7	    android:layout_height="wrap_content"
     8	    android:orientation="vertical">
     9	
    10	    <LinearLayout
    11	        android:layout_width="match_parent"
    12	        android:layout_height="wrap_content"
    13	        android:gravity="center_vertical"
    14	        android:orientation="horizontal">
    15	
    16	        <ImageView
    17	            android:id="@android:id/icon"
    18	            style="@style/CardIcon"
    19	            android:duplicateParentState="true"
    20	            android:importantForAccessibility="no"
    21	            android:src="@drawable/ic_wadb_24" />
    22	
    23	        <TextView
    24	            style="@style/CardTitle"
    25	            android:layout_width="0dp"
    26	            android:layout_height="wrap_content"
    27	            android:layout_marginStart="@dimen/home_icon_padding"
    28	            android:layout_weight="1"
    29	            android:text="@string/home_wireless_adb_title" />
    30	
    31	    </LinearLayout>
    32	
    33	    <TextView
    34	        android:id="@android:id/text1"
    35	        style="@style/CardContent"
    36	        android:layout_width="match_parent"
    37	        android:layout_height="wrap_content"
    38	        android:layout_marginTop="24dp"
    39	        android:layout_marginBottom="24dp"
    40	        tools:text="@string/home_adb_description" />
    41	
    42	    <com.google.android.material.button.MaterialButton
    43	        android:id="@android:id/button3"
    44	        style="@style/CardButton"
    45	        android:text="@string/home_wireless_adb_view_guide_button"
    46	        app:icon="@drawable/ic_outline_open_in_new_24" />
    47	
    48	    <com.google.android.material.button.MaterialButton
    49	        android:id="@android:id/button2"
    50	        style="@style/CardButton"
    51	        android:text="@string/adb_pairing"
    52	        app:icon="@drawable/ic_baseline_link_24" />
    53	
    54	    <com.google.android.material.button.MaterialButton
    55	        android:id="@android:id/button1"
    56	        style="@style/CardButton"
    57	        android:text="@string/home_root_button_start"
    58	        app:icon="@drawable/ic_server_start_24dp" />
    59	
    60	</LinearLayout>


========== manager/src/main/res/layout/home_start_root.xml ==========
     1	<?xml version="1.0" encoding="utf-8"?>
     2	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
     3	    xmlns:app="http://schemas.android.com/apk/res-auto"
     4	    xmlns:tools="http://schemas.android.com/tools"
     5	    style="?homeCardStyle"
     6	    android:layout_width="match_parent"
     7	    android:layout_height="wrap_content"
     8	    android:orientation="vertical">
     9	
    10	    <LinearLayout
    11	        android:layout_width="match_parent"
    12	        android:layout_height="wrap_content"
    13	        android:gravity="center_vertical"
    14	        android:orientation="horizontal">
    15	
    16	        <ImageView
    17	            android:id="@android:id/icon"
    18	            style="@style/CardIcon"
    19	            android:duplicateParentState="true"
    20	            android:importantForAccessibility="no"
    21	            android:src="@drawable/ic_root_24dp" />
    22	
    23	        <TextView
    24	            android:id="@android:id/title"
    25	            style="@style/CardTitle"
    26	            android:layout_width="0dp"
    27	            android:layout_height="wrap_content"
    28	            android:layout_marginStart="@dimen/home_icon_padding"
    29	            android:layout_weight="1"
    30	            android:text="@string/home_root_title" />
    31	
    32	    </LinearLayout>
    33	
    34	    <TextView
    35	        android:id="@android:id/text1"
    36	        style="@style/CardContent"
    37	        android:layout_width="match_parent"
    38	        android:layout_height="wrap_content"
    39	        android:layout_marginTop="24dp"
    40	        android:layout_marginBottom="24dp"
    41	        tools:text="@string/home_root_description" />
    42	
    43	    <com.google.android.material.button.MaterialButton
    44	        android:id="@android:id/button1"
    45	        style="@style/CardButton"
    46	        android:enabled="false"
    47	        android:text="@string/home_root_button_start"
    48	        app:icon="@drawable/ic_server_start_24dp" />
    49	
    50	    <com.google.android.material.button.MaterialButton
    51	        android:id="@android:id/button2"
    52	        style="@style/CardButton"
    53	        android:enabled="false"
    54	        android:text="@string/home_root_button_restart"
    55	        android:visibility="gone"
    56	        app:icon="@drawable/ic_server_restart"
    57	        tools:visibility="visible" />
    58	
    59	</LinearLayout>


========== manager/src/main/res/menu/main.xml ==========
     1	<?xml version="1.0" encoding="utf-8"?>
     2	<menu xmlns:android="http://schemas.android.com/apk/res/android">
     3	
     4	    <item
     5	        android:id="@+id/action_settings"
     6	        android:icon="@drawable/ic_action_settings_24dp"
     7	        android:title="@string/settings_title"
     8	        android:showAsAction="ifRoom"/>
     9	
    10	    <item
    11	        android:id="@+id/action_stop"
    12	        android:title="@string/action_stop"
    13	        android:showAsAction="never"/>
    14	
    15	    <item
    16	        android:id="@+id/action_about"
    17	        android:title="@string/action_about"
    18	        android:showAsAction="never"/>
    19	
    20	
    21	    <item
    22	        android:id="@+id/action_network_start"
    23	        android:title="@string/experimental_network_start_menu"
    24	        android:showAsAction="never"/>
    25	</menu>


========== manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.content.Context
     4	import android.util.Log
     5	import com.google.android.material.dialog.MaterialAlertDialogBuilder
     6	import dev.dspaula.ext.app.ExtAppComposition
     7	import moe.shizuku.manager.R
     8	import rikka.shizuku.Shizuku
     9	
    10	/**
    11	 * Shared manual-stop flow for the home card and the options menu.
    12	 */
    13	object ShizukuStopAction {
    14	
    15	    private const val TAG = "ShizukuStopAction"
    16	
    17	    fun show(context: Context) {
    18	        if (!Shizuku.pingBinder()) return
    19	
    20	        MaterialAlertDialogBuilder(context)
    21	            .setMessage(R.string.dialog_stop_message)
    22	            .setPositiveButton(android.R.string.ok) { _, _ ->
    23	                stop(context)
    24	            }
    25	            .setNegativeButton(android.R.string.cancel, null)
    26	            .show()
    27	    }
    28	
    29	    private fun stop(context: Context) {
    30	        val controller = ExtAppComposition.getInstance(context).getAutostartController()
    31	
    32	        try {
    33	            // Persist suppression before asking the running server to exit.
    34	            controller.onManualStop(System.currentTimeMillis())
    35	        } catch (e: Throwable) {
    36	            Log.e(TAG, "Could not record the manual-stop request", e)
    37	            return
    38	        }
    39	
    40	        try {
    41	            Shizuku.exit()
    42	        } catch (e: Throwable) {
    43	            // Roll back only the manual-stop marker after a synchronous failure.
    44	            try {
    45	                controller.onManualStopRequestFailed()
    46	            } catch (rollbackError: Throwable) {
    47	                e.addSuppressed(rollbackError)
    48	            }
    49	            Log.e(TAG, "Shizuku exit request failed", e)
    50	        }
    51	    }
    52	}


========== manager/src/main/java/moe/shizuku/manager/home/StopShizukuViewHolder.kt ==========
     1	package moe.shizuku.manager.home
     2	
     3	import android.view.LayoutInflater
     4	import android.view.View
     5	import android.view.ViewGroup
     6	import moe.shizuku.manager.databinding.HomeItemContainerBinding
     7	import moe.shizuku.manager.databinding.HomeStopBinding
     8	import rikka.recyclerview.BaseViewHolder
     9	import rikka.recyclerview.BaseViewHolder.Creator
    10	
    11	class StopShizukuViewHolder(binding: HomeStopBinding, root: View) :
    12	    BaseViewHolder<Any?>(root) {
    13	
    14	    companion object {
    15	        val CREATOR = Creator<Any> { inflater: LayoutInflater, parent: ViewGroup? ->
    16	            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
    17	            val inner = HomeStopBinding.inflate(inflater, outer.root, true)
    18	            StopShizukuViewHolder(inner, outer.root)
    19	        }
    20	    }
    21	
    22	    init {
    23	        binding.button1.setOnClickListener { view ->
    24	            ShizukuStopAction.show(view.context)
    25	        }
    26	    }
    27	}


========== REFERENCIAS DE EMPAREJAMIENTO Y ESTADO ==========
manager/src/main/res/values-es/strings.xml
19:    <string name="adb_pairing">Emparejar</string>
37:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
38:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
39:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
42:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
43:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
49:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
50:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
51:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
52:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
53:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
54:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
55:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
63:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
66:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
67:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
68:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
69:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
97:    <string name="notification_adb_pairing_retry">Reintentar</string>
98:    <string name="notification_adb_pairing_failed_title">Fallo de emparejamiento</string>
99:    <string name="notification_adb_pairing_succeed_text">Puede iniciar el servicio Shizuku ahora.</string>
100:    <string name="notification_adb_pairing_succeed_title">Emparejado completo</string>
101:    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
102:    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
103:    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
104:    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
105:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
106:    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
113:    <string name="action_stop">Detener Shizuku</string>

manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
128:        const val TLS_PAIRING = "_adb-tls-pairing._tcp"

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
25:        const val notificationChannel = "adb_pairing"
73:                getString(R.string.notification_channel_adb_pairing),
173:            Log.i(tag, "Pair succeed")
175:            title = getString(R.string.notification_adb_pairing_succeed_title)
176:            text = getString(R.string.notification_adb_pairing_succeed_text)
180:            title = getString(R.string.notification_adb_pairing_failed_title)
234:            getString(R.string.notification_adb_pairing_stop_searching),
253:            getString(R.string.notification_adb_pairing_retry),
261:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
277:            getString(R.string.notification_adb_pairing_input_paring_code),
305:            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
313:            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
322:            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
179:    private lateinit var pairingContext: PairingContext
221:        val pairingContext = PairingContext.create(passwordBytes)
222:        checkNotNull(pairingContext) { "Unable to create PairingContext." }
223:        this.pairingContext = pairingContext
247:        val msg = pairingContext.msg
259:        if (!pairingContext.initCipher(theirMessage)) return false
267:        val outbuf = pairingContext.encrypt(buf.array()) ?: return false
278:        val decrypted = pairingContext.decrypt(theirMessage) ?: throw AdbInvalidPairingCodeException()
303:            pairingContext.destroy()

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
252:        menu.findItem(R.id.action_stop)?.isVisible = Shizuku.pingBinder()
279:            R.id.action_stop -> {

manager/src/main/res/values/strings.xml
34:    <string name="adb_pairing">Pairing</string>
35:    <string name="dialog_adb_pairing_title">Pair with device</string>
36:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
37:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
41:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
42:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
43:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
45:    <string name="adb_pair_required">Please go through the pairing step first.</string>
48:    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
49:    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
50:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
51:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
52:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
53:    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
54:    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
55:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
56:    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
57:    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
58:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
123:    <string name="action_stop">Stop Shizuku</string>
132:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
133:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
134:    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
135:    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
136:    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
137:    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
138:    <string name="notification_adb_pairing_succeed_title">Pairing successful</string>
139:    <string name="notification_adb_pairing_succeed_text">You can start Shizuku service now.</string>
140:    <string name="notification_adb_pairing_failed_title">Pairing failed</string>
141:    <string name="notification_adb_pairing_retry">Retry</string>

manager/src/main/java/moe/shizuku/manager/home/AdbPermissionLimitedViewHolder.kt
24:        binding.button1.setOnClickListener { v: View -> CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_PERMISSION.get()) }

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
29:class StartWirelessAdbViewHolder(binding: HomeStartWirelessAdbBinding, root: View) :
36:            StartWirelessAdbViewHolder(inner, outer.root)
41:        binding.button1.setOnClickListener { v: View ->
42:            onAdbClicked(v.context)
49:            binding.button2.setOnClickListener { v: View ->
58:            binding.button2.isVisible = false
67:    private fun onAdbClicked(context: Context) {
91:            // pairing dialog can be displayed simultaneously with Shizuku.

manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
34:            controller.onManualStop(System.currentTimeMillis())
45:                controller.onManualStopRequestFailed()

manager/src/main/java/moe/shizuku/manager/home/StopShizukuViewHolder.kt
23:        binding.button1.setOnClickListener { view ->

manager/src/main/java/moe/shizuku/manager/home/StartAdbViewHolder.kt
32:        binding.button1.setOnClickListener { v: View ->

manager/src/main/java/moe/shizuku/manager/home/StartRootViewHolder.kt
31:    private inline val start get() = binding.button1
32:    private inline val restart get() = binding.button2

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
30:        private const val ID_STOP = 8L
64:            addItem(StopShizukuViewHolder.CREATOR, null, ID_STOP)
73:                addItem(StartWirelessAdbViewHolder.CREATOR, null, ID_START_WADB)

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
45:            setTitle(R.string.dialog_adb_pairing_title)
58:        binding.pairingCode.editText!!.doAfterTextChanged {
59:            binding.pairingCode.error = null
62:        binding.pairingCode.error = null
89:            val password = binding.pairingCode.editText!!.text.toString()
96:                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
98:                binding.pairingCode.isVisible = false
103:                dialog.setTitle(R.string.dialog_adb_pairing_title)
105:                binding.pairingCode.isVisible = true
124:            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
126:            dialog?.setTitle(R.string.dialog_adb_pairing_title)
138:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
    ~/An/Shizuku_Molules    ext-experimental !20 ?12     
