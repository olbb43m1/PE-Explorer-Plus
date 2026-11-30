# RTF Malware Analysis with PE Explorer+

RTF (Rich Text Format) files remain a viable initial access vector, as attackers can leverage OLE objects, external resource references, and Office vulnerabilities to execute malicious code without relying on VBA macros.

Attack techniques range from legacy memory corruption vulnerabilities in Equation Editor to more recent OLE security feature bypass vulnerabilities, highlighting the importance of examining the internal structure and embedded objects of RTF documents.

In this tutorial, we will walk through the static analysis of four **in-the-wild** malicious RTF samples using PE Explorer+, each employing a different attack technique.

- Case-1: OLE → Macro
- Case-2: CVE-2017-8570
- Case-3: CVE-2017-11882
- Case-4: CVE-2026-21509

---

## Case-1: OLE → Macro

![Case 1-1](images/Case-1/fig-1.png)

Let's start by opening the first RTF sample. At first glance, no suspicious indicators are reported. However, this does not necessarily mean that the document is benign.

The tree view on the left reveals multiple embedded Excel objects. Select the `Objects` node to examine an overview of these objects.

![Case 1-2](images/Case-1/fig-2.png)

There are ten embedded Excel objects, all sharing the same MD5 hash. In other words, the same object has been embedded multiple times.

The likely intention behind this technique is to present the user with repeated security prompts, increasing the chances that the user will eventually allow at least one of the objects to be activated.

What happens if the user allows an Excel object to be activated?

![Case 1-3](images/Case-1/fig-3.png)

To answer this question, we need to take a closer look at the embedded Excel document.

Select the `Package` node of the Excel object and click the `Open as new tab` button to continue the analysis in a separate tab.

![Case 1-4](images/Case-1/fig-4.png)

PE Explorer+ does not currently support suspicious indicator detection for Excel documents. Therefore, simply opening the embedded Excel document does not immediately reveal its malicious characteristics.

However, those familiar with malicious Office documents will recognize that the `vbaProject.bin` OLE object contains VBA macro data.

Select this object and click `Open as new tab` to continue the analysis.

![Case 1-5](images/Case-1/fig-5.png)

The VBA macro contained within the `vbaProject.bin` OLE object is now flagged under `Suspicious`.

Let's select the corresponding entry.

![Case 1-6](images/Case-1/fig-6.png)

The macro contains an excessive amount of whitespace, resulting in hundreds of lines of code that make manual analysis unnecessarily difficult.

Switch to the `Deobfuscated` tab.

![Case 1-7](images/Case-1/fig-7.png)

The redundant whitespace used for obfuscation has been removed, making the underlying malicious logic much easier to understand.

We can see that the macro retrieves a value from a specific cell in the Excel worksheet named `hGohL` and executes it.

Determining the actual value requires further analysis of the worksheet. Since PE Explorer+ does not currently provide dedicated Excel worksheet analysis, we will skip this part of the analysis.

---

## Case-2: CVE-2017-8570

![Case 2-1](images/Case-2/fig-1.png)

The second sample is an interesting example of a multi-stage execution chain initiated by an Office vulnerability.

A quick look at the `Suspicious` section reveals several indicators of malicious activity.

Let's begin by selecting the first indicator, `Vulnerability`.

![Case 2-2](images/Case-2/fig-2.png)

CVE-2017-8570 is a remote code execution (RCE) vulnerability in the way Microsoft Office handles OLE objects.

By leveraging a specially crafted Composite Moniker, an attacker can trigger unintended object activation, leading to malicious script execution and subsequent malware infection without requiring VBA macros.

![Case 2-3](images/Case-2/fig-3.png)

Selecting the `Ole` node provides detailed information about the OLE object, including the path of the file associated with the exploit:

**`%Tmp%\InTeLdRiVeRuPd1.scT`**

This file corresponds to the fifth embedded Package object. When the RTF document is opened in a vulnerable environment, the embedded file is dropped into the temporary directory and activated through the exploit.

![Case 2-4](images/Case-2/fig-4.png)

Select the `inteldriverupd1.sct` entry and switch to the `Text` tab to inspect the script contents.

The script references another embedded file, **`tAsK.bAt`**, located in the same directory.

![Case 2-5](images/Case-2/fig-5.png)

Examining the `TasK.BaT` entry reveals another stage of the execution chain involving **`2nd.bat`**.

Let's take a closer look at the final batch script.

