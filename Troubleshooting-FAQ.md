# Troubleshooting FAQ

Short answers to problems people run into after the CRT Script is installed. Each entry says what you see, why it happens, and what to do. If your problem is not here, ask in the community with the exact symptom.

---

## Why don't I see my CRT Tools?

CRT Tools should appear as its own system in EmulationStation after the CRT Script finishes. If it is missing, the most common cause is a second drive that was merged into Batocera and then removed.

### I used a second drive, then removed it

**What you see:** You used a second drive with Batocera, then removed it. After the next boot, CRT Tools is gone from EmulationStation. Kodi and Steam entries in Ports may be gone too. The default systems (Mega Drive, Super NES, PC Engine and so on) still show up, so it looks like only your own files were lost.

**Why it happens:** When you merge a second drive in Batocera, `/userdata/roms` becomes a merged view (mergerfs, called the roms-pool) of the internal drive and the external drive. At boot, Batocera only mounts that pool if it detects the drive again. If the drive is gone and the PC was powered off, the pool never mounts. Batocera then shows only its stock content. Everything added after the image, including CRT Tools, is still on your internal drive. It is just hidden until the pool is mounted again.

**Your files are not deleted.** They are on the internal drive in `/userdata/.roms_base`.

**How to avoid it:**

- Eject the drive from EmulationStation before you shut down or reboot, or
- leave the drive plugged in whenever the PC is powered off.

**What is safe:**

| Action | Result |
|---|---|
| Eject the drive from EmulationStation, then keep running | Safe. CRT Tools stays. |
| Pull the drive while the PC is on | Safe. CRT Tools stays. |
| Shut down with the drive merged, remove it, then power on | CRT Tools is hidden until the drive is back. |

**If it already happened:** Plug the drive back in and reboot. The pool mounts again and everything returns.

---

## Related pages

- [CRT Tools Guide](CRT-Tools-Guide)
- [Backup and Restore to Factory HD Mode](Backup-and-Restore-to-Factory-HD-Mode)
