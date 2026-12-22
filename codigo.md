    ~/An/Shizuku_Molules    ext-experimental❯ >....                                           
omeActivity.kt \
  manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt \
  manager/src/main/res/menu/main.xml \
  manager/src/main/res/values/strings.xml \
  manager/src/main/res/values-es/strings.xml

printf '\n===== 7. RESULTADOS DE PRUEBAS =====\n'
find ext/features/autostart/build/test-results/testDebugUnitTest \
  -name 'TEST-*.xml' -type f -print 2>/dev/null |
  sort |
  while read -r f; do
    printf '\n--- %s ---\n' "$f"
    rg -o '<testsuite[^>]*' "$f" | head -1
  done

printf '\n===== 8. VALIDACIÓN DE ESPACIOS =====\n' 
git diff --check

===== 1. ESTADO GIT =====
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
?? manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
?? manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt
?? manager/src/main/java/moe/shizuku/manager/home/StopShizukuViewHolder.kt
?? manager/src/main/res/drawable/ic_server_stop_24dp.xml
?? manager/src/main/res/layout/home_stop.xml

===== 2. ACCIÓN ORIGINAL action_stop =====
82-
83-    override fun onDestroy() {
84-        super.onDestroy()
85-        Shizuku.removeBinderReceivedListener(binderReceivedListener)
86-        Shizuku.removeBinderDeadListener(binderDeadListener)
87-    }
88-
89-    override fun onCreateOptionsMenu(menu: Menu): Boolean {
90-        menuInflater.inflate(R.menu.main, menu)
91-        return true
92-    }
93-
94:    override fun onOptionsItemSelected(item: MenuItem): Boolean {
95-        return when (item.itemId) {
96-            R.id.action_about -> {
97-                val binding = AboutDialogBinding.inflate(LayoutInflater.from(this), null, false)
98-                binding.sourceCode.movementMethod = LinkMovementMethod.getInstance()
99-                binding.sourceCode.text = getString(
100-                    R.string.about_view_source_code,
101-                    "<b><a href=\"https://github.com/RikkaApps/Shizuku\">GitHub</a></b>"
102-                ).toHtml()
103-                binding.icon.setImageBitmap(
104-                    AppIconCache.getOrLoadBitmap(
105-                        this,
106-                        applicationInfo,
107-                        Process.myUid() / 100000,
108-                        resources.getDimensionPixelOffset(R.dimen.default_app_icon_size)
109-                    )
110-                )
111-                binding.versionName.text = packageManager.getPackageInfo(packageName, 0).versionName
112-                MaterialAlertDialogBuilder(this)
113-                    .setView(binding.root)
114-                    .show()
115-                true
116-            }
117:            R.id.action_stop -> {
118-                if (!Shizuku.pingBinder()) {
119-                    return true
120-                }
121-                MaterialAlertDialogBuilder(this)
122-                    .setMessage(R.string.dialog_stop_message)
123-                    .setPositiveButton(android.R.string.ok) { _: DialogInterface?, _: Int ->
124-                        try {
125:                            Shizuku.exit()
126-                        } catch (e: Throwable) {
127-                        }
128-                    }
129-                    .setNegativeButton(android.R.string.cancel, null)
130-                    .show()
131-                true
132-            }
133-            R.id.action_settings -> {
134-                startActivity(Intent(this, SettingsActivity::class.java))
135-                true
136-            }
137:            else -> super.onOptionsItemSelected(item)
138-        }
139-    }
140-
141-}

