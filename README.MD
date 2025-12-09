# lc - L compiler
`lc` is the L compiler written in `c99`. This compiler is for compiling L code.

---
## Requirements
In order to build lc you need... a computer

---
## Installation
Edit config.mk to match your local setup 
> lc is installed intothe /usr/local namespace by default.

Afterwards enter the following command to build and install lc  
(As root if necessary) :
```bash
make clean install
```
---

## Usage
```bash
lc  <filename.l>
```
---
## L code
Example of L code :
```l
import std;

i32 main()
{
	u32 x = 4;
	loop {
		u32 b = 3;
	} 
	x == 3;

	loop (0.., test) |k, i| {

	}
	u32 b = 3;

}
```
