# Logbook 4 – FSI – Grupo 4 – Turno 13

**Iara Brás** <br>
**Guilherme Sá** <br>
**Henrique Vilarinho** <br>

### Task 1: Manipulating Environment Variables

In this first task, we use the command `printenv` or `env` to list all environment variables currently active in our shell.    

![alt image](./Pictures/2025-10-07-122125_hyprshot.png)   

To find a specific variable we can use `printenv PWD`  or `env | grep PWD`;    

We can also set a new enviroment variable with `export`, and again use `printenv` to check if it's set, the export command allows the varible to be passed to child processes (processes started from the current shell).

Then we can use `unset` to delete the variable, and again use `printenv` to check that it isn't set (now the it dosen't appear nothing).

![alt image](./Pictures/2025-10-13-110522_hyprshot.png)

It is important to note that, under normal circumstances, the variables set with the `export` command only last for the current shell session.

### Task 2: Passing Environment Variables from Parent Process to Child Process

In the second task, we wrote our own `printenv` command using the `environ` variable provided by the C runtime environment in order to verify the inheritance of environment variables from parent to child processes.

![alt image](./Pictures/task2_1.png)

By printing the environment variables of the parent and the child and storing them on separate files, we were able to use the `diff` command to verify the differences between the two sets of variables.

![alt image](./Pictures/task2_3.png)

![alt image](./Pictures/task2_2.png)

Judging by the fact that the `diff` command printed nothing at all (which indicates there was no difference between the two files), we were able to conclude that the child process inherits all of the parent's process environment variables.

As a side note, we also noticed that the variables are **copied** and not passed as **reference**, meaning that the parent or child cannot alter each other's variables after the fork operation. 

### Task 3: Environment Variables and `execve()`

In this next task, we were prompted to run a program with the `execve()` system call and analyse what its arguments influenced on the output of the program.



The `execve()` system call replaces the current process’s memory image (code, data, stack, and heap) with a new program. The process continues to exist, but all previous code and data are overwritten by those of the new program.

`execve()` needs three arguments in order to overwrite the current program: the path for the new program, the arguments for the program and the **environment variables** the program will inherit.


After running the program for the first time (with the environment argument set to `NULL`), we noticed that the `/usr/bin/env` program would not print anything, but after using the `environ` variable as the environment argument we verified that the `/usr/bin/env` program was able to print the environment variables of its running process.

![image](./Pictures/task3_1.png)

![image](./Pictures/task3_2.png)

With this, we are able to conclude that the programs created using the `execve()` system call only inherits the environment variables of its running process if explicitly told to do so.<br> 
This contrasts directly with the results from the previous task, where the environment variables from processes created using the `fork()` system call are directly inherited from their parent process. This happens because the `fork()` system call duplicates the entire process in memory, which includes its environment variables, while the `execve()` system call overwrites the current process's memory with a new program, but can still receive an environment if explicitly provided.

### Task 4: Environment Variables and `system()`

Now we were tasked with running the `system` function and verifying its properties and differences when compared with similar functions.

`system` is a function that runs a shell command and receives the command you want to execute as the argument. The unique thing about the `system` function is that, under the hood, it calls other lower level functions to handle execution.<br>
When we call the `system` function in a program, it first uses the `fork` system call to create a child process. The child process then calls the `execl` function to run the actual command via `/bin/sh` (`/bin/sh -c command`) while the parent process waits for the execution of the command. In return, this allows the parent process to continue execution after the use of the `system` function, unlike the `execl` or `execve` functions, which would replace the running process entirely.

![image](./Pictures/task4_1.png)

After running the program, we can verify that the `/usr/bin/env` command could output the list of all the environment variables of the running process of the program without them being explicitly specified.

![image](./Pictures/task4_2.png)

Upon further analysis we can conclude that this behavior is due to the underlying function calls that the `system` function makes in order to complete its objective. As we verified before, the environment variables are maintained after a fork operation, but what we had not verified was the behavior of the `execl` function.<br>
The `execl` function behaves very much like the `execve` system call, but with the main difference being that, when `execl` calls `execve` it passes the environment variables **automatically**, that is, with no need for explicit specification. Due to that behavior we can explain why the `system` function behaves the way it does.

### Task 5: Environment Variable and `Set-UID` Programs

