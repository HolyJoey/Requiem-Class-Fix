# Temporary Requiem Class Fix

A small guide page for [T6Requiem](https://github.com/SoldadoGhost/T6Requiem-APK) 2.5 on Android, where custom
classes in Multiplayer go back to the old ones after you restart the game.

**This is a temporary fix** until T6Requiem fixes it. After that update, delete the two folders again.

**Open the guide:** https://holyjoey.github.io/Requiem-Class-Fix/ (English, Português (Brasil), Español)

## The short version

1. Close the game completely.
2. In your game folder, open `players` and delete these if they are there:
   - `t6r_cac_mp.dat`
   - `t6r_cac_mp.dat.bak`
   - `t6r_cac_mp_unlockall.dat`
   - `t6r_cac_mp_unlockall.dat.bak`
3. In the same place, make two empty **folders** with exactly these names:
   - `t6r_cac_mp.dat.tmp`
   - `t6r_cac_mp_unlockall.dat.tmp`
4. Start the game, set up your class, go back to the main menu and close the game.

Do not delete `t6r_stats_mp.dat`: that is your rank, XP and unlocks.

To undo it, delete the two folders. Also do that after a T6Requiem update that fixes the problem.

## Why it happens

T6Requiem 2.5 keeps classes in two places. Changing a class updates `user_mp.cgp`, but not `t6r_cac_mp.dat`, and
the game loads `t6r_cac_mp.dat` over your profile every time it starts. The game writes that file through
`t6r_cac_mp.dat.tmp`. With a folder of that name in the way the write fails, so there is no second copy and the
classes from your profile are kept.

## Good to know

- Locked attachments and scorestreaks are still removed when the game starts.
- Normal and Unlock All share the same classes with this fix.
- Tested on one Samsung phone with T6Requiem 2.5. Other phones have not been tested yet.

Unofficial, not made by the T6Requiem developers. This repository contains no game or T6Requiem files.
