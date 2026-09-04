Note: Work in progress! There are issues with the shroud - see bottom for details.

Here is the stl file for a custom shroud for the *two PSU fan* version of the SC5-Pro.

This is designed to replace *all of the fans on the unit* - not just the hashboard fans. This is because the PSU fans also make a horrible noise.

It uses an 8" AC Infinity Cloudline 8" which is a far quieter and more tolerable sound for those looking to mine in a residential/office context.

Sadly I have not been able to hack this to the level I'd like yet, so fan spoofing is still required for the hashboard fans.

The PSU fans can be removed more trivially - all that's required there is soldering a 220Ω resistor between the two outer pins. The miner will not start otherwise. 

https://github.com/user-attachments/assets/7ef3f895-c506-47e1-9cbf-dfe90b39894c

ISSUES:

- At least three of the screws are not possible to screw in due to the fan itself blocking any way of doing so. The suggested fix for this is to modify the shroud and get new, far shorter screws for those. Though the shroud shape will make even screwing in a short screw quite difficult. Really the screw holes should be on the outside of the shroud, not the inside. Again, improvements are welcome!

- The shroud's circular hole in which the Infinity fan goes could probably be 1mm or so smaller in diameter. Right now it fits well enough but it could get knocked out of place (which would cause certainly cause your miner to overheat - and these are VERY SENSITIVE HASHBOARDS in that regard - so please be careful.)
