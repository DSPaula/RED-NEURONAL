    ~/An/Shizuku_Molules    ext-experimental❯ >....                                           
A =====\n'
rg -n 'Guía paso a paso|home_wireless_adb|adb_pairing|adb_paired|action_stop' manager/src/main

printf '\n===== 5. IDENTIDAD DEL APK INSTALADO =====\n'
APK="$PWD/manager/build/outputs/apk/debug/shizuku-v13.6.0.r1096.8c183702-debug.apk"
INSTALLED="$(adb -s emulator-5554 shell pm path moe.shizuku.privileged.api | tr -d '\r' | sed -n 's/^package://p' | head -1)"
adb -s emulator-5554 pull "$INSTALLED" /tmp/shizuku-installed.apk >/dev/null
printf 'APK generado:  '
sha256sum "$APK"
printf 'APK instalado: '
sha256sum /tmp/shizuku-installed.apk

printf '\n===== 6. ESTADO GIT =====\n'
git status --short

===== 1. HOLDER WIRELESS ADB =====
package moe.shizuku.manager.home

import android.content.Context
import rikka.shizuku.Shizuku

import android.content.Intent
import android.os.Build
import android.os.SystemProperties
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
                onPairClicked(v.context)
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
            if (state.paired) R.string.adb_paired
            else R.string.adb_pairing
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

===== 2. HOME ADAPTER =====
package moe.shizuku.manager.home

import android.os.Build
import moe.shizuku.manager.adb.AdbPairingState
import moe.shizuku.manager.management.AppsViewModel
import moe.shizuku.manager.utils.EnvironmentUtils
import moe.shizuku.manager.utils.UserHandleCompat
import rikka.recyclerview.IdBasedRecyclerViewAdapter
import rikka.recyclerview.IndexCreatorPool
import rikka.lifecycle.Status
import rikka.shizuku.Shizuku

class HomeAdapter(private val homeModel: HomeViewModel, private val appsModel: AppsViewModel) :
    IdBasedRecyclerViewAdapter(ArrayList()) {

    init {
        updateData()
        setHasStableIds(true)
    }

    companion object {

        private const val ID_STATUS = 0L
        private const val ID_APPS = 1L
        private const val ID_TERMINAL = 2L
        private const val ID_START_ROOT = 3L
        private const val ID_START_WADB = 4L
        private const val ID_START_ADB = 5L
        private const val ID_LEARN_MORE = 6L
        private const val ID_ADB_PERMISSION_LIMITED = 7L
    }

    override fun onCreateCreatorPool(): IndexCreatorPool {
        return IndexCreatorPool()
    }

    fun updateData() {
        val result = homeModel.serviceStatus.value
        val status = if (result?.status == Status.SUCCESS) result.data else null

        clear()
        if (status == null) {
            notifyDataSetChanged()
            return
        }

        val grantedCount = appsModel.grantedCount.value?.data ?: 0
        val adbPermission = status.permission
        val running = status.isRunning
        val isPrimaryUser = UserHandleCompat.myUserId() == 0

        addItem(ServerStatusViewHolder.CREATOR, status, ID_STATUS)

        if (adbPermission) {
            addItem(ManageAppsViewHolder.CREATOR, status to grantedCount, ID_APPS)
            addItem(TerminalViewHolder.CREATOR, status, ID_TERMINAL)
        }

        if (running && !adbPermission) {
            addItem(AdbPermissionLimitedViewHolder.CREATOR, status, ID_ADB_PERMISSION_LIMITED)
        }

        if (isPrimaryUser) {
            val wirelessAdbAvailable =
                Build.VERSION.SDK_INT >= Build.VERSION_CODES.R ||
                    EnvironmentUtils.getAdbTcpPort() > 0

            // Keep this card visible while running so its main button can stop Shizuku.
            if (running || wirelessAdbAvailable) {
                addItem(
                    StartWirelessAdbViewHolder.CREATOR,
                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
                    ID_START_WADB
                )
            }

            if (!running) {
                val root = EnvironmentUtils.isRooted()

                if (root) {
                    addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
                }

                addItem(StartAdbViewHolder.CREATOR, null, ID_START_ADB)

                if (!root) {
                    addItem(StartRootViewHolder.CREATOR, false, ID_START_ROOT)
                }
            }
        }

        addItem(LearnMoreViewHolder.CREATOR, null, ID_LEARN_MORE)
        notifyDataSetChanged()
    }
}

===== 3. LAYOUTS RELACIONADOS =====
manager/src/main/res/values-es/strings.xml
6-    <string name="home_status_service_not_running">%1$s no se está ejecutando</string>
7-    <string name="home_status_service_is_running">%1$s se está ejecutando</string>
8-    <string name="translation_contributors">NoelFeijooIglesias</string>
9:    <string name="home_wireless_adb_description">En Android 11 o superior, se puede habilitar Depuración inalámbrica e iniciar Shizuku directamente desde el dispositivo sin la necesidad de una computadora.&lt;p&gt;Por favor revisa la Guía paso a paso.</string>
10-    <string name="home_adb_description">Para dispositivos sin acceso root, se necesita ADB para ejecutar Shizuku (requiere conexión a una computadora). Este proceso debe repetirse cada vez que el dispositivo sea reiniciado.Favor <b><a href="%1$s">leer la guía</a></b>.</string>
11-    <string name="home_adb_button_view_help">Leer ayuda</string>
12-    <string name="home_adb_button_view_command">Ver comando</string>
13-    <string name="home_adb_dialog_view_command_message">"&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* Existen  otras consideraciones, por favor confirme que ha leído antes la ayuda."</string>
14-    <string name="home_adb_dialog_view_command_copy_button">Copiar</string>
15-    <string name="home_adb_dialog_view_command_button_send">Enviar</string>
16:    <string name="home_wireless_adb_title">Iniciar vía Depuración inalámbrica</string>
17:    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
19:    <string name="adb_pairing">Emparejar</string>
20-    <string name="adb_paired">Emparejado</string>
21-    <string name="home_root_title">Iniciar (dispositivo rooteado)</string>
22-    <string name="home_root_description_sui">Si esta usando Magisk, puedes probar %1$s. Para usuarios de root, esto eventualmente reemplazará Shizuku. Nota, aplicaciones existentes necesitan cambiar un poco para usar %2$s.</string>
23-    <string name="home_root_button_start">Iniciar</string>
24:    <string name="home_wireless_adb_button_stop">Detener</string>
25-    <string name="home_root_button_restart">Reiniciar</string>
26-    <string name="home_app_management_title">Gestión de aplicaciones</string>
27-    <string name="home_app_management_view_authorized_apps">Toque para administrar aplicaciones autorizadas</string>
--
36-    <string name="home_terminal_title">Usar Shizuku en la consola de comandos</string>
37-    <string name="home_terminal_description">Ejecute comandos atravez de Shizuku en las aplicaciones de terminal que mas le gusten</string>
38-    <string name="home_adb_is_limited_title">Necesitas dar un paso más</string>
39:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
40:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
41:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
42-    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
43-    <string name="cannot_connect_port">No se pudo conectar al servicio de depuración inalámbrica.</string>
44:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
45:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
46-    <string name="adb_error_key_store">No fue posible generar la clave de la depuración inalámbrica.
47-\nEsto podría ser a causa de que el mecanismo de almacenamiento de claves (KeyStore) de este dispositivo este roto.</string>
48-    <string name="adb_pair_required">Por favor, ve al paso de emparejamiento primero.</string>
49-    <string name="development_settings">Opciones para desarrolladores</string>
50-    <string name="notification_settings">Opciones de notificación</string>
51:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
52:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
54:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
55:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
56:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
57:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
58:    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
59-    <string name="dialog_adb_discovery_message">Por favor activa \"Depuración inalámbrica\" en \"Opciones de Desarrollador\". \" Depuración inalámbrica\" se desactiva automáticamente cuando la red cambia.
60-\n
61-\nNota, no deshabilite las \"Opciones de Desarrollador\" o \"Depuración USB\", de lo contrario, Shizuku se detendrá.</string>
62-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, intente deshabilitar y volver a habilitar \"Depuración inalámbrica\" si es que no deja de seguir en búsqueda.</string>
63:    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
64-\nNota, versiones anteriores a Android 11, para habilitar depuración inalámbrica, la conexión a una computadora es requerida.</string>
65:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
66-\n
67-\nDespués de que el proceso de vinculación empiece, usted podrá introducir el código de sincronización\".</string>
68:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
69:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
70:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
71:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
72-    <string name="home_root_description">Además, Shizuku puede iniciarse automáticamente al arrancar el sistema. Si no es así, por favor compruebe si su sistema o si herramientas de terceros no han restringido Shizuku. &lt;br&gt;Puede consultar en %s.</string>
73-    <string name="home_learn_more_title">Aprenda sobre Shizuku</string>
74-    <string name="app_management_dialog_adb_is_limited_title">El permiso de ADB es limitado</string>
--
96-    <string name="permission_warning_template">Permitir <b>%1$s</b> en %2$s\?</string>
97-    <string name="permission_description">Permitir que la aplicación use Shizuku.</string>
98-    <string name="permission_label">acceso Shizuku</string>
99:    <string name="notification_adb_pairing_retry">Reintentar</string>
100:    <string name="notification_adb_pairing_failed_title">Fallo de emparejamiento</string>
101:    <string name="notification_adb_pairing_succeed_text">Puede iniciar el servicio Shizuku ahora.</string>
102:    <string name="notification_adb_pairing_succeed_title">Emparejado completo</string>
103:    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
104:    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
105:    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
106:    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
107:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
108:    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
109-    <string name="notification_working">En proceso…</string>
110-    <string name="notification_service_start_no_root">Fallo al pedir permisos root.</string>
111-    <string name="notification_service_start_failed">El inicio del servicio Shizuku a fallado.</string>
--
146-    <string name="experimental_network_start_permanent_error">No se puede iniciar (%1$s): %2$s</string>
147-    <string name="experimental_network_start_cancelled">La operación de inicio fue cancelada.</string>
148-    <string name="experimental_network_start_unexpected_error">Error inesperado: %1$s</string>
149:    <string name="home_stop_title">Shizuku está en ejecución</string>
150:    <string name="home_stop_description">El servicio Shizuku está activo. Puedes detenerlo aquí.</string>
151:    <string name="home_stop_button">Detener Shizuku</string>
152-</resources>

