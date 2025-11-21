# Logbook 5 – FSI – Grupo 4 – Turno 13    
#### Team    :

- Guilherme Sá, up202409670  
- Henrique Vilarinho, up202307037    
- Iara Brás, up202208825

## Question 1   
>### Task 1: Getting Familiar with Shellcode  
First, we started by using the command `sudo sysctl -w kernel.randomize_va_space=0`. This disables address space layout randomization (ASLR), making memory addresses predictable and thus making buffer-overflow attacks easier.   
Then we configured `/bin/sh` with `sudo ln -sf /bin/zsh /bin/sh`. This replaces the system default shell with `zsh`, which can allow a full interactive shell to be invoked in Set-UID contexts and increase the risk of privilege-escalation attacks.    
To start the task, we went to the directory containing call_shellcode.c and used make to compile the binaries. The provided Makefile builds two executables with these options:      
 
    
- `a32.out`: compiled for 32-bit with `gcc -m32 -z execstack -o a32.out call_shellcode.c`   
- `a64.out `: compiled for 64-bit with `gcc -z execstack -o a64.out call_shellcode.c`    

The `-z execstack` option marks the stack as executable, so the shellcode copied to the stack can be executed. After running `./a32.out` or `./a64.out`, we observe a shell prompt. This happens because the shellcode invokes the `execve()` system call to launch `/bin/sh` (shown as `/bin//sh` in the 32-bit shellcode for byte alignment reasons). A successful `execve()` replaces the current process image with the new program (the shell), so the original program’s remaining instructions are not executed.     
At the shell prompt, we can run commands such as `whoami`, `ls`, etc., because we are interacting with the new shell process, which inherits the effective permissions of the original process. This is why these experiments are sensitive: if the original program runs with elevated privileges (for example, Set-UID), the spawned shell can carry those privileges.    

![alt image](./Pictures/5_1.png) 

---
>### Task 2: Understanding the Vulnerable Program  
>**Note:** <br> For this and the following tasks, we changed the Makefile and edited the value of L1 from 100 to 132 (100 + 8*4).

### The Vulnerable Program (`stack.c`)

The `stack.c` program has a buffer overflow vulnerability. In this program, it reads the contents of a file called `badfile` and places them in the `str` array.

In the `bof()` function, the contents of the `str` array are copied to the `buffer` array, but there is a catch: the maximum length of the input is 517 bytes, while the `buffer` array is `BUFFER_SIZE` bytes long, which is less than 517.

This vulnerability allows us to invade other parts of the process's stack and overwrite them with our own malicious code

### The Method

When we call a function, the runtime creates a **stack frame** for that function. This frame contains information about its local variables, the saved frame pointer `EBP` and, most important for our attack, the return address of the function. The return address is stored directly on top of the `EBP`'s address (`EBP + 4` at 32 bits).

By identifying where the `buffer` array starts, we can overwrite the return address of the `bof()` function and other parts of the stack. By placing attacker-controlled bytes inside the buffer and overwriting the return address to point there, we can make the CPU jump to that region and begin executing the injected code.

The code in the `buffer`'s contents should include a NOP-sled, a sequence of no-operation instructions that simply advance the instruction pointer, followed by the actual malicious code, this way we can a have a bigger margin when choosing the return addresses.

---

![alt image](./Pictures/5_5.png)

- `-D BUFFER_SIZE=100` Defines the buffer size (used to compile the binaries with different buffer sizes).
- `-fno-stack-protector` Disables GCC’s stack-protector so an overflow can reach the saved EBP and the saved return address without being detected.

---

Compiled the program using make, which produced the executables (stack-L1, stack-L2, ...). 

![alt image](./Pictures/5_6.png)      

---

![alt image](./Pictures/5_7.png) 

---
>### Task 3: Launching Attack on 32-bit Program (Level 1)

