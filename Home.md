# Current Progress

Some free Amazon Servers have been set up (t2.micro) and are running through various set of the numbers. Assuming that the code is correct, the current progress is in the table below. (a range of 800 to 899 means every number a + bi has been tested where a is in the range {800 ... 899} and b is in the range {0 ... 899}; and every number a + bi has been tested where a is in the range {0 ... 899} and b is in the range {800 ... 899}). 

### Using Square Root Algorithm
Low Range | High Range | Completed | Time | Instance
----------|------------|-----------|------|---------
2 | 10000 | Yes | 15h 30m 57s | Windows 0eeba2b (Jan 12)
10001 | 20000 | In Progress(13811) | 24h 13m 25s | Windows 0eeba2b (Jan 12)
20001 | 25000 | In Progress|  | Linux 0eeba2b (Jan 12)
25001 | 30000 | In Progress|  | Linux 0eeba2b (Jan 12)
30001 | 32500 | In Progress|  | Linux 0eeba2b (Jan 12)
32501 | 35000 | In Progress|  | Linux 0eeba2b (Jan 12)
35001 | 37500 | In Progress|  | Linux 0eeba2b (Jan 12)
37501 | 40000 | In Progress|  | Linux 0eeba2b (Jan 12)

### Using Brute Force Algorithm
The versions tested below have a know bug that would incorrectly factor a + 0i
Low Range | High Range | Completed | Time | Instance
----------|------------|-----------|------|---------
2 | 699 | Yes | 14h 14m 38s | Windows 1043ac3 (Dec 21)
700 | 799 | Yes | 9h 57m 53s | Windows 1043ac3 (Dec 21)
800 | 899 | Yes | 20h 23m 44s | Windows 1043ac3 (Dec 21)
800 | 899 | Yes  | 9h 10m 12s | Linux 1043ac3 (Dec 21)
900 | 999 | Yes | 21h 49m 35s | Windows 1043ac3 (Dec 21)
1000 | 1099 | Yes | 28h 54m 40s | Windows 1043ac3 (Dec 21)
1100 | 1199 | Yes | 32h 49m 39s | Windows 1043ac3 (Dec 21)
1200 | 1299 | Yes  |  55h 11m 2s | Windows 1043ac3 (Dec 21)
1300 | 1399 | Yes  | 58h 2m 59s* | Windows 1043ac3 (Dec 21)
1400 | 1499 | Yes | 94h 11m 53s  | Windows 1043ac3 (Dec 21)
1500 | 1599 | Yes | 110h 26m 54s  | Windows 1043ac3 (Dec 21)
1600 | 1699 | Yes | 99h 36m 37s*  | Windows 1043ac3 (Dec 21)
1700 | 1749 | Yes | 71h 1m 13s  | Windows 1043ac3 (Dec 21)
1750 | 1799| Yes | 71h 42m 43s | Linux 1043ac3 (Dec 21)
1800 | 1899 | Yes  | 136h 43m 34s* | Linux 1043ac3 (Dec 21)
1900 | 1999 | Yes  | 175h 27m 39s* | Linux 1043ac3 (Dec 21)
2000 | 2007| Yes  | 10h 44m 55s | Linux 1043ac3 (Dec 21)
2100 | 2106| Yes | 11h 14m 17s | Linux 1043ac3 (Dec 21)

(*) Distributed over multiple servers