manager/src/main/res/values/strings.xml
20-    <string name="home_adb_dialog_view_command_button_send">Send</string>
21-
22-    <!-- Home - Wireless Adb -->
23:    <string name="home_wireless_adb_title"><![CDATA[Start via Wireless debugging]]></string>
24:    <string name="home_wireless_adb_description"><![CDATA[On Android 11 or above, you can enable Wireless debugging and start Shizuku directly from your device, without connecting to a computer.<p>Please view the step-by-step guide first.]]></string>
25:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Before Android 11, connecting to a computer is required to enable Wireless debugging.]]></string>
26:    <string name="home_wireless_adb_view_guide_button">Step-by-step guide</string>
27-
28-    <!-- Adb -->
29-    <string name="dialog_adb_discovery">Searching for wireless debugging service</string>
--
31-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Please try to disable and enable \"Wireless debugging\" if it keeps searching.</string>
32-    <string name="dialog_adb_port">Port</string>
33-    <string name="dialog_adb_invalid_port">Port is an integer ranging from 1 to 65535.</string>
34:    <string name="adb_pairing">Pairing</string>
35-    <string name="adb_paired">Paired</string>
36:    <string name="dialog_adb_pairing_title">Pair with device</string>
37:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
38:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
39-    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
40-    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
41:    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
42:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
43:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
44:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
45-    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
46:    <string name="adb_pair_required">Please go through the pairing step first.</string>
47-    <string name="development_settings">Developer options</string>
48-    <string name="notification_settings">Notification options</string>
49:    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
50:    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
51:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
52:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
53:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
54:    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
55:    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
56:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
57:    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
58:    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
59:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
60-
61-    <!-- Home - Root -->
62-    <string name="home_root_title"><![CDATA[Start (for rooted devices)]]></string>
63-    <string name="home_root_description"><![CDATA[In addition, Shizuku can be started automatically on boot. If not, please check if your system or third-party tools have restricted Shizuku.<br>You can refer to %s.]]></string>
64-    <string name="home_root_description_sui"><![CDATA[If you are using Magisk, you can try %1$s. For root users, it will eventually replace Shizuku. Note, existing applications needs to change a little to use %2$s.]]></string>
65-    <string name="home_root_button_start">Start</string>
66:    <string name="home_wireless_adb_button_stop">Stop</string>
67-    <string name="home_root_button_restart">Restart</string>
68-
69-    <!-- Home - Application management -->
--
131-    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
132-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
133-    <string name="notification_working">Working…</string>
134:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
135:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
136:    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
137:    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
138:    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
139:    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
140:    <string name="notification_adb_pairing_succeed_title">Pairing successful</string>
141:    <string name="notification_adb_pairing_succeed_text">You can start Shizuku service now.</string>
142:    <string name="notification_adb_pairing_failed_title">Pairing failed</string>
143:    <string name="notification_adb_pairing_retry">Retry</string>
144-
145-    <!-- Permission related, appears in system permission UI -->
146-    <string name="permission_group_label" translatable="false">Shizuku</string>
--
178-    <string name="experimental_network_start_permanent_error">Cannot start (%1$s): %2$s</string>
179-    <string name="experimental_network_start_cancelled">The start operation was cancelled.</string>
180-    <string name="experimental_network_start_unexpected_error">Unexpected error: %1$s</string>
181:    <string name="home_stop_title">Shizuku is running</string>
182:    <string name="home_stop_description">The Shizuku service is active. You can stop it here.</string>
183:    <string name="home_stop_button">Stop Shizuku</string>
184-</resources>

manager/src/main/res/layout/terminal_tutorial_activity.xml
24-        app:fitsSystemWindowsInsets="bottom|top">
25-
26-        <com.google.android.material.card.MaterialCardView
27:            android:id="@android:id/button2"
28-            style="@style/FilledCard">
29-
30-            <ImageView
--
93-                    android:textColor="?android:textColorSecondary" />
94-
95-                <Button
96:                    android:id="@android:id/button1"
97-                    android:layout_width="wrap_content"
98-                    android:layout_height="wrap_content"
99-                    android:layout_marginTop="8dp"

manager/src/main/res/layout/home_start_wireless_adb.xml
26-            android:layout_height="wrap_content"
27-            android:layout_marginStart="@dimen/home_icon_padding"
28-            android:layout_weight="1"
29:            android:text="@string/home_wireless_adb_title" />
30-
31-    </LinearLayout>
32-
--
42-    <com.google.android.material.button.MaterialButton
43-        android:id="@android:id/button3"
44-        style="@style/CardButton"
45:        android:text="@string/home_wireless_adb_view_guide_button"
46-        app:icon="@drawable/ic_outline_open_in_new_24" />
47-
48-    <com.google.android.material.button.MaterialButton
49:        android:id="@android:id/button2"
50-        style="@style/CardButton"
51:        android:text="@string/adb_pairing"
52-        app:icon="@drawable/ic_baseline_link_24" />
53-
54-    <com.google.android.material.button.MaterialButton
55:        android:id="@android:id/button1"
56-        style="@style/CardButton"
57-        android:text="@string/home_root_button_start"
58-        app:icon="@drawable/ic_server_start_24dp" />

manager/src/main/res/layout/confirmation_dialog.xml
30-        tools:text="@string/permission_warning_template" />
31-
32-    <TextView
33:        android:id="@android:id/button1"
34-        style="@style/GrantPermissionsButtons.Top"
35-        android:text="@string/grant_dialog_button_allow_always" />
36-

manager/src/main/res/layout/home_start_adb.xml
39-        tools:text="@string/home_adb_description" />
40-
41-    <com.google.android.material.button.MaterialButton
42:        android:id="@android:id/button1"
43-        style="@style/CardButton"
44-        android:layout_width="wrap_content"
45-        android:layout_height="wrap_content"

manager/src/main/res/layout/home_extra_step_required.xml
52-        android:textColor="?colorOnErrorContainer" />
53-
54-    <com.google.android.material.button.MaterialButton
55:        android:id="@android:id/button1"
56-        style="@style/CardButton"
57-        android:text="@string/home_adb_button_view_help"
58-        android:textColor="?colorOnError"

manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
50-                    style="@style/TerminalTutorialText"
51-                    android:layout_width="match_parent"
52-                    android:layout_height="wrap_content"
53:                    android:text="@string/adb_pairing_tutorial_content_notification"
54-                    android:textAppearance="?textAppearanceBodyMedium"
55-                    android:textColor="?colorOnSecondaryContainer" />
56-
--
87-                    android:layout_width="wrap_content"
88-                    android:layout_height="wrap_content"
89-                    android:lineSpacingExtra="2sp"
90:                    android:text="@string/adb_pairing_tutorial_content_notification_blocked"
91-                    android:textAppearance="?textAppearanceBodyMedium"
92-                    android:textColor="?colorOnErrorContainer" />
93-
--
147-                    android:layout_width="match_parent"
148-                    android:layout_height="wrap_content"
149-                    android:duplicateParentState="true"
150:                    android:text="@string/adb_pairing_tutorial_content_network"
151-                    android:textAppearance="?textAppearanceBodyMedium"
152-                    android:textColor="?colorOnSecondaryContainer" />
153-
--
158-                    android:layout_marginTop="8dp"
159-                    android:duplicateParentState="true"
160-                    android:fontFamily="sans-serif-medium"
161:                    android:text="@string/adb_pairing_tutorial_content_network_limation_not_foreground"
162-                    android:textAppearance="?textAppearanceBodyMedium"
163-                    android:textColor="?colorOnSecondaryContainer" />
164-
--
196-                    android:layout_width="match_parent"
197-                    android:layout_height="wrap_content"
198-                    android:duplicateParentState="true"
199:                    android:text="@string/adb_pairing_tutorial_content_miui"
200-                    android:textAppearance="?textAppearanceBodyMedium"
201-                    android:textColor="?colorOnErrorContainer" />
202-
--
207-                    android:layout_marginTop="8dp"
208-                    android:duplicateParentState="true"
209-                    android:fontFamily="sans-serif-medium"
210:                    android:text="@string/adb_pairing_tutorial_content_miui_2"
211-                    android:textAppearance="?textAppearanceBodyMedium"
212-                    android:textColor="?colorOnErrorContainer" />
213-
--
247-                    style="@style/TerminalTutorialText"
248-                    android:layout_width="match_parent"
249-                    android:layout_height="wrap_content"
250:                    android:text="@string/adb_pairing_tutorial_content_steps" />
251-
252-                <TextView
253-                    style="@style/TerminalTutorialText"
254-                    android:layout_width="match_parent"
255-                    android:layout_height="wrap_content"
256-                    android:layout_marginTop="8sp"
257:                    android:text="@string/adb_pairing_tutorial_content_left_is_clickable"
258-                    android:textColor="?colorError" />
259-
260-                <Button
--
299-                    style="@style/TerminalTutorialText"
300-                    android:layout_width="match_parent"
301-                    android:layout_height="wrap_content"
302:                    android:text="@string/adb_pairing_tutorial_content_enter_pairing_code" />
303-
304-            </LinearLayout>
305-
--
333-                    style="@style/TerminalTutorialText"
334-                    android:layout_width="match_parent"
335-                    android:layout_height="wrap_content"
336:                    android:text="@string/adb_pairing_tutorial_content_finish" />
337-
338-            </LinearLayout>
339-

manager/src/main/res/layout/home_start_root.xml
41-        tools:text="@string/home_root_description" />
42-
43-    <com.google.android.material.button.MaterialButton
44:        android:id="@android:id/button1"
45-        style="@style/CardButton"
46-        android:enabled="false"
47-        android:text="@string/home_root_button_start"
48-        app:icon="@drawable/ic_server_start_24dp" />
49-
50-    <com.google.android.material.button.MaterialButton
51:        android:id="@android:id/button2"
52-        style="@style/CardButton"
53-        android:enabled="false"
54-        android:text="@string/home_root_button_restart"

manager/src/main/res/layout/adb_pair_dialog.xml
23-            android:layout_width="wrap_content"
24-            android:layout_height="wrap_content"
25-            android:lineSpacingExtra="2sp"
26:            android:text="@string/dialog_adb_pairing_message" />
27-
28-        <LinearLayout
29-            android:id="@android:id/text2"
--
36-                android:layout_height="wrap_content"
37-                android:drawableTint="?colorSafe"
38-                android:drawableTintMode="src_in"
39:                android:text="@string/adb_pairing_requires_multi_window"
40-                android:textColor="?colorSafe" />
41-
42-            <TextView
--
44-                android:layout_height="wrap_content"
45-                android:layout_marginTop="8dp"
46-                android:lineSpacingExtra="2sp"
47:                android:text="@string/adb_pairing_requires_multi_window_reason" />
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

===== 4. REFERENCIAS A LA TARJETA ANTIGUA =====
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
25:        const val notificationChannel = "adb_pairing"
73:                getString(R.string.notification_channel_adb_pairing),
176:            title = getString(R.string.notification_adb_pairing_succeed_title)
177:            text = getString(R.string.notification_adb_pairing_succeed_text)
181:            title = getString(R.string.notification_adb_pairing_failed_title)
235:            getString(R.string.notification_adb_pairing_stop_searching),
254:            getString(R.string.notification_adb_pairing_retry),
262:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
278:            getString(R.string.notification_adb_pairing_input_paring_code),
306:            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
314:            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
323:            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
10:    const val KEY_PAIRED = "adb_pairing_visual_paired"

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
46:            setTitle(R.string.dialog_adb_pairing_title)
97:                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
104:                dialog.setTitle(R.string.dialog_adb_pairing_title)
125:            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
127:            dialog?.setTitle(R.string.dialog_adb_pairing_title)

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
69:            binding.text1.text = context.getString(R.string.home_wireless_adb_description)
72:            binding.text1.text = context.getString(R.string.home_wireless_adb_description_pre_11)
83:            if (state.running) R.string.home_wireless_adb_button_stop
91:            if (state.paired) R.string.adb_paired
92:            else R.string.adb_pairing

manager/src/main/AndroidManifest.xml
96:            android:label="@string/adb_pairing" />

manager/src/main/jni/adb_pairing.cpp
10:#include "adb_pairing.h"

manager/src/main/jni/CMakeLists.txt
34:        adb_pairing.cpp misc.cpp)

manager/src/main/res/values-pt-rBR/strings.xml
30:    <string name="action_stop">Parar o Shizuku</string>
64:    <string name="adb_pairing_requires_multi_window_reason">O sistema necessita da caixa de diálogo de pareamento sempre visível. Usar o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
65:    <string name="adb_pairing_requires_multi_window">Primeiramente, ative o modo de janela dividida, por favor.</string>
66:    <string name="dialog_adb_pairing_message">Comece o pareamento seguindo às etapas: \"Opções do Desenvolvedor\" → \"Depuração por Wi-Fi\" → \"Parear aparelho usando um código de pareamento\".
73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
74:    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
75:    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
76:    <string name="adb_pairing">Pareamento</string>
84:    <string name="home_wireless_adb_title">Começar pela Depuração via Wireless</string>
103:    <string name="notification_adb_pairing_failed_title">Falha no pareamento</string>
104:    <string name="adb_pairing_tutorial_content_miui">Os usuários da MIUI podem precisar mudar o estilo de notificação de \"MIUI\" para \"Android\". Para isso, acesse \"Configurações\", em seguida toque em \"Notificações\", em seguida toque em \"Área de Notificação\". Se você não usa MIUI, ignore isso.</string>
105:    <string name="notification_adb_pairing_succeed_title">Pareamento concluído</string>
106:    <string name="adb_pairing_tutorial_content_steps">Acesse as \"Opções do desenvolvedor\", em seguida \"Depuração por Wi-Fi\". Toque em \"Parear o dispositivo com código de pareamento\", você verá um código de seis dígitos.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digite o código de 6 dígitos na notificação para concluir o pareamento.</string>
108:    <string name="adb_pairing_tutorial_content_notification">Uma notificação do Shizuku ajudará você a concluir o pareamento.</string>
109:    <string name="notification_adb_pairing_service_found_title">Serviço de pareamento encontrado</string>
110:    <string name="notification_adb_pairing_stop_searching">Parar de procurar</string>
111:    <string name="notification_adb_pairing_working_title">Processando pareamento</string>
112:    <string name="notification_adb_pairing_succeed_text">Agora, você pode iniciar o serviço do Shizuku.</string>
113:    <string name="adb_pairing_tutorial_title">Parear Shizuku com seu dispositivo</string>
114:    <string name="home_wireless_adb_description">No Android 11 ou superior, você pode ativar a Depuração via Wireless e iniciar o Shizuku diretamente do seu dispositivo, sem se conectar a um computador. &lt;p&gt; Primeiro, consulte esse guia passo a passo.</string>
115:    <string name="home_wireless_adb_description_pre_11">Antes do Android 11, é necessário conectar-se a um computador para habilitar a Depuração via Wireless.</string>
116:    <string name="home_wireless_adb_view_guide_button">Guia passo a passo</string>
117:    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
119:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
120:    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
121:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
122:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
123:    <string name="notification_adb_pairing_retry">Tentar novamente</string>
124:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
125:    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
126:    <string name="adb_pairing_tutorial_content_miui_2">‎Caso contrário, você pode não conseguir inserir o código de paring a partir da notificação.</string>
127:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão da rede.</string>

