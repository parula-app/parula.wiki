# Calendar

### The duration is shown as "1 day", although it's 2 days?

Compare Event 1

![image](https://github.com/user-attachments/assets/889da964-c677-46aa-a571-2d9396243294)

with Event 2

![image](https://github.com/user-attachments/assets/aac0af62-5169-4c4e-beb5-7b67c744ba47)

This may look like a bug, but it's actually correct.
Event 1 starts on 9:00 and goes until 9:00 the next day.
It touches **parts of** 2 different days, which is why you could think of it as 2 days, but its duration is actually 24 hours, which is exactly 1 day. It's just a different way to look at it.
If you add 1 hour, it will show a duration of "25 hours", which makes sense. The dialog simply shows "24 hours" as "1 day", which makes this special case look wierd.

Event 2 is an all-day event. It starts at 00:00:00 of the first day and ends shortly after 23:59:59 at the **end** of the last day. Therefore, its duration is actually 2 entire days.