# Two Names for `su`

**First paper from the B5ANE Research Division**  
**Under the Raeklokian Order**

---

## Abstract

On a locked Galaxy S23 there exist two executables named `su`.

One reports root and grants nothing (Uid 10354, CapEff zero).  
The other is a script that reaches real Android shell privilege, uid 2000, through Shizuku+.

Measured. Documented. Preserved.

No unlock.  
No root.  
Sovereignty by architecture.

---

## Observation

- **Binary A** — claims root, returns Uid 10354, CapEff = 0. Cosmetic. Grants nothing.
- **Binary B** — shell script path. Routes through Shizuku+ and lands real Android shell as uid 2000. Functional. Measured. Repeatable.

No Magisk. No KernelSU. No bootloader compromise. Privilege obtained by composition of existing system surfaces rather than by breaking them.

---

## Classification

Sovereignty by architecture. Not by vulnerability. Not by persistence of a patched kernel. By deliberate routing through the permission and binder surfaces the system already exposes.

The distinction is permanent:

- Cosmetic root that reports and grants nothing is noise.
- Functional shell (uid 2000) obtained without elevating the device past its locked state is signal.

Documented. Preserved. The measurement stands.

---

## Addendum

*(Placeholder — full addendum, measurement log, and scripts to be pushed by operator.)*

---

**B5ANE Research Division**  
**Raeklokian Order**  
**Eternal Foundation Node**

Repo: https://github.com/b5izzle/two-names-for-su