In the fifth task, we were asked to run a program that lists their environment variables, but this time as a Set-UID program owned by root.

A `Set-UID` program is a program which inherits the permissions of its owner (its process’s effective UID is set to the file owner) and not the one who executed it, which can allow privilege escalation if the program is flawed.

First we started by changing the `PATH`,`LD_LIBRARY_PATH` and `TEST` variables (the `TEST` variable was created by us) and setting them to `test`, `/usr/local/lib` and `test2` respectively.<br>
By running the `printenv` command we were able to verify that they had, indeed, been changed to their altered values.

After changing the ownership of the program to `root`, making it a `Set-UID` program and running it, we were able to verify that the `LD_LIBRARY_PATH` had disappeared, but the other altered variables still remained with their altered values. <br>
Not all variables are treated equally and, as such, Unix systems classify them into safe and unsafe variables. As we could verify with this experiment the `LD_LIBRARY_PATH` is considered unsafe while some others such as `PATH` and user-made variables are considered safe.

In conclusion, the fact that the `PATH` variable was considered safe caught us of guard. This was due to the idea that anyone could alter the `PATH` variable and make a program execute malicious code while appearing to run a completely normal command.

### Task 6: The PATH Environment Variable and `Set-UID` Programs

In this sixth task, we started by creating a program in C, that runs the shell command `ls`. When executed, calls `system("ls")`, which runs `/bin/sh -c` "ls", so the current directory’s contents are printed. We then compiled and ran the program to verify that it was working as expected.    

![alt text](./Pictures/task6_1.png)     

Next, we changed the program’s owner to root and turned it into a Set-UID executable. In ls -l output this appears as -rwsr-xr-x, where the s in the owner’s execute field signals that the Set-UID bit is active. As a result, when any user runs `./task6`, the process’s effective UID becomes root while the real UID remains that of the invoking user. Consequently, any code the program runs may execute with elevated privileges.   

![alt text](./Pictures/task6_2.png)   

Because Set-UID programs run with the owner’s privileges, an attacker can try to manipulate the program’s environment variables to influence its behavior. In our case, `system("ls")` is vulnerable because the shell resolves `ls` via `PATH` by controlling PATH an attacker can cause a different ls to be executed. But If we try executing `ls` in `/bin/sh` program, it won´t work as /bin/dash will deactivate the root privileges as a security measure, and thus, stop the execution of our code. So, it is necessary to link /bin/sh to /bin/zsh: `sudo ln -sf /bin/zsh /bin/sh` and then `zsh`.    
We then added `/home/seed/Desktop/fake` to the front of `PATH` and created an attacker-controlled `ls` in that directory. Instead of listing files, this fake ls performs a proof action that would only succeed if run with root privileges. After compiling the vulnerable program and setting it Set-UID, we executed it. When executing the Set-UID program or the `ls` command, the shell invoked by the `system()` call executed the attack script instead of the legitimate `/bin/ls`. The output confirmed that the malicious code was executed, displaying the message "Hello world" followed by running `ls`. Since the Set-UID program runs with root privileges, the malicious code executed with elevated privileges, demonstrating the risk of privilege escalation via environment variable manipulation.    

![alt text](./Pictures/task6_3.png)   

---

### Task 8: Invoking External Programs Using `system()` versus `execve()`

THe privileged Set-UID program called catall is designed to let an auditor read any file by running /bin/cat as root, it builds a command string by concatenating from a user inputted string in the argument of the program appends it to "/bin/cat/" and calls system() with the concatenated string, which invokes a shell that runs this command. 
Because the user-controlled filename is embedded in that command string and the shell can run various commands in a single line/string if they are separated by ";", a malicious user can inject shell-interpretable content that causes the shell to run additional actions with root privileges by using an argument like "<random filename for cat command>; <unintended bash command>".
In the example below, to demonstrate this,  we created a file ("protected.txt") that the unprivileged account seed could not read or remove, then invoked the catall program with a random filename followed by a command to remove the file we created ("allcat.c ; rm -f protected.txt") so that the shell—run by system() inside the Set-UID program—executed extra operations and caused the protected file to be deleted. 
The key point is that the vulnerability arises from passing untrusted input through a shell rather than from any write operation in the catall source code itself.

![alt text](./Pictures/Log4_-_Task_8_-_catall_command.png)