manager/src/main/res/values-fa/strings.xml
20:    <string name="home_wireless_adb_title"><![CDATA[از طریق اشکال زدایی بی‌سیم شروع کنید]]></string>
21:    <string name="home_wireless_adb_description"><![CDATA[در اندروید ۱۱ یا بالاتر، می‌توانید اشکال‌زدایی بی‌سیم را فعال کنید و Shizuku را مستقیماً از دستگاه خود بدون اتصال به رایانه شروع کنید.<p>لطفاً ابتدا راهنمای گام به گام را مطالعه کنید.]]></string>
22:    <string name="home_wireless_adb_description_pre_11"><![CDATA[قبل از اندروید ۱۱، برای فعال کردن اشکال‌زدایی بی‌سیم، اتصال به رایانه لازم است.]]></string>
23:    <string name="home_wireless_adb_view_guide_button">راهنمای گام به گام</string>
30:    <string name="adb_pairing">مرتبط کردن</string>
31:    <string name="dialog_adb_pairing_title">مرتبط کردن با دستگاه</string>
32:    <string name="dialog_adb_pairing_discovery">جستجوی خدمات مرتبط کردن</string>
33:    <string name="dialog_adb_pairing_paring_code">رمز مرتبط کردن</string>
37:    <string name="dialog_adb_pairing_message">لطفاً مرتبط کردن را با مراحل زیر شروع کنید: \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" - \"مرتبط کردن دستگاه با استفاده از رمز مرتبط سازی\".\n\nپس از شروع فرآیند جفت‌سازی، می‌توانید رمز جفت‌سازی را وارد کنید.</string>
38:    <string name="adb_pairing_requires_multi_window">لطفاً ابتدا وارد حالت تقسیم صفحه (چند پنجره) شوید.</string>
39:    <string name="adb_pairing_requires_multi_window_reason">دستگاه نیاز دارد گفتگوی جفت‌سازی همیشه قابل مشاهده باشد، استفاده از حالت تقسیم صفحه تنها راهی است که به این برنامه و گفتگوی دستگاه اجازه می‌دهد همزمان قابل مشاهده باشند.</string>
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
110:    <string name="action_stop">توقف Shizuku</string>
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
38:    <string name="action_stop">Parar Shizuku</string>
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
95:    <string name="adb_pairing_requires_multi_window_reason">O sistema requer a caixa de diálogo de emparelhamento sempre visível, usando o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
96:    <string name="adb_pairing_requires_multi_window">Por favor, entre primeiro no modo de tela dividida (várias janelas).</string>
97:    <string name="dialog_adb_pairing_message">Inicie o emparelhamento seguindo as seguintes etapas: \"Opções do desenvolvedor\" - \"Depuração sem fio\" - \"Emparelhando o dispositivo usando o código de emparelhamento\".
104:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
105:    <string name="dialog_adb_pairing_discovery">Procurando serviço de pareamento</string>
106:    <string name="dialog_adb_pairing_title">Emparelhar com dispositivo</string>
107:    <string name="adb_pairing">Emparelhamento</string>
114:    <string name="home_wireless_adb_view_guide_button">Guia passo a passo</string>
115:    <string name="home_wireless_adb_description_pre_11">Antes do Android 11, é necessário conectar-se a um computador para ativar a depuração sem fio.</string>
116:    <string name="home_wireless_adb_description">No Android 11 ou superior, você pode ativar a depuração sem fio e iniciar o Shizuku diretamente do seu dispositivo, sem conectar a um computador.&lt;p&gt;Veja o guia passo a passo primeiro.</string>
117:    <string name="home_wireless_adb_title">Iniciar via depuração sem fio</string>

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
90:    <string name="adb_pairing_requires_multi_window_reason">يتطلب النظام أن يكون مربع حوار الاقتران مرئيًا دائمًا ، واستخدام وضع تقسيم الشاشة هو الطريقة الوحيدة للسماح لهذا التطبيق ومربع حوار النظام بالظهور في نفس الوقت.</string>
91:    <string name="adb_pairing_requires_multi_window">الرجاء إدخال وضع تقسيم الشاشة (متعدد النوافذ) أولاً.</string>
92:    <string name="dialog_adb_pairing_message">يرجى بدء الاقتران بالخطوات التالية: \"خيارات المطور\" - \"التصحيح اللاسلكي\" - \"إقران الجهاز باستخدام رمز الاقتران\".
99:    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
102:    <string name="action_stop">إيقاف Shizuku</string>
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

manager/src/main/res/values-pl/strings.xml
11:    <string name="home_wireless_adb_title">Uruchom przez debugowanie bezprzewodowe</string>
17:    <string name="action_stop">Zatrzymaj Shizuku</string>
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

manager/src/main/res/values-ja/strings.xml
39:    <string name="adb_pairing_requires_multi_window_reason">システムではペアリングダイアログが常に表示されている必要があり、このアプリとシステムダイアログを同時に表示させるには、分割画面を使用するしかありません。</string>
42:    <string name="adb_pairing_requires_multi_window">最初に分割画面（マルチウィンドウ）モードに入ってください。</string>
45:    <string name="dialog_adb_pairing_message">以下の手順でペアリングを開始してください。「開発者向けオプション」＞「ワイヤレスデバッグ」＞「ペア設定コードによるデバイスのペアの設定」を選択します。
48:    <string name="dialog_adb_pairing_discovery">ペアリングサービスの検索</string>
49:    <string name="dialog_adb_pairing_paring_code">ペアリングコード</string>
54:    <string name="adb_pairing">ペアリング</string>
55:    <string name="dialog_adb_pairing_title">デバイスとのペアリング</string>
58:    <string name="home_wireless_adb_title">ワイヤレスデバッグで開始</string>
77:    <string name="action_stop">Shizukuを停止する</string>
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

manager/src/main/res/values-ru/strings.xml
21:    <string name="action_stop">Остановить Shizuku</string>
54:    <string name="adb_pairing_requires_multi_window_reason">Системе нужно постоянно видеть диалоговое окно сопряжения, и многооконный режим – это единственный способ вывести на экран и это приложение, и системное окно одновременно.</string>
55:    <string name="adb_pairing_requires_multi_window">Пожалуйста, сначала активируйте режим разделения экрана (многооконный режим).</string>
56:    <string name="dialog_adb_pairing_message">Пожалуйста, для подключения выполните следующие шаги: «Для разработчиков» – «Отладка по Wi-Fi» – «Подключиться к устройству, используя код».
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

manager/src/main/res/values-he/strings.xml
14:    <string name="home_wireless_adb_description">באנדרואיד 11 ומעלה, אתם יכולים להפעיל ניפוי באגים אלחוטי ולהתחיל את Shizuku ישירות מהמכשיר שלכם, ללא חיבור למחשב. קודם כל, הביטו בבקשה במדריך.</string>
15:    <string name="home_wireless_adb_title">התחל עם ניפוי באגים אלחוטי</string>

