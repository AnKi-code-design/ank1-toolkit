# Tweak reference

Generated from `app.py` (210 entries). Risk: **safe** = low risk, **caution** = changes behaviour you may rely on, **danger** = lowers security.

Every non-one-time tweak saves the previous value before changing it, and the app re-reads the setting after applying to verify it is active.

## 01. General Configuration

AI features, suggestions, widgets and background apps.

### AI features

| Tweak | Risk | What it changes |
|---|---|---|
| Disable Copilot | safe | `HKCU\Software\Policies\Microsoft\Windows\WindowsCopilot` `TurnOffWindowsCopilot` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsCopilot` `TurnOffWindowsCopilot` = `1` |
| Disable Recall | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI` `DisableAIDataAnalysis` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI` `AllowRecallEnablement` = `0` |
| Disable Click to Do | safe | `HKCU\Software\Policies\Microsoft\Windows\WindowsAI` `DisableClickToDo` = `1` |

### Privacy

| Tweak | Risk | What it changes |
|---|---|---|
| No tips, ads or suggested apps | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SubscribedContent-338388Enabled` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SubscribedContent-338389Enabled` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SubscribedContent-353694Enabled` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SubscribedContent-353696Enabled` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SystemPaneSuggestionsEnabled` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SilentInstalledAppsEnabled` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SoftLandingEnabled` = `0` |
| Disable Windows Spotlight | safe | `HKCU\Software\Policies\Microsoft\Windows\CloudContent` `DisableWindowsSpotlightFeatures` = `1` |
| No web results in Start search | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Search` `BingSearchEnabled` = `0`<br>`HKCU\Software\Policies\Microsoft\Windows\Explorer` `DisableSearchBoxSuggestions` = `1` |
| Disable Widgets and news feed | safe | `HKLM\SOFTWARE\Policies\Microsoft\Dsh` `AllowNewsAndInterests` = `0`<br>`HKCU\SOFTWARE\Policies\Microsoft\Windows\Windows Feeds` `EnableFeeds` = `0` |
| Block background apps | caution | `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy` `LetAppsRunInBackground` = `2` |
| Disable consumer features | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent` `DisableWindowsConsumerFeatures` = `1` |
| Block device companion apps | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\Device Metadata` `PreventDeviceMetadataFromNetwork` = `1` |
| Block Razer/peripheral software auto-install | caution | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\DriverSearching` `SearchOrderConfig` = `0`<br>`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Device Installer` `DisableCoInstallers` = `1` |
| Disable WPBT (reboot) | safe | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager` `DisableWpbtExecution` = `1` |

## 02. Windows Update

When and how updates arrive. Security updates keep installing with every one of these.

### Windows Update

| Tweak | Risk | What it changes |
|---|---|---|
| Stop Windows Update installing drivers | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` `ExcludeWUDriversInQualityUpdate` = `1` |
| No automatic restart while signed in | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU` `NoAutoRebootWithLoggedOnUsers` = `1` |
| Delivery Optimization: no peer uploads | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization` `DODownloadMode` = `0` |
| Security updates only | caution | `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` `DeferFeatureUpdates` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` `DeferFeatureUpdatesPeriodInDays` = `365`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` `DeferQualityUpdates` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` `DeferQualityUpdatesPeriodInDays` = `4` |

### Timing

| Tweak | Risk | What it changes |
|---|---|---|
| Don't get preview updates early | safe | `HKLM\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings` `IsContinuousInnovationOptedIn` = `0` |
| Tell me when a restart is needed | safe | `HKLM\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings` `RestartNotificationsAllowed2` = `1` |
| Delay big feature updates by a year | caution | `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` `DeferFeatureUpdates` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` `DeferFeatureUpdatesPeriodInDays` = `365` |

### Microsoft Store

| Tweak | Risk | What it changes |
|---|---|---|
| No automatic Store app updates | caution | `HKLM\SOFTWARE\Policies\Microsoft\WindowsStore` `AutoDownload` = `2` |

## 03. Interface Tweaks

Context menu, taskbar, Start, dark mode and visual effects.

### Context menu

| Tweak | Risk | What it changes |
|---|---|---|
| Classic right-click menu | safe | `HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32` `(Default)` = `` |

### Taskbar and Start

