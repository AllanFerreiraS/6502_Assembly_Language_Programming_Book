; +----------------------+
; |   __ _____  ___ ___  |
; |  / /| ____|/ _ \__ \ |
; | / /_| |__ | | | | ) ||
; || '_ \___ \| | | |/ / |
; || (_) |__) | |_| / /_ |
; | \___/____/ \___/____||
; +----------------------+

This repository contains my personal solutions to the problems
presented in the book "6502 Assembly Language Programming"
Second edition by Lance A. Leventhal.

I'm using cc65 assembler to code. Link: https://www.cc65.org/
To run the code, I'm using my 6502 emulator in the repository
"kirarasproject.6502". It is still not finished, but it works
enough to run my solutions and check the result using my simple TUI
frontend that shows the registers, zero-page memory and stack memory.

The goal is simply to document my progress in 6502 assembly language.
If you have good recommendations of books and resources around the
internet about 6502 processor, assembly and others similar contents, do not
hesitate to recommend it. :)

How to build?
	ca65 -l <filename>.lst <filename>.ca65
	ld65 <filename>.o -o <filename>.bin -C file.cfg
