There are two main UEFI virtual platforms that are used: Simics and QEMU. You may have heard of Boch as well, but it is outdated as Simics and QEMU have much better capabilities.

*QEMU*
It is a general open-source machine emulator and virtualizer that runs on OVMF, which is a project to enable UEFI support on virtual machines. The [QEMU](https://www.qemu.org/docs/master/) website documentation page goes into all of the details about the capabilities of the code.

*Simics*
Simics was developed by Intel to test their UEFI code and has the capability to run early hardware initialization simulations during the Pre-EFI Initialization (PEI) phase. Simics is a simulator, but it does allow for you to walk through your code and include breakpoints within in and see all of the currently loaded images along with what the system tables look like. That can be helpful when debugging, or when trying to find security vulnerabilities. Since Simics is a simulator, it doesn't provide the real time interaction that QEMU provides, but it does provide a very comprehensive debugging environment.

Overall, Simics is better for finding vulnerabilities in the UEFI firmware because it provides a comprehensive debugger that you can walk through the execution path with, while QEMU allows for you to run and verify your code but it doesn't provide as extensive feedback.