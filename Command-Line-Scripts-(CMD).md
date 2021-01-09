The [homebridge-blinds](https://github.com/dxdc/homebridge-blinds) plugin can execute besides HTTP requests also scripts via homebridge. They are executed on the homebridge local Unix shell command-line interpreter.

Any of the URL config parameters (`up_url`, `down_url`, `stop_url`, etc.) can be used to trigger command-line scripts instead. To use this feature, simply add the `file://` prefix to the command. The command should be specified in full without URL encoding. This could be used to trigger external blinds commands via serial connection or MQTT.

For example:

```json
      "up_url": "file://python /home/pi/run_script.py"
```

If `file://` is found as the prefix, it is removed and the remaining string is executed directly. _Use caution when defining scripts_ as they are submitted to the system as received.

See the Wiki for examples of user-written scripts. Setting `verbose` to `true` in the config may also be useful for troubleshooting.

More coming soon...