| Tweak | Risk | What it changes |
|---|---|---|
| Clean taskbar | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Search` `SearchboxTaskbarMode` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `ShowTaskViewButton` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `TaskbarMn` = `0` |
| Align taskbar to the left | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `TaskbarAl` = `0` |
| 'End task' in taskbar right-click | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\TaskbarDeveloperSettings` `TaskbarEndTask` = `1` |
| Show seconds in the clock | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `ShowSecondsInSystemClock` = `1` |
| Never combine taskbar buttons | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `TaskbarGlomLevel` = `2` |
| Full-quality wallpaper | safe | `HKCU\Control Panel\Desktop` `JPEGImportQuality` = `100` |
| Hide Start recommendations | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `Start_IrisRecommendations` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `Start_TrackDocs` = `0` |
| No Snap Layouts hover popup | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `EnableSnapAssistFlyout` = `0` |
| Hide the Settings home page | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer` `SettingsPageVisibility` = `hide:home` |

### Visual effects

| Tweak | Risk | What it changes |
|---|---|---|
| Fast visual effects | safe | `HKCU\Control Panel\Desktop\WindowMetrics` `MinAnimate` = `0`<br>`HKCU\Control Panel\Desktop` `MenuShowDelay` = `200`<br>`HKCU\Software\Microsoft\Windows\DWM` `EnableAeroPeek` = `0`<br>`HKCU\Control Panel\Desktop` `UserPreferencesMask` = `9012038010000000` |
| Turn off transparency | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize` `EnableTransparency` = `0` |
| Dark theme | safe | `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize` `AppsUseLightTheme` = `0`<br>`HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize` `SystemUsesLightTheme` = `0` |
| Always show scrollbars | safe | `HKCU\Control Panel\Accessibility` `DynamicScrollbars` = `0` |

### Lock screen and boot

| Tweak | Risk | What it changes |
|---|---|---|
| Detailed blue screens | safe | `HKLM\SYSTEM\CurrentControlSet\Control\CrashControl` `DisplayParameters` = `1`<br>`HKLM\SYSTEM\CurrentControlSet\Control\CrashControl` `DisableEmoticon` = `1` |

## 04. File Explorer

How folders look and open: extensions, hidden files, Home, navigation pane.

### File Explorer

| Tweak | Risk | What it changes |
|---|---|---|
| Show file extensions | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `HideFileExt` = `0` |
| Show hidden files | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `Hidden` = `1` |
| Open Explorer to This PC | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `LaunchTo` = `1` |
| Detailed copy dialog | safe | `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\OperationStatusManager` `EnthusiastMode` = `1` |
| No ' - Shortcut' suffix | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\NamingTemplates` `ShortcutNameTemplate` = `%s.lnk` |
| Enable long file paths | safe | `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem` `LongPathsEnabled` = `1` |
| Hide Home and Gallery in Explorer | safe | `HKCU\Software\Classes\CLSID\{f874310e-b6b7-47dc-bc84-b9e6b38f5903}` `System.IsPinnedToNameSpaceTree` = `0`<br>`HKCU\Software\Classes\CLSID\{e88865ea-0e1c-4e20-9aa6-edcd0212c87c}` `System.IsPinnedToNameSpaceTree` = `0` |

### Layout

| Tweak | Risk | What it changes |
|---|---|---|
| Compact view | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `UseCompactMode` = `1` |
| Full path in the title bar | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\CabinetState` `FullPath` = `1` |
| Navigation pane follows the open folder | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `NavPaneExpandToCurrentFolder` = `1` |
| No selection checkboxes | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `AutoCheckSelect` = `0` |

### Home

| Tweak | Risk | What it changes |
|---|---|---|
| Home doesn't list recent files and folders | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer` `ShowRecent` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer` `ShowFrequent` = `0` |
| No OneDrive and Microsoft 365 ads | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `ShowSyncProviderNotifications` = `0` |

### Stability

| Tweak | Risk | What it changes |
|---|---|---|
| Open folders in a separate process | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `SeparateProcess` = `1` |

## 05. Notifications

Pop-ups, sounds and Windows' own 'finish setting up' nags.

### Pop-ups

| Tweak | Risk | What it changes |
|---|---|---|
| No notifications on the lock screen | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Notifications\Settings` `NOC_GLOBAL_SETTING_ALLOW_TOASTS_ABOVE_LOCK` = `0` |
| Silent notifications | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Notifications\Settings` `NOC_GLOBAL_SETTING_ALLOW_NOTIFICATION_SOUND` = `0` |

### Windows nags

| Tweak | Risk | What it changes |
|---|---|---|
| No 'finish setting up your device' screen | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\UserProfileEngagement` `ScoobeSystemSettingEnabled` = `0` |
| No 'what's new' welcome after updates | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager` `SubscribedContent-310093Enabled` = `0` |
| No account reminders in Start | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `Start_AccountNotifications` = `0` |
| No Defender summary notifications | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender Security Center\Notifications` `DisableEnhancedNotifications` = `1` |

### Taskbar and Start

| Tweak | Risk | What it changes |
|---|---|---|
| Disable notifications and calendar flyout | caution | `HKCU\Software\Policies\Microsoft\Windows\Explorer` `DisableNotificationCenter` = `1`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\PushNotifications` `ToastEnabled` = `0` |

