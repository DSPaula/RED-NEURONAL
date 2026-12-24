❯ >....                                                                                                

echo
echo "===== ARCHIVOS MODIFICADOS RELACIONADOS CON AUTORIZACIÓN ====="
git diff --name-only | grep -iE 'author|permission|application|shizuku|binder|package' || true

echo
echo "===== IMPLEMENTACIÓN DE AUTORIZACIONES ====="
rg -n -C 5 \
  'getFlagsForUid|updateFlagsForUid|checkPermission|granted\(|fun grant|fun revoke|FLAG_ALLOWED|MASK_PERMISSION' \
  manager/src api/src server/src ext/ \
  --glob '!**/build/**' 2>/dev/null

echo
echo "===== CONTADOR Y REFRESCO DE LA LISTA ====="
rg -n -C 4 \
  'authorized|authorised|granted|AuthorizationManager|getPackages\(|onResume|onStart|notifyDataSetChanged|refresh' \
  manager/src ext/ \
  --glob '!**/build/**' 2>/dev/null
===== ESTADO DEL REPOSITORIO =====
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

===== ARCHIVOS MODIFICADOS RELACIONADOS CON AUTORIZACIÓN =====
api/api/src/main/java/rikka/shizuku/Shizuku.java
manager/src/main/java/moe/shizuku/manager/ShizukuApplication.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
manager/src/main/java/moe/shizuku/manager/model/ServiceStatus.kt
manager/src/main/java/moe/shizuku/manager/receiver/BootCompleteReceiver.kt
manager/src/main/java/moe/shizuku/manager/settings/SettingsFragment.kt
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt

