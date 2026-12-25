❯ cd /home/Fernando/Android/Shizuku_Molules || exit 1

print '\n========== 1. START WIRELESS ADB VIEW HOLDER =========='
sed -n '1,260p' manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt

print '\n========== 2. ACCESSIBILITY SERVICE =========='
sed -n '1,240p' manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt

print '\n========== 3. DECLARACIÓN DEL SERVICIO =========='
rg -n -C 8 'WirelessAdbUnpairAccessibilityService|BIND_ACCESSIBILITY_SERVICE|accessibility_service' manager/src/main/AndroidManifest.xml manager/src/main/res

print '\n========== 4. ESTADO DE PAIRING =========='
rg -n -C 5 'AdbPairingState|WirelessAdbUiState|StartWirelessAdbViewHolder' manager/src/main/java

print '\n========== 5. RECURSOS RELACIONADOS =========='
rg -n -i 'wireless_adb|adb_unpair|adb_pair|accessibility_enable' manager/src/main/res

========== 1. START WIRELESS ADB VIEW HOLDER ==========
package moe.shizuku.manager.home

import moe.shizuku.manager.adb.WirelessAdbUnpairAccessibilityService

import android.content.Context
import rikka.shizuku.Shizuku

import android.content.Intent
import android.os.Build
import android.os.SystemProperties
import android.provider.Settings
import android.text.method.LinkMovementMethod
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.annotation.RequiresApi
import androidx.core.view.isVisible
import androidx.fragment.app.FragmentActivity
import moe.shizuku.manager.Helps
import moe.shizuku.manager.R
import moe.shizuku.manager.adb.AdbPairingTutorialActivity
import moe.shizuku.manager.databinding.HomeItemContainerBinding
import moe.shizuku.manager.databinding.HomeStartWirelessAdbBinding
import moe.shizuku.manager.ktx.toHtml
import moe.shizuku.manager.starter.StarterActivity
import moe.shizuku.manager.utils.CustomTabsHelper
import moe.shizuku.manager.utils.EnvironmentUtils
import rikka.core.content.asActivity
import rikka.html.text.HtmlCompat
import rikka.recyclerview.BaseViewHolder
import rikka.recyclerview.BaseViewHolder.Creator
import java.net.Inet4Address


data class WirelessAdbUiState(
    val running: Boolean,
    val paired: Boolean
)


class StartWirelessAdbViewHolder(
    private val binding: HomeStartWirelessAdbBinding,
    root: View
) :
    BaseViewHolder<WirelessAdbUiState>(root) {

    companion object {
        val CREATOR = Creator<WirelessAdbUiState> { inflater: LayoutInflater, parent: ViewGroup? ->
            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
            val inner = HomeStartWirelessAdbBinding.inflate(inflater, outer.root, true)
            StartWirelessAdbViewHolder(inner, outer.root)
        }
    }

    init {
        binding.button1.setOnClickListener { v: View ->
            if (Shizuku.pingBinder()) {
                ShizukuStopAction.show(v.context)
            } else {
                onAdbClicked(v.context)
            }
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            binding.button3.setOnClickListener { v: View ->
                CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_ANDROID11.get())
            }
            binding.button2.setOnClickListener { v: View ->
                if (data?.running == true) {
                    val context = v.context

                    if (!WirelessAdbUnpairAccessibilityService.isEnabled(context)) {
                        runCatching {
                            context.startActivity(
                                Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
                                    flags = Intent.FLAG_ACTIVITY_NEW_TASK
                                }
                            )
                        }.onFailure { error ->
                            android.util.Log.e(
                                "ShizukuWirelessAdb",
                                "Unable to open Accessibility settings",
                                error
                            )
                        }
                        android.widget.Toast.makeText(
                            context,
                            R.string.wireless_adb_accessibility_enable_hint,
                            android.widget.Toast.LENGTH_LONG
                        ).show()
                        return@setOnClickListener
                    }

                    WirelessAdbUnpairAccessibilityService.requestNavigation(context)

                    val packageName = "com.android.settings"
                    val tileIntent = Intent(
                        "android.service.quicksettings.action.QS_TILE_PREFERENCES"
                    ).apply {
                        setPackage(packageName)
                        putExtra(
                            Intent.EXTRA_COMPONENT_NAME,
                            android.content.ComponentName(
                                packageName,
                                "com.android.settings.development.qstile.DevelopmentTiles\$WirelessDebugging"
                            )
                        )
                        flags = Intent.FLAG_ACTIVITY_NEW_TASK or
                            Intent.FLAG_ACTIVITY_NO_HISTORY or
                            Intent.FLAG_ACTIVITY_CLEAR_TASK or
                            Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS
                    }

                    val fallbackIntent = Intent(
                        Settings.ACTION_APPLICATION_DEVELOPMENT_SETTINGS
                    ).apply {
                        putExtra(":settings:fragment_args_key", "toggle_adb_wireless")
                        flags = Intent.FLAG_ACTIVITY_NEW_TASK or
                            Intent.FLAG_ACTIVITY_NO_HISTORY or
                            Intent.FLAG_ACTIVITY_CLEAR_TASK or
                            Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS
                    }

                    runCatching {
                        context.startActivity(tileIntent)
                    }.recoverCatching {
                        context.startActivity(fallbackIntent)
                    }.onFailure { error ->
                        WirelessAdbUnpairAccessibilityService.cancelNavigation(context)
                        android.util.Log.e(
                            "ShizukuWirelessAdb",
                            "Unable to open Wireless debugging settings",
                            error
                        )
                    }
                } else {
                    onPairClicked(v.context)
                }
            }
            binding.text1.movementMethod = LinkMovementMethod.getInstance()
            binding.text1.text = context.getString(R.string.home_wireless_adb_description)
                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
        } else {
            binding.text1.text = context.getString(R.string.home_wireless_adb_description_pre_11)
                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
            binding.button2.isVisible = false
            binding.button3.isVisible = false
        }
    }

    override fun onBind() {
        val state = data ?: return

        binding.button1.setText(
            if (state.running) R.string.home_wireless_adb_button_stop
            else R.string.home_root_button_start
        )
        binding.button1.setIconResource(
            if (state.running) R.drawable.ic_server_stop_24dp
            else R.drawable.ic_server_start_24dp
        )
        binding.button2.setText(
            if (state.running) R.string.adb_unpair
            else R.string.adb_pair
        )
    }

    private fun onAdbClicked(context: Context) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            AdbDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
            return
        }

        val port = EnvironmentUtils.getAdbTcpPort()
        if (port > 0) {
            val host = "127.0.0.1"
            val intent = Intent(context, StarterActivity::class.java).apply {
                putExtra(StarterActivity.EXTRA_IS_ROOT, false)
                putExtra(StarterActivity.EXTRA_HOST, host)
                putExtra(StarterActivity.EXTRA_PORT, port)
            }
            context.startActivity(intent)
        } else {
            WadbNotEnabledDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
        }
    }

    @RequiresApi(Build.VERSION_CODES.R)
    private fun onPairClicked(context: Context) {
        if ((context.display?.displayId ?: -1) > 0) {
            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
            // pairing dialog can be displayed simultaneously with Shizuku.
            // Input from notification is harder to use under this situation.
            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
        } else {
            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
        }
    }
}

========== 2. ACCESSIBILITY SERVICE ==========
package moe.shizuku.manager.adb

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.GestureDescription
import android.content.ComponentName
import android.content.Context
import android.graphics.Path
import android.graphics.Rect
import android.os.Handler
import android.os.Looper
import android.provider.Settings
import android.view.accessibility.AccessibilityEvent
import android.view.accessibility.AccessibilityNodeInfo

/**
 * One-shot navigation to the details of the paired device named "shizuku".
 *
 * The service only receives events from com.android.settings and only acts
 * after an explicit request from the Unpair button.
 *
 * It never invokes Forget or any unpair API. The user performs that action.
 */
class WirelessAdbUnpairAccessibilityService : AccessibilityService() {

    private val handler = Handler(Looper.getMainLooper())

    private val scan = Runnable {
        if (!isNavigationRequested(this)) return@Runnable

        val root = runCatching { rootInActiveWindow }.getOrNull()
            ?: return@Runnable

        if (root.packageName?.toString() != SETTINGS_PACKAGE) return@Runnable

        if (findExact(root, WIRELESS_TITLE) == null ||
            findExact(root, PAIRED_TITLE) == null
        ) return@Runnable

        val device = findExact(root, DEVICE_NAME) ?: return@Runnable
        if (!device.isVisibleToUser) return@Runnable

        if (tapRow(device)) {
            cancelNavigation(this)
            android.util.Log.i(TAG, "Opened details for paired device shizuku")
        }
    }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        if (event == null) return
        if (!isNavigationRequested(this)) return
        if (event.packageName?.toString() != SETTINGS_PACKAGE) return

        handler.removeCallbacks(scan)
        handler.postDelayed(scan, SCAN_DELAY_MS)
    }

    override fun onInterrupt() {
        handler.removeCallbacks(scan)
    }

    override fun onDestroy() {
        handler.removeCallbacksAndMessages(null)
        super.onDestroy()
    }

    private fun findExact(
        node: AccessibilityNodeInfo,
        expected: String
    ): AccessibilityNodeInfo? {
        if (!node.isVisibleToUser) return null

        val text = node.text?.toString()?.trim()
        val description = node.contentDescription?.toString()?.trim()

        if (text.equals(expected, ignoreCase = true) ||
            description.equals(expected, ignoreCase = true)
        ) return node

        for (i in 0 until node.childCount) {
            val child = node.getChild(i) ?: continue
            findExact(child, expected)?.let { return it }
        }
        return null
    }

    private fun tapRow(node: AccessibilityNodeInfo): Boolean {
        var row: AccessibilityNodeInfo? = node
        while (row != null && !row.isClickable) {
            row = row.parent
        }

        val target = row ?: node
        val bounds = Rect()
        target.getBoundsInScreen(bounds)
        if (bounds.isEmpty) return false

        val path = Path().apply {
            moveTo(bounds.exactCenterX(), bounds.exactCenterY())
        }

        val gesture = GestureDescription.Builder()
            .addStroke(
                GestureDescription.StrokeDescription(path, 0, TAP_DURATION_MS)
            )
            .build()

        return runCatching {
            dispatchGesture(gesture, null, null)
        }.getOrDefault(false)
    }

    companion object {
        private const val TAG = "ShizukuWirelessAdb"
        private const val SETTINGS_PACKAGE = "com.android.settings"
        private const val WIRELESS_TITLE = "Wireless debugging"
        private const val PAIRED_TITLE = "Paired devices"
        private const val DEVICE_NAME = "shizuku"
        private const val PREFS = "wireless_adb_unpair_navigation"
        private const val REQUESTED = "requested"
        private const val SCAN_DELAY_MS = 300L
        private const val TAP_DURATION_MS = 60L

        fun isEnabled(context: Context): Boolean {
            val enabled = Settings.Secure.getString(
                context.contentResolver,
                Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
            ) ?: return false

            val expected = ComponentName(
                context,
                WirelessAdbUnpairAccessibilityService::class.java
            ).flattenToString()

            return enabled.split(':').any {
                it.equals(expected, ignoreCase = true)
            }
        }

        fun requestNavigation(context: Context) {
            context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
                .edit().putBoolean(REQUESTED, true).apply()
        }

        fun cancelNavigation(context: Context) {
            context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
                .edit().remove(REQUESTED).apply()
        }

        private fun isNavigationRequested(context: Context): Boolean =
            context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
                .getBoolean(REQUESTED, false)
    }
}

========== 3. DECLARACIÓN DEL SERVICIO ==========
manager/src/main/AndroidManifest.xml
167-            android:name=".ShizukuManagerProvider"
168-            android:authorities="${applicationId}.shizuku"
169-            android:directBootAware="true"
170-            android:enabled="true"
171-            android:exported="true"
172-            android:multiprocess="false"
173-            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
174-            <service
175:            android:name=".adb.WirelessAdbUnpairAccessibilityService"
176:            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
177-            android:exported="true"
178-            android:label="@string/wireless_adb_accessibility_label">
179-            <intent-filter>
180-                <action android:name="android.accessibilityservice.AccessibilityService" />
181-            </intent-filter>
182-            <meta-data
183-                android:name="android.accessibilityservice"
184-                android:resource="@xml/wireless_adb_unpair_accessibility" />
185-        </service>
186-
187-
188-        <service
189-            android:name=".adb.AdbPairingAccessibilityService"
190:            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
191-            android:exported="true">
192-            <intent-filter>
193-                <action android:name="android.accessibilityservice.AccessibilityService" />
194-            </intent-filter>
195-            <meta-data
196-                android:name="android.accessibilityservice"
197-                android:resource="@xml/adb_pairing_accessibility" />
198-        </service>