## 06. Boot & Sign-in

Lock screen, boot messages and what happens when you sign in.

### Visual effects

| Tweak | Risk | What it changes |
|---|---|---|
| No startup app delay | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Serialize` `StartupDelayInMSec` = `0` |

### Lock screen and boot

| Tweak | Risk | What it changes |
|---|---|---|
| Skip the lock screen | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization` `NoLockScreen` = `1` |
| Verbose status messages | safe | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` `VerboseStatus` = `1` |
| Disable startup sound | safe | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI\BootAnimation` `DisableStartupSound` = `1` |
| Num Lock on at startup | safe | `HKU\.DEFAULT\Control Panel\Keyboard` `InitialKeyboardIndicators` = `2`<br>`HKCU\Control Panel\Keyboard` `InitialKeyboardIndicators` = `2` |
| No blur on the sign-in screen | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\System` `DisableAcrylicBackgroundOnLogon` = `1` |

### Sign-in

| Tweak | Risk | What it changes |
|---|---|---|
| Don't reopen apps after sign-in | safe | `HKCU\Software\Microsoft\Windows NT\CurrentVersion\Winlogon` `RestartApps` = `0` |
| No 'Hi' animation for new accounts | safe | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` `EnableFirstLogonAnimation` = `0` |
| Don't sign in by itself after updates | safe | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` `DisableAutomaticRestartSignOn` = `1` |

## 07. Privacy

What Windows and apps collect about you: telemetry, tracking, ad ID, cloud sync and speech.

### Data collection

| Tweak | Risk | What it changes |
|---|---|---|
| Minimise telemetry | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection` `AllowTelemetry` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection` `DoNotShowFeedbackNotifications` = `1`<br>service `DiagTrack` disabled<br>service `dmwappushservice` disabled |
| Leave the Customer Experience Program | safe | `HKLM\SOFTWARE\Policies\Microsoft\SQMClient\Windows` `CEIPEnable` = `0` |
| Disable the app inventory collector | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat` `DisableInventory` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat` `AITEnable` = `0` |
| Never ask for feedback | safe | `HKCU\Software\Microsoft\Siuf\Rules` `NumberOfSIUFInPeriod` = `0` |
| No tailored experiences, inking or typing data | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Privacy` `TailoredExperiencesWithDiagnosticDataEnabled` = `0`<br>`HKCU\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy` `HasAccepted` = `0`<br>`HKCU\Software\Microsoft\Input\TIPC` `Enabled` = `0`<br>`HKCU\Software\Microsoft\InputPersonalization` `RestrictImplicitInkCollection` = `1`<br>`HKCU\Software\Microsoft\InputPersonalization` `RestrictImplicitTextCollection` = `1`<br>`HKCU\Software\Microsoft\InputPersonalization\TrainedDataStore` `HarvestContacts` = `0` |
| PowerShell 7 telemetry off | safe | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` `POWERSHELL_TELEMETRY_OPTOUT` = `1` |

### Tracking

| Tweak | Risk | What it changes |
|---|---|---|
| Disable advertising ID | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo` `Enabled` = `0` |
| Disable activity history | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\System` `PublishUserActivities` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows\System` `UploadUserActivities` = `0` |
| Don't track app launches | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` `Start_TrackProgs` = `0` |
| Apps can't read diagnostic info | safe | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\appDiagnostics` `Value` = `Deny` |
| Hide your language list from websites | safe | `HKCU\Control Panel\International\User Profile` `HttpAcceptLanguageOptOut` = `1` |
| Disable location tracking | caution | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location` `Value` = `Deny`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Sensor\Overrides\{BFA794E4-F964-4FDB-90F6-51056BFE4B44}` `SensorPermissionState` = `0`<br>`HKLM\SYSTEM\Maps` `AutoUpdateEnabled` = `0`<br>service `lfsvc` disabled |

### Cloud

| Tweak | Risk | What it changes |
|---|---|---|
| No clipboard sync between devices | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\System` `AllowCrossDeviceClipboard` = `0` |
| No cloud content in Windows search | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\SearchSettings` `IsMSACloudSearchEnabled` = `0`<br>`HKCU\Software\Microsoft\Windows\CurrentVersion\SearchSettings` `IsAADCloudSearchEnabled` = `0` |
| Turn off online speech recognition | safe | `HKCU\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy` `HasAccepted` = `0` |

