## Snapshot algorithm

### The Elementary Strategy.

- keep 1 hour snapshot for 24 hours.
- keep 1 day snapshot for 30 days.
- keep 1 week snapshot for 104 weeks.

### The Keeping-Snapshots Algorithm.

Launch a program every 1 hour with a timer.

When launched:
1. Take a snapshot.
1. Separate snapshot with the 3 periods:
   - _Hour-Snapshots_: within previous 24 hours
   - _Day-Snapshots_: previous 24 hours to 30 days
   - _Week-Snapshots_: previous 30 days to a long long time ago
1. Destroy snapshots on every period.
   - day-snapshots and week-snapshots
      1. The current time is a long long ago.
      1. Find-EARLIEST: Find the earliest snapshot from the current time and **keep** the found snapshot.
      1. Stay the _Keep-Interval_ time from the time of the found snapshot created. hint: The current time moves.
      1. Go to Find-EARLIEST until the the last snapshot in the period.
      1. Destroy not found snapshots in the period.
   - Destroy snapshots in the earliest period.
      1. Destroy the number of over 104 of snapshots from now.

Keep-Interval: hour-snapshots is 1 hour, day-snapshots is 1 day.

- 1 day snapshot
  


keep 1 week for 104 weeks
30日以後に、1週間おきに、104個のスナップショットを保持する。
OK

keep 1 day for 30 days
1日以後に、1日おきに、30個のスナップショットを保持する。
OK

keep 1 hour for 24 hours
1時間ごとに、スナップショットを取得する。
OK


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

