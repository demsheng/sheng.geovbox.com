---
title: ZDEM/VBOX stress and strain processing
weight: 1
pre: "<b></b>"
---


## Stress and strain processing

- `vboxdaily -s ./datass` compute stress and strain
- `vboxss --dir ./datass` plot stress and strain


1. `vboxdaily push.py`
    run the vboxdaily simulation; it creates the ./data folder

2. `vbox2jpg --dir=./data`
    generate jpg images of the simulation. Note: only `--dir` is given here, no other options.

3. Create a datass folder, use the jpg images to pick the .dat files for stress/strain computation, and copy them into datass.
    Selection rules:
    - Required: the initial model right after deposition, colored and ready for shortening. all_0000006000_ini.dat
        ![alt all_0000006000_ini.dat](all_0000006000_ini.jpg "all_0000006000_ini.dat")
    - Required: the model right after erosion, ready for shortening. all_0000036000_ini.dat
        ![alt all_0000036000_ini.dat](all_0000036000_ini.jpg "all_0000036000_ini.dat")
    - The model after sedimentation has settled, before shortening resumes. all_0000058000_ini.dat
        ![alt all_0000058000_ini.dat](all_0000058000_ini.jpg "all_0000058000_ini.dat")
    - Skip files from the deposition process; choose others as needed.

4. Compute stress and strain
    - Without deposition or erosion: `vboxdaily -s ./datass`
    - Without deposition or erosion: `vboxdaily --xmove -1000.0 --ymove -1000.0 -g 400 --leftwallid 1 -s ./datass`
    - With deposition and erosion: `vboxdaily --xmove -1000.0 --ymove -1000.0 -g 400 --leftwallid 1 --addball --delball -s ./datass`

    vboxdaily converts the dat files to .out files for plotting with GMT. Note: step 2 tells us what `--xmove --ymove` should be. If there is deposition (`--addball`) or erosion (`--delball`), add the corresponding option. Options:

    ```
    -s, --strain-stress  DataDir
	    compute stress and strain
	    read data from DataDir and write stress/strain to DataDir/ss
    --xmove X
	    with -s, shift the model by X in the x direction, default 0.0.
    --ymove Y
	    with -s, shift the model by Y in the y direction, default 0.0.
    -g, --grid SIZE
	    with -s, grid size SIZE for the stress/strain computation, default 200.0
    --leftwallid ID
	    with -s, ID of the left wall; particles left of it are deleted. Needed if particles are pushed out past the left wall.
    --rightwallid ID
	    with -s, ID of the right wall; particles right of it are deleted. Needed if particles are pushed out past the right wall.
    --addball
		with -s, new particles were added during the run (deposition), off by default.
	--delball
		with -s, particles were deleted during the run (erosion), off by default.
    ```