## 08. Performance

Scheduler, memory, timer and GPU interrupt tweaks.

### Scheduler

| Tweak | Risk | What it changes |
|---|---|---|
| Multimedia scheduler for games | safe | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile` `SystemResponsiveness` = `0`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile` `NetworkThrottlingIndex` = `4294967295`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games` `GPU Priority` = `8`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games` `Priority` = `6`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games` `Scheduling Category` = `High`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games` `SFIO Priority` = `High` |
| Foreground priority boost | safe | `HKLM\SYSTEM\CurrentControlSet\Control\PriorityControl` `Win32PrioritySeparation` = `38` |
| Disable Fault Tolerant Heap | safe | `HKLM\SOFTWARE\Microsoft\FTH` `Enabled` = `0` |

### Memory and storage

| Tweak | Risk | What it changes |
|---|---|---|
| Keep the kernel in RAM (reboot) | caution | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management` `DisablePagingExecutive` = `1` |
| Group svchost services (reboot) | caution | custom routine in `app.py` |
| More memory for the file system cache (reboot) | safe | custom routine in `app.py` |

### Timers and interrupts

| Tweak | Risk | What it changes |
|---|---|---|
| Low-latency timer (reboot) | caution | `bcdedit /set disabledynamictick yes`, `bcdedit /set useplatformtick no` |
| GPU message-signalled interrupts (reboot) | caution | custom routine in `app.py` |
| Disable multiplane overlay (MPO) (reboot) | caution | `HKLM\SOFTWARE\Microsoft\Windows\Dwm` `OverlayTestMode` = `5` |

### Responsiveness

| Tweak | Risk | What it changes |
|---|---|---|
| Deal with frozen apps faster | safe | `HKCU\Control Panel\Desktop` `HungAppTimeout` = `2000`<br>`HKCU\Control Panel\Desktop` `WaitToKillAppTimeout` = `2000` |
| Faster shutdown (reboot) | caution | `HKLM\SYSTEM\CurrentControlSet\Control` `WaitToKillServiceTimeout` = `2000` |
| Instant hover | safe | `HKCU\Control Panel\Mouse` `MouseHoverTime` = `10` |
| Faster folder opening | safe | `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\Bags\AllFolders\Shell` `FolderType` = `NotSpecified` |

## 09. Gaming

Game Mode, Game Bar, background recording and how Windows presents games.

### Gaming

| Tweak | Risk | What it changes |
|---|---|---|
| Game Mode on | safe | `HKCU\Software\Microsoft\GameBar` `AutoGameModeEnabled` = `1` |
| Disable Game DVR background recording | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\GameDVR` `AppCaptureEnabled` = `0`<br>`HKCU\System\GameConfigStore` `GameDVR_Enabled` = `0` |
| Fullscreen: Windows defaults | safe | `HKCU\System\GameConfigStore` `GameDVR_FSEBehaviorMode` = `2`<br>`HKCU\System\GameConfigStore` `GameDVR_HonorUserFSEBehaviorMode` = `0`<br>`HKCU\System\GameConfigStore` `GameDVR_DXGIHonorFSEWindowsCompatible` = `0` |
| Hardware-accelerated GPU scheduling (reboot) | safe | `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers` `HwSchMode` = `2` |

### Controller

| Tweak | Risk | What it changes |
|---|---|---|
| Xbox button doesn't open Game Bar | safe | `HKCU\Software\Microsoft\GameBar` `UseNexusForGameBarEnabled` = `0` |

### Graphics

| Tweak | Risk | What it changes |
|---|---|---|
| Optimizations for windowed games | safe | custom routine in `app.py` |
| Variable refresh rate for older games | safe | custom routine in `app.py` |

### Game Bar

| Tweak | Risk | What it changes |
|---|---|---|
| No Game Bar tips when a game starts | safe | `HKCU\Software\Microsoft\GameBar` `ShowStartupPanel` = `0` |

### Smoothness

| Tweak | Risk | What it changes |
|---|---|---|
| Keep the DirectX shader cache | safe | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\VolumeCaches\D3D Shader Cache` `Autorun` = `0` |
| Unpark all CPU cores | safe | custom routine in `app.py` |
| System-wide timer resolution (reboot) | caution | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel` `GlobalTimerResolutionRequests` = `1` |
| Turn off memory compression (reboot) | caution | custom routine in `app.py` |

### Devices

| Tweak | Risk | What it changes |
|---|---|---|
| Dynamic Lighting off | safe | `HKCU\Software\Microsoft\Lighting` `AmbientLightingEnabled` = `0` |

