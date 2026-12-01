<div align="center">
  <h1>Dravin (@kernal-ptrace-sha512-entropy)</h1>
  <p><b>Low-Level Systems Engineering • Linux Kernel Internals • Hardware Cryptography • Binary Exploitation</b></p>

  <img src="https://img.shields.io/badge/Architecture-x86__64-000000?style=for-the-badge&logo=intel&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-C11%20%2F%20ASM-00599C?style=for-the-badge&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Linux%20Kernel-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Focus-Offensive%20Security-8B0000?style=for-the-badge" />
</div>

---

### Core Systems & Security Arsenal

| Repository | Domain | Low-Level Primitives |
| :--- | :--- | :--- |
| **[`x86-aesni-gcm-silicon-cipher`](https://github.com/kernal-ptrace-sha512-entropy/x86-aesni-gcm-silicon-cipher)** | Hardware Cryptography | `AES-NI` XMM Intrinsics, `PCLMULQDQ` $GF(2^{128})$ GHASH |
| **[`x86-pagemap-jit-executor`](https://github.com/kernal-ptrace-sha512-entropy/x86-pagemap-jit-executor)** | Kernel Memory & JIT | `/proc/self/pagemap` PFN Resolution, `W^X` `mmap` Opcodes |
| **[`linux-elf-runtime-integrity-guard`](https://github.com/kernal-ptrace-sha512-entropy/linux-elf-runtime-integrity-guard)** | Anti-Debug & Forensics | `TracerPid` Detection, Live `.text` CRC64-ECMA Integrity |
| **[`rdtsc-hardware-jitter-pool`](https://github.com/kernal-ptrace-sha512-entropy/rdtsc-hardware-jitter-pool)** | Silicon Entropy | Inline `RDTSC` Assembly, 512-bit ARX State Mixing |
| **[`ecdh-finite-field-key-exchange`](https://github.com/kernal-ptrace-sha512-entropy/ecdh-finite-field-key-exchange)** | Asymmetric Crypto | Elliptic Curve Scalar Multiplication over Finite Fields |

---

### Environment & Tooling
- **OS:** Ubuntu Linux (CLI-first workflow)
- **Languages:** C (POSIX / Raw Syscalls), x86_64 Inline Assembly, Python
- **Analysis:** `ptrace`, `/proc` Virtual Filesystem, ELF64 Internals, Jadx
