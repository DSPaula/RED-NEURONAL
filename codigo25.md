========== ANDROID 14 SETTINGS NAVIGATION AUDIT ==========
APK: /tmp/settings-emulator.apk


========== MANIFEST: ACTIVITIES Y EXPORTACIÓN ==========
69-
70-    <uses-permission
71-        android:name="android.permission.MANAGE_USERS" />
72-
73-    <permission
74:        android:name="com.android.settings.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION"
75-        android:protectionLevel="0x2" />
76-
77-    <uses-permission
78:        android:name="com.android.settings.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION" />
79-
80-    <queries>
81-
82-        <intent>
83-
84-            <action
85-                android:name="com.android.setupwizard.action.PARTNER_CUSTOMIZATION" />
86-        </intent>
87-    </queries>
88-
89-    <uses-permission
90-        android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
--
476-
477-        <activity
478-            android:theme="@ref/0x1030224"
479-            android:name="com.google.android.settings.gestures.assist.bubble.AssistGestureBubbleActivity"
480-            android:enabled="true"
481:            android:exported="false"
482-            android:screenOrientation="1"
483-            android:hardwareAccelerated="true"
484-            android:resizeableActivity="false" />
485-
486-        <activity
487-            android:theme="@ref/0x7f1402cb"
488-            android:label="@ref/0x7f0402ee"
489-            android:icon="@ref/0x7f0201b2"
490-            android:name="com.google.android.settings.gestures.assist.AssistGestureTrainingIntroActivity"
491-            android:enabled="true"
492:            android:exported="true"
493-            android:screenOrientation="1">
494-
495-            <intent-filter>
496-
497-                <action
498-                    android:name="com.google.android.settings.ASSIST_GESTURE_TRAINING" />
499-
500-                <category
501-                    android:name="android.intent.category.DEFAULT" />
502-            </intent-filter>
503-
504-            <intent-filter>
--
526-        <activity-alias
527-            android:label="@ref/0x7f0402ee"
528-            android:icon="@ref/0x7f0201b0"
529-            android:name="com.google.android.settings.gestures.AssistGestureSuggestion"
530-            android:enabled="true"
531:            android:exported="true"
532-            android:targetActivity="com.google.android.settings.gestures.assist.AssistGestureTrainingIntroActivity">
533-
534-            <intent-filter
535-                android:priority="30">
536-
537-                <action
538-                    android:name="android.intent.action.MAIN" />
539-
540-                <category
541-                    android:name="com.android.settings.suggested.category.FIRST_IMPRESSION" />
542-            </intent-filter>
543-
--
557-        <activity
558-            android:theme="@ref/0x7f1402cb"
559-            android:label="@ref/0x7f0402ea"
560-            android:name="com.google.android.settings.gestures.assist.AssistGestureTrainingEnrollingActivity"
561-            android:enabled="true"
562:            android:exported="false"
563-            android:screenOrientation="1" />
564-
565-        <activity
566-            android:theme="@ref/0x7f1402cb"
567-            android:label="@ref/0x7f0402ec"
568-            android:name="com.google.android.settings.gestures.assist.AssistGestureTrainingFinishedActivity"
569-            android:enabled="true"
570:            android:exported="false"
571-            android:screenOrientation="1" />
572-
573-        <activity
574-            android:theme="@ref/0x7f1402cb"
575-            android:label="@ref/0x7f040624"
576-            android:icon="@ref/0x7f0201b2"
577-            android:name="com.google.android.settings.gestures.columbus.ColumbusGestureTrainingIntroActivity"
578-            android:enabled="true"
579:            android:exported="true"
580-            android:screenOrientation="1">
581-
582-            <intent-filter>
583-
584-                <action
585-                    android:name="com.google.android.settings.COLUMBUS_GESTURE_TRAINING" />
586-
587-                <category
588-                    android:name="android.intent.category.DEFAULT" />
589-            </intent-filter>
590-
591-            <intent-filter>
--
613-        <activity
614-            android:theme="@ref/0x7f1402cb"
615-            android:label="@ref/0x7f04061f"
616-            android:name="com.google.android.settings.gestures.columbus.ColumbusGestureTrainingEnrollingActivity"
617-            android:enabled="true"
618:            android:exported="false"
619-            android:screenOrientation="1" />
620-
621-        <activity
622-            android:theme="@ref/0x7f1402cb"
623-            android:label="@ref/0x7f040617"
624-            android:name="com.google.android.settings.gestures.columbus.ColumbusGestureTrainingActionActivity"
625-            android:enabled="true"
626:            android:exported="false"
627-            android:screenOrientation="1" />
628-
629-        <activity
630-            android:theme="@ref/0x7f1402cb"
631-            android:label="@ref/0x7f040627"
632-            android:name="com.google.android.settings.gestures.columbus.ColumbusGestureTrainingLaunchActivity"
633-            android:enabled="true"
634:            android:exported="false"
635-            android:screenOrientation="1" />
636-
637-        <activity
638-            android:theme="@ref/0x7f1402cb"
639-            android:label="@ref/0x7f040621"
640-            android:name="com.google.android.settings.gestures.columbus.ColumbusGestureTrainingFinishedActivity"
641-            android:enabled="true"
642:            android:exported="false"
643-            android:screenOrientation="1" />
644-
645-        <activity
646:            android:name="com.google.android.settings.gestures.columbus.ColumbusSettingsActivity"
647:            android:exported="true">
648-
649-            <intent-filter
650-                android:priority="1">
651-
652-                <action
653-                    android:name="com.google.android.settings.gestures.QUICK_TAP_SETTINGS" />
654-
655-                <category
656-                    android:name="android.intent.category.DEFAULT" />
657-            </intent-filter>
658-
659-            <meta-data
--
662-        </activity>
663-
664-        <activity
665-            android:theme="@ref/0x7f1402cb"
666-            android:name="com.google.android.settings.biometrics.face.FaceEnrollTrampoline"
667:            android:exported="true"
668-            android:screenOrientation="1" />
669-
670-        <activity
671-            android:theme="@ref/0x7f1402cb"
672-            android:name="com.google.android.settings.biometrics.face.FaceEnrollFoldPage"
673:            android:exported="true"
674-            android:excludeFromRecents="true"
675-            android:configChanges="0x1db0" />
676-
677-        <activity
678-            android:theme="@ref/0x7f1402cb"
679-            android:name="com.google.android.settings.biometrics.face.FaceEnrollEnrolling"
680:            android:exported="false"
681-            android:screenOrientation="1" />
682-
683-        <activity
684-            android:theme="@ref/0x7f1402cb"
685-            android:name="com.google.android.settings.biometrics.face.FaceEnrollParticipation"
686:            android:exported="false"
687-            android:screenOrientation="1" />
688-
689-        <activity
690-            android:theme="@ref/0x7f1402cb"
691-            android:name="com.google.android.settings.biometrics.face.FaceEnrollConfirmation"
692:            android:exported="true"
693-            android:screenOrientation="1">
694-
695-            <intent-filter>
696-
697-                <action
698-                    android:name="com.google.android.settings.action.CONFIRM_FACE_ENROLLMENT" />
699-
700-                <category
701-                    android:name="android.intent.category.DEFAULT" />
702-            </intent-filter>
703-        </activity>
704-
705-        <activity
706-            android:theme="@ref/0x1030055"
707-            android:label="@ref/0x7f040012"
708-            android:icon="@ref/0x7f02030d"
709:            android:name="com.google.android.settings.aware.AwareSettingsActivity"
710:            android:exported="true">
711-
712-            <intent-filter>
713-
714-                <action
715-                    android:name="com.android.settings.action.AWARE_SETTING" />
716-
717-                <category
718-                    android:name="android.intent.category.DEFAULT" />
719-            </intent-filter>
720-
721-            <intent-filter>
722-
--
742-
743-        <activity
744-            android:label="@ref/0x7f040012"
745-            android:icon="@ref/0x7f020313"
746-            android:name="com.google.android.settings.aware.WakeScreenSuggestionActivity"
747:            android:exported="true">
748-
749-            <intent-filter>
750-
751-                <action
752-                    android:name="android.intent.action.MAIN" />
753-
754-                <category
755-                    android:name="com.android.settings.suggested.category.FIRST_IMPRESSION" />
756-            </intent-filter>
757-
758-            <meta-data
759-                android:name="com.android.settings.dismiss"
--
770-
771-        <activity
772-            android:theme="@ref/0x1030055"
773-            android:name="com.google.android.settings.fuelgauge.reversecharging.ReverseChargingTrampoline"
774-            android:permission="android.permission.BATTERY_STATS"
775:            android:exported="true">
776-
777-            <intent-filter
778-                android:priority="1">
779-
780-                <action
781-                    android:name="android.settings.REVERSE_CHARGING_SETTINGS" />
782-
783-                <category
784-                    android:name="android.intent.category.DEFAULT" />
785-            </intent-filter>
786-        </activity>
787-
788-        <activity
789-            android:theme="@ref/0x7f14013c"
790-            android:name="com.google.android.settings.fuelgauge.reversecharging.BottomSheetActivity"
791-            android:permission="android.permission.BATTERY_STATS"
792:            android:exported="true"
793-            android:finishOnTaskLaunch="true"
794-            android:clearTaskOnLaunch="true"
795-            android:excludeFromRecents="true"
796-            android:launchMode="3"
797-            android:screenOrientation="1"
798-            android:configChanges="0x80"
799-            android:documentLaunchMode="3"
800-            android:relinquishTaskIdentity="true"
801-            android:resizeableActivity="false"
802-            android:supportsPictureInPicture="false">
803-
804-            <intent-filter
--
813-        </activity>
814-
815-        <activity
816-            android:theme="@ref/0x1030055"
817-            android:name="com.google.android.settings.fuelgauge.reversecharging.ReverseChargingToolTrampoline"
818:            android:exported="true">
819-
820-            <intent-filter
821-                android:priority="1">
822-
823-                <action
824-                    android:name="com.google.android.settings.fuelgauge.REVERSE_CHARGING_TOOL_SETTINGS" />
825-
826-                <category
827-                    android:name="android.intent.category.DEFAULT" />
828-            </intent-filter>
829-        </activity>
830-
831-        <activity
832-            android:label="@ref/0x7f04111f"
833:            android:name="com.google.android.settings.security.SecurityAdvancedSettingsActivity"
834:            android:exported="true"
835-            android:taskAffinity="com.android.settings.root">
836-
837-            <intent-filter
838-                android:priority="1">
839-
840-                <action
841-                    android:name="com.google.android.settings.security.SECURITY_ADVANCED_SETTINGS" />
842-
843-                <category
844-                    android:name="android.intent.category.DEFAULT" />
845-            </intent-filter>
846-
--
854-            android:label="@ref/0x7f04085d"
855-            android:icon="@ref/0x7f0202af"
856-            android:name="com.google.android.settings.dream.DreamSetupActivity"
857-            android:permission="com.google.android.settings.setup.dock.RUN_DOCK_SETUP"
858-            android:enabled="false"
859:            android:exported="true"
860-            android:immersive="true">
861-
862-            <intent-filter>
863-
864-                <action
865-                    android:name="com.android.settings.action.SCREEN_SAVER" />
866-
867-                <category
868-                    android:name="android.intent.category.DEFAULT" />
869-            </intent-filter>
870-
871-            <meta-data
--
886-        </activity>
887-
888-        <activity
889-            android:label="@ref/0x7f040b89"
890-            android:name="com.google.android.settings.warranty.WarrantyActivity"
891:            android:exported="false">
892-
893-            <intent-filter>
894-
895-                <action
896-                    android:name="android.settings.WARRANTY" />
897-
898-                <category
899-                    android:name="android.intent.category.DEFAULT" />
900-            </intent-filter>
901-
902-            <meta-data
903-                android:name="com.android.settings.FRAGMENT_CLASS"
--
905-        </activity>
906-
907-        <activity
908-            android:label="@ref/0x7f040b89"
909-            android:name="com.google.android.settings.warranty.WarrantyDetailsActivity"
910:            android:exported="false">
911-
912-            <intent-filter>
913-
914-                <action
915-                    android:name="android.settings.WARRANTY_DETAILS" />
916-
917-                <category
918-                    android:name="android.intent.category.DEFAULT" />
919-            </intent-filter>
920-
921-            <meta-data
922-                android:name="com.android.settings.FRAGMENT_CLASS"
--
924-        </activity>
925-
926-        <activity
927-            android:theme="@ref/0x7f1402ca"
928-            android:name="com.google.android.settings.warranty.SuwWarrantyActivity"
929:            android:exported="true">
930-
931-            <intent-filter>
932-
933-                <action
934-                    android:name="com.google.android.settings.warranty.SUW_DIGITAL_WARRANTY" />
935-
936-                <category
937-                    android:name="android.intent.category.DEFAULT" />
938-            </intent-filter>
939-        </activity>
940-
941-        <activity
942-            android:theme="@ref/0x7f140483"
943-            android:label="@ref/0x7f04158a"
944-            android:name="com.google.android.settings.vpn2.AppBypassActivity"
945-            android:permission="com.google.android.wildlife.permission.VPN_APP_EXCLUSION_LAUNCH"
946:            android:exported="true"
947-            android:launchMode="2"
948-            android:screenOrientation="3">
949-
950-            <intent-filter>
951-
952-                <action
953-                    android:name="com.google.android.settings.action.LAUNCH_VPN_APP_EXCLUSION" />
954-
955-                <category
956-                    android:name="android.intent.category.DEFAULT" />
957-            </intent-filter>
958-        </activity>
959-
960-        <activity
961:            android:name="com.google.android.settings.notification.ClearCallingSettingsActivity"
962:            android:exported="true">
963-
964-            <intent-filter>
965-
966-                <action
967-                    android:name="com.google.android.settings.notification.CLEAR_CALLING" />
968-
969-                <category
970-                    android:name="android.intent.category.DEFAULT" />
971-            </intent-filter>
972-
973-            <meta-data
974-                android:name="com.android.settings.FRAGMENT_CLASS"
--
976-        </activity>
977-
978-        <activity
979-            android:theme="@ref/0x7f140482"
980-            android:name="com.google.android.settings.vpn2.CarrierAppsBottomSheetActivity"
981:            android:exported="false"
982-            android:excludeFromRecents="true"
983-            android:launchMode="2"
984-            android:screenOrientation="1" />
985-
986-        <activity
987-            android:label="@ref/0x7f040226"
988-            android:name="com.google.android.settings.fuelgauge.PowerUsageAdvancedActivity"
989-            android:permission="com.google.android.settings.intelligence.BATTERY_DATA"
990:            android:exported="true"
991-            android:excludeFromRecents="true"
992-            android:launchMode="2">
993-
994-            <intent-filter>
995-
996-                <action
997-                    android:name="com.google.android.settings.action.LAUNCH_POWER_USAGE_ADVANCED" />
998-
999-                <category
1000-                    android:name="android.intent.category.DEFAULT" />
1001-            </intent-filter>
1002-
--
1006-        </activity>
1007-
1008-        <activity
1009-            android:theme="@ref/0x1030055"
1010-            android:name="com.google.android.settings.retaildemo.RetailDemoLocaleUpdateActivity"
1011:            android:exported="true"
1012-            android:excludeFromRecents="true">
1013-
1014-            <intent-filter>
1015-
1016-                <action
1017-                    android:name="com.google.android.settings.action.RETAIL_DEMO_LOCALE_SETUP" />
1018-
1019-                <category
1020-                    android:name="android.intent.category.DEFAULT" />
1021-            </intent-filter>
1022-        </activity>
1023-
1024-        <provider
1025-            android:name="com.google.android.settings.external.ExternalSettingsProvider"
1026:            android:exported="true"
1027-            android:multiprocess="false"
1028-            android:authorities="com.google.android.settings.external"
1029-            android:grantUriPermissions="true" />
1030-
1031-        <receiver
1032-            android:name="com.google.android.settings.routines.RoutinesActionBroadcastReceiver"
1033-            android:permission="com.google.android.settings.routines.ROUTINES_ACTIONS"
1034:            android:exported="true">
1035-
1036-            <intent-filter>
1037-
1038-                <action
1039-                    android:name="com.google.android.settings.routines.RoutinesActionBroadcastReceiver.RINGER_MODE_SILENCE_ACTION" />
1040-            </intent-filter>
1041-        </receiver>
1042-
1043-        <provider
1044-            android:name="com.google.android.settings.fuelgauge.BatteryUsageContentProvider"
1045-            android:permission="com.google.android.settings.intelligence.BATTERY_DATA"
1046:            android:exported="true"
1047-            android:multiprocess="false"
1048-            android:authorities="com.google.android.settings.fuelgauge.provider" />
1049-
1050-        <receiver
1051-            android:name="com.google.android.settings.fuelgauge.BatteryBroadcastReceiver"
1052-            android:permission="android.permission.BLUETOOTH_CONNECT"
1053:            android:exported="true">
1054-
1055-            <intent-filter>
1056-
1057-                <action
1058-                    android:name="settings.intelligence.battery.action.FETCH_BLUETOOTH_BATTERY_DATA" />
1059-            </intent-filter>
1060-        </receiver>
1061-
1062-        <receiver
1063-            android:name="com.google.android.settings.vpn2.AppBypassBroadcastReceiver"
1064-            android:permission="com.google.android.wildlife.permission.VPN_APP_EXCLUSION_LAUNCH"
1065:            android:exported="true">
1066-
1067-            <intent-filter>
1068-
1069-                <action
1070-                    android:name="com.google.android.settings.action.REMOVE_UNINSTALLED_APP" />
1071-
1072-                <action
1073-                    android:name="com.google.android.settings.action.UPDATE_PREDEFINED_APP_EXCLUSION_LIST" />
1074-
1075-                <action
1076-                    android:name="com.google.android.settings.action.UPDATE_CARRIER_APP_LIST" />
1077-
--
1080-            </intent-filter>
1081-        </receiver>
1082-
1083-        <receiver
1084-            android:name="com.google.android.settings.vpn2.AppBypassNotificationBroadcastReceiver"
1085:            android:exported="false" />
1086-
1087-        <receiver
1088-            android:name="com.android.settings.sim.receivers.SuwFinishReceiver"
1089:            android:exported="true">
1090-
1091-            <intent-filter>
1092-
1093-                <action
1094-                    android:name="com.google.android.setupwizard.SETUP_WIZARD_FINISHED" />
1095-            </intent-filter>
1096-        </receiver>
1097-
1098-        <provider
1099-            android:name="com.google.android.settings.vpn2.AdvancedVpnContentProvider"
1100-            android:permission="com.google.android.wildlife.permission.ADVANCED_VPN_CONFIG"
1101:            android:exported="true"
1102-            android:multiprocess="false"
1103-            android:authorities="com.google.android.settings.AdvancedVpnContentProvider" />
1104-
1105-        <provider
1106-            android:name="com.android.settingslib.spa.search.SpaSearchProvider"
1107-            android:enabled="true"
1108:            android:exported="false"
1109-            android:authorities="com.android.settings.spa.search.provider" />
1110-
1111-        <provider
1112-            android:name="com.google.android.settings.bugreport.DumpDataContentProvider"
1113:            android:exported="false"
1114-            android:authorities="com.google.android.settings.bugreport.DumpDataContentProvider" />
1115-
1116-        <uses-library
1117-            android:name="androidx.window.extensions"
1118-            android:required="false" />
1119-
1120-        <uses-library
1121-            android:name="androidx.window.sidecar"
1122-            android:required="false" />
1123-
1124-        <receiver
1125-            android:name="androidx.remotecallback.ProviderRelayReceiver" />
--
1130-
1131-        <receiver
1132-            android:name="androidx.profileinstaller.ProfileInstallReceiver"
1133-            android:permission="android.permission.DUMP"
1134-            android:enabled="true"
1135:            android:exported="true"
1136-            android:directBootAware="false">
1137-
1138-            <intent-filter>
1139-
1140-                <action
1141-                    android:name="androidx.profileinstaller.action.INSTALL_PROFILE" />
1142-            </intent-filter>
1143-
1144-            <intent-filter>
1145-
1146-                <action
1147-                    android:name="androidx.profileinstaller.action.SKIP_FILE" />
--
1164-            android:theme="@ref/0x7f1402cd"
1165-            android:name="com.android.settingslib.users.AvatarPickerActivity" />
1166-
1167-        <service
1168-            android:name="androidx.room.MultiInstanceInvalidationService"
1169:            android:exported="false"
1170-            android:directBootAware="true" />
1171-
1172-        <activity
1173-            android:theme="@ref/0x7f140183"
1174-            android:name="com.google.android.libraries.hats20.SurveyPromptActivity"
1175:            android:exported="false"
1176-            android:excludeFromRecents="true"
1177-            android:windowSoftInputMode="0x20" />
1178-
1179-        <property
1180-            android:name="android.window.PROPERTY_ACTIVITY_EMBEDDING_SPLITS_ENABLED"
1181-            android:value="true" />
1182-
1183-        <activity
1184-            android:theme="@ref/0x7f140406"
1185-            android:label="@ref/0x7f041226"
1186-            android:name="com.android.settings.homepage.SettingsHomepageActivity"
1187:            android:exported="true"
1188-            android:taskAffinity="com.android.settings.root"
1189-            android:configChanges="0xdb0">
1190-
1191-            <intent-filter
1192-                android:priority="1">
1193-
1194-                <action
1195-                    android:name="android.settings.SETTINGS" />
1196-
1197-                <category
1198-                    android:name="android.intent.category.BROWSABLE" />
1199-
--
1207-        </activity>
1208-
1209-        <activity-alias
1210-            android:label="@ref/0x7f041226"
1211-            android:name="com.android.settings.Settings"
1212:            android:exported="true"
1213-            android:taskAffinity="com.android.settings.root"
1214-            android:targetActivity="com.android.settings.homepage.SettingsHomepageActivity">
1215-
1216-            <intent-filter>
1217-
1218-                <action
1219-                    android:name="android.intent.action.MAIN" />
1220-
1221-                <category
1222-                    android:name="android.intent.category.DEFAULT" />
1223-
1224-                <category
--
1234-            android:theme="@ref/0x7f140406"
1235-            android:label="@ref/0x7f041226"
1236-            android:name="com.android.settings.homepage.DeepLinkHomepageActivity"
1237-            android:permission="android.permission.LAUNCH_MULTI_PANE_SETTINGS_DEEP_LINK"
1238-            android:enabled="false"
1239:            android:exported="true"
1240-            android:launchMode="2"
1241-            android:configChanges="0xdb0"
1242-            android:knownActivityEmbeddingCerts="@ref/0x7f010066">
1243-
1244-            <intent-filter>
1245-
1246-                <action
1247-                    android:name="android.settings.SETTINGS_EMBED_DEEP_LINK_ACTIVITY" />
1248-
1249-                <category
1250-                    android:name="android.intent.category.DEFAULT" />
1251-            </intent-filter>
--
1257-
1258-        <activity
1259-            android:theme="@ref/0x7f140407"
1260-            android:label="@ref/0x7f041226"
1261-            android:name="com.android.settings.homepage.DeepLinkHomepageActivityInternal"
1262:            android:exported="false"
1263-            android:taskAffinity=""
1264-            android:excludeFromRecents="true"
1265-            android:launchMode="2"
1266-            android:configChanges="0xdb0">
1267-
1268-            <meta-data
1269-                android:name="com.android.settings.PRIMARY_PROFILE_CONTROLLED"
1270-                android:value="true" />
1271-        </activity>
1272-
1273-        <receiver
1274-            android:name="com.android.settings.SettingsInitialize"
1275:            android:exported="true">
1276-
1277-            <intent-filter>
1278-
1279-                <action
1280-                    android:name="android.intent.action.USER_INITIALIZE" />
1281-
1282-                <action
1283-                    android:name="android.intent.action.PRE_BOOT_COMPLETED" />
1284-            </intent-filter>
1285-        </receiver>
1286-
1287-        <activity
1288-            android:theme="@ref/0x7f14040d"
1289:            android:name="com.android.settings.SubSettings"
1290:            android:exported="false"
1291-            android:taskAffinity="com.android.settings.root"
1292-            android:knownActivityEmbeddingCerts="@ref/0x7f010066" />
1293-
1294-        <activity
1295-            android:label="@ref/0x7f04122f"
1296-            android:name="com.android.settings.Settings$CreateShortcutActivity"
1297:            android:exported="true">
1298-
1299-            <intent-filter>
1300-
1301-                <action
1302-                    android:name="android.intent.action.CREATE_SHORTCUT" />
1303-
1304-                <category
1305-                    android:name="android.intent.category.DEFAULT" />
1306-            </intent-filter>
1307-
1308-            <meta-data
1309-                android:name="com.android.settings.FRAGMENT_CLASS"
--
1312-
1313-        <activity
1314-            android:label="@ref/0x7f040de6"
1315-            android:icon="@ref/0x7f02022f"
1316-            android:name="com.android.settings.Settings$NetworkDashboardActivity"
1317:            android:exported="true">
1318-
1319-            <intent-filter
1320-                android:priority="1">
1321-
1322-                <action
1323-                    android:name="android.settings.WIRELESS_SETTINGS" />
1324-
1325-                <action
1326-                    android:name="android.settings.AIRPLANE_MODE_SETTINGS" />
1327-
1328-                <action
1329-                    android:name="com.android.settings.sim.SIM_SUB_INFO_SETTINGS" />
--
1361-        </activity>
1362-
1363-        <activity
1364-            android:label="@ref/0x7f040df2"
1365-            android:name="com.android.settings.Settings$MobileNetworkActivity"
1366:            android:exported="true"
1367-            android:launchMode="1"
1368-            android:configChanges="0x4a0">
1369-
1370-            <meta-data
1371-                android:name="com.android.settings.FRAGMENT_CLASS"
1372-                android:value="com.android.settings.network.telephony.MobileNetworkSettings" />
1373-
1374-            <intent-filter
1375-                android:priority="1">
1376-
1377-                <action
1378-                    android:name="android.intent.action.MAIN" />
--
1398-        </activity>
1399-
1400-        <activity
1401-            android:label="@ref/0x7f040df2"
1402-            android:name="com.android.settings.Settings$MobileNetworkListActivity"
1403:            android:exported="true">
1404-
1405-            <intent-filter
1406-                android:priority="1">
1407-
1408-                <action
1409-                    android:name="android.settings.MOBILE_NETWORK_LIST" />
1410-
1411-                <action
1412-                    android:name="android.settings.MANAGE_ALL_SIM_PROFILES_SETTINGS" />
1413-
1414-                <category
1415-                    android:name="android.intent.category.DEFAULT" />
--
1430-
1431-        <activity
1432-            android:label="@ref/0x7f0406ab"
1433-            android:icon="@ref/0x7f02022b"
1434-            android:name="com.android.settings.Settings$ConnectedDeviceDashboardActivity"
1435:            android:exported="true">
1436-
1437-            <intent-filter
1438-                android:priority="1">
1439-
1440-                <action
1441-                    android:name="android.settings.BLUETOOTH_SETTINGS" />
1442-
1443-                <category
1444-                    android:name="android.intent.category.BROWSABLE" />
1445-
1446-                <category
1447-                    android:name="android.intent.category.DEFAULT" />
--
1460-                android:value="true" />
1461-        </activity>
1462-
1463-        <activity-alias
1464-            android:label="@ref/0x7f040800"
1465:            android:name="com.android.settings.Settings$BluetoothSettingsActivity"
1466:            android:exported="true"
1467-            android:targetActivity="com.android.settings.Settings$ConnectedDeviceDashboardActivity">
1468-
1469-            <intent-filter
1470-                android:priority="10">
1471-
1472-                <action
1473-                    android:name="android.intent.action.MAIN" />
1474-
1475-                <category
1476-                    android:name="com.android.settings.SHORTCUT" />
1477-            </intent-filter>
1478-
--
1487-
1488-        <activity
1489-            android:theme="@ref/0x10303ea"
1490-            android:label="@ref/0x7f0417ad"
1491-            android:name="com.android.settings.AirplaneModeVoiceActivity"
1492:            android:exported="true">
1493-
1494-            <intent-filter>
1495-
1496-                <action
1497-                    android:name="android.settings.VOICE_CONTROL_AIRPLANE_MODE" />
1498-
1499-                <category
1500-                    android:name="android.intent.category.DEFAULT" />
1501-
1502-                <category
1503-                    android:name="android.intent.category.VOICE" />
1504-            </intent-filter>
1505-        </activity>
1506-
1507-        <activity
1508-            android:theme="@ref/0x1030055"
1509-            android:name="com.android.settings.search.SearchResultTrampoline"
1510:            android:exported="true"
1511-            android:excludeFromRecents="true"
1512-            android:knownActivityEmbeddingCerts="@ref/0x7f010066">
1513-
1514-            <intent-filter>
1515-
1516-                <action
1517-                    android:name="com.android.settings.SEARCH_RESULT_TRAMPOLINE" />
1518-
1519-                <category
1520-                    android:name="android.intent.category.DEFAULT" />
1521-            </intent-filter>
1522-        </activity>
1523-
1524-        <receiver
1525-            android:name="com.android.settings.search.SearchStateReceiver"
1526-            android:permission="android.permission.READ_SEARCH_INDEXABLES"
1527-            android:enabled="false"
1528:            android:exported="true">
1529-
1530-            <intent-filter>
1531-
1532-                <action
1533-                    android:name="com.android.settings.SEARCH_START" />
1534-
1535-                <action
1536-                    android:name="com.android.settings.SEARCH_EXIT" />
1537-            </intent-filter>
1538-        </receiver>
1539-
1540-        <activity
1541-            android:label="@ref/0x7f040d2c"
1542-            android:icon="@ref/0x7f020233"
1543-            android:name="com.android.settings.Settings$MemtagPageActivity"
1544:            android:exported="true"
1545-            android:configChanges="0x4a0">
1546-
1547-            <intent-filter
1548-                android:priority="1">
1549-
1550-                <action
1551-                    android:name="android.settings.ADVANCED_MEMORY_PROTECTION_SETTINGS" />
1552-
1553-                <category
1554-                    android:name="android.intent.category.BROWSABLE" />
1555-
1556-                <category
--
1571-        </activity>
1572-
1573-        <activity
1574-            android:label="@ref/0x7f041721"
1575-            android:icon="@ref/0x7f02022f"
1576:            android:name="com.android.settings.Settings$WifiSettingsActivity"
1577:            android:exported="true"
1578-            android:configChanges="0x4a0">
1579-
1580-            <intent-filter
1581-                android:priority="1">
1582-
1583-                <action
1584-                    android:name="android.settings.WIFI_SETTINGS" />
1585-
1586-                <category
1587-                    android:name="android.intent.category.BROWSABLE" />
1588-
1589-                <category
--
1605-
1606-        <activity-alias
1607-            android:label="@ref/0x7f041721"
1608-            android:icon="@ref/0x7f02022f"
1609-            android:name="com.android.settings.Settings$WifiSettings2Activity"
1610:            android:exported="true"
1611:            android:targetActivity="com.android.settings.Settings$WifiSettingsActivity">
1612-
1613-            <meta-data
1614-                android:name="com.android.settings.FRAGMENT_CLASS"
1615-                android:value="com.android.settings.network.NetworkProviderSettings" />
1616-
1617-            <meta-data
1618-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
1619-                android:value="@ref/0x7f040d3f" />
1620-
1621-            <meta-data
1622-                android:name="com.android.settings.PRIMARY_PROFILE_CONTROLLED"
1623-                android:value="true" />
1624-        </activity-alias>
1625-
1626-        <activity
1627-            android:label="@ref/0x7f040fff"
1628-            android:icon="@ref/0x7f02022f"
1629:            android:name="com.android.settings.Settings$NetworkProviderSettingsActivity"
1630:            android:exported="true"
1631-            android:configChanges="0x4a0">
1632-
1633-            <intent-filter
1634-                android:priority="1">
1635-
1636-                <action
1637-                    android:name="android.settings.NETWORK_PROVIDER_SETTINGS" />
1638-
1639-                <category
1640-                    android:name="android.intent.category.DEFAULT" />
1641-            </intent-filter>
1642-
--
1678-        </activity>
1679-
1680-        <activity
1681-            android:label="@ref/0x7f041642"
1682-            android:icon="@ref/0x7f02022f"
1683:            android:name="com.android.settings.Settings$WifiDetailsSettingsActivity"
1684-            android:permission="android.permission.CHANGE_WIFI_STATE"
1685:            android:exported="true"
1686-            android:configChanges="0x4a0">
1687-
1688-            <intent-filter
1689-                android:priority="1">
1690-
1691-                <action
1692-                    android:name="android.settings.WIFI_DETAILS_SETTINGS" />
1693-
1694-                <category
1695-                    android:name="android.intent.category.DEFAULT" />
1696-            </intent-filter>
1697-
--
1709-        </activity>
1710-
1711-        <activity
1712-            android:name="com.android.settings.wifi.WifiPickerActivity"
1713-            android:permission="android.permission.CHANGE_WIFI_STATE"
1714:            android:exported="true">
1715-
1716-            <intent-filter
1717-                android:priority="1">
1718-
1719-                <action
1720-                    android:name="android.net.wifi.PICK_WIFI_NETWORK" />
1721-
1722-                <category
1723-                    android:name="android.intent.category.DEFAULT" />
1724-            </intent-filter>
1725-
1726-            <meta-data
--
1729-        </activity>
1730-
1731-        <activity
1732-            android:label="@ref/0x7f04000c"
1733-            android:name="com.android.settings.Settings$AdaptiveBrightnessActivity"
1734:            android:exported="true">
1735-
1736-            <intent-filter>
1737-
1738-                <action
1739-                    android:name="android.settings.ADAPTIVE_BRIGHTNESS_SETTINGS" />
1740-
1741-                <category
1742-                    android:name="android.intent.category.DEFAULT" />
1743-            </intent-filter>
1744-
1745-            <meta-data
1746-                android:name="com.android.settings.FRAGMENT_CLASS"
--
1752-        </activity>
1753-
1754-        <activity
1755-            android:label="@ref/0x7f041636"
1756-            android:icon="@ref/0x7f0202f0"
1757:            android:name="com.android.settings.Settings$ConfigureWifiSettingsActivity"
1758:            android:exported="true"
1759-            android:configChanges="0x4a0">
1760-
1761-            <intent-filter
1762-                android:priority="1">
1763-
1764-                <action
1765-                    android:name="android.settings.WIFI_IP_SETTINGS" />
1766-
1767-                <category
1768-                    android:name="android.intent.category.BROWSABLE" />
1769-
1770-                <category
--
1797-        </activity>
1798-
1799-        <activity
1800-            android:label="@ref/0x7f0416f2"
1801-            android:icon="@ref/0x7f0202f0"
1802:            android:name="com.android.settings.Settings$SavedAccessPointsSettingsActivity"
1803:            android:exported="true"
1804-            android:configChanges="0x4a0">
1805-
1806-            <intent-filter
1807-                android:priority="1">
1808-
1809-                <action
1810-                    android:name="android.settings.WIFI_SAVED_NETWORK_SETTINGS" />
1811-
1812-                <category
1813-                    android:name="android.intent.category.DEFAULT" />
1814-            </intent-filter>
1815-
--
1826-                android:value="true" />
1827-        </activity>
1828-
1829-        <activity
1830-            android:name="com.android.settings.Settings$WifiInfoActivity"
1831:            android:exported="true">
1832-
1833-            <intent-filter>
1834-
1835-                <action
1836-                    android:name="android.intent.action.MAIN" />
1837-
1838-                <category
1839-                    android:name="android.intent.category.DEVELOPMENT_PREFERENCE" />
1840-
1841-                <category
1842-                    android:name="android.intent.category.DEFAULT" />
1843-            </intent-filter>
--
1851-                android:value="@ref/0x7f040d3f" />
1852-        </activity>
1853-
1854-        <activity
1855-            android:name="com.android.settings.wifi.WifiConfigInfo"
1856:            android:exported="true">
1857-
1858-            <intent-filter>
1859-
1860-                <action
1861-                    android:name="android.intent.action.MAIN" />
1862-
1863-                <category
1864-                    android:name="android.intent.category.DEVELOPMENT_PREFERENCE" />
1865-
1866-                <category
1867-                    android:name="android.intent.category.DEFAULT" />
1868-            </intent-filter>
1869-        </activity>
1870-
1871-        <activity
1872-            android:name="com.android.settings.Settings$WifiAPITestActivity"
1873:            android:exported="true">
1874-
1875-            <intent-filter>
1876-
1877-                <action
1878-                    android:name="android.intent.action.MAIN" />
1879-
1880-                <category
1881-                    android:name="android.intent.category.DEVELOPMENT_PREFERENCE" />
1882-
1883-                <category
1884-                    android:name="android.intent.category.DEFAULT" />
1885-            </intent-filter>
--
1893-                android:value="@ref/0x7f040d3f" />
1894-        </activity>
1895-
1896-        <activity
1897-            android:name="com.android.settings.wifi.WifiStatusTest"
1898:            android:exported="true">
1899-
1900-            <intent-filter>
1901-
1902-                <action
1903-                    android:name="android.intent.action.MAIN" />
1904-
1905-                <category
1906-                    android:name="android.intent.category.DEVELOPMENT_PREFERENCE" />
1907-
1908-                <category
1909-                    android:name="android.intent.category.DEFAULT" />
1910-            </intent-filter>
--
1912-
1913-        <activity
1914-            android:theme="@ref/0x10303dd"
1915-            android:name="com.android.settings.wifi.WifiNoInternetDialog"
1916-            android:permission="android.permission.NETWORK_STACK"
1917:            android:exported="true"
1918-            android:clearTaskOnLaunch="true"
1919-            android:excludeFromRecents="true">
1920-
1921-            <intent-filter>
1922-
1923-                <action
1924-                    android:name="android.net.action.PROMPT_UNVALIDATED" />
1925-
1926-                <category
1927-                    android:name="android.intent.category.DEFAULT" />
1928-            </intent-filter>
1929-
--
1941-                android:value="true" />
1942-        </activity>
1943-
1944-        <activity
1945-            android:label="@ref/0x7f040272"
1946:            android:name="com.android.settings.Settings$ApnSettingsActivity"
1947:            android:exported="true"
1948-            android:configChanges="0x4a0">
1949-
1950-            <intent-filter
1951-                android:priority="1">
1952-
1953-                <action
1954-                    android:name="android.settings.APN_SETTINGS" />
1955-
1956-                <category
1957-                    android:name="android.intent.category.DEFAULT" />
1958-            </intent-filter>
1959-
--
1983-        </activity>
1984-
1985-        <activity-alias
1986-            android:label="@ref/0x7f040800"
1987-            android:name="com.android.settings.bluetooth.BluetoothSettings"
1988:            android:exported="true"
1989-            android:clearTaskOnLaunch="true"
1990:            android:targetActivity="com.android.settings.Settings$BluetoothSettingsActivity">
1991-
1992-            <meta-data
1993-                android:name="com.android.settings.FRAGMENT_CLASS"
1994-                android:value="com.android.settings.connecteddevice.ConnectedDeviceDashboardFragment" />
1995-
1996-            <meta-data
1997-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
1998-                android:value="@ref/0x7f040d3b" />
1999-        </activity-alias>
2000-
2001-        <activity
2002-            android:label="@ref/0x7f04000b"
2003-            android:icon="@ref/0x7f020004"
2004:            android:name="com.android.settings.Settings$AssistGestureSettingsActivity"
2005:            android:exported="true">
2006-
2007-            <intent-filter>
2008-
2009-                <action
2010-                    android:name="android.settings.ASSIST_GESTURE_SETTINGS" />
2011-
2012-                <category
2013-                    android:name="android.intent.category.DEFAULT" />
2014-            </intent-filter>
2015-
2016-            <meta-data
2017-                android:name="com.android.settings.FRAGMENT_CLASS"
--
2023-        </activity>
2024-
2025-        <activity
2026-            android:label="@ref/0x7f041181"
2027-            android:icon="@ref/0x7f020209"
2028:            android:name="com.android.settings.Settings$FaceSettingsActivity"
2029:            android:exported="true"
2030-            android:configChanges="0x480">
2031-
2032-            <intent-filter>
2033-
2034-                <action
2035-                    android:name="android.settings.FACE_SETTINGS" />
2036-
2037-                <category
2038-                    android:name="android.intent.category.DEFAULT" />
2039-            </intent-filter>
2040-
2041-            <meta-data
--
2049-
2050-        <activity
2051-            android:label="@ref/0x7f041181"
2052-            android:icon="@ref/0x7f020209"
2053-            android:name="com.android.settings.Settings$FaceSettingsInternalActivity"
2054:            android:exported="false"
2055-            android:taskAffinity="com.android.settings.root"
2056-            android:configChanges="0x480">
2057-
2058-            <meta-data
2059-                android:name="com.android.settings.FRAGMENT_CLASS"
2060-                android:value="com.android.settings.biometrics.face.FaceSettings" />
2061-
2062-            <meta-data
2063-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
2064-                android:value="@ref/0x7f040d43" />
2065-        </activity>
2066-
2067-        <activity
2068-            android:label="@ref/0x7f0411c4"
2069-            android:icon="@ref/0x7f02020f"
2070:            android:name="com.android.settings.Settings$FingerprintSettingsActivity"
2071:            android:exported="true">
2072-
2073-            <intent-filter>
2074-
2075-                <action
2076-                    android:name="android.settings.FINGERPRINT_SETTINGS" />
2077-
2078-                <category
2079-                    android:name="android.intent.category.DEFAULT" />
2080-            </intent-filter>
2081-
2082-            <meta-data
2083-                android:name="com.android.settings.FRAGMENT_CLASS"
--
2088-                android:value="@ref/0x7f040d43" />
2089-        </activity>
2090-
2091-        <activity
2092-            android:label="@ref/0x7f041135"
2093:            android:name="com.android.settings.Settings$CombinedBiometricSettingsActivity"
2094:            android:exported="false"
2095-            android:taskAffinity="com.android.settings.root">
2096-
2097-            <meta-data
2098-                android:name="com.android.settings.FRAGMENT_CLASS"
2099-                android:value="com.android.settings.biometrics.combination.CombinedBiometricSettings" />
2100-
2101-            <meta-data
2102-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
2103-                android:value="@ref/0x7f040d43" />
2104-        </activity>
2105-
2106-        <activity
2107-            android:label="@ref/0x7f0411f6"
2108:            android:name="com.android.settings.Settings$CombinedBiometricProfileSettingsActivity"
2109:            android:exported="false">
2110-
2111-            <meta-data
2112-                android:name="com.android.settings.FRAGMENT_CLASS"
2113-                android:value="com.android.settings.biometrics.combination.CombinedBiometricProfileSettings" />
2114-
2115-            <meta-data
2116-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
2117-                android:value="@ref/0x7f040d43" />
2118-        </activity>
2119-
2120-        <activity
2121-            android:label="@ref/0x7f0407fe"
2122-            android:name="com.android.settings.bluetooth.DevicePickerActivity"
2123:            android:exported="true"
2124-            android:clearTaskOnLaunch="true"
2125-            android:configChanges="0x4a0">
2126-
2127-            <intent-filter>
2128-
2129-                <action
2130-                    android:name="android.bluetooth.devicepicker.action.LAUNCH" />
2131-
2132-                <category
2133-                    android:name="android.intent.category.DEFAULT" />
2134-            </intent-filter>
2135-        </activity>
2136-
2137-        <service
2138-            android:name="com.android.settings.wifi.tether.TetherService"
2139-            android:permission="android.permission.TETHER_PRIVILEGED"
2140:            android:exported="true" />
2141-
2142-        <activity
2143-            android:theme="@ref/0x7f140403"
2144-            android:name="com.android.settings.network.TetherProvisioningActivity"
2145-            android:permission="android.permission.TETHER_PRIVILEGED"
2146:            android:exported="true"
2147-            android:excludeFromRecents="true">
2148-
2149-            <intent-filter
2150-                android:priority="1">
2151-
2152-                <action
2153-                    android:name="android.settings.TETHER_PROVISIONING_UI" />
2154-
2155-                <category
2156-                    android:name="android.intent.category.DEFAULT" />
2157-            </intent-filter>
2158-        </activity>
2159-
2160-        <activity
2161-            android:theme="@ref/0x10303f4"
2162-            android:name="com.android.settings.network.TetherProvisioningCarrierDialogActivity"
2163-            android:permission="android.permission.TETHER_PRIVILEGED"
2164:            android:exported="true"
2165-            android:excludeFromRecents="true">
2166-
2167-            <intent-filter
2168-                android:priority="1">
2169-
2170-                <action
2171-                    android:name="android.settings.TETHER_UNSUPPORTED_CARRIER_UI" />
2172-
2173-                <category
2174-                    android:name="android.intent.category.DEFAULT" />
2175-            </intent-filter>
2176-        </activity>
2177-
2178-        <activity
2179-            android:theme="@ref/0x7f140397"
2180-            android:name="com.android.settings.network.telephony.ToggleSubscriptionDialogActivity"
2181-            android:permission="android.permission.WRITE_EMBEDDED_SUBSCRIPTIONS"
2182:            android:exported="false" />
2183-
2184-        <activity
2185-            android:theme="@ref/0x7f140397"
2186-            android:name="com.android.settings.network.telephony.DeleteEuiccSubscriptionDialogActivity"
2187-            android:permission="android.permission.WRITE_EMBEDDED_SUBSCRIPTIONS"
2188:            android:exported="false" />
2189-
2190-        <activity
2191-            android:label="@ref/0x7f04141b"
2192-            android:icon="@ref/0x7f02022f"
2193:            android:name="com.android.settings.Settings$TetherSettingsActivity"
2194:            android:exported="true">
2195-
2196-            <intent-filter>
2197-
2198-                <action
2199-                    android:name="android.intent.action.MAIN" />
2200-
2201-                <action
2202-                    android:name="android.settings.TETHER_SETTINGS" />
2203-
2204-                <category
2205-                    android:name="android.intent.category.DEFAULT" />
2206-
--
2218-        </activity>
2219-
2220-        <activity-alias
2221-            android:label="@ref/0x7f04141b"
2222-            android:name="com.android.settings.TetherSettings"
2223:            android:exported="true"
2224-            android:clearTaskOnLaunch="true"
2225:            android:targetActivity="com.android.settings.Settings$TetherSettingsActivity">
2226-
2227-            <meta-data
2228-                android:name="com.android.settings.FRAGMENT_CLASS"
2229-                android:value="com.android.settings.network.tether.TetherSettings" />
2230-
2231-            <meta-data
2232-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
2233-                android:value="@ref/0x7f040d3f" />
2234-        </activity-alias>
2235-
2236-        <activity
2237-            android:label="@ref/0x7f0416a1"
2238-            android:icon="@ref/0x7f020239"
2239:            android:name="com.android.settings.Settings$WifiTetherSettingsActivity"
2240:            android:exported="true">
2241-
2242-            <intent-filter>
2243-
2244-                <action
2245-                    android:name="com.android.settings.WIFI_TETHER_SETTINGS" />
2246-
2247-                <category
2248-                    android:name="android.intent.category.DEFAULT" />
2249-            </intent-filter>
2250-
2251-            <intent-filter
2252-                android:priority="4">
--
2266-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
2267-                android:value="@ref/0x7f040d3f" />
2268-        </activity>
2269-
2270-        <activity
2271:            android:name="com.android.settings.Settings$WifiP2pSettingsActivity"
2272:            android:exported="true">
2273-
2274-            <intent-filter>
2275-
2276-                <action
2277-                    android:name="android.intent.action.MAIN" />
2278-
2279-                <category
2280-                    android:name="android.intent.category.DEFAULT" />
2281-
2282-                <category
2283-                    android:name="android.intent.category.VOICE_LAUNCH" />
2284-            </intent-filter>
--
2293-        </activity>
2294-
2295-        <activity
2296-            android:label="@ref/0x7f0415d7"
2297-            android:icon="@ref/0x7f020238"
2298:            android:name="com.android.settings.Settings$VpnSettingsActivity"
2299:            android:exported="true">
2300-
2301-            <intent-filter
2302-                android:priority="1">
2303-
2304-                <action
2305-                    android:name="android.settings.VPN_SETTINGS" />
2306-
2307-                <category
2308-                    android:name="android.intent.category.BROWSABLE" />
2309-
2310-                <action
2311-                    android:name="android.net.vpn.SETTINGS" />
--
2338-        </activity>
2339-
2340-        <activity
2341-            android:label="@ref/0x7f04073a"
2342-            android:name="com.android.settings.Settings$DataSaverSummaryActivity"
2343:            android:exported="true">
2344-
2345-            <intent-filter
2346-                android:priority="1">
2347-
2348-                <action
2349-                    android:name="android.settings.DATA_SAVER_SETTINGS" />
2350-
2351-                <category
2352-                    android:name="android.intent.category.DEFAULT" />
2353-            </intent-filter>
2354-
2355-            <meta-data
--
2362-        </activity>
2363-
2364-        <activity
2365-            android:label="@ref/0x7f040c92"
2366-            android:name="com.android.settings.Settings$LongBackgroundTasksActivity"
2367:            android:exported="true">
2368-
2369-            <intent-filter
2370-                android:priority="1">
2371-
2372-                <action
2373-                    android:name="android.settings.MANAGE_APP_LONG_RUNNING_JOBS" />
2374-
2375-                <category
2376-                    android:name="android.intent.category.DEFAULT" />
2377-            </intent-filter>
2378-
2379-            <meta-data
--
2390-        </activity>
2391-
2392-        <activity
2393-            android:label="@ref/0x7f040c92"
2394-            android:name="com.android.settings.Settings$LongBackgroundTasksAppActivity"
2395:            android:exported="true">
2396-
2397-            <intent-filter
2398-                android:priority="1">
2399-
2400-                <action
2401-                    android:name="android.settings.MANAGE_APP_LONG_RUNNING_JOBS" />
2402-
2403-                <category
2404-                    android:name="android.intent.category.DEFAULT" />
2405-
2406-                <data
2407-                    android:scheme="package" />
--
2417-        </activity>
2418-
2419-        <activity
2420-            android:label="@ref/0x7f040018"
2421-            android:icon="@ref/0x7f020003"
2422:            android:name="com.android.settings.Settings$DateTimeSettingsActivity"
2423:            android:exported="true">
2424-
2425-            <intent-filter
2426-                android:priority="1">
2427-
2428-                <action
2429-                    android:name="android.settings.DATE_SETTINGS" />
2430-
2431-                <category
2432-                    android:name="android.intent.category.BROWSABLE" />
2433-
2434-                <category
2435-                    android:name="android.intent.category.DEFAULT" />
--
2465-
2466-        <activity
2467-            android:label="@ref/0x7f040b75"
2468-            android:icon="@ref/0x7f020005"
2469-            android:name="com.android.settings.Settings$LocalePickerActivity"
2470:            android:exported="true">
2471-
2472-            <intent-filter
2473-                android:priority="1">
2474-
2475-                <action
2476-                    android:name="android.settings.LOCALE_SETTINGS" />
2477-
2478-                <category
2479-                    android:name="android.intent.category.BROWSABLE" />
2480-
2481-                <category
2482-                    android:name="android.intent.category.DEFAULT" />
--
2508-        </activity>
2509-
2510-        <activity
2511-            android:theme="@ref/0x7f1403b9"
2512-            android:name="com.android.settings.localepicker.LocalePickerWithRegionActivity"
2513:            android:exported="false"
2514-            android:excludeFromRecents="true"
2515-            android:configChanges="0x4a0" />
2516-
2517-        <activity
2518-            android:label="@ref/0x7f04029c"
2519-            android:name="com.android.settings.localepicker.AppLocalePickerActivity"
2520:            android:exported="true"
2521-            android:configChanges="0x4a0">
2522-
2523-            <intent-filter>
2524-
2525-                <action
2526-                    android:name="android.settings.APP_LOCALE_SETTINGS" />
2527-
2528-                <category
2529-                    android:name="android.intent.category.DEFAULT" />
2530-
2531-                <data
2532-                    android:scheme="package" />
--
2534-        </activity>
2535-
2536-        <activity
2537-            android:label="@ref/0x7f040037"
2538-            android:icon="@ref/0x7f020005"
2539:            android:name="com.android.settings.Settings$LanguageAndInputSettingsActivity"
2540:            android:exported="true">
2541-
2542-            <intent-filter>
2543-
2544-                <action
2545-                    android:name="android.settings.LANGUAGE_SETTINGS" />
2546-
2547-                <category
2548-                    android:name="android.intent.category.DEFAULT" />
2549-            </intent-filter>
2550-
2551-            <intent-filter>
2552-
--
2574-        </activity>
2575-
2576-        <activity-alias
2577-            android:label="@ref/0x7f040b72"
2578-            android:name="com.android.settings.LanguageSettings"
2579:            android:exported="true"
2580-            android:clearTaskOnLaunch="true"
2581:            android:targetActivity="com.android.settings.Settings$LanguageAndInputSettingsActivity">
2582-
2583-            <meta-data
2584-                android:name="com.android.settings.FRAGMENT_CLASS"
2585-                android:value="com.android.settings.language.LanguageAndInputSettings" />
2586-
2587-            <meta-data
2588-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
2589-                android:value="@ref/0x7f040d47" />
2590-        </activity-alias>
2591-
2592-        <activity
2593-            android:label="@ref/0x7f040b77"
2594-            android:icon="@ref/0x7f0202db"
2595:            android:name="com.android.settings.Settings$LanguageSettingsActivity"
2596:            android:exported="true">
2597-
2598-            <intent-filter>
2599-
2600-                <action
2601-                    android:name="android.settings.LANGUAGE_SETTINGS" />
2602-
2603-                <category
2604-                    android:name="android.intent.category.DEFAULT" />
2605-            </intent-filter>
2606-
2607-            <intent-filter>
2608-
--
2629-                android:value="true" />
2630-        </activity>
2631-
2632-        <activity
2633-            android:label="@ref/0x7f04004f"
2634:            android:name="com.android.settings.Settings$NavigationModeSettingsActivity"
2635:            android:exported="true">
2636-
2637-            <intent-filter>
2638-
2639-                <action
2640-                    android:name="com.android.settings.NAVIGATION_MODE_SETTINGS" />
2641-
2642-                <category
2643-                    android:name="android.intent.category.DEFAULT" />
2644-            </intent-filter>
2645-
2646-            <meta-data
2647-                android:name="com.android.settings.FRAGMENT_CLASS"
--
2657-        </activity>
2658-
2659-        <activity
2660-            android:label="@ref/0x7f041044"
2661-            android:name="com.android.settings.Settings$RegionalPreferencesActivity"
2662:            android:exported="true">
2663-
2664-            <intent-filter
2665-                android:priority="1">
2666-
2667-                <action
2668-                    android:name="android.settings.REGIONAL_PREFERENCES_SETTINGS" />
2669-
2670-                <category
2671-                    android:name="android.intent.category.DEFAULT" />
2672-            </intent-filter>
2673-
2674-            <meta-data
--
2685-        </activity>
2686-
2687-        <activity
2688-            android:label="@ref/0x7f040ad7"
2689-            android:icon="@ref/0x7f020005"
2690:            android:name="com.android.settings.Settings$KeyboardSettingsActivity"
2691:            android:exported="true">
2692-
2693-            <intent-filter>
2694-
2695-                <action
2696-                    android:name="android.intent.action.MAIN" />
2697-
2698-                <category
2699-                    android:name="android.intent.category.VOICE_LAUNCH" />
2700-
2701-                <category
2702-                    android:name="android.intent.category.DEFAULT" />
2703-            </intent-filter>
--
2716-        </activity>
2717-
2718-        <activity
2719-            android:label="@ref/0x7f04033d"
2720-            android:name="com.android.settings.Settings$AvailableVirtualKeyboardActivity"
2721:            android:exported="true">
2722-
2723-            <intent-filter
2724-                android:priority="1">
2725-
2726-                <action
2727-                    android:name="android.settings.INPUT_METHOD_SETTINGS" />
2728-
2729-                <category
2730-                    android:name="android.intent.category.BROWSABLE" />
2731-
2732-                <category
2733-                    android:name="android.intent.category.DEFAULT" />
--
2743-        </activity>
2744-
2745-        <activity
2746-            android:label="@ref/0x7f0402d1"
2747-            android:name="com.android.settings.Settings$ManageAssistActivity"
2748:            android:exported="true">
2749-
2750-            <intent-filter
2751-                android:priority="1">
2752-
2753-                <action
2754-                    android:name="android.settings.VOICE_INPUT_SETTINGS" />
2755-
2756-                <category
2757-                    android:name="android.intent.category.BROWSABLE" />
2758-
2759-                <category
2760-                    android:name="android.intent.category.DEFAULT" />
--
2770-        </activity>
2771-
2772-        <activity
2773-            android:label="@ref/0x7f040ad5"
2774-            android:name="com.android.settings.Settings$KeyboardLayoutPickerActivity"
2775:            android:exported="true"
2776-            android:clearTaskOnLaunch="true">
2777-
2778-            <meta-data
2779-                android:name="com.android.settings.FRAGMENT_CLASS"
2780-                android:value="com.android.settings.inputmethod.KeyboardLayoutPickerFragment" />
2781-
2782-            <meta-data
2783-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
2784-                android:value="@ref/0x7f040d47" />
2785-        </activity>
2786-
2787-        <activity
2788-            android:label="@ref/0x7f040f26"
2789-            android:name="com.android.settings.Settings$PhysicalKeyboardActivity"
2790:            android:exported="true"
2791-            android:clearTaskOnLaunch="true">
2792-
2793-            <intent-filter
2794-                android:priority="1">
2795-
2796-                <action
2797-                    android:name="android.settings.HARD_KEYBOARD_SETTINGS" />
2798-
2799-                <category
2800-                    android:name="android.intent.category.DEFAULT" />
2801-            </intent-filter>
2802-
--
2809-                android:value="@ref/0x7f040d47" />
2810-        </activity>
2811-
2812-        <activity
2813-            android:label="@ref/0x7f0412f5"
2814:            android:name="com.android.settings.Settings$SpellCheckersSettingsActivity"
2815:            android:exported="true">
2816-
2817-            <intent-filter>
2818-
2819-                <action
2820-                    android:name="android.intent.action.MAIN" />
2821-
2822-                <category
2823-                    android:name="android.intent.category.VOICE_LAUNCH" />
2824-
2825-                <category
2826-                    android:name="android.intent.category.DEFAULT" />
2827-            </intent-filter>
--
2836-        </activity>
2837-
2838-        <activity
2839-            android:label=""
2840-            android:name="com.android.settings.inputmethod.InputMethodAndSubtypeEnablerActivity"
2841:            android:exported="true"
2842-            android:clearTaskOnLaunch="true">
2843-
2844-            <intent-filter
2845-                android:priority="1">
2846-
2847-                <action
2848-                    android:name="android.settings.INPUT_METHOD_SUBTYPE_SETTINGS" />
2849-
2850-                <category
2851-                    android:name="android.intent.category.DEFAULT" />
2852-            </intent-filter>
2853-
--
2864-            </intent-filter>
2865-        </activity>
2866-
2867-        <activity
2868-            android:label="@ref/0x7f041534"
2869:            android:name="com.android.settings.Settings$UserDictionarySettingsActivity"
2870:            android:exported="true">
2871-
2872-            <intent-filter
2873-                android:priority="1">
2874-
2875-                <action
2876-                    android:name="android.settings.USER_DICTIONARY_SETTINGS" />
2877-
2878-                <category
2879-                    android:name="android.intent.category.DEFAULT" />
2880-            </intent-filter>
2881-
2882-            <intent-filter>
--
2902-
2903-        <activity
2904-            android:theme="@ref/0x10303f4"
2905-            android:label="@ref/0x7f041534"
2906-            android:name="com.android.settings.inputmethod.UserDictionaryAddWordActivity"
2907:            android:exported="true"
2908-            android:excludeFromRecents="true"
2909-            android:windowSoftInputMode="0x4"
2910-            android:noHistory="true"
2911-            android:visibleToInstantApps="true">
2912-
2913-            <intent-filter
2914-                android:priority="1">
2915-
2916-                <action
2917-                    android:name="com.android.settings.USER_DICTIONARY_INSERT" />
2918-
2919-                <category
--
2922-        </activity>
2923-
2924-        <activity
2925-            android:label="@ref/0x7f041888"
2926-            android:icon="@ref/0x7f020231"
2927:            android:name="com.android.settings.Settings$ZenModeSettingsActivity"
2928:            android:exported="true">
2929-
2930-            <intent-filter
2931-                android:priority="1">
2932-
2933-                <action
2934-                    android:name="android.settings.ZEN_MODE_SETTINGS" />
2935-
2936-                <category
2937-                    android:name="android.intent.category.DEFAULT" />
2938-            </intent-filter>
2939-
2940-            <intent-filter
--
2976-        <activity
2977-            android:theme="@ref/0x1030055"
2978-            android:label="@ref/0x7f041888"
2979-            android:icon="@ref/0x7f02030f"
2980-            android:name="com.android.settings.notification.zen.ZenSuggestionActivity"
2981:            android:exported="true">
2982-
2983-            <intent-filter>
2984-
2985-                <action
2986-                    android:name="android.intent.action.MAIN" />
2987-
2988-                <category
2989-                    android:name="com.android.settings.suggested.category.ZEN" />
2990-            </intent-filter>
2991-
2992-            <intent-filter>
2993-
--
3014-        <activity
3015-            android:theme="@ref/0x10303f4"
3016-            android:label="@ref/0x7f0418a7"
3017-            android:icon="@ref/0x7f020280"
3018-            android:name="com.android.settings.notification.zen.ZenOnboardingActivity"
3019:            android:exported="true">
3020-
3021-            <intent-filter
3022-                android:priority="1">
3023-
3024-                <action
3025-                    android:name="android.settings.ZEN_MODE_ONBOARDING" />
3026-
3027-                <category
3028-                    android:name="android.intent.category.DEFAULT" />
3029-            </intent-filter>
3030-        </activity>
3031-
3032-        <activity
3033-            android:label="@ref/0x7f0417f2"
3034-            android:icon="@ref/0x7f020280"
3035:            android:name="com.android.settings.Settings$ZenModeAutomationSettingsActivity"
3036:            android:exported="true">
3037-
3038-            <intent-filter
3039-                android:priority="1">
3040-
3041-                <action
3042-                    android:name="android.settings.ZEN_MODE_AUTOMATION_SETTINGS" />
3043-
3044-                <category
3045-                    android:name="android.intent.category.DEFAULT" />
3046-            </intent-filter>
3047-
3048-            <intent-filter
--
3072-        </activity>
3073-
3074-        <activity
3075-            android:label="@ref/0x7f0415eb"
3076-            android:icon="@ref/0x7f02033c"
3077:            android:name="com.android.settings.Settings$WallpaperSettingsActivity"
3078:            android:exported="true">
3079-
3080-            <meta-data
3081-                android:name="com.android.settings.FRAGMENT_CLASS"
3082-                android:value="com.android.settings.wallpaper.WallpaperTypeSettings" />
3083-
3084-            <meta-data
3085-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
3086-                android:value="@ref/0x7f040d48" />
3087-        </activity>
3088-
3089-        <activity
3090-            android:theme="@ref/0x1030055"
3091-            android:label="@ref/0x7f040057"
3092-            android:icon="@ref/0x7f02033c"
3093-            android:name="com.android.settings.wallpaper.WallpaperSuggestionActivity"
3094:            android:exported="true">
3095-
3096-            <intent-filter>
3097-
3098-                <action
3099-                    android:name="android.settings.WALLPAPER_SETTINGS" />
3100-
3101-                <category
3102-                    android:name="android.intent.category.DEFAULT" />
3103-            </intent-filter>
3104-
3105-            <intent-filter>
3106-
--
3140-        <activity
3141-            android:theme="@ref/0x1030055"
3142-            android:label="@ref/0x7f04137b"
3143-            android:icon="@ref/0x7f020320"
3144-            android:name="com.android.settings.wallpaper.StyleSuggestionActivity"
3145:            android:exported="true">
3146-
3147-            <intent-filter>
3148-
3149-                <action
3150-                    android:name="android.intent.action.MAIN" />
3151-
3152-                <category
3153-                    android:name="com.android.settings.suggested.category.FIRST_IMPRESSION" />
3154-            </intent-filter>
3155-
3156-            <meta-data
3157-                android:name="com.android.settings.title"
--
3169-                android:name="com.android.settings.icon_tintable"
3170-                android:value="true" />
3171-        </activity>
3172-
3173-        <activity
3174:            android:name="com.android.settings.Settings$ZenModeScheduleRuleSettingsActivity"
3175:            android:exported="true">
3176-
3177-            <intent-filter
3178-                android:priority="1">
3179-
3180-                <action
3181-                    android:name="android.settings.ZEN_MODE_SCHEDULE_RULE_SETTINGS" />
3182-
3183-                <category
3184-                    android:name="android.intent.category.DEFAULT" />
3185-            </intent-filter>
3186-
3187-            <intent-filter>
--
3205-                android:name="com.android.settings.PRIMARY_PROFILE_CONTROLLED"
3206-                android:value="true" />
3207-        </activity>
3208-
3209-        <activity
3210:            android:name="com.android.settings.Settings$ZenModeEventRuleSettingsActivity"
3211:            android:exported="true">
3212-
3213-            <intent-filter
3214-                android:priority="1">
3215-
3216-                <action
3217-                    android:name="android.settings.ZEN_MODE_EVENT_RULE_SETTINGS" />
3218-
3219-                <category
3220-                    android:name="android.intent.category.DEFAULT" />
3221-            </intent-filter>
3222-
3223-            <meta-data
--
3234-        </activity>
3235-
3236-        <activity
3237-            android:label="@ref/0x7f04001a"
3238-            android:icon="@ref/0x7f02022d"
3239:            android:name="com.android.settings.Settings$DisplaySettingsActivity"
3240:            android:exported="true">
3241-
3242-            <intent-filter
3243-                android:priority="1">
3244-
3245-                <action
3246-                    android:name="com.android.settings.DISPLAY_SETTINGS" />
3247-
3248-                <action
3249-                    android:name="android.settings.DISPLAY_SETTINGS" />
3250-
3251-                <category
3252-                    android:name="android.intent.category.BROWSABLE" />
--
3279-        </activity>
3280-
3281-        <activity
3282-            android:label="@ref/0x7f040001"
3283-            android:icon="@ref/0x7f0202ad"
3284:            android:name="com.android.settings.Settings$SmartAutoRotateSettingsActivity"
3285:            android:exported="true">
3286-
3287-            <intent-filter
3288-                android:priority="1">
3289-
3290-                <action
3291-                    android:name="android.settings.AUTO_ROTATE_SETTINGS" />
3292-
3293-                <category
3294-                    android:name="android.intent.category.DEFAULT" />
3295-            </intent-filter>
3296-
3297-            <intent-filter
--
3314-        </activity>
3315-
3316-        <activity
3317-            android:label="@ref/0x7f040041"
3318-            android:icon="@ref/0x7f020230"
3319:            android:name="com.android.settings.Settings$NightDisplaySettingsActivity"
3320-            android:enabled="@ref/0x11101b2"
3321:            android:exported="true">
3322-
3323-            <intent-filter
3324-                android:priority="32">
3325-
3326-                <action
3327-                    android:name="android.intent.action.MAIN" />
3328-
3329-                <category
3330-                    android:name="com.android.settings.SHORTCUT" />
3331-            </intent-filter>
3332-
3333-            <intent-filter
--
3356-                android:value="true" />
3357-        </activity>
3358-
3359-        <activity
3360-            android:label="@ref/0x7f040017"
3361:            android:name="com.android.settings.Settings$DarkThemeSettingsActivity"
3362-            android:enabled="true"
3363:            android:exported="true">
3364-
3365-            <intent-filter
3366-                android:priority="32">
3367-
3368-                <action
3369-                    android:name="android.intent.action.MAIN" />
3370-
3371-                <category
3372-                    android:name="com.android.settings.SHORTCUT" />
3373-            </intent-filter>
3374-
3375-            <intent-filter
--
3397-
3398-        <activity
3399-            android:icon="@ref/0x7f020311"
3400-            android:name="com.android.settings.Settings$NightDisplaySuggestionActivity"
3401-            android:enabled="@ref/0x11101b2"
3402:            android:exported="true">
3403-
3404-            <intent-filter>
3405-
3406-                <action
3407-                    android:name="android.intent.action.MAIN" />
3408-
3409-                <category
3410-                    android:name="com.android.settings.suggested.category.FIRST_IMPRESSION" />
3411-            </intent-filter>
3412-
3413-            <meta-data
3414-                android:name="com.android.settings.dismiss"
--
3437-
3438-        <activity
3439-            android:label="@ref/0x7f040087"
3440-            android:icon="@ref/0x7f020226"
3441-            android:name="com.android.settings.Settings$MyDeviceInfoActivity"
3442:            android:exported="true">
3443-
3444-            <intent-filter
3445-                android:priority="1">
3446-
3447-                <action
3448-                    android:name="android.settings.DEVICE_INFO_SETTINGS" />
3449-
3450-                <category
3451-                    android:name="android.intent.category.BROWSABLE" />
3452-
3453-                <action
3454-                    android:name="android.settings.DEVICE_NAME" />
--
3480-                android:value="true" />
3481-        </activity>
3482-
3483-        <activity
3484-            android:label="@ref/0x7f04003f"
3485:            android:name="com.android.settings.Settings$LockScreenSettingsActivity"
3486:            android:exported="true">
3487-
3488-            <intent-filter
3489-                android:priority="1">
3490-
3491-                <action
3492-                    android:name="android.settings.LOCK_SCREEN_SETTINGS" />
3493-
3494-                <category
3495-                    android:name="android.intent.category.DEFAULT" />
3496-            </intent-filter>
3497-
3498-            <meta-data
--
3510-
3511-        <activity
3512-            android:label="@ref/0x7f0404d5"
3513-            android:name="com.android.settings.Settings$BlueToothPairingActivity"
3514-            android:permission="android.permission.BLUETOOTH_SCAN"
3515:            android:exported="true">
3516-
3517-            <intent-filter
3518-                android:priority="1">
3519-
3520-                <action
3521-                    android:name="android.settings.BLUETOOTH_PAIRING_SETTINGS" />
3522-
3523-                <category
3524-                    android:name="android.intent.category.DEFAULT" />
3525-            </intent-filter>
3526-
3527-            <meta-data
--
3538-        </activity>
3539-
3540-        <activity
3541-            android:label="@ref/0x7f041228"
3542-            android:name="com.android.settings.SettingsLicenseActivity"
3543:            android:exported="true"
3544-            android:configChanges="0x480">
3545-
3546-            <intent-filter
3547-                android:priority="1">
3548-
3549-                <action
3550-                    android:name="android.settings.LICENSE" />
3551-
3552-                <category
3553-                    android:name="android.intent.category.DEFAULT" />
3554-            </intent-filter>
3555-
--
3559-        </activity>
3560-
3561-        <activity
3562-            android:label="@ref/0x7f040d90"
3563-            android:name="com.android.settings.Settings$ModuleLicensesActivity"
3564:            android:exported="true">
3565-
3566-            <intent-filter>
3567-
3568-                <action
3569-                    android:name="android.settings.MODULE_LICENSES" />
3570-
3571-                <category
3572-                    android:name="android.intent.category.DEFAULT" />
3573-            </intent-filter>
3574-
3575-            <meta-data
3576-                android:name="com.android.settings.FRAGMENT_CLASS"
--
3586-        </activity>
3587-
3588-        <activity
3589-            android:label="@ref/0x7f0402c2"
3590-            android:name="com.android.settings.Settings$ManageApplicationsActivity"
3591:            android:exported="true">
3592-
3593-            <intent-filter
3594-                android:priority="1">
3595-
3596-                <action
3597-                    android:name="android.settings.APPLICATION_SETTINGS" />
3598-
3599-                <action
3600-                    android:name="android.settings.MANAGE_APPLICATIONS_SETTINGS" />
3601-
3602-                <action
3603-                    android:name="android.settings.MANAGE_ALL_APPLICATIONS_SETTINGS" />
--
3633-        </activity>
3634-
3635-        <activity-alias
3636-            android:label="@ref/0x7f041376"
3637-            android:name="com.android.settings.applications.StorageUse"
3638:            android:exported="true"
3639-            android:targetActivity="com.android.settings.Settings$ManageApplicationsActivity">
3640-
3641-            <meta-data
3642-                android:name="com.android.settings.FRAGMENT_CLASS"
3643-                android:value="com.android.settings.applications.manageapplications.ManageApplications" />
3644-
3645-            <meta-data
3646-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
3647-                android:value="@ref/0x7f040d38" />
3648-        </activity-alias>
3649-
3650-        <activity-alias
3651-            android:label="@ref/0x7f0410ce"
3652-            android:name="com.android.settings.RunningServices"
3653:            android:exported="true"
3654-            android:targetActivity="com.android.settings.Settings$ManageApplicationsActivity">
3655-
3656-            <meta-data
3657-                android:name="com.android.settings.FRAGMENT_CLASS"
3658-                android:value="com.android.settings.applications.manageapplications.ManageApplications" />
3659-
3660-            <meta-data
3661-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
3662-                android:value="@ref/0x7f040d47" />
3663-        </activity-alias>
3664-
3665-        <activity-alias
3666-            android:label="@ref/0x7f0402c2"
3667-            android:name="com.android.settings.applications.ManageApplications"
3668:            android:exported="true"
3669-            android:targetActivity="com.android.settings.Settings$ManageApplicationsActivity">
3670-
3671-            <meta-data
3672-                android:name="com.android.settings.FRAGMENT_CLASS"
3673-                android:value="com.android.settings.applications.manageapplications.ManageApplications" />
3674-
3675-            <meta-data
3676-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
3677-                android:value="@ref/0x7f040d38" />
3678-        </activity-alias>
3679-
3680-        <activity
3681-            android:label="@ref/0x7f040849"
3682-            android:name="com.android.settings.Settings$ManageDomainUrlsActivity"
3683:            android:exported="true">
3684-
3685-            <intent-filter>
3686-
3687-                <action
3688-                    android:name="android.settings.MANAGE_DOMAIN_URLS" />
3689-
3690-                <category
3691-                    android:name="android.intent.category.DEFAULT" />
3692-            </intent-filter>
3693-
3694-            <meta-data
3695-                android:name="com.android.settings.FRAGMENT_CLASS"
--
3702-
3703-        <activity
3704-            android:label="@ref/0x7f040299"
3705-            android:icon="@ref/0x7f0202dd"
3706-            android:name="com.android.settings.Settings$AppMemoryUsageActivity"
3707:            android:exported="true">
3708-
3709-            <intent-filter>
3710-
3711-                <action
3712-                    android:name="android.settings.APP_MEMORY_USAGE" />
3713-
3714-                <category
3715-                    android:name="android.intent.category.DEFAULT" />
3716-            </intent-filter>
3717-
3718-            <meta-data
3719-                android:name="com.android.settings.FRAGMENT_CLASS"
--
3725-        </activity>
3726-
3727-        <activity
3728-            android:label="@ref/0x7f040a78"
3729-            android:name="com.android.settings.Settings$HighPowerApplicationsActivity"
3730:            android:exported="true">
3731-
3732-            <intent-filter
3733-                android:priority="1">
3734-
3735-                <action
3736-                    android:name="android.settings.IGNORE_BATTERY_OPTIMIZATION_SETTINGS" />
3737-
3738-                <category
3739-                    android:name="android.intent.category.BROWSABLE" />
3740-
3741-                <category
3742-                    android:name="android.intent.category.DEFAULT" />
--
3755-                android:value="true" />
3756-        </activity>
3757-
3758-        <activity
3759-            android:name="com.android.settings.datausage.AppDataUsageActivity"
3760:            android:exported="true"
3761-            android:noHistory="true">
3762-
3763-            <intent-filter
3764-                android:priority="1">
3765-
3766-                <action
3767-                    android:name="android.settings.IGNORE_BACKGROUND_DATA_RESTRICTIONS_SETTINGS" />
3768-
3769-                <category
3770-                    android:name="android.intent.category.DEFAULT" />
3771-
3772-                <data
--
3776-
3777-        <activity
3778-            android:theme="@ref/0x10303dd"
3779-            android:label="@ref/0x7f040a78"
3780-            android:name="com.android.settings.fuelgauge.RequestIgnoreBatteryOptimizations"
3781:            android:exported="true">
3782-
3783-            <intent-filter
3784-                android:priority="1">
3785-
3786-                <action
3787-                    android:name="android.settings.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />
3788-
3789-                <category
3790-                    android:name="android.intent.category.DEFAULT" />
3791-
3792-                <data
3793-                    android:scheme="package" />
--
3796-
3797-        <activity
3798-            android:theme="@ref/0x1030055"
3799-            android:name="com.android.settings.slices.SliceDeepLinkSpringBoard"
3800-            android:permission="android.permission.MODIFY_PHONE_STATE"
3801:            android:exported="true"
3802-            android:excludeFromRecents="true"
3803-            android:knownActivityEmbeddingCerts="@ref/0x7f010066">
3804-
3805-            <intent-filter>
3806-
3807-                <action
3808-                    android:name="android.intent.action.VIEW" />
3809-
3810-                <category
3811-                    android:name="android.intent.category.DEFAULT" />
3812-
3813-                <category
--
3820-        </activity>
3821-
3822-        <activity
3823-            android:label="@ref/0x7f0402bf"
3824-            android:name="com.android.settings.applications.InstalledAppDetailsTop"
3825:            android:exported="true" />
3826-
3827-        <activity-alias
3828-            android:label="@ref/0x7f0402bf"
3829-            android:name="com.android.settings.applications.InstalledAppDetails"
3830:            android:exported="true"
3831-            android:targetActivity="com.android.settings.applications.InstalledAppDetailsTop">
3832-
3833-            <intent-filter
3834-                android:priority="1">
3835-
3836-                <action
3837-                    android:name="android.settings.APPLICATION_DETAILS_SETTINGS" />
3838-
3839-                <action
3840-                    android:name="android.intent.action.AUTO_REVOKE_PERMISSIONS" />
3841-
3842-                <category
--
3852-        </activity-alias>
3853-
3854-        <activity
3855-            android:label="@ref/0x7f0402bf"
3856-            android:name="com.android.settings.applications.InstalledAppOpenByDefaultActivity"
3857:            android:exported="true">
3858-
3859-            <intent-filter
3860-                android:priority="1">
3861-
3862-                <action
3863-                    android:name="android.settings.APP_OPEN_BY_DEFAULT_SETTINGS" />
3864-
3865-                <action
3866-                    android:name="com.android.settings.APP_OPEN_BY_DEFAULT_SETTINGS" />
3867-
3868-                <category
3869-                    android:name="android.intent.category.DEFAULT" />
--
3878-        </activity>
3879-
3880-        <activity
3881-            android:label="@ref/0x7f0410ce"
3882-            android:name="com.android.settings.Settings$RunningServicesActivity"
3883:            android:exported="true">
3884-
3885-            <intent-filter>
3886-
3887-                <action
3888-                    android:name="android.intent.action.MAIN" />
3889-
3890-                <category
3891-                    android:name="android.intent.category.DEFAULT" />
3892-
3893-                <category
3894-                    android:name="android.intent.category.MONKEY" />
3895-
--
3911-        </activity>
3912-
3913-        <activity
3914-            android:label="@ref/0x7f041376"
3915-            android:name="com.android.settings.Settings$StorageUseActivity"
3916:            android:exported="true">
3917-
3918-            <intent-filter
3919-                android:priority="1">
3920-
3921-                <action
3922-                    android:name="android.intent.action.MANAGE_PACKAGE_STORAGE" />
3923-
3924-                <category
3925-                    android:name="android.intent.category.DEFAULT" />
3926-            </intent-filter>
3927-
3928-            <intent-filter>
--
3954-        </activity>
3955-
3956-        <activity
3957-            android:label="@ref/0x7f040ebd"
3958-            android:name="com.android.settings.Settings$NotificationStationActivity"
3959:            android:exported="true">
3960-
3961-            <intent-filter
3962-                android:priority="22">
3963-
3964-                <action
3965-                    android:name="android.intent.action.MAIN" />
3966-
3967-                <category
3968-                    android:name="com.android.settings.SHORTCUT" />
3969-            </intent-filter>
3970-
3971-            <meta-data
--
3979-
3980-        <activity
3981-            android:theme="@ref/0x7f140409"
3982-            android:label="@ref/0x7f040e97"
3983-            android:name="com.android.settings.notification.history.NotificationHistoryActivity"
3984:            android:exported="true">
3985-
3986-            <intent-filter
3987-                android:priority="1">
3988-
3989-                <action
3990-                    android:name="android.settings.NOTIFICATION_HISTORY" />
3991-
3992-                <category
3993-                    android:name="android.intent.category.DEFAULT" />
3994-            </intent-filter>
3995-
3996-            <intent-filter>
--
4005-
4006-        <activity
4007-            android:theme="@ref/0x10303f4"
4008-            android:label="@ref/0x7f041888"
4009-            android:name="com.android.settings.notification.zen.ZenModeVoiceActivity"
4010:            android:exported="true">
4011-
4012-            <intent-filter>
4013-
4014-                <action
4015-                    android:name="android.settings.VOICE_CONTROL_DO_NOT_DISTURB_MODE" />
4016-
4017-                <category
4018-                    android:name="android.intent.category.DEFAULT" />
4019-
4020-                <category
4021-                    android:name="android.intent.category.VOICE" />
4022-            </intent-filter>
4023-        </activity>
4024-
4025-        <activity
4026-            android:label="@ref/0x7f040bb5"
4027-            android:icon="@ref/0x7f02022e"
4028:            android:name="com.android.settings.Settings$LocationSettingsActivity"
4029:            android:exported="true"
4030-            android:configChanges="0x4a0">
4031-
4032-            <intent-filter
4033-                android:priority="1">
4034-
4035-                <action
4036-                    android:name="android.settings.LOCATION_SOURCE_SETTINGS" />
4037-
4038-                <category
4039-                    android:name="android.intent.category.BROWSABLE" />
4040-
4041-                <category
--
4066-        </activity>
4067-
4068-        <activity
4069-            android:label="@ref/0x7f040bac"
4070-            android:icon="@ref/0x7f02022e"
4071:            android:name="com.android.settings.Settings$ScanningSettingsActivity"
4072:            android:exported="true"
4073-            android:configChanges="0x4a0">
4074-
4075-            <intent-filter
4076-                android:priority="1">
4077-
4078-                <action
4079-                    android:name="android.settings.LOCATION_SCANNING_SETTINGS" />
4080-
4081-                <category
4082-                    android:name="android.intent.category.DEFAULT" />
4083-            </intent-filter>
4084-
--
4096-        </activity>
4097-
4098-        <activity
4099-            android:label="@ref/0x7f040baa"
4100-            android:icon="@ref/0x7f02022e"
4101:            android:name="com.android.settings.Settings$WifiScanningSettingsActivity"
4102-            android:permission="android.permission.CHANGE_WIFI_STATE"
4103:            android:exported="true"
4104-            android:configChanges="0x4a0">
4105-
4106-            <intent-filter
4107-                android:priority="1">
4108-
4109-                <action
4110-                    android:name="android.settings.WIFI_SCANNING_SETTINGS" />
4111-
4112-                <category
4113-                    android:name="android.intent.category.DEFAULT" />
4114-            </intent-filter>
4115-
--
4128-
4129-        <activity
4130-            android:label="@ref/0x7f0411e5"
4131-            android:icon="@ref/0x7f020233"
4132-            android:name="com.android.settings.Settings$SecurityDashboardActivity"
4133:            android:exported="true"
4134-            android:configChanges="0x4a0">
4135-
4136-            <intent-filter
4137-                android:priority="1">
4138-
4139-                <action
4140-                    android:name="android.settings.SECURITY_SETTINGS" />
4141-
4142-                <category
4143-                    android:name="android.intent.category.BROWSABLE" />
4144-
4145-                <action
--
4176-
4177-        <activity
4178-            android:label="@ref/0x7f04111f"
4179-            android:icon="@ref/0x7f0202e6"
4180-            android:name="com.android.settings.Settings$SecurityAdvancedSettings"
4181:            android:exported="true">
4182-
4183-            <intent-filter
4184-                android:priority="1">
4185-
4186-                <action
4187-                    android:name="com.android.settings.security.SECURITY_ADVANCED_SETTINGS" />
4188-
4189-                <category
4190-                    android:name="android.intent.category.DEFAULT" />
4191-            </intent-filter>
4192-
4193-            <meta-data
--
4199-                android:value="@ref/0x7f040d43" />
4200-        </activity>
4201-
4202-        <activity
4203-            android:label="@ref/0x7f040d93"
4204:            android:name="com.android.settings.Settings$MoreSecurityPrivacySettingsActivity"
4205:            android:exported="true">
4206-
4207-            <intent-filter
4208-                android:priority="1">
4209-
4210-                <action
4211-                    android:name="com.android.settings.MORE_SECURITY_PRIVACY_SETTINGS" />
4212-
4213-                <category
4214-                    android:name="android.intent.category.DEFAULT" />
4215-            </intent-filter>
4216-
4217-            <intent-filter>
--
4234-
4235-        <activity
4236-            android:theme="@ref/0x7f14047d"
4237-            android:label=""
4238-            android:name="com.android.settings.MonitoringCertInfoActivity"
4239:            android:exported="true"
4240-            android:excludeFromRecents="true">
4241-
4242-            <intent-filter
4243-                android:priority="1">
4244-
4245-                <action
4246-                    android:name="com.android.settings.MONITORING_CERT_INFO" />
4247-
4248-                <category
4249-                    android:name="android.intent.category.DEFAULT" />
4250-            </intent-filter>
4251-        </activity>
4252-
4253-        <activity
4254-            android:label="@ref/0x7f041464"
4255-            android:icon="@ref/0x7f0202e6"
4256:            android:name="com.android.settings.Settings$TrustedCredentialsSettingsActivity"
4257:            android:exported="true">
4258-
4259-            <intent-filter
4260-                android:priority="1">
4261-
4262-                <action
4263-                    android:name="com.android.settings.TRUSTED_CREDENTIALS" />
4264-
4265-                <action
4266-                    android:name="com.android.settings.TRUSTED_CREDENTIALS_USER" />
4267-
4268-                <category
4269-                    android:name="android.intent.category.DEFAULT" />
--
4283-        </activity>
4284-
4285-        <activity
4286-            android:label="@ref/0x7f040fd2"
4287-            android:icon="@ref/0x7f0202c3"
4288:            android:name="com.android.settings.Settings$PrivacySettingsActivity"
4289:            android:exported="true"
4290-            android:configChanges="0x4a0">
4291-
4292-            <intent-filter>
4293-
4294-                <action
4295-                    android:name="android.intent.action.MAIN" />
4296-
4297-                <category
4298-                    android:name="android.intent.category.DEFAULT" />
4299-
4300-                <category
4301-                    android:name="android.intent.category.VOICE_LAUNCH" />
--
4316-
4317-        <activity
4318-            android:label="@ref/0x7f040fd0"
4319-            android:icon="@ref/0x7f0202e4"
4320-            android:name="com.android.settings.Settings$PrivacyDashboardActivity"
4321:            android:exported="true">
4322-
4323-            <intent-filter>
4324-
4325-                <action
4326-                    android:name="android.settings.PRIVACY_SETTINGS" />
4327-
4328-                <category
4329-                    android:name="android.intent.category.BROWSABLE" />
4330-
4331-                <category
4332-                    android:name="android.intent.category.DEFAULT" />
4333-            </intent-filter>
--
4357-
4358-        <activity
4359-            android:label="@ref/0x7f040fce"
4360-            android:icon="@ref/0x7f0202e4"
4361-            android:name="com.android.settings.Settings$PrivacyControlsActivity"
4362:            android:exported="true">
4363-
4364-            <intent-filter
4365-                android:priority="1">
4366-
4367-                <action
4368-                    android:name="android.settings.PRIVACY_CONTROLS" />
4369-
4370-                <category
4371-                    android:name="android.intent.category.DEFAULT" />
4372-            </intent-filter>
4373-
4374-            <meta-data
--
4377-        </activity>
4378-
4379-        <activity
4380-            android:label="@ref/0x7f0413f5"
4381-            android:name="com.android.settings.development.tare.TareHomePage"
4382:            android:exported="false" />
4383-
4384-        <activity
4385-            android:name="com.android.settings.development.tare.DropdownActivity"
4386:            android:exported="false" />
4387-
4388-        <activity
4389-            android:label="@ref/0x7f040b91"
4390-            android:name="com.android.settings.SetFullBackupPassword"
4391:            android:exported="false" />
4392-
4393-        <activity
4394-            android:theme="@ref/0x7f14047d"
4395-            android:name="com.android.settings.security.CredentialStorage"
4396:            android:exported="true"
4397-            android:launchMode="1"
4398-            android:configChanges="0x4a0">
4399-
4400-            <intent-filter
4401-                android:priority="1">
4402-
4403-                <action
4404-                    android:name="com.android.credentials.INSTALL" />
4405-
4406-                <action
4407-                    android:name="com.android.credentials.RESET" />
4408-
--
4412-        </activity>
4413-
4414-        <activity
4415-            android:theme="@ref/0x7f14017a"
4416-            android:name="com.android.settings.security.InstallCaCertificateWarning"
4417:            android:exported="false" />
4418-
4419-        <activity
4420-            android:theme="@ref/0x7f14040d"
4421-            android:name="com.android.settings.security.RequestManageCredentials"
4422:            android:exported="true">
4423-
4424-            <intent-filter>
4425-
4426-                <action
4427-                    android:name="android.security.MANAGE_CREDENTIALS" />
4428-
4429-                <category
4430-                    android:name="android.intent.category.DEFAULT" />
4431-            </intent-filter>
4432-        </activity>
4433-
4434-        <activity
4435-            android:label="@ref/0x7f0407f4"
4436:            android:name="com.android.settings.Settings$DeviceAdminSettingsActivity"
4437:            android:exported="true">
4438-
4439-            <intent-filter>
4440-
4441-                <action
4442-                    android:name="android.intent.action.MAIN" />
4443-
4444-                <category
4445-                    android:name="android.intent.category.DEFAULT" />
4446-
4447-                <category
4448-                    android:name="android.intent.category.VOICE_LAUNCH" />
4449-            </intent-filter>
--
4458-        </activity>
4459-
4460-        <activity-alias
4461-            android:label="@ref/0x7f0407f4"
4462-            android:name="com.android.settings.DeviceAdminSettings"
4463:            android:exported="true"
4464:            android:targetActivity="com.android.settings.Settings$DeviceAdminSettingsActivity">
4465-
4466-            <meta-data
4467-                android:name="com.android.settings.FRAGMENT_CLASS"
4468-                android:value="com.android.settings.applications.specialaccess.deviceadmin.DeviceAdminSettings" />
4469-
4470-            <meta-data
4471-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
4472-                android:value="@ref/0x7f040d43" />
4473-        </activity-alias>
4474-
4475-        <activity
4476-            android:theme="@ref/0x7f140409"
4477-            android:label="@ref/0x7f0407f3"
4478-            android:name="com.android.settings.applications.specialaccess.deviceadmin.DeviceAdminAdd"
4479:            android:exported="true"
4480-            android:clearTaskOnLaunch="true">
4481-
4482-            <intent-filter
4483-                android:priority="1000">
4484-
4485-                <action
4486-                    android:name="android.app.action.ADD_DEVICE_ADMIN" />
4487-
4488-                <category
4489-                    android:name="android.intent.category.DEFAULT" />
4490-            </intent-filter>
4491-        </activity>
4492-
4493-        <activity
4494-            android:theme="@ref/0x7f14047d"
4495-            android:name="com.android.settings.applications.specialaccess.deviceadmin.ProfileOwnerAdd"
4496:            android:exported="true"
4497-            android:clearTaskOnLaunch="true"
4498-            android:excludeFromRecents="true">
4499-
4500-            <intent-filter
4501-                android:priority="1000">
4502-
4503-                <action
4504-                    android:name="android.app.action.SET_PROFILE_OWNER" />
4505-
4506-                <category
4507-                    android:name="android.intent.category.DEFAULT" />
4508-            </intent-filter>
4509-        </activity>
4510-
4511-        <activity
4512-            android:label="@ref/0x7f0414d5"
4513:            android:name="com.android.settings.Settings$UsageAccessSettingsActivity"
4514:            android:exported="true">
4515-
4516-            <intent-filter
4517-                android:priority="1">
4518-
4519-                <action
4520-                    android:name="android.settings.USAGE_ACCESS_SETTINGS" />
4521-
4522-                <category
4523-                    android:name="android.intent.category.BROWSABLE" />
4524-
4525-                <category
4526-                    android:name="android.intent.category.DEFAULT" />
--
4539-                android:value="true" />
4540-        </activity>
4541-
4542-        <activity
4543-            android:label="@ref/0x7f0414d5"
4544:            android:name="com.android.settings.Settings$AppUsageAccessSettingsActivity"
4545:            android:exported="true">
4546-
4547-            <intent-filter>
4548-
4549-                <action
4550-                    android:name="android.settings.USAGE_ACCESS_SETTINGS" />
4551-
4552-                <category
4553-                    android:name="android.intent.category.DEFAULT" />
4554-
4555-                <data
4556-                    android:scheme="package" />
4557-            </intent-filter>
--
4565-                android:value="@ref/0x7f040d38" />
4566-        </activity>
4567-
4568-        <activity
4569-            android:label="@ref/0x7f04129c"
4570:            android:name="com.android.settings.Settings$IccLockSettingsActivity"
4571:            android:exported="true">
4572-
4573-            <intent-filter>
4574-
4575-                <action
4576-                    android:name="android.intent.action.MAIN" />
4577-
4578-                <category
4579-                    android:name="android.intent.category.DEFAULT" />
4580-
4581-                <category
4582-                    android:name="android.intent.category.VOICE_LAUNCH" />
4583-            </intent-filter>
--
4592-        </activity>
4593-
4594-        <activity
4595-            android:label="@ref/0x7f040151"
4596-            android:icon="@ref/0x7f020227"
4597:            android:name="com.android.settings.Settings$AccessibilitySettingsActivity"
4598:            android:exported="true"
4599-            android:configChanges="0x4a0">
4600-
4601-            <intent-filter
4602-                android:priority="1">
4603-
4604-                <action
4605-                    android:name="android.settings.ACCESSIBILITY_SETTINGS" />
4606-
4607-                <category
4608-                    android:name="android.intent.category.BROWSABLE" />
4609-
4610-                <category
--
4634-                android:value="true" />
4635-        </activity>
4636-
4637-        <activity
4638-            android:label="@ref/0x7f040151"
4639:            android:name="com.android.settings.Settings$AccessibilityDetailsSettingsActivity"
4640-            android:permission="android.permission.OPEN_ACCESSIBILITY_DETAILS_SETTINGS"
4641:            android:exported="true">
4642-
4643-            <intent-filter
4644-                android:priority="1">
4645-
4646-                <action
4647-                    android:name="android.settings.ACCESSIBILITY_DETAILS_SETTINGS" />
4648-
4649-                <category
4650-                    android:name="android.intent.category.DEFAULT" />
4651-            </intent-filter>
4652-
4653-            <meta-data
--
4665-
4666-        <activity
4667-            android:label="@ref/0x7f041575"
4668-            android:icon="@ref/0x7f020196"
4669-            android:name="com.android.settings.accessibility.AccessibilitySettingsForSetupWizardActivity"
4670:            android:exported="true">
4671-
4672-            <intent-filter
4673-                android:priority="1">
4674-
4675-                <action
4676-                    android:name="android.settings.ACCESSIBILITY_SETTINGS_FOR_SUW" />
4677-
4678-                <category
4679-                    android:name="android.intent.category.DEFAULT" />
4680-            </intent-filter>
4681-
4682-            <meta-data
--
4689-        </activity>
4690-
4691-        <activity-alias
4692-            android:icon="@ref/0x7f020212"
4693-            android:name="com.android.settings.TextReadingForSetupWizardActivity"
4694:            android:exported="true"
4695-            android:targetActivity="com.android.settings.accessibility.AccessibilitySettingsForSetupWizardActivity">
4696-
4697-            <intent-filter>
4698-
4699-                <action
4700-                    android:name="android.intent.action.MAIN" />
4701-
4702-                <category
4703-                    android:name="com.android.settings.suggested.category.DISPLAY_SETTINGS" />
4704-            </intent-filter>
4705-
4706-            <meta-data
--
4716-                android:value="com.android.settings.accessibility.TextReadingPreferenceFragmentForSetupWizard" />
4717-        </activity-alias>
4718-
4719-        <activity-alias
4720-            android:name="com.android.settings.FontSizeSettingsForSetupWizardActivity"
4721:            android:exported="true"
4722-            android:targetActivity="com.android.settings.accessibility.AccessibilitySettingsForSetupWizardActivity">
4723-
4724-            <intent-filter>
4725-
4726-                <action
4727-                    android:name="android.intent.action.MAIN" />
4728-            </intent-filter>
4729-
4730-            <meta-data
4731-                android:name="com.android.settings.title"
4732-                android:resource="@ref/0x7f041574" />
4733-
--
4740-                android:value="com.android.settings.accessibility.AccessibilitySettingsForSetupWizard" />
4741-        </activity-alias>
4742-
4743-        <activity
4744-            android:label="@ref/0x7f04017f"
4745:            android:name="com.android.settings.Settings$TextReadingSettingsActivity"
4746:            android:exported="true">
4747-
4748-            <intent-filter>
4749-
4750-                <action
4751-                    android:name="android.settings.TEXT_READING_SETTINGS" />
4752-
4753-                <category
4754-                    android:name="android.intent.category.DEFAULT" />
4755-            </intent-filter>
4756-
4757-            <meta-data
4758-                android:name="com.android.settings.FRAGMENT_CLASS"
--
4767-                android:value="true" />
4768-        </activity>
4769-
4770-        <activity
4771-            android:label="@ref/0x7f0400d9"
4772:            android:name="com.android.settings.Settings$AccessibilityDaltonizerSettingsActivity"
4773:            android:exported="true">
4774-
4775-            <intent-filter
4776-                android:priority="1">
4777-
4778-                <action
4779-                    android:name="com.android.settings.ACCESSIBILITY_COLOR_SPACE_SETTINGS" />
4780-
4781-                <category
4782-                    android:name="android.intent.category.DEFAULT" />
4783-            </intent-filter>
4784-
4785-            <intent-filter>
--
4804-                android:value="true" />
4805-        </activity>
4806-
4807-        <activity
4808-            android:label="@ref/0x7f04103d"
4809:            android:name="com.android.settings.Settings$ReduceBrightColorsSettingsActivity"
4810:            android:exported="true">
4811-
4812-            <intent-filter
4813-                android:priority="1">
4814-
4815-                <action
4816-                    android:name="android.settings.REDUCE_BRIGHT_COLORS_SETTINGS" />
4817-
4818-                <category
4819-                    android:name="android.intent.category.DEFAULT" />
4820-            </intent-filter>
4821-
4822-            <intent-filter>
--
4841-                android:value="true" />
4842-        </activity>
4843-
4844-        <activity
4845-            android:label="@ref/0x7f0400dc"
4846:            android:name="com.android.settings.Settings$AccessibilityInversionSettingsActivity"
4847:            android:exported="true">
4848-
4849-            <intent-filter
4850-                android:priority="1">
4851-
4852-                <action
4853-                    android:name="android.settings.COLOR_INVERSION_SETTINGS" />
4854-
4855-                <category
4856-                    android:name="android.intent.category.DEFAULT" />
4857-            </intent-filter>
4858-
4859-            <intent-filter>
--
4878-                android:value="true" />
4879-        </activity>
4880-
4881-        <activity
4882-            android:label="@ref/0x7f0400b8"
4883:            android:name="com.android.settings.Settings$CaptioningSettingsActivity"
4884:            android:exported="true">
4885-
4886-            <intent-filter
4887-                android:priority="1">
4888-
4889-                <action
4890-                    android:name="android.settings.CAPTIONING_SETTINGS" />
4891-
4892-                <category
4893-                    android:name="android.intent.category.BROWSABLE" />
4894-
4895-                <category
4896-                    android:name="android.intent.category.DEFAULT" />
--
4910-        </activity>
4911-
4912-        <activity
4913-            android:label="@ref/0x7f0400bc"
4914-            android:name="com.android.settings.Settings$ColorAndMotionActivity"
4915:            android:exported="true">
4916-
4917-            <intent-filter>
4918-
4919-                <action
4920-                    android:name="android.settings.ACCESSIBILITY_COLOR_MOTION_SETTINGS" />
4921-
4922-                <category
4923-                    android:name="android.intent.category.DEFAULT" />
4924-            </intent-filter>
4925-
4926-            <meta-data
4927-                android:name="com.android.settings.FRAGMENT_CLASS"
--
4936-                android:value="true" />
4937-        </activity>
4938-
4939-        <activity
4940-            android:label="@ref/0x7f04148d"
4941:            android:name="com.android.settings.Settings$TextToSpeechSettingsActivity"
4942:            android:exported="true">
4943-
4944-            <intent-filter
4945-                android:priority="1">
4946-
4947-                <action
4948-                    android:name="com.android.settings.TTS_SETTINGS" />
4949-
4950-                <category
4951-                    android:name="android.intent.category.DEFAULT" />
4952-            </intent-filter>
4953-
4954-            <meta-data
--
4964-                android:value="true" />
4965-        </activity>
4966-
4967-        <activity
4968-            android:label="@ref/0x7f0408d5"
4969:            android:name="com.android.settings.Settings$EnterprisePrivacySettingsActivity"
4970:            android:exported="true">
4971-
4972-            <intent-filter>
4973-
4974-                <action
4975-                    android:name="android.settings.ENTERPRISE_PRIVACY_SETTINGS" />
4976-
4977-                <category
4978-                    android:name="android.intent.category.DEFAULT" />
4979-            </intent-filter>
4980-
4981-            <meta-data
4982-                android:name="com.android.settings.FRAGMENT_CLASS"
--
4988-        </activity>
4989-
4990-        <activity
4991-            android:theme="@ref/0x1030010"
4992-            android:name="com.android.settings.password.ConfirmDeviceCredentialActivity"
4993:            android:exported="true"
4994-            android:taskAffinity="com.android.settings.workmode">
4995-
4996-            <intent-filter
4997-                android:priority="1">
4998-
4999-                <action
5000-                    android:name="android.app.action.CONFIRM_DEVICE_CREDENTIAL" />
5001-
5002-                <action
5003-                    android:name="android.app.action.CONFIRM_FRP_CREDENTIAL" />
5004-
5005-                <category
--
5008-        </activity>
5009-
5010-        <activity-alias
5011-            android:name="com.android.settings.ConfirmRemoteDeviceCredentialActivity"
5012-            android:permission="android.permission.CHECK_REMOTE_LOCKSCREEN"
5013:            android:exported="true"
5014-            android:targetActivity="com.android.settings.password.ConfirmDeviceCredentialActivity">
5015-
5016-            <intent-filter>
5017-
5018-                <action
5019-                    android:name="android.app.action.CONFIRM_REMOTE_DEVICE_CREDENTIAL" />
5020-
5021-                <category
5022-                    android:name="android.intent.category.DEFAULT" />
5023-            </intent-filter>
5024-        </activity-alias>
5025-
5026-        <activity-alias
5027-            android:name="com.android.settings.ConfirmDeviceCredentialActivity"
5028:            android:exported="true"
5029-            android:targetActivity="com.android.settings.password.ConfirmDeviceCredentialActivity" />
5030-
5031-        <activity
5032-            android:theme="@ref/0x1030010"
5033-            android:name="com.android.settings.password.ConfirmDeviceCredentialActivity$InternalActivity"
5034-            android:permission="android.permission.MANAGE_USERS"
5035:            android:exported="false"
5036-            android:taskAffinity="com.android.settings.workmode">
5037-
5038-            <intent-filter
5039-                android:priority="1">
5040-
5041-                <action
5042-                    android:name="android.app.action.CONFIRM_DEVICE_CREDENTIAL_WITH_USER" />
5043-
5044-                <category
5045-                    android:name="android.intent.category.DEFAULT" />
5046-            </intent-filter>
5047-        </activity>
--
5050-            android:theme="@ref/0x7f1402ca"
5051-            android:label="@ref/0x7f040bdc"
5052-            android:icon="@ref/0x7f02030c"
5053-            android:name="com.android.settings.SetupRedactionInterstitial"
5054-            android:enabled="false"
5055:            android:exported="true">
5056-
5057-            <intent-filter>
5058-
5059-                <action
5060-                    android:name="android.intent.action.MAIN" />
5061-
5062-                <category
5063-                    android:name="com.android.settings.suggested.category.LOCK_SCREEN_REDACTION" />
5064-            </intent-filter>
5065-
5066-            <meta-data
5067-                android:name="com.android.settings.require_user_type"
--
5084-            android:theme="@ref/0x7f14016c"
5085-            android:name="com.android.settings.notification.RedactionInterstitial" />
5086-
5087-        <activity
5088-            android:name="com.android.settings.notification.RedactionSettingsStandalone"
5089:            android:exported="true">
5090-
5091-            <intent-filter
5092-                android:priority="1">
5093-
5094-                <action
5095-                    android:name="android.settings.ACTION_APP_NOTIFICATION_REDACTION" />
5096-
5097-                <category
5098-                    android:name="android.intent.category.DEFAULT" />
5099-            </intent-filter>
5100-        </activity>
5101-
--
5109-            android:windowSoftInputMode="0x12" />
5110-
5111-        <activity
5112-            android:theme="@ref/0x7f140176"
5113-            android:name="com.android.settings.password.ForgotPasswordActivity"
5114:            android:exported="false" />
5115-
5116-        <activity
5117-            android:name="com.android.settings.biometrics.face.FaceEnrollParentalConsent"
5118:            android:exported="false"
5119-            android:screenOrientation="1" />
5120-
5121-        <activity
5122-            android:name="com.android.settings.biometrics.face.FaceEnrollIntroduction"
5123:            android:exported="true"
5124-            android:screenOrientation="1">
5125-
5126-            <intent-filter>
5127-
5128-                <action
5129-                    android:name="android.settings.FACE_ENROLL" />
5130-
5131-                <category
5132-                    android:name="android.intent.category.DEFAULT" />
5133-            </intent-filter>
5134-        </activity>
5135-
5136-        <activity
5137-            android:name="com.android.settings.biometrics.face.FaceEnrollIntroductionInternal"
5138:            android:exported="false"
5139-            android:taskAffinity="com.android.settings.root"
5140-            android:screenOrientation="1" />
5141-
5142-        <activity
5143-            android:name="com.android.settings.biometrics.face.FaceEnrollEducation"
5144:            android:exported="false"
5145-            android:screenOrientation="1" />
5146-
5147-        <activity
5148-            android:name="com.android.settings.biometrics.face.FaceEnrollEnrolling"
5149:            android:exported="false"
5150-            android:screenOrientation="1" />
5151-
5152-        <activity
5153-            android:name="com.android.settings.biometrics.face.FaceEnrollFinish"
5154:            android:exported="false"
5155-            android:screenOrientation="1" />
5156-
5157-        <activity
5158-            android:name="com.android.settings.biometrics.BiometricHandoffActivity"
5159:            android:exported="false" />
5160-
5161-        <activity
5162-            android:theme="@ref/0x7f14016c"
5163-            android:name="com.android.settings.biometrics.BiometricEnrollActivity$InternalActivity"
5164:            android:exported="false" />
5165-
5166-        <activity
5167-            android:theme="@ref/0x7f14016c"
5168-            android:name="com.android.settings.biometrics.BiometricEnrollActivity"
5169:            android:exported="true"
5170-            android:configChanges="0x1db0">
5171-
5172-            <intent-filter>
5173-
5174-                <action
5175-                    android:name="android.settings.BIOMETRIC_ENROLL" />
5176-
5177-                <category
5178-                    android:name="android.intent.category.BROWSABLE" />
5179-
5180-                <category
5181-                    android:name="android.intent.category.DEFAULT" />
5182-            </intent-filter>
5183-        </activity>
5184-
5185-        <activity
5186-            android:name="com.android.settings.biometrics.fingerprint.FingerprintSettings"
5187:            android:exported="false"
5188-            android:taskAffinity="com.android.settings.root" />
5189-
5190-        <activity
5191-            android:name="com.android.settings.biometrics.fingerprint.FingerprintEnrollFindSensor"
5192:            android:exported="false" />
5193-
5194-        <activity
5195-            android:name="com.android.settings.biometrics.fingerprint.FingerprintEnrollEnrolling"
5196:            android:exported="false" />
5197-
5198-        <activity
5199-            android:name="com.android.settings.biometrics.fingerprint.FingerprintEnrollFinish"
5200:            android:exported="false" />
5201-
5202-        <activity
5203-            android:name="com.android.settings.biometrics.fingerprint.FingerprintEnrollParentalConsent"
5204:            android:exported="false" />
5205-
5206-        <activity
5207-            android:theme="@ref/0x7f14016c"
5208-            android:name="com.android.settings.biometrics.fingerprint.FingerprintEnrollIntroduction"
5209:            android:exported="true">
5210-
5211-            <intent-filter>
5212-
5213-                <action
5214-                    android:name="android.settings.FINGERPRINT_ENROLL" />
5215-
5216-                <category
5217-                    android:name="android.intent.category.BROWSABLE" />
5218-
5219-                <category
5220-                    android:name="android.intent.category.DEFAULT" />
5221-            </intent-filter>
--
5223-
5224-        <activity
5225-            android:theme="@ref/0x7f14016c"
5226-            android:name="com.android.settings.biometrics2.ui.view.FingerprintEnrollmentActivity"
5227-            android:permission="android.permission.MANAGE_FINGERPRINT"
5228:            android:exported="true" />
5229-
5230-        <activity
5231-            android:theme="@ref/0x7f14016c"
5232-            android:name="com.android.settings.biometrics.fingerprint.FingerprintEnrollIntroductionInternal"
5233:            android:exported="false"
5234-            android:taskAffinity="com.android.settings.root" />
5235-
5236-        <activity
5237-            android:name="com.android.settings.biometrics.fingerprint.SetupFingerprintEnrollFindSensor"
5238:            android:exported="false" />
5239-
5240-        <activity
5241-            android:name="com.android.settings.biometrics.fingerprint.SetupFingerprintEnrollEnrolling"
5242:            android:exported="false" />
5243-
5244-        <activity
5245-            android:name="com.android.settings.biometrics.fingerprint.SetupFingerprintEnrollFinish"
5246:            android:exported="false" />
5247-
5248-        <activity
5249-            android:theme="@ref/0x7f14016c"
5250-            android:name="com.android.settings.biometrics.fingerprint.SetupFingerprintEnrollIntroduction"
5251-            android:permission="android.permission.MANAGE_FINGERPRINT"
5252:            android:exported="true">
5253-
5254-            <intent-filter>
5255-
5256-                <action
5257-                    android:name="android.settings.FINGERPRINT_SETUP" />
5258-
5259-                <category
5260-                    android:name="android.intent.category.DEFAULT" />
5261-            </intent-filter>
5262-        </activity>
5263-
5264-        <activity
5265-            android:theme="@ref/0x7f14016c"
5266-            android:icon="@ref/0x7f020310"
5267-            android:name="com.android.settings.biometrics.fingerprint.FingerprintSuggestionActivity"
5268-            android:permission="android.permission.MANAGE_FINGERPRINT"
5269:            android:exported="true">
5270-
5271-            <meta-data
5272-                android:name="com.android.settings.require_feature"
5273-                android:value="android.hardware.fingerprint" />
5274-
5275-            <meta-data
5276-                android:name="com.android.settings.title"
5277-                android:resource="@ref/0x7f041392" />
5278-
5279-            <meta-data
5280-                android:name="com.android.settings.summary"
5281-                android:resource="@ref/0x7f041393" />
5282-        </activity>
5283-
5284-        <activity-alias
5285-            android:name="com.android.settings.SetupFingerprintSuggestionActivity"
5286-            android:enabled="false"
5287:            android:exported="true"
5288-            android:targetActivity="com.android.settings.biometrics.fingerprint.FingerprintSuggestionActivity">
5289-
5290-            <intent-filter>
5291-
5292-                <action
5293-                    android:name="android.intent.action.MAIN" />
5294-
5295-                <category
5296-                    android:name="com.android.settings.suggested.category.FINGERPRINT_ENROLL" />
5297-            </intent-filter>
5298-
5299-            <meta-data
--
5313-                android:value="true" />
5314-        </activity-alias>
5315-
5316-        <activity
5317-            android:name="com.android.settings.biometrics.activeunlock.ActiveUnlockRequireBiometricSetup"
5318:            android:exported="false" />
5319-
5320-        <activity
5321-            android:theme="@ref/0x7f14016c"
5322-            android:name="com.android.settings.password.ConfirmLockPattern$InternalActivity"
5323:            android:exported="false" />
5324-
5325-        <activity
5326-            android:theme="@ref/0x7f14016c"
5327-            android:name="com.android.settings.password.ConfirmLockPassword$InternalActivity"
5328:            android:exported="false"
5329-            android:windowSoftInputMode="0x10" />
5330-
5331-        <activity
5332-            android:theme="@ref/0x7f14016c"
5333-            android:label="@ref/0x7f040c0c"
5334-            android:name="com.android.settings.password.SetupChooseLockGeneric"
5335:            android:exported="true">
5336-
5337-            <intent-filter
5338-                android:priority="1">
5339-
5340-                <action
5341-                    android:name="com.android.settings.SETUP_LOCK_SCREEN" />
5342-
5343-                <category
5344-                    android:name="android.intent.category.DEFAULT" />
5345-            </intent-filter>
5346-        </activity>
5347-
5348-        <activity
5349-            android:name="com.android.settings.password.SetupChooseLockGeneric$InternalActivity"
5350:            android:exported="false"
5351-            android:excludeFromRecents="true" />
5352-
5353-        <activity
5354-            android:label="@ref/0x7f040c1a"
5355-            android:name="com.android.settings.password.ChooseLockGeneric"
5356:            android:exported="false"
5357-            android:excludeFromRecents="true" />
5358-
5359-        <activity
5360-            android:theme="@ref/0x1030055"
5361-            android:name="com.android.settings.password.SetNewPasswordActivity"
5362:            android:exported="true"
5363-            android:excludeFromRecents="true">
5364-
5365-            <intent-filter
5366-                android:priority="1">
5367-
5368-                <action
5369-                    android:name="android.app.action.SET_NEW_PASSWORD" />
5370-
5371-                <action
5372-                    android:name="android.app.action.SET_NEW_PARENT_PROFILE_PASSWORD" />
5373-
5374-                <category
--
5381-        </activity>
5382-
5383-        <activity
5384-            android:icon="@ref/0x7f020312"
5385-            android:name="com.android.settings.password.ScreenLockSuggestionActivity"
5386:            android:exported="false">
5387-
5388-            <intent-filter
5389-                android:priority="1">
5390-
5391-                <action
5392-                    android:name="android.intent.action.MAIN" />
5393-
5394-                <category
5395-                    android:name="com.android.settings.suggested.category.FIRST_IMPRESSION" />
5396-            </intent-filter>
5397-
5398-            <meta-data
--
5413-        </activity>
5414-
5415-        <activity
5416-            android:icon="@ref/0x7f020310"
5417-            android:name="com.android.settings.biometrics.fingerprint.FingerprintEnrollSuggestionActivity"
5418:            android:exported="true">
5419-
5420-            <intent-filter
5421-                android:priority="2">
5422-
5423-                <action
5424-                    android:name="android.intent.action.MAIN" />
5425-
5426-                <category
5427-                    android:name="com.android.settings.suggested.category.FIRST_IMPRESSION" />
5428-            </intent-filter>
5429-
5430-            <meta-data
--
5449-        </activity>
5450-
5451-        <activity
5452-            android:label="@ref/0x7f040c1a"
5453-            android:name="com.android.settings.password.ChooseLockGeneric$InternalActivity"
5454:            android:exported="false"
5455-            android:excludeFromRecents="true" />
5456-
5457-        <activity
5458-            android:theme="@ref/0x7f14016c"
5459-            android:name="com.android.settings.password.SetupChooseLockPattern"
5460:            android:exported="false" />
5461-
5462-        <activity
5463-            android:theme="@ref/0x7f14016c"
5464-            android:name="com.android.settings.password.ChooseLockPattern"
5465:            android:exported="false" />
5466-
5467-        <activity
5468-            android:theme="@ref/0x7f14016c"
5469-            android:name="com.android.settings.password.SetupChooseLockPassword"
5470:            android:exported="false"
5471-            android:windowSoftInputMode="0x14" />
5472-
5473-        <activity
5474-            android:theme="@ref/0x7f14016c"
5475-            android:name="com.android.settings.password.ChooseLockPassword"
5476:            android:exported="false"
5477-            android:windowSoftInputMode="0x14" />
5478-
5479-        <activity
5480-            android:label="@ref/0x7f04133c"
5481-            android:icon="@ref/0x7f020235"
5482-            android:name="com.android.settings.Settings$StorageDashboardActivity"
5483:            android:exported="true">
5484-
5485-            <intent-filter
5486-                android:priority="1">
5487-
5488-                <action
5489-                    android:name="android.settings.INTERNAL_STORAGE_SETTINGS" />
5490-
5491-                <action
5492-                    android:name="android.settings.MEMORY_CARD_SETTINGS" />
5493-
5494-                <category
5495-                    android:name="android.intent.category.BROWSABLE" />
--
5521-                android:value="true" />
5522-        </activity>
5523-
5524-        <activity
5525-            android:label="@ref/0x7f04133e"
5526:            android:name="com.android.settings.Settings$PublicVolumeSettingsActivity"
5527:            android:exported="true">
5528-
5529-            <intent-filter>
5530-
5531-                <action
5532-                    android:name="android.provider.action.DOCUMENT_ROOT_SETTINGS" />
5533-
5534-                <category
5535-                    android:name="android.intent.category.DEFAULT" />
5536-
5537-                <data
5538-                    android:mimeType="vnd.android.document/root"
5539-                    android:scheme="content"
--
5551-
5552-        <activity
5553-            android:label="@ref/0x7f04133e"
5554-            android:name="com.android.settings.Settings$PrivateVolumeForgetActivity"
5555-            android:permission="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"
5556:            android:exported="true">
5557-
5558-            <meta-data
5559-                android:name="com.android.settings.FRAGMENT_CLASS"
5560-                android:value="com.android.settings.deviceinfo.PrivateVolumeForget" />
5561-
5562-            <meta-data
5563-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
5564-                android:value="@ref/0x7f040d45" />
5565-        </activity>
5566-
5567-        <activity
5568-            android:theme="@ref/0x7f14016c"
5569-            android:name="com.android.settings.deviceinfo.StorageWizardInit"
5570-            android:permission="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"
5571:            android:exported="true" />
5572-
5573-        <activity
5574-            android:theme="@ref/0x7f14016c"
5575-            android:name="com.android.settings.deviceinfo.StorageWizardFormatProgress"
5576:            android:exported="false" />
5577-
5578-        <activity
5579-            android:theme="@ref/0x7f14016c"
5580-            android:name="com.android.settings.deviceinfo.StorageWizardFormatSlow"
5581:            android:exported="false" />
5582-
5583-        <activity
5584-            android:theme="@ref/0x7f14016c"
5585-            android:name="com.android.settings.deviceinfo.StorageWizardMigrateConfirm"
5586:            android:exported="false" />
5587-
5588-        <activity
5589-            android:theme="@ref/0x7f14016c"
5590-            android:name="com.android.settings.deviceinfo.StorageWizardMigrateProgress"
5591-            android:permission="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"
5592:            android:exported="true" />
5593-
5594-        <activity
5595-            android:theme="@ref/0x7f14016c"
5596-            android:name="com.android.settings.deviceinfo.StorageWizardReady"
5597-            android:permission="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"
5598:            android:exported="true" />
5599-
5600-        <activity
5601-            android:theme="@ref/0x7f14016c"
5602-            android:name="com.android.settings.deviceinfo.StorageWizardMoveConfirm"
5603:            android:exported="false" />
5604-
5605-        <activity
5606-            android:theme="@ref/0x7f14016c"
5607-            android:name="com.android.settings.deviceinfo.StorageWizardMoveProgress"
5608-            android:permission="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"
5609:            android:exported="true" />
5610-
5611-        <receiver
5612-            android:name="com.android.settings.deviceinfo.StorageUnmountReceiver"
5613-            android:permission="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"
5614:            android:exported="true" />
5615-
5616-        <activity
5617-            android:label="@ref/0x7f040263"
5618-            android:name="com.android.settings.Settings$ApnEditorActivity"
5619:            android:exported="true"
5620-            android:configChanges="0x4a0">
5621-
5622-            <intent-filter>
5623-
5624-                <action
5625-                    android:name="android.intent.action.VIEW" />
5626-
5627-                <action
5628-                    android:name="android.intent.action.EDIT" />
5629-
5630-                <category
5631-                    android:name="android.intent.category.DEFAULT" />
--
5656-        </activity>
5657-
5658-        <activity
5659-            android:label="@ref/0x7f0407f2"
5660-            android:icon="@ref/0x7f0202cd"
5661:            android:name="com.android.settings.Settings$DevelopmentSettingsDashboardActivity"
5662-            android:enabled="false"
5663:            android:exported="true">
5664-
5665-            <intent-filter
5666-                android:priority="1">
5667-
5668-                <action
5669-                    android:name="android.settings.APPLICATION_DEVELOPMENT_SETTINGS" />
5670-
5671-                <action
5672-                    android:name="com.android.settings.APPLICATION_DEVELOPMENT_SETTINGS" />
5673-
5674-                <action
5675-                    android:name="android.service.quicksettings.action.QS_TILE_PREFERENCES" />
--
5719-        <activity
5720-            android:theme="@ref/0x7f14047d"
5721-            android:label="@ref/0x7f0407f2"
5722-            android:icon="@ref/0x7f0202cd"
5723-            android:name="com.android.settings.development.DevelopmentSettingsDisabledActivity"
5724:            android:exported="true"
5725-            android:excludeFromRecents="true">
5726-
5727-            <intent-filter
5728-                android:priority="-1">
5729-
5730-                <action
5731-                    android:name="android.settings.APPLICATION_DEVELOPMENT_SETTINGS" />
5732-
5733-                <action
5734-                    android:name="com.android.settings.APPLICATION_DEVELOPMENT_SETTINGS" />
5735-
5736-                <category
--
5739-        </activity>
5740-
5741-        <activity
5742-            android:label="@ref/0x7f040fc6"
5743-            android:icon="@ref/0x7f0202e3"
5744:            android:name="com.android.settings.Settings$PrintSettingsActivity"
5745:            android:exported="true">
5746-
5747-            <intent-filter
5748-                android:priority="1">
5749-
5750-                <action
5751-                    android:name="android.settings.ACTION_PRINT_SETTINGS" />
5752-
5753-                <category
5754-                    android:name="android.intent.category.BROWSABLE" />
5755-
5756-                <category
5757-                    android:name="android.intent.category.DEFAULT" />
--
5778-                android:value="@ref/0x7f040d3b" />
5779-        </activity>
5780-
5781-        <activity
5782-            android:label="@ref/0x7f040fbe"
5783:            android:name="com.android.settings.Settings$PrintJobSettingsActivity"
5784:            android:exported="true">
5785-
5786-            <intent-filter
5787-                android:priority="1">
5788-
5789-                <action
5790-                    android:name="android.settings.ACTION_PRINT_SETTINGS" />
5791-
5792-                <category
5793-                    android:name="android.intent.category.DEFAULT" />
5794-
5795-                <data
5796-                    android:scheme="printjob"
--
5815-
5816-        <activity
5817-            android:theme="@ref/0x1030132"
5818-            android:label="Select DSU Package"
5819-            android:name="com.android.settings.development.DSULoader"
5820:            android:exported="true">
5821-
5822-            <intent-filter>
5823-
5824-                <action
5825-                    android:name="android.settings.development.START_DSU_LOADER" />
5826-
5827-                <category
5828-                    android:name="android.intent.category.DEFAULT" />
5829-            </intent-filter>
5830-        </activity>
5831-
5832-        <activity
--
5852-        </activity>
5853-
5854-        <activity-alias
5855-            android:theme="@ref/0x10302d2"
5856-            android:name="com.android.settings.WebViewImplementation"
5857:            android:exported="true"
5858-            android:excludeFromRecents="true"
5859-            android:targetActivity="com.android.settings.Settings$WebViewAppPickerActivity">
5860-
5861-            <intent-filter>
5862-
5863-                <action
5864-                    android:name="android.settings.WEBVIEW_SETTINGS" />
5865-
5866-                <category
5867-                    android:name="android.intent.category.DEFAULT" />
5868-            </intent-filter>
5869-
--
5881-        </activity-alias>
5882-
5883-        <activity
5884-            android:label="@ref/0x7f04054c"
5885-            android:name="com.android.settings.Settings$BugReportHandlerPickerActivity"
5886:            android:exported="true"
5887-            android:excludeFromRecents="true">
5888-
5889-            <intent-filter>
5890-
5891-                <action
5892-                    android:name="android.settings.BUGREPORT_HANDLER_SETTINGS" />
5893-
5894-                <category
5895-                    android:name="android.intent.category.DEFAULT" />
5896-            </intent-filter>
5897-
5898-            <meta-data
--
5910-
5911-        <activity
5912-            android:theme="@ref/0x7f140394"
5913-            android:name="com.android.settings.bluetooth.BluetoothPairingDialog"
5914-            android:permission="android.permission.BLUETOOTH_PRIVILEGED"
5915:            android:exported="true"
5916-            android:taskAffinity=".bluetooth.BluetoothPairingDialog"
5917-            android:excludeFromRecents="true"
5918-            android:windowSoftInputMode="0x14">
5919-
5920-            <intent-filter
5921-                android:priority="1">
5922-
5923-                <action
5924-                    android:name="android.bluetooth.device.action.PAIRING_REQUEST" />
5925-
5926-                <category
5927-                    android:name="android.intent.category.DEFAULT" />
--
5930-
5931-        <activity
5932-            android:theme="@ref/0x7f1403af"
5933-            android:name="com.android.settings.bluetooth.RequestPermissionActivity"
5934-            android:permission="android.permission.BLUETOOTH_CONNECT"
5935:            android:exported="true"
5936-            android:excludeFromRecents="true">
5937-
5938-            <intent-filter
5939-                android:priority="1">
5940-
5941-                <action
5942-                    android:name="android.bluetooth.adapter.action.REQUEST_DISCOVERABLE" />
5943-
5944-                <action
5945-                    android:name="android.bluetooth.adapter.action.REQUEST_ENABLE" />
5946-
5947-                <action
--
5953-        </activity>
5954-
5955-        <activity
5956-            android:theme="@ref/0x7f14047d"
5957-            android:name="com.android.settings.wifi.WifiScanModeActivity"
5958:            android:exported="true"
5959-            android:excludeFromRecents="true">
5960-
5961-            <intent-filter
5962-                android:priority="1">
5963-
5964-                <action
5965-                    android:name="android.net.wifi.action.REQUEST_SCAN_ALWAYS_AVAILABLE" />
5966-
5967-                <category
5968-                    android:name="android.intent.category.DEFAULT" />
5969-            </intent-filter>
5970-        </activity>
5971-
5972-        <activity
5973-            android:name="com.android.settings.Settings$UsbDetailsActivity"
5974-            android:permission="android.permission.MANAGE_USB"
5975:            android:exported="true"
5976-            android:excludeFromRecents="true">
5977-
5978-            <meta-data
5979-                android:name="com.android.settings.FRAGMENT_CLASS"
5980-                android:value="com.android.settings.connecteddevice.usb.UsbDetailsFragment" />
5981-
5982-            <meta-data
5983-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
5984-                android:value="@ref/0x7f040d3b" />
5985-        </activity>
5986-
5987-        <activity
5988-            android:theme="@ref/0x7f140394"
5989-            android:name="com.android.settings.RemoteBugreportActivity"
5990-            android:permission="android.permission.DUMP"
5991:            android:exported="true"
5992-            android:excludeFromRecents="true">
5993-
5994-            <intent-filter>
5995-
5996-                <action
5997-                    android:name="android.settings.SHOW_REMOTE_BUGREPORT_DIALOG" />
5998-
5999-                <category
6000-                    android:name="android.intent.category.DEFAULT" />
6001-            </intent-filter>
6002-        </activity>
6003-
6004-        <service
6005-            android:name="com.android.settings.bluetooth.BluetoothPairingService" />
6006-
6007-        <receiver
6008-            android:name="com.android.settings.bluetooth.BluetoothPairingRequest"
6009:            android:exported="true">
6010-
6011-            <intent-filter>
6012-
6013-                <action
6014-                    android:name="android.bluetooth.device.action.PAIRING_REQUEST" />
6015-
6016-                <action
6017-                    android:name="android.bluetooth.action.CSIS_SET_MEMBER_AVAILABLE" />
6018-            </intent-filter>
6019-        </receiver>
6020-
6021-        <receiver
6022-            android:name="com.android.settings.bluetooth.BluetoothPermissionRequest"
6023-            android:permission="android.permission.BLUETOOTH_CONNECT"
6024:            android:exported="true">
6025-
6026-            <intent-filter>
6027-
6028-                <action
6029-                    android:name="android.bluetooth.device.action.CONNECTION_ACCESS_REQUEST" />
6030-
6031-                <action
6032-                    android:name="android.bluetooth.device.action.CONNECTION_ACCESS_CANCEL" />
6033-            </intent-filter>
6034-        </receiver>
6035-
6036-        <activity
6037-            android:theme="@ref/0x10303dd"
6038-            android:label="@ref/0x7f04046e"
6039-            android:name="com.android.settings.bluetooth.BluetoothPermissionActivity"
6040-            android:permission="android.permission.BLUETOOTH_CONNECT"
6041:            android:exported="true"
6042-            android:excludeFromRecents="true">
6043-
6044-            <intent-filter
6045-                android:priority="1">
6046-
6047-                <action
6048-                    android:name="android.bluetooth.device.action.CONNECTION_ACCESS_REQUEST" />
6049-
6050-                <action
6051-                    android:name="android.bluetooth.device.action.CONNECTION_ACCESS_CANCEL" />
6052-
6053-                <category
--
6057-
6058-        <activity
6059-            android:theme="@ref/0x10303dd"
6060-            android:label="@ref/0x7f0401d8"
6061-            android:name="com.android.settings.ActivityPicker"
6062:            android:exported="true"
6063-            android:finishOnCloseSystemDialogs="true">
6064-
6065-            <intent-filter
6066-                android:priority="1">
6067-
6068-                <action
6069-                    android:name="android.intent.action.PICK_ACTIVITY" />
6070-
6071-                <category
6072-                    android:name="android.intent.category.DEFAULT" />
6073-            </intent-filter>
6074-        </activity>
6075-
6076-        <activity
6077-            android:label="@ref/0x7f040258"
6078:            android:name="com.android.settings.Settings$AndroidBeamSettingsActivity"
6079:            android:exported="true">
6080-
6081-            <intent-filter
6082-                android:priority="1">
6083-
6084-                <action
6085-                    android:name="android.settings.NFCSHARING_SETTINGS" />
6086-
6087-                <category
6088-                    android:name="android.intent.category.DEFAULT" />
6089-            </intent-filter>
6090-
6091-            <meta-data
--
6102-        </activity>
6103-
6104-        <activity
6105-            android:label="@ref/0x7f041659"
6106-            android:icon="@ref/0x7f0201d6"
6107:            android:name="com.android.settings.Settings$WifiDisplaySettingsActivity"
6108:            android:exported="true">
6109-
6110-            <intent-filter
6111-                android:priority="1">
6112-
6113-                <action
6114-                    android:name="android.settings.CAST_SETTINGS" />
6115-
6116-                <category
6117-                    android:name="android.intent.category.BROWSABLE" />
6118-
6119-                <category
6120-                    android:name="android.intent.category.DEFAULT" />
--
6129-                android:value="@ref/0x7f040d3b" />
6130-        </activity>
6131-
6132-        <activity
6133-            android:label="@ref/0x7f041401"
6134:            android:name="com.android.settings.Settings$TestingSettingsActivity">
6135-
6136-            <meta-data
6137-                android:name="com.android.settings.FRAGMENT_CLASS"
6138-                android:value="com.android.settings.TestingSettings" />
6139-        </activity>
6140-
6141-        <receiver
6142-            android:name="com.android.settings.TestingSettingsBroadcastReceiver"
6143:            android:exported="true">
6144-
6145-            <intent-filter>
6146-
6147-                <action
6148-                    android:name="android.telephony.action.SECRET_CODE" />
6149-
6150-                <data
6151-                    android:scheme="android_secret_code"
6152-                    android:host="4636" />
6153-            </intent-filter>
6154-        </receiver>
6155-
6156-        <activity
6157-            android:theme="@ref/0x10303dd"
6158-            android:label="@ref/0x7f0415fe"
6159-            android:name="com.android.settings.AppWidgetPickActivity"
6160:            android:exported="true"
6161-            android:finishOnCloseSystemDialogs="true">
6162-
6163-            <intent-filter
6164-                android:priority="1">
6165-
6166-                <action
6167-                    android:name="android.appwidget.action.APPWIDGET_PICK" />
6168-
6169-                <category
6170-                    android:name="android.intent.category.DEFAULT" />
6171-            </intent-filter>
6172-        </activity>
6173-
6174-        <activity
6175-            android:theme="@ref/0x10303dd"
6176-            android:name="com.android.settings.AllowBindAppWidgetActivity"
6177:            android:exported="true"
6178-            android:excludeFromRecents="true"
6179-            android:finishOnCloseSystemDialogs="true">
6180-
6181-            <intent-filter
6182-                android:priority="1">
6183-
6184-                <action
6185-                    android:name="android.appwidget.action.APPWIDGET_BIND" />
6186-
6187-                <category
6188-                    android:name="android.intent.category.DEFAULT" />
6189-            </intent-filter>
--
6191-
6192-        <activity
6193-            android:label="@ref/0x7f040f6f"
6194-            android:icon="@ref/0x7f02022a"
6195-            android:name="com.android.settings.Settings$PowerUsageSummaryActivity"
6196:            android:exported="true"
6197-            android:configChanges="0xd80">
6198-
6199-            <intent-filter
6200-                android:priority="1">
6201-
6202-                <action
6203-                    android:name="android.intent.action.POWER_USAGE_SUMMARY" />
6204-
6205-                <category
6206-                    android:name="android.intent.category.DEFAULT" />
6207-            </intent-filter>
6208-
--
6227-
6228-        <provider
6229-            android:name="com.android.settings.fuelgauge.batteryusage.BatteryUsageContentProvider"
6230-            android:permission="com.android.settings.BATTERY_DATA"
6231-            android:enabled="true"
6232:            android:exported="true"
6233-            android:authorities="com.android.settings.battery.usage.provider" />
6234-
6235-        <provider
6236-            android:name="com.android.settings.fuelgauge.batteryusage.bugreport.BugReportContentProvider"
6237:            android:exported="false"
6238-            android:authorities="com.android.settings.battery.usage.bugreport" />
6239-
6240-        <receiver
6241-            android:name="com.android.settings.fuelgauge.batteryusage.BatteryUsageBroadcastReceiver"
6242:            android:exported="true">
6243-
6244-            <intent-filter>
6245-
6246-                <action
6247-                    android:name="android.intent.action.BATTERY_LEVEL_CHANGED" />
6248-
6249-                <action
6250-                    android:name="com.android.settings.battery.action.CLEAR_BATTERY_CACHE_DATA" />
6251-
6252-                <action
6253-                    android:name="com.android.settings.battery.action.ACTION_BATTERY_PLUGGING" />
6254-
--
6257-            </intent-filter>
6258-        </receiver>
6259-
6260-        <receiver
6261-            android:name="com.android.settings.fuelgauge.batteryusage.BootBroadcastReceiver"
6262:            android:exported="true">
6263-
6264-            <intent-filter>
6265-
6266-                <action
6267-                    android:name="android.intent.action.BOOT_COMPLETED" />
6268-
6269-                <action
6270-                    android:name="com.google.android.setupwizard.SETUP_WIZARD_FINISHED" />
6271-
6272-                <action
6273-                    android:name="com.android.settings.battery.action.PERIODIC_JOB_RECHECK" />
6274-            </intent-filter>
6275-        </receiver>
6276-
6277-        <receiver
6278-            android:name="com.android.settings.fuelgauge.BatterySettingsMigrateChecker"
6279:            android:exported="true">
6280-
6281-            <intent-filter>
6282-
6283-                <action
6284-                    android:name="android.intent.action.BOOT_COMPLETED" />
6285-            </intent-filter>
6286-        </receiver>
6287-
6288-        <receiver
6289-            android:name="com.android.settings.fuelgauge.batteryusage.PeriodicJobReceiver"
6290:            android:exported="false">
6291-
6292-            <intent-filter>
6293-
6294-                <action
6295-                    android:name="com.android.settings.battery.action.PERIODIC_JOB_UPDATE" />
6296-            </intent-filter>
6297-        </receiver>
6298-
6299-        <activity
6300-            android:label="@ref/0x7f0403a7"
6301-            android:icon="@ref/0x7f02022a"
6302:            android:name="com.android.settings.Settings$BatterySaverSettingsActivity"
6303:            android:exported="true">
6304-
6305-            <intent-filter
6306-                android:priority="1">
6307-
6308-                <action
6309-                    android:name="android.settings.BATTERY_SAVER_SETTINGS" />
6310-
6311-                <category
6312-                    android:name="android.intent.category.BROWSABLE" />
6313-
6314-                <category
6315-                    android:name="android.intent.category.DEFAULT" />
--
6331-        <activity
6332-            android:theme="@ref/0x10303ea"
6333-            android:label="@ref/0x7f040f6f"
6334-            android:icon="@ref/0x7f02022a"
6335-            android:name="com.android.settings.fuelgauge.BatterySaverModeVoiceActivity"
6336:            android:exported="true">
6337-
6338-            <intent-filter>
6339-
6340-                <action
6341-                    android:name="android.settings.VOICE_CONTROL_BATTERY_SAVER_MODE" />
6342-
6343-                <category
6344-                    android:name="android.intent.category.DEFAULT" />
6345-
6346-                <category
6347-                    android:name="android.intent.category.VOICE" />
6348-            </intent-filter>
6349-        </activity>
6350-
6351-        <activity
6352-            android:label="@ref/0x7f0401ca"
6353:            android:name="com.android.settings.Settings$AccountSyncSettingsActivity"
6354:            android:exported="true">
6355-
6356-            <intent-filter
6357-                android:priority="1">
6358-
6359-                <action
6360-                    android:name="android.settings.ACCOUNT_SYNC_SETTINGS" />
6361-
6362-                <category
6363-                    android:name="android.intent.category.DEFAULT" />
6364-            </intent-filter>
6365-
6366-            <meta-data
--
6376-                android:value="true" />
6377-        </activity>
6378-
6379-        <activity
6380-            android:label="@ref/0x7f040cc9"
6381:            android:name="com.android.settings.Settings$ManagedProfileSettingsActivity"
6382-            android:permission="android.permission.MANAGE_USERS"
6383:            android:exported="true">
6384-
6385-            <intent-filter
6386-                android:priority="1">
6387-
6388-                <action
6389-                    android:name="android.settings.MANAGED_PROFILE_SETTINGS" />
6390-
6391-                <category
6392-                    android:name="android.intent.category.DEFAULT" />
6393-            </intent-filter>
6394-
6395-            <meta-data
--
6402-        </activity>
6403-
6404-        <activity
6405-            android:label="@ref/0x7f040a00"
6406-            android:name="com.android.settings.accounts.AddAccountSettings"
6407:            android:exported="true"
6408-            android:configChanges="0x4a0">
6409-
6410-            <intent-filter
6411-                android:priority="1">
6412-
6413-                <action
6414-                    android:name="android.settings.ADD_ACCOUNT_SETTINGS" />
6415-
6416-                <category
6417-                    android:name="android.intent.category.BROWSABLE" />
6418-
6419-                <category
--
6442-        <activity
6443-            android:theme="@ref/0x7f140165"
6444-            android:label=""
6445-            android:name="com.android.settings.FallbackHome"
6446-            android:permission="android.permission.DEVICE_POWER"
6447:            android:exported="true"
6448-            android:taskAffinity="com.android.settings.FallbackHome"
6449-            android:excludeFromRecents="true"
6450-            android:configChanges="0x20">
6451-
6452-            <intent-filter
6453-                android:priority="-1000">
6454-
6455-                <action
6456-                    android:name="android.intent.action.MAIN" />
6457-
6458-                <category
6459-                    android:name="android.intent.category.HOME" />
--
6465-
6466-        <activity
6467-            android:label="@ref/0x7f040768"
6468-            android:icon="@ref/0x7f02022c"
6469-            android:name="com.android.settings.Settings$DataUsageSummaryActivity"
6470:            android:exported="true">
6471-
6472-            <intent-filter
6473-                android:priority="1">
6474-
6475-                <action
6476-                    android:name="android.settings.DATA_USAGE_SETTINGS" />
6477-
6478-                <category
6479-                    android:name="android.intent.category.BROWSABLE" />
6480-
6481-                <category
6482-                    android:name="android.intent.category.DEFAULT" />
--
6502-        </activity>
6503-
6504-        <activity
6505-            android:label="@ref/0x7f0405bc"
6506-            android:name="com.android.settings.Settings$MobileDataUsageListActivity"
6507:            android:exported="true">
6508-
6509-            <intent-filter
6510-                android:priority="1">
6511-
6512-                <action
6513-                    android:name="android.settings.MOBILE_DATA_USAGE" />
6514-
6515-                <category
6516-                    android:name="android.intent.category.DEFAULT" />
6517-            </intent-filter>
6518-
6519-            <meta-data
--
6526-        </activity>
6527-
6528-        <activity
6529-            android:label="@ref/0x7f040049"
6530-            android:icon="@ref/0x7f0202cf"
6531:            android:name="com.android.settings.Settings$DreamSettingsActivity"
6532:            android:exported="true">
6533-
6534-            <intent-filter
6535-                android:priority="1">
6536-
6537-                <action
6538-                    android:name="android.settings.DREAM_SETTINGS" />
6539-
6540-                <category
6541-                    android:name="android.intent.category.BROWSABLE" />
6542-
6543-                <category
6544-                    android:name="android.intent.category.DEFAULT" />
--
6558-        </activity>
6559-
6560-        <activity
6561-            android:label="@ref/0x7f040647"
6562-            android:icon="@ref/0x7f020186"
6563:            android:name="com.android.settings.Settings$CommunalSettingsActivity"
6564:            android:exported="true">
6565-
6566-            <intent-filter
6567-                android:priority="1">
6568-
6569-                <action
6570-                    android:name="android.settings.COMMUNAL_SETTINGS" />
6571-
6572-                <category
6573-                    android:name="android.intent.category.BROWSABLE" />
6574-
6575-                <category
6576-                    android:name="android.intent.category.DEFAULT" />
--
6590-        </activity>
6591-
6592-        <activity
6593-            android:label="@ref/0x7f041555"
6594-            android:icon="@ref/0x7f0202de"
6595:            android:name="com.android.settings.Settings$UserSettingsActivity"
6596:            android:exported="true">
6597-
6598-            <intent-filter
6599-                android:priority="1">
6600-
6601-                <action
6602-                    android:name="android.settings.USER_SETTINGS" />
6603-
6604-                <category
6605-                    android:name="android.intent.category.DEFAULT" />
6606-            </intent-filter>
6607-
6608-            <intent-filter>
--
6641-        </activity>
6642-
6643-        <activity
6644-            android:label="@ref/0x7f040e18"
6645-            android:icon="@ref/0x7f0202df"
6646:            android:name="com.android.settings.Settings$PaymentSettingsActivity"
6647:            android:exported="true">
6648-
6649-            <intent-filter
6650-                android:priority="1">
6651-
6652-                <action
6653-                    android:name="android.settings.NFC_PAYMENT_SETTINGS" />
6654-
6655-                <category
6656-                    android:name="android.intent.category.BROWSABLE" />
6657-
6658-                <category
6659-                    android:name="android.intent.category.DEFAULT" />
--
6683-
6684-        <activity
6685-            android:theme="@ref/0x10302d2"
6686-            android:label="@ref/0x7f040e17"
6687-            android:name="com.android.settings.nfc.PaymentDefaultDialog"
6688:            android:exported="true"
6689-            android:excludeFromRecents="true">
6690-
6691-            <intent-filter
6692-                android:priority="1">
6693-
6694-                <action
6695-                    android:name="android.nfc.cardemulation.action.ACTION_CHANGE_DEFAULT" />
6696-
6697-                <category
6698-                    android:name="android.intent.category.DEFAULT" />
6699-            </intent-filter>
6700-
--
6708-            android:name="com.android.settings.nfc.HowItWorks"
6709-            android:excludeFromRecents="true" />
6710-
6711-        <activity
6712-            android:label="@ref/0x7f040cbe"
6713:            android:name="com.android.settings.Settings$NotificationAccessSettingsActivity"
6714:            android:exported="true">
6715-
6716-            <intent-filter
6717-                android:priority="1">
6718-
6719-                <action
6720-                    android:name="android.settings.ACTION_NOTIFICATION_LISTENER_SETTINGS" />
6721-
6722-                <category
6723-                    android:name="android.intent.category.DEFAULT" />
6724-            </intent-filter>
6725-
6726-            <meta-data
--
6733-        </activity>
6734-
6735-        <activity
6736-            android:label="@ref/0x7f040cbe"
6737-            android:name="com.android.settings.Settings$NotificationAccessDetailsActivity"
6738:            android:exported="true">
6739-
6740-            <intent-filter
6741-                android:priority="1">
6742-
6743-                <action
6744-                    android:name="android.settings.NOTIFICATION_LISTENER_DETAIL_SETTINGS" />
6745-
6746-                <category
6747-                    android:name="android.intent.category.BROWSABLE" />
6748-
6749-                <category
6750-                    android:name="android.intent.category.DEFAULT" />
--
6759-                android:value="@ref/0x7f040d40" />
6760-        </activity>
6761-
6762-        <activity
6763-            android:label="@ref/0x7f040e7a"
6764:            android:name="com.android.settings.Settings$NotificationAssistantSettingsActivity"
6765:            android:exported="true">
6766-
6767-            <intent-filter
6768-                android:priority="1">
6769-
6770-                <action
6771-                    android:name="android.settings.NOTIFICATION_ASSISTANT_SETTINGS" />
6772-
6773-                <category
6774-                    android:name="android.intent.category.BROWSABLE" />
6775-
6776-                <category
6777-                    android:name="android.intent.category.DEFAULT" />
--
6786-                android:value="@ref/0x7f040d40" />
6787-        </activity>
6788-
6789-        <activity
6790-            android:label="@ref/0x7f0415e0"
6791:            android:name="com.android.settings.Settings$VrListenersSettingsActivity"
6792:            android:exported="true">
6793-
6794-            <intent-filter
6795-                android:priority="1">
6796-
6797-                <action
6798-                    android:name="android.settings.VR_LISTENER_SETTINGS" />
6799-
6800-                <category
6801-                    android:name="android.intent.category.DEFAULT" />
6802-            </intent-filter>
6803-
6804-            <meta-data
--
6810-                android:value="@ref/0x7f040d38" />
6811-        </activity>
6812-
6813-        <activity
6814-            android:label="@ref/0x7f040f2e"
6815:            android:name="com.android.settings.Settings$PictureInPictureSettingsActivity"
6816:            android:exported="true">
6817-
6818-            <intent-filter
6819-                android:priority="1">
6820-
6821-                <action
6822-                    android:name="android.settings.PICTURE_IN_PICTURE_SETTINGS" />
6823-
6824-                <category
6825-                    android:name="android.intent.category.DEFAULT" />
6826-            </intent-filter>
6827-
6828-            <intent-filter>
--
6843-                android:value="@ref/0x7f040d38" />
6844-        </activity>
6845-
6846-        <activity
6847-            android:label="@ref/0x7f040f2e"
6848:            android:name="com.android.settings.Settings$AppPictureInPictureSettingsActivity"
6849:            android:exported="true">
6850-
6851-            <intent-filter>
6852-
6853-                <action
6854-                    android:name="android.settings.PICTURE_IN_PICTURE_SETTINGS" />
6855-
6856-                <category
6857-                    android:name="android.intent.category.DEFAULT" />
6858-
6859-                <data
6860-                    android:scheme="package" />
6861-            </intent-filter>
--
6869-                android:value="@ref/0x7f040d38" />
6870-        </activity>
6871-
6872-        <activity
6873-            android:label="@ref/0x7f041497"
6874:            android:name="com.android.settings.Settings$TurnScreenOnSettingsActivity"
6875:            android:exported="true">
6876-
6877-            <intent-filter
6878-                android:priority="1">
6879-
6880-                <action
6881-                    android:name="android.settings.TURN_SCREEN_ON_SETTINGS" />
6882-
6883-                <category
6884-                    android:name="android.intent.category.DEFAULT" />
6885-            </intent-filter>
6886-
6887-            <intent-filter>
--
6902-                android:value="@ref/0x7f040d38" />
6903-        </activity>
6904-
6905-        <activity
6906-            android:label="@ref/0x7f041497"
6907:            android:name="com.android.settings.Settings$AppTurnScreenOnSettingsActivity"
6908:            android:exported="true">
6909-
6910-            <intent-filter
6911-                android:priority="1">
6912-
6913-                <action
6914-                    android:name="android.settings.TURN_SCREEN_ON_SETTINGS" />
6915-
6916-                <category
6917-                    android:name="android.intent.category.DEFAULT" />
6918-
6919-                <data
6920-                    android:scheme="package" />
--
6925-                android:value="com.android.settings.applications.specialaccess.turnscreenon.TurnScreenOnDetails" />
6926-        </activity>
6927-
6928-        <activity
6929-            android:label="@ref/0x7f040ac3"
6930:            android:name="com.android.settings.Settings$InteractAcrossProfilesSettingsActivity"
6931:            android:exported="true">
6932-
6933-            <intent-filter
6934-                android:priority="1">
6935-
6936-                <action
6937-                    android:name="android.settings.MANAGE_CROSS_PROFILE_ACCESS" />
6938-
6939-                <category
6940-                    android:name="android.intent.category.DEFAULT" />
6941-            </intent-filter>
6942-
6943-            <meta-data
--
6949-                android:value="@ref/0x7f040d38" />
6950-        </activity>
6951-
6952-        <activity
6953-            android:label="@ref/0x7f040ac3"
6954:            android:name="com.android.settings.Settings$AppInteractAcrossProfilesSettingsActivity"
6955:            android:exported="true">
6956-
6957-            <intent-filter>
6958-
6959-                <action
6960-                    android:name="android.settings.MANAGE_CROSS_PROFILE_ACCESS" />
6961-
6962-                <category
6963-                    android:name="android.intent.category.DEFAULT" />
6964-
6965-                <data
6966-                    android:scheme="package" />
6967-            </intent-filter>
--
6975-                android:value="@ref/0x7f040d38" />
6976-        </activity>
6977-
6978-        <activity
6979-            android:label="@ref/0x7f040cc2"
6980:            android:name="com.android.settings.Settings$ZenAccessDetailSettingsActivity"
6981:            android:exported="true"
6982-            android:excludeFromRecents="true">
6983-
6984-            <intent-filter>
6985-
6986-                <action
6987-                    android:name="android.settings.NOTIFICATION_POLICY_ACCESS_DETAIL_SETTINGS" />
6988-
6989-                <category
6990-                    android:name="android.intent.category.DEFAULT" />
6991-
6992-                <data
6993-                    android:scheme="package" />
--
7002-                android:value="@ref/0x7f040d40" />
7003-        </activity>
7004-
7005-        <activity
7006-            android:label="@ref/0x7f040cc2"
7007:            android:name="com.android.settings.Settings$ZenAccessSettingsActivity"
7008:            android:exported="true">
7009-
7010-            <intent-filter
7011-                android:priority="1">
7012-
7013-                <action
7014-                    android:name="android.settings.NOTIFICATION_POLICY_ACCESS_SETTINGS" />
7015-
7016-                <category
7017-                    android:name="android.intent.category.DEFAULT" />
7018-            </intent-filter>
7019-
7020-            <meta-data
--
7026-                android:value="@ref/0x7f040d40" />
7027-        </activity>
7028-
7029-        <activity
7030-            android:label="@ref/0x7f040692"
7031:            android:name="com.android.settings.Settings$ConfigureNotificationSettingsActivity"
7032:            android:exported="true">
7033-
7034-            <intent-filter
7035-                android:priority="1">
7036-
7037-                <action
7038-                    android:name="android.settings.NOTIFICATION_SETTINGS" />
7039-
7040-                <category
7041-                    android:name="android.intent.category.DEFAULT" />
7042-            </intent-filter>
7043-
7044-            <intent-filter
--
7064-                android:value="true" />
7065-        </activity>
7066-
7067-        <activity
7068-            android:label="@ref/0x7f041821"
7069:            android:name="com.android.settings.Settings$ConversationListSettingsActivity"
7070:            android:exported="true">
7071-
7072-            <intent-filter
7073-                android:priority="1">
7074-
7075-                <action
7076-                    android:name="android.settings.CONVERSATION_SETTINGS" />
7077-
7078-                <category
7079-                    android:name="android.intent.category.DEFAULT" />
7080-            </intent-filter>
7081-
7082-            <meta-data
--
7092-                android:value="true" />
7093-        </activity>
7094-
7095-        <activity
7096-            android:label="@ref/0x7f040544"
7097:            android:name="com.android.settings.Settings$AppBubbleNotificationSettingsActivity"
7098:            android:exported="true">
7099-
7100-            <intent-filter
7101-                android:priority="1">
7102-
7103-                <action
7104-                    android:name="android.settings.APP_NOTIFICATION_BUBBLE_SETTINGS" />
7105-
7106-                <category
7107-                    android:name="android.intent.category.DEFAULT" />
7108-            </intent-filter>
7109-
7110-            <meta-data
--
7117-        </activity>
7118-
7119-        <activity
7120-            android:label="@ref/0x7f040fa2"
7121-            android:name="com.android.settings.Settings$PremiumSmsAccessActivity"
7122:            android:exported="true">
7123-
7124-            <intent-filter>
7125-
7126-                <action
7127-                    android:name="android.settings.PREMIUM_SMS_SETTINGS" />
7128-
7129-                <category
7130-                    android:name="android.intent.category.DEFAULT" />
7131-
7132-                <data
7133-                    android:scheme="package" />
7134-            </intent-filter>
--
7143-        </activity>
7144-
7145-        <activity
7146-            android:label="@ref/0x7f0412da"
7147-            android:icon="@ref/0x7f020234"
7148:            android:name="com.android.settings.Settings$SoundSettingsActivity"
7149:            android:exported="true">
7150-
7151-            <intent-filter
7152-                android:priority="1">
7153-
7154-                <action
7155-                    android:name="com.android.settings.SOUND_SETTINGS" />
7156-
7157-                <action
7158-                    android:name="android.settings.SOUND_SETTINGS" />
7159-
7160-                <category
7161-                    android:name="android.intent.category.BROWSABLE" />
--
7192-
7193-        <activity
7194-            android:label="@ref/0x7f0402af"
7195-            android:icon="@ref/0x7f020280"
7196-            android:name="com.android.settings.Settings$NotificationAppListActivity"
7197:            android:exported="true">
7198-
7199-            <intent-filter
7200-                android:priority="1">
7201-
7202-                <action
7203-                    android:name="android.settings.ALL_APPS_NOTIFICATION_SETTINGS" />
7204-
7205-                <category
7206-                    android:name="android.intent.category.DEFAULT" />
7207-            </intent-filter>
7208-
7209-            <meta-data
--
7216-        </activity>
7217-
7218-        <activity
7219-            android:label="@ref/0x7f0405f2"
7220-            android:name="com.android.settings.Settings$ClonedAppsListActivity"
7221:            android:exported="true">
7222-
7223-            <intent-filter
7224-                android:priority="1">
7225-
7226-                <action
7227-                    android:name="android.settings.MANAGE_CLONED_APPS_SETTINGS" />
7228-
7229-                <category
7230-                    android:name="android.intent.category.DEFAULT" />
7231-            </intent-filter>
7232-
7233-            <meta-data
--
7237-
7238-        <activity
7239-            android:label="@ref/0x7f0402af"
7240-            android:icon="@ref/0x7f020280"
7241-            android:name="com.android.settings.Settings$NotificationReviewPermissionsActivity"
7242:            android:exported="false">
7243-
7244-            <intent-filter
7245-                android:priority="1">
7246-
7247-                <action
7248-                    android:name="android.settings.ALL_APPS_NOTIFICATION_SETTINGS_FOR_REVIEW" />
7249-
7250-                <category
7251-                    android:name="android.intent.category.DEFAULT" />
7252-            </intent-filter>
7253-
7254-            <meta-data
--
7259-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
7260-                android:value="@ref/0x7f040d40" />
7261-        </activity>
7262-
7263-        <activity
7264:            android:name="com.android.settings.Settings$AppNotificationSettingsActivity"
7265:            android:exported="true">
7266-
7267-            <intent-filter
7268-                android:priority="1">
7269-
7270-                <action
7271-                    android:name="android.settings.APP_NOTIFICATION_SETTINGS" />
7272-
7273-                <category
7274-                    android:name="android.intent.category.DEFAULT" />
7275-            </intent-filter>
7276-
7277-            <meta-data
--
7285-
7286-        <activity
7287-            android:theme="@ref/0x7f140402"
7288-            android:label="@ref/0x7f040e85"
7289-            android:name="com.android.settings.notification.app.ChannelPanelActivity"
7290:            android:exported="true"
7291-            android:excludeFromRecents="true"
7292-            android:configChanges="0x420">
7293-
7294-            <intent-filter
7295-                android:priority="1">
7296-
7297-                <action
7298-                    android:name="android.settings.CHANNEL_NOTIFICATION_SETTINGS" />
7299-
7300-                <category
7301-                    android:name="android.intent.category.DEFAULT" />
7302-            </intent-filter>
--
7312-
7313-        <activity
7314-            android:label="@ref/0x7f040cd7"
7315-            android:name="com.android.settings.ManualDisplayActivity"
7316-            android:enabled="@ref/0x7f080044"
7317:            android:exported="true">
7318-
7319-            <intent-filter>
7320-
7321-                <action
7322-                    android:name="android.settings.SHOW_MANUAL" />
7323-
7324-                <category
7325-                    android:name="android.intent.category.DEFAULT" />
7326-            </intent-filter>
7327-
7328-            <meta-data
7329-                android:name="com.android.settings.PRIMARY_PROFILE_CONTROLLED"
--
7332-
7333-        <activity
7334-            android:label="@ref/0x7f041047"
7335-            android:name="com.android.settings.RegulatoryInfoDisplayActivity"
7336-            android:enabled="@ref/0x7f08004e"
7337:            android:exported="true">
7338-
7339-            <intent-filter>
7340-
7341-                <action
7342-                    android:name="android.settings.SHOW_REGULATORY_INFO" />
7343-
7344-                <category
7345-                    android:name="android.intent.category.BROWSABLE" />
7346-
7347-                <category
7348-                    android:name="android.intent.category.DEFAULT" />
7349-            </intent-filter>
--
7358-            android:name="com.android.settings.notification.NotificationAccessConfirmationActivity"
7359-            android:taskAffinity=".notification.NotificationAccessConfirmationActivity" />
7360-
7361-        <receiver
7362-            android:name="com.android.settingslib.bluetooth.BluetoothDiscoverableTimeoutReceiver"
7363:            android:exported="true">
7364-
7365-            <intent-filter>
7366-
7367-                <action
7368-                    android:name="android.bluetooth.intent.DISCOVERABLE_TIMEOUT" />
7369-            </intent-filter>
7370-        </receiver>
7371-
7372-        <receiver
7373-            android:name="com.android.settings.users.ProfileUpdateReceiver"
7374:            android:exported="true">
7375-
7376-            <intent-filter>
7377-
7378-                <action
7379-                    android:name="android.provider.Contacts.PROFILE_CHANGED" />
7380-            </intent-filter>
7381-        </receiver>
7382-
7383-        <receiver
7384-            android:name="com.android.settings.sim.SimSelectNotification"
7385:            android:exported="true">
7386-
7387-            <intent-filter>
7388-
7389-                <action
7390-                    android:name="android.telephony.action.PRIMARY_SUBSCRIPTION_LIST_CHANGED" />
7391-
7392-                <action
7393-                    android:name="android.settings.ENABLE_MMS_DATA_REQUEST" />
7394-            </intent-filter>
7395-        </receiver>
7396-
7397-        <provider
7398-            android:name="androidx.core.content.FileProvider"
7399:            android:exported="false"
7400-            android:authorities="com.android.settings.files"
7401-            android:grantUriPermissions="true">
7402-
7403-            <meta-data
7404-                android:name="android.support.FILE_PROVIDER_PATHS"
7405-                android:resource="@ref/0x7f160078" />
7406-        </provider>
7407-
7408-        <provider
7409-            android:name="com.android.settings.deviceinfo.legal.ModuleLicenseProvider"
7410:            android:exported="false"
7411-            android:authorities="com.android.settings.module_licenses"
7412-            android:grantUriPermissions="true" />
7413-
7414-        <provider
7415-            android:name="com.android.settings.emergency.EmergencyActionContentProvider"
7416-            android:permission="android.permission.CALL_PRIVILEGED"
7417:            android:exported="true"
7418-            android:authorities="com.android.settings.emergency" />
7419-
7420-        <activity
7421-            android:theme="@ref/0x10302d2"
7422-            android:name="com.android.settings.wifi.RequestToggleWiFiActivity"
7423-            android:permission="android.permission.CHANGE_WIFI_STATE"
7424:            android:exported="true"
7425-            android:excludeFromRecents="true">
7426-
7427-            <intent-filter>
7428-
7429-                <action
7430-                    android:name="android.net.wifi.action.REQUEST_ENABLE" />
7431-
7432-                <action
7433-                    android:name="android.net.wifi.action.REQUEST_DISABLE" />
7434-
7435-                <category
7436-                    android:name="android.intent.category.DEFAULT" />
--
7440-        <activity
7441-            android:theme="@ref/0x7f14047d"
7442-            android:label=""
7443-            android:name="com.android.settings.wifi.WifiDialogActivity"
7444-            android:permission="android.permission.CHANGE_WIFI_STATE"
7445:            android:exported="true"
7446-            android:excludeFromRecents="true"
7447-            android:configChanges="0xdb0"
7448-            android:documentLaunchMode="2">
7449-
7450-            <intent-filter>
7451-
7452-                <action
7453-                    android:name="com.android.settings.WIFI_DIALOG" />
7454-
7455-                <category
7456-                    android:name="android.intent.category.DEFAULT" />
7457-            </intent-filter>
--
7459-
7460-        <activity
7461-            android:theme="@ref/0x7f140394"
7462-            android:name="com.android.settings.wifi.NetworkRequestDialogActivity"
7463-            android:permission="android.permission.NETWORK_SETTINGS"
7464:            android:exported="true"
7465-            android:taskAffinity=".wifi.NetworkRequestDialogActivity"
7466-            android:excludeFromRecents="true"
7467-            android:launchMode="1">
7468-
7469-            <intent-filter>
7470-
7471-                <action
7472-                    android:name="com.android.settings.wifi.action.NETWORK_REQUEST" />
7473-
7474-                <category
7475-                    android:name="android.intent.category.DEFAULT" />
7476-            </intent-filter>
7477-        </activity>
7478-
7479-        <receiver
7480-            android:name="com.android.settings.wifi.slice.ConnectToWifiHandler"
7481:            android:exported="false" />
7482-
7483-        <activity
7484-            android:theme="@ref/0x7f140397"
7485-            android:label="@ref/0x7f0412ab"
7486-            android:name="com.android.settings.sim.SimDialogActivity"
7487:            android:exported="true"
7488-            android:excludeFromRecents="true"
7489-            android:launchMode="1">
7490-
7491-            <intent-filter>
7492-
7493-                <action
7494-                    android:name="android.intent.action.MAIN" />
7495-            </intent-filter>
7496-        </activity>
7497-
7498-        <activity
7499-            android:theme="@ref/0x1030055"
7500-            android:label="@ref/0x7f040f50"
7501-            android:name="com.android.settings.flashlight.FlashlightHandleActivity"
7502:            android:exported="true"
7503-            android:excludeFromRecents="true" />
7504-
7505-        <activity
7506-            android:label="@ref/0x7f041627"
7507:            android:name="com.android.settings.Settings$WifiCallingSettingsActivity"
7508:            android:exported="true"
7509-            android:configChanges="0xdb0">
7510-
7511-            <intent-filter>
7512-
7513-                <action
7514-                    android:name="android.intent.action.MAIN" />
7515-
7516-                <action
7517-                    android:name="android.settings.WIFI_CALLING_SETTINGS" />
7518-
7519-                <category
7520-                    android:name="android.intent.category.DEFAULT" />
--
7538-
7539-        <activity
7540-            android:label="@ref/0x7f041627"
7541-            android:icon="@ref/0x7f020314"
7542-            android:name="com.android.settings.wifi.calling.WifiCallingSuggestionActivity"
7543:            android:exported="true">
7544-
7545-            <intent-filter>
7546-
7547-                <action
7548-                    android:name="android.intent.action.MAIN" />
7549-
7550-                <category
7551-                    android:name="com.android.settings.suggested.category.FIRST_IMPRESSION" />
7552-            </intent-filter>
7553-
7554-            <meta-data
7555-                android:name="com.android.settings.FRAGMENT_CLASS"
--
7573-        </activity>
7574-
7575-        <provider
7576-            android:name="com.android.settings.search.SettingsSearchIndexablesProvider"
7577-            android:permission="android.permission.READ_SEARCH_INDEXABLES"
7578:            android:exported="true"
7579-            android:multiprocess="false"
7580-            android:authorities="com.android.settings"
7581-            android:grantUriPermissions="true">
7582-
7583-            <intent-filter>
7584-
7585-                <action
7586-                    android:name="android.content.action.SEARCH_INDEXABLES_PROVIDER" />
7587-            </intent-filter>
7588-        </provider>
7589-
7590-        <provider
7591-            android:name="com.android.settings.dashboard.suggestions.SuggestionStateProvider"
7592:            android:exported="true"
7593-            android:authorities="com.android.settings.suggestions.status">
7594-
7595-            <intent-filter>
7596-
7597-                <action
7598-                    android:name="com.android.settings.action.SUGGESTION_STATE_PROVIDER" />
7599-            </intent-filter>
7600-        </provider>
7601-
7602-        <activity
7603-            android:label="@ref/0x7f040850"
7604:            android:name="com.android.settings.Settings$OverlaySettingsActivity"
7605:            android:exported="true">
7606-
7607-            <intent-filter
7608-                android:priority="1">
7609-
7610-                <action
7611-                    android:name="android.settings.action.MANAGE_OVERLAY_PERMISSION" />
7612-
7613-                <category
7614-                    android:name="android.intent.category.DEFAULT" />
7615-            </intent-filter>
7616-
7617-            <intent-filter
--
7640-                android:value="true" />
7641-        </activity>
7642-
7643-        <activity
7644-            android:label="@ref/0x7f040850"
7645:            android:name="com.android.settings.Settings$AppDrawOverlaySettingsActivity"
7646-            android:permission="android.permission.INTERNAL_SYSTEM_WINDOW"
7647:            android:exported="true">
7648-
7649-            <intent-filter
7650-                android:priority="1">
7651-
7652-                <action
7653-                    android:name="android.settings.MANAGE_APP_OVERLAY_PERMISSION" />
7654-
7655-                <category
7656-                    android:name="android.intent.category.DEFAULT" />
7657-
7658-                <data
7659-                    android:scheme="package" />
--
7668-                android:value="@ref/0x7f040d38" />
7669-        </activity>
7670-
7671-        <activity
7672-            android:label="@ref/0x7f0417c7"
7673:            android:name="com.android.settings.Settings$WriteSettingsActivity"
7674:            android:exported="true">
7675-
7676-            <intent-filter
7677-                android:priority="1">
7678-
7679-                <action
7680-                    android:name="android.settings.action.MANAGE_WRITE_SETTINGS" />
7681-
7682-                <category
7683-                    android:name="android.intent.category.BROWSABLE" />
7684-
7685-                <category
7686-                    android:name="android.intent.category.DEFAULT" />
--
7699-                android:value="true" />
7700-        </activity>
7701-
7702-        <activity
7703-            android:label="@ref/0x7f0417c7"
7704:            android:name="com.android.settings.Settings$AppWriteSettingsActivity"
7705:            android:exported="true">
7706-
7707-            <intent-filter
7708-                android:priority="1">
7709-
7710-                <action
7711-                    android:name="android.settings.action.MANAGE_WRITE_SETTINGS" />
7712-
7713-                <category
7714-                    android:name="android.intent.category.DEFAULT" />
7715-
7716-                <data
7717-                    android:scheme="package" />
--
7727-        </activity>
7728-
7729-        <activity
7730-            android:label="@ref/0x7f040233"
7731-            android:name="com.android.settings.Settings$AlarmsAndRemindersActivity"
7732:            android:exported="true">
7733-
7734-            <intent-filter
7735-                android:priority="1">
7736-
7737-                <action
7738-                    android:name="android.settings.REQUEST_SCHEDULE_EXACT_ALARM" />
7739-
7740-                <category
7741-                    android:name="android.intent.category.DEFAULT" />
7742-            </intent-filter>
7743-
7744-            <meta-data
--
7755-        </activity>
7756-
7757-        <activity
7758-            android:label="@ref/0x7f040233"
7759-            android:name="com.android.settings.Settings$AlarmsAndRemindersAppActivity"
7760:            android:exported="true">
7761-
7762-            <intent-filter
7763-                android:priority="1">
7764-
7765-                <action
7766-                    android:name="android.settings.REQUEST_SCHEDULE_EXACT_ALARM" />
7767-
7768-                <category
7769-                    android:name="android.intent.category.DEFAULT" />
7770-
7771-                <data
7772-                    android:scheme="package" />
--
7782-        </activity>
7783-
7784-        <activity
7785-            android:label="@ref/0x7f040aa7"
7786-            android:name="com.android.settings.Settings$ManageExternalSourcesActivity"
7787:            android:exported="true">
7788-
7789-            <intent-filter
7790-                android:priority="1">
7791-
7792-                <action
7793-                    android:name="android.settings.MANAGE_UNKNOWN_APP_SOURCES" />
7794-
7795-                <category
7796-                    android:name="android.intent.category.DEFAULT" />
7797-            </intent-filter>
7798-
7799-            <meta-data
--
7810-        </activity>
7811-
7812-        <activity
7813-            android:label="@ref/0x7f040aa7"
7814-            android:name="com.android.settings.Settings$ManageAppExternalSourcesActivity"
7815:            android:exported="true">
7816-
7817-            <intent-filter
7818-                android:priority="1">
7819-
7820-                <action
7821-                    android:name="android.settings.MANAGE_UNKNOWN_APP_SOURCES" />
7822-
7823-                <category
7824-                    android:name="android.intent.category.DEFAULT" />
7825-
7826-                <data
7827-                    android:scheme="package" />
--
7837-        </activity>
7838-
7839-        <activity
7840-            android:theme="@ref/0x7f140394"
7841-            android:name="com.android.settings.enterprise.ActionDisabledByAdminDialog"
7842:            android:exported="true"
7843-            android:taskAffinity="com.android.settings.enterprise"
7844-            android:excludeFromRecents="true"
7845-            android:launchMode="1">
7846-
7847-            <intent-filter
7848-                android:priority="1">
7849-
7850-                <action
7851-                    android:name="android.settings.SHOW_ADMIN_SUPPORT_DETAILS" />
7852-
7853-                <category
7854-                    android:name="android.intent.category.DEFAULT" />
--
7856-        </activity>
7857-
7858-        <activity
7859-            android:theme="@ref/0x7f140394"
7860-            android:name="com.android.settings.ActionDisabledByAppOpsDialog"
7861:            android:exported="true"
7862-            android:taskAffinity="com.android.settings.appops"
7863-            android:excludeFromRecents="true"
7864-            android:launchMode="1">
7865-
7866-            <intent-filter
7867-                android:priority="1">
7868-
7869-                <action
7870-                    android:name="android.settings.SHOW_RESTRICTED_SETTING_DIALOG" />
7871-
7872-                <category
7873-                    android:name="android.intent.category.DEFAULT" />
--
7875-        </activity>
7876-
7877-        <activity
7878-            android:label="@ref/0x7f040cbb"
7879-            android:name="com.android.settings.Settings$ManageExternalStorageActivity"
7880:            android:exported="true">
7881-
7882-            <intent-filter
7883-                android:priority="1">
7884-
7885-                <action
7886-                    android:name="android.settings.MANAGE_ALL_FILES_ACCESS_PERMISSION" />
7887-
7888-                <category
7889-                    android:name="android.intent.category.DEFAULT" />
7890-            </intent-filter>
7891-
7892-            <meta-data
--
7903-        </activity>
7904-
7905-        <activity
7906-            android:label="@ref/0x7f040cbb"
7907-            android:name="com.android.settings.Settings$AppManageExternalStorageActivity"
7908:            android:exported="true">
7909-
7910-            <intent-filter
7911-                android:priority="1">
7912-
7913-                <action
7914-                    android:name="android.settings.MANAGE_APP_ALL_FILES_ACCESS_PERMISSION" />
7915-
7916-                <category
7917-                    android:name="android.intent.category.DEFAULT" />
7918-
7919-                <data
7920-                    android:scheme="package" />
--
7930-        </activity>
7931-
7932-        <activity
7933-            android:label="@ref/0x7f040cfa"
7934-            android:name="com.android.settings.Settings$MediaManagementAppsActivity"
7935:            android:exported="true">
7936-
7937-            <intent-filter
7938-                android:priority="1">
7939-
7940-                <action
7941-                    android:name="android.settings.REQUEST_MANAGE_MEDIA" />
7942-
7943-                <category
7944-                    android:name="android.intent.category.DEFAULT" />
7945-            </intent-filter>
7946-
7947-            <meta-data
--
7958-        </activity>
7959-
7960-        <activity
7961-            android:label="@ref/0x7f040cfa"
7962-            android:name="com.android.settings.Settings$AppMediaManagementAppsActivity"
7963:            android:exported="true">
7964-
7965-            <intent-filter
7966-                android:priority="1">
7967-
7968-                <action
7969-                    android:name="android.settings.REQUEST_MANAGE_MEDIA" />
7970-
7971-                <category
7972-                    android:name="android.intent.category.DEFAULT" />
7973-
7974-                <data
7975-                    android:scheme="package" />
--
7989-            android:authorities="com.android.settings.dashboard.SummaryProvider" />
7990-
7991-        <activity
7992-            android:label="@ref/0x7f040fd2"
7993-            android:icon="@ref/0x7f0202c3"
7994:            android:name="com.android.settings.backup.UserBackupSettingsActivity"
7995:            android:exported="true">
7996-
7997-            <intent-filter>
7998-
7999-                <action
8000-                    android:name="android.intent.action.MAIN" />
8001-
8002-                <category
8003-                    android:name="android.intent.category.DEFAULT" />
8004-
8005-                <category
8006-                    android:name="android.intent.category.VOICE_LAUNCH" />
8007-            </intent-filter>
--
8025-                android:value="-60" />
8026-        </activity>
8027-
8028-        <activity
8029-            android:label="@ref/0x7f040339"
8030:            android:name="com.android.settings.Settings$AutomaticStorageManagerSettingsActivity"
8031:            android:exported="@ref/0x7f08006c">
8032-
8033-            <intent-filter
8034-                android:priority="1">
8035-
8036-                <action
8037-                    android:name="android.settings.STORAGE_MANAGER_SETTINGS" />
8038-
8039-                <category
8040-                    android:name="android.intent.category.DEFAULT" />
8041-            </intent-filter>
8042-
8043-            <meta-data
--
8050-        </activity>
8051-
8052-        <activity
8053-            android:theme="@ref/0x1030055"
8054-            android:name="com.android.settings.fuelgauge.AdvancedPowerUsageDetailActivity"
8055:            android:exported="true"
8056-            android:excludeFromRecents="true"
8057-            android:launchMode="3">
8058-
8059-            <intent-filter>
8060-
8061-                <action
8062-                    android:name="android.settings.VIEW_ADVANCED_POWER_USAGE_DETAIL" />
8063-
8064-                <category
8065-                    android:name="android.intent.category.DEFAULT" />
8066-
8067-                <data
--
8071-
8072-        <activity
8073-            android:label="@ref/0x7f0402c5"
8074-            android:icon="@ref/0x7f020229"
8075-            android:name="com.android.settings.Settings$AppDashboardActivity"
8076:            android:exported="true">
8077-
8078-            <meta-data
8079-                android:name="com.android.settings.FRAGMENT_CLASS"
8080-                android:value="com.android.settings.applications.AppDashboardFragment" />
8081-
8082-            <meta-data
8083-                android:name="com.android.settings.HIGHLIGHT_MENU_KEY"
8084-                android:value="@ref/0x7f040d38" />
8085-        </activity>
8086-
8087-        <activity
8088-            android:label="@ref/0x7f0401c4"
8089-            android:icon="@ref/0x7f020228"
8090-            android:name="com.android.settings.Settings$AccountDashboardActivity"
8091:            android:exported="true">
8092-
8093-            <intent-filter
8094-                android:priority="1">
8095-
8096-                <action
8097-                    android:name="android.settings.SYNC_SETTINGS" />
8098-
8099-                <category
8100-                    android:name="android.intent.category.BROWSABLE" />
8101-
8102-                <category
8103-                    android:name="android.intent.category.DEFAULT" />
--
8141-
8142-        <activity
8143-            android:label="@ref/0x7f04002a"
8144-            android:icon="@ref/0x7f020237"
8145-            android:name="com.android.settings.Settings$SystemDashboardActivity"
8146:            android:exported="true">
8147-
8148-            <intent-filter
8149-                android:priority="70">
8150-
8151-                <action
8152-                    android:name="android.intent.action.MAIN" />
8153-
8154-                <category
8155-                    android:name="com.android.settings.SHORTCUT" />
8156-            </intent-filter>
8157-
8158-            <meta-data
--
8168-            android:theme="@ref/0x103013b"
8169-            android:label="@ref/0x7f040f0f"
8170-            android:icon="@ref/0x7f020236"
8171-            android:name="com.android.settings.support.SupportDashboardActivity"
8172-            android:enabled="@ref/0x7f08006e"
8173:            android:exported="true">
8174-
8175-            <intent-filter>
8176-
8177-                <action
8178-                    android:name="com.android.settings.action.SUPPORT_SETTINGS" />
8179-
8180-                <category
8181-                    android:name="android.intent.category.DEFAULT" />
8182-            </intent-filter>
8183-        </activity>
8184-
8185-        <service
8186-            android:name="com.android.settings.SettingsDumpService"
8187-            android:permission="android.permission.DUMP"
8188:            android:exported="true" />
8189-
8190-        <service
8191-            android:label="@ref/0x7f0407a3"
8192-            android:icon="@ref/0x7f02041b"
8193-            android:name="com.android.settings.development.qstile.DevelopmentTiles$ShowLayout"
8194-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8195-            android:enabled="false"
8196:            android:exported="true">
8197-
8198-            <intent-filter>
8199-
8200-                <action
8201-                    android:name="android.service.quicksettings.action.QS_TILE" />
8202-            </intent-filter>
8203-
8204-            <meta-data
8205-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8206-                android:value="true" />
8207-        </service>
8208-
--
8210-            android:label="@ref/0x7f041441"
8211-            android:icon="@ref/0x7f020419"
8212-            android:name="com.android.settings.development.qstile.DevelopmentTiles$GPUProfiling"
8213-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8214-            android:enabled="false"
8215:            android:exported="true">
8216-
8217-            <intent-filter>
8218-
8219-                <action
8220-                    android:name="android.service.quicksettings.action.QS_TILE" />
8221-            </intent-filter>
8222-
8223-            <meta-data
8224-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8225-                android:value="true" />
8226-        </service>
8227-
--
8229-            android:label="@ref/0x7f040989"
8230-            android:icon="@ref/0x7f020418"
8231-            android:name="com.android.settings.development.qstile.DevelopmentTiles$ForceRTL"
8232-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8233-            android:enabled="false"
8234:            android:exported="true">
8235-
8236-            <intent-filter>
8237-
8238-                <action
8239-                    android:name="android.service.quicksettings.action.QS_TILE" />
8240-            </intent-filter>
8241-
8242-            <meta-data
8243-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8244-                android:value="true" />
8245-        </service>
8246-
--
8248-            android:label="@ref/0x7f0417a9"
8249-            android:icon="@ref/0x7f020415"
8250-            android:name="com.android.settings.development.qstile.DevelopmentTiles$AnimationSpeed"
8251-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8252-            android:enabled="false"
8253:            android:exported="true">
8254-
8255-            <intent-filter>
8256-
8257-                <action
8258-                    android:name="android.service.quicksettings.action.QS_TILE" />
8259-            </intent-filter>
8260-
8261-            <meta-data
8262-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8263-                android:value="true" />
8264-        </service>
8265-
--
8267-            android:label="@ref/0x7f0417ab"
8268-            android:icon="@ref/0x7f02041d"
8269-            android:name="com.android.settings.development.qstile.DevelopmentTiles$WinscopeTrace"
8270-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8271-            android:enabled="false"
8272:            android:exported="true">
8273-
8274-            <intent-filter>
8275-
8276-                <action
8277-                    android:name="android.service.quicksettings.action.QS_TILE" />
8278-            </intent-filter>
8279-
8280-            <meta-data
8281-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8282-                android:value="true" />
8283-        </service>
8284-
--
8286-            android:label="@ref/0x7f041213"
8287-            android:icon="@ref/0x7f02041a"
8288-            android:name="com.android.settings.development.qstile.DevelopmentTiles$SensorsOff"
8289-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8290-            android:enabled="false"
8291:            android:exported="true">
8292-
8293-            <intent-filter>
8294-
8295-                <action
8296-                    android:name="android.service.quicksettings.action.QS_TILE" />
8297-            </intent-filter>
8298-
8299-            <meta-data
8300-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8301-                android:value="true" />
8302-        </service>
8303-
--
8305-            android:label="@ref/0x7f040889"
8306-            android:icon="@ref/0x7f020416"
8307-            android:name="com.android.settings.development.qstile.DevelopmentTiles$WirelessDebugging"
8308-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8309-            android:enabled="false"
8310:            android:exported="true">
8311-
8312-            <intent-filter>
8313-
8314-                <action
8315-                    android:name="android.service.quicksettings.action.QS_TILE" />
8316-            </intent-filter>
8317-
8318-            <meta-data
8319-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8320-                android:value="true" />
8321-        </service>
8322-
--
8324-            android:label="@ref/0x7f041267"
8325-            android:icon="@ref/0x7f02041c"
8326-            android:name="com.android.settings.development.qstile.DevelopmentTiles$ShowTaps"
8327-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8328-            android:enabled="false"
8329:            android:exported="true">
8330-
8331-            <intent-filter>
8332-
8333-                <action
8334-                    android:name="android.service.quicksettings.action.QS_TILE" />
8335-            </intent-filter>
8336-
8337-            <meta-data
8338-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8339-                android:value="true" />
8340-        </service>
8341-
--
8343-            android:label="@ref/0x7f0407df"
8344-            android:icon="@ref/0x7f020417"
8345-            android:name="com.android.settings.development.qstile.DevelopmentTiles$DesktopMode"
8346-            android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
8347-            android:enabled="false"
8348:            android:exported="true">
8349-
8350-            <intent-filter>
8351-
8352-                <action
8353-                    android:name="android.service.quicksettings.action.QS_TILE" />
8354-            </intent-filter>
8355-
8356-            <meta-data
8357-                android:name="android.service.quicksettings.TOGGLEABLE_TILE"
8358-                android:value="true" />
8359-
8360-            <meta-data
--
8365-        <activity
8366-            android:theme="@ref/0x7f14047d"
8367-            android:name="com.android.settings.HelpTrampoline"
8368-            android:permission="android.permission.DUMP"
8369-            android:enabled="@ref/0x11101d7"
8370:            android:exported="true"
8371-            android:excludeFromRecents="true" />
8372-
8373-        <activity
8374-            android:name="com.android.settings.applications.autofill.AutofillPickerActivity"
8375:            android:exported="false"
8376-            android:excludeFromRecents="true"
8377-            android:launchMode="3" />
8378-
8379-        <activity
8380-            android:theme="@ref/0x1030055"
8381-            android:label="@ref/0x7f040328"
8382-            android:name="com.android.settings.applications.autofill.AutofillPickerTrampolineActivity"
8383:            android:exported="true"
8384-            android:excludeFromRecents="true"
8385-            android:launchMode="3">
8386-
8387-            <intent-filter
8388-                android:priority="1">
8389-
8390-                <action
8391-                    android:name="android.settings.REQUEST_SET_AUTOFILL_SERVICE" />
8392-
8393-                <category
8394-                    android:name="android.intent.category.DEFAULT" />
8395-
--
8399-        </activity>
8400-
8401-        <activity
8402-            android:label="@ref/0x7f04069c"
8403-            android:name="com.android.settings.Settings$AdvancedConnectedDeviceActivity"
8404:            android:exported="true">
8405-
8406-            <intent-filter
8407-                android:priority="1">
8408-
8409-                <action
8410-                    android:name="com.android.settings.ADVANCED_CONNECTED_DEVICE_SETTINGS" />
8411-
8412-                <category
8413-                    android:name="android.intent.category.DEFAULT" />
8414-            </intent-filter>
8415-
8416-            <meta-data
--
8426-                android:value="true" />
8427-        </activity>
8428-
8429-        <activity
8430-            android:label="@ref/0x7f040e1c"
8431:            android:name="com.android.settings.Settings$NfcSettingsActivity"
8432:            android:exported="true">
8433-
8434-            <intent-filter
8435-                android:priority="1">
8436-
8437-                <action
8438-                    android:name="android.settings.NFC_SETTINGS" />
8439-
8440-                <category
8441-                    android:name="android.intent.category.DEFAULT" />
8442-            </intent-filter>
8443-
8444-            <meta-data
--
8456-
8457-        <activity
8458-            android:label="@ref/0x7f0407f9"
8459-            android:name="com.android.settings.Settings$BluetoothDeviceDetailActivity"
8460-            android:permission="android.permission.BLUETOOTH_CONNECT"
8461:            android:exported="true">
8462-
8463-            <intent-filter
8464-                android:priority="1">
8465-
8466-                <action
8467-                    android:name="com.android.settings.BLUETOOTH_DEVICE_DETAIL_SETTINGS" />
8468-
8469-                <category
8470-                    android:name="android.intent.category.DEFAULT" />
8471-            </intent-filter>
8472-
8473-            <meta-data
--
8485-
8486-        <activity
8487-            android:theme="@ref/0x7f140397"
8488-            android:name="com.android.settings.Settings$BluetoothBroadcastActivity"
8489-            android:permission="android.permission.BLUETOOTH_CONNECT"
8490:            android:exported="true"
8491-            android:configChanges="0x4a0">
8492-
8493-            <intent-filter
8494-                android:priority="1">
8495-
8496-                <action
8497-                    android:name="android.settings.MEDIA_BROADCAST_DIALOG" />
8498-
8499-                <category
8500-                    android:name="android.intent.category.DEFAULT" />
8501-            </intent-filter>
8502-
--
8511-
8512-        <activity
8513-            android:label="@ref/0x7f04049f"
8514-            android:name="com.android.settings.Settings$BluetoothFindBroadcastsActivity"
8515-            android:permission="android.permission.BLUETOOTH_CONNECT"
8516:            android:exported="true"
8517-            android:configChanges="0x4a0">
8518-
8519-            <intent-filter
8520-                android:priority="1">
8521-
8522-                <action
8523-                    android:name="android.settings.BLUTOOTH_FIND_BROADCASTS_ACTIVITY" />
8524-
8525-                <category
8526-                    android:name="android.intent.category.DEFAULT" />
8527-            </intent-filter>
8528-
--
8536-        </activity>
8537-
8538-        <activity
8539-            android:label="@ref/0x7f04137e"
8540-            android:name="com.android.settings.Settings$StylusUsiDetailsActivity"
8541:            android:exported="true">
8542-
8543-            <intent-filter
8544-                android:priority="1">
8545-
8546-                <action
8547-                    android:name="com.android.settings.STYLUS_USI_DETAILS_SETTINGS" />
8548-
8549-                <category
8550-                    android:name="android.intent.category.DEFAULT" />
8551-            </intent-filter>
8552-
8553-            <meta-data
--
8565-
8566-        <activity
8567-            android:theme="@ref/0x7f140401"
8568-            android:label="@ref/0x7f04122d"
8569-            android:name="com.android.settings.panel.SettingsPanelActivity"
8570:            android:exported="true"
8571-            android:excludeFromRecents="true"
8572-            android:launchMode="3"
8573-            android:configChanges="0x4a0">
8574-
8575-            <intent-filter>
8576-
8577-                <action
8578-                    android:name="android.settings.panel.action.INTERNET_CONNECTIVITY" />
8579-
8580-                <category
8581-                    android:name="android.intent.category.DEFAULT" />
8582-            </intent-filter>
--
8611-
8612-        <activity
8613-            android:theme="@ref/0x7f140401"
8614-            android:label="@ref/0x7f04122d"
8615-            android:name="com.android.settings.wifi.addappnetworks.AddAppNetworksActivity"
8616:            android:exported="true"
8617-            android:excludeFromRecents="true"
8618-            android:launchMode="3"
8619-            android:configChanges="0xdb0">
8620-
8621-            <intent-filter>
8622-
8623-                <action
8624-                    android:name="android.settings.WIFI_ADD_NETWORKS" />
8625-
8626-                <category
8627-                    android:name="android.intent.category.DEFAULT" />
8628-            </intent-filter>
8629-        </activity>
8630-
8631-        <provider
8632-            android:name="com.android.settings.slices.SettingsSliceProvider"
8633:            android:exported="true"
8634-            android:authorities="com.android.settings.slices;android.settings.slices"
8635-            android:grantUriPermissions="true" />
8636-
8637-        <receiver
8638-            android:name="com.android.settings.slices.SliceBroadcastReceiver"
8639:            android:exported="false" />
8640-
8641-        <receiver
8642-            android:name="com.android.settings.slices.SliceRelayReceiver"
8643-            android:permission="android.permission.MANAGE_SLICE_PERMISSIONS"
8644:            android:exported="true" />
8645-
8646-        <receiver
8647-            android:name="com.android.settings.slices.VolumeSliceRelayReceiver"
8648-            android:permission="android.permission.MANAGE_SLICE_PERMISSIONS"
8649:            android:exported="true" />
8650-
8651-        <receiver
8652-            android:name="com.android.settings.fuelgauge.batterytip.AnomalyDetectionReceiver"
8653:            android:exported="false" />
8654-
8655-        <receiver
8656-            android:name="com.android.settings.fuelgauge.batterytip.AnomalyConfigReceiver"
8657:            android:exported="true">
8658-
8659-            <intent-filter>
8660-
8661-                <action
8662-                    android:name="android.app.action.STATSD_STARTED" />
8663-
8664-                <action
8665-                    android:name="android.intent.action.BOOT_COMPLETED" />
8666-            </intent-filter>
8667-        </receiver>
8668-
8669-        <service
--
8679-            android:permission="android.permission.BIND_JOB_SERVICE" />
8680-
8681-        <provider
8682-            android:name="com.android.settings.homepage.contextualcards.CardContentProvider"
8683-            android:permission="android.permission.WRITE_SETTINGS_HOMEPAGE_DATA"
8684:            android:exported="true"
8685-            android:authorities="com.android.settings.homepage.CardContentProvider" />
8686-
8687-        <provider
8688-            android:name="com.android.settings.homepage.contextualcards.SettingsContextualCardProvider"
8689-            android:permission="android.permission.WRITE_SETTINGS_HOMEPAGE_DATA"
8690:            android:exported="true"
8691-            android:authorities="com.android.settings.homepage.contextualcards">
8692-
8693-            <intent-filter>
8694-
8695-                <action
8696-                    android:name="android.content.action.SETTINGS_HOMEPAGE_DATA" />
8697-            </intent-filter>
8698-        </provider>
8699-
8700-        <activity
8701-            android:name="com.android.settings.wifi.dpp.WifiDppConfiguratorActivity"
8702:            android:exported="true">
8703-
8704-            <intent-filter>
8705-
8706-                <action
8707-                    android:name="android.settings.WIFI_DPP_CONFIGURATOR_QR_CODE_SCANNER" />
8708-
8709-                <action
8710-                    android:name="android.settings.WIFI_DPP_CONFIGURATOR_QR_CODE_GENERATOR" />
8711-
8712-                <category
8713-                    android:name="android.intent.category.DEFAULT" />
8714-            </intent-filter>
--
8726-            </intent-filter>
8727-        </activity>
8728-
8729-        <activity
8730-            android:name="com.android.settings.wifi.dpp.WifiDppEnrolleeActivity"
8731:            android:exported="true">
8732-
8733-            <intent-filter>
8734-
8735-                <action
8736-                    android:name="android.settings.WIFI_DPP_ENROLLEE_QR_CODE_SCANNER" />
8737-
8738-                <category
8739-                    android:name="android.intent.category.DEFAULT" />
8740-            </intent-filter>
8741-        </activity>
8742-
8743-        <activity
--
8749-            android:name="com.android.settings.homepage.contextualcards.FaceReEnrollDialog" />
8750-
8751-        <activity
8752-            android:label="@ref/0x7f041627"
8753-            android:name="com.android.settings.Settings$WifiCallingDisclaimerActivity"
8754:            android:exported="true"
8755-            android:taskAffinity="com.android.settings">
8756-
8757-            <intent-filter>
8758-
8759-                <action
8760-                    android:name="android.intent.action.MAIN" />
8761-
8762-                <category
8763-                    android:name="android.intent.category.DEFAULT" />
8764-            </intent-filter>
8765-
8766-            <meta-data
--
8772-                android:value="@ref/0x7f040d3f" />
8773-        </activity>
8774-
8775-        <activity
8776-            android:label="@ref/0x7f0403b8"
8777:            android:name="com.android.settings.Settings$BatterySaverScheduleSettingsActivity"
8778:            android:exported="true">
8779-
8780-            <intent-filter>
8781-
8782-                <action
8783-                    android:name="com.android.settings.BATTERY_SAVER_SCHEDULE_SETTINGS" />
8784-
8785-                <category
8786-                    android:name="android.intent.category.DEFAULT" />
8787-            </intent-filter>
8788-
8789-            <meta-data
8790-                android:name="com.android.settings.FRAGMENT_CLASS"
--
8795-                android:value="@ref/0x7f040d39" />
8796-        </activity>
8797-
8798-        <activity
8799-            android:label="@ref/0x7f040044"
8800:            android:name="com.android.settings.Settings$PowerMenuSettingsActivity"
8801:            android:exported="true">
8802-
8803-            <intent-filter>
8804-
8805-                <action
8806-                    android:name="android.settings.ACTION_POWER_MENU_SETTINGS" />
8807-
8808-                <category
8809-                    android:name="android.intent.category.DEFAULT" />
8810-            </intent-filter>
8811-
8812-            <meta-data
8813-                android:name="com.android.settings.FRAGMENT_CLASS"
--
8818-                android:value="@ref/0x7f040d47" />
8819-        </activity>
8820-
8821-        <activity
8822-            android:label="@ref/0x7f0409ae"
8823:            android:name="com.android.settings.Settings$GestureNavigationSettingsActivity"
8824-            android:enabled="true"
8825:            android:exported="true">
8826-
8827-            <intent-filter
8828-                android:priority="32">
8829-
8830-                <action
8831-                    android:name="android.intent.action.MAIN" />
8832-
8833-                <category
8834-                    android:name="com.android.settings.SHORTCUT" />
8835-            </intent-filter>
8836-
8837-            <intent-filter
--
8857-                android:value="true" />
8858-        </activity>
8859-
8860-        <activity
8861-            android:label="@ref/0x7f040552"
8862:            android:name="com.android.settings.Settings$ButtonNavigationSettingsActivity"
8863-            android:enabled="true"
8864:            android:exported="true">
8865-
8866-            <intent-filter
8867-                android:priority="32">
8868-
8869-                <action
8870-                    android:name="android.intent.action.MAIN" />
8871-
8872-                <category
8873-                    android:name="com.android.settings.SHORTCUT" />
8874-            </intent-filter>
8875-
8876-            <intent-filter
--
8892-                android:value="true" />
8893-        </activity>
8894-
8895-        <activity
8896-            android:label="@ref/0x7f040cf8"
8897:            android:name="com.android.settings.Settings$MediaControlsSettingsActivity"
8898:            android:exported="true">
8899-
8900-            <intent-filter>
8901-
8902-                <action
8903-                    android:name="android.settings.ACTION_MEDIA_CONTROLS_SETTINGS" />
8904-
8905-                <category
8906-                    android:name="android.intent.category.DEFAULT" />
8907-            </intent-filter>
8908-
8909-            <meta-data
8910-                android:name="com.android.settings.FRAGMENT_CLASS"
--
8916-        </activity>
8917-
8918-        <receiver
8919-            android:name="com.android.settings.media.BluetoothPairingReceiver"
8920-            android:permission="android.permission.BLUETOOTH_CONNECT"
8921:            android:exported="true">
8922-
8923-            <intent-filter>
8924-
8925-                <action
8926-                    android:name="com.android.settings.action.LAUNCH_BLUETOOTH_PAIRING" />
8927-            </intent-filter>
8928-        </receiver>
8929-
8930-        <receiver
8931-            android:name="com.android.settings.sim.receivers.SimSlotChangeReceiver"
8932:            android:exported="true">
8933-
8934-            <intent-filter>
8935-
8936-                <action
8937-                    android:name="android.telephony.action.SIM_SLOT_STATUS_CHANGED" />
8938-            </intent-filter>
8939-        </receiver>
8940-
8941-        <service
8942-            android:name="com.android.settings.sim.receivers.SimSlotChangeService"
8943-            android:permission="android.permission.BIND_JOB_SERVICE" />
8944-
8945-        <receiver
8946-            android:name="com.android.settings.sim.receivers.SimCompleteBootReceiver"
8947:            android:exported="true">
8948-
8949-            <intent-filter>
8950-
8951-                <action
8952-                    android:name="android.intent.action.BOOT_COMPLETED" />
8953-            </intent-filter>
8954-        </receiver>
8955-
8956-        <activity
8957-            android:theme="@ref/0x7f140177"
8958-            android:name="com.android.settings.sim.ChooseSimActivity"
8959:            android:exported="false"
8960-            android:excludeFromRecents="true"
8961-            android:launchMode="3" />
8962-
8963-        <activity
8964-            android:theme="@ref/0x7f140397"
8965-            android:name="com.android.settings.sim.SwitchToEsimConfirmDialogActivity"
8966-            android:permission="android.permission.WRITE_EMBEDDED_SUBSCRIPTIONS"
8967:            android:exported="false"
8968-            android:launchMode="3" />
8969-
8970-        <activity
8971-            android:theme="@ref/0x7f140397"
8972-            android:name="com.android.settings.sim.DsdsDialogActivity"
8973-            android:permission="android.permission.WRITE_EMBEDDED_SUBSCRIPTIONS"
8974:            android:exported="false"
8975-            android:launchMode="3" />
8976-
8977-        <service
8978-            android:name="com.android.settings.sim.SimNotificationService"
8979-            android:permission="android.permission.BIND_JOB_SERVICE" />
8980-
8981-        <activity
8982-            android:name="com.android.settings.sim.smartForwarding.SmartForwardingActivity"
8983:            android:exported="true"
8984-            android:launchMode="2" />
8985-
8986-        <activity
8987-            android:theme="@ref/0x7f1402cb"
8988-            android:label="@ref/0x7f040cb8"
8989-            android:name="com.android.settings.Settings$FactoryResetActivity"
8990-            android:permission="android.permission.BACKUP"
8991:            android:exported="true">
8992-
8993-            <intent-filter>
8994-
8995-                <action
8996-                    android:name="com.android.settings.action.FACTORY_RESET" />
8997-
8998-                <category
8999-                    android:name="android.intent.category.DEFAULT" />
9000-            </intent-filter>
9001-
9002-            <meta-data
9003-                android:name="com.android.settings.FRAGMENT_CLASS"
--
9010-
9011-        <activity
9012-            android:theme="@ref/0x7f1402cb"
9013-            android:label="@ref/0x7f040cab"
9014-            android:name="com.android.settings.Settings$FactoryResetConfirmActivity"
9015:            android:exported="false" />
9016-
9017-        <activity
9018-            android:label="@ref/0x7f040060"
9019:            android:name="com.android.settings.Settings$OneHandedSettingsActivity"
9020-            android:enabled="true"
9021:            android:exported="true">
9022-
9023-            <intent-filter
9024-                android:priority="1">
9025-
9026-                <action
9027-                    android:name="android.settings.action.ONE_HANDED_SETTINGS" />
9028-
9029-                <category
9030-                    android:name="android.intent.category.DEFAULT" />
9031-            </intent-filter>
9032-
9033-            <intent-filter
--
9049-                android:value="true" />
9050-        </activity>
9051-
9052-        <receiver
9053-            android:name="com.android.settings.safetycenter.SafetySourceBroadcastReceiver"
9054:            android:exported="true">
9055-
9056-            <intent-filter>
9057-
9058-                <action
9059-                    android:name="android.safetycenter.action.REFRESH_SAFETY_SOURCES" />
9060-
9061-                <action
9062-                    android:name="android.intent.action.BOOT_COMPLETED" />
9063-            </intent-filter>
9064-        </receiver>
9065-
9066-        <activity
9067-            android:name="com.android.settings.bluetooth.QrCodeScanModeActivity"
9068-            android:permission="android.permission.BLUETOOTH_CONNECT"
9069:            android:exported="true">
9070-
9071-            <intent-filter>
9072-
9073-                <action
9074-                    android:name="android.settings.BLUETOOTH_LE_AUDIO_QR_CODE_SCANNER" />
9075-
9076-                <category
9077-                    android:name="android.intent.category.DEFAULT" />
9078-            </intent-filter>
9079-        </activity>
9080-
9081-        <activity
9082-            android:name="com.android.settings.spa.SpaActivity"
9083:            android:exported="false"
9084-            android:configChanges="0xd80" />
9085-
9086-        <activity
9087-            android:name="com.android.settings.spa.SpaBridgeActivity"
9088:            android:exported="false" />
9089-
9090-        <activity-alias
9091-            android:label="@ref/0x7f041404"
9092-            android:name="com.android.settings.UsageStatsActivity"
9093:            android:exported="true"
9094-            android:targetActivity="com.android.settings.spa.SpaBridgeActivity">
9095-
9096-            <intent-filter>
9097-
9098-                <action
9099-                    android:name="android.intent.action.MAIN" />
9100-
9101-                <category
9102-                    android:name="android.intent.category.DEVELOPMENT_PREFERENCE" />
9103-            </intent-filter>
9104-
9105-            <meta-data
--
9107-                android:value="UsageStats" />
9108-        </activity-alias>
9109-
9110-        <activity-alias
9111-            android:name="com.android.settings.ManageFullScreenIntent"
9112:            android:exported="true"
9113-            android:targetActivity="com.android.settings.spa.SpaBridgeActivity">
9114-
9115-            <meta-data
9116-                android:name="com.android.settings.spa.DESTINATION"
9117-                android:value="TogglePermissionAppList/UseFullScreenIntent" />
9118-        </activity-alias>
9119-
9120-        <activity-alias
9121-            android:name="com.google.android.settings.DebuggingDataActivity"
9122:            android:exported="true"
9123-            android:targetActivity="com.android.settings.spa.SpaBridgeActivity">
9124-
9125-            <intent-filter>
9126-
9127-                <action
9128-                    android:name="android.settings.MANAGE_DEBUGGING_DATA_PERMISSION" />
9129-
9130-                <category
9131-                    android:name="android.intent.category.DEFAULT" />
9132-            </intent-filter>
9133-
9134-            <meta-data
--
9136-                android:value="TogglePermissionAppList/DebuggingData" />
9137-        </activity-alias>
9138-
9139-        <activity
9140-            android:name="com.android.settings.spa.SpaAppBridgeActivity"
9141:            android:exported="false" />
9142-
9143-        <activity-alias
9144-            android:name="com.android.settings.AppManageFullScreenIntent"
9145:            android:exported="true"
9146-            android:targetActivity="com.android.settings.spa.SpaAppBridgeActivity">
9147-
9148-            <intent-filter>
9149-
9150-                <action
9151-                    android:name="android.settings.MANAGE_APP_USE_FULL_SCREEN_INTENT" />
9152-
9153-                <category
9154-                    android:name="android.intent.category.DEFAULT" />
9155-
9156-                <data
9157-                    android:scheme="package" />
--
9162-                android:value="TogglePermissionAppInfoPage/UseFullScreenIntent" />
9163-        </activity-alias>
9164-
9165-        <activity-alias
9166-            android:name="com.google.android.settings.AppDebuggingDataActivity"
9167:            android:exported="true"
9168-            android:targetActivity="com.android.settings.spa.SpaAppBridgeActivity">
9169-
9170-            <intent-filter>
9171-
9172-                <action
9173-                    android:name="android.settings.MANAGE_APP_DEBUGGING_DATA_PERMISSION" />
9174-
9175-                <category
9176-                    android:name="android.intent.category.DEFAULT" />
9177-
9178-                <data
9179-                    android:scheme="package" />
--
9186-
9187-        <receiver
9188-            android:name="com.google.android.wifitrackerlib.WsuPostProvisioningReceiver"
9189-            android:permission="android.permission.NETWORK_CARRIER_PROVISIONING"
9190-            android:enabled="true"
9191:            android:exported="true">
9192-
9193-            <intent-filter>
9194-
9195-                <action
9196-                    android:name="android.net.wifi.wsu.action.WSU_POST_PROVISIONING" />
9197-            </intent-filter>
9198-        </receiver>
9199-    </application>
9200-</manifest>