5. Plot stress and strain with GMT
    - Without deposition or erosion: `vboxss --dir ./datass`
    - With deposition and erosion: `vboxss --dir ./datass  --addball ON --delball ON`

    - Add the `gmt` environment variables
        Append the following to `~/.bashrc`:
     ` vi ~/.bashrc`

        ```
        export GMT5HOME=/share/home/hwyin/lib/gmt/gmt545
        export PATH=${GMT5HOME}/bin:$PATH
        export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${GMT5HOME}/lib64
        ```
    - Usage
        After `vbox` processes the data, the stress/strain data `ss` is created in the `datass` folder.
        In the `ex1` folder run:
        ```
        vboxss --dir ./datass
        ```
        With deposition and erosion:
        ```
        vboxss --dir ./datass --addball ON --delball ON
        ```
        Set the x-axis maximum to 40.0 km, the y-axis maximum to 10.0 km and the color bar's maximum stress to 400 MPa:
        ```
        vboxss --dir ./datass --xmax 40.0 --ymax 10.0 --maxstress 400.0
        ```

        Example directory layout:
        ```
        |-- ex1
            |-- lsf1.sh
            |-- lsf2.sh
            |-- push.py
            |-- data
                |--  all_0000000000_ini.dat
                |--  ...
                |--  all_0000005000.dat
                |--  all_0000058000_ini.dat
                |--  all_0000108000.dat
            |-- datass
                |--ss
                   |-- data
                       |-- *.out
                |-- all_0000006000_ini.dat
                |-- all_0000026000.dat
        ```

        After the run, the `ss` directory looks like

        ```
                |-- ss
                    |-- data
                        |-- *.out
                    |-- ps
                       |-- *.ps
                    |-- Tmp
                        |-- *.grd
                    |-- *.jpg
        ```

        - `data` raw stress/strain data
        - `ps`  stress/strain plots (vector)
        - `tmp` intermediate data of the computation
        - `*.jpg` **stress/strain plots (bitmap)**

    - Options:

        * `--addball ON/OFF`  deposition events, default OFF
        * `--delball ON/OFF`   erosion events, default OFF
        * `-d, --dir`   data directory
        * `-h, --help`  print help
        * `--showcolorbar ON/OFF`   draw the color bar, default ON
        * `--showlable ON/OFF/abc`  draw subplot labels, default OFF; abc labels the subplots a, b, c only
        * `--stressshear ON/OFF`  plot shear stress, default ON
        * `--stressmean ON/OFF ` plot mean stress, default ON
        * `--strainshear ON/OFF`  plot shear strain, default ON
        * `--strainvol ON/OFF ` plot volumetric strain, default ON
        * `--width value`  figure width (cm), default 14
        * `--xmax value ` x-axis maximum (km), automatic by default
        * `--ymax value` y-axis maximum (km), automatic by default
        * `--maxstress value ` maximum stress (MPa), default 300
        * `-v, --version` show version

### Submitting jobs

After picking the dat files, submit with `lsf2.sh` below

### Example

* `bsub < lsf1.sh` runs steps 1 and 2
* Create the datass folder and copy the dat files to process into it (pick them yourself)
* `bsub < lsf2.sh` runs steps 4 and 5
* Send datass and the jpg images to Li Changsheng and wait for the results!

<img src="strainstressShear250.png" width="500" />
<img src="all0000108000.jpg" title=""  width="500" />
<center><h5>Example results</h5></center>

Directory layout:

```
|-- ex1
    |-- lsf1.sh
    |-- lsf2.sh
    |-- push.py
    |-- data
        |--  all_0000000000_ini.dat
        |--  all_0000001000.dat
        |--  ...
        |--  all_0000005000.dat
        |--  all_0000005000_ini.dat
        |--  all_0000006000.dat
        |--  all_0000006000_ini.dat
        |--  all_0000016000.dat
        |--  all_0000026000.dat
        |--  all_0000036000.dat
        |--  all_0000036000_ini.dat
        |--  all_0000046000.dat
        |--  all_0000056000.dat
        |--  all_0000056000_ini.dat
        |--  all_0000056100.dat
        |--  ...
        |--  all_0000057900.dat
        |--  all_0000058000.dat
        |--  all_0000058000_ini.dat
        |--  all_0000068000.dat
        |--  all_0000078000.dat
        |--  all_0000088000.dat
        |--  all_0000098000.dat
        |--  all_0000108000.dat
    |-- datass
        |-- all_0000006000_ini.dat
        |-- all_0000026000.dat
        |-- all_0000036000_ini.dat
        |-- all_0000056000.dat
        |-- all_0000058000_ini.dat
        |-- all_0000078000.dat
        |-- all_0000108000.dat
```

File contents:

`lsf1.sh`

```
#!/bin/bash
#
#BSUB -J sheng
#BSUB -q mpi
#BSUB -n 24
#BSUB -R "span[ptile=24]"
vboxdaily push.py
vbox2jpg -j 24 --dir=./data
convert -delay 100 ./data/*[0-9].jpg -loop 0 ./data/process.gif
```

`lsf2.sh`

```
#!/bin/bash
#
#BSUB -J stress
#BSUB -q mpi
#BSUB -n 24
#BSUB -R "span[ptile=24]"
vboxdaily --xmove -1000.0 --ymove -1000.0 -g 400 -j 24 --leftwallid 1 --addball --delball -s ./datass
```