manager/src/main/res/values-hu/strings.xml
20:    <string name="home_wireless_adb_title"><![CDATA[Kezdje a vezeték nélküli hibakereséssel]]></string>
21:    <string name="home_wireless_adb_description"><![CDATA[Android 11 vagy újabb rendszeren engedélyezheti a vezeték nélküli hibakeresést, és közvetlenül az eszközéről indíthatja el a Shizukut, anélkül, hogy számítógéphez csatlakozna..<p>Először tekintse meg a lépésről lépésre szóló útmutatót.]]></string>
22:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Az Android 11 előtt a vezeték nélküli hibakeresés engedélyezéséhez csatlakozni kell egy számítógéphez.]]></string>
23:    <string name="home_wireless_adb_view_guide_button">Lépésről-lépésre útmutató</string>
29:    <string name="adb_pairing">Párosítás</string>
30:    <string name="dialog_adb_pairing_title">Párosítás a készülékkel</string>
31:    <string name="dialog_adb_pairing_discovery">Párosítási szolgáltatás keresése</string>
32:    <string name="dialog_adb_pairing_paring_code">Párosítási kód</string>
36:    <string name="dialog_adb_pairing_message">Kezdje el a párosítást a következő lépésekkel: \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" - \"Eszköz párosítása párosítási kóddal\".\n\nA párosítási folyamat megkezdése után beírhatja a párosítási kódot.</string>
37:    <string name="adb_pairing_requires_multi_window">Kérjük, először lépjen az osztott képernyős (több ablakos) módba.</string>
38:    <string name="adb_pairing_requires_multi_window_reason">A rendszer megköveteli, hogy a párosítási párbeszédpanel mindig látható legyen, az osztott képernyős mód az egyetlen módja annak, hogy ez az alkalmazás és a rendszer párbeszédpanel egyszerre látható legyen.</string>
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
109:    <string name="action_stop">A Shizuku leállítása</string>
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

manager/src/main/res/values-sr/strings.xml
8:    <string name="home_wireless_adb_view_guide_button">Vodič Korak-po-korak</string>
9:    <string name="home_wireless_adb_description_pre_11">"Pre Android verzije softvera 11, konekcija sa računarom bila je neophodna  u cilju omogućavanja rada režima Bežično otklanjanja grešaka."</string>
10:    <string name="home_wireless_adb_description">"Za Android verziju softvera 11 i više, možete omogućavanjem rada režima Bežičnog otklanjanja grešaka pokrenuti Shizuku aplikaciju direktno sa Vašeg  telefona, zaobilazeći konekciju sa računarom.&lt;p&gt; Molimo Vas, najpre pogledajte vodič Korak-po-korak."</string>
11:    <string name="home_wireless_adb_title">Pokreni preko Bežičnog otklanjanja grešaka</string>
22:    <string name="dialog_adb_pairing_title">Upari sa uređajem</string>
23:    <string name="dialog_adb_pairing_discovery">Traženje uređaja za uparivanje</string>
24:    <string name="dialog_adb_pairing_paring_code">Kód za uparivanje</string>
29:    <string name="dialog_adb_pairing_message">"Molim Vas, započnite proces uparivanja prateći sledeće korake: \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\" - \"Uparivanje  uređaja pomoću kóda za uparivanje\".
32:    <string name="adb_pairing_requires_multi_window">Molim Vas, najpre izaberite režim podeljenog ekrana, odnosno režim više prozora.</string>
38:    <string name="adb_pairing_tutorial_title">Uparite Shizuku sa Vašim uređajem</string>
39:    <string name="adb_pairing_tutorial_content_notification">Notifikacija iz Shizuku aplikacije će Vam pomoći da dovršite uparivanje.</string>
40:    <string name="adb_pairing_tutorial_content_steps">Otvorite sekciju \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\". Dodirnite \"Uparivanje uređaja pomoću kóda za uparivanje\" i pojaviće Vam se 6-cifreni kód.</string>

manager/src/main/res/values-ars/strings.xml
5:    <string name="home_wireless_adb_description">على إصدارات الأندرويد ١١ او اعلى، فيك تشغل \"المعالجة اللاسلكية\" وتشغل معها شيزوكو مباشرا من جهازك، من دون ما تتصل بالكمبيوتر
7:    <string name="home_wireless_adb_title">بلش بـالمعالجة اللاسلكية</string>

manager/src/main/res/values-ms/strings.xml
5:    <string name="adb_pairing_requires_multi_window_reason">Sistem memerlukan dialog berpasangan sentiasa kelihatan, menggunakan mod skrin pisah ialah satu-satunya cara untuk membolehkan apl dan dialog sistem ini kelihatan serentak.</string>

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
69:    <string name="dialog_adb_pairing_message">Будь ласка, почніть парування, виконавши такі кроки: \"Параметри розробника\" - \"Налагодження через Wi-Fi\" - \"Підключати пристрій за допомогою коду підключення\".
72:    <string name="adb_pairing_requires_multi_window">Спершу увійдіть в режим розділеного екрана (багатьох вікон).</string>
73:    <string name="adb_pairing_requires_multi_window_reason">Системі потрібно, щоб діалогове вікно парування завжди було видимим. Використання режиму розділеного екрана — єдиний спосіб, щоб ця програма та системне діалогове вікно були видимими одночасно.</string>
78:    <string name="adb_pairing_tutorial_content_steps">Зайдіть в \"Параметри розробника\" - \"Налагодження через Wi-Fi\". Натисніть на \"Підключати пристрій за допомогою коду підключення\", ви побачите шестизначний код.</string>
81:    <string name="adb_pairing_tutorial_content_miui">Користувачам MIUI, иожливо, доведеться змінити стіль сповіщень на \"Android\" із \"Сповіщення\" - \"Панель сповіщень\" в системних налаштуваннях.</string>
83:    <string name="adb_pairing_tutorial_content_miui_2">В іншому випадку, ви, можливо, не зможете увести код парування з повідомлення.</string>
90:    <string name="notification_adb_pairing_succeed_title">Парування успішне</string>
94:    <string name="notification_adb_pairing_retry">Спробувати ще раз</string>
95:    <string name="notification_adb_pairing_failed_title">Парування невдале</string>
96:    <string name="action_stop">Зупинити Shizuku</string>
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

manager/src/main/res/values-zh-rTW/strings.xml
60:    <string name="dialog_adb_pairing_paring_code">配對碼</string>
61:    <string name="home_wireless_adb_title">透過無線偵錯啟動</string>
62:    <string name="home_wireless_adb_description">在 Android 11 或更高版本上，您可以直接從您的裝置啟用無線偵錯並啟動 Shizuku，無須與電腦連線。&lt;p&gt;請先檢視分步驟指南。</string>
63:    <string name="dialog_adb_pairing_title">與裝置配對</string>
66:    <string name="adb_pairing_requires_multi_window">請先進入「分割畫面」(多視窗) 模式。</string>
70:    <string name="action_stop">停止 Shizuku</string>
71:    <string name="adb_pairing">配對</string>
74:    <string name="dialog_adb_pairing_discovery">正在尋找配對服務</string>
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

manager/src/main/res/values-sl/strings.xml
3:    <string name="notification_adb_pairing_succeed_title">Seznanitev uspešna</string>
4:    <string name="notification_adb_pairing_working_title">Seznanitev v teku</string>
5:    <string name="notification_adb_pairing_stop_searching">Ustavi iskanje</string>
6:    <string name="notification_adb_pairing_service_found_title">Storitev za seznanjanje najdena</string>
7:    <string name="notification_adb_pairing_searching_for_service_title">Iskanje storitve za seznanjanje</string>
8:    <string name="notification_adb_pairing_input_paring_code">Vnesite seznantitveno kodo</string>
9:    <string name="notification_channel_adb_pairing">Seznanjanje brezžičnega razhroščevanja</string>
16:    <string name="action_stop">Ustavi Shizuku</string>
23:    <string name="dialog_adb_pairing_message">Prosimo, začnite z seznanitvijo po teh korakih: \"Nastavitve za razvijalce\" - \"Seznanjanje naprave z seznantitveno kodo\".
30:    <string name="dialog_adb_pairing_paring_code">Koda za seznanitev</string>
31:    <string name="dialog_adb_pairing_discovery">Iskanje storitve za seznanjanje</string>
32:    <string name="dialog_adb_pairing_title">Seznani z napravo</string>
33:    <string name="adb_pairing">Seznanjanje</string>
41:    <string name="home_wireless_adb_view_guide_button">Vodnik po korakih</string>
42:    <string name="home_wireless_adb_description_pre_11">Pred Androidom 11, je povezava z računalnikom potrebna, da omogočite Brezžično razhroščevanje.</string>
43:    <string name="home_wireless_adb_description">Na Androidu 11 ali več, lahko vklopite Brezžično razhroščevanje in začnete Shizuku direktno iz vaše naprave, brez povezovanja na računalnik.&lt;p&gt;Prosimo, najprej poglejte vodnik po korakih.</string>
44:    <string name="home_wireless_adb_title">Začni preko Brezžičnega razhroščevanja</string>

