<!--
SPDX-FileCopyrightText: 2025 Realms deployment contributors

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Realms (optional)

This playbook can install and configure the [Realms client](https://github.com/umarphaarook/realms) – a polished Matrix web UI.

## Adjusting DNS records

By default, Realms is exposed on the `realms.` subdomain (`realms.example.com`). Create the following DNS record so traffic reaches the Matrix host:

| Type | Name  | Target              |
| ---- | ----- | ------------------- |
| CNAME | `realms` | `matrix.example.com` |

Remember to replace `example.com` with your own domain.

## Adjusting the playbook configuration

Enable Realms and point it at your homeserver by editing `inventory/host_vars/matrix.example.com/vars.yml`:

```yaml
matrix_client_realms_enabled: true
matrix_client_realms_default_hs_url: "https://example.com"
# Optional: pick a different hostname if you don't want realms.example.com
# matrix_client_realms_hostname: "app.example.com"
```

At minimum you must set `matrix_client_realms_default_hs_url`, which becomes the default homeserver inside `config.json`.

### Adjusting the Realms URL (optional)

`matrix_client_realms_hostname` controls the public hostname. After changing it, point the new hostname to your Matrix server (A/AAAA/CNAME). Realms currently needs to be served from `/`, so `matrix_client_realms_path_prefix` must stay as `/`.

### Extending the configuration

You can override any Realms option by adjusting:

- `roles/custom/matrix-client-realms/defaults/main.yml`
- `roles/custom/matrix-client-realms/templates/config.json.j2`

For example, extend the generated `config.json`:

```yaml
matrix_client_realms_configuration_extension_json: |
  {
    "allowCustomHomeservers": false
  }
```

## Installing

After DNS and configuration changes, deploy Realms alongside the rest of the stack:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

`just install-all` / `just setup-all` shortcuts from the [justfile](just.md) work as well.

## Troubleshooting

Logs are available via systemd:

```sh
journalctl -fu matrix-client-realms
```

