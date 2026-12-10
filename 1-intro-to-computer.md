# intro to computers

1. Computer components
2. Electricity, bits, bytes, binary representation
3. How programs are executed (high level)
    - compilation, source code -> assembly -> machine code
    - code loaded from disk into ram
    - RAM representation (big array of bytes with an address)
    - registers, PC pointing to code in memory
4. The software layer
    - BIOS/UEFI
    - Bootloader
    - Operating system (kernel, tty)
    - shell

GOALs:
- high level intro to computers
- know the different parts of computer
- know how electricity is turned into information
- know how a program is executed
- know what compilation is
- have a mental model of a computer

future videos:
- install zig + tools
- your first zig program
    - compilation, zig build exe, zig run
    - execution
    - entry point
- variables, data type
- if, else
- functions
- the standard library
- loops..
- Assignment: guess the number

le plan:

- computers are made of:
    - motherboard, CPU, RAM, disk, bus, GPU, other I/O
    - power supply
- computers work with electricity, voltage
    - 0V = 0, 1.2V/3.3/5V = 1
    - binary
    - all info = 0 and 1
- CPU
    - made of "logic circuits"
        - AND, OR, NAND, NOR, XOR gates...
        - different units, UAL
    - perform basic work/operations, instructions
    - to instruct a CPU to perform an operation, pretty much equivalent to putting
      0s and 1s on some wires
    - Ok! but where do the 0 & 1 comes from?
    => from MAIN MEMORY

    machine code = 0s and 1s
    Assembly = mnemonics, text, human readable

- Memory
    - the role of the main memory, or the RAM, is to hold the informations that
    the CPU needs to run programs:
        - the program itself
        - any data it needs


Maybe a nicer solution is to say:
- let's look at how a computer execute a program!
- a executable program is really a file containing 0s and 1s. This file is store
on some storage device, called the disk, such as an SSD or a HDD.
- to execute the program, the content of this file, is loaded into memory.
this file contains the machine code, the instructions that the CPU needs to
execute.
- the CPU have some small slots of memory called "registers". They are used
by the CPU. On of them is called the Program Counter (PC) also called Instruction
Counter, or Instruction Pointer. And it used to point to the instruction to
execute. The CPU will range


-----------------------------------------

# SCRIPT

1. Intro
2. Computer components
3. Electricity, bits, bytes, binary representation
4. How programs are executed (high level)
    - compilation, source code -> assembly -> machine code
    - code loaded from disk into ram
    - RAM representation (big array of bytes with an address)
    - registers, PC pointing to code in memory
5. The software layer
    - BIOS/UEFI
    - Bootloader
    - Operating system (kernel, tty)
    - shell

## 1-intro

Computers come in different shapes and forms. But they pretty much share the
same components.

## 2-hardware components

