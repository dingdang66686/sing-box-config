# sing-box-config

Shared `template.jsonc` for `poliar` and `kwrt`:

- `template.jsonc`: unified DNS rules, route rules, `rule_set`, and outbound groups (no subscription URLs or secrets).
- `poliar`: fetches `template.jsonc` and sets `lan` DNS server to `192.168.15.1` (`k2p` `dnsmasq`).
- `kwrt`: fetches `template.jsonc` and sets `lan` DNS server to `127.0.0.1` (`kwrt` `dnsmasq`).
