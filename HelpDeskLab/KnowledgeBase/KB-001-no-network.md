# My computer says it has no network connection

**Applies to:** Office computers (wired)
**Time needed:** About 5 minutes

## When to use this
Use this guide if your computer says "No network," "No internet," 
or you can't open the intranet or any shared items.

## Steps

1. **Check the cable.** Look at the cable plugged into the back of 
   your computer. Make sure it's pushed in firmly at both ends. 
   You should see a small light near the plug.

2. **Restart your computer.** Click Start > Power > Restart. 
   Wait for it to start up fully. This fixes many problems.

3. **Check whether others are affected.** Ask a coworker nearby 
   whether their network is working.
   - If **only you** are affected, go to step 4.
   - If **everyone** is affected, skip to "Still not working?" 
     and call us right away.

4. **Look for an address problem.** Click Start, type "cmd," and 
   press Enter. In the black window, type `ipconfig` and press Enter. 
   Look for a line called "IPv4 Address."
   - If it starts with **192.168.10**, your address is normal.
   - If it starts with **169.254**, your computer isn't getting 
     an address from the network. Type `ipconfig /renew`, 
     press Enter, and wait 30 seconds.

5. **Try again.** Open the intranet page. If it loads, you're done.

## Still not working?
Open a ticket with IT Support, or call us at [ext. 100]. 
Please tell us:
- Your name and department
- What you see on screen (a photo is helpful)
- Whether coworkers have the same problem