- The **Motherboard** is the spine of the computer, it is the main circuit board
to which all the other components connect. It has sockets, slots, ports,
connectors, chips and wires to ensure the communication between all the components.
[search for motherboard datasheet, you'll find nice images]
- The CPU or Central Processing Unit is the brain of the computer, the part
responsible for executing program instructions.
- The RAM or Random Access Memory, is the main memory that is used by the CPU to
  temporarily store and access data! But it is volatile memory, meaning that
  all the data stored is lost when the computer is turned off.
- But this isn't the case for the Drive, the secondary memory, which is used to
  stored any data persistently.
  - We usually use a "Hard Disk Drive" (HDD), or a Solid-State Drive (SDD), or
    both!
- Computers often comes with a dedicated Graphics card, also known as a GPU,
  Graphics Processing Unit. It's responsible for rendering images, videos,
  animations, 3D rendering, or really just any graphical application!
  - Some CPUs have an integrated GPU, but its performance is limited!
- All of these components need electricity to work, and it's the role of the
  Power supply, to provide the required voltages and currents to the whole system.
- All that generates at ton of heat, that needs to be cooled using fans or
  liquid cooling to maintain an optimal work environment and avoid damages.
- Anything else are peripherals. Monitor, mouse, keyboard, printer, microphone,
  webcam, gaming controller are peripherals, also known as Input and Output
  devices...

## mental model

Knowing all the different components in details isn't that useful for programmers.
Instead it's usually preferable to keep a simpler mental model of what a computer
is. For now, it's going to be very simple, and composed of only 4 parts:
- the **CPU**, responsible for executing programs,
- the **RAM**, or main memory responsible for storing the data used by the CPU
- the **I/O devices**, anything that we'll want to interact with including the
  disk, keyboard, monitor, network...
- and the **bus**, the name given to the wires that connects the different components

but it will evolve with time as we learn more about computers.
A more accurate model would look like this, showing CPU cores, caches, the memory
controller, the Platform Controller Hub (PCH)... and we will eventually talk
about all of this! But the simpler model will be sufficient for now!

But before using this model, we need to learn about electricity and how computers
represents and store information:

## 3-electricity, binary data representation, instructions

So, you all know that computers are powered by electricity ; well actually not
all computers are ... shut up.

Electricity is a physical phenomenon that humans have learned to produce and
manipulate. We distinguish two main types of electric current:

- alternating current (AC)
- direct current (DC)

Both are useful, and the power supply converts the alternating current coming
from the power outlet into direct current that the computer uses.
I am talking about current, but we usually talk about voltage rather than current.
The branch 

The electric signal can be either High, or Low.
The high value can be 12V, 5V, 3V or 1.2V. And the low value is usually 0V.
But instead of talking about high or low values, we assign the high voltage to
the number 1, and the low to 0. So if we look at the signal on a wire, we can
see 0, or 1. And so it gives us the ability to count up to 1. But being able to
to count up to 1, isn't really that interesting. But if we have 2 wires instead,
we can have the following signals:
- both at 0
- the first one at 0, and second at 1
- the first one at 1, and second at 0
- and both at 1.
Now we have 4 values, which means we can count from 0 to 3!
If we add a third wire, we end up with 8 possible values.
Here we see that we can represent numbers using only 0s and 1s. These are called
binary numbers.

And the way they work isn't that different from how regular numbers work!
The numbers we are used to are in "Base 10", because we have 10 symbols,
from 0 to 9. And we are all used to these numbers, and they feel natural to us.
But we can make some useful observations, take the number 1689*, we can associate
for each column a power of ten. 10^0 for 9, 10^1 for 8, 10^2 to 6 and 10^3, to
1, such that if we multiply each digit with it's associated power of ten and take
the sum, we get 1689.
(1689: modern binary number system, year of invention by Leibniz)

But with binary digits, we only have two symbols, 0 and 1. So we can use base 2
to count. Instead of using powers of 10, we use powers of 2. Each power of 2,
is multiplied by either 0 or 1.
For example, the binary number 1101, is equal to 1*2^3 + 1*2^2 + 0*2^1 + 1*2^0,
which is equal to 13.
The 0s and 1s in a binary number are called "bits", which comes from
the contraction of "binary digit". A bit is the smallest and most fundamental
unit of information in computing, the smallest, just a lil bit of information.
(get it?)
The more bits you add to a number, the bigger it can get. If you have "n" bits,
you can encode 2^n values.

Computers don't handle bits individually, but handle "bytes". A byte is 8 bits,
but historically, the size of a byte was hardware-dependent. But now, whenever
people talk about bytes, it's safe to assume they are talking about 8 bits.

The byte is kind of the unit of computation, it's used to refer to RAM and disk
space, the speed of your internet connection or the size of a file for example.
And most data is expressed in bytes. Because computers are designed to handle
at the minimum 8 bits at a time!

But we can use multiple bytes together. We usually use "power of two" bytes, so
1, 2, 4, 8, 16, 32, 64 and so on, but nothing stops us from using arbitrary
numbers of bytes.

For example, one byte can represent numbers from 0 to 255. Using two bytes, we
can represent numbers up to 65,535. With 4 bytes, we can go up to more than 4
billion.

But here, I am only talking about natural numbers, also known as unsigned integers.
Unsigned meaning, positive or zero!
But we have other types of numbers, like negative numbers, or decimal numbers.
How do we represent them? And what about other types of data, like letters or
images?

Well, we need to give a specific meaning to the bits. And that meaning, the
way we represent information in binary is usually defined by standards, by
conventions, followed by most people in the industry...

So if we want to represent negative number, we'll usually use "Two's complement". 

For decimal number, we can use a [fixed-point](https://www.youtube.com/watch?v=QFlbvSeBkwY)
or a [floating-point](https://www.youtube.com/watch?v=bbkcEiUjehk) representation,
like the usual IEEE 754.

For letters, we will use tables.
Like ASCII that associates a character for each number in a byte!
But one byte is not enough to represent all characters of all the existing
languages in the world. Unicode fix that by allowing to encode up to
1.1 million characters, even though only about 310 thousand exists currently.
But Unicode only defines the table, not how to actually encode the bytes, for
that we have UTF-8, UTF-16, UTF-32, or many different format like WTF-8.

And if you want to know more, I have an older video about this, I think it's
pretty good!

For colors, we can represent them using 3 bytes, 1 byte for red, green and blue.
Which is enough to represent more than 16 millions colors!
256×256×256 = 16777216 colors

For images, we have formats like jpeg, png, gif, webp.
For music, we have MP3, AAC, WAV.
For videos, we have mp4, mov, mkv.

You get the idea.

I am skimming through this, because the message I am really trying to convey,
is that the bits can represent anything, it's a man made-invention, you just
need to know how to convert the bits into the data you care about! And vice-versa.
But for the computers, they don't really have any meaning, it's just a bunch of
0s and 1s, or more accurately, low and high voltages!

(one could argue that this is not true, because some circuitry expect a certain
type of data, but if you give them bullshit, it will output bullshit, the
circuits are not verifying that it's the correct format!)

BASE 16: hexadecimal

There are two more types of data that are encoded using bits that I want to
talk to you about: memory addresses and program instructions.

## 4 - how computers execute programs

Let's talk about how computers execute programs.
Any program that you can run on a computer is called an executable. It's a
binary file, so made out of bits, containing the machine code: the data and the
instructions that the CPU need to execute the program.

---info
technically the machine code is wrapped in a container format like ELF (unix-like
systems), PE (Portable Exe, on windows) or Mach-O (on mac).
---

For now, think of a CPU as a black box with a bunch of inputs and outputs wires.
And depending on the 0 and 1 you put on the wires, the CPU performs different
actions. The input bits form an instruction. The set of all possible instructions,
is called an instruction set.

The instruction set is the interface between the hardware and software. All
CPUs have one, and it really depends on the designers. All CPU could have
different instruction set. But if they did, it would be an absolute nightmare
to write programs that would run on different machines. Instead, there exist
a few standards shared by families of CPU. We talk about "ISA" or "Instruction
Set Architecture". An ISA specifies everything needed to write machine code that
a processor can execute.

---extra
- including:
    - supported data types
    - registers
    - instruction set
    - memory addressing modes
---end extra

The most common are:

- x86-64
- ARM (aarch64)
- RISC-V (V: five)

x86 is a family of ISA, originally developed by Intel for its 16-bit 8086
processor released in 1978.
It evolved into IA-32 or simply x86, to support 32-bit processor. And was
extended to 64 bits, and referred to as x86-64, or just as x64.
Modern Intel and AMD processors uses x86-64.

Likewise, ARM has different version. aarch64 is the 64 bit version.
It's popular for is energy efficiency, and is used in smartphones, tablets, in
some laptops, and in the newer Apple computers. But it is proprietary and
heavily guarded. The company behind it, sell expensive licenses to it!

RISC-V (five), is a free and open alternative, originally created as an
academic project in 2010, it is now gaining more and more attention, as a
modern ISA.

-- info
if you're interested by what's inside the black box, here's a few resources:

- https://www.nand2tetris.org
- [How do computers work? (from scratch, no prior knowledge needed) (12h)](https://www.youtube.com/watch?v=rl0jkP9kOMw)
- [Digital Design and Computer Architecture](https://www.youtube.com/playlist?list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3)
- [Build a Superscalar CPU](https://www.youtube.com/playlist?list=PLyR4neQXqQo5nPdEiMbaEJxWiy_UuyNN4)

But honestly, if you're not interested in designing your own chip, or in FPGA,
this is not that useful!
-- end info

So, we don't really need to dive into the details of each ISA, but you should
at least know which architecture your CPU use, because if you try to run a
program that was made for a different architecture, it will not work!

Alright, enough theory, let's build our own tiny instruction set.
To make things simple, the instructions will all be 1Byte or 8-bit long.
The 8 bits are split in 2 groups:
- 2 bits for the "opcode", the type of the operation
- 6 bits for the "operand", the value the operation is going to operate on

Because the opcode is 2-bit long, it means that we can define 4 different
operations:

- 00: LOAD (into DR what's at @ specified)
- 01: STORE (from into @ specified)
- 10: ADD (DR + value)
- 11: SUB (DR - value)

- 00 to load data from the RAM to the CPU
- 01 to store to data from the CPU to the RAM
- 10 to perform an addition
- 11 to do a subtraction

To understand how these instructions work, we need to understand how data is
stored in both the CPU and in the RAM.

The RAM, the main memory can be seen as a list of memory cells. A list of bytes.
Each of these bytes has an address. You can think of it like a street, with a
bunch of houses, each house has an address.

So if we want to load the data at address 5, or 101 in binary, we are going to
write 00 for load, and 000101 to specify the address 5.
It's the same idea for storing data from the CPU to memory, we just change,
the 00 to a 01.

But the CPU needs to store the data somewhere, that somewhere is called a
register, a very small but very fast memory container. Here we will call it
"DR", for Data Register. And it will store 1 byte of data!

We will also use this register, to perform additions and subtractions.
For example, to do an addition, the instruction will start with the op code `10`
and the 6 remaining bits define a value.
The CPU, we will add this value to the content of the DR register, and store
the result inside DR!
It's the same for a subtraction, but it the opcode is `11`, and it will subtract
the value from DR.

Let's look at a simple program that calculate 2+3-1. Let's assume that the value
2 is stored in the RAM at address 5.

```binary
00000101 # LOAD @5
10000011 # ADD 3
11000001 # SUB 1
01000101 # STORE to @5
```

The first instruction tell the CPU to LOAD the content of the memory at address
5 into the data register.
The second is an addition, with the value 3. The CPU adds 3 to DR.
Then the subtraction, that removes 1 from DR.
DR now has the value 4. And we store the result back into memory at address 5.

I hope this is clear, but here I've put the instructions on the side, but to
be able to execute them, the CPU needs to actually read them! And for that,
we need 3 things:

1. we need to load the program inside the memory. Our instructions are 1 byte
long, they fit nicely in memory!
2. the cpu needs to know where the instructions are in memory. So it needs a
new register, called the Program Counter, that contains the address of the next
instruction to execute.
3. the CPU needs another register to store the instruction it wants to execute.
This register is called IR for "Instruction Register"!

Now that we have everything, assume that the program counter is initialized to
0. The CPU will load the instruction at address 0 into the instruction register.
It will decode it, see that it's a load instruction and load into DR the content
of the memory at address 5. Then, it will increment the PC register by 1, and
load the second instruction into IR. It decodes it, perform the addition, then
increments PC, load the third instruction and so on.

If you understood this, you have a pretty good understanding of how computers
execute programs. Of course real CPUs are much more complicated than that, but
the principles are the same, and IR and PC are real registers!

We have a few more problems tho, first, how does the program appear on the RAM?
It depends, on some embedded projects you can have some memory chips where the
program is burnt down inside the memory, and the processor will point at the
first instruction....
On computers, the RAM is volatile, the data is lost when you shutdown the
computer... Instead we store programs on 

Let's recap, you have a binary program stored on the drive. The operating system
loader will load it into the RAM, put the address of the first instruction

- [] transition
- [] let's make our own instruction set! 4-bits
    [] not all instructions need to have the same length! Max size tho.
    2bit op-code:
        - 00: load (into DR what's at @ specified)
        - 01: store (from into @ specified)
        - 10: add (DR + value)
        - 11: sub (DR - value)
    2bit arg: address, or value
    [] CPU has 3 registers,
        - IR (contain the instruction),
        - PC (point to next instru)
        - DR (for data register)
    [] let's write a small program
- [] clarify:
    - not all instructions have the same length
      ex: x64 from 1 to 15 bytes
    - IR, PC are real register, but I made DR up!
- [] writing binary like that sucks => assembly + assembler
- [] unless doing bare metal (and even doing bare metal)
     also need some "scaffolding", to tell computer how to execute program
     actually tell the OS!
- [] ELF format, OS loader reads the ELF headers, maps code & data seg into virtual mem,
     resolves symbols/libs, and jumps to entry point!
- [] programming, and compilers
- [] AI? as an abstraction? no, because coding is the specification

but that's not all,

show an example

but to get to that point

## 4-memory part

EDU GOALS
- student should know:
    - MAIN memory/RAM
        - stores binary data (0, 1). (optional in DRAM cell, 1T1C)
        - each byte has an address

- [] talk about registers
- [] RAM
- [] cache

L1, L2 per CPU core.
L3 cache shared by all cores.

RAM uses 1T1C (DRAM)
Cache uses SRAM 6Transistors per bit

registers store bits in D Flip-flop, 16 transistors per bits

## 5-software layer, operating system

(chatgpt below)
Modern CPU architectures and operating systems have co-evolved: hardware provides mechanisms for protection, memory management, interrupts, and synchronization, while operating systems build abstractions on top of those mechanisms. The requirements of increasingly sophisticated operating systems, in turn, have influenced CPU architecture.

----

Let's begin our discussion on computers by defining what we mean by computers,
because they come in many shapes and places, and would like to share the mental
model that I have in mind when I say the word "computer".

When I think about computers, my mind first goes to a PC, a personal computer,
the one you have on your desk.
When you have a PC, you usually have a monitor, a keyboard, a mouse and a tower.
But the monitor, keyboard and mouse are just peripherals. The computer is inside
the tower. If we look inside, we'll see the motherboard.
The motherboard is responsible to connect every parts together.
Connected to it, we will see the CPU, the RAM, the DISK! differents peripherals, that we can ignore for now

And the power supply. The
To work, the computer and it's different components, use this electric signal
to perform different types of operations, store and retrieve information.
This is the magic of computer, from a physical signal that is electricity, it's
able to do lot of wonderful things. If you're watching this video, is because
of the absolute gigachads who figured out how to shape and control electricity
using some magical stones.

If we want to truly understand computers, we need to learn how electricity can
be used to represent information!

---------

let's not forget about a crucial part, the power supply unit, that transforms
the electricity from some external source into stable continous voltage and
provides it to the different parts of the computer.

Depending of the component, the voltage will be different. A modern CPU will
for example need 1.2 Volts. And using this


The reality is that Computers are made of some sort of magical stones that can
control electricity! If we want really want to understand computers, we need
to talk a bit about Digital electronics.

I mean, no jokes, all the data processed by a computer correspond to the presence
or absence of voltage on a wire.
When the voltage is high, we represent it with a 1, if it's low, when the voltage
is 0, then we represent it with, you guessed it, a 0.
All information in a computer is represented by a bunch of zeroes and ones.


1.2 Volts for modern CPU (ex: [AMD Ryzen 7 5800X3D](https://valid.x86.fr/2rakg0))



---------

"As shown in exhibit A"...

[x] watch <https://www.youtube.com/watch?v=geBcfKn3B1g> (49min en FR) ----------

notes:

- la vidéo ne parpe du CPU, ni du boîter d'alimentation
- carte mère
    - une pure merveille d'innovation
- boîtier d'alimentation ATX (mis de côté), son rôle se résume à deux fonctions:
    - fournir les 4 tensions requises: +12V, -12V, +5V, +3,3V
    - fournir une intensité de courant suffisamment dimensionnée pour tenir la charge nécessaire

Tour d'horizon (~3min30, cool closeup footage):
- carte mère:
    - circuit imprimé principal sur lequel tous les autres composants viennent
      se connecter. C'est elle qui assure la communication entre eux.
    - contient des ports pour connecter les différents péripheriques
    - sockets pour le processeur
    - slots pour la RAM
    - ports PCI pour les cartes d'extension
    - des connecteurs pour le stockage
- CPU
    - le cerveau de l'ordinateur
    - responsable de l'exe des instru des programmes
    - dégage beaucoup d'énergie calorifique
      doit être refroidi efficassement par ventilateur ou autre
      sinon risque de panne ou dégradation de composant
    - gère la mémoire et les connexions au débit
- RAM
    - utilisé pour stocker temporairement les données utilisées par le processeur
    - mémoire volatile, toutes les données stockées sont perdues lorsqu'elle
      n'est plus électriquement alimentée
- stockage
    - soit HDD (disque dur mécanique à plateau magnétique)
    - soit SSD, puces de mémoire flash (max 8TB)
- GPU, carte graphique
    - responsable du rendu des images vidéos et animations
    - modélisation, rendu 3D, montage vidéo, VR
    - certain processeur ont un gpu intégré mais performance limitées

- boîter d'alimentation ATX
    - alimente l'ensemble des composants
    - convertit courant alternatif 230V en courant continu

- périph
    - pavé tactile, scanner, micro, webcam, tablette graphique, manette de jeu,
      volant/pédalier de course, casque VR, lecteur CD...
    - entrée: souris, clavier
    - sortie: moniteur, haut-parleur, casque audio, imprimante...

- carte mère
    - la colonne vertebrale du pc
    - transporte les signaux analogique, numérique, fort courant de plusieurs dizaines d'ampères
    - socket du CPU, 1200 micro contacteurs
    - entrée 12V, CPU ~1,3V
      CPU peut dépasser les 90 ampères à pleine charge
    - voltage regulator
    - PCH: Platform Controller Hub (chipset de la carte mère)
        - hub central qui gère les communication entre processeur et les différents composants
        - les anciennes architectures avaient 2 chipsets: North bridge & south bridge
          mais les CPUs modernes intègrent le controleur mémoire et le contrôleur PCI express
          le north bridge est devenu obsolète
        - gère les fonctions bas débit
          USB, SaTA, PCI Express, ethernet, wifi, audio...
        - Clock!
        - PCH & CPU communiquent entre eux via l'interface DMI (direct media interface)
          (check 15:53min)

- le BIOS (18:31)
    - micro logiciel = firmware stocker dans une petite EEPROM
    - se charge en mémoire au démarrage de l'ordinateur pour init le matériel
      avant de lancer l'OS
    - !!!!!
      1. Allumage PC
      2. BIOS/UEFI s'initialise, vérification du firmware
      3. power-on self-test (POST), vérification du matériel
      4. si problème détecté -> affichage erreur, FIN, sinon 5
      5. Détection des périphériques (HDD, SSD, USB, RAM, GPU...)
      6. chargement du bootloader (MBR/EFI) (lecture disque de démarrage)
      7. Démarrage du système d'exploitation

- mémoire CMOS
    - petite pile/batterie
    - stocke info utile quand le pc est éteint
        - date, heure système, ordre du démarrage au boot
    - alimente real time clock, meme hors tension

- RAM, SRAM, SDRAM
    - barre de ram peut posséder une puce de correction d'erreur
    - communique directement avec le CPU sans aucun autre élement intermédiaire

35:00


-----------------------
Personal Computer Architecture <https://www.youtube.com/watch?v=_I8CLQazom0>> (18 min)

- CPU: ALU, Control Unit (transform machine-code into microcode), registers
- old architecture:
    - CPU <- front side bus -> Northbridge (memory controller)
    - Northbridge <-- memory bus --> DRAM
    - Northbridge <-- PCI Express --> Graphics Adapter
    - Northbridge <-- DMI --> Southbridge
    - SouthBridge (IO controller) ---> different IO devices
- modern archi:
    - CPU, made of:
        - multiple cores (1 core = ALU, CU, Reg)
        - cache (L1, L2, L3)
        - Graphics Controller <-- PCIe --> Graphics adapter
        - Memory Controller <-- Memory Bus --> DRAM
    - CPU <-- DMI --> Chipset (PCH)

    - CPU, RAM and chipset must be compatible

- DMI (Direct Media Interface)
- PCI (Peripheral component interconnect)
- AGP (Accelerated Graphics Port)

- The motherboard has a crystal oscillator, base clock
- CPU has special circuits called freq dividers and freq multipliers takes this
  base clock and "divided/multiply it" to a much higher freq.

-------------------------------------------------------------------------------

## two's complements

For example, to represent -31 one one byte, you write 31 in binary 0b00011111,
you flip all the bits: 0b11100000, and add one: 0b11100001.
This is probably a bit abstract
we say that the left-most bit
represent negative 128, the other bits represent positive powers of two.
-128 + x = -31, x = 97, we use the other bits to represent 97 => 0b1100001
-31 => 0b11100001
If we do the addition: -128 + 64 + 32 + 1, we get -31.

as an exercise: prove that the two methods are equivalent!

-------------------------------------------------------------------------------

[] (57 min) digital electronics - the first video you should watch <https://www.youtube.com/watch?v=pDELW2pIvWw>

- bit (a little bit), but originally comes from the contraction of "binary digit"



[x] PC architecture <https://youtu.be/_I8CLQazom0?si=IL8OkccuWxD3bu9V&t=316> (18 min)
[] (19 min) Architecture All Access: Modern CPU arch PART 1 <https://www.youtube.com/watch?v=vgPFzblBh7w>
[] (25 min) Part 2 <https://www.youtube.com/watch?v=o_WXTRS2qTY>
[] smallest "hello world" <https://www.youtube.com/watch?v=BdMkqouFbBw>

[] the von neumann model <https://www.youtube.com/live/T0Ka9QG9t-o?si=pizaeehc4fiVh6rm&t=605>



To learn more about physical reality of RAM, with transistor and shit:
[Dynamic Random Access Memory (DRAM). Part 1 to 7](https://www.youtube.com/watch?v=-Df09el4yDU&list=PLTd6ceoshprfg23JMtwGysCm4tlc0I1ou&index=13)


binary game: <https://learningcontent.cisco.com/games/binary/index.html>

## the von Neumann Model ?

maybe not


# SAUCE

- https://www.youtube.com/watch?v=TfhL5kBiQVI
- https://www.contec.com/support/basic-knowledge/edge-computing/cpu/


