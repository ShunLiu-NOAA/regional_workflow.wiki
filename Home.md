Welcome to the regional_workflow wiki!

Instruction for regional_workflow with spinup cycle
1. mkdir /scratch2/NCEPDEV/fv3-cam/save/Shun.Liu/rrfs
2. cd /scratch2/NCEPDEV/fv3-cam/save/Shun.Liu/rrfs
3. git clone https://github.com/NOAA-GSL/ufs-srweather-app
4. cd ufs-srweather-app
5. git checkout origin/feature/RRFS_dev1
6. ./manage_externals/checkout_externals
7. ./devbuild.sh hera intel
8. executables in /scratch2/NCEPDEV/fv3-cam/save/Shun.Liu/rrfs/ufs-srweather-app/bin
9. cd /scratch2/NCEPDEV/fv3-cam/save/Shun.Liu/rrfs/ufs-srweather-app/regional_workflow/ush
10. edit config.sh.RRFS_dev1
* MACHINE="hera"
* ACCOUNT="fv3-cam"
* EXPT_BASEDIR="/scratch2/NCEPDEV/fv3-cam/save/Shun.Liu/rrfs"
* STMP="/scratch2/NCEPDEV/stmp3/Shun.Liu/stmp"  # Path to directory STMP that mostly contains input files.
* PTMP="/scratch2/NCEPDEV/stmp3/Shun.Liu/ptmp"  # Path to directory STMP that mostly contains input files.
**need to edit this further**
11. source ../../env/wflow_hera.env
12. 