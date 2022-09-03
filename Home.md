# Elephant Backup Wiki


## Snapshot algorithm

### The Take and Destroy Snapshot Strategy.

Take a snapshot every 1 hour.
Keep the previous snapshots:
- A 1-hour snapshot for 24 hours.
- A 1-day snapshot for 30 days.
- A 1-week snapshot for 104 weeks.

### The Keeping-Snapshots Algorithm.

Launch a program every 1 hour with a timer.

When launched:
1. Take a snapshot.
1. Separate the previous snapshots with young, middle, and old generations:
   - _Young_: within the previous 24 hours.
   - _Middle_: last 24 hours to last 30 days.
   - _Old_: last 30 days to the infinity past.
1. Destroy snapshots of the _Middle_ generation:
   1. The current time is the infinity past.
   1. _Find-Earliest_: Find the earliest snapshot from the current time to the future and **KEEP** the found snapshot.
   1. Move the current time to the time when the found snapshot was created.
   1. Spend the _Keep-Interval_ time. Hint: The current time moves.
   1. Go to _Find-Earliest_ if the current time is in the generation.
   1. Destroy no-keep snapshots in the generation.
1. Destroy snapshots of the _Old_ generation:
   1. The same process as the _Middle_ generation.
   1. Destroy the snapshots of more than 104 from the near time.

_Keep-Interval_: _Middle is 1 day, _Old_ is 1 week.

### Snapshot Name

elephant-\<year\>-\<month\>-\<day\>-\<hour munite second\>

The name of snapshot is `elephant-2022-08-30-120031` when you take a snapshot at 12:00:31 on 2022/AUG/30.

## Log 

Discussion:

Put out log messages to
- the current directory.
   a normal user launch  
   the super user launch  

- /var/log/elephant-backup.log
   the super user launch  
   the systemd launch on the super user  
   systemd specifies the current directory is somewhere, can specify the current directory.

Result:

Change the systemd unit to assign the current directory to root's Home directory.

Put out log messages to 

- the super user:  
   Both of  
   - /var/log/elephant-backup.log and  
   - the current directory.  

- a normal user:  
   - the current directory.  
     warning delete the log file to a normal user and if not permit to write an existing log file.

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

