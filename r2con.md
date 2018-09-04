Welcome to the r2wiki!

# General information
Please refer to the [official conf website](https://www.radare.org/con/2018/) for the following informations:
* Where
* When
* Schedule

# Traveling
## From/To Airport
* Using various taxi options (including uber and mytaxi) seems to cost around 30€ ~ 50€
* Using 

# Competitions
## General information
Please refer to the [official conf website](https://www.radare.org/con/2018/competitions.html) for an overview.

## r2wars bots using r2 only (2con 2017 mode):
For developing and debugging purpose I use the following script (linux/bash, assuming 32bit x86):
```
#!/bin/bash
# usage: ./this.sh <warriorcode.asm>
echo "aei;aeim;waf  @ 100; aer PC=100; aer SP=SP+100qq;Vpp"
radare2 -a x86 -b 32 malloc://1024
```
With this you don't even need to understand anything about radare2 at all: Just copy-paste the output from the echo line into the freshly started radare2 prompt and you can step/debug it by pressing "s". Usage: Set the Filename of your warrior source code as parameter $1.