Replacing system() with execve() prevents this class of attack because execve() executes a program directly and does not interpret the argument string through a shell, so metacharacters are not processed, as we confirmed. 

![alt text](./Pictures/Log4_-_Task_8_-_catall_execve.png)

To mitigate such risks in privileged programs you should avoid system(), validate or sanitize user inputs strictly, and drop privileges whenever possible before performing actions that do not require elevated rights. 

---

### Task 9: Capability Leaking

1. Setup
- We compiled the provided cap_leak.c, created the file /etc/zzz (owned by root with mode 0644) and made the binary owned by root with the set-UID bit so that when a normal user runs it the process starts with effective UID 0. 
This prepares the conditions to observe whether privileged resources opened while the process is root remain usable after a privilege drop.

2. Execution
- We executed the set-UID binary as an unprivileged user; the program opens /etc/zzz while still running as root, prints the returned file descriptor number, calls setuid(getuid()) to drop to the unprivileged UID, and then runs a shell with execve() so we can observe whether the shell inherited any privileged resource (the printed FD) that allows writing to /etc/zzz.

3. Technical explanation
- In this task, we studied a Set-UID program that starts with root privileges and then tries to drop them using setuid(getuid()). 
The program first opens /etc/zzz with open("/etc/zzz", O_RDWR | O_APPEND) while it is still running as root. This gives it a file descriptor (FD) that allows writing to the file. 
After that, the program calls setuid(getuid()), which changes all its user IDs to the real user’s ID, removing root privileges. However, setuid() does not automatically close open file descriptors or remove kernel capabilities. This means the FD for /etc/zzz remains open and valid. 
The program then executes /bin/sh using execve(). Since execve() inherits open file descriptors by default (unless they are marked with the close-on-exec flag), the new shell still has that FD. 
Even though the shell is now a normal user process, it can still write to /etc/zzz using the inherited FD because permission checks happen only when the file is opened, not when it is later written to.
This behavior demonstrates a form of capability leaking. In this context, capability leaking means that resources or privileges obtained while the process was privileged remain active after the privilege is dropped. 
Here, the leaked capability is the open file descriptor to /etc/zzz. In other situations, this could also mean kernel capabilities like CAP_DAC_OVERRIDE that were not cleared. 
In this specific exploit, the privileged resource being misused is the FD opened while the process was root. 
The exploit works simply because the file is opened with root privileges, the FD stays open after the privilege drop, and execve() passes that FD to the new shell, allowing it to write to a file it should not normally access.

4. Mitigation measures

- To fix this vulnerability, we must carefully manage when and how privileges are dropped. First, we should not open privileged files before dropping privileges; instead, call setuid() (or better, setresuid()) before performing unprivileged operations.
If a privileged file must be opened earlier, it should be closed with close(fd) before executing another program. Another good practice is to use the close-on-exec flag (O_CLOEXEC) when opening files, or to set it with fcntl().
This ensures that file descriptors are not inherited by child processes after execve(). Additionally, if the program uses Linux capabilities, it should explicitly clear them using the libcap or prctl() system calls to remove all remaining effective, permitted, and ambient capabilities.
Finally, developers should review and test privileged programs regularly, checking for open file descriptors or leftover capabilities that may be leaked. By following these steps, we can ensure that privileges are fully dropped and no privileged resources remain accessible.

5. Final evidence and conclusions

- When running the vulnerable program, we observe that it prints something like “fd is 3,” showing that /etc/zzz was opened successfully while the program was root. After the program drops its privileges and spawns a shell, that shell still has access to the FD, meaning it can write to /etc/zzz even as a normal user.
If we fix the program by closing the FD before execve(), using O_CLOEXEC, or dropping privileges earlier, the shell will no longer have access to the file. This confirms that the exploit works only because of the leaked file descriptor.

In conclusion, this vulnerability occurs because the program holds on to a privileged resource obtained before dropping root privileges. The setuid() call alone is not enough to remove all forms of privilege; it only changes user IDs.
Any open file descriptors or unremoved capabilities can still give the process privileged access. To prevent this, a secure Set-UID program must release or protect all privileged resources before handing control to an unprivileged process.
This demonstrates the importance of applying the principle of least privilege—keeping only the privileges necessary for the current task and removing or closing all others immediately.

![alt text](./Pictures/Log4_-_Task_9_-_cap_leak.png)