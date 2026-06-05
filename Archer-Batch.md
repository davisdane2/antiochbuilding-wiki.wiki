# Archer

## Historical Fixes

Just got off the phone with Jonel and did the under tolerance fix for dirk. Here's the correct settings for archer

- It is a new setting under configuration 
    - Configuration -> system -> load edit -> Disable 2-Step Cement Under Tolerance Confirmation -> Yes

- The Use reclaim water setting was not enabled and is now enabled
  - Configuration -> User Roles -> Batchman  -> Split Definition -> Checked

- Freddy told me that he got a "Backup Failed" error. I checked the log for Archer and it had trouble backing up because abetray.exe does not start as administrator so it cannot copy files. When we restarted the computer yesterday it auto-started the program but just as a regular user. I am going to get Archer configuration changed (by Jonel) to always start abetray.exe as administrator when the computer boots up.


## See Also

- [Home](Home) — back to wiki home
- [Concrete Mixes — Pittsburg](Concrete-Mixes-Pittsburg)
- [Additives](Concrete-Additives-Home)
- [Slump](Concrete-Slump)
