# Road map
1. make edison-image based on http://git.yoctoproject.org/cgit/cgit.cgi/meta-intel-edison/ that actually builds (done)

2. update http://git.yoctoproject.org/cgit/cgit.cgi/meta-intel-iot-middleware/ to the latest version that will build (done)

3. provide a version with PREEMPT_RT kernel (done)

4. fix up QA warnings (done)

5. update poky to morty (done)
    
6. switch to Andy Shevshenko's kernel https://github.com/andy-shev/linux/tree/eds (done)

    This work is in the morty branch and is highly experimental. Read on about what works, what not and how to get this working in [Current state of Edison Morty](https://github.com/htot/meta-intel-edison/wiki/Current-state-or-Edison-Morty "Current state of Edison Morty").


7. switch to 64-bit kernel