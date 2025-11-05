creates a scheduled task on the target windows machine that will change the mouse scroll wheel direction at random intervals. this will create a new scheduled task which will capture all mice at home on the machine and set their scroll wheel direction at random. since mouse scroll wheel direction is set by a value 0 or 1, it is set using a generated random number between 0 and 1 lol. this is a weekly scheduled task but executes at a random day at a random hour, and the scroll wheel direction is also random so it could be as litle as a few days the scroll direction changes, or a very very long time depending on the odds :p

you will already need to have powershell access onto the target machine of course. you can run it as you choose.

unfortunately, this will only take into affect when the machine is restarted.