===== IMPLEMENTACIÓN DE AUTORIZACIONES =====
manager/src/main/java/moe/shizuku/manager/management/AppsViewModel.kt
36-            try {
37-                val list: MutableList<PackageInfo> = ArrayList()
38-                var count = 0
39-                for (pi in AuthorizationManager.getPackages()) {
40-                    list.add(pi)
41:                    if (AuthorizationManager.granted(pi.packageName, pi.applicationInfo!!.uid)) count++
42-                }
43-                if (!onlyCount) _packages.postValue(Resource.success(list))
44-                _grantedCount.postValue(Resource.success(count))
45-            } catch (e: CancellationException) {
46-

manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
77-        /*
78-         * This remote system API check is diagnostic. Its failure must not
79-         * hide a live Shizuku Binder from the home screen.
80-         */
81-        try {
82:            ShizukuSystemApis.checkPermission(
83-                Manifest.permission.API_V23,
84-                BuildConfig.APPLICATION_ID,
85-                0
86-            )
87-        } catch (tr: Throwable) {
88:            LOGGER.w(tr, "checkPermission")
89-        }
90-
91-        // The Binder may have died while the metadata was being collected.
92-        return if (Shizuku.pingBinder()) {
93-            ServiceStatus(uid, apiVersion, patchVersion, seContext, permissionTest)

manager/src/main/java/moe/shizuku/manager/management/AppViewHolder.kt
49-    private var loadIconJob: Job? = null
50-
51-    override fun onClick(v: View) {
52-        val context = v.context
53-        try {
54:            if (AuthorizationManager.granted(packageName, uid)) {
55-                AuthorizationManager.revoke(packageName, uid)
56-            } else {
57-                AuthorizationManager.grant(packageName, uid)
58-            }
59-        } catch (e: SecurityException) {
--
89-            "${ai.loadLabel(pm)} - ${userInfo.name} ($userId)"
90-        } else {
91-            ai.loadLabel(pm)
92-        }
93-        pkg.text = ai.packageName
94:        switchWidget.isChecked = AuthorizationManager.granted(packageName, uid)
95-        root.visibility = if (ai.metaData != null && ai.metaData.getBoolean("moe.shizuku.client.V3_REQUIRES_ROOT")) View.VISIBLE else View.GONE
96-
97-        loadIconJob = AppIconCache.loadIconBitmapAsync(context, ai, ai.uid / 100000, icon)
98-    }
99-
100-    override fun onBind(payloads: List<Any>) {
101:        switchWidget.isChecked = AuthorizationManager.granted(packageName, uid)
102-    }
103-
104-    override fun onRecycle() {
105-        if (loadIconJob?.isActive == true) {
106-            loadIconJob?.cancel()

manager/src/main/java/moe/shizuku/manager/utils/ShizukuSystemApis.kt
68-        } catch (tr: RemoteException) {
69-            throw RuntimeException(tr.message, tr)
70-        }
71-    }
72-
73:    fun checkPermission(permName: String, pkgName: String, userId: Int): Int {
74-        return if (!Shizuku.pingBinder()) {
75-            PackageManager.PERMISSION_DENIED
76-        } else try {
77:            PermissionManagerApis.checkPermission(permName, pkgName, userId)
78-        } catch (tr: RemoteException) {
79-            throw RuntimeException(tr.message, tr)
80-        }
81-    }
82-
83:    fun grantRuntimePermission(packageName: String, permissionName: String, userId: Int) {
84-        if (!Shizuku.pingBinder()) {
85-            return
86-        }
87-        try {
88-            PermissionManagerApis.grantRuntimePermission(packageName, permissionName, userId)
89-        } catch (tr: RemoteException) {
90-            throw RuntimeException(tr.message, tr)
91-        }
92-    }
93-
94:    fun revokeRuntimePermission(packageName: String, permissionName: String, userId: Int) {
95-        if (!Shizuku.pingBinder()) {
96-            return
97-        }
98-        try {
99-            PermissionManagerApis.revokeRuntimePermission(packageName, permissionName, userId)

manager/src/main/java/moe/shizuku/manager/authorization/AuthorizationManager.kt
12-import rikka.shizuku.Shizuku
13-import java.util.*
14-
15-object AuthorizationManager {
16-
17:    private const val FLAG_ALLOWED = 1 shl 1
18-    private const val FLAG_DENIED = 1 shl 2
19:    private const val MASK_PERMISSION = FLAG_ALLOWED or FLAG_DENIED
20-
21-    private fun getApplications(userId: Int): List<PackageInfo> {
22-        val data = Parcel.obtain()
23-        val reply = Parcel.obtain()
24-        return try {
--
60-            packages.addAll(getApplications(-1))
61-        }
62-        return packages
63-    }
64-
65:    fun granted(packageName: String, uid: Int): Boolean {
66-        return if (Shizuku.isPreV11()) {
67:            ShizukuSystemApis.checkPermission(Manifest.permission.API_V23, packageName, uid / 100000) == PackageManager.PERMISSION_GRANTED
68-        } else {
69:            (Shizuku.getFlagsForUid(uid, MASK_PERMISSION) and FLAG_ALLOWED) == FLAG_ALLOWED
70-        }
71-    }
72-
73:    fun grant(packageName: String, uid: Int) {
74-        if (Shizuku.isPreV11()) {
75-            ShizukuSystemApis.grantRuntimePermission(packageName, Manifest.permission.API_V23, uid / 100000)
76-        } else {
77:            Shizuku.updateFlagsForUid(uid, MASK_PERMISSION, FLAG_ALLOWED)
78-        }
79-    }
80-
81:    fun revoke(packageName: String, uid: Int) {
82-        if (Shizuku.isPreV11()) {
83-            ShizukuSystemApis.revokeRuntimePermission(packageName, Manifest.permission.API_V23, uid / 100000)
84-        } else {
85:            Shizuku.updateFlagsForUid(uid, MASK_PERMISSION, 0)
86-        }
87-    }
88-}

server/src/main/java/rikka/shizuku/server/ShizukuConfigManager.java
158-                }
159-
160-                int uid = pi.applicationInfo.uid;
161-                boolean allowed;
162-                try {
163:                    allowed = PermissionManagerApis.checkPermission(PERMISSION, uid) == PackageManager.PERMISSION_GRANTED;
164-                } catch (Throwable e) {
165:                    LOGGER.w("checkPermission");
166-                    continue;
167-                }
168-
169-                List<String> packages = new ArrayList<>();
170-                packages.add(pi.packageName);
171-
172:                updateLocked(uid, packages, ConfigManager.MASK_PERMISSION, allowed ? ConfigManager.FLAG_ALLOWED : 0);
173-                changed = true;
174-            }
175-        }
176-
177-        if (changed) {

server/src/main/java/rikka/shizuku/server/ShizukuService.java
147-        return UserHandleCompat.getAppId(callingUid) == managerAppId;
148-    }
149-
150-    private int checkCallingPermission() {
151-        try {
152:            return ActivityManagerApis.checkPermission(ServerConstants.PERMISSION,
153-                    Binder.getCallingPid(),
154-                    Binder.getCallingUid());
155-        } catch (Throwable tr) {
156-            LOGGER.w(tr, "checkCallingPermission");
157-            return PackageManager.PERMISSION_DENIED;
--
310-                }
311-            }
312-        }
313-
314-        if (!onetime) {
315:            configManager.update(requestUid, packages, ConfigManager.MASK_PERMISSION, allowed ? ConfigManager.FLAG_ALLOWED : ConfigManager.FLAG_DENIED);
316-        }
317-
318-        if (!onetime && allowed) {
319-            int userId = UserHandleCompat.getUserId(requestUid);
320-
--
332-                }
333-            }
334-        }
335-    }
336-
337:    private int  getFlagsForUidInternal(int uid, int mask, boolean allowRuntimePermission) {
338-        ShizukuConfig.PackageEntry entry = configManager.find(uid);
339-        if (entry != null) {
340-            return entry.flags & mask;
341-        }
342-
343:        if (allowRuntimePermission && (mask & ConfigManager.MASK_PERMISSION) != 0) {
344-            int userId = UserHandleCompat.getUserId(uid);
345-            for (String packageName : PackageManagerApis.getPackagesForUidNoThrow(uid)) {
346-                PackageInfo pi = PackageManagerApis.getPackageInfoNoThrow(packageName, PackageManager.GET_PERMISSIONS, userId);
347-                if (pi == null || pi.requestedPermissions == null || !ArraysKt.contains(pi.requestedPermissions, PERMISSION)) {
348-                    continue;
349-                }
350-
351-                try {
352:                    if (PermissionManagerApis.checkPermission(PERMISSION, uid) == PackageManager.PERMISSION_GRANTED) {
353:                        return ConfigManager.FLAG_ALLOWED;
354-                    }
355-                } catch (Throwable e) {
356:                    LOGGER.w("getFlagsForUid");
357-                }
358-            }
359-        }
360-        return 0;
361-    }
362-
363-    @Override
364:    public int getFlagsForUid(int uid, int mask) {
365-        if (UserHandleCompat.getAppId(Binder.getCallingUid()) != managerAppId) {
366:            LOGGER.w("updateFlagsForUid is allowed to be called only from the manager");
367-            return 0;
368-        }
369:        return getFlagsForUidInternal(uid, mask, true);
370-    }
371-
372-    @Override
373:    public void updateFlagsForUid(int uid, int mask, int value) throws RemoteException {
374-        if (UserHandleCompat.getAppId(Binder.getCallingUid()) != managerAppId) {
375:            LOGGER.w("updateFlagsForUid is allowed to be called only from the manager");
376-            return;
377-        }
378-
379-        int userId = UserHandleCompat.getUserId(uid);
380-
381:        if ((mask & ConfigManager.MASK_PERMISSION) != 0) {
382:            boolean allowed = (value & ConfigManager.FLAG_ALLOWED) != 0;
383-            boolean denied = (value & ConfigManager.FLAG_DENIED) != 0;
384-
385-            List<ClientRecord> records = clientManager.findClients(uid);
386-            for (ClientRecord record : records) {
387-                if (allowed) {
--
436-                int flags = 0;
437-                ShizukuConfig.PackageEntry entry = configManager.find(uid);
438-                if (entry != null) {
439-                    if (entry.packages != null && !entry.packages.contains(pi.packageName))
440-                        continue;
441:                    flags = entry.flags & ConfigManager.MASK_PERMISSION;
442-                }
443-
444-                if (flags != 0) {
445-                    list.add(pi);
446-                } else if (pi.applicationInfo.metaData != null

server/src/main/java/rikka/shizuku/server/BinderSender.java
152-                continue;
153-
154-            if (ArraysKt.contains(pi.requestedPermissions, PERMISSION_MANAGER)) {
155-                boolean granted;
156-                if (pid == -1)
157:                    granted = PermissionManagerApis.checkPermission(PERMISSION_MANAGER, uid) == PackageManager.PERMISSION_GRANTED;
158-                else
159:                    granted = ActivityManagerApis.checkPermission(PERMISSION_MANAGER, pid, uid) == PackageManager.PERMISSION_GRANTED;
160-
161-                if (granted) {
162-                    ShizukuService.sendBinderToManger(sShizukuService, userId);
163-                    return;
164-                }

server/src/main/java/rikka/shizuku/server/ShizukuConfig.java
34-            this.packages = new ArrayList<>();
35-        }
36-
37-        @Override
38-        public boolean isAllowed() {
39:            return (flags & ConfigManager.FLAG_ALLOWED) != 0;
40-        }
41-
42-        @Override
43-        public boolean isDenied() {
44-            return (flags & ConfigManager.FLAG_DENIED) != 0;

===== CONTADOR Y REFRESCO DE LA LISTA =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/AndroidWirelessDebuggingPreparer.java
110-            if (afterWrite != 1) {
111-                throw new AdbOperationException(
112-                        "ADB_WIFI_ENABLE_REJECTED",
113-                        "Android did not keep Wireless Debugging enabled. "
114:                                + "Check that the current Wi-Fi network is authorized "
115-                                + "in the system Wireless Debugging settings.",
116-                        true);
117-            }
118-        }

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
25- * Implements the ADB Wireless TLS upgrade:
26- * A_CNXN -> A_STLS -> TLS handshake -> A_CNXN over TLS.
27- *
28- * Pairing is deliberately not performed here. The persistent client certificate
29: * must already have been authorized by the device's Wireless Debugging pairing flow.
30- */
31-public final class SocketAdbWirelessTlsTransportAuthenticator
32-        implements AdbTransportAuthenticator {
33-
--
191-
192-            if (isCertificateUnknown(exception)) {
193-                throw new AdbOperationException(
194-                        "ADB_PAIRING_REQUIRED",
195:                        "This device has not authorized this ADB identity. "
196-                                + "Complete Wireless Debugging pairing once.",
197-                        false,
198-                        exception);
199-            }

manager/src/main/java/moe/shizuku/manager/widget/CheckedImageView.java
34-    @Override
35-    public void setChecked(boolean checked) {
36-        if (mChecked != checked) {
37-            mChecked = checked;
38:            refreshDrawableState();
39-        }
40-    }
41-
42-    @Override

ext/runtime/src/main/java/dev/dspaula/ext/runtime/shizuku/ShizukuClient.java
36-     */
37-    int checkSelfPermission();
38-
39-    /**
40:     * Indicates whether Shizuku permission is granted.
41-     */
42-    default boolean hasPermission() {
43-        return checkSelfPermission() == PackageManager.PERMISSION_GRANTED;
44-    }

manager/src/main/java/moe/shizuku/manager/legacy/LegacyIsNotSupportedActivity.kt
20-         */
21-        private inline val RESULT_CANCELED get() = Activity.RESULT_CANCELED
22-
23-        /**
24:         * Activity result: error, such as manager app itself not authorized.
25-         */
26-        private const val RESULT_ERROR = 1
27-    }
28-

ext/runtime/src/main/java/dev/dspaula/ext/runtime/shizuku/ShizukuClientImpl.java
31-    private boolean binderDeadRegistered;
32-    private boolean permissionResultRegistered;
33-
34-    private final rikka.shizuku.Shizuku.OnBinderReceivedListener binderReceivedListener =
35:            this::refreshState;
36-
37-    private final rikka.shizuku.Shizuku.OnBinderDeadListener binderDeadListener =
38:            this::refreshState;
39-
40-    private final rikka.shizuku.Shizuku.OnRequestPermissionResultListener permissionResultListener =
41-            this::onPermissionResult;
42-
--
88-                throw exception;
89-            }
90-        }
91-
92:        refreshState();
93-    }
94-
95-    @Override
96-    public ShizukuState getState() {
--
210-        }
211-        return primary;
212-    }
213-
214:    private void refreshState() {
215-        synchronized (lifecycleLock) {
216-            if (!started || closed) {
217-                return;
218-            }
--
311-        if (!isActive()) {
312-            return;
313-        }
314-
315:        refreshState();
316-
317-        for (Listener listener : listeners) {
318-            if (!isActive()) {
319-                return;

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingTutorialActivity.kt
86-        return nm.areNotificationsEnabled() &&
87-                (channel == null || channel.importance != NotificationManager.IMPORTANCE_NONE)
88-    }
89-
90:    override fun onResume() {
91:        super.onResume()
92-
93-        val newNotificationEnabled = isNotificationEnabled()
94-        if (newNotificationEnabled != notificationEnabled) {
95-            notificationEnabled = newNotificationEnabled

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
94-                setAllowBubbles(false)
95-            })
96-    }
97-
98:    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
99-        val notification = when (intent?.action) {
100-            startAction -> {
101:                onStart()
102-            }
103-            replyAction -> {
104-                val code = RemoteInput.getResultsFromIntent(intent)?.getCharSequence(remoteInputResultKey) ?: ""
105-                val port = intent.getIntExtra(portKey, -1)
106-                if (port != -1) {
107-                    onInput(code.toString(), port)
108-                } else {
109:                    onStart()
110-                }
111-            }
112-            stopAction -> {
113-                stopForeground(STOP_FOREGROUND_REMOVE)
--
153-        stopSearch()
154-        super.onDestroy()
155-    }
156-
157:    private fun onStart(): Notification {
158-        startSearch()
159-        return searchingNotification
160-    }
161-

manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
86-
87-            adbMdns.onDiscoveryStart()
88-        }
89-
90:        override fun onStartDiscoveryFailed(serviceType: String, errorCode: Int) {
91:            Log.v(TAG, "onStartDiscoveryFailed: $serviceType, $errorCode")
92-        }
93-
94-        override fun onDiscoveryStopped(serviceType: String) {
95-            Log.v(TAG, "onDiscoveryStopped: $serviceType")

manager/src/main/java/moe/shizuku/manager/management/EmptyViewHolder.kt
11-import com.google.android.material.dialog.MaterialAlertDialogBuilder
12-import kotlinx.coroutines.Job
13-import moe.shizuku.manager.Helps
14-import moe.shizuku.manager.R
15:import moe.shizuku.manager.authorization.AuthorizationManager
16-import moe.shizuku.manager.databinding.AppListEmptyBinding
17-import moe.shizuku.manager.databinding.AppListItemBinding
18-import moe.shizuku.manager.ktx.toHtml
19-import moe.shizuku.manager.utils.AppIconCache

manager/src/main/java/moe/shizuku/manager/management/ApplicationManagementActivity.kt
65-        recyclerView.fixEdgeEffect()
66-        recyclerView.addEdgeSpacing(top = 8f, bottom = 8f, unit = TypedValue.COMPLEX_UNIT_DIP)
67-
68-        adapter.registerAdapterDataObserver(object : AdapterDataObserver() {
69:            override fun onItemRangeChanged(positionStart: Int, itemCount: Int, payload: Any?) {
70-                viewModel.load(true)
71-            }
72-        })
73-
--
79-
80-        Shizuku.removeBinderDeadListener(binderDeadListener)
81-    }
82-
83:    override fun onResume() {
84:        super.onResume()
85:        adapter.notifyDataSetChanged()
86-    }
87-}

manager/src/main/java/moe/shizuku/manager/management/AppsViewModel.kt
11-import androidx.lifecycle.viewModelScope
12-import kotlinx.coroutines.CancellationException
13-import kotlinx.coroutines.Dispatchers
14-import kotlinx.coroutines.launch
15:import moe.shizuku.manager.authorization.AuthorizationManager
16-import rikka.lifecycle.Resource
17-import rikka.lifecycle.activityViewModels
18-import rikka.lifecycle.viewModels
19-
--
27-
28-    private val _packages = MutableLiveData<Resource<List<PackageInfo>>>()
29-    val packages = _packages as LiveData<Resource<List<PackageInfo>>>
30-
31:    private val _grantedCount = MutableLiveData<Resource<Int>>()
32:    val grantedCount = _grantedCount as LiveData<Resource<Int>>
33-
34-    fun load(onlyCount: Boolean = false) {
35-        viewModelScope.launch(Dispatchers.IO) {
36-            try {
37-                val list: MutableList<PackageInfo> = ArrayList()
38-                var count = 0
39:                for (pi in AuthorizationManager.getPackages()) {
40-                    list.add(pi)
41:                    if (AuthorizationManager.granted(pi.packageName, pi.applicationInfo!!.uid)) count++
42-                }
43-                if (!onlyCount) _packages.postValue(Resource.success(list))
44:                _grantedCount.postValue(Resource.success(count))
45-            } catch (e: CancellationException) {
46-
47-            } catch (e: Throwable) {
48-                _packages.postValue(Resource.error(e, null))
49:                _grantedCount.postValue(Resource.error(e, 0))
50-            }
51-        }
52-    }
53-}

manager/src/main/java/moe/shizuku/manager/authorization/AuthorizationManager.kt
11-import rikka.parcelablelist.ParcelableListSlice
12-import rikka.shizuku.Shizuku
13-import java.util.*
14-
15:object AuthorizationManager {
16-
17-    private const val FLAG_ALLOWED = 1 shl 1
18-    private const val FLAG_DENIED = 1 shl 2
19-    private const val MASK_PERMISSION = FLAG_ALLOWED or FLAG_DENIED
--
37-            data.recycle()
38-        }
39-    }
40-
41:    fun getPackages(): List<PackageInfo> {
42-        val packages: MutableList<PackageInfo> = ArrayList()
43-        if (Shizuku.isPreV11() || (Shizuku.getVersion() == 11 && Shizuku.getServerPatchVersion() < 3)) {
44-            val allPackages: MutableList<PackageInfo> = ArrayList()
45-            for (user in ShizukuSystemApis.getUsers(useCache = false)) {
--
61-        }
62-        return packages
63-    }
64-
65:    fun granted(packageName: String, uid: Int): Boolean {
66-        return if (Shizuku.isPreV11()) {
67-            ShizukuSystemApis.checkPermission(Manifest.permission.API_V23, packageName, uid / 100000) == PackageManager.PERMISSION_GRANTED
68-        } else {
69-            (Shizuku.getFlagsForUid(uid, MASK_PERMISSION) and FLAG_ALLOWED) == FLAG_ALLOWED

manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt
45-            )
46-        } else {
47-            itemView.isEnabled = true
48-            title.text = context.resources.getQuantityString(
49:                R.plurals.home_app_management_authorized_apps_count,
50-                data.second,
51-                data.second
52-            )
53:            summary.text = context.getString(R.string.home_app_management_view_authorized_apps)
54-        }
55-    }
56-
57-    override fun onClick(v: View) {

ext/features/network/src/main/java/dev/dspaula/ext/features/network/AndroidNsdMdnsDiscovery.java
138-                        Log.d(TAG, "Service lost: " + service.getServiceName());
139-                    }
140-
141-                    @Override
142:                    public void onStartDiscoveryFailed(
143-                            String type, int errorCode) {
144-                        Log.w(TAG, "Discovery start failed: "
145-                                + type + ", code=" + errorCode);
146-                        startFailed.set(true);

manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
22-    private val _serviceStatus = MutableLiveData<Resource<ServiceStatus>>()
23-    val serviceStatus = _serviceStatus as LiveData<Resource<ServiceStatus>>
24-
25-    /*
26:     * A Binder callback and a successful start can request refreshes close
27-     * together. Only the newest request may publish its result.
28-     */
29-    private val reloadGeneration = AtomicLong(0L)
30-

manager/src/main/java/moe/shizuku/manager/management/AppsAdapter.java
33-            getItems().add(new Object());
34-        } else {
35-            getItems().addAll(data);
36-        }
37:        notifyDataSetChanged();
38-    }
39-}

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
89-                    )
90-                }
91-            }
92-        }
93:        appsModel.grantedCount.observe(this) {
94-            if (it.status == Status.SUCCESS) {
95-                adapter.updateData()
96-            }
97-        }
--
106-        Shizuku.addBinderReceivedListenerSticky(binderReceivedListener)
107-        Shizuku.addBinderDeadListener(binderDeadListener)
108-    }
109-
110:    override fun onResume() {
111:        super.onResume()
112-        checkServerStatus()
113-        invalidateOptionsMenu()
114-    }
115-