manager/src/main/res/values-b+es+419/strings.xml
4:    <string name="dialog_adb_pairing_paring_code">Código de emparejamiento</string>
5:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
6:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
14:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
15:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
19:    <string name="home_wireless_adb_title">Iniciar desde depuración inalámbrica</string>
35:    <string name="action_stop">Detener Shizuku</string>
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

manager/src/main/res/values-tr/strings.xml
7:    <string name="dialog_adb_pairing_paring_code">Eşleşme kodu</string>
8:    <string name="dialog_adb_pairing_discovery">Eşleştirme servisi aranıyor</string>
9:    <string name="dialog_adb_pairing_title">Cihazla eşleş</string>
10:    <string name="adb_pairing">Eşleştiriliyor</string>
17:    <string name="home_wireless_adb_title">Kablosuz hata ayıklama ile başlat</string>
42:    <string name="adb_pairing_requires_multi_window_reason">Sistem, eşleştirme iletişim kutusunun her zaman görünür olmasını zorunda kılıyor; bölünmüş ekran modunu kullanmak, bu uygulamanın ve sistem iletişim kutusunun aynı anda görünür olmasını sağlamanın tek yoludur.</string>
43:    <string name="adb_pairing_requires_multi_window">Lütfen önce bölünmüş ekran (çoklu pencere) moduna girin.</string>
44:    <string name="dialog_adb_pairing_message">Lütfen aşağıdaki adımları izleyerek eşleştirme işlemine başlayın: \"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" - \"Cihazı eşleme kodu kullanarak eşleştir\".
68:    <string name="action_stop">Shizuku’yu durdur</string>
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

manager/src/main/res/values-zh-rCN/strings.xml
57:    <string name="adb_pairing">配对</string>
58:    <string name="dialog_adb_pairing_title">与设备配对</string>
59:    <string name="dialog_adb_pairing_paring_code">配对码</string>
62:    <string name="home_wireless_adb_title"><![CDATA[通过无线调试启动]]></string>
63:    <string name="home_wireless_adb_description"><![CDATA[在 Android 11 或更高版本上，您可以直接从您的设备启用无线调试并启动 Shizuku，无需连接到计算机。<p>请先查看分步骤指南。]]></string>
64:    <string name="action_stop">停止 Shizuku</string>
68:    <string name="adb_pairing_requires_multi_window">请先进入分屏（多窗口）模式。</string>
71:    <string name="adb_pairing_requires_multi_window_reason">系统要求配对对话框始终可见，使用分屏模式是使此应用和系统对话框同时可见的唯一方法。</string>
77:    <string name="dialog_adb_pairing_discovery">正在搜索配对服务</string>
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

manager/src/main/res/values-es/strings.xml
9:    <string name="home_wireless_adb_description">En Android 11 o superior, se puede habilitar Depuración inalámbrica e iniciar Shizuku directamente desde el dispositivo sin la necesidad de una computadora.&lt;p&gt;Por favor revisa la Guía paso a paso.</string>
16:    <string name="home_wireless_adb_title">Iniciar vía Depuración inalámbrica</string>
17:    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
19:    <string name="adb_pairing">Emparejar</string>
20:    <string name="adb_paired">Emparejado</string>
24:    <string name="home_wireless_adb_button_stop">Detener</string>
39:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
40:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
41:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
44:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
45:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
51:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
52:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
53:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
54:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
55:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
56:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
57:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
58:    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
65:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
68:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
69:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
70:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
71:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
99:    <string name="notification_adb_pairing_retry">Reintentar</string>
100:    <string name="notification_adb_pairing_failed_title">Fallo de emparejamiento</string>
101:    <string name="notification_adb_pairing_succeed_text">Puede iniciar el servicio Shizuku ahora.</string>
102:    <string name="notification_adb_pairing_succeed_title">Emparejado completo</string>
103:    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
104:    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
105:    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
106:    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
107:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
108:    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
115:    <string name="action_stop">Detener Shizuku</string>

manager/src/main/res/values-de/strings.xml
4:    <string name="home_wireless_adb_title">Über Wireless-Debugging starten</string>
19:    <string name="action_stop">Shizuku anhalten</string>
30:    <string name="adb_pairing_requires_multi_window">Bitte zuerst in den Modus \"Geteilter Bildschirm\" (Mehrfenster) gehen.</string>
42:    <string name="adb_pairing">Kopplung</string>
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

manager/src/main/res/values-ca/strings.xml
6:    <string name="home_wireless_adb_description_pre_11">Abans d\'Android 11, cal connectar-se a un ordinador per habilitar la depuració sense fil.</string>
9:    <string name="dialog_adb_pairing_paring_code">Codi d\'aparellament</string>
10:    <string name="dialog_adb_pairing_discovery">S\'està buscant el servei d\'aparellament</string>
11:    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
12:    <string name="adb_pairing">Maridatge</string>
16:    <string name="home_wireless_adb_view_guide_button">Guia pas a pas</string>
17:    <string name="home_wireless_adb_title">Comenceu mitjançant la depuració sense fil</string>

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
37:    <string name="action_stop">Shizikunu dayandır</string>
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
96:    <string name="adb_pairing_requires_multi_window_reason">Sistem cütləşmə dialoqunun həmişə görünməsini tələb edir, bölünmüş ekran rejimindən istifadə bu proqram və sistem dialoqunun eyni vaxtda görünməsinə imkan verən yeganə yoldur.</string>
97:    <string name="adb_pairing_requires_multi_window">Əvvəlcə bölünmüş ekran (çoxu pəncərə) rejiminə daxil olun.</string>
98:    <string name="dialog_adb_pairing_message">Zəhmət olmasa, aşağıdakı addımlarla cütləşdirmə etməyə başlayın: \"Tərtibatçı Seçimləri\" - \"Simsiz debaq\" - \"Cütləşdirmə kodundan istifadə edərək cihazın cütləşdirilməsi\".
105:    <string name="dialog_adb_pairing_paring_code">Cütləşmə kodu</string>
106:    <string name="dialog_adb_pairing_discovery">Cütləşdirmə servisi axtarılır</string>
107:    <string name="dialog_adb_pairing_title">Cihaz ilə cütləşdir</string>
108:    <string name="adb_pairing">Cütləşmə</string>
115:    <string name="home_wireless_adb_view_guide_button">Addım-Addım Təlimat</string>
116:    <string name="home_wireless_adb_description_pre_11">Android 11 - dən aşağı android versiyalarında simsiz debaq üçün kompüterə bağlanmaq mütləqdir</string>
117:    <string name="home_wireless_adb_description">Android 11 və ya daha yuxarı versiyalarda siz Simsiz debaqı aktivləşdirə və kompüterə qoşulmadan Shizuku-nu birbaşa cihazınızdan başlada bilərsiniz.&lt;p&gt;Lütfən, əvvəlcə addım-addım təlimata baxın.</string>
118:    <string name="home_wireless_adb_title">Simsiz debaq ilə başladın</string>

manager/src/main/res/values-es-rCL/strings.xml
3:    <string name="home_wireless_adb_title">Iniciar desde depuración inalámbrica</string>
16:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
17:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>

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
53:    <string name="adb_pairing_requires_multi_window_reason">Kailangan ng sistemang laging makita ang diyalogo ng pagpapares, kaya split-screen mode lang ang paraan para makita ang app na ito at ang diyalogo ng sistema nang sabay.</string>
54:    <string name="adb_pairing_requires_multi_window">Pumunta muna sa split-screen (multi-window) mode.</string>
55:    <string name="dialog_adb_pairing_message">Mangyaring simulan ang pagpapares, pumunta sa: \"Mga opsyon ng developer\" - \"Wireless na pag-debug\" - \"Pinapares ang device gamit ang code ng pagpapares\".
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
104:    <string name="action_stop">Ihinto ang Shizuku</string>
125:    <string name="notification_adb_pairing_retry">Subukan ulit</string>