`push.py`
```
######################################
# title: learn VBOX by example: erosion, deposition and stress/strain processing
# date: 2020-06-28
# authors: Li Changsheng
# E-mail: sheng0619@163.com
# www.geovbox.com
#######################################
# initialize
START
# particles are spheres; volume = 4/3*pi*r^3
set disk off
# model domain
BOX left 0.0 right 42000.0 bottom 0.0 height 12000.0 kn=0e10 ks=0e10 fric 0.00
# walls; with the hertz contact model the walls' kn ks are ignored and the particles' parameters are used
WALL ID 0, NODES (   1000.0 ,   1000.0 ) (  41000.0 ,   1000.0 ), kn=0e10 ks=0e10 fric 0.0 COLOR black
WALL ID 1, NODES (   1000.0 ,  10000.0 ) (   1000.0 ,   1000.0 ), kn=0e10 ks=0e10 fric 0.0 COLOR blue
WALL ID 2, NODES (  41000.0 ,   1000.0 ) (  41000.0 ,  10000.0 ), kn=0e10 ks=0e10 fric 0.0 COLOR red
# generate particles in a rectangle
GEN NUM 100000.0 rad discrete 60.0 80.0,  x ( 1000.0, 41000.0), y ( 1000.0, 10000.0), COLOR black GROUP ball_rand
# particle micro-parameters
PROP DENSITY 2.5e3, fric 0.0, shear 2.9e9, poiss 0.2, damp 0.4, hertz
# time step and gravity
SET  DT 5e-2,  GRAVITY  0.0,  -10.0
# save ps output every 1000 steps
SET  ps 1000
# save dat output every 1000 steps
SET  print 1000
# deposition, 5000 steps
CYC 5000
# delete particles above 4000 m
DEL RANGE y 4000.0 999000.0
# equilibrate, 1000 steps
CYC 1000
# export the initial model with particle [x y r] to init_xyr.dat
#EXP init_xyr.dat

# bonds give the particles cohesion
PROP ebmod 2e8 gbmod 2e8  tstrength 2e7 sstrength 4e7 fric 0.3
# color the layers
PROP COLOR lg          range y 1000.0  1500.0
PROP COLOR green       range y 1500.0  2000.0
PROP COLOR yellow      range y 2000.0  2500.0
PROP COLOR red         range y 2500.0  3000.0
PROP COLOR black       range y 3000.0  3500.0
PROP COLOR mg          range y 3500.0  4000.0
PROP COLOR blue        range y 4000.0  4500.0
PROP COLOR gb          range y 4500.0  5000.0
PROP COLOR violet      range y 5000.0  5500.0

# wall friction
WALL id 0 fric 0.3
WALL id 1 fric 0.3
WALL id 2 fric 0.3
# wall velocity: 2.0 in x
WALL id 1 xv 2.0
# push the wall 3000.0 in x, saving every 2000.0
IMPLE wall id 1 xmove 3000.0 save 2000.0 print 1000.0 ps 1000.0

##################################### erosion #####################################
# delete particles above 4000 m
DEL RANGE y 4000.0 999000.0
################################################################################

# push the wall 3000.0 in x, saving every 2000.0
IMPLE wall id 1 xmove 2000.0 save 2000.0 print 1000.0 ps 1000.0

##################################### deposition #####################################
# stop shortening: wall x velocity 0.0
WALL id 1 xv 0.0
# deposition: about 1 km of particles above the wedge front (12000-40000). y range must be 4000-6000.
# rule of thumb: filling a 2 km range gives about 1 km of strata after settling
GEN NUM 100000.0 rad discrete 60.0 80.0,  x ( 10000.0, 41000.0), y ( 4000.0, 6000.0), COLOR gb GROUP sed
# micro-parameters of the deposited particles (GROUP=sed)
PROP DENSITY 2.5e3, fric 0.3, shear 2.9e9, poiss 0.2, damp 0.4, hertz range GROUP sed
# 2000 steps to let the particles settle
SET print 100 # output every 100 steps
CYC 2000
################################################################################

# wall velocity: 2.0 in x
WALL id 1 xv 2.0
# push the wall 3000.0 in x, saving every 2000.0
IMPLE wall id 1 xmove 5000.0 save 5000.0 print 1000.0 ps 1000.0

# stop
STOP
```