manager/src/main/java/moe/shizuku/manager/management/AppViewHolder.kt
11-import com.google.android.material.dialog.MaterialAlertDialogBuilder
12-import kotlinx.coroutines.Job
13-import moe.shizuku.manager.Helps
14-import moe.shizuku.manager.R
15:import moe.shizuku.manager.authorization.AuthorizationManager
16-import moe.shizuku.manager.databinding.AppListItemBinding
17-import moe.shizuku.manager.ktx.toHtml
18-import moe.shizuku.manager.utils.AppIconCache
19-import moe.shizuku.manager.utils.ShizukuSystemApis
--
50-
51-    override fun onClick(v: View) {
52-        val context = v.context
53-        try {
54:            if (AuthorizationManager.granted(packageName, uid)) {
55:                AuthorizationManager.revoke(packageName, uid)
56-            } else {
57:                AuthorizationManager.grant(packageName, uid)
58-            }
59-        } catch (e: SecurityException) {
60-            val uid = try {
61-                Shizuku.getUid()
--
90-        } else {
91-            ai.loadLabel(pm)
92-        }
93-        pkg.text = ai.packageName
94:        switchWidget.isChecked = AuthorizationManager.granted(packageName, uid)
95-        root.visibility = if (ai.metaData != null && ai.metaData.getBoolean("moe.shizuku.client.V3_REQUIRES_ROOT")) View.VISIBLE else View.GONE
96-
97-        loadIconJob = AppIconCache.loadIconBitmapAsync(context, ai, ai.uid / 100000, icon)
98-    }
99-
100-    override fun onBind(payloads: List<Any>) {
101:        switchWidget.isChecked = AuthorizationManager.granted(packageName, uid)
102-    }
103-
104-    override fun onRecycle() {
105-        if (loadIconJob?.isActive == true) {

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
39-        val status = if (result?.status == Status.SUCCESS) result.data else null
40-
41-        clear()
42-        if (status == null) {
43:            notifyDataSetChanged()
44-            return
45-        }
46-
47:        val grantedCount = appsModel.grantedCount.value?.data ?: 0
48-        val adbPermission = status.permission
49-        val running = status.isRunning
50-        val isPrimaryUser = UserHandleCompat.myUserId() == 0
51-
52-        addItem(ServerStatusViewHolder.CREATOR, status, ID_STATUS)
53-
54-        if (adbPermission) {
55:            addItem(ManageAppsViewHolder.CREATOR, status to grantedCount, ID_APPS)
56-            addItem(TerminalViewHolder.CREATOR, status, ID_TERMINAL)
57-        }
58-
59-        if (running && !adbPermission) {
--
89-            }
90-        }
91-
92-        addItem(LearnMoreViewHolder.CREATOR, null, ID_LEARN_MORE)
93:        notifyDataSetChanged()
94-    }
95-}

