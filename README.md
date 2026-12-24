# web_server override with fan mode select

ESPHome 2026.12.2's `web_server` component with the v3 web UI rebuilt from
https://github.com/shogsbro/esphome-webserver (branch `climate-fan-mode-select`),
which adds a Fan select to climate entities.

Only `components/web_server/server_index_v3.h` differs from upstream 2026.12.2.
Regenerate this when upgrading ESPHome, since it overrides the built-in component.

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/shogsbro/esphome-webserver
      ref: external-component
    components: [web_server]

web_server:
  version: 3
  local: true
```