===== 3. BOTONES PRINCIPALES Y ESTADO DE HOME =====
manager/src/main/res/values-es/strings.xml
14-    <string name="home_adb_dialog_view_command_copy_button">Copiar</string>
15-    <string name="home_adb_dialog_view_command_button_send">Enviar</string>
16-    <string name="home_wireless_adb_title">Iniciar vía Depuración inalámbrica</string>
17-    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
19:    <string name="adb_pairing">Emparejar</string>
20-    <string name="home_root_title">Iniciar (dispositivo rooteado)</string>
21-    <string name="home_root_description_sui">Si esta usando Magisk, puedes probar %1$s. Para usuarios de root, esto eventualmente reemplazará Shizuku. Nota, aplicaciones existentes necesitan cambiar un poco para usar %2$s.</string>
22-    <string name="home_root_button_start">Iniciar</string>
23-    <string name="home_root_button_restart">Reiniciar</string>
24-    <string name="home_app_management_title">Gestión de aplicaciones</string>
--
32-\n
33-\nTal vez necesite reiniciar Shizuku para que la operación surta efecto.</string>
34-    <string name="home_terminal_title">Usar Shizuku en la consola de comandos</string>
35-    <string name="home_terminal_description">Ejecute comandos atravez de Shizuku en las aplicaciones de terminal que mas le gusten</string>
36-    <string name="home_adb_is_limited_title">Necesitas dar un paso más</string>
37:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
38:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
39:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
40-    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
41-    <string name="cannot_connect_port">No se pudo conectar al servicio de depuración inalámbrica.</string>
42:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
43:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
44-    <string name="adb_error_key_store">No fue posible generar la clave de la depuración inalámbrica.
45-\nEsto podría ser a causa de que el mecanismo de almacenamiento de claves (KeyStore) de este dispositivo este roto.</string>
46:    <string name="adb_pair_required">Por favor, ve al paso de emparejamiento primero.</string>
47-    <string name="development_settings">Opciones para desarrolladores</string>
48-    <string name="notification_settings">Opciones de notificación</string>
49:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
50:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
51:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
52:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
53:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
54:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
55:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
56-    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
57-    <string name="dialog_adb_discovery_message">Por favor activa \"Depuración inalámbrica\" en \"Opciones de Desarrollador\". \" Depuración inalámbrica\" se desactiva automáticamente cuando la red cambia.
58-\n
59-\nNota, no deshabilite las \"Opciones de Desarrollador\" o \"Depuración USB\", de lo contrario, Shizuku se detendrá.</string>
60-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, intente deshabilitar y volver a habilitar \"Depuración inalámbrica\" si es que no deja de seguir en búsqueda.</string>
61-    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
62-\nNota, versiones anteriores a Android 11, para habilitar depuración inalámbrica, la conexión a una computadora es requerida.</string>
63:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
64-\n
65-\nDespués de que el proceso de vinculación empiece, usted podrá introducir el código de sincronización\".</string>
66:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
67:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
68:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
69:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
70-    <string name="home_root_description">Además, Shizuku puede iniciarse automáticamente al arrancar el sistema. Si no es así, por favor compruebe si su sistema o si herramientas de terceros no han restringido Shizuku. &lt;br&gt;Puede consultar en %s.</string>
71-    <string name="home_learn_more_title">Aprenda sobre Shizuku</string>
72-    <string name="app_management_dialog_adb_is_limited_title">El permiso de ADB es limitado</string>
73-    <string name="settings_translation">Participar en la traducción</string>
74-    <string name="settings_translation_contributors">Colaboradores de la traducción</string>
--
92-    <string name="grant_dialog_button_deny">Denegar</string>
93-    <string name="grant_dialog_button_allow_always">Permitir siempre</string>
94-    <string name="permission_warning_template">Permitir <b>%1$s</b> en %2$s\?</string>
95-    <string name="permission_description">Permitir que la aplicación use Shizuku.</string>
96-    <string name="permission_label">acceso Shizuku</string>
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
107-    <string name="notification_working">En proceso…</string>
108-    <string name="notification_service_start_no_root">Fallo al pedir permisos root.</string>
109-    <string name="notification_service_start_failed">El inicio del servicio Shizuku a fallado.</string>
110-    <string name="notification_service_starting">El servicio Shizuku está iniciandose…</string>
111-    <string name="notification_channel_service_status">Estado de inicio del servicio</string>

