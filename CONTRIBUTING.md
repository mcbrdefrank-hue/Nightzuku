# Contributing Guidelines

Thank you for contributing to the Nightzuku repository. Please follow these guidelines to ensure a smooth review process.

## Issue Reporting
- **Use Templates:** Use the provided GitHub Issue templates and fill them out completely.
- **Search for Duplicates:** Search open and closed issues before posting. An automated bot flags similar issues.
- **Provide Text Logs:** Provide logs as text in Markdown code blocks (```log). Do not upload screenshots of text logs.
- **Provide Reproduction Steps:** Include clear, step-by-step instructions to reproduce the issue.

## Pull Requests
- **Scope:** Keep PRs focused on a single issue or feature.
- **Compile and Test:** Ensure your code compiles (`./gradlew assembleRelease`) without new warnings.
- **Architecture:** Follow the existing architecture. This fork uses Jetpack Compose and Material 3 Expressive, with `minSdk = 25` and `compileSdk`/`targetSdk = 37` (Android 17). Use `enableEdgeToEdge()` for window insets.
- **UI Changes:** Include before and after screenshots (or a video) for UI changes.
- **Git History:** Squash commits into logical units with clear messages.

## Code Style
- Follow standard Kotlin idioms.
- Use state hoisting and avoid deep nesting in Compose. Use `ShizukuExpressiveTheme`.
- Run internal linters before submitting.
Generated: 2026-12-10 01:54:06.691 +0800

ENVIRONMENT
App: Nightzuku 13.7.1.r62.f236af1 (62)
Device: vivo iPA2475 (tb8796p1_64_sp / arm64-v8a)
Android: 16 / SDK 36 (Preview 0) / REL
Fingerprint: vivo/DPD2329M/DPD2329:16/BP2A.250605.031.A3/compiler260920165019:user/release-keys
Service: stopped
Server uid: -1
Server API: -1.-1
SELinux: unknown
ADB permission: limited
Authorized apps: 0
Local network: NEARBY_WIFI_DEVICES: missing
Captured error snapshots: 1 (total events: 3)

HIDDEN API COMPAT
[QPR / Hidden API Live Compatibility Probe (HiddenApiBypass=true)]
  • android.content.pm.IPackageManager (package):
      ApplicationInfo getApplicationInfo(String, long, int)
      PackageInfo getPackageInfo(String, long, int)
      ParceledListSlice getInstalledPackages(long, int)
      int checkUidPermission(String, int)
  • android.permission.IPermissionManager (permissionmgr):
      int checkPermission(String, String, String, int)
      int checkUidPermission(int, String, int)
      void grantRuntimePermission(String, String, String, int)
      void revokeRuntimePermission(String, String, String, int, String)
  • android.os.IUserManager (user):
      List getUsers(boolean, boolean, boolean)
      UserInfo getProfileParent(int)
      UserInfo getUserInfo(int)
  • android.app.IActivityManager (activity):
      ContentProviderHolder getContentProviderExternal(String, int, IBinder, String)
      UserInfo getCurrentUser()
      int checkPermission(String, int, int)
      void forceStopPackage(String, int)

SNAPSHOTS (1)
[1/1] 2026-12-10 01:54:05.769 (x3)
MANAGER | HOME_STATUS_RELOAD | ERROR | b2ed7230
Summary: Failed to query service status
Android: 16 / SDK 36 (REL)

Exception Stack Trace:
java.lang.SecurityException: Permission Denial: checkPermission from pid=29140 requires permission
	at android.os.Parcel.createExceptionOrNull(Parcel.java:3357)
	at android.os.Parcel.createException(Parcel.java:3341)
	at android.os.Parcel.readException(Parcel.java:3324)
	at android.os.Parcel.readException(Parcel.java:3266)
	at rikka.shizuku.df1.n(SourceFile:26)
	at rikka.shizuku.bc1.c(SourceFile:127)
	at rikka.shizuku.yn.o(SourceFile:416)
	at rikka.shizuku.zs.j(SourceFile:5)
	at rikka.shizuku.fm0.run(SourceFile:112)
	at rikka.shizuku.b4.run(SourceFile:21)
	at rikka.shizuku.vm3.run(SourceFile:3)
	at rikka.shizuku.we0.run(SourceFile:83)


LOGCAT TAIL
--------- beginning of main
12-10 01:53:33.620 I/droid.nightzuku(29140): Using CollectorTypeCC GC.
12-10 01:53:33.622 E/droid.nightzuku(29140): Not starting debugger since process cannot load the jdwp agent.
12-10 01:53:33.626 E/droid.nightzuku(29140): BBinder_init Processname  kerneldroid.nightzuku  
12-10 01:53:33.626 E/droid.nightzuku(29140): BBinder_init hasGetProcessName  kerneldroid.nightzuku
12-10 01:53:33.654 I/droid.nightzuku(29140): AssetManager2(0xb400006d8b60e358) locale list changing from [] to [zh-CN]
12-10 01:53:33.654 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 1
12-10 01:53:33.654 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 0
12-10 01:53:33.657 I/droid.nightzuku(29140): vart_impl, update 109051904, state=109051904
12-10 01:53:33.658 I/ShaderCache(29140): Parse coeffs for /kerneldroid.nightzuku with space syetem(version 3)
12-10 01:53:33.676 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 29172, start = 1
12-10 01:53:33.677 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 29172, start = 0
12-10 01:53:33.684 I/droid.nightzuku(29140): AssetManager2(0xb400006d8b619898) locale list changing from [] to [zh-CN]
--------- beginning of system
12-10 01:53:33.684 I/DisplayManager(29140): Choreographer implicitly registered for the refresh rate.
12-10 01:53:33.685 I/GameManager(29140): __progname=kerneldroid.nightzuku
12-10 01:53:33.686 I/droid.nightzuku(29140): AssetManager2(0xb400006d8b617318) locale list changing from [] to [zh-CN]
12-10 01:53:33.686 I/droid.nightzuku(29140): AssetManager2(0xb400006d8b61ab58) locale list changing from [] to [zh-CN]
12-10 01:53:33.690 I/libEGL  (29140): skip_priority_level=0, isWorkaroundEnable=1
12-10 01:53:33.693 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 1
12-10 01:53:33.693 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 0
12-10 01:53:33.693 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 1
12-10 01:53:33.693 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 0
12-10 01:53:33.695 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 1
12-10 01:53:33.695 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 0
12-10 01:53:33.700 I/AppCompatDelegate(29140): The Activity's LayoutInflater already has a Factory installed so we can not install AppCompat's
12-10 01:53:33.711 W/libc    (29140): Access denied finding property "persist.vivo.ltw.enabled"
12-10 01:53:33.711 I/ShizukuApplication(29140): attachApplication
12-10 01:53:33.712 W/ServiceManagerCppClient(29140): Failed to get isDeclared for mapper/mediatek: Status(-1, EX_SECURITY): 'SELinux denied for service.'
12-10 01:53:33.712 E/Gralloc5(29140): Failed to load mapper.mediatek.so
12-10 01:53:33.715 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 1
12-10 01:53:33.715 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 0
12-10 01:53:34.259 E/droid.nightzuku(29140): [perfctl] 29140 29140 FPSGO ver:7
12-10 01:53:34.259 E/droid.nightzuku(29140): [perfctl] 1 1 1 0
12-10 01:53:34.262 I/BLASTBufferQueue(29140): QoSAllocBuff Successful. Ret 0 
12-10 01:53:34.266 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 1
12-10 01:53:34.266 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 0
12-10 01:53:34.322 I/GrallocExtra(29140): gralloc_extra_query:is_SW3D 0
12-10 01:53:34.322 E/MEMCWrapper(29140): MEMC_POST_PROCESSING_ENABLE_PROPERTY false.
12-10 01:53:34.323 I/Choreographer(29140): Skipped 72 frames!  The application may be doing too much work on its main thread.
12-10 01:53:34.324 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 1
12-10 01:53:34.324 W/VSPA    (29140): Jni_setThreadSpeed write data pid = 29140, tid = 0, start = 0
12-10 01:53:35.240 I/BLASTBufferQueue(29140): QoSAllocBuff Successful. Ret 0 
12-10 01:53:35.243 I/HWUI    (29140): Davey! duration=1519ms; Flags=0, FrameTimelineVsyncId=283333825, IntendedVsync=426522872102608, Vsync=426523470353704, InputEventId=0, HandleInputStart=426523474555955, AnimationStart=426523474557186, PerformTraversalsStart=426524382637724, DrawStart=426524382660493, FrameDeadline=426523503207315, FrameStartTime=426523474386647, FrameInterval=8309043, WorkloadTarget=11600000, SyncQueued=426524384103570, SyncStart=426524384192801, IssueDrawCommandsStart=426524384256801, SwapBuffers=426524389586955, FrameCompleted=426524391446032, DequeueBufferDuration=2261846, QueueBufferDuration=156692, GpuCompleted=426524391446032, SwapBuffersCompleted=426524390032186, DisplayPresentTime=0, CommandSubmissionCompleted=426524389586955, 
12-10 01:53:35.259 I/HWUI    (29140): Davey! duration=1525ms; Flags=1, FrameTimelineVsyncId=283333825, IntendedVsync=426522872102608, Vsync=426523470353704, InputEventId=0, HandleInputStart=426523474555955, AnimationStart=426523474557186, PerformTraversalsStart=426524382637724, DrawStart=426524392417801, FrameDeadline=426522883702608, FrameStartTime=426523474386647, FrameInterval=8309043, WorkloadTarget=11600000, SyncQueued=426524392949724, SyncStart=426524393000186, IssueDrawCommandsStart=426524393043340, SwapBuffers=426524396423032, FrameCompleted=426524397297109, DequeueBufferDuration=617461, QueueBufferDuration=713231, GpuCompleted=426524396451340, SwapBuffersCompleted=426524397297109, DisplayPresentTime=515396075638, CommandSubmissionCompleted=426524396423032, 
12-10 01:53:35.264 I/BLASTBufferQueue(29140): QoSAllocBuff Successful. Ret 0 
12-10 01:53:35.281 I/Choreographer(29140): Skipped 57 frames!  The application may be doing too much work on its main thread.
12-10 01:53:35.293 I/HWUI    (29140): Davey! duration=1559ms; Flags=1, FrameTimelineVsyncId=283333825, IntendedVsync=426522872102608, Vsync=426523470353704, InputEventId=0, HandleInputStart=426523474555955, AnimationStart=426523474557186, PerformTraversalsStart=426524382637724, DrawStart=426524415771647, FrameDeadline=426522883702608, FrameStartTime=426523474386647, FrameInterval=8309043, WorkloadTarget=11600000, SyncQueued=426524417728878, SyncStart=426524417759263, IssueDrawCommandsStart=426524417797109, SwapBuffers=426524431176801, FrameCompleted=426524431787570, DequeueBufferDuration=1177846, QueueBufferDuration=491692, GpuCompleted=426524431205109, SwapBuffersCompleted=426524431787570, DisplayPresentTime=0, CommandSubmissionCompleted=426524431176801, 
12-10 01:53:35.310 I/HWUI    (29140): Davey! duration=967ms; Flags=0, FrameTimelineVsyncId=283334558, IntendedVsync=426523478759001, Vsync=426524428759020, InputEventId=0, HandleInputStart=426524432258109, AnimationStart=426524432259340, PerformTraversalsStart=426524433559340, DrawStart=426524434987570, FrameDeadline=426524417566520, FrameStartTime=426524432127032, FrameInterval=16666667, WorkloadTarget=16600000, SyncQueued=426524435214032, SyncStart=426524435265493, IssueDrawCommandsStart=426524435337801, SwapBuffers=426524443613417, FrameCompleted=426524446168493, DequeueBufferDuration=2151077, QueueBufferDuration=83384, GpuCompleted=426524446168493, SwapBuffersCompleted=426524443890109, DisplayPresentTime=0, CommandSubmissionCompleted=426524443613417, 
12-10 01:53:36.204 I/ImeTracker(29140): kerneldroid.nightzuku:3c76c8a2: onCancelled at PHASE_CLIENT_ALREADY_HIDDEN
12-10 01:53:36.208 I/HWUI    (29140): Davey! duration=885ms; Flags=0, FrameTimelineVsyncId=283334863, IntendedVsync=426524459115747, Vsync=426524459115747, InputEventId=0, HandleInputStart=426524459520570, AnimationStart=426524459521493, PerformTraversalsStart=426525334479263, DrawStart=426525338899955, FrameDeadline=426524500657190, FrameStartTime=426524459511032, FrameInterval=16618156, WorkloadTarget=16600000, SyncQueued=426525339877417, SyncStart=426525340131878, IssueDrawCommandsStart=426525340196878, SwapBuffers=426525342126724, FrameCompleted=426525345007570, DequeueBufferDuration=1273538, QueueBufferDuration=83077, GpuCompleted=426525345007570, SwapBuffersCompleted=426525342364186, DisplayPresentTime=-5476376675312578968, CommandSubmissionCompleted=426525342126724, 
12-10 01:53:36.208 I/HWUI    (29140): Davey! duration=885ms; Flags=0, FrameTimelineVsyncId=283334863, IntendedVsync=426524459115747, Vsync=426524459115747, InputEventId=0, HandleInputStart=426524459520570, AnimationStart=426524459521493, PerformTraversalsStart=426525334479263, DrawStart=426525334508801, FrameDeadline=426524528595433, FrameStartTime=426524459511032, FrameInterval=16618156, WorkloadTarget=16600000, SyncQueued=426525335556878, SyncStart=426525335608186, IssueDrawCommandsStart=426525335678417, SwapBuffers=426525339698724, FrameCompleted=426525344408186, DequeueBufferDuration=3015076, QueueBufferDuration=99923, GpuCompleted=426525344408186, SwapBuffersCompleted=426525340113494, DisplayPresentTime=0, CommandSubmissionCompleted=426525339698724, 
12-10 01:53:39.105 W/libc    (29140): Access denied finding property "ro.vendor.vivo.software.ai.llm.disable"
12-10 01:53:39.135 I/droid.nightzuku(29140): Open vivo delay for GC JIT .
12-10 01:53:39.700 I/droid.nightzuku(29140): Close vivo delay for GC JIT .
12-10 01:53:39.747 I/droid.nightzuku(29140): Open vivo delay for GC JIT .
12-10 01:53:40.514 I/droid.nightzuku(29140): Close vivo delay for GC JIT .
12-10 01:53:41.869 I/HWUI    (29140): [destroy] CanvasContext will be destroyed.
12-10 01:53:41.872 I/HWUI    (29140): [destroy] CanvasContext will be destroyed.
12-10 01:53:41.880 I/HWUI    (29140): [destroy] CanvasContext will be destroyed.
12-10 01:53:41.886 I/HWUI    (29140): [setStopped] CanvasContext will be destroyed.
12-10 01:53:41.887 I/HWUI    (29140): [setStopped] CanvasContext will be destroyed.
12-10 01:53:41.888 I/HWUI    (29140): [setStopped] CanvasContext will be destroyed.
12-10 01:53:41.945 I/droid.nightzuku(29140): vart_impl, update 67108864, state=75497472
12-10 01:53:44.983 I/droid.nightzuku(29140): CollectorTransition concurrent copying GC freed 14MB AllocSpace bytes, 35(828KB) LOS objects, 52% free, 5502KB(1772KB_80KB)/11MB, 3Bd, itvl 11.334s, cpu 26.283ms, paused 61us,15us total 28.924ms
12-10 01:53:44.984 I/droid.nightzuku(29140): vart_bigdata, last_report_time=1796838824984
12-10 01:54:05.656 I/droid.nightzuku(29140): vart_impl, update 109051904, state=109051904
12-10 01:54:05.665 I/BLASTBufferQueue(29140): QoSAllocBuff Successful. Ret 0 
12-10 01:54:05.680 I/HWUI    (29140): [setStopped] CanvasContext will be destroyed.
12-10 01:54:05.705 I/BLASTBufferQueue(29140): QoSAllocBuff Successful. Ret 0 
12-10 01:54:05.714 I/BLASTBufferQueue(29140): QoSAllocBuff Successful. Ret 0
