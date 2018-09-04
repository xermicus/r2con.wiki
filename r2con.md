Welcome to the r2wiki!

# General information
Please refer to the conf website [https://www.radare.org/con/2018/] for the following informations:
* Where
* When
* Schedule

# Competitions
## General information
Please refer to the conf website [https://www.radare.org/con/2018/competitions.html] for an overview.

## r2wars bots using r2 only (2con 2017 mode):
For developing and debugging purpose I use the following script:
```#!/bin/bash
echo "aei;aeim;waf  @ 100; aer PC=100; aer SP=SP+100qq;Vpp"
radare2 -a x86 -b32 malloc://1024```
