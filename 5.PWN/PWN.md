PWN
===
🔙 [MENU README](../README.md)

# Foreword
```
C語言是創造作業系統的語言(ex.Unix)，有其不可替代性，因為它是創造電腦世界的基礎
C is the language used to create operating systems (e.g., Unix), and it is irreplaceable because it forms the foundation for the computer world.
```

# Execuable
![](./Executable.png)

![](./MemoryMappping.png)

Windows
```
- 在windows中的程式鑰成功執行，檔案對、設定也要對
- For the program key to execute successfully in Windows, the file and settings must also be correct.
- MS Visual C Runtime (msvcrt.dll) : 打包了微軟所有C語言的函式實做
- MS Visual C Runtime (msvcrt.dll): Packages all Microsoft C language function implementations.
- 當msvcrt.dll missing時，我們就需要去下載 C++可轉散發套件
  但到底哪一版只有寫程式的那個人知道
- When msvcrt.dll is missing, we need to download a C++ resellable library, but only the programmer knows which version.
- cygwin : 把整個Linux的開發環境(Runtime)原封不動的跑到windows底下執行
- Cygwin: Runs the entire Linux development environment (Runtime) on Windows without modification.
```

Linux
```
- Gun C Library(glibc.so)
- Wine(Wine is not an Emulator) : 把Windows執行環境(Runtime)搬到Linux，把msvcrt寫成Linux版本
- Wine (Wine is not an emulator): This involves porting the Windows runtime environment to Linux and rewriting msvcrt as a Linux version.
```
# Memory
```
2**32 = 4G
```
![](../5.PWN/Memory.png)

# Assembly
```
AT&T  => 大端序 Big-endian
Intel => 小端序 Little-endian

組譯 => 注音變中文 Group translation => Phonetic to Chinese conversion
編譯 => 中文翻成英文 Compile => Chinese to English
```

# StackFrame
Stack
```bash 
# Save EBP往上開始才是新的stack frame
#The new stack frame starts above Save EBP.


Local Var  
#<---New Function Frame
Save EBP
ret addr
Arg1
Arg2 
# ----main----
```

# Function
Function Prologue
```asm
PUSH %EBP
MOV %ESP, %EBP
SUB  n, %ESP
```
Function Epilogue
```asm
MOV %EBP, %ESP
POP %EBP
RET
```

# PEDA
```bash
git clone https://github.com/longld/peda.git ~/peda
echo "source ~/peda/peda.py" >> ~/gdbinit
echo "DONE! debug your program with gdb and enjoy"
```

# Challenge
Lab Enviroment
```
Module 13 : Binanry Analysis and Exploitation
Software-Test-Linux-32bits

Kevin-32bit
studentpassword
```
1. [crackme0x00a](./Challlenge/1.crackme0x00a.md)
2. [shellcode](./Challlenge/2.shellcode.md)
3. [BOF : ret2sc](./Challlenge/3.ret2sc.md)
4. [NX : ret2libc](./Challlenge/4.ret2libc.md)
5. [Static-ROP : challenge-one](./Challlenge/5.Static-ROP.md)
6. [ROP : level-two](./Challlenge/6.ROP.md)
