# Instructions

* Don't forget to add a ```NOP``` after a ```MOVI```.
* ```JALR``` does not work with a label.
* Don't forget to end your code with ```HALT```

# Simulator
* When writing instructions in the simulator, you first need to press the ```Assembly``` button at the bottom before you can run it.
If what is in the ```Content``` column is not the correct opcode for your ASM command, you probably did not press the ```Assembly``` button.
* Only put ONE ```HALT``` at the end of any code (use BEQ 0,0,<label> to jump to the halt and the end of your code)
* In the ```REGISTER BANK``` block, ```1``` and ```2``` designate the input operands, ```T``` the destination (a.k.a. target).
* When using a label, don't put a space between the label and the column ```:```.
* Labels should not be alone on a line, place them in front of instructions.

# Online simulator
* Many students will forget that the online simulator will erase the first ```2n``` lines of any uploaded code, where ```n``` is the number of input registers needed for the exercise.
* Check you chose the correct exercise.

# Lab
* By the end of the first lab, you should have answered up to question 5.
* Question 3: Don't spend too much time on the graph. The idea is to analyze a full instruction and spot which blocks are active at every half-clock.
* Labs 1 & 2: ```risc16.jar``` or ```RiSC16_seq.jar```.
Lab 3: ```RiSC16asm.jar```.
Lab 4: ```RiSC16_pipeline.jar```.