manager/src/main/res/values-ko/strings.xml
3:    <string name="dialog_adb_pairing_message">\"개발자 옵션\" - \"무선 디버깅\" - \"페어링 코드로 기기 페어링\" 순으로 페어링을 시작해주세요.
6:    <string name="adb_pairing_requires_multi_window_reason">시스템에서 페어링 대화 상자를 항상 표시하도록 해야합니다. 화면 분할을 사용하는 것이 앱과 시스템 대화 상자를 동시에 표시할 수 있는 유일한 방법입니다.</string>
14:    <string name="home_wireless_adb_title">무선 디버깅으로 시작</string>
16:    <string name="adb_pairing_requires_multi_window">먼저 화면 분할 (멀티 윈도우) 모드로 진입하세요.</string>
21:    <string name="adb_pairing">페어링</string>
22:    <string name="dialog_adb_pairing_title">기기와 페어링</string>
23:    <string name="dialog_adb_pairing_paring_code">페어링 코드</string>
26:    <string name="dialog_adb_pairing_discovery">페어링 서비스 검색 중</string>
48:    <string name="action_stop">Shizuku 중지</string>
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

manager/src/main/res/values-hy/strings.xml
18:    <string name="action_stop">Անջատել Shizuku-ն</string>
51:    <string name="adb_pairing_requires_multi_window_reason">Համակարգին անհրաժեշտ է որ զուգման պատուհանը միշտ երևա։ Էկրանի կիսման ռեժիմը միակ միջոցն է որ այս ծրագիրը և զուգման պատուհանը միաժամանակ երևան։</string>
52:    <string name="adb_pairing_requires_multi_window">Սկզբում միացրեք էկրանի կիսման ռեժիմը։</string>
53:    <string name="dialog_adb_pairing_message">Սկսեք զուգելը հետևյալ քայլերով. «Ծրագրավորողի կարգավորումներ» - «Անլար կարգաբերում» - «Զուգել սարքը զուգվելու կոդով»։
60:    <string name="dialog_adb_pairing_title">Զուգել սարքի հետ</string>
61:    <string name="dialog_adb_pairing_discovery">Որոնվում է զուգելու ծառայությունը</string>
62:    <string name="dialog_adb_pairing_paring_code">Զուգելու կոդ</string>
63:    <string name="adb_pairing">Զուգավորում</string>
70:    <string name="home_wireless_adb_title">Միացնել Անլար կարգաբերման օգնությամբ</string>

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
34:    <string name="action_stop">หยุดทำงาน Shizuku</string>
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
93:    <string name="adb_pairing_requires_multi_window_reason">ระบบจำเป็นจะต้องให้มีหน้าต่างรหัสการจับคู่แสดงอยู่ตลอดเวลา ใช้โหมดแนกหน้าจอเป็นหนทางเดียวที่จะปล่อยแอปและหน้าต่างของระบบแสดงพร้อมกันในเวลาเดียวกัน</string>
94:    <string name="adb_pairing_requires_multi_window">โปรดเข้าสู่โหมดแยกหน้าจอ (หลายหน้าต่าง) ก่อน</string>
96:    <string name="dialog_adb_pairing_paring_code">รหัสการจับคู่</string>
97:    <string name="dialog_adb_pairing_message">โปรดเริ่มจับคู่ตามขั้นตอนนี้: \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" - \"จับคู่อุปกรณ์ด้วยรหัสการจับคู่\"
100:    <string name="home_wireless_adb_description_pre_11">หาก Android เป็นรุ่นที่เก่ากว่า 11 นั้นจำเป็นต้องเชื่อมต่อกับคอมพิวเตอร์เพื่อเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
104:    <string name="dialog_adb_pairing_discovery">กำลังค้นหาบริการจับคู่</string>
105:    <string name="dialog_adb_pairing_title">จับคู่กับอุปกรณ์</string>
106:    <string name="adb_pairing">จับคู่</string>
112:    <string name="home_wireless_adb_description">ตั้งแต่ Android 11 ขึ้นไป สามารถเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi เพื่อเริ่ม Shizuku ได้โดยตรงผ่านอุปกรณ์ โดยไม่ต้องเชื่อมต่อกับคอมพิวเตอร์ &lt;p&gt;โปรดอ่านคำแนะนำทีละขั้นตอนก่อน</string>
113:    <string name="home_wireless_adb_title">เริ่มผ่านการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
115:    <string name="home_wireless_adb_view_guide_button">คำแนะนำทีละขั้นตอน</string>

manager/src/main/res/values-id/strings.xml
8:    <string name="dialog_adb_pairing_message">Harap mulai penyambungan melalui langkah berikut: \"Pilihan Pengembang\" – \"Debug Nirkabel\" – \"Sambungkan perangkat dengan kode penghubung\".
11:    <string name="adb_pairing_requires_multi_window_reason">Sistem mengharuskan dialog penyambungan untuk selalu terlihat, hal ini hanya bisa diakali dengan mode layar pisah (split-screen) untuk membuat Shizuku dan dialog sistem muncul secara bersamaan.</string>
20:    <string name="action_stop">Hentikan Shizuku</string>
33:    <string name="home_wireless_adb_title">Mulai melalui Debug Nirkabel</string>
39:    <string name="adb_pairing">Sambungkan</string>
40:    <string name="dialog_adb_pairing_title">Sambungkan dengan perangkat</string>
41:    <string name="dialog_adb_pairing_discovery">Mencari layanan penyambung</string>
42:    <string name="dialog_adb_pairing_paring_code">Kode penghubung</string>
45:    <string name="adb_pairing_requires_multi_window">Harap pindah ke mode layar pisah (split-screen) terlebih dahulu.</string>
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

manager/src/main/res/values-vi/strings.xml
11:    <string name="home_wireless_adb_title">Bắt đầu thông qua Gỡ lỗi không dây</string>
18:    <string name="dialog_adb_pairing_title">Ghép nối với thiết bị</string>
19:    <string name="dialog_adb_pairing_discovery">Đang tìm kiếm dịch vụ ghép nối</string>
20:    <string name="dialog_adb_pairing_paring_code">Mã ghép nối</string>
21:    <string name="adb_pairing">Ghép nối</string>
22:    <string name="adb_pairing_requires_multi_window">Vui lòng vào chế độ chia đôi màn hình (đa cửa sổ) trước.</string>
23:    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
69:    <string name="action_stop">Dừng Shizuku</string>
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

manager/src/main/res/layout/adb_pair_dialog.xml
26:            android:text="@string/dialog_adb_pairing_message" />
39:                android:text="@string/adb_pairing_requires_multi_window"
47:                android:text="@string/adb_pairing_requires_multi_window_reason" />
56:            android:hint="@string/dialog_adb_pairing_paring_code"

manager/src/main/res/layout/home_start_wireless_adb.xml
29:            android:text="@string/home_wireless_adb_title" />
45:        android:text="@string/home_wireless_adb_view_guide_button"
51:        android:text="@string/adb_pairing"

manager/src/main/res/values-el/strings.xml
5:    <string name="dialog_adb_pairing_paring_code">Κωδικός σύζευξης</string>
6:    <string name="dialog_adb_pairing_discovery">Αναζήτηση για υπηρεσία σύζευξης</string>
7:    <string name="dialog_adb_pairing_title">Σύζευξη με συσκευή</string>
8:    <string name="adb_pairing">Σύζευξη</string>
11:    <string name="home_wireless_adb_view_guide_button">Αναλυτικός οδηγός</string>
12:    <string name="home_wireless_adb_description_pre_11">Πριν από το Android 11, είναι απαραίτητη η σύνδεση με έναν υπολογιστή για την ενεργοποίηση του ασύρματου εντοπισμού σφαλμάτων.</string>
21:    <string name="home_wireless_adb_title">Έναρξη μέσω Ασύρματου εντοπισμού σφαλμάτων</string>

