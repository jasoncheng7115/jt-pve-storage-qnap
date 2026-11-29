# Changelog

Every 0.x release is a prerelease. **So far this plugin has been tested on
one QNAP NAS.**

The register of what has been verified against real hardware, and what has not,
is [docs/TESTING.md](docs/TESTING.md). It is more useful than this file for
deciding whether to trust a given release.

## [0.6.5] - 2026-11-29

### Changed

- **Proxmox VE 9.3's Node > SAN view now refuses to wipe this plugin's disks**,
  in the default `shared` target mode. The plugin writes the target's IQN into
  the storage's `target` setting at `pvesm add` and at every `pvesm set`, and
  the view then shows the storage as the owner of these disks. A storage added
  with an earlier version gets it at its next `pvesm set <storeid>`. **Every
  node needs 0.6.5 or later**: an older version removes the setting the next
  time it writes the storage configuration. In `per-volume` mode the view
  cannot be told.
- **The add and edit dialog of Proxmox VE 9.3** shows the type as
  "QNAP (iSCSI)", gives every field a title, and moves the rarely changed ones
  to the advanced section. Older versions ignore all of it.
- 10 unit tests added, 298 in total.

### Documentation

- [docs/TESTING.md](docs/TESTING.md) item 20: whether the SAN view refuses a
  wipe on a real NAS.

## [0.6.4] - 2026-11-27

### Changed

- **Proxmox VE 9.3.** The plugin now implements storage API 17, so 9.3 no
  longer prints "implementing an older storage API" for it on every load. On
  earlier versions it declares what that version supports, as before.
- **Disk export announces the size of the device it reads**, not the capacity
  the NAS reports. Proxmox VE 9.3's own importers refuse a stream whose length
  differs from its header, so a disk moved from this storage to an LVM or RBD
  storage on 9.3 would have failed had the two ever differed.
- **Disk import refuses a stream that is shorter or longer than its header**,
  on 9.2 as well. A short stream used to leave the end of the new disk holding
  whatever the LUN held before.
- **`pvesm add` refuses a node without a working open-iscsi before it creates
  anything on the NAS.** Proxmox VE 9.3 activates a new storage only after
  writing its configuration, and undoes the add if that fails; the check now
  comes first.
- **Disk export refuses a device smaller than its LUN.** A disk grown on the
  NAS that this node's device has not caught up with used to export without
  its end.
- 12 unit tests added, 288 in total. The unit tests and the simulator ran on
  Proxmox VE 9.2 and on 9.3.

### Documentation

- **Proxmox VE 9.3's Node > SAN view can wipe this plugin's disks.** It cannot
  tell that a disk of a third-party plugin is in use, and can list a stopped
  guest's disk as unused. The READMEs and the site say not to wipe a LUN there
  without looking it up on the NAS first.
- [docs/TESTING.md](docs/TESTING.md) item 19: a disk move to and from another
  storage on 9.3.

## [0.6.3] - 2026-10-03

### Added

- **QuTS hero h6.0 and later: disks.** Adding a storage (with CHAP), and
  creating, deleting, attaching and detaching disks now work on h6, through the
  interface h6 takes changes through. Every request the plugin sends there was
  seen to work on h6.0.1, except the one that changes CHAP on an existing
  target at `pvesm set`, whose result the plugin reads back. The plugin's own
  use of them has not yet been run on an h6 NAS: see item 18 in [docs/TESTING.md](docs/TESTING.md).
  Snapshots, rollback, clones, templates, growing or renaming a disk, thick LUNs
  and a 4096-byte sector size are not available on h6 yet, and are refused
  before anything is sent. Reads work the same way on every firmware.

### Changed

- 0.6.1 refused QuTS hero h6.0 and later at `pvesm add`. It no longer does: it
  says what is and is not available there instead, and so does
  `pve-qnap-api-probe`.
- A NAS upgraded to h6 under an existing storage keeps working for the
  operations above. Snapshots taken before the upgrade can no longer be rolled
  back from Proxmox VE.
- The package now depends on `libjson-perl`, which every Proxmox VE node already
  has.
- The documents say the plugin has been tested on one QNAP NAS so far.
- 29 unit tests added, 276 in total. The simulated NAS now speaks h6's interface
  and refuses every older-style write on h6, as the real one does.

## [0.6.2] - 2026-10-02

### Fixed

