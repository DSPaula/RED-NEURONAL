===== 1. Componentes Wireless ADB =====
manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt

===== 2. Estado y texto del botón =====
ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperation.java
267-        } catch (AdbOperationException firstFailure) {
268-            if (signal.isCanceled()) throw new OperationCanceledException();
269-
270-            if (!allowPairing
271-                    || pairingCodeProvider == null
272:                    || !"ADB_PAIRING_REQUIRED".equals(firstFailure.getCode())) {
273-                throw firstFailure;
274-            }
275-
276-            if (pairingAttempted[0]) {
277-                throw new AdbOperationException(
278:                        "ADB_PAIRING_ALREADY_ATTEMPTED",
279-                        "Wireless ADB pairing was already attempted during this start operation.",
280-                        true,
281-                        firstFailure);
282-            }
283-
--
288-            AdbMdnsDiscovery.Endpoint pairingEndpoint =
289-                    selectPairingEndpoint(candidate, signal);
290-
291-            if (pairingEndpoint == null) {
292-                throw new AdbOperationException(
293:                        "ADB_PAIRING_ENDPOINT_AMBIGUOUS",
294-                        "Could not select one unambiguous Wireless ADB pairing endpoint.",
295-                        true,
296-                        firstFailure);
297-            }
298-
299:            final boolean paired;
300-            try {
301:                paired = pairingCodeProvider.pair(
302-                        pairingEndpoint.getHost(),
303-                        pairingEndpoint.getPort(),
304-                        signal);
305-            } catch (RuntimeException pairingFailure) {
306-                if (signal.isCanceled()) throw new OperationCanceledException();
307-                throw new AdbOperationException(
308:                        "ADB_PAIRING_FAILED",
309-                        "Wireless ADB pairing could not be completed.",
310-                        true,
311-                        pairingFailure);
312-            }
313-
314-            if (signal.isCanceled()) throw new OperationCanceledException();
315:            if (!paired) {
316-                throw new AdbOperationException(
317:                        "ADB_PAIRING_FAILED",
318-                        "Wireless ADB pairing was not completed successfully.",
319-                        true);
320-            }
321-
322-            // Exactly one TLS authentication retry after successful pairing.
--
325-                        authenticator.authenticate(candidate, signal),
326-                        "Authenticator returned a null connection");
327-            } catch (AdbOperationException retryFailure) {
328-                if (signal.isCanceled()) throw new OperationCanceledException();
329-                throw new AdbOperationException(
330:                        "ADB_PAIRING_RETRY_FAILED",
331-                        "Pairing completed, but Wireless TLS authentication still failed.",
332-                        retryFailure.isRetryable(),
333-                        retryFailure);
334-            }
335-        }

manager/src/main/res/values-pt-rBR/strings.xml
56-    <string name="home_root_button_start">Começar</string>
57-    <string name="home_root_description_sui">Se você estiver usando Magisk, você pode tentar %1$s. Para usuários rooteados, ele eventualmente substituirá Shizuku. Observe: os aplicativos existentes precisam mudar um pouco para usar %2$s.</string>
58-    <string name="home_root_description">Além disso, o Shizuku pode ser iniciado automaticamente ao ligar o aparelho. Caso contrário, verifique se o seu sistema ou ferramentas de terceiros restringem Shizuku.&lt;br&gt;Você pode se referir a %s.</string>
59-    <string name="home_root_title">Começar (para aparelhos rooteados)</string>
60-    <string name="development_settings">Opções do Desenvolvedor</string>
61:    <string name="adb_pair_required">Execute o primeiro passo de pareamento.</string>
62-    <string name="adb_error_key_store">Incapaz de gerar a chave para a Depuração via Wireless.
63-\nIsso pode ocorrer porque o mecanismo que armazena as chaves deste aparelho está quebrado.</string>
64:    <string name="adb_pairing_requires_multi_window_reason">O sistema necessita da caixa de diálogo de pareamento sempre visível. Usar o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
65:    <string name="adb_pairing_requires_multi_window">Primeiramente, ative o modo de janela dividida, por favor.</string>
66:    <string name="dialog_adb_pairing_message">Comece o pareamento seguindo às etapas: \"Opções do Desenvolvedor\" → \"Depuração por Wi-Fi\" → \"Parear aparelho usando um código de pareamento\".
67-\n
68-\nApós o início do pareamento, você poderá colocar o código de pareamento gerado.</string>
69-    <string name="dialog_wireless_adb_not_enabled">A Depuração via Wireless não está ativada.
70-\nObserve que, antes do Android 11, para habilitar a Depuração via Wireless a conexão com um computador é obrigatória.</string>
71-    <string name="cannot_connect_port">Não é possível conectar ao serviço de Depuração via Wireless.</string>
72-    <string name="paring_code_is_wrong">O código de pareamento está errado.</string>
73:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
74:    <string name="dialog_adb_pairing_discovery">Procurando o serviço de pareamento</string>
75:    <string name="dialog_adb_pairing_title">Parear com o dispositivo</string>
76:    <string name="adb_pairing">Vinculando</string>
77-    <string name="adb_unpair">Desvincular</string>
78-    <string name="dialog_adb_port">Porta</string>
79-    <string name="dialog_adb_invalid_port">A porta é um número inteiro que varia de 1 a 65535.</string>
80-    <string name="dialog_adb_discovery_message">Por favor, ative \"Depuração via Wireless\" ou \"Depuração via Wi-Fi\" nas \"Opções do Desenvolvedor\". A Depuração via Wireless é, automaticamente, desativada ao trocar de rede.
81-\n
--
99-\nA função de exportação usa SAF (Storage Access Framework). É relatado que a MIUI quebra as funções do SAF. Se você estiver usando a MIUI, você pode ter que extrair o arquivo do apk do Shizuku ou baixar do GitHub.</string>
100-    <string name="home_terminal_description">Executar comandos pelo Shizuku no seu app de terminal preferido</string>
101-    <string name="terminal_tutorial_1">Primeiro, exporte os arquivos para onde quiser. Serão dois arquivos: %1$s e %2$s.</string>
102-    <string name="home_terminal_title">Usar o Shizuku em apps de terminal</string>
103-    <string name="rish_description">Com %1$s, em qualquer aplicativo de terminal, você pode se conectar e interagir com o shell executado pelo Shizuku. &lt;p&gt; Sobre o uso detalhado %1$s, toque para ver o documento.</string>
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
115-    <string name="home_wireless_adb_description">No Android 11 ou superior, você pode ativar a Depuração via Wireless e iniciar o Shizuku diretamente do seu dispositivo, sem se conectar a um computador. &lt;p&gt; Primeiro, consulte esse guia passo a passo.</string>
116-    <string name="home_wireless_adb_description_pre_11">Antes do Android 11, é necessário conectar-se a um computador para habilitar a Depuração via Wireless.</string>
117-    <string name="home_wireless_adb_view_guide_button">Guia passo a passo</string>
118:    <string name="adb_pairing_tutorial_content_finish">Volte para Shizuku e inicie o Shizuku.</string>
119-    <string name="notification_settings">Opções de notificações</string>
120:    <string name="adb_pairing_tutorial_content_notification_blocked">O processo de pareamento precisa que você interaja com uma notificação do Shizuku. Por favor, permita que o Shizuku envie notificações.</string>
121:    <string name="notification_channel_adb_pairing">Pareamento da Depuração via Wireless</string>
122:    <string name="notification_adb_pairing_input_paring_code">Digite o código de pareamento</string>
123:    <string name="notification_adb_pairing_searching_for_service_title">Procurando serviço de pareamento</string>
124:    <string name="notification_adb_pairing_retry">Tentar novamente</string>
125:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">‎Alguns sistemas (como a MIUI) não permitem que aplicativos acessem a rede quando não estão visíveis, mesmo que o aplicativo use o serviço em primeiro plano como padrão. Por favor, desabilitar os recursos de otimização da bateria para o Shizuku em tais sistemas.</string>
126:    <string name="adb_pairing_tutorial_content_left_is_clickable">‎Por favor, note que a parte esquerda da opção \"Depuração sem fio\" é clicável, tocando nela abrirá uma nova página. Apenas ligar o interruptor à direita está incorreto.</string>
127:    <string name="adb_pairing_tutorial_content_miui_2">‎Caso contrário, você pode não conseguir inserir o código de paring a partir da notificação.</string>
128:    <string name="adb_pairing_tutorial_content_network">Shizuku precisa acessar a rede local. É controlado pela permissão da rede.</string>
129-    <string name="settings_use_system_color">Usar tema do sistema</string>
130-    <string name="home_adb_is_limited_title">Você precisa de um passo adicional</string>
131-    <string name="home_app_management_empty">Apps que solicitaram ou declararam acesso ao Shizuku aparecerão aqui.</string>
132-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, tente desativar e reativar a \"Depuração por Wi-Fi\" se não parar de ficar procurando.</string>
133-    <string name="home_adb_is_limited_description">O fabricante do seu dispositivo restringiu as permissões ADB e os apps que usam o Shizuku não funcionarão corretamente.
134-\n
135-\nNormalmente, essa limitação pode ser eliminada ajustando algumas opções nas “Opções do desenvolvedor”. Por favor, leia a ajuda para obter detalhes sobre como fazer isso.
136-\n
137-\nPode ser necessário reiniciar o Shizuku para que a operação tenha efeito.</string>
138-
139:    <string name="adb_pair">Vincular</string>
140:    <string name="adb_paired">Vinculado</string>
141:    <string name="dialog_adb_pairing_failed">Não foi possível concluir o pareamento. Verifique o código e tente novamente.</string>
142:    <string name="adb_pairing_accessibility_label">Captura do código de pareamento ADB</string>
143:    <string name="adb_pairing_accessibility_description">Lê o código temporário de pareamento da depuração sem fio quando a janela do sistema é exibida.</string>
144-</resources>

manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt
79-                    }
80-                    is ConnectException -> {
81-                        message = R.string.cannot_connect_port
82-                    }
83-                    is SSLProtocolException -> {
84:                        message = R.string.adb_pair_required
85-                    }
86-                }
87-
88-                if (message != 0) {
89-                    MaterialAlertDialogBuilder(this)

ext/runtime/src/main/java/dev/dspaula/ext/runtime/start/adb/SocketAdbWirelessTlsTransportAuthenticator.java
189-                        "ADB Wireless TLS authentication was cancelled.");
190-            }
191-
192-            if (isCertificateUnknown(exception)) {
193-                throw new AdbOperationException(
194:                        "ADB_PAIRING_REQUIRED",
195-                        "This device has not authorized this ADB identity. "
196-                                + "Complete Wireless Debugging pairing once.",
197-                        false,
198-                        exception);
199-            }

manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
11-import android.provider.Settings
12-import android.view.accessibility.AccessibilityEvent
13-import android.view.accessibility.AccessibilityNodeInfo
14-
15-/**
16: * One-shot navigation to the details of the paired device named "shizuku".
17- *
18- * The service only receives events from com.android.settings and only acts
19- * after an explicit request from the Unpair button.
20- *
21- * It never invokes Forget or any unpair API. The user performs that action.
--
46-                !containsResourceId(root, ANDROID_LIST_ID)
47-            ) {
48-                return@Runnable
49-            }
50-
51:            val bounds = findPairedDeviceRowBounds(root)
52-                ?: return@Runnable
53-
54-            if (isNavigationRequested(this) && tapBounds(bounds)) {
55-                cancelNavigation(this)
56:                android.util.Log.i(TAG, "Opened details for paired device shizuku")
57-            }
58-        } finally {
59-            @Suppress("DEPRECATION")
60-            root.recycle()
61-        }
--
98-            if (found) return true
99-        }
100-        return false
101-    }
102-
103:    private fun findPairedDeviceRowBounds(
104-        node: AccessibilityNodeInfo
105-    ): Rect? {
106-        if (!node.isVisibleToUser) return null
107-
108:        if (isPairedDeviceTitle(node)) {
109:            findPairedDeviceRowAncestorBounds(node)?.let { return it }
110-        }
111-
112-        for (index in 0 until node.childCount) {
113-            val child = node.getChild(index) ?: continue
114-            val bounds = try {
115:                findPairedDeviceRowBounds(child)
116-            } finally {
117-                @Suppress("DEPRECATION")
118-                child.recycle()
119-            }
120-
121-            if (bounds != null) return bounds
122-        }
123-        return null
124-    }
125-
126:    private fun isPairedDeviceTitle(
127-        node: AccessibilityNodeInfo
128-    ): Boolean {
129-        if (node.viewIdResourceName != PREFERENCE_TITLE_ID) return false
130-
131-        val text = node.text?.toString()?.trim()
--
140-     * If that row does not contain the expected device settings widget,
141-     * the operation fails closed instead of tapping an outer container.
142-     *
143-     * Every parent reference obtained here is recycled.
144-     */
145:    private fun findPairedDeviceRowAncestorBounds(
146-        node: AccessibilityNodeInfo
147-    ): Rect? {
148-        var parent = node.parent
149-
150-        while (parent != null) {
151-            val next = try {
152-                if (parent.isClickable) {
153-                    if (!parent.isVisibleToUser) return null
154-
155-                    val hasSettingsWidget =
156:                        containsResourceId(parent, PAIRED_DEVICE_GEAR_ID) ||
157-                            containsResourceId(parent, WIDGET_FRAME_ID)
158-
159-                    if (!hasSettingsWidget) return null
160-
161-                    val bounds = Rect()
--
200-        private const val SETTINGS_LIST_ID =
201-            "com.android.settings:id/recycler_view"
202-        private const val ANDROID_LIST_ID = "android:id/list"
203-        private const val PREFERENCE_TITLE_ID = "android:id/title"
204-        private const val WIDGET_FRAME_ID = "android:id/widget_frame"
205:        private const val PAIRED_DEVICE_GEAR_ID =
206-            "com.android.settings:id/settings_button_no_background"
207-
208-        private const val DETAIL_HEADER_ID =
209-            "com.android.settings:id/entity_header"
210-        private const val DETAIL_FORGET_BUTTON_ID =

manager/src/main/res/values-fa/strings.xml
25-    <string name="dialog_adb_discovery">جستجوی خدمات اشکال زدایی بی‌سیم</string>
26-    <string name="dialog_adb_discovery_message">لطفاً \"اشکال‌زدایی بی‌سیم\" را در \"گزینه‌های توسعه دهنده\" فعال کنید. وقتی شبکه تغییر می‌کند، \"اشکال‌زدایی بی‌سیم\" به‌طور خودکار غیرفعال می‌شود.\n\nتوجه داشته باشید، \"گزینه‌های توسعه دهنده\" یا \"اشکال‌زدایی USB\" را غیرفعال نکنید، در غیر این صورت Shizuku متوقف خواهد شد.</string>
27-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">لطفاً در صورتی که به جستجو ادامه داد \"اشکال‌زدایی بی‌سیم\" را غیرفعال و فعال کنید.</string>
28-    <string name="dialog_adb_port">درگاه</string>
29-    <string name="dialog_adb_invalid_port">درگاه یک عدد صحیح از ۱ تا ۶۵۵۳۵ است.</string>
30:    <string name="adb_pairing">مرتبط کردن</string>
31:    <string name="dialog_adb_pairing_title">مرتبط کردن با دستگاه</string>
32:    <string name="dialog_adb_pairing_discovery">جستجوی خدمات مرتبط کردن</string>
33:    <string name="dialog_adb_pairing_paring_code">رمز مرتبط کردن</string>
34-    <string name="paring_code_is_wrong">رمز مرتبط کردن اشتباه است.</string>
35-    <string name="cannot_connect_port">نمی توان به خدمات اشکال زدایی بی‌سیم متصل شد.</string>
36-    <string name="dialog_wireless_adb_not_enabled">اشکال‌زدایی بی‌سیم فعال نیست.\nتوجه داشته باشید، قبل از اندروید ۱۱، برای فعال کردن اشکال‌زدایی بی‌سیم، اتصال به رایانه ضروری است.</string>
37:    <string name="dialog_adb_pairing_message">لطفاً مرتبط کردن را با مراحل زیر شروع کنید: \"گزینه‌های توسعه دهنده\" - \"اشکال‌زدایی بی‌سیم\" - \"مرتبط کردن دستگاه با استفاده از رمز مرتبط سازی\".\n\nپس از شروع فرآیند جفت‌سازی، می‌توانید رمز جفت‌سازی را وارد کنید.</string>
38:    <string name="adb_pairing_requires_multi_window">لطفاً ابتدا وارد حالت تقسیم صفحه (چند پنجره) شوید.</string>
39:    <string name="adb_pairing_requires_multi_window_reason">دستگاه نیاز دارد گفتگوی جفت‌سازی همیشه قابل مشاهده باشد، استفاده از حالت تقسیم صفحه تنها راهی است که به این برنامه و گفتگوی دستگاه اجازه می‌دهد همزمان قابل مشاهده باشند.</string>
40-    <string name="adb_error_key_store">قادر به تولید کلید برای اشکال زدایی بی‌سیم نیست.\nاین ممکن است به این دلیل باشد که ساز و برگ KeyStore این دستگاه خراب است.</string>
41:    <string name="adb_pair_required">لطفاً ابتدا مرحله مرتبط کردن را طی کنید.</string>
42-    <string name="development_settings">گزینه های توسعه دهنده</string>
43-    <string name="notification_settings">گزینه های اعلان</string>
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
55-    <!-- Home - Root -->
56-    <string name="home_root_title"><![CDATA[راه‌اندازی (برای دستگاه‌هایی با دسترسی ریشه)]]></string>
57-    <string name="home_root_description"><![CDATA[علاوه بر این، Shizuku می تواند به طور خودکار هنگام راه‌اندازی دستگاه راه اندازی شود. اگر نه، لطفاً بررسی کنید که آیا سیستم شما یا ابزارهای شخص ثالث Shizuku را محدود کرده است.<br>می توانید به %s مراجعه کنید.]]></string>
58-    <string name="home_root_description_sui"><![CDATA[اگر از Magisk استفاده می‌کنید، می‌توانید %1$s را امتحان کنید. برای کاربران دارای امتیازات ریشه، در نهایت جایگزین Shizuku خواهد شد. توجه داشته باشید، برنامه‌های موجود برای استفاده از %2$s باید کمی تغییر کنند.]]></string>
59-    <string name="home_root_button_start">راه‌اندازی</string>
--
113-    <string name="notification_channel_service_status">وضعیت شروع خدمات</string>
114-    <string name="notification_service_starting">خدمات Shizuku شروع می شود…</string>
115-    <string name="notification_service_start_failed">راه‌اندازی خدمات Shizuku ناموفق بود.</string>
116-    <string name="notification_service_start_no_root">درخواست مجوز دسترسی ریشه (روت) انجام نشد.</string>
117-    <string name="notification_working">در حال کار کردن…</string>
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
128-    <!-- Permission related, appears in system permission UI -->
129-    <string name="permission_group_label" translatable="false">Shizuku</string>
130-    <string name="permission_group_description" translatable="false">@string/permission_label</string>
131-    <string name="permission_label">دسترسی Shizuku</string>
132-    <string name="permission_description">به برنامه اجازه دهید از Shizuku استفاده کند.</string>

manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt
46-    override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
47-        val context = requireContext()
48-        binding = AdbPairDialogBinding.inflate(LayoutInflater.from(context))
49-
50-        val builder = MaterialAlertDialogBuilder(context).apply {
51:            setTitle(R.string.dialog_adb_pairing_title)
52-            setView(binding.root)
53-            setNegativeButton(android.R.string.cancel, null)
54-            setPositiveButton(android.R.string.ok, null)
55-            setNeutralButton(R.string.development_settings, null)
56-        }
--
97-            viewModel.run(port, password)
98-        }
99-
100-        viewModel.port.observe(this) {
101-            if (it == -1) {
102:                dialog.setTitle(R.string.dialog_adb_pairing_discovery)
103-                binding.text1.isVisible = true
104-                binding.pairingCode.isVisible = false
105-                binding.port.editText!!.setText(it.toString())
106-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = false
107-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = true
108-            } else {
109:                dialog.setTitle(R.string.dialog_adb_pairing_title)
110-                binding.text1.isVisible = false
111-                binding.pairingCode.isVisible = true
112-                binding.port.editText!!.setText(it.toString())
113-                dialog.getButton(AlertDialog.BUTTON_POSITIVE).isVisible = true
114-                dialog.getButton(AlertDialog.BUTTON_NEUTRAL).isVisible = false
--
125-
126-        binding.text1.isVisible = inMultiScreenOrDisplay
127-        binding.text2.isVisible = !inMultiScreenOrDisplay
128-
129-        if (inMultiScreenOrDisplay) {
130:            dialog?.setTitle(R.string.dialog_adb_pairing_discovery)
131-        } else {
132:            dialog?.setTitle(R.string.dialog_adb_pairing_title)
133-        }
134-
135-        viewModel.result.observe(this) {
136-            if (it == null) {
137-                dismissAllowingStateLoss()
--
142-                    }
143-                    is AdbInvalidPairingCodeException -> {
144-                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
145-                    }
146-                    is AdbPairingProtocolException -> {
147:                        binding.pairingCode.error = context.getString(R.string.dialog_adb_pairing_failed)
148-                    }
149-                    is AdbKeyException -> {
150-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
151-                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
152-                    }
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

ext/runtime/src/test/java/dev/dspaula/ext/runtime/start/NetworkShizukuStartOperationTest.java
508-                    authenticationCount[0]++;
509-                    assertEquals(NetworkTransportSelector.Transport.WIRELESS_TLS,
510-                            candidate.getTransport());
511-                    if (authenticationCount[0] == 1) {
512-                        throw new AdbOperationException(
513:                                "ADB_PAIRING_REQUIRED", "Pairing required", false);
514-                    }
515-                    return connection;
516-                },
517-                launcher,
518-                "127.0.0.1",
--
554-                client,
555-                selector,
556-                (candidate, signal) -> {
557-                    authenticationCount[0]++;
558-                    throw new AdbOperationException(
559:                            "ADB_PAIRING_REQUIRED", "Pairing required", false);
560-                },
561-                launcher,
562-                "127.0.0.1",
563-                signal -> { },
564-                (host, port, signal) -> {
--
569-                });
570-
571-        StartResult result = operation.execute(new CancellationSignal());
572-
573-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
574:        assertEquals("ADB_PAIRING_FAILED", result.getError().getCode());
575-        assertEquals(1, authenticationCount[0]);
576-        assertEquals(1, pairingCount[0]);
577-        assertEquals(0, launcher.launchCount);
578-    }
579-
--
594-                selector,
595-                (candidate, signal) -> {
596-                    assertEquals(NetworkTransportSelector.Transport.TCP_CLASSIC,
597-                            candidate.getTransport());
598-                    throw new AdbOperationException(
599:                            "ADB_PAIRING_REQUIRED", "Pairing required", false);
600-                },
601-                launcher,
602-                "127.0.0.1",
603-                signal -> { },
604-                (host, port, signal) -> {
--
607-                });
608-
609-        StartResult result = operation.execute(new CancellationSignal());
610-
611-        assertEquals(StartResult.Status.PERMANENT_FAILURE, result.getStatus());
612:        assertEquals("ADB_PAIRING_REQUIRED", result.getError().getCode());
613-        assertEquals(0, pairingCount[0]);
614-        assertEquals(0, launcher.launchCount);
615-    }
616-
617-    @Test
--
633-        NetworkShizukuStartOperation operation = new NetworkShizukuStartOperation(
634-                client,
635-                selector,
636-                (candidate, signal) -> {
637-                    throw new AdbOperationException(
638:                            "ADB_PAIRING_REQUIRED", "Pairing required", false);
639-                },
640-                launcher,
641-                "127.0.0.1",
642-                signal -> { },
643-                (host, port, signal) -> {
--
646-                });
647-
648-        StartResult result = operation.execute(new CancellationSignal());
649-
650-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
651:        assertEquals("ADB_PAIRING_ENDPOINT_AMBIGUOUS", result.getError().getCode());
652-        assertEquals(0, pairingCount[0]);
653-        assertEquals(0, launcher.launchCount);
654-    }
655-
656-    @Test
--
676-                (candidate, signal) -> {
677-                    authenticationCount[0]++;
678-                    if (authenticationCount[0] == 1
679-                            || authenticationCount[0] == 3) {
680-                        throw new AdbOperationException(
681:                                "ADB_PAIRING_REQUIRED", "Pairing required", false);
682-                    }
683-                    throw new AdbOperationException(
684-                            "ADB_AUTH_FAILED", "TLS retry rejected", true);
685-                },
686-                launcher,
--
694-                });
695-
696-        StartResult result = operation.execute(new CancellationSignal());
697-
698-        assertEquals(StartResult.Status.RETRYABLE_FAILURE, result.getStatus());
699:        assertEquals("ADB_PAIRING_ALREADY_ATTEMPTED", result.getError().getCode());
700-        assertEquals(3, authenticationCount[0]);
701-        assertEquals(1, pairingCount[0]);
702-        assertEquals(0, launcher.launchCount);
703-    }
704-
--
723-                client,
724-                selector,
725-                (candidate, signal) -> {
726-                    authenticationCount[0]++;
727-                    throw new AdbOperationException(
728:                            "ADB_PAIRING_REQUIRED", "Pairing required", false);
729-                },
730-                launcher,
731-                "127.0.0.1",
732-                signal -> { },
733-                (host, port, signal) -> {

manager/src/main/res/values-ar/strings.xml
12-    <string name="home_adb_description">بالنسبة للأجهزة التي لا تحتوي على الجذر (Root) ، تحتاج إلى استخدام adb لبدء Shizuku (يتطلب اتصال الكمبيوتر). يجب تكرار هذه العملية في كل مرة يتم فيها إعادة تشغيل الجهاز. يرجى <b><a href="%1$s"> قراءة التعليمات </a></b>.</string>
13-    <string name="dialog_adb_discovery_message">يرجى تمكين \"التصحيح اللاسلكي\" في \"خيارات المطور\". \"تصحيح لاسلكي\" يتم تعطيلها عندما تتغير الشبكة تلقائيا.
14-\n
15-\n ملاحظة، لا تعطل \"خيارات المطور\" أو \"تصحيح USB\"، أو سيتم إيقاف شيزوكو</string>
16-    <string name="dialog_adb_port">المنفذ</string>
17:    <string name="adb_pairing">الاقتران</string>
18-    <string name="home_adb_dialog_view_command_message">font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* هناك بعض الاعتبارات الأخرى، يرجى تأكيد أنك قرأت التعليمات أولا.</string>
19-    <string name="home_wireless_adb_title">البدء باستخدام التصحيح اللاسلكي</string>
20-    <string name="home_wireless_adb_description">على أندرويد 11 وما فوق ، يمكنك تفعيل التصحيح اللاسلكي وبدء Shizuku مباشرة من جهازك ، دون الاحتياج إتصال بالكمبيوتر.&lt;p&gt;يرجى الإطلاع أولاً على التعليمات المفصلة خطوة بخطوة.</string>
21-    <string name="dialog_adb_discovery">البحث عن خدمة التصحيح اللاسلكي</string>
22-    <string name="dialog_adb_invalid_port">المنفذ هو عدد صحيح يتراوح من 1 إلى 65535.</string>
23-    <string name="home_wireless_adb_view_guide_button">‌دليل خطوة بخطوة</string>
24:    <string name="dialog_adb_pairing_title">إقران مع الجهاز</string>
25-    <string name="home_wireless_adb_description_pre_11">على الأجهزة الأقدم من إصدار الأندرويد 11 ، يلزم الاتصال بجهاز كمبيوتر لتمكين المعالجة/التصحيح اللاسلكي.</string>
26:    <string name="dialog_adb_pairing_discovery">جاري البحث على جهاز للإتصال</string>
27-    <string name="translation_contributors">‮المشاركين في الترجمة</string>
28-    <string name="settings_startup">بدء</string>
29-    <string name="settings_black_night_theme_summary">استخدم سمة السواد النقيّ إذ الوضع الليلي الذي بالجهاز مفعل</string>
30-    <string name="settings_black_night_theme">وضع السواد النقيّ</string>
31-    <string name="settings_user_interface">المظهر</string>
--
69-    <string name="home_root_button_start">البدء بالتشغيل</string>
70-    <string name="home_root_description_sui">إذا كنت تستخدم Magisk ، فيمكنك تجربة %1$s. بالنسبة لمستخدمي الجذر (الروت) ، سيحل في مكان Shizuku. ملاحظة ، تحتاج التطبيقات الحالية إلى التغيير بسيط لاستخدام %2$s.</string>
71-    <string name="home_root_description">بالإضافة إلى ذلك ، يمكن بدء تشغيل Shizuku تلقائياً عند حالة التشغيل بعد القفل. إذا لم يكن الأمر كذلك ، فيرجى التحقق مما إذا كان نظامك أو أدوات الجهات الخارجية (تطبيقات خارجية) قد حد أو عطل Shizuku.
72-\n&lt;br&gt; يمكنك الرجوع إلى %s.</string>
73-    <string name="home_root_title">ابدأ (للأجهزة المجذرة)</string>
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
85-    <string name="notification_settings">إعداد الإشعارات</string>
86-    <string name="development_settings">خيارات للمطور</string>
87:    <string name="adb_pair_required">يرجى المرور بخطوة الاقتران أولاً.</string>
88-    <string name="adb_error_key_store">تعذر إنشاء مفتاح لتصحيح الأخطاء اللاسلكية.
89-\nقد يكون هذا بسبب تعطل آلية KeyStore لهذا الجهاز.</string>
90:    <string name="adb_pairing_requires_multi_window_reason">يتطلب النظام أن يكون مربع حوار الاقتران مرئيًا دائمًا ، واستخدام وضع تقسيم الشاشة هو الطريقة الوحيدة للسماح لهذا التطبيق ومربع حوار النظام بالظهور في نفس الوقت.</string>
91:    <string name="adb_pairing_requires_multi_window">الرجاء إدخال وضع تقسيم الشاشة (متعدد النوافذ) أولاً.</string>
92:    <string name="dialog_adb_pairing_message">يرجى بدء الاقتران بالخطوات التالية: \"خيارات المطور\" - \"التصحيح اللاسلكي\" - \"إقران الجهاز باستخدام رمز الاقتران\".
93-\n
94-\nبعد بدء عملية الاقتران ، ستتمكن من إدخال رمز الاقتران.</string>
95-    <string name="dialog_wireless_adb_not_enabled">التصحيح اللاسلكي غير ممكّن.
96-\nملاحظة ، قبل Android 11 ، لتمكين التصحيح اللاسلكي ، يجب أن يكون الاتصال بالكمبيوتر أمرًا ضروريًا.</string>
97-    <string name="cannot_connect_port">لا يمكن الاتصال بخدمة تصحيح الأخطاء اللاسلكية.</string>
98-    <string name="paring_code_is_wrong">رمز الاقتران خاطئ.</string>
99:    <string name="dialog_adb_pairing_paring_code">كود الاقتران</string>
100-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">يرجى محاولة تعطيل \"التصحيح اللاسلكي\" وتمكينه إذا استمر في البحث.</string>
101-    <string name="dialog_stop_message">سيتم إيقاف خدمة Shizuku.</string>
102-    <string name="action_stop">إيقاف Shizuku</string>
103-    <string name="notification_service_starting">بدأت خدمة Shizuku…</string>
104:    <string name="notification_adb_pairing_service_found_title">تم العثور على خدمة الاقتران</string>
105-    <string name="permission_label">الوصول إلى Shizuku</string>
106-    <string name="permission_description">اسمح للتطبيق باستخدام Shizuku.</string>
107-    <string name="permission_warning_template">هل تريد السماح لـ <b>%1$s</b> بـ %2$s؟</string>
108-    <string name="dialog_requesting_legacy_button_open_shizuku">افتح Shizuku</string>
109-    <string name="settings_start_on_boot">ابدأ عند التشغيل من حالة القفل (تحتاج جذر/روت)</string>
110-    <string name="action_about">حول</string>
111:    <string name="notification_adb_pairing_succeed_title">تم الاقتران بنجاح</string>
112-    <string name="dialog_requesting_legacy_message">يحتوي &lt;b&gt; %1$s &lt;/b&gt; على دعم Shizuku الحديث ، لكنه يتطلب شيزوكو القديم. قد يكون هذا بسبب عدم تشغيل Shizuku ، يرجى التحقق في تطبيق Shizuku. &lt;p&gt; تم إيقاف Legacy Shizuku منذ آذار (مارس) 2019.</string>
113-    <string name="settings_translation_summary">ساعدنا في ترجمة %s إلى لغتك</string>
114-    <string name="settings_start_on_boot_summary">بالنسبة للأجهزة المجذرة (تستخدم الروت) ، يمكن لـShizuku البدء تلقائيًا عند التشغيل من حالة القفل</string>
115-    <string name="settings_use_system_color">استخدم لون سمة النظام</string>
116-    <string name="notification_service_start_no_root">فشل في طلب إذن الجذر (الروت).</string>
117:    <string name="notification_adb_pairing_searching_for_service_title">البحث عن خدمة الاقتران</string>
118:    <string name="notification_adb_pairing_succeed_text">يمكنك بدء خدمة Shizuku الآن.</string>
119-    <string name="toast_copied_to_clipboard_with_text">تم نسخ <b>%s</b> إلى الحافظة.</string>
120-    <string name="notification_channel_service_status">بدء حالة الخدمة</string>
121-    <string name="notification_service_start_failed">فشل بدء تشغيل خدمة Shizuku.</string>
122-    <string name="notification_working">يعمل…</string>
123-    <string name="start_with_root_failed">لا يمكن بدء الخدمة لأنه لم يتم منح إذن الجذر (الروت) أو قد يكون هذا الجهاز ليس مزوّدًا بحق الوصول إلى الجذر (الروت).</string>
124-    <string name="dialog_requesting_legacy_title">يطلب %1$s تطبيق Shizuku القديم</string>
125-    <string name="dialog_legacy_not_support_message">تم إهمال Legacy Shizuku منذ آذار (مارس) 2019. أيضًا ، لا يعمل Shizuku القديم على أنظمة Android الأحدث. &lt;p&gt; يُرجى مطالبة مطور &lt;b&gt; %1$s &lt;/b&gt; بالتحديث.</string>
126-    <string name="settings_translation_contributors">المساهمون في الترجمة</string>
127-    <string name="settings_translation">شارك في الترجمة</string>
128-    <string name="about_view_source_code">عرض التعليمات البرمجية المصدر في %s</string>
129:    <string name="notification_channel_adb_pairing">اقتران التصحيح/العلاج اللاسلكي</string>
130:    <string name="notification_adb_pairing_input_paring_code">أدخل رمز الاقتران</string>
131:    <string name="notification_adb_pairing_stop_searching">توقف عن البحث</string>
132:    <string name="notification_adb_pairing_working_title">الاقتران قيد التقدم</string>
133:    <string name="notification_adb_pairing_failed_title">فشل الاقتران</string>
134:    <string name="notification_adb_pairing_retry">أعد المحاولة</string>
135-    <string name="grant_dialog_button_allow_always">السماح في كل وقت</string>
136-    <string name="grant_dialog_button_deny">منع</string>
137-    <string name="starter">مفتاح التشغيل</string>
138-    <string name="dialog_cannot_open_browser_title">لا يمكن بدء المتصفح</string>
139-    <string name="toast_copied_to_clipboard">%s

manager/src/main/res/values-ja/strings.xml
31-    <string name="home_app_management_view_authorized_apps">タップで許可されたアプリを管理</string>
32-    <string name="home_learn_more_title">Shizukuについて学ぶ</string>
33-    <string name="home_root_button_start">開始</string>
34-    <string name="home_root_button_restart">再起動</string>
35-    <string name="home_root_description">また、起動時にShizukuを自動的に起動することもできます。もし、起動しない場合は、システムやサードパーティのツールがShizukuを制限していないか確認してください。&lt;br&gt;一部古い情報ですが%sを参考にしてください。</string>
36:    <string name="adb_pair_required">まずはペアリングの手順を行ってください。</string>
37-    <string name="development_settings">開発者向けオプション</string>
38-    <string name="home_root_title">開始(Root化された端末の場合のみ)</string>
39:    <string name="adb_pairing_requires_multi_window_reason">システムではペアリングダイアログが常に表示されている必要があり、このアプリとシステムダイアログを同時に表示させるには、分割画面を使用するしかありません。</string>
40-    <string name="adb_error_key_store">ワイヤレスデバッグ用のキーを生成できません。
41-\nこれは、お使いのデバイスのキーストアの仕組みが壊れているためと思われます。</string>
42:    <string name="adb_pairing_requires_multi_window">最初に分割画面（マルチウィンドウ）モードに入ってください。</string>
43-    <string name="dialog_wireless_adb_not_enabled">ワイヤレスデバッグが有効になっていません。
44-\nなお、Android 11以前のバージョンでは、ワイヤレスデバッグを有効化するためには、コンピューターの接続が必要です。</string>
45:    <string name="dialog_adb_pairing_message">以下の手順でペアリングを開始してください。「開発者向けオプション」＞「ワイヤレスデバッグ」＞「ペア設定コードによるデバイスのペアの設定」を選択します。
46-\n
47-\nペアリング処理が開始されると、ペアリングコードの入力が可能になります。</string>
48:    <string name="dialog_adb_pairing_discovery">ペアリングサービスの検索</string>
49:    <string name="dialog_adb_pairing_paring_code">ペアリングコード</string>
50-    <string name="paring_code_is_wrong">ペアリングコードが間違っています。</string>
51-    <string name="cannot_connect_port">ワイヤレスデバッグサービスに接続することができません。</string>
52-    <string name="dialog_adb_port">ポート</string>
53-    <string name="dialog_adb_invalid_port">ポートは1から65535までの整数です。</string>
54:    <string name="adb_pairing">ペアリング</string>
55:    <string name="dialog_adb_pairing_title">デバイスとのペアリング</string>
56-    <string name="dialog_adb_discovery">ワイヤレスデバッグサービスの検索</string>
57-    <string name="home_adb_dialog_view_command_button_send">送信</string>
58-    <string name="home_wireless_adb_title">ワイヤレスデバッグで開始</string>
59-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* 他にもいくつか注意点がありますので、まずはヘルプを読んで確認してください。</string>
60-    <string name="home_adb_button_view_help">ヘルプ</string>
--
101-    <string name="rish_description">%1$sを使えば、任意のターミナルアプリで、Shizukuが実行するシェルに接続し、対話することができます。&lt;p&gt;詳しい使い方については、%1$sをタップするとドキュメントが表示されます。</string>
102-    <string name="home_wireless_adb_description">Android 11以上ではワイヤレスデバッグを有効にして、コンピュータに接続することなくデバイスから直接Shizukuを起動できます。&lt;p&gt;詳しくはガイドをご覧ください。</string>
103-    <string name="notification_settings">通知オプション</string>
104-    <string name="home_wireless_adb_description_pre_11">Android 11以前では、ワイヤレスデバッグを有効にするためにパソコンとの接続が必要です。</string>
105-    <string name="home_wireless_adb_view_guide_button">ガイド</string>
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
123-    <string name="settings_use_system_color">システムテーマカラー</string>
124-    <string name="home_adb_is_limited_title">もう一段階行う必要がある</string>
125-    <string name="home_app_management_empty">Shizukuを権限をリクエストしたアプリはここに表示されます。</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">一部のシステム（MIUIなど）では、アプリが標準でフォアグラウンドサービスを使用していても、アプリが表示されていないときはネットワークにアクセスすることを許可しないようになっています。そのようなシステムでは、Shizukuのバッテリー最適化機能を無効にしてください。</string>
127:    <string name="adb_pairing_tutorial_content_network">Shizukuはローカルネットワークにアクセスする必要があります。ネットワーク権限で管理されています。</string>
128:    <string name="adb_pairing_tutorial_content_left_is_clickable">なお、「ワイヤレスデバッグ」オプションの左側はクリック可能で、タップすると新しいページが表示されます。右側のスイッチだけをオンにするのは誤りです。</string>
129:    <string name="adb_pairing_tutorial_content_miui_2">場合によっては、通知からペアリングコードを入力できないことがあります。</string>
130-    <string name="home_adb_is_limited_description">お使いの端末製造元は adb 権限を制限しており､ Shizuku を使用するアプリは正しく動作しません。
131-\n
132-\n通常､ この制限は「開発者向けオプション」のいくつかの項目を調整することで解除できます。これを行う方法の詳細については､ ヘルプをお読みください。
133-\n
134-\n操作を有効にするために､ Shizukuを再起動する必要がある場合があります。</string>

manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt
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

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt
28-@TargetApi(Build.VERSION_CODES.R)
29-class AdbPairingService : Service() {
30-
31-    companion object {
32-
33:        const val notificationChannel = "adb_pairing"
34-
35-        private const val tag = "AdbPairingService"
36-
37-        private const val notificationId = 1
38-        private const val replyRequestId = 1
--
84-        super.onCreate()
85-
86-        getSystemService(NotificationManager::class.java).createNotificationChannel(
87-            NotificationChannel(
88-                notificationChannel,
89:                getString(R.string.notification_channel_adb_pairing),
90-                NotificationManager.IMPORTANCE_HIGH
91-            ).apply {
92-                setSound(null, null)
93-                setShowBadge(false)
94-                setAllowBubbles(false)
--
236-        val title: String
237-        val text: String?
238-
239-        if (success) {
240-            Log.i(tag, "Pair succeed")
241:            AdbPairingState.setPaired(true)
242-
243:            title = getString(R.string.notification_adb_pairing_succeed_title)
244:            text = getString(R.string.notification_adb_pairing_succeed_text)
245-
246-            stopSearch()
247-        } else {
248:            title = getString(R.string.notification_adb_pairing_failed_title)
249-
250-            text = when (exception) {
251-                is ConnectException -> {
252-                    getString(R.string.cannot_connect_port)
253-                }
--
297-                0
298-        )
299-
300-        Notification.Action.Builder(
301-            null,
302:            getString(R.string.notification_adb_pairing_stop_searching),
303-            pendingIntent
304-        )
305-            .build()
306-    }
307-
--
316-                0
317-        )
318-
319-        Notification.Action.Builder(
320-            null,
321:            getString(R.string.notification_adb_pairing_retry),
322-            pendingIntent
323-        )
324-            .build()
325-    }
326-
327-    private val replyNotificationAction by unsafeLazy {
328-        val remoteInput = RemoteInput.Builder(remoteInputResultKey).run {
329:            setLabel(getString(R.string.dialog_adb_pairing_paring_code))
330-            build()
331-        }
332-
333-        val pendingIntent = PendingIntent.getForegroundService(
334-            this,
--
340-                PendingIntent.FLAG_UPDATE_CURRENT
341-        )
342-
343-        Notification.Action.Builder(
344-            null,
345:            getString(R.string.notification_adb_pairing_input_paring_code),
346-            pendingIntent
347-        )
348-            .addRemoteInput(remoteInput)
349-            .build()
350-    }
--
368-
369-    private val searchingNotification by unsafeLazy {
370-        Notification.Builder(this, notificationChannel)
371-            .setColor(getColor(R.color.notification))
372-            .setSmallIcon(R.drawable.ic_system_icon)
373:            .setContentTitle(getString(R.string.notification_adb_pairing_searching_for_service_title))
374-            .addAction(stopNotificationAction)
375-            .build()
376-    }
377-
378-    private fun createInputNotification(port: Int): Notification {
379-        return Notification.Builder(this, notificationChannel)
380-            .setColor(getColor(R.color.notification))
381:            .setContentTitle(getString(R.string.notification_adb_pairing_service_found_title))
382-            .setSmallIcon(R.drawable.ic_system_icon)
383-            .addAction(replyNotificationAction(port))
384-            .build()
385-    }
386-
387-    private val workingNotification by unsafeLazy {
388-        Notification.Builder(this, notificationChannel)
389-            .setColor(getColor(R.color.notification))
390:            .setContentTitle(getString(R.string.notification_adb_pairing_working_title))
391-            .setSmallIcon(R.drawable.ic_system_icon)
392-            .build()
393-    }
394-
395-    override fun onBind(intent: Intent?): IBinder? {

manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt
30-import rikka.recyclerview.BaseViewHolder
31-import rikka.recyclerview.BaseViewHolder.Creator
32-import java.net.Inet4Address
33-
34-
35:data class WirelessAdbUiState(
36-    val running: Boolean,
37:    val paired: Boolean
38-)
39-
40-
41-class StartWirelessAdbViewHolder(
42-    private val binding: HomeStartWirelessAdbBinding,
43-    root: View
44-) :
45:    BaseViewHolder<WirelessAdbUiState>(root) {
46-
47-    companion object {
48:        val CREATOR = Creator<WirelessAdbUiState> { inflater: LayoutInflater, parent: ViewGroup? ->
49-            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
50-            val inner = HomeStartWirelessAdbBinding.inflate(inflater, outer.root, true)
51-            StartWirelessAdbViewHolder(inner, outer.root)
52-        }
53-    }
--
159-            if (state.running) R.drawable.ic_server_stop_24dp
160-            else R.drawable.ic_server_start_24dp
161-        )
162-        binding.button2.setText(
163-            if (state.running) R.string.adb_unpair
164:            else R.string.adb_pair
165-        )
166-    }
167-
168-    private fun onAdbClicked(context: Context) {
169-        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {

manager/src/main/java/moe/shizuku/manager/home/HomeAdapter.kt
67-
68-            // Keep this card visible while running so its main button can stop Shizuku.
69-            if (running || wirelessAdbAvailable) {
70-                addItem(
71-                    StartWirelessAdbViewHolder.CREATOR,
72:                    WirelessAdbUiState(running, AdbPairingState.isPaired()),
73-                    ID_START_WADB
74-                )
75-            }
76-
77-            if (!running) {

manager/src/main/java/moe/shizuku/manager/adb/AdbPairingState.kt
5-/**
6- * UI-only pairing indicator. Does not modify ADB keys or system authorization.
7- */
8-object AdbPairingState {
9-
10:    const val KEY_PAIRED = "adb_pairing_visual_paired"
11-
12:    fun isPaired(): Boolean =
13:        ShizukuSettings.getPreferences().getBoolean(KEY_PAIRED, false)
14-
15:    fun setPaired(paired: Boolean) {
16-        ShizukuSettings.getPreferences()
17-            .edit()
18:            .putBoolean(KEY_PAIRED, paired)
19-            .apply()
20-    }
21-}

manager/src/main/res/values-zh-rCN/strings.xml
52-    <string name="settings_translation_contributors">翻译贡献者</string>
53-    <string name="translation_contributors"/>
54-    <string name="settings_translation">参与翻译</string>
55-    <string name="settings_translation_summary">帮助我们将 %s 翻译至您的语言</string>
56-    <string name="dialog_adb_port">端口号</string>
57:    <string name="adb_pairing">配对</string>
58:    <string name="dialog_adb_pairing_title">与设备配对</string>
59:    <string name="dialog_adb_pairing_paring_code">配对码</string>
60-    <string name="starter">启动程序</string>
61-    <string name="dialog_adb_invalid_port">端口号是一个 1 至 65535 的整数。</string>
62-    <string name="home_wireless_adb_title"><![CDATA[通过无线调试启动]]></string>
63-    <string name="home_wireless_adb_description"><![CDATA[在 Android 11 或更高版本上，您可以直接从您的设备启用无线调试并启动 Shizuku，无需连接到计算机。<p>请先查看分步骤指南。]]></string>
64-    <string name="action_stop">停止 Shizuku</string>
65-    <string name="dialog_stop_message">Shizuku 服务将被停止。</string>
66-    <string name="paring_code_is_wrong">配对码错误。</string>
67-    <string name="cannot_connect_port">无法连接至无线调试服务。</string>
68:    <string name="adb_pairing_requires_multi_window">请先进入分屏（多窗口）模式。</string>
69-    <string name="adb_error_key_store">无法为无线调试生成密钥。\n这可能是因为此设备上的 KeyStore 机制已损坏。</string>
70:    <string name="adb_pair_required">请先进行配对步骤。</string>
71:    <string name="adb_pairing_requires_multi_window_reason">系统要求配对对话框始终可见，使用分屏模式是使此应用和系统对话框同时可见的唯一方法。</string>
72-    <string name="dialog_adb_discovery">正在搜索无线调试服务</string>
73-    <string name="dialog_adb_discovery_message">请在“开发者选项”中启用“无线调试”功能。当网络变化时“无线调试”会被自动禁用。
74-\n
75-\n注意：请不要禁用“开发者选项”或“USB 调试”，否则 Shizuku 会被停止。</string>
76-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">如果一直搜索，请尝试禁用并启用“无线调试”。</string>
77:    <string name="dialog_adb_pairing_discovery">正在搜索配对服务</string>
78-    <string name="dialog_wireless_adb_not_enabled">无线调试未启用。
79-\n请注意，在 Android 11 之前，要启用无线调试必须连接电脑。</string>
80:    <string name="dialog_adb_pairing_message">请跟随下面的步骤开始配对：“开发者选项” - “无线调试” - “使用配对码配对设备”。
81-\n
82-\n配对过程开始后，您将能够输入配对码。</string>
83-    <string name="development_settings">开发者选项</string>
84-    <string name="home_root_description_sui"><![CDATA[如果您正在使用 Magisk，可以尝试 %1$s。对于 root 用户，它将最终取代 Shizuku。注意，已有的应用需要一点点修改来使用 %2$s。]]></string>
85-    <string name="settings_start_on_boot_summary">对于已 root 设备，Shizuku 可以开机启动</string>
--
98-    <string name="terminal_tutorial_3_description">一些技巧：将执行权限授予 %1$s 并将其添加到 %2$s，您将可以直接使用 %1$s。</string>
99-    <string name="rish_description"><![CDATA[
100-通过 %1$s，您可以在任何终端应用中连接到由 Shizuku 运行的 shell 并与之交互。
101-<p>有关 %1$s 的具体使用方式，点按以阅读文档。
102-]]></string>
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
118-    <string name="notification_settings">通知设置</string>
119:    <string name="adb_pairing_tutorial_content_miui">MIUI 用户可能需要在系统设置中从“通知管理”-“通知显示设置”将通知样式切换为“原生样式”。</string>
120:    <string name="adb_pairing_tutorial_content_miui_2">否则，您可能会无法从通知输入配对码。</string>
121:    <string name="adb_pairing_tutorial_content_notification">一条来自 Shizuku 的通知将帮助您完成配对。</string>
122:    <string name="adb_pairing_tutorial_content_left_is_clickable">请注意，“无线调试”选项的左侧是可点击的，点按它将打开一个新的页面。仅打开右侧的开关是错误的。</string>
123-    <string name="home_wireless_adb_description_pre_11"><![CDATA[在 Android 11 之前，需要连接到计算机才能启用无线调试。]]></string>
124-    <string name="home_wireless_adb_view_guide_button">分步骤指南</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要访问本地网络。它由网络权限控制。</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系统（例如 MIUI）不允许应用在不可见时访问网络，即使应用已按标准使用前台服务。请在此类系统上为 Shizuku 禁用电池优化功能。</string>
127-    <string name="settings_use_system_color">使用系统主题颜色</string>
128-    <string name="home_app_management_empty">已请求或声明 Shizuku 的应用程序将显示在此处。</string>
129-    <string name="home_adb_is_limited_title">您需要进行额外的步骤</string>
130-    <string name="home_adb_is_limited_description">您的设备制造商限制了 adb 的权限，使用 Shizuku 的应用无法正常工作。\n\n通常，在“开发者选项”中调整一些选项即可解除此限制。请阅读帮助来了解具体的操作方式。\n\n您可能需要重新启动 Shizuku 以使操作生效。</string>
131-</resources>

manager/src/main/res/values-pt/strings.xml
17-    <string name="grant_dialog_button_deny">Negar</string>
18-    <string name="grant_dialog_button_allow_always">Permitir o tempo todo</string>
19-    <string name="permission_warning_template">Permitir <b>%1$s</b> a %2$s\?</string>
20-    <string name="permission_description">Permita que o aplicativo use o Shizuku.</string>
21-    <string name="permission_label">Acessar Shizuku</string>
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
32-    <string name="notification_working">Trabalhando…</string>
33-    <string name="notification_service_start_no_root">Falha ao solicitar permissão de root.</string>
34-    <string name="notification_service_start_failed">Falha ao iniciar o serviço Shizuku.</string>
35-    <string name="notification_service_starting">O serviço de Shizuku está começando…</string>
36-    <string name="notification_channel_service_status">Status de início do serviço</string>
--
74-    <string name="home_root_button_restart">Reiniciar</string>
75-    <string name="home_root_button_start">Iniciar</string>
76-    <string name="home_root_description_sui">Se você estiver usando Magisk, você pode tentar %1$s. Para usuários root, ele substituirá o Shizuku. Observe que os aplicativos existentes precisam mudar um pouco para usar %2$s.</string>
77-    <string name="home_root_description">Além disso, o Shizuku pode ser iniciado automaticamente na inicialização. Caso contrário, verifique se o seu sistema ou ferramentas de terceiros restringiram o Shizuku.&lt;br&gt;Você pode consultar %s.</string>
78-    <string name="home_root_title">Iniciar (para dispositivos com root)</string>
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
90-    <string name="notification_settings">Opções de notificação</string>
91-    <string name="development_settings">Opções do desenvolvedor</string>
92:    <string name="adb_pair_required">Por favor, passe primeiro pela etapa de emparelhamento.</string>
93-    <string name="adb_error_key_store">Não é possível gerar a chave para depuração sem fio.
94-\nIsso pode ser porque o mecanismo KeyStore deste dispositivo está quebrado.</string>
95:    <string name="adb_pairing_requires_multi_window_reason">O sistema requer a caixa de diálogo de emparelhamento sempre visível, usando o modo de tela dividida é a única maneira de deixar este aplicativo e a caixa de diálogo do sistema visíveis ao mesmo tempo.</string>
96:    <string name="adb_pairing_requires_multi_window">Por favor, entre primeiro no modo de tela dividida (várias janelas).</string>
97:    <string name="dialog_adb_pairing_message">Inicie o emparelhamento seguindo as seguintes etapas: \"Opções do desenvolvedor\" - \"Depuração sem fio\" - \"Emparelhando o dispositivo usando o código de emparelhamento\".
98-\n
99-\nApós o início do processo de emparelhamento, você poderá inserir o código de emparelhamento.</string>
100-    <string name="dialog_wireless_adb_not_enabled">A depuração sem fio não está habilitada.
101-\nObserve que, antes do Android 11, para habilitar a depuração sem fio, a conexão com o computador é obrigatória.</string>
102-    <string name="cannot_connect_port">Não é possível conectar ao serviço de depuração sem fio.</string>
103-    <string name="paring_code_is_wrong">O código de emparelhamento está errado.</string>
104:    <string name="dialog_adb_pairing_paring_code">Código de pareamento</string>
105:    <string name="dialog_adb_pairing_discovery">Procurando serviço de pareamento</string>
106:    <string name="dialog_adb_pairing_title">Emparelhar com dispositivo</string>
107:    <string name="adb_pairing">Emparelhamento</string>
108-    <string name="dialog_adb_invalid_port">Porta é um número inteiro que varia de 1 a 65535.</string>
109-    <string name="dialog_adb_port">Porta</string>
110-    <string name="dialog_adb_discovery_message">Ative \"Depuração sem fio\" em \"Opções do desenvolvedor\". A \"depuração sem fio\" é desabilitada automaticamente quando a rede muda.
111-\n
112-\nObserve que não desative \"Opções do desenvolvedor\" ou \"Depuração USB\" ou Shizuku será parado.</string>

manager/src/main/res/values-ko/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3:    <string name="dialog_adb_pairing_message">\"개발자 옵션\" - \"무선 디버깅\" - \"페어링 코드로 기기 페어링\" 순으로 페어링을 시작해주세요.
4-\n
5-\n페어링이 시작되면, 페어링 코드를 입력할 수 있습니다.</string>
6:    <string name="adb_pairing_requires_multi_window_reason">시스템에서 페어링 대화 상자를 항상 표시하도록 해야합니다. 화면 분할을 사용하는 것이 앱과 시스템 대화 상자를 동시에 표시할 수 있는 유일한 방법입니다.</string>
7-    <string name="home_status_service_not_running">%1$s가 실행 중이 아닙니다</string>
8-    <string name="translation_contributors">&lt;a href=https://github.com/Kimjio&gt;Kimjio&lt;/a&gt;</string>
9-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* 몇 가지 다른 참고 사항이 있으므로, 도움말을 먼저 확인하세요.</string>
10-    <string name="home_adb_button_view_help">도움말 읽기</string>
11-    <string name="home_adb_button_view_command">명령어 보기</string>
12-    <string name="home_adb_dialog_view_command_copy_button">복사</string>
13-    <string name="home_adb_dialog_view_command_button_send">보내기</string>
14-    <string name="home_wireless_adb_title">무선 디버깅으로 시작</string>
15-    <string name="dialog_adb_discovery">무선 디버깅 서비스 검색 중</string>
16:    <string name="adb_pairing_requires_multi_window">먼저 화면 분할 (멀티 윈도우) 모드로 진입하세요.</string>
17-    <string name="adb_error_key_store">무선 디버깅을 위한 키를 생성할 수 없습니다.
18-\n기기의 KeyStore 메커니즘 손상이 원인일 수 있습니다.</string>
19-    <string name="dialog_adb_port">포트 번호</string>
20-    <string name="dialog_adb_invalid_port">포트 번호는 1에서 65535 사이의 정수입니다.</string>
21:    <string name="adb_pairing">페어링</string>
22:    <string name="dialog_adb_pairing_title">기기와 페어링</string>
23:    <string name="dialog_adb_pairing_paring_code">페어링 코드</string>
24-    <string name="paring_code_is_wrong">페어링 코드가 올바르지 않습니다.</string>
25-    <string name="cannot_connect_port">무선 디버깅 서비스에 연결할 수 없습니다.</string>
26:    <string name="dialog_adb_pairing_discovery">페어링 서비스 검색 중</string>
27:    <string name="adb_pair_required">페어링 단계를 먼저 진행하세요.</string>
28-    <string name="development_settings">개발자 옵션</string>
29-    <string name="home_root_title">시작 (루팅된 기기용)</string>
30-    <string name="home_root_description">Shizuku는 부팅 시 자동으로 시작됩니다. 그렇지 않을 경우, 시스템 또는 제 3자 도구에서 Shizuku를 제한하고 있는지 확인하세요.&lt;br&gt;%s를 참조할 수 있습니다.</string>
31-    <string name="home_root_button_start">시작</string>
32-    <string name="home_root_button_restart">재시작</string>
--
83-    <string name="dialog_legacy_not_support_message">구형 Shizuku는 2019년 3월에 지원이 중단되었습니다. 또한, 구형 Shizuku는 새로운 안드로이드 시스템에서 동작하지 않습니다.&lt;p&gt;&lt;b&gt;%1$s&lt;/b&gt; 개발자에게 업데이트를 문의하세요.</string>
84-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt;가 최신 Shizuku를 지원하지만, 구형 Shizuku를 요청하고 있습니다. Shizuku가 실행 중이지 않아서 발생할 수 있으니 Shizuku 앱에서 확인하세요.&lt;p&gt;구형 Shizuku는 2019년 3월 부터 지원이 중단되었습니다.</string>
85-    <string name="grant_dialog_button_allow_always">항상 허용</string>
86-    <string name="grant_dialog_button_deny">거부</string>
87-    <string name="permission_warning_template"><b>%1$s</b>을(를) %2$s에 허용하시겠습니까\?</string>
88:    <string name="adb_pairing_tutorial_content_notification">Shizuku의 알림이 페어링을 완료하는 데 도움이 될 수도 있습니다.</string>
89:    <string name="adb_pairing_tutorial_content_enter_pairing_code">알림에 코드를 입력하면 페어링이 완료됩니다.</string>
90:    <string name="adb_pairing_tutorial_content_miui">MIUI 사용자는 시스템 설정의 \"알림\" - \"알림 창\"에서 알림 스타일을 \"Android\"로 전환해야 합니다.</string>
91:    <string name="adb_pairing_tutorial_content_miui_2">그렇지 않으면 알림에서 페어링 코드를 입력하지 못할 수 있습니다.</string>
92-    <string name="terminal_tutorial_1_description">선택한 폴더에 같은 이름의 파일이 있으면 삭제됩니다.
93-\n
94-\n내보내기 기능은 SAF(Storage Access Framework)를 사용합니다. MIUI가 SAF의 기능을 중단시키는 것으로 보고되었습니다. MIUI를 사용하는 경우 Shizuku의 apk에서 파일을 추출하거나 GitHub에서 다운로드해야 할 수 있습니다.</string>
95-    <string name="terminal_export_files">파일 내보내기</string>
96:    <string name="notification_adb_pairing_searching_for_service_title">페어링 서비스 검색중</string>
97:    <string name="notification_adb_pairing_failed_title">페어링 실패</string>
98-    <string name="permission_description">앱이 Shizuku를 사용하도록 허용합니다.</string>
99-    <string name="terminal_tutorial_2_description">예를 들어, %1$s에서 Shizuku를 사용하려면 %2$s를 %3$s로 바꿔야 합니다(%4$s는 %1$s의 패키지 이름입니다).</string>
100-    <string name="rish_description">%1$s를 사용하면 모든 터미널 앱에서 Shizuku가 실행하는 셸에 연결하고 상호 작용할 수 있습니다. &lt;p&gt;자세한 사용법 %1$s에 대해 문서를 보려면 탭하세요.</string>
101-    <string name="terminal_tutorial_2">그런 다음 텍스트 편집기를 사용하여 %1$s을 열고 편집하십시오.</string>
102-    <string name="terminal_tutorial_3">마지막으로 터미널 앱이 액세스할 수 있는 위치로 파일을 이동하면 %1$s를 사용하여 Shizuku를 통해 명령을 실행할 수 있습니다.</string>
103-    <string name="terminal_tutorial_3_description">몇 가지 팁: %1$s에 실행 권한을 부여하고 %2$s에 추가하면 %1$s를 직접 사용할 수 있습니다.</string>
104:    <string name="notification_channel_adb_pairing">무선 디버깅 페어링</string>
105:    <string name="notification_adb_pairing_input_paring_code">페어링 코드 입력</string>
106:    <string name="adb_pairing_tutorial_title">기기와 Shizuku 페어링</string>
107:    <string name="notification_adb_pairing_working_title">페어링 진행 중</string>
108:    <string name="notification_adb_pairing_succeed_title">페어링 성공</string>
109:    <string name="notification_adb_pairing_succeed_text">지금 Shizuku 서비스를 시작할 수 있습니다.</string>
110:    <string name="adb_pairing_tutorial_content_steps">\"개발자 옵션\" - \"무선 디버깅\"을 선택합니다. \"페어링 코드로 장치 페어링\"을 탭하면 6자리 코드가 표시됩니다.</string>
111-    <string name="home_wireless_adb_description">Android 11 또는 그 이상 버전에서는 컴퓨터에 연결하지 않아도 무선 디버깅을 활성화하하여 기기에서 직접 Shizuku를 시작할 수 있습니다.&lt;p&gt;단계별 가이드를 먼저 확인하세요.</string>
112-    <string name="home_wireless_adb_description_pre_11">Android 11 이전에서는 무선 디버깅을 활성화하기 위해 컴퓨터에 연결해야 합니다.</string>
113-    <string name="home_wireless_adb_view_guide_button">단계별 가이드</string>
114:    <string name="adb_pairing_tutorial_content_finish">Shizuku로 돌아가서 Shizuku를 시작하세요.</string>
115:    <string name="notification_adb_pairing_service_found_title">페어링 서비스를 찾았습니다</string>
116:    <string name="notification_adb_pairing_stop_searching">검색 중지</string>
117:    <string name="notification_adb_pairing_retry">재시도</string>
118-    <string name="notification_settings">알림 옵션</string>
119:    <string name="adb_pairing_tutorial_content_notification_blocked">페어링 프로세스에서는 Shizuku의 알림과 상호 작용해야 합니다. Shizuku가 알림을 게시하도록 허용하십시오.</string>
120-    <string name="home_root_description_sui">Magisk를 사용하는 경우 %1$s 을 사용해 볼 수 있습니다. 루팅 사용자의 경우 결국 Shizuku를 대체하게 됩니다. %2$s를 사용하려면 기존 어플리케이션을 약간 변경해야 합니다.</string>
121-    <string name="home_terminal_title">터미널에서 Shizuku 사용</string>
122-    <string name="home_terminal_description">좋아하는 터미널 앱에서 Shizuku를 통해 명령 실행</string>
123-    <string name="terminal_tutorial_1">먼저 원하는 곳으로 파일을 내보냅니다. %1$s 및 %2$s의 두 파일을 찾을 수 있습니다.</string>
124:    <string name="adb_pairing_tutorial_content_left_is_clickable">\"무선 디버깅\" 옵션의 왼쪽 부분을 클릭할 수 있으며, 탭하면 새 페이지가 열립니다. 오른쪽의 스위치를 켜는 것만으로는 올바르지 않습니다.</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku는 로컬 네트워크에 액세스해야 합니다. 네트워크 권한에 의해 제어됩니다.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">일부 시스템(예: MIUI)은 앱이 포그라운드 서비스를 표준으로 사용하더라도 앱이 보이지 않을 때 네트워크에 액세스하는 것을 허용하지 않습니다. 이러한 시스템에서 Shizuku의 배터리 최적화 기능을 비활성화하세요.</string>
127-    <string name="home_adb_is_limited_description">디바이스 제조업체에서 ADB 권한을 제한하여 Shizuku를 사용하는 앱이 제대로 작동하지 않습니다.
128-\n
129-\n일반적으로 \'개발자 옵션\'에서 일부 옵션을 조정하여 이 제한을 해제할 수 있습니다. 자세한 방법은 도움말을 참조하세요.
130-\n
131-\n작업을 적용하려면 Shizuku를 다시 시작해야 할 수도 있습니다.</string>

manager/src/main/res/values-es/strings.xml
14-    <string name="home_adb_dialog_view_command_copy_button">Copiar</string>
15-    <string name="home_adb_dialog_view_command_button_send">Enviar</string>
16-    <string name="home_wireless_adb_title">Iniciar vía Depuración inalámbrica</string>
17-    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
19:    <string name="adb_pairing">Vinculando</string>
20:    <string name="adb_paired">Vinculado</string>
21-    <string name="adb_unpair">Desvincular</string>
22-    <string name="home_root_title">Iniciar (dispositivo rooteado)</string>
23-    <string name="home_root_description_sui">Si esta usando Magisk, puedes probar %1$s. Para usuarios de root, esto eventualmente reemplazará Shizuku. Nota, aplicaciones existentes necesitan cambiar un poco para usar %2$s.</string>
24-    <string name="home_root_button_start">Iniciar</string>
25-    <string name="home_wireless_adb_button_stop">Detener</string>
--
35-\n
36-\nTal vez necesite reiniciar Shizuku para que la operación surta efecto.</string>
37-    <string name="home_terminal_title">Usar Shizuku en la consola de comandos</string>
38-    <string name="home_terminal_description">Ejecute comandos atravez de Shizuku en las aplicaciones de terminal que mas le gusten</string>
39-    <string name="home_adb_is_limited_title">Necesitas dar un paso más</string>
40:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
41:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
42:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
43-    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
44-    <string name="cannot_connect_port">No se pudo conectar al servicio de depuración inalámbrica.</string>
45:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
46:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
47-    <string name="adb_error_key_store">No fue posible generar la clave de la depuración inalámbrica.
48-\nEsto podría ser a causa de que el mecanismo de almacenamiento de claves (KeyStore) de este dispositivo este roto.</string>
49:    <string name="adb_pair_required">Por favor, ve al paso de emparejamiento primero.</string>
50-    <string name="development_settings">Opciones para desarrolladores</string>
51-    <string name="notification_settings">Opciones de notificación</string>
52:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
53:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
54:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
55:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
56:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
57:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
58:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
59-    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
60-    <string name="dialog_adb_discovery_message">Por favor activa \"Depuración inalámbrica\" en \"Opciones de Desarrollador\". \" Depuración inalámbrica\" se desactiva automáticamente cuando la red cambia.
61-\n
62-\nNota, no deshabilite las \"Opciones de Desarrollador\" o \"Depuración USB\", de lo contrario, Shizuku se detendrá.</string>
63-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Por favor, intente deshabilitar y volver a habilitar \"Depuración inalámbrica\" si es que no deja de seguir en búsqueda.</string>
64-    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
65-\nNota, versiones anteriores a Android 11, para habilitar depuración inalámbrica, la conexión a una computadora es requerida.</string>
66:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
67-\n
68-\nDespués de que el proceso de vinculación empiece, usted podrá introducir el código de sincronización\".</string>
69:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
70:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
71:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
72:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
73-    <string name="home_root_description">Además, Shizuku puede iniciarse automáticamente al arrancar el sistema. Si no es así, por favor compruebe si su sistema o si herramientas de terceros no han restringido Shizuku. &lt;br&gt;Puede consultar en %s.</string>
74-    <string name="home_learn_more_title">Aprenda sobre Shizuku</string>
75-    <string name="app_management_dialog_adb_is_limited_title">El permiso de ADB es limitado</string>
76-    <string name="settings_translation">Participar en la traducción</string>
77-    <string name="settings_translation_contributors">Colaboradores de la traducción</string>
--
95-    <string name="grant_dialog_button_deny">Denegar</string>
96-    <string name="grant_dialog_button_allow_always">Permitir siempre</string>
97-    <string name="permission_warning_template">Permitir <b>%1$s</b> en %2$s\?</string>
98-    <string name="permission_description">Permitir que la aplicación use Shizuku.</string>
99-    <string name="permission_label">acceso Shizuku</string>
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
110-    <string name="notification_working">En proceso…</string>
111-    <string name="notification_service_start_no_root">Fallo al pedir permisos root.</string>
112-    <string name="notification_service_start_failed">El inicio del servicio Shizuku a fallado.</string>
113-    <string name="notification_service_starting">El servicio Shizuku está iniciandose…</string>
114-    <string name="notification_channel_service_status">Estado de inicio del servicio</string>
--
149-    <string name="experimental_network_start_unexpected_error">Error inesperado: %1$s</string>
150-    <string name="home_stop_title">Shizuku está en ejecución</string>
151-    <string name="home_stop_description">El servicio Shizuku está activo. Puedes detenerlo aquí.</string>
152-    <string name="home_stop_button">Detener Shizuku</string>
153-
154:    <string name="adb_pair">Vincular</string>
155:    <string name="dialog_adb_pairing_failed">No se pudo completar el emparejamiento. Comprueba el código e inténtalo de nuevo.</string>
156:    <string name="adb_pairing_accessibility_label">Captura del código de emparejamiento ADB</string>
157:    <string name="adb_pairing_accessibility_description">Lee el código temporal de emparejamiento de depuración inalámbrica cuando se muestra el diálogo del sistema.</string>
158-</resources>

manager/src/main/res/xml/adb_pairing_accessibility.xml
5-    android:packageNames="com.android.settings"
6-    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
7-    android:accessibilityFeedbackType="feedbackGeneric"
8-    android:notificationTimeout="100"
9-    android:canRetrieveWindowContent="true"
10:    android:description="@string/adb_pairing_accessibility_description" />

manager/src/main/res/values-zh-rTW/strings.xml
55-    <string name="settings_translation">參與翻譯</string>
56-    <string name="settings_translation_summary">協助我們將 %s 翻譯至您的語言</string>
57-    <string name="dialog_stop_message">Shizuku 服務將被停止。</string>
58-    <string name="dialog_adb_port">通訊埠</string>
59-    <string name="dialog_adb_invalid_port">通訊埠是一個 1 至 65535 的整數。</string>
60:    <string name="dialog_adb_pairing_paring_code">配對碼</string>
61-    <string name="home_wireless_adb_title">透過無線偵錯啟動</string>
62-    <string name="home_wireless_adb_description">在 Android 11 或更高版本上，您可以直接從您的裝置啟用無線偵錯並啟動 Shizuku，無須與電腦連線。&lt;p&gt;請先檢視分步驟指南。</string>
63:    <string name="dialog_adb_pairing_title">與裝置配對</string>
64-    <string name="paring_code_is_wrong">配對碼錯誤。</string>
65-    <string name="cannot_connect_port">無法連線至無線偵錯服務。</string>
66:    <string name="adb_pairing_requires_multi_window">請先進入「分割畫面」(多視窗) 模式。</string>
67-    <string name="adb_error_key_store">無法為無線偵錯產生金鑰。
68-\n這可能是因為此裝置上的 KeyStore 機制已損壞。</string>
69:    <string name="adb_pair_required">請先進行配對步驟。</string>
70-    <string name="action_stop">停止 Shizuku</string>
71:    <string name="adb_pairing">配對</string>
72-    <string name="starter">啟動器</string>
73-    <string name="dialog_adb_discovery">正在尋找無線偵錯服務</string>
74:    <string name="dialog_adb_pairing_discovery">正在尋找配對服務</string>
75-    <string name="dialog_adb_discovery_message">請在「開發人員選項」中啟用「無線偵錯」功能。在切換網路時，「無線偵錯」會自動停用。
76-\n
77-\n注意：請不要停用「開發人員選項」或「USB 偵錯」，否則 Shizuku 會被停止。</string>
78-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">如果一直搜尋，請嘗試停用並啟用「無線偵錯」。</string>
79-    <string name="dialog_wireless_adb_not_enabled">無線偵錯未啟用。
80-\n請注意，在 Android 11 之前，要啟用無線偵錯必須先與電腦連線。</string>
81:    <string name="dialog_adb_pairing_message">請跟隨下面的步驟開始配對：「開發人員選項」 - 「無線偵錯」- 「使用配對碼配對裝置」。
82-\n
83-\n配對過程開始後，您將能夠輸入配對碼。</string>
84:    <string name="adb_pairing_requires_multi_window_reason">系統要求配對對話方塊始終可見，使用「分割畫面」模式是使此應用程式和系統對話方塊同時可見的唯一方法。</string>
85-    <string name="development_settings">開發人員選項</string>
86-    <string name="home_root_description_sui">如果您正在使用 Magisk，可以嘗試 %1$s。對於 Root 使用者，它將最終取代 Shizuku。注意，已有的應用程式需要一點點修改來使用 %2$s。</string>
87-    <string name="settings_start_on_boot_summary">對於已 Root 裝置，Shizuku 可以在開機時自動啟動</string>
88-    <string name="settings_start_on_boot">在開機時啟動 (Root)</string>
89-    <string name="grant_dialog_button_allow_always">一律允許</string>
--
99-    <string name="terminal_tutorial_2">然後，使用任意文字編輯器開啟並編輯 %1$s。</string>
100-    <string name="terminal_tutorial_2_description">例如，如果要在 %1$s 中使用 Shizuku，則應將 %2$s 取代為 %3$s (%4$s 是 %1$s 的套件名稱)。</string>
101-    <string name="terminal_tutorial_3">最後，將檔案移至終端機應用程式可以存取的位置，您便可使用 %1$s 來透過 Shizuku 執行命令。</string>
102-    <string name="terminal_tutorial_3_description">一些技巧：將執行權限授予 %1$s 並將其新增到 %2$s，您就能直接使用 %1$s。</string>
103-    <string name="rish_description">透過 %1$s，您可以在任何終端機應用程式中連線到由 Shizuku 執行的 shell 並與之互動。 &lt;p&gt;有關 %1$s 的具體使用方式，請輕觸以檢視文件。</string>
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
118-    <string name="notification_settings">通知設定</string>
119:    <string name="adb_pairing_tutorial_content_miui">MIUI 使用者可能需要在系統設定中從「通知管理」-「通知顯示設定」將通知樣式切換為「原生樣式」。</string>
120:    <string name="adb_pairing_tutorial_content_miui_2">否則，您可能會無法從通知輸入配對碼。</string>
121:    <string name="adb_pairing_tutorial_content_notification">一則來自 Shizuku 的通知將協助您完成配對。</string>
122:    <string name="adb_pairing_tutorial_content_left_is_clickable">請注意，「無線偵錯」選項的左側是可點選的，輕觸它將開啟一個新的頁面。僅開啟右側的開關是錯誤的。</string>
123-    <string name="home_wireless_adb_description_pre_11">在 Android 11 之前，必須與電腦連線才能啟用無線偵錯。</string>
124-    <string name="home_wireless_adb_view_guide_button">分步驟指南</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku 需要存取本機網路。它由網路權限控制。</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">某些系統 (例如 MIUI) 不允許應用程式在不可見時存取網路，即使應用程式已按標準使用前景服務。請在此類系統上為 Shizuku 停用電池效能最佳化功能。</string>
127-    <string name="settings_use_system_color">使用系統主題色彩</string>
128:    <string name="adb_pairing_tutorial_content_finish">回到 Shizuku 並啟動 Shizuku。</string>
129-    <string name="home_app_management_empty">已要求或宣告 Shizuku 的應用程式將顯示在此處。</string>
130-    <string name="home_adb_is_limited_title">您需要進行額外的步驟</string>
131-    <string name="home_adb_is_limited_description">您的裝置製造商限制了 ADB 的權限，使用 Shizuku 的應用程式無法正常運作。
132-\n
133-\n通常，在「開發人員選項」中調整一些選項即可解除此限制。請閱讀說明來瞭解具體的作業方式。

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

manager/src/main/res/values-el/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="cannot_connect_port">Δεν είναι δυνατή η σύνδεση με την υπηρεσία ασύρματου εντοπισμού σφαλμάτων.</string>
4-    <string name="paring_code_is_wrong">Ο κωδικός σύζευξης είναι εσφαλμένος.</string>
5:    <string name="dialog_adb_pairing_paring_code">Κωδικός σύζευξης</string>
6:    <string name="dialog_adb_pairing_discovery">Αναζήτηση για υπηρεσία σύζευξης</string>
7:    <string name="dialog_adb_pairing_title">Σύζευξη με συσκευή</string>
8:    <string name="adb_pairing">Σύζευξη</string>
9-    <string name="dialog_adb_invalid_port">Η θύρα είναι ένας ακέραιος αριθμός μεταξύ 1 και 65535.</string>
10-    <string name="dialog_adb_discovery">Αναζήτηση για υπηρεσία ασύρματου εντοπισμού σφαλμάτων</string>
11-    <string name="home_wireless_adb_view_guide_button">Αναλυτικός οδηγός</string>
12-    <string name="home_wireless_adb_description_pre_11">Πριν από το Android 11, είναι απαραίτητη η σύνδεση με έναν υπολογιστή για την ενεργοποίηση του ασύρματου εντοπισμού σφαλμάτων.</string>
13-    <string name="home_adb_button_view_command">Προβολή εντολής</string>

manager/src/main/res/layout/home_start_wireless_adb.xml
46-        app:icon="@drawable/ic_outline_open_in_new_24" />
47-
48-    <com.google.android.material.button.MaterialButton
49-        android:id="@android:id/button2"
50-        style="@style/CardButton"
51:        android:text="@string/adb_pair"
52-        app:icon="@drawable/ic_baseline_link_24" />
53-
54-    <com.google.android.material.button.MaterialButton
55-        android:id="@android:id/button1"
56-        style="@style/CardButton"

manager/src/main/res/values-ru/strings.xml
46-    <string name="home_root_button_restart">Перезапустить</string>
47-    <string name="home_root_button_start">Запустить</string>
48-    <string name="home_root_description">В дополнение, Shizuku может запускаться сразу после загрузки системы. Если этого не происходит, проверьте, нет ли ограничений со стороны вашей системы или сторонних инструментов.&lt;br&gt;Вы можете обратиться в %s.</string>
49-    <string name="home_root_title">Запуск (для устройств с root правами)</string>
50-    <string name="development_settings">Параметры разработчика</string>
51:    <string name="adb_pair_required">Пожалуйста, сперва пройдите процедуру сопряжения.</string>
52-    <string name="adb_error_key_store">Не удалось сгенерировать ключ для отладки по Wi-Fi.
53-\nВозможно, что механизм KeyStore у данного устройства нерабочий.</string>
54:    <string name="adb_pairing_requires_multi_window_reason">Системе нужно постоянно видеть диалоговое окно сопряжения, и многооконный режим – это единственный способ вывести на экран и это приложение, и системное окно одновременно.</string>
55:    <string name="adb_pairing_requires_multi_window">Пожалуйста, сначала активируйте режим разделения экрана (многооконный режим).</string>
56:    <string name="dialog_adb_pairing_message">Пожалуйста, для подключения выполните следующие шаги: «Для разработчиков» – «Отладка по Wi-Fi» – «Подключиться к устройству, используя код».
57-\n
58-\nПосле начала процесса вы сможете ввести код подключения.</string>
59-    <string name="dialog_wireless_adb_not_enabled">Отладка по Wi-Fi не включена.
60-\nВнимание: на системах старше Android 11 для включения этой отладки необходимо соединение с компьютером.</string>
61-    <string name="cannot_connect_port">Не удается подключиться к службе отладки по Wi-Fi.</string>
62-    <string name="paring_code_is_wrong">Неверный код сопряжения.</string>
63:    <string name="dialog_adb_pairing_paring_code">Код сопряжения</string>
64:    <string name="dialog_adb_pairing_discovery">Поиск службы соединения</string>
65:    <string name="dialog_adb_pairing_title">Сопряжение с устройством</string>
66:    <string name="adb_pairing">Сопряжение</string>
67-    <string name="dialog_adb_invalid_port">Порт – это целое число в диапазоне от 1 до 65535.</string>
68-    <string name="dialog_adb_port">Порт</string>
69-    <string name="dialog_adb_discovery_message">Пожалуйста, включите пункт «Отладка по Wi-Fi» в меню «Для разработчиков». «Отладка по Wi-Fi» автоматически отключается при изменении сети.
70-\n
71-\nВнимание: не отключайте пункт «Для разработчиков» или «Отладка по USB», иначе Shizuku остановит работу.</string>
--
100-\nДля работы функции экспорта используется SAF (Storage Access Framework). Сообщается, что на MIUI сломаны механизмы SAF, поэтому там может понадобиться вручную извлечь файл из .apk Shizuku или скачать его с GitHub.</string>
101-    <string name="terminal_tutorial_1">Сначала экспортируйте файлы в любое место на свое усмотрение. Там появятся два файла: %1$s и %2$s.</string>
102-    <string name="home_terminal_description">Запуск команд через Shizuku прямиком из любимых приложений-терминалов</string>
103-    <string name="home_terminal_title">Применение Shizuku в эмуляторах терминала</string>
104-    <string name="home_wireless_adb_description">На Android 11 или выше Вы можете включить отладку по Wi-Fi без дополнительного ПО, без подключения к компьютеру. Пожалуйста, сперва просмотрите инструкцию</string>
105:    <string name="adb_pairing_tutorial_content_miui">На оболочке MIUI может потребоваться сменить параметр в пункте системных настроек «Уведомления» – «Стиль уведомлений» на «Android».</string>
106:    <string name="adb_pairing_tutorial_content_steps">Перейдите в «Параметры разработчика» – «Отладка по Wi-Fi». Нажмите на «Сопряжение устройства с помощью кода сопряжения» и увидите шестизначный код.</string>
107:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введите код в уведомление для завершения процедуры сопряжения.</string>
108:    <string name="adb_pairing_tutorial_content_notification">Уведомление от Shizuku поможет завершить процедуру сопряжения.</string>
109-    <string name="rish_description">Посредством %1$s из любого приложения-терминала можно подключаться и взаимодействовать с shell, запущенной Shizuku. &lt;p&gt;Нажмите здесь для просмотра инструкции по работе с %1$s.</string>
110:    <string name="notification_adb_pairing_working_title">Выполняется сопряжение</string>
111:    <string name="notification_adb_pairing_succeed_title">Сопряжение выполнено</string>
112:    <string name="notification_adb_pairing_succeed_text">Теперь можете запустить службу Shizuku.</string>
113:    <string name="notification_adb_pairing_failed_title">Не удалось выполнить сопряжение</string>
114:    <string name="notification_adb_pairing_retry">Повторить попытку</string>
115:    <string name="adb_pairing_tutorial_title">Сопряжение Shizuku с вашим устройством</string>
116-    <string name="home_wireless_adb_description_pre_11">"Для отладки по Wi-Fi в Android до 11 версии  потребуется соединения с компьютером."</string>
117-    <string name="home_wireless_adb_view_guide_button">Пошаговая инструкция</string>
118-    <string name="notification_settings">Настройки уведомлений</string>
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
129-    <string name="settings_use_system_color">Палитра цветов из системы</string>
130:    <string name="adb_pairing_tutorial_content_left_is_clickable">Обратите внимание, что левая часть опции \"Беспроводная отладка\" является кликабельной, нажатие на нее открывает новую страницу. Нажатие только на переключатель (справа) является неправильным.</string>
131-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Попробуй выключить и снова включить \"Отладка по Wi-Fi\", если поиск продолжается.</string>
132-    <string name="home_app_management_empty">Приложения, которые запросили или задекларировали использование Shizuku будут отображаться здесь.</string>
133-    <string name="home_adb_is_limited_description">Производитель вашего устройства ограничил права ADB, приложения использующие Shizuku будут работать не корректно.
134-\n
135-\nОбычно эти ограничения можно снять в настройках для разработчиков. Пожалуйста, прочитай раздел помощи, чтобы узнать как это сделать.

manager/src/main/res/values-th/strings.xml
14-    <string name="grant_dialog_button_deny">ปฏิเสธ</string>
15-    <string name="grant_dialog_button_allow_always">อนุญาตเสมอ</string>
16-    <string name="permission_warning_template">อนุญาต <b>%1$s</b> ให้ %2$s ไหม\?</string>
17-    <string name="permission_description">อนุญาตให้แอปใช้งาน Shizuku</string>
18-    <string name="permission_label">เข้าถึง Shizuku</string>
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
29-    <string name="notification_working">กำลังทำงาน…</string>
30-    <string name="notification_service_start_no_root">ล้มเหลวในการขอการอนุญาตรูท</string>
31-    <string name="notification_service_start_failed">ล้มเหลวในการเริ่มบริการ Shizuku</string>
32-    <string name="notification_service_starting">บริการ Shizuku กำลังเริ่มต้น…</string>
33-    <string name="notification_channel_service_status">สถานะการเริ่มบริการ</string>
--
72-    <string name="home_root_button_restart">เริ่มใหม่</string>
73-    <string name="home_root_button_start">เริ่ม</string>
74-    <string name="home_root_description_sui">หากคุณกำลังใช้ Magisk สามารถลองใช้ %1$s สำหรับผู้ใช้งานรูท จะเป็นตัวที่ใช้แทนที่ Shizuku แต่โปรดทราบว่า แอปพลิเคชันที่มีอยู่จำเป็นต้องเปลี่ยนเล็กน้อยให้ไปใช้ %2$s</string>
75-    <string name="home_root_description">นอกจากนี้ Shizuku ยังสามารถเริ่มอัตโนมัติเมื่ออุปกรณ์ถูกเปิด หากไม่ โปรดตรวจสอบอุปกรณ์หรือเครื่องมือภายนอกที่จำกัดการเข้าถึงของ Shizuku&lt;br&gt;หรือดูตาม %s</string>
76-    <string name="home_root_title">เริ่ม (สำหรับอุปกรณ์ที่รูทแล้ว)</string>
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
88-    <string name="notification_settings">ตัวเลือกการแจ้งเตือน</string>
89-    <string name="development_settings">ตัวเลือกสำหรับนักพัฒนาแอป</string>
90:    <string name="adb_pair_required">โปรดทำขั้นตอนการจับคู่ก่อน</string>
91-    <string name="adb_error_key_store">ไม่สามารถสร้างรหัสเพื่อเชื่อมต่อการแก้ไขข้อบกพร่องผ่าน Wi-Fi
92-\nอาจเป็นเพราะกลไกการจัดเก็บรหัสของอุปกรณ์เสียหาย</string>
93:    <string name="adb_pairing_requires_multi_window_reason">ระบบจำเป็นจะต้องให้มีหน้าต่างรหัสการจับคู่แสดงอยู่ตลอดเวลา ใช้โหมดแนกหน้าจอเป็นหนทางเดียวที่จะปล่อยแอปและหน้าต่างของระบบแสดงพร้อมกันในเวลาเดียวกัน</string>
94:    <string name="adb_pairing_requires_multi_window">โปรดเข้าสู่โหมดแยกหน้าจอ (หลายหน้าต่าง) ก่อน</string>
95-    <string name="paring_code_is_wrong">รหัสการจับคู่ไม่ถูกต้อง</string>
96:    <string name="dialog_adb_pairing_paring_code">รหัสการจับคู่</string>
97:    <string name="dialog_adb_pairing_message">โปรดเริ่มจับคู่ตามขั้นตอนนี้: \"ตัวเลือกสำหรับนักพัฒนาแอป\" - \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" - \"จับคู่อุปกรณ์ด้วยรหัสการจับคู่\"
98-\n
99-\nหลังจากเริ่มกระบวนการจับคู่ จะสามารถป้อนรหัสการจับคู่</string>
100-    <string name="home_wireless_adb_description_pre_11">หาก Android เป็นรุ่นที่เก่ากว่า 11 นั้นจำเป็นต้องเชื่อมต่อกับคอมพิวเตอร์เพื่อเปิดใช้งานการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
101-    <string name="dialog_wireless_adb_not_enabled">การแก้ไขข้อบกพร่องผ่าน Wi-Fi ไม่ถูกเปิดไว้
102-\nหมายเหตุ หาก Android เป็นรุ่นที่เก่ากว่า 11 การจะเปิดการแก้ไขข้อบกพร่องผ่าน Wi-Fi จำเป็นต้องมีการเชื่อมต่อกับคอมพิวเตอร์</string>
103-    <string name="cannot_connect_port">ไม่สามารถเชื่อมต่อกับบริการการแก้ไขข้อบกพร่องผ่าน Wi-Fi</string>
104:    <string name="dialog_adb_pairing_discovery">กำลังค้นหาบริการจับคู่</string>
105:    <string name="dialog_adb_pairing_title">จับคู่กับอุปกรณ์</string>
106:    <string name="adb_pairing">จับคู่</string>
107-    <string name="dialog_adb_invalid_port">พอร์ตคือเลขจำนวนเต็ม ค่าตั้งแต่ 1 ถึง 65535</string>
108-    <string name="dialog_adb_port">พอร์ต</string>
109-    <string name="dialog_adb_discovery_message">โปรดเปิดใช้งาน \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" ใน \"ตัวเลือกสำหรับนักพัฒนาแอป\" \"การแก้ไขข้อบกพร่องผ่าน Wi-Fi\" จะถูกปิดโดยอัตโนมัติเมื่อเปลี่ยนเครือข่าย
110-\n
111-\nหมายเหตุ ห้ามปิดใช้งาน \"ตัวเลือกสำหรับนักพัฒนาแอป\" หรือ \"การแก้ไขข้อบกพร่อง USB\" ไม่เช่นนั้น Shizuku จะหยุดการทำงาน</string>

manager/src/main/res/values-vi/strings.xml
13-    <string name="dialog_adb_discovery_message">Vui lòng bật \"Gỡ lỗi không dây\" trong \"Tùy chọn nhà phát triển\". \"Gỡ lỗi không dây\" tự động bị tắt khi mạng thay đổi.
14-\n
15-\nLưu ý, không vô hiệu hóa \"Tùy chọn nhà phát triển\" hoặc \"Gỡ lỗi USB\", nếu không Shizuku sẽ bị dừng.</string>
16-    <string name="dialog_adb_port">Cổng</string>
17-    <string name="dialog_adb_invalid_port">Cổng là một số nguyên nằm trong khoảng từ 1 đến 65535.</string>
18:    <string name="dialog_adb_pairing_title">Ghép nối với thiết bị</string>
19:    <string name="dialog_adb_pairing_discovery">Đang tìm kiếm dịch vụ ghép nối</string>
20:    <string name="dialog_adb_pairing_paring_code">Mã ghép nối</string>
21:    <string name="adb_pairing">Ghép nối</string>
22:    <string name="adb_pairing_requires_multi_window">Vui lòng vào chế độ chia đôi màn hình (đa cửa sổ) trước.</string>
23:    <string name="adb_pairing_requires_multi_window_reason">Hệ thống yêu cầu hộp thoại ghép nối luôn hiển thị, sử dụng chế độ chia đôi màn hình là cách duy nhất để cho phép ứng dụng này và hộp thoại hệ thống hiển thị cùng một lúc.</string>
24-    <string name="home_root_title">Bắt đầu (cho các thiết bị đã root)</string>
25-    <string name="home_root_button_start">Bắt đầu</string>
26-    <string name="home_root_button_restart">Khởi động lại</string>
27-    <plurals name="home_app_management_authorized_apps_count">
28-        <item quantity="other">Đã ủy quyền %d ứng dụng</item>
29-    </plurals>
30-    <string name="home_app_management_view_authorized_apps">Nhấn để quản lý các ứng dụng được ủy quyền</string>
31-    <string name="home_root_description_sui">Nếu bạn đang sử dụng Magisk, bạn có thể thử %1$s. Đối với người dùng root, nó cuối cùng sẽ thay thế Shizuku. Lưu ý, các ứng dụng hiện có cần thay đổi một chút để sử dụng %2$s.</string>
32-    <string name="adb_error_key_store">Không thể tạo khóa để gỡ lỗi không dây.
33-\nĐiều này có thể do cơ chế KeyStore của thiết bị này bị hỏng.</string>
34:    <string name="adb_pair_required">Vui lòng thực hiện bước ghép nối trước.</string>
35-    <string name="development_settings">Tùy chọn nhà phát triển</string>
36-    <string name="home_app_management_title">Quản lí ứng dụng</string>
37-    <string name="home_learn_more_title">Tìm hiểu Shizuku</string>
38-    <string name="home_learn_more_description">Tìm hiểu cách phát triển với Shizuku hoặc tải ứng dụng bằng Shizuku</string>
39-    <string name="app_management_dialog_adb_is_limited_title">Quyền của adb bị hạn chế</string>
--
87-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;* Có một số cân nhắc khác, vui lòng xác nhận rằng bạn đã đọc phần trợ giúp trước.</string>
88-    <string name="paring_code_is_wrong">Mã ghép nối sai.</string>
89-    <string name="cannot_connect_port">Không thể kết nối với dịch vụ gỡ lỗi không dây.</string>
90-    <string name="dialog_wireless_adb_not_enabled">Gỡ lỗi không dây không được kích hoạt.
91-\nLưu ý, trước Android 11, để kích hoạt tính năng gỡ lỗi không dây, kết nối máy tính là điều bắt buộc.</string>
92:    <string name="dialog_adb_pairing_message">Vui lòng bắt đầu ghép nối theo các bước sau: \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi không dây\" - \"Ghép nối thiết bị bằng mã ghép nối\".
93-\n
94-\nSau khi quá trình ghép nối bắt đầu, bạn sẽ có thể nhập mã ghép nối.</string>
95-    <string name="home_root_description">Ngoài ra, Shizuku có thể được khởi động tự động khi khởi động. Nếu không, vui lòng kiểm tra xem hệ thống của bạn hoặc các công cụ của bên thứ ba có hạn chế Shizuku hay không.&lt;br&gt;Bạn có thể tham khảo %s.</string>
96-    <string name="terminal_tutorial_1_description">Nếu có các tệp trùng tên trong thư mục đã chọn, chúng sẽ bị xóa.
97-\n
98-\nChức năng xuất sử dụng SAF (Khung Truy cập Bộ nhớ). Có báo cáo rằng MIUI phá vỡ các chức năng của SAF. Nếu bạn đang sử dụng MIUI, bạn có thể phải giải nén tệp từ apk của Shizuku hoặc tải xuống từ GitHub.</string>
99-    <string name="app_management_dialog_adb_is_limited_message">Rất có thể nhà sản xuất thiết bị của bạn giới hạn quyền của adb.&lt;p&gt;Có thể có giải pháp cho hệ thống của bạn trong &lt;b&gt;&lt;a href=\"%1$s\"&gt;tài liệu này&lt;/a&gt;&lt;/b&gt;.</string>
100-    <string name="terminal_tutorial_2_description">Ví dụ, nếu bạn muốn sử dụng Shizuku trong %1$s, bạn nên thay thế %2$s bằng %3$s (%4$s là tên gói của %1$s).</string>
101-    <string name="terminal_tutorial_3_description">Một số mẹo: cấp quyền thực thi cho %1$s và thêm quyền đó vào %2$s, bạn sẽ có thể sử dụng %1$s trực tiếp.</string>
102-    <string name="home_wireless_adb_description_pre_11">Trước Android 11, kết nối với máy tính là yêu cầu bắt buộc để bật Gỡ lỗi không dây.</string>
103:    <string name="notification_adb_pairing_stop_searching">Dừng tìm kiếm</string>
104:    <string name="adb_pairing_tutorial_content_miui">Người dùng MIUI có thể cần chuyển kiểu thông báo sang \"Android\" từ \"Thông báo\" - \"Bóng thông báo\" trong cài đặt hệ thống.</string>
105:    <string name="notification_adb_pairing_succeed_text">Bạn có thể khởi động dịch vụ Shizuku ngay bây giờ.</string>
106:    <string name="notification_adb_pairing_failed_title">Ghép nối thất bại</string>
107:    <string name="notification_adb_pairing_retry">Thử lại</string>
108:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Nhập mã vào thông báo để hoàn tất quá trình ghép nối.</string>
109:    <string name="adb_pairing_tutorial_content_notification">Một thông báo từ Shizuku sẽ giúp bạn hoàn thành việc ghép nối.</string>
110:    <string name="adb_pairing_tutorial_content_steps">Nhập \"Tùy chọn nhà phát triển\" - \"Gỡ lỗi qua Wi-Fi\". Nhấn vào \"Ghép nối thiết bị bằng mã ghép nối\", bạn sẽ thấy một mã gồm sáu chữ số.</string>
111:    <string name="adb_pairing_tutorial_title">Ghép nối Shizuku với thiết bị của bạn</string>
112-    <string name="notification_settings">Tùy chọn thông báo</string>
113:    <string name="adb_pairing_tutorial_content_notification_blocked">Quá trình ghép nối cần bạn tương tác với thông báo từ Shizuku. Vui lòng cho phép Shizuku đăng thông báo.</string>
114:    <string name="notification_channel_adb_pairing">Ghép nối gỡ lỗi qua Wi-Fi</string>
115:    <string name="notification_adb_pairing_input_paring_code">Nhập mã ghép nối</string>
116-    <string name="home_wireless_adb_view_guide_button">Hướng dẫn từng bước</string>
117:    <string name="adb_pairing_tutorial_content_finish">Quay lại với Shizuku và khởi động Shizuku.</string>
118:    <string name="notification_adb_pairing_searching_for_service_title">Đang tìm kiếm dịch vụ ghép nối</string>
119:    <string name="notification_adb_pairing_service_found_title">Đã tìm thấy dịch vụ ghép nối</string>
120:    <string name="notification_adb_pairing_working_title">Đang trong quá trình ghép nối</string>
121:    <string name="notification_adb_pairing_succeed_title">Ghép nối thành công</string>
122-    <string name="home_wireless_adb_description">Trên Android 11 trở lên, bạn có thể bật tính năng Gỡ lỗi không dây và khởi động Shizuku trực tiếp từ thiết bị của mình mà không cần kết nối với máy tính.&lt;p&gt;Vui lòng xem hướng dẫn từng bước trước.</string>
123:    <string name="adb_pairing_tutorial_content_miui_2">Nếu không, bạn có thể không nhập được mã ghép nối từ thông báo.</string>
124:    <string name="adb_pairing_tutorial_content_left_is_clickable">Xin lưu ý, phần bên trái của tùy chọn \"Gỡ lỗi không dây\" có thể nhấn được, nhấn vào nó sẽ mở ra một trang mới. Chỉ điều chỉnh công tắc ở bên phải là không chính xác.</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku cần truy cập mạng cục bộ. Nó được kiểm soát bởi sự cho phép của mạng.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Một số hệ thống (chẳng hạn như MIUI) không cho phép ứng dụng truy cập mạng khi chúng không hiển thị, ngay cả khi ứng dụng sử dụng dịch vụ nền trước làm tiêu chuẩn. Vui lòng tắt các tính năng tối ưu hóa pin cho Shizuku trên các hệ thống như vậy.</string>
127-    <string name="settings_use_system_color">Sử dụng màu chủ đề hệ thống</string>
128-    <string name="home_app_management_empty">Các ứng dụng đã yêu cầu hoặc khai báo Shizuku sẽ hiển thị ở đây.</string>
129-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Vui lòng thử tắt và bật \"Gỡ lỗi không dây\" nếu nó tiếp tục tìm kiếm.</string>
130-</resources>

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
52-            android:id="@+id/pairing_code"
53-            style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
54-            android:layout_width="match_parent"
55-            android:layout_height="wrap_content"
56:            android:hint="@string/dialog_adb_pairing_paring_code"
57-            android:visibility="gone"
58-            tools:visibility="visible">
59-
60-            <com.google.android.material.textfield.TextInputEditText
61-                android:layout_width="match_parent"

manager/src/main/res/values-tr/strings.xml
2-<resources>
3-    <string name="dialog_wireless_adb_not_enabled">Kablosuz hata ayıklama etkin değil.
4-\nNot, Android 11’den önce kablosuz hata ayıklamayı etkinleştirmek için bilgisayar bağlantısının şart olduğunu unutmayın.</string>
5-    <string name="cannot_connect_port">Kablosuz hata ayıklama hizmeti bağlanamıyor.</string>
6-    <string name="paring_code_is_wrong">Eşleme kodu yanlış.</string>
7:    <string name="dialog_adb_pairing_paring_code">Eşleşme kodu</string>
8:    <string name="dialog_adb_pairing_discovery">Eşleştirme servisi aranıyor</string>
9:    <string name="dialog_adb_pairing_title">Cihazla eşleş</string>
10:    <string name="adb_pairing">Eşleştiriliyor</string>
11-    <string name="dialog_adb_invalid_port">Port 1 ile 65535 arasında değişen bir tamsayıdır.</string>
12-    <string name="dialog_adb_port">Port</string>
13-    <string name="dialog_adb_discovery_message">Lütfen \"Geliştirici seçenekleri\"nde \"Kablosuz hata ayıklama\"yı etkinleştirin. Ağ değiştiğinde \"kablosuz hata ayıklama\" otomatik olarak devre dışı bırakılır.
14-\n
15-\nNot, \"Geliştirici seçenekleri\" veya \"USB hata ayıklama\" devre dışı bırakmayın, Shizuku durdurulur.</string>
--
34-    <string name="home_root_button_restart">Yeniden başlat</string>
35-    <string name="home_root_button_start">Başlat</string>
36-    <string name="home_root_description">Buna ek olarak, Shizuku otomatik olarak açılışta başlatılabilir. Aksi durumda ise, lütfen sisteminizin veya üçüncü taraf araçlarınızın Shizuku\'yu kısıtlayıp kısıtlamadığını kontrol edin. &lt;br&gt;%s \'ye başvurabilirsiniz.</string>
37-    <string name="home_root_title">Başlat (rootlu cihazlar için)</string>
38-    <string name="development_settings">Geliştirici seçenekleri</string>
39:    <string name="adb_pair_required">Lütfen önce eşleştirme adımını uygulayın.</string>
40-    <string name="adb_error_key_store">Kablosuz hata ayıklama için anahtar üretilemiyor.
41-\nBunun nedeni, bu aygıtın KeyStore mekanizmasının bozuk olması olabilir.</string>
42:    <string name="adb_pairing_requires_multi_window_reason">Sistem, eşleştirme iletişim kutusunun her zaman görünür olmasını zorunda kılıyor; bölünmüş ekran modunu kullanmak, bu uygulamanın ve sistem iletişim kutusunun aynı anda görünür olmasını sağlamanın tek yoludur.</string>
43:    <string name="adb_pairing_requires_multi_window">Lütfen önce bölünmüş ekran (çoklu pencere) moduna girin.</string>
44:    <string name="dialog_adb_pairing_message">Lütfen aşağıdaki adımları izleyerek eşleştirme işlemine başlayın: \"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" - \"Cihazı eşleme kodu kullanarak eşleştir\".
45-\n
46-\nEşleştirme işlemi başladıktan sonra eşleştirme kodunu girebilirsiniz.</string>
47-    <string name="translation_contributors">İlker Binzet (ilker.binzet@gmail.com)
48-\nUmut Songur (umutsongur19@gmail.com)
49-\ncroxz900 (croxz.900@gmail.com)</string>
--
88-    <string name="grant_dialog_button_allow_always">Her zaman izin ver</string>
89-    <string name="grant_dialog_button_deny">Reddet</string>
90-    <string name="permission_warning_template"><b>%1$s</b> uygulamasına %2$s için izin verilsin mi\?</string>
91-    <string name="terminal_tutorial_3_description">Bazı ipuçları: %1$s’e yürütme izni verin ve %2$s’a ekleyin, %1$s’i doğrudan kullanabileceksiniz.</string>
92-    <string name="home_wireless_adb_description">Android 11 ve üzeri sürümlerde, Kablosuz hata ayıklama ve Shizuku\'yu cihazınızdan bir bilgisayara bağlanmadan direkt aktif edebilirsiniz.&lt;p&gt;Lütfen öncelikle adım adım kılavuz\'u inceleyin.</string>
93:    <string name="adb_pairing_tutorial_content_miui">MIUI kullanıcılarının sistem ayarlarında \"Bildirim\" - \"Bildirim gölgesi\"nden bildirim stilini \"Android\" olarak değiştirmeleri gerekebilir.</string>
94-    <string name="home_terminal_title">Shizuku’yu terminal uygulamalarında kullanın</string>
95-    <string name="home_terminal_description">Sevdiğiniz terminal uygulamalarında Shizuku aracılığıyla komutları çalıştırın</string>
96-    <string name="terminal_tutorial_1">İlk olarak, dosyaları istediğiniz yere dışa aktarın. İki dosya bulacaksınız, %1$s ve %2$s.</string>
97-    <string name="terminal_tutorial_1_description">Seçilen klasörde aynı ada sahip dosyalar varsa bunlar silinecektir.
98-\n
99-\nDışa aktarma işlevi SAF’yi (Depolama Erişim Çerçevesi) kullanır. MIUI’ın SAF işlevlerini bozduğu bildirildi. MIUI kullanıyorsanız, dosyayı Shizuku’nun apk’sinden çıkarmanız veya GitHub’dan indirmeniz gerekebilir.</string>
100-    <string name="terminal_export_files">Dosyaları dışa aktar</string>
101:    <string name="adb_pairing_tutorial_content_notification">Shizuku’dan bir bildirim eşleştirmeyi tamamlamanıza yardım edecek.</string>
102:    <string name="adb_pairing_tutorial_content_steps">\"Geliştirici Seçenekleri\" - \"Kablosuz hata ayıklama\" girin. \"Cihazı eşleştirme kodu ile eşleştir\"e dokunun, altı haneli bir kod göreceksiniz.</string>
103:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Eşleştirmeyi tamamlamak için kodu bildirime girin.</string>
104-    <string name="rish_description">%1$s ile herhangi bir terminal uygulamasında Shizuku\'nun shell run\'larına bağlanabilir ve bunlarla etkileşim kurabilirsiniz. &lt;p&gt;%1$s ayrıntılı kullanımı hakkında, belgeyi görüntülemek için dokunun.</string>
105:    <string name="adb_pairing_tutorial_title">Shizuku’yu cihazınızla eşleştirin</string>
106-    <string name="home_root_description_sui">Magisk kullanıyorsanız, %1$s’yi deneyebilirsiniz. Kök kullanıcıları için sonunda Shizuku’nun yerini alacak. %2$s’yi kullanmak için mevcut uygulamaların biraz değişmesi gerektiğini unutmayın.</string>
107-    <string name="notification_settings">Bildirim seçenekleri</string>
108:    <string name="adb_pairing_tutorial_content_notification_blocked">Eşleştirme işlemi, Shizuku\'dan gelen bir bildirimle etkileşim kurmanızı gerektirir. Lütfen Shizuku\'nun bildirim göndermesine izin verin.</string>
109-    <string name="terminal_tutorial_2">Ardından, %1$s’i açıp düzenlemek için herhangi bir metin düzenleyiciyi kullanın.</string>
110-    <string name="terminal_tutorial_2_description">Örneğin, Shizuku\'yu %1$s içinde kullanmak istiyorsanız, %2$s\'yi %3$s ile değiştirmelisiniz (%4$s, %1$s paketinin adıdır).</string>
111-    <string name="terminal_tutorial_3">Son olarak, dosyaları terminal uygulamanızın erişebileceği bir yere taşıyın, Shizuku aracılığıyla komutları çalıştırmak için %1$s kullanabileceksiniz.</string>
112-    <string name="home_wireless_adb_description_pre_11">Android 11 ve önceki sürümlerde, Kablosuz hata ayıklama’yı aktif etmek için bir bilgisayara bağlanmak gereklidir.</string>
113-    <string name="home_wireless_adb_view_guide_button">Adım adım kılavuz</string>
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
125-    <string name="permission_description">Uygulamanın Shizuku’yu kullanmasına izin verin.</string>
126:    <string name="adb_pairing_tutorial_content_miui_2">Aksi takdirde, bildirimden eşleştirme kodunu giremeyebilirsiniz.</string>
127:    <string name="adb_pairing_tutorial_content_network">Shizuku’nun yerel ağa erişmesi gerekiyor. Ağ izni tarafından kontrol edilir.</string>
128:    <string name="adb_pairing_tutorial_content_left_is_clickable">Lütfen, \"Kablosuz hata ayıklama\" seçeneğinin sol kısmının tıklanabilir olduğunu, dokunulduğunda yeni bir sayfa açılacağını unutmayın. Yalnızca sağdaki düğmeyi açmak yanlıştır.</string>
129:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Bazı sistemler (MIUI gibi), uygulama standart olarak ön plan hizmetini kullansa bile, arka planda çalıştıklarında ağa erişmesine izin vermez. Lütfen bu tür sistemlerde Shizuku için pil optimizasyon özelliklerini devre dışı bırakın.</string>
130-    <string name="settings_use_system_color">Sistem tema rengini kullan</string>
131-    <string name="home_adb_is_limited_title">Fazladan bi adım daha yapmanız gerekiyor</string>
132-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Eğer sürekli arıyorsa lütfen \"Wireless Debugging\" ayarını kapatıp açmayı deneyin.</string>
133-    <string name="home_app_management_empty">Shizuku iznine ihtiyaç duyan uygulamalar burada gösterilir.</string>
134-    <string name="home_adb_is_limited_description">Cihaz üreticiniz adb izinlerini kısıtladığı için Shizuku kullanan uygulamalar düzgün çalışmayacaktır. 

manager/src/main/res/values-ms/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="home_status_service_version">Versi %2$s, %1$s</string>
4-    <string name="home_status_service_not_running">%1$s tidak berjalan</string>
5:    <string name="adb_pairing_requires_multi_window_reason">Sistem memerlukan dialog berpasangan sentiasa kelihatan, menggunakan mod skrin pisah ialah satu-satunya cara untuk membolehkan apl dan dialog sistem ini kelihatan serentak.</string>
6-    <string name="home_adb_dialog_view_command_button_send">Hantar</string>
7-    <string name="home_adb_dialog_view_command_copy_button">Salin</string>
8-</resources>

manager/src/main/res/values-it/strings.xml
16-    <string name="home_wireless_adb_view_guide_button">Guida passo-passo</string>
17-    <string name="dialog_adb_discovery_message">Abilita \"Debug Wireless\" in \"Opzioni Sviluppatore\". \"Debug Wireless\" viene automaticamente disabilitato quando la rete cambia.
18-\n
19-\nNota, non disabilitare \"Opzioni Sviluppatore\" o \"Debug USB\", altrimenti Shizuku verrà interrotto.</string>
20-    <string name="dialog_adb_port">Porta</string>
21:    <string name="adb_pairing">Accoppiamento</string>
22:    <string name="dialog_adb_pairing_title">Accoppia con il dispositivo</string>
23:    <string name="dialog_adb_pairing_discovery">Ricerca del servizio di accoppiamento</string>
24:    <string name="dialog_adb_pairing_paring_code">Codice di accoppiamento</string>
25-    <string name="paring_code_is_wrong">Il codice di accoppiamento è sbagliato.</string>
26-    <string name="cannot_connect_port">Impossibile connettersi al servizio di debug wireless.</string>
27:    <string name="adb_pairing_requires_multi_window">Entra prima nella modalità schermo diviso (multi-finestra).</string>
28:    <string name="adb_pairing_requires_multi_window_reason">Il sistema richiede che la finestra di dialogo di accoppiamento sia sempre visibile, l\'utilizzo della modalità schermo diviso è l\'unico modo per rendere visibili contemporaneamente l\'app e la finestra di dialogo di sistema.</string>
29-    <string name="adb_error_key_store">Impossibile generare la chiave per il debug wireless.
30-\nCiò potrebbe essere dovuto ad un malfunzionamento del meccanismo di KeyStore di questo dispositivo.</string>
31:    <string name="adb_pair_required">Esegui prima la fase di accoppiamento.</string>
32-    <string name="development_settings">Modalitá sviluppatore</string>
33:    <string name="adb_pairing_tutorial_title">Accoppia Shizuku col tuo dispositivo</string>
34:    <string name="adb_pairing_tutorial_content_notification">Una notifica da Shizuku ti aiuterà a completare l\'accoppiamento.</string>
35:    <string name="adb_pairing_tutorial_content_steps">Entra in \"Modalità sviluppatore\" - \"Debug wireless\". Seleziona \"Accoppia dispositivo con codice di associazione\", vedrai un codice a sei cifre.</string>
36:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Inserisci il codice nella notifica per completare l\'accoppiamento.</string>
37:    <string name="adb_pairing_tutorial_content_notification_blocked">Il processo di accoppiamento richiede che tu interagisca con una notifica di Shizuku. Consenti a Shizuku di mostrare notifiche.</string>
38:    <string name="adb_pairing_tutorial_content_miui">Gli utenti MIUI potrebbero dover impostare lo stile di notifica su \"Android\" da \"Notifiche\" - \"Pannello notifiche\" nelle impostazioni di sistema.</string>
39:    <string name="adb_pairing_tutorial_content_finish">Torna a Shizuku e avvia Shizuku.</string>
40-    <string name="home_root_title">Avvia (per dispositivi rootati)</string>
41-    <string name="home_adb_button_view_command">Visualizza comando</string>
42-    <string name="dialog_adb_discovery">Ricerca del servizio di Debug Wireless</string>
43-    <string name="dialog_adb_invalid_port">La porta è un numero intero compreso tra 1 e 65535.</string>
44-    <string name="dialog_wireless_adb_not_enabled">Il debug wireless non è abilitato.
45-\nNota, per versioni precedenti ad Android 11, per abilitare il debug wireless, è necessaria la connessione al computer.</string>
46:    <string name="dialog_adb_pairing_message">Inizia l\'accoppiamento con i seguenti passaggi: \"Opzioni sviluppatore\" - \"Debug wireless\" - \"Accoppiamento del dispositivo tramite codice di associazione\".
47-\n
48-\nDopo l\'avvio del processo di accoppiamento, potrai inserire il codice.</string>
49-    <string name="notification_settings">Opzioni di notifica</string>
50:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Alcuni sistemi (come MIUI) non consentono alle app di accedere alla rete quando queste non sono visibili, anche se l\'app utilizza il servizio in primo piano come standard. Disattiva le funzioni di ottimizzazione della batteria per Shizuku su tali sistemi.</string>
51:    <string name="adb_pairing_tutorial_content_miui_2">In caso contrario, potresti non essere in grado di inserire il codice di accoppiamento dalla notifica.</string>
52-    <string name="home_root_description">Inoltre, Shizuku può essere avviato automaticamente all\'avvio. In caso contrario, controlla se il tuo sistema o l\'opzione app esterne hanno limitato Shizuku.&lt;br&gt;Puoi fare riferimento a %s.</string>
53-    <string name="home_root_button_start">Avvia</string>
54-    <string name="home_root_description_sui">Se stai usando Magisk, puoi provare %1$s. Per gli utenti root, alla fine sostituirà Shizuku. Nota, le applicazioni esistenti devono essere leggermente modificate per poter usare %2$s.</string>
55-    <string name="home_root_button_restart">Riavvia</string>
56-    <string name="home_app_management_title">Gestione dell\'applicazione</string>
57:    <string name="adb_pairing_tutorial_content_network">Shizuku ha bisogno di accedere alla rete locale. È controllato dal permesso di rete.</string>
58-    <string name="terminal_tutorial_1">Per primo, esporta i files ovunque tu voglia, %1$s e %2$s.</string>
59-    <string name="terminal_export_files">Esporta files</string>
60-    <string name="terminal_tutorial_2">Poi usa un qualsiasi editore testi per aprire e modificare %1$s.</string>
61-    <string name="terminal_tutorial_1_description">Se esistono files con lo stesso nome nella cartella selezionata, saranno cancellati.
62-\n
--
76-    <string name="home_terminal_title">Utilizza Shizuku nell\'app terminale</string>
77-    <string name="translation_contributors">Dany-coder778, xDonatello, cladiotto</string>
78-    <string name="action_stop">Interrompi Shizuku</string>
79-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; ha il supporto al Shizuku moderno, ma sta richiedendo Shizuku legacy. Questo potrebbe essere perché Shizuku non è in esecuzione, controlla nell\'app Shizuku.&lt;p&gt;Shizuku legacy è stato deprecato a marzo 2019.</string>
80-    <string name="dialog_requesting_legacy_button_open_shizuku">Apri Shizuku</string>
81:    <string name="adb_pairing_tutorial_content_left_is_clickable">Tieni presente che la parte a sinistra dell\'opzione \"Debug wireless\" è selezionabile, toccandola si aprirà una nuova pagina. Solo la pressione dell\'interruttore a destra non è corretta.</string>
82-    <string name="settings_title">Impostazioni</string>
83-    <string name="settings_language">Lingua</string>
84-    <string name="settings_black_night_theme_summary">Usa il tema nero puro se la modalità notte è abilitata</string>
85-    <string name="settings_translation">Partecipa alla traduzione</string>
86-    <string name="settings_translation_summary">Aiutaci a tradurre %s nella tua lingua</string>
--
90-    <string name="notification_service_starting">Il servizio Shizuku si sta avviando…</string>
91-    <string name="dialog_requesting_legacy_title">%1$s sta richiedendo Shizuku legacy</string>
92-    <string name="permission_warning_template">Consentire a <b>%1$s</b> di %2$s\?</string>
93-    <string name="toast_copied_to_clipboard_with_text"><b>%s</b> è stato copiato negli appunti.</string>
94-    <string name="rish_description">Con %1$s, in qualsiasi app terminale, puoi connetterti e interagire con la shell eseguita da Shizuku. &lt;p&gt;Per info sull\'utilizzo dettagliato di %1$s, tocca per visualizzare il documento.</string>
95:    <string name="notification_adb_pairing_searching_for_service_title">Ricerca del servizio di accoppiamento</string>
96-    <string name="terminal_tutorial_2_description">Ad esempio, se vuoi utilizzare Shizuku in %1$s, devi sostituire %2$s con %3$s (%4$s è il nome del pacchetto di %1$s).</string>
97-    <string name="terminal_tutorial_3">Infine, sposta i file in un punto in cui l\'app del terminale può accedere, così sarai in grado di utilizzare %1$s per eseguire comandi tramite Shizuku.</string>
98-    <string name="terminal_tutorial_3_description">Alcuni suggerimenti: concedi il permesso di esecuzione a %1$s e aggiungilo a %2$s, così potrai utilizzare %1$s direttamente.</string>
99-    <string name="settings_user_interface">Aspetto</string>
100-    <string name="settings_black_night_theme">Tema nero notte</string>
--
108-    <string name="about_view_source_code">Visualizza il codice sorgente a %s</string>
109-    <string name="dialog_stop_message">Il servizio Shizuku verrà interrotto.</string>
110-    <string name="notification_service_start_failed">Avvio del servizio Shizuku non riuscito.</string>
111-    <string name="notification_service_start_no_root">Impossibile richiedere i permessi di root.</string>
112-    <string name="notification_working">Esecuzione…</string>
113:    <string name="notification_adb_pairing_succeed_text">Ora puoi avviare il servizio Shizuku.</string>
114:    <string name="notification_adb_pairing_retry">Riprova</string>
115-    <string name="permission_label">accesso Shizuku</string>
116-    <string name="permission_description">Consenti all\'app di usare Shizuku.</string>
117-    <string name="grant_dialog_button_deny">Nega</string>
118-    <string name="starter">Accensione</string>
119:    <string name="notification_channel_adb_pairing">Accoppiamento debug wireless</string>
120:    <string name="notification_adb_pairing_input_paring_code">Inserire codice di associazione</string>
121:    <string name="notification_adb_pairing_service_found_title">Servizio di accoppiamento trovato</string>
122:    <string name="notification_adb_pairing_stop_searching">Interrompi la ricerca</string>
123:    <string name="notification_adb_pairing_working_title">Accoppiamento in corso</string>
124:    <string name="notification_adb_pairing_succeed_title">Accoppiato con successo</string>
125:    <string name="notification_adb_pairing_failed_title">Accoppiamento non riuscito</string>
126-    <string name="start_with_root_failed">Impossibile avviare il servizio poiché i permessi di root non sono stati concessi o questo dispositivo non è rootato.</string>
127-    <string name="dialog_cannot_open_browser_title">Impossibile avviare il browser</string>
128-    <string name="dialog_legacy_not_support_title">%1$s non supporta il moderno Shizuku</string>
129-    <string name="dialog_legacy_not_support_message">Shizuku legacy è stato deprecato a marzo 2019. Inoltre, Shizuku legacy non funziona sui sistemi Android più recenti.&lt;p&gt;Chiedi allo sviluppatore&lt;b&gt;%1$s&lt;/b&gt; di aggiornare.</string>
130-    <string name="home_adb_is_limited_title">Devi fare un passo in più</string>

manager/src/main/res/values-de/strings.xml
25-    </plurals>
26-    <string name="dialog_wireless_adb_not_enabled">Kabelloses Debugging ist nicht aktiviert.
27-\nHinweis: Vor Android 11 ist für die Aktivierung des kabellosen Debugging eine Computerverbindung erforderlich.</string>
28-    <string name="home_root_description">Außerdem kann Shizuku beim Booten automatisch gestartet werden. Wenn nicht, überprüfen Sie bitte, ob Ihr System oder Tools von Drittanbietern Shizuku eingeschränkt haben.&lt;br&gt;Sie können auf %s verweisen.</string>
29-    <string name="development_settings">Entwickleroptionen</string>
30:    <string name="adb_pairing_requires_multi_window">Bitte zuerst in den Modus \"Geteilter Bildschirm\" (Mehrfenster) gehen.</string>
31-    <string name="dialog_adb_discovery_message">Bitte \"Wireless Debugging\" in den \"Entwickleroptionen\" aktivieren. \"Wireless Debugging\" wird automatisch deaktiviert, wenn sich das Netzwerk ändert.
32-\n
33-\nHinweis: \"Entwickleroptionen\" oder \"USB-Debugging\" nicht deaktivieren, sonst wird Shizuku gestoppt.</string>
34-    <string name="grant_dialog_button_deny">Verweigern</string>
35-    <string name="grant_dialog_button_allow_always">Immer zulassen</string>
--
37-    <string name="translation_contributors">" "</string>
38-    <string name="notification_service_start_failed">Shizuku-Dienst starten fehlgeschlagen.</string>
39-    <string name="notification_channel_service_status">Status des Dienststarts</string>
40-    <string name="app_management_dialog_adb_is_limited_message">Es ist sehr wahrscheinlich, dass Ihr Gerätehersteller die Berechtigung von adb einschränkt. &lt;p&gt;Vielleicht finden Sie in &lt;b&gt;&lt;a href=\"%1$s\"&gt;diesem Dokument&lt;/a&gt;&lt;/b&gt; eine Lösung für Ihr System.</string>
41-    <string name="home_root_description_sui">Wenn Sie Magisk verwenden, können Sie %1$s ausprobieren. Für Root-Nutzer wird es irgendwann Shizuku ersetzen. Beachten Sie, dass bestehende Apps ein wenig geändert werden müssen, um %2$s zu verwenden.</string>
42:    <string name="adb_pairing">Kopplung</string>
43-    <string name="dialog_adb_port">Port</string>
44-    <string name="dialog_requesting_legacy_button_open_shizuku">Shizuku öffnen</string>
45-    <string name="dialog_requesting_legacy_title">%1$s bittet um Legacy Shizuku</string>
46-    <string name="dialog_legacy_not_support_message">Legacy Shizuku ist seit März 2019 veraltet. Außerdem funktioniert Legacy Shizuku nicht auf neueren Android-Systemen.&lt;p&gt;Bitte bitten Sie den Entwickler von &lt;b&gt;%1$s&lt;/b&gt; es zu aktualisieren.</string>
47-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; hat moderne Shizuku-Unterstützung, aber es fordert Legacy Shizuku an. Dies könnte daran liegen, dass Shizuku nicht läuft. Bitte in der Shizuku-App überprüfen.&lt;p&gt;Legacy Shizuku wird seit März 2019 nicht mehr unterstützt.</string>
--
73-    <string name="home_app_management_view_authorized_apps">Tippen, um autorisierte Apps zu verwalten</string>
74-    <string name="home_app_management_title">App-Verwaltung</string>
75-    <string name="home_root_button_restart">Neustart</string>
76-    <string name="home_root_button_start">Start</string>
77-    <string name="home_root_title">Start (für gerootete Geräte)</string>
78:    <string name="adb_pair_required">Bitte zuerst den Kopplungschritt durchführen.</string>
79-    <string name="adb_error_key_store">Schlüssel für kabelloses Debugging kann nicht generiert werden.
80-\nDies kann daran liegen, dass der KeyStore-Mechanismus dieses Geräts defekt ist.</string>
81:    <string name="adb_pairing_requires_multi_window_reason">Der Kopplungsdialog muss immer sichtbar sein. Den Split-Screen Modus zu benutzen, ist der einzige Weg diese App und den Systemdialog zur selben Zeit sichtbar zu lassen.</string>
82:    <string name="dialog_adb_pairing_paring_code">Kopplungscode</string>
83-    <string name="paring_code_is_wrong">Kopplungscode ist falsch.</string>
84:    <string name="dialog_adb_pairing_message">Bitte die Kopplung mit den folgenden Schritten straten: \"Entwickleroptionen\" - \"Kabelloses Debugging\" - \"Gerät mit Pairing-Code koppeln\".
85-\n
86-\nNachdem der Kopplungsrozess gestartet wurde, können Sie den Pairing-Code eingeben.</string>
87-    <string name="cannot_connect_port">Verbindung zum kabellosen Debugging-Dienst nicht möglich.</string>
88:    <string name="dialog_adb_pairing_discovery">Nach Kopplungsdienst suchen</string>
89:    <string name="dialog_adb_pairing_title">Mit Gerät koppeln</string>
90-    <string name="dialog_adb_invalid_port">Port ist eine ganze Zahl zwischen 0 und 65536.</string>
91-    <string name="terminal_tutorial_3">Zum Schluss verschieben Sie die Dateien an einen Ort, auf den Ihre Terminal-App zugreifen kann, damit Sie mit %1$s Befehle über Shizuku ausführen können.</string>
92-    <string name="terminal_tutorial_2_description">Wenn Sie beispielsweise Shizuku in %1$s verwenden möchten, sollten Sie %2$s durch %3$s ersetzen (%4$s ist der Paketname von %1$s).</string>
93-    <string name="terminal_tutorial_2">Dann einen beliebigen Texteditor verwenden, um %1$s zu öffnen und zu bearbeiten.</string>
94-    <string name="terminal_export_files">Dateien exportieren</string>
--
98-    <string name="terminal_tutorial_1">Zuerst Dateien an einen beliebigen Ort exportieren. Sie werden zwei Dateien finden, %1$s und %2$s.</string>
99-    <string name="home_terminal_description">Befehle über Shizuku in Terminal-Apps ausführen, die Sie mögen</string>
100-    <string name="home_terminal_title">Shizuku in Terminal-Apps verwenden</string>
101-    <string name="terminal_tutorial_3_description">Einige Tipps: %1$s die Ausführungsberechtigung erteilen und zu %2$s hinzufügen, dann können Sie %1$s direkt verwenden.</string>
102-    <string name="home_wireless_adb_description">Unter Android 11 oder höher können Sie Wireless Debugging aktivieren und Shizuku direkt von Ihrem Gerät aus starten, ohne eine Verbindung zu einem Computer herzustellen.&lt;p&gt;Bitte zuerst die Schritt-für-Schritt-Anleitung ansehen.</string>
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
118-    <string name="home_wireless_adb_description_pre_11">Vor Android 11 ist eine Verbindung zu einem Computer erforderlich, um Wireless Debugging zu aktivieren.</string>
119-    <string name="home_wireless_adb_view_guide_button">Schritt-für-Schritt-Anleitung</string>
120:    <string name="adb_pairing_tutorial_content_miui">MIUI-Nutzer müssen in den Systemeinstellungen unter \"Benachrichtigung\" - \"Benachrichtigungsleiste\" möglicherweise den Benachrichtigungsstil auf \"Android\" umstellen.</string>
121:    <string name="adb_pairing_tutorial_content_finish">Zurück zu Shizuku und Shizuku starten.</string>
122-    <string name="rish_description">Mit %1$s können Sie in jeder Terminal-App eine Verbindung zur Shell von Shizuku herstellen und mit ihr interagieren. &lt;p&gt;Zur detaillierten Verwendung von %1$s tippen, um das Dokument anzuzeigen.</string>
123:    <string name="adb_pairing_tutorial_content_notification_blocked">Für den Kopplungssprozess müssen Sie mit einer Benachrichtigung von Shizuku interagieren. Bitte Shizuku erlauben, Benachrichtigungen zu posten.</string>
124-    <string name="notification_settings">Benachrichtigungsoptionen</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku muss auf das lokale Netzwerk zugreifen. Dies wird durch die Netzwerkberechtigung gesteuert.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Einige Systeme (z. B. MIUI) verbieten Apps den Netzwerkzugriff, wenn sie nicht sichtbar sind, selbst wenn die App standardmäßig einen Vordergrunddienst verwendet. Bitte auf solchen Systemen die Akku-Optimierungsfunktionen für Shizuku deaktivieren.</string>
127-    <string name="settings_use_system_color">Verwende Farbe des Systemdesigns</string>
128-    <string name="home_adb_is_limited_description">Ihr Gerätehersteller hat ADB-Berechtigungen eingeschränkt. Dadurch werden Apps, die Shizuku verwenden, nicht ordnungsgemäß funktionieren.
129-\n
130-\nMeist kann diese Einschränkung aufgehoben werden, wenn bestimmte Einstellungen in den \"Entwicklereinstellungen\" angepasst werden. Bitte lesen Sie die Hilfeseite, um mehr darüber zu erfahren.
131-\n
132-\nEventuell müssen Sie Shizuku neustarten, damit die Änderungen angewandt werden.</string>
133-    <string name="home_adb_is_limited_title">Sie müssen einen zusätzlichen Schritt durchführen</string>
134-    <string name="home_app_management_empty">Apps, die Shizuku angefordert oder deklariert haben, werden hier angezeigt.</string>
135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Bitte beachte, dass der linke Teil der \"Wireless debugging\"-Option anklickbar ist; wird es angetippt öffnet es eine neue Seite. Lediglich den Schalter auf der rechten Seite umzulegen ist falsch.</string>
136-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Bitte versuche \"Wireless debugging\" aus- und einzuschalten, falls es weiterhin sucht.</string>
137-</resources>

manager/src/main/res/values-b+es+419/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="paring_code_is_wrong">El código de emparejamiento es incorrecto.</string>
4:    <string name="dialog_adb_pairing_paring_code">Código de emparejamiento</string>
5:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
6:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
7-    <string name="dialog_adb_discovery_message">Habilite \"Depuración inalámbrica\" en \"Opciones de desarrollador\". La \"depuración inalámbrica\" se desactiva automáticamente cuando cambia la red.
8-\n
9-\nTenga en cuenta que no desactive las \"Opciones de desarrollador\" o la \"Depuración USB\", o Shizuku se detendrá.</string>
10-    <string name="home_status_service_version_update">Versión %2$s, %1$s&lt;br&gt;Vuelva a empezar para actualizar a la versión %3$s</string>
11-    <string name="dialog_requesting_legacy_button_open_shizuku">Abrir Shizuku</string>
12-    <string name="action_about">Acerca de</string>
13-    <string name="development_settings">Opciones de desarrollador</string>
14:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
15:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
16-    <string name="dialog_adb_invalid_port">El puerto es un número entero comprendido entre 1 y 65535.</string>
17-    <string name="dialog_adb_port">Puerto</string>
18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
19-    <string name="home_wireless_adb_title">Iniciar desde depuración inalámbrica</string>
20-    <string name="home_adb_dialog_view_command_button_send">Enviar</string>
--
47-    <string name="home_app_management_view_authorized_apps">Toque para administrar aplicaciones autorizadas</string>
48-    <string name="home_app_management_title">Gestión de aplicaciones</string>
49-    <string name="home_root_button_restart">Reiniciar</string>
50-    <string name="home_root_button_start">Iniciar</string>
51-    <string name="home_root_title">Iniciar (para dispositivos root)</string>
52:    <string name="adb_pair_required">Primero, realice el paso de emparejamiento.</string>
53-    <string name="adb_error_key_store">No se puede generar la clave para la depuración inalámbrica.
54-\nEsto puede deberse a que el mecanismo KeyStore de este dispositivo está roto.</string>
55-    <string name="dialog_wireless_adb_not_enabled">La depuración inalámbrica no está habilitada.
56-\nTenga en cuenta que antes de Android 11, para habilitar la depuración inalámbrica, la conexión a la computadora es imprescindible.</string>
57-    <string name="cannot_connect_port">No se puede conectar al servicio de depuración inalámbrico.</string>
--
81-    <string name="home_learn_more_description">Aprenda a desarrollar con Shizuku o consiga aplicaciones con Shizuku</string>
82-    <string name="start_with_root_failed">No se puede iniciar el servicio porque el permiso de root no está concedido o este dispositivo no está rooteado.</string>
83-    <string name="app_management_dialog_adb_is_limited_message">Es muy posible que el fabricante de tu dispositivo limite el permiso de adb.&lt;p&gt;Puede que haya una solución para tu sistema en &lt;b&gt;&lt;a href=\"%1$s\"&gt;este documento&lt;/a&gt;&lt;/b&gt;.</string>
84-    <string name="dialog_legacy_not_support_message">El Shizuku heredado está obsoleto desde marzo de 2019. Además, el Shizuku heredado no funciona en los sistemas Android más nuevos.&lt;p&gt;Por favor, pide al desarrollador de &lt;b&gt;%1$s&lt;/b&gt; que se actualice.</string>
85-    <string name="home_root_description">Además, Shizuku puede iniciarse automáticamente al arrancar. Si no es así, por favor compruebe si su sistema o herramientas de terceros han restringido Shizuku.&lt;br&gt;Puede consultar %s.</string>
86:    <string name="dialog_adb_pairing_message">Por favor, inicie el emparejamiento mediante los siguientes pasos: \"Opciones de desarrollador\" - \"Depuración inalámbrica\" - \"Emparejar el dispositivo con el código de emparejamiento\".
87-\n
88-\nUna vez iniciado el proceso de emparejamiento, podrá introducir el código de emparejamiento.</string>
89:    <string name="adb_pairing">‎Emparejamiento‎</string>
90-    <string name="settings_translation_summary">Ayúdanos a traducir %s a tu idioma</string>
91-    <string name="terminal_tutorial_3_description">Algunos consejos: conceda permiso de ejecución a %1$s y agréguelo a %2$s , podrá usar %1$s directamente.</string>
92-    <string name="terminal_tutorial_3">Finalmente, mueva los archivos a un lugar donde su aplicación de terminal pueda acceder, podrá usar %1$s para ejecutar comandos a través de Shizuku.</string>
93-    <string name="terminal_tutorial_2_description">Por ejemplo, si desea usar Shizuku en %1$s, debe reemplazar %2$s con %3$s (%4$s es el nombre del paquete de %1$s).</string>
94-    <string name="terminal_tutorial_2">Luego, use cualquier editor de texto para abrir y editar %1$s.</string>
--
98-\nLa función de exportación utiliza SAF (Storage Access Framework). Se informa que MIUI rompe las funciones de SAF. Si está utilizando MIUI, es posible que deba extraer el archivo de la apk de Shizuku o descargarlo de GitHub.</string>
99-    <string name="home_terminal_title">Utilice Shizuku en apps de terminal</string>
100-    <string name="home_terminal_description">Ejecute comandos a través de Shizuku en las aplicaciones de terminal que le gusten</string>
101-    <string name="terminal_tutorial_1">Primero, exporte archivos a cualquier lugar que desee. Encontrará dos archivos,%1$s y %2$s.</string>
102-    <string name="rish_description">Con %1$s, en cualquier aplicación de terminal, puede conectarse e interactuar con el shell que ejecuta Shizuku. &lt;p&gt;Acerca del uso detallado %1$s, toca para ver el documento.</string>
103:    <string name="adb_pairing_tutorial_content_notification">Shizuku te enviará una notificación para completar la vinculación</string>
104-    <string name="home_wireless_adb_description">A partir de Android 11 o menor, puedes activar la opción de depuración inalámbrica y ejecutar Shizuku desde tu dispositivo, sin necesidad de conectar a una computadora.&lt;p&gt;Por favor revisa la primera guía de paso a paso.</string>
105-    <string name="home_wireless_adb_view_guide_button">Guía paso a paso</string>
106:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Digita el código en la notificación para completar el emparejamiento.</string>
107:    <string name="notification_adb_pairing_input_paring_code">Ingresar código de emparejamiento</string>
108:    <string name="adb_pairing_tutorial_title">Vincula Shizuku con tu dispositivo</string>
109-    <string name="home_wireless_adb_description_pre_11">Versiones anteriores a Android 11, es necesario conectar a una computadora para activar la depuración inalámbrica.</string>
110-    <string name="notification_settings">Opciones de Notificacion</string>
111:    <string name="notification_adb_pairing_failed_title">¡Hubo un problema al emparejar!</string>
112:    <string name="notification_adb_pairing_retry">Reintentar</string>
113:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notificación from Shizuku. Please allow Shizuku to post notifications.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.El proceso de emparejamiento necesita que interactúes con una notificación de Shizuku. Permita que Shizuku publique notificaciones.</string>
114-</resources>

manager/src/main/res/values-fr/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3-    <string name="translation_contributors">tclement0922</string>
4-    <string name="paring_code_is_wrong">Le code d\'association n\'est pas le bon.</string>
5:    <string name="dialog_adb_pairing_discovery">Recherche du service d\'association</string>
6:    <string name="dialog_adb_pairing_title">Associer avec l\'appareil</string>
7:    <string name="adb_pairing">Association</string>
8-    <string name="home_adb_description">Pour les appareils sans root, vous avez besoin d\'utiliser adb pour démarrer Shizuku (requiert la connexion à un ordinateur). Ce processus doit être répété à chaque fois que l\'appareil est redémarré. Merci de <b><a href="%1$s">lire l\'aide</a></b>.</string>
9-    <string name="dialog_requesting_legacy_button_open_shizuku">Ouvrir Shizuku</string>
10-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; supporte les versions récentes de Shizuku, mais demande l\'accès à l\'ancien Shizuku. C\'est peut être parce que Shizuku n\'est pas en cours de fonctionnement, merci de vérifier dans l\'appli Shizuku.&lt;p&gt;L\'ancien Shizuku est obsolète depuis mars 2019.</string>
11-    <string name="dialog_requesting_legacy_title">%1$s requiert l\'ancien Shizuku</string>
12-    <string name="dialog_legacy_not_support_message">Les anciennes versions de Shizuku sont obsolètes depuis mars 2019. Aussi, elles ne fonctionnent pas sur les versions plus récentes d\'Android.&lt;p&gt;Merci de demander au développeur de &lt;b&gt;%1$s&lt;/b&gt; de mettre à jour.</string>
--
20-    <string name="grant_dialog_button_deny">Refuser</string>
21-    <string name="grant_dialog_button_allow_always">Autoriser tout le temps</string>
22-    <string name="permission_warning_template">Autoriser <b>%1$s</b> à %2$s \?</string>
23-    <string name="permission_description">Autorise l\'appli à utiliser Shizuku.</string>
24-    <string name="permission_label">accéder à Shizuku</string>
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
35-    <string name="notification_working">Chargement…</string>
36-    <string name="notification_service_start_no_root">Impossible de demander la permission root.</string>
37-    <string name="notification_service_start_failed">Le démarrage du service de Shizuku a échoué.</string>
38-    <string name="notification_service_starting">Le service Shizuku démarre…</string>
39-    <string name="notification_channel_service_status">Statut du démarrage du service</string>
--
78-    <string name="home_root_button_restart">Redémarrer</string>
79-    <string name="home_root_button_start">Démarrer</string>
80-    <string name="home_root_description_sui">Si vous utilisez Magisk, vous pouvez essayer %1$s. Pour les utilisateurs root, il pourrait éventuellement remplacer Shizuku. Note, les applications existantes nécessiteraient de changer un petit peu pour utiliser %2$s.</string>
81-    <string name="home_root_description">De plus, Shizuku peut être démarré automatiquement au démarrage. Si non, merci de vérifier si votre système ou un outil tiers a restreint Shizuku. &lt;br&gt;Vous pouvez vous référer à %s.</string>
82-    <string name="home_root_title">Démarrer (pour les appareils rootés)</string>
83:    <string name="adb_pairing_tutorial_content_finish">Retournez dans Shizuku et lancez le.</string>
84:    <string name="adb_pairing_tutorial_content_miui">Les utilisateurs de MIUI pourraient devoir changer le style de notifications vers \"Android\" dans \"Notifications\" - \"Style de notification\" dans les paramètres système.</string>
85:    <string name="adb_pairing_tutorial_content_notification_blocked">Le processus d\'association requiert que vous interagissez avec une notification de Shizuku. Merci d\'autoriser Shizuku à envoyer les notifications.</string>
86:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Entrez le code dans la notification pour compléter l\'association.</string>
87:    <string name="adb_pairing_tutorial_content_steps">Allez dans les \"Options pour les développeurs\" - \"Débogage sans fil\". Appuyez sur \"Associer l\'appareil avec un code d\'association\", vous verrez un code à six chiffres.</string>
88:    <string name="adb_pairing_tutorial_content_notification">Une notification de Shizuku vous aidera à compléter l\'association.</string>
89:    <string name="adb_pairing_tutorial_title">Associer Shizuku avec votre appareil</string>
90-    <string name="notification_settings">Options des notifications</string>
91-    <string name="development_settings">Options pour les développeurs</string>
92:    <string name="adb_pair_required">Merci d\'aller à l\'étape d\'association d\'abord.</string>
93-    <string name="adb_error_key_store">Impossible de générer une clé pour le débogage sans fil.\nCela peut être dû au fait que le mécanisme du magasin de clés de l\'appareil est cassé.</string>
94:    <string name="adb_pairing_requires_multi_window_reason">Le système nécessite que la fenêtre d\'association soit toujours visible, l\'utilisation du mode écran partagé est la seule manière de laisser cette appli et la fenêtre système visibles au même moment.</string>
95:    <string name="adb_pairing_requires_multi_window">Merci d\'activer le mode écran partagé (mode multi-fenêtres) d\'abord.</string>
96:    <string name="dialog_adb_pairing_message">Merci de démarrer l\'association en suivant les étapes suivantes : \"Options pour les développeurs\" - \"Débogage sans fil\" - \"Associer avec un code d\'association\".\n\nAprès que le processus d\'association ai démarré, vous serez capable d\'entrer le code d\'association.</string>
97-    <string name="dialog_wireless_adb_not_enabled">Le débogage sans fil n\'est pas activé.\nNote, avant Android 11, pour activer le débogage sans fil, la connexion à un ordinateur est requise.</string>
98-    <string name="cannot_connect_port">Impossible de se connecter au service de débogage sans fil.</string>
99:    <string name="dialog_adb_pairing_paring_code">Code d\'association</string>
100-    <string name="dialog_adb_invalid_port">Le port est un entier compris entre 1 et 65535.</string>
101-    <string name="dialog_adb_port">Port</string>
102-    <string name="dialog_adb_discovery_message">Merci d\'activer \"Débogage sans fil\" dans les \"Options pour les développeurs\". Le paramètre \"Débogage sans fil\" est automatiquement désactivé quand la connexion réseau change.\n\nNote, ne pas désactiver les \"Options pour les développeurs\" ou le \"Débogage USB\", ou Shizuku sera arrêté.</string>
103-    <string name="dialog_adb_discovery">Recherche du service de débogage sans fil</string>
104-    <string name="home_wireless_adb_view_guide_button">Guide étape par étape</string>
--
113-    <string name="home_status_service_is_running">%1$s est en cours de fonctionnement</string>
114-    <string name="home_status_service_not_running">%1$s est arrêté</string>
115-    <string name="home_status_service_version">Version %2$s, %1$s</string>
116-    <string name="home_status_service_version_update">Version %2$s, %1$s&lt;br&gt;Relancez pour mettre à jour vers la version %3$s</string>
117-    <string name="home_adb_title">Démarrer par connection à un ordinateur</string>
118:    <string name="adb_pairing_tutorial_content_miui_2">Sinon, vous ne pourrez peut-être pas saisir le code d\'association depuis la notification.</string>
119:    <string name="adb_pairing_tutorial_content_network">Shizuku requiert l\'accès au réseau local. C\'est contrôlé par l\'autorisation réseau.</string>
120:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Certains systèmes (tels que MIUI) interdisent aux applis d\'accéder au réseau quand elles ne sont pas visibles, même si l\'appli utilise un service de premier plan comme standard. Merci de désactiver l\'optimisation de la batterie pour Shizuku sur de tels systèmes.</string>
121-    <string name="settings_use_system_color">Utiliser la couleur du thème système</string>
122:    <string name="adb_pairing_tutorial_content_left_is_clickable">Veuillez noter que la partie gauche de l\'option \"Débogage sans fil\" est clickable, la tapper va ouvrir une nouvelle page. Seulement activer le commutateur à droite est incorrect.</string>
123-    <string name="home_adb_is_limited_description">Le fabricant de votre appareil a restreint les permissions adb et les applis utilisant Shizuku ne fonctionneront pas bien.
124-\n
125-\nGénéralement, cette limitation peut être levée en ajustant certaines options dans les \"Options développeur\". Merci de lire l\'aide pour des détails sur la façon de procéder.
126-\n
127-\nVous devrez sûrement redémarrer Shizuku pour que l\'opération prenne effet.</string>

manager/src/main/res/values-uk/strings.xml
43-    <string name="translation_contributors">Nederlands, vitalitk</string>
44-    <string name="grant_dialog_button_allow_always">Завжди дозволяти</string>
45-    <string name="grant_dialog_button_deny">Заборонити</string>
46-    <string name="permission_warning_template">Дозволити додатку <b>%1$s</b> таке: %2$s\?</string>
47-    <string name="home_wireless_adb_title">Запуск за допомогою налагоджування через Wi-Fi</string>
48:    <string name="adb_pairing_tutorial_content_notification">Повідомлення від Shizuku допоможе вам закінчити парування.</string>
49:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Введіть код в повідомленні щоб завершити парування.</string>
50:    <string name="adb_pairing_tutorial_title">Парувати Shizuku з вашим пристроєм</string>
51-    <string name="notification_settings">Налаштування повідомлень</string>
52:    <string name="adb_pairing_tutorial_content_notification_blocked">Процес парування потребує, щоб ви взаємодіяли із сповіщенням від Shizuku. Будь ласка, дозвольте Shizuku публікувати сповіщення.</string>
53-    <string name="home_wireless_adb_description">Починаючи з Android 11 та вище, ви можете ввімкнути налагодження через WiFi та запустити Shizuku прямо з вашого пристрою, не під\'єднуючись до комп\'ютеру.&lt;p&gt;Будь ласка, спочатку перегляньте інструкцію.</string>
54-    <string name="home_wireless_adb_view_guide_button">Покрокова інструкція</string>
55-    <string name="dialog_adb_discovery">Пошук сервісу бездротового налагодження</string>
56-    <string name="dialog_adb_discovery_message">Будь ласка, увімкніть \"Налагодження через Wi-Fi\" в \"Параметрах розробника\". \"Налагодження через Wi-Fi\" автоматично вимикається при зміні мереж.
57-\n
58-\nЗверніть увагу, не вимикайте \"Параметри розробника\" чи \"Налагодження USB\", інакше Shizuku буде зупинено.</string>
59-    <string name="dialog_adb_port">Порт</string>
60-    <string name="dialog_adb_invalid_port">Порт – це ціле число від 1 до 65535.</string>
61:    <string name="adb_pairing">Парування</string>
62:    <string name="dialog_adb_pairing_title">Спарувати з пристроєм</string>
63:    <string name="dialog_adb_pairing_discovery">Пошук сервісу парування</string>
64:    <string name="dialog_adb_pairing_paring_code">Код парування</string>
65-    <string name="paring_code_is_wrong">Код парування неправильний.</string>
66-    <string name="cannot_connect_port">Неможливо під\'\'єднатися до сервісу бездротового налагодження.</string>
67-    <string name="dialog_wireless_adb_not_enabled">Налагодження через Wi-Fi не ввімкнено.
68-\nЗверніть увагу, до Android 11, щоб увімкнути налагодження через Wi-Fi, під\'\'єднання до ПК обов\'\'язкове.</string>
69:    <string name="dialog_adb_pairing_message">Будь ласка, почніть парування, виконавши такі кроки: \"Параметри розробника\" - \"Налагодження через Wi-Fi\" - \"Підключати пристрій за допомогою коду підключення\".
70-\n
71-\nПісля початку процесу парування, ви зможете ввести код парування.</string>
72:    <string name="adb_pairing_requires_multi_window">Спершу увійдіть в режим розділеного екрана (багатьох вікон).</string>
73:    <string name="adb_pairing_requires_multi_window_reason">Системі потрібно, щоб діалогове вікно парування завжди було видимим. Використання режиму розділеного екрана — єдиний спосіб, щоб ця програма та системне діалогове вікно були видимими одночасно.</string>
74:    <string name="adb_pair_required">Будь ласка, спочатку пройдіть етап парування.</string>
75-    <string name="development_settings">Параметри розробника</string>
76-    <string name="adb_error_key_store">Неможливо генерувати ключ для налагодження через Wi-Fi.
77-\nМожливо, механізм KeyStore цього пристрою зламаний.</string>
78:    <string name="adb_pairing_tutorial_content_steps">Зайдіть в \"Параметри розробника\" - \"Налагодження через Wi-Fi\". Натисніть на \"Підключати пристрій за допомогою коду підключення\", ви побачите шестизначний код.</string>
79-    <string name="terminal_export_files">Експортувати файли</string>
80-    <string name="starter">Запуск</string>
81:    <string name="adb_pairing_tutorial_content_miui">Користувачам MIUI, иожливо, доведеться змінити стіль сповіщень на \"Android\" із \"Сповіщення\" - \"Панель сповіщень\" в системних налаштуваннях.</string>
82-    <string name="settings_title">Налаштування</string>
83:    <string name="adb_pairing_tutorial_content_miui_2">В іншому випадку, ви, можливо, не зможете увести код парування з повідомлення.</string>
84-    <string name="home_terminal_title">Використовувати Shizuku в програмах терміналу</string>
85-    <string name="home_terminal_description">Виконуйте команди через Shizuku у програмах терміналу, які вам подобаються</string>
86-    <string name="terminal_tutorial_2">Тоді, використайте будь-який текстовий редактор та редагуйте %1$s.</string>
87-    <string name="terminal_tutorial_3">Нарешті, перемістіть файли туди, де програма терміналу матиме доступ до них, ви зможете використовувати %1$s для запуску команд через Shizuku.</string>
88-    <string name="settings_translation">Беріть участь у перекладі</string>
89-    <string name="settings_translation_summary">Допоможіть нам перекласти %s на вашу мову</string>
90:    <string name="notification_adb_pairing_succeed_title">Парування успішне</string>
91-    <string name="terminal_tutorial_1_description">Файли з такою ж назвою у вибраній папці буде видалено.
92-\n
93-\nФункція експорту використовує SAF (Storage Access Framework). Були скарги на те, що MIUI ламає функції SAF. Якщо ви користуєтесь MIUI, вам потрібно розпакувати файл з apk-файлу Shizuku або завантажити його з GitHub.</string>
94:    <string name="notification_adb_pairing_retry">Спробувати ще раз</string>
95:    <string name="notification_adb_pairing_failed_title">Парування невдале</string>
96-    <string name="action_stop">Зупинити Shizuku</string>
97-    <string name="dialog_stop_message">Сервіс Shizuku буде зупинено.</string>
98:    <string name="adb_pairing_tutorial_content_network">Shizuku потрібен доступ до локальної мережі. Це контролюється дозволом мережі.</string>
99:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Деякі системи (наприклад, MIUI) забороняють програмам доступ до мережі коли їх не видно, навіть якщо програма використовує фоновий сервіс за замовчуванням. Будь ласка, вимкніть оптимізацію батареї для Shizuku на таких системах.</string>
100-    <string name="settings_start_on_boot_summary">Для рутованих пристроїв, Shizuku має можливість автоматично запускатися при завантаженні системи</string>
101-    <string name="home_wireless_adb_description_pre_11">До Android 11, потрібно під\'єднатися до комп\'ютеру щоб ввімкнути налагодження через Wi-FI.</string>
102:    <string name="adb_pairing_tutorial_content_finish">Поверніться до Shizuku та запустіть Shizuku.</string>
103-    <string name="home_root_description">В додаток, Shizuku можна автоматично запустити при завантаженні. Якщо цього не трапляється, будь ласка, перевірте чи ваша не обмежили Shizuku система чи сторонні інструменти.&lt;br&gt;Ви можете переглянути більше на %s.</string>
104-    <string name="home_root_description_sui">Якщо ви користуєтесь Magisk, ви можете спробувати %1$s. Для користувачів root, він колись замінить Shizuku. Увага, існуючі програми мають трохи змінитися щоб можна було користуватися %2$s.</string>
105-    <string name="dialog_legacy_not_support_title">%1$s не підтримує сучасну версію Shizuku</string>
106-    <string name="dialog_requesting_legacy_title">%1$s просить стару версію Shizuku</string>
107-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; має підтримку нової версії Shizuku, але просить стару версію Shizuku. Це може трапитися тому, що Shizuku не запущено, будь ласка, перевірте у програмі Shizuku.&lt;p&gt;Підтримка старої версії Shizuku завершилася у березні 2019 року.</string>
108-    <string name="settings_use_system_color">Використовувати системний колір</string>
109:    <string name="notification_channel_adb_pairing">Парування для налагодження по Wi-Fi</string>
110:    <string name="notification_adb_pairing_input_paring_code">Уведіть код парування</string>
111:    <string name="notification_adb_pairing_searching_for_service_title">Пошук пристрою для парування</string>
112:    <string name="notification_adb_pairing_service_found_title">Сервіс парування знайдено</string>
113:    <string name="notification_adb_pairing_stop_searching">Зупинити пошук</string>
114:    <string name="notification_adb_pairing_working_title">Виконується створення пари</string>
115:    <string name="notification_adb_pairing_succeed_text">Тепер ви можете запустити сервіс Shizuku.</string>
116-    <string name="permission_description">Дозволити програмі використовувати Shizuku.</string>
117:    <string name="adb_pairing_tutorial_content_left_is_clickable">Зверніть увагу, на ліву частину \"Налагодження по Wi-Fi\" можна натиснути, при натисканні відкриється нова сторіна. Лише вмикати перемикач справа неправильно.</string>
118-    <plurals name="home_app_management_authorized_apps_count">
119-        <item quantity="one">Авторизовано %d програму</item>
120-        <item quantity="few">Авторизовано %d програми</item>
121-        <item quantity="many">Авторизовано %d програм</item>
122-        <item quantity="other">Авторизовано %d програм</item>

manager/src/main/res/values-ro/strings.xml
13-    <string name="home_wireless_adb_description_pre_11">Înainte de Android 11, este necesară conectarea la un computer pentru a activa depanarea fără fir.</string>
14-    <string name="home_wireless_adb_view_guide_button">Ghidul pas cu pas</string>
15-    <string name="dialog_adb_discovery">Se caută serviciul de depanare fără fir</string>
16-    <string name="dialog_adb_port">Port</string>
17-    <string name="dialog_adb_invalid_port">Portul este un număr întreg cuprins între 1 și 65535.</string>
18:    <string name="dialog_adb_pairing_title">Asociază cu dispozitivul</string>
19:    <string name="dialog_adb_pairing_discovery">Se caută serviciul de asociere</string>
20-    <string name="paring_code_is_wrong">Codul de asociere este greșit.</string>
21:    <string name="dialog_adb_pairing_paring_code">Cod de asociere</string>
22:    <string name="adb_pairing">Asociere</string>
23-    <string name="cannot_connect_port">Nu se poate conecta la serviciul de depanare wireless.</string>
24-    <string name="adb_error_key_store">Nu se poate genera cheia pentru depanarea wireless.
25-\nAcest lucru se poate datora faptului că mecanismul KeyStore al acestui dispozitiv este defect.</string>
26:    <string name="adb_pair_required">Parcurge mai întâi procesul de asociere.</string>
27-    <string name="development_settings">Opțiuni dezvoltator</string>
28-    <string name="notification_settings">Opțiuni de notificare</string>
29:    <string name="adb_pairing_tutorial_title">Asociază Shizuku cu acest dispozitiv</string>
30:    <string name="adb_pairing_tutorial_content_notification">O notificare de la Shizuku te va ajuta să finalizezi asocierea.</string>
31:    <string name="adb_pairing_tutorial_content_miui">Este posibil ca utilizatorii MIUI să fie nevoiți să schimbe stilul de notificare la „Android” în „Notificări” - „Panou de notificare” în setările sistemului.</string>
32:    <string name="adb_pairing_tutorial_content_miui_2">În caz contrar, este posibil să nu poți introduce codul de asociere din notificare.</string>
33:    <string name="adb_pairing_tutorial_content_finish">Înapoi la Shizuku și pornește Shizuku.</string>
34:    <string name="adb_pairing_tutorial_content_network">Shizuku trebuie să acceseze rețeaua locală. Este controlat de permisiunea de rețea.</string>
35-    <string name="home_root_title">Pornire (pentru dispozitive root-ate)</string>
36-    <string name="home_root_description">În plus, Shizuku poate fi pornit automat la pornire. Dacă nu, verifică dacă sistemul sau instrumente terțe au restricționat Shizuku.&lt;br&gt;Poți consulta %s.</string>
37-    <string name="home_root_description_sui">Dacă utilizezi Magisk, poți încerca %1$s. Pentru utilizatorii root, acesta va înlocui în cele din urmă Shizuku. Reține că aplicațiile existente trebuie să se modifice puțin pentru a fi utilizate %2$s.</string>
38-    <string name="home_root_button_start">Pornire</string>
39-    <string name="home_root_button_restart">Repornire</string>
--
70-    <string name="notification_channel_service_status">Starea de pornire a serviciului</string>
71-    <string name="notification_service_starting">Serviciul Shizuku pornește…</string>
72-    <string name="notification_service_start_failed">Pornirea serviciului Shizuku a eșuat.</string>
73-    <string name="notification_service_start_no_root">Nu s-a putut solicita permisiunea root.</string>
74-    <string name="notification_working">Se lucrează…</string>
75:    <string name="notification_adb_pairing_input_paring_code">Introdu codul de asociere</string>
76:    <string name="notification_adb_pairing_searching_for_service_title">Se caută serviciul de asociere</string>
77:    <string name="notification_adb_pairing_service_found_title">S-a găsit serviciul de asociere</string>
78:    <string name="notification_adb_pairing_working_title">Asociere în curs</string>
79:    <string name="notification_adb_pairing_succeed_title">Asociere reușită</string>
80:    <string name="notification_adb_pairing_failed_title">Asocierea eșuată</string>
81:    <string name="notification_adb_pairing_retry">Încearcă din nou</string>
82-    <string name="permission_label">accesare Shizuku</string>
83-    <string name="permission_description">Permite aplicației să folosească Shizuku.</string>
84-    <string name="permission_warning_template">Permiți <b>%1$s</b> să %2$s\?</string>
85-    <string name="grant_dialog_button_allow_always">Permite tot timpul</string>
86-    <string name="grant_dialog_button_deny">Refuz</string>
--
101-    <string name="dialog_adb_discovery_message">Activează „Depanare wireless” în „Opțiuni dezvoltator”. „Depanarea wireless” se dezactivează automat când se schimbă rețeaua.
102-\n
103-\nReține, nu dezactiva „Opțiuni dezvoltator” sau „Depanare USB”, altfel Shizuku va fi oprit.</string>
104-    <string name="dialog_wireless_adb_not_enabled">Depanarea wireless nu este activată.
105-\nReține că înainte de Android 11, pentru a activa depanarea wireless, conexiunea la computer este o necesitate.</string>
106:    <string name="dialog_adb_pairing_message">Începe asocierea prin următorii pași: „Opțiuni dezvoltator” - „Depanare wireless” - „Asocierea dispozitivului folosind codul de asociere”.
107-\n
108-\nDupă începerea procesului de asociere, vei putea introduce codul de asociere.</string>
109:    <string name="adb_pairing_requires_multi_window">Intră mai întâi în modul ecran divizat (ferestre multiple).</string>
110:    <string name="adb_pairing_requires_multi_window_reason">Sistemul necesită dialogul de asociere întotdeauna vizibil, utilizarea modului ecran divizat este singura modalitate de a lăsa această aplicație și dialogul de sistem vizibile în același timp.</string>
111:    <string name="adb_pairing_tutorial_content_steps">Accesează „Opțiuni dezvoltator” - „Depanare wireless”. Atinge „Asociere dispozitiv cu codul de asociere”, vei vedea un cod din șase cifre.</string>
112:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introdu codul în notificare pentru a finaliza asocierea.</string>
113:    <string name="adb_pairing_tutorial_content_notification_blocked">Procesul de asociere necesită să interacționarea cu o notificare de la Shizuku. Permite lui Shizuku să afișeze notificări.</string>
114:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Unele sisteme (cum ar fi MIUI) nu permit aplicațiilor să acceseze rețeaua atunci când nu sunt vizibile, chiar dacă aplicația folosește serviciul din prim-plan ca standard. Dezactivarea funcțiilor de optimizare a bateriei pentru Shizuku pe astfel de sisteme este necesară.</string>
115-    <string name="home_learn_more_description">Află cum să dezvolți cu Shizuku</string>
116-    <string name="app_management_dialog_adb_is_limited_message">Este foarte posibil ca producătorul dispozitivului să limiteze permisiunea adb.&lt;p&gt;Este posibil să existe o soluție pentru acest sistem în &lt;b&gt;&lt;a href=\"%1$s\"&gt;acest document&lt;/a&gt;&lt;/b&gt;.</string>
117-    <string name="terminal_tutorial_1_description">Dacă există fișiere cu același nume în dosarul selectat, acestea vor fi șterse.
118-\n
119-\nFuncția de export folosește SAF (Storage Access Framework). A fost raportat că MIUI întrerupe funcțiile SAF. Dacă utilizezi MIUI, poate fi necesar să extragi fișierul din apk-ul lui Shizuku sau să-l descarci de pe GitHub.</string>
120-    <string name="terminal_tutorial_3">În cele din urmă, mută fișierele într-un loc unde aplicația de terminal le poate accesa, vei putea folosi %1$s pentru a rula comenzi prin Shizuku.</string>
121-    <string name="terminal_tutorial_3_description">Câteva sfaturi: acordă permisiunea de execuție pentru %1$s și adaugă la %2$s, vei putea folosi %1$s direct.</string>
122-    <string name="rish_description">Cu %1$s, în orice aplicație de terminal, vei putea conecta și interacționa cu shell-urile rulate de Shizuku. &lt;p&gt;Despre utilizarea detaliată %1$s, atinge pentru a vizualiza documentul.</string>
123-    <string name="settings_translation_contributors">Colaboratori de traduceri</string>
124-    <string name="settings_start_on_boot_summary">Pentru dispozitivele root-ate, Shizuku poate porni automat la pornire</string>
125:    <string name="notification_channel_adb_pairing">Asociere prin depanare fără fir</string>
126:    <string name="notification_adb_pairing_stop_searching">Oprire căutare</string>
127:    <string name="notification_adb_pairing_succeed_text">Poți porni serviciul Shizuku acum.</string>
128-    <string name="start_with_root_failed">Nu se poate porni serviciul deoarece permisiunea root nu este acordată sau acest dispozitiv nu este root-at.</string>
129:    <string name="adb_pairing_tutorial_content_left_is_clickable">Reține că partea din stânga a opțiunii \"Depanare fără fir\" este click-abilă, apăsarea acesteia va deschide o pagina nouă. Este incorect să pornești doar comutatorul din dreapta.</string>
130-    <string name="home_app_management_empty">Aplicațiile care au solicitat sau au declarat Shizuku se vor afișa aici.</string>
131-    <string name="home_adb_is_limited_description">Producătorul dispozitivului are permisiuni adb limitate, iar aplicațiile care folosesc Shizuku nu vor funcționa corect. 
132-\n
133-\nDe obicei, această limitare poate fi ridicată prin ajustarea unor opțiuni din „Opțiuni pentru dezvoltatori”. Citește ajutorul pentru detalii despre cum să faci acest lucru.
134-\n

manager/src/main/res/values-cs/strings.xml
54-    <string name="home_status_service_version">Verze %2$s, %1$s</string>
55-    <string name="home_status_service_not_running">%1$s neběží</string>
56-    <string name="home_status_service_is_running">%1$s běží</string>
57-    <string name="home_root_title">Start (pro rootovaná zařízení)</string>
58-    <string name="development_settings">Developer options</string>
59:    <string name="adb_pair_required">Nejprve projděte krok párování.</string>
60-    <string name="adb_error_key_store">Nelze vygenerovat klíč pro bezdrátové ladění.
61-\nMůže to být proto, že je narušen mechanismus úložiště klíčů tohoto zařízení.</string>
62:    <string name="adb_pairing_requires_multi_window_reason">Systém vyžaduje, aby bylo dialogové okno párování vždy viditelné, použití režimu rozdělené obrazovky je jediný způsob, jak nechat tuto aplikaci a systémový dialog viditelný současně.</string>
63:    <string name="adb_pairing_requires_multi_window">Nejprve prosím přejděte do režimu rozdělené obrazovky (více oken).</string>
64:    <string name="dialog_adb_pairing_message">Začněte párovat podle následujících kroků: „Možnosti pro vývojáře“ - „Bezdrátové ladění“ - „Párování zařízení pomocí párovacího kódu“.
65-\n
66-\nPo zahájení procesu párování budete moci zadat párovací kód.</string>
67-    <string name="dialog_wireless_adb_not_enabled">Bezdrátové ladění není povoleno.
68-\nPřed povolením systému Android 11 je pro povolení bezdrátového ladění nutné připojení k počítači.</string>
69-    <string name="cannot_connect_port">Nelze se připojit k bezdrátové ladicí službě.</string>
70-    <string name="dialog_adb_port">Port</string>
71-    <string name="dialog_adb_discovery_message">Povolte „Bezdrátové ladění“ v „Možnosti pro vývojáře“. „Bezdrátové ladění“ je při změně sítě automaticky deaktivováno.
72-\n
73-\nNezapínejte „Možnosti pro vývojáře“ nebo „Ladění USB“, jinak bude Shizuku zastaven.</string>
74-    <string name="paring_code_is_wrong">Chybný kód pro párování.</string>
75:    <string name="dialog_adb_pairing_paring_code">Kód pro párování</string>
76:    <string name="dialog_adb_pairing_discovery">Hledání zařízení pro párování</string>
77:    <string name="dialog_adb_pairing_title">Párovat se zařízením</string>
78:    <string name="adb_pairing">Párování</string>
79-    <string name="dialog_adb_invalid_port">Port je číslo od 1 do 65535.</string>
80-    <string name="home_adb_dialog_view_command_copy_button">Kopírovat</string>
81-    <string name="translation_contributors">JohanyXcz, konggdev</string>
82-    <string name="dialog_adb_discovery">Hledání služby bezdrátového ladění</string>
83-    <string name="home_wireless_adb_title">Spustit pomocí WiFi debuging</string>
--
89-    <string name="grant_dialog_button_deny">Zakázat</string>
90-    <string name="grant_dialog_button_allow_always">Povolit vždy</string>
91-    <string name="permission_warning_template">Povolit aplikaci &lt;/b&gt;%1$s&lt;/b&gt; %2$s\?</string>
92-    <string name="home_terminal_title">Použít Shizuku v terminálových aplikacích</string>
93-    <string name="home_terminal_description">Spouštějte příkazy přes Shizuku v terminálových aplikacích které máte rádi</string>
94:    <string name="adb_pairing_tutorial_title">Spárovat Shizuku s vaším zařízením</string>
95:    <string name="adb_pairing_tutorial_content_steps">Otevřete \"Vývojářská Nastavení\" - \"Bezdrátové ladění\". Klikněte na \"Spárovat zařízení s párovacím kódem\", uvidíte šesti-místný kód.</string>
96:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Zadejte ten kód do oznámení aby jste dokončili párování.</string>
97:    <string name="adb_pairing_tutorial_content_miui_2">Jinak, možná nebudete moct zadat párovací kód do oznámení.</string>
98-    <string name="home_wireless_adb_description_pre_11">Před Androidem 11, připojení k počítači je vyžadováno k povolení Bezdrátového Ladění.</string>
99-    <string name="home_wireless_adb_view_guide_button">Návod krok-za-krokem</string>
100-    <string name="notification_settings">Nastavení oznámení</string>
101-    <string name="settings_use_system_color">Použít systémovou barvu motivu</string>
102-    <string name="terminal_export_files">Exportovat soubory</string>
103-    <string name="terminal_tutorial_1">Prvně, Exportujte soubory kamkoliv chcete. Najdete dva soubory, %1$s a %2$s.</string>
104-    <string name="terminal_tutorial_2">Pak, použijte jakýkoliv textový editor k otevření a upravení %1$s.</string>
105-    <string name="terminal_tutorial_2_description">Jako příklad, pokud chcete použít Shizuku v %1$su, musíte změnit %2$s na %3$s (%4$s je jméno balíčku %1$su).</string>
106-    <string name="terminal_tutorial_3">Nakonec, přesuňte ty soubory někam kde k nim vaše terminálová aplikace může přistupovat a budete moci používat %1$s aby jste pouštěli příkazy přes Shizuku.</string>
107-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Prosím zkuste zakázat a znovu povolit \"Bezdrátové ladění\" pokud nepřestává hledat.</string>
108:    <string name="notification_channel_adb_pairing">Párování bezdrátového ladění</string>
109:    <string name="notification_adb_pairing_input_paring_code">Vložte párovací kód</string>
110:    <string name="notification_adb_pairing_service_found_title">Párovací služba nalezena</string>
111:    <string name="notification_adb_pairing_working_title">Párování probíhá</string>
112:    <string name="notification_adb_pairing_stop_searching">Přestaňte hledat</string>
113:    <string name="notification_adb_pairing_succeed_title">Párování bylo úspěšné</string>
114:    <string name="notification_adb_pairing_succeed_text">Nyní můžete spustit službu Shizuku.</string>
115:    <string name="notification_adb_pairing_failed_title">Párování selhalo</string>
116:    <string name="notification_adb_pairing_retry">Zkusit znovu</string>
117-    <string name="home_wireless_adb_description">Na verzi Android 11 nebo vyšší můžete povolit Bezdrátové ladění a spustit Shizuku přímo z vašeho zařízení, bez připojení k počítači. Přečtěte si prosím prvně návod krok-za-krokem před spuštěním.</string>
118:    <string name="adb_pairing_tutorial_content_notification">Notifikace od Shizuku vám pomůže dokončit párování.</string>
119:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces párování vyžaduje interakci s oznámením od Shizuku. Prosím povolte Shizuku posílat oznámení.</string>
120-    <string name="home_root_description_sui">Pokud používáte Magisk můžete zkusit %1$s. Pro uživatele s rootem to eventuálně nahradí Shizuku. Existující aplikace musí být trochu změněny aby mohly používat %2$s.</string>
121:    <string name="adb_pairing_tutorial_content_finish">Běžte zpátky do Shizuku a spusťte Shizuku.</string>
122:    <string name="adb_pairing_tutorial_content_network">Shizuku potřebuje přístup k lokální síti, který je spravován oprávněním k síti.</string>
123:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Některé systémy (například MIUI) nepovolují aplikacím přístup k síti když nejsou viditelné, i když používají služby na popředí. Prosím zakažte optimalizace baterie na takových systémech.</string>
124-    <string name="home_adb_is_limited_title">Je třeba udělat jeden krok navíc</string>
125-    <string name="home_adb_is_limited_description">Výrobce vašeho zařízení omezil přístup k adb a aplikace používající Shizuku by kvůli tomu nefungovaly správně.
126-\n
127-\nToto omezení může většinou být zakázáno pouze změněním některých možností ve \"Vývojářských Nastaveních\". Prosím přečtěte si stránku podpory pro informace jak toto udělat.
128-\n
129-\nMožná budete muset restartovat Shizuku pro tuto operaci aby měla efekt.</string>
130:    <string name="adb_pairing_tutorial_content_miui">Uživatelé MIUI možná budou muset přepnout styl oznámení na \"Android\" z \"Oznámení\" - \"Lišta Oznámení\" v nastavení systému.</string>
131-    <string name="terminal_tutorial_1_description">Pokir jsou be vybrané složce soubory se stejným jménem budou smazány.
132-\n
133-\nFunkce exportu používá SAF (Storage Access Framework - \"Rámcový přístup k úložišti\"). Je nahlašováno že MIUI rozbíjí funkce SAF. Pokud používáte MIUI, možná budete muset extraktovat ty soubory z apk Shizuku nebo je stáhnout z GitHubu.</string>
134:    <string name="notification_adb_pairing_searching_for_service_title">Hledání párovací služby</string>
135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Prosím pamatujte, levá strana možnosti \"Bezdrátové ladění\" se dá rozkliknout, což otevře novou stranu. Pouhé přepnutí přepínače napravo je nesprávné.</string>
136-</resources>

manager/src/main/res/values-es-rCL/strings.xml
11-    <string name="home_status_service_not_running">%1$s no está activo</string>
12-    <string name="home_status_service_is_running">%1$s está activo</string>
13-    <string name="dialog_requesting_legacy_button_open_shizuku">Abrir Shizuku</string>
14-    <string name="action_about">Acerca de</string>
15-    <string name="development_settings">Opciones de desarrollador</string>
16:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el cuadro de diálogo de emparejamiento esté siempre visible, el uso del modo de pantalla dividida es la única forma de permitir que esta aplicación y el cuadro de diálogo del sistema estén visibles al mismo tiempo.</string>
17:    <string name="adb_pairing_requires_multi_window">Ingrese primero al modo de pantalla dividida (ventanas múltiples).</string>
18-    <string name="dialog_adb_invalid_port">El puerto es un número entero comprendido entre 1 y 65535.</string>
19-    <string name="dialog_adb_port">Puerto</string>
20-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
21-    <string name="home_adb_title">Empiece por conectarse a su computador</string>
22-    <string name="translation_contributors">—Peter Cuevas</string>

manager/src/main/res/values-fil/strings.xml
32-    <string name="home_root_button_restart">Simulan muli</string>
33-    <string name="home_root_button_start">Simulan</string>
34-    <string name="home_root_description_sui">Kung gumagamit ka ng Magisk, subukan mo ang %1$s. Para sa mga may root, dahan-dahan nitong papalitan ang Shizuku. Tandaan, may kaunting pagbabagong kakailanganin ang mga kasalukuyang app para gamitin ang %2$s.</string>
35-    <string name="home_root_description">Pwede ring awtomatikong masimulan ang Shizuku pagka-boot. Kung hindi, maaaring nilimitahan ng iyong sistema o ng third-party na kagamitan ang Shizuku.&lt;br&gt;Sumangguni sa %s.</string>
36-    <string name="home_root_title">Simulan (para sa mga device na may root)</string>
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
48-    <string name="notification_settings">Mga opsyon sa notipikasyon</string>
49-    <string name="development_settings">Mga opsyon ng developer</string>
50:    <string name="adb_pair_required">Sundin muna ang mga hakbang sa pagpapares.</string>
51-    <string name="adb_error_key_store">Hindi makagawa ng susi para sa wireless na pag-debug.
52-\nMaaaring sira ang mekanismo ng KeyStore ng device na ito.</string>
53:    <string name="adb_pairing_requires_multi_window_reason">Kailangan ng sistemang laging makita ang diyalogo ng pagpapares, kaya split-screen mode lang ang paraan para makita ang app na ito at ang diyalogo ng sistema nang sabay.</string>
54:    <string name="adb_pairing_requires_multi_window">Pumunta muna sa split-screen (multi-window) mode.</string>
55:    <string name="dialog_adb_pairing_message">Mangyaring simulan ang pagpapares, pumunta sa: \"Mga opsyon ng developer\" - \"Wireless na pag-debug\" - \"Pinapares ang device gamit ang code ng pagpapares\".
56-\n
57-\nMailalagay mo ang code ng pagpapares pagkatapos magsimula ang proseso ng pagpapares.</string>
58-    <string name="dialog_wireless_adb_not_enabled">Hindi nakabukas ang wireless na pag-debug.
59-\nTandaan, kailangang kumonekta sa kompyuter para mabuksan ang wireless na pag-debug sa Android 10 pababa.</string>
60-    <string name="cannot_connect_port">Hindi makakonekta sa serbisyo ng wireless na pag-debug.</string>
61-    <string name="paring_code_is_wrong">Mali ang code ng pagpapares.</string>
62:    <string name="dialog_adb_pairing_paring_code">Code ng pagpapares</string>
63:    <string name="dialog_adb_pairing_discovery">Hinahanap ang serbisyo ng pagpapares</string>
64:    <string name="dialog_adb_pairing_title">Makipagpares sa device</string>
65:    <string name="adb_pairing">Pagpapares</string>
66-    <string name="dialog_adb_invalid_port">Ang port ay isang integer mula 1 hanggang 65535.</string>
67-    <string name="dialog_adb_port">Port</string>
68-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Mangyaring patayin at buksan ulit ang \"Wireless na pag-debug\" kung sige lang ito sa paghahanap.</string>
69-    <string name="dialog_adb_discovery_message">Buksan ang \"Wireless na pag-debug\" sa \"Mga opsyon ng developer\". Awtomatikong namamatay ang \"Wireless na pag-debug\" kapag may nagbago sa network.
70-\n
--
84-    <string name="home_status_service_version_update">Bersyon %2$s, %1$s&lt;br&gt;Simulan ulit para maka-update patungong bersyon %3$s</string>
85-    <string name="home_status_service_version">Bersyon %2$s, %1$s</string>
86-    <string name="home_status_service_not_running">Hindi tumatakbo ang %1$s</string>
87-    <string name="home_status_service_is_running">Tumatakbo ang %1$s</string>
88-    <string name="translation_contributors">\@Cyndaquissshhh (Hosted Weblate)</string>
89:    <string name="notification_adb_pairing_failed_title">Nagkaproblema sa pagpapares</string>
90:    <string name="notification_adb_pairing_succeed_text">Masisimulan mo na ngayon ang serbisyo ng Shizuku.</string>
91:    <string name="notification_adb_pairing_succeed_title">Matagumpay na nakapagpares</string>
92:    <string name="notification_adb_pairing_working_title">Kasalukuyang nagpapares</string>
93:    <string name="notification_adb_pairing_stop_searching">Ihinto ang paghahanap</string>
94:    <string name="notification_adb_pairing_service_found_title">Nakahanap ng serbisyo sa pagpapares</string>
95:    <string name="notification_adb_pairing_searching_for_service_title">Naghahanap ng serbisyo sa pagpapares</string>
96-    <string name="notification_service_start_no_root">Hindi nakakuha ng pahintulot sa root.</string>
97:    <string name="notification_adb_pairing_input_paring_code">Ilagay ang code ng pagpapares</string>
98:    <string name="notification_channel_adb_pairing">Pagpapares ng wireless na pag-debug</string>
99-    <string name="notification_working">Inaasikaso…</string>
100-    <string name="notification_service_start_failed">Nagkaproblema sa pagsisimula ng serbisyo ng Shizuku.</string>
101-    <string name="notification_service_starting">Nagsisimula ang serbisyo ng Shizuku…</string>
102-    <string name="notification_channel_service_status">Estado sa pagbubukas ng serbisyo</string>
103-    <string name="dialog_stop_message">Ihihinto ang serbisyo ng Shizuku.</string>
--
120-    <string name="grant_dialog_button_deny">Tanggihan</string>
121-    <string name="grant_dialog_button_allow_always">Laging payagan</string>
122-    <string name="permission_warning_template">Payagan ang <b>%1$s</b> na %2$s\?</string>
123-    <string name="permission_description">Payagan ang app na gamitin ang Shizuku.</string>
124-    <string name="permission_label">ma-access ang Shizuku</string>
125:    <string name="notification_adb_pairing_retry">Subukan ulit</string>
126-    <string name="starter">Panimula</string>
127-    <string name="start_with_root_failed">Hindi masimulan ang serbisyo sapagkat walang pahintulot sa root o hindi na-root ang device na ito.</string>
128-    <string name="dialog_cannot_open_browser_title">Hindi mabuksan ang browser</string>
129-    <string name="toast_copied_to_clipboard">Nakopya sa clipboard ang
130-\n%s</string>

manager/src/main/res/values-ca/strings.xml
4-\n
5-\nTingueu en compte que no desactiveu les \"Opcions de desenvolupador\" ni la \"depuració USB\", o Shizuku s\'aturarà.</string>
6-    <string name="home_wireless_adb_description_pre_11">Abans d\'Android 11, cal connectar-se a un ordinador per habilitar la depuració sense fil.</string>
7-    <string name="dialog_requesting_legacy_button_open_shizuku">Obre Shizuku</string>
8-    <string name="paring_code_is_wrong">El codi de vinculació és incorrecte.</string>
9:    <string name="dialog_adb_pairing_paring_code">Codi d\'aparellament</string>
10:    <string name="dialog_adb_pairing_discovery">S\'està buscant el servei d\'aparellament</string>
11:    <string name="dialog_adb_pairing_title">Vincula amb el dispositiu</string>
12:    <string name="adb_pairing">Maridatge</string>
13-    <string name="dialog_adb_invalid_port">El port és un nombre enter que va de l\'1 al 65535.</string>
14-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Si us plau, proveu de desactivar i activar \"Depuració sense fil\" si continua cercant.</string>
15-    <string name="dialog_adb_discovery">Cercant servei de depuració sense fil</string>
16-    <string name="home_wireless_adb_view_guide_button">Guia pas a pas</string>
17-    <string name="home_wireless_adb_title">Comenceu mitjançant la depuració sense fil</string>

manager/src/main/res/values-az/strings.xml
16-    <string name="grant_dialog_button_deny">Ləğv et</string>
17-    <string name="grant_dialog_button_allow_always">Hər zaman icazə ver</string>
18-    <string name="permission_warning_template"><b>%1$s</b> - ya %2$s üçün icazə verilsin\?</string>
19-    <string name="permission_description">Proqramın Shizukudan istifadə etməsinə icazə verin</string>
20-    <string name="permission_label">Shizukuya daxil olun</string>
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
31-    <string name="notification_working">İşləyir…</string>
32-    <string name="notification_service_start_no_root">Root icazəsini tələb etmək alınmadı.</string>
33-    <string name="notification_service_start_failed">Shizuku servisini başlatmaq mümkün olmadı</string>
34-    <string name="notification_service_starting">Shizuku servisi başladılır…</string>
35-    <string name="notification_channel_service_status">Xidmətin başlama statusu</string>
--
75-    <string name="home_root_button_restart">Yenidən Başlat</string>
76-    <string name="home_root_button_start">Başlat</string>
77-    <string name="home_root_description_sui">Magisk istifadə edirsinizsə, %1$s istifadə edə bilərsiniz. Root istifadəçiləri üçün o, nəticədə Shizuku əvəz edəcək. Qeyd edək ki, %2$s-dan istifadə etmək üçün mövcud proqramlar bir az dəyişməlidir.</string>
78-    <string name="home_root_description">Bundan əlavə, Shizuku yüklənərkən avtomatik olaraq işə salına bilər. Əks-təqdirdə , sisteminizin və ya üçüncü tərəf alətlərin Shizuku-nu məhdudlaşdırıb-məhdudlaşdırdığını yoxlayın.&lt;br&gt;Siz %s-ə müraciət edə bilərsiniz.</string>
79-    <string name="home_root_title">Başlat (root edilmiş cihazlar üçün)</string>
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
91-    <string name="notification_settings">Bildiriş seçimləri</string>
92-    <string name="development_settings">Tərtibatçı seçimləri</string>
93:    <string name="adb_pair_required">Lütfən, əvvəlcə cütləşmə mərhələsini keçin.</string>
94-    <string name="adb_error_key_store">Simsiz debaq üçün açar yaratmaq mümkün deyil.
95-\nBunun səbəbi bu cihazın KeyStore mexanizminin xarab olması ola bilər.</string>
96:    <string name="adb_pairing_requires_multi_window_reason">Sistem cütləşmə dialoqunun həmişə görünməsini tələb edir, bölünmüş ekran rejimindən istifadə bu proqram və sistem dialoqunun eyni vaxtda görünməsinə imkan verən yeganə yoldur.</string>
97:    <string name="adb_pairing_requires_multi_window">Əvvəlcə bölünmüş ekran (çoxu pəncərə) rejiminə daxil olun.</string>
98:    <string name="dialog_adb_pairing_message">Zəhmət olmasa, aşağıdakı addımlarla cütləşdirmə etməyə başlayın: \"Tərtibatçı Seçimləri\" - \"Simsiz debaq\" - \"Cütləşdirmə kodundan istifadə edərək cihazın cütləşdirilməsi\".
99-\n
100-\nCütləşdirmə prosesi başladıqdan sonra siz cütləşdirmə kodunu daxil edə biləcəksiniz</string>
101-    <string name="dialog_wireless_adb_not_enabled">Simsiz debaq aktiv edilməyib.
102-\nQeyd edək ki, Android 11-dən əvvəl simsiz debaqı aktivləşdirmək üçün kompüter bağlantısı mütləqdir.</string>
103-    <string name="cannot_connect_port">Simsiz debaq cihazına qoşulmaq mümkün olmadı</string>
104-    <string name="paring_code_is_wrong">Cütləşmə kodu yanlışdır</string>
105:    <string name="dialog_adb_pairing_paring_code">Cütləşmə kodu</string>
106:    <string name="dialog_adb_pairing_discovery">Cütləşdirmə servisi axtarılır</string>
107:    <string name="dialog_adb_pairing_title">Cihaz ilə cütləşdir</string>
108:    <string name="adb_pairing">Cütləşmə</string>
109-    <string name="dialog_adb_invalid_port">Port 1 ilə 65535 arasında dəyişən tam ədəddir.</string>
110-    <string name="dialog_adb_port">Port</string>
111-    <string name="dialog_adb_discovery_message">Lütfən, \"Tərtibatçı seçimləri\"ndə \"Simsiz Debaq\" funksiyasını aktivləşdirin. Şəbəkə dəyişdikdə \"Simsiz Debaq\" avtomatik olaraq söndürülür.
112-\n
113-\nQeyd edək ki, Tərtibatçı seçimlərini, USB Debaqı və ya Shizuku-nu söndürməyin</string>

manager/src/main/res/values-sl/strings.xml
1-<?xml version="1.0" encoding="utf-8"?>
2-<resources>
3:    <string name="notification_adb_pairing_succeed_title">Seznanitev uspešna</string>
4:    <string name="notification_adb_pairing_working_title">Seznanitev v teku</string>
5:    <string name="notification_adb_pairing_stop_searching">Ustavi iskanje</string>
6:    <string name="notification_adb_pairing_service_found_title">Storitev za seznanjanje najdena</string>
7:    <string name="notification_adb_pairing_searching_for_service_title">Iskanje storitve za seznanjanje</string>
8:    <string name="notification_adb_pairing_input_paring_code">Vnesite seznantitveno kodo</string>
9:    <string name="notification_channel_adb_pairing">Seznanjanje brezžičnega razhroščevanja</string>
10-    <string name="notification_working">V teku…</string>
11-    <string name="notification_service_start_no_root">Neuspešna zahteva za root dovoljenje.</string>
12-    <string name="notification_service_start_failed">Zagon storitve Shizuku ni uspel.</string>
13-    <string name="notification_service_starting">Storitev Shizuku se zaganja…</string>
14-    <string name="notification_channel_service_status">Status zagona storitve</string>
--
18-    <string name="action_about">O</string>
19-    <string name="settings_use_system_color">Uporabi sistemsko barvo teme</string>
20-    <string name="settings_start_on_boot_summary">Za naprave z rootom, se lahko Shizuku zažene avtomatsko na zagonu</string>
21-    <string name="settings_start_on_boot">Zaženi na zagonu (root)</string>
22-    <string name="settings_translation_summary">Pomagajte nam prevajati %s v vaš jezik</string>
23:    <string name="dialog_adb_pairing_message">Prosimo, začnite z seznanitvijo po teh korakih: \"Nastavitve za razvijalce\" - \"Seznanjanje naprave z seznantitveno kodo\".
24-\n
25-\nKo se proces seznanjanja začne, boste lahko vnesli kodo za seznanitev.</string>
26-    <string name="dialog_wireless_adb_not_enabled">Brezžično razhroščevanje ni omogočeno.
27-\nPozor! Pred Androidom 11, je za omogočanje brezžičnega razhroščevanja potreben računalnik.</string>
28-    <string name="cannot_connect_port">Povezava z storitvijo za brezžično razhroščevanje se ne more vzpostaviti.</string>
29-    <string name="paring_code_is_wrong">Koda za seznanitev je napačna.</string>
30:    <string name="dialog_adb_pairing_paring_code">Koda za seznanitev</string>
31:    <string name="dialog_adb_pairing_discovery">Iskanje storitve za seznanjanje</string>
32:    <string name="dialog_adb_pairing_title">Seznani z napravo</string>
33:    <string name="adb_pairing">Seznanjanje</string>
34-    <string name="dialog_adb_invalid_port">Vrata so število v obsegu od 1 do 65535.</string>
35-    <string name="home_adb_description">Za naprave brez root-a, potrebujete adb, da zaženete Shizuku (potrebna je računalniška povezava). Ta proces je potrebno ponoviti vsakič, ko se naprava ponovno zažene. Prosimo <b><a href="%1$s">preberite pomoč</a></b>.</string>
36-    <string name="dialog_adb_port">Vrata</string>
37-    <string name="dialog_adb_discovery_message">Prosimo omogočite \"Brezžično razhroščevanje\" v \"Nastavitvah za razvijalce\". \"Brezžično razhroščevanje\" je avtomatsko onemogočeno, ko se spremeni omrežje.
38-\n

manager/src/main/res/values-hu/strings.xml
24-    <!-- Adb -->
25-    <string name="dialog_adb_discovery">Vezeték nélküli hibakereső szolgáltatás keresése</string>
26-    <string name="dialog_adb_discovery_message">Engedélyezze a \"Vezeték nélküli hibakeresés\"t a \"Fejlesztői lehetőségek\"nél. A \"Vezeték nélküli hibakeresés\" hálózatváltáskor auto. le van tiltva.\n\nMegj.: ne tiltsa le a \"Fejlesztői lehetőségek\"et vagy az \"USB hibakeresés\"t, ekkor a Shizuku le fog állni.</string>
27-    <string name="dialog_adb_port">Port</string>
28-    <string name="dialog_adb_invalid_port">A port egy 1 és 65535 közötti egész szám.</string>
29:    <string name="adb_pairing">Párosítás</string>
30:    <string name="dialog_adb_pairing_title">Párosítás a készülékkel</string>
31:    <string name="dialog_adb_pairing_discovery">Párosítási szolgáltatás keresése</string>
32:    <string name="dialog_adb_pairing_paring_code">Párosítási kód</string>
33-    <string name="paring_code_is_wrong">Hibás a párosítási kód.</string>
34-    <string name="cannot_connect_port">Nem lehet csatlakozni a vezeték nélküli hibakereső szolgáltatáshoz.</string>
35-    <string name="dialog_wireless_adb_not_enabled">Vezeték nélküli hibakeresés nincs engedélyezve.\nNe feledje, hogy az Android 11 előtt a vezeték nélküli hibakeresés engedélyezéséhez számítógépes csatlakozásra van szükség.</string>
36:    <string name="dialog_adb_pairing_message">Kezdje el a párosítást a következő lépésekkel: \"Fejlesztői lehetőségek\" - \"Vezeték nélküli hibakeresés\" - \"Eszköz párosítása párosítási kóddal\".\n\nA párosítási folyamat megkezdése után beírhatja a párosítási kódot.</string>
37:    <string name="adb_pairing_requires_multi_window">Kérjük, először lépjen az osztott képernyős (több ablakos) módba.</string>
38:    <string name="adb_pairing_requires_multi_window_reason">A rendszer megköveteli, hogy a párosítási párbeszédpanel mindig látható legyen, az osztott képernyős mód az egyetlen módja annak, hogy ez az alkalmazás és a rendszer párbeszédpanel egyszerre látható legyen.</string>
39-    <string name="adb_error_key_store">Nem sikerült létrehozni a kulcsot a vezeték nélküli hibakereséshez.\nEz azért lehet, mert az eszköz KeyStore mechanizmusa meghibásodott.</string>
40:    <string name="adb_pair_required">Kérjük először végezze el a párosítási lépést.</string>
41-    <string name="development_settings">Fejlesztői lehetőségek</string>
42-    <string name="notification_settings">Értesítési lehetőségek</string>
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
54-    <!-- Home - Root -->
55-    <string name="home_root_title">Indítás (rootolt eszközökhöz)</string>
56-    <string name="home_root_description"><![CDATA[Ezenkívül a Shizuku automatikusan elindítható rendszerindításkor. Ha nem, ellenőrizze, hogy rendszere vagy harmadik féltől származó eszközei nem korlátozták-e a Shizukut.<br>A következőre hivatkozhat: %s.]]></string>
57-    <string name="home_root_description_sui"><![CDATA[Ha Magisk-et használ, megpróbálhatja a %1$s-t. A root felhasználók számára végül felváltja a Shizukut. Megj.: a meglévő alkalmazásokat kissé módosítani kell a %2$s használatához.]]></string>
58-    <string name="home_root_button_start">Indítás</string>
--
112-    <string name="notification_channel_service_status">Szolgáltatásindítási állapot</string>
113-    <string name="notification_service_starting">A Shizuku szolgáltatás indul…</string>
114-    <string name="notification_service_start_failed">A Shizuku szolgáltatás indítása nem sikerült.</string>
115-    <string name="notification_service_start_no_root">Nem sikerült root engedélyt kérni.</string>
116-    <string name="notification_working">Dolgozom…</string>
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
127-    <!-- Permission related, appears in system permission UI -->
128-    <string name="permission_group_label" translatable="false">Shizuku</string>
129-    <string name="permission_group_description" translatable="false">@string/permission_label</string>
130-    <string name="permission_label">Shizuku hozzáférés</string>
131-    <string name="permission_description">Engedélyezze az app számára a Shizuku használatát.</string>

manager/src/main/res/values-pl/strings.xml
21-    <string name="settings_black_night_theme_summary">Użyj czysto-czarnego motywu gdy tryb nnocny jest włączony</string>
22-    <string name="settings_language">Język</string>
23-    <string name="settings_title">Ustawienia</string>
24-    <string name="home_root_title">Start (dla urządzeń zrootowanych)</string>
25-    <string name="development_settings">Opcje developerskie</string>
26:    <string name="adb_pair_required">Najpierw przejdż przez krok parowania.</string>
27-    <string name="cannot_connect_port">Nie można połączyć usługi bezprzewodowego debugowania.</string>
28-    <string name="paring_code_is_wrong">Kod parowania jest błędny.</string>
29:    <string name="dialog_adb_pairing_paring_code">Kod parowania</string>
30:    <string name="dialog_adb_pairing_discovery">Szukanie usługi parowania</string>
31:    <string name="dialog_adb_pairing_title">Sparuj z urządzeniem</string>
32:    <string name="adb_pairing">Parowanie</string>
33-    <string name="dialog_requesting_legacy_button_open_shizuku">Otwórz Shizuku</string>
34-    <string name="dialog_cannot_open_browser_title">Nie można uruchomić przeglądarki</string>
35-    <string name="start_with_root_failed">Nie można uruchomić usługi ponieważ nie przyznano uprawnień root lub urządzenie nie jest zrootowane.</string>
36-    <string name="home_app_management_view_authorized_apps">Kliknij aby zarządzać autoryzowanymi aplikacjami</string>
37-    <string name="home_app_management_title">Zarządzanie aplikacjami</string>
--
55-    <string name="grant_dialog_button_allow_always">Zawsze zezwalaj</string>
56-    <string name="grant_dialog_button_deny">Odmów</string>
57-    <string name="permission_warning_template">Zezwolić aplikacji <b>%1$s</b> na %2$s\?</string>
58-    <string name="dialog_adb_invalid_port">Port to liczba całkowita z zakresu od 1 do 65535.</string>
59-    <string name="home_adb_dialog_view_command_message">&lt;font face=monospace&gt;%1$s&lt;/font&gt;&lt;br&gt;&lt;br&gt;*Jest jeszcze kilka innych kwestii. Potwierdź, że najpierw przeczytałeś pomoc.</string>
60:    <string name="adb_pairing_requires_multi_window_reason">System wymaga ciągle otwartego okna parowania, używanie trybu podzielonego ekranu jest jedyną opcją aby korzystać z aplikacji i okna parowania w jednej chwili.</string>
61-    <string name="terminal_export_files">Eksportuj pliki</string>
62:    <string name="dialog_adb_pairing_message">Proszę rozpocznij parowanie podejmując następujące czynności: \"Opcje dla programistów\" - \"Bezprzewodowe debugowanie\" - \"Sparuj urządzenie używając kodu parowania\".
63-\n
64-\nPo rozpoczęciu procesu parowania będziesz w stanie wpisać kod parowania.</string>
65:    <string name="adb_pairing_requires_multi_window">Proszę, uruchom najpierw tryb podzielonego ekranu.</string>
66-    <string name="settings_user_interface">Wygląd</string>
67-    <string name="home_root_description_sui">Jeśli używasz Magisk, możesz spróbować %1$s. Dla użytkowników roota, zamieni to Shizuku. Uwaga, istniejące aplikację muszą się dostosować by używać %2$s.</string>
68-    <string name="home_terminal_title">Używaj Shizuku w aplikacjach terminala</string>
69-    <string name="home_terminal_description">Uruchamiaj komendy przez Shizuku w aplikacjach terminala jakie lubisz</string>
70-    <string name="home_learn_more_description">Dowiedz się, jak programować za pomocą Shizuku</string>
--
102-    <string name="app_management_dialog_adb_is_limited_message">Jest duże prawdopodobieństwo, że producent urządzenia ogranicza możliwości ADB.&lt;p&gt;Może być rozwiązanie dla twojego systemu w &lt;b&gt; &lt;a href=\"%1$s\"&gt;tym dokumencie&lt;/a&gt;&lt;/b&gt;.</string>
103-    <string name="rish_description">Z %1$s, w każdej aplikacji terminala, będziesz mógł połączyć się i wykonywać interakcje z shellem działającym w Shizuku.&lt;p&gt;O szczegółowym użyciu %1$s, dotknij by pokazać dokument.</string>
104-    <string name="dialog_legacy_not_support_message">Stare Shizuku utraciło wsparcie w marcu 2019 roku. Oraz stare Shizuku nie działa na nowszych wersjach Androida.&lt;p&gt;Poproś developera &lt;b&gt;%1$s&lt;/b&gt; o aktualizację.</string>
105-    <string name="home_wireless_adb_description">Od systemu Android w wersji 11 możesz używać debugowania za pomocą sieci Wifi i za pomocą tego uruchamiać Shizuku bezpośrednio z urządzenia, bez potrzeby podłączania do komputera.&lt;p&gt;Przejrzyj instrukcje krok po kroku żeby dowiedzieć się jak to skonfigurować.</string>
106-    <string name="home_wireless_adb_description_pre_11">Dla systemów Android w wersji 10 i starszej wymagane jest podłączenie do komputera w celu uruchomienia debugowania za pomocą sieci Wifi.</string>
107:    <string name="adb_pairing_tutorial_content_miui">Użytkownicy MIUI mogą potrzebować zmiany stylu powiadomień na \"Android\". Zmiana ta jest możliwa w menu ustawień systemu \"Powiadomienia\" - \"Styl powiadomień\".</string>
108:    <string name="notification_channel_adb_pairing">Parowanie debugowania bezprzewodowego</string>
109:    <string name="notification_adb_pairing_input_paring_code">Wprowadź kod parowania</string>
110:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Wprowadź kod parowania w okienku powiadomienia aby ukończyć parowanie.</string>
111:    <string name="adb_pairing_tutorial_content_notification">Powiadomienie od Shizuku pomoże w dokończeniu parowania.</string>
112:    <string name="adb_pairing_tutorial_content_steps">Wejdź w menu \"Opcje programistyczne\" - \"Debugowanie bezprzewodowe\". Tapnij \"Sparuj urządzenie przy pomocy kodu parowania\" i zobaczysz 6-cio cyfrowy kod parowania.</string>
113:    <string name="notification_adb_pairing_retry">Ponów</string>
114:    <string name="notification_adb_pairing_failed_title">Parowanie nie powiodło się</string>
115:    <string name="adb_pairing_tutorial_title">Sparuj Shizuku ze swoim urządzeniem</string>
116-    <string name="home_wireless_adb_view_guide_button">Instrukcja krok po kroku</string>
117:    <string name="adb_pairing_tutorial_content_finish">Wróć do aplikacji Shizuku i uruchom Shizuku.</string>
118:    <string name="notification_adb_pairing_searching_for_service_title">Wyszukiwanie usługi parowania</string>
119:    <string name="notification_adb_pairing_service_found_title">Znaleziono usługę parowania</string>
120:    <string name="notification_adb_pairing_stop_searching">Przestań szukać</string>
121:    <string name="notification_adb_pairing_working_title">Parowanie w trakcie</string>
122:    <string name="notification_adb_pairing_succeed_title">Parowanie przebiegło pomyślnie</string>
123:    <string name="notification_adb_pairing_succeed_text">Możesz teraz wystartować usługę Shizuku.</string>
124-    <string name="notification_settings">Ustawienia powiadomień</string>
125:    <string name="adb_pairing_tutorial_content_notification_blocked">Proces parowania wymaga twojej interakcji z powiadomieniem od Shizuku. Zezwol Shizuku na wyświetlanie powiadomień.</string>
126-    <string name="home_adb_is_limited_description">Producent Twojego urządzenia ograniczył uprawnienia adb, a aplikacje korzystające z Shizuku nie będą działać poprawnie.
127-\n
128-\nZwykle to ograniczenie można znieść, dostosowując niektóre opcje w „Opcjach programisty”. Przeczytaj pomoc, aby dowiedzieć się, jak to zrobić.
129-\n
130-\nMoże być konieczne ponowne uruchomienie Shizuku, aby operacja zaczęła obowiązywać.</string>
131-    <string name="home_adb_is_limited_title">Musisz zrobić dodatkowy krok</string>
132-    <string name="home_app_management_empty">Tutaj pojawią się aplikacje, które zażądały lub zadeklarowały Shizuku.</string>
133:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Niektóre systemy (takie jak MIUI) nie zezwalają aplikacjom na dostęp do sieci, gdy nie są one widoczne, nawet jeśli aplikacja standardowo korzysta z usługi pierwszego planu. Proszę wyłączyć funkcje optymalizacji baterii dla Shizuku w takich systemach.</string>
134:    <string name="adb_pairing_tutorial_content_network">Shizuku potrzebuje dostęp do sieci lokalnej. Jest kontrolowany przez pozwolenie sieciowe.</string>
135:    <string name="adb_pairing_tutorial_content_left_is_clickable">Należy pamiętać, że lewą część opcji „Debugowanie sieci bezprzewodowej” można kliknąć, dotknięcie jej spowoduje otwarcie nowej strony. Jedynie włączenie przełącznika po prawej stronie jest nieprawidłowe.</string>
136:    <string name="adb_pairing_tutorial_content_miui_2">W przeciwnym razie wprowadzenie kodu parowania z powiadomienia może nie być możliwe.</string>
137-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Proszę spróbować wyłączyć i włączyć ponownie \"Debugowanie bezprzewodowe\" jeśli nadal szuka.</string>
138-    <string name="settings_use_system_color">Użyj systemowego motywu kolorystycznego</string>
139-</resources>

manager/src/main/res/values-id/strings.xml
3-    <string name="home_status_service_version_update">Versi %2$s, %1$s &lt;br&gt; Mulai ulang untuk upgrade ke versi %3$s</string>
4-    <string name="home_adb_description">Untuk perangkat tanpa akses root, Anda harus menggunakan adb untuk memulai Shizuku (perlu terhubung dengan komputer). Proses ini harus diulang setiap kali perangkat di-restart. Harap <b><a href="%1$s">baca dokumentasi</a></b> untuk info lebih lanjut.</string>
5-    <string name="dialog_adb_discovery_message">Harap aktifkan \"Debug Nirkabel (Wireless Debugging)\" pada \"Pilihan Pengembang (Developer Option)\". Opsi \"Debug Nirkabel\" akan nonaktif otomatis saat koneksi berubah.
6-\n
7-\nSebagai catatan, jangan nonaktifkan \"Pilihan Pengembang\" atau \"Debug USB\", karena Shizuku akan terhenti.</string>
8:    <string name="dialog_adb_pairing_message">Harap mulai penyambungan melalui langkah berikut: \"Pilihan Pengembang\" – \"Debug Nirkabel\" – \"Sambungkan perangkat dengan kode penghubung\".
9-\n
10-\nSetelah penyambungan dimulai, Anda akan diminta untuk memasukkan kode penghubung.</string>
11:    <string name="adb_pairing_requires_multi_window_reason">Sistem mengharuskan dialog penyambungan untuk selalu terlihat, hal ini hanya bisa diakali dengan mode layar pisah (split-screen) untuk membuat Shizuku dan dialog sistem muncul secara bersamaan.</string>
12-    <string name="home_root_description">Sebagai tambahan, Shizuku bisa dimulai secara otomatis saat perangkat dimulai. Kalau hal ini tak bisa dilakukan, harap cek apakah sistem Anda atau aplikasi pihak-ketiga telah membatasi Shizuku.&lt;br&gt;Lebih lanjut, cek %s.</string>
13-    <string name="home_learn_more_description">Pelajari cara mengembangkan dengan Shizuku</string>
14-    <string name="terminal_tutorial_1">Pertama, Ekspor file ke tempat mana pun yang Anda mau. Anda akan mendapatkan dua file, yaitu %1$s dan %2$s.</string>
15-    <string name="terminal_tutorial_1_description">Jika ada file bernama sama pada folder tersebut, maka file tersebut akan ditimpa.
16-\n
--
34-    <string name="dialog_adb_discovery">Mencari layanan debug nirkabel</string>
35-    <string name="dialog_adb_port">Port</string>
36-    <string name="dialog_adb_invalid_port">Port adalah integer antara 1 sampai 65535.</string>
37-    <string name="dialog_wireless_adb_not_enabled">Debug nirkabel belum diaktifkan.
38-\nSebagai catatan, Anda harus terhubung ke komputer untuk mengaktifkan debug nirkabel pada perangkat sebelum Android 11.</string>
39:    <string name="adb_pairing">Sambungkan</string>
40:    <string name="dialog_adb_pairing_title">Sambungkan dengan perangkat</string>
41:    <string name="dialog_adb_pairing_discovery">Mencari layanan penyambung</string>
42:    <string name="dialog_adb_pairing_paring_code">Kode penghubung</string>
43-    <string name="paring_code_is_wrong">Kode penghubung tidak sesuai.</string>
44-    <string name="cannot_connect_port">Gagal menyambungkan ke layanan debug nirkabel.</string>
45:    <string name="adb_pairing_requires_multi_window">Harap pindah ke mode layar pisah (split-screen) terlebih dahulu.</string>
46-    <string name="adb_error_key_store">Gagal membuat kunci untuk debug nirkabel.
47-\nHal ini bisa terjadi karena mekanisme KeyStore pada perangkat ini mengalami kerusakan.</string>
48:    <string name="adb_pair_required">Harap lakukan penyambungan terlebih dahulu.</string>
49-    <string name="development_settings">Pilihan pengembang</string>
50-    <string name="home_root_title">Mulai (untuk perangkat dengan root)</string>
51-    <string name="home_root_description_sui">Jika Anda menggunakan Magisk, Anda bisa coba %1$s. Untuk pengguna root, hal ini perlahan akan menggantikan Shizuku. Sebagai catatan, aplikasi yang sudah ada harus disesuaikan sedikit untuk menggunakan %2$s.</string>
52-    <string name="home_root_button_start">Mulai</string>
53-    <string name="home_root_button_restart">Mulai ulang</string>
--
98-    <string name="dialog_requesting_legacy_title">%1$s meminta akses Shizuku kuno</string>
99-    <string name="dialog_requesting_legacy_message">&lt;b&gt;%1$s&lt;/b&gt; memiliki dukungan Shizuku modern, namun meminta akses Shizuku kuno. Hal ini bisa terjadi karena Shizuku tidak aktif, harap periksa di aplikasi Shizuku. &lt;p&gt;Shizuku Kuno sudah dihentikan sejak Maret 2019.</string>
100-    <string name="dialog_requesting_legacy_button_open_shizuku">Buka Shizuku</string>
101-    <string name="rish_description">Dengan %1$s, di aplikasi terminal mana pun, Anda dapat terhubung dan berinteraksi dengan shell yang dijalankan oleh Shizuku. &lt;p&gt;Tentang detail penggunaan %1$s, ketuk untuk melihat dokumen.</string>
102-    <string name="home_wireless_adb_description_pre_11">Sebelum Android 11, koneksi ke komputer diperlukan untuk mengaktifkan debug Nirkabel.</string>
103:    <string name="adb_pairing_tutorial_content_miui">Pengguna MIUI mungkin perlu mengubah gaya pemberitahuan ke \"Android\" dari \"Pemberitahuan\" - \"Bayangan pemberitahuan\" di pengaturan sistem.</string>
104-    <string name="home_wireless_adb_description">Pada Android 11 atau yang lebih baru, Anda dapat mengaktifkan debug Nirkabel dan memulai Shizuku langsung dari perangkat Anda, tanpa menyambungkan ke komputer.&lt;p&gt;Silakan lihat panduan langkah demi langkah terlebih dahulu.</string>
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
119-    <string name="notification_settings">Pengaturan notifikasi</string>
120:    <string name="adb_pairing_tutorial_content_notification_blocked">Proses penyambungan membutuhkan Anda untuk berinteraksi dengan notifikasi dari Shizuku. Mohon izinkan Shizuku untuk mengirim pemberitahuan.</string>
121-    <string name="home_wireless_adb_view_guide_button">Panduan langkah demi langkah</string>
122:    <string name="adb_pairing_tutorial_content_finish">Kembali ke Shizuku dan mulai Shizuku.</string>
123:    <string name="adb_pairing_tutorial_content_left_is_clickable">Harap dicatat, bagian kiri dari opsi \"Debug nirkabel \" dapat diklik, mengetuknya akan membuka halaman baru. Hanya menyalakan sakelar di sebelah kanan yang salah.</string>
124:    <string name="adb_pairing_tutorial_content_miui_2">Jika tidak, Anda mungkin tidak dapat memasukan kode penyandingan dari notifikasi.</string>
125:    <string name="adb_pairing_tutorial_content_network">Shizuku membutuhkan akses ke jaringan lokal. Itu dikontrol oleh izin jaringan.</string>
126:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Beberapa sistem (seperti MIUI) melarang aplikasi untuk mengakses jaringan ketika tidak terlihat, bahkan jika aplikasi berjalan dilatar depan. Tolong matikan fitur optimisasi baterai untuk Shizuku pada sistem tersebut.</string>
127-    <string name="settings_use_system_color">Gunakan tema warna sistem</string>
128-    <string name="home_adb_is_limited_description">Produsen perangkat Anda telah membatasi izin adb dan aplikasi yang menggunakan Shizuku tidak akan berfungsi dengan baik.
129-\n
130-\nBiasanya, batasan ini dapat dihilangkan dengan menyesuaikan beberapa opsi di \"Opsi pengembang\". Silakan baca bantuan untuk detail tentang cara melakukan ini.
131-\n

manager/src/main/res/values-hy/strings.xml
43-    <string name="home_app_management_title">Ծրագրերի տիրապետում</string>
44-    <string name="home_root_button_restart">Վերաբեռնել</string>
45-    <string name="home_root_button_start">Միացնել</string>
46-    <string name="home_root_title">Միացնել (root արած սարքերի համար)</string>
47-    <string name="development_settings">Ծրագրավորողի կարգավորումներ</string>
48:    <string name="adb_pair_required">Խնդրում ենք սկզբում կատարել զուգելու քայլերը։</string>
49-    <string name="adb_error_key_store">Չստացվեց բանակի ստանալ անլար կարգաբերման համար։
50-\nՀնարավոր է, որ այս սարքի KeyStore մեխանիզմը փչացել է։</string>
51:    <string name="adb_pairing_requires_multi_window_reason">Համակարգին անհրաժեշտ է որ զուգման պատուհանը միշտ երևա։ Էկրանի կիսման ռեժիմը միակ միջոցն է որ այս ծրագիրը և զուգման պատուհանը միաժամանակ երևան։</string>
52:    <string name="adb_pairing_requires_multi_window">Սկզբում միացրեք էկրանի կիսման ռեժիմը։</string>
53:    <string name="dialog_adb_pairing_message">Սկսեք զուգելը հետևյալ քայլերով. «Ծրագրավորողի կարգավորումներ» - «Անլար կարգաբերում» - «Զուգել սարքը զուգվելու կոդով»։
54-\n
55-\nԶուգվելու պրոցեսի սկսվելուց հետո դուք կկարողանաք ներմուծել զուգվելու կոդը։</string>
56-    <string name="dialog_wireless_adb_not_enabled">Անլար կարգաբերումը միացված չէ։
57-\nAndroid 11-ից առաջ անլար կարգաբերման համար անհրաժեշտ է համակարգչային կապ։</string>
58-    <string name="cannot_connect_port">Հնարավոր չէ կպնել անլար կարգաբերման ծառայությանը։</string>
59-    <string name="paring_code_is_wrong">Զուգելու կոդը սխալ է։</string>
60:    <string name="dialog_adb_pairing_title">Զուգել սարքի հետ</string>
61:    <string name="dialog_adb_pairing_discovery">Որոնվում է զուգելու ծառայությունը</string>
62:    <string name="dialog_adb_pairing_paring_code">Զուգելու կոդ</string>
63:    <string name="adb_pairing">Զուգավորում</string>
64-    <string name="dialog_adb_invalid_port">Պոռտը թիվ է 1-ի և 65535-ի միջև։</string>
65-    <string name="dialog_adb_port">Պոռտ</string>
66-    <string name="dialog_adb_discovery_message">Խնդրում ենք միացնել «Անլար կարգաբերում»-ը «Ծրագրավորողի կարգավորումներ»-ի մեջ։ «Անլար կարգաբերում»-ը ավտոմատացված ձևով անջատվում է ցանցի փոփոխման ժամանակ։
67-\n
68-\nՉանջատեք «Ծրագրավորողի կարգավորումներ»-ը կամ «USB-ով կարգաբերում»-ը, թե չէ Shizuku-ն կանջատվի։</string>

manager/src/main/res/values/strings.xml
29-    <string name="dialog_adb_discovery">Searching for wireless debugging service</string>
30-    <string name="dialog_adb_discovery_message">Please enable \"Wireless debugging\" in \"Developer options\". \"Wireless debugging\" is automatically disabled when network changes.\n\nNote, do not disable \"Developer options\" or \"USB debugging\", or Shizuku will be stopped.</string>
31-    <string name="dialog_adb_discovery_message_toggle_wireless_debugging">Please try to disable and enable \"Wireless debugging\" if it keeps searching.</string>
32-    <string name="dialog_adb_port">Port</string>
33-    <string name="dialog_adb_invalid_port">Port is an integer ranging from 1 to 65535.</string>
34:    <string name="adb_pairing">Linking</string>
35:    <string name="adb_paired">Linked</string>
36:    <string name="adb_unpair">Unlink</string>
37:    <string name="dialog_adb_pairing_title">Pair with device</string>
38:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
39:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
40-    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
41-    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
42-    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
43:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
44:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
45:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
46-    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
47:    <string name="adb_pair_required">Please go through the pairing step first.</string>
48-    <string name="development_settings">Developer options</string>
49-    <string name="notification_settings">Notification options</string>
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
61-
62-    <!-- Home - Root -->
63-    <string name="home_root_title"><![CDATA[Start (for rooted devices)]]></string>
64-    <string name="home_root_description"><![CDATA[In addition, Shizuku can be started automatically on boot. If not, please check if your system or third-party tools have restricted Shizuku.<br>You can refer to %s.]]></string>
65-    <string name="home_root_description_sui"><![CDATA[If you are using Magisk, you can try %1$s. For root users, it will eventually replace Shizuku. Note, existing applications needs to change a little to use %2$s.]]></string>
--
130-    <string name="notification_channel_service_status">Service start status</string>
131-    <string name="notification_service_starting">Shizuku service is starting…</string>
132-    <string name="notification_service_start_failed">Start Shizuku service failed.</string>
133-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
134-    <string name="notification_working">Working…</string>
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
145-
146-    <!-- Permission related, appears in system permission UI -->
147-    <string name="permission_group_label" translatable="false">Shizuku</string>
148-    <string name="permission_group_description" translatable="false">@string/permission_label</string>
149-    <string name="permission_label">access Shizuku</string>
--
181-    <string name="experimental_network_start_unexpected_error">Unexpected error: %1$s</string>
182-    <string name="home_stop_title">Shizuku is running</string>
183-    <string name="home_stop_description">The Shizuku service is active. You can stop it here.</string>
184-    <string name="home_stop_button">Stop Shizuku</string>
185-
186:    <string name="adb_pair">Link</string>
187:    <string name="adb_pairing_accessibility_label">ADB pairing code capture</string>
188-    <string name="wireless_adb_accessibility_label">Shizuku wireless debugging navigation</string>
189:    <string name="wireless_adb_accessibility_description">Only observes Android Settings and opens the paired device named shizuku on the Wireless debugging screen. It never forgets or unpairs devices.</string>
190-    <string name="wireless_adb_accessibility_enable_hint">Enable the Shizuku wireless debugging navigation service in Accessibility settings, return to Shizuku, and tap Unpair again.</string>
191:    <string name="dialog_adb_pairing_failed">Pairing could not be completed. Check the pairing code and try again.</string>
192:    <string name="adb_pairing_accessibility_description">Reads the temporary Wireless debugging pairing code when its system dialog is displayed.</string>
193-</resources>

manager/src/main/res/values-sr/strings.xml
17-    <string name="home_adb_title">Pokreni uz pomoć konekcije preko računara</string>
18-    <string name="home_status_service_version_update">Verzija %2$s, %1$s&lt;br&gt;Počni ispočetka zbog ažuriranja na verziju%3$s</string>
19-    <string name="home_status_service_version">Verzija %2$s, %1$s</string>
20-    <string name="home_status_service_not_running">%1$s se ne izvršava</string>
21-    <string name="home_status_service_is_running">%1$s se izvršava</string>
22:    <string name="dialog_adb_pairing_title">Upari sa uređajem</string>
23:    <string name="dialog_adb_pairing_discovery">Traženje uređaja za uparivanje</string>
24:    <string name="dialog_adb_pairing_paring_code">Kód za uparivanje</string>
25-    <string name="paring_code_is_wrong">Kód za uparivanje je pogrešan.</string>
26-    <string name="cannot_connect_port">Nemoguće je povezivanje sa uslugom bežičnog otklanjanje grešaka.</string>
27-    <string name="dialog_wireless_adb_not_enabled">Bežično otklanjanje grešaka nije omogućeno.
28-\nPrimedba: Pre Android-a 11, omogućavanje bežičnog otklanjanja grešaka bilo je uslovljeno postojanjem konekcije sa računarom.</string>
29:    <string name="dialog_adb_pairing_message">"Molim Vas, započnite proces uparivanja prateći sledeće korake: \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\" - \"Uparivanje  uređaja pomoću kóda za uparivanje\".
30-\n
31-\nNakon uspešno izvršenog početka procesa uparivanja, moći ćete da unesete kód za uparivanje."</string>
32:    <string name="adb_pairing_requires_multi_window">Molim Vas, najpre izaberite režim podeljenog ekrana, odnosno režim više prozora.</string>
33-    <string name="adb_error_key_store">Neuspešno generisanje ključa za bežično otklanjanje grešaka.
34-\nOvo je možda iz razloga što je mehanizam skladišta ključeva ovog uređaja neispravan.</string>
35:    <string name="adb_pair_required">Molim Vas, najpre prođite kroz korake za uparivanje uređaja.</string>
36-    <string name="development_settings">Razvojne opcije programera</string>
37-    <string name="notification_settings">Opcije obaveštenja</string>
38:    <string name="adb_pairing_tutorial_title">Uparite Shizuku sa Vašim uređajem</string>
39:    <string name="adb_pairing_tutorial_content_notification">Notifikacija iz Shizuku aplikacije će Vam pomoći da dovršite uparivanje.</string>
40:    <string name="adb_pairing_tutorial_content_steps">Otvorite sekciju \"Razvojne opcije programera\" - \"Bežično otklanjanje grešaka\". Dodirnite \"Uparivanje uređaja pomoću kóda za uparivanje\" i pojaviće Vam se 6-cifreni kód.</string>
41-</resources>

===== 3. Servicio de detección Unlink =====
Archivo: manager/src/main/java/moe/shizuku/manager/adb/WirelessAdbUnpairAccessibilityService.kt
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
    16	 * One-shot navigation to the details of the paired device named "shizuku".
    17	 *
    18	 * The service only receives events from com.android.settings and only acts
    19	 * after an explicit request from the Unpair button.
    20	 *
    21	 * It never invokes Forget or any unpair API. The user performs that action.
    22	 */
    23	class WirelessAdbUnpairAccessibilityService : AccessibilityService() {
    24	
    25	    private val handler = Handler(Looper.getMainLooper())
    26	
    27	    private val scan = Runnable {
    28	        if (!isNavigationRequested(this)) return@Runnable
    29	
    30	        val root = runCatching { rootInActiveWindow }.getOrNull()
    31	            ?: return@Runnable
    32	
    33	        try {
    34	            if (root.packageName?.toString() != SETTINGS_PACKAGE) {
    35	                return@Runnable
    36	            }
    37	
    38	            // Already inside device details. Never interact with this screen.
    39	            if (containsResourceId(root, DETAIL_HEADER_ID) ||
    40	                containsResourceId(root, DETAIL_FORGET_BUTTON_ID)
    41	            ) {
    42	                return@Runnable
    43	            }
    44	
    45	            if (!containsResourceId(root, SETTINGS_LIST_ID) &&
    46	                !containsResourceId(root, ANDROID_LIST_ID)
    47	            ) {
    48	                return@Runnable
    49	            }
    50	
    51	            val bounds = findPairedDeviceRowBounds(root)
    52	                ?: return@Runnable
    53	
    54	            if (isNavigationRequested(this) && tapBounds(bounds)) {
    55	                cancelNavigation(this)
    56	                android.util.Log.i(TAG, "Opened details for paired device shizuku")
    57	            }
    58	        } finally {
    59	            @Suppress("DEPRECATION")
    60	            root.recycle()
    61	        }
    62	    }
    63	
    64	    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
    65	        if (event == null) return
    66	        if (!isNavigationRequested(this)) return
    67	        if (event.packageName?.toString() != SETTINGS_PACKAGE) return
    68	
    69	        handler.removeCallbacks(scan)
    70	        handler.postDelayed(scan, SCAN_DELAY_MS)
    71	    }
    72	
    73	    override fun onInterrupt() {
    74	        handler.removeCallbacks(scan)
    75	    }
    76	
    77	    override fun onDestroy() {
    78	        handler.removeCallbacksAndMessages(null)
    79	        super.onDestroy()
    80	    }
    81	
    82	    private fun containsResourceId(
    83	        node: AccessibilityNodeInfo,
    84	        resourceId: String
    85	    ): Boolean {
    86	        if (!node.isVisibleToUser) return false
    87	        if (node.viewIdResourceName == resourceId) return true
    88	
    89	        for (index in 0 until node.childCount) {
    90	            val child = node.getChild(index) ?: continue
    91	            val found = try {
    92	                containsResourceId(child, resourceId)
    93	            } finally {
    94	                @Suppress("DEPRECATION")
    95	                child.recycle()
    96	            }
    97	
    98	            if (found) return true
    99	        }
   100	        return false
   101	    }
   102	
   103	    private fun findPairedDeviceRowBounds(
   104	        node: AccessibilityNodeInfo
   105	    ): Rect? {
   106	        if (!node.isVisibleToUser) return null
   107	
   108	        if (isPairedDeviceTitle(node)) {
   109	            findPairedDeviceRowAncestorBounds(node)?.let { return it }
   110	        }
   111	
   112	        for (index in 0 until node.childCount) {
   113	            val child = node.getChild(index) ?: continue
   114	            val bounds = try {
   115	                findPairedDeviceRowBounds(child)
   116	            } finally {
   117	                @Suppress("DEPRECATION")
   118	                child.recycle()
   119	            }
   120	
   121	            if (bounds != null) return bounds
   122	        }
   123	        return null
   124	    }
   125	
   126	    private fun isPairedDeviceTitle(
   127	        node: AccessibilityNodeInfo
   128	    ): Boolean {
   129	        if (node.viewIdResourceName != PREFERENCE_TITLE_ID) return false
   130	
   131	        val text = node.text?.toString()?.trim()
   132	        val description = node.contentDescription?.toString()?.trim()
   133	
   134	        return text.equals(DEVICE_NAME, ignoreCase = true) ||
   135	            description.equals(DEVICE_NAME, ignoreCase = true)
   136	    }
   137	
   138	    /**
   139	     * Finds the nearest clickable ancestor only.
   140	     * If that row does not contain the expected device settings widget,
   141	     * the operation fails closed instead of tapping an outer container.
   142	     *
   143	     * Every parent reference obtained here is recycled.
   144	     */
   145	    private fun findPairedDeviceRowAncestorBounds(
   146	        node: AccessibilityNodeInfo
   147	    ): Rect? {
   148	        var parent = node.parent
   149	
   150	        while (parent != null) {
   151	            val next = try {
   152	                if (parent.isClickable) {
   153	                    if (!parent.isVisibleToUser) return null
   154	
   155	                    val hasSettingsWidget =
   156	                        containsResourceId(parent, PAIRED_DEVICE_GEAR_ID) ||
   157	                            containsResourceId(parent, WIDGET_FRAME_ID)
   158	
   159	                    if (!hasSettingsWidget) return null
   160	
   161	                    val bounds = Rect()
   162	                    parent.getBoundsInScreen(bounds)
   163	                    return bounds.takeUnless { it.isEmpty }
   164	                }
   165	
   166	                parent.parent
   167	            } finally {
   168	                @Suppress("DEPRECATION")
   169	                parent.recycle()
   170	            }
   171	
   172	            parent = next
   173	        }
   174	
   175	        return null
   176	    }
   177	
   178	    private fun tapBounds(bounds: Rect): Boolean {
   179	        if (bounds.isEmpty) return false
   180	
   181	        val path = Path().apply {
   182	            moveTo(bounds.exactCenterX(), bounds.exactCenterY())
   183	        }
   184	
   185	        val gesture = GestureDescription.Builder()
   186	            .addStroke(
   187	                GestureDescription.StrokeDescription(path, 0, TAP_DURATION_MS)
   188	            )
   189	            .build()
   190	
   191	        return runCatching {
   192	            dispatchGesture(gesture, null, null)
   193	        }.getOrDefault(false)
   194	    }
   195	
   196	    companion object {
   197	        private const val TAG = "ShizukuWirelessAdb"
   198	        private const val SETTINGS_PACKAGE = "com.android.settings"
   199	
   200	        private const val SETTINGS_LIST_ID =
   201	            "com.android.settings:id/recycler_view"
   202	        private const val ANDROID_LIST_ID = "android:id/list"
   203	        private const val PREFERENCE_TITLE_ID = "android:id/title"
   204	        private const val WIDGET_FRAME_ID = "android:id/widget_frame"
   205	        private const val PAIRED_DEVICE_GEAR_ID =
   206	            "com.android.settings:id/settings_button_no_background"
   207	
   208	        private const val DETAIL_HEADER_ID =
   209	            "com.android.settings:id/entity_header"
   210	        private const val DETAIL_FORGET_BUTTON_ID =
   211	            "com.android.settings:id/button2"
   212	
   213	        private const val DEVICE_NAME = "shizuku"
   214	        private const val PREFS = "wireless_adb_unpair_navigation"
   215	        private const val REQUESTED = "requested"
   216	        private const val REQUESTED_AT = "requested_at_elapsed"
   217	        private const val REQUEST_TIMEOUT_MS = 30_000L
   218	        private val REQUEST_LOCK = Any()
   219	        private const val SCAN_DELAY_MS = 300L
   220	        private const val TAP_DURATION_MS = 60L
   221	
   222	        fun isEnabled(context: Context): Boolean {
   223	            val enabled = Settings.Secure.getString(
   224	                context.contentResolver,
   225	                Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
   226	            ) ?: return false
   227	
   228	            val expected = ComponentName(
   229	                context,
   230	                WirelessAdbUnpairAccessibilityService::class.java
   231	            ).flattenToString()
   232	
   233	            return enabled.split(':').any {
   234	                it.equals(expected, ignoreCase = true)
   235	            }
   236	        }
   237	
   238	        fun requestNavigation(context: Context) {
   239	            synchronized(REQUEST_LOCK) {
   240	                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
   241	                    .edit()
   242	                    .putBoolean(REQUESTED, true)
   243	                    .putLong(REQUESTED_AT, android.os.SystemClock.elapsedRealtime())
   244	                    .apply()
   245	            }
   246	        }
   247	
   248	        fun cancelNavigation(context: Context) {
   249	            synchronized(REQUEST_LOCK) {
   250	                context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
   251	                    .edit()
   252	                    .remove(REQUESTED)
   253	                    .remove(REQUESTED_AT)
   254	                    .apply()
   255	            }
   256	        }
   257	
   258	        private fun isNavigationRequested(context: Context): Boolean {
   259	            return synchronized(REQUEST_LOCK) {
   260	                val preferences = context.getSharedPreferences(PREFS, Context.MODE_PRIVATE)
   261	                if (!preferences.getBoolean(REQUESTED, false)) return@synchronized false
   262	
   263	                val requestedAt = preferences.getLong(REQUESTED_AT, 0L)
   264	                val now = android.os.SystemClock.elapsedRealtime()
   265	                val active = requestedAt > 0L &&
   266	                    now >= requestedAt &&
   267	                    now - requestedAt <= REQUEST_TIMEOUT_MS
   268	
   269	                if (!active) {
   270	                    preferences.edit()
   271	                        .remove(REQUESTED)
   272	                        .remove(REQUESTED_AT)
   273	                        .apply()
   274	                }
   275	
   276	                return@synchronized active
   277	            }
   278	        }
   279	    }
   280	}
    ~/An/Shizuku_Molules    ext-experimental +1 !27 ?16  
