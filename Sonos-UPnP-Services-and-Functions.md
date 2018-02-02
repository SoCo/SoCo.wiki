This is a list of all Sonos UPnP service functions and their signatures. You can use it to find the right function call if the SoCo library does not directly support the action.

This list was compiled using the following code:
```python
from soco.services import *
service_classes = [AVTransport, ContentDirectory, DeviceProperties, RenderingControl, ZoneGroupTopology, AlarmClock, SystemProperties, MusicServices, Queue, GroupManagement, GroupRenderingControl]
for service_class in service_classes:
    service = service_class(player)
    print('== {} =='.format(service.service_type))
    for action in service.iter_actions():
        print(action)
    print()
```

## AVTransport
* `SetAVTransportURI(InstanceID=0, CurrentURI: str, CurrentURIMetaData: str) -> {}`
* `SetNextAVTransportURI(InstanceID=0, NextURI: str, NextURIMetaData: str) -> {}`
* `AddURIToQueue(InstanceID=0, EnqueuedURI: str, EnqueuedURIMetaData: str, DesiredFirstTrackNumberEnqueued: int, EnqueueAsNext: bool) -> {FirstTrackNumberEnqueued: int, NumTracksAdded: int, NewQueueLength: int}`
* `AddMultipleURIsToQueue(InstanceID=0, UpdateID: int, NumberOfURIs: int, EnqueuedURIs: str, EnqueuedURIsMetaData: str, ContainerURI: str, ContainerMetaData: str, DesiredFirstTrackNumberEnqueued: int, EnqueueAsNext: bool) -> {FirstTrackNumberEnqueued: int, NumTracksAdded: int, NewQueueLength: int, NewUpdateID: int}`
* `ReorderTracksInQueue(InstanceID=0, StartingIndex: int, NumberOfTracks: int, InsertBefore: int, UpdateID: int) -> {}`
* `RemoveTrackFromQueue(InstanceID=0, ObjectID: str, UpdateID: int) -> {}`
* `RemoveTrackRangeFromQueue(InstanceID=0, UpdateID: int, StartingIndex: int, NumberOfTracks: int) -> {NewUpdateID: int}`
* `RemoveAllTracksFromQueue(InstanceID=0) -> {}`
* `SaveQueue(InstanceID=0, Title: str, ObjectID: str) -> {AssignedObjectID: str}`
* `BackupQueue(InstanceID=0) -> {}`
* `CreateSavedQueue(InstanceID=0, Title: str, EnqueuedURI: str, EnqueuedURIMetaData: str) -> {NumTracksAdded: int, NewQueueLength: int, AssignedObjectID: str, NewUpdateID: int}`
* `AddURIToSavedQueue(InstanceID=0, ObjectID: str, UpdateID: int, EnqueuedURI: str, EnqueuedURIMetaData: str, AddAtIndex: int) -> {NumTracksAdded: int, NewQueueLength: int, NewUpdateID: int}`
* `ReorderTracksInSavedQueue(InstanceID=0, ObjectID: str, UpdateID: int, TrackList: str, NewPositionList: str) -> {QueueLengthChange: int, NewQueueLength: int, NewUpdateID: int}`
* `GetMediaInfo(InstanceID=0) -> {NrTracks: int, MediaDuration: str, CurrentURI: str, CurrentURIMetaData: str, NextURI: str, NextURIMetaData: str, PlayMedium: [NONE, NETWORK], RecordMedium: [NONE], WriteStatus: str}`
* `GetTransportInfo(InstanceID=0) -> {CurrentTransportState: [STOPPED, PLAYING, PAUSED_PLAYBACK, TRANSITIONING], CurrentTransportStatus: str, CurrentSpeed: [1]}`
* `GetPositionInfo(InstanceID=0) -> {Track: int, TrackDuration: str, TrackMetaData: str, TrackURI: str, RelTime: str, AbsTime: str, RelCount: int, AbsCount: int}`
* `GetDeviceCapabilities(InstanceID=0) -> {PlayMedia: str, RecMedia: str, RecQualityModes: str}`
* `GetTransportSettings(InstanceID=0) -> {PlayMode: [NORMAL, REPEAT_ALL, REPEAT_ONE, SHUFFLE_NOREPEAT, SHUFFLE, SHUFFLE_REPEAT_ONE], RecQualityMode: str}`
* `GetCrossfadeMode(InstanceID=0) -> {CrossfadeMode: bool}`
* `Stop(InstanceID=0) -> {}`
* `Play(InstanceID=0, Speed: [1]) -> {}`
* `Pause(InstanceID=0) -> {}`
* `Seek(InstanceID=0, Unit: [TRACK_NR, REL_TIME, TIME_DELTA], Target: str) -> {}`
* `Next(InstanceID=0) -> {}`
* `NextProgrammedRadioTracks(InstanceID=0) -> {}`
* `Previous(InstanceID=0) -> {}`
* `SetPlayMode(InstanceID=0, NewPlayMode: [NORMAL, REPEAT_ALL, REPEAT_ONE, SHUFFLE_NOREPEAT, SHUFFLE, SHUFFLE_REPEAT_ONE]) -> {}`
* `SetCrossfadeMode(InstanceID=0, CrossfadeMode: bool) -> {}`
* `NotifyDeletedURI(InstanceID=0, DeletedURI: str) -> {}`
* `GetCurrentTransportActions(InstanceID=0) -> {Actions: str}`
* `BecomeCoordinatorOfStandaloneGroup(InstanceID=0) -> {DelegatedGroupCoordinatorID: str, NewGroupID: str}`
* `DelegateGroupCoordinationTo(InstanceID=0, NewCoordinator: str, RejoinGroup: bool) -> {}`
* `BecomeGroupCoordinator(InstanceID=0, CurrentCoordinator: str, CurrentGroupID: str, OtherMembers: str, TransportSettings: str, CurrentURI: str, CurrentURIMetaData: str, SleepTimerState: str, AlarmState: str, StreamRestartState: str, CurrentQueueTrackList: str) -> {}`
* `BecomeGroupCoordinatorAndSource(InstanceID=0, CurrentCoordinator: str, CurrentGroupID: str, OtherMembers: str, CurrentURI: str, CurrentURIMetaData: str, SleepTimerState: str, AlarmState: str, StreamRestartState: str, CurrentAVTTrackList: str, CurrentQueueTrackList: str, CurrentSourceState: str, ResumePlayback: bool) -> {}`
* `ChangeCoordinator(InstanceID=0, CurrentCoordinator: str, NewCoordinator: str, NewTransportSettings: str) -> {}`
* `ChangeTransportSettings(InstanceID=0, NewTransportSettings: str, CurrentAVTransportURI: str) -> {}`
* `ConfigureSleepTimer(InstanceID=0, NewSleepTimerDuration: str) -> {}`
* `GetRemainingSleepTimerDuration(InstanceID=0) -> {RemainingSleepTimerDuration: str, CurrentSleepTimerGeneration: int}`
* `RunAlarm(InstanceID=0, AlarmID: int, LoggedStartTime: str, Duration: str, ProgramURI: str, ProgramMetaData: str, PlayMode: [NORMAL, REPEAT_ALL, REPEAT_ONE, SHUFFLE_NOREPEAT, SHUFFLE, SHUFFLE_REPEAT_ONE], Volume: [0..100], IncludeLinkedZones: bool) -> {}`
* `StartAutoplay(InstanceID=0, ProgramURI: str, ProgramMetaData: str, Volume: [0..100], IncludeLinkedZones: bool, ResetVolumeAfter: bool) -> {}`
* `GetRunningAlarmProperties(InstanceID=0) -> {AlarmID: int, GroupID: str, LoggedStartTime: str}`
* `SnoozeAlarm(InstanceID=0, Duration: str) -> {}`

