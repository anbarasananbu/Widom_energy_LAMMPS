# Widom_energy_LAMMPS
Export the widom test particle position and corresponding insertion energy 

To use this feature replace the fix_widom.h and fix_widom.cpp files in the src/MC folder in the LAMMPS directory and compile it.
To enable the output add the option tags:
dump_widom - To enable the output option
output_file file_name - Add the user output file name (default; widom_xyz_e.dat)

Example:
fix mywidom adsorbate widom 100 100 0 12345 300 mol h2o dump_widom output_file widom_position_energy.dat