- **A rollback on QTS was cut off after 60 seconds.** A rollback there takes as
  long as the NAS needs to write the disk back. The plugin ran it under the
  cluster storage lock, and Proxmox VE aborts whatever runs under that lock
  after 60 seconds: the task failed, the guest stayed locked, and the NAS
  carried on writing to the disk. The lock is now held only for the moment it
  takes to record that a rollback is running. The rollback itself is waited for
  as long as before, 30 minutes.
- **One rollback or clone at a time, and the refusal says why.** A second one
  started meanwhile on the same NAS, from any node, is refused with a message
  that says what is running, on which node and since when.

### Changed

- **On QTS the plugin no longer makes linked clones or clones from a snapshot.**
  A clone on QTS copies the whole disk on the NAS, and Proxmox VE runs a
  storage-side clone under the same 60 second limit, in a lock of its own that
  a plugin cannot avoid. `qm clone` of a template on QTS is now refused before
  it starts, with "Linked clone feature is not supported". Clone it with
  `--full 1`, which Proxmox VE copies itself. Snapshots and rollback on QTS are
  unchanged, and so is everything on QuTS hero, where a clone is instant.
- A template made on QTS no longer keeps a snapshot of its own, since nothing
  can hang off it there.
- `pvesm add` says so when the NAS runs QTS, and `pve-qnap-api-probe` says the
  same.
- [docs/TESTING.md](docs/TESTING.md) gained an item on how long a rollback
  takes on QTS, seventeen items in all.
- 27 unit tests added, 247 in total. The simulated NAS now aborts whatever runs
  under the storage lock after 60 seconds, as Proxmox VE does, and a rollback
  that takes 65 seconds passes against it.

## [0.6.1] - 2026-10-02

The first report from a real NAS. It ran QuTS hero h6.0.1, and the plugin does
not work there.

### Fixed

- **QuTS hero h6.0 and later are refused when the storage is added.** On
  h6.0.1 the NAS refuses to create a target or a LUN for this plugin, while
  everything the plugin reads still answers. 0.6.0 reported that from
  `pvesm add` as "-1 (the NAS reported an unspecified error)". It is now refused
  before anything is sent that the NAS would refuse, with a message naming the
  firmware. `pve-qnap-api-probe` says the same.
- **A NAS upgraded to h6 under an existing storage says so.** The storage keeps
  reporting its capacity and listing its disks, and creating or deleting a disk
  is refused by the NAS. Those refusals now name the firmware as well as the
  code.

### Changed

- **The documents no longer say "any QuTS hero".** QuTS hero h5.x is what the
  plugin is written for. h6.0 and later are listed as not supported in
  [docs/SUPPORTED-QNAP-OS.md](docs/SUPPORTED-QNAP-OS.md), with a warning against
  upgrading a NAS that is in use. What the run on h6.0.1 answered, and what it
  did not, is in [docs/TESTING.md](docs/TESTING.md).
- A refused call now ends its message with a full stop. Anything that matches on
  message text needs the same change.
- The Chinese documents call a storage pool 儲存集區 throughout.
- 13 unit tests added for the above, 220 in total.

## [0.6.0] - 2026-10-01

### Fixed

- **Adding a storage with CHAP was refused.** `pvesm add` with
  `qnap-chap-username` and `qnap-chap-password` answered "there is no CHAP
  secret". The secret is written to the credential store only after every check
  has passed, and the target was being created from the stored value, which did
  not exist yet. The target is now created from the secret that was just
  supplied. Adding a storage without CHAP was not affected.
- **A GET request was sent to a NAS that reads POST bodies.** The fallback for a
  firmware that ignores a POST body was taken for any answer without a
  `<result>`, and two ordinary answers have none. Each of them was followed by a
  GET carrying the session id in its URL. The fallback is now taken only when a
  session that was issued a moment ago is still not recognised, and never for a
  call that carries a secret.
- **A snapshot that a clone depends on.** On QuTS hero, a snapshot that a disk
  was cloned from cannot be deleted while that disk exists. The refusal now
  quotes what the NAS answered and names the likely cause.

### Added

- **[docs/LIMITS.md](docs/LIMITS.md)**: the LUN, target and snapshot maxima QNAP
  publishes, with the source of each figure, and what they mean for the number
  of virtual disks one NAS can hold.
- **The documentation site follows the browser's language.** A URL with
  `?lang=zh` or `?lang=en` still decides. Without one, a browser set to Chinese
  gets the Chinese page.
