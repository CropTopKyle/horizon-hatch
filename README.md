# Horizon Hatch

Home Assistant automation for the Hatch Restore 3. [View the YAML](packages/hatch_restore.yaml) or read the [changelog](CHANGELOG.md).

This is my setup for a Restore 3 without a Hatch+ subscription. It uses built-in sounds. Check that your device can play both tracks before you install it. This project does not upload audio or unlock subscription content.

## Before installing

1. Back up Home Assistant. Install the [community Hatch integration](https://github.com/dahlb/ha_hatch), sign in privately and confirm that you can control your Hatch from Home Assistant. Check your local time zone and sun.sun.
2. In Developer Tools > States, find your device's entity IDs. Replace the example IDs in hatch_restore.yaml everywhere they appear. Check the media player's sound_mode_list for Pouring Rain and Distant Thunder. Set weather_enabled to false if you don't have a weather entity.
3. Review the example volume settings before startup. This routine can start playback immediately. Adjust the watchdog template as well as the controller if you change sounds, volumes or times. The clock controls assume a 0–100 range and an Always On option.
4. Copy only hatch_restore.yaml to the packages folder beside configuration.yaml. If packages are already enabled, use your existing setup. Otherwise merge this into configuration.yaml, keeping a single homeassistant key.

```yaml
homeassistant:
  packages: !include_dir_named packages
```

5. Check the configuration and restart Home Assistant. Verify that automation.hatch_bedroom_controller and sensor.hatch_watchdog_status exist under those exact IDs. If Home Assistant adds a suffix, update the references. Avoid running another copy of this routine or overlapping Hatch app schedules.

## How it works

| Local time | Example behavior |
| --- | --- |
| 8 PM | Pouring Rain ramps from 40% toward 65%. The lamp dims through blue tones. |
| 8:30 PM | Distant Thunder takes over at 65%. |
| 9 PM | The lamp turns off. The clock stays at 100%. |
| 4:35 AM | Sound gradually drops toward 40%, then stops at sunrise or 7 AM, whichever comes first. |
| 4:40 AM | The lamp warms gradually, reaching about 30% by 5 AM. |
| Daytime | Sun elevation, weather, seasonal tones and sample holidays influence the lamp. |

## Controls and testing

Add these scripts to a dashboard or phone shortcut. Test them while awake.

- `script.hatch_night_feed` starts 25 minutes of dim red light and Pouring Rain at 60%.
- `script.hatch_manual_hold` pauses scheduled light and sound changes for up to 30 minutes. The 4:40 AM and 9 PM boundaries end a hold early. Use it before touching the hardware or using the Hatch app.
- `script.hatch_resume` clears both timers and reapplies the schedule.

The watchdog checks reported state. After a persistent problem it may refresh playback or reload the integration. It waits two more minutes before posting an unresolved alert in Home Assistant. The cooldown is one hour. Phone alerts are optional. See the final lines of the YAML.

Home Assistant must stay running. The watchdog cannot confirm audible playback or recover a stopped server. Keep a backup alarm. No Windows or VirtualBox scripts are required.