========== SETTINGS ACTIVITY: PROCESAMIENTO DE EXTRAS ==========
734-    if-nez v1, :cond_15
735-
736-    goto :goto_28
737-
738-    :cond_15
739:    const-string v2, "com.android.settings.FRAGMENT_CLASS"
740-
741-    .line 924
742-    invoke-virtual {v1, v2}, Landroid/os/Bundle;->getString(Ljava/lang/String;)Ljava/lang/String;
743-
744-    move-result-object v1
--
808-
809-    invoke-virtual {p0}, Lcom/android/settings/SettingsActivity;->getIntent()Landroid/content/Intent;
810-
811-    move-result-object v0
812-
813:    const-string v1, ":settings:show_fragment"
814-
815-    invoke-virtual {v0, v1}, Landroid/content/Intent;->hasExtra(Ljava/lang/String;)Z
816-
817-    move-result v0
818-
--
821-    .line 265
822-    invoke-virtual {p0}, Lcom/android/settings/SettingsActivity;->getIntent()Landroid/content/Intent;
823-
824-    move-result-object v0
825-
826:    invoke-virtual {p0, v0}, Lcom/android/settings/SettingsActivity;->getInitialFragmentName(Landroid/content/Intent;)Ljava/lang/String;
827-
828-    move-result-object v0
829-
830-    goto :goto_1c
831-
--
1050-    xor-int/lit8 p0, p0, 0x1
1051-
1052-    return p0
1053-.end method
1054-
1055:.method private isSubSettings(Landroid/content/Intent;)Z
1056-    .registers 3
1057-
1058-    .line 411
1059-    instance-of p0, p0, Lcom/android/settings/SubSettings;
1060-
1061-    if-nez p0, :cond_d
1062-
1063:    const-string p0, ":settings:show_fragment_as_subsetting"
1064-
1065-    const/4 v0, 0x0
1066-
1067-    .line 412
1068-    invoke-virtual {p1, p0, v0}, Landroid/content/Intent;->getBooleanExtra(Ljava/lang/String;Z)Z
--
1148-    .line 249
1149-    invoke-virtual {p0}, Lcom/android/settings/SettingsActivity;->getIntent()Landroid/content/Intent;
1150-
1151-    move-result-object v0
1152-
1153:    const-string v1, ":settings:show_fragment_args"
1154-
1155-    invoke-virtual {v0, v1}, Landroid/content/Intent;->getBundleExtra(Ljava/lang/String;)Landroid/os/Bundle;
1156-
1157-    move-result-object v0
1158-
--
1363-    const-string v1, "SettingsActivity"
1364-
1365-    .line 595
1366-    invoke-static {v1, v0}, Landroid/util/Log;->d(Ljava/lang/String;Ljava/lang/String;)I
1367-
1368:    const-string v0, ":settings:show_fragment_title_resid"
1369-
1370-    const/4 v2, -0x1
1371-
1372-    .line 596
1373-    invoke-virtual {p1, v0, v2}, Landroid/content/Intent;->getIntExtra(Ljava/lang/String;I)I
--
1382-    iput-object v3, p0, Lcom/android/settings/SettingsActivity;->mInitialTitle:Ljava/lang/CharSequence;
1383-
1384-    .line 599
1385-    iput v0, p0, Lcom/android/settings/SettingsActivity;->mInitialTitleResId:I
1386-
1387:    const-string v0, ":settings:show_fragment_title_res_package_name"
1388-
1389-    .line 601
1390-    invoke-virtual {p1, v0}, Landroid/content/Intent;->getStringExtra(Ljava/lang/String;)Ljava/lang/String;
1391-
1392-    move-result-object p1
--
1485-
1486-    .line 621
1487-    :cond_6d
1488-    iput v2, p0, Lcom/android/settings/SettingsActivity;->mInitialTitleResId:I
1489-
1490:    const-string v0, ":settings:show_fragment_title"
1491-
1492-    .line 622
1493-    invoke-virtual {p1, v0}, Landroid/content/Intent;->getStringExtra(Ljava/lang/String;)Ljava/lang/String;
1494-
1495-    move-result-object p1
--
1605-
1606-    return v2
1607-
1608-    .line 516
1609-    :cond_40
1610:    invoke-direct {p0, p1}, Lcom/android/settings/SettingsActivity;->isSubSettings(Landroid/content/Intent;)Z
1611-
1612-    move-result p0
1613-
1614-    if-eqz p0, :cond_47
1615-
--
1968-
1969-    invoke-virtual {v1, v0}, Landroid/view/Window;->setUiOptions(I)V
1970-
1971-    .line 303
1972-    :cond_22
1973:    invoke-virtual {p0, p2}, Lcom/android/settings/SettingsActivity;->getInitialFragmentName(Landroid/content/Intent;)Ljava/lang/String;
1974-
1975-    move-result-object v0
1976-
1977-    .line 309
1978:    invoke-direct {p0, p2}, Lcom/android/settings/SettingsActivity;->isSubSettings(Landroid/content/Intent;)Z
1979-
1980-    move-result v1
1981-
1982-    if-eqz v1, :cond_3c
1983-
--
2348-
2349-    :goto_25
2350-    return-object v0
2351-.end method
2352-
2353:.method public getInitialFragmentName(Landroid/content/Intent;)Ljava/lang/String;
2354-    .registers 2
2355-
2356:    const-string p0, ":settings:show_fragment"
2357-
2358-    .line 551
2359-    invoke-virtual {p1, p0}, Landroid/content/Intent;->getStringExtra(Ljava/lang/String;)Ljava/lang/String;
2360-
2361-    move-result-object p0
--
2381-    .line 728
2382-    new-instance v1, Landroid/content/Intent;
2383-
2384-    invoke-direct {v1, v0}, Landroid/content/Intent;-><init>(Landroid/content/Intent;)V
2385-
2386:    const-string v2, ":settings:show_fragment"
2387-
2388-    .line 729
2389-    invoke-virtual {v1, v2, p0}, Landroid/content/Intent;->putExtra(Ljava/lang/String;Ljava/lang/String;)Landroid/content/Intent;
2390-
2391:    const-string p0, ":settings:show_fragment_args"
2392-
2393-    .line 730
2394-    invoke-virtual {v0, p0}, Landroid/content/Intent;->getBundleExtra(Ljava/lang/String;)Landroid/os/Bundle;
2395-
2396-    move-result-object v2
--
2581-
2582-    .line 581
2583-    :cond_c
2584-    invoke-direct {p0, p2}, Lcom/android/settings/SettingsActivity;->setTitleFromIntent(Landroid/content/Intent;)V
2585-
2586:    const-string v0, ":settings:show_fragment_args"
2587-
2588-    .line 583
2589-    invoke-virtual {p2, v0}, Landroid/content/Intent;->getBundleExtra(Ljava/lang/String;)Landroid/os/Bundle;
2590-
2591-    move-result-object v3
--
2707-    invoke-direct {p0}, Lcom/android/settings/SettingsActivity;->setTitleFromBackStack()V
2708-
2709-    return-void
2710-.end method
2711-
2712:.method protected onCreate(Landroid/os/Bundle;)V
2713-    .registers 5
2714-
2715-    .line 278
2716-    invoke-direct {p0}, Lcom/android/settings/SettingsActivity;->getMetaData()V
2717-
--
2735-
2736-    .line 282
2737-    invoke-virtual {p0}, Landroid/app/Activity;->finish()V
2738-
2739-    .line 283
2740:    invoke-super {p0, p1}, Lcom/android/settings/core/SettingsBaseActivity;->onCreate(Landroid/os/Bundle;)V
2741-
2742-    return-void
2743-
2744-    .line 287
2745-    :cond_1a
2746:    invoke-super {p0, p1}, Lcom/android/settings/core/SettingsBaseActivity;->onCreate(Landroid/os/Bundle;)V
2747-
2748-    const-string v1, "SettingsActivity"
2749-
2750:    const-string v2, "Starting onCreate"
2751-
2752-    .line 288
2753-    invoke-static {v1, v2}, Landroid/util/Log;->d(Ljava/lang/String;Ljava/lang/String;)I
2754-
2755-    .line 289

