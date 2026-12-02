# BikeBeacon T04 72-hour run

The run window started Friday, Nov 20, 2026 at 7:20:39 p.m. Pacific and ended Monday, Nov 23 at 7:20:39 p.m. Pacific. BikeBeacon sent telemetry from the ESP32 over Wi-Fi to EMQX, and Node-RED recorded it on my laptop. The log covers the full test window and includes interruptions and recoveries.

## Results

| Measure | Result |
| --- | ---: |
| Elapsed test window | 72 hours |
| Nominal heartbeat count at one message every two seconds | 129,600 |
| Telemetry messages Node-RED recorded during the window | 126,790 |
| Estimated ESP32 uptime from counters across five boots | 70h 56m 7s |
| Time between samples across the five receive gaps of 10 seconds or more | 1h 6m 12s |
| Estimated telemetry coverage using that 10-second gap threshold | 70h 53m 47s (98.47%) |

## Interruptions and delayed samples

| Date | Last sample → next sample | Interval | What we know |
| --- | --- | ---: | --- |
| Fri, Nov 20 | 8:06:43 p.m. → 8:06:50 p.m. | 6.81s | Cause unknown. |
| Sun, Nov 22 | 2:07:00 a.m. → 2:07:07 a.m. | 7.00s | Cause unknown. |
| Sun, Nov 22 | 5:09:06 p.m. → 5:17:37 p.m. | 8m 30.82s | The laptop lost power. The ESP32 uptime counter also reset. |
| Sun, Nov 22 | 10:29:15 p.m. → 11:17:07 p.m. | 47m 52.62s | The laptop and ESP32 moved to a different Wi-Fi network. Telemetry resumed after the board rejoined Wi-Fi following provisioning. |
| Mon, Nov 23 | 10:44:59 a.m. → 10:53:21 a.m. | 8m 21.71s | The setup returned to the original home Wi-Fi. The ESP32 uptime counter reset. The exact reset action is unknown. |
| Mon, Nov 23 | 3:33:51 p.m. → 3:35:06 p.m. | 1m 15.24s | The laptop lost power. Delayed samples arrived in a burst on recovery. |
| Mon, Nov 23 | 4:52:52 p.m. → 4:53:03 p.m. | 11.71s | Cause unknown. |
| Mon, Nov 23 | 4:53:04 p.m. → 4:53:11 p.m. | 7.69s | Cause unknown. |

## Evidence files

Use [the official telemetry export](telemetry.jsonl) for run calculations. It has 126,790 rows and covers the confirmed window, with the start timestamp included and the end timestamp excluded. The last sample arrived at 7:20:39 p.m. Pacific on Monday. The [manual dashboard download](telemetry_with_padding.jsonl) has 129,260 rows. All 126,790 official rows match byte for byte and in order. The download also includes 1,748 preflight rows and 722 post-run rows. These 2,470 extra rows account for all 474,586 extra bytes. The dashboard button exports the recorder's full history through the download time.

The event files also contain the [connection log](connection.jsonl), [motion log](motion.jsonl), [armed-state log](system.jsonl), [alarm log](alarm.jsonl), and [disarm attempts](attempts.jsonl).