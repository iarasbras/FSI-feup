# LOGBOOK 6 - FSI - Grupo 4 - Turno 13
#### Team :

- Guilherme Sá, up202409670  
- Henrique Vilarinho, up202307037    
- Iara Brás, up202208825

## Question 1 (Tasks 1-3 except 3.C)
### Task 1: Crashing the Program

In this task we were asked to send an input to the server such that the `format` program crashes.

Using the `build_string.py` script we were able to generate an input that successfully crashes the `format` program:

```python
#!/usr/bin/python3
import sys

# Initialize the content array
N = 1500
content = bytearray(0x0 for i in range(N))

# This line shows how to store a 4-byte integer at offset 0
number  = 0xbfffeeee
content[0:4]  =  (number).to_bytes(4,byteorder='little')

# This line shows how to store a 4-byte string at offset 4
content[4:8]  =  ("abcd").encode('latin-1')

# This line shows how to construct a string s with
#   12 of "%.8x", concatenated with a "%n"
s = "%.8x"*12 + "%n"

# The line shows how to store the string s at offset 8
fmt  = (s).encode('latin-1')
content[8:8+len(fmt)] = fmt

# Write the content to badfile
with open('badfile', 'wb') as f:
  f.write(content)
```

There are two important concepts of the printf function when understanding this crash:
- The `%.8x` Format specifier: Interprets the next value on the stack as an unsigned int and prints that value in 8‑digit hexadecimal.
- The `%n` Format specifier : This receives a pointer from its arguments and writes the size of the printed string to its address.

The resulting string, separated by each byte, build with the above program is this: `0xee 0xee 0xff 0xbf 'a' 'b' 'c' 'd' %.8x %.8x %.8x %.8x %.8x %.8x %.8x %.8x %.8x %.8x %.8x %.8x %n 0x00 ....`

Considering that the `printf` function inside `myprintf(char *msg)` takes only the input string as its argument, when we use format specifiers in this string it will fetch the values above `printf`'s return address, which is where the arguments are stored in the stack. <br>
Once the string reaches the `%n` specifier, the program will get the value of the current stack slot, which in this case will be outside `printf`'s frame, and interpret it as an address to write to. Since this address is invalid it will lead to a segmentation fault which them leads to the `format` program crashing. 

---

### Task 2
#### Subtask A

In this task we were tasked with printing data from the stack using `%.8x`, more specifically, to print the first 4 bytes of our input.

The input we provided to the program is stored in the `buf` array defined in the `main` function, meaning we will need to reach `main`'s stack frame to access it.

We already proved that by using more `%.8x` than there are arguments for the `printf` function, we can escape it's stack frame and invade the space of other functions. By altering the `build_string.py` script and generating a specific string we were able to reach the first 4 bytes of our input after **64 `%.8x`s**.

---

#### Subtask B

Now we were supposed to access and print a string stored in the heap area by using the address provided to us by the `format.c` program.

This are the addresses that `format.c` provides to us:



By changing the `s = "\n%.8x "*64` (to print the values until the first 4 bytes of our input) to `s = "\n%.8x "*63+ "%s"`, which interprets the first value of our input as an address and prints the string present in that location.




---

### Task 3
#### Subtask A

We were now asked to change the target variable to any other value using the exploit in the program.

This task is very similar to Subtask 2.B in the sense that we will use the same method of using the first value of our input as an address for it to write to.

By changing the `s = "\n%.8x "*64` to `s = "\n%.8x "*63 + "%n"` we were able to write the number of characters written so far into the value in the address provided to us by the program (the address of the target variable).




---

#### Subtask B

Differently from Subtask A, we are now supposed to assign a specific value to the target variable (`0x5000`).

To complete this task, we must take advantage of the core functionality of the %n format specifier:

> `%n` writes the number of characters we printed so far into the address in the next stack argument, **not the length of the input string**

Due to the limit of our input being 1500, we will have to exploit this functionality in order to write a larger number than should be possible.

Considering we need to print `20480` (`0x5000`) characters before reaching `%n` at the end of the string we can do the following calculations:

- `4` (Number of bytes of the address to write to) `+ 62 * 10` (`\n%.8x ` prints 10 characters) `= 624`
- `20480 - 624 = 19856`

Now we can simply add `%.19856x` after `\n%.8x ` and before `%n` and this will write 0x5000 into the target variable.

> When using `%x` in `printf`, adding a precision specifier like `%.Nx` sets a minimum field width. `printf` will pad the output with leading zeros until the total length reaches N characters.
---

## Question 2

### 1. CWE-134 Overview    

CWE-134 (“Use of Externally-Controlled Format String”) describes vulnerabilities that occur when untrusted input is used directly as a format string in functions such as `printf`, `fprintf`, `sprintf`, or `scanf`.   

A program becomes vulnerable when the attacker fully controls the string passed as the format string and the program doesn't sanitise or validate the input before using it in functions that interpret format specifiers (like `%x`, `%s`, `%n`).

In such cases, an attacker may read arbitrary memory, crash the program, write to arbitrary memory or execute injected code.
 
Importantly, this vulnerability does not depend on where in memory the format string is stored. It can reside in the stack, the heap, global variables or other writable memory regions. As long as the attacker controls the content passed as the format string, the vulnerability exists. 

### 2. Does the format string need to be stored on the stack for the vulnerability to exist?

The presence of a format string vulnerability does not require that the format string is stored on the stack.
The only requirement is that the attacker must control the first argument of a format function.

The attacker-controlled string can be a stack buffer (`char buf[256]`), a heap buffer (`malloc(256)`), a global or static variable, a file or network input that is directly passed to `printf()`.

The memory location does not impact the existence of the vulnerability, it only affects how easily certain exploitation techniques can be performed.

### 3. Which attacks would fail if the format string were being allocated on the heap, and why?

Among all the tasks performed in the lab, **only Task 2.A would fail** if the format string were stored on the heap.

This task depends on the attacker’s input buffer (`buf) being located on the stack.

In Task 2.A, the attacker uses several `%x` specifiers to make `printf()` read and print consecutive words from the stack. This works only because the input buffer is allocated on the stack, `printf()` retrieves arguments for `%x` from the stack and after printing several stack values, `printf()` eventually reaches and prints the attacker’s own input, which is also on the stack.


If the format string were moved to the heap `%x` would still walk the stack but the attacker’s input would no longer be present there therefore, `%x` could never reach the attacker’s data.


As a result, the stack‑walking technique used in Task 2.A becomes impossible, and the attack fails.

All other attacks in the lab (Tasks 1, 2.B, 3.A, and 3.B) dont rely on the input being on the stack, they rely on supplying explicit memory addresses using `%s` or `%n`. Since these don't depend on the location of the format string, they continue to work even if the format string is stored on the heap.