- **A simulated NAS.** The plugin was driven through adding a storage,
  allocating, snapshotting, cloning, rolling back, resizing, templates, linked
  clones, renaming, deleting and removing the storage, against a simulated QTS
  and a simulated QuTS hero that refuse what a NAS is expected to refuse. It is
  what found the two defects above. It is not a substitute for hardware.
- 11 unit tests for the fixes above, 207 in all.

### Changed

- **Messages no longer use a dash.** A colon now separates an operation from the
  reason it failed. Anything that matches these messages by their text needs
  the same change.
- The multipath drop-in this plugin writes carries the same change in its own
  comment, so its content differs from 0.1.0. A node with a `qnapsan` storage
  rewrites it on the next activation and reloads multipathd once.

## [0.1.0] - 2026-10-01

First release. Implemented and unit-tested, **not yet driven on hardware**.

### Added

- **The storage type `qnapsan`.** One VM disk is one thin LUN on a QNAP NAS over
  iSCSI, so the NAS's own snapshots, clones and capacity act on the unit an
  operator thinks about. No LVM layer and no shared LUN carved up locally.
- **Every volume operation Proxmox VE asks a storage for**, for virtual machines
  and for containers: allocate, delete, list, grow, snapshot, delete a snapshot,
  roll back, template, linked clone, full clone, export and import, rename, and
  migration between nodes. Shrinking a disk is refused.
- **QTS and QuTS hero.** The plugin detects which it is talking to. On QuTS hero
  a linked clone shares its template's blocks and is immediate. On QTS the same
  operation copies. A firmware with the legacy Storage Manager is refused at
  `pvesm add`, with the version in the message.
- **Sizes are rounded up to a whole GiB**, which is the step the NAS allocates
  in, and `volume_size_info` reports what the NAS has rather than what was asked
  for. A resize that lands on a different figure says so.
- **CHAP and mutual CHAP.** CHAP is the access control this plugin relies on. A
  username with no secret is refused rather than written, and adding a storage
  without CHAP warns.
- **A clone and a rollback are serialised across the cluster** with Proxmox VE's
  own storage lock, because only one of them may be in flight on the NAS at a
  time.
- **The LUN ceiling is read from the NAS.** One VM disk is one LUN, so the
  plugin warns as the maximum approaches and refuses an allocation at the limit
  with a message that says free space will not help.
- **Credentials are kept in `/etc/pve/priv/storage/<id>.qnap`**, never in
  `storage.cfg`, and every call is a POST so no credential travels in a URL. A
  refused login is tried once and then held until the configuration changes, so
  a wrong password cannot get a node blocked by the NAS.
- **Multipath.** A drop-in for QNAP LUNs with a numeric `no_path_retry`, never
  `queue`. Every device is confirmed against the kernel's own WWID before use,
  and only ever one named map is flushed.
- **`pvesm add` warns when the NAS already holds LUNs under this storage's
  prefix.** A second Proxmox VE cluster using the same storage id on the same
  NAS would otherwise share every disk name with this one.
- **`pve-qnap-api-probe`**, a read-only tool that prints the model, the
  firmware, whether it is QTS or QuTS hero, the LUN and target ceilings, the
  storage pools, and what the node has installed.
- **`pve-qnap-reap`**, which reports multipath maps a node keeps for LUNs it no
  longer uses, and clears them with `--remove`. A dry run by default.
- **Documentation in English and Traditional Chinese**:
  [docs/TESTING.md](docs/TESTING.md) with all sixteen open items and the first
  run, [docs/SUPPORTED-QNAP-OS.md](docs/SUPPORTED-QNAP-OS.md), and
  [docs/QNAP-ACCOUNT.md](docs/QNAP-ACCOUNT.md).
- **196 unit tests and the build guards**: no node-wide multipath flush, no
  credential in a URL, no command outside the tool resolver, every call to a
  sub that exists, and `t/07-api-scope.t`, which lists every QNAP API call the
  plugin makes and fails when the source makes one that is not on the list.

### Not verified

- **Everything that talks to the NAS.** Three questions have to be answered on
  real hardware before anything else is worth doing: whether the NAS's `LUNNAA`
  equals the kernel's WWID, what SCSI vendor string a QNAP LUN reports, and
  whether `authLogin.cgi` accepts a POST. A wrong answer to any of them changes
  the design rather than being a bug to fix.
- The node-facing half (multipath handling, iSCSI node management, the bounded
  command runner, WWID tracking) is ported from the related projects, where it
  has been measured on other storage.
