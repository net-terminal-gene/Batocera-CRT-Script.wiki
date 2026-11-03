# ❌ Sea Islands (GCN 2.x / DCE 8.x) — Unsupported Interlace on `amdgpu`

These discrete GPUs (and related FirePro/APU variants) are **Sea Islands / GCN 2.x** with **DCE 8.0/8.1** display engines. Under the **`amdgpu`** kernel driver, **interlaced video modes are not exposed and fail to activate**.  
For CRT users, the practical workaround is to **force the legacy `radeon` driver**.

> TL;DR — **Before installing the Batocera CRT Script, set `amdgpu=false` so `radeon` loads.** Details below.

---

## Known Unsupported Chips and Products (dGPUs)

> These are the dGPUs you should treat as **Sea Islands / GCN 2.x / DCE 8.x** and therefore **exclude** from `amdgpu` if you need interlace.

- **Bonaire / Tobago** — Radeon **HD 7790**, **HD 8770 (OEM)**, **R7 260**, **R7 260X**, **R9 260 (OEM)**, **R7 360**, **R7 360 896SP**, **R7 360E**, **R9 360 (OEM)**, **RX 455 (OEM)**
- **Hawaii / Grenada / Vesuvius** — Radeon **R9 290**, **R9 290X**, **R9 290X2** *(TPU/AIB oddball)*, **R9 295X2**, **R9 390**, **R9 390X**, **R9 390 X2**

### FirePro (Sea Islands variants on Bonaire/Hawaii)
- **FirePro W4300** (Bonaire)
- **FirePro W5100** (Bonaire)
- **FirePro W8100** (Hawaii)
- **FirePro W9100** (Hawaii)
- **FirePro S9100** (Hawaii)
- **FirePro S9150** (Hawaii)
- **FirePro S9170** (Hawaii)

### APU-class (same DCE 8.x behavior; listed here for completeness)
- **Kabini / Beema / Mullins / Kaveri / Godavari** (use `radeon` if you need interlace)

> ℹ️ **Not Sea Islands:** *FirePro S9000* is **Tahiti (GCN 1.0 / DCE 6.x)**, so it does **not** belong in this Sea Islands bucket.

---

## Why `radeon` instead of `amdgpu`?
- Sea Islands’ **DCE 8.x** path in `amdgpu` **doesn’t** support interlaced modes at all.
- The older **`radeon`** driver **does** support interlaced modes.
- Trade-off: `radeon` means **no Vulkan (RADV)**; most emulators and RetroArch cores run fine on OpenGL.

---

## ✅ Required Pre-Step (before installing or re-installing the Batocera CRT Script)

You must switch the driver **before** running the installer.

### Option A — Easiest on a fresh image (edit before first boot) **Recommended**

Write the Batocera image to a USB stick or SSD.

Open the BOOT partition on your Windows/macOS/Linux PC.

Edit batocera-boot.conf and change:
```
amdgpu=true
```
to:
```
amdgpu=false
```

Save and safely eject. 

Boot Batocera on the target machine and run the Batocera CRT Script installer.


### Option B — Change on a running Batocera (live system) **Not Recommended** - **One-liner (no editor)**

`sed -i 's/^amdgpu=.*/amdgpu=false/' /boot/batocera-boot.conf && batocera-save-overlay && reboot`

After the system comes back up, run the Batocera CRT Script installer again.

### Option C — Change on a running Batocera (live system) **Not Recommended** - **Manual**

* Make /boot writable
```
mount -o remount,rw /boot
```
* Edit the config
```
nano /boot/batocera-boot.conf
```
* Find:
```
amdgpu=true
```
* Change to:
```
amdgpu=false
```
* Save & exit (Ctrl+O, Enter, Ctrl+X)

* Persist and reboot
```
batocera-save-overlay
reboot
```

After the system comes back up, run the Batocera CRT Script installer again.