## 10. Storage

SSD and file system settings, and Windows' disk-space checks.

### Memory and storage

| Tweak | Risk | What it changes |
|---|---|---|
| NTFS tuning (reboot) | safe | `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem` `NtfsDisable8dot3NameCreation` = `1`<br>`HKLM\SYSTEM\CurrentControlSet\Control\FileSystem` `NtfsMemoryUsage` = `2` |
| No last-access timestamps | safe | `fsutil behavior set disablelastaccess 1` |

### SSD

| Tweak | Risk | What it changes |
|---|---|---|
| TRIM on for SSDs | safe | custom routine in `app.py` |

### Disk space

| Tweak | Risk | What it changes |
|---|---|---|
| Keep the thumbnail cache | safe | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\VolumeCaches\Thumbnail Cache` `Autorun` = `0` |
| No low disk space warnings | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer` `NoLowDiskSpaceChecks` = `1` |

### Privacy

| Tweak | Risk | What it changes |
|---|---|---|
| Disable Storage Sense | safe | `HKCU\Software\Microsoft\Windows\CurrentVersion\StorageSense\Parameters\StoragePolicy` `01` = `0` |

### Maintenance

| Tweak | Risk | What it changes |
|---|---|---|
| Disable reserved storage | caution | `DISM /Online /Set-ReservedStorageState /State:Disabled` |

## 11. Power

Power plan and the power-saving features that add latency: throttling, sleep states, USB and PCIe link power.

### Power plan

| Tweak | Risk | What it changes |
|---|---|---|
| Ultimate Performance power plan | safe | custom routine in `app.py` |
| PCI Express link power saving off | safe | custom routine in `app.py` |
| USB 3 link power saving off | safe | custom routine in `app.py` |
| Never turn off drives | safe | custom routine in `app.py` |

### Power saving

| Tweak | Risk | What it changes |
|---|---|---|
| Turn off power throttling | safe | `HKLM\SYSTEM\CurrentControlSet\Control\Power\PowerThrottling` `PowerThrottlingOff` = `1` |
| Turn off hibernation and Fast Startup | caution | `powercfg /hibernate off`<br>`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Power` `HiberbootEnabled` = `0` |
| USB selective suspend off | safe | `HKLM\SYSTEM\CurrentControlSet\Services\usbhub\Parameters` `DisableSelectiveSuspend` = `1`<br>`HKLM\SYSTEM\CurrentControlSet\Control\usbstor` `EnableIdleUsbSelectiveSuspend` = `0` |

### Sleep

| Tweak | Risk | What it changes |
|---|---|---|
| Disable wake timers | safe | custom routine in `app.py` |
| Never sleep when plugged in | safe | custom routine in `app.py` |

## 12. Input & Audio

Mouse, keyboard, controller and sound behaviour.

### Mouse and keyboard

| Tweak | Risk | What it changes |
|---|---|---|
| Mouse: no acceleration | safe | `HKCU\Control Panel\Mouse` `MouseSpeed` = `0`<br>`HKCU\Control Panel\Mouse` `MouseThreshold1` = `0`<br>`HKCU\Control Panel\Mouse` `MouseThreshold2` = `0` |
| Fastest key repeat | safe | `HKCU\Control Panel\Keyboard` `KeyboardDelay` = `0`<br>`HKCU\Control Panel\Keyboard` `KeyboardSpeed` = `31` |
| No Sticky/Filter/Toggle Keys popups | safe | `HKCU\Control Panel\Accessibility\StickyKeys` `Flags` = `506`<br>`HKCU\Control Panel\Accessibility\ToggleKeys` `Flags` = `58`<br>`HKCU\Control Panel\Accessibility\Keyboard Response` `Flags` = `122` |
| No Alt+Shift / Ctrl+Shift layout switching | safe | `HKCU\Keyboard Layout\Toggle` `Hotkey` = `3`<br>`HKCU\Keyboard Layout\Toggle` `Language Hotkey` = `3`<br>`HKCU\Keyboard Layout\Toggle` `Layout Hotkey` = `3` |

### Sound

| Tweak | Risk | What it changes |
|---|---|---|
| Don't lower other sounds during calls | safe | `HKCU\Software\Microsoft\Multimedia\Audio` `UserDuckingPreference` = `3` |

## 13. Network

TCP/IP, adapter power saving and DNS.

### TCP/IP

| Tweak | Risk | What it changes |
|---|---|---|
| TCP defaults that work | safe | `netsh int tcp set global autotuninglevel=normal`<br>`HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters` `EnableICMPRedirect` = `0`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile` `NetworkThrottlingIndex` = `4294967295` |
| Lower ping: disable Nagle | safe | custom routine in `app.py` |
| No reserved QoS bandwidth | safe | `HKLM\SOFTWARE\Policies\Microsoft\Windows\Psched` `NonBestEffortLimit` = `0` |
| Prefer IPv4 over IPv6 (reboot) | caution | `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters` `DisabledComponents` = `32` |
| Disable Teredo | caution | `netsh interface teredo set state disabled` |

### Adapter

| Tweak | Risk | What it changes |
|---|---|---|
| Network adapter: no power saving (reboot) | caution | custom routine in `app.py` |

### DNS

| Tweak | Risk | What it changes |
|---|---|---|
| Use Cloudflare DNS (1.1.1.1) | safe | custom routine in `app.py` |

## 14. Browsers

Chrome, Edge and Brave: settings that make pages load, scroll and switch slowly. Applies to every one of them that is installed.

### Speed

| Tweak | Risk | What it changes |
|---|---|---|
| Browsers use the graphics card | safe | `HKLM\SOFTWARE\Policies\Google\Chrome` `HardwareAccelerationModeEnabled` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `HardwareAccelerationModeEnabled` = `1`<br>`HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `HardwareAccelerationModeEnabled` = `1` |
| Keep tabs loaded | safe | `HKLM\SOFTWARE\Policies\Google\Chrome` `HighEfficiencyModeEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `HighEfficiencyModeEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `SleepingTabsEnabled` = `0` |
| Keep the browser cache when closing | safe | custom routine in `app.py` |

## 15. NVIDIA

Driver-level tweaks for GeForce cards. Applied to the NVIDIA driver key that is detected.

### Driver and telemetry

| Tweak | Risk | What it changes |
|---|---|---|
| Disable NVIDIA telemetry | safe | `HKLM\SOFTWARE\NVIDIA Corporation\NvControlPanel2\Client` `OptInOrOutPreference` = `0`<br>`HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Global\Startup` `SendTelemetryData` = `0` |
| Quiet NVIDIA tray and update popups | safe | `HKCU\SOFTWARE\NVIDIA Corporation\Global\GFExperience` `NotifyNewDisplayUpdates` = `0`<br>`HKLM\SOFTWARE\NVIDIA Corporation\Global\CoProcManager` `ShowTrayIcon` = `0`<br>`HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Global\NVTweak` `HideXGpuTrayIcon` = `1` |
| Developer settings in Control Panel | safe | `HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Global\NVTweak` `NvDevToolsVisible` = `1`<br>`HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Global\NVTweak` `RmProfilingAdminOnly` = `0` |
| Disable driver debug logging (reboot) | safe | NVIDIA driver key `RmLogonRC` = `0`<br>NVIDIA driver key `RMIntrDetailedLogs` = `0`<br>NVIDIA driver key `RMCtxswLog` = `0`<br>NVIDIA driver key `RMNvLog` = `0`<br>`HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Parameters` `LogWarningEntries` = `0`<br>`HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Parameters` `LogPagingEntries` = `0`<br>`HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Parameters` `LogEventEntries` = `0`<br>`HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Parameters` `LogErrorEntries` = `0` |
| Disable NVIDIA Display Container | caution | service `NVDisplay.ContainerLocalSystem` disabled |

### Power and latency

| Tweak | Risk | What it changes |
|---|---|---|
| Disable display power saving (reboot) | safe | `HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Global\NVTweak` `DisplayPowerSaving` = `0`<br>`HKLM\SOFTWARE\NVIDIA Corporation\Global\NVTweak` `DisplayPowerSaving` = `0` |
| Disable runtime power management (reboot) | caution | NVIDIA driver key `EnableRuntimePowerManagement` = `0` |
| Keep HDMI/DP audio awake (reboot) | safe | `HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm` `EnableHDAudioD3Cold` = `0` |
| Lock the highest P-state (reboot) | caution | NVIDIA driver key `DisableDynamicPstate` = `1`<br>NVIDIA driver key `DisableAsyncPstates` = `1` |
| Disable PCIe link power saving (ASPM) (reboot) | caution | NVIDIA driver key `RmOverrideSupportChipsetAspm` = `1`<br>NVIDIA driver key `RMDisableGpuASPMFlags` = `3`<br>NVIDIA driver key `RMEnableASPMAtLoad` = `0` |

### Display

| Tweak | Risk | What it changes |
|---|---|---|
| Disable HDCP 2.2 (reboot) | caution | NVIDIA driver key `RmDisableHdcp22` = `1` |

## 16. AMD

Driver-level tweaks for Radeon cards. Applied to the AMD driver key that is detected.

### Power and clocks

| Tweak | Risk | What it changes |
|---|---|---|
| Disable ULPS (reboot) | caution | AMD driver key `EnableUlps` = `0` |
| Force 3D performance mode (reboot) | caution | AMD driver key `PP_Force3DPerformanceMode` = `1`<br>AMD driver key `PP_ForceHighDPMLevel` = `1` |
| Disable clock gating (reboot) | caution | AMD driver key `DisableAllClockGating` = `1`<br>AMD driver key `DisableGfxClockGating` = `1`<br>AMD driver key `DisableSysClockGating` = `1`<br>AMD driver key `DisableGfxCoarseGrainClockGating` = `1`<br>AMD driver key `DisableGfxMediumGrainClockGating` = `1` |
| Disable power gating (reboot) | caution | AMD driver key `DisablePowerGating` = `1`<br>AMD driver key `DisableCpPowerGating` = `1`<br>AMD driver key `DisableGFXPipelinePowerGating` = `1`<br>AMD driver key `DisableDynamicGfxMGPowerGating` = `1`<br>AMD driver key `DisableStaticGfxMGPowerGating` = `1`<br>AMD driver key `PP_GPUPowerDownEnabled` = `0` |
| Disable GFX light sleep (reboot) | caution | AMD driver key `DisableGfxCoarseGrainLightSleep` = `1`<br>AMD driver key `DisableGfxCpLightSleep` = `1`<br>AMD driver key `DisableGfxMediumGrainLightSleep` = `1`<br>AMD driver key `DisableGfxRlcLightSleep` = `1`<br>AMD driver key `DisableDrmLightSleep` = `1` |
| Disable PCIe link power saving (ASPM) (reboot) | caution | AMD driver key `DisableAspmL0s` = `1`<br>AMD driver key `DisableAspmL1` = `1`<br>AMD driver key `EnableAspmL0s` = `0`<br>AMD driver key `EnableAspmL1` = `0` |

### Features

| Tweak | Risk | What it changes |
|---|---|---|
| Disable Radeon Boost (reboot) | safe | AMD driver key `KMD_RadeonBoostEnabled` = `0` |
| Disable frame buffer compression (reboot) | safe | AMD driver key `DisableFBCSupport` = `1` |
| Disable spread spectrum (reboot) | safe | AMD driver key `EnableSpreadSpectrum` = `0` |

## 17. Advanced Configuration

Services and maintenance. Disabled services are saved so Undo restores them.

### Services

| Tweak | Risk | What it changes |
|---|---|---|
| Disable Xbox services | caution | service `XblAuthManager` disabled<br>service `XblGameSave` disabled<br>service `XboxNetApiSvc` disabled<br>service `XboxGipSvc` disabled |
| Disable printing | caution | service `Spooler` disabled |
| Disable Bluetooth | caution | service `bthserv` disabled |
| Disable search indexing | caution | service `WSearch` disabled |
| Disable SysMain (Superfetch) | caution | service `SysMain` disabled |
| Disable Windows Error Reporting | safe | service `WerSvc` disabled |
| Disable unused services | safe | service `Fax` disabled<br>service `MapsBroker` disabled<br>service `RetailDemo` disabled |
| Block OneDrive sync | caution | `HKLM\SOFTWARE\Policies\Microsoft\Windows\OneDrive` `DisableFileSyncNGSC` = `1` |

### Maintenance

| Tweak | Risk | What it changes |
|---|---|---|
| Disable automatic maintenance | caution | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\Maintenance` `MaintenanceDisabled` = `1` |
| Hardware clock in UTC | caution | `HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation` `RealTimeIsUniversal` = `1` |
| Uninstall OneDrive (one-time) | caution | custom routine in `app.py` |

### Browsers

| Tweak | Risk | What it changes |
|---|---|---|
| Debloat Microsoft Edge | safe | `HKLM\SOFTWARE\Policies\Microsoft\EdgeUpdate` `CreateDesktopShortcutDefault` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `StartupBoostEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `BackgroundModeEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `PersonalizationReportingEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `ShowRecommendationsEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `HideFirstRunExperience` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `UserFeedbackAllowed` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `ConfigureDoNotTrack` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `EdgeShoppingAssistantEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `ShowMicrosoftRewards` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `EdgeCollectionsEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `CryptoWalletEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `DiagnosticData` = `0`<br>`HKLM\SOFTWARE\Policies\Microsoft\Edge` `WebWidgetAllowed` = `0` |
| Debloat Brave | safe | `HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `BraveRewardsDisabled` = `1`<br>`HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `BraveWalletDisabled` = `1`<br>`HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `BraveVPNDisabled` = `1`<br>`HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `BraveAIChatEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `BraveStatsPingEnabled` = `0`<br>`HKLM\SOFTWARE\Policies\BraveSoftware\Brave` `BraveNewsDisabled` = `1` |

## 18. Debloat

Remove preinstalled apps you do not use. Status shows whether each app is still installed; reinstall any of them from the Microsoft Store.

### Microsoft apps

| Tweak | Risk | What it changes |
|---|---|---|
| Clipchamp | safe | removes the Store package (all users) |
| Microsoft News | safe | removes the Store package (all users) |
| Weather | safe | removes the Store package (all users) |
| Bing Search | safe | removes the Store package (all users) |
| Get Help | safe | removes the Store package (all users) |
| Tips | safe | removes the Store package (all users) |
| Microsoft 365 (Office hub) | safe | removes the Store package (all users) |
| Solitaire Collection | safe | removes the Store package (all users) |
| People | safe | removes the Store package (all users) |
| Power Automate | safe | removes the Store package (all users) |
| Microsoft To Do | safe | removes the Store package (all users) |
| Feedback Hub | safe | removes the Store package (all users) |
| Maps | safe | removes the Store package (all users) |
| Movies & TV | safe | removes the Store package (all users) |
| Family Safety | safe | removes the Store package (all users) |
| Cortana | safe | removes the Store package (all users) |
| Dev Home | safe | removes the Store package (all users) |

### Communication

| Tweak | Risk | What it changes |
|---|---|---|
| Outlook (new) | caution | removes the Store package (all users) |
| Microsoft Teams (personal) | caution | removes the Store package (all users) |
| Phone Link | caution | removes the Store package (all users) |
| Copilot app | safe | removes the Store package (all users) |

### Media

| Tweak | Risk | What it changes |
|---|---|---|
| Media Player | caution | removes the Store package (all users) |
| Sound Recorder | caution | removes the Store package (all users) |

### Xbox

| Tweak | Risk | What it changes |
|---|---|---|
| Xbox Game Bar | caution | removes the Store package (all users) |
| Xbox app | caution | removes the Store package (all users) |

## 19. Security

These weaken your PC's protection. Each one shows what it exposes.

### User Account Control

| Tweak | Risk | What it changes |
|---|---|---|
| Silence UAC prompts | danger | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` `ConsentPromptBehaviorAdmin` = `0` |

### Microsoft Defender

| Tweak | Risk | What it changes |
|---|---|---|
| Disable Microsoft Defender (reboot) | danger | `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender` `DisableAntiSpyware` = `1`<br>`HKLM\SOFTWARE\Policies\Microsoft\Windows Defender` `DisableRealtimeMonitoring` = `1` |

### Core isolation

| Tweak | Risk | What it changes |
|---|---|---|
| Disable core isolation (VBS / HVCI) (reboot) | danger | `HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard` `EnableVirtualizationBasedSecurity` = `0`<br>`HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity` `Enabled` = `0` |

### Processor mitigations

| Tweak | Risk | What it changes |
|---|---|---|
| Disable Spectre/Meltdown mitigations (reboot) | danger | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management` `FeatureSettingsOverride` = `3`<br>`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management` `FeatureSettingsOverrideMask` = `3` |

## 20. Cleanup

One-time clean-ups. These cannot be undone.

### Disk

| Tweak | Risk | What it changes |
|---|---|---|
| Temp files and caches (one-time) | safe | custom routine in `app.py` |
| Windows Update download cache (one-time) | safe | custom routine in `app.py` |
| Discord cache (one-time) | safe | custom routine in `app.py` |
| npm, pip and uv caches (one-time) | safe | custom routine in `app.py` |
| Thumbnail cache (one-time) | safe | custom routine in `app.py` |

### Logs

| Tweak | Risk | What it changes |
|---|---|---|
| Clear all event logs (one-time) | caution | custom routine in `app.py` |

## 21. Troubleshooting

Repair tools. Run them when something is broken.

### Repair

| Tweak | Risk | What it changes |
|---|---|---|
| Restart Explorer (one-time) | safe | custom routine in `app.py` |
| Flush DNS cache (one-time) | safe | custom routine in `app.py` |
| Reset network stack (reboot) (one-time) | caution | custom routine in `app.py` |
| Repair Windows (DISM + SFC) (one-time) | safe | custom routine in `app.py` |
| Fix opening ISO files (one-time) | safe | custom routine in `app.py` |