![Case 2-6](images/Case-2/fig-6.png)

The behavior of `2nd.bat` can be summarized as follows:

- Establishes persistence by copying `decoy.exe` to the Windows Startup folder.
- Forcibly terminates Microsoft Word and deletes recovery-related registry keys to suppress document recovery prompts and minimize traces of the abnormal termination.
- Replaces the most recently opened Word document with `Rec.doc` and reopens it, effectively substituting the original document with a decoy.

The third action appears to be intended to replace the original malicious document with a benign-looking decoy document after the initial compromise, reducing the likelihood of arousing the user's suspicion.

The final embedded executable in this RTF document is `decoy.exe`. Rather than executing it immediately, the attacker appears to rely on the Windows Startup mechanism to execute the payload upon a subsequent user logon.

Further analysis of this executable is beyond the scope of this tutorial.

---

## Case-3: CVE-2017-11882

![Case 3-1](images/Case-3/fig-1.png)

The third sample exploits CVE-2017-11882, a well-known stack-based buffer overflow vulnerability in Microsoft Equation Editor.

Let's select the `Suspicious` node.

![Case 3-2](images/Case-3/fig-2.png)

Unlike the previous case, this vulnerability involves memory corruption. The exploit data is contained within the `Equation Native` stream.

Select the corresponding entry to examine its raw contents.

![Case 3-3](images/Case-3/fig-3.png)

The embedded command string reveals that the exploit is intended to launch `mshta.exe` and retrieve remote content from `cloud.yootypes[.]com/a`.

The raw data also contains padding and a hardcoded address, which are characteristic of this type of Equation Editor exploit.

The attack leverages the predictable memory layout of the vulnerable Equation Editor executable, which lacks ASLR, to hijack the execution flow and invoke the `WinExec` API via the hardcoded address `0x430C12` (highlighted in the red box), rather than relying on conventional injected shellcode.

---

## Case-4: CVE-2026-21509

![Case 4-1](images/Case-4/fig-1.png)

The final sample exploits **CVE-2026-21509**, a security feature bypass vulnerability affecting Microsoft Office's handling of OLE/COM objects.

Unlike CVE-2017-11882, which relies on memory corruption to hijack execution flow, this vulnerability bypasses security restrictions imposed by Office when handling external objects.

For security reasons, Microsoft Office restricts the activation of certain potentially dangerous OLE/COM objects. However, according to publicly available technical analyses, the `Shell.Explorer.1` object was not covered by these restrictions.

As a result, a malicious document can cause a legacy web browser COM object to be activated and access external resources. This is the underlying mechanism of the vulnerability, rather than a vulnerability in WebDAV itself.

As shown in the screenshot above, this sample exhibits both `Vulnerability` and `External reference` indicators.

Although the referenced external resource paths are already visible, let's examine the individual objects in more detail.

First, select the `Vulnerability` entry.

![Case 4-2](images/Case-4/fig-2.png)

The `Indicators` group reveals that the `Shell.Explorer` object references a remotely hosted `.lnk` file, indicating an attempt to retrieve and automatically open an external Windows shortcut.

![Case 4-3](images/Case-4/fig-3.png)

The actual path of the remote `.lnk` file can be found in the `CONTENTS` stream.

![Case 4-4](images/Case-4/fig-4.png)

Selecting the `#2 Word.Document.8` entry reveals an additional reference to a remotely hosted `.doc` file.

![Case 4-5](images/Case-4/fig-5.png)

Finally, selecting the `External References` node provides a consolidated table of the external resources referenced by the document, making it easier to identify and review potential network-based indicators.

---

## Conclusion

In this tutorial, we walked through the static analysis of four real-world malicious RTF samples using PE Explorer+.

RTF documents continue to be used as an initial access and malware delivery vector, leveraging embedded OLE objects, external resource references, and various Office vulnerabilities.

Although RTF is a text-based rather than a binary file format, its extensive use of control words, encoded data, and complex embedded object structures makes it difficult to identify malicious behavior using a conventional text viewer alone.

This highlights the need for dedicated analysis tools capable of parsing the logical structure of RTF documents, extracting embedded objects, and identifying external references.

Such capabilities allow analysts to identify exploit-related objects, uncover embedded malicious payloads, and assess potential threats without executing the document.

Hopefully, PE Explorer+ can make a small contribution to the efforts of malware analysts and security researchers in tackling these threats. ;)