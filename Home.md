# Elephant Backup Wiki


## Snapshot algorithm

### The Elementary Strategy.

- keep a 1-hour snapshot for 24 hours.
- keep a 1-day snapshot for 30 days.
- keep a 1-week snapshot for 104 weeks.

### The Keeping-Snapshots Algorithm.

Launch a program every 1 hour with a timer.

When launched:
1. Take a snapshot.
1. Separate the previous snapshots between the 3 periods:
   - _Hour-Snapshots_: within the previous 24 hours.
   - _Day-Snapshots_: last 24 hours to 30 days.
   - _Week-Snapshots_: last 30 days to a long long time ago.
1. Destroy snapshots on every period.
   - _Day-Snapshots_ and _Week-Snapshots_:
      1. The current time is a long long time ago.
      1. _Find-Earliest_: Find the earliest snapshot from the current time to the future and **KEEP** the found snapshot.
      1. Move the current time to the time when the found snapshot was created.
      1. Spend the _Keep-Interval_ time. Hint: The current time moves.
      1. Go to _Find-Earliest_ while the current time is in the period.
      1. Destroy no-keep snapshots in the period.
   - Destroy snapshots in the earliest period:
      1. Destroy the snapshots of more than 104.

_Keep-Interval_: _Hour-Snapshots_ is 1 hour, _Day-Snapshots_ is 1 day.

### Snapshot Name

elephant-\<year\>-\<month\>-\<day\>-\<hour munite second\>

The name of snapshot is `elephant-2022-08-30-120031` when you take a snapshot at 12:00:31 on 2022/AUG/30.

## Misc

- NPM prohibits to run NPM scripts on **root** user.
See investigate the NPM's prohibition: <https://tech.yappli.io/entry/npm7_douser>

## Useful command

- Destroy many snapshots:

  e.g. ZFS filesystem: _pool1_, ZFS snapshot: _pool1@elephant_ with followed the time string.

  ```bash
  zfs list -t snapshot pool1 -o name  | grep pool1@elephant | xargs -I {} sudo zfs destroy -r {}
  ```

## TODO

- NAS storage with ZFS RAID5
  1. Attach the Crucial MX500 to the media server.
  1. Update the Crucial MX500 firmware, after building the NAS storage with ZFS RAID5.

