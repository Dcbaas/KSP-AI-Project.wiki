## Why do we need?
We need this in order allows to restart ksp quickly to evolve our network faster

## What sort of conditions constitute failure?


1. Staying in one place for too long. (as in staying on the launch pad)
2. Failing to reach orbit of Kerbin after a given time has elapsed.
3. Failing to reach orbit of the Mun.
4. Any Explosion of the ship itself should be an auto failure. 
5. We run out of fuel at any point.

What we'll need to do is determine what combination of metrics constitutes each failure and then use those as failure conditions for our algorithm to restart KSP. 