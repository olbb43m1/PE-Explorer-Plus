# x86/x64 Disassembly from Hex Views

PE Explorer+ now features a built-in disassembler. This tutorial provides a quick walkthrough of how to use it.

Through the following two examples, we'll explore how easy and useful this feature can be for binary analysis.

- Case-1: File Disassembly
- Case-2: Embedded Data Disassembly

---

## Case-1: File Disassembly

For the first example, we'll use `notepad.exe`, a standard Windows application.

![Case 1-1](images/Case-1/fig-1.png)

Open the Hex View and navigate to offset `0x1000`, which corresponds to the beginning of the code section.

![Case 1-2](images/Case-1/fig-2.png)

Right-click at this location and select **Disassemble** from the context menu.

**Note:** If a byte range is selected, only the selected bytes will be disassembled. Otherwise, 4 KB of data will be disassembled starting from the current cursor position.

![Case 1-3](images/Case-1/fig-3.png)

By default, disassembly is performed in 32-bit mode.

Since the current binary is a 64-bit executable, switch to 64-bit mode.

![Case 1-4](images/Case-1/fig-4.png)

After switching to 64-bit mode, double-click the `call 0x2dc` instruction at the bottom of the view to navigate to its target address. Alternatively, press `Enter` on the selected instruction.


![Case 1-5](images/Case-1/fig-5.png)

As you follow control flow instructions such as `call` and `jmp`, PE Explorer+ maintains a navigation history internally. Press `Esc` to step back through previously visited locations, one step at a time.


![Case 1-6](images/Case-1/fig-6.png)

---

## Case-2: Embedded Data Disassembly

Next, let's disassemble embedded data within a file.

The second example is a malicious RTF document that exploits a vulnerability to ultimately execute shellcode.

![Case 2-1](images/Case-2/fig-1.png)

Select the `Equation Native` entry in the Tree View to inspect its raw data in the right-hand pane.

Notice the sequence of `90 90 90 90 90 ...` near the beginning of the data, which indicates a NOP sled.

![Case 2-2](images/Case-2/fig-2.png)

Start disassembling the data from this location.

![Case 2-3](images/Case-2/fig-3.png)

As you scroll down in the Disassembly tab, you'll encounter instructions containing **immediate values**.

Double-click an instruction containing an immediate value, or press `Space`, to display the value as ASCII characters.

![Case 2-4](images/Case-2/fig-4.png)

Interpreting immediate values as readable characters makes it easier to infer the purpose and behavior of the code at a glance.

Double-click the instruction again or press `Space` to restore its original numeric representation.

![Case 2-5](images/Case-2/fig-5.png)

In addition to ASCII, PE Explorer+ also supports UTF-16LE character representation.

![Case 2-6](images/Case-2/fig-6.png)

When you double-click an instruction containing a potential ASCII or UTF-16LE string (or press `Space`), PE Explorer+ automatically detects the appropriate character encoding and displays the corresponding characters.

![Case 2-7](images/Case-2/fig-7.png)

This feature improves the readability of disassembled code and helps streamline shellcode analysis, particularly when dealing with strings encoded as immediate operands.

---

## Conclusion

In this tutorial, we've explored the newly introduced disassembly feature in PE Explorer+.

The disassembler is powered by the Capstone disassembly engine and currently supports x86 and x64 architectures.

**Note:** This feature was primarily designed to assist in identifying and analyzing shellcode embedded within files. As such, it does not automatically disassemble entire code sections.

For more in-depth binary analysis, we recommend using dedicated reverse engineering tools such as IDA Pro or Ghidra.