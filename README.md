# 🖥️ dothosts (precisely .hosts file)

`~/.hosts` is a plain-text, per-user file that records **how to reach the machines and
services a person uses**: address, name, user, password, and anything else needed.

It is to a person what `/etc/hosts` is to a machine: a list of hosts. Unlike
`/etc/hosts`, it also holds access details. One line per record, readable and
editable with any text editor, with no tool required to read it.

```
host=192.168.1.20   name=nas      user=alice password=correct-horse
host=203.0.113.7    name=vps      user=root  password=battery-staple
host=192.168.1.31   name=printer
host=github.com     name=gh       user=alice password=ghp_EXAMPLE
host=github.com     name=gh:work  user=alice-at-work password=ghp_EXAMPLE2
```

> Every value above is fake. A real `.hosts` contains secrets: see [Security](#security).

## Specification

Version 1.

### Location

- The file is `~/.hosts`, in the home directory of the user it belongs to.
- Every user has their own file. Records describe what *that user* can reach.

### Syntax

- UTF-8 text, one **record** per line.
- Empty lines and lines whose first non-blank character is `#` are ignored.
- A record is a list of **fields** separated by one or more spaces or tabs.
- A field is `key=value`. The key is everything before the first `=`; the value is
  everything after it, so it may itself contain `=`.
- Keys are lowercase letters, digits, `_`, and `-`.
- Values cannot contain whitespace. There is no quoting and no escaping.
- Field order does not matter. Aligning columns with extra spaces is encouraged.

### Keys

| Key        | Required | Meaning |
| ---------- | -------- | ------- |
| `host`     | yes      | Hostname or IP address. `0.0.0.0` means the local machine. |
| `name`     | no       | Short name used to refer to the record. May contain `:` to name variants of the same host (`gh`, `gh:work`). |
| `user`     | no       | Login name on the host. |
| `password` | no       | Password or token for `user`. |
| `port`     | no       | Port, if not the default one for the service. |

Any other key is an **extension** (for example `piku_server=server1`). Tools must keep
and ignore keys they do not understand.

### Lookup

- **By name**: the first record whose `name` is exactly the requested name.
- **By host**: all records with that `host`. The same host can appear on several lines
  (different users, different purposes), and records without a `name` are valid.
- Later records never override earlier ones; when two records have the same `name`,
  the first one wins.

## Security

A real `.hosts` contains passwords and tokens in clear text. It is safe only as long as
it stays **private, local, and readable by its owner alone**.

- The file must be owned by its user, with mode `0600`:
  ```sh
  chmod 600 ~/.hosts
  ```
- Tools should warn or refuse when the file is readable by group or others, as `ssh`
  does with private keys.
- Never commit it, never put it in a dotfiles repository, never sync it to a public place.
- Prefer SSH keys and short-lived tokens where possible. A `.hosts` record can say *that*
  access exists without holding the secret itself (`host=… name=… user=…`).

## Reading it from the shell

No tool is needed. A minimal lookup in POSIX shell and awk:

```sh
# hosts_get <name> <key>     e.g. hosts_get vps host
hosts_get() {
  awk -v n="$1" -v k="$2" '
    /^[[:space:]]*(#|$)/ { next }
    {
      split("", f)
      for (i = 1; i <= NF; i++) {
        p = index($i, "=")
        if (p) f[substr($i, 1, p - 1)] = substr($i, p + 1)
      }
      if (f["name"] == n) { print f[k]; exit }
    }' "${HOSTS_FILE:-$HOME/.hosts}"
}

ssh "$(hosts_get vps user)@$(hosts_get vps host)"
```

## Users

- [Loop](https://github.com/francescobianco/loop) uses `~/.hosts` as one of the concrete
  sources to find out which declared resources are reachable, and through which path.

## License

[MIT](LICENSE)
