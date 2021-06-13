## (Write) Program hangs and doesn't print `FILE WRITING COMPLETE`

Caused by

- Disk read only

Fix

- Make sure `File>Disk Options>Write Protect 0/1` is UNCHECKED

## (Write) Program writes & prints some data/all data but gets stuck in a loop printing `FILE WRITING COMPLETE, ENDED AT VALUE FILE WRITING...`

Caused by

- D$ value can't be determined so restarts line 130 (https://github.com/d1ddle/BBCMicro-SaveNLoad/blob/72756eeadf7d8b2b5152bdcf1a59c95b5182a020/source.txt#L16)

Fix

- Remove D$ at line 130, or use release 1.1.0+

## (Write) Program hasn't written all DATA to file and/or crashes

Caused by

- 32K Memory Limit

- 2 x 10^38 -> 2x10^-39 integer limit

- 512Mb disk space limit (not tested on emulator or hardware with Turbo MMC)

Fix

- Unknown