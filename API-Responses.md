# Nodes of Interest

- `/item/ZonePower/value`: `ON` or `OFF` based on the main zone state. Ignore the `/item/Power/value` - this is the state of the receiver, not the state of the zone.
- `/item/InputFuncSelect/value`: Display name of the selected input (e.g., `Roku`, `Xbox One`).
- `/item/selectSurround/value`: Display name of the audio input type (e.g., `Stereo`, `Multi Ch In 7.1`, `Dolby Surround`).
- `/item/MasterVolume/value`: Volume - add 80 to this to get the value to display.
- `/item/Mute/value`: `on` or `off` based on whether mute is enabled.

# Power On

```xml
<?xml version="1.0" encoding="utf-8"?>
<item>
    <FriendlyName>
        <value>Marantz SR5010</value>
    </FriendlyName>
    <Power>
        <value>ON</value>
    </Power>
    <ZonePower>
        <value>ON</value>
    </ZonePower>
    <RenameZone>
        <value>MAIN ZONE</value>
    </RenameZone>
    <TopMenuLink>
        <value>ON</value>
    </TopMenuLink>
    <VideoSelectDisp>
        <value>OFF</value>
    </VideoSelectDisp>
    <VideoSelect>
        <value></value>
    </VideoSelect>
    <VideoSelectOnOff>
        <value>OFF</value>
    </VideoSelectOnOff>
    <VideoSelectLists>
        <value index='ON'>On</value>
        <value index='OFF'>Off</value>
    </VideoSelectLists>
    <ECOModeDisp>
        <value>ON</value>
    </ECOModeDisp>
    <ECOMode>
        <value></value>
    </ECOMode>
    <ECOModeLists>
        <value index='ON'
               table='ECO : ON'
               param='' />
        <value index='OFF'
               table='ECO : OFF'
               param='' />
        <value index='AUTO'
               table='ECO : AUTO'
               param='' />
    </ECOModeLists>
    <AddSourceDisplay>
        <value>FALSE</value>
    </AddSourceDisplay>
    <ModelId>
        <value>9</value>
    </ModelId>
    <BrandId>
        <value>MARANTZ_MODEL</value>
    </BrandId>
    <SalesArea>
        <value>0</value>
    </SalesArea>
    <InputFuncSelect>
        <value>Roku</value>
    </InputFuncSelect>
    <NetFuncSelect>
        <value>FAVORITES</value>
    </NetFuncSelect>
    <selectSurround>
        <value>Stereo</value>
    </selectSurround>
    <VolumeDisplay>
        <value>Absolute</value>
    </VolumeDisplay>
    <MasterVolume>
        <value>-23.0</value>
    </MasterVolume>
    <Mute>
        <value>off</value>
    </Mute>
    <RemoteMaintenance>
        <value></value>
    </RemoteMaintenance>
    <SubwooferDisplay>
        <value>FALSE</value>
    </SubwooferDisplay>
    <Zone2VolDisp>
        <value>TRUE</value>
    </Zone2VolDisp>
    <SleepOff>
        <value>Off</value>
    </SleepOff>
</item>
```

# Power Off

```xml
<?xml version="1.0" encoding="utf-8"?>
<item>
    <FriendlyName>
        <value>Marantz SR5010</value>
    </FriendlyName>
    <Power>
        <value>STANDBY</value>
    </Power>
    <ZonePower>
        <value>OFF</value>
    </ZonePower>
    <RenameZone>
        <value>MAIN ZONE</value>
    </RenameZone>
    <TopMenuLink>
        <value>ON</value>
    </TopMenuLink>
    <VideoSelectDisp>
        <value>OFF</value>
    </VideoSelectDisp>
    <VideoSelect>
        <value></value>
    </VideoSelect>
    <VideoSelectOnOff>
        <value>OFF</value>
    </VideoSelectOnOff>
    <VideoSelectLists>
        <value index='ON'>On</value>
        <value index='OFF'>Off</value>
    </VideoSelectLists>
    <ECOModeDisp>
        <value>ON</value>
    </ECOModeDisp>
    <ECOMode>
        <value></value>
    </ECOMode>
    <ECOModeLists>
        <value index='ON'
               table='ECO : ON'
               param='' />
        <value index='OFF'
               table='ECO : OFF'
               param='' />
        <value index='AUTO'
               table='ECO : AUTO'
               param='' />
    </ECOModeLists>
    <AddSourceDisplay>
        <value>FALSE</value>
    </AddSourceDisplay>
    <ModelId>
        <value>9</value>
    </ModelId>
    <BrandId>
        <value>MARANTZ_MODEL</value>
    </BrandId>
    <SalesArea>
        <value>0</value>
    </SalesArea>
    <InputFuncSelect>
        <value>Roku</value>
    </InputFuncSelect>
    <NetFuncSelect>
        <value>FAVORITES</value>
    </NetFuncSelect>
    <selectSurround>
        <value>Stereo</value>
    </selectSurround>
    <VolumeDisplay>
        <value>Absolute</value>
    </VolumeDisplay>
    <MasterVolume>
        <value>-23.0</value>
    </MasterVolume>
    <Mute>
        <value>off</value>
    </Mute>
    <RemoteMaintenance>
        <value></value>
    </RemoteMaintenance>
    <SubwooferDisplay>
        <value>FALSE</value>
    </SubwooferDisplay>
    <Zone2VolDisp>
        <value>TRUE</value>
    </Zone2VolDisp>
    <SleepOff>
        <value>Off</value>
    </SleepOff>
</item>
```