manager/src/main/res/layout/terminal_tutorial_activity.xml
22-        android:paddingEnd="?android:listPreferredItemPaddingEnd"
23-        android:paddingBottom="16dp"
24-        app:fitsSystemWindowsInsets="bottom|top">
25-
26-        <com.google.android.material.card.MaterialCardView
27:            android:id="@android:id/button2"
28-            style="@style/FilledCard">
29-
30-            <ImageView
31-                android:layout_width="wrap_content"
32-                android:layout_height="wrap_content"
--
91-                    android:layout_marginTop="8sp"
92-                    android:text="@string/terminal_tutorial_1_description"
93-                    android:textColor="?android:textColorSecondary" />
94-
95-                <Button
96:                    android:id="@android:id/button1"
97-                    android:layout_width="wrap_content"
98-                    android:layout_height="wrap_content"
99-                    android:layout_marginTop="8dp"
100-                    android:text="@string/terminal_export_files"
101-                    android:textAllCaps="false" />

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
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
--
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
--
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
--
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
--
133-                when (it) {
134-                    is ConnectException -> {
135-                        binding.port.error = context.getString(R.string.cannot_connect_port)
136-                    }
137-                    is AdbInvalidPairingCodeException -> {
138:                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
139-                    }
140-                    is AdbKeyException -> {
141-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
142-                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
143-                    }

manager/src/main/res/layout/home_extra_step_required.xml
50-        android:layout_marginBottom="24dp"
51-        android:text="@string/home_adb_is_limited_description"
52-        android:textColor="?colorOnErrorContainer" />
53-
54-    <com.google.android.material.button.MaterialButton
55:        android:id="@android:id/button1"
56-        style="@style/CardButton"
57-        android:text="@string/home_adb_button_view_help"
58-        android:textColor="?colorOnError"
59-        app:backgroundTint="?colorError"
60-        app:icon="@drawable/ic_outline_open_in_new_24"

manager/src/main/java/moe/shizuku/manager/home/ManageAppsViewHolder.kt
34-    private inline val title get() = binding.text1
35-    private inline val summary get() = binding.text2
36-
37-    override fun onBind() {
38-        val context = itemView.context
39:        if (!data.first.isRunning) {
40-            itemView.isEnabled = false
41-            title.setText(R.string.home_app_management_title)
42-            summary.text = context.getString(
43-                R.string.home_status_service_not_running,
44-                context.getString(R.string.app_name)

manager/src/main/res/values/strings.xml
29-    <string name="dialog_adb_discovery">Searching for wireless debugging service</string>
30-    <string name="dialog_adb_discovery_message">Please enable \"Wireless debugging\" in \"Developer options\". \"Wireless debugging\" is automatically disabled when network changes.\n\nNote, do not disable \"Developer options\" or \"USB debugging\", or Shizuku will be stopped.</string>
31-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Please try to disable and enable \"Wireless debugging\" if it keeps searching.</string>
32-    <string name="dialog_adb_port">Port</string>
33-    <string name="dialog_adb_invalid_port">Port is an integer ranging from 1 to 65535.</string>
34:    <string name="adb_pairing">Pairing</string>
35:    <string name="dialog_adb_pairing_title">Pair with device</string>
36:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
37:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
38-    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
39-    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
40-    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
41:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
42:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
43:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
44-    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
45:    <string name="adb_pair_required">Please go through the pairing step first.</string>
46-    <string name="development_settings">Developer options</string>
47-    <string name="notification_settings">Notification options</string>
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
59-
60-    <!-- Home - Root -->
61-    <string name="home_root_title"><![CDATA[Start (for rooted devices)]]></string>
62-    <string name="home_root_description"><![CDATA[In addition, Shizuku can be started automatically on boot. If not, please check if your system or third-party tools have restricted Shizuku.<br>You can refer to %s.]]></string>
63-    <string name="home_root_description_sui"><![CDATA[If you are using Magisk, you can try %1$s. For root users, it will eventually replace Shizuku. Note, existing applications needs to change a little to use %2$s.]]></string>
--
127-    <string name="notification_channel_service_status">Service start status</string>
128-    <string name="notification_service_starting">Shizuku service is starting…</string>
129-    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
130-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
131-    <string name="notification_working">Working…</string>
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
142-
143-    <!-- Permission related, appears in system permission UI -->
144-    <string name="permission_group_label" translatable="false">Shizuku</string>
145-    <string name="permission_group_description" translatable="false">@string/permission_label</string>
146-    <string name="permission_label">access Shizuku</string>

manager/src/main/res/layout/home_start_root.xml
39-        android:layout_marginTop="24dp"
40-        android:layout_marginBottom="24dp"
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
55-        android:visibility="gone"
56-        app:icon="@drawable/ic_server_restart"

manager/src/main/res/layout/home_start_wireless_adb.xml
44-        style="@style/CardButton"
45-        android:text="@string/home_wireless_adb_view_guide_button"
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
59-
60-</LinearLayout>

manager/src/main/res/layout/adb_pair_dialog.xml
21-        <TextView
22-            android:id="@android:id/text1"
23-            android:layout_width="wrap_content"
24-            android:layout_height="wrap_content"
25-            android:lineSpacingExtra="2sp"
26:            android:text="@string/dialog_adb_pairing_message" />
27-
28-        <LinearLayout
29-            android:id="@android:id/text2"
30-            android:layout_width="match_parent"
31-            android:layout_height="wrap_content"
--
34-            <TextView
35-                android:layout_width="wrap_content"
36-                android:layout_height="wrap_content"
37-                android:drawableTint="?colorSafe"
38-                android:drawableTintMode="src_in"
39:                android:text="@string/adb_pairing_requires_multi_window"
40-                android:textColor="?colorSafe" />
41-
42-            <TextView
43-                android:layout_width="wrap_content"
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
60-            <com.google.android.material.textfield.TextInputEditText
61-                android:layout_width="match_parent"

manager/src/main/res/layout/confirmation_dialog.xml
28-        android:textColor="?android:textColorPrimary"
29-        android:textSize="20sp"
30-        tools:text="@string/permission_warning_template" />
31-
32-    <TextView
33:        android:id="@android:id/button1"
34-        style="@style/GrantPermissionsButtons.Top"
35-        android:text="@string/grant_dialog_button_allow_always" />
36-
37-    <TextView
38-        android:id="@android:id/button3"

manager/src/main/java/moe/shizuku/manager/home/StartAdbViewHolder.kt
27-            StartAdbViewHolder(inner, outer.root)
28-        }
29-    }
30-
31-    init {
32:        binding.button1.setOnClickListener { v: View ->
33-            val context = v.context
34-            MaterialAlertDialogBuilder(context)
35-                .setTitle(R.string.home_adb_button_view_command)
36-                .setMessage(
37-                    HtmlCompat.fromHtml(

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
36-            StartWirelessAdbViewHolder(inner, outer.root)
37-        }
38-    }
39-
40-    init {
41:        binding.button1.setOnClickListener { v: View ->
42-            onAdbClicked(v.context)
43-        }
44-
45-        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
46-            binding.button3.setOnClickListener { v: View ->
47-                CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_ANDROID11.get())
48-            }
49:            binding.button2.setOnClickListener { v: View ->
50-                onPairClicked(v.context)
51-            }
52-            binding.text1.movementMethod = LinkMovementMethod.getInstance()
53-            binding.text1.text = context.getString(R.string.home_wireless_adb_description)
54-                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
55-        } else {
56-            binding.text1.text = context.getString(R.string.home_wireless_adb_description_pre_11)
57-                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
58:            binding.button2.isVisible = false
59-            binding.button3.isVisible = false
60-        }
61-    }
62-
63-    override fun onBind(payloads: MutableList<Any>) {
--
86-
87-    @RequiresApi(Build.VERSION_CODES.R)
88-    private fun onPairClicked(context: Context) {
89-        if ((context.display?.displayId ?: -1) > 0) {
90-            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
91:            // pairing dialog can be displayed simultaneously with Shizuku.
92-            // Input from notification is harder to use under this situation.
93-            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
94-        } else {
95-            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
96-        }

manager/src/main/java/moe/shizuku/manager/home/AdbPermissionLimitedViewHolder.kt
19-            AdbPermissionLimitedViewHolder(inner, outer.root)
20-        }
21-    }
22-
23-    init {
24:        binding.button1.setOnClickListener { v: View -> CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_PERMISSION.get()) }
25-    }
26-}