========== 4. ESTADO DE PAIRING ==========
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
236-        val title: String
237-        val text: String?
238-
239-        if (success) {
240-            Log.i(tag, "Pair succeed")
241:            AdbPairingState.setPaired(true)
242-
243-            title = getString(R.string.notification_adb_pairing_succeed_title)
244-            text = getString(R.string.notification_adb_pairing_succeed_text)
245-
246-            stopSearch()

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
3-import moe.shizuku.manager.ShizukuSettings
4-
5-/**
6- * UI-only pairing indicator. Does not modify ADB keys or system authorization.
7- */
8:object AdbPairingState {
9-
10-    const val KEY_PAIRED = "adb_pairing_visual_paired"
11-
12-    fun isPaired(): Boolean =
13-        ShizukuSettings.getPreferences().getBoolean(KEY_PAIRED, false)

manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
3-import android.content.Context
4-import android.util.Log
5-import com.google.android.material.dialog.MaterialAlertDialogBuilder
6-import dev.dspaula.ext.app.ExtAppComposition
7-import moe.shizuku.manager.R
8:import moe.shizuku.manager.adb.AdbPairingState
9-import rikka.shizuku.Shizuku
10-
11-/**
12- * Shared manual-stop flow for the home card and the options menu.
13- */

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
27-import kotlinx.coroutines.currentCoroutineContext
28-import kotlinx.coroutines.ensureActive
29-import kotlinx.coroutines.launch
30-import androidx.lifecycle.viewModelScope
31-import moe.shizuku.manager.R
32:import moe.shizuku.manager.adb.AdbPairingState
33-import moe.shizuku.manager.ShizukuSettings
34-import moe.shizuku.manager.adb.*
35-import moe.shizuku.manager.databinding.AdbPairDialogBinding
36-import rikka.lifecycle.viewModels
37-import java.net.ConnectException
--
210-                    it.start()
211-                }
212-
213-                currentCoroutineContext().ensureActive()
214-                if (success) {
215:                    AdbPairingState.setPaired(true)
216-                    _result.postValue(null)
217-                } else {
218-                    _result.postValue(AdbPairingProtocolException())
219-                }
220-            } catch (e: CancellationException) {

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
16-import kotlinx.coroutines.CancellationException
17-import kotlinx.coroutines.Dispatchers
18-import kotlinx.coroutines.launch
19-import kotlinx.coroutines.withContext
20-import moe.shizuku.manager.R
21:import moe.shizuku.manager.adb.AdbPairingState
22-import moe.shizuku.manager.ShizukuSettings
23-import moe.shizuku.manager.app.AppBarActivity
24-import moe.shizuku.manager.databinding.AboutDialogBinding
25-import moe.shizuku.manager.databinding.HomeActivityBinding
26-import moe.shizuku.manager.ktx.toHtml
--
59-    private val appsModel by appsViewModel()
60-    private val adapter by unsafeLazy { HomeAdapter(homeModel, appsModel) }
61-    private val pairingPreferences by lazy { ShizukuSettings.getPreferences() }
62-    private val pairingPreferenceListener =
63-        SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
64:            if (key == AdbPairingState.KEY_PAIRED) {
65-                adapter.updateData()
66-            }
67-        }
68-
69-    override fun onCreate(savedInstanceState: Bundle?) {

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
30-import rikka.recyclerview.BaseViewHolder
31-import rikka.recyclerview.BaseViewHolder.Creator
32-import java.net.Inet4Address
33-
34-
35:data class WirelessAdbUiState(
36-    val running: Boolean,
37-    val paired: Boolean
38-)
39-
40-
41:class StartWirelessAdbViewHolder(
42-    private val binding: HomeStartWirelessAdbBinding,
43-    root: View
44-) :
45:    BaseViewHolder<WirelessAdbUiState>(root) {
46-
47-    companion object {
48:        val CREATOR = Creator<WirelessAdbUiState> { inflater: LayoutInflater, parent: ViewGroup? ->
49-            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
50-            val inner = HomeStartWirelessAdbBinding.inflate(inflater, outer.root, true)
51:            StartWirelessAdbViewHolder(inner, outer.root)
52-        }
53-    }
54-
55-    init {
56-        binding.button1.setOnClickListener { v: View ->

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
1-package moe.shizuku.manager.home
2-
3-import android.os.Build
4:import moe.shizuku.manager.adb.AdbPairingState
5-import moe.shizuku.manager.management.AppsViewModel
6-import moe.shizuku.manager.utils.EnvironmentUtils
7-import moe.shizuku.manager.utils.UserHandleCompat
8-import rikka.recyclerview.IdBasedRecyclerViewAdapter
9-import rikka.recyclerview.IndexCreatorPool
--
66-                    EnvironmentUtils.getAdbTcpPort() > 0
67-
68-            // Keep this card visible while running so its main button can stop Shizuku.
69-            if (running || wirelessAdbAvailable) {
70-                addItem(
71:                    StartWirelessAdbViewHolder.CREATOR,
72:                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
73-                    ID_START_WADB
74-                )
75-            }
76-
77-            if (!running) {

========== 5. RECURSOS RELACIONADOS ==========
manager/src/main/res/values-pt/strings.xml
22:    <string name="notification_adb_pairing_retry">Repetir</string>
23:    <string name="notification_adb_pairing_failed_title">Pareamento falhou</string>
24:    <string name="notification_adb_pairing_succeed_text">Você pode iniciar o serviço Shizuku agora.</string>
25:    <string name="notification_adb_pairing_succeed_title">Pareamento bem sucedido</string>
26:    <string name="notification_adb_pairing_working_title">Emparelhamento em progresso</string>
27:    <string name="notification_adb_pairing_stop_searching">Parar pesquisa</string>
28:    <string name="notification_adb_pairing_service_found_title">Serviço de emparelhamento encontrado</string>
29:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
30:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
31:    <string name="notification_channel_adb_pairing">Emparelhamento de depuração sem fio</string>
79:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Alguns sistemas (como o MIUI) não permitem que aplicativos acessem a rede quando não estiverem visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Desative os recursos de otimização de bateria para Shizuku sistemas.</string>
80:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão de rede.</string>
81:    <string name="adb_pairing_tutorial_content_finish">Volte ao Shizuku e inicie o Shizuku.</string>
82:    <string name="adb_pairing_tutorial_content_left_is_clickable">Observe que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocar nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
83:    <string name="adb_pairing_tutorial_content_miui_2">Caso contrário, talvez você não consiga inserir o código de pareamento da notificação.</string>
84:    <string name="adb_pairing_tutorial_content_miui">Os usuários do MIUI podem precisar mudar o estilo de notificação para \"Android\" de \"Notificação\" - \"Sombra de notificação\" nas configurações do sistema.</string>
85:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de emparelhamento precisa que você interaja com uma notificação de Shizuku. Por favor, permita que Shizuku mostre notificações.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código na notificação para concluir o emparelhamento.</string>
87:    <string name="adb_pairing_tutorial_content_steps">Digite \"Opções do desenvolvedor\" - \"Depuração sem fio\". Toque em \"Emparelhar dispositivo com código de emparelhamento\", você verá um código de seis dígitos.</string>
88:    <string name="adb_pairing_tutorial_content_notification">Uma notificação de Shizuku ajudará você a concluir o emparelhamento.</string>
89:    <string name="adb_pairing_tutorial_title">Emparelhe Shizuku com seu dispositivo</string>
92:    <string name="adb_pair_required">Por favor, passe primeiro pela etapa de emparelhamento.</string>
95:    <string name="adb_pairing_requires_multi_window_reason">O sistema requer a caixa de diálogo de emparelhamento sempre visível, usando o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
96:    <string name="adb_pairing_requires_multi_window">Por favor, entre primeiro no modo de tela dividida (várias janelas).</string>
97:    <string name="dialog_adb_pairing_message">Inicie o emparelhamento seguindo as seguintes etapas: \"Opções do desenvolvedor\" - \"Depuração sem fio\" - \"Emparelhando o dispositivo usando o código de emparelhamento\".
100:    <string name="dialog_wireless_adb_not_enabled">A depuração sem fio não está habilitada.
104:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
105:    <string name="dialog_adb_pairing_discovery">Procurando serviço de pareamento</string>
106:    <string name="dialog_adb_pairing_title">Emparelhar com dispositivo</string>
107:    <string name="adb_pairing">Emparelhamento</string>
114:    <string name="home_wireless_adb_view_guide_button">Guia passo a passo</string>
115:    <string name="home_wireless_adb_description_pre_11">Antes do Android 11, é necessário conectar-se a um computador para ativar a depuração sem fio.</string>
116:    <string name="home_wireless_adb_description">No Android 11 ou superior, você pode ativar a depuração sem fio e iniciar o Shizuku diretamente do seu dispositivo, sem conectar a um computador.&lt;p&gt;Veja o guia passo a passo primeiro.</string>
117:    <string name="home_wireless_adb_title">Iniciar via depuração sem fio</string>

manager/src/main/res/values-zh-rCN/strings.xml
57:    <string name="adb_pairing">配对</string>
58:    <string name="dialog_adb_pairing_title">与设备配对</string>
59:    <string name="dialog_adb_pairing_paring_code">配对码</string>
62:    <string name="home_wireless_adb_title"><![CDATA[通过无线调试启动]]></string>
63:    <string name="home_wireless_adb_description"><![CDATA[在 Android 11 或更高版本上，您可以直接从您的设备启用无线调试并启动 Shizuku，无需连接到计算机。<p>请先查看分步骤指南。]]></string>
68:    <string name="adb_pairing_requires_multi_window">请先进入分屏（多窗口）模式。</string>
70:    <string name="adb_pair_required">请先进行配对步骤。</string>
71:    <string name="adb_pairing_requires_multi_window_reason">系统要求配对对话框始终可见，使用分屏模式是使此应用和系统对话框同时可见的唯一方法。</string>
77:    <string name="dialog_adb_pairing_discovery">正在搜索配对服务</string>
78:    <string name="dialog_wireless_adb_not_enabled">无线调试未启用。
80:    <string name="dialog_adb_pairing_message">请跟随下面的步骤开始配对：“开发者选项” - “无线调试” - “使用配对码配对设备”。
103:    <string name="adb_pairing_tutorial_title">将 Shizuku 与您的设备配对</string>
104:    <string name="adb_pairing_tutorial_content_steps">进入“开发者选项”-“无线调试”。点按“使用配对码配对设备”，您将看到一个六位数字代码。</string>
105:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中输入代码来完成配对。</string>
106:    <string name="adb_pairing_tutorial_content_finish">返回到 Shizuku 并启动 Shizuku。</string>
107:    <string name="notification_channel_adb_pairing">无线调试配对</string>
108:    <string name="notification_adb_pairing_input_paring_code">输入配对码</string>
109:    <string name="notification_adb_pairing_searching_for_service_title">正在搜索配对服务</string>
110:    <string name="notification_adb_pairing_service_found_title">已找到配对服务</string>
111:    <string name="notification_adb_pairing_stop_searching">停止搜索</string>
112:    <string name="notification_adb_pairing_working_title">正在进行配对</string>
113:    <string name="notification_adb_pairing_succeed_title">配对成功</string>
114:    <string name="notification_adb_pairing_succeed_text">您现在可以启动 Shizuku 服务了。</string>
115:    <string name="notification_adb_pairing_failed_title">配对失败</string>
116:    <string name="notification_adb_pairing_retry">重试</string>
117:    <string name="adb_pairing_tutorial_content_notification_blocked">配对过程需要您与 Shizuku 的通知交互。请允许 Shizuku 发布通知。</string>
119:    <string name="adb_pairing_tutorial_content_miui">MIUI 用户可能需要在系统设置中从“通知管理”-“通知显示设置”将通知样式切换为“原生样式”。</string>
120:    <string name="adb_pairing_tutorial_content_miui_2">否则，您可能会无法从通知输入配对码。</string>
121:    <string name="adb_pairing_tutorial_content_notification">一条来自 Shizuku 的通知将帮助您完成配对。</string>
122:    <string name="adb_pairing_tutorial_content_left_is_clickable">请注意，“无线调试”选项的左侧是可点击的，点按它将打开一个新的页面。仅打开右侧的开关是错误的。</string>
123:    <string name="home_wireless_adb_description_pre_11"><![CDATA[在 Android 11 之前，需要连接到计算机才能启用无线调试。]]></string>
124:    <string name="home_wireless_adb_view_guide_button">分步骤指南</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要访问本地网络。它由网络权限控制。</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系统（例如 MIUI）不允许应用在不可见时访问网络，即使应用已按标准使用前台服务。请在此类系统上为 Shizuku 禁用电池优化功能。</string>

manager/src/main/res/values-pt-rBR/strings.xml
61:    <string name="adb_pair_required">Execute o primeiro passo de pareamento.</string>
64:    <string name="adb_pairing_requires_multi_window_reason">O sistema necessita da caixa de diálogo de pareamento sempre visível. Usar o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
65:    <string name="adb_pairing_requires_multi_window">Primeiramente, ative o modo de janela dividida, por favor.</string>
66:    <string name="dialog_adb_pairing_message">Comece o pareamento seguindo às etapas: \"Opções do Desenvolvedor\" → \"Depuração por Wi-Fi\" → \"Parear aparelho usando um código de pareamento\".
69:    <string name="dialog_wireless_adb_not_enabled">A Depuração via Wireless não está ativada.
73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
74:    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
75:    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
76:    <string name="adb_pairing">Vinculando</string>
77:    <string name="adb_unpair">Desvincular</string>
85:    <string name="home_wireless_adb_title">Começar pela Depuração via Wireless</string>
104:    <string name="notification_adb_pairing_failed_title">Falha no pareamento</string>
105:    <string name="adb_pairing_tutorial_content_miui">Os usuários da MIUI podem precisar mudar o estilo de notificação de \"MIUI\" para \"Android\". Para isso, acesse \"Configurações\", em seguida toque em \"Notificações\", em seguida toque em \"Área de Notificação\". Se você não usa MIUI, ignore isso.</string>
106:    <string name="notification_adb_pairing_succeed_title">Pareamento concluído</string>
107:    <string name="adb_pairing_tutorial_content_steps">Acesse as \"Opções do desenvolvedor\", em seguida \"Depuração por Wi-Fi\". Toque em \"Parear o dispositivo com código de pareamento\", você verá um código de seis dígitos.</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código de 6 dígitos na notificação para concluir o pareamento.</string>
109:    <string name="adb_pairing_tutorial_content_notification">Uma notificação do Shizuku ajudará você a concluir o pareamento.</string>
110:    <string name="notification_adb_pairing_service_found_title">Serviço de pareamento encontrado</string>
111:    <string name="notification_adb_pairing_stop_searching">Parar de procurar</string>
112:    <string name="notification_adb_pairing_working_title">Processando pareamento</string>
113:    <string name="notification_adb_pairing_succeed_text">Agora, você pode iniciar o serviço do Shizuku.</string>
114:    <string name="adb_pairing_tutorial_title">Parear Shizuku com seu dispositivo</string>
115:    <string name="home_wireless_adb_description">No Android 11 ou superior, você pode ativar a Depuração via Wireless e iniciar o Shizuku diretamente do seu dispositivo, sem se conectar a um computador. &lt;p&gt; Primeiro, consulte esse guia passo a passo.</string>
116:    <string name="home_wireless_adb_description_pre_11">Antes do Android 11, é necessário conectar-se a um computador para habilitar a Depuração via Wireless.</string>
117:    <string name="home_wireless_adb_view_guide_button">Guia passo a passo</string>
118:    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
120:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
121:    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
122:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
123:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
124:    <string name="notification_adb_pairing_retry">Tentar novamente</string>
125:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
126:    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
127:    <string name="adb_pairing_tutorial_content_miui_2">‎Caso contrário, você pode não conseguir inserir o código de paring a partir da notificação.</string>
128:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão da rede.</string>
139:    <string name="adb_pair">Vincular</string>
140:    <string name="adb_paired">Vinculado</string>
141:    <string name="dialog_adb_pairing_failed">Não foi possível concluir o pareamento. Verifique o código e tente novamente.</string>
142:    <string name="adb_pairing_accessibility_description">Lê o código temporário de pareamento da depuração sem fio quando a janela do sistema é exibida.</string>

manager/src/main/res/values-hu/strings.xml
20:    <string name="home_wireless_adb_title"><![CDATA[Kezdje a vezeték nélküli hibakereséssel]]></string>
21:    <string name="home_wireless_adb_description"><![CDATA[Android 11 vagy újabb rendszeren engedélyezheti a vezeték nélküli hibakeresést, és közvetlenül az eszközéről indíthatja el a Shizukut, anélkül, hogy számítógéphez csatlakozna..<p>Először tekintse meg a lépésről lépésre szóló útmutatót.]]></string>
22:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Az Android 11 előtt a vezeték nélküli hibakeresés engedélyezéséhez csatlakozni kell egy számítógéphez.]]></string>
23:    <string name="home_wireless_adb_view_guide_button">Lépésről-lépésre útmutató</string>
29:    <string name="adb_pairing">Párosítás</string>
30:    <string name="dialog_adb_pairing_title">Párosítás a készülékkel</string>
31:    <string name="dialog_adb_pairing_discovery">Párosítási szolgáltatás keresése</string>
32:    <string name="dialog_adb_pairing_paring_code">Párosítási kód</string>
35:    <string name="dialog_wireless_adb_not_enabled">Vezeték nélküli hibakeresés nincs engedélyezve.\nNe feledje, hogy az Android 11 előtt a vezeték nélküli hibakeresés engedélyezéséhez számítógépes csatlakozásra van szükség.</string>
36:    <string name="dialog_adb_pairing_message">Kezdje el a párosítást a következő lépésekkel: \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" - \"Eszköz párosítása párosítási kóddal\".\n\nA párosítási folyamat megkezdése után beírhatja a párosítási kódot.</string>
37:    <string name="adb_pairing_requires_multi_window">Kérjük, először lépjen az osztott képernyős (több ablakos) módba.</string>
38:    <string name="adb_pairing_requires_multi_window_reason">A rendszer megköveteli, hogy a párosítási párbeszédpanel mindig látható legyen, az osztott képernyős mód az egyetlen módja annak, hogy ez az alkalmazás és a rendszer párbeszédpanel egyszerre látható legyen.</string>
40:    <string name="adb_pair_required">Kérjük először végezze el a párosítási lépést.</string>
43:    <string name="adb_pairing_tutorial_title">Párosítsa a Shizukut készülékével</string>
44:    <string name="adb_pairing_tutorial_content_notification">A Shizuku értesítése segít a párosítás befejezésében.</string>
45:    <string name="adb_pairing_tutorial_content_steps">Lépjen a \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" menüpontra. Koppintson az \"Eszköz párosítása párosítási kóddal\" lehetőségre, és megjelenik egy hatjegyű kód.</string>
46:    <string name="adb_pairing_tutorial_content_enter_pairing_code">A párosítás befejezéséhez írja be az értesítésben lévő kódot.</string>
47:    <string name="adb_pairing_tutorial_content_notification_blocked">A párosítási folyamat során kapcsolatba kell lépni Shizuku értesítésével. Kérjük, engedélyezze a Shizukunak, hogy értesítéseket tegyen közzé.</string>
48:    <string name="adb_pairing_tutorial_content_miui">Előfordulhat, hogy a MIUI-felhasználóknak át kell váltaniuk az értesítési stílust \"Android\"-ra a \"Értesítés\" - \"Értesítési árnyék\" lehetőségről a rendszerbeállításokban.</string>
49:    <string name="adb_pairing_tutorial_content_miui_2">Ellenkező esetben előfordulhat, hogy nem tudja megadni a párosítási kódot az értesítésből.</string>
50:    <string name="adb_pairing_tutorial_content_left_is_clickable">Felhívjuk figyelmét, hogy a \"Vezeték nélküli hibakeresés\" opció bal oldali része kattintható, rákattintva egy új oldal nyílik meg. A jobb oldali kapcsoló bekapcsolása helytelen.</string>
51:    <string name="adb_pairing_tutorial_content_finish">Vissza és Shizuku elindítása.</string>
52:    <string name="adb_pairing_tutorial_content_network">A Shizukunak hozzá kell férnie a helyi hálózathoz. A hálózati engedély vezérli.</string>
53:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Egyes rendszerek (például a MIUI) nem engedélyezik az alkalmazások számára, hogy hozzáférjenek a hálózathoz ha nem láthatók, még akkor sem, ha az alkalmazás alapértelmezés szerint előtérbeli szolgáltatást használ. Kapcsolja ki a Shizuku akku optimalizálási funkcióit az ilyen rendszereken.</string>
117:    <string name="notification_channel_adb_pairing">Vezeték nélküli hibakeresés pairing</string>
118:    <string name="notification_adb_pairing_input_paring_code">Írja be a párosítási kódot</string>
119:    <string name="notification_adb_pairing_searching_for_service_title">Párosítási szolgáltatás keresése</string>
120:    <string name="notification_adb_pairing_service_found_title">Párosítási szolgáltatás található</string>
121:    <string name="notification_adb_pairing_stop_searching">A keresés leállítása</string>
122:    <string name="notification_adb_pairing_working_title">A párosítás folyamatban</string>
123:    <string name="notification_adb_pairing_succeed_title">A párosítás sikeres</string>
124:    <string name="notification_adb_pairing_succeed_text">Most elindíthatja a Shizuku szolgáltatást.</string>
125:    <string name="notification_adb_pairing_failed_title">A párosítás nem sikerült</string>
126:    <string name="notification_adb_pairing_retry">Újra</string>

manager/src/main/res/values-ko/strings.xml
3:    <string name="dialog_adb_pairing_message">\"개발자 옵션\" - \"무선 디버깅\" - \"페어링 코드로 기기 페어링\" 순으로 페어링을 시작해주세요.
6:    <string name="adb_pairing_requires_multi_window_reason">시스템에서 페어링 대화 상자를 항상 표시하도록 해야합니다. 화면 분할을 사용하는 것이 앱과 시스템 대화 상자를 동시에 표시할 수 있는 유일한 방법입니다.</string>
14:    <string name="home_wireless_adb_title">무선 디버깅으로 시작</string>
16:    <string name="adb_pairing_requires_multi_window">먼저 화면 분할 (멀티 윈도우) 모드로 진입하세요.</string>
21:    <string name="adb_pairing">페어링</string>
22:    <string name="dialog_adb_pairing_title">기기와 페어링</string>
23:    <string name="dialog_adb_pairing_paring_code">페어링 코드</string>
26:    <string name="dialog_adb_pairing_discovery">페어링 서비스 검색 중</string>
27:    <string name="adb_pair_required">페어링 단계를 먼저 진행하세요.</string>
72:    <string name="dialog_wireless_adb_not_enabled">무선 디버깅을 사용하고 있지 않습니다.
88:    <string name="adb_pairing_tutorial_content_notification">Shizuku의 알림이 페어링을 완료하는 데 도움이 될 수도 있습니다.</string>
89:    <string name="adb_pairing_tutorial_content_enter_pairing_code">알림에 코드를 입력하면 페어링이 완료됩니다.</string>
90:    <string name="adb_pairing_tutorial_content_miui">MIUI 사용자는 시스템 설정의 \"알림\" - \"알림 창\"에서 알림 스타일을 \"Android\"로 전환해야 합니다.</string>
91:    <string name="adb_pairing_tutorial_content_miui_2">그렇지 않으면 알림에서 페어링 코드를 입력하지 못할 수 있습니다.</string>
96:    <string name="notification_adb_pairing_searching_for_service_title">페어링 서비스 검색중</string>
97:    <string name="notification_adb_pairing_failed_title">페어링 실패</string>
104:    <string name="notification_channel_adb_pairing">무선 디버깅 페어링</string>
105:    <string name="notification_adb_pairing_input_paring_code">페어링 코드 입력</string>
106:    <string name="adb_pairing_tutorial_title">기기와 Shizuku 페어링</string>
107:    <string name="notification_adb_pairing_working_title">페어링 진행 중</string>
108:    <string name="notification_adb_pairing_succeed_title">페어링 성공</string>
109:    <string name="notification_adb_pairing_succeed_text">지금 Shizuku 서비스를 시작할 수 있습니다.</string>
110:    <string name="adb_pairing_tutorial_content_steps">\"개발자 옵션\" - \"무선 디버깅\"을 선택합니다. \"페어링 코드로 장치 페어링\"을 탭하면 6자리 코드가 표시됩니다.</string>
111:    <string name="home_wireless_adb_description">Android 11 또는 그 이상 버전에서는 컴퓨터에 연결하지 않아도 무선 디버깅을 활성화하하여 기기에서 직접 Shizuku를 시작할 수 있습니다.&lt;p&gt;단계별 가이드를 먼저 확인하세요.</string>
112:    <string name="home_wireless_adb_description_pre_11">Android 11 이전에서는 무선 디버깅을 활성화하기 위해 컴퓨터에 연결해야 합니다.</string>
113:    <string name="home_wireless_adb_view_guide_button">단계별 가이드</string>
114:    <string name="adb_pairing_tutorial_content_finish">Shizuku로 돌아가서 Shizuku를 시작하세요.</string>
115:    <string name="notification_adb_pairing_service_found_title">페어링 서비스를 찾았습니다</string>
116:    <string name="notification_adb_pairing_stop_searching">검색 중지</string>
117:    <string name="notification_adb_pairing_retry">재시도</string>
119:    <string name="adb_pairing_tutorial_content_notification_blocked">페어링 프로세스에서는 Shizuku의 알림과 상호 작용해야 합니다. Shizuku가 알림을 게시하도록 허용하십시오.</string>
124:    <string name="adb_pairing_tutorial_content_left_is_clickable">\"무선 디버깅\" 옵션의 왼쪽 부분을 클릭할 수 있으며, 탭하면 새 페이지가 열립니다. 오른쪽의 스위치를 켜는 것만으로는 올바르지 않습니다.</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku는 로컬 네트워크에 액세스해야 합니다. 네트워크 권한에 의해 제어됩니다.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">일부 시스템(예: MIUI)은 앱이 포그라운드 서비스를 표준으로 사용하더라도 앱이 보이지 않을 때 네트워크에 액세스하는 것을 허용하지 않습니다. 이러한 시스템에서 Shizuku의 배터리 최적화 기능을 비활성화하세요.</string>

manager/src/main/res/values-ru/strings.xml
51:    <string name="adb_pair_required">Пожалуйста, сперва пройдите процедуру сопряжения.</string>
54:    <string name="adb_pairing_requires_multi_window_reason">Системе нужно постоянно видеть диалоговое окно сопряжения, и многооконный режим – это единственный способ вывести на экран и это приложение, и системное окно одновременно.</string>
55:    <string name="adb_pairing_requires_multi_window">Пожалуйста, сначала активируйте режим разделения экрана (многооконный режим).</string>
56:    <string name="dialog_adb_pairing_message">Пожалуйста, для подключения выполните следующие шаги: «Для разработчиков» – «Отладка по Wi-Fi» – «Подключиться к устройству, используя код».
59:    <string name="dialog_wireless_adb_not_enabled">Отладка по Wi-Fi не включена.
63:    <string name="dialog_adb_pairing_paring_code">Код сопряжения</string>
64:    <string name="dialog_adb_pairing_discovery">Поиск службы соединения</string>
65:    <string name="dialog_adb_pairing_title">Сопряжение с устройством</string>
66:    <string name="adb_pairing">Сопряжение</string>
73:    <string name="home_wireless_adb_title">Запуск через отладку по Wi-Fi</string>
104:    <string name="home_wireless_adb_description">На Android 11 или выше Вы можете включить отладку по Wi-Fi без дополнительного ПО, без подключения к компьютеру. Пожалуйста, сперва просмотрите инструкцию</string>
105:    <string name="adb_pairing_tutorial_content_miui">На оболочке MIUI может потребоваться сменить параметр в пункте системных настроек «Уведомления» – «Стиль уведомлений» на «Android».</string>
106:    <string name="adb_pairing_tutorial_content_steps">Перейдите в «Параметры разработчика» – «Отладка по Wi-Fi». Нажмите на «Сопряжение устройства с помощью кода сопряжения» и увидите шестизначный код.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введите код в уведомление для завершения процедуры сопряжения.</string>
108:    <string name="adb_pairing_tutorial_content_notification">Уведомление от Shizuku поможет завершить процедуру сопряжения.</string>
110:    <string name="notification_adb_pairing_working_title">Выполняется сопряжение</string>
111:    <string name="notification_adb_pairing_succeed_title">Сопряжение выполнено</string>
112:    <string name="notification_adb_pairing_succeed_text">Теперь можете запустить службу Shizuku.</string>
113:    <string name="notification_adb_pairing_failed_title">Не удалось выполнить сопряжение</string>
114:    <string name="notification_adb_pairing_retry">Повторить попытку</string>
115:    <string name="adb_pairing_tutorial_title">Сопряжение Shizuku с вашим устройством</string>
116:    <string name="home_wireless_adb_description_pre_11">"Для отладки по Wi-Fi в Android до 11 версии  потребуется соединения с компьютером."</string>
117:    <string name="home_wireless_adb_view_guide_button">Пошаговая инструкция</string>
119:    <string name="adb_pairing_tutorial_content_notification_blocked">Процедура сопряжения подразумевает взаимодействие с уведомлением от Shizuku. Для продолжения выдайте Shizuku разрешение на показ уведомлений.</string>
120:    <string name="adb_pairing_tutorial_content_finish">Вернитесь в приложение Shizuku и запустите его.</string>
121:    <string name="notification_channel_adb_pairing">Сопряжение с отладкой по Wi-Fi</string>
122:    <string name="notification_adb_pairing_input_paring_code">Введите код подключения</string>
123:    <string name="notification_adb_pairing_searching_for_service_title">Ожидание службы сопряжения</string>
124:    <string name="notification_adb_pairing_service_found_title">Служба найдена</string>
125:    <string name="notification_adb_pairing_stop_searching">Прекратить поиск</string>
126:    <string name="adb_pairing_tutorial_content_miui_2">Иначе вы, вероятнее всего, не сможете ввести код сопряжения из уведомления.</string>
127:    <string name="adb_pairing_tutorial_content_network">Shizuku требуется доступ к локальной сети. Он управляется сетевым разрешением.</string>
128:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Некоторые системы (та же MIUI) не разрешают приложениям доступ к сети, когда они не на экране, даже если те в основе задействуют службу переднего плана. Пожалуйста, добавьте Shizuku в исключения алгоритмов оптимизации заряда батареи на таких системах.</string>
130:    <string name="adb_pairing_tutorial_content_left_is_clickable">Обратите внимание, что левая часть опции \"Беспроводная отладка\" является кликабельной, нажатие на нее открывает новую страницу. Нажатие только на переключатель (справа) является неправильным.</string>

manager/src/main/res/xml/wireless_adb_unpair_accessibility.xml
3:    android:description="@string/wireless_adb_accessibility_description"

manager/src/main/res/xml/adb_pairing_accessibility.xml
8:    android:description="@string/adb_pairing_accessibility_description" />

manager/src/main/res/values-cs/strings.xml
59:    <string name="adb_pair_required">Nejprve projděte krok párování.</string>
62:    <string name="adb_pairing_requires_multi_window_reason">Systém vyžaduje, aby bylo dialogové okno párování vždy viditelné, použití režimu rozdělené obrazovky je jediný způsob, jak nechat tuto aplikaci a systémový dialog viditelný současně.</string>
63:    <string name="adb_pairing_requires_multi_window">Nejprve prosím přejděte do režimu rozdělené obrazovky (více oken).</string>
64:    <string name="dialog_adb_pairing_message">Začněte párovat podle následujících kroků: „Možnosti pro vývojáře“ - „Bezdrátové ladění“ - „Párování zařízení pomocí párovacího kódu“.
67:    <string name="dialog_wireless_adb_not_enabled">Bezdrátové ladění není povoleno.
75:    <string name="dialog_adb_pairing_paring_code">Kód pro párování</string>
76:    <string name="dialog_adb_pairing_discovery">Hledání zařízení pro párování</string>
77:    <string name="dialog_adb_pairing_title">Párovat se zařízením</string>
78:    <string name="adb_pairing">Párování</string>
83:    <string name="home_wireless_adb_title">Spustit pomocí WiFi debuging</string>
94:    <string name="adb_pairing_tutorial_title">Spárovat Shizuku s vaším zařízením</string>
95:    <string name="adb_pairing_tutorial_content_steps">Otevřete \"Vývojářská Nastavení\" - \"Bezdrátové ladění\". Klikněte na \"Spárovat zařízení s párovacím kódem\", uvidíte šesti-místný kód.</string>
96:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Zadejte ten kód do oznámení aby jste dokončili párování.</string>
97:    <string name="adb_pairing_tutorial_content_miui_2">Jinak, možná nebudete moct zadat párovací kód do oznámení.</string>
98:    <string name="home_wireless_adb_description_pre_11">Před Androidem 11, připojení k počítači je vyžadováno k povolení Bezdrátového Ladění.</string>
99:    <string name="home_wireless_adb_view_guide_button">Návod krok-za-krokem</string>
108:    <string name="notification_channel_adb_pairing">Párování bezdrátového ladění</string>
109:    <string name="notification_adb_pairing_input_paring_code">Vložte párovací kód</string>
110:    <string name="notification_adb_pairing_service_found_title">Párovací služba nalezena</string>
111:    <string name="notification_adb_pairing_working_title">Párování probíhá</string>
112:    <string name="notification_adb_pairing_stop_searching">Přestaňte hledat</string>
113:    <string name="notification_adb_pairing_succeed_title">Párování bylo úspěšné</string>
114:    <string name="notification_adb_pairing_succeed_text">Nyní můžete spustit službu Shizuku.</string>
115:    <string name="notification_adb_pairing_failed_title">Párování selhalo</string>
116:    <string name="notification_adb_pairing_retry">Zkusit znovu</string>
117:    <string name="home_wireless_adb_description">Na verzi Android 11 nebo vyšší můžete povolit Bezdrátové ladění a spustit Shizuku přímo z vašeho zařízení, bez připojení k počítači. Přečtěte si prosím prvně návod krok-za-krokem před spuštěním.</string>
118:    <string name="adb_pairing_tutorial_content_notification">Notifikace od Shizuku vám pomůže dokončit párování.</string>
119:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces párování vyžaduje interakci s oznámením od Shizuku. Prosím povolte Shizuku posílat oznámení.</string>
121:    <string name="adb_pairing_tutorial_content_finish">Běžte zpátky do Shizuku a spusťte Shizuku.</string>
122:    <string name="adb_pairing_tutorial_content_network">Shizuku potřebuje přístup k lokální síti, který je spravován oprávněním k síti.</string>
123:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Některé systémy (například MIUI) nepovolují aplikacím přístup k síti když nejsou viditelné, i když používají služby na popředí. Prosím zakažte optimalizace baterie na takových systémech.</string>
130:    <string name="adb_pairing_tutorial_content_miui">Uživatelé MIUI možná budou muset přepnout styl oznámení na \"Android\" z \"Oznámení\" - \"Lišta Oznámení\" v nastavení systému.</string>
134:    <string name="notification_adb_pairing_searching_for_service_title">Hledání párovací služby</string>
135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Prosím pamatujte, levá strana možnosti \"Bezdrátové ladění\" se dá rozkliknout, což otevře novou stranu. Pouhé přepnutí přepínače napravo je nesprávné.</string>

manager/src/main/res/values-zh-rTW/strings.xml
60:    <string name="dialog_adb_pairing_paring_code">配對碼</string>
61:    <string name="home_wireless_adb_title">透過無線偵錯啟動</string>
62:    <string name="home_wireless_adb_description">在 Android 11 或更高版本上，您可以直接從您的裝置啟用無線偵錯並啟動 Shizuku，無須與電腦連線。&lt;p&gt;請先檢視分步驟指南。</string>
63:    <string name="dialog_adb_pairing_title">與裝置配對</string>
66:    <string name="adb_pairing_requires_multi_window">請先進入「分割畫面」(多視窗) 模式。</string>
69:    <string name="adb_pair_required">請先進行配對步驟。</string>
71:    <string name="adb_pairing">配對</string>
74:    <string name="dialog_adb_pairing_discovery">正在尋找配對服務</string>
79:    <string name="dialog_wireless_adb_not_enabled">無線偵錯未啟用。
81:    <string name="dialog_adb_pairing_message">請跟隨下面的步驟開始配對：「開發人員選項」 - 「無線偵錯」- 「使用配對碼配對裝置」。
84:    <string name="adb_pairing_requires_multi_window_reason">系統要求配對對話方塊始終可見，使用「分割畫面」模式是使此應用程式和系統對話方塊同時可見的唯一方法。</string>
104:    <string name="adb_pairing_tutorial_title">將 Shizuku 與您的裝置配對</string>
105:    <string name="adb_pairing_tutorial_content_steps">進入「開發人員選項」-「無線偵錯」。輕觸「使用配對碼配對裝置」，您將看到一個六位數字代碼。</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">在通知中輸入代碼來完成配對。</string>
107:    <string name="notification_channel_adb_pairing">無線偵錯配對</string>
108:    <string name="notification_adb_pairing_input_paring_code">輸入配對碼</string>
109:    <string name="notification_adb_pairing_searching_for_service_title">正在尋找配對服務</string>
110:    <string name="notification_adb_pairing_service_found_title">已找到配對服務</string>
111:    <string name="notification_adb_pairing_stop_searching">停止尋找</string>
112:    <string name="notification_adb_pairing_working_title">正在進行配對</string>
113:    <string name="notification_adb_pairing_succeed_title">配對成功</string>
114:    <string name="notification_adb_pairing_succeed_text">您現在可以啟動 Shizuku 服務了。</string>
115:    <string name="notification_adb_pairing_failed_title">配對失敗</string>
116:    <string name="notification_adb_pairing_retry">重試</string>
117:    <string name="adb_pairing_tutorial_content_notification_blocked">配對過程需要您與 Shizuku 的通知互動。請允許 Shizuku 發布通知。</string>
119:    <string name="adb_pairing_tutorial_content_miui">MIUI 使用者可能需要在系統設定中從「通知管理」-「通知顯示設定」將通知樣式切換為「原生樣式」。</string>
120:    <string name="adb_pairing_tutorial_content_miui_2">否則，您可能會無法從通知輸入配對碼。</string>
121:    <string name="adb_pairing_tutorial_content_notification">一則來自 Shizuku 的通知將協助您完成配對。</string>
122:    <string name="adb_pairing_tutorial_content_left_is_clickable">請注意，「無線偵錯」選項的左側是可點選的，輕觸它將開啟一個新的頁面。僅開啟右側的開關是錯誤的。</string>
123:    <string name="home_wireless_adb_description_pre_11">在 Android 11 之前，必須與電腦連線才能啟用無線偵錯。</string>
124:    <string name="home_wireless_adb_view_guide_button">分步驟指南</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要存取本機網路。它由網路權限控制。</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系統 (例如 MIUI) 不允許應用程式在不可見時存取網路，即使應用程式已按標準使用前景服務。請在此類系統上為 Shizuku 停用電池效能最佳化功能。</string>
128:    <string name="adb_pairing_tutorial_content_finish">回到 Shizuku 並啟動 Shizuku。</string>

manager/src/main/res/values-fa/strings.xml
20:    <string name="home_wireless_adb_title"><![CDATA[از طریق اشکال زدایی بی‌سیم شروع کنید]]></string>
21:    <string name="home_wireless_adb_description"><![CDATA[در اندروید ۱۱ یا بالاتر، می‌توانید اشکال‌زدایی بی‌سیم را فعال کنید و Shizuku را مستقیماً از دستگاه خود بدون اتصال به رایانه شروع کنید.<p>لطفاً ابتدا راهنمای گام به گام را مطالعه کنید.]]></string>
22:    <string name="home_wireless_adb_description_pre_11"><![CDATA[قبل از اندروید ۱۱، برای فعال کردن اشکال‌زدایی بی‌سیم، اتصال به رایانه لازم است.]]></string>
23:    <string name="home_wireless_adb_view_guide_button">راهنمای گام به گام</string>
30:    <string name="adb_pairing">مرتبط کردن</string>
31:    <string name="dialog_adb_pairing_title">مرتبط کردن با دستگاه</string>
32:    <string name="dialog_adb_pairing_discovery">جستجوی خدمات مرتبط کردن</string>
33:    <string name="dialog_adb_pairing_paring_code">رمز مرتبط کردن</string>
36:    <string name="dialog_wireless_adb_not_enabled">اشکال‌زدایی بی‌سیم فعال نیست.\nتوجه داشته باشید، قبل از اندروید ۱۱، برای فعال کردن اشکال‌زدایی بی‌سیم، اتصال به رایانه ضروری است.</string>
37:    <string name="dialog_adb_pairing_message">لطفاً مرتبط کردن را با مراحل زیر شروع کنید: \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" - \"مرتبط کردن دستگاه با استفاده از رمز مرتبط سازی\".\n\nپس از شروع فرآیند جفت‌سازی، می‌توانید رمز جفت‌سازی را وارد کنید.</string>
38:    <string name="adb_pairing_requires_multi_window">لطفاً ابتدا وارد حالت تقسیم صفحه (چند پنجره) شوید.</string>
39:    <string name="adb_pairing_requires_multi_window_reason">دستگاه نیاز دارد گفتگوی جفت‌سازی همیشه قابل مشاهده باشد، استفاده از حالت تقسیم صفحه تنها راهی است که به این برنامه و گفتگوی دستگاه اجازه می‌دهد همزمان قابل مشاهده باشند.</string>
41:    <string name="adb_pair_required">لطفاً ابتدا مرحله مرتبط کردن را طی کنید.</string>
44:    <string name="adb_pairing_tutorial_title">برنامه Shizuku را با دستگاه خود مرتبط کنید</string>
45:    <string name="adb_pairing_tutorial_content_notification">یک اعلان از Shizuku به شما امکان می دهد مرتبط کردن را تکمیل کنید.</string>
46:    <string name="adb_pairing_tutorial_content_steps">وارد \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" شوید.  روی \"مرتبط کردن دستگاه با رمز مرتبط‌سازی\" ضربه بزنید، یک رمز شش رقمی خواهید دید.</string>
47:    <string name="adb_pairing_tutorial_content_enter_pairing_code">برای تکمیل مرتبط سازی، رمز شش رقمی را در اعلان وارد کنید.</string>
48:    <string name="adb_pairing_tutorial_content_notification_blocked">فرآیند مرتبط شدن به شما نیاز دارد که با اعلان Shizuku تعامل داشته باشید. لطفاً به Shizuku اجازه دهید تا اعلان‌ها را ارسال کند.</string>
49:    <string name="adb_pairing_tutorial_content_miui">کاربران MIUI ممکن است نیاز داشته باشند که در تنظیمات دستگاه، سبک اعلان را به \"اندروید\" از \"اعلان ها\" - \"سایه اعلان\" تغییر دهند.</string>
50:    <string name="adb_pairing_tutorial_content_miui_2">در غیر این صورت، ممکن است نتوانید رمز مرتبط سازی را از اعلان وارد کنید.</string>
51:    <string name="adb_pairing_tutorial_content_left_is_clickable">لطفاً توجه داشته باشید، قسمت سمت راست گزینه \"اشکال زدایی بی‌سیم\" قابل لمس است، با ضربه زدن روی آن صفحه جدیدی باز می شود. فقط روشن کردن دکمه سمت چپ کافی نیست.</string>
52:    <string name="adb_pairing_tutorial_content_finish">به Shizuku برگردید و Shizuku را راه‌اندازی کنید.</string>
53:    <string name="adb_pairing_tutorial_content_network">برنامه Shizuku نیاز به دسترسی به شبکه محلی دارد. زیرا توسط مجوز شبکه مدیریت می شود.</string>
54:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">برخی از دستگاه ها (مانند MIUI) به برنامه‌ها اجازه دسترسی به شبکه را زمانی که قابل مشاهده نیستند، نمی‌دهند، حتی اگر برنامه از خدمات پیش‌زمینه به‌عنوان استاندارد استفاده کند. لطفاً ویژگی‌های بهینه‌سازی باتری را برای Shizuku در چنین دستگاه‌هایی غیرفعال کنید.</string>
118:    <string name="notification_channel_adb_pairing">مرتبط سازی اشکال‌زدایی بی‌سیم</string>
119:    <string name="notification_adb_pairing_input_paring_code">وارد کردن رمز مرتبط سازی</string>
120:    <string name="notification_adb_pairing_searching_for_service_title">جستجوی خدمات مرتبط سازی</string>
121:    <string name="notification_adb_pairing_service_found_title">خدمات مرتبط سازی پیدا شد</string>
122:    <string name="notification_adb_pairing_stop_searching">توقف جستجو</string>
123:    <string name="notification_adb_pairing_working_title">مرتبط سازی در حال انجام است</string>
124:    <string name="notification_adb_pairing_succeed_title">مرتبط سازی با موفقیت انجام شد</string>
125:    <string name="notification_adb_pairing_succeed_text">اکنون می توانید خدمات Shizuku را راه اندازی کنید.</string>
126:    <string name="notification_adb_pairing_failed_title">مرتبط سازی انجام نشد</string>
127:    <string name="notification_adb_pairing_retry">سعی مجدد</string>

manager/src/main/res/values-el/strings.xml
5:    <string name="dialog_adb_pairing_paring_code">Κωδικός σύζευξης</string>
6:    <string name="dialog_adb_pairing_discovery">Αναζήτηση για υπηρεσία σύζευξης</string>
7:    <string name="dialog_adb_pairing_title">Σύζευξη με συσκευή</string>
8:    <string name="adb_pairing">Σύζευξη</string>
11:    <string name="home_wireless_adb_view_guide_button">Αναλυτικός οδηγός</string>
12:    <string name="home_wireless_adb_description_pre_11">Πριν από το Android 11, είναι απαραίτητη η σύνδεση με έναν υπολογιστή για την ενεργοποίηση του ασύρματου εντοπισμού σφαλμάτων.</string>
21:    <string name="home_wireless_adb_title">Έναρξη μέσω Ασύρματου εντοπισμού σφαλμάτων</string>

manager/src/main/res/values-b+es+419/strings.xml
4:    <string name="dialog_adb_pairing_paring_code">Código de emparejamiento</string>
5:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
6:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
14:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
15:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
19:    <string name="home_wireless_adb_title">Iniciar desde depuración inalámbrica</string>
52:    <string name="adb_pair_required">Primero, realice el paso de emparejamiento.</string>
55:    <string name="dialog_wireless_adb_not_enabled">La depuración inalámbrica no está habilitada.
86:    <string name="dialog_adb_pairing_message">Por favor, inicie el emparejamiento mediante los siguientes pasos: \"Opciones de desarrollador\" - \"Depuración inalámbrica\" - \"Emparejar el dispositivo con el código de emparejamiento\".
89:    <string name="adb_pairing">‎Emparejamiento‎</string>
103:    <string name="adb_pairing_tutorial_content_notification">Shizuku te enviará una notificación para completar la vinculación</string>
104:    <string name="home_wireless_adb_description">A partir de Android 11 o menor, puedes activar la opción de depuración inalámbrica y ejecutar Shizuku desde tu dispositivo, sin necesidad de conectar a una computadora.&lt;p&gt;Por favor revisa la primera guía de paso a paso.</string>
105:    <string name="home_wireless_adb_view_guide_button">Guía paso a paso</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digita el código en la notificación para completar el emparejamiento.</string>
107:    <string name="notification_adb_pairing_input_paring_code">Ingresar código de emparejamiento</string>
108:    <string name="adb_pairing_tutorial_title">Vincula Shizuku con tu dispositivo</string>
109:    <string name="home_wireless_adb_description_pre_11">Versiones anteriores a Android 11, es necesario conectar a una computadora para activar la depuración inalámbrica.</string>
111:    <string name="notification_adb_pairing_failed_title">¡Hubo un problema al emparejar!</string>
112:    <string name="notification_adb_pairing_retry">Reintentar</string>
113:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notificación from Shizuku. Please allow Shizuku to post notifications.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.</string>

manager/src/main/res/values-he/strings.xml
14:    <string name="home_wireless_adb_description">באנדרואיד 11 ומעלה, אתם יכולים להפעיל ניפוי באגים אלחוטי ולהתחיל את Shizuku ישירות מהמכשיר שלכם, ללא חיבור למחשב. קודם כל, הביטו בבקשה במדריך.</string>
15:    <string name="home_wireless_adb_title">התחל עם ניפוי באגים אלחוטי</string>

manager/src/main/res/values-ar/strings.xml
17:    <string name="adb_pairing">الاقتران</string>
19:    <string name="home_wireless_adb_title">البدء باستخدام التصحيح اللاسلكي</string>
20:    <string name="home_wireless_adb_description">على أندرويد 11 وما فوق ، يمكنك تفعيل التصحيح اللاسلكي وبدء Shizuku مباشرة من جهازك ، دون الاحتياج إتصال بالكمبيوتر.&lt;p&gt;يرجى الإطلاع أولاً على التعليمات المفصلة خطوة بخطوة.</string>
23:    <string name="home_wireless_adb_view_guide_button">‌دليل خطوة بخطوة</string>
24:    <string name="dialog_adb_pairing_title">إقران مع الجهاز</string>
25:    <string name="home_wireless_adb_description_pre_11">على الأجهزة الأقدم من إصدار الأندرويد 11 ، يلزم الاتصال بجهاز كمبيوتر لتمكين المعالجة/التصحيح اللاسلكي.</string>
26:    <string name="dialog_adb_pairing_discovery">جاري البحث على جهاز للإتصال</string>
74:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">بعض الأنظمة (مثل MIUI) لا تسمح للتطبيقات بالوصول إلى الشبكة عندما لا تكون مرئية ، حتى إذا كان التطبيق يستخدم الخدمة الأمامية كمعيار. يرجى تعطيل ميزات تحسين البطارية لـShizuku على هذه الأنظمة.</string>
75:    <string name="adb_pairing_tutorial_content_network">يحتاج Shizuku للوصول إلى الشبكة المحلية. يتم التحكم بها عن طريق إذن الشبكة.</string>
76:    <string name="adb_pairing_tutorial_content_finish">إرجع إلى Shizuku وقم بتشغيل Shizuku.</string>
77:    <string name="adb_pairing_tutorial_content_left_is_clickable">يرجى ملاحظة أن الجزء الأيسر من خيار \"التصحيح اللاسلكي\" قابل للنقر عليه ، وسيؤدي النقر عليه إلى فتح صفحة جديدة. تفعيل \"التصحيح اللاسلكي\" من المفتاح الأيمن قد يكون غير صحيح.</string>
78:    <string name="adb_pairing_tutorial_content_miui_2">بخلاف ذلك ، قد لا تتمكن من إدخال رمز الاقتران من الإشعار.</string>
79:    <string name="adb_pairing_tutorial_content_miui">قد يحتاج مستخدمو MIUI إلى تبديل نمط الإعلام إلى \"Android\" من \"Notification\" - \"Notification Shade\" في إعدادات النظام.</string>
80:    <string name="adb_pairing_tutorial_content_notification_blocked">تحتاج عملية الاقتران إلى التفاعل مع إشعار من Shizuku. يرجى السماح لشيزوكو بنشر الإخطارات.</string>
81:    <string name="adb_pairing_tutorial_content_enter_pairing_code">أدخل الرمز في إشعار Shizuku المرسل لإكمال الاقتران.</string>
82:    <string name="adb_pairing_tutorial_content_steps">أدخل \"خيارات المطور\" - \"التصحيح اللاسلكي\". انقر على \"إقران الجهاز برمز الإقران\" ، وسترى رمزًا مكونًا من ستة أرقام.</string>
83:    <string name="adb_pairing_tutorial_content_notification">سيساعدك إشعار من Shizuku على إكمال الاقتران.</string>
84:    <string name="adb_pairing_tutorial_title">قم بإقران Shizuku بجهازك</string>
87:    <string name="adb_pair_required">يرجى المرور بخطوة الاقتران أولاً.</string>
90:    <string name="adb_pairing_requires_multi_window_reason">يتطلب النظام أن يكون مربع حوار الاقتران مرئيًا دائمًا ، واستخدام وضع تقسيم الشاشة هو الطريقة الوحيدة للسماح لهذا التطبيق ومربع حوار النظام بالظهور في نفس الوقت.</string>
91:    <string name="adb_pairing_requires_multi_window">الرجاء إدخال وضع تقسيم الشاشة (متعدد النوافذ) أولاً.</string>
92:    <string name="dialog_adb_pairing_message">يرجى بدء الاقتران بالخطوات التالية: \"خيارات المطور\" - \"التصحيح اللاسلكي\" - \"إقران الجهاز باستخدام رمز الاقتران\".
95:    <string name="dialog_wireless_adb_not_enabled">التصحيح اللاسلكي غير ممكّن.
99:    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
104:    <string name="notification_adb_pairing_service_found_title">تم العثور على خدمة الاقتران</string>
111:    <string name="notification_adb_pairing_succeed_title">تم الاقتران بنجاح</string>
117:    <string name="notification_adb_pairing_searching_for_service_title">البحث عن خدمة الاقتران</string>
118:    <string name="notification_adb_pairing_succeed_text">يمكنك بدء خدمة Shizuku الآن.</string>
129:    <string name="notification_channel_adb_pairing">اقتران التصحيح/العلاج اللاسلكي</string>
130:    <string name="notification_adb_pairing_input_paring_code">أدخل رمز الاقتران</string>
131:    <string name="notification_adb_pairing_stop_searching">توقف عن البحث</string>
132:    <string name="notification_adb_pairing_working_title">الاقتران قيد التقدم</string>
133:    <string name="notification_adb_pairing_failed_title">فشل الاقتران</string>
134:    <string name="notification_adb_pairing_retry">أعد المحاولة</string>

manager/src/main/res/values-tr/strings.xml
3:    <string name="dialog_wireless_adb_not_enabled">Kablosuz hata ayıklama etkin değil.
7:    <string name="dialog_adb_pairing_paring_code">Eşleşme kodu</string>
8:    <string name="dialog_adb_pairing_discovery">Eşleştirme servisi aranıyor</string>
9:    <string name="dialog_adb_pairing_title">Cihazla eşleş</string>
10:    <string name="adb_pairing">Eşleştiriliyor</string>
17:    <string name="home_wireless_adb_title">Kablosuz hata ayıklama ile başlat</string>
39:    <string name="adb_pair_required">Lütfen önce eşleştirme adımını uygulayın.</string>
42:    <string name="adb_pairing_requires_multi_window_reason">Sistem, eşleştirme iletişim kutusunun her zaman görünür olmasını zorunda kılıyor; bölünmüş ekran modunu kullanmak, bu uygulamanın ve sistem iletişim kutusunun aynı anda görünür olmasını sağlamanın tek yoludur.</string>
43:    <string name="adb_pairing_requires_multi_window">Lütfen önce bölünmüş ekran (çoklu pencere) moduna girin.</string>
44:    <string name="dialog_adb_pairing_message">Lütfen aşağıdaki adımları izleyerek eşleştirme işlemine başlayın: \"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" - \"Cihazı eşleme kodu kullanarak eşleştir\".
92:    <string name="home_wireless_adb_description">Android 11 ve üzeri sürümlerde, Kablosuz hata ayıklama ve Shizuku\'yu cihazınızdan bir bilgisayara bağlanmadan direkt aktif edebilirsiniz.&lt;p&gt;Lütfen öncelikle adım adım kılavuz\'u inceleyin.</string>
93:    <string name="adb_pairing_tutorial_content_miui">MIUI kullanıcılarının sistem ayarlarında \"Bildirim\" - \"Bildirim gölgesi\"nden bildirim stilini \"Android\" olarak değiştirmeleri gerekebilir.</string>
101:    <string name="adb_pairing_tutorial_content_notification">Shizuku’dan bir bildirim eşleştirmeyi tamamlamanıza yardım edecek.</string>
102:    <string name="adb_pairing_tutorial_content_steps">\"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" girin. \"Cihazı eşleştirme kodu ile eşleştir\"e dokunun, altı haneli bir kod göreceksiniz.</string>
103:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Eşleştirmeyi tamamlamak için kodu bildirime girin.</string>
105:    <string name="adb_pairing_tutorial_title">Shizuku’yu cihazınızla eşleştirin</string>
108:    <string name="adb_pairing_tutorial_content_notification_blocked">Eşleştirme işlemi, Shizuku\'dan gelen bir bildirimle etkileşim kurmanızı gerektirir. Lütfen Shizuku\'nun bildirim göndermesine izin verin.</string>
112:    <string name="home_wireless_adb_description_pre_11">Android 11 ve önceki sürümlerde, Kablosuz hata ayıklama’yı aktif etmek için bir bilgisayara bağlanmak gereklidir.</string>
113:    <string name="home_wireless_adb_view_guide_button">Adım adım kılavuz</string>
114:    <string name="adb_pairing_tutorial_content_finish">Shizuku\'ya geri dönün ve Shizuku\'yu başlatın.</string>
115:    <string name="notification_channel_adb_pairing">Kablosuz hata ayıklama eşleştirmesi</string>
116:    <string name="notification_adb_pairing_input_paring_code">Eşleştirme kodunu girin</string>
117:    <string name="notification_adb_pairing_searching_for_service_title">Eşleştirme hizmeti aranıyor</string>
118:    <string name="notification_adb_pairing_service_found_title">Eşleştirme hizmeti bulundu</string>
119:    <string name="notification_adb_pairing_stop_searching">Aramayı durdur</string>
120:    <string name="notification_adb_pairing_working_title">Eşleştirme devam ediyor</string>
121:    <string name="notification_adb_pairing_succeed_title">Eşleştirme başarılı</string>
122:    <string name="notification_adb_pairing_succeed_text">Shizuku hizmetini şimdi başlatabilirsiniz.</string>
123:    <string name="notification_adb_pairing_failed_title">Eşleştirme başarısız</string>
124:    <string name="notification_adb_pairing_retry">Yeniden dene</string>
126:    <string name="adb_pairing_tutorial_content_miui_2">Aksi takdirde, bildirimden eşleştirme kodunu giremeyebilirsiniz.</string>
127:    <string name="adb_pairing_tutorial_content_network">Shizuku’nun yerel ağa erişmesi gerekiyor. Ağ izni tarafından kontrol edilir.</string>
128:    <string name="adb_pairing_tutorial_content_left_is_clickable">Lütfen, \"Kablosuz hata ayıklama\" seçeneğinin sol kısmının tıklanabilir olduğunu, dokunulduğunda yeni bir sayfa açılacağını unutmayın. Yalnızca sağdaki düğmeyi açmak yanlıştır.</string>
129:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Bazı sistemler (MIUI gibi), uygulama standart olarak ön plan hizmetini kullansa bile, arka planda çalıştıklarında ağa erişmesine izin vermez. Lütfen bu tür sistemlerde Shizuku için pil optimizasyon özelliklerini devre dışı bırakın.</string>

manager/src/main/res/values-ms/strings.xml
5:    <string name="adb_pairing_requires_multi_window_reason">Sistem memerlukan dialog berpasangan sentiasa kelihatan, menggunakan mod skrin pisah ialah satu-satunya cara untuk membolehkan apl dan dialog sistem ini kelihatan serentak.</string>

manager/src/main/res/values-az/strings.xml
21:    <string name="notification_adb_pairing_retry">Yenidən cəhd edin</string>
22:    <string name="notification_adb_pairing_failed_title">Qoşulma uğursuz oldu</string>
23:    <string name="notification_adb_pairing_succeed_text">Siz indi Shizuku xidmətini başlata bilərsiniz.</string>
24:    <string name="notification_adb_pairing_succeed_title">Qoşulma uğurludur</string>
25:    <string name="notification_adb_pairing_working_title">Axtarış davam edir</string>
26:    <string name="notification_adb_pairing_stop_searching">Axtarışı dayandırın</string>
27:    <string name="notification_adb_pairing_service_found_title">Qoşulma xidməti tapıldı</string>
28:    <string name="notification_adb_pairing_searching_for_service_title">Qoşulma xidməti axtarılır</string>
29:    <string name="notification_adb_pairing_input_paring_code">Cütləşmə kodunu daxil edin</string>
30:    <string name="notification_channel_adb_pairing">Simsiz debaq qoşulur...</string>
80:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Bəzi sistemlər (məsələn, MIUI) proqramlar görünmədikdə şəbəkəyə daxil olmağa icazə vermir, hətta proqram standart olaraq ön plan xidmətindən istifadə edir. Zəhmət olmasa Shizuku üçün batareyanın optimallaşdırılması xüsusiyyətlərini deaktiv edin</string>
81:    <string name="adb_pairing_tutorial_content_network">Shizuku lokal şəbəkəyə daxil olmalıdır. Şəbəkə icazəsi ilə idarə olunur.</string>
82:    <string name="adb_pairing_tutorial_content_finish">Shizikuya geri dön və Shizikunu başlat</string>
83:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nəzərə alın ki, \"Simsiz debaq\" seçiminin sol hissəsi tıklana bilər, ona toxunmaq yeni səhifə açacaq. Yalnız sağdakı açara basmaq düzgün deyil.</string>
84:    <string name="adb_pairing_tutorial_content_miui_2">Əks təqdirdə siz bildirişdə olan cütləşdirmə kodunu daxil edə bilməyəcəksiniz</string>
85:    <string name="adb_pairing_tutorial_content_miui">MIUI istifadəçiləri sistem parametrlərində bildiriş tərzini \"Bildiriş\" - \"Bildiriş kölgəsi\"ndən \"Android\"ə keçirməli ola bilərlər</string>
86:    <string name="adb_pairing_tutorial_content_notification_blocked">Cütləşmə prosesi Shizukudan gələn bildirişi görməyinizi tələb edir. Zəhmət olmasa, Shizuku-ya bildirişlər göndərməyə icazə verin.</string>
87:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Cütləşdirməni tamamlamaq üçün bildirişdəki kodu daxil edin</string>
88:    <string name="adb_pairing_tutorial_content_steps">\"Tərtibatçı seçimləri\" - \"Simsiz debaq\" daxil olun. \"Cihazı cütləşdirmə kodu ilə cütləşdir\" klikləyin, altı rəqəmli kod görəcəksiniz.</string>
89:    <string name="adb_pairing_tutorial_content_notification">Shizukudan gələn bildiriş cütləşdirməni tamamlamağınız üçün sizə kömək edə bilər</string>
90:    <string name="adb_pairing_tutorial_title">Shizuku-nu cihazınızla cütləşdirin</string>
93:    <string name="adb_pair_required">Lütfən, əvvəlcə cütləşmə mərhələsini keçin.</string>
96:    <string name="adb_pairing_requires_multi_window_reason">Sistem cütləşmə dialoqunun həmişə görünməsini tələb edir, bölünmüş ekran rejimindən istifadə bu proqram və sistem dialoqunun eyni vaxtda görünməsinə imkan verən yeganə yoldur.</string>
97:    <string name="adb_pairing_requires_multi_window">Əvvəlcə bölünmüş ekran (çoxu pəncərə) rejiminə daxil olun.</string>
98:    <string name="dialog_adb_pairing_message">Zəhmət olmasa, aşağıdakı addımlarla cütləşdirmə etməyə başlayın: \"Tərtibatçı Seçimləri\" - \"Simsiz debaq\" - \"Cütləşdirmə kodundan istifadə edərək cihazın cütləşdirilməsi\".
101:    <string name="dialog_wireless_adb_not_enabled">Simsiz debaq aktiv edilməyib.
105:    <string name="dialog_adb_pairing_paring_code">Cütləşmə kodu</string>
106:    <string name="dialog_adb_pairing_discovery">Cütləşdirmə servisi axtarılır</string>
107:    <string name="dialog_adb_pairing_title">Cihaz ilə cütləşdir</string>
108:    <string name="adb_pairing">Cütləşmə</string>
115:    <string name="home_wireless_adb_view_guide_button">Addım-Addım Təlimat</string>
116:    <string name="home_wireless_adb_description_pre_11">Android 11 - dən aşağı android versiyalarında simsiz debaq üçün kompüterə bağlanmaq mütləqdir</string>
117:    <string name="home_wireless_adb_description">Android 11 və ya daha yuxarı versiyalarda siz Simsiz debaqı aktivləşdirə və kompüterə qoşulmadan Shizuku-nu birbaşa cihazınızdan başlada bilərsiniz.&lt;p&gt;Lütfən, əvvəlcə addım-addım təlimata baxın.</string>
118:    <string name="home_wireless_adb_title">Simsiz debaq ilə başladın</string>

manager/src/main/res/values-de/strings.xml
4:    <string name="home_wireless_adb_title">Über Wireless-Debugging starten</string>
26:    <string name="dialog_wireless_adb_not_enabled">Kabelloses Debugging ist nicht aktiviert.
30:    <string name="adb_pairing_requires_multi_window">Bitte zuerst in den Modus \"Geteilter Bildschirm\" (Mehrfenster) gehen.</string>
42:    <string name="adb_pairing">Kopplung</string>
78:    <string name="adb_pair_required">Bitte zuerst den Kopplungschritt durchführen.</string>
81:    <string name="adb_pairing_requires_multi_window_reason">Der Kopplungsdialog muss immer sichtbar sein. Den Split-Screen Modus zu benutzen, ist der einzige Weg diese App und den Systemdialog zur selben Zeit sichtbar zu lassen.</string>
82:    <string name="dialog_adb_pairing_paring_code">Kopplungscode</string>
84:    <string name="dialog_adb_pairing_message">Bitte die Kopplung mit den folgenden Schritten straten: \"Entwickleroptionen\" - \"Kabelloses Debugging\" - \"Gerät mit Pairing-Code koppeln\".
88:    <string name="dialog_adb_pairing_discovery">Nach Kopplungsdienst suchen</string>
89:    <string name="dialog_adb_pairing_title">Mit Gerät koppeln</string>
102:    <string name="home_wireless_adb_description">Unter Android 11 oder höher können Sie Wireless Debugging aktivieren und Shizuku direkt von Ihrem Gerät aus starten, ohne eine Verbindung zu einem Computer herzustellen.&lt;p&gt;Bitte zuerst die Schritt-für-Schritt-Anleitung ansehen.</string>
103:    <string name="notification_adb_pairing_service_found_title">Kopplungsdienst gefunden</string>
104:    <string name="adb_pairing_tutorial_title">Shizuku mit Ihrem Gerät koppeln</string>
105:    <string name="adb_pairing_tutorial_content_steps">\"Entwickleroptionen\" - \"Kabelloses Debugging\" wählen. Auf \"Gerät mit Pairing-Code koppeln\", ein sechsstelligen Code ist zusehen.</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Code aus der Benachrichtigung eingeben, um die Kopplung abzuschließen.</string>
107:    <string name="adb_pairing_tutorial_content_miui_2">Andernfalls können Sie den Kopplungscode möglicherweise nicht über die Meldung eingeben.</string>
108:    <string name="notification_adb_pairing_stop_searching">Suche beenden</string>
109:    <string name="notification_adb_pairing_searching_for_service_title">Nach Kopplungsdienst suchen</string>
110:    <string name="notification_adb_pairing_succeed_title">Erfolgreich gekoppelt</string>
111:    <string name="notification_adb_pairing_succeed_text">Sie können den Shizuku-Dienst jetzt starten.</string>
112:    <string name="notification_adb_pairing_failed_title">Koppeln fehlgeschlagen</string>
113:    <string name="notification_adb_pairing_retry">Wiederholen</string>
114:    <string name="notification_channel_adb_pairing">Kabellose Debugging-Kopplung</string>
115:    <string name="notification_adb_pairing_input_paring_code">Kopplungscode eingeben</string>
116:    <string name="notification_adb_pairing_working_title">Koppeln läuft</string>
117:    <string name="adb_pairing_tutorial_content_notification">Eine Benachrichtigung von Shizuku wird Ihnen helfen, die Kopplung abzuschließen.</string>
118:    <string name="home_wireless_adb_description_pre_11">Vor Android 11 ist eine Verbindung zu einem Computer erforderlich, um Wireless Debugging zu aktivieren.</string>
119:    <string name="home_wireless_adb_view_guide_button">Schritt-für-Schritt-Anleitung</string>
120:    <string name="adb_pairing_tutorial_content_miui">MIUI-Nutzer müssen in den Systemeinstellungen unter \"Benachrichtigung\" - \"Benachrichtigungsleiste\" möglicherweise den Benachrichtigungsstil auf \"Android\" umstellen.</string>
121:    <string name="adb_pairing_tutorial_content_finish">Zurück zu Shizuku und Shizuku starten.</string>
123:    <string name="adb_pairing_tutorial_content_notification_blocked">Für den Kopplungssprozess müssen Sie mit einer Benachrichtigung von Shizuku interagieren. Bitte Shizuku erlauben, Benachrichtigungen zu posten.</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku muss auf das lokale Netzwerk zugreifen. Dies wird durch die Netzwerkberechtigung gesteuert.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Einige Systeme (z. B. MIUI) verbieten Apps den Netzwerkzugriff, wenn sie nicht sichtbar sind, selbst wenn die App standardmäßig einen Vordergrunddienst verwendet. Bitte auf solchen Systemen die Akku-Optimierungsfunktionen für Shizuku deaktivieren.</string>
135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Bitte beachte, dass der linke Teil der \"Wireless debugging\"-Option anklickbar ist; wird es angetippt öffnet es eine neue Seite. Lediglich den Schalter auf der rechten Seite umzulegen ist falsch.</string>

manager/src/main/res/values-th/strings.xml
19:    <string name="notification_adb_pairing_retry">ลองใหม่</string>
20:    <string name="notification_adb_pairing_failed_title">การจับคู่ล้มเหลว</string>
21:    <string name="notification_adb_pairing_succeed_text">สามารถเริ่มบริการ Shizuku ได้ทันที</string>
22:    <string name="notification_adb_pairing_succeed_title">การจับคู่สำเร็จ</string>
23:    <string name="notification_adb_pairing_working_title">กำลังจับคู่</string>
24:    <string name="notification_adb_pairing_stop_searching">หยุดค้นหา</string>
25:    <string name="notification_adb_pairing_service_found_title">พบบริการการจับคู่</string>
26:    <string name="notification_adb_pairing_searching_for_service_title">กำลังค้นหาบริการการจับคู่</string>
27:    <string name="notification_adb_pairing_input_paring_code">ป้อนรหัสการจับคู่</string>
28:    <string name="notification_channel_adb_pairing">การจับคู่การแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
77:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">บางระบบ (เช่น MIUI) จะไม่อนุญาตให้แอปเข้าถึงเครือข่ายเมื่อไม่แสดง แม้แอปจะใช้บริการเบื้องหน้าตามปกติ โปรดเปิดใช้งานการเพิ่มประสิทธิภาพแบตเตอรี่ของ Shizuku บนระบบที่เป็นเช่นนั้น</string>
78:    <string name="adb_pairing_tutorial_content_network">Shizuku จำเป็นต้องเข้าถึงเครือข่ายท้องถิ่น ซึ่งกำลังควบคุมอยู่โดยการอนุญาตเครือข่าย</string>
79:    <string name="adb_pairing_tutorial_content_finish">กลับไปที่ Shizuku เพื่อเริ่ม Shizuku</string>
80:    <string name="adb_pairing_tutorial_content_left_is_clickable">โปรดให้ทราบว่า ส่วนด้านซ้ายของตัวเลือก \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" สามารถกดได้ เมื่อแตะแล้วจะเปิดหน้าใหม่ขึ้นมา การแค่เปิดสวิตช์ที่ด้านขวาอย่างเดียวนั้นไม่ถูกต้อง</string>
81:    <string name="adb_pairing_tutorial_content_miui_2">ไม่เช่นนั้นจะไม่สามารถป้อนรหัสการจับคู่ลงในการแจ้งเตือน</string>
82:    <string name="adb_pairing_tutorial_content_miui">ผู้ใช้ MIUI อาจจำเป็นต้องเปลี่ยนสไตล์การแจ้งเตือนเป็น \"Android\" ใน \"การแจ้งเตือน\" -\"เฉดการแจ้งเตือน\" ในการตั้งค่าของระบบ</string>
83:    <string name="adb_pairing_tutorial_content_notification_blocked">กระบวนการจับคู่จำเป็นต้องมีการป้อนข้อมูลลงในการแจ้งเตือนของ Shizuku โปรดอนุญาตให้ Shizuku ส่งการแจ้งเตือน</string>
84:    <string name="adb_pairing_tutorial_content_enter_pairing_code">ป้อนรหัสลงไปในการแจ้งเตือนเพื่อเสร็จสิ้นการจับคู่</string>
85:    <string name="adb_pairing_tutorial_content_steps">เข้าไปยัง \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" แตะ \"จับคู่อุปกรณ์ผ่านรหัสการจับคู่\" ก็จะพบกับรหัสหกตัว</string>
86:    <string name="adb_pairing_tutorial_content_notification">การแจ้งเตือนจาก Shizuku จะช่วยให้เสร็จสิ้นกระบวนการจับคู่</string>
87:    <string name="adb_pairing_tutorial_title">จับคู่ Shizuku กับอุปกรณ์</string>
90:    <string name="adb_pair_required">โปรดทำขั้นตอนการจับคู่ก่อน</string>
93:    <string name="adb_pairing_requires_multi_window_reason">ระบบจำเป็นจะต้องให้มีหน้าต่างรหัสการจับคู่แสดงอยู่ตลอดเวลา ใช้โหมดแนกหน้าจอเป็นหนทางเดียวที่จะปล่อยแอปและหน้าต่างของระบบแสดงพร้อมกันในเวลาเดียวกัน</string>
94:    <string name="adb_pairing_requires_multi_window">โปรดเข้าสู่โหมดแยกหน้าจอ (หลายหน้าต่าง) ก่อน</string>
96:    <string name="dialog_adb_pairing_paring_code">รหัสการจับคู่</string>
97:    <string name="dialog_adb_pairing_message">โปรดเริ่มจับคู่ตามขั้นตอนนี้: \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" - \"จับคู่อุปกรณ์ด้วยรหัสการจับคู่\"
100:    <string name="home_wireless_adb_description_pre_11">หาก Android เป็นรุ่นที่เก่ากว่า 11 นั้นจำเป็นต้องเชื่อมต่อกับคอมพิวเตอร์เพื่อเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
101:    <string name="dialog_wireless_adb_not_enabled">การแก้ไขข้อบกพร่องผ่าน Wi-Fi ไม่ถูกเปิดไว้
104:    <string name="dialog_adb_pairing_discovery">กำลังค้นหาบริการจับคู่</string>
105:    <string name="dialog_adb_pairing_title">จับคู่กับอุปกรณ์</string>
106:    <string name="adb_pairing">จับคู่</string>
112:    <string name="home_wireless_adb_description">ตั้งแต่ Android 11 ขึ้นไป สามารถเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi เพื่อเริ่ม Shizuku ได้โดยตรงผ่านอุปกรณ์ โดยไม่ต้องเชื่อมต่อกับคอมพิวเตอร์ &lt;p&gt;โปรดอ่านคำแนะนำทีละขั้นตอนก่อน</string>
113:    <string name="home_wireless_adb_title">เริ่มผ่านการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
115:    <string name="home_wireless_adb_view_guide_button">คำแนะนำทีละขั้นตอน</string>

manager/src/main/res/values-ro/strings.xml
12:    <string name="home_wireless_adb_title">Pornește prin depanare fără fir</string>
13:    <string name="home_wireless_adb_description_pre_11">Înainte de Android 11, este necesară conectarea la un computer pentru a activa depanarea fără fir.</string>
14:    <string name="home_wireless_adb_view_guide_button">Ghidul pas cu pas</string>
18:    <string name="dialog_adb_pairing_title">Asociază cu dispozitivul</string>
19:    <string name="dialog_adb_pairing_discovery">Se caută serviciul de asociere</string>
21:    <string name="dialog_adb_pairing_paring_code">Cod de asociere</string>
22:    <string name="adb_pairing">Asociere</string>
26:    <string name="adb_pair_required">Parcurge mai întâi procesul de asociere.</string>
29:    <string name="adb_pairing_tutorial_title">Asociază Shizuku cu acest dispozitiv</string>
30:    <string name="adb_pairing_tutorial_content_notification">O notificare de la Shizuku te va ajuta să finalizezi asocierea.</string>
31:    <string name="adb_pairing_tutorial_content_miui">Este posibil ca utilizatorii MIUI să fie nevoiți să schimbe stilul de notificare la „Android” în „Notificări” - „Panou de notificare” în setările sistemului.</string>
32:    <string name="adb_pairing_tutorial_content_miui_2">În caz contrar, este posibil să nu poți introduce codul de asociere din notificare.</string>
33:    <string name="adb_pairing_tutorial_content_finish">Înapoi la Shizuku și pornește Shizuku.</string>
34:    <string name="adb_pairing_tutorial_content_network">Shizuku trebuie să acceseze rețeaua locală. Este controlat de permisiunea de rețea.</string>
75:    <string name="notification_adb_pairing_input_paring_code">Introdu codul de asociere</string>
76:    <string name="notification_adb_pairing_searching_for_service_title">Se caută serviciul de asociere</string>
77:    <string name="notification_adb_pairing_service_found_title">S-a găsit serviciul de asociere</string>
78:    <string name="notification_adb_pairing_working_title">Asociere în curs</string>
79:    <string name="notification_adb_pairing_succeed_title">Asociere reușită</string>
80:    <string name="notification_adb_pairing_failed_title">Asocierea eșuată</string>
81:    <string name="notification_adb_pairing_retry">Încearcă din nou</string>
100:    <string name="home_wireless_adb_description">Pe Android 11 sau o versiune ulterioară, poți activa depanarea wireless și poți porni Shizuku direct de pe dispozitiv, fără a te conecta la un computer.&lt;p&gt;Mai întâi consultă ghidul pas cu pas.</string>
104:    <string name="dialog_wireless_adb_not_enabled">Depanarea wireless nu este activată.
106:    <string name="dialog_adb_pairing_message">Începe asocierea prin următorii pași: „Opțiuni dezvoltator” - „Depanare wireless” - „Asocierea dispozitivului folosind codul de asociere”.
109:    <string name="adb_pairing_requires_multi_window">Intră mai întâi în modul ecran divizat (ferestre multiple).</string>
110:    <string name="adb_pairing_requires_multi_window_reason">Sistemul necesită dialogul de asociere întotdeauna vizibil, utilizarea modului ecran divizat este singura modalitate de a lăsa această aplicație și dialogul de sistem vizibile în același timp.</string>
111:    <string name="adb_pairing_tutorial_content_steps">Accesează „Opțiuni dezvoltator” - „Depanare wireless”. Atinge „Asociere dispozitiv cu codul de asociere”, vei vedea un cod din șase cifre.</string>
112:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introdu codul în notificare pentru a finaliza asocierea.</string>
113:    <string name="adb_pairing_tutorial_content_notification_blocked">Procesul de asociere necesită să interacționarea cu o notificare de la Shizuku. Permite lui Shizuku să afișeze notificări.</string>
114:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Unele sisteme (cum ar fi MIUI) nu permit aplicațiilor să acceseze rețeaua atunci când nu sunt vizibile, chiar dacă aplicația folosește serviciul din prim-plan ca standard. Dezactivarea funcțiilor de optimizare a bateriei pentru Shizuku pe astfel de sisteme este necesară.</string>
125:    <string name="notification_channel_adb_pairing">Asociere prin depanare fără fir</string>
126:    <string name="notification_adb_pairing_stop_searching">Oprire căutare</string>
127:    <string name="notification_adb_pairing_succeed_text">Poți porni serviciul Shizuku acum.</string>
129:    <string name="adb_pairing_tutorial_content_left_is_clickable">Reține că partea din stânga a opțiunii \"Depanare fără fir\" este click-abilă, apăsarea acesteia va deschide o pagina nouă. Este incorect să pornești doar comutatorul din dreapta.</string>

manager/src/main/res/values-id/strings.xml
8:    <string name="dialog_adb_pairing_message">Harap mulai penyambungan melalui langkah berikut: \"Pilihan Pengembang\" – \"Debug Nirkabel\" – \"Sambungkan perangkat dengan kode penghubung\".
11:    <string name="adb_pairing_requires_multi_window_reason">Sistem mengharuskan dialog penyambungan untuk selalu terlihat, hal ini hanya bisa diakali dengan mode layar pisah (split-screen) untuk membuat Shizuku dan dialog sistem muncul secara bersamaan.</string>
33:    <string name="home_wireless_adb_title">Mulai melalui Debug Nirkabel</string>
37:    <string name="dialog_wireless_adb_not_enabled">Debug nirkabel belum diaktifkan.
39:    <string name="adb_pairing">Sambungkan</string>
40:    <string name="dialog_adb_pairing_title">Sambungkan dengan perangkat</string>
41:    <string name="dialog_adb_pairing_discovery">Mencari layanan penyambung</string>
42:    <string name="dialog_adb_pairing_paring_code">Kode penghubung</string>
45:    <string name="adb_pairing_requires_multi_window">Harap pindah ke mode layar pisah (split-screen) terlebih dahulu.</string>
48:    <string name="adb_pair_required">Harap lakukan penyambungan terlebih dahulu.</string>
102:    <string name="home_wireless_adb_description_pre_11">Sebelum Android 11, koneksi ke komputer diperlukan untuk mengaktifkan debug Nirkabel.</string>
103:    <string name="adb_pairing_tutorial_content_miui">Pengguna MIUI mungkin perlu mengubah gaya pemberitahuan ke \"Android\" dari \"Pemberitahuan\" - \"Bayangan pemberitahuan\" di pengaturan sistem.</string>
104:    <string name="home_wireless_adb_description">Pada Android 11 atau yang lebih baru, Anda dapat mengaktifkan debug Nirkabel dan memulai Shizuku langsung dari perangkat Anda, tanpa menyambungkan ke komputer.&lt;p&gt;Silakan lihat panduan langkah demi langkah terlebih dahulu.</string>
105:    <string name="adb_pairing_tutorial_content_notification">Notifikasi dari Shizuku akan membantu Anda untuk menyelesaikan pemasangan.</string>
106:    <string name="adb_pairing_tutorial_content_steps">Masuk \"Opsi developer\" - \"Debug nirkabel\". Sentuh \"Sambungkan perangkat dengan kode penghubung\", Anda akan melihat enam digit kode.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Masukkan kode pada notifikasi untuk menyelesaikan penyambungan.</string>
108:    <string name="notification_channel_adb_pairing">Pemasangan debug nirkabel</string>
109:    <string name="notification_adb_pairing_input_paring_code">Masukkan kode penyambungan</string>
110:    <string name="notification_adb_pairing_searching_for_service_title">Mencari layanan penyambungan</string>
111:    <string name="notification_adb_pairing_service_found_title">Layanan penyambungan ditemukan</string>
112:    <string name="notification_adb_pairing_stop_searching">Berhenti mencari</string>
113:    <string name="notification_adb_pairing_succeed_text">Anda dapat memulai layanan Shizuku sekarang.</string>
114:    <string name="notification_adb_pairing_failed_title">Penyambungan gagal</string>
115:    <string name="notification_adb_pairing_retry">Ulangi</string>
116:    <string name="adb_pairing_tutorial_title">Pasangkan Shizuku dengan perangkat Anda</string>
117:    <string name="notification_adb_pairing_working_title">Penyambungan dalam proses</string>
118:    <string name="notification_adb_pairing_succeed_title">Penyambungan berhasil</string>
120:    <string name="adb_pairing_tutorial_content_notification_blocked">Proses penyambungan membutuhkan Anda untuk berinteraksi dengan notifikasi dari Shizuku. Mohon izinkan Shizuku untuk mengirim pemberitahuan.</string>
121:    <string name="home_wireless_adb_view_guide_button">Panduan langkah demi langkah</string>
122:    <string name="adb_pairing_tutorial_content_finish">Kembali ke Shizuku dan mulai Shizuku.</string>
123:    <string name="adb_pairing_tutorial_content_left_is_clickable">Harap dicatat, bagian kiri dari opsi \"Debug nirkabel \" dapat diklik, mengetuknya akan membuka halaman baru. Hanya menyalakan sakelar di sebelah kanan yang salah.</string>
124:    <string name="adb_pairing_tutorial_content_miui_2">Jika tidak, Anda mungkin tidak dapat memasukan kode penyandingan dari notifikasi.</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku membutuhkan akses ke jaringan lokal. Itu dikontrol oleh izin jaringan.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Beberapa sistem (seperti MIUI) melarang aplikasi untuk mengakses jaringan ketika tidak terlihat, bahkan jika aplikasi berjalan dilatar depan. Tolong matikan fitur optimisasi baterai untuk Shizuku pada sistem tersebut.</string>

manager/src/main/res/values-fr/strings.xml
5:    <string name="dialog_adb_pairing_discovery">Recherche du service d\'association</string>
6:    <string name="dialog_adb_pairing_title">Associer avec l\'appareil</string>
7:    <string name="adb_pairing">Association</string>
25:    <string name="notification_adb_pairing_retry">Réessayer</string>
26:    <string name="notification_adb_pairing_failed_title">L\'association a échoué</string>
27:    <string name="notification_adb_pairing_succeed_text">Vous pouvez démarrer le service de Shizuku maintenant.</string>
28:    <string name="notification_adb_pairing_succeed_title">Association terminée</string>
29:    <string name="notification_adb_pairing_working_title">Association en cours</string>
30:    <string name="notification_adb_pairing_stop_searching">Arrêter de chercher</string>
31:    <string name="notification_adb_pairing_service_found_title">Service d\'association trouvé</string>
32:    <string name="notification_adb_pairing_searching_for_service_title">Recherche du service d\'association</string>
33:    <string name="notification_adb_pairing_input_paring_code">Entrer le code d\'association</string>
34:    <string name="notification_channel_adb_pairing">Association du débogage sans fil</string>
83:    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
84:    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
85:    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
87:    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
88:    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
89:    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
92:    <string name="adb_pair_required">Merci d\'aller à l\'étape d\'association d\'abord.</string>
94:    <string name="adb_pairing_requires_multi_window_reason">Le système nécessite que la fenêtre d\'association soit toujours visible, l\'utilisation du mode écran partagé est la seule manière de laisser cette appli et la fenêtre système visibles au même moment.</string>
95:    <string name="adb_pairing_requires_multi_window">Merci d\'activer le mode écran partagé (mode multi-fenêtres) d\'abord.</string>
96:    <string name="dialog_adb_pairing_message">Merci de démarrer l\'association en suivant les étapes suivantes : \"Options pour les développeurs\" - \"Débogage sans fil\" - \"Associer avec un code d\'association\".\n\nAprès que le processus d\'association ai démarré, vous serez capable d\'entrer le code d\'association.</string>
97:    <string name="dialog_wireless_adb_not_enabled">Le débogage sans fil n\'est pas activé.\nNote, avant Android 11, pour activer le débogage sans fil, la connexion à un ordinateur est requise.</string>
99:    <string name="dialog_adb_pairing_paring_code">Code d\'association</string>
104:    <string name="home_wireless_adb_view_guide_button">Guide étape par étape</string>
105:    <string name="home_wireless_adb_description_pre_11">Avant Android 11, la connection à un ordinateur est requise pour activer le débogage sans fil.</string>
106:    <string name="home_wireless_adb_description">Sur Android 11 ou supérieur, vous pouvez activer le débogage sans fil et démarrer Shizuku directement depuis votre appareil, sans le connecter à un ordinateur.&lt;p&gt;Merci de lire le guide étape par étape d\'abord.</string>
107:    <string name="home_wireless_adb_title">Démarrer par débogage sans fil</string>
118:    <string name="adb_pairing_tutorial_content_miui_2">Sinon, vous ne pourrez peut-être pas saisir le code d\'association depuis la notification.</string>
119:    <string name="adb_pairing_tutorial_content_network">Shizuku requiert l\'accès au réseau local. C\'est contrôlé par l\'autorisation réseau.</string>
120:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Certains systèmes (tels que MIUI) interdisent aux applis d\'accéder au réseau quand elles ne sont pas visibles, même si l\'appli utilise un service de premier plan comme standard. Merci de désactiver l\'optimisation de la batterie pour Shizuku sur de tels systèmes.</string>
122:    <string name="adb_pairing_tutorial_content_left_is_clickable">Veuillez noter que la partie gauche de l\'option \"Débogage sans fil\" est clickable, la tapper va ouvrir une nouvelle page. Seulement activer le commutateur à droite est incorrect.</string>

manager/src/main/res/values-ja/strings.xml
36:    <string name="adb_pair_required">まずはペアリングの手順を行ってください。</string>
39:    <string name="adb_pairing_requires_multi_window_reason">システムではペアリングダイアログが常に表示されている必要があり、このアプリとシステムダイアログを同時に表示させるには、分割画面を使用するしかありません。</string>
42:    <string name="adb_pairing_requires_multi_window">最初に分割画面（マルチウィンドウ）モードに入ってください。</string>
43:    <string name="dialog_wireless_adb_not_enabled">ワイヤレスデバッグが有効になっていません。
45:    <string name="dialog_adb_pairing_message">以下の手順でペアリングを開始してください。「開発者向けオプション」＞「ワイヤレスデバッグ」＞「ペア設定コードによるデバイスのペアの設定」を選択します。
48:    <string name="dialog_adb_pairing_discovery">ペアリングサービスの検索</string>
49:    <string name="dialog_adb_pairing_paring_code">ペアリングコード</string>
54:    <string name="adb_pairing">ペアリング</string>
55:    <string name="dialog_adb_pairing_title">デバイスとのペアリング</string>
58:    <string name="home_wireless_adb_title">ワイヤレスデバッグで開始</string>
102:    <string name="home_wireless_adb_description">Android 11以上ではワイヤレスデバッグを有効にして、コンピュータに接続することなくデバイスから直接Shizukuを起動できます。&lt;p&gt;詳しくはガイドをご覧ください。</string>
104:    <string name="home_wireless_adb_description_pre_11">Android 11以前では、ワイヤレスデバッグを有効にするためにパソコンとの接続が必要です。</string>
105:    <string name="home_wireless_adb_view_guide_button">ガイド</string>
106:    <string name="notification_adb_pairing_working_title">ペアリング中</string>
107:    <string name="notification_adb_pairing_succeed_title">ペアリングしました</string>
108:    <string name="adb_pairing_tutorial_content_steps">「開発者向けオプション」&gt;「ワイヤレスデバック」を選択し、「ペア設定コードによるデバイスのペア設定」をタップすると、6桁のコードが表示されます。</string>
109:    <string name="adb_pairing_tutorial_content_notification">Shizukuからの通知でペアリングが完了します。</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">通知にコードを入力してペアリングします。</string>
111:    <string name="adb_pairing_tutorial_content_miui">MIUIユーザーはシステムの設定から「通知」→「通知のシェード」から通知スタイルを「Android」に変更する必要がある場合があります。</string>
112:    <string name="notification_channel_adb_pairing">ワイヤレスデバックペアリング</string>
113:    <string name="notification_adb_pairing_input_paring_code">ペアリングコードを入力</string>
114:    <string name="notification_adb_pairing_searching_for_service_title">ペアリングサービスを探しています</string>
115:    <string name="notification_adb_pairing_stop_searching">探すことを停止しています</string>
116:    <string name="notification_adb_pairing_succeed_text">Shizukuサービスをスタートさせられます。</string>
117:    <string name="notification_adb_pairing_failed_title">ペアリングに失敗しました</string>
118:    <string name="notification_adb_pairing_retry">再試行</string>
119:    <string name="adb_pairing_tutorial_title">お使いのデバイスとShizukuをペアリングする</string>
120:    <string name="adb_pairing_tutorial_content_notification_blocked">ペアリング手順はShizukuからの通知を操作する必要があります。Shizukuからの通知を許可してください。</string>
121:    <string name="adb_pairing_tutorial_content_finish">Shizukuに戻り、スタートします。</string>
122:    <string name="notification_adb_pairing_service_found_title">ペアリングサービスを見つけました</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">一部のシステム（MIUIなど）では、アプリが標準でフォアグラウンドサービスを使用していても、アプリが表示されていないときはネットワークにアクセスすることを許可しないようになっています。そのようなシステムでは、Shizukuのバッテリー最適化機能を無効にしてください。</string>
127:    <string name="adb_pairing_tutorial_content_network">Shizukuはローカルネットワークにアクセスする必要があります。ネットワーク権限で管理されています。</string>
128:    <string name="adb_pairing_tutorial_content_left_is_clickable">なお、「ワイヤレスデバッグ」オプションの左側はクリック可能で、タップすると新しいページが表示されます。右側のスイッチだけをオンにするのは誤りです。</string>
129:    <string name="adb_pairing_tutorial_content_miui_2">場合によっては、通知からペアリングコードを入力できないことがあります。</string>

manager/src/main/res/values-fil/strings.xml
37:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Sa ilang sistema (tulad ng MIUI), hindi maa-access ng mga app ang network kapag hindi sila nakikita, kahit gumagamit ang app ng pangkaraniwang foreground na serbisyo. Patayin ang pag-optimize ng baterya para sa Shizuku sa mga sistemang iyon.</string>
38:    <string name="adb_pairing_tutorial_content_network">Kailangang ma-access ng Shizuku ang lokal na network. Kinokontrol ito ng pahintulot sa network.</string>
39:    <string name="adb_pairing_tutorial_content_finish">Bumalik sa Shizuku at simulan ang Shizuku.</string>
40:    <string name="adb_pairing_tutorial_content_left_is_clickable">Tandaan, ang kaliwang bahagi ng \"Wireless na pag-debug\" ay napipindot, nagbubukas ito ng bagong pahina. Mali kung pipindutin mo lang ang switch sa kanan.</string>
41:    <string name="adb_pairing_tutorial_content_miui_2">Kung hindi mo ito gagawin, maaaring hindi mo mailalagay ang code ng pagpapares sa notipikasyon.</string>
42:    <string name="adb_pairing_tutorial_content_miui">Maaaring kailangan ng mga gumagamit ng MIUI na gawing \"Android\" ang estilo ng notipikasyon sa \"Notification\" - \"Notification shade\" sa system settings.</string>
43:    <string name="adb_pairing_tutorial_content_notification_blocked">Kailangan mong makisalamuha sa isang notipikasyon mula sa Shizuku para makumpleto ang proseso sa pagpapares. Mangyaring payagan ang Shizuku na magpadala ng mga notipikasyon.</string>
44:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Ilagay ang code sa notipikasyon para makumpleto ang pagpapares.</string>
45:    <string name="adb_pairing_tutorial_content_steps">Pumunta sa \"Mga opsyon ng developer\" - \"Wireless na pag-debug\". Pindutin ang \"Pinapares ang device gamit ang code ng pagpapares\", may anim-na-numerong code kang makikita.</string>
46:    <string name="adb_pairing_tutorial_content_notification">Tutulungan ka ng isang notipikasyon mula sa Shizuku na tapusin ang pagpapares.</string>
47:    <string name="adb_pairing_tutorial_title">Ipares ang Shizuku sa device mo</string>
50:    <string name="adb_pair_required">Sundin muna ang mga hakbang sa pagpapares.</string>
53:    <string name="adb_pairing_requires_multi_window_reason">Kailangan ng sistemang laging makita ang diyalogo ng pagpapares, kaya split-screen mode lang ang paraan para makita ang app na ito at ang diyalogo ng sistema nang sabay.</string>
54:    <string name="adb_pairing_requires_multi_window">Pumunta muna sa split-screen (multi-window) mode.</string>
55:    <string name="dialog_adb_pairing_message">Mangyaring simulan ang pagpapares, pumunta sa: \"Mga opsyon ng developer\" - \"Wireless na pag-debug\" - \"Pinapares ang device gamit ang code ng pagpapares\".
58:    <string name="dialog_wireless_adb_not_enabled">Hindi nakabukas ang wireless na pag-debug.
62:    <string name="dialog_adb_pairing_paring_code">Code ng pagpapares</string>
63:    <string name="dialog_adb_pairing_discovery">Hinahanap ang serbisyo ng pagpapares</string>
64:    <string name="dialog_adb_pairing_title">Makipagpares sa device</string>
65:    <string name="adb_pairing">Pagpapares</string>
73:    <string name="home_wireless_adb_view_guide_button">Hakbang-hakbang na gabay</string>
74:    <string name="home_wireless_adb_description_pre_11">Kailangang kumonekta sa kompyuter para mabuksan ang Wireless na pag-debug sa Android 10 pababa.</string>
75:    <string name="home_wireless_adb_description">Pwede mong buksan ang Wireless na pag-debug at simulan ang Shizuku direkta sa iyong device nang hindi kumokonekta sa kompyuter sa Android 11 pataas.&lt;p&gt;Mangyaring sumangguni muna sa gabay.</string>
76:    <string name="home_wireless_adb_title">Simulan gamit ang Wireless na pag-debug</string>
89:    <string name="notification_adb_pairing_failed_title">Nagkaproblema sa pagpapares</string>
90:    <string name="notification_adb_pairing_succeed_text">Masisimulan mo na ngayon ang serbisyo ng Shizuku.</string>
91:    <string name="notification_adb_pairing_succeed_title">Matagumpay na nakapagpares</string>
92:    <string name="notification_adb_pairing_working_title">Kasalukuyang nagpapares</string>
93:    <string name="notification_adb_pairing_stop_searching">Ihinto ang paghahanap</string>
94:    <string name="notification_adb_pairing_service_found_title">Nakahanap ng serbisyo sa pagpapares</string>
95:    <string name="notification_adb_pairing_searching_for_service_title">Naghahanap ng serbisyo sa pagpapares</string>
97:    <string name="notification_adb_pairing_input_paring_code">Ilagay ang code ng pagpapares</string>
98:    <string name="notification_channel_adb_pairing">Pagpapares ng wireless na pag-debug</string>
125:    <string name="notification_adb_pairing_retry">Subukan ulit</string>

manager/src/main/res/values-es-rCL/strings.xml
3:    <string name="home_wireless_adb_title">Iniciar desde depuración inalámbrica</string>
16:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
17:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>

manager/src/main/res/values-uk/strings.xml
47:    <string name="home_wireless_adb_title">Запуск за допомогою налагоджування через Wi-Fi</string>
48:    <string name="adb_pairing_tutorial_content_notification">Повідомлення від Shizuku допоможе вам закінчити парування.</string>
49:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введіть код в повідомленні щоб завершити парування.</string>
50:    <string name="adb_pairing_tutorial_title">Парувати Shizuku з вашим пристроєм</string>
52:    <string name="adb_pairing_tutorial_content_notification_blocked">Процес парування потребує, щоб ви взаємодіяли із сповіщенням від Shizuku. Будь ласка, дозвольте Shizuku публікувати сповіщення.</string>
53:    <string name="home_wireless_adb_description">Починаючи з Android 11 та вище, ви можете ввімкнути налагодження через WiFi та запустити Shizuku прямо з вашого пристрою, не під\'єднуючись до комп\'ютеру.&lt;p&gt;Будь ласка, спочатку перегляньте інструкцію.</string>
54:    <string name="home_wireless_adb_view_guide_button">Покрокова інструкція</string>
61:    <string name="adb_pairing">Парування</string>
62:    <string name="dialog_adb_pairing_title">Спарувати з пристроєм</string>
63:    <string name="dialog_adb_pairing_discovery">Пошук сервісу парування</string>
64:    <string name="dialog_adb_pairing_paring_code">Код парування</string>
67:    <string name="dialog_wireless_adb_not_enabled">Налагодження через Wi-Fi не ввімкнено.
69:    <string name="dialog_adb_pairing_message">Будь ласка, почніть парування, виконавши такі кроки: \"Параметри розробника\" - \"Налагодження через Wi-Fi\" - \"Підключати пристрій за допомогою коду підключення\".
72:    <string name="adb_pairing_requires_multi_window">Спершу увійдіть в режим розділеного екрана (багатьох вікон).</string>
73:    <string name="adb_pairing_requires_multi_window_reason">Системі потрібно, щоб діалогове вікно парування завжди було видимим. Використання режиму розділеного екрана — єдиний спосіб, щоб ця програма та системне діалогове вікно були видимими одночасно.</string>
74:    <string name="adb_pair_required">Будь ласка, спочатку пройдіть етап парування.</string>
78:    <string name="adb_pairing_tutorial_content_steps">Зайдіть в \"Параметри розробника\" - \"Налагодження через Wi-Fi\". Натисніть на \"Підключати пристрій за допомогою коду підключення\", ви побачите шестизначний код.</string>
81:    <string name="adb_pairing_tutorial_content_miui">Користувачам MIUI, иожливо, доведеться змінити стіль сповіщень на \"Android\" із \"Сповіщення\" - \"Панель сповіщень\" в системних налаштуваннях.</string>
83:    <string name="adb_pairing_tutorial_content_miui_2">В іншому випадку, ви, можливо, не зможете увести код парування з повідомлення.</string>
90:    <string name="notification_adb_pairing_succeed_title">Парування успішне</string>
94:    <string name="notification_adb_pairing_retry">Спробувати ще раз</string>
95:    <string name="notification_adb_pairing_failed_title">Парування невдале</string>
98:    <string name="adb_pairing_tutorial_content_network">Shizuku потрібен доступ до локальної мережі. Це контролюється дозволом мережі.</string>
99:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Деякі системи (наприклад, MIUI) забороняють програмам доступ до мережі коли їх не видно, навіть якщо програма використовує фоновий сервіс за замовчуванням. Будь ласка, вимкніть оптимізацію батареї для Shizuku на таких системах.</string>
101:    <string name="home_wireless_adb_description_pre_11">До Android 11, потрібно під\'єднатися до комп\'ютеру щоб ввімкнути налагодження через Wi-FI.</string>
102:    <string name="adb_pairing_tutorial_content_finish">Поверніться до Shizuku та запустіть Shizuku.</string>
109:    <string name="notification_channel_adb_pairing">Парування для налагодження по Wi-Fi</string>
110:    <string name="notification_adb_pairing_input_paring_code">Уведіть код парування</string>
111:    <string name="notification_adb_pairing_searching_for_service_title">Пошук пристрою для парування</string>
112:    <string name="notification_adb_pairing_service_found_title">Сервіс парування знайдено</string>
113:    <string name="notification_adb_pairing_stop_searching">Зупинити пошук</string>
114:    <string name="notification_adb_pairing_working_title">Виконується створення пари</string>
115:    <string name="notification_adb_pairing_succeed_text">Тепер ви можете запустити сервіс Shizuku.</string>
117:    <string name="adb_pairing_tutorial_content_left_is_clickable">Зверніть увагу, на ліву частину \"Налагодження по Wi-Fi\" можна натиснути, при натисканні відкриється нова сторіна. Лише вмикати перемикач справа неправильно.</string>

manager/src/main/res/values-pl/strings.xml
11:    <string name="home_wireless_adb_title">Uruchom przez debugowanie bezprzewodowe</string>
14:    <string name="dialog_wireless_adb_not_enabled">Debugowanie bezprzewodowe jest wyłączone.
26:    <string name="adb_pair_required">Najpierw przejdż przez krok parowania.</string>
29:    <string name="dialog_adb_pairing_paring_code">Kod parowania</string>
30:    <string name="dialog_adb_pairing_discovery">Szukanie usługi parowania</string>
31:    <string name="dialog_adb_pairing_title">Sparuj z urządzeniem</string>
32:    <string name="adb_pairing">Parowanie</string>
60:    <string name="adb_pairing_requires_multi_window_reason">System wymaga ciągle otwartego okna parowania, używanie trybu podzielonego ekranu jest jedyną opcją aby korzystać z aplikacji i okna parowania w jednej chwili.</string>
62:    <string name="dialog_adb_pairing_message">Proszę rozpocznij parowanie podejmując następujące czynności: \"Opcje dla programistów\" - \"Bezprzewodowe debugowanie\" - \"Sparuj urządzenie używając kodu parowania\".
65:    <string name="adb_pairing_requires_multi_window">Proszę, uruchom najpierw tryb podzielonego ekranu.</string>
105:    <string name="home_wireless_adb_description">Od systemu Android w wersji 11 możesz używać debugowania za pomocą sieci Wifi i za pomocą tego uruchamiać Shizuku bezpośrednio z urządzenia, bez potrzeby podłączania do komputera.&lt;p&gt;Przejrzyj instrukcje krok po kroku żeby dowiedzieć się jak to skonfigurować.</string>
106:    <string name="home_wireless_adb_description_pre_11">Dla systemów Android w wersji 10 i starszej wymagane jest podłączenie do komputera w celu uruchomienia debugowania za pomocą sieci Wifi.</string>
107:    <string name="adb_pairing_tutorial_content_miui">Użytkownicy MIUI mogą potrzebować zmiany stylu powiadomień na \"Android\". Zmiana ta jest możliwa w menu ustawień systemu \"Powiadomienia\" - \"Styl powiadomień\".</string>
108:    <string name="notification_channel_adb_pairing">Parowanie debugowania bezprzewodowego</string>
109:    <string name="notification_adb_pairing_input_paring_code">Wprowadź kod parowania</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Wprowadź kod parowania w okienku powiadomienia aby ukończyć parowanie.</string>
111:    <string name="adb_pairing_tutorial_content_notification">Powiadomienie od Shizuku pomoże w dokończeniu parowania.</string>
112:    <string name="adb_pairing_tutorial_content_steps">Wejdź w menu \"Opcje programistyczne\" - \"Debugowanie bezprzewodowe\". Tapnij \"Sparuj urządzenie przy pomocy kodu parowania\" i zobaczysz 6-cio cyfrowy kod parowania.</string>
113:    <string name="notification_adb_pairing_retry">Ponów</string>
114:    <string name="notification_adb_pairing_failed_title">Parowanie nie powiodło się</string>
115:    <string name="adb_pairing_tutorial_title">Sparuj Shizuku ze swoim urządzeniem</string>
116:    <string name="home_wireless_adb_view_guide_button">Instrukcja krok po kroku</string>
117:    <string name="adb_pairing_tutorial_content_finish">Wróć do aplikacji Shizuku i uruchom Shizuku.</string>
118:    <string name="notification_adb_pairing_searching_for_service_title">Wyszukiwanie usługi parowania</string>
119:    <string name="notification_adb_pairing_service_found_title">Znaleziono usługę parowania</string>
120:    <string name="notification_adb_pairing_stop_searching">Przestań szukać</string>
121:    <string name="notification_adb_pairing_working_title">Parowanie w trakcie</string>
122:    <string name="notification_adb_pairing_succeed_title">Parowanie przebiegło pomyślnie</string>
123:    <string name="notification_adb_pairing_succeed_text">Możesz teraz wystartować usługę Shizuku.</string>
125:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces parowania wymaga twojej interakcji z powiadomieniem od Shizuku. Zezwol Shizuku na wyświetlanie powiadomień.</string>
133:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Niektóre systemy (takie jak MIUI) nie zezwalają aplikacjom na dostęp do sieci, gdy nie są one widoczne, nawet jeśli aplikacja standardowo korzysta z usługi pierwszego planu. Proszę wyłączyć funkcje optymalizacji baterii dla Shizuku w takich systemach.</string>
134:    <string name="adb_pairing_tutorial_content_network">Shizuku potrzebuje dostęp do sieci lokalnej. Jest kontrolowany przez pozwolenie sieciowe.</string>
135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Należy pamiętać, że lewą część opcji „Debugowanie sieci bezprzewodowej” można kliknąć, dotknięcie jej spowoduje otwarcie nowej strony. Jedynie włączenie przełącznika po prawej stronie jest nieprawidłowe.</string>
136:    <string name="adb_pairing_tutorial_content_miui_2">W przeciwnym razie wprowadzenie kodu parowania z powiadomienia może nie być możliwe.</string>

manager/src/main/res/values-ca/strings.xml
6:    <string name="home_wireless_adb_description_pre_11">Abans d\'Android 11, cal connectar-se a un ordinador per habilitar la depuració sense fil.</string>
9:    <string name="dialog_adb_pairing_paring_code">Codi d\'aparellament</string>
10:    <string name="dialog_adb_pairing_discovery">S\'està buscant el servei d\'aparellament</string>
11:    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
12:    <string name="adb_pairing">Maridatge</string>
16:    <string name="home_wireless_adb_view_guide_button">Guia pas a pas</string>
17:    <string name="home_wireless_adb_title">Comenceu mitjançant la depuració sense fil</string>

manager/src/main/res/values-sr/strings.xml
8:    <string name="home_wireless_adb_view_guide_button">Vodič Korak-po-korak</string>
9:    <string name="home_wireless_adb_description_pre_11">"Pre Android verzije softvera 11, konekcija sa računarom bila je neophodna  u cilju omogućavanja rada režima Bežično otklanjanja grešaka."</string>
10:    <string name="home_wireless_adb_description">"Za Android verziju softvera 11 i više, možete omogućavanjem rada režima Bežičnog otklanjanja grešaka pokrenuti Shizuku aplikaciju direktno sa Vašeg  telefona, zaobilazeći konekciju sa računarom.&lt;p&gt; Molimo Vas, najpre pogledajte vodič Korak-po-korak."</string>
11:    <string name="home_wireless_adb_title">Pokreni preko Bežičnog otklanjanja grešaka</string>
22:    <string name="dialog_adb_pairing_title">Upari sa uređajem</string>
23:    <string name="dialog_adb_pairing_discovery">Traženje uređaja za uparivanje</string>
24:    <string name="dialog_adb_pairing_paring_code">Kód za uparivanje</string>
27:    <string name="dialog_wireless_adb_not_enabled">Bežično otklanjanje grešaka nije omogućeno.
29:    <string name="dialog_adb_pairing_message">"Molim Vas, započnite proces uparivanja prateći sledeće korake: \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\" - \"Uparivanje  uređaja pomoću kóda za uparivanje\".
32:    <string name="adb_pairing_requires_multi_window">Molim Vas, najpre izaberite režim podeljenog ekrana, odnosno režim više prozora.</string>
35:    <string name="adb_pair_required">Molim Vas, najpre prođite kroz korake za uparivanje uređaja.</string>
38:    <string name="adb_pairing_tutorial_title">Uparite Shizuku sa Vašim uređajem</string>
39:    <string name="adb_pairing_tutorial_content_notification">Notifikacija iz Shizuku aplikacije će Vam pomoći da dovršite uparivanje.</string>
40:    <string name="adb_pairing_tutorial_content_steps">Otvorite sekciju \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\". Dodirnite \"Uparivanje uređaja pomoću kóda za uparivanje\" i pojaviće Vam se 6-cifreni kód.</string>

manager/src/main/res/values-hy/strings.xml
48:    <string name="adb_pair_required">Խնդրում ենք սկզբում կատարել զուգելու քայլերը։</string>
51:    <string name="adb_pairing_requires_multi_window_reason">Համակարգին անհրաժեշտ է որ զուգման պատուհանը միշտ երևա։ Էկրանի կիսման ռեժիմը միակ միջոցն է որ այս ծրագիրը և զուգման պատուհանը միաժամանակ երևան։</string>
52:    <string name="adb_pairing_requires_multi_window">Սկզբում միացրեք էկրանի կիսման ռեժիմը։</string>
53:    <string name="dialog_adb_pairing_message">Սկսեք զուգելը հետևյալ քայլերով. «Ծրագրավորողի կարգավորումներ» - «Անլար կարգաբերում» - «Զուգել սարքը զուգվելու կոդով»։
56:    <string name="dialog_wireless_adb_not_enabled">Անլար կարգաբերումը միացված չէ։
60:    <string name="dialog_adb_pairing_title">Զուգել սարքի հետ</string>
61:    <string name="dialog_adb_pairing_discovery">Որոնվում է զուգելու ծառայությունը</string>
62:    <string name="dialog_adb_pairing_paring_code">Զուգելու կոդ</string>
63:    <string name="adb_pairing">Զուգավորում</string>
70:    <string name="home_wireless_adb_title">Միացնել Անլար կարգաբերման օգնությամբ</string>

manager/src/main/res/values/strings.xml
23:    <string name="home_wireless_adb_title"><![CDATA[Start via Wireless debugging]]></string>
24:    <string name="home_wireless_adb_description"><![CDATA[On Android 11 or above, you can enable Wireless debugging and start Shizuku directly from your device, without connecting to a computer.<p>Please view the step-by-step guide first.]]></string>
25:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Before Android 11, connecting to a computer is required to enable Wireless debugging.]]></string>
26:    <string name="home_wireless_adb_view_guide_button">Step-by-step guide</string>
34:    <string name="adb_pairing">Linking</string>
35:    <string name="adb_paired">Linked</string>
36:    <string name="adb_unpair">Unlink</string>
37:    <string name="dialog_adb_pairing_title">Pair with device</string>
38:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
42:    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
44:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
45:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
47:    <string name="adb_pair_required">Please go through the pairing step first.</string>
50:    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
51:    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
52:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
54:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
55:    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
56:    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
57:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
58:    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
59:    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
60:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
67:    <string name="home_wireless_adb_button_stop">Stop</string>
135:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
136:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
137:    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
138:    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
139:    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
140:    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
141:    <string name="notification_adb_pairing_succeed_title">Pairing successful</string>
142:    <string name="notification_adb_pairing_succeed_text">You can start Shizuku service now.</string>
143:    <string name="notification_adb_pairing_failed_title">Pairing failed</string>
144:    <string name="notification_adb_pairing_retry">Retry</string>
186:    <string name="adb_pair">Link</string>
187:    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
188:    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
189:    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>
190:    <string name="dialog_adb_pairing_failed">Pairing could not be completed. Check the pairing code and try again.</string>
191:    <string name="adb_pairing_accessibility_description">Reads the temporary Wireless debugging pairing code when its system dialog is displayed.</string>

manager/src/main/res/values-ars/strings.xml
5:    <string name="home_wireless_adb_description">على إصدارات الأندرويد ١١ او اعلى، فيك تشغل \"المعالجة اللاسلكية\" وتشغل معها شيزوكو مباشرا من جهازك، من دون ما تتصل بالكمبيوتر
7:    <string name="home_wireless_adb_title">بلش بـالمعالجة اللاسلكية</string>

manager/src/main/res/values-sl/strings.xml
3:    <string name="notification_adb_pairing_succeed_title">Seznanitev uspešna</string>
4:    <string name="notification_adb_pairing_working_title">Seznanitev v teku</string>
5:    <string name="notification_adb_pairing_stop_searching">Ustavi iskanje</string>
6:    <string name="notification_adb_pairing_service_found_title">Storitev za seznanjanje najdena</string>
7:    <string name="notification_adb_pairing_searching_for_service_title">Iskanje storitve za seznanjanje</string>
8:    <string name="notification_adb_pairing_input_paring_code">Vnesite seznantitveno kodo</string>
9:    <string name="notification_channel_adb_pairing">Seznanjanje brezžičnega razhroščevanja</string>
23:    <string name="dialog_adb_pairing_message">Prosimo, začnite z seznanitvijo po teh korakih: \"Nastavitve za razvijalce\" - \"Seznanjanje naprave z seznantitveno kodo\".
26:    <string name="dialog_wireless_adb_not_enabled">Brezžično razhroščevanje ni omogočeno.
30:    <string name="dialog_adb_pairing_paring_code">Koda za seznanitev</string>
31:    <string name="dialog_adb_pairing_discovery">Iskanje storitve za seznanjanje</string>
32:    <string name="dialog_adb_pairing_title">Seznani z napravo</string>
33:    <string name="adb_pairing">Seznanjanje</string>
41:    <string name="home_wireless_adb_view_guide_button">Vodnik po korakih</string>
42:    <string name="home_wireless_adb_description_pre_11">Pred Androidom 11, je povezava z računalnikom potrebna, da omogočite Brezžično razhroščevanje.</string>
43:    <string name="home_wireless_adb_description">Na Androidu 11 ali več, lahko vklopite Brezžično razhroščevanje in začnete Shizuku direktno iz vaše naprave, brez povezovanja na računalnik.&lt;p&gt;Prosimo, najprej poglejte vodnik po korakih.</string>
44:    <string name="home_wireless_adb_title">Začni preko Brezžičnega razhroščevanja</string>

manager/src/main/res/layout/home_start_wireless_adb.xml
29:            android:text="@string/home_wireless_adb_title" />
45:        android:text="@string/home_wireless_adb_view_guide_button"
51:        android:text="@string/adb_pair"

manager/src/main/res/values-es/strings.xml
9:    <string name="home_wireless_adb_description">En Android 11 o superior, se puede habilitar Depuración inalámbrica e iniciar Shizuku directamente desde el dispositivo sin la necesidad de una computadora.&lt;p&gt;Por favor revisa la Guía paso a paso.</string>
16:    <string name="home_wireless_adb_title">Iniciar vía Depuración inalámbrica</string>
17:    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
19:    <string name="adb_pairing">Vinculando</string>
20:    <string name="adb_paired">Vinculado</string>
21:    <string name="adb_unpair">Desvincular</string>
25:    <string name="home_wireless_adb_button_stop">Detener</string>
40:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
41:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
42:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
45:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
46:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
49:    <string name="adb_pair_required">Por favor, ve al paso de emparejamiento primero.</string>
52:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
53:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
55:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
56:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
57:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
58:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
59:    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
64:    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
66:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
69:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
70:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
71:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
72:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
100:    <string name="notification_adb_pairing_retry">Reintentar</string>
101:    <string name="notification_adb_pairing_failed_title">Fallo de emparejamiento</string>
102:    <string name="notification_adb_pairing_succeed_text">Puede iniciar el servicio Shizuku ahora.</string>
103:    <string name="notification_adb_pairing_succeed_title">Emparejado completo</string>
104:    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
105:    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
106:    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
107:    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
108:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
109:    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
154:    <string name="adb_pair">Vincular</string>
155:    <string name="dialog_adb_pairing_failed">No se pudo completar el emparejamiento. Comprueba el código e inténtalo de nuevo.</string>
156:    <string name="adb_pairing_accessibility_description">Lee el código temporal de emparejamiento de depuración inalámbrica cuando se muestra el diálogo del sistema.</string>

manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
53:                    android:text="@string/adb_pairing_tutorial_content_notification"
90:                    android:text="@string/adb_pairing_tutorial_content_notification_blocked"
150:                    android:text="@string/adb_pairing_tutorial_content_network"
161:                    android:text="@string/adb_pairing_tutorial_content_network_limation_not_foreground"
199:                    android:text="@string/adb_pairing_tutorial_content_miui"
210:                    android:text="@string/adb_pairing_tutorial_content_miui_2"
250:                    android:text="@string/adb_pairing_tutorial_content_steps" />
257:                    android:text="@string/adb_pairing_tutorial_content_left_is_clickable"
302:                    android:text="@string/adb_pairing_tutorial_content_enter_pairing_code" />
336:                    android:text="@string/adb_pairing_tutorial_content_finish" />

manager/src/main/res/values-vi/strings.xml
11:    <string name="home_wireless_adb_title">Bắt đầu thông qua Gỡ lỗi không dây</string>
18:    <string name="dialog_adb_pairing_title">Ghép nối với thiết bị</string>
19:    <string name="dialog_adb_pairing_discovery">Đang tìm kiếm dịch vụ ghép nối</string>
20:    <string name="dialog_adb_pairing_paring_code">Mã ghép nối</string>
21:    <string name="adb_pairing">Ghép nối</string>
22:    <string name="adb_pairing_requires_multi_window">Vui lòng vào chế độ chia đôi màn hình (đa cửa sổ) trước.</string>
23:    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
34:    <string name="adb_pair_required">Vui lòng thực hiện bước ghép nối trước.</string>
90:    <string name="dialog_wireless_adb_not_enabled">Gỡ lỗi không dây không được kích hoạt.
92:    <string name="dialog_adb_pairing_message">Vui lòng bắt đầu ghép nối theo các bước sau: \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi không dây\" - \"Ghép nối thiết bị bằng mã ghép nối\".
102:    <string name="home_wireless_adb_description_pre_11">Trước Android 11, kết nối với máy tính là yêu cầu bắt buộc để bật Gỡ lỗi không dây.</string>
103:    <string name="notification_adb_pairing_stop_searching">Dừng tìm kiếm</string>
104:    <string name="adb_pairing_tutorial_content_miui">Người dùng MIUI có thể cần chuyển kiểu thông báo sang \"Android\" từ \"Thông báo\" - \"Bóng thông báo\" trong cài đặt hệ thống.</string>
105:    <string name="notification_adb_pairing_succeed_text">Bạn có thể khởi động dịch vụ Shizuku ngay bây giờ.</string>
106:    <string name="notification_adb_pairing_failed_title">Ghép nối thất bại</string>
107:    <string name="notification_adb_pairing_retry">Thử lại</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Nhập mã vào thông báo để hoàn tất quá trình ghép nối.</string>
109:    <string name="adb_pairing_tutorial_content_notification">Một thông báo từ Shizuku sẽ giúp bạn hoàn thành việc ghép nối.</string>
110:    <string name="adb_pairing_tutorial_content_steps">Nhập \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi qua Wi-Fi\". Nhấn vào \"Ghép nối thiết bị bằng mã ghép nối\", bạn sẽ thấy một mã gồm sáu chữ số.</string>
111:    <string name="adb_pairing_tutorial_title">Ghép nối Shizuku với thiết bị của bạn</string>
113:    <string name="adb_pairing_tutorial_content_notification_blocked">Quá trình ghép nối cần bạn tương tác với thông báo từ Shizuku. Vui lòng cho phép Shizuku đăng thông báo.</string>
114:    <string name="notification_channel_adb_pairing">Ghép nối gỡ lỗi qua Wi-Fi</string>
115:    <string name="notification_adb_pairing_input_paring_code">Nhập mã ghép nối</string>
116:    <string name="home_wireless_adb_view_guide_button">Hướng dẫn từng bước</string>
117:    <string name="adb_pairing_tutorial_content_finish">Quay lại với Shizuku và khởi động Shizuku.</string>
118:    <string name="notification_adb_pairing_searching_for_service_title">Đang tìm kiếm dịch vụ ghép nối</string>
119:    <string name="notification_adb_pairing_service_found_title">Đã tìm thấy dịch vụ ghép nối</string>
120:    <string name="notification_adb_pairing_working_title">Đang trong quá trình ghép nối</string>
121:    <string name="notification_adb_pairing_succeed_title">Ghép nối thành công</string>
122:    <string name="home_wireless_adb_description">Trên Android 11 trở lên, bạn có thể bật tính năng Gỡ lỗi không dây và khởi động Shizuku trực tiếp từ thiết bị của mình mà không cần kết nối với máy tính.&lt;p&gt;Vui lòng xem hướng dẫn từng bước trước.</string>
123:    <string name="adb_pairing_tutorial_content_miui_2">Nếu không, bạn có thể không nhập được mã ghép nối từ thông báo.</string>
124:    <string name="adb_pairing_tutorial_content_left_is_clickable">Xin lưu ý, phần bên trái của tùy chọn \"Gỡ lỗi không dây\" có thể nhấn được, nhấn vào nó sẽ mở ra một trang mới. Chỉ điều chỉnh công tắc ở bên phải là không chính xác.</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku cần truy cập mạng cục bộ. Nó được kiểm soát bởi sự cho phép của mạng.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Một số hệ thống (chẳng hạn như MIUI) không cho phép ứng dụng truy cập mạng khi chúng không hiển thị, ngay cả khi ứng dụng sử dụng dịch vụ nền trước làm tiêu chuẩn. Vui lòng tắt các tính năng tối ưu hóa pin cho Shizuku trên các hệ thống như vậy.</string>

manager/src/main/res/values-it/strings.xml
13:    <string name="home_wireless_adb_title">Avvia tramite Debug Wireless</string>
14:    <string name="home_wireless_adb_description">Su Android 11 o successivi, puoi abilitare il Debug Wireless e avviare Shizuku direttamente dal tuo dispositivo, senza doverti collegare a un computer.&lt;p&gt;Consulta prima la guida passo-passo.</string>
15:    <string name="home_wireless_adb_description_pre_11">Per le versioni precedenti ad Android 11, è necessario collegarsi ad un computer per abilitare il Debug Wireless.</string>
16:    <string name="home_wireless_adb_view_guide_button">Guida passo-passo</string>
21:    <string name="adb_pairing">Accoppiamento</string>
22:    <string name="dialog_adb_pairing_title">Accoppia con il dispositivo</string>
23:    <string name="dialog_adb_pairing_discovery">Ricerca del servizio di accoppiamento</string>
24:    <string name="dialog_adb_pairing_paring_code">Codice di accoppiamento</string>
27:    <string name="adb_pairing_requires_multi_window">Entra prima nella modalità schermo diviso (multi-finestra).</string>
28:    <string name="adb_pairing_requires_multi_window_reason">Il sistema richiede che la finestra di dialogo di accoppiamento sia sempre visibile, l\'utilizzo della modalità schermo diviso è l\'unico modo per rendere visibili contemporaneamente l\'app e la finestra di dialogo di sistema.</string>
31:    <string name="adb_pair_required">Esegui prima la fase di accoppiamento.</string>
33:    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
34:    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
35:    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
37:    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
38:    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
39:    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
44:    <string name="dialog_wireless_adb_not_enabled">Il debug wireless non è abilitato.
46:    <string name="dialog_adb_pairing_message">Inizia l\'accoppiamento con i seguenti passaggi: \"Opzioni sviluppatore\" - \"Debug wireless\" - \"Accoppiamento del dispositivo tramite codice di associazione\".
50:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Alcuni sistemi (come MIUI) non consentono alle app di accedere alla rete quando queste non sono visibili, anche se l\'app utilizza il servizio in primo piano come standard. Disattiva le funzioni di ottimizzazione della batteria per Shizuku su tali sistemi.</string>
51:    <string name="adb_pairing_tutorial_content_miui_2">In caso contrario, potresti non essere in grado di inserire il codice di accoppiamento dalla notifica.</string>
57:    <string name="adb_pairing_tutorial_content_network">Shizuku ha bisogno di accedere alla rete locale. È controllato dal permesso di rete.</string>
81:    <string name="adb_pairing_tutorial_content_left_is_clickable">Tieni presente che la parte a sinistra dell\'opzione \"Debug wireless\" è selezionabile, toccandola si aprirà una nuova pagina. Solo la pressione dell\'interruttore a destra non è corretta.</string>
95:    <string name="notification_adb_pairing_searching_for_service_title">Ricerca del servizio di accoppiamento</string>
113:    <string name="notification_adb_pairing_succeed_text">Ora puoi avviare il servizio Shizuku.</string>
114:    <string name="notification_adb_pairing_retry">Riprova</string>
119:    <string name="notification_channel_adb_pairing">Accoppiamento debug wireless</string>
120:    <string name="notification_adb_pairing_input_paring_code">Inserire codice di associazione</string>
121:    <string name="notification_adb_pairing_service_found_title">Servizio di accoppiamento trovato</string>
122:    <string name="notification_adb_pairing_stop_searching">Interrompi la ricerca</string>
123:    <string name="notification_adb_pairing_working_title">Accoppiamento in corso</string>
124:    <string name="notification_adb_pairing_succeed_title">Accoppiato con successo</string>
125:    <string name="notification_adb_pairing_failed_title">Accoppiamento non riuscito</string>

manager/src/main/res/layout/adb_pair_dialog.xml
26:            android:text="@string/dialog_adb_pairing_message" />
39:                android:text="@string/adb_pairing_requires_multi_window"
47:                android:text="@string/adb_pairing_requires_multi_window_reason" />
56:            android:hint="@string/dialog_adb_pairing_paring_code"
    ~/An/Shizuku_Molules    ext-experimental +1 !27 ?16   