### Objective
We wanted to find the exact number of bytes between the start of the vulnerable buffer and the saved return address on the stack, then craft a payload that overwrites that return address so execution jumps into our shellcode placed inside the buffer. If done correctly, the shellcode runs and spawns a shell.

---

### Investigation — how we measured the offset
We ran the program in the debugger and set a breakpoint at the start of the vulnerable function. After stepping a few instructions so the function’s frame pointer (EBP) was set for the current frame, we recorded the values reported by the debugger:

- **EBP** = `0xffffcb68`  
- **Buffer start** = `0xffffcadc`  
- **Buffer size** = 132 bytes

On a 32‑bit stack, the saved return address sits 4 bytes above EBP (`EBP + 4`).  

Subtracting the buffer address from the saved return address gives the distance we need:

- **Distance from buffer start to saved return address** = `140 bytes`

This **140-byte offset** is the critical value we use when building the exploit.

![gdb run](./Pictures/log5_task3-1.png)~

![gdb adress search](./Pictures/log5_task3-2.png)

---

### Payload structure and the values we used
We built the payload as a single byte array containing a NOP sled, the shellcode, and the overwritten return address.

- **Total payload length:** `517` bytes — enough room for buffer, NOP sled, shellcode, and the overwrite.  
- **NOP sled:** the payload was mostly filled with `0x90` bytes to allow execution to slide into the shellcode even if the return address is slightly off.  
- **Shellcode:** standard 32‑bit `execve("/bin/sh", …)` shellcode (no null bytes).  
- **Shellcode start:** **index `400`** — placed toward the end of the buffer so it is preceded by a long NOP sled.  
- **Offset to saved return address:** **`144`** — this is where in the payload we overwrite the saved return address (`payload[144:148]`).  
- **Return address (`ret`):** chosen to point into the NOP sled before the shellcode.  
- **Address width (`L`)** = 4 bytes (little‑endian), because this is a 32‑bit target.


![payload script with adjusted values](./Pictures/log5_task3-5.png)

---

### How the exploit works (briefly)
When the vulnerable function copies our payload into the buffer, the first 140 bytes fill the buffer, and the four bytes starting at index 144 overwrite the saved return address. When the function returns, the CPU pops the overwritten value as the next instruction pointer. Because the return address points into our NOP sled, execution slides through the NOPs into our shellcode, which executes and spawns a shell.

![root shell obtained](./Pictures/log5_task3-3.png)

---

### Conclusion and key numbers
- **EBP observed:** `0xffffcb68`  
- **Buffer start:** `0xffffcadc`  
- **Buffer size:** 132 bytes  
- **Distance (buffer → saved return):** **140 bytes**  
- **Shellcode start in payload:** index **400**  
- **Return address written at payload offset:** **144**  
- **Address width:** 4 bytes (32‑bit)

By overwriting the saved return address with a pointer into our controlled buffer, we redirected execution into the NOP sled and then into the shellcode, successfully spawning a root shell.

---

## Question 2 

Using gdb to view the contents of the 517 bytes in the `buffer` array of the program, we can see all the values we inserted into the `badfile` using the `exploit.py` script.

![memory dump](./Pictures/log5_Q2-1.png)

The memory dump shows the NOP sled followed by the actual shellcode we used to execute the shell as root. The saved return address on the stack was overwritten with the value `0xffffcb68` (stored in little‑endian form). When the function returns the CPU begins decoding instructions at 0xffffcb68.

![shellcode](./Pictures/log5_Q2-2.png)

### Observation

As you can see from the image bellow, the return address was overwrtitten to `0xffffcb68` (in little-endian form). However, the return address we chose comes before the return address's position, so, when execution jumps to `0xffffcb68`, the CPU decodes the bytes there as instructions. <br>

![return address modified](./Pictures/log5_Q2-3.png)

Luckily, the byte `0x68` is the opcode in x86 to `push imm32`, which consumes the next four bytes as a little‑endian immediate and writes that value onto the stack, and is a command that doesn't alter the functionality of our NOP sled or our shellcode