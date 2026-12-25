========== VERIFICAR APK ==========
-rw-r--r-- 1 Fernando users 71M 25 dez 07:26 /tmp/settings-emulator.apk

========== ACTIVIDADES DECLARADAS ==========

        <activity
            android:theme="@ref/0x7f14040d"
            android:name="com.android.settings.SubSettings"
            android:exported="false"
            android:taskAffinity="com.android.settings.root"
            android:knownActivityEmbeddingCerts="@ref/0x7f010066" />
--
        <activity
            android:label="@ref/0x7f0407f2"
            android:icon="@ref/0x7f0202cd"
            android:name="com.android.settings.Settings$DevelopmentSettingsDashboardActivity"
            android:enabled="false"
            android:exported="true">

--

            <meta-data
                android:name="com.android.settings.FRAGMENT_CLASS"
                android:value="com.android.settings.development.DevelopmentSettingsDashboardFragment" />

            <meta-data
                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
--
            android:theme="@ref/0x7f14047d"
            android:label="@ref/0x7f0407f2"
            android:icon="@ref/0x7f0202cd"
            android:name="com.android.settings.development.DevelopmentSettingsDisabledActivity"
            android:exported="true"
            android:excludeFromRecents="true">

--
        <service
            android:label="@ref/0x7f040889"
            android:icon="@ref/0x7f020416"
            android:name="com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging"
            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
            android:enabled="false"
            android:exported="true">