manager/src/main/res/layout/home_stop.xml
40-        android:layout_marginBottom="24dp"
41-        android:text="@string/home_stop_description"
42-        tools:text="@string/home_stop_description" />
43-
44-    <com.google.android.material.button.MaterialButton
45:        android:id="@android:id/button1"
46-        style="@style/CardButton"
47-        android:text="@string/home_stop_button"
48-        app:icon="@drawable/ic_server_stop_24dp" />
49-
50-</LinearLayout>

manager/src/main/java/moe/shizuku/manager/home/HomeViewModel.kt
17-import rikka.lifecycle.Resource
18-import rikka.shizuku.Shizuku
19-
20-class HomeViewModel : ViewModel() {
21-
22:    private val _serviceStatus = MutableLiveData<Resource<ServiceStatus>>()
23:    val serviceStatus = _serviceStatus as LiveData<Resource<ServiceStatus>>
24-
25-    /*
26-     * A Binder callback and a successful start can request refreshes close
27-     * together. Only the newest request may publish its result.
28-     */
--
118-                    ServiceStatus()
119-                }
120-            }
121-
122-            if (generation == reloadGeneration.get()) {
123:                _serviceStatus.postValue(Resource.success(status))
124-            }
125-        }
126-    }
127-}

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
60-        super.onCreate(savedInstanceState)
61-
62-        val binding = HomeActivityBinding.inflate(layoutInflater)
63-        setContentView(binding.root)
64-
65:        homeModel.serviceStatus.observe(this) {
66-            // Refresh the original Shizuku card whenever the Binder status is published.
67-            adapter.updateData()
68-            invalidateOptionsMenu()
69-
70-            if (it.status == Status.SUCCESS) {
71-                val status = it.data ?: return@observe
72:                if (status.isRunning && status.uid >= 0) {
73-                    ShizukuSettings.setLastLaunchMode(
74-                        if (status.uid == 0) {
75-                            ShizukuSettings.LaunchMethod.ROOT
76-                        } else {
77-                            ShizukuSettings.LaunchMethod.ADB

manager/src/main/res/layout/adb_pairing_tutorial_activity.xml
48-
49-                <TextView
50-                    style="@style/TerminalTutorialText"
51-                    android:layout_width="match_parent"
52-                    android:layout_height="wrap_content"
53:                    android:text="@string/adb_pairing_tutorial_content_notification"
54-                    android:textAppearance="?textAppearanceBodyMedium"
55-                    android:textColor="?colorOnSecondaryContainer" />
56-
57-            </LinearLayout>
58-
--
85-
86-                <TextView
87-                    android:layout_width="wrap_content"
88-                    android:layout_height="wrap_content"
89-                    android:lineSpacingExtra="2sp"
90:                    android:text="@string/adb_pairing_tutorial_content_notification_blocked"
91-                    android:textAppearance="?textAppearanceBodyMedium"
92-                    android:textColor="?colorOnErrorContainer" />
93-
94-                <com.google.android.material.button.MaterialButton
95-                    android:id="@+id/notification_options"
--
145-                <TextView
146-                    style="@style/TerminalTutorialText"
147-                    android:layout_width="match_parent"
148-                    android:layout_height="wrap_content"
149-                    android:duplicateParentState="true"
150:                    android:text="@string/adb_pairing_tutorial_content_network"
151-                    android:textAppearance="?textAppearanceBodyMedium"
152-                    android:textColor="?colorOnSecondaryContainer" />
153-
154-                <TextView
155-                    style="@style/TerminalTutorialText"
156-                    android:layout_width="match_parent"
157-                    android:layout_height="wrap_content"
158-                    android:layout_marginTop="8dp"
159-                    android:duplicateParentState="true"
160-                    android:fontFamily="sans-serif-medium"
161:                    android:text="@string/adb_pairing_tutorial_content_network_limation_not_foreground"
162-                    android:textAppearance="?textAppearanceBodyMedium"
163-                    android:textColor="?colorOnSecondaryContainer" />
164-
165-            </LinearLayout>
166-
--
194-                <TextView
195-                    style="@style/TerminalTutorialText"
196-                    android:layout_width="match_parent"
197-                    android:layout_height="wrap_content"
198-                    android:duplicateParentState="true"
199:                    android:text="@string/adb_pairing_tutorial_content_miui"
200-                    android:textAppearance="?textAppearanceBodyMedium"
201-                    android:textColor="?colorOnErrorContainer" />
202-
203-                <TextView
204-                    style="@style/TerminalTutorialText"
205-                    android:layout_width="match_parent"
206-                    android:layout_height="wrap_content"
207-                    android:layout_marginTop="8dp"
208-                    android:duplicateParentState="true"
209-                    android:fontFamily="sans-serif-medium"
210:                    android:text="@string/adb_pairing_tutorial_content_miui_2"
211-                    android:textAppearance="?textAppearanceBodyMedium"
212-                    android:textColor="?colorOnErrorContainer" />
213-
214-            </LinearLayout>
215-
--
245-
246-                <TextView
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
261-                    android:id="@+id/developer_options"
262-                    android:layout_width="wrap_content"
--
297-
298-                <TextView
299-                    style="@style/TerminalTutorialText"
300-                    android:layout_width="match_parent"
301-                    android:layout_height="wrap_content"
302:                    android:text="@string/adb_pairing_tutorial_content_enter_pairing_code" />
303-
304-            </LinearLayout>
305-
306-        </LinearLayout>
307-
--
331-
332-                <TextView
333-                    style="@style/TerminalTutorialText"
334-                    android:layout_width="match_parent"
335-                    android:layout_height="wrap_content"
336:                    android:text="@string/adb_pairing_tutorial_content_finish" />
337-
338-            </LinearLayout>
339-
340-        </LinearLayout>
341-

manager/src/main/res/layout/home_start_adb.xml
37-        android:layout_marginEnd="16dp"
38-        android:layout_marginBottom="24dp"
39-        tools:text="@string/home_adb_description" />
40-
41-    <com.google.android.material.button.MaterialButton
42:        android:id="@android:id/button1"
43-        style="@style/CardButton"
44-        android:layout_width="wrap_content"
45-        android:layout_height="wrap_content"
46-        android:text="@string/home_adb_button_view_command"
47-        app:icon="@drawable/ic_code_24dp" />

manager/src/main/java/moe/shizuku/manager/home/ServerStatusViewHolder.kt
33-    private inline val iconView get() = binding.icon
34-
35-    override fun onBind() {
36-        val context = itemView.context
37-        val status = data
38:        val ok = status.isRunning
39-        val isRoot = status.uid == 0
40-        val apiVersion = status.apiVersion
41-        val patchVersion = status.patchVersion
42-        if (ok) {
43-            iconView.setImageDrawable(ContextCompat.getDrawable(context, R.drawable.ic_server_ok_24dp))

manager/src/main/java/moe/shizuku/manager/home/StartRootViewHolder.kt
26-            val inner = HomeStartRootBinding.inflate(inflater, outer.root, true)
27-            StartRootViewHolder(inner, outer.root)
28-        }
29-    }
30-
31:    private inline val start get() = binding.button1
32:    private inline val restart get() = binding.button2
33-
34-    private var alertDialog: AlertDialog? = null
35-
36-    init {
37-        val listener = View.OnClickListener { v: View -> onStartClicked(v) }

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
33-    override fun onCreateCreatorPool(): IndexCreatorPool {
34-        return IndexCreatorPool()
35-    }
36-
37-    fun updateData() {
38:        val result = homeModel.serviceStatus.value
39-        val status = if (result?.status == Status.SUCCESS) result.data else null
40-
41-        clear()
42-        if (status == null) {
43-            notifyDataSetChanged()
44-            return
45-        }
46-
47-        val grantedCount = appsModel.grantedCount.value?.data ?: 0
48-        val adbPermission = status.permission
49:        val running = status.isRunning
50-        val isPrimaryUser = UserHandleCompat.myUserId() == 0
51-
52-        addItem(ServerStatusViewHolder.CREATOR, status, ID_STATUS)
53-
54-        if (adbPermission) {

manager/src/main/java/moe/shizuku/manager/home/StopShizukuViewHolder.kt
18-            StopShizukuViewHolder(inner, outer.root)
19-        }
20-    }
21-
22-    init {
23:        binding.button1.setOnClickListener { view ->
24-            ShizukuStopAction.show(view.context)
25-        }
26-    }
27-}

manager/src/main/java/moe/shizuku/manager/home/TerminalViewHolder.kt
30-
31-    private inline val summary get() = binding.text2
32-
33-    override fun onBind() {
34-        val context = itemView.context
35:        if (!data.isRunning) {
36-            root.isEnabled = false
37-            summary.text =
38-                context.getString(R.string.home_status_service_not_running, context.getString(R.string.app_name))
39-        } else {
40-            root.isEnabled = true

===== 4. FLUJO REAL DE EMPAREJAMIENTO =====
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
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
--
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
--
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
137-                    is AdbInvalidPairingCodeException -> {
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
--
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
188-            AdbPairingClient(host, port, password, key).runCatching {
189-                start()
190-            }.onFailure {
191-                _result.postValue(it)

manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt
1-package moe.shizuku.manager.adb
2-
3-import android.annotation.SuppressLint
4:import android.content.SharedPreferences
5-import android.os.Build
6-import android.security.keystore.KeyGenParameterSpec
7-import android.security.keystore.KeyProperties
8-import android.util.Base64
9-import android.util.Log
10-import androidx.annotation.RequiresApi
11-import androidx.core.content.edit
--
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
--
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

manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt
9-    constructor(message: String) : super(message)
10-    constructor(cause: Throwable) : super(cause)
11-    constructor()
12-}
13-
14-class AdbInvalidPairingCodeException : AdbException()
15-
16:class AdbKeyException(cause: Throwable) : AdbException(cause)

manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt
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

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt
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
--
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
226-    private fun createHeader(type: PairingPacketHeader.Type, payloadSize: Int): PairingPacketHeader {
227-        return PairingPacketHeader(kCurrentKeyHeaderVersion, type.value, payloadSize)
228-    }
229-
230-    private fun readHeader(): PairingPacketHeader? {
--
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
250-        val ourHeader = createHeader(PairingPacketHeader.Type.SPAKE2_MSG, size)
251-        writeHeader(ourHeader, msg)
252-
253-        val theirHeader = readHeader() ?: return false
254-        if (theirHeader.type != PairingPacketHeader.Type.SPAKE2_MSG.value) return false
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
269-        val ourHeader = createHeader(PairingPacketHeader.Type.PEER_INFO, outbuf.size)
270-        writeHeader(ourHeader, outbuf)
271-
272-        val theirHeader = readHeader() ?: return false
273-        if (theirHeader.type != PairingPacketHeader.Type.PEER_INFO.value) return false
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
--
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

manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt
14-
15-@RequiresApi(Build.VERSION_CODES.R)
16-class AdbMdns(
17-    context: Context, private val serviceType: String,
18-    private val observer: Observer<Int>
19-) {
20-
21:    private var registered = false
22-    private var running = false
23-    private var serviceName: String? = null
24-    private val listener = DiscoveryListener(this)
25-    private val nsdManager: NsdManager = context.getSystemService(NsdManager::class.java)
26-
27-    fun start() {
28-        if (running) return
29-        running = true
30:        if (!registered) {
31-            nsdManager.discoverServices(serviceType, NsdManager.PROTOCOL_DNS_SD, listener)
32-        }
33-    }
34-
35-    fun stop() {
36-        if (!running) return
37-        running = false
38:        if (registered) {
39-            nsdManager.stopServiceDiscovery(listener)
40-        }
41-    }
42-
43-    private fun onDiscoveryStart() {
44:        registered = true
45-    }
46-
47-    private fun onDiscoveryStop() {
48:        registered = false
49-    }
50-
51-    private fun onServiceFound(info: NsdServiceInfo) {
52-        nsdManager.resolveService(info, ResolveListener(this))
53-    }
54-
55-    private fun onServiceLost(info: NsdServiceInfo) {
--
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

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
18-import java.net.ConnectException
19-
20-@TargetApi(Build.VERSION_CODES.R)
21-class AdbPairingService : Service() {
22-
23-    companion object {
24-
25:        const val notificationChannel = "adb_pairing"
26-
27-        private const val tag = "AdbPairingService"
28-
29-        private const val notificationId = 1
30-        private const val replyRequestId = 1
31-        private const val stopRequestId = 2
32-        private const val retryRequestId = 3
--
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
--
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
186-                is AdbInvalidPairingCodeException -> {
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
--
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
--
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
--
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
--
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

manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt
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

===== 5. IMPLEMENTACIÓN DE PARADA AÑADIDA =====

--- manager/src/main/java/moe/shizuku/manager/home/ShizukuStopAction.kt ---
package moe.shizuku.manager.home

import android.content.Context
import android.util.Log
import com.google.android.material.dialog.MaterialAlertDialogBuilder
import dev.dspaula.ext.app.ExtAppComposition
import moe.shizuku.manager.R
import rikka.shizuku.Shizuku

/**
 * Shared manual-stop flow for the home card and the options menu.
 */
object ShizukuStopAction {

    private const val TAG = "ShizukuStopAction"

    fun show(context: Context) {
        if (!Shizuku.pingBinder()) return

        MaterialAlertDialogBuilder(context)
            .setMessage(R.string.dialog_stop_message)
            .setPositiveButton(android.R.string.ok) { _, _ ->
                stop(context)
            }
            .setNegativeButton(android.R.string.cancel, null)
            .show()
    }

    private fun stop(context: Context) {
        val controller = ExtAppComposition.getInstance(context).getAutostartController()

        try {
            // Persist suppression before asking the running server to exit.
            controller.onManualStop(System.currentTimeMillis())
        } catch (e: Throwable) {
            Log.e(TAG, "Could not record the manual-stop request", e)
            return
        }

        try {
            Shizuku.exit()
        } catch (e: Throwable) {
            // Roll back only the manual-stop marker after a synchronous failure.
            try {
                controller.onManualStopRequestFailed()
            } catch (rollbackError: Throwable) {
                e.addSuppressed(rollbackError)
            }
            Log.e(TAG, "Shizuku exit request failed", e)
        }
    }
}

--- manager/src/main/java/moe/shizuku/manager/home/StopShizukuViewHolder.kt ---
package moe.shizuku.manager.home

import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import moe.shizuku.manager.databinding.HomeItemContainerBinding
import moe.shizuku.manager.databinding.HomeStopBinding
import rikka.recyclerview.BaseViewHolder
import rikka.recyclerview.BaseViewHolder.Creator

class StopShizukuViewHolder(binding: HomeStopBinding, root: View) :
    BaseViewHolder<Any?>(root) {

    companion object {
        val CREATOR = Creator<Any> { inflater: LayoutInflater, parent: ViewGroup? ->
            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
            val inner = HomeStopBinding.inflate(inflater, outer.root, true)
            StopShizukuViewHolder(inner, outer.root)
        }
    }

    init {
        binding.button1.setOnClickListener { view ->
            ShizukuStopAction.show(view.context)
        }
    }
}

--- manager/src/main/res/layout/home_stop.xml ---
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    style="?homeCardStyle"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center_vertical"
        android:orientation="horizontal">

        <ImageView
            android:id="@android:id/icon"
            style="@style/CardIcon"
            android:duplicateParentState="true"
            android:importantForAccessibility="no"
            android:src="@drawable/ic_server_stop_24dp" />

        <TextView
            android:id="@android:id/title"
            style="@style/CardTitle"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginStart="@dimen/home_icon_padding"
            android:layout_weight="1"
            android:text="@string/home_stop_title" />

    </LinearLayout>

    <TextView
        android:id="@android:id/text1"
        style="@style/CardContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:layout_marginBottom="24dp"
        android:text="@string/home_stop_description"
        tools:text="@string/home_stop_description" />

    <com.google.android.material.button.MaterialButton
        android:id="@android:id/button1"
        style="@style/CardButton"
        android:text="@string/home_stop_button"
        app:icon="@drawable/ic_server_stop_24dp" />

</LinearLayout>

===== 6. CAMBIOS DE HOME Y MENÚ =====

===== 7. RESULTADOS DE PRUEBAS =====

--- ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartControllerTest.xml ---
<testsuite name="dev.dspaula.ext.features.autostart.AutostartControllerTest" tests="18" skipped="0" failures="0" errors="0" timestamp="2026-12-22T22:20:18.879Z" hostname="ArchDesktop" time="0.007"

--- ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartExecutionGateTest.xml ---
<testsuite name="dev.dspaula.ext.features.autostart.AutostartExecutionGateTest" tests="4" skipped="0" failures="0" errors="0" timestamp="2026-12-22T22:20:18.888Z" hostname="ArchDesktop" time="0.0"

--- ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartWorkerIntegrationTest.xml ---
<testsuite name="dev.dspaula.ext.features.autostart.AutostartWorkerIntegrationTest" tests="2" skipped="0" failures="0" errors="0" timestamp="2026-12-22T22:20:19.257Z" hostname="ArchDesktop" time="1.842"

--- ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.AutostartWorkerTest.xml ---
<testsuite name="dev.dspaula.ext.features.autostart.AutostartWorkerTest" tests="4" skipped="0" failures="0" errors="0" timestamp="2026-12-22T22:20:21.101Z" hostname="ArchDesktop" time="0.003"

--- ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferencesTest.xml ---
<testsuite name="dev.dspaula.ext.features.autostart.SharedPreferencesAutostartPreferencesTest" tests="6" skipped="0" failures="0" errors="0" timestamp="2026-12-22T22:20:21.108Z" hostname="ArchDesktop" time="0.067"

--- ext/features/autostart/build/test-results/testDebugUnitTest/TEST-dev.dspaula.ext.features.autostart.WorkManagerAutostartSchedulerTest.xml ---
<testsuite name="dev.dspaula.ext.features.autostart.WorkManagerAutostartSchedulerTest" tests="4" skipped="0" failures="0" errors="0" timestamp="2026-12-22T22:20:21.179Z" hostname="ArchDesktop" time="0.154"

===== 8. VALIDACIÓN DE ESPACIOS =====
    ~/An/Shizuku_Molules    ext-experimental !20 ?12  