manager/src/main/java/moe/shizuku/manager/home/StartRootViewHolder.kt
33-
34-    private var alertDialog: AlertDialog? = null
35-
36-    init {
37:        val listener = View.OnClickListener { v: View -> onStartClicked(v) }
38-        start.setOnClickListener(listener)
39-        restart.setOnClickListener(listener)
40-        binding.text1.movementMethod = LinkMovementMethod.getInstance()
41-    }
42-
43:    private fun onStartClicked(v: View) {
44-        val context = v.context
45-        val intent = Intent(context, StarterActivity::class.java).apply {
46-            putExtra(StarterActivity.EXTRA_IS_ROOT, true)
47-        }

manager/src/main/res/values-pt-rBR/strings.xml
45-    <string name="app_management_dialog_adb_is_limited_message">É bem provável que o fabricante do seu dispositivo limite a permissão do ADB.&lt;p&gt;Pode haver uma solução para seu sistema &lt;b&gt;&lt;a href=\"%1$s\"&gt;neste documento&lt;/a&gt;&lt;/b&gt;.</string>
46-    <string name="app_management_dialog_adb_is_limited_title">A permissão do ADB é limitada</string>
47-    <string name="home_learn_more_description">Aprenda a desenvolver com Shizuku</string>
48-    <string name="home_learn_more_title">Aprenda sobre Shizuku</string>
49:    <string name="home_app_management_view_authorized_apps">Toque para gerenciar os aplicativos autorizados</string>
50:    <plurals name="home_app_management_authorized_apps_count">
51-        <item quantity="one">%d aplicativo autorizado</item>
52-        <item quantity="other">%d aplicativos autorizados</item>
53-    </plurals>
54-    <string name="home_app_management_title">Gerenciador de aplicativos</string>

ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java
100-
101-    @Test
102-    public void externalCancellationPropagatesToOperationSignal()
103-            throws Exception {
104:        CountDownLatch operationStarted = new CountDownLatch(1);
105-        CountDownLatch signalCancelled = new CountDownLatch(1);
106-
107-        ShizukuStartOperation operation = signal -> {
108:            operationStarted.countDown();
109-
110-            while (!signal.isCanceled()) {
111-                try {
112-                    Thread.sleep(10);
--
130-
131-        workManager.enqueue(request).getResult().get(5, TimeUnit.SECONDS);
132-
133-        assertTrue("La operación no comenzó",
134:                operationStarted.await(5, TimeUnit.SECONDS));
135-
136-        workManager.cancelWorkById(request.getId())
137-                .getResult()
138-                .get(5, TimeUnit.SECONDS);

manager/src/main/res/values-ang/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3:    <plurals name="home_app_management_authorized_apps_count">
4-        <item quantity="one">Webmaster araçlan</item>
5-        <item quantity="other"></item>
6-    </plurals>
7-    <string name="notification_service_start_failed">Webmaster araçlan</string>

manager/src/main/res/values-pt/strings.xml
63-    <string name="app_management_dialog_adb_is_limited_message">É altamente possível que o fabricante do seu dispositivo limite a permissão do adb.&lt;p&gt;Pode haver uma solução para o seu sistema &lt;b&gt;&lt;a href=\"%1$s\"&gt;neste documento&lt;/a&gt;&lt;/b&gt;.</string>
64-    <string name="app_management_dialog_adb_is_limited_title">A permissão do adb é limitada</string>
65-    <string name="home_learn_more_description">Aprenda a desenvolver com Shizuku</string>
66-    <string name="home_learn_more_title">Aprender sobre Shizuku</string>
67:    <string name="home_app_management_view_authorized_apps">Toque para gerenciar aplicativos autorizados</string>
68:    <plurals name="home_app_management_authorized_apps_count">
69-        <item quantity="one">%d aplicativo autorizado</item>
70-        <item quantity="many">%d aplicativos autorizados</item>
71-        <item quantity="other">%d aplicativos autorizados</item>
72-    </plurals>

manager/src/main/res/values-az/strings.xml
65-    <string name="app_management_dialog_adb_is_limited_message">Çox güman ki, cihazınızın istehsalçısı adb icazəsini məhdudlaşdırır.&lt;p&gt;Sisteminiz üçün &lt;b&gt;&lt;a href=\"%1$s\"&gt;bu sənəddə&lt;/a&gt;&lt;/b&gt; həll yolu ola bilər.</string>
66-    <string name="app_management_dialog_adb_is_limited_title">adb icazəsi məhduddur</string>
67-    <string name="home_learn_more_description">Necə Shizuku dəstəkli proqram hazırlaya biləcəyinizi öyrənin və ya Shizuku dəstəkli proqramları əldə edin</string>
68-    <string name="home_learn_more_title">Shizuku haqqında</string>
69:    <string name="home_app_management_view_authorized_apps">İcazə verilmiş proqramları idarə etmək üçün toxunun</string>
70:    <plurals name="home_app_management_authorized_apps_count">
71-        <item quantity="one">İcazə verilmiş %d proqram</item>
72-        <item quantity="other">İcazə verilmiş %d proqramlar</item>
73-    </plurals>
74-    <string name="home_app_management_title">tətbiqin idarə edilməsi</string>

manager/src/main/res/values-pl/strings.xml
32-    <string name="adb_pairing">Parowanie</string>
33-    <string name="dialog_requesting_legacy_button_open_shizuku">Otwórz Shizuku</string>
34-    <string name="dialog_cannot_open_browser_title">Nie można uruchomić przeglądarki</string>
35-    <string name="start_with_root_failed">Nie można uruchomić usługi ponieważ nie przyznano uprawnień root lub urządzenie nie jest zrootowane.</string>
36:    <string name="home_app_management_view_authorized_apps">Kliknij aby zarządzać autoryzowanymi aplikacjami</string>
37-    <string name="home_app_management_title">Zarządzanie aplikacjami</string>
38-    <string name="home_root_button_restart">Restart</string>
39-    <string name="home_root_button_start">Start</string>
40-    <string name="translation_contributors">Gabriel Markowski, Piotr Pietrzak (YT:IeFHC233)</string>
--
68-    <string name="home_terminal_title">Używaj Shizuku w aplikacjach terminala</string>
69-    <string name="home_terminal_description">Uruchamiaj komendy przez Shizuku w aplikacjach terminala jakie lubisz</string>
70-    <string name="home_learn_more_description">Dowiedz się, jak programować za pomocą Shizuku</string>
71-    <string name="terminal_tutorial_1">Po pierwsze, Wyeksportuj pliki gdzie chcesz. Znajdziesz tam dwa pliki, %1$s i %2$s.</string>
72:    <plurals name="home_app_management_authorized_apps_count">
73-        <item quantity="one">Autoryzowano aplikację %d</item>
74-        <item quantity="few">Autoryzowano aplikacje: %d</item>
75-        <item quantity="many">Aktualizowano aplikacje: %d</item>
76-        <item quantity="other">Aktualizowano aplikacje: %d</item>

manager/src/main/res/values-ru/strings.xml
34-    <string name="app_management_dialog_adb_is_limited_message">Возможно, что производитель вашего устройства ограничивает доступ к adb.&lt;p&gt;Решение для вашей системы может быть описано &lt;b&gt;&lt;a href=\"%1$s\"&gt;здесь&lt;/a&gt;&lt;/b&gt;.</string>
35-    <string name="app_management_dialog_adb_is_limited_title">Доступ к adb ограничен</string>
36-    <string name="home_learn_more_description">Узнайте, как начать разрабатывать с Shizuku</string>
37-    <string name="home_learn_more_title">Узнать больше о Shizuku</string>
38:    <string name="home_app_management_view_authorized_apps">Нажмите для управления списком допущенных приложений</string>
39:    <plurals name="home_app_management_authorized_apps_count">
40-        <item quantity="one">Доступно для %d приложения</item>
41-        <item quantity="few">Доступно для %d приложений</item>
42-        <item quantity="many">Доступно для %d приложений</item>
43-        <item quantity="other">Доступно для %d приложений</item>

manager/src/main/res/values-de/strings.xml
18-    <string name="action_about">Über</string>
19-    <string name="action_stop">Shizuku anhalten</string>
20-    <string name="settings_black_night_theme_summary">Das rein schwarze Thema verwenden, wenn der Nachtmodus aktiviert ist</string>
21-    <string name="settings_black_night_theme">Schwarzes Thema</string>
22:    <plurals name="home_app_management_authorized_apps_count">
23-        <item quantity="one">%d autorisierte App</item>
24-        <item quantity="other">%d autorisierte Apps</item>
25-    </plurals>
26-    <string name="dialog_wireless_adb_not_enabled">Kabelloses Debugging ist nicht aktiviert.
--
69-    <string name="settings_title">Einstellungen</string>
70-    <string name="app_management_item_summary_requires_root">* erfordert, dass Shizuku mit Root läuft</string>
71-    <string name="home_learn_more_description">Lernen Sie, wie Apps mit Shizuku entwickelt werden</string>
72-    <string name="home_learn_more_title">Shizuku kennenlernen</string>
73:    <string name="home_app_management_view_authorized_apps">Tippen, um autorisierte Apps zu verwalten</string>
74-    <string name="home_app_management_title">App-Verwaltung</string>
75-    <string name="home_root_button_restart">Neustart</string>
76-    <string name="home_root_button_start">Start</string>
77-    <string name="home_root_title">Start (für gerootete Geräte)</string>

manager/src/main/res/values-fa/strings.xml
59-    <string name="home_root_button_start">راه‌اندازی</string>
60-    <string name="home_root_button_restart">راه‌اندازی مجدد</string>
61-    <!-- Home - Application management -->
62-    <string name="home_app_management_title">مدیریت برنامه</string>
63:    <plurals name="home_app_management_authorized_apps_count">
64-        <item quantity="one"><![CDATA[%d برنامه مجاز]]></item>
65-        <item quantity="other"><![CDATA[%d برنامه مجاز]]></item>
66-    </plurals>
67:    <string name="home_app_management_view_authorized_apps"><![CDATA[برای مدیریت برنامه های مجاز ضربه بزنید]]></string>
68-    <string name="home_app_management_empty">برنامه‌هایی که Shizuku را درخواست کرده یا اعلام کرده‌اند در اینجا نشان داده می‌شوند.</string>
69-    <!-- Home - Learn more -->
70-    <string name="home_learn_more_title">یادگیری Shizuku</string>
71-    <string name="home_learn_more_description">یاد بگیرید که چگونه با Shizuku توسعه دهید</string>

manager/src/main/res/values-ro/strings.xml
37-    <string name="home_root_description_sui">Dacă utilizezi Magisk, poți încerca %1$s. Pentru utilizatorii root, acesta va înlocui în cele din urmă Shizuku. Reține că aplicațiile existente trebuie să se modifice puțin pentru a fi utilizate %2$s.</string>
38-    <string name="home_root_button_start">Pornire</string>
39-    <string name="home_root_button_restart">Repornire</string>
40-    <string name="home_app_management_title">Gestionare aplicație</string>
41:    <plurals name="home_app_management_authorized_apps_count">
42-        <item quantity="one">%d aplicație autorizată</item>
43-        <item quantity="few">%d aplicații autorizate</item>
44-        <item quantity="other">%d aplicații autorizate</item>
45-    </plurals>
46:    <string name="home_app_management_view_authorized_apps">Atinge pentru a gestiona aplicațiile autorizate</string>
47-    <string name="home_learn_more_title">Învață Shizuku</string>
48-    <string name="app_management_dialog_adb_is_limited_title">Permisiunea adb este limitată</string>
49-    <string name="app_management_item_summary_requires_root">* necesită Shizuku să rulează cu root</string>
50-    <string name="home_terminal_title">Utilizează Shizuku în aplicații terminale</string>

manager/src/main/res/values-b+es+419/strings.xml
43-    <string name="settings_user_interface">Apariencia</string>
44-    <string name="settings_language">Idioma</string>
45-    <string name="settings_title">Configuraciones</string>
46-    <string name="home_learn_more_title">Aprende sobre Shizuku</string>
47:    <string name="home_app_management_view_authorized_apps">Toque para administrar aplicaciones autorizadas</string>
48-    <string name="home_app_management_title">Gestión de aplicaciones</string>
49-    <string name="home_root_button_restart">Reiniciar</string>
50-    <string name="home_root_button_start">Iniciar</string>
51-    <string name="home_root_title">Iniciar (para dispositivos root)</string>
--
65-    <string name="notification_service_start_no_root">No se ha podido solicitar el permiso de root.</string>
66-    <string name="notification_channel_service_status">Estado de inicio del servicio</string>
67-    <string name="dialog_stop_message">El servicio de Shizuku se detendrá.</string>
68-    <string name="settings_startup">Inicio</string>
69:    <plurals name="home_app_management_authorized_apps_count">
70-        <item quantity="one">Aplicación %d autorizada</item>
71-        <item quantity="other">Aplicaciones %d autorizadas</item>
72-    </plurals>
73-    <string name="home_root_description_sui">Si estás usando Magisk, puedes probar %1$s. Para los usuarios root, eventualmente reemplazará a Shizuku. Tenga en cuenta que las aplicaciones existentes deben cambiar un poco para utilizar %2$s.</string>

manager/src/main/res/values-fr/strings.xml
68-    <string name="app_management_dialog_adb_is_limited_message">Il est fortement possible que le fabricant de votre appareil limite la permission de adb.&lt;p&gt;Il pourrait avoir une solution pour votre système dans &lt;b&gt;&lt;a href=\"%1$s\"&gt;ce document&lt;/a&gt;&lt;/b&gt;.</string>
69-    <string name="app_management_dialog_adb_is_limited_title">La permission de adb est limitée</string>
70-    <string name="home_learn_more_description">Apprenez comment développer avec Shizuku</string>
71-    <string name="home_learn_more_title">Apprendre Shizuku</string>
72:    <string name="home_app_management_view_authorized_apps">Appuyez pour gérer les applis autorisées</string>
73:    <plurals name="home_app_management_authorized_apps_count">
74-        <item quantity="one">%d application autorisée</item>
75-        <item quantity="other">%d applications autorisées</item>
76-    </plurals>
77-    <string name="home_app_management_title">Gestion d\'application</string>

manager/src/main/res/values-es/strings.xml
24-    <string name="home_root_button_start">Iniciar</string>
25-    <string name="home_wireless_adb_button_stop">Detener</string>
26-    <string name="home_root_button_restart">Reiniciar</string>
27-    <string name="home_app_management_title">Gestión de aplicaciones</string>
28:    <string name="home_app_management_view_authorized_apps">Toque para administrar aplicaciones autorizadas</string>
29-    <string name="home_learn_more_description">Aprende a desarrollar con Shizuku</string>
30-    <string name="app_management_item_summary_requires_root">* requiere que Shizuku se ejecute con root</string>
31-    <string name="app_management_dialog_adb_is_limited_message">Es muy posible que el fabricante de su dispositivo haya limitado el permiso de ADB.&lt;p&gt;Puede que encuentre una solución para su sistema en &lt;b&gt;&lt;a href=\"%1$s\"&gt;este documento&lt;/a&gt;&lt;/b&gt;.</string>
32-    <string name="home_adb_is_limited_description">El fabricante de su dispositivo ha restringido los permisos ADB y las aplicaciones que usan Shizuku no funcionarán correctamente.
--
129-    <string name="terminal_tutorial_2">Luego, use cualquier editor de texto para abrir y editar %1$s.</string>
130-    <string name="terminal_export_files">Exportar archivos</string>
131-    <string name="terminal_tutorial_1">Primero, exporte archivos a cualquier lugar que desee. Encontrará dos archivos, %1$s y %2$s.</string>
132-    <string name="home_app_management_empty">Las aplicaciones que han solicitado o declarado Shizuku se mostrarán aquí.</string>
133:    <plurals name="home_app_management_authorized_apps_count">
134-        <item quantity="one">Autorizado el %d de la aplicacion</item>
135-        <item quantity="many">Autorizadas %d aplicaciones</item>
136-        <item quantity="other">Autorizadas %d aplicaciones</item>
137-    </plurals>

manager/src/main/res/values-ar/strings.xml
54-    <string name="home_adb_is_limited_title">أنت بحاجة إلى اتخاذ خطوة إضافية</string>
55-    <string name="home_learn_more_description">تعلم كيف تطور مع Shizuku</string>
56-    <string name="home_learn_more_title">معلومات عن Shizuku</string>
57-    <string name="home_app_management_empty">ستظهر هنا التطبيقات التي تتطلب Shizuku.</string>
58:    <string name="home_app_management_view_authorized_apps">انقر لإدارة التطبيقات المصرح بها</string>
59:    <plurals name="home_app_management_authorized_apps_count">
60-        <item quantity="zero">تطبيق %d معتمد</item>
61-        <item quantity="one">تطبيقات %d معتمدة</item>
62-        <item quantity="two">تطبيقات %d معتمدة</item>
63-        <item quantity="few">تطبيقات %d معتمدة</item>

manager/src/main/res/values-fil/strings.xml
22-    <string name="home_adb_is_limited_title">May mga karagdagang hakbang kang dapat gawin</string>
23-    <string name="home_learn_more_description">Matuto kung paano mag-develop gamit ang Shizuku</string>
24-    <string name="home_learn_more_title">Matuto Pa Tungkol sa Shizuku</string>
25-    <string name="home_app_management_empty">Lalabas dito ang mga app na hiniling o idineklara ang Shizuku.</string>
26:    <string name="home_app_management_view_authorized_apps">Pindutin para pamahalaan ang mga awtorisadong app</string>
27:    <plurals name="home_app_management_authorized_apps_count">
28-        <item quantity="one">%d aplikasyon ang awtorisado</item>
29-        <item quantity="other">%d na aplikasyon ang awtorisado</item>
30-    </plurals>
31-    <string name="home_app_management_title">Pamamahala sa aplikasyon</string>

manager/src/main/res/values-ja/strings.xml
10-    <string name="home_adb_title">コンピュータに接続して開始する</string>
11-    <string name="grant_dialog_button_deny">許可しない</string>
12-    <string name="grant_dialog_button_allow_always">常に許可</string>
13-    <string name="permission_warning_template">&lt;b&gt;%1$s&lt;/b&gt; に「%2$s」を許可しますか？</string>
14:    <plurals name="home_app_management_authorized_apps_count">
15-        <item quantity="other">承認された %d 個のアプリケーション</item>
16-    </plurals>
17-    <string name="dialog_requesting_legacy_title">%1$s は古いバージョンのShizukuを要求しています</string>
18-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt;は最新のShizukuをサポートしていますが、古いバージョンのShizukuを要求しています。これは、Shizukuが実行されていない可能性があります。Shizukuアプリで確認してください。&lt;p&gt;古いバージョンのShizukuは2019年3月から非推奨となっています。</string>
--
27-    <string name="terminal_tutorial_1">まず、ファイルを任意の場所にエクスポートします。%1$sと%2$sの2つのファイルがあります。</string>
28-    <string name="home_terminal_title">ターミナルアプリで「Shizuku」を利用する</string>
29-    <string name="home_terminal_description">Shizukuを介して、好きなターミナルアプリでコマンドを実行する</string>
30-    <string name="home_app_management_title">アプリケーション管理</string>
31:    <string name="home_app_management_view_authorized_apps">タップで許可されたアプリを管理</string>
32-    <string name="home_learn_more_title">Shizukuについて学ぶ</string>
33-    <string name="home_root_button_start">開始</string>
34-    <string name="home_root_button_restart">再起動</string>
35-    <string name="home_root_description">また、起動時にShizukuを自動的に起動することもできます。もし、起動しない場合は、システムやサードパーティのツールがShizukuを制限していないか確認してください。&lt;br&gt;一部古い情報ですが%sを参考にしてください。</string>

manager/src/main/res/values-zh-rCN/strings.xml
20-    <string name="dialog_legacy_not_support_message"><![CDATA[旧式 Shizuku 已于 2019 年 3 月被弃用。此外，旧式 Shizuku 无法在较新版本的 Android 系统上工作。<p>请要求 <b>%1$s</b> 的开发者进行更新。]]></string>
21-    <string name="dialog_requesting_legacy_title">%1$s 正在请求旧式 Shizuku</string>
22-    <string name="dialog_requesting_legacy_message"><![CDATA[<b>%1$s</b> 支持现代 Shizuku，但它正在请求旧式 Shizuku。这可能是因为 Shizuku 没有运行，请在 Shizuku 应用内检查。<p>旧式 Shizuku 已于 2019 年 3 月被弃用。]]></string>
23-    <string name="home_app_management_title">应用管理</string>
24:    <plurals name="home_app_management_authorized_apps_count">
25-        <item quantity="other"><![CDATA[已授权 %d 个应用]]></item>
26-    </plurals>
27:    <string name="home_app_management_view_authorized_apps">点按以管理授权的应用</string>
28-    <string name="toast_copied_to_clipboard">%s\n已被复制到剪贴板。</string>
29-    <string name="dialog_requesting_legacy_button_open_shizuku">打开 Shizuku</string>
30-    <string name="action_about">关于</string>
31-    <string name="about_view_source_code"><![CDATA[在 %s 查看源码]]></string>

manager/src/main/res/values-ko/strings.xml
30-    <string name="home_root_description">Shizuku는 부팅 시 자동으로 시작됩니다. 그렇지 않을 경우, 시스템 또는 제 3자 도구에서 Shizuku를 제한하고 있는지 확인하세요.&lt;br&gt;%s를 참조할 수 있습니다.</string>
31-    <string name="home_root_button_start">시작</string>
32-    <string name="home_root_button_restart">재시작</string>
33-    <string name="home_app_management_title">어플리케이션 관리</string>
34:    <string name="home_app_management_view_authorized_apps">탭하여 인증된 앱 관리</string>
35:    <plurals name="home_app_management_authorized_apps_count">
36-        <item quantity="other">%d개 앱 인증됨</item>
37-    </plurals>
38-    <string name="home_learn_more_title">Shizuku 알아보기</string>
39-    <string name="settings_title">설정</string>

manager/src/main/res/layout/home_manage_apps_item.xml
23-            style="@style/CardTitle"
24-            android:layout_width="match_parent"
25-            android:layout_height="wrap_content"
26-            android:duplicateParentState="true"
27:            android:text="@string/home_app_management_view_authorized_apps" />
28-
29-        <TextView
30-            android:id="@android:id/text2"
31-            style="@style/CardSummary"
32-            android:layout_width="match_parent"
33-            android:layout_height="wrap_content"
34-            android:duplicateParentState="true"
35:            android:text="@string/home_app_management_view_authorized_apps" />
36-
37-    </LinearLayout>
38-
39-</LinearLayout>

manager/src/main/res/values-eo/strings.xml
4-    <string name="settings_user_interface">Aspekto</string>
5-    <string name="settings_language">Lingvo</string>
6-    <string name="settings_title">Agordoj</string>
7-    <string name="home_learn_more_title">Lerni Shizuku</string>
8:    <plurals name="home_app_management_authorized_apps_count">
9-        <item quantity="one">Rajtigis %d aplikaĵon</item>
10-        <item quantity="other">Rajtigis %d aplikaĵojn</item>
11-    </plurals>
12-    <string name="home_root_button_start">Komenci</string>

manager/src/main/res/values-zh-rTW/strings.xml
20-    <string name="dialog_legacy_not_support_message">舊式 Shizuku 已於 2019 年 3 月被棄用。此外，舊式 Shizuku 無法在較新版本的 Android 系統上工作。&lt;p&gt;請要求 &lt;b&gt;%1$s&lt;/b&gt; 的開發人員進行更新。</string>
21-    <string name="dialog_requesting_legacy_title">%1$s 正在要求舊版 Shizuku</string>
22-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; 支援現代 Shizuku，但它正在要求舊版 Shizuku。這可能是因為 Shizuku 未在執行，請在 Shizuku 應用程式內檢查。&lt;p&gt;舊版 Shizuku 已於 2019 年 3 月被棄用。</string>
23-    <string name="home_app_management_title">應用程式管理</string>
24:    <plurals name="home_app_management_authorized_apps_count">
25-        <item quantity="other">已授權 %d 個應用程式</item>
26-    </plurals>
27:    <string name="home_app_management_view_authorized_apps">輕觸以管理已授權的應用程式</string>
28-    <string name="toast_copied_to_clipboard">%s
29-\n已複製到剪貼簿。</string>
30-    <string name="dialog_requesting_legacy_button_open_shizuku">開啟 Shizuku</string>
31-    <string name="action_about">關於</string>

manager/src/main/res/values-vi/strings.xml
23-    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
24-    <string name="home_root_title">Bắt đầu (cho các thiết bị đã root)</string>
25-    <string name="home_root_button_start">Bắt đầu</string>
26-    <string name="home_root_button_restart">Khởi động lại</string>
27:    <plurals name="home_app_management_authorized_apps_count">
28-        <item quantity="other">Đã ủy quyền %d ứng dụng</item>
29-    </plurals>
30:    <string name="home_app_management_view_authorized_apps">Nhấn để quản lý các ứng dụng được ủy quyền</string>
31-    <string name="home_root_description_sui">Nếu bạn đang sử dụng Magisk, bạn có thể thử %1$s. Đối với người dùng root, nó cuối cùng sẽ thay thế Shizuku. Lưu ý, các ứng dụng hiện có cần thay đổi một chút để sử dụng %2$s.</string>
32-    <string name="adb_error_key_store">Không thể tạo khóa để gỡ lỗi không dây.
33-\nĐiều này có thể do cơ chế KeyStore của thiết bị này bị hỏng.</string>
34-    <string name="adb_pair_required">Vui lòng thực hiện bước ghép nối trước.</string>

manager/src/main/res/values-th/strings.xml
63-    <string name="app_management_dialog_adb_is_limited_message">เป็นไปได้สูงที่ผู้ผลิตอุปกรณ์ของคุณจะจำกัดการอนุญาตของ adb &lt;p&gt;อาจมีวิธีแก้ไขสำหรับอุปกรณ์ของคุณใน&lt;b&gt;&lt;a href=\"%1$s\"&gt;เอกสารนี้&lt;/a&gt;&lt;/b&gt;</string>
64-    <string name="app_management_dialog_adb_is_limited_title">การอนุญาตของ adb นั้นจำกัด</string>
65-    <string name="home_learn_more_description">เรียนรู้การพัฒนาเพื่อใช้ร่วมกันกับ Shizuku</string>
66-    <string name="home_learn_more_title">เรียนรู้ Shizuku</string>
67:    <string name="home_app_management_view_authorized_apps">แตะเพื่อจัดการแอปที่ได้รับอนุญาต</string>
68:    <plurals name="home_app_management_authorized_apps_count">
69-        <item quantity="other">อนุญาตแล้ว %d แอปพลิเคชัน</item>
70-    </plurals>
71-    <string name="home_app_management_title">การจัดการแอปพลิเคชัน</string>
72-    <string name="home_root_button_restart">เริ่มใหม่</string>

manager/src/main/res/values-it/strings.xml
61-    <string name="terminal_tutorial_1_description">Se esistono files con lo stesso nome nella cartella selezionata, saranno cancellati.
62-\n
63-\nLa funzione di esportazione usa SAF (Storage Access Framework). Si segnala che MIUI impedisce la funzione SAF. Se utilizzate MIUI, dovrete probabilmente estrarre il file dall\'apk Shizuku o scaricarlo da GitHub.</string>
64-    <string name="home_terminal_description">Esegui comandi attraverso Shizuku nelle apps terminale che desiderate</string>
65:    <plurals name="home_app_management_authorized_apps_count">
66-        <item quantity="one">%d applicazione autorizzata</item>
67-        <item quantity="many">%d applicazioni autorizzate</item>
68-        <item quantity="other">%d applicazioni autorizzate</item>
69-    </plurals>
70:    <string name="home_app_management_view_authorized_apps">Premere per gestire le app autorizzate</string>
71-    <string name="app_management_dialog_adb_is_limited_title">Il permesso di adb è limitato</string>
72-    <string name="app_management_dialog_adb_is_limited_message">È molto probabile che il fabbricante del tuo dispositivo limiti i permessi di adb.&lt;p&gt;Ci potrebbe essere una soluzione per il vostro dispositivo in &lt;b&gt;&lt;a href=\"%1$s\"&gt;questo documento&lt;/a&gt;&lt;/b&gt;.</string>
73-    <string name="app_management_item_summary_requires_root">* richiede Shizuku in modalità root</string>
74-    <string name="home_learn_more_title">Impara Shizuku</string>

manager/src/main/res/values-id/strings.xml
51-    <string name="home_root_description_sui">Jika Anda menggunakan Magisk, Anda bisa coba %1$s. Untuk pengguna root, hal ini perlahan akan menggantikan Shizuku. Sebagai catatan, aplikasi yang sudah ada harus disesuaikan sedikit untuk menggunakan %2$s.</string>
52-    <string name="home_root_button_start">Mulai</string>
53-    <string name="home_root_button_restart">Mulai ulang</string>
54-    <string name="home_app_management_title">Manajemen Aplikasi</string>
55:    <plurals name="home_app_management_authorized_apps_count">
56-        <item quantity="other">%d aplikasi terdaftar</item>
57-    </plurals>
58:    <string name="home_app_management_view_authorized_apps">Ketuk untuk mengatur aplikasi terdaftar</string>
59-    <string name="home_learn_more_title">Pelajari Shizuku</string>
60-    <string name="app_management_dialog_adb_is_limited_title">Izin adb terbatas</string>
61-    <string name="app_management_dialog_adb_is_limited_message">Kemungkinan besar merk perangkat Anda membatasi perizinan adb.&lt;p&gt;Solusi untuk perangkat Anda mungkin ada pada &lt;b&gt;&lt;a href=\"%1$s\"&gt;dokumentasi ini&lt;/a&gt;&lt;/b&gt;.</string>
62-    <string name="app_management_item_summary_requires_root">* Shizuku harus dijalankan dengan root</string>

manager/src/main/res/values-hy/strings.xml
34-    <string name="app_management_dialog_adb_is_limited_message">Շատ հնարավոր է, որ Ձեր սարքի արտադրողը սահմանափակել է adb-ի թույլտվությունները։ &lt;p&gt;Հնարավոր լուծումները գտեք &lt;b&gt;&lt;a href=\"%1$s\"&gt;այստեղ&lt;/a&gt;&lt;/b&gt;։</string>
35-    <string name="app_management_dialog_adb_is_limited_title">Adb-ի թույլտվությունները սահմանափակված են</string>
36-    <string name="home_learn_more_description">Սովորեք ծրագրավորել Shizuku-ով կամ Shizuku-ն ուրիշ ծրագրերի հետ օգտագործել</string>
37-    <string name="home_learn_more_title">Սովորել Shizuku</string>
38:    <string name="home_app_management_view_authorized_apps">Սեղմեք, որպեսզի վավերացված ծրագրերը տիրապետելու համար</string>
39:    <plurals name="home_app_management_authorized_apps_count">
40-        <item quantity="one">Վավերացված է %d ծրագիր</item>
41-        <item quantity="other">Վավերացված է %d ծրագիր</item>
42-    </plurals>
43-    <string name="home_app_management_title">Ծրագրերի տիրապետում</string>

manager/src/main/res/values-hu/strings.xml
58-    <string name="home_root_button_start">Indítás</string>
59-    <string name="home_root_button_restart">Újraindítás</string>
60-    <!-- Home - Application management -->
61-    <string name="home_app_management_title">Alkalmazáskezelés</string>
62:    <plurals name="home_app_management_authorized_apps_count">
63-        <item quantity="one"><![CDATA[%d app engedélyezett]]></item>
64-        <item quantity="other"><![CDATA[%d app engedélyezett]]></item>
65-    </plurals>
66:    <string name="home_app_management_view_authorized_apps"><![CDATA[Érintse meg az engedélyezett alkalmazások kezeléséhez]]></string>
67-    <string name="home_app_management_empty">Itt jelennek meg azok az alkalmazások, amelyek Shizukut kértek vagy bejelentettek.</string>
68-    <!-- Home - Learn more -->
69-    <string name="home_learn_more_title">Tanulja a Shizukut</string>
70-    <string name="home_learn_more_description">Tanuljon meg fejlődni a Shizukuval</string>

manager/src/main/res/values-cs/strings.xml
38-    <string name="app_management_dialog_adb_is_limited_message">Je vysoce možné, že výrobce vašeho zařízení omezuje oprávnění adb. &lt;p&gt; V &lt;b&gt; &lt;a href=\"%1$s\"&gt; tomto dokumentu &lt;/a&gt; &lt;/b&gt; může být pro váš systém řešení.</string>
39-    <string name="app_management_dialog_adb_is_limited_title">Oprávnění adb je omezené</string>
40-    <string name="home_learn_more_description">Naučte se, jak vyvíjet aplikace s pomocí Shizuku</string>
41-    <string name="home_learn_more_title">Naučte se Shizuku</string>
42:    <string name="home_app_management_view_authorized_apps">Klepnutím můžete spravovat autorizované aplikace</string>
43:    <plurals name="home_app_management_authorized_apps_count">
44-        <item quantity="one">Autorizovaná %d aplikace</item>
45-        <item quantity="few">Autorizováno %d aplikací</item>
46-        <item quantity="other">Autorizovány %d aplikace</item>
47-    </plurals>

manager/src/main/res/values-tr/strings.xml
25-    <string name="home_status_service_version_update">Sürüm %2$s, %1$s&lt;br&gt;Sürüm %3$s, güncelleştirmek için yeniden başlatın</string>
26-    <string name="home_status_service_version">Sürüm %2$s, %1$s</string>
27-    <string name="home_status_service_not_running">%1$s çalışmıyor</string>
28-    <string name="home_status_service_is_running">%1$s çalışıyor</string>
29:    <plurals name="home_app_management_authorized_apps_count">
30-        <item quantity="one">Yetkilendirilmiş %d tane uygulama</item>
31-        <item quantity="other">Yetkilendirilmiş %d tane uygulama</item>
32-    </plurals>
33-    <string name="home_app_management_title">Uygulama yönetimi</string>
--
81-    <string name="app_management_dialog_adb_is_limited_message">Cihaz üreticinizin adb iznini sınırlaması son derece olasıdır. &lt;p&gt;Bu belgede&lt;b&gt;&lt;a href=\"%1$s\"&gt;sisteminiz için bir çözüm olabilir&lt;/a&gt;&lt;/b&gt;.</string>
82-    <string name="app_management_dialog_adb_is_limited_title">ADB’nin izni sınırlıdır</string>
83-    <string name="home_learn_more_description">Shizuku ile nasıl uygulama geliştireceğinizi öğrenin</string>
84-    <string name="home_learn_more_title">Daha fazlasını öğren</string>
85:    <string name="home_app_management_view_authorized_apps">Yetkilendirilmiş uygulamaları yönetmek için dokunun</string>
86-    <string name="settings_start_on_boot_summary">Rootlu cihazlar için, Shizuku sistem açılışı sırasında otomatik olarak başlayabilir</string>
87-    <string name="settings_start_on_boot">Sistem açılışında başlat (root)</string>
88-    <string name="grant_dialog_button_allow_always">Her zaman izin ver</string>
89-    <string name="grant_dialog_button_deny">Reddet</string>

manager/src/main/res/values/strings.xml
68-    <string name="home_root_button_restart">Restart</string>
69-
70-    <!-- Home - Application management -->
71-    <string name="home_app_management_title">Application management</string>
72:    <plurals name="home_app_management_authorized_apps_count">
73-        <item quantity="one"><![CDATA[Authorized %d application]]></item>
74-        <item quantity="other"><![CDATA[Authorized %d applications]]></item>
75-    </plurals>
76:    <string name="home_app_management_view_authorized_apps"><![CDATA[Tap to manage authorized apps]]></string>
77-    <string name="home_app_management_empty">Apps that has requested or declared Shizuku will show here.</string>
78-
79-    <!-- Home - Learn more -->
80-    <string name="home_learn_more_title">Learn Shizuku</string>
--
154-
155-    <!-- Starter -->
156-    <string name="starter">Starter</string>
157-    <string name="starting_root_shell" translatable="false">Starting root shell…</string>
158:    <string name="start_with_root_failed">Can\'t start service because root permission is not granted or this device is not rooted.</string>
159-
160-    <!-- Misc -->
161-    <string name="dialog_cannot_open_browser_title">Can\'t start browser</string>
162-    <string name="toast_copied_to_clipboard">%s\nhas been copied to clipboard.</string>

manager/src/main/res/values-uk/strings.xml
35-    <string name="home_adb_description">Для пристроїв без root потрібно використовувати ADB для запуску Shizuku (потрібне підключення до комп’ютера). Цей процес потрібно повторювати кожного разу, коли пристрій перезавантажується. Будь ласка, <b><a href="%1$s">прочитайте довідку</a></b>.</string>
36-    <string name="home_adb_title">Почніть з підключення до ПК</string>
37-    <string name="home_root_title"><![CDATA[Запустіть службу з root доступом]]></string>
38-    <string name="toast_copied_to_clipboard_with_text"><b>%s</b> скопійовано в буфер обміну.</string>
39:    <string name="home_app_management_view_authorized_apps"><![CDATA[Натисніть для перегляду авторизованих додатків]]></string>
40-    <string name="home_adb_dialog_view_command_message"><![CDATA[<font face="monospace">%1$s</font><br><br>* Є деякі інші міркування, будь ласка, підтвердьте, що ви прочитали довідку спочатку.]]></string>
41-    <string name="toast_copied_to_clipboard">%s
42-\nскопійовано в буфер обміну.</string>
43-    <string name="translation_contributors">Nederlands, vitalitk</string>
--
114-    <string name="notification_adb_pairing_working_title">Виконується створення пари</string>
115-    <string name="notification_adb_pairing_succeed_text">Тепер ви можете запустити сервіс Shizuku.</string>
116-    <string name="permission_description">Дозволити програмі використовувати Shizuku.</string>
117-    <string name="adb_pairing_tutorial_content_left_is_clickable">Зверніть увагу, на ліву частину \"Налагодження по Wi-Fi\" можна натиснути, при натисканні відкриється нова сторіна. Лише вмикати перемикач справа неправильно.</string>
118:    <plurals name="home_app_management_authorized_apps_count">
119-        <item quantity="one">Авторизовано %d програму</item>
120-        <item quantity="few">Авторизовано %d програми</item>
121-        <item quantity="many">Авторизовано %d програм</item>
122-        <item quantity="other">Авторизовано %d програм</item>
    ~/An/Shizuku_Molules    ext-experimental !27 ?13  