manager/src/main/res/values-ro/strings.xml
12:    <string name="home_wireless_adb_title">Pornește prin depanare fără fir</string>
13:    <string name="home_wireless_adb_description_pre_11">Înainte de Android 11, este necesară conectarea la un computer pentru a activa depanarea fără fir.</string>
14:    <string name="home_wireless_adb_view_guide_button">Ghidul pas cu pas</string>
18:    <string name="dialog_adb_pairing_title">Asociază cu dispozitivul</string>
19:    <string name="dialog_adb_pairing_discovery">Se caută serviciul de asociere</string>
21:    <string name="dialog_adb_pairing_paring_code">Cod de asociere</string>
22:    <string name="adb_pairing">Asociere</string>
29:    <string name="adb_pairing_tutorial_title">Asociază Shizuku cu acest dispozitiv</string>
30:    <string name="adb_pairing_tutorial_content_notification">O notificare de la Shizuku te va ajuta să finalizezi asocierea.</string>
31:    <string name="adb_pairing_tutorial_content_miui">Este posibil ca utilizatorii MIUI să fie nevoiți să schimbe stilul de notificare la „Android” în „Notificări” - „Panou de notificare” în setările sistemului.</string>
32:    <string name="adb_pairing_tutorial_content_miui_2">În caz contrar, este posibil să nu poți introduce codul de asociere din notificare.</string>
33:    <string name="adb_pairing_tutorial_content_finish">Înapoi la Shizuku și pornește Shizuku.</string>
34:    <string name="adb_pairing_tutorial_content_network">Shizuku trebuie să acceseze rețeaua locală. Este controlat de permisiunea de rețea.</string>
68:    <string name="action_stop">Oprire Shizuku</string>
75:    <string name="notification_adb_pairing_input_paring_code">Introdu codul de asociere</string>
76:    <string name="notification_adb_pairing_searching_for_service_title">Se caută serviciul de asociere</string>
77:    <string name="notification_adb_pairing_service_found_title">S-a găsit serviciul de asociere</string>
78:    <string name="notification_adb_pairing_working_title">Asociere în curs</string>
79:    <string name="notification_adb_pairing_succeed_title">Asociere reușită</string>
80:    <string name="notification_adb_pairing_failed_title">Asocierea eșuată</string>
81:    <string name="notification_adb_pairing_retry">Încearcă din nou</string>
100:    <string name="home_wireless_adb_description">Pe Android 11 sau o versiune ulterioară, poți activa depanarea wireless și poți porni Shizuku direct de pe dispozitiv, fără a te conecta la un computer.&lt;p&gt;Mai întâi consultă ghidul pas cu pas.</string>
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

manager/src/main/res/values/strings.xml
23:    <string name="home_wireless_adb_title"><![CDATA[Start via Wireless debugging]]></string>
24:    <string name="home_wireless_adb_description"><![CDATA[On Android 11 or above, you can enable Wireless debugging and start Shizuku directly from your device, without connecting to a computer.<p>Please view the step-by-step guide first.]]></string>
25:    <string name="home_wireless_adb_description_pre_11"><![CDATA[Before Android 11, connecting to a computer is required to enable Wireless debugging.]]></string>
26:    <string name="home_wireless_adb_view_guide_button">Step-by-step guide</string>
34:    <string name="adb_pairing">Pairing</string>
35:    <string name="adb_paired">Paired</string>
36:    <string name="dialog_adb_pairing_title">Pair with device</string>
37:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
38:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
42:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
43:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
44:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
49:    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
50:    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
51:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
52:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
53:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
54:    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
55:    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
56:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
57:    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
58:    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
59:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
66:    <string name="home_wireless_adb_button_stop">Stop</string>
125:    <string name="action_stop">Stop Shizuku</string>
134:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
135:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
136:    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
137:    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
138:    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
139:    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
140:    <string name="notification_adb_pairing_succeed_title">Pairing successful</string>
141:    <string name="notification_adb_pairing_succeed_text">You can start Shizuku service now.</string>
142:    <string name="notification_adb_pairing_failed_title">Pairing failed</string>
143:    <string name="notification_adb_pairing_retry">Retry</string>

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
41:    <string name="action_stop">Arrêter Shizuku</string>
83:    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
84:    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
85:    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
87:    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
88:    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
89:    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
94:    <string name="adb_pairing_requires_multi_window_reason">Le système nécessite que la fenêtre d\'association soit toujours visible, l\'utilisation du mode écran partagé est la seule manière de laisser cette appli et la fenêtre système visibles au même moment.</string>
95:    <string name="adb_pairing_requires_multi_window">Merci d\'activer le mode écran partagé (mode multi-fenêtres) d\'abord.</string>
96:    <string name="dialog_adb_pairing_message">Merci de démarrer l\'association en suivant les étapes suivantes : \"Options pour les développeurs\" - \"Débogage sans fil\" - \"Associer avec un code d\'association\".\n\nAprès que le processus d\'association ai démarré, vous serez capable d\'entrer le code d\'association.</string>
99:    <string name="dialog_adb_pairing_paring_code">Code d\'association</string>
104:    <string name="home_wireless_adb_view_guide_button">Guide étape par étape</string>
105:    <string name="home_wireless_adb_description_pre_11">Avant Android 11, la connection à un ordinateur est requise pour activer le débogage sans fil.</string>
106:    <string name="home_wireless_adb_description">Sur Android 11 ou supérieur, vous pouvez activer le débogage sans fil et démarrer Shizuku directement depuis votre appareil, sans le connecter à un ordinateur.&lt;p&gt;Merci de lire le guide étape par étape d\'abord.</string>
107:    <string name="home_wireless_adb_title">Démarrer par débogage sans fil</string>
118:    <string name="adb_pairing_tutorial_content_miui_2">Sinon, vous ne pourrez peut-être pas saisir le code d\'association depuis la notification.</string>
119:    <string name="adb_pairing_tutorial_content_network">Shizuku requiert l\'accès au réseau local. C\'est contrôlé par l\'autorisation réseau.</string>
120:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Certains systèmes (tels que MIUI) interdisent aux applis d\'accéder au réseau quand elles ne sont pas visibles, même si l\'appli utilise un service de premier plan comme standard. Merci de désactiver l\'optimisation de la batterie pour Shizuku sur de tels systèmes.</string>
122:    <string name="adb_pairing_tutorial_content_left_is_clickable">Veuillez noter que la partie gauche de l\'option \"Débogage sans fil\" est clickable, la tapper va ouvrir une nouvelle page. Seulement activer le commutateur à droite est incorrect.</string>

manager/src/main/res/values-cs/strings.xml
23:    <string name="action_stop">Zastavit Shizuku</string>
62:    <string name="adb_pairing_requires_multi_window_reason">Systém vyžaduje, aby bylo dialogové okno párování vždy viditelné, použití režimu rozdělené obrazovky je jediný způsob, jak nechat tuto aplikaci a systémový dialog viditelný současně.</string>
63:    <string name="adb_pairing_requires_multi_window">Nejprve prosím přejděte do režimu rozdělené obrazovky (více oken).</string>
64:    <string name="dialog_adb_pairing_message">Začněte párovat podle následujících kroků: „Možnosti pro vývojáře“ - „Bezdrátové ladění“ - „Párování zařízení pomocí párovacího kódu“.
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
33:    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
34:    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
35:    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
37:    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
38:    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
39:    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
46:    <string name="dialog_adb_pairing_message">Inizia l\'accoppiamento con i seguenti passaggi: \"Opzioni sviluppatore\" - \"Debug wireless\" - \"Accoppiamento del dispositivo tramite codice di associazione\".
50:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Alcuni sistemi (come MIUI) non consentono alle app di accedere alla rete quando queste non sono visibili, anche se l\'app utilizza il servizio in primo piano come standard. Disattiva le funzioni di ottimizzazione della batteria per Shizuku su tali sistemi.</string>
51:    <string name="adb_pairing_tutorial_content_miui_2">In caso contrario, potresti non essere in grado di inserire il codice di accoppiamento dalla notifica.</string>
57:    <string name="adb_pairing_tutorial_content_network">Shizuku ha bisogno di accedere alla rete locale. È controllato dal permesso di rete.</string>
78:    <string name="action_stop">Interrompi Shizuku</string>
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

===== 5. IDENTIDAD DEL APK INSTALADO =====
/data/app/~~YWHnfYASOze...709420 bytes in 0.044s)
APK generado:  ceba51ef06c9485d5ac06b98b10c5db01f43c68ae3774c6320d3792aa2633893  /home/Fernando/Android/Shizuku_Molules/manager/build/outputs/apk/debug/shizuku-v13.6.0.r1096.8c183702-debug.apk
APK instalado: ceba51ef06c9485d5ac06b98b10c5db01f43c68ae3774c6320d3792aa2633893  /tmp/shizuku-installed.apk

===== 6. ESTADO GIT =====
 M .gitignore
 M api/api/src/main/java/rikka/shizuku/Shizuku.java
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
 M manager/src/main/res/menu/main.xml
 M manager/src/main/res/values-es/strings.xml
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
?? manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
?? manager/src/main/res/drawable/ic_server_stop_24dp.xml
    ~/An/Shizuku_Molules    ext-experimental !21 ?11   