========== SUBSETTINGS ==========
.class public Lcom/android/settings/SubSettings;
.super Lcom/android/settings/SettingsActivity;
.source "SubSettings.java"


# direct methods
.method public constructor <init>()V
    .registers 1

    .line 25
    invoke-direct {p0}, Lcom/android/settings/SettingsActivity;-><init>()V

    return-void
.end method


# virtual methods
.method protected isValidFragment(Ljava/lang/String;)Z
    .registers 3

    .line 35
    new-instance p0, Ljava/lang/StringBuilder;

    invoke-direct {p0}, Ljava/lang/StringBuilder;-><init>()V

    const-string v0, "Launching fragment "

    invoke-virtual {p0, v0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {p0, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {p0}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0

    const-string p1, "SubSettings"

    invoke-static {p1, p0}, Landroid/util/Log;->d(Ljava/lang/String;Ljava/lang/String;)I

    const/4 p0, 0x1

    return p0
.end method

.method public onNavigateUp()Z
    .registers 1

    .line 29
    invoke-virtual {p0}, Landroid/app/Activity;->finish()V

    const/4 p0, 0x1

    return p0
.end method


========== DEVELOPMENT DASHBOARD ACTIVITY ==========
.class public Lcom/android/settings/Settings$DevelopmentSettingsDashboardActivity;
.super Lcom/android/settings/SettingsActivity;
.source "Settings.java"


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lcom/android/settings/Settings;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x9
    name = "DevelopmentSettingsDashboardActivity"
.end annotation


# direct methods
.method public constructor <init>()V
    .registers 1

    .line 154
    invoke-direct {p0}, Lcom/android/settings/SettingsActivity;-><init>()V

    return-void
.end method


========== WIRELESS DEBUGGING FRAGMENT ==========
1:.class public Lcom/android/settings/development/WirelessDebuggingFragment;
2:.super Lcom/android/settings/dashboard/DashboardFragment;
3:.source "WirelessDebuggingFragment.java"
4-
5-# interfaces
6-.implements Lcom/android/settings/development/WirelessDebuggingEnabler$OnEnabledListener;
7-
8-
9-# annotations
10-.annotation system Ldalvik/annotation/MemberClasses;
11-    value = {
12:        Lcom/android/settings/development/WirelessDebuggingFragment$PairingCodeDialogListener;
13-    }
14-.end annotation
15-
16-
17-# static fields
18-.field public static final SEARCH_INDEX_DATA_PROVIDER:Lcom/android/settings/search/BaseSearchIndexProvider;
19-
20:.field private static sAdbIpAddressPreferenceController:Lcom/android/settings/development/AdbIpAddressPreferenceController;
21-
22-
23-# instance fields
24-.field private mAdbManager:Landroid/debug/IAdbManager;
25-
26:.field private mCodePairingPreference:Landroidx/preference/Preference;
27-
28-.field private mConnectionPort:I
29-
30:.field private mDeviceNamePreference:Landroidx/preference/Preference;
31-
32:.field private mFooterCategory:Landroidx/preference/PreferenceCategory;
33-
34-.field private mIntentFilter:Landroid/content/IntentFilter;
35-
36:.field private mIpAddrPreference:Landroidx/preference/Preference;
37-
38:.field private mOffMessagePreference:Lcom/android/settingslib/widget/FooterPreference;
39-
40:.field private mPairedDevicePreferences:Ljava/util/Map;
41-    .annotation system Ldalvik/annotation/Signature;
42-        value = {
43-            "Ljava/util/Map<",
44-            "Ljava/lang/String;",
45:            "Lcom/android/settings/development/AdbPairedDevicePreference;",
46-            ">;"
47-        }
48-    .end annotation
49-.end field
50-
51:.field private mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
52-
53-.field private mPairingCodeDialog:Lcom/android/settings/development/AdbWirelessDialog;
54-
55:.field private final mPairingCodeDialogListener:Lcom/android/settings/development/WirelessDebuggingFragment$PairingCodeDialogListener;
56-
57:.field private mPairingMethodsCategory:Landroidx/preference/PreferenceCategory;
58-
59-.field private final mReceiver:Landroid/content/BroadcastReceiver;
60-
61-.field private mWifiDebuggingEnabler:Lcom/android/settings/development/WirelessDebuggingEnabler;
62-
63-
64-# direct methods
65:.method public static synthetic $r8$lambda$-nvjgRtFnwJg3l89Zz_h9b2zXJQ(Lcom/android/settings/development/WirelessDebuggingFragment;Landroidx/preference/Preference;)Z
66-    .registers 2
67-
68-    .line 0
69:    invoke-direct {p0, p1}, Lcom/android/settings/development/WirelessDebuggingFragment;->lambda$addPreferences$0(Landroidx/preference/Preference;)Z
70-
71-    move-result p0
72-
73-    return p0
74-.end method
75-
76:.method public static synthetic $r8$lambda$5VR9ADBHzMoUGB_C322peP3rnBA(Lcom/android/settings/development/WirelessDebuggingFragment;Landroidx/preference/Preference;)Z
77-    .registers 2
78-
79-    .line 0
80:    invoke-direct {p0, p1}, Lcom/android/settings/development/WirelessDebuggingFragment;->lambda$updatePairedDevicePreferences$3(Landroidx/preference/Preference;)Z
81-
82-    move-result p0
83-
84-    return p0
85-.end method
86-
87:.method public static synthetic $r8$lambda$QhVIqKfZwP6xMv4yN4YMw-blY0E(Lcom/android/settings/development/WirelessDebuggingFragment;Landroidx/preference/Preference;)Z
88-    .registers 2
89-
90-    .line 0
91:    invoke-direct {p0, p1}, Lcom/android/settings/development/WirelessDebuggingFragment;->lambda$updatePairedDevicePreferences$1(Landroidx/preference/Preference;)Z
92-
93-    move-result p0
94-
95-    return p0
96-.end method
97-
98:.method public static synthetic $r8$lambda$lJCINqMpPjWA1Yg1DmQwrRdmpp4(Lcom/android/settings/development/WirelessDebuggingFragment;Ljava/util/Map;Ljava/util/Map$Entry;)Z
99-    .registers 3
100-
101-    .line 0
102:    invoke-direct {p0, p1, p2}, Lcom/android/settings/development/WirelessDebuggingFragment;->lambda$updatePairedDevicePreferences$2(Ljava/util/Map;Ljava/util/Map$Entry;)Z
103-
104-    move-result p0
105-
106-    return p0
107-.end method
108-
109:.method static bridge synthetic -$$Nest$fgetmAdbManager(Lcom/android/settings/development/WirelessDebuggingFragment;)Landroid/debug/IAdbManager;
110-    .registers 1
111-
112-    .line 0
113:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mAdbManager:Landroid/debug/IAdbManager;
114-
115-    return-object p0
116-.end method
117-
118:.method static bridge synthetic -$$Nest$fgetmIpAddrPreference(Lcom/android/settings/development/WirelessDebuggingFragment;)Landroidx/preference/Preference;
119-    .registers 1
120-
121-    .line 0
122:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIpAddrPreference:Landroidx/preference/Preference;
123-
124-    return-object p0
125-.end method
126-
127:.method static bridge synthetic -$$Nest$fgetmPairingCodeDialog(Lcom/android/settings/development/WirelessDebuggingFragment;)Lcom/android/settings/development/AdbWirelessDialog;
128-    .registers 1
129-
130-    .line 0
131:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingCodeDialog:Lcom/android/settings/development/AdbWirelessDialog;
132-
133-    return-object p0
134-.end method
135-
136:.method static bridge synthetic -$$Nest$fputmPairingCodeDialog(Lcom/android/settings/development/WirelessDebuggingFragment;Lcom/android/settings/development/AdbWirelessDialog;)V
137-    .registers 2
138-
139-    .line 0
140:    iput-object p1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingCodeDialog:Lcom/android/settings/development/AdbWirelessDialog;
141-
142-    return-void
143-.end method
144-
145:.method static bridge synthetic -$$Nest$mupdatePairedDevicePreferences(Lcom/android/settings/development/WirelessDebuggingFragment;Ljava/util/Map;)V
146-    .registers 2
147-
148-    .line 0
149:    invoke-direct {p0, p1}, Lcom/android/settings/development/WirelessDebuggingFragment;->updatePairedDevicePreferences(Ljava/util/Map;)V
150-
151-    return-void
152-.end method
153-
154:.method static bridge synthetic -$$Nest$sfgetsAdbIpAddressPreferenceController()Lcom/android/settings/development/AdbIpAddressPreferenceController;
155-    .registers 1
156-
157-    .line 0
158:    sget-object v0, Lcom/android/settings/development/WirelessDebuggingFragment;->sAdbIpAddressPreferenceController:Lcom/android/settings/development/AdbIpAddressPreferenceController;
159-
160-    return-object v0
161-.end method
162-
163:.method static constructor <clinit>()V
164-    .registers 2
165-
166-    .line 479
167:    new-instance v0, Lcom/android/settings/development/WirelessDebuggingFragment$2;
168-
169-    const v1, 0x7f16001f
170-
171:    invoke-direct {v0, v1}, Lcom/android/settings/development/WirelessDebuggingFragment$2;-><init>(I)V
172-
173:    sput-object v0, Lcom/android/settings/development/WirelessDebuggingFragment;->SEARCH_INDEX_DATA_PROVIDER:Lcom/android/settings/search/BaseSearchIndexProvider;
174-
175-    return-void
176-.end method
177-
178:.method public constructor <init>()V
179-    .registers 2
180-
181-    .line 63
182:    invoke-direct {p0}, Lcom/android/settings/dashboard/DashboardFragment;-><init>()V
183-
184-    .line 90
185:    new-instance v0, Lcom/android/settings/development/WirelessDebuggingFragment$PairingCodeDialogListener;
186-
187:    invoke-direct {v0, p0}, Lcom/android/settings/development/WirelessDebuggingFragment$PairingCodeDialogListener;-><init>(Lcom/android/settings/development/WirelessDebuggingFragment;)V
188-
189:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingCodeDialogListener:Lcom/android/settings/development/WirelessDebuggingFragment$PairingCodeDialogListener;
190-
191-    .line 107
192:    new-instance v0, Lcom/android/settings/development/WirelessDebuggingFragment$1;
193-
194:    invoke-direct {v0, p0}, Lcom/android/settings/development/WirelessDebuggingFragment$1;-><init>(Lcom/android/settings/development/WirelessDebuggingFragment;)V
195-
196:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mReceiver:Landroid/content/BroadcastReceiver;
197-
198-    return-void
199-.end method
200-
201:.method static synthetic access$000(Lcom/android/settings/development/WirelessDebuggingFragment;I)V
202-    .registers 2
203-
204-    .line 63
205:    invoke-virtual {p0, p1}, Lcom/android/settings/SettingsPreferenceFragment;->removeDialog(I)V
206-
207-    return-void
208-.end method
209-
210:.method static synthetic access$100(Lcom/android/settings/development/WirelessDebuggingFragment;I)V
211-    .registers 2
212-
213-    .line 63
214:    invoke-virtual {p0, p1}, Lcom/android/settings/SettingsPreferenceFragment;->removeDialog(I)V
215-
216-    return-void
217-.end method
218-
219:.method static synthetic access$200(Lcom/android/settings/development/WirelessDebuggingFragment;I)V
220-    .registers 2
221-
222-    .line 63
223:    invoke-virtual {p0, p1}, Lcom/android/settings/SettingsPreferenceFragment;->showDialog(I)V
224-
225-    return-void
226-.end method
227-
228:.method private addPreferences()V
229-    .registers 3
230-
231:    const-string v0, "adb_device_name_pref"
232-
233-    .line 195
234:    invoke-virtual {p0, v0}, Lcom/android/settings/core/InstrumentedPreferenceFragment;->findPreference(Ljava/lang/CharSequence;)Landroidx/preference/Preference;
235-
236-    move-result-object v0
237-
238:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mDeviceNamePreference:Landroidx/preference/Preference;
239-
240-    const-string v0, "adb_ip_addr_pref"
241-
242-    .line 197
243:    invoke-virtual {p0, v0}, Lcom/android/settings/core/InstrumentedPreferenceFragment;->findPreference(Ljava/lang/CharSequence;)Landroidx/preference/Preference;
244-
245-    move-result-object v0
246-
247:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIpAddrPreference:Landroidx/preference/Preference;
248-
249-    const-string v0, "adb_pairing_methods_category"
250-
251-    .line 199
252:    invoke-virtual {p0, v0}, Lcom/android/settings/core/InstrumentedPreferenceFragment;->findPreference(Ljava/lang/CharSequence;)Landroidx/preference/Preference;
253-
254-    move-result-object v0
255-
256:    check-cast v0, Landroidx/preference/PreferenceCategory;
257-
258:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingMethodsCategory:Landroidx/preference/PreferenceCategory;
259-
260-    const-string v0, "adb_pair_method_code_pref"
261-
262-    .line 201
263:    invoke-virtual {p0, v0}, Lcom/android/settings/core/InstrumentedPreferenceFragment;->findPreference(Ljava/lang/CharSequence;)Landroidx/preference/Preference;
264-
265-    move-result-object v0
266-
267:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mCodePairingPreference:Landroidx/preference/Preference;
268-
269-    .line 202
270:    new-instance v1, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda0;
271-
272:    invoke-direct {v1, p0}, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda0;-><init>(Lcom/android/settings/development/WirelessDebuggingFragment;)V
273-
274:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setOnPreferenceClickListener(Landroidx/preference/Preference$OnPreferenceClickListener;)V
275-
276:    const-string v0, "adb_paired_devices_category"
277-
278-    .line 208
279:    invoke-virtual {p0, v0}, Lcom/android/settings/core/InstrumentedPreferenceFragment;->findPreference(Ljava/lang/CharSequence;)Landroidx/preference/Preference;
280-
281-    move-result-object v0
282-
283:    check-cast v0, Landroidx/preference/PreferenceCategory;
284-
285:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
286-
287-    const-string v0, "adb_wireless_footer_category"
288-
289-    .line 210
290:    invoke-virtual {p0, v0}, Lcom/android/settings/core/InstrumentedPreferenceFragment;->findPreference(Ljava/lang/CharSequence;)Landroidx/preference/Preference;
291-
292-    move-result-object v0
293-
294:    check-cast v0, Landroidx/preference/PreferenceCategory;
295-
296:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mFooterCategory:Landroidx/preference/PreferenceCategory;
297-
298-    .line 212
299:    new-instance v1, Lcom/android/settingslib/widget/FooterPreference;
300-
301-    .line 213
302:    invoke-virtual {v0}, Landroidx/preference/Preference;->getContext()Landroid/content/Context;
303-
304-    move-result-object v0
305-
306:    invoke-direct {v1, v0}, Lcom/android/settingslib/widget/FooterPreference;-><init>(Landroid/content/Context;)V
307-
308:    iput-object v1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mOffMessagePreference:Lcom/android/settingslib/widget/FooterPreference;
309-
310-    const v0, 0x7f040209
311-
312-    .line 214
313:    invoke-virtual {p0, v0}, Landroidx/fragment/app/Fragment;->getText(I)Ljava/lang/CharSequence;
314-
315-    move-result-object v0
316-
317-    .line 215
318:    iget-object v1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mOffMessagePreference:Lcom/android/settingslib/widget/FooterPreference;
319-
320:    invoke-virtual {v1, v0}, Landroidx/preference/Preference;->setTitle(Ljava/lang/CharSequence;)V
321-
322-    .line 216
323:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mFooterCategory:Landroidx/preference/PreferenceCategory;
324-
325:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mOffMessagePreference:Lcom/android/settingslib/widget/FooterPreference;
326-
327:    invoke-virtual {v0, p0}, Landroidx/preference/PreferenceGroup;->addPreference(Landroidx/preference/Preference;)Z
328-
329-    return-void
330-.end method
331-
332:.method private static buildPreferenceControllers(Landroid/content/Context;Landroid/app/Activity;Lcom/android/settings/development/WirelessDebuggingFragment;Lcom/android/settingslib/core/lifecycle/Lifecycle;)Ljava/util/List;
333-    .registers 4
334-    .annotation system Ldalvik/annotation/Signature;
335-        value = {
336-            "(",
337-            "Landroid/content/Context;",
338-            "Landroid/app/Activity;",
339:            "Lcom/android/settings/development/WirelessDebuggingFragment;",
340-            "Lcom/android/settingslib/core/lifecycle/Lifecycle;",
341-            ")",
342-            "Ljava/util/List<",
343:            "Lcom/android/settingslib/core/AbstractPreferenceController;",
344-            ">;"
345-        }
346-    .end annotation
347-
348-    .line 299
349-    new-instance p1, Ljava/util/ArrayList;
350-
351-    invoke-direct {p1}, Ljava/util/ArrayList;-><init>()V
352-
353-    .line 300
354:    new-instance p2, Lcom/android/settings/development/AdbIpAddressPreferenceController;
355-
356:    invoke-direct {p2, p0, p3}, Lcom/android/settings/development/AdbIpAddressPreferenceController;-><init>(Landroid/content/Context;Lcom/android/settingslib/core/lifecycle/Lifecycle;)V
357-
358:    sput-object p2, Lcom/android/settings/development/WirelessDebuggingFragment;->sAdbIpAddressPreferenceController:Lcom/android/settings/development/AdbIpAddressPreferenceController;
359-
360-    .line 302
361-    invoke-interface {p1, p2}, Ljava/util/List;->add(Ljava/lang/Object;)Z
362-
363-    return-object p1
364-.end method
365-
366:.method private synthetic lambda$addPreferences$0(Landroidx/preference/Preference;)Z
367-    .registers 2
368-
369-    const/4 p1, 0x0
370-
371-    .line 203
372:    invoke-virtual {p0, p1}, Lcom/android/settings/SettingsPreferenceFragment;->showDialog(I)V
373-
374-    const/4 p0, 0x1
375-
376-    return p0
377-.end method
378-
379:.method private synthetic lambda$updatePairedDevicePreferences$1(Landroidx/preference/Preference;)Z
380-    .registers 2
381-
382-    .line 373
383:    check-cast p1, Lcom/android/settings/development/AdbPairedDevicePreference;
384-
385-    .line 375
386:    invoke-direct {p0, p1}, Lcom/android/settings/development/WirelessDebuggingFragment;->launchPairedDeviceDetailsFragment(Lcom/android/settings/development/AdbPairedDevicePreference;)V
387-
388-    const/4 p0, 0x1
389-
390-    return p0
391-.end method
392-
393:.method private synthetic lambda$updatePairedDevicePreferences$2(Ljava/util/Map;Ljava/util/Map$Entry;)Z
394-    .registers 4
395-
396-    .line 383
397-    invoke-interface {p2}, Ljava/util/Map$Entry;->getKey()Ljava/lang/Object;
398-
--
403-    move-result-object v0
404-
405-    if-nez v0, :cond_17
406-
407-    .line 384
408:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
409-
410-    invoke-interface {p2}, Ljava/util/Map$Entry;->getValue()Ljava/lang/Object;
411-
412-    move-result-object p1
413-
414:    check-cast p1, Landroidx/preference/Preference;
415-
416:    invoke-virtual {p0, p1}, Landroidx/preference/PreferenceGroup;->removePreference(Landroidx/preference/Preference;)Z
417-
418-    const/4 p0, 0x1
419-
420-    return p0
421-
--
423-    :cond_17
424-    invoke-interface {p2}, Ljava/util/Map$Entry;->getValue()Ljava/lang/Object;
425-
426-    move-result-object p0
427-
428:    check-cast p0, Lcom/android/settings/development/AdbPairedDevicePreference;
429-
430-    .line 390
431-    invoke-interface {p2}, Ljava/util/Map$Entry;->getKey()Ljava/lang/Object;
432-
433-    move-result-object p2
434-
435-    invoke-interface {p1, p2}, Ljava/util/Map;->get(Ljava/lang/Object;)Ljava/lang/Object;
436-
437-    move-result-object p1
438-
439:    check-cast p1, Landroid/debug/PairDevice;
440-
441:    invoke-virtual {p0, p1}, Lcom/android/settings/development/AdbPairedDevicePreference;->setPairedDevice(Landroid/debug/PairDevice;)V
442-
443-    .line 391
444:    invoke-virtual {p0}, Lcom/android/settings/development/AdbPairedDevicePreference;->refresh()V
445-
446-    const/4 p0, 0x0
447-
448-    return p0
449-.end method
450-
451:.method private synthetic lambda$updatePairedDevicePreferences$3(Landroidx/preference/Preference;)Z
452-    .registers 2
453-
454-    .line 406
455:    check-cast p1, Lcom/android/settings/development/AdbPairedDevicePreference;
456-
457-    .line 408
458:    invoke-direct {p0, p1}, Lcom/android/settings/development/WirelessDebuggingFragment;->launchPairedDeviceDetailsFragment(Lcom/android/settings/development/AdbPairedDevicePreference;)V
459-
460-    const/4 p0, 0x1
461-
462-    return p0
463-.end method
464-
465:.method private launchPairedDeviceDetailsFragment(Lcom/android/settings/development/AdbPairedDevicePreference;)V
466-    .registers 4
467-
468-    .line 419
469:    invoke-virtual {p1}, Landroidx/preference/Preference;->getExtras()Landroid/os/Bundle;
470-
471-    move-result-object v0
472-
473:    invoke-virtual {p1, v0}, Lcom/android/settings/development/AdbPairedDevicePreference;->savePairedDeviceToExtras(Landroid/os/Bundle;)V
474-
475-    .line 420
476-    new-instance v0, Lcom/android/settings/core/SubSettingLauncher;
477-
478:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getContext()Landroid/content/Context;
479-
480-    move-result-object v1
481-
482-    invoke-direct {v0, v1}, Lcom/android/settings/core/SubSettingLauncher;-><init>(Landroid/content/Context;)V
483-
--
486-    .line 421
487-    invoke-virtual {v0, v1}, Lcom/android/settings/core/SubSettingLauncher;->setTitleRes(I)Lcom/android/settings/core/SubSettingLauncher;
488-
489-    move-result-object v0
490-
491:    const-class v1, Lcom/android/settings/development/AdbDeviceDetailsFragment;
492-
493-    .line 422
494-    invoke-virtual {v1}, Ljava/lang/Class;->getName()Ljava/lang/String;
495-
496-    move-result-object v1
--
498-    invoke-virtual {v0, v1}, Lcom/android/settings/core/SubSettingLauncher;->setDestination(Ljava/lang/String;)Lcom/android/settings/core/SubSettingLauncher;
499-
500-    move-result-object v0
501-
502-    .line 423
503:    invoke-virtual {p1}, Landroidx/preference/Preference;->getExtras()Landroid/os/Bundle;
504-
505-    move-result-object p1
506-
507-    invoke-virtual {v0, p1}, Lcom/android/settings/core/SubSettingLauncher;->setArguments(Landroid/os/Bundle;)Lcom/android/settings/core/SubSettingLauncher;
508-
509-    move-result-object p1
510-
511-    .line 424
512:    invoke-virtual {p0}, Lcom/android/settings/development/WirelessDebuggingFragment;->getMetricsCategory()I
513-
514-    move-result v0
515-
516-    invoke-virtual {p1, v0}, Lcom/android/settings/core/SubSettingLauncher;->setSourceMetricsCategory(I)Lcom/android/settings/core/SubSettingLauncher;
517-
518-    move-result-object p1
519-
520-    const/4 v0, 0x0
521-
522-    .line 425
523:    invoke-virtual {p1, p0, v0}, Lcom/android/settings/core/SubSettingLauncher;->setResultListener(Landroidx/fragment/app/Fragment;I)Lcom/android/settings/core/SubSettingLauncher;
524-
525-    move-result-object p0
526-
527-    .line 426
528-    invoke-virtual {p0}, Lcom/android/settings/core/SubSettingLauncher;->launch()V
529-
530-    return-void
531-.end method
532-
533:.method private showDebuggingPreferences()V
534-    .registers 3
535-
536-    .line 347
537:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mDeviceNamePreference:Landroidx/preference/Preference;
538-
539-    const/4 v1, 0x1
540-
541:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
542-
543-    .line 348
544:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIpAddrPreference:Landroidx/preference/Preference;
545-
546:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
547-
548-    .line 349
549:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingMethodsCategory:Landroidx/preference/PreferenceCategory;
550-
551:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
552-
553-    .line 350
554:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
555-
556:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
557-
558-    .line 351
559:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mFooterCategory:Landroidx/preference/PreferenceCategory;
560-
561-    const/4 v0, 0x0
562-
563:    invoke-virtual {p0, v0}, Landroidx/preference/Preference;->setVisible(Z)V
564-
565-    return-void
566-.end method
567-
568:.method private showOffMessage()V
569-    .registers 3
570-
571-    .line 339
572:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mDeviceNamePreference:Landroidx/preference/Preference;
573-
574-    const/4 v1, 0x0
575-
576:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
577-
578-    .line 340
579:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIpAddrPreference:Landroidx/preference/Preference;
580-
581:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
582-
583-    .line 341
584:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingMethodsCategory:Landroidx/preference/PreferenceCategory;
585-
586:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
587-
588-    .line 342
589:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
590-
591:    invoke-virtual {v0, v1}, Landroidx/preference/Preference;->setVisible(Z)V
592-
593-    .line 343
594:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mFooterCategory:Landroidx/preference/PreferenceCategory;
595-
596-    const/4 v0, 0x1
597-
598:    invoke-virtual {p0, v0}, Landroidx/preference/Preference;->setVisible(Z)V
599-
600-    return-void
601-.end method
602-
603:.method private updatePairedDevicePreferences(Ljava/util/Map;)V
604-    .registers 6
605-    .annotation system Ldalvik/annotation/Signature;
606-        value = {
607-            "(",
608-            "Ljava/util/Map<",
609-            "Ljava/lang/String;",
610:            "Landroid/debug/PairDevice;",
611-            ">;)V"
612-        }
613-    .end annotation
614-
615-    if-nez p1, :cond_8
616-
617-    .line 358
618:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
619-
620:    invoke-virtual {p0}, Landroidx/preference/PreferenceGroup;->removeAll()V
621-
622-    return-void
623-
624-    .line 361
625-    :cond_8
626:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicePreferences:Ljava/util/Map;
627-
628-    if-nez v0, :cond_13
629-
630-    .line 362
631-    new-instance v0, Ljava/util/HashMap;
632-
633-    invoke-direct {v0}, Ljava/util/HashMap;-><init>()V
634-
635:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicePreferences:Ljava/util/Map;
636-
637-    .line 364
638-    :cond_13
639:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicePreferences:Ljava/util/Map;
640-
641-    invoke-interface {v0}, Ljava/util/Map;->isEmpty()Z
642-
643-    move-result v0
644-
--
665-    move-result-object v0
666-
667-    check-cast v0, Ljava/util/Map$Entry;
668-
669-    .line 366
670:    new-instance v1, Lcom/android/settings/development/AdbPairedDevicePreference;
671-
672-    .line 367
673-    invoke-interface {v0}, Ljava/util/Map$Entry;->getValue()Ljava/lang/Object;
674-
675-    move-result-object v2
676-
677:    check-cast v2, Landroid/debug/PairDevice;
678-
679:    iget-object v3, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
680-
681-    .line 368
682:    invoke-virtual {v3}, Landroidx/preference/Preference;->getContext()Landroid/content/Context;
683-
684-    move-result-object v3
685-
686:    invoke-direct {v1, v2, v3}, Lcom/android/settings/development/AdbPairedDevicePreference;-><init>(Landroid/debug/PairDevice;Landroid/content/Context;)V
687-
688-    .line 369
689:    iget-object v2, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicePreferences:Ljava/util/Map;
690-
691-    .line 370
692-    invoke-interface {v0}, Ljava/util/Map$Entry;->getKey()Ljava/lang/Object;
693-
694-    move-result-object v0
--
697-
698-    .line 369
699-    invoke-interface {v2, v0, v1}, Ljava/util/Map;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
700-
701-    .line 372
702:    new-instance v0, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda1;
703-
704:    invoke-direct {v0, p0}, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda1;-><init>(Lcom/android/settings/development/WirelessDebuggingFragment;)V
705-
706:    invoke-virtual {v1, v0}, Landroidx/preference/Preference;->setOnPreferenceClickListener(Landroidx/preference/Preference$OnPreferenceClickListener;)V
707-
708-    .line 378
709:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
710-
711:    invoke-virtual {v0, v1}, Landroidx/preference/PreferenceGroup;->addPreference(Landroidx/preference/Preference;)Z
712-
713-    goto :goto_23
714-
715-    .line 382
716-    :cond_59
717:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicePreferences:Ljava/util/Map;
718-
719-    invoke-interface {v0}, Ljava/util/Map;->entrySet()Ljava/util/Set;
720-
721-    move-result-object v0
722-
723:    new-instance v1, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda2;
724-
725:    invoke-direct {v1, p0, p1}, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda2;-><init>(Lcom/android/settings/development/WirelessDebuggingFragment;Ljava/util/Map;)V
726-
727-    invoke-interface {v0, v1}, Ljava/util/Set;->removeIf(Ljava/util/function/Predicate;)Z
728-
729-    .line 397
730-    invoke-interface {p1}, Ljava/util/Map;->entrySet()Ljava/util/Set;
--
748-    move-result-object v0
749-
750-    check-cast v0, Ljava/util/Map$Entry;
751-
752-    .line 398
753:    iget-object v1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicePreferences:Ljava/util/Map;
754-
755-    invoke-interface {v0}, Ljava/util/Map$Entry;->getKey()Ljava/lang/Object;
756-
757-    move-result-object v2
758-
--
761-    move-result-object v1
762-
763-    if-nez v1, :cond_6f
764-
765-    .line 399
766:    new-instance v1, Lcom/android/settings/development/AdbPairedDevicePreference;
767-
768-    .line 400
769-    invoke-interface {v0}, Ljava/util/Map$Entry;->getValue()Ljava/lang/Object;
770-
771-    move-result-object v2
772-
773:    check-cast v2, Landroid/debug/PairDevice;
774-
775:    iget-object v3, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
776-
777-    .line 401
778:    invoke-virtual {v3}, Landroidx/preference/Preference;->getContext()Landroid/content/Context;
779-
780-    move-result-object v3
781-
782:    invoke-direct {v1, v2, v3}, Lcom/android/settings/development/AdbPairedDevicePreference;-><init>(Landroid/debug/PairDevice;Landroid/content/Context;)V
783-
784-    .line 402
785:    iget-object v2, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicePreferences:Ljava/util/Map;
786-
787-    .line 403
788-    invoke-interface {v0}, Ljava/util/Map$Entry;->getKey()Ljava/lang/Object;
789-
790-    move-result-object v0
--
793-
794-    .line 402
795-    invoke-interface {v2, v0, v1}, Ljava/util/Map;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
796-
797-    .line 405
798:    new-instance v0, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda3;
799-
800:    invoke-direct {v0, p0}, Lcom/android/settings/development/WirelessDebuggingFragment$$ExternalSyntheticLambda3;-><init>(Lcom/android/settings/development/WirelessDebuggingFragment;)V
801-
802:    invoke-virtual {v1, v0}, Landroidx/preference/Preference;->setOnPreferenceClickListener(Landroidx/preference/Preference$OnPreferenceClickListener;)V
803-
804-    .line 411
805:    iget-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairedDevicesCategory:Landroidx/preference/PreferenceCategory;
806-
807:    invoke-virtual {v0, v1}, Landroidx/preference/PreferenceGroup;->addPreference(Landroidx/preference/Preference;)Z
808-
809-    goto :goto_6f
810-
811-    :cond_b1
812-    return-void
813-.end method
814-
815-
816-# virtual methods
817:.method protected createPreferenceControllers(Landroid/content/Context;)Ljava/util/List;
818-    .registers 4
819-    .annotation system Ldalvik/annotation/Signature;
820-        value = {
821-            "(",
822-            "Landroid/content/Context;",
823-            ")",
824-            "Ljava/util/List<",
825:            "Lcom/android/settingslib/core/AbstractPreferenceController;",
826-            ">;"
827-        }
828-    .end annotation
829-
830-    .line 292
831:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getActivity()Landroidx/fragment/app/FragmentActivity;
832-
833-    move-result-object v0
834-
835-    .line 293
836:    invoke-virtual {p0}, Lcom/android/settingslib/core/lifecycle/ObservablePreferenceFragment;->getSettingsLifecycle()Lcom/android/settingslib/core/lifecycle/Lifecycle;
837-
838-    move-result-object v1
839-
840-    .line 292
841:    invoke-static {p1, v0, p0, v1}, Lcom/android/settings/development/WirelessDebuggingFragment;->buildPreferenceControllers(Landroid/content/Context;Landroid/app/Activity;Lcom/android/settings/development/WirelessDebuggingFragment;Lcom/android/settingslib/core/lifecycle/Lifecycle;)Ljava/util/List;
842-
843-    move-result-object p0
844-
845-    return-object p0
846-.end method
847-
848:.method public getDialogMetricsCategory(I)I
849-    .registers 2
850-
851-    .line 0
852-    const/16 p0, 0x728
853-
854-    return p0
855-.end method
856-
857:.method protected getLogTag()Ljava/lang/String;
858-    .registers 1
859-
860-    .line 0
861-    const-string p0, "WirelessDebuggingFrag"
862-
863-    return-object p0
864-.end method
865-
866:.method public getMetricsCategory()I
867-    .registers 1
868-
869-    .line 0
870-    const/16 p0, 0x727
871-
872-    return p0
873-.end method
874-
875:.method protected getPreferenceScreenResId()I
876-    .registers 1
877-
878-    .line 0
879-    const p0, 0x7f16001f
880-
881-    return p0
882-.end method
883-
884:.method handlePairedDeviceRequest(ILandroid/content/Intent;)V
885-    .registers 5
886-
887-    const/4 v0, -0x1
888-
889-    if-eq p1, v0, :cond_4
890-
891-    return-void
892-
893-    :cond_4
894:    const-string p1, "Processing paired device request"
895-
896-    const-string v1, "WirelessDebuggingFrag"
897-
898-    .line 434
899-    invoke-static {v1, p1}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I
--
909-
910-    goto :goto_2b
911-
912-    :cond_15
913-    :try_start_15
914:    const-string/jumbo p1, "paired_device"
915-
916-    .line 442
917-    invoke-virtual {p2, p1}, Landroid/content/Intent;->getParcelableExtra(Ljava/lang/String;)Landroid/os/Parcelable;
918-
919-    move-result-object p1
920-
921:    check-cast p1, Landroid/debug/PairDevice;
922-
923-    .line 443
924:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mAdbManager:Landroid/debug/IAdbManager;
925-
926:    iget-object p1, p1, Landroid/debug/PairDevice;->guid:Ljava/lang/String;
927-
928:    invoke-interface {p0, p1}, Landroid/debug/IAdbManager;->unpairDevice(Ljava/lang/String;)V
929-    :try_end_25
930-    .catch Landroid/os/RemoteException; {:try_start_15 .. :try_end_25} :catch_26
931-
932-    goto :goto_2b
933-
934-    :catch_26
935:    const-string p0, "Unable to forget the device"
936-
937-    .line 445
938-    invoke-static {v1, p0}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;)I
939-
940-    :goto_2b
941-    return-void
942-.end method
943-
944:.method handlePairingDeviceRequest(ILandroid/content/Intent;)V
945-    .registers 4
946-
947-    const/4 v0, -0x1
948-
949-    if-eq p1, v0, :cond_4
--
962-
963-    if-eq p1, p2, :cond_16
964-
965-    const-string p0, "WirelessDebuggingFrag"
966-
967:    const-string p1, "Successfully paired device"
968-
969-    .line 464
970-    invoke-static {p0, p1}, Landroid/util/Log;->d(Ljava/lang/String;Ljava/lang/String;)I
971-
972-    goto :goto_1a
973-
974-    :cond_16
975-    const/4 p1, 0x2
976-
977-    .line 461
978:    invoke-virtual {p0, p1}, Lcom/android/settings/SettingsPreferenceFragment;->showDialog(I)V
979-
980-    :goto_1a
981-    return-void
982-.end method
983-
984:.method public onActivityCreated(Landroid/os/Bundle;)V
985-    .registers 5
986-
987-    .line 174
988:    invoke-super {p0, p1}, Lcom/android/settings/SettingsPreferenceFragment;->onActivityCreated(Landroid/os/Bundle;)V
989-
990-    .line 175
991:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getActivity()Landroidx/fragment/app/FragmentActivity;
992-
993-    move-result-object p1
994-
995-    check-cast p1, Lcom/android/settings/SettingsActivity;
996-
--
998-    invoke-virtual {p1}, Lcom/android/settings/SettingsActivity;->getSwitchBar()Lcom/android/settings/widget/SettingsMainSwitchBar;
999-
1000-    move-result-object v0
1001-
1002-    .line 177
1003:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getContext()Landroid/content/Context;
1004-
1005-    move-result-object v1
1006-
1007-    const v2, 0x7f0417ac
1008-
--
1018-    new-instance v2, Lcom/android/settings/widget/MainSwitchBarController;
1019-
1020-    invoke-direct {v2, v0}, Lcom/android/settings/widget/MainSwitchBarController;-><init>(Lcom/android/settings/widget/SettingsMainSwitchBar;)V
1021-
1022-    .line 180
1023:    invoke-virtual {p0}, Lcom/android/settingslib/core/lifecycle/ObservablePreferenceFragment;->getSettingsLifecycle()Lcom/android/settingslib/core/lifecycle/Lifecycle;
1024-
1025-    move-result-object v0
1026-
1027-    invoke-direct {v1, p1, v2, p0, v0}, Lcom/android/settings/development/WirelessDebuggingEnabler;-><init>(Landroid/content/Context;Lcom/android/settings/widget/SwitchWidgetController;Lcom/android/settings/development/WirelessDebuggingEnabler$OnEnabledListener;Lcom/android/settingslib/core/lifecycle/Lifecycle;)V
1028-
1029:    iput-object v1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mWifiDebuggingEnabler:Lcom/android/settings/development/WirelessDebuggingEnabler;
1030-
1031-    return-void
1032-.end method
1033-
1034:.method public onActivityResult(IILandroid/content/Intent;)V
1035-    .registers 5
1036-
1037-    .line 244
1038:    invoke-super {p0, p1, p2, p3}, Lcom/android/settings/dashboard/DashboardFragment;->onActivityResult(IILandroid/content/Intent;)V
1039-
1040-    if-nez p1, :cond_9
1041-
1042-    .line 247
1043:    invoke-virtual {p0, p2, p3}, Lcom/android/settings/development/WirelessDebuggingFragment;->handlePairedDeviceRequest(ILandroid/content/Intent;)V
1044-
1045-    goto :goto_f
1046-
1047-    :cond_9
1048-    const/4 v0, 0x1
1049-
1050-    if-ne p1, v0, :cond_f
1051-
1052-    .line 249
1053:    invoke-virtual {p0, p2, p3}, Lcom/android/settings/development/WirelessDebuggingFragment;->handlePairingDeviceRequest(ILandroid/content/Intent;)V
1054-
1055-    :cond_f
1056-    :goto_f
1057-    return-void
1058-.end method
1059-
1060:.method public onAttach(Landroid/content/Context;)V
1061-    .registers 2
1062-
1063-    .line 168
1064:    invoke-super {p0, p1}, Lcom/android/settings/dashboard/DashboardFragment;->onAttach(Landroid/content/Context;)V
1065-
1066-    .line 169
1067:    const-class p1, Lcom/android/settings/development/AdbQrCodePreferenceController;
1068-
1069:    invoke-virtual {p0, p1}, Lcom/android/settings/dashboard/DashboardFragment;->use(Ljava/lang/Class;)Lcom/android/settingslib/core/AbstractPreferenceController;
1070-
1071-    move-result-object p1
1072-
1073:    check-cast p1, Lcom/android/settings/development/AdbQrCodePreferenceController;
1074-
1075:    invoke-virtual {p1, p0}, Lcom/android/settings/development/AdbQrCodePreferenceController;->setParentFragment(Landroidx/fragment/app/Fragment;)V
1076-
1077-    return-void
1078-.end method
1079-
1080:.method public onCreate(Landroid/os/Bundle;)V
1081-    .registers 3
1082-
1083-    .line 185
1084:    invoke-super {p0, p1}, Lcom/android/settings/dashboard/DashboardFragment;->onCreate(Landroid/os/Bundle;)V
1085-
1086-    .line 187
1087:    invoke-direct {p0}, Lcom/android/settings/development/WirelessDebuggingFragment;->addPreferences()V
1088-
1089-    .line 188
1090-    new-instance p1, Landroid/content/IntentFilter;
1091-
1092:    const-string v0, "com.android.server.adb.WIRELESS_DEBUG_PAIRED_DEVICES"
1093-
1094-    invoke-direct {p1, v0}, Landroid/content/IntentFilter;-><init>(Ljava/lang/String;)V
1095-
1096:    iput-object p1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIntentFilter:Landroid/content/IntentFilter;
1097-
1098-    const-string v0, "com.android.server.adb.WIRELESS_DEBUG_STATUS"
1099-
1100-    .line 189
1101-    invoke-virtual {p1, v0}, Landroid/content/IntentFilter;->addAction(Ljava/lang/String;)V
1102-
1103-    .line 190
1104:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIntentFilter:Landroid/content/IntentFilter;
1105-
1106-    const-string p1, "com.android.server.adb.WIRELESS_DEBUG_PAIRING_RESULT"
1107-
1108-    invoke-virtual {p0, p1}, Landroid/content/IntentFilter;->addAction(Ljava/lang/String;)V
1109-
1110-    return-void
1111-.end method
1112-
1113:.method public onCreateDialog(I)Landroid/app/Dialog;
1114-    .registers 5
1115-
1116-    .line 265
1117:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getActivity()Landroidx/fragment/app/FragmentActivity;
1118-
1119-    move-result-object v0
1120-
1121-    const/4 v1, 0x0
1122-
1123-    if-nez p1, :cond_a
1124-
1125-    .line 267
1126:    iget-object v2, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingCodeDialogListener:Lcom/android/settings/development/WirelessDebuggingFragment$PairingCodeDialogListener;
1127-
1128-    goto :goto_b
1129-
1130-    :cond_a
1131-    move-object v2, v1
--
1137-    move-result-object v0
1138-
1139-    if-nez p1, :cond_2b
1140-
1141-    .line 269
1142:    iput-object v0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingCodeDialog:Lcom/android/settings/development/AdbWirelessDialog;
1143-
1144-    .line 271
1145-    :try_start_13
1146:    iget-object v2, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mAdbManager:Landroid/debug/IAdbManager;
1147-
1148-    invoke-interface {v2}, Landroid/debug/IAdbManager;->enablePairingByPairingCode()V
1149-    :try_end_18
1150-    .catch Landroid/os/RemoteException; {:try_start_13 .. :try_end_18} :catch_19
1151-
--
1158-
1159-    .line 273
1160-    invoke-static {v0, v2}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;)I
1161-
1162-    .line 274
1163:    iput-object v1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mPairingCodeDialog:Lcom/android/settings/development/AdbWirelessDialog;
1164-
1165-    .line 275
1166:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getActivity()Landroidx/fragment/app/FragmentActivity;
1167-
1168-    move-result-object v0
1169-
1170-    const/4 v2, 0x2
1171-
--
1179-
1180-    return-object v0
1181-
1182-    .line 282
1183-    :cond_2e
1184:    invoke-super {p0, p1}, Lcom/android/settings/SettingsPreferenceFragment;->onCreateDialog(I)Landroid/app/Dialog;
1185-
1186-    move-result-object p0
1187-
1188-    return-object p0
1189-.end method
1190-
1191:.method public onDestroyView()V
1192-    .registers 1
1193-
1194-    .line 221
1195:    invoke-super {p0}, Landroidx/preference/PreferenceFragmentCompat;->onDestroyView()V
1196-
1197-    .line 223
1198:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mWifiDebuggingEnabler:Lcom/android/settings/development/WirelessDebuggingEnabler;
1199-
1200-    invoke-virtual {p0}, Lcom/android/settings/development/WirelessDebuggingEnabler;->teardownSwitchController()V
1201-
1202-    return-void
1203-.end method
1204-
1205:.method public onEnabled(Z)V
1206-    .registers 8
1207-
1208-    const-string v0, "WirelessDebuggingFrag"
1209-
1210-    if-eqz p1, :cond_5e
1211-
1212-    .line 315
1213:    invoke-direct {p0}, Lcom/android/settings/development/WirelessDebuggingFragment;->showDebuggingPreferences()V
1214-
1215-    const-string p1, "adb"
1216-
1217-    .line 316
1218-    invoke-static {p1}, Landroid/os/ServiceManager;->getService(Ljava/lang/String;)Landroid/os/IBinder;
--
1221-
1222-    invoke-static {p1}, Landroid/debug/IAdbManager$Stub;->asInterface(Landroid/os/IBinder;)Landroid/debug/IAdbManager;
1223-
1224-    move-result-object p1
1225-
1226:    iput-object p1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mAdbManager:Landroid/debug/IAdbManager;
1227-
1228-    .line 319
1229-    :try_start_13
1230:    invoke-interface {p1}, Landroid/debug/IAdbManager;->getPairedDevices()[Landroid/debug/FingerprintAndPairDevice;
1231-
1232-    move-result-object p1
1233-
1234-    .line 320
1235-    new-instance v1, Ljava/util/HashMap;
--
1245-    if-ge v3, v2, :cond_2c
1246-
1247-    aget-object v4, p1, v3
1248-
1249-    .line 322
1250:    iget-object v5, v4, Landroid/debug/FingerprintAndPairDevice;->keyFingerprint:Ljava/lang/String;
1251-
1252:    iget-object v4, v4, Landroid/debug/FingerprintAndPairDevice;->device:Landroid/debug/PairDevice;
1253-
1254-    invoke-interface {v1, v5, v4}, Ljava/util/Map;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
1255-
1256-    add-int/lit8 v3, v3, 0x1
1257-
1258-    goto :goto_1e
1259-
1260-    .line 324
1261-    :cond_2c
1262:    invoke-direct {p0, v1}, Lcom/android/settings/development/WirelessDebuggingFragment;->updatePairedDevicePreferences(Ljava/util/Map;)V
1263-
1264-    .line 325
1265:    iget-object p1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mAdbManager:Landroid/debug/IAdbManager;
1266-
1267-    invoke-interface {p1}, Landroid/debug/IAdbManager;->getAdbWirelessPort()I
1268-
1269-    move-result p1
1270-
1271:    iput p1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mConnectionPort:I
1272-
1273-    if-lez p1, :cond_56
1274-
1275-    .line 327
1276-    new-instance p1, Ljava/lang/StringBuilder;
--
1279-
1280-    const-string/jumbo v1, "onEnabled(): connect_port="
1281-
1282-    invoke-virtual {p1, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;
1283-
1284:    iget v1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mConnectionPort:I
1285-
1286-    invoke-virtual {p1, v1}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;
1287-
1288-    invoke-virtual {p1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;
1289-
--
1294-    .catch Landroid/os/RemoteException; {:try_start_13 .. :try_end_50} :catch_51
1295-
1296-    goto :goto_56
1297-
1298-    :catch_51
1299:    const-string p1, "Unable to request the paired list for Adb wireless"
1300-
1301-    .line 330
1302-    invoke-static {v0, p1}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;)I
1303-
1304-    .line 332
1305-    :cond_56
1306-    :goto_56
1307:    sget-object p1, Lcom/android/settings/development/WirelessDebuggingFragment;->sAdbIpAddressPreferenceController:Lcom/android/settings/development/AdbIpAddressPreferenceController;
1308-
1309:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIpAddrPreference:Landroidx/preference/Preference;
1310-
1311:    invoke-virtual {p1, p0}, Lcom/android/settings/development/AdbIpAddressPreferenceController;->updateState(Landroidx/preference/Preference;)V
1312-
1313-    goto :goto_61
1314-
1315-    .line 334
1316-    :cond_5e
1317:    invoke-direct {p0}, Lcom/android/settings/development/WirelessDebuggingFragment;->showOffMessage()V
1318-
1319-    :goto_61
1320-    return-void
1321-.end method
1322-
1323:.method public onPause()V
1324-    .registers 2
1325-
1326-    .line 236
1327:    invoke-super {p0}, Lcom/android/settings/core/InstrumentedPreferenceFragment;->onPause()V
1328-
1329-    const/4 v0, 0x0
1330-
1331-    .line 238
1332:    invoke-virtual {p0, v0}, Lcom/android/settings/SettingsPreferenceFragment;->removeDialog(I)V
1333-
1334-    .line 239
1335:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getActivity()Landroidx/fragment/app/FragmentActivity;
1336-
1337-    move-result-object v0
1338-
1339:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mReceiver:Landroid/content/BroadcastReceiver;
1340-
1341-    invoke-virtual {v0, p0}, Landroid/app/Activity;->unregisterReceiver(Landroid/content/BroadcastReceiver;)V
1342-
1343-    return-void
1344-.end method
1345-
1346:.method public onResume()V
1347-    .registers 4
1348-
1349-    .line 228
1350:    invoke-super {p0}, Lcom/android/settings/dashboard/DashboardFragment;->onResume()V
1351-
1352-    .line 230
1353:    invoke-virtual {p0}, Landroidx/fragment/app/Fragment;->getActivity()Landroidx/fragment/app/FragmentActivity;
1354-
1355-    move-result-object v0
1356-
1357:    iget-object v1, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mReceiver:Landroid/content/BroadcastReceiver;
1358-
1359:    iget-object p0, p0, Lcom/android/settings/development/WirelessDebuggingFragment;->mIntentFilter:Landroid/content/IntentFilter;
1360-
1361-    const/4 v2, 0x2
1362-
1363-    invoke-virtual {v0, v1, p0, v2}, Landroid/app/Activity;->registerReceiver(Landroid/content/BroadcastReceiver;Landroid/content/IntentFilter;I)Landroid/content/Intent;
1364-

========== ADB PAIRED DEVICE DETAILS ==========

ERROR: The given class (com.android.settings.development.AdbPairedDeviceDetailsFragment) not found