========== CLASES DEX RELACIONADAS ==========
F d 0	0	10	com.android.settings.development.graphicsdriver.GraphicsDriverEnableForAllAppsPreferenceController java.lang.String mPreferencePrereleaseDriver
F d 0	0	10	com.android.settings.development.graphicsdriver.GraphicsDriverEnableForAllAppsPreferenceController java.lang.String mPreferenceProductionDriver
C d 14	14	1120	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController
M d 1	1	52	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	62	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment,com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController$Injector)
M d 1	1	68	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController boolean isAngleSupported()
M d 1	1	38	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController java.lang.String getPreferenceKey()
M d 1	1	78	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController boolean isDefaultValue()
--
F d 0	0	15	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController java.lang.String ANGLE_DRIVER_SUFFIX
F d 0	0	14	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController java.lang.String PROPERTY_PERSISTENT_GRAPHICS_EGL
F d 0	0	14	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController java.lang.String PROPERTY_RO_GFX_ANGLE_SUPPORTED
F d 0	0	12	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
F d 0	0	10	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController boolean mShouldToggleSwitchBackOnRebootDialogDismiss
F d 0	0	10	com.android.settings.development.graphicsdriver.GraphicsDriverEnableAngleAsSystemDriverController com.android.settings.development.graphicsdriver.GraphicsDriverSystemPropertiesWrapper mSystemProperties
C d 14	14	769	com.android.settings.development.graphicsdriver.GraphicsDriverTopIntroPreferenceController
--
M d 1	1	50	com.android.settings.development.qstile.DevelopmentTiles$DesktopMode void onCreate()
M d 1	1	154	com.android.settings.development.qstile.DevelopmentTiles$DesktopMode void setIsEnabled(boolean)
F d 0	0	12	com.android.settings.development.qstile.DevelopmentTiles$DesktopMode android.content.Context mContext
C d 8	8	682	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging
M d 1	1	78	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging <init>()
M d 1	1	60	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging boolean isAdbWifiEnabled()
M d 1	1	42	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging boolean isEnabled()
M d 1	1	94	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging void onCreate()
M d 1	1	70	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging void onStartListening()
M d 1	1	56	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging void onStopListening()
M d 1	1	112	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging void setIsEnabled(boolean)
M d 1	1	50	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging void writeAdbWifiSetting(boolean)
F d 0	0	12	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging android.content.Context mContext
F d 0	0	10	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging android.os.Handler mHandler
F d 0	0	10	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging android.app.KeyguardManager mKeyguardManager
F d 0	0	10	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging android.database.ContentObserver mSettingsObserver
F d 0	0	10	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging android.widget.Toast mToast
C d 6	6	539	com.android.settings.development.qstile.DevelopmentTiles
M d 1	1	42	com.android.settings.development.qstile.DevelopmentTiles <init>()
M d 1	1	14	com.android.settings.development.qstile.DevelopmentTiles boolean isEnabled()
--
M d 1	1	42	com.android.settings.development.qstile.DevelopmentTiles$ShowLayout <init>()
M d 1	1	66	com.android.settings.development.qstile.DevelopmentTiles$ShowLayout boolean isEnabled()
M d 1	1	46	com.android.settings.development.qstile.DevelopmentTiles$ShowLayout void setIsEnabled(boolean)
C d 2	2	171	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging$1
M d 1	1	46	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging$1 <init>(com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging,android.os.Handler)
M d 1	1	44	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging$1 void onChange(boolean,android.net.Uri)
F d 0	0	13	com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging$1 com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging this$0
C d 2	2	383	com.android.settings.development.qstile.DevelopmentTilePreferenceController$OnChangeHandler
M d 1	1	84	com.android.settings.development.qstile.DevelopmentTilePreferenceController$OnChangeHandler <init>(android.content.Context)
M d 1	1	193	com.android.settings.development.qstile.DevelopmentTilePreferenceController$OnChangeHandler boolean onPreferenceChange(androidx.preference.Preference,java.lang.Object)
--
F d 0	0	10	com.android.settings.development.storage.LeaseInfoViewHolder android.widget.TextView leaseExpiry
F d 0	0	10	com.android.settings.development.storage.LeaseInfoViewHolder android.widget.TextView leasePackageName
F d 0	0	10	com.android.settings.development.storage.LeaseInfoViewHolder android.view.View rootView
C d 49	49	6056	com.android.settings.development.DevelopmentSettingsDashboardFragment
M d 1	1	39	com.android.settings.development.DevelopmentSettingsDashboardFragment android.bluetooth.BluetoothA2dp -$$Nest$fgetmBluetoothA2dp(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	37	com.android.settings.development.DevelopmentSettingsDashboardFragment com.android.settings.development.BluetoothA2dpConfigStore -$$Nest$fgetmBluetoothA2dpConfigStore(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	37	com.android.settings.development.DevelopmentSettingsDashboardFragment java.util.List -$$Nest$fgetmPreferenceControllers(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	37	com.android.settings.development.DevelopmentSettingsDashboardFragment com.android.settings.widget.SettingsMainSwitchBar -$$Nest$fgetmSwitchBar(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	37	com.android.settings.development.DevelopmentSettingsDashboardFragment void -$$Nest$fputmBluetoothA2dp(com.android.settings.development.DevelopmentSettingsDashboardFragment,android.bluetooth.BluetoothA2dp)
M d 1	1	39	com.android.settings.development.DevelopmentSettingsDashboardFragment void -$$Nest$mdisableDeveloperOptions(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	41	com.android.settings.development.DevelopmentSettingsDashboardFragment java.util.List -$$Nest$smbuildPreferenceControllers(android.content.Context,android.app.Activity,com.android.settingslib.core.lifecycle.Lifecycle,com.android.settings.development.DevelopmentSettingsDashboardFragment,com.android.settings.development.BluetoothA2dpConfigStore)
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment <clinit>()
M d 1	1	182	com.android.settings.development.DevelopmentSettingsDashboardFragment <init>()
M d 1	1	39	com.android.settings.development.DevelopmentSettingsDashboardFragment void access$000(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	2032	com.android.settings.development.DevelopmentSettingsDashboardFragment java.util.List buildPreferenceControllers(android.content.Context,android.app.Activity,com.android.settingslib.core.lifecycle.Lifecycle,com.android.settings.development.DevelopmentSettingsDashboardFragment,com.android.settings.development.BluetoothA2dpConfigStore)
M d 1	1	144	com.android.settings.development.DevelopmentSettingsDashboardFragment void disableDeveloperOptions()
M d 1	1	118	com.android.settings.development.DevelopmentSettingsDashboardFragment void enableDeveloperOptions()
M d 1	1	240	com.android.settings.development.DevelopmentSettingsDashboardFragment void handleQsTileLongPressActionIfAny()
M d 1	1	110	com.android.settings.development.DevelopmentSettingsDashboardFragment void registerReceivers()
M d 1	1	76	com.android.settings.development.DevelopmentSettingsDashboardFragment void unregisterReceivers()
M d 1	1	102	com.android.settings.development.DevelopmentSettingsDashboardFragment java.util.List createPreferenceControllers(android.content.Context)
M d 1	1	40	com.android.settings.development.DevelopmentSettingsDashboardFragment com.android.settingslib.core.AbstractPreferenceController getDevelopmentOptionsController(java.lang.Class)
M d 1	1	34	com.android.settings.development.DevelopmentSettingsDashboardFragment int getHelpResource()
M d 1	1	36	com.android.settings.development.DevelopmentSettingsDashboardFragment java.lang.String getLogTag()
M d 1	1	36	com.android.settings.development.DevelopmentSettingsDashboardFragment int getMetricsCategory()
M d 1	1	58	com.android.settings.development.DevelopmentSettingsDashboardFragment int getPreferenceScreenResId()
M d 1	1	266	com.android.settings.development.DevelopmentSettingsDashboardFragment void onActivityCreated(android.os.Bundle)
M d 1	1	104	com.android.settings.development.DevelopmentSettingsDashboardFragment void onActivityResult(int,int,android.content.Intent)
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment void onAdbClearKeysDialogConfirmed()
M d 1	1	96	com.android.settings.development.DevelopmentSettingsDashboardFragment void onBluetoothCodecChanged()
M d 1	1	88	com.android.settings.development.DevelopmentSettingsDashboardFragment void onBluetoothHDAudioEnabled(boolean)
M d 1	1	70	com.android.settings.development.DevelopmentSettingsDashboardFragment void onCreate(android.os.Bundle)
M d 1	1	88	com.android.settings.development.DevelopmentSettingsDashboardFragment android.view.View onCreateView(android.view.LayoutInflater,android.view.ViewGroup,android.os.Bundle)
M d 1	1	84	com.android.settings.development.DevelopmentSettingsDashboardFragment void onDestroyView()
M d 1	1	38	com.android.settings.development.DevelopmentSettingsDashboardFragment void onDisableDevelopmentOptionsConfirmed()
M d 1	1	44	com.android.settings.development.DevelopmentSettingsDashboardFragment void onDisableDevelopmentOptionsRejected()
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment void onDisableLogPersistDialogConfirmed()
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment void onDisableLogPersistDialogRejected()
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment void onEnableAdbDialogConfirmed()
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment void onEnableAdbDialogDismissed()
M d 1	1	38	com.android.settings.development.DevelopmentSettingsDashboardFragment void onEnableDevelopmentOptionsConfirmed()
M d 1	1	44	com.android.settings.development.DevelopmentSettingsDashboardFragment void onEnableDevelopmentOptionsRejected()
M d 1	1	76	com.android.settings.development.DevelopmentSettingsDashboardFragment void onNfcRebootDialogCanceled()
M d 1	1	76	com.android.settings.development.DevelopmentSettingsDashboardFragment void onNfcRebootDialogConfirmed()
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment void onOemUnlockDialogConfirmed()
M d 1	1	54	com.android.settings.development.DevelopmentSettingsDashboardFragment void onOemUnlockDialogDismissed()
M d 1	1	120	com.android.settings.development.DevelopmentSettingsDashboardFragment void onRebootDialogCanceled()
M d 1	1	120	com.android.settings.development.DevelopmentSettingsDashboardFragment void onRebootDialogConfirmed()
M d 1	1	76	com.android.settings.development.DevelopmentSettingsDashboardFragment void onSettingChanged()
M d 1	1	70	com.android.settings.development.DevelopmentSettingsDashboardFragment void onStart()
M d 1	1	64	com.android.settings.development.DevelopmentSettingsDashboardFragment void onStop()
M d 1	1	296	com.android.settings.development.DevelopmentSettingsDashboardFragment void onSwitchChanged(android.widget.Switch,boolean)
M d 1	1	34	com.android.settings.development.DevelopmentSettingsDashboardFragment boolean shouldSkipForInitialSUW()
F d 0	0	20	com.android.settings.development.DevelopmentSettingsDashboardFragment com.android.settings.search.BaseSearchIndexProvider SEARCH_INDEX_DATA_PROVIDER
F d 0	0	12	com.android.settings.development.DevelopmentSettingsDashboardFragment android.bluetooth.BluetoothA2dp mBluetoothA2dp
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment com.android.settings.development.BluetoothA2dpConfigStore mBluetoothA2dpConfigStore
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment android.content.BroadcastReceiver mBluetoothA2dpReceiver
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment android.bluetooth.BluetoothProfile$ServiceListener mBluetoothA2dpServiceListener
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment android.net.Uri mDevelopEnabled
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment android.database.ContentObserver mDeveloperSettingsObserver
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment android.content.BroadcastReceiver mEnableAdbReceiver
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment boolean mIsAvailable
F d 0	0	18	com.android.settings.development.DevelopmentSettingsDashboardFragment java.util.List mPreferenceControllers
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment com.android.settings.widget.SettingsMainSwitchBar mSwitchBar
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment com.android.settings.development.DevelopmentSwitchBarController mSwitchBarController
F d 0	0	10	com.android.settings.development.DevelopmentSettingsDashboardFragment java.lang.Runnable mSystemPropertiesChanged
C d 41	41	3426	com.android.settings.development.WirelessDebuggingFragment
M d 1	1	43	com.android.settings.development.WirelessDebuggingFragment boolean $r8$lambda$-nvjgRtFnwJg3l89Zz_h9b2zXJQ(com.android.settings.development.WirelessDebuggingFragment,androidx.preference.Preference)
M d 1	1	41	com.android.settings.development.WirelessDebuggingFragment boolean $r8$lambda$5VR9ADBHzMoUGB_C322peP3rnBA(com.android.settings.development.WirelessDebuggingFragment,androidx.preference.Preference)
M d 1	1	41	com.android.settings.development.WirelessDebuggingFragment boolean $r8$lambda$QhVIqKfZwP6xMv4yN4YMw-blY0E(com.android.settings.development.WirelessDebuggingFragment,androidx.preference.Preference)
M d 1	1	41	com.android.settings.development.WirelessDebuggingFragment boolean $r8$lambda$lJCINqMpPjWA1Yg1DmQwrRdmpp4(com.android.settings.development.WirelessDebuggingFragment,java.util.Map,java.util.Map$Entry)
M d 1	1	37	com.android.settings.development.WirelessDebuggingFragment android.debug.IAdbManager -$$Nest$fgetmAdbManager(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	37	com.android.settings.development.WirelessDebuggingFragment androidx.preference.Preference -$$Nest$fgetmIpAddrPreference(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	37	com.android.settings.development.WirelessDebuggingFragment com.android.settings.development.AdbWirelessDialog -$$Nest$fgetmPairingCodeDialog(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	37	com.android.settings.development.WirelessDebuggingFragment void -$$Nest$fputmPairingCodeDialog(com.android.settings.development.WirelessDebuggingFragment,com.android.settings.development.AdbWirelessDialog)
M d 1	1	39	com.android.settings.development.WirelessDebuggingFragment void -$$Nest$mupdatePairedDevicePreferences(com.android.settings.development.WirelessDebuggingFragment,java.util.Map)
M d 1	1	37	com.android.settings.development.WirelessDebuggingFragment com.android.settings.development.AdbIpAddressPreferenceController -$$Nest$sfgetsAdbIpAddressPreferenceController()
M d 1	1	54	com.android.settings.development.WirelessDebuggingFragment <clinit>()
M d 1	1	68	com.android.settings.development.WirelessDebuggingFragment <init>()
M d 1	1	39	com.android.settings.development.WirelessDebuggingFragment void access$000(com.android.settings.development.WirelessDebuggingFragment,int)
M d 1	1	39	com.android.settings.development.WirelessDebuggingFragment void access$100(com.android.settings.development.WirelessDebuggingFragment,int)
M d 1	1	39	com.android.settings.development.WirelessDebuggingFragment void access$200(com.android.settings.development.WirelessDebuggingFragment,int)
M d 1	1	216	com.android.settings.development.WirelessDebuggingFragment void addPreferences()
M d 1	1	62	com.android.settings.development.WirelessDebuggingFragment java.util.List buildPreferenceControllers(android.content.Context,android.app.Activity,com.android.settings.development.WirelessDebuggingFragment,com.android.settingslib.core.lifecycle.Lifecycle)
M d 1	1	43	com.android.settings.development.WirelessDebuggingFragment boolean lambda$addPreferences$0(androidx.preference.Preference)
M d 1	1	45	com.android.settings.development.WirelessDebuggingFragment boolean lambda$updatePairedDevicePreferences$1(androidx.preference.Preference)
M d 1	1	125	com.android.settings.development.WirelessDebuggingFragment boolean lambda$updatePairedDevicePreferences$2(java.util.Map,java.util.Map$Entry)
M d 1	1	45	com.android.settings.development.WirelessDebuggingFragment boolean lambda$updatePairedDevicePreferences$3(androidx.preference.Preference)
M d 1	1	146	com.android.settings.development.WirelessDebuggingFragment void launchPairedDeviceDetailsFragment(com.android.settings.development.AdbPairedDevicePreference)
M d 1	1	86	com.android.settings.development.WirelessDebuggingFragment void showDebuggingPreferences()
M d 1	1	86	com.android.settings.development.WirelessDebuggingFragment void showOffMessage()
M d 1	1	386	com.android.settings.development.WirelessDebuggingFragment void updatePairedDevicePreferences(java.util.Map)
M d 1	1	58	com.android.settings.development.WirelessDebuggingFragment java.util.List createPreferenceControllers(android.content.Context)
M d 1	1	36	com.android.settings.development.WirelessDebuggingFragment int getDialogMetricsCategory(int)
M d 1	1	36	com.android.settings.development.WirelessDebuggingFragment java.lang.String getLogTag()
M d 1	1	36	com.android.settings.development.WirelessDebuggingFragment int getMetricsCategory()
M d 1	1	38	com.android.settings.development.WirelessDebuggingFragment int getPreferenceScreenResId()
M d 1	1	131	com.android.settings.development.WirelessDebuggingFragment void handlePairedDeviceRequest(int,android.content.Intent)
M d 1	1	84	com.android.settings.development.WirelessDebuggingFragment void handlePairingDeviceRequest(int,android.content.Intent)
M d 1	1	118	com.android.settings.development.WirelessDebuggingFragment void onActivityCreated(android.os.Bundle)
M d 1	1	62	com.android.settings.development.WirelessDebuggingFragment void onActivityResult(int,int,android.content.Intent)
M d 1	1	60	com.android.settings.development.WirelessDebuggingFragment void onAttach(android.content.Context)
M d 1	1	86	com.android.settings.development.WirelessDebuggingFragment void onCreate(android.os.Bundle)
M d 1	1	147	com.android.settings.development.WirelessDebuggingFragment android.app.Dialog onCreateDialog(int)
M d 1	1	48	com.android.settings.development.WirelessDebuggingFragment void onDestroyView()
M d 1	1	239	com.android.settings.development.WirelessDebuggingFragment void onEnabled(boolean)
M d 1	1	64	com.android.settings.development.WirelessDebuggingFragment void onPause()
M d 1	1	62	com.android.settings.development.WirelessDebuggingFragment void onResume()
F d 0	0	20	com.android.settings.development.WirelessDebuggingFragment com.android.settings.search.BaseSearchIndexProvider SEARCH_INDEX_DATA_PROVIDER
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment com.android.settings.development.AdbIpAddressPreferenceController sAdbIpAddressPreferenceController
F d 0	0	12	com.android.settings.development.WirelessDebuggingFragment android.debug.IAdbManager mAdbManager
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment androidx.preference.Preference mCodePairingPreference
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment int mConnectionPort
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment androidx.preference.Preference mDeviceNamePreference
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment androidx.preference.PreferenceCategory mFooterCategory
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment android.content.IntentFilter mIntentFilter
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment androidx.preference.Preference mIpAddrPreference
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment com.android.settingslib.widget.FooterPreference mOffMessagePreference
F d 0	0	18	com.android.settings.development.WirelessDebuggingFragment java.util.Map mPairedDevicePreferences
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment androidx.preference.PreferenceCategory mPairedDevicesCategory
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment com.android.settings.development.AdbWirelessDialog mPairingCodeDialog
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment com.android.settings.development.WirelessDebuggingFragment$PairingCodeDialogListener mPairingCodeDialogListener
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment androidx.preference.PreferenceCategory mPairingMethodsCategory
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment android.content.BroadcastReceiver mReceiver
F d 0	0	10	com.android.settings.development.WirelessDebuggingFragment com.android.settings.development.WirelessDebuggingEnabler mWifiDebuggingEnabler
P d 32	32	3136	com.android.settings.development.compat
C d 24	24	2359	com.android.settings.development.compat.PlatformCompatDashboard
M d 1	1	41	com.android.settings.development.compat.PlatformCompatDashboard void $r8$lambda$-YCrjBVIRVAgfDu8rnfQBoaDEbc(com.android.settings.development.compat.PlatformCompatDashboard,android.content.DialogInterface)
--
F d 0	0	10	com.android.settings.development.OverlayCategoryPreferenceController android.content.pm.PackageManager mPackageManager
F d 0	0	10	com.android.settings.development.OverlayCategoryPreferenceController androidx.preference.ListPreference mPreference
C d 19	19	1530	com.android.settings.development.OemUnlockPreferenceController
M d 1	1	170	com.android.settings.development.OemUnlockPreferenceController <init>(android.content.Context,android.app.Activity,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	62	com.android.settings.development.OemUnlockPreferenceController boolean enableOemUnlockPreference()
M d 1	1	80	com.android.settings.development.OemUnlockPreferenceController void handleDeveloperOptionsToggled()
M d 1	1	86	com.android.settings.development.OemUnlockPreferenceController boolean isSimLockedDevice()
--
M d 1	1	88	com.android.settings.development.OemUnlockPreferenceController boolean showKeyguardConfirmation(android.content.res.Resources,int)
M d 1	1	122	com.android.settings.development.OemUnlockPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.OemUnlockPreferenceController android.app.Activity mActivity
F d 0	0	10	com.android.settings.development.OemUnlockPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
F d 0	0	10	com.android.settings.development.OemUnlockPreferenceController android.service.oemlock.OemLockManager mOemLockManager
F d 0	0	10	com.android.settings.development.OemUnlockPreferenceController com.android.settingslib.RestrictedSwitchPreference mPreference
F d 0	0	10	com.android.settings.development.OemUnlockPreferenceController android.telephony.TelephonyManager mTelephonyManager
--
F d 0	0	12	com.android.settings.development.EnableVerboseVendorLoggingPreferenceController int mDumpstateHalVersion
C d 13	13	1201	com.android.settings.development.MockLocationAppPreferenceController
M d 1	1	52	com.android.settings.development.MockLocationAppPreferenceController <clinit>()
M d 1	1	76	com.android.settings.development.MockLocationAppPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	87	com.android.settings.development.MockLocationAppPreferenceController java.lang.String getAppLabel(java.lang.String)
M d 1	1	138	com.android.settings.development.MockLocationAppPreferenceController void removeAllMockLocations()
M d 1	1	83	com.android.settings.development.MockLocationAppPreferenceController void removeMockLocationForApp(java.lang.String)
--
M d 1	1	38	com.android.settings.development.MockLocationAppPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.MockLocationAppPreferenceController int[] MOCK_LOCATION_APP_OPS
F d 0	0	12	com.android.settings.development.MockLocationAppPreferenceController android.app.AppOpsManager mAppsOpsManager
F d 0	0	10	com.android.settings.development.MockLocationAppPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
F d 0	0	10	com.android.settings.development.MockLocationAppPreferenceController android.content.pm.PackageManager mPackageManager
C d 13	13	790	com.android.settings.development.DevelopmentMemtagPreferenceController
M d 1	1	42	com.android.settings.development.DevelopmentMemtagPreferenceController <init>(android.content.Context,java.lang.String)
--
F d 0	0	15	com.android.settings.development.CachedAppsFreezerPreferenceController java.lang.String CACHED_APPS_FREEZER_KEY
F d 0	0	12	com.android.settings.development.CachedAppsFreezerPreferenceController java.lang.String[] mListSummaries
F d 0	0	10	com.android.settings.development.CachedAppsFreezerPreferenceController java.lang.String[] mListValues
C d 12	12	936	com.android.settings.development.WirelessDebuggingPreferenceController
M d 1	1	124	com.android.settings.development.WirelessDebuggingPreferenceController <init>(android.content.Context,com.android.settingslib.core.lifecycle.Lifecycle)
M d 1	1	37	com.android.settings.development.WirelessDebuggingPreferenceController androidx.preference.Preference access$000(com.android.settings.development.WirelessDebuggingPreferenceController)
M d 1	1	112	com.android.settings.development.WirelessDebuggingPreferenceController boolean isWifiConnected(android.content.Context)
M d 1	1	40	com.android.settings.development.WirelessDebuggingPreferenceController void displayPreference(androidx.preference.PreferenceScreen)
M d 1	1	38	com.android.settings.development.WirelessDebuggingPreferenceController java.lang.String getPreferenceKey()
M d 1	1	79	com.android.settings.development.WirelessDebuggingPreferenceController boolean isAvailable()
M d 1	1	72	com.android.settings.development.WirelessDebuggingPreferenceController void onDeveloperOptionsSwitchDisabled()
M d 1	1	50	com.android.settings.development.WirelessDebuggingPreferenceController void onDeveloperOptionsSwitchEnabled()
M d 1	1	46	com.android.settings.development.WirelessDebuggingPreferenceController void onPause()
M d 1	1	116	com.android.settings.development.WirelessDebuggingPreferenceController boolean onPreferenceChange(androidx.preference.Preference,java.lang.Object)
M d 1	1	60	com.android.settings.development.WirelessDebuggingPreferenceController void onResume()
M d 1	1	66	com.android.settings.development.WirelessDebuggingPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.WirelessDebuggingPreferenceController android.debug.IAdbManager mAdbManager
F d 0	0	10	com.android.settings.development.WirelessDebuggingPreferenceController android.content.ContentResolver mContentResolver
F d 0	0	10	com.android.settings.development.WirelessDebuggingPreferenceController android.os.Handler mHandler
F d 0	0	10	com.android.settings.development.WirelessDebuggingPreferenceController android.database.ContentObserver mSettingsObserver
C d 12	12	897	com.android.settings.development.AdbIpAddressPreferenceController
M d 1	1	60	com.android.settings.development.AdbIpAddressPreferenceController <clinit>()
M d 1	1	84	com.android.settings.development.AdbIpAddressPreferenceController <init>(android.content.Context,com.android.settingslib.core.lifecycle.Lifecycle)
--
M d 1	1	52	com.android.settings.development.MemoryUsagePreferenceController void setDuration()
M d 1	1	48	com.android.settings.development.MemoryUsagePreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.MemoryUsagePreferenceController com.android.settings.applications.ProcStatsData mProcStatsData
C d 10	10	858	com.android.settings.development.WirelessDebuggingEnabler
M d 1	1	43	com.android.settings.development.WirelessDebuggingEnabler boolean -$$Nest$misAdbWifiEnabled(com.android.settings.development.WirelessDebuggingEnabler)
M d 1	1	39	com.android.settings.development.WirelessDebuggingEnabler void -$$Nest$monWirelessDebuggingEnabled(com.android.settings.development.WirelessDebuggingEnabler,boolean)
M d 1	1	128	com.android.settings.development.WirelessDebuggingEnabler <init>(android.content.Context,com.android.settings.widget.SwitchWidgetController,com.android.settings.development.WirelessDebuggingEnabler$OnEnabledListener,com.android.settingslib.core.lifecycle.Lifecycle)
M d 1	1	56	com.android.settings.development.WirelessDebuggingEnabler boolean isAdbWifiEnabled()
M d 1	1	56	com.android.settings.development.WirelessDebuggingEnabler void onWirelessDebuggingEnabled(boolean)
M d 1	1	72	com.android.settings.development.WirelessDebuggingEnabler void onPause()
M d 1	1	98	com.android.settings.development.WirelessDebuggingEnabler void onResume()
M d 1	1	98	com.android.settings.development.WirelessDebuggingEnabler boolean onSwitchToggled(boolean)
M d 1	1	66	com.android.settings.development.WirelessDebuggingEnabler void teardownSwitchController()
M d 1	1	54	com.android.settings.development.WirelessDebuggingEnabler void writeAdbWifiSetting(boolean)
F d 0	0	12	com.android.settings.development.WirelessDebuggingEnabler android.content.ContentResolver mContentResolver
F d 0	0	10	com.android.settings.development.WirelessDebuggingEnabler android.content.Context mContext
F d 0	0	10	com.android.settings.development.WirelessDebuggingEnabler android.os.Handler mHandler
F d 0	0	10	com.android.settings.development.WirelessDebuggingEnabler com.android.settings.development.WirelessDebuggingEnabler$OnEnabledListener mListener
F d 0	0	10	com.android.settings.development.WirelessDebuggingEnabler boolean mListeningToOnSwitchChange
F d 0	0	10	com.android.settings.development.WirelessDebuggingEnabler android.database.ContentObserver mSettingsObserver
F d 0	0	10	com.android.settings.development.WirelessDebuggingEnabler com.android.settings.widget.SwitchWidgetController mSwitchWidget
C d 9	9	883	com.android.settings.development.BluetoothSnoopLogFilterProfileMapPreferenceController
M d 1	1	120	com.android.settings.development.BluetoothSnoopLogFilterProfileMapPreferenceController <init>(android.content.Context)
M d 1	1	66	com.android.settings.development.BluetoothSnoopLogFilterProfileMapPreferenceController boolean isSnoopLogModeFilteredEnabled()
--
F d 0	0	10	com.android.settings.development.BluetoothSnoopLogFilterProfilePbapPreferenceController java.lang.String[] mListValues
F d 0	0	10	com.android.settings.development.BluetoothSnoopLogFilterProfilePbapPreferenceController java.lang.String mProfilesFilterDisabledEntry
C d 9	9	757	com.android.settings.development.SelectDebugAppPreferenceController
M d 1	1	62	com.android.settings.development.SelectDebugAppPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	87	com.android.settings.development.SelectDebugAppPreferenceController java.lang.String getAppLabel(java.lang.String)
M d 1	1	162	com.android.settings.development.SelectDebugAppPreferenceController void updatePreferenceSummary()
M d 1	1	52	com.android.settings.development.SelectDebugAppPreferenceController android.content.Intent getActivityStartIntent()
--
M d 1	1	86	com.android.settings.development.SelectDebugAppPreferenceController boolean onActivityResult(int,int,android.content.Intent)
M d 1	1	74	com.android.settings.development.SelectDebugAppPreferenceController void onDeveloperOptionsSwitchDisabled()
M d 1	1	38	com.android.settings.development.SelectDebugAppPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.SelectDebugAppPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
F d 0	0	10	com.android.settings.development.SelectDebugAppPreferenceController android.content.pm.PackageManager mPackageManager
C d 9	9	630	com.android.settings.development.WaitForDebuggerPreferenceController
M d 1	1	42	com.android.settings.development.WaitForDebuggerPreferenceController <init>(android.content.Context)
--
F d 0	0	12	com.android.settings.development.BackgroundProcessLimitPreferenceController java.lang.String[] mListSummaries
F d 0	0	10	com.android.settings.development.BackgroundProcessLimitPreferenceController java.lang.String[] mListValues
C d 8	8	628	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController
M d 1	1	52	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController java.lang.String getPreferenceKey()
M d 1	1	74	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController boolean isDefaultValue()
M d 1	1	88	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController void onDeveloperOptionsSwitchDisabled()
--
M d 1	1	104	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController void onRebootDialogConfirmed()
M d 1	1	114	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController boolean mChanged
F d 0	0	10	com.android.settings.development.BluetoothA2dpHwOffloadPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 8	8	780	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController
M d 1	1	80	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController java.lang.String getPreferenceKey()
M d 1	1	98	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController boolean isDefaultValue()
M d 1	1	158	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController void onDeveloperOptionsSwitchDisabled()
--
M d 1	1	162	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController android.bluetooth.BluetoothAdapter mBluetoothAdapter
F d 0	0	10	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController boolean mChanged
F d 0	0	10	com.android.settings.development.BluetoothLeAudioHwOffloadPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 8	8	593	com.android.settings.development.ClearAdbKeysPreferenceController
M d 1	1	70	com.android.settings.development.ClearAdbKeysPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	72	com.android.settings.development.ClearAdbKeysPreferenceController void displayPreference(androidx.preference.PreferenceScreen)
M d 1	1	36	com.android.settings.development.ClearAdbKeysPreferenceController java.lang.String getPreferenceKey()
M d 1	1	90	com.android.settings.development.ClearAdbKeysPreferenceController boolean handlePreferenceTreeClick(androidx.preference.Preference)
--
M d 1	1	75	com.android.settings.development.ClearAdbKeysPreferenceController void onClearAdbKeysConfirmed()
M d 1	1	56	com.android.settings.development.ClearAdbKeysPreferenceController void onDeveloperOptionsSwitchEnabled()
F d 0	0	12	com.android.settings.development.ClearAdbKeysPreferenceController android.debug.IAdbManager mAdbManager
F d 0	0	10	com.android.settings.development.ClearAdbKeysPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 8	8	487	com.android.settings.development.KeepActivitiesPreferenceController
M d 1	1	42	com.android.settings.development.KeepActivitiesPreferenceController <init>(android.content.Context)
M d 1	1	55	com.android.settings.development.KeepActivitiesPreferenceController void writeImmediatelyDestroyActivitiesOptions(boolean)
--
F d 0	0	12	com.android.settings.development.KeepActivitiesPreferenceController int SETTING_VALUE_OFF
F d 0	0	12	com.android.settings.development.KeepActivitiesPreferenceController android.app.IActivityManager mActivityManager
C d 8	8	861	com.android.settings.development.NfcSnoopLogPreferenceController
M d 1	1	52	com.android.settings.development.NfcSnoopLogPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.NfcSnoopLogPreferenceController java.lang.String getPreferenceKey()
M d 1	1	131	com.android.settings.development.NfcSnoopLogPreferenceController boolean isDefaultValue()
M d 1	1	139	com.android.settings.development.NfcSnoopLogPreferenceController void onDeveloperOptionsSwitchDisabled()
--
F d 0	0	13	com.android.settings.development.NfcSnoopLogPreferenceController java.lang.String NFCSNOOP_MODE_FULL
F d 0	0	14	com.android.settings.development.NfcSnoopLogPreferenceController java.lang.String NFC_NFCSNOOP_LOG_MODE_PROPERTY
F d 0	0	12	com.android.settings.development.NfcSnoopLogPreferenceController boolean mChanged
F d 0	0	10	com.android.settings.development.NfcSnoopLogPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 8	8	878	com.android.settings.development.NfcVerboseVendorLogPreferenceController
M d 1	1	52	com.android.settings.development.NfcVerboseVendorLogPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.NfcVerboseVendorLogPreferenceController java.lang.String getPreferenceKey()
M d 1	1	135	com.android.settings.development.NfcVerboseVendorLogPreferenceController boolean isDefaultValue()
M d 1	1	139	com.android.settings.development.NfcVerboseVendorLogPreferenceController void onDeveloperOptionsSwitchDisabled()
--
F d 0	0	13	com.android.settings.development.NfcVerboseVendorLogPreferenceController java.lang.String VERBOSE_VENDOR_LOG_DISABLED
F d 0	0	14	com.android.settings.development.NfcVerboseVendorLogPreferenceController java.lang.String VERBOSE_VENDOR_LOG_ENABLED
F d 0	0	12	com.android.settings.development.NfcVerboseVendorLogPreferenceController boolean mChanged
F d 0	0	10	com.android.settings.development.NfcVerboseVendorLogPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 8	8	438	com.android.settings.development.OverlaySettingsPreferenceController
M d 1	1	42	com.android.settings.development.OverlaySettingsPreferenceController <init>(android.content.Context)
M d 1	1	62	com.android.settings.development.OverlaySettingsPreferenceController boolean isOverlaySettingsEnabled(android.content.Context)
--
F d 0	0	10	com.android.settings.development.DSULoader$DSUPackage java.net.URL mUri
F d 0	0	10	com.android.settings.development.DSULoader$DSUPackage int[] mVndk
F d 0	0	11	com.android.settings.development.DSULoader$DSUPackage com.android.settings.development.DSULoader this$0
C d 7	7	516	com.android.settings.development.AdbDeviceDetailsActionController
M d 1	1	41	com.android.settings.development.AdbDeviceDetailsActionController void $r8$lambda$WUT-SbCb8jJKJXSQBGrfRq3HOGY(com.android.settings.development.AdbDeviceDetailsActionController,android.view.View)
M d 1	1	48	com.android.settings.development.AdbDeviceDetailsActionController <init>(android.debug.PairDevice,android.content.Context,androidx.fragment.app.Fragment)
M d 1	1	110	com.android.settings.development.AdbDeviceDetailsActionController void forgetDevice()
M d 1	1	39	com.android.settings.development.AdbDeviceDetailsActionController void lambda$displayPreference$0(android.view.View)
M d 1	1	120	com.android.settings.development.AdbDeviceDetailsActionController void displayPreference(androidx.preference.PreferenceScreen)
M d 1	1	36	com.android.settings.development.AdbDeviceDetailsActionController java.lang.String getPreferenceKey()
M d 1	1	34	com.android.settings.development.AdbDeviceDetailsActionController boolean isAvailable()
F d 0	0	15	com.android.settings.development.AdbDeviceDetailsActionController java.lang.String KEY_BUTTONS_PREF
F d 0	0	12	com.android.settings.development.AdbDeviceDetailsActionController com.android.settingslib.widget.ActionButtonsPreference mButtonsPref
F d 0	0	10	com.android.settings.development.AdbDeviceDetailsActionController androidx.fragment.app.Fragment mFragment
F d 0	0	10	com.android.settings.development.AdbDeviceDetailsActionController android.debug.PairDevice mPairedDevice
C d 7	7	450	com.android.settings.development.AdbPairedDevicePreference
M d 1	1	66	com.android.settings.development.AdbPairedDevicePreference <init>(android.debug.PairDevice,android.content.Context)
M d 1	1	84	com.android.settings.development.AdbPairedDevicePreference void setTitle(com.android.settings.development.AdbPairedDevicePreference,android.debug.PairDevice)
M d 1	1	40	com.android.settings.development.AdbPairedDevicePreference int getWidgetLayoutResourceId()
M d 1	1	82	com.android.settings.development.AdbPairedDevicePreference void onBindViewHolder(androidx.preference.PreferenceViewHolder)
M d 1	1	42	com.android.settings.development.AdbPairedDevicePreference void refresh()
M d 1	1	48	com.android.settings.development.AdbPairedDevicePreference void savePairedDeviceToExtras(android.os.Bundle)
M d 1	1	36	com.android.settings.development.AdbPairedDevicePreference void setPairedDevice(android.debug.PairDevice)
F d 0	0	12	com.android.settings.development.AdbPairedDevicePreference android.debug.PairDevice mPairedDevice
C d 7	7	620	com.android.settings.development.AnimatorDurationScalePreferenceController
M d 1	1	120	com.android.settings.development.AnimatorDurationScalePreferenceController <init>(android.content.Context)
M d 1	1	139	com.android.settings.development.AnimatorDurationScalePreferenceController void updateAnimationScaleValue()
--
F d 0	0	10	com.android.settings.development.AutomaticSystemServerHeapDumpPreferenceController android.os.UserManager mUserManager
C d 6	6	452	com.android.settings.development.BackAnimationPreferenceController
M d 1	1	48	com.android.settings.development.BackAnimationPreferenceController <init>(android.content.Context)
M d 1	1	50	com.android.settings.development.BackAnimationPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.BackAnimationPreferenceController java.lang.String getPreferenceKey()
M d 1	1	76	com.android.settings.development.BackAnimationPreferenceController void onDeveloperOptionsSwitchDisabled()
M d 1	1	86	com.android.settings.development.BackAnimationPreferenceController boolean onPreferenceChange(androidx.preference.Preference,java.lang.Object)
M d 1	1	78	com.android.settings.development.BackAnimationPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.BackAnimationPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 6	6	521	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController
M d 1	1	80	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController java.lang.String getPreferenceKey()
M d 1	1	50	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController boolean onPreferenceChange(androidx.preference.Preference,java.lang.Object)
M d 1	1	38	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController void onRebootDialogCanceled()
--
F d 0	0	16	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController java.lang.String LE_AUDIO_ALLOW_LIST_ENABLED_PROPERTY
F d 0	0	12	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController android.bluetooth.BluetoothAdapter mBluetoothAdapter
F d 0	0	10	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController boolean mChanged
F d 0	0	10	com.android.settings.development.BluetoothLeAudioAllowListPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 6	6	519	com.android.settings.development.BluetoothLeAudioPreferenceController
M d 1	1	80	com.android.settings.development.BluetoothLeAudioPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.BluetoothLeAudioPreferenceController java.lang.String getPreferenceKey()
M d 1	1	50	com.android.settings.development.BluetoothLeAudioPreferenceController boolean onPreferenceChange(androidx.preference.Preference,java.lang.Object)
M d 1	1	38	com.android.settings.development.BluetoothLeAudioPreferenceController void onRebootDialogCanceled()
--
F d 0	0	16	com.android.settings.development.BluetoothLeAudioPreferenceController java.lang.String LE_AUDIO_SWITCHER_DISABLED_PROPERTY
F d 0	0	12	com.android.settings.development.BluetoothLeAudioPreferenceController android.bluetooth.BluetoothAdapter mBluetoothAdapter
F d 0	0	10	com.android.settings.development.BluetoothLeAudioPreferenceController boolean mChanged
F d 0	0	10	com.android.settings.development.BluetoothLeAudioPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 6	6	687	com.android.settings.development.BluetoothSnoopLogPreferenceController
M d 1	1	98	com.android.settings.development.BluetoothSnoopLogPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	106	com.android.settings.development.BluetoothSnoopLogPreferenceController int getDefaultModeIndex()
M d 1	1	36	com.android.settings.development.BluetoothSnoopLogPreferenceController java.lang.String getPreferenceKey()
M d 1	1	112	com.android.settings.development.BluetoothSnoopLogPreferenceController void onDeveloperOptionsSwitchDisabled()
--
F d 0	0	12	com.android.settings.development.BluetoothSnoopLogPreferenceController int BTSNOOP_LOG_MODE_DISABLED_INDEX
F d 0	0	12	com.android.settings.development.BluetoothSnoopLogPreferenceController int BTSNOOP_LOG_MODE_FILTERED_INDEX
F d 0	0	12	com.android.settings.development.BluetoothSnoopLogPreferenceController int BTSNOOP_LOG_MODE_FULL_INDEX
F d 0	0	12	com.android.settings.development.BluetoothSnoopLogPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
F d 0	0	10	com.android.settings.development.BluetoothSnoopLogPreferenceController java.lang.String[] mListEntries
F d 0	0	10	com.android.settings.development.BluetoothSnoopLogPreferenceController java.lang.String[] mListValues
C d 6	6	484	com.android.settings.development.CameraLaserSensorPreferenceController
--
F d 0	0	12	com.android.settings.development.DebugNonRectClipOperationsPreferenceController java.lang.String[] mListSummaries
F d 0	0	10	com.android.settings.development.DebugNonRectClipOperationsPreferenceController java.lang.String[] mListValues
C d 6	6	451	com.android.settings.development.DesktopModePreferenceController
M d 1	1	46	com.android.settings.development.DesktopModePreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.DesktopModePreferenceController java.lang.String getBuildType()
M d 1	1	36	com.android.settings.development.DesktopModePreferenceController java.lang.String getPreferenceKey()
M d 1	1	76	com.android.settings.development.DesktopModePreferenceController void onDeveloperOptionsSwitchDisabled()
--
M d 1	1	78	com.android.settings.development.DesktopModePreferenceController void updateState(androidx.preference.Preference)
F d 0	0	14	com.android.settings.development.DesktopModePreferenceController int SETTING_VALUE_OFF
F d 0	0	12	com.android.settings.development.DesktopModePreferenceController int SETTING_VALUE_ON
F d 0	0	12	com.android.settings.development.DesktopModePreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 6	6	451	com.android.settings.development.FreeformWindowsPreferenceController
M d 1	1	46	com.android.settings.development.FreeformWindowsPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.FreeformWindowsPreferenceController java.lang.String getBuildType()
M d 1	1	36	com.android.settings.development.FreeformWindowsPreferenceController java.lang.String getPreferenceKey()
M d 1	1	76	com.android.settings.development.FreeformWindowsPreferenceController void onDeveloperOptionsSwitchDisabled()
--
M d 1	1	78	com.android.settings.development.FreeformWindowsPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	14	com.android.settings.development.FreeformWindowsPreferenceController int SETTING_VALUE_OFF
F d 0	0	12	com.android.settings.development.FreeformWindowsPreferenceController int SETTING_VALUE_ON
F d 0	0	12	com.android.settings.development.FreeformWindowsPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 6	6	421	com.android.settings.development.NotificationChannelWarningsPreferenceController
M d 1	1	42	com.android.settings.development.NotificationChannelWarningsPreferenceController <init>(android.content.Context)
M d 1	1	40	com.android.settings.development.NotificationChannelWarningsPreferenceController java.lang.String getPreferenceKey()
--
F d 0	0	12	com.android.settings.development.SystemServerHeapDumpPreferenceController android.os.Handler mHandler
F d 0	0	10	com.android.settings.development.SystemServerHeapDumpPreferenceController android.os.UserManager mUserManager
C d 6	6	318	com.android.settings.development.LogPersistPreferenceController
M d 1	1	46	com.android.settings.development.LogPersistPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment,com.android.settingslib.core.lifecycle.Lifecycle)
M d 1	1	50	com.android.settings.development.LogPersistPreferenceController void onDeveloperOptionsSwitchDisabled()
M d 1	1	46	com.android.settings.development.LogPersistPreferenceController void onDisableLogPersistDialogConfirmed()
M d 1	1	38	com.android.settings.development.LogPersistPreferenceController void onDisableLogPersistDialogRejected()
M d 1	1	42	com.android.settings.development.LogPersistPreferenceController void showConfirmationDialog(androidx.preference.Preference)
M d 1	1	38	com.android.settings.development.LogPersistPreferenceController void updateState(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.LogPersistPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 6	6	482	com.android.settings.development.DisableDevSettingsDialogFragment
M d 1	1	42	com.android.settings.development.DisableDevSettingsDialogFragment <init>()
M d 1	1	42	com.android.settings.development.DisableDevSettingsDialogFragment com.android.settings.development.DisableDevSettingsDialogFragment newInstance()
M d 1	1	82	com.android.settings.development.DisableDevSettingsDialogFragment void show(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.DisableDevSettingsDialogFragment int getMetricsCategory()
M d 1	1	118	com.android.settings.development.DisableDevSettingsDialogFragment void onClick(android.content.DialogInterface,int)
M d 1	1	114	com.android.settings.development.DisableDevSettingsDialogFragment android.app.Dialog onCreateDialog(android.os.Bundle)
--
M d 1	1	70	com.android.settings.development.EnableOemUnlockSettingWarningDialog void onClick(android.content.DialogInterface,int)
M d 1	1	112	com.android.settings.development.EnableOemUnlockSettingWarningDialog android.app.Dialog onCreateDialog(android.os.Bundle)
M d 1	1	62	com.android.settings.development.EnableOemUnlockSettingWarningDialog void onDismiss(android.content.DialogInterface)
C d 6	6	404	com.android.settings.development.AdbDeviceDetailsFragment
M d 1	1	42	com.android.settings.development.AdbDeviceDetailsFragment <init>()
M d 1	1	104	com.android.settings.development.AdbDeviceDetailsFragment java.util.List createPreferenceControllers(android.content.Context)
M d 1	1	36	com.android.settings.development.AdbDeviceDetailsFragment java.lang.String getLogTag()
M d 1	1	36	com.android.settings.development.AdbDeviceDetailsFragment int getMetricsCategory()
M d 1	1	38	com.android.settings.development.AdbDeviceDetailsFragment int getPreferenceScreenResId()
M d 1	1	80	com.android.settings.development.AdbDeviceDetailsFragment void onAttach(android.content.Context)
F d 0	0	12	com.android.settings.development.AdbDeviceDetailsFragment android.debug.PairDevice mPairedDevice
C d 6	6	342	com.android.settings.development.DevelopmentMemtagPage
M d 1	1	56	com.android.settings.development.DevelopmentMemtagPage <clinit>()
M d 1	1	40	com.android.settings.development.DevelopmentMemtagPage <init>()
--
F d 0	0	13	com.android.settings.development.OverlayCategoryPreferenceController$1 com.android.settings.development.OverlayCategoryPreferenceController this$0
F d 0	0	11	com.android.settings.development.OverlayCategoryPreferenceController$1 java.lang.String val$currentPackageName
F d 0	0	11	com.android.settings.development.OverlayCategoryPreferenceController$1 java.lang.String val$packageName
C d 5	5	414	com.android.settings.development.AdbDeviceDetailsHeaderController
M d 1	1	50	com.android.settings.development.AdbDeviceDetailsHeaderController <init>(android.debug.PairDevice,android.content.Context,androidx.fragment.app.Fragment)
M d 1	1	152	com.android.settings.development.AdbDeviceDetailsHeaderController void setupEntityHeader(androidx.preference.PreferenceScreen)
M d 1	1	46	com.android.settings.development.AdbDeviceDetailsHeaderController void displayPreference(androidx.preference.PreferenceScreen)
M d 1	1	36	com.android.settings.development.AdbDeviceDetailsHeaderController java.lang.String getPreferenceKey()
M d 1	1	34	com.android.settings.development.AdbDeviceDetailsHeaderController boolean isAvailable()
F d 0	0	15	com.android.settings.development.AdbDeviceDetailsHeaderController java.lang.String KEY_HEADER
F d 0	0	12	com.android.settings.development.AdbDeviceDetailsHeaderController com.android.settings.widget.EntityHeaderController mEntityHeaderController
F d 0	0	10	com.android.settings.development.AdbDeviceDetailsHeaderController androidx.fragment.app.Fragment mFragment
F d 0	0	10	com.android.settings.development.AdbDeviceDetailsHeaderController android.debug.PairDevice mPairedDevice
C d 5	5	377	com.android.settings.development.AllowAppsOnExternalPreferenceController
M d 1	1	42	com.android.settings.development.AllowAppsOnExternalPreferenceController <init>(android.content.Context)
M d 1	1	38	com.android.settings.development.AllowAppsOnExternalPreferenceController java.lang.String getPreferenceKey()
--
F d 0	0	12	com.android.settings.development.WifiVerboseLoggingPreferenceController int SETTING_VALUE_ON
F d 0	0	12	com.android.settings.development.WifiVerboseLoggingPreferenceController android.net.wifi.WifiManager mWifiManager
C d 5	5	286	com.android.settings.development.AdbPreferenceController
M d 1	1	46	com.android.settings.development.AdbPreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	42	com.android.settings.development.AdbPreferenceController void onAdbDialogConfirmed()
M d 1	1	42	com.android.settings.development.AdbPreferenceController void onAdbDialogDismissed()
M d 1	1	56	com.android.settings.development.AdbPreferenceController void onDeveloperOptionsSwitchDisabled()
M d 1	1	42	com.android.settings.development.AdbPreferenceController void showConfirmationDialog(androidx.preference.Preference)
F d 0	0	12	com.android.settings.development.AdbPreferenceController com.android.settings.development.DevelopmentSettingsDashboardFragment mFragment
C d 5	5	352	com.android.settings.development.BackAnimationPreferenceDialog
M d 1	1	42	com.android.settings.development.BackAnimationPreferenceDialog <init>()
M d 1	1	94	com.android.settings.development.BackAnimationPreferenceDialog void show(androidx.fragment.app.Fragment)
--
M d 1	1	100	com.android.settings.development.BackAnimationPreferenceDialog android.app.Dialog onCreateDialog(android.os.Bundle)
C d 5	5	454	com.android.settings.development.BluetoothRebootDialog
M d 1	1	42	com.android.settings.development.BluetoothRebootDialog <init>()
M d 1	1	88	com.android.settings.development.BluetoothRebootDialog void show(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.BluetoothRebootDialog int getMetricsCategory()
M d 1	1	102	com.android.settings.development.BluetoothRebootDialog void onClick(android.content.DialogInterface,int)
M d 1	1	114	com.android.settings.development.BluetoothRebootDialog android.app.Dialog onCreateDialog(android.os.Bundle)
--
M d 1	1	112	com.android.settings.development.DisableLogPersistWarningDialog android.app.Dialog onCreateDialog(android.os.Bundle)
C d 5	5	390	com.android.settings.development.EnableDevelopmentSettingWarningDialog
M d 1	1	42	com.android.settings.development.EnableDevelopmentSettingWarningDialog <init>()
M d 1	1	88	com.android.settings.development.EnableDevelopmentSettingWarningDialog void show(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.EnableDevelopmentSettingWarningDialog int getMetricsCategory()
M d 1	1	64	com.android.settings.development.EnableDevelopmentSettingWarningDialog void onClick(android.content.DialogInterface,int)
M d 1	1	112	com.android.settings.development.EnableDevelopmentSettingWarningDialog android.app.Dialog onCreateDialog(android.os.Bundle)
C d 5	5	452	com.android.settings.development.NfcRebootDialog
M d 1	1	42	com.android.settings.development.NfcRebootDialog <init>()
M d 1	1	88	com.android.settings.development.NfcRebootDialog void show(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.NfcRebootDialog int getMetricsCategory()
M d 1	1	102	com.android.settings.development.NfcRebootDialog void onClick(android.content.DialogInterface,int)
M d 1	1	112	com.android.settings.development.NfcRebootDialog android.app.Dialog onCreateDialog(android.os.Bundle)
--
M d 1	1	40	com.android.settings.development.DSUTermsOfServiceActivity <init>()
M d 1	1	58	com.android.settings.development.DSUTermsOfServiceActivity void installDSU(android.content.Intent)
M d 1	1	168	com.android.settings.development.DSUTermsOfServiceActivity void onCreate(android.os.Bundle)
C d 4	4	302	com.android.settings.development.DevelopmentSettingsDashboardFragment$4
M d 1	1	41	com.android.settings.development.DevelopmentSettingsDashboardFragment$4 void $r8$lambda$GXrRQHtYOtHmBCNDC3TSU0nQG-Y(com.android.settings.development.DevelopmentSettingsDashboardFragment$4)
M d 1	1	44	com.android.settings.development.DevelopmentSettingsDashboardFragment$4 <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	43	com.android.settings.development.DevelopmentSettingsDashboardFragment$4 void lambda$run$0()
M d 1	1	87	com.android.settings.development.DevelopmentSettingsDashboardFragment$4 void run()
F d 0	0	13	com.android.settings.development.DevelopmentSettingsDashboardFragment$4 com.android.settings.development.DevelopmentSettingsDashboardFragment this$0
C d 4	4	337	com.android.settings.development.DevelopmentSettingsDashboardFragment$5
M d 1	1	41	com.android.settings.development.DevelopmentSettingsDashboardFragment$5 void $r8$lambda$RgmWhBKALiuz1HereVf6UC_NUhI(com.android.settings.development.DevelopmentSettingsDashboardFragment$5)
M d 1	1	44	com.android.settings.development.DevelopmentSettingsDashboardFragment$5 <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment,android.os.Handler)
M d 1	1	43	com.android.settings.development.DevelopmentSettingsDashboardFragment$5 void lambda$onChange$0()
M d 1	1	128	com.android.settings.development.DevelopmentSettingsDashboardFragment$5 void onChange(boolean,android.net.Uri)
F d 0	0	13	com.android.settings.development.DevelopmentSettingsDashboardFragment$5 com.android.settings.development.DevelopmentSettingsDashboardFragment this$0
C d 4	4	378	com.android.settings.development.AdbDeviceDetailsFingerprintController
M d 1	1	50	com.android.settings.development.AdbDeviceDetailsFingerprintController <init>(android.debug.PairDevice,android.content.Context,androidx.fragment.app.Fragment)
M d 1	1	160	com.android.settings.development.AdbDeviceDetailsFingerprintController void displayPreference(androidx.preference.PreferenceScreen)
M d 1	1	36	com.android.settings.development.AdbDeviceDetailsFingerprintController java.lang.String getPreferenceKey()
M d 1	1	34	com.android.settings.development.AdbDeviceDetailsFingerprintController boolean isAvailable()
F d 0	0	15	com.android.settings.development.AdbDeviceDetailsFingerprintController java.lang.String KEY_FINGERPRINT_CATEGORY
F d 0	0	12	com.android.settings.development.AdbDeviceDetailsFingerprintController androidx.preference.PreferenceCategory mFingerprintCategory
F d 0	0	10	com.android.settings.development.AdbDeviceDetailsFingerprintController com.android.settingslib.widget.FooterPreference mFingerprintPref
F d 0	0	10	com.android.settings.development.AdbDeviceDetailsFingerprintController androidx.fragment.app.Fragment mFragment
F d 0	0	10	com.android.settings.development.AdbDeviceDetailsFingerprintController android.debug.PairDevice mPairedDevice
C d 4	4	401	com.android.settings.development.BluetoothAvrcpVersionPreferenceController
M d 1	1	94	com.android.settings.development.BluetoothAvrcpVersionPreferenceController <init>(android.content.Context)
M d 1	1	38	com.android.settings.development.BluetoothAvrcpVersionPreferenceController java.lang.String getPreferenceKey()
--
F d 0	0	12	com.android.settings.development.BluetoothMapVersionPreferenceController java.lang.String[] mListSummaries
F d 0	0	10	com.android.settings.development.BluetoothMapVersionPreferenceController java.lang.String[] mListValues
C d 4	4	220	com.android.settings.development.DevelopmentMemtagPagePreferenceController
M d 1	1	42	com.android.settings.development.DevelopmentMemtagPagePreferenceController <init>(android.content.Context,com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	38	com.android.settings.development.DevelopmentMemtagPagePreferenceController java.lang.String getPreferenceKey()
M d 1	1	48	com.android.settings.development.DevelopmentMemtagPagePreferenceController boolean isAvailable()
M d 1	1	46	com.android.settings.development.DevelopmentMemtagPagePreferenceController void onDeveloperOptionsSwitchDisabled()
--
M d 1	1	212	com.android.settings.development.DSULoader$Fetcher void run()
F d 0	0	12	com.android.settings.development.DSULoader$Fetcher java.net.URL mDsuList
F d 0	0	11	com.android.settings.development.DSULoader$Fetcher com.android.settings.development.DSULoader this$0
C d 3	3	449	com.android.settings.development.DevelopmentSettingsDashboardFragment$3
M d 1	1	46	com.android.settings.development.DevelopmentSettingsDashboardFragment$3 <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	167	com.android.settings.development.DevelopmentSettingsDashboardFragment$3 void onServiceConnected(int,android.bluetooth.BluetoothProfile)
M d 1	1	149	com.android.settings.development.DevelopmentSettingsDashboardFragment$3 void onServiceDisconnected(int)
F d 0	0	13	com.android.settings.development.DevelopmentSettingsDashboardFragment$3 com.android.settings.development.DevelopmentSettingsDashboardFragment this$0
C d 3	3	158	com.android.settings.development.RebootConfirmationDialogHost
M d 1	1	34	com.android.settings.development.RebootConfirmationDialogHost void onRebootCancelled()
M d 1	1	52	com.android.settings.development.RebootConfirmationDialogHost void onRebootConfirmed(android.content.Context)
--
M d 1	1	38	com.android.settings.development.BugReportPreferenceController java.lang.String getPreferenceKey()
M d 1	1	52	com.android.settings.development.BugReportPreferenceController boolean isAvailable()
F d 0	0	12	com.android.settings.development.BugReportPreferenceController android.os.UserManager mUserManager
C d 3	3	194	com.android.settings.development.DevelopmentSettingsDashboardFragment$6
M d 1	1	42	com.android.settings.development.DevelopmentSettingsDashboardFragment$6 <init>(int)
M d 1	1	44	com.android.settings.development.DevelopmentSettingsDashboardFragment$6 java.util.List createPreferenceControllers(android.content.Context)
M d 1	1	40	com.android.settings.development.DevelopmentSettingsDashboardFragment$6 boolean isPageSearchEnabled(android.content.Context)
C d 3	3	302	com.android.settings.development.DevelopmentSwitchBarController
M d 1	1	96	com.android.settings.development.DevelopmentSwitchBarController <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment,com.android.settings.widget.SettingsMainSwitchBar,boolean,com.android.settingslib.core.lifecycle.Lifecycle)
M d 1	1	78	com.android.settings.development.DevelopmentSwitchBarController void onStart()
M d 1	1	46	com.android.settings.development.DevelopmentSwitchBarController void onStop()
F d 0	0	12	com.android.settings.development.DevelopmentSwitchBarController boolean mIsAvailable
F d 0	0	10	com.android.settings.development.DevelopmentSwitchBarController com.android.settings.development.DevelopmentSettingsDashboardFragment mSettings
F d 0	0	10	com.android.settings.development.DevelopmentSwitchBarController com.android.settings.widget.SettingsMainSwitchBar mSwitchBar
C d 3	3	194	com.android.settings.development.EmulateDisplayCutoutPreferenceController
M d 1	1	72	com.android.settings.development.EmulateDisplayCutoutPreferenceController <init>(android.content.Context)
--
M d 1	1	42	com.android.settings.development.LogdSizePreferenceController <init>(android.content.Context)
M d 1	1	48	com.android.settings.development.LogdSizePreferenceController void onDeveloperOptionsSwitchDisabled()
M d 1	1	38	com.android.settings.development.LogdSizePreferenceController void updateState(androidx.preference.Preference)
C d 2	2	149	com.android.settings.development.AdbDeviceDetailsActionController$$ExternalSyntheticLambda0
M d 1	1	46	com.android.settings.development.AdbDeviceDetailsActionController$$ExternalSyntheticLambda0 <init>(com.android.settings.development.AdbDeviceDetailsActionController)
M d 1	1	44	com.android.settings.development.AdbDeviceDetailsActionController$$ExternalSyntheticLambda0 void onClick(android.view.View)
F d 0	0	13	com.android.settings.development.AdbDeviceDetailsActionController$$ExternalSyntheticLambda0 com.android.settings.development.AdbDeviceDetailsActionController f$0
C d 2	2	66	com.android.settings.development.AdbDialogHost
M d 1	1	14	com.android.settings.development.AdbDialogHost void onEnableAdbDialogConfirmed()
M d 1	1	12	com.android.settings.development.AdbDialogHost void onEnableAdbDialogDismissed()
--
M d 1	1	48	com.android.settings.development.DSUTermsOfServiceActivity$1 void onClick(android.view.View)
F d 0	0	13	com.android.settings.development.DSUTermsOfServiceActivity$1 com.android.settings.development.DSUTermsOfServiceActivity this$0
F d 0	0	11	com.android.settings.development.DSUTermsOfServiceActivity$1 android.content.Intent val$intent
C d 2	2	225	com.android.settings.development.DevelopmentSettingsDashboardFragment$1
M d 1	1	46	com.android.settings.development.DevelopmentSettingsDashboardFragment$1 <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	98	com.android.settings.development.DevelopmentSettingsDashboardFragment$1 void onReceive(android.content.Context,android.content.Intent)
F d 0	0	13	com.android.settings.development.DevelopmentSettingsDashboardFragment$1 com.android.settings.development.DevelopmentSettingsDashboardFragment this$0
C d 2	2	349	com.android.settings.development.DevelopmentSettingsDashboardFragment$2
M d 1	1	46	com.android.settings.development.DevelopmentSettingsDashboardFragment$2 <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment)
M d 1	1	222	com.android.settings.development.DevelopmentSettingsDashboardFragment$2 void onReceive(android.content.Context,android.content.Intent)
F d 0	0	13	com.android.settings.development.DevelopmentSettingsDashboardFragment$2 com.android.settings.development.DevelopmentSettingsDashboardFragment this$0
C d 2	2	149	com.android.settings.development.DevelopmentSettingsDashboardFragment$4$$ExternalSyntheticLambda0
M d 1	1	46	com.android.settings.development.DevelopmentSettingsDashboardFragment$4$$ExternalSyntheticLambda0 <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment$4)
M d 1	1	44	com.android.settings.development.DevelopmentSettingsDashboardFragment$4$$ExternalSyntheticLambda0 void run()
F d 0	0	13	com.android.settings.development.DevelopmentSettingsDashboardFragment$4$$ExternalSyntheticLambda0 com.android.settings.development.DevelopmentSettingsDashboardFragment$4 f$0
C d 2	2	149	com.android.settings.development.DevelopmentSettingsDashboardFragment$5$$ExternalSyntheticLambda0
M d 1	1	46	com.android.settings.development.DevelopmentSettingsDashboardFragment$5$$ExternalSyntheticLambda0 <init>(com.android.settings.development.DevelopmentSettingsDashboardFragment$5)
M d 1	1	44	com.android.settings.development.DevelopmentSettingsDashboardFragment$5$$ExternalSyntheticLambda0 void run()
F d 0	0	13	com.android.settings.development.DevelopmentSettingsDashboardFragment$5$$ExternalSyntheticLambda0 com.android.settings.development.DevelopmentSettingsDashboardFragment$5 f$0
C d 2	2	150	com.android.settings.development.DevelopmentSettingsDisabledActivity
M d 1	1	42	com.android.settings.development.DevelopmentSettingsDisabledActivity <init>()
M d 1	1	68	com.android.settings.development.DevelopmentSettingsDisabledActivity void onCreate(android.os.Bundle)
C d 2	2	66	com.android.settings.development.LogPersistDialogHost
M d 1	1	14	com.android.settings.development.LogPersistDialogHost void onDisableLogPersistDialogConfirmed()
M d 1	1	12	com.android.settings.development.LogPersistDialogHost void onDisableLogPersistDialogRejected()
--
M d 1	1	46	com.android.settings.development.VerifyAppsOverUsbPreferenceController$RestrictedLockUtilsDelegate <init>(com.android.settings.development.VerifyAppsOverUsbPreferenceController)
M d 1	1	42	com.android.settings.development.VerifyAppsOverUsbPreferenceController$RestrictedLockUtilsDelegate com.android.settingslib.RestrictedLockUtils$EnforcedAdmin checkIfRestrictionEnforced(android.content.Context,java.lang.String,int)
F d 0	0	13	com.android.settings.development.VerifyAppsOverUsbPreferenceController$RestrictedLockUtilsDelegate com.android.settings.development.VerifyAppsOverUsbPreferenceController this$0
C d 2	2	235	com.android.settings.development.WirelessDebuggingEnabler$1
M d 1	1	46	com.android.settings.development.WirelessDebuggingEnabler$1 <init>(com.android.settings.development.WirelessDebuggingEnabler,android.os.Handler)
M d 1	1	108	com.android.settings.development.WirelessDebuggingEnabler$1 void onChange(boolean,android.net.Uri)
F d 0	0	13	com.android.settings.development.WirelessDebuggingEnabler$1 com.android.settings.development.WirelessDebuggingEnabler this$0
C d 2	2	174	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda2
M d 1	1	50	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda2 <init>(com.android.settings.development.WirelessDebuggingFragment,java.util.Map)
M d 1	1	54	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda2 boolean test(java.lang.Object)
F d 0	0	13	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda2 com.android.settings.development.WirelessDebuggingFragment f$0
F d 0	0	11	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda2 java.util.Map f$1
C d 2	2	677	com.android.settings.development.WirelessDebuggingFragment$1
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$1 <init>(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	550	com.android.settings.development.WirelessDebuggingFragment$1 void onReceive(android.content.Context,android.content.Intent)
F d 0	0	13	com.android.settings.development.WirelessDebuggingFragment$1 com.android.settings.development.WirelessDebuggingFragment this$0
C d 2	2	179	com.android.settings.development.WirelessDebuggingPreferenceController$1
M d 1	1	46	com.android.settings.development.WirelessDebuggingPreferenceController$1 <init>(com.android.settings.development.WirelessDebuggingPreferenceController,android.os.Handler)
M d 1	1	52	com.android.settings.development.WirelessDebuggingPreferenceController$1 void onChange(boolean,android.net.Uri)
F d 0	0	13	com.android.settings.development.WirelessDebuggingPreferenceController$1 com.android.settings.development.WirelessDebuggingPreferenceController this$0
C d 2	2	151	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda0
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda0 <init>(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda0 boolean onPreferenceClick(androidx.preference.Preference)
F d 0	0	13	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda0 com.android.settings.development.WirelessDebuggingFragment f$0
C d 2	2	151	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda1
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda1 <init>(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda1 boolean onPreferenceClick(androidx.preference.Preference)
F d 0	0	13	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda1 com.android.settings.development.WirelessDebuggingFragment f$0
C d 2	2	151	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda3
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda3 <init>(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda3 boolean onPreferenceClick(androidx.preference.Preference)
F d 0	0	13	com.android.settings.development.WirelessDebuggingFragment$$ExternalSyntheticLambda3 com.android.settings.development.WirelessDebuggingFragment f$0
C d 2	2	238	com.android.settings.development.WirelessDebuggingFragment$PairingCodeDialogListener
M d 1	1	46	com.android.settings.development.WirelessDebuggingFragment$PairingCodeDialogListener <init>(com.android.settings.development.WirelessDebuggingFragment)
M d 1	1	105	com.android.settings.development.WirelessDebuggingFragment$PairingCodeDialogListener void onDismiss()
F d 0	0	13	com.android.settings.development.WirelessDebuggingFragment$PairingCodeDialogListener com.android.settings.development.WirelessDebuggingFragment this$0
C d 2	2	142	com.android.settings.development.DefaultLaunchPreferenceController
M d 1	1	46	com.android.settings.development.DefaultLaunchPreferenceController <init>(android.content.Context,java.lang.String)
M d 1	1	38	com.android.settings.development.DefaultLaunchPreferenceController java.lang.String getPreferenceKey()
F d 0	0	12	com.android.settings.development.DefaultLaunchPreferenceController java.lang.String mPreferenceKey
C d 2	2	152	com.android.settings.development.WirelessDebuggingFragment$2
M d 1	1	42	com.android.settings.development.WirelessDebuggingFragment$2 <init>(int)
M d 1	1	42	com.android.settings.development.WirelessDebuggingFragment$2 boolean isPageSearchEnabled(android.content.Context)
C d 1	1	54	com.android.settings.development.AdbClearKeysDialogHost
M d 1	1	14	com.android.settings.development.AdbClearKeysDialogHost void onAdbClearKeysDialogConfirmed()
C d 1	1	54	com.android.settings.development.AdbOnChangeListener
--
F d 0	0	11	com.android.settings.development.AppPicker$MyApplicationInfo com.android.settings.development.AppPicker this$0
C d 1	1	54	com.android.settings.development.OnActivityResultListener
M d 1	1	14	com.android.settings.development.OnActivityResultListener boolean onActivityResult(int,int,android.content.Intent)
C d 1	1	82	com.android.settings.development.WirelessDebuggingEnabler$OnEnabledListener
M d 1	1	14	com.android.settings.development.WirelessDebuggingEnabler$OnEnabledListener void onEnabled(boolean)
C d 0	0	36	com.android.settings.development.ColorModePreference$ColorModeDescription-IA
P d 1231	1231	105420	com.android.settings.deviceinfo
P d 252	252	23290	com.android.settings.deviceinfo.storage
--
F d 0	0	10	com.android.settings.deviceinfo.TopLevelStoragePreferenceController com.android.settingslib.deviceinfo.StorageManagerVolumeProvider mStorageManagerVolumeProvider
C d 16	16	1711	com.android.settings.deviceinfo.BuildNumberPreferenceController
M d 1	1	84	com.android.settings.deviceinfo.BuildNumberPreferenceController <init>(android.content.Context,java.lang.String)
M d 1	1	126	com.android.settings.deviceinfo.BuildNumberPreferenceController void enableDevelopmentSettings()
M d 1	1	36	com.android.settings.deviceinfo.BuildNumberPreferenceController int getAvailabilityStatus()
M d 1	1	41	com.android.settings.deviceinfo.BuildNumberPreferenceController java.lang.Class getBackgroundWorkerClass()
M d 1	1	41	com.android.settings.deviceinfo.BuildNumberPreferenceController android.content.IntentFilter getIntentFilter()
--
F d 0	0	10	com.android.settings.SettingsActivity boolean mBatteryPresent
F d 0	0	18	com.android.settings.SettingsActivity java.util.ArrayList mCategories
F d 0	0	10	com.android.settings.SettingsActivity com.android.settings.dashboard.DashboardFeatureProvider mDashboardFeatureProvider
F d 0	0	10	com.android.settings.SettingsActivity android.content.BroadcastReceiver mDevelopmentSettingsListener
F d 0	0	10	com.android.settings.SettingsActivity java.lang.String mFragmentClass
F d 0	0	10	com.android.settings.SettingsActivity java.lang.String mHighlightMenuKey
F d 0	0	10	com.android.settings.SettingsActivity java.lang.CharSequence mInitialTitle
--
M d 1	1	42	com.android.settings.Settings$DataUsageSummaryActivity <init>()
C d 1	1	110	com.android.settings.Settings$DateTimeSettingsActivity
M d 1	1	42	com.android.settings.Settings$DateTimeSettingsActivity <init>()
C d 1	1	110	com.android.settings.Settings$DevelopmentSettingsDashboardActivity
M d 1	1	42	com.android.settings.Settings$DevelopmentSettingsDashboardActivity <init>()
C d 1	1	110	com.android.settings.Settings$DeviceAdminSettingsActivity
M d 1	1	42	com.android.settings.Settings$DeviceAdminSettingsActivity <init>()
C d 1	1	110	com.android.settings.Settings$DisplaySettingsActivity
--
M d 1	1	76	com.android.settingslib.bluetooth.BluetoothEventManager void dispatchDeviceAdded(com.android.settingslib.bluetooth.CachedBluetoothDevice)
M d 1	1	76	com.android.settingslib.bluetooth.BluetoothEventManager void dispatchDeviceRemoved(com.android.settingslib.bluetooth.CachedBluetoothDevice)
M d 1	1	76	com.android.settingslib.bluetooth.BluetoothEventManager void dispatchProfileConnectionStateChanged(com.android.settingslib.bluetooth.CachedBluetoothDevice,int,int)
M d 1	1	114	com.android.settingslib.bluetooth.BluetoothEventManager boolean readPairedDevices()
M d 1	1	46	com.android.settingslib.bluetooth.BluetoothEventManager void registerAdapterIntentReceiver()
M d 1	1	46	com.android.settingslib.bluetooth.BluetoothEventManager void registerProfileIntentReceiver()
F d 0	0	11	com.android.settingslib.bluetooth.BluetoothEventManager boolean DEBUG
--
M d 1	1	45	com.android.settingslib.development.SystemPropPoker$PokerTask java.lang.Object doInBackground(java.lang.Object[])
M d 1	1	191	com.android.settingslib.development.SystemPropPoker$PokerTask java.lang.Void doInBackground(java.lang.Void[])
M d 1	1	40	com.android.settingslib.development.SystemPropPoker$PokerTask java.lang.String[] listServices()
C d 2	2	270	com.android.settingslib.development.DevelopmentSettingsEnabler
M d 1	1	144	com.android.settingslib.development.DevelopmentSettingsEnabler boolean isDevelopmentSettingsEnabled(android.content.Context)
M d 1	1	86	com.android.settingslib.development.DevelopmentSettingsEnabler void setDevelopmentSettingsEnabled(android.content.Context,boolean)
C d 2	2	182	com.android.settingslib.development.AbstractLogpersistPreferenceController$1
M d 1	1	46	com.android.settingslib.development.AbstractLogpersistPreferenceController$1 <init>(com.android.settingslib.development.AbstractLogpersistPreferenceController)
M d 1	1	56	com.android.settingslib.development.AbstractLogpersistPreferenceController$1 void onReceive(android.content.Context,android.content.Intent)

========== COMANDOS DEX DISPONIBLES ==========
Verb must be one of: list, references, packages, code, reference-tree

==============================
dex list:
Prints a list of dex files in the APK

No options specified  

==============================
dex references:
Prints number of references in dex files

Option   Description                                       
------   -----------                                       
--files  Dex file names to include. Default: all dex files.

==============================
dex packages:
Prints the class tree from DEX.
P,C,M,F: indicates packages, classes methods, fields
x,k,r,d: indicates removed, kept, referenced and defined nodes

Option                      Description                                            
------                      -----------                                            
--defined-only              Only include classes defined in the APK in the output. 
--files                     Dex file names to include. Default: all dex files.     
--proguard-folder <File>    The Proguard output folder to search for mappings.     
--proguard-mappings <File>  The Proguard mappings file.                            
--proguard-seeds <File>     The Proguard seeds file.                               
--proguard-usages <File>    The Proguard usages file.                              
--show-removed              Show classes and members that were removed by Proguard.

==============================
dex code:
Prints the bytecode of a class or method in smali format

Option (* = required)       Description                                              
---------------------       -----------                                              
* --class                   Fully qualified class name to decompile.                 
--method                    Method to decompile. Format: name(params)returnType, e.g.
                              someMethod(Ljava/lang/String;I)V                       
--proguard-folder <File>    The Proguard output folder to search for mappings.       
--proguard-mappings <File>  The Proguard mappings file.                              

==============================
dex reference-tree:
Prints a reference tree to a given or a list of classes/methods/fields.

Option                      Description                                            
------                      -----------                                            
--files                     Dex file names to include. Default: all dex files.     
--input-file <File>         The file with a class, method or field to query in each
                              line.                                                
--proguard-folder <File>    The Proguard output folder to search for mappings.     
--proguard-mappings <File>  The Proguard mappings file.                            
--proguard-seeds <File>     The Proguard seeds file.                               
--proguard-usages <File>    The Proguard usages file.                              
--references-to             Class/constructor/method/field descriptor. Format:     
                              Class: class_name.                                   
                              Constructor: class_name constructor_name             
                              Method: class_name return_type method_name           
                              Field: class_name field_type filed_name              
                            The descriptor can be copied from the output of        
                             ./apkanalyzer dex packages                            

Usage:
apkanalyzer [global options] <subject> <verb> [options] <apk> [<apk2>]

Option            Description                         
------            -----------                         
--human-readable  Print sizes in human readable format
    ~/An/Shizuku_Molules    ext-experimental +1 !26 ?16 
