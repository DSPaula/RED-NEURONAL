    ~/An/Shizuku_Molules    ext-experimental❯ >....                                           
        fi
    done

    echo
    echo "===== MAIN MENU ====="
    sed -n '1,220p' manager/src/main/res/menu/main.xml

    echo
    echo "===== EXISTING PAIRING STRINGS ====="
    rg -n -i -C 2 \
      'pair|forget|unpair|emparej|olvidar|desemparej' \
      manager/src/main/res/values/strings.xml \
      manager/src/main/res/values-es/strings.xml
} > "$OUT"

echo "Inspección creada: $OUT"
wc -l "$OUT"
cat "$OUT"
Inspección creada: /tmp/shizuku-home-actions-inspection.txt
1154 /tmp/shizuku-home-actions-inspection.txt
===== AUTOSTART: MANUAL STOP =====
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-1-package dev.dspaula.ext.app;
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-2-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-3-import android.content.BroadcastReceiver;
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-4-import android.content.Context;
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-5-import android.content.Intent;
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-6-import android.os.UserManager;
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-7-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java:8:public final class AutostartBootReceiver extends BroadcastReceiver {
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-9-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-10-    interface BootHandler {
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-11-        void onBootCompleted(Context context, boolean userUnlocked);
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-12-    }
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-13-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-14-    private final BootHandler bootHandler;
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-15-
ext/app/src/main/java/dev/dspaula/ext/app/AutostartBootReceiver.java-16-    public AutostartBootReceiver() {
--
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-6-
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-7-import dev.dspaula.ext.features.autostart.AutostartComponentController;
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-8-
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-9-import java.util.Objects;
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-10-
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-11-/**
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-12- * Applies the persisted Autostart preference to the boot receiver component.
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-13- */
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java:14:public final class AndroidAutostartComponentController
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-15-        implements AutostartComponentController {
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-16-
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-17-    private final Context applicationContext;
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-18-
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-19-    public AndroidAutostartComponentController(Context context) {
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-20-        applicationContext = Objects.requireNonNull(context).getApplicationContext();
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-21-    }
ext/app/src/main/java/dev/dspaula/ext/app/AndroidAutostartComponentController.java-22-
--
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-13-import org.robolectric.annotation.Config;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-14-
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-15-import static org.junit.Assert.assertEquals;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-16-import static org.junit.Assert.assertFalse;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-17-import static org.junit.Assert.assertTrue;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-18-
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-19-@RunWith(RobolectricTestRunner.class)
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-20-@Config(sdk = 35)
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java:21:public class AutostartBootReceiverTest {
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-22-
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-23-    private Context context;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-24-    private UserManager userManager;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-25-    private int calls;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-26-    private boolean receivedUnlocked;
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-27-
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-28-    @Before
ext/app/src/test/java/dev/dspaula/ext/app/AutostartBootReceiverTest.java-29-    public void setUp() {
--
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-41-        )
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-42-    }
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-43-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-44-    override fun onCreate(savedInstanceState: Bundle?) {
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-45-        super.onCreate(savedInstanceState)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-46-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-47-        ExtAppComposition.getInstance(this)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-48-            .getAutostartController()
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt:49:            .onManualStartRequested()
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-50-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-51-        supportActionBar?.setDisplayHomeAsUpEnabled(true)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-52-        supportActionBar?.setHomeAsUpIndicator(R.drawable.ic_close_24)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-53-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-54-        val binding = StarterActivityBinding.inflate(layoutInflater)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-55-        setContentView(binding.root)
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-56-
manager/src/main/java/moe/shizuku/manager/starter/StarterActivity.kt-57-        viewModel.output.observe(this) {
--
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-10-import org.robolectric.RobolectricTestRunner;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-11-import org.robolectric.RuntimeEnvironment;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-12-import org.robolectric.annotation.Config;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-13-
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-14-import static org.junit.Assert.assertEquals;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-15-
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-16-@RunWith(RobolectricTestRunner.class)
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-17-@Config(sdk = 35)
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java:18:public class AndroidAutostartComponentControllerTest {
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-19-
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-20-    private Context context;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-21-    private PackageManager packageManager;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-22-    private ComponentName receiver;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-23-    private AndroidAutostartComponentController controller;
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-24-
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-25-    @Before
ext/app/src/test/java/dev/dspaula/ext/app/AndroidAutostartComponentControllerTest.java-26-    public void setUp() {
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-119-        val signal = CancellationSignal()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-120-        networkStartCancellation = signal
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-121-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-122-        try {
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-123-            val composition = ExtAppComposition.getInstance(this)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-124-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-125-            // Una solicitud manual elimina la supresión por parada manual
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-126-            // y cancela cualquier trabajo automático pendiente.
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:127:            composition.getAutostartController().onManualStartRequested()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-128-
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-129-            val operation = composition.getRuntime().getStartOperation()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-130-            val dialog = MaterialAlertDialogBuilder(this)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-131-                .setTitle(R.string.experimental_network_start_title)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-132-                .setMessage(R.string.experimental_network_start_progress)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-133-                .setNegativeButton(android.R.string.cancel) { _, _ ->
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-134-                    signal.cancel()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-135-                }
--
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-273-                }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-274-                MaterialAlertDialogBuilder(this)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-275-                    .setMessage(R.string.dialog_stop_message)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-276-                    .setPositiveButton(android.R.string.ok) { _: DialogInterface?, _: Int ->
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-277-                        try {
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-278-                            Shizuku.exit()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-279-                            ExtAppComposition.getInstance(this)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-280-                                .getAutostartController()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt:281:                                .onManualStop(System.currentTimeMillis())
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-282-                        } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-283-                        }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-284-                    }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-285-                    .setNegativeButton(android.R.string.cancel, null)
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-286-                    .show()
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-287-                true
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-288-            }
manager/src/main/java/moe/shizuku/manager/home/HomeActivity.kt-289-            R.id.action_network_start -> {
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-4- * Persistence contract for Autostart user preferences and manual-stop state.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-5- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-6- * <p>The implementation must persist these values across process termination
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-7- * and device reboot. Credential-protected storage is sufficient because
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-8- * Autostart runs after user unlock.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-9- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-10- * <p>This contract does not schedule work or start the Shizuku server.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-11- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java:12:public interface AutostartPreferences {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-13-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-14-    /**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-15-     * Returns whether automatic startup after boot is enabled.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-16-     */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-17-    boolean isAutostartEnabled();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-18-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-19-    /**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPreferences.java-20-     * Enables or disables automatic startup.
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-1-package dev.dspaula.ext.features.autostart;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-2-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-3-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-4- * Controls the Android component used to receive boot broadcasts.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-5- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java:6:public interface AutostartComponentController {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-7-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-8-    void setEnabled(boolean enabled);
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartComponentController.java-9-}
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-12- * <p>Autostart is evaluated only after BOOT_COMPLETED and user unlock.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-13- * A manual stop suppresses automatic starts across subsequent reboots.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-14- * Explicitly enabling Autostart again must clear the manual-stop marker.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-15- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-16- * <p>Retry scheduling is bounded: one initial attempt followed by at most
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-17- * five retries, with exponential delays of 1, 2, 4, 8 and 16 minutes.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-18- * Permanent failures and explicit cancellations must not be retried.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-19- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java:20:public final class AutostartPolicy {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-21-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-22-    public static final String UNIQUE_WORK_NAME = "autostart_start";
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-23-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-24-    public static final int MAX_RETRIES = 5;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-25-    public static final int MAX_ATTEMPTS = MAX_RETRIES + 1;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-26-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-27-    private static final long[] RETRY_DELAYS_MILLIS = {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartPolicy.java-28-            60_000L,
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-7-import java.util.Objects;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-8-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-9-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-10- * Persistent credential-protected preferences for Autostart.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-11- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-12- * <p>Enabling Autostart and clearing manual-stop suppression are performed
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-13- * atomically in the same SharedPreferences editor transaction.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-14- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java:15:public final class SharedPreferencesAutostartPreferences
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-16-        implements AutostartPreferences {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-17-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-18-    public static final String PREFERENCES_NAME = "autostart_prefs";
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-19-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-20-    public static final String KEY_AUTOSTART_ENABLED = "autostart_enabled";
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-21-    public static final String KEY_MANUAL_STOP_AT = "manual_stop_at";
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-22-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferences.java-23-    private final SharedPreferences preferences;
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java-1-package dev.dspaula.ext.features.autostart;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java-2-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java-3-/** Persistent scheduling contract for automatic Shizuku startup. */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java:4:public interface AutostartScheduler {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java-5-    void enqueueUniqueStart();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java-6-    void enqueueExplicitStart();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java-7-    void cancelPendingStart();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartScheduler.java-8-}
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-14-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-15-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-16- * WorkManager-backed implementation of AutostartScheduler.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-17- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-18- * <p>The Worker must enforce AutostartPolicy.MAX_ATTEMPTS through
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-19- * getRunAttemptCount(). Result.retry() delegates exponential timing
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-20- * to WorkManager.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-21- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java:22:public final class WorkManagerAutostartScheduler implements AutostartScheduler {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-23-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-24-    private final WorkManager workManager;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-25-    private final Class<? extends ListenableWorker> workerClass;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-26-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-27-    public WorkManagerAutostartScheduler(
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-28-            @NonNull Context context,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-29-            @NonNull Class<? extends ListenableWorker> workerClass) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartScheduler.java-30-        Context appContext = Objects.requireNonNull(context)
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-1-package dev.dspaula.ext.features.autostart;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-2-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-3-import org.junit.Test;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-4-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-5-import static org.junit.Assert.*;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-6-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java:7:public class AutostartExecutionGateTest {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-8-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-9-    @Test
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-10-    public void externalBinderPreventsPendingOperation() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-11-        AutostartExecutionGate gate = new AutostartExecutionGate();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-12-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-13-        assertTrue(gate.markExternalBinderAvailable());
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-14-        assertEquals(
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartExecutionGateTest.java-15-                AutostartExecutionGate.Decision.EXTERNAL_BINDER_AVAILABLE,
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-12-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-13-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-14- * Injects the application-owned start operation into AutostartWorker.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-15- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-16- * The application must register this factory in its WorkManager
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-17- * Configuration and provide an operation provider backed by its shared
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-18- * ShizukuRuntime.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-19- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java:20:public final class AutostartWorkerFactory extends WorkerFactory {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-21-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-22-    private final AutostartOperationProvider operationProvider;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-23-    private final AutostartExecutionGate executionGate;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-24-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-25-    public AutostartWorkerFactory(
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-26-            @NonNull AutostartOperationProvider operationProvider) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-27-        this(operationProvider, new AutostartExecutionGate());
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorkerFactory.java-28-    }
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-2-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-3-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-4- * Serializes Autostart startup attempts against externally observed Binder
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-5- * availability.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-6- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-7- * <p>The application composition must inject the same instance into the
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-8- * controller and WorkerFactory.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-9- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java:10:public final class AutostartExecutionGate {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-11-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-12-    public enum Decision {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-13-        START,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-14-        EXTERNAL_BINDER_AVAILABLE,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-15-        OPERATION_IN_PROGRESS
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-16-    }
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-17-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartExecutionGate.java-18-    private boolean operationRunning;
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-12-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-13-import static org.junit.Assert.assertEquals;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-14-import static org.junit.Assert.assertFalse;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-15-import static org.junit.Assert.assertTrue;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-16-import static org.junit.Assert.fail;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-17-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-18-@RunWith(RobolectricTestRunner.class)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-19-@Config(sdk = 35)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java:20:public class SharedPreferencesAutostartPreferencesTest {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-21-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-22-    private SharedPreferencesAutostartPreferences preferences;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-23-    private SharedPreferences storage;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-24-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-25-    @Before
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-26-    public void setUp() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-27-        Context context = RuntimeEnvironment.getApplication();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/SharedPreferencesAutostartPreferencesTest.java-28-        storage = context.getSharedPreferences(
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-17-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-18-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-19-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-20- * Executes one bounded Autostart attempt on a WorkManager background thread.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-21- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-22- * The operation is supplied by the application-owned runtime. This Worker
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-23- * never creates or closes ShizukuRuntime or ShizukuClient.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-24- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java:25:public final class AutostartWorker extends Worker {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-26-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-27-    public static final String OUTPUT_ERROR_CODE = "autostart.error.code";
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-28-    public static final String OUTPUT_ERROR_MESSAGE = "autostart.error.message";
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-29-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-30-    private final AutostartOperationProvider operationProvider;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-31-    private final AutostartExecutionGate executionGate;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-32-    private final AtomicBoolean stopRequested = new AtomicBoolean(false);
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartWorker.java-33-
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-3-import java.util.Objects;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-4-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-5-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-6- * Coordinates Autostart preferences, boot events and persistent scheduling.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-7- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-8- * <p>Server startup and retry execution belong to the scheduled Worker,
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-9- * which delegates startup to the shared ShizukuStartOperation.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-10- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java:11:public final class AutostartController {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-12-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-13-    private final AutostartPreferences preferences;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-14-    private final AutostartScheduler scheduler;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-15-    private final AutostartExecutionGate executionGate;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-16-    private final AutostartComponentController componentController;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-17-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-18-    public AutostartController(
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-19-            AutostartPreferences preferences,
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-95-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-96-    /**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-97-     * Records a manual start request without scheduling a second startup.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-98-     *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-99-     * <p>The Manager may already be executing its legacy Root or Wireless
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-100-     * ADB startup flow. This method clears manual-stop suppression and
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-101-     * cancels pending automatic work without launching a competing Worker.</p>
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-102-     */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java:103:    public void onManualStartRequested() {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-104-        preferences.clearManualStop();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-105-        executionGate.clearExternalBinderAvailable();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-106-        scheduler.cancelPendingStart();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-107-    }
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-108-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-109-    /**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-110-     * Returns whether automatic startup is enabled.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-111-     */
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-132-        if (executionGate.markExternalBinderAvailable()) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-133-            scheduler.cancelPendingStart();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-134-        }
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-135-    }
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-136-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-137-    /**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-138-     * Persists manual-stop suppression and cancels pending automatic work.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-139-     */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java:140:    public void onManualStop(long timestampMillis) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-141-        if (timestampMillis <= 0L) {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-142-            throw new IllegalArgumentException(
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-143-                    "Manual-stop timestamp must be positive");
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-144-        }
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-145-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-146-        preferences.recordManualStop(timestampMillis);
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-147-        scheduler.cancelPendingStart();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartController.java-148-    }
--
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-5-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-6-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-7-/**
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-8- * Supplies the application-owned Shizuku start operation.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-9- *
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-10- * The provider must return the operation belonging to the shared runtime.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-11- * It must not create or close a runtime for an individual Worker.
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-12- */
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java:13:public interface AutostartOperationProvider {
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-14-
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-15-    @NonNull
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-16-    ShizukuStartOperation getStartOperation();
ext/features/autostart/src/main/java/dev/dspaula/ext/features/autostart/AutostartOperationProvider.java-17-}
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-1-package dev.dspaula.ext.features.autostart;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-2-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-3-import org.junit.Before;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-4-import org.junit.Test;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-5-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-6-import static org.junit.Assert.*;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-7-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java:8:public class AutostartControllerTest {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-9-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-10-    private FakePreferences preferences;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-11-    private FakeScheduler scheduler;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-12-    private FakeComponentController componentController;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-13-    private AutostartController controller;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-14-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-15-    @Before
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-16-    public void setUp() {
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-86-        controller.onExplicitStart();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-87-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-88-        assertEquals(0L, preferences.manualStopAt);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-89-        assertEquals(1, scheduler.explicitEnqueues);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-90-    }
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-91-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-92-    @Test
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-93-    public void manualStopPersistsTimestampAndCancelsWork() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java:94:        controller.onManualStop(987654L);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-95-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-96-        assertEquals(987654L, preferences.manualStopAt);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-97-        assertEquals(1, scheduler.cancellations);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-98-    }
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-99-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-100-    @Test
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-101-    public void externalBinderClearsManualStopAndCancelsPendingWorkWhenNoOperationIsRunning() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-102-        AutostartExecutionGate gate = new AutostartExecutionGate();
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-130-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-131-        gate.finishOperation();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-132-    }
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-133-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-134-    @Test
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-135-    public void manualStopRejectsNonPositiveTimestamp() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-136-        assertThrows(
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-137-                IllegalArgumentException.class,
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java:138:                () -> controller.onManualStop(0L));
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-139-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-140-        assertEquals(0L, preferences.manualStopAt);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-141-        assertEquals(0, scheduler.cancellations);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-142-    }
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-143-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-144-    @Test
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-145-    public void reconcileComponentStateRestoresPersistedPreference() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-146-        preferences.enabled = true;
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-170-    @Test
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-171-    public void manualStartClearsSuppressionAndExternalBinderState() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-172-        AutostartExecutionGate gate = new AutostartExecutionGate();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-173-        AutostartController sharedController = new AutostartController(
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-174-                preferences, scheduler, gate, componentController);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-175-        preferences.manualStopAt = 123456L;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-176-        assertTrue(gate.markExternalBinderAvailable());
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-177-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java:178:        sharedController.onManualStartRequested();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-179-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-180-        assertEquals(0L, preferences.manualStopAt);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-181-        assertFalse(gate.isExternalBinderAvailable());
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-182-        assertEquals(1, scheduler.cancellations);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-183-        assertEquals(0, scheduler.uniqueEnqueues);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-184-        assertEquals(0, scheduler.explicitEnqueues);
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-185-    }
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartControllerTest.java-186-
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-5-import org.junit.Test;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-6-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-7-import dev.dspaula.ext.core.result.OperationError;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-8-import dev.dspaula.ext.core.start.StartResult;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-9-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-10-import static org.junit.Assert.assertEquals;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-11-import static org.junit.Assert.assertThrows;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-12-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java:13:public class AutostartWorkerTest {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-14-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-15-    @Test
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-16-    public void startedAndAlreadyRunningReturnSuccess() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-17-        assertEquals(
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-18-                "Success",
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-19-                AutostartWorker.mapResult(StartResult.started(), 0)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-20-                        .getClass().getSimpleName());
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerTest.java-21-
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-20-import java.util.List;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-21-import java.util.UUID;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-22-import java.util.concurrent.TimeUnit;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-23-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-24-import static org.junit.Assert.*;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-25-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-26-@RunWith(RobolectricTestRunner.class)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-27-@Config(sdk = 35)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java:28:public class WorkManagerAutostartSchedulerTest {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-29-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-30-    private Context context;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-31-    private WorkManager workManager;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-32-    private WorkManagerAutostartScheduler scheduler;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-33-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-34-    public static class TestWorker extends Worker {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-35-        public TestWorker(Context context, WorkerParameters parameters) {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/WorkManagerAutostartSchedulerTest.java-36-            super(context, parameters);
--
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-24-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-25-import dev.dspaula.ext.core.start.StartResult;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-26-import dev.dspaula.ext.runtime.start.ShizukuStartOperation;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-27-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-28-import static org.junit.Assert.*;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-29-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-30-@RunWith(RobolectricTestRunner.class)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-31-@Config(sdk = 35)
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java:32:public class AutostartWorkerIntegrationTest {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-33-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-34-    private Context context;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-35-    private WorkManager workManager;
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-36-
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-37-    @Before
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-38-    public void setUp() {
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-39-        context = RuntimeEnvironment.getApplication();
ext/features/autostart/src/test/java/dev/dspaula/ext/features/autostart/AutostartWorkerIntegrationTest.java-40-    }

===== ROOT START VIEW HOLDER =====
package moe.shizuku.manager.home

import android.content.Intent
import android.text.method.LinkMovementMethod
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.appcompat.app.AlertDialog
import moe.shizuku.manager.Helps
import moe.shizuku.manager.R
import moe.shizuku.manager.databinding.HomeItemContainerBinding
import moe.shizuku.manager.databinding.HomeStartRootBinding
import moe.shizuku.manager.ktx.toHtml
import moe.shizuku.manager.starter.StarterActivity
import rikka.html.text.HtmlCompat
import rikka.recyclerview.BaseViewHolder
import rikka.recyclerview.BaseViewHolder.Creator
import rikka.shizuku.Shizuku

class StartRootViewHolder(private val binding: HomeStartRootBinding, root: View) :
    BaseViewHolder<Boolean>(root) {

    companion object {
        val CREATOR = Creator<Boolean> { inflater: LayoutInflater, parent: ViewGroup? ->
            val outer = HomeItemContainerBinding.inflate(inflater, parent, false)
            val inner = HomeStartRootBinding.inflate(inflater, outer.root, true)
            StartRootViewHolder(inner, outer.root)
        }
    }

    private inline val start get() = binding.button1
    private inline val restart get() = binding.button2

    private var alertDialog: AlertDialog? = null

    init {
        val listener = View.OnClickListener { v: View -> onStartClicked(v) }
        start.setOnClickListener(listener)
        restart.setOnClickListener(listener)
        binding.text1.movementMethod = LinkMovementMethod.getInstance()
    }

    private fun onStartClicked(v: View) {
        val context = v.context
        val intent = Intent(context, StarterActivity::class.java).apply {
            putExtra(StarterActivity.EXTRA_IS_ROOT, true)
        }
        context.startActivity(intent)
    }

    override fun onBind() {
        start.isEnabled = true
        restart.isEnabled = true
        if (data!!) {
            start.visibility = View.GONE
            restart.visibility = View.VISIBLE
        } else {
            start.visibility = View.VISIBLE
            restart.visibility = View.GONE
        }

        val sb = StringBuilder()
            .append(
                context.getString(
                    R.string.home_root_description,
                    "<b><a href=\"https://dontkillmyapp.com/\">Don\'t kill my app!</a></b>"
                )
            )
        if (Shizuku.pingBinder()) {
            sb.append("<p>").append(
                context.getString(
                    R.string.home_root_description_sui,
                    "<b><a href=\"${Helps.SUI.get()}\">Sui</a></b>",
                    "Sui"
                )
            )
        }

        binding.text1.text = sb.toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
    }

    override fun onRecycle() {
        super.onRecycle()
        alertDialog = null
    }
}

===== PAIRING SUCCESS AND IDENTITY =====
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-33-import javax.crypto.KeyGenerator
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-34-import javax.crypto.spec.GCMParameterSpec
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-35-import javax.crypto.spec.SecretKeySpec
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-36-import javax.net.ssl.SSLContext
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
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-48-        private const val ENCRYPTION_KEY_ALIAS = "_adbkey_encryption_key_"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-49-        private const val ENCRYPTION_MODE_KEY = "adbkey_encryption_mode"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-50-        private const val SOFTWARE_ENCRYPTION_KEY = "adbkey_software_key"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-51-        private const val MODE_KEYSTORE = "keystore"
--
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-365-        sslContext.init(arrayOf(keyManager), arrayOf(trustManager), SecureRandom())
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-366-        sslContext
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-367-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-368-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-369-    @RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-370-    override fun getTlsContext(): SSLContext = sslContext
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-371-}
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-372-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:373:interface AdbKeyStore {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-374-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-375-    fun put(bytes: ByteArray)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-376-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-377-    fun get(): ByteArray?
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-378-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-379-    fun getString(key: String): String?
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-380-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-381-    fun putString(key: String, value: String)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-382-}
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-383-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt:384:class PreferenceAdbKeyStore(private val preference: SharedPreferences) : AdbKeyStore {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-385-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-386-    private val preferenceKey = "adbkey"
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-387-
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-388-    override fun put(bytes: ByteArray) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-389-        val encoded = Base64.encodeToString(bytes, Base64.NO_WRAP)
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-390-        if (!preference.edit().putString(preferenceKey, encoded).commit()) {
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-391-            throw IllegalStateException("Unable to persist encrypted ADB identity")
manager/src/main/java/moe/shizuku/manager/adb/AdbKey.kt-392-        }
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-132-            } else {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-133-                when (it) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-134-                    is ConnectException -> {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-135-                        binding.port.error = context.getString(R.string.cannot_connect_port)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-136-                    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-137-                    is AdbInvalidPairingCodeException -> {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-138-                        binding.pairingCode.error = context.getString(R.string.paring_code_is_wrong)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-139-                    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:140:                    is AdbKeyException -> {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-141-                        Toast.makeText(context, context.getString(R.string.adb_error_key_store), Toast.LENGTH_LONG)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-142-                            .apply { setGravity(Gravity.CENTER, 0, 0) }.show()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-143-                    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-144-                }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-145-            }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-146-        }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-147-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-148-
--
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-173-        adbMdns.start()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-174-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-175-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-176-    fun run(port: Int, password: String) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-177-        GlobalScope.launch(Dispatchers.IO) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-178-            val host = "127.0.0.1"
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-179-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-180-            val key = try {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:181:                moe.shizuku.manager.adb.ManagerAdbIdentity.key
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-182-            } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-183-                e.printStackTrace()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:184:                _result.postValue(AdbKeyException(e))
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-185-                return@launch
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-186-            }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-187-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-188-            AdbPairingClient(host, port, password, key).runCatching {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-189-                start()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-190-            }.onFailure {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-191-                _result.postValue(it)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-192-                it.printStackTrace()
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt:193:            }.onSuccess {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-194-                if (it) {
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-195-                    _result.postValue(null)
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-196-                }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-197-            }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-198-        }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-199-    }
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-200-
manager/src/main/java/moe/shizuku/manager/home/AdbPairDialogFragment.kt-201-    override fun onCleared() {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-8-    constructor(message: String, cause: Throwable?) : super(message, cause)
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-9-    constructor(message: String) : super(message)
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-10-    constructor(cause: Throwable) : super(cause)
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-11-    constructor()
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-12-}
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-13-
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-14-class AdbInvalidPairingCodeException : AdbException()
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt-15-
manager/src/main/java/moe/shizuku/manager/adb/AdbException.kt:16:class AdbKeyException(cause: Throwable) : AdbException(cause)
--
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-21-import java.io.DataOutputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-22-import java.net.Socket
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-23-import java.nio.ByteBuffer
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-24-import java.nio.ByteOrder
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-25-import javax.net.ssl.SSLSocket
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-26-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-27-private const val TAG = "AdbClient"
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-28-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt:29:class AdbClient(private val host: String, private val port: Int, private val key: AdbKey) : Closeable {
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-30-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-31-    private lateinit var socket: Socket
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-32-    private lateinit var plainInputStream: DataInputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-33-    private lateinit var plainOutputStream: DataOutputStream
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-34-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-35-    private var useTls = false
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-36-
manager/src/main/java/moe/shizuku/manager/adb/AdbClient.kt-37-    private lateinit var tlsSocket: SSLSocket
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-42-            onAdbClicked(v.context)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-43-        }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-44-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-45-        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-46-            binding.button3.setOnClickListener { v: View ->
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-47-                CustomTabsHelper.launchUrlOrCopy(v.context, Helps.ADB_ANDROID11.get())
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-48-            }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-49-            binding.button2.setOnClickListener { v: View ->
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:50:                onPairClicked(v.context)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-51-            }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-52-            binding.text1.movementMethod = LinkMovementMethod.getInstance()
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-53-            binding.text1.text = context.getString(R.string.home_wireless_adb_description)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-54-                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-55-        } else {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-56-            binding.text1.text = context.getString(R.string.home_wireless_adb_description_pre_11)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-57-                .toHtml(HtmlCompat.FROM_HTML_OPTION_TRIM_WHITESPACE)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-58-            binding.button2.isVisible = false
--
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-80-            }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-81-            context.startActivity(intent)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-82-        } else {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-83-            WadbNotEnabledDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-84-        }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-85-    }
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-86-
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-87-    @RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt:88:    private fun onPairClicked(context: Context) {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-89-        if ((context.display?.displayId ?: -1) > 0) {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-90-            // Running in a multi-display environment (e.g., Windows Subsystem for Android),
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-91-            // pairing dialog can be displayed simultaneously with Shizuku.
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-92-            // Input from notification is harder to use under this situation.
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-93-            AdbPairDialogFragment().show(context.asActivity<FragmentActivity>().supportFragmentManager)
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-94-        } else {
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-95-            context.startActivity(Intent(context, AdbPairingTutorialActivity::class.java))
manager/src/main/java/moe/shizuku/manager/home/StartWirelessAdbViewHolder.kt-96-        }
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-157-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-158-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-159-        @JvmStatic
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-160-        private external fun nativeConstructor(isClient: Boolean, password: ByteArray): Long
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-161-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-162-}
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-163-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-164-@RequiresApi(Build.VERSION_CODES.R)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt:165:class AdbPairingClient(private val host: String, private val port: Int, private val pairCode: String, private val key: AdbKey) : Closeable {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-166-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-167-    private enum class State {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-168-        Ready,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-169-        ExchangingMsgs,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-170-        ExchangingPeerInfo,
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-171-        Stopped
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-172-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingClient.kt-173-
--
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-1-package moe.shizuku.manager.adb
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-2-
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-3-import moe.shizuku.manager.ShizukuSettings
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-4-
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-5-/**
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-6- * Canonical Manager ADB identity.
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-7- * Uses the existing Manager preferences and Android Keystore alias.
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-8- */
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt:9:object ManagerAdbIdentity {
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt:10:    val key: AdbKey by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt:11:        AdbKey(
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt:12:            PreferenceAdbKeyStore(ShizukuSettings.getPreferences()),
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-13-            "shizuku"
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-14-        )
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-15-    }
manager/src/main/java/moe/shizuku/manager/adb/ManagerAdbIdentity.kt-16-}
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-140-        return searchingNotification
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-141-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-142-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-143-    private fun onInput(code: String, port: Int): Notification {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-144-        GlobalScope.launch(Dispatchers.IO) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-145-            val host = "127.0.0.1"
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-146-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-147-            val key = try {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:148:                moe.shizuku.manager.adb.ManagerAdbIdentity.key
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-149-            } catch (e: Throwable) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-150-                e.printStackTrace()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-151-                return@launch
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-152-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-153-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-154-            AdbPairingClient(host, port, code, key).runCatching {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-155-                start()
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-156-            }.onFailure {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-157-                handleResult(false, it)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:158:            }.onSuccess {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-159-                handleResult(it, null)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-160-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-161-        }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-162-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-163-        return workingNotification
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-164-    }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-165-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-166-    private fun handleResult(success: Boolean, exception: Throwable?) {
--
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-181-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-182-            text = when (exception) {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-183-                is ConnectException -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-184-                    getString(R.string.cannot_connect_port)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-185-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-186-                is AdbInvalidPairingCodeException -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-187-                    getString(R.string.paring_code_is_wrong)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-188-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt:189:                is AdbKeyException -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-190-                    getString(R.string.adb_error_key_store)
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-191-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-192-                else -> {
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-193-                    exception?.let { Log.getStackTraceString(it) }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-194-                }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-195-            }
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-196-
manager/src/main/java/moe/shizuku/manager/adb/AdbPairingService.kt-197-            if (exception != null) {

===== HOME LAYOUTS =====
manager/src/main/res/layout/home_start_root.xml
manager/src/main/res/layout/home_start_adb.xml
manager/src/main/res/layout/home_item_container.xml
manager/src/main/res/layout/home_start_wireless_adb.xml

===== manager/src/main/res/layout/home_start_adb.xml =====
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    style="?homeCardStyle"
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
            android:src="@drawable/ic_adb_24dp" />

        <TextView
            style="@style/CardTitle"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginStart="@dimen/home_icon_padding"
            android:layout_weight="1"
            android:text="@string/home_adb_title" />

    </LinearLayout>

    <TextView
        android:id="@android:id/text1"
        style="@style/CardContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:layout_marginEnd="16dp"
        android:layout_marginBottom="24dp"
        tools:text="@string/home_adb_description" />

    <com.google.android.material.button.MaterialButton
        android:id="@android:id/button1"
        style="@style/CardButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/home_adb_button_view_command"
        app:icon="@drawable/ic_code_24dp" />

</LinearLayout>

===== manager/src/main/res/layout/home_start_root.xml =====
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
            android:src="@drawable/ic_root_24dp" />

        <TextView
            android:id="@android:id/title"
            style="@style/CardTitle"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginStart="@dimen/home_icon_padding"
            android:layout_weight="1"
            android:text="@string/home_root_title" />

    </LinearLayout>

    <TextView
        android:id="@android:id/text1"
        style="@style/CardContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:layout_marginBottom="24dp"
        tools:text="@string/home_root_description" />

    <com.google.android.material.button.MaterialButton
        android:id="@android:id/button1"
        style="@style/CardButton"
        android:enabled="false"
        android:text="@string/home_root_button_start"
        app:icon="@drawable/ic_server_start_24dp" />

    <com.google.android.material.button.MaterialButton
        android:id="@android:id/button2"
        style="@style/CardButton"
        android:enabled="false"
        android:text="@string/home_root_button_restart"
        android:visibility="gone"
        app:icon="@drawable/ic_server_restart"
        tools:visibility="visible" />

</LinearLayout>

===== manager/src/main/res/layout/home_start_wireless_adb.xml =====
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
            android:src="@drawable/ic_wadb_24" />

        <TextView
            style="@style/CardTitle"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginStart="@dimen/home_icon_padding"
            android:layout_weight="1"
            android:text="@string/home_wireless_adb_title" />

    </LinearLayout>

    <TextView
        android:id="@android:id/text1"
        style="@style/CardContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:layout_marginBottom="24dp"
        tools:text="@string/home_adb_description" />

    <com.google.android.material.button.MaterialButton
        android:id="@android:id/button3"
        style="@style/CardButton"
        android:text="@string/home_wireless_adb_view_guide_button"
        app:icon="@drawable/ic_outline_open_in_new_24" />

    <com.google.android.material.button.MaterialButton
        android:id="@android:id/button2"
        style="@style/CardButton"
        android:text="@string/adb_pairing"
        app:icon="@drawable/ic_baseline_link_24" />

    <com.google.android.material.button.MaterialButton
        android:id="@android:id/button1"
        style="@style/CardButton"
        android:text="@string/home_root_button_start"
        app:icon="@drawable/ic_server_start_24dp" />

</LinearLayout>

===== manager/src/main/res/layout/home_item_container.xml =====
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.material.card.MaterialCardView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    style="?attr/materialCardViewFilledStyle"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:checkable="true"
    android:clickable="true"
    android:focusable="true"
    app:cardBackgroundColor="@color/home_card_background_color"
    app:cardCornerRadius="28dp"
    app:cardElevation="0dp"
    tools:layout_height="100dp"
    tools:layout_margin="24dp" />

===== MAIN MENU =====
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">

    <item
        android:id="@+id/action_settings"
        android:icon="@drawable/ic_action_settings_24dp"
        android:title="@string/settings_title"
        android:showAsAction="ifRoom"/>

    <item
        android:id="@+id/action_stop"
        android:title="@string/action_stop"
        android:showAsAction="never"/>

    <item
        android:id="@+id/action_about"
        android:title="@string/action_about"
        android:showAsAction="never"/>


    <item
        android:id="@+id/action_network_start"
        android:title="@string/experimental_network_start_menu"
        android:showAsAction="never"/>
</menu>
===== EXISTING PAIRING STRINGS =====
manager/src/main/res/values/strings.xml-32-    <string name="dialog_adb_port">Port</string>
manager/src/main/res/values/strings.xml-33-    <string name="dialog_adb_invalid_port">Port is an integer ranging from 1 to 65535.</string>
manager/src/main/res/values/strings.xml:34:    <string name="adb_pairing">Pairing</string>
manager/src/main/res/values/strings.xml:35:    <string name="dialog_adb_pairing_title">Pair with device</string>
manager/src/main/res/values/strings.xml:36:    <string name="dialog_adb_pairing_discovery">Searching for pairing service</string>
manager/src/main/res/values/strings.xml:37:    <string name="dialog_adb_pairing_paring_code">Pairing code</string>
manager/src/main/res/values/strings.xml:38:    <string name="paring_code_is_wrong">Pairing code is wrong.</string>
manager/src/main/res/values/strings.xml-39-    <string name="cannot_connect_port">Can\'t connect to wireless debugging service.</string>
manager/src/main/res/values/strings.xml-40-    <string name="dialog_wireless_adb_not_enabled">Wireless debugging is not enabled.\nNote, before Android 11, to enable wireless debugging, computer connection is a must.</string>
manager/src/main/res/values/strings.xml:41:    <string name="dialog_adb_pairing_message">Please start paring by the following steps: \"Developer Options\" - \"Wireless debugging\" - \"Pairing device using pairing code\".\n\nAfter the pairing process starts, you will able to input the pairing code.</string>
manager/src/main/res/values/strings.xml:42:    <string name="adb_pairing_requires_multi_window">Please enter split-screen (multi-window) mode first.</string>
manager/src/main/res/values/strings.xml:43:    <string name="adb_pairing_requires_multi_window_reason">The system requires the pairing dialog always visible, using split-screen mode is the only way to let this app and system dialog visible at the same time.</string>
manager/src/main/res/values/strings.xml-44-    <string name="adb_error_key_store">Unable to generate key for wireless debugging.\nThis may be because KeyStore mechanism of this device is broken.</string>
manager/src/main/res/values/strings.xml:45:    <string name="adb_pair_required">Please go through the pairing step first.</string>
manager/src/main/res/values/strings.xml-46-    <string name="development_settings">Developer options</string>
manager/src/main/res/values/strings.xml-47-    <string name="notification_settings">Notification options</string>
manager/src/main/res/values/strings.xml:48:    <string name="adb_pairing_tutorial_title">Pair Shizuku with your device</string>
manager/src/main/res/values/strings.xml:49:    <string name="adb_pairing_tutorial_content_notification">A notification from Shizuku will help you complete the pairing.</string>
manager/src/main/res/values/strings.xml:50:    <string name="adb_pairing_tutorial_content_steps">Enter \"Developer options\" - \"Wireless debugging\". Tap \"Pair device with pairing code\", you will see a six-digit code.</string>
manager/src/main/res/values/strings.xml:51:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Enter the code in the notification to complete pairing.</string>
manager/src/main/res/values/strings.xml:52:    <string name="adb_pairing_tutorial_content_notification_blocked">The pairing process needs you to interact with a notification from Shizuku. Please allow Shizuku to post notifications.</string>
manager/src/main/res/values/strings.xml:53:    <string name="adb_pairing_tutorial_content_miui">MIUI users may need to switch notification style to \"Android\" from \"Notification\" - \"Notification shade\" in system settings.</string>
manager/src/main/res/values/strings.xml:54:    <string name="adb_pairing_tutorial_content_miui_2">Otherwise, you may not able to enter paring code from the notification.</string>
manager/src/main/res/values/strings.xml:55:    <string name="adb_pairing_tutorial_content_left_is_clickable">Please note, left part of the \"Wireless debugging\" option is clickable, tapping it will open a new page. Only turing on the switch on the right is incorrect.</string>
manager/src/main/res/values/strings.xml:56:    <string name="adb_pairing_tutorial_content_finish">Back to Shizuku and start Shizuku.</string>
manager/src/main/res/values/strings.xml:57:    <string name="adb_pairing_tutorial_content_network">Shizuku needs to access local network. It is controlled by the network permission.</string>
manager/src/main/res/values/strings.xml:58:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Some systems (such as MIUI) disallow apps to access the network when they are not visible, even if the app uses foreground service as standard. Please disable battery optimization features for Shizuku on such systems.</string>
manager/src/main/res/values/strings.xml-59-
manager/src/main/res/values/strings.xml-60-    <!-- Home - Root -->
--
manager/src/main/res/values/strings.xml-130-    <string name="notification_service_start_no_root">Failed to request root permission.</string>
manager/src/main/res/values/strings.xml-131-    <string name="notification_working">Working…</string>
manager/src/main/res/values/strings.xml:132:    <string name="notification_channel_adb_pairing">Wireless debugging pairing</string>
manager/src/main/res/values/strings.xml:133:    <string name="notification_adb_pairing_input_paring_code">Enter pairing code</string>
manager/src/main/res/values/strings.xml:134:    <string name="notification_adb_pairing_searching_for_service_title">Searching for pairing service</string>
manager/src/main/res/values/strings.xml:135:    <string name="notification_adb_pairing_service_found_title">Pairing service found</string>
manager/src/main/res/values/strings.xml:136:    <string name="notification_adb_pairing_stop_searching">Stop searching</string>
manager/src/main/res/values/strings.xml:137:    <string name="notification_adb_pairing_working_title">Pairing in progress</string>
manager/src/main/res/values/strings.xml:138:    <string name="notification_adb_pairing_succeed_title">Pairing successful</string>
manager/src/main/res/values/strings.xml:139:    <string name="notification_adb_pairing_succeed_text">You can start Shizuku service now.</string>
manager/src/main/res/values/strings.xml:140:    <string name="notification_adb_pairing_failed_title">Pairing failed</string>
manager/src/main/res/values/strings.xml:141:    <string name="notification_adb_pairing_retry">Retry</string>
manager/src/main/res/values/strings.xml-142-
manager/src/main/res/values/strings.xml-143-    <!-- Permission related, appears in system permission UI -->
--
manager/src/main/res/values-es/strings.xml-17-    <string name="home_wireless_adb_view_guide_button">Guía paso-a-paso</string>
manager/src/main/res/values-es/strings.xml-18-    <string name="dialog_adb_discovery">Buscando servicio de depuración inalámbrica</string>
manager/src/main/res/values-es/strings.xml:19:    <string name="adb_pairing">Emparejar</string>
manager/src/main/res/values-es/strings.xml-20-    <string name="home_root_title">Iniciar (dispositivo rooteado)</string>
manager/src/main/res/values-es/strings.xml-21-    <string name="home_root_description_sui">Si esta usando Magisk, puedes probar %1$s. Para usuarios de root, esto eventualmente reemplazará Shizuku. Nota, aplicaciones existentes necesitan cambiar un poco para usar %2$s.</string>
--
manager/src/main/res/values-es/strings.xml-35-    <string name="home_terminal_description">Ejecute comandos atravez de Shizuku en las aplicaciones de terminal que mas le gusten</string>
manager/src/main/res/values-es/strings.xml-36-    <string name="home_adb_is_limited_title">Necesitas dar un paso más</string>
manager/src/main/res/values-es/strings.xml:37:    <string name="dialog_adb_pairing_title">Emparejar con dispositivo</string>
manager/src/main/res/values-es/strings.xml:38:    <string name="dialog_adb_pairing_discovery">Buscando servicio de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:39:    <string name="dialog_adb_pairing_paring_code">Clave de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:40:    <string name="paring_code_is_wrong">Clave de emparejamiento errónea.</string>
manager/src/main/res/values-es/strings.xml-41-    <string name="cannot_connect_port">No se pudo conectar al servicio de depuración inalámbrica.</string>
manager/src/main/res/values-es/strings.xml:42:    <string name="adb_pairing_requires_multi_window">Favor entre en modo de pantalla dividida (multiventana) primero.</string>
manager/src/main/res/values-es/strings.xml:43:    <string name="adb_pairing_requires_multi_window_reason">El sistema requiere que el dialogo de vinculación este siempre visible, el modo \"pantalla dividida\" es la única forma de tener visible esta aplicación y el dialogo del sistema visible al mismo tiempo.</string>
manager/src/main/res/values-es/strings.xml-44-    <string name="adb_error_key_store">No fue posible generar la clave de la depuración inalámbrica.
manager/src/main/res/values-es/strings.xml-45-\nEsto podría ser a causa de que el mecanismo de almacenamiento de claves (KeyStore) de este dispositivo este roto.</string>
manager/src/main/res/values-es/strings.xml:46:    <string name="adb_pair_required">Por favor, ve al paso de emparejamiento primero.</string>
manager/src/main/res/values-es/strings.xml-47-    <string name="development_settings">Opciones para desarrolladores</string>
manager/src/main/res/values-es/strings.xml-48-    <string name="notification_settings">Opciones de notificación</string>
manager/src/main/res/values-es/strings.xml:49:    <string name="adb_pairing_tutorial_title">Vincular Shizuku con tu dispositivo</string>
manager/src/main/res/values-es/strings.xml:50:    <string name="adb_pairing_tutorial_content_steps">Entre en \"Opciones para desarrolladores\" - \"Depuración inalámbrica\". Toque en \"Vincular dispositivo con código de sincronización\", usted verá un código de seis dígitos.</string>
manager/src/main/res/values-es/strings.xml:51:    <string name="adb_pairing_tutorial_content_enter_pairing_code">Introduzca el código para completar el emparejamiento.</string>
manager/src/main/res/values-es/strings.xml:52:    <string name="adb_pairing_tutorial_content_miui">Usuarios de MIUI podrían necesitar cambiar el estilo de notificaciones por \"Android\" en \"Notificaciones\" - \"Barra de notificaciones\" dentro de los ajustes de sistema.</string>
manager/src/main/res/values-es/strings.xml:53:    <string name="adb_pairing_tutorial_content_miui_2">De otra manera, tal vez no puedas introducir el código de vinculación en la notificación.</string>
manager/src/main/res/values-es/strings.xml:54:    <string name="adb_pairing_tutorial_content_network">Shizuku necesita acceder a la red local. Esto es controlado por el permiso de acceso a la red.</string>
manager/src/main/res/values-es/strings.xml:55:    <string name="adb_pairing_tutorial_content_finish">Vuelva a Shizuku e inicielo.</string>
manager/src/main/res/values-es/strings.xml-56-    <string name="home_wireless_adb_description_pre_11">Para versiones anteriores a Android 11, se necesita conectar a una computadora para habilitar la Depuración inalámbrica.</string>
manager/src/main/res/values-es/strings.xml-57-    <string name="dialog_adb_discovery_message">Por favor activa \"Depuración inalámbrica\" en \"Opciones de Desarrollador\". \" Depuración inalámbrica\" se desactiva automáticamente cuando la red cambia.
--
manager/src/main/res/values-es/strings.xml-61-    <string name="dialog_wireless_adb_not_enabled">La Depuración inalámbrica no esta habilitada.
manager/src/main/res/values-es/strings.xml-62-\nNota, versiones anteriores a Android 11, para habilitar depuración inalámbrica, la conexión a una computadora es requerida.</string>
manager/src/main/res/values-es/strings.xml:63:    <string name="dialog_adb_pairing_message">Por favor empiece el vinculamiento con los siguientes pasos: \"Opciones para desarrolladores\" - \"Depuración inalámbrica\" - \"Vincular dispositivo con código de sincronización\".
manager/src/main/res/values-es/strings.xml-64-\n
manager/src/main/res/values-es/strings.xml-65-\nDespués de que el proceso de vinculación empiece, usted podrá introducir el código de sincronización\".</string>
manager/src/main/res/values-es/strings.xml:66:    <string name="adb_pairing_tutorial_content_notification">Una notificación de Shizuku te ayudará a completar la vinculación.</string>
manager/src/main/res/values-es/strings.xml:67:    <string name="adb_pairing_tutorial_content_notification_blocked">El proceso de vinculación requiere que usted interactúe con las notificaciones de Shizuku. Por favor, permita que Shizuku pueda lanzar notificaciones.</string>
manager/src/main/res/values-es/strings.xml:68:    <string name="adb_pairing_tutorial_content_left_is_clickable">Nótese que, la parte izquierda de la opción \"Depuración inalámbrica\" es cliqueable, si lo toca accederá a mas opciones. Solo tocar el interruptor de la derecha no es suficiente.</string>
manager/src/main/res/values-es/strings.xml:69:    <string name="adb_pairing_tutorial_content_network_limation_not_foreground">Algunos sistemas (como MIUI) deshabilitan el acceso a la red de aplicaciones cuando estas no están visibles, aún cuando estas usen servicios en segundo plano como estándar. Por favor deshabilite la Optimización de batería para Shizuku en estos sistemas.</string>
manager/src/main/res/values-es/strings.xml-70-    <string name="home_root_description">Además, Shizuku puede iniciarse automáticamente al arrancar el sistema. Si no es así, por favor compruebe si su sistema o si herramientas de terceros no han restringido Shizuku. &lt;br&gt;Puede consultar en %s.</string>
manager/src/main/res/values-es/strings.xml-71-    <string name="home_learn_more_title">Aprenda sobre Shizuku</string>
--
manager/src/main/res/values-es/strings.xml-95-    <string name="permission_description">Permitir que la aplicación use Shizuku.</string>
manager/src/main/res/values-es/strings.xml-96-    <string name="permission_label">acceso Shizuku</string>
manager/src/main/res/values-es/strings.xml:97:    <string name="notification_adb_pairing_retry">Reintentar</string>
manager/src/main/res/values-es/strings.xml:98:    <string name="notification_adb_pairing_failed_title">Fallo de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:99:    <string name="notification_adb_pairing_succeed_text">Puede iniciar el servicio Shizuku ahora.</string>
manager/src/main/res/values-es/strings.xml:100:    <string name="notification_adb_pairing_succeed_title">Emparejado completo</string>
manager/src/main/res/values-es/strings.xml:101:    <string name="notification_adb_pairing_working_title">Emparejamiento en proceso</string>
manager/src/main/res/values-es/strings.xml:102:    <string name="notification_adb_pairing_stop_searching">Detener búsqueda</string>
manager/src/main/res/values-es/strings.xml:103:    <string name="notification_adb_pairing_service_found_title">Encontrado servicios de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:104:    <string name="notification_adb_pairing_searching_for_service_title">Buscando servicios de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:105:    <string name="notification_adb_pairing_input_paring_code">Introducir el código de emparejamiento</string>
manager/src/main/res/values-es/strings.xml:106:    <string name="notification_channel_adb_pairing">Emparejamiento de depuración inalámbrica</string>
manager/src/main/res/values-es/strings.xml-107-    <string name="notification_working">En proceso…</string>
manager/src/main/res/values-es/strings.xml-108-    <string name="notification_service_start_no_root">Fallo al pedir permisos root.</string>
    ~/An/Shizuku_Molules    ext-experimental !19 ?8 
