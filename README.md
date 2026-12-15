Hi 👋 I’m **Baozixu99**, a [Syswonder](https://syswonder.org/) community member.<br>
I research **virtualization and operating systems**. I maintain [hvisor](https://github.com/syswonder/hvisor), a lightweight Type-1 hypervisor for edge devices.

![BZX-99 Systems Lab, a pixel art workstation at sunset](./assets/bzx-99.gif)

<details open>
<summary><kbd>ON</kbd> &nbsp; <strong>BZX-99</strong> &nbsp; CPU → Hypervisor → OS</summary>

<kbd>01</kbd> &nbsp; **CPU Design** &nbsp; I built [BZX_MIPS](https://github.com/Baozixu99/NSCSCC_2023_Personal), a five-stage pipelined MIPS32 core, in Verilog.

<kbd>02</kbd> &nbsp; **Virtualization** &nbsp; Written in Rust, [hvisor](https://hvisor.syswonder.org/) runs on bare metal and manages CPU cores, memory, and devices.

<kbd>03</kbd> &nbsp; **Operating Systems** &nbsp; Kernel development and guest OS bring-up

<details>
<summary>&nbsp; <strong>NPUcore</strong> &nbsp; Monolithic operating system</summary>

[![NPUcore boot sequence](./assets/npucore.gif)](https://github.com/Baozixu99/NPUcoreLA)

</details>

<details>
<summary>&nbsp; <strong>Linux</strong> &nbsp; Booting Zone 1 from Zone 0</summary>

We used [hvisor-tool](https://github.com/syswonder/hvisor-tool) in Zone 0 to [boot a second Linux instance](https://hvisor.syswonder.org/chap03/BootNonRootLinux.html) in Zone 1. VirtIO provided the guest with a virtual disk and console.

![Zone 0 provides VirtIO devices to the Linux guest in Zone 1](./assets/hvisor.gif)

</details>

<details>
<summary>&nbsp; <strong>FreeRTOS</strong> &nbsp; Real-time task scheduling</summary>

We booted [FreeRTOS](https://github.com/Baozixu99/phytium-free-rtos-sdk/commit/04b728c96ef31dd55689e7078d770ab665a05dac) in [Zone 2](https://github.com/Baozixu99/phytium-free-rtos-sdk/commit/badf4179295145497dcd0cb440d9bbcf5e573a2b), where it scheduled real-time tasks on the CPU cores assigned by hvisor.

</details>

<details>
<summary>&nbsp; <strong>seL4</strong> &nbsp; Inter-VM communication</summary>

We used [HyperAMP](https://github.com/oscomp/first-prize-osf2025-ft-Type1Hvisor) to connect two virtual machines. Linux sent requests to a [service running on seL4](https://github.com/Baozixu99/sel4test), which processed them and returned the results.

</details>

</details>

---

<kbd>SYS</kbd> &nbsp; **System Info** &nbsp; GitHub Stats

![BZX-99 BIOS power-on self-test](./assets/post.gif)

<p align="center">
  <img src="https://readme-stats-phi-ruby.vercel.app/api?username=Baozixu99&amp;custom_title=GitHub%20Activity&amp;line_height=20&amp;bg_color=081427&amp;title_color=72FFE4&amp;text_color=EFFFF7&amp;ring_color=FFAF87&amp;hide_border=true" alt="GitHub activity for Baozixu99">
  <img src="https://readme-stats-phi-ruby.vercel.app/api/top-langs/?username=Baozixu99&amp;layout=compact&amp;card_width=350&amp;custom_title=Most%20Used%20Languages&amp;bg_color=081427&amp;title_color=72FFE4&amp;text_color=EFFFF7&amp;ring_color=FFAF87&amp;hide_border=true" alt="Most used programming languages">
</p>

<kbd>MAIL</kbd> &nbsp; [baozixu99@163.com](mailto:baozixu99@163.com)

<p align="center"><a href="https://baozixu99.github.io/OpticVault/?embed=aerodynamic-verlet-cloth&amp;theme=dark&amp;lang=en"><img src="./assets/wind-tunnel-wide.gif" width="100%" alt="Silk in a wind tunnel. Open the interactive cloth simulation."></a></p>

<p align="center">
  <a href="https://baozixu99.github.io/OpticVault/?embed=aerodynamic-verlet-cloth&amp;theme=dark&amp;lang=en" title="Run ./flag">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="./assets/flag-key.png">
      <img src="./assets/flag-key.svg" width="180" alt="Run ./flag to open the interactive wind tunnel">
    </picture>
  </a>
</p>
