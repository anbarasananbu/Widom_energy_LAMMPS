# Widom_energy_LAMMPS
Export the widom test particle position and corresponding insertion energy 

To use this feature replace the fix_widom.h and fix_widom.cpp files in the src/MC folder in the LAMMPS directory and compile it.
To enable the output add the option tags:
dump_widom - To enable the output option

Example:
fix mywidom adsorbate widom 1 1 0 12345 300 mol h2o dump_widom
