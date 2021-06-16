<?xml version="1.0" encoding="UTF-8"?><manifest versionCode="301150022" versionName="12.22.8.23.arm64" compileSdkVersion="30" compileSdkVersionCodename="S" package="com.google.android.googlequicksearchbox" platformBuildVersionCode="30" platformBuildVersionName="S">
  <uses-sdk minSdkVersion="23" targetSdkVersion="30"/>
  <permission label="การเข้าถึงไฟล์เสียงที่บันทึกไว้" name="com.google.android.voicesearch.AUDIO_FILE_ACCESS" protectionLevel="0x2" description="สามารถเข้าถึงการพูดที่บันทึกไว้เพื่อเป็นบันทึกสำหรับตนเอง และเพื่อการวิเคราะห์ข้อมูลเสียงดิบ"/>
  <permission name="com.google.android.googlequicksearchbox.permission.FINISH_GEL_ACTIVITY" protectionLevel="0x2"/>
  <uses-permission name="com.google.android.googlequicksearchbox.permission.FINISH_GEL_ACTIVITY"/>
  <permission name="com.google.android.apps.now.CURRENT_ACCOUNT_ACCESS" protectionLevel="0x2"/>
  <uses-permission name="com.google.android.apps.now.CURRENT_ACCOUNT_ACCESS"/>
  <permission label="Launch voice with recorded audio" name="com.google.android.googlequicksearchbox.LAUNCH_WITH_RECORDED_AUDIO" protectionLevel="0x3" description="Launch voice with recorded audio"/>
  <permission label="Launch voice search from DSP hotword" name="com.google.android.googlequicksearchbox.LAUNCH_FROM_DSP_HOTWORD" protectionLevel="0x3" description="Launch voice search from DSP hotword"/>
  <permission name="com.google.android.googlequicksearchbox.permission.LAUNCH_FROM_GMM" protectionLevel="0x2"/>
  <permission name="com.google.android.apps.now.OPT_IN_WIZARD" protectionLevel="0x3"/>
  <permission name="com.google.android.googlequicksearchbox.permission.PAUSE_HOTWORD" protectionLevel="0x3"/>
  <permission name="com.google.android.googlequicksearchbox.permission.REGISTER_SMARTSPACE" protectionLevel="0x3"/>
  <permission name="com.google.android.googlequicksearchbox.permission.C2D_MESSAGE" protectionLevel="0x2"/>
  <uses-permission name="com.google.android.googlequicksearchbox.permission.C2D_MESSAGE"/>
  <uses-permission name="com.google.android.c2dm.permission.RECEIVE"/>
  <uses-permission name="android.permission.GLOBAL_SEARCH"/>
  <uses-permission name="android.permission.READ_CONTACTS"/>
  <uses-permission name="android.permission.WRITE_CONTACTS"/>
  <uses-permission name="com.android.browser.permission.READ_HISTORY_BOOKMARKS"/>
  <uses-permission name="com.android.browser.permission.WRITE_HISTORY_BOOKMARKS"/>
  <uses-permission name="android.permission.ACCESS_NETWORK_STATE"/>
  <uses-permission name="android.permission.INTERNET"/>
  <uses-permission name="com.google.android.launcher.permission.CONTENT_REDIRECT"/>
  <uses-permission name="com.google.android.launcher.permission.READ_SETTINGS"/>
  <uses-permission name="com.google.android.launcher.permission.WRITE_SETTINGS"/>
  <uses-permission name="com.google.android.launcher.permission.RECEIVE_LAUNCH_BROADCASTS"/>
  <uses-permission name="com.google.android.launcher.permission.RECEIVE_FIRST_LOAD_BROADCAST"/>
  <uses-permission name="android.permission.USE_CREDENTIALS"/>
  <uses-permission name="android.permission.MANAGE_ACCOUNTS"/>
  <uses-permission name="android.permission.WRITE_SETTINGS"/>
  <uses-permission name="com.google.android.providers.settings.permission.READ_GSETTINGS"/>
  <uses-permission name="com.google.android.providers.settings.permission.WRITE_GSETTINGS"/>
  <uses-permission name="com.google.android.providers.gsf.permission.READ_GSERVICES"/>
  <uses-permission name="com.google.android.voicesearch.SHORTCUTS_ACCESS"/>
  <uses-permission name="com.google.android.voicesearch.ACCESS_SETTINGS"/>
  <uses-permission name="com.android.browser.permission.PRELOAD"/>
  <uses-permission name="com.google.android.ears.permission.WRITE"/>
  <uses-permission name="android.permission.BROADCAST_STICKY"/>
  <uses-permission name="android.permission.MEDIA_CONTENT_CONTROL"/>
  <uses-permission name="android.permission.INTERACT_ACROSS_USERS"/>
  <uses-permission name="android.permission.INTERACT_ACROSS_PROFILES"/>
  <uses-permission name="android.permission.FOREGROUND_SERVICE"/>
  <uses-permission name="com.google.android.googlequicksearchbox.permission.PAUSE_HOTWORD"/>
  <permission name="com.google.android.googlequicksearchbox.permission.FLUSH_LOGS" protectionLevel="0x2"/>
  <uses-permission name="android.permission.GET_PACKAGE_SIZE"/>
  <uses-feature name="android.hardware.location" required="false"/>
  <uses-feature name="android.hardware.location.gps" required="false"/>
  <uses-feature name="android.hardware.location.network" required="false"/>
  <uses-feature name="android.hardware.bluetooth" required="false"/>
  <uses-feature name="android.hardware.microphone" required="false"/>
  <uses-feature name="android.hardware.screen.portrait" required="false"/>
  <uses-feature name="android.hardware.telephony" required="false"/>
  <uses-feature name="android.hardware.touchscreen" required="false"/>
  <uses-feature name="android.hardware.fingerprint" required="false"/>
  <uses-permission name="android.permission.ACCESS_WIFI_STATE"/>
  <uses-permission-sdk-23 name="android.permission.ACCESS_NOTIFICATION_POLICY"/>
  <uses-permission name="android.permission.CHANGE_WIFI_STATE"/>
  <uses-permission name="android.permission.BLUETOOTH_ADMIN"/>
  <uses-permission name="android.permission.CHANGE_NETWORK_STATE"/>
  <uses-permission name="android.permission.READ_EXTERNAL_STORAGE"/>
  <uses-permission name="android.permission.RECEIVE_BOOT_COMPLETED"/>
  <uses-permission name="android.permission.WAKE_LOCK"/>
  <uses-permission name="android.permission.ACTIVITY_RECOGNITION"/>
  <uses-permission name="com.google.android.gms.permission.ACTIVITY_RECOGNITION"/>
  <uses-permission name="android.permission.READ_PROFILE"/>
  <uses-permission name="com.google.googlenav.friend.permission.OPT_IN"/>
  <uses-permission name="com.google.android.apps.maps.permission.PREFETCH"/>
  <uses-permission name="com.google.android.apps.maps.permission.TIMELINE_POST_VISIT_BADGE"/>
  <uses-permission name="com.google.android.apps.gmm.dev.permission.ASSISTANT_GRPC_SYNC"/>
  <uses-permission name="com.google.android.apps.gmm.dogfood.permission.ASSISTANT_GRPC_SYNC"/>
  <uses-permission name="com.google.android.apps.gmm.fishfood.permission.ASSISTANT_GRPC_SYNC"/>
  <uses-permission name="com.google.android.apps.maps.permission.ASSISTANT_GRPC_SYNC"/>
  <uses-permission name="android.permission.ACCESS_COARSE_LOCATION"/>
  <uses-permission name="android.permission.ACCESS_FINE_LOCATION"/>
  <uses-permission-sdk-23 name="android.permission.ACCESS_BACKGROUND_LOCATION"/>
  <uses-permission name="android.permission.BLUETOOTH"/>
  <uses-permission name="android.permission.CALL_PHONE"/>
  <uses-permission name="android.permission.CALL_PRIVILEGED"/>
  <uses-permission name="android.permission.GET_ACCOUNTS"/>
  <uses-permission name="android.permission.MODIFY_AUDIO_SETTINGS"/>
  <uses-permission name="android.permission.READ_CALENDAR"/>
  <uses-permission-sdk-23 name="android.permission.READ_CALL_LOG"/>
  <uses-permission name="android.permission.READ_SMS"/>
  <uses-permission name="android.permission.READ_PHONE_STATE"/>
  <uses-permission name="android.permission.READ_SYNC_SETTINGS"/>
  <uses-permission name="android.permission.RECORD_AUDIO"/>
  <uses-permission name="android.permission.SEND_SMS"/>
  <uses-permission name="android.permission.VIBRATE"/>
  <uses-permission name="android.permission.GET_TASKS"/>
  <uses-permission name="android.permission.REAL_GET_TASKS"/>
  <uses-permission name="android.permission.WRITE_CALENDAR"/>
  <uses-permission name="android.permission.WRITE_EXTERNAL_STORAGE"/>
  <uses-permission name="android.permission.WRITE_SMS"/>
  <uses-permission name="com.android.alarm.permission.SET_ALARM"/>
  <uses-permission name="com.google.android.apps.googlevoice.permission.AUTO_SEND"/>
  <uses-permission name="com.google.android.gm.permission.AUTO_SEND"/>
  <uses-permission name="com.google.android.gm.permission.READ_GMAIL"/>
  <uses-permission name="com.google.android.googleapps.permission.GOOGLE_AUTH.cp"/>
  <uses-permission name="com.google.android.googleapps.permission.GOOGLE_AUTH"/>
  <uses-permission name="com.google.android.hangouts.START_HANGOUT"/>
  <uses-permission name="com.google.android.voicesearch.AUDIO_FILE_ACCESS"/>
  <uses-permission name="android.permission.CAMERA"/>
  <uses-permission name="android.permission.FLASHLIGHT"/>
  <uses-feature name="android.hardware.camera" required="false"/>
  <uses-feature name="android.hardware.camera.autofocus" required="false"/>
  <uses-feature name="android.hardware.camera.flash" required="false"/>
  <uses-permission name="android.permission.DOWNLOAD_WITHOUT_NOTIFICATION"/>
  <uses-permission name="android.permission.MANAGE_VOICE_KEYPHRASES"/>
  <uses-permission name="android.permission.MANAGE_SOUND_TRIGGER"/>
  <uses-permission name="android.permission.SOUND_TRIGGER_RUN_IN_BATTERY_SAVER"/>
  <uses-permission name="com.android.chrome.PRERENDER_URL"/>
  <uses-permission name="android.permission.CAPTURE_AUDIO_HOTWORD"/>
  <uses-permission name="android.permission.STOP_APP_SWITCHES"/>
  <uses-permission name="android.permission.SET_WALLPAPER"/>
  <uses-permission name="android.permission.SET_WALLPAPER_HINTS"/>
  <uses-permission name="android.permission.BIND_APPWIDGET"/>
  <uses-permission name="com.android.launcher.permission.INSTALL_SHORTCUT"/>
  <uses-permission name="android.permission.USE_FINGERPRINT"/>
  <uses-permission name="android.permission.CHANGE_WIFI_MULTICAST_STATE"/>
  <uses-permission-sdk-23 name="android.permission.SYSTEM_ALERT_WINDOW"/>
  <uses-permission-sdk-23 name="android.permission.SET_MEDIA_KEY_LISTENER"/>
  <uses-permission-sdk-23 name="android.permission.SET_VOLUME_KEY_LONG_PRESS_LISTENER"/>
  <uses-permission-sdk-23 name="android.permission.MANAGE_USB"/>
  <uses-permission-sdk-23 name="android.permission.USE_FULL_SCREEN_INTENT"/>
  <uses-permission name="android.permission.PACKAGE_USAGE_STATS"/>
  <uses-permission-sdk-23 name="com.google.android.deskclock.permission.RECEIVE_ALERT_BROADCASTS"/>
  <uses-permission-sdk-23 name="android.permission.START_ACTIVITIES_FROM_BACKGROUND"/>
  <permission name="com.google.android.apps.gsa.nga.engine.stash.BROADCAST" protectionLevel="0x2"/>
  <uses-permission name="com.google.android.apps.gsa.nga.engine.stash.BROADCAST"/>
  <uses-permission name="com.google.android.apps.gsa.nga.permissions.EDIT_PREFERENCES"/>
  <uses-permission-sdk-23 name="android.permission.ANSWER_PHONE_CALLS"/>
  <uses-permission name="android.permission.NFC"/>
  <uses-permission name="com.google.android.finsky.permission.DSE"/>
  <uses-permission-sdk-23 name="android.permission.EXPAND_STATUS_BAR"/>
  <uses-permission name="android.permission.QUERY_ALL_PACKAGES"/>
  <uses-permission name="android.permission.CONTROL_INCALL_EXPERIENCE"/>
  <uses-permission name="android.permission.ENTER_CAR_MODE_PRIORITIZED"/>
  <uses-permission-sdk-23 name="android.permission.WRITE_APN_SETTINGS"/>
  <uses-permission name="com.android.chrome.permission.TRANSLATE"/>
  <uses-permission name="android.permission.SCHEDULE_EXACT_ALARM"/>
  <uses-permission name="android.permission.BLUETOOTH_CONNECT"/>
  <uses-permission name="android.permission.BLUETOOTH_SCAN"/>
  <permission label="อ่านการตั้งค่าและทางลัดหน้าแรกแล้ว" name="com.google.android.launcher.permission.READ_SETTINGS" protectionLevel="0x3" description="อนุญาตให้แอปอ่านการตั้งค่าและทางลัดในหน้าแรก"/>
  <permission label="เขียนการตั้งค่าและทางลัดหน้าแรกแล้ว" name="com.google.android.launcher.permission.WRITE_SETTINGS" protectionLevel="0x3" description="อนุญาตให้แอปเปลี่ยนการตั้งค่าและทางลัดในหน้าแรก"/>
  <permission name="com.google.android.launcher.permission.RECEIVE_LAUNCH_BROADCASTS" protectionLevel="0x2"/>
  <permission name="com.google.android.launcher.permission.RECEIVE_FIRST_LOAD_BROADCAST" protectionLevel="0x3"/>
  <permission label="ติดตั้งทางลัด" name="com.android.launcher.permission.INSTALL_SHORTCUT" protectionLevel="0x1" description="อนุญาตให้แอปเพิ่มทางลัดโดยไม่ต้องให้ผู้ใช้จัดการ"/>
  <permission name="com.google.android.apps.quartz.nga.permissions.ACCESS_LOGS" protectionLevel="0x2"/>
  <attribution label="การจดจำคำพูดของ Google" tag="transcription.voice_recognition"/>
  <permission name="com.google.android.apps.gsa.nga.permissions.EDIT_PREFERENCES" protectionLevel="0x2"/>
  <attribution label="Google พิมพ์ด้วยเสียง" tag="transcription.voice_ime"/>
  <uses-feature glEsVersion="0x20000" required="true"/>
  <application theme="Theme.Shim.Light" label="Google" icon="res/gXq.xml" name="com.google.android.apps.gsa.binaries.velvet.app.VelvetRoot_Application" manageSpaceActivity="com.google.android.apps.gsa.managespace.VelvetManageSpaceActivity" backupAgent="com.google.android.apps.gsa.staticplugins.backup.AgsaBackupAgentHelper" restoreAnyVersion="true" hardwareAccelerated="true" largeHeap="true" supportsRtl="true" requiredForAllUsers="true" multiArch="true" extractNativeLibs="false" usesCleartextTraffic="true" resizeableActivity="true" networkSecurityConfig="res/4uC.xml" roundIcon="res/gXq.xml" crossProfile="true">
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.assistant.ampactions" resource="com_google_android_libraries_assistant_ampactions_phenotype"/>
    <service name="com.google.android.libraries.phenotype.registration.PhenotypeMetadataHolderService" enabled="false" exported="false" process="">
      <intent-filter>
        <action name="com.google.android.libraries.phenotype.registration.PhenotypeMetadataHolderService"/>
      </intent-filter>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.assistant.ampactions" resource="com_google_android_libraries_assistant_ampactions_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:assistant_auto_tng_libraries_device" resource="assistant_auto_tng_libraries_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:assistant_auto_tng_libraries_user" resource="assistant_auto_tng_libraries_user_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.assistant.verticals.memory" resource="com_google_android_apps_search_assistant_verticals_memory_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.assistant.device" resource="com_google_android_apps_search_assistant_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.assistant.user" resource="com_google_android_apps_search_assistant_user_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.vr.c9" resource="com_google_vr_c9_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.faceviewer" resource="com_google_android_apps_search_faceviewer_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.personalization.footprints" resource="com_google_android_libraries_personalization_footprints_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.consent.flows.footprints" resource="com_google_android_libraries_consent_flows_footprints_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.consentverifier" resource="com_google_android_libraries_consentverifier_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.gms.icing.mdd" resource="com_google_android_gms_icing_mdd_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.search.googleapp.device" resource="com_google_android_libraries_search_googleapp_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.search.googleapp.uidevice" resource="com_google_android_libraries_search_googleapp_uidevice_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.search.googleapp.uiuser" resource="com_google_android_libraries_search_googleapp_uiuser_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.search.googleapp.user" resource="com_google_android_libraries_search_googleapp_user_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.hsi.device" resource="com_google_android_apps_search_hsi_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.onegoogle" resource="com_google_android_libraries_onegoogle_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.gsa.pcp.device" resource="com_google_android_apps_gsa_pcp_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.gsa.pcp.user" resource="com_google_android_apps_gsa_pcp_user_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.podcasts_android.device" resource="com_google_android_apps_podcasts_android_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.podcasts_android.user" resource="com_google_android_apps_podcasts_android_user_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.performance.primes" resource="com_google_android_libraries_performance_primes_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.pronunciationlearning" resource="com_google_android_apps_search_pronunciationlearning_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.ar.sceneviewer.android.device" resource="com_google_ar_sceneviewer_android_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.ar.sceneviewer.android.user" resource="com_google_ar_sceneviewer_android_user_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.soundsearch.device" resource="com_google_android_apps_search_soundsearch_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.soundsearch.user" resource="com_google_android_apps_search_soundsearch_user_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.surveys" resource="com_google_android_libraries_surveys_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.assistant.symbiote" resource="com_google_android_libraries_assistant_symbiote_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.search.device" resource="com_google_android_libraries_search_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.transcription.device" resource="com_google_android_apps_search_transcription_device_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.apps.search.transcription.uidevice" resource="com_google_android_apps_search_transcription_uidevice_registration_info"/>
      <meta-data name="com.google.android.gms.phenotype.registration.binarypb:com.google.android.libraries.search.rendering.xuikit.device" resource="com_google_android_libraries_search_rendering_xuikit_device_registration_info"/>
    </service>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:assistant_auto_tng_libraries_device" resource="assistant_auto_tng_libraries_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:assistant_auto_tng_libraries_user" resource="assistant_auto_tng_libraries_user_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.assistant.verticals.memory" resource="com_google_android_apps_search_assistant_verticals_memory_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.assistant.device" resource="com_google_android_apps_search_assistant_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.assistant.user" resource="com_google_android_apps_search_assistant_user_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.vr.c9" resource="com_google_vr_c9_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.faceviewer" resource="com_google_android_apps_search_faceviewer_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.personalization.footprints" resource="com_google_android_libraries_personalization_footprints_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.consent.flows.footprints" resource="com_google_android_libraries_consent_flows_footprints_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.consentverifier" resource="com_google_android_libraries_consentverifier_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.gms.icing.mdd" resource="com_google_android_gms_icing_mdd_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.search.googleapp.device" resource="com_google_android_libraries_search_googleapp_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.search.googleapp.uidevice" resource="com_google_android_libraries_search_googleapp_uidevice_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.search.googleapp.uiuser" resource="com_google_android_libraries_search_googleapp_uiuser_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.search.googleapp.user" resource="com_google_android_libraries_search_googleapp_user_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.hsi.device" resource="com_google_android_apps_search_hsi_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.onegoogle" resource="com_google_android_libraries_onegoogle_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.gsa.pcp.device" resource="com_google_android_apps_gsa_pcp_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.gsa.pcp.user" resource="com_google_android_apps_gsa_pcp_user_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.podcasts_android.device" resource="com_google_android_apps_podcasts_android_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.podcasts_android.user" resource="com_google_android_apps_podcasts_android_user_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.performance.primes" resource="com_google_android_libraries_performance_primes_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.pronunciationlearning" resource="com_google_android_apps_search_pronunciationlearning_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.ar.sceneviewer.android.device" resource="com_google_ar_sceneviewer_android_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.ar.sceneviewer.android.user" resource="com_google_ar_sceneviewer_android_user_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.soundsearch.device" resource="com_google_android_apps_search_soundsearch_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.soundsearch.user" resource="com_google_android_apps_search_soundsearch_user_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.surveys" resource="com_google_android_libraries_surveys_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.assistant.symbiote" resource="com_google_android_libraries_assistant_symbiote_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.search.device" resource="com_google_android_libraries_search_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.transcription.device" resource="com_google_android_apps_search_transcription_device_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.apps.search.transcription.uidevice" resource="com_google_android_apps_search_transcription_uidevice_phenotype"/>
    <meta-data name="com.google.android.gms.phenotype.registration.xml:com.google.android.libraries.search.rendering.xuikit.device" resource="com_google_android_libraries_search_rendering_xuikit_device_phenotype"/>
    <service name="com.google.android.apps.gsa.assist.GsaVoiceInteractionSessionService" permission="android.permission.BIND_VOICE_INTERACTION" exported="false" process=":search"/>
    <activity theme="Theme.NoDisplay" name="com.google.android.apps.gsa.assistant.handoff.BrowserReturnActivity" exported="true" process=":search" excludeFromRecents="true">
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <data scheme="assistant-handoff" host="complete"/>
      </intent-filter>
    </activity>
    <activity theme="Translucent" name="com.google.android.apps.gsa.assistant.handoff.AssistantHandoffActivity" exported="true" process=":search" excludeFromRecents="true">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.action.ASSISTANT_HANDOFF_ACTIVITY"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.DEFAULT"/>
        <data scheme="assistant-handoff" host=""/>
      </intent-filter>
    </activity>
    <activity theme="Theme.Translucent.NoTitleBar" name="com.google.android.apps.gsa.assistant.handoff.BrowserControlActivity" exported="false" process=":search" excludeFromRecents="true" launchMode="3"/>
    <activity theme="PlacesAutocompleteOverlay" label="เลือกสถานที่" name="com.google.android.libraries.places.widget.AutocompleteActivity" exported="false" process=":search" windowSoftInputMode="0x10"/>
    <activity theme="AgentDirectoryActivityTheme" label="Google Assistant" icon="res/5Og.png" name="com.google.android.apps.gsa.assistant.settings.hq.agentdirectory.AgentDirectoryActivity" exported="true" process=":search" windowSoftInputMode="0x10">
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <data host="assistant.google.com"/>
        <data pathPrefix="/explore/c/"/>
        <data pathPrefix="/services/a/"/>
        <data pathPrefix="/explore/i"/>
        <data pathPrefix="/explore/i/"/>
        <data pathPrefix="/explore/g"/>
        <data pathPrefix="/explore/g/"/>
        <data pathPrefix="/explore/discoveryourassistant"/>
        <data pathPrefix="/explore/discoveryourassistant/"/>
        <data pathPrefix="/explore/feed"/>
        <data pathPrefix="/explore/feed/"/>
        <data scheme="http"/>
        <data scheme="https"/>
      </intent-filter>
    </activity>
    <activity-alias name="com.google.android.apps.gsa.assistant.settings.services.hq.agentdirectory.AgentDirectoryActivity" exported="true" targetActivity="com.google.android.apps.gsa.assistant.settings.hq.agentdirectory.AgentDirectoryActivity"/>
    <activity label="ReportAbuseActivity" name="com.google.android.libraries.abuse.reporting.ReportAbuseActivity" exported="false" process=":search"/>
    <activity theme="Theme.AssistantSettings" label="การตั้งค่า Assistant" name="com.google.android.apps.gsa.assistant.settings.AssistantSettingsActivity" exported="true" process=":search" taskAffinity="" excludeFromRecents="true">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.action.ASSISTANT_SETTINGS"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <data scheme="assistant-settings"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <provider name="com.google.android.apps.gsa.assistant.settings.search.AssistantSettingsProvider" permission="android.permission.READ_SEARCH_INDEXABLES" exported="true" process=":search" multiprocess="false" authorities="com.google.android.apps.gsa.opa.AssistantSettingsProvider" grantUriPermissions="true">
      <intent-filter>
        <action name="android.content.action.SEARCH_INDEXABLES_PROVIDER"/>
      </intent-filter>
    </provider>
    <activity theme="Theme.Shim.Dialog.NoActionBar.MinWidth" label=" " name="com.google.android.apps.gsa.assistant.settings.shared.pronlearning.PronunciationLearningActivity" exported="false" process=":search" excludeFromRecents="true" configChanges="0x4f0"/>
    <activity theme="Theme.Translucent.NoTitleBar" name="com.google.android.gms.common.api.GoogleApiActivity" exported="false" process=":search"/>
    <activity theme="SurveysTransparentActivity" name="com.google.android.libraries.surveys.internal.view.SurveyActivity" exported="true" process=":search" excludeFromRecents="true" launchMode="1" configChanges="0x5a0" windowSoftInputMode="0x10">
      <meta-data name="distractionOptimized" value="true"/>
    </activity>
    <receiver name="com.google.apps.tiktok.experiments.phenotype.ConfigurationUpdatedReceiver_Receiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.gms.phenotype.UPDATE"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.apps.tiktok.sync.impl.SyncPackageReplacedReceiver_Receiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.MY_PACKAGE_REPLACED"/>
      </intent-filter>
    </receiver>
    <service name="androidx.work.impl.foreground.SystemForegroundService" enabled="true" exported="false" process=":search" directBootAware="false"/>
    <service name="androidx.work.impl.background.systemalarm.SystemAlarmService" enabled="false" exported="false" process=":search" directBootAware="false"/>
    <service name="androidx.work.impl.background.systemjob.SystemJobService" permission="android.permission.BIND_JOB_SERVICE" enabled="true" exported="true" process=":search" directBootAware="false"/>
    <receiver name="androidx.work.impl.utils.ForceStopRunnable$BroadcastReceiver" enabled="true" exported="false" process=":search" directBootAware="false"/>
    <receiver name="androidx.work.impl.background.systemalarm.ConstraintProxy$BatteryChargingProxy" enabled="false" exported="false" process=":search" directBootAware="false">
      <intent-filter>
        <action name="android.intent.action.ACTION_POWER_CONNECTED"/>
        <action name="android.intent.action.ACTION_POWER_DISCONNECTED"/>
      </intent-filter>
    </receiver>
    <receiver name="androidx.work.impl.background.systemalarm.ConstraintProxy$BatteryNotLowProxy" enabled="false" exported="false" process=":search" directBootAware="false">
      <intent-filter>
        <action name="android.intent.action.BATTERY_OKAY"/>
        <action name="android.intent.action.BATTERY_LOW"/>
      </intent-filter>
    </receiver>
    <receiver name="androidx.work.impl.background.systemalarm.ConstraintProxy$StorageNotLowProxy" enabled="false" exported="false" process=":search" directBootAware="false">
      <intent-filter>
        <action name="android.intent.action.DEVICE_STORAGE_LOW"/>
        <action name="android.intent.action.DEVICE_STORAGE_OK"/>
      </intent-filter>
    </receiver>
    <receiver name="androidx.work.impl.background.systemalarm.ConstraintProxy$NetworkStateProxy" enabled="false" exported="false" process=":search" directBootAware="false">
      <intent-filter>
        <action name="android.net.conn.CONNECTIVITY_CHANGE"/>
      </intent-filter>
    </receiver>
    <receiver name="androidx.work.impl.background.systemalarm.RescheduleReceiver" enabled="false" exported="false" process=":search" directBootAware="false">
      <intent-filter>
        <action name="android.intent.action.BOOT_COMPLETED"/>
        <action name="android.intent.action.TIME_SET"/>
        <action name="android.intent.action.TIMEZONE_CHANGED"/>
      </intent-filter>
    </receiver>
    <receiver name="androidx.work.impl.background.systemalarm.ConstraintProxyUpdateReceiver" enabled="false" exported="false" process=":search" directBootAware="false">
      <intent-filter>
        <action name="androidx.work.impl.background.systemalarm.UpdateProxies"/>
      </intent-filter>
    </receiver>
    <receiver name="androidx.work.impl.diagnostics.DiagnosticsReceiver" permission="android.permission.DUMP" enabled="true" exported="true" process=":search" directBootAware="false">
      <intent-filter>
        <action name="androidx.work.diagnostics.REQUEST_DIAGNOSTICS"/>
      </intent-filter>
    </receiver>
    <activity theme="Theme.Translucent.NoTitleBar" name="com.google.android.libraries.onegoogle.accountmenu.accountlayer.AddAccountActivity" exported="false" process=":search"/>
    <service name="com.google.firebase.components.ComponentDiscoveryService" exported="false" process=":search">
      <meta-data name="com.google.firebase.components:com.google.firebase.dynamiclinks.internal.FirebaseDynamicLinkRegistrar" value="com.google.firebase.components.ComponentRegistrar"/>
      <meta-data name="com.google.firebase.components:com.google.firebase.analytics.connector.internal.AnalyticsConnectorRegistrar" value="com.google.firebase.components.ComponentRegistrar"/>
      <meta-data name="com.google.firebase.components:com.google.firebase.iid.Registrar" value="com.google.firebase.components.ComponentRegistrar"/>
      <meta-data name="com.google.firebase.components:com.google.firebase.installations.FirebaseInstallationsRegistrar" value="com.google.firebase.components.ComponentRegistrar"/>
    </service>
    <activity label="ใบอนุญาตโอเพนซอร์ส" name="com.google.android.libraries.social.licenses.UnquantumLicenseMenuActivity" exported="false" process=":search"/>
    <activity label="ใบอนุญาตโอเพนซอร์ส" name="com.google.android.libraries.social.licenses.UnquantumLicenseActivity" exported="false" process=":search"/>
    <meta-data name="com.google.android.gms.version" value="212310000"/>
    <meta-data name="com.google.android.gms.appdatasearch" resource="appdatasearch"/>
    <meta-data name="com.google.android.partnersetup.RLZ_ACCESS_POINT" value="Y2"/>
    <meta-data name="android.nfc.disable_beam_default" value="true"/>
    <meta-data name="com.google.android.gms.car.application" resource="automotive_app_desc"/>
    <meta-data name="com.google.android.backup.api_key" value="AEdPqrEAAAAIOn3yyJ1XOLzrFMx2NpYgpqbyAc_ZfouYEJmJYQ"/>
    <meta-data name="com.google.android.geo.API_KEY" value="AIzaSyCrL02dcxHD0ynSx2kkzhUhPVRn8ag5dfc"/>
    <meta-data name="com.google.android.nearby.messages.API_KEY" value="AIzaSyCrL02dcxHD0ynSx2kkzhUhPVRn8ag5dfc"/>
    <meta-data name="android.app.cross_profile_summary" value="แสดงกิจกรรมของที่ทำงานที่จะเกิดขึ้นเร็วๆ นี้ในวิดเจ็ตข้อมูลโดยย่อส่วนตัว"/>
    <meta-data name="asset_statements" resource="asset_statements"/>
    <receiver name="com.google.android.apps.gsa.bloblobber.receiver.BlobDownloadedReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.DOWNLOAD_COMPLETE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.broadcastreceiver.external.ExternalCommonBroadcastReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.gsa.smartspace.SETTINGS"/>
        <action name="com.google.android.apps.gsa.podcasts.NEW_EPISODE"/>
        <action name="android.bluetooth.device.action.ACL_CONNECTED"/>
        <action name="android.bluetooth.device.action.ACL_DISCONNECTED"/>
        <action name="android.bluetooth.a2dp.profile.action.CONNECTION_STATE_CHANGED"/>
        <action name="android.bluetooth.device.action.UUID"/>
        <action name="android.bluetooth.device.action.BOND_STATE_CHANGED"/>
        <action name="android.intent.action.DOWNLOAD_COMPLETE"/>
        <action name="android.intent.action.PACKAGE_ADDED"/>
        <action name="android.intent.action.PACKAGE_CHANGED"/>
        <action name="android.intent.action.PACKAGE_REMOVED"/>
        <action name="android.location.PROVIDERS_CHANGED"/>
        <action name="android.hardware.usb.action.USB_DEVICE_ATTACHED"/>
        <action name="android.hardware.usb.action.USB_DEVICE_DETACHED"/>
        <action name="org.chromium.chrome.browser.offlinepages.OFFLINE_PAGES_CHANGED"/>
        <action name="com.google.android.apps.gsa.launcherexperiment.EXPERIMENT_REPORT"/>
        <action name="com.google.android.apps.gsa.searchwidget.SHOW_WIDGET_CUSTOMIZATION"/>
        <action name="com.google.android.apps.gsa.nowoverlayservice.PIXEL_DOODLE_QSB_SETTINGS"/>
        <action name="com.google.android.finsky.intent.action.UPDATE_DSE"/>
        <action name="com.google.android.finsky.intent.action.UPDATE_DSE_APP_STATE"/>
        <action name="com.google.android.apps.oemsmartspace.ENABLE_UPDATE"/>
        <action name="com.google.android.apps.oemsmartspace.DISABLE_UPDATE"/>
      </intent-filter>
      <intent-filter>
        <action name="android.bluetooth.headset.action.VENDOR_SPECIFIC_HEADSET_EVENT"/>
        <category name="android.bluetooth.headset.intent.category.companyid.224"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.broadcastreceiver.external.PixelLauncherBroadcastReceiver" permission="com.google.android.apps.nexuslauncher.permission.QSB" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.gsa.LAUNCHER_DOODLE_IMPRESSION"/>
        <action name="com.google.android.apps.dreamliner.ENABLE_UPDATE"/>
        <action name="com.google.android.apps.dreamliner.DISABLE_UPDATE"/>
        <action name="com.google.android.apps.gsa.smartspace.CLICK_EVENT"/>
        <action name="com.google.android.apps.gsa.weatherwidget.ENABLE_UPDATE"/>
        <action name="com.google.android.apps.gsa.weatherwidget.WEATHER_CLICK"/>
        <action name="com.google.android.systemui.smartspace.CLICK_EVENT"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.broadcastreceiver.external.PreNCalendarBroadcastReceiver" enabled="false" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.PROVIDER_CHANGED"/>
        <data scheme="content"/>
        <data host="com.android.calendar"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.broadcastreceiver.CommonBroadcastReceiver" exported="false" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.gsa.notificationlistener.NOTIFICATION_LISTENER_SERVICE_CONNECTED"/>
      </intent-filter>
    </receiver>
    <service name="com.google.android.apps.gsa.clockwork.services.DispatchingWearableListenerService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.gms.wearable.CAPABILITY_CHANGED"/>
        <action name="com.google.android.gms.wearable.DATA_CHANGED"/>
        <action name="com.google.android.gms.wearable.MESSAGE_RECEIVED"/>
        <data scheme="wear"/>
      </intent-filter>
    </service>
    <receiver name="com.google.android.apps.gsa.configuration.PhenotypeBroadcastReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.gms.phenotype.UPDATE"/>
      </intent-filter>
    </receiver>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.assistant.AssistantInitializer" exported="false" process=":assistant" authorities="com.google.android.apps.gsa.contentprovider.initializer.assistant.AssistantInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.playcoredialogwrapper.PlaycoreDialogWrapperActivityInitializer" exported="false" process=":playcore_dialog_wrapper_activity" authorities="com.google.android.apps.gsa.contentprovider.initializer.playcoremissingsplits.PlaycoreDialogWrapperActivityInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.playcoremissingsplits.PlaycoreMissingSplitsActivityInitializer" exported="false" process=":playcore_missing_splits_activity" authorities="com.google.android.apps.gsa.contentprovider.initializer.playcoremissingsplits.PlaycoreMissingSplitsActivityInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.DefaultInitializer" exported="false" process="com.google.android.googlequicksearchbox" authorities="com.google.android.apps.gsa.contentprovider.initializer.DefaultInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.SearchInitializer" exported="false" process=":search" authorities="com.google.android.apps.gsa.contentprovider.initializer.SearchInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.InteractorInitializer" exported="false" process=":interactor" authorities="com.google.android.apps.gsa.contentprovider.initializer.InteractorInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.WallpaperChooserInitializer" exported="false" process=":wallpaper_chooser" authorities="com.google.android.apps.gsa.contentprovider.initializer.WallpaperChooserInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.CrashReportInitializer" exported="false" process=":crash_report" authorities="com.google.android.apps.gsa.contentprovider.initializer.CrashReportInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.ManageSpaceInitializer" exported="false" process=":managespace" authorities="com.google.android.apps.gsa.contentprovider.initializer.ManageSpaceInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.DevInitializer" exported="false" process=":dev" authorities="com.google.android.apps.gsa.contentprovider.initializer.DevInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.UiInitializer" exported="false" process=":ui" authorities="com.google.android.apps.gsa.contentprovider.initializer.UiInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.AfwInitializer" exported="false" process=":afw" authorities="com.google.android.apps.gsa.contentprovider.initializer.AfwInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.PrimesLifeboatInitializer" exported="false" process=":primes_lifeboat" authorities="com.google.android.apps.gsa.contentprovider.initializer.PrimesLifeboatInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.ClientLoggingInitializer" exported="false" process=":client_logging" authorities="com.google.android.apps.gsa.contentprovider.initializer.ClientLoggingInitializer" initOrder="10000"/>
    <activity theme="Theme.PlayCore.Transparent" name="com.google.android.play.core.common.PlayCoreDialogWrapperActivity" enabled="false" exported="false" process=":playcore_dialog_wrapper_activity" stateNotNeeded="true"/>
    <provider name="com.google.android.apps.gsa.contentprovider.initializer.train.TrainInitializer" exported="false" process=":train" authorities="com.google.android.apps.gsa.contentprovider.initializer.train.TrainInitializer" initOrder="10000"/>
    <provider name="com.google.android.apps.gsa.contentprovider.CommonContentProvider" exported="false" process=":search" authorities="com.google.android.googlequicksearchbox.CommonContentProvider" grantUriPermissions="true"/>
    <service name="com.google.android.apps.gsa.eventlogger.EventLoggerService" permission="com.google.android.googlequicksearchbox.permission.FLUSH_LOGS" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.gsa.GSA_FLUSH_LOGS"/>
        <action name="com.google.android.apps.gsa.ACTION_RECORD_GSA_CLIENT_EVENT"/>
      </intent-filter>
    </service>
    <receiver name="com.google.android.apps.gsa.gcm.GcmBroadcastReceiver" permission="com.google.android.c2dm.permission.SEND" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.c2dm.intent.RECEIVE"/>
        <category name="com.google.android.googlequicksearchbox"/>
      </intent-filter>
    </receiver>
    <activity theme="Translucent" name="com.google.android.apps.gsa.gdi.GdiControlActivity" exported="false" process=":search" excludeFromRecents="true" launchMode="3"/>
    <activity theme="Theme.Translucent.NoTitleBar" name="net.openid.appauth.RedirectUriReceiverActivity" exported="true" process=":search" launchMode="3">
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <data scheme="com.google.android.apps.gsa.gdi" path="oauth2redirect"/>
      </intent-filter>
    </activity>
    <receiver name="com.google.android.apps.gsa.googlequicksearchbox.GelStubAppWatcher" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.PACKAGE_ADDED"/>
        <action name="android.intent.action.PACKAGE_CHANGED"/>
        <action name="android.intent.action.PACKAGE_REPLACED"/>
        <action name="android.intent.action.PACKAGE_REMOVED"/>
        <data scheme="package"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.BOOT_COMPLETED"/>
        <action name="android.intent.action.PRE_BOOT_COMPLETED"/>
        <action name="android.intent.action.USER_INITIALIZE"/>
        <action name="android.intent.action.MY_PACKAGE_REPLACED"/>
        <action name="android.intent.action.PACKAGE_FIRST_LAUNCH"/>
      </intent-filter>
    </receiver>
    <activity theme="Theme.NoDisplay" name="com.google.android.voicesearch.handsfree.HandsFreeActivity" exported="true" process=":search" taskAffinity="com.google.android.voicesearch.handsfree" finishOnTaskLaunch="true" excludeFromRecents="true" noHistory="true" resizeableActivity="true">
      <intent-filter>
        <action name="android.intent.action.VOICE_COMMAND"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="android.speech.action.VOICE_SEARCH_HANDS_FREE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.search.core.action.PROXY_VOICE_BUTTON"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.search.core.action.PROXY_VOICE_CANCEL"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <service name="com.google.android.apps.gsa.handsfree.components.HeadsetQueryCommitService" exported="false" process=":search" foregroundServiceType="0x80"/>
    <service name="com.google.android.apps.gsa.hotword.hotworddetectionservice.GsaHotwordDetectionService" permission="android.permission.BIND_HOTWORD_DETECTION_SERVICE" exported="true" process=":trusted" isolatedProcess="true" externalService="false"/>
    <activity theme="IntentApiActivityCustom" name="com.google.android.apps.gsa.intentapi.repackaged.IntentApiActivity" exported="false" process=":search" taskAffinity="com.google.android.voicesearch.intentapi" excludeFromRecents="true" configChanges="0x4f0"/>
    <activity-alias theme="IntentApiActivityCustom" name="com.google.android.voicesearch.intentapi.IntentApiActivity" exported="true" process=":search" taskAffinity="com.google.android.voicesearch.intentapi" excludeFromRecents="true" configChanges="0x4f0" targetActivity="com.google.android.apps.gsa.intentapi.repackaged.IntentApiActivity">
      <intent-filter priority="0">
        <action name="android.speech.action.RECOGNIZE_SPEECH"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity-alias>
    <service name="com.google.android.apps.gsa.languagepack.ZipDownloadProcessorService" exported="false" process=":search"/>
    <receiver name="com.google.android.apps.gsa.languagepack.ZipDownloadReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.DOWNLOAD_COMPLETE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.DOWNLOAD_NOTIFICATION_CLICKED"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.languagepack.LanguagePackDetailsReceiver_Receiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.speech.action.GET_LANGUAGE_DETAILS"/>
      </intent-filter>
    </receiver>
    <activity theme="Theme.GoogleMaterial.Light.Dialog.Alert" name="com.google.android.apps.gsa.languagepack.DownloadActivity" exported="true" process=":search" excludeFromRecents="true">
      <intent-filter>
        <action name="com.google.recognition.action.DOWNLOAD_LANGUAGE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <provider name="com.android.launcher3.LauncherProvider" readPermission="com.google.android.launcher.permission.READ_SETTINGS" writePermission="com.google.android.launcher.permission.WRITE_SETTINGS" enabled="true" exported="true" process="" authorities="com.google.android.launcher.settings"/>
    <activity theme="Theme" label="Google Now Launcher" icon="res/-Ga.png" name="com.google.android.launcher.GEL" enabled="false" exported="true" process="" taskAffinity="" clearTaskOnLaunch="true" stateNotNeeded="true" launchMode="2" screenOrientation="5" configChanges="0x70" windowSoftInputMode="0x20" resumeWhilePausing="true" resizeableActivity="true">
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <category name="android.intent.category.HOME"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.MONKEY"/>
      </intent-filter>
      <meta-data name="android.app.home.alternate" value="com.google.android.launcher"/>
    </activity>
    <activity theme="Theme.WallpaperPicker" label="Google Now Launcher" icon="res/-Ga.png" name="com.google.android.apps.gsa.launcher.GelWallpaperPickerActivity" enabled="false" exported="true" process=":wallpaper_chooser" finishOnCloseSystemDialogs="true" resizeableActivity="false">
      <intent-filter>
        <action name="android.intent.action.SET_WALLPAPER"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <activity theme="Theme.WallpaperCropper" label="ครอบตัดวอลเปเปอร์" icon="res/e5A.png" name="com.android.launcher3.WallpaperCropActivity" enabled="false" exported="true" process=":wallpaper_chooser" finishOnCloseSystemDialogs="true" resizeableActivity="false">
      <intent-filter>
        <action name="android.service.wallpaper.CROP_AND_SET_WALLPAPER"/>
        <category name="android.intent.category.DEFAULT"/>
        <data mimeType="image/*"/>
      </intent-filter>
    </activity>
    <receiver name="com.android.launcher3.InstallShortcutReceiver" permission="com.android.launcher.permission.INSTALL_SHORTCUT" enabled="false" exported="true" process="">
      <intent-filter>
        <action name="com.android.launcher.action.INSTALL_SHORTCUT"/>
      </intent-filter>
    </receiver>
    <receiver name="com.android.launcher3.AppWidgetsRestoredReceiver" enabled="true" exported="true" process="">
      <intent-filter>
        <action name="android.appwidget.action.APPWIDGET_HOST_RESTORED"/>
      </intent-filter>
    </receiver>
    <receiver name="com.android.launcher3.StartupReceiver" enabled="false" exported="true" process="">
      <intent-filter>
        <action name="android.intent.action.BOOT_COMPLETED"/>
      </intent-filter>
    </receiver>
    <receiver name="com.android.launcher3.PackageSessionCommitReceiver" enabled="false" exported="true" process="">
      <intent-filter>
        <action name="android.content.pm.action.SESSION_COMMITTED"/>
      </intent-filter>
    </receiver>
    <activity theme="Theme.DeviceDefault.Light.Dialog.Alert" label="เพิ่มลงในหน้าจอหลัก" name="com.android.launcher3.AddItemActivity" enabled="false" exported="true" process="" excludeFromRecents="true" autoRemoveFromRecents="true">
      <intent-filter>
        <action name="android.content.pm.action.CONFIRM_PIN_SHORTCUT"/>
        <action name="android.content.pm.action.CONFIRM_PIN_APPWIDGET"/>
      </intent-filter>
    </activity>
    <activity theme="Theme.Velvet" name="com.google.android.apps.gsa.lockscreenentry.LockscreenEntryActivity" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" autoRemoveFromRecents="true"/>
    <activity theme="Theme.Translucent.NoTitleBar" name="com.google.android.apps.gsa.lockscreenentry.LockscreenUnlockPausedActivity" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" noHistory="true" autoRemoveFromRecents="true"/>
    <activity theme="Theme.Gsa" label="พื้นที่เก็บข้อมูล Google Search" icon="res/gXq.xml" name="com.google.android.apps.gsa.managespace.VelvetManageSpaceActivity" exported="false" process=":managespace"/>
    <activity theme="Theme.AppCompat.Light.NoActionBar" label="Google" name="com.google.android.apps.gsa.monet.appcompat.AppCompatActivity" exported="false" process=":search" taskAffinity=""/>
    <activity theme="Theme.DarkVelvet.BlackStatusBarAndNavBar" label="แอป Google" name="com.google.android.apps.gsa.monet.configchanges.ConfigChangesActivity" exported="false" process=":search" configChanges="0x480"/>
    <activity theme="Theme.Transparent" label="Google" name="com.google.android.apps.gsa.monet.customtabs.CustomTabsMonetActivity" exported="false" process=":search" taskAffinity=""/>
    <activity theme="Theme.AppCompat.Light.Dialog.Alert" name="com.google.android.apps.gsa.monet.dialog.DialogMonetActivity" exported="false" process=":search" finishOnTaskLaunch="true" excludeFromRecents="true" noHistory="true"/>
    <activity theme="Theme.Velvet" label="Google" name="com.google.android.apps.gsa.monet.nowstream.NowStreamMonetActivity" exported="false" process=":search"/>
    <activity theme="Theme.AppCompat.Light.Dialog.Alert" name="com.google.android.apps.gsa.monet.paymentsauth.PaymentsAuthActivity" exported="false" process=":search" excludeFromRecents="true"/>
    <activity theme="Theme.Velvet" label="Google" name="com.google.android.apps.gsa.monet.MonetActivity" exported="false" process=":search" taskAffinity=""/>
    <activity theme="Theme.Transparent" label="Google" name="com.google.android.apps.gsa.monet.TransparentMonetActivity" exported="false" process=":search" taskAffinity=""/>
    <activity theme="WidgetMaterial" name="com.google.android.apps.gsa.monet.searchwidget.WidgetCustomizationActivity" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" launchMode="2" autoRemoveFromRecents="true" resizeableActivity="true"/>
    <provider name="com.google.android.apps.gsa.nga.engine.bisto.TranscriptionAudioProvider" exported="false" process=":interactor" authorities="com.google.android.apps.gsa.nga.engine.bisto.TranscriptionAudioProvider"/>
    <receiver name="com.google.android.apps.gsa.nga.engine.education.pie.triggering.notificationreceiver.PieNotificationReceiver" exported="false" process=":interactor">
      <intent-filter>
        <action name="com.google.android.apps.gsa.nga.engine.education.pie.triggering.notificationreceiver.PIE_NOTIFICATION_TAPPED"/>
        <action name="com.google.android.apps.gsa.nga.engine.education.pie.triggering.notificationreceiver.PIE_NOTIFICATION_BUTTON"/>
        <action name="com.google.android.apps.gsa.nga.engine.education.pie.triggering.notificationreceiver.PIE_NOTIFICATION_DISMISSED"/>
      </intent-filter>
    </receiver>
    <activity theme="NgaGlowQuerySuggestionTheme" name="com.google.android.apps.gsa.nga.engine.education.ui.GlowQuerySuggestionActivity" exported="false" process=":interactor" taskAffinity=".AnswerUiActivity" excludeFromRecents="true" launchMode="3" configChanges="0x200"/>
    <service name="com.google.android.apps.gsa.nga.engine.keyboard.KeyboardService" enabled="false" exported="true" process=":interactor"/>
    <activity theme="Theme.Translucent.NoTitleBar" name="com.google.android.apps.gsa.nga.engine.recognition.concurrency.MicConcurrencyActivity" exported="false" process=":interactor" taskAffinity="" excludeFromRecents="true" launchMode="3"/>
    <activity theme="Theme.NoDisplay" name="com.google.android.apps.gsa.nga.shared.android.IntentLauncherActivity" exported="false" process=":interactor" taskAffinity=""/>
    <meta-data name="com.google.android.gms.vision.DEPENDENCIES" value="ocr"/>
    <activity theme="NgaHalfShelfUiTheme" name="com.google.android.apps.gsa.nga.engine.ui.answer.AnswerUiActivity" exported="false" process=":interactor" taskAffinity=".AnswerUiActivity" excludeFromRecents="true" launchMode="3" configChanges="0x200"/>
    <receiver name="com.google.android.apps.gsa.nga.engine.ui.survey.receiver.NgaSurveyReceiver" permission="com.google.android.googlequicksearchbox.permission.NGA_SURVEY" exported="false" process=":interactor"/>
    <service name="com.google.android.apps.gsa.nga.engine.viss.NgaService" exported="false" process=":interactor"/>
    <service name="com.google.android.apps.gsa.nga.engine.viss.NgaVoiceInteractionSessionService" permission="android.permission.BIND_VOICE_INTERACTION" exported="false" process=":interactor"/>
    <activity theme="Theme.Translucent.NoTitleBar" name="com.google.android.apps.gsa.nga.shared.permissions.PermissionsRequestActivity" exported="false" process=":search" taskAffinity=""/>
    <activity theme="TransparentAssistUiTheme" name="com.google.android.apps.gsa.nga.shared.ui.assistlayer.lockscreen.impl.TransparentAssistUiActivityInInteractor" exported="false" process=":interactor" excludeFromRecents="true" launchMode="3">
      <intent-filter>
        <category name="android.intent.category.VOICE"/>
      </intent-filter>
    </activity>
    <activity theme="TransparentAssistUiTheme" name="com.google.android.apps.gsa.nga.shared.ui.assistlayer.lockscreen.impl.TransparentAssistUiActivityInSearch" exported="false" process=":search" excludeFromRecents="true" launchMode="3">
      <intent-filter>
        <category name="android.intent.category.VOICE"/>
      </intent-filter>
    </activity>
    <receiver name="com.google.android.apps.gsa.notificationlistener.NotificationListenerBroadcastReceiver" exported="false" process=":interactor"/>
    <service name="com.google.android.apps.gsa.nowoverlayservice.DrawerOverlayService" exported="true" process=":search">
      <intent-filter>
        <action name="com.android.launcher3.WINDOW_OVERLAY"/>
        <data scheme="app"/>
      </intent-filter>
      <meta-data name="service.api.version" value="10"/>
    </service>
    <service name="com.google.android.apps.gsa.opa.smartspace.crossprofile.SmartspaceCrossProfileConnector_Service" exported="false" process=":search"/>
    <receiver name="com.google.android.apps.gsa.proactive.RequestScheduleEvaluatorReceiver" exported="false" process=":search"/>
    <service name="com.google.android.apps.gsa.projection.CarAssistantService" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <category name="com.google.android.car.category.CAR_ASSISTANT"/>
      </intent-filter>
    </service>
    <activity theme="Theme.Transparent" name="com.google.android.apps.gsa.projection.OpaAutoOptInActivity" exported="true" process=":search" excludeFromRecents="true">
      <intent-filter>
        <action name="com.google.android.apps.opa.OPT_IN_1P"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <service label="Google Public" name="com.google.android.apps.gsa.publicsearch.PublicSearchService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.gsa.publicsearch.IPublicSearchService"/>
      </intent-filter>
    </service>
    <activity theme="Theme.Velvet.Assistant.QueryEntry" name="com.google.android.apps.gsa.queryentry.QueryEntryActivity" exported="true" process=":search" taskAffinity="" excludeFromRecents="true" resizeableActivity="false">
      <intent-filter>
        <action name="android.intent.action.VOICE_ASSIST"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="com.google.android.googlequicksearchbox.category.SEARCH_WIDGET"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.TEXT_ASSIST"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="com.google.android.googlequicksearchbox.category.SEARCH_WIDGET"/>
      </intent-filter>
    </activity>
    <receiver name="com.google.android.apps.gsa.reminders.RemindersBroadcastReceiver" exported="false" process=":search"/>
    <service name="com.google.android.apps.gsa.reminders.RemindersListenerService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.gms.reminders.BIND_LISTENER"/>
      </intent-filter>
    </service>
    <activity theme="Theme.NoDisplay" name="com.google.android.search.calypso.AppIndexingActivity" exported="true" process=":search" taskAffinity="" excludeFromRecents="true" launchMode="1" noHistory="true">
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data scheme="android-app"/>
      </intent-filter>
    </activity>
    <activity theme="Theme.NoDisplay" label="ค้นหาด้วยเสียง" icon="res/6pb.png" name="com.google.android.googlequicksearchbox.VoiceSearchActivity" exported="true" process=":search" taskAffinity="" excludeFromRecents="true" noHistory="true">
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <category name="android.intent.category.LAUNCHER"/>
      </intent-filter>
      <meta-data name="com.google.android.pano.data.launcher_info" resource="canvas_info_voice_search"/>
    </activity>
    <service name="com.google.android.hotword.service.HotwordService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.HOTWORD_SERVICE"/>
      </intent-filter>
    </service>
    <receiver name="com.google.android.voicesearch.intentapi.IntentApiReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.speech.action.GET_LANGUAGE_DETAILS"/>
      </intent-filter>
    </receiver>
    <activity theme="Theme.Hub" name="com.google.android.voicesearch.greco3.languagepack.InstallActivity" exported="true" process=":search" launchMode="1">
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <action name="com.google.android.speech.embedded.MANAGE_LANGUAGES"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <meta-data name="android.support.PARENT_ACTIVITY" value="com.google.android.apps.gsa.settingsui.VoiceSearchPreferences"/>
    </activity>
    <service name="com.google.android.nowdev.TrustedTestService" exported="true" process=":search"/>
    <service label="Google" name="com.google.android.remotesearch.RemoteSearchService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.remotesearch.IRemoteSearchService"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </service>
    <activity theme="Theme.NoDisplay" label="Google" name="com.google.android.search.core.google.GoogleSearch" exported="true" process=":search" excludeFromRecents="true" documentLaunchMode="2">
      <intent-filter>
        <action name="android.intent.action.WEB_SEARCH"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <meta-data name="android.app.searchable" resource="google_searchable"/>
    </activity>
    <provider label="Google" name="com.google.android.search.core.google.GoogleSuggestionProvider" permission="android.permission.INTERNET" exported="true" process=":search" authorities="com.google.android.googlequicksearchbox.google"/>
    <service name="com.google.android.search.verification.api.SearchActionVerificationService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.SEARCH_ACTION_VERIFICATION_SERVICE"/>
      </intent-filter>
    </service>
    <service name="com.google.android.sidekick.main.remoteservice.GoogleNowRemoteService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.sidekick.shared.remoteapi.IGoogleNowRemoteService"/>
      </intent-filter>
    </service>
    <service name="com.google.android.ssb.service.SsbService" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.ssb.action.SSB_SERVICE"/>
      </intent-filter>
    </service>
    <service label="Google" name="com.google.android.voiceinteraction.GsaVoiceInteractionService" permission="android.permission.BIND_VOICE_INTERACTION" exported="true" process=":interactor">
      <meta-data name="android.voice_interaction" resource="voice_interaction_service_nga"/>
      <intent-filter>
        <action name="android.service.voice.VoiceInteractionService"/>
      </intent-filter>
      <meta-data name="com.android.systemui.action_assist_icon" resource="google_logo"/>
    </service>
    <service name="com.google.android.apps.gsa.search.core.BroadcastListenerService" exported="false" process=":search"/>
    <receiver name="com.google.android.apps.gsa.search.core.GelTermsAcceptedReceiver" exported="false" process=":search">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.action.ACCEPT_GEL_TERMS"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.search.core.GservicesBroadcastReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.gservices.intent.action.GSERVICES_CHANGED"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.search.core.GmsPackageWatcher" exported="false" process=":search">
      <intent-filter>
        <action name="android.intent.action.PACKAGE_DATA_CLEARED"/>
        <data scheme="package" ssp="com.google.android.gms"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.search.core.google.gaia.changed.AccountsChangedReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.accounts.LOGIN_ACCOUNTS_CHANGED"/>
        <action name="com.google.android.googlequicksearchbox.ACCOUNT_CREDENTIAL_UPDATE"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.search.core.LocaleChangedReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.LOCALE_CHANGED"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.search.core.logging.eventprocessor.googletagmanager.ReferrerTrackingReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.android.vending.INSTALL_REFERRER"/>
      </intent-filter>
    </receiver>
    <service name="com.google.android.apps.gsa.search.core.service.SearchService" exported="false" process=":search" foregroundServiceType="0xc8"/>
    <receiver name="com.google.android.apps.gsa.search.core.udc.UdcSettingBroadcastReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.gms.udc.action.SETTING_CHANGED"/>
        <action name="com.google.android.gms.location.reporting.SETTINGS_CHANGED"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.search.core.udc.FacsBroadcastReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.gms.udc.action.FACS_CACHE_UPDATED_EXPLICIT"/>
      </intent-filter>
    </receiver>
    <service name="com.google.android.apps.gsa.search.shared.multiuser.WorkDataService" exported="false" process=":afw"/>
    <activity theme="Theme.NoDisplay" label="Google" name="com.google.android.googlequicksearchbox.SearchActivity" exported="true" process=":search" taskAffinity="" excludeFromRecents="true" noHistory="true" visibleToInstantApps="true">
      <meta-data name="instantapps.clients.allowed" value="true"/>
      <intent-filter>
        <action name="android.intent.action.ASSIST"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
      </intent-filter>
      <intent-filter>
        <action name="android.search.action.GLOBAL_SEARCH"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="com.google.android.googlequicksearchbox.category.SEARCH_WIDGET"/>
        <category name="com.google.android.googlequicksearchbox.category.RECENTS_SEARCH_WIDGET"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <category name="android.intent.category.LAUNCHER"/>
        <category name="android.intent.category.MONKEY"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <category name="android.intent.category.INFO"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.SEARCH_LONG_PRESS"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="android.speech.action.WEB_SEARCH"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="com.google.android.googlequicksearchbox.category.SEARCH_WIDGET"/>
        <category name="com.google.android.googlequicksearchbox.category.RECENTS_SEARCH_WIDGET"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.action.CLASSIC_GSA_VOICE_SEARCH"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="com.google.android.googlequicksearchbox.category.SEARCH_WIDGET"/>
        <category name="com.google.android.googlequicksearchbox.category.RECENTS_SEARCH_WIDGET"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.GOOGLE_SEARCH"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.LAUNCH_GSA"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.MUSIC_SEARCH"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.GENERIC_QUERY"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.OPEN_ACCOUNT_CHOOSER"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.VIEW_TERMS_OF_SERVICE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.VIEW_PRIVACY_POLICY"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <data scheme="agsa" host="search" path="/"/>
      </intent-filter>
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.DEFAULT"/>
        <category name="android.intent.category.BROWSABLE"/>
        <data scheme="googlequicksearchbox"/>
      </intent-filter>
      <meta-data name="android.speech.DETAILS" value="com.google.android.voicesearch.intentapi.IntentApiReceiver"/>
      <meta-data name="com.android.launcher.toolbar_icon" resource="ic_google_logo_homescreen_default_ics"/>
      <meta-data name="com.android.launcher.toolbar_search_icon" resource="ic_google_logo_homescreen_default"/>
      <meta-data name="com.android.launcher.toolbar_voice_search_icon" resource="ic_action_mic_out_light_selector"/>
      <meta-data name="com.android.systemui.action_assist_icon" resource="ic_action_assist"/>
      <meta-data name="com.android.systemui.action_assist_icon_google" resource="ic_action_assist_google"/>
      <meta-data name="com.google.android.pano.data.launcher_info" resource="canvas_info_search"/>
    </activity>
    <activity-alias label="ค้นหาด้วยเสียง" icon="res/6pb.png" name="com.google.android.googlequicksearchbox.RecordedVoiceSearchActivity" permission="com.google.android.googlequicksearchbox.LAUNCH_WITH_RECORDED_AUDIO" exported="true" process=":search" targetActivity="com.google.android.googlequicksearchbox.SearchActivity">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.VOICE_SEARCH_RECORDED_AUDIO"/>
        <category name="android.intent.category.DEFAULT"/>
        <data mimeType="audio/l16"/>
      </intent-filter>
    </activity-alias>
    <activity-alias label="ค้นหาด้วยเสียง" icon="res/6pb.png" name="com.google.android.googlequicksearchbox.DspHotwordVoiceSearchActivity" permission="com.google.android.googlequicksearchbox.LAUNCH_FROM_DSP_HOTWORD" exported="true" process=":search" targetActivity="com.google.android.googlequicksearchbox.SearchActivity">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.VOICE_SEARCH_DSP_HOTWORD"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity-alias>
    <activity-alias name="com.google.android.apps.gsa.search_gesture.GestureActivity" exported="true" process=":search" targetActivity="com.google.android.googlequicksearchbox.SearchActivity">
      <intent-filter>
        <action name="com.google.android.googlequicksearchbox.SEARCH_GESTURE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity-alias>
    <activity-alias theme="Theme.NoDisplay" label="Google" name="com.google.android.googlequicksearchbox.SearchActivityFromDefine" enabled="true" exported="true" process=":search" taskAffinity="" excludeFromRecents="true" targetActivity="com.google.android.googlequicksearchbox.SearchActivity" minSdkVersion="29" noHistory="true">
      <intent-filter>
        <action name="android.intent.action.DEFINE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity-alias>
    <activity-alias theme="Theme.NoDisplay" label="Google" name="com.google.android.googlequicksearchbox.SearchActivityFromTranslate" enabled="true" exported="true" process=":search" taskAffinity="" excludeFromRecents="true" targetActivity="com.google.android.googlequicksearchbox.SearchActivity" minSdkVersion="29" noHistory="true">
      <intent-filter>
        <action name="android.intent.action.TRANSLATE"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity-alias>
    <activity-alias theme="Theme.NoDisplay" label="Google" name="com.google.android.googlequicksearchbox.SearchActivityFromAssist" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" targetActivity="com.google.android.googlequicksearchbox.SearchActivity" noHistory="true"/>
    <activity theme="Theme.Velvet" label="Google" name="com.google.android.apps.gsa.searchmonet.SearchMonetActivity" exported="false" process=":search" taskAffinity=""/>
    <activity theme="Theme.SearchNow.AppCompat" name="com.google.android.apps.gsa.searchnow.SearchNowActivity" exported="false" process=":search" taskAffinity="com.google.android.googlequicksearchbox" launchMode="2" allowTaskReparenting="true"/>
    <service label="การจดจำคำพูดของ Google" name="com.google.android.voicesearch.serviceapi.GoogleRecognitionService" exported="true" process=":search">
      <intent-filter>
        <action name="android.speech.RecognitionService"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
      <meta-data name="android.speech" resource="recognizer"/>
    </service>
    <activity theme="Theme.NoDisplay" name="com.google.android.apps.gsa.settingsui.VoiceSearchPreferences" exported="true" process=":search" excludeFromRecents="true" noHistory="true">
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
      </intent-filter>
    </activity>
    <receiver name="com.google.android.apps.gsa.shared.search.RestrictedProfileBroadcastReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.GET_RESTRICTION_ENTRIES"/>
      </intent-filter>
    </receiver>
    <provider name="com.google.android.apps.gsa.shared.util.debug.SelfDestructFileProvider" exported="false" process=":dev" authorities="com.google.android.nowdev.trustedtestprovider" grantUriPermissions="true">
      <meta-data name="android.support.FILE_PROVIDER_PATHS" resource="file_paths_dump"/>
      <grant-uri-permission pathPrefix="/dump/"/>
    </provider>
    <service name="com.google.android.apps.gsa.shared.util.keepalive.StandaloneKeepAlive$KeepAliveService" exported="false" process=":search"/>
    <service name="com.google.android.apps.gsa.shared.util.keepalive.StandaloneKeepAlive$ForegroundService" exported="false" process=":search" foregroundServiceType="0xc8"/>
    <activity theme="Theme.Translucent.NoTitleBar.Fullscreen" name="com.google.android.apps.gsa.shared.util.permissions.ProxyActivity" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" autoRemoveFromRecents="true"/>
    <activity theme="Theme.Gsa.ActionBar" name="com.google.android.apps.gsa.sidekick.main.endpoints.GoogleServiceWebviewWrapper" exported="false" process=":search" excludeFromRecents="true" configChanges="0x480"/>
    <receiver name="com.google.android.apps.gsa.sidekick.main.endpoints.AccountsUpdateReceiver" exported="false" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.now.account_update_broadcast"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.apps.gsa.sidekick.main.endpoints.SwitchAccountReceiver" exported="false" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.now.switch_account_broadcast"/>
      </intent-filter>
    </receiver>
    <service name="com.google.android.apps.gsa.sidekick.main.entry.EntriesRefreshIntentService" exported="false" process=":search"/>
    <receiver name="com.google.android.apps.gsa.sidekick.main.notifications.NotificationRefreshReceiver" exported="false" process=":search"/>
    <activity theme="Theme.OptIn.UOS" name="com.google.android.apps.gsa.sidekick.main.optin.OptInActivity" exported="false" process=":search" taskAffinity="com.google.android.sidekick.optin" excludeFromRecents="true">
      <intent-filter>
        <action name="com.google.android.apps.now.OPT_IN"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <activity-alias name="com.google.android.sidekick.main.optin.NowOptInFirstPartyActivity" exported="true" targetActivity="com.google.android.apps.gsa.sidekick.main.optin.OptInActivity">
      <intent-filter>
        <action name="com.google.android.apps.now.OPT_IN_1P"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity-alias>
    <service name="com.google.android.apps.gsa.sidekick.main.remoteservice.NowService" exported="false" process=":search">
      <intent-filter>
        <action name="com.google.android.apps.gsa.sidekick.shared.remoteapi.INowService"/>
      </intent-filter>
    </service>
    <activity theme="Theme.NoDisplay" name="com.google.android.apps.gsa.sidekick.main.remoteservice.CurrentAccountActivity" permission="com.google.android.apps.now.CURRENT_ACCOUNT_ACCESS" exported="true" process=":search" excludeFromRecents="true">
      <intent-filter>
        <action name="com.google.android.apps.now.GET_CURRENT_ACCOUNT"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity>
    <receiver name="com.google.android.apps.gsa.sidekick.main.trigger.service.TriggerConditionReceiver" exported="false" process=":search"/>
    <receiver name="com.google.android.apps.gsa.silentfeedback.SilentFeedbackReceiver" exported="false" process=":crash_report"/>
    <activity theme="Theme.NoDisplay" label="Sound Search" icon="res/IOf.png" name="com.google.android.apps.gsa.soundsearchwidget.AddShortcutActivity" exported="true" process=":search"/>
    <activity-alias name="com.google.android.apps.gsa.soundsearchwidget.AliasAddShortcutActivity" exported="true" targetActivity="com.google.android.apps.gsa.soundsearchwidget.AddShortcutActivity">
      <intent-filter>
        <action name="android.intent.action.CREATE_SHORTCUT"/>
        <category name="android.intent.category.DEFAULT"/>
      </intent-filter>
    </activity-alias>
    <provider name="com.google.android.apps.gsa.speech.audio.AudioProvider" permission="com.google.android.voicesearch.AUDIO_FILE_ACCESS" exported="true" process=":search" authorities="com.google.android.googlequicksearchbox.AudioProvider" grantUriPermissions="true"/>
    <service name="com.google.android.apps.gsa.speech.helper.crossprofile.GsaCrossProfileConnector_Service" exported="false" process=":search"/>
    <activity theme="Theme.Transparent" icon="res/qaq.xml" name="com.google.android.apps.gsa.speech.setupwizard.HotwordSetupWizardActivity" exported="true" process=":search" excludeFromRecents="true"/>
    <activity-alias name="com.google.android.apps.gsa.speech.setupwizard.HotwordOptionalStep" exported="true" targetActivity="com.google.android.apps.gsa.speech.setupwizard.HotwordSetupWizardActivity">
      <intent-filter priority="10">
        <action name="android.intent.action.MAIN"/>
        <category name="com.android.settings.suggested.category.HOTWORD"/>
      </intent-filter>
      <meta-data name="com.android.settings.title" resource="hotword_setup_wizard_title"/>
      <meta-data name="com.android.settings.summary" resource="hotword_setup_wizard_summary"/>
      <meta-data name="com.android.settings.require_account" value="com.google"/>
      <meta-data name="com.android.settings.is_supported" resource="hotword_setup_wizard_enabled"/>
    </activity-alias>
    <receiver name="com.google.android.apps.gsa.startup.StartUpReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.BOOT_COMPLETED"/>
        <action name="android.intent.action.MY_PACKAGE_REPLACED"/>
        <action name="android.intent.action.USER_INITIALIZE"/>
      </intent-filter>
    </receiver>
    <activity theme="Theme.Transparent" name="com.google.android.apps.gsa.staticplugins.accountswitch.AccountSwitchActivity" exported="false" process=":search" taskAffinity="" launchMode="1"/>
    <activity theme="Theme.Transparent" name="com.google.android.apps.gsa.staticplugins.backredirect.activity.BackRedirectActivity" exported="false" process=":search" excludeFromRecents="true" configChanges="0x480" parentActivityName="com.google.android.apps.gsa.searchnow.SearchNowActivity"/>
    <service name="com.google.android.apps.gsa.staticplugins.bisto.BistoRealService" exported="false" process=":interactor" foregroundServiceType="0x10"/>
    <activity theme="Theme.NoPreviewWindow" name="com.google.android.apps.gsa.staticplugins.bisto.ui.oobe.OobeActivity" enabled="false" exported="false" process=":search"/>
    <activity name="com.google.android.apps.gsa.staticplugins.bisto.ui.oobe.HerbieAudioTestingActivity" enabled="false" exported="false" process=":search"/>
    <provider name="com.google.android.apps.gsa.staticplugins.bisto.util.StreamedMessageContentProvider" exported="false" process=":search" authorities="com.google.android.apps.gsa.staticplugins.bisto.util.StreamedMessageContentProvider" grantUriPermissions="true"/>
    <activity theme="Theme.NoDisplay" name="com.google.android.apps.gsa.staticplugins.bisto.util.IntentLauncherActivity" exported="false" process=":search" taskAffinity=""/>
    <receiver name="com.google.android.libraries.notifications.entrypoints.accountchanged.AccountChangedReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.accounts.LOGIN_ACCOUNTS_CHANGED"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.libraries.notifications.entrypoints.gcm.GcmBroadcastReceiver" permission="com.google.android.c2dm.permission.SEND" exported="true" process=":search">
      <intent-filter priority="99">
        <action name="com.google.android.c2dm.intent.RECEIVE"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.libraries.notifications.entrypoints.phenotype.PhenotypeUpdateReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="com.google.android.gms.phenotype.UPDATE"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.libraries.notifications.entrypoints.restart.RestartReceiver" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.BOOT_COMPLETED"/>
        <action name="android.intent.action.MY_PACKAGE_REPLACED"/>
      </intent-filter>
    </receiver>
    <receiver name="com.google.android.libraries.notifications.entrypoints.systemtray.SystemTrayBroadcastReceiver" exported="false" process=":search"/>
    <activity theme="Theme.Translucent.NoTitleBar" name="com.google.android.libraries.notifications.entrypoints.systemtray.SystemTrayActivity" exported="false" process=":search"/>
    <service name="com.google.android.libraries.notifications.entrypoints.scheduled.ScheduledTaskService" permission="android.permission.BIND_JOB_SERVICE" exported="false" process=":search"/>
    <activity theme="Theme.Transparent" name="com.google.android.apps.gsa.staticplugins.collectpin.CollectPinActivity" exported="false" process=":search" taskAffinity=""/>
    <receiver name="com.google.android.apps.gsa.staticplugins.customtabs.intent.receiver.ShareAppChosenReceiver" exported="false" process=":search"/>
    <activity theme="DeeplinkActivityInvisible" name="com.google.android.apps.gsa.staticplugins.deeplink.activity.DeeplinkActivity" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" launchMode="2" noHistory="true"/>
    <activity-alias name="com.google.android.apps.gsa.deeplink.DeeplinkActivityEntrypoint" enabled="true" exported="true" targetActivity="com.google.android.apps.gsa.staticplugins.deeplink.activity.DeeplinkActivity">
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data scheme="googleapp" host="deeplink" path="/"/>
        <data scheme="googleapp" host="lens" path=""/>
        <data scheme="googleapp" host="interpreter" path=""/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data host="assistant.google.com" pathPrefix="/services/invoke"/>
        <data scheme="http"/>
        <data scheme="https"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data host="assistant.google.com" pathPrefix="/communication"/>
        <data scheme="https"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data host="assistant.google.com" pathPrefix="/family"/>
        <data scheme="https"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data host="assistant.google.com" pathPrefix="/recipes"/>
        <data scheme="http"/>
        <data scheme="https"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data pathPrefix="/readit?"/>
        <data path="/readit"/>
        <data host="www.google.com"/>
        <data scheme="https"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data host="pairdevice.gle"/>
        <data scheme="https"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data pathPrefix="/fastpair?"/>
        <data path="/fastpair"/>
        <data host="www.google.com"/>
        <data scheme="https"/>
      </intent-filter>
    </activity-alias>
    <activity-alias name="com.google.android.apps.gsa.deeplink.DeeplinkActivityEntrypointForPodcasts" enabled="true" exported="true" targetActivity="com.google.android.apps.gsa.staticplugins.deeplink.activity.DeeplinkActivity"/>
    <service name="com.google.android.apps.gsa.staticplugins.fedass.brella.GsaExampleStoreService" enabled="true" exported="false" process=":train">
      <intent-filter>
        <action name="com.google.android.gms.learning.EXAMPLE_STORE"/>
      </intent-filter>
      <intent-filter>
        <action name="com.google.android.gms.learning.EXAMPLE_STORE_V2"/>
        <data scheme="app"/>
      </intent-filter>
    </service>
    <service name="com.google.android.gms.learning.internal.training.InAppJobService" permission="android.permission.BIND_JOB_SERVICE" enabled="true" exported="false" process=":train"/>
    <service name="com.google.android.gms.learning.internal.training.InAppTrainingService" enabled="true" exported="false" process=":train">
      <intent-filter>
        <action name="com.google.android.gms.learning.training.START"/>
      </intent-filter>
    </service>
    <service name="com.google.android.apps.gsa.staticplugins.fedass.ipc.service.TrainCommunicationService" exported="false" process=":train"/>
    <service name="com.google.android.apps.gsa.staticplugins.fedass.trainingcache.service.TrainingCacheService" exported="false" process=":interactor"/>
    <activity name="com.google.android.apps.gsa.staticplugins.feedback.activities.FeedbackProxyActivity" exported="false" process=":search"/>
    <service name="com.google.android.apps.gsa.staticplugins.feedback.service.FeedbackService" exported="false" process=":search"/>
    <receiver name="com.google.android.gms.measurement.AppMeasurementReceiver" enabled="true" exported="false" process=":search"/>
    <receiver name="com.google.firebase.iid.FirebaseInstanceIdReceiver" process=":search"/>
    <service name="com.google.android.gms.measurement.AppMeasurementService" enabled="true" exported="false" process=":search"/>
    <service name="com.google.android.gms.measurement.AppMeasurementJobService" permission="android.permission.BIND_JOB_SERVICE" enabled="true" exported="false" process=":search"/>
    <service label="Google Assistant" name="com.google.android.apps.gsa.staticplugins.gearhead.projected.VoicePlateCarService" exported="true" process=":search">
      <intent-filter>
        <action name="android.intent.action.MAIN"/>
        <category name="com.google.android.gms.car.category.CATEGORY_PROJECTION"/>
        <category name="com.google.android.gms.car.category.CATEGORY_PROJECTION_ASSISTANT"/>
      </intent-filter>
      <meta-data name="android.app.theme" resource="VoicePlateCarActivityTheme"/>
    </service>
    <activity theme="Theme.GoogleMaterial.DayNight.Dialog" name="com.google.android.apps.gsa.staticplugins.googleappbrowser.settings.activity.GoogleAppBrowserClearActivity" exported="false" process=":search"/>
    <service name="com.google.android.apps.gsa.staticplugins.hotwordenrollment.crossprofile.EnrollmentCrossProfileConnector_Service" exported="false" process=":search"/>
    <activity theme="Theme.AppCompat.Light.NoActionBar" name="com.google.android.apps.gsa.staticplugins.hotwordenrollment.deeplink.EnterVoiceMatchActivity" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" launchMode="2" noHistory="true"/>
    <activity-alias name="com.google.android.apps.gsa.opa.VoiceMatchEnrollmentActivityEntryPoint" exported="true" targetActivity="com.google.android.apps.gsa.staticplugins.hotwordenrollment.deeplink.EnterVoiceMatchActivity">
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data scheme="voicematch"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data host="assistant.google.com" pathPrefix="/voicematch"/>
        <data scheme="http"/>
        <data scheme="https"/>
      </intent-filter>
    </activity-alias>
    <activity theme="Theme.AppCompat.Light.NoActionBar" name="com.google.android.apps.gsa.staticplugins.hotwordenrollment.deeplink.EnterHotwordMigrationActivity" exported="false" process=":search" taskAffinity="" excludeFromRecents="true" launchMode="2" noHistory="true"/>
    <activity-alias name="com.google.android.apps.gsa.opa.HotwordMigrationActivityEntryPoint" exported="true" targetActivity="com.google.android.apps.gsa.staticplugins.hotwordenrollment.deeplink.EnterHotwordMigrationActivity">
      <intent-filter>
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data scheme="hotword-migration"/>
      </intent-filter>
      <intent-filter autoVerify="true">
        <action name="android.intent.action.VIEW"/>
        <category name="android.intent.category.BROWSABLE"/>
        <category name="android.intent.category.DEFAULT"/>
        <data host="assistant.google.com" path="/retrain-voice"/>
        <data scheme="http"/>
        <data scheme="https"/>
      </intent-filter>
    </activity-alias>
    <activity label="การลงทะเบียน Voice Match" name="com.google.android.apps.gsa.staticplugins.hotwordenrollment.EnrollmentActivity" exported="false" process=":search" excludeFromRecents="true"/>
    <activity theme="Theme.VaaConsent" name="com.google.android.apps.gsa.staticplugins.hotwordenrollment.VAAConsentActivity" exported="false" process=":search" excludeFromRecents="true"/>
    <provider name="android.support.v4.content.FileProvider" exported="false" process="com.google.android.googlequicksearchbox" authorities="com.google.android.apps.gsa.staticplugins.images.viewer.service.fileprovider" grantUriPermissions="true">
      <meta-data name="android.support.FILE_PROVIDER_PATHS" resource="file_paths"/>
    </provider>
    <service label="Google News" icon="res/VC2.png" name="com.google.android.apps.gsa.staticplugins.mediabrowser.OpaMediaBrowserService" enabled="false" exported="true…