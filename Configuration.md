# 🛠 Configuration

LatencyWatch uses a simple and clean `config.yml` file located in the plugin folder.  
No clutter—just what you need to monitor latency effectively.

---

## 📁 File Location

`/plugins/LatencyWatch/config.yml`

This file is created automatically the first time the server runs with the plugin.  
You can edit it with any text editor like Notepad++, VS Code or even nano.

---

## 🔧 Available Settings

```yaml
latencywatch:
  enabled: true
  excluded-players:
    - "ExampleUser"

ping-display:
  threshold-warning: 300
  color-coding: true

commands:
  enabled:
    - "/ping"
    - "/pinglist"

messages:
  ping-warning: "⚠️ Your ping is too high!"
  reload-success: "LatencyWatch configuration reloaded."
'''

| Setting                      | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
| `latencywatch.enabled`       | Toggles whether LatencyWatch is active globally                             |
| `excluded-players`           | List of players exempt from latency checks and ping display restrictions    |

---

## 🔍 Notes

- Use `/latencywatchreload` to apply changes after editing the config file
- `excluded-players` bypass all latency checks

---

## 🧘 Minimal by Design

LatencyWatch avoids bloated configs and obscure flags. 
Every setting matters, clean, precise, purposeful.

---

Simple YAML. Serious performance.