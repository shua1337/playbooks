# Ultron playbooks

The official playbook library for [Ultron](https://github.com/shua1337/Ultron).
Ultron fetches packs from here over HTTPS and installs them; you do not need to
clone this repository to use it.

Everything in this release is read-only except three service restarts, and
nothing here is destructive.

## What's in it

Ten packs. Each is a directory under `packs/`, installed independently.

| Pack | Applies to | Playbooks |
|---|---|---|
| `docker` | any host running at least one container | disk usage, dangling images, unhealthy containers |
| `proxmox` | a Proxmox VE node | cluster/quorum, storage capacity, backup freshness |
| `pihole` | a Pi-hole host | resolver state, blocklist age, restart `pihole-FTL` |
| `unifi` | a UniFi Network Application host | controller state, autobackup age, restart |
| `ubuntu` `debian` `arch` `rhel` `opensuse` `alpine` | hosts of that distribution | pending updates, reboot pending, reclaim package cache |

The six OS packs are offered on **every** host, not only hosts of that
distribution — see [Why the OS packs don't narrow](#why-the-os-packs-dont-narrow).

## Installing

Ultron tracks this repository automatically. To add it by hand, or to install a
single pack:

```bash
python -m ultron.cli library add shua1337/playbooks
python -m ultron.cli library browse shua1337/playbooks
python -m ultron.cli library install shua1337/playbooks --pack proxmox
```

Or from the dashboard: **Playbooks → Playbook library**.

**Installing a pack is not trusting it.** A pack's signatures stay inert until
you explicitly enable it, and nothing in this release ships signatures at all.
A pack's *capability rules* — the files that teach Ultron to recognize a
Proxmox node or a Pi-hole host — do not take effect until Ultron restarts after
the first install. Its playbooks are live immediately.

## Publishing your own

You do not need this repository's blessing, and you do not need to write a
manifest. Point Ultron at any public GitHub repository:

```bash
python -m ultron.cli library add <owner>/<repo>
```

A publishable repository is:

```
playbooks/*.yaml            # required
signatures/*.yaml           # optional
capabilities/*.yaml         # optional
```

…or, for several packs in one repository, that same shape under
`packs/<name>/`. Ultron synthesizes the manifest after fetching.

Three rules that will bite you if you don't know them:

1. **`playbooks/` is flat.** A playbook at `playbooks/mysql/foo.yaml` is
   dropped, not installed — every loader globs non-recursively. Use one
   `packs/<name>/` per engine instead of subdirectories.
2. **Anything else is pruned.** `.github/`, `docker-compose.yml`, `docs/`, a
   `LICENSE` — all removed before install. That is deliberate and harmless;
   it is what lets an ordinary repository be installable at all.
3. **Set `tier` by hand, every time.** `0` read-only, `1` reversible, `2`
   stateful or destructive. Omitting it means `2`. Tier `0` skips the approval
   gate entirely, so a `tier: 0` on a step that writes is the one mistake that
   actually matters in published content.

A third-party pack's signatures are **always** inert until the operator enables
that pack explicitly. That is not a courtesy — inside one pack the signature's
tier and the playbook's tier come from the same author, so there is no
independent check on either.

## Why the OS packs don't narrow

Every playbook in the six distribution packs declares `requires: []` — empty,
deliberately, not forgotten.

Ultron recognizes what a host *is* from three probes: listening TCP ports,
*running* systemd units, and `docker ps`. "Which package manager does this host
use" is none of those — it is host identity, not a running process. An earlier
attempt keyed `apt`/`dnf`/`pacman` on `apt-daily.service`,
`dnf-makecache.service` and `paccache.service`; all three are `Type=oneshot`,
whose state never reaches `running`, so the tokens could never fire.

So until Ultron can detect a distribution, these are offered everywhere. They
fail harmlessly on the wrong host — `pacman` simply isn't there — and the moment
distribution detection lands, each pack's `requires: []` becomes
`requires: [<distro>]` with nothing else rewritten.

## Authoring notes

Two things about Ultron's playbook format are easy to get wrong, and both bit
this repository during development:

- **A step succeeds or fails on exit code alone.** There is no `expect` field
  and no assertion layer; the only output channel is the step's captured
  stdout. So a command whose non-zero exit is a *legitimate answer* inverts into
  a failed playbook. `test -f /var/run/reboot-required` exits 1 when no reboot
  is needed; `dnf needs-restarting -r` exits 1 when one **is**; `pvecm status`
  exits non-zero on a single-node Proxmox. Every such command here is wrapped so
  the exit code reports whether the check *ran*, never what it found.
- **`health_check` only works against a registered service.** It resolves a
  service id through Ultron's monitoring layer, so against a bare host it
  returns "unknown" — and because it propagates failure, the whole playbook
  reports failed on a perfectly healthy target. Use `check_port` for
  reachability.

## License

MIT. See [LICENSE](LICENSE).