## ContentDirectory
* `GetSearchCapabilities() -> {SearchCaps: str}`
* `GetSortCapabilities() -> {SortCaps: str}`
* `GetSystemUpdateID() -> {Id: int}`
* `GetAlbumArtistDisplayOption() -> {AlbumArtistDisplayOption: str}`
* `GetLastIndexChange() -> {LastIndexChange: str}`
* `Browse(ObjectID: str, BrowseFlag: [BrowseMetadata, BrowseDirectChildren], Filter: str, StartingIndex: int, RequestedCount: int, SortCriteria: str) -> {Result: str, NumberReturned: int, TotalMatches: int, UpdateID: int}`
* `FindPrefix(ObjectID: str, Prefix: str) -> {StartingIndex: int, UpdateID: int}`
* `GetAllPrefixLocations(ObjectID: str) -> {TotalPrefixes: int, PrefixAndIndexCSV: str, UpdateID: int}`
* `CreateObject(ContainerID: str, Elements: str) -> {ObjectID: str, Result: str}`
* `UpdateObject(ObjectID: str, CurrentTagValue: str, NewTagValue: str) -> {}`
* `DestroyObject(ObjectID: str) -> {}`
* `RefreshShareIndex(AlbumArtistDisplayOption: str) -> {}`
* `RequestResort(SortOrder: str) -> {}`
* `GetShareIndexInProgress() -> {IsIndexing: bool}`
* `GetBrowseable() -> {IsBrowseable: bool}`
* `SetBrowseable(Browseable: bool) -> {}`

