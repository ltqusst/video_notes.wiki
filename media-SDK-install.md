The standard MediaSDK 2017R3 community edition that can be freely downloaded requires replace your current ubuntu linux kernel with a patched 4.4.0 version to work.  most of the patches are related to i915 GPU drivers.

A new version of MediaSDK uses a different method to install. from the script we know it first install a deb package called kmd_for_ubuntu.deb, and it contains exactly allready-patched kernel sources relating to i915(kmd for Kernel Mode Driver):

       dpkg -c kmd_for_ubuntu.deb   # use this command to explorer deb without install it