## DeviceProperties
* `SetLEDState(DesiredLEDState: [On, Off]) -> {}`
* `GetLEDState() -> {CurrentLEDState: [On, Off]}`
* `AddBondedZones(ChannelMapSet: str) -> {}`
* `RemoveBondedZones(ChannelMapSet: str) -> {}`
* `CreateStereoPair(ChannelMapSet: str) -> {}`
* `SeparateStereoPair(ChannelMapSet: str) -> {}`
* `SetZoneAttributes(DesiredZoneName: str, DesiredIcon: str, DesiredConfiguration: str) -> {}`
* `GetZoneAttributes() -> {CurrentZoneName: str, CurrentIcon: str, CurrentConfiguration: str}`
* `GetHouseholdID() -> {CurrentHouseholdID: str}`
* `GetZoneInfo() -> {SerialNumber: str, SoftwareVersion: str, DisplaySoftwareVersion: str, HardwareVersion: str, IPAddress: str, MACAddress: str, CopyrightInfo: str, ExtraInfo: str, HTAudioIn: int, Flags: int}`
* `SetAutoplayLinkedZones(IncludeLinkedZones: bool) -> {}`
* `GetAutoplayLinkedZones() -> {IncludeLinkedZones: bool}`
* `SetAutoplayRoomUUID(RoomUUID: str) -> {}`
* `GetAutoplayRoomUUID() -> {RoomUUID: str}`
* `SetAutoplayVolume(Volume: [0..100]) -> {}`
* `GetAutoplayVolume() -> {CurrentVolume: int}`
* `ImportSetting(SettingID: int, SettingURI: str) -> {}`
* `SetUseAutoplayVolume(UseVolume: bool) -> {}`
* `GetUseAutoplayVolume() -> {UseVolume: bool}`
* `AddHTSatellite(HTSatChanMapSet: str) -> {}`
* `RemoveHTSatellite(SatRoomUUID: str) -> {}`
* `EnterConfigMode(Mode: str, Options: str) -> {State: str}`
* `ExitConfigMode(Options: str) -> {}`
* `GetButtonState() -> {State: str}`
* `SetButtonLockState(DesiredButtonLockState: [On, Off]) -> {}`
* `GetButtonLockState() -> {CurrentButtonLockState: [On, Off]}`

## RenderingControl
* `GetMute(InstanceID=0, Channel: [Master, LF, RF, SpeakerOnly]) -> {CurrentMute: bool}`
* `SetMute(InstanceID=0, Channel: [Master, LF, RF, SpeakerOnly], DesiredMute: bool) -> {}`
* `ResetBasicEQ(InstanceID=0) -> {Bass: int, Treble: int, Loudness: bool, LeftVolume: int, RightVolume: int}`
* `ResetExtEQ(InstanceID=0, EQType: str) -> {}`
* `GetVolume(InstanceID=0, Channel: [Master, LF, RF]) -> {CurrentVolume: int}`
* `SetVolume(InstanceID=0, Channel: [Master, LF, RF], DesiredVolume: [0..100]) -> {}`
* `SetRelativeVolume(InstanceID=0, Channel: [Master, LF, RF], Adjustment: int) -> {NewVolume: int}`
* `GetVolumeDB(InstanceID=0, Channel: [Master, LF, RF]) -> {CurrentVolume: int}`
* `SetVolumeDB(InstanceID=0, Channel: [Master, LF, RF], DesiredVolume: int) -> {}`
* `GetVolumeDBRange(InstanceID=0, Channel: [Master, LF, RF]) -> {MinValue: int, MaxValue: int}`
* `GetBass(InstanceID=0) -> {CurrentBass: int}`
* `SetBass(InstanceID=0, DesiredBass: [-10..10]) -> {}`
* `GetTreble(InstanceID=0) -> {CurrentTreble: int}`
* `SetTreble(InstanceID=0, DesiredTreble: [-10..10]) -> {}`
* `GetEQ(InstanceID=0, EQType: str) -> {CurrentValue: int}`
* `SetEQ(InstanceID=0, EQType: str, DesiredValue: [-10..10]) -> {}`
* `GetLoudness(InstanceID=0, Channel: [Master, LF, RF]) -> {CurrentLoudness: bool}`
* `SetLoudness(InstanceID=0, Channel: [Master, LF, RF], DesiredLoudness: bool) -> {}`
* `GetSupportsOutputFixed(InstanceID=0) -> {CurrentSupportsFixed: bool}`
* `GetOutputFixed(InstanceID=0) -> {CurrentFixed: bool}`
* `SetOutputFixed(InstanceID=0, DesiredFixed: bool) -> {}`
* `GetHeadphoneConnected(InstanceID=0) -> {CurrentHeadphoneConnected: bool}`
* `RampToVolume(InstanceID=0, Channel: [Master, LF, RF], RampType: [SLEEP_TIMER_RAMP_TYPE, ALARM_RAMP_TYPE, AUTOPLAY_RAMP_TYPE], DesiredVolume: [0..100], ResetVolumeAfter: bool, ProgramURI: str) -> {RampTime: int}`
* `RestoreVolumePriorToRamp(InstanceID=0, Channel: [Master, LF, RF]) -> {}`
* `SetChannelMap(InstanceID=0, ChannelMap: str) -> {}`
* `SetRoomCalibrationX(InstanceID=0, CalibrationID: str, Coefficients: str, CalibrationMode: str) -> {}`
* `GetRoomCalibrationStatus(InstanceID=0) -> {RoomCalibrationEnabled: bool, RoomCalibrationAvailable: bool}`
* `SetRoomCalibrationStatus(InstanceID=0, RoomCalibrationEnabled: bool) -> {}`

## ZoneGroupTopology
* `CheckForUpdate(UpdateType: [All, Software], CachedOnly: bool, Version: str) -> {UpdateItem: str}`
* `BeginSoftwareUpdate(UpdateURL: str, Flags: int, ExtraOptions: str) -> {}`
* `ReportUnresponsiveDevice(DeviceUUID: str, DesiredAction: [Remove, TopologyMonitorProbe, VerifyThenRemoveSystemwide]) -> {}`
* `SubmitDiagnostics(IncludeControllers: bool, Type: str) -> {DiagnosticID: int}`
* `RegisterMobileDevice(MobileDeviceName: str, MobileDeviceUDN: str, MobileIPAndPort: str) -> {}`
* `GetZoneGroupAttributes() -> {CurrentZoneGroupName: str, CurrentZoneGroupID: str, CurrentZonePlayerUUIDsInGroup: str}`
* `GetZoneGroupState() -> {ZoneGroupState: str}`

## AlarmClock
* `SetFormat(DesiredTimeFormat: str, DesiredDateFormat: str) -> {}`
* `GetFormat() -> {CurrentTimeFormat: str, CurrentDateFormat: str}`
* `SetTimeZone(Index: int, AutoAdjustDst: bool) -> {}`
* `GetTimeZone() -> {Index: int, AutoAdjustDst: bool}`
* `GetTimeZoneAndRule() -> {Index: int, AutoAdjustDst: bool, CurrentTimeZone: str}`
* `GetTimeZoneRule(Index: int) -> {TimeZone: str}`
* `SetTimeServer(DesiredTimeServer: str) -> {}`
* `GetTimeServer() -> {CurrentTimeServer: str}`
* `SetTimeNow(DesiredTime: str, TimeZoneForDesiredTime: str) -> {}`
* `GetHouseholdTimeAtStamp(TimeStamp: str) -> {HouseholdUTCTime: str}`
* `GetTimeNow() -> {CurrentUTCTime: str, CurrentLocalTime: str, CurrentTimeZone: str, CurrentTimeGeneration: int}`
* `CreateAlarm(StartLocalTime: str, Duration: str, Recurrence: [ONCE, WEEKDAYS, WEEKENDS, DAILY], Enabled: bool, RoomUUID: str, ProgramURI: str, ProgramMetaData: str, PlayMode: [NORMAL, REPEAT_ALL, SHUFFLE_NOREPEAT, SHUFFLE], Volume: [0..100], IncludeLinkedZones: bool) -> {AssignedID: int}`
* `UpdateAlarm(ID: int, StartLocalTime: str, Duration: str, Recurrence: [ONCE, WEEKDAYS, WEEKENDS, DAILY], Enabled: bool, RoomUUID: str, ProgramURI: str, ProgramMetaData: str, PlayMode: [NORMAL, REPEAT_ALL, SHUFFLE_NOREPEAT, SHUFFLE], Volume: [0..100], IncludeLinkedZones: bool) -> {}`
* `DestroyAlarm(ID: int) -> {}`
* `ListAlarms() -> {CurrentAlarmList: str, CurrentAlarmListVersion: str}`
* `SetDailyIndexRefreshTime(DesiredDailyIndexRefreshTime: str) -> {}`
* `GetDailyIndexRefreshTime() -> {CurrentDailyIndexRefreshTime: str}`

## SystemProperties
* `SetString(VariableName: str, strValue: str) -> {}`
* `GetString(VariableName: str) -> {StringValue: str}`
* `Remove(VariableName: str) -> {}`
* `GetWebCode(AccountType: int) -> {WebCode: str}`
* `ProvisionCredentialedTrialAccountX(AccountType: int, AccountID: str, AccountPassword: str) -> {IsExpired: bool, AccountUDN: str}`
* `MigrateTrialAccountX(TargetAccountType: int, TargetAccountID: str, TargetAccountPassword: str) -> {}`
* `AddAccountX(AccountType: int, AccountID: str, AccountPassword: str) -> {AccountUDN: str}`
* `AddOAuthAccountX(AccountType: int, AccountToken: str, AccountKey: str, OAuthDeviceID: str, AuthorizationCode: str, RedirectURI: str, UserIdHashCode: str) -> {AccountUDN: str, AccountNickname: str}`
* `RemoveAccount(AccountType: int, AccountID: str) -> {}`
* `EditAccountPasswordX(AccountType: int, AccountID: str, NewAccountPassword: str) -> {}`
* `SetAccountNicknameX(AccountUDN: str, AccountNickname: str) -> {}`
* `RefreshAccountCredentialsX(AccountType: int, AccountUID: int, AccountToken: str, AccountKey: str) -> {}`
* `EditAccountMd(AccountType: int, AccountID: str, NewAccountMd: str) -> {}`
* `EnableRDM(RDMValue: bool) -> {}`
* `GetRDM() -> {RDMValue: bool}`
* `ReplaceAccountX(AccountUDN: str, NewAccountID: str, NewAccountPassword: str, AccountToken: str, AccountKey: str, OAuthDeviceID: str) -> {NewAccountUDN: str}`

## MusicServices
* `GetSessionId(ServiceId: int, Username: str) -> {SessionId: str}`
* `ListAvailableServices() -> {AvailableServiceDescriptorList: str, AvailableServiceTypeList: str, AvailableServiceListVersion: str}`

## Queue
* `AddURI(QueueID: int, UpdateID: int, EnqueuedURI: str, EnqueuedURIMetaData: str, DesiredFirstTrackNumberEnqueued: int, EnqueueAsNext: bool) -> {FirstTrackNumberEnqueued: int, NumTracksAdded: int, NewQueueLength: int, NewUpdateID: int}`
* `AddMultipleURIs(QueueID: int, UpdateID: int, ContainerURI: str, ContainerMetaData: str, DesiredFirstTrackNumberEnqueued: int, EnqueueAsNext: bool, NumberOfURIs: int, EnqueuedURIsAndMetaData: str) -> {FirstTrackNumberEnqueued: int, NumTracksAdded: int, NewQueueLength: int, NewUpdateID: int}`
* `AttachQueue(QueueOwnerID: str) -> {QueueID: int, QueueOwnerContext: str}`
* `Backup() -> {}`
* `Browse(QueueID: int, StartingIndex: int, RequestedCount: int) -> {Result: str, NumberReturned: int, TotalMatches: int, UpdateID: int}`
* `CreateQueue(QueueOwnerID: str, QueueOwnerContext: str, QueuePolicy: str) -> {QueueID: int}`
* `RemoveAllTracks(QueueID: int, UpdateID: int) -> {NewUpdateID: int}`
* `RemoveTrackRange(QueueID: int, UpdateID: int, StartingIndex: int, NumberOfTracks: int) -> {NewUpdateID: int}`
* `ReorderTracks(QueueID: int, StartingIndex: int, NumberOfTracks: int, InsertBefore: int, UpdateID: int) -> {NewUpdateID: int}`
* `ReplaceAllTracks(QueueID: int, UpdateID: int, ContainerURI: str, ContainerMetaData: str, CurrentTrackIndex: int, NewCurrentTrackIndices: str, NumberOfURIs: int, EnqueuedURIsAndMetaData: str) -> {NewQueueLength: int, NewUpdateID: int}`
* `SaveAsSonosPlaylist(QueueID: int, Title: str, ObjectID: str) -> {AssignedObjectID: str}`

## GroupManagement
* `AddMember(MemberID: str, BootSeq: int) -> {CurrentTransportSettings: str, GroupUUIDJoined: str, ResetVolumeAfter: bool, VolumeAVTransportURI: str}`
* `RemoveMember(MemberID: str) -> {}`
* `ReportTrackBufferingResult(MemberID: str, ResultCode: int) -> {}`

## GroupRenderingControl
* `GetGroupMute(InstanceID=0) -> {CurrentMute: bool}`
* `SetGroupMute(InstanceID=0, DesiredMute: bool) -> {}`
* `GetGroupVolume(InstanceID=0) -> {CurrentVolume: int}`
* `SetGroupVolume(InstanceID=0, DesiredVolume: [0..100]) -> {}`
* `SetRelativeGroupVolume(InstanceID=0, Adjustment: int) -> {NewVolume: int}`
* `SnapshotGroupVolume(InstanceID=0) -> {}`