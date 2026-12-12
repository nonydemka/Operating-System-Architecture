# Lab 3 -- Teardown, and the same machine from the command line

Pair: <Surname> + <Partner> · Date: 12.12.2026
Machine: the Canvas parts list (part 1) + host laptop (Windows 11) and the VM `osarch-ubuntu` (part 2)

Every fact in part 1 comes from the maker's own page or the maker's datasheet PDF,
linked under each part. Shops were not used.

## Part 1 -- Ten parts

### AMD Ryzen 5 7600

![AMD Ryzen 5 7600](evidence/photos/ryzen5-7600-amd.png)

*Picture: AMD's own render of an AM5 Ryzen processor (amd.com, Ryzen desktop page); the
7600 product page loads its photo by script and has no static image.*

**What it is:** desktop processor, 6 cores / 12 threads, 3.8 GHz base, up to 5.1 GHz
boost, 32 MB L3, 65 W TDP, with small built-in graphics (AMD Radeon, 2 cores).
**Connects to:** an **AM5** socket on a board with an A620, B650(E), X670(E), B840,
B850 or X870(E) chipset; DDR5 memory, 2 channels; 28 PCIe 5.0 lanes (24 usable).
**Limits:** **DDR5 only** (no DDR4 at all); official memory speed is **DDR5-5200**
with two single-rank modules, faster only through EXPO overclocking; at most 128 GB.
Boxed version ships with the **AMD Wraith Stealth** cooler.
[amd.com -- Ryzen 5 7600](https://www.amd.com/en/products/processors/desktops/ryzen/7000-series/amd-ryzen-5-7600.html)

### Intel Core i5-13400

![Intel Core i5-13400](evidence/photos/i5-13400.png)

**What it is:** 13th Gen desktop processor, 10 cores (6 Performance + 4 Efficient) /
16 threads, 2.5 GHz P-core base, up to 4.6 GHz turbo, 20 MB cache, 65 W base power
(up to 148 W turbo), built-in Intel UHD Graphics 730.
**Connects to:** an **LGA1700** socket;
DDR5-4800 **or** DDR4-3200, 2 channels.
**Limits:** memory speed is capped at DDR4-3200 / DDR5-4800 by the CPU's memory
controller; the "F" version (13400F) has no graphics -- this one has. Boxed version
ships with the **Intel Laminar RM1** cooler.
[intel.com -- Core i5-13400 specifications](https://www.intel.com/content/www/us/en/products/sku/230495/intel-core-i513400-processor-20m-cache-up-to-4-60-ghz/specifications.html)

### ASUS PRIME B650M-A

![ASUS PRIME B650M-A](evidence/photos/asus-b650m-a.png)

**What it is:** micro-ATX motherboard (24.4 x 24.4 cm), **AM5** socket, AMD **B650** chipset.
**Connects to:** Ryzen 7000/8000/9000 processors up to 170 W; **4 x DDR5** DIMM slots,
dual channel, 4800-5600 (OC) MT/s, EXPO; 2 x M.2 (M.2_1 PCIe 5.0 x4 with a Ryzen 7000,
M.2_2 PCIe 4.0 x4); 4 x SATA 6 Gb/s; 1 x PCIe 4.0 x16 + 2 x PCIe 4.0 x16 (x1 mode);
DisplayPort, HDMI and VGA outputs for the CPU's graphics.
**Limits:** DDR5 only; micro-ATX means only 3 expansion slots; the graphics outputs
work only with a CPU that has graphics.
[asus.com -- PRIME B650M-A tech specs](https://www.asus.com/motherboards-components/motherboards/prime/prime-b650m-a/techspec/)

### MSI PRO B760M-A WIFI DDR4

![MSI PRO B760M-A WIFI DDR4](evidence/photos/msi-b760m-a-wifi-ddr4.png)

**What it is:** micro-ATX motherboard, **LGA 1700** socket, Intel **B760** chipset,
Wi-Fi 6E + 2.5G LAN.
**Connects to:** Intel Core 12th / 13th / 14th Gen; **4 x DDR4** DIMM slots, dual
channel, up to 5333+ MHz (OC); 2 x M.2 Gen4 x4; 4 x SATA 6 Gb/s; 2 x PCIe 4.0 x16
+ 1 x PCIe 3.0 x1.
**Limits:** the **"DDR4" in the name is the point** -- it takes DDR4 only, the DDR5
module in this list does not fit it.
[msi.com -- PRO B760M-A WIFI DDR4](https://www.msi.com/Motherboard/PRO-B760M-A-WIFI-DDR4/Specification) ·
[MSI datasheet PDF](https://storage-asset.msi.com/datasheet/mb/global/PRO-B760M-A-WIFI-DDR4.pdf)

### Kingston FURY Beast DDR5-5600, 16 GB (KF556C40BB-16)

![Kingston FURY Beast DDR5](evidence/photos/kingston-fury-beast-ddr5.png)

**What it is:** one 16 GB **DDR5** memory module, 288-pin DIMM, single rank (1Rx8),
5600 MT/s CL40 at 1.25 V via an Intel XMP 3.0 profile.
**Connects to:** a DDR5 DIMM slot on a desktop board (here: ASUS B650M-A).
**Limits:** without a profile it runs at the **JEDEC default DDR5-4800 CL40 at 1.1 V**;
this part number carries XMP, not EXPO; **one module = one channel**, so half the
bandwidth the dual-channel boards could use. DDR5 notch -- it physically will not go
into a DDR4 slot.
[kingston.com -- FURY Beast DDR5](https://www.kingston.com/en/memory/gaming/kingston-fury-beast-ddr5-memory) ·
[datasheet KF556C40BB-16](https://www.kingston.com/datasheets/KF556C40BB-16.pdf)

### Crucial DDR4-3200, 16 GB DIMM (CT16G4DFRA32A)

![Crucial DDR4-3200](evidence/photos/crucial-ddr4-3200.png)

**What it is:** one 16 GB **DDR4** unbuffered DIMM (UDIMM), 3200 MT/s (PC4-25600),
CL22-22-22 at 1.2 V.
**Connects to:** a DDR4 DIMM slot on a desktop board (here: MSI B760M-A WIFI DDR4).
**Limits:** DDR4 only; one module = single channel; 3200 is also exactly the i5-13400's
DDR4 maximum, so it runs at full speed without any profile.
[crucial.com -- CT16G4DFRA32A](https://www.crucial.com/memory/ddr4/ct16g4dfra32a)

### Samsung 990 PRO 1 TB (MZ-V9P1T0)

![Samsung 990 PRO](evidence/photos/samsung-990-pro.png)

**What it is:** NVMe SSD, **PCIe 4.0 x4**, NVMe 2.0, M.2 2280, V-NAND TLC with 1 GB
LPDDR4 cache; up to 7,450 MB/s read / 6,900 MB/s write; 600 TBW, 5-year warranty.
**Connects to:** an **M.2 (Key M) slot** that carries PCIe -- both boards have them.
**Limits:** the drive itself is PCIe 4.0, so the ASUS PCIe 5.0 slot gives it nothing
extra; in a PCIe 3.0 slot it falls back to 3.0 speed.
[samsung.com -- 990 PRO 1TB](https://www.samsung.com/us/business/memory-storage/nvme-ssd/990-pro-pcie-4-0-nvme-ssd-1tb-sku-mz-v9p1t0b-am/) ·
[990 PRO datasheet](https://download.semiconductor.samsung.com/resources/data-sheet/Samsung_NVMe_SSD_990_PRO_Datasheet_Rev.1.0_10129514072296.pdf)

### Samsung 870 EVO 1 TB (MZ-77E1T0)

![Samsung 870 EVO](evidence/photos/samsung-870-evo.png)

**What it is:** 2.5-inch **SATA** SSD, up to 560 MB/s read / 530 MB/s write.
**Connects to:** a SATA 6 Gb/s port on the board (data cable) **and** a SATA power
connector from the power supply -- two cables, unlike M.2.
**Limits:** the **SATA bus** -- about 550 MB/s at most, more than ten times slower
than the 990 PRO in sequential reads.
[samsung.com -- 870 EVO 1TB](https://www.samsung.com/us/memory-storage/sata-ssd/870-evo-sata-2-5-ssd-1tb-sku-mz-77e1t0b-am/)

### Corsair RM750e (CP-9020262)

![Corsair RM750e](evidence/photos/corsair-rm750e.png)

**What it is:** **750 W** continuous ATX power supply, 80 PLUS Gold, ATX 3.1 / PCIe 5.1,
fully modular, 140 x 150 x 86 mm, 7-year warranty.
**Connects to:** the board's 24-pin ATX and the CPU's 8-pin EPS (4+4) connector; PCIe
6+2-pin and one 12V-2x6 cable for a graphics card; SATA power for the 870 EVO.
**Limits:** total watts -- 750 W is far more than either build needs (65 W CPU, no
graphics card), but there is **only one** for two computers.
[corsair.com -- RM750e](https://www.corsair.com/us/en/p/psu/cp-9020262-na/rme-series-rm750e-fully-modular-low-noise-atx-power-supply-cp-9020262-na)

### The stock cooler -- which processor ships with one?

![AMD Wraith Stealth](evidence/photos/amd-wraith-stealth.png)

*Picture: amd.com, [Ryzen processor cooling solutions](https://www.amd.com/en/products/processors/ecosystem/cpu-cooler-solutions.html).*

**Answer: both, in the boxed versions** -- the Ryzen 5 7600 with the **AMD Wraith
Stealth** (amd.com, "Thermal Solution (PIB)") and the i5-13400 with the **Intel Laminar
RM1** (intel.com support article). Tray versions come without one.
**Connects to:** the processor's socket and the board's 4-pin CPU_FAN header; each
cooler's mounting is made for its own socket family (the RM1 is an LGA1700 cooler).
**Limits:** how much heat it can remove -- both are made for 65 W processors (Intel
gives the RM1 as up to 65 W), which is exactly what these CPUs are; enough at stock,
not for sustained turbo or overclocking.
[amd.com -- Ryzen 5 7600 (Thermal Solution)](https://www.amd.com/en/products/processors/desktops/ryzen/7000-series/amd-ryzen-5-7600.html) ·
[intel.com -- Laminar RM1 specifications](https://www.intel.com/content/www/us/en/support/articles/000089190/processors/intel-core-processors.html)

### The two motherboards side by side

| | ASUS PRIME B650M-A | MSI PRO B760M-A WIFI DDR4 |
|---|---|---|
| Socket | AM5 | LGA 1700 |
| Chipset | AMD B650 | Intel B760 |
| Memory | 4 x **DDR5** DIMM, dual channel, 4800-5600 (OC) | 4 x **DDR4** DIMM, dual channel, up to 5333+ (OC) |
| M.2 | 2: M.2_1 PCIe 5.0 x4 (Ryzen 7000), M.2_2 PCIe 4.0 x4 | 2 x M.2 Gen4 x4 |
| SATA | 4 x 6 Gb/s | 4 x 6 Gb/s |
| CPUs accepted | Ryzen 7000 / 8000 / 9000 (CPU support list on asus.com) | Core 12th / 13th / 14th Gen |
| BIOS update needed? | ASUS lists Ryzen 7000 as supported; a Ryzen 5 7600 (Jan 2023) on an early-BIOS board may need an update -- the latest is 4004 (21.09.2026) | the MSI datasheet lists 12th / 13th / 14th Gen; no BIOS note for 13th Gen on it |

## Two builds

The deciding facts: **socket** (AM5 vs LGA1700) splits the processors, **memory type**
(DDR5 vs DDR4) splits the modules, and both matches point the same way.

### Build 1 -- AMD

| Part | Model | Why it fits here |
|---|---|---|
| Processor | AMD Ryzen 5 7600 | AM5 -- the only AM5 board in the list is the ASUS |
| Motherboard | ASUS PRIME B650M-A | AM5 + B650, which AMD lists among the 7600's chipsets |
| Memory | Kingston FURY Beast DDR5-5600 16 GB | the ASUS takes DDR5 only; the 7600 is DDR5 only |
| SSD | Samsung 990 PRO 1 TB | M.2_1 slot, PCIe 4.0 x4 drive in a 5.0 slot -- full drive speed |
| Cooler | AMD Wraith Stealth (boxed with the 7600) | made for this CPU; 65 W CPU, 65 W class cooler |
| Power | Corsair RM750e | 24-pin + EPS 8-pin; 750 W is plenty for a 65 W CPU without a graphics card |
| Graphics | the 7600's built-in Radeon | the board has DP / HDMI / VGA for it |

### Build 2 -- Intel

| Part | Model | Why it fits here |
|---|---|---|
| Processor | Intel Core i5-13400 | LGA1700 -- the MSI board |
| Motherboard | MSI PRO B760M-A WIFI DDR4 | LGA1700 + B760, supports 13th Gen |
| Memory | Crucial DDR4-3200 16 GB | the MSI takes DDR4 only; 3200 is the 13400's DDR4 maximum |
| SSD | Samsung 870 EVO 1 TB | SATA port + SATA power; it is the SSD left after Build 1 |
| Cooler | Intel Laminar RM1 (boxed with the 13400) | LGA1700 cooler, rated for 65 W |
| Power | **missing** -- see below | |
| Graphics | the 13400's UHD Graphics 730 | not the "F" model, so it has graphics; the board has HDMI / DP |

### What each build still needs

- **Build 2 has no power supply.** The list has one RM750e. Build 2 needs a second
  ATX supply with a 24-pin and an 8-pin EPS connector (and SATA power for the 870 EVO);
  a few hundred watts is enough without a graphics card.
- **Both:** a case (micro-ATX or larger), and an operating system.
- **Both run memory in single channel** -- one module each. A second identical module
  per build would double memory bandwidth (all boards and CPUs here are dual channel).
- **Build 1:** set the memory speed in the BIOS. The Kingston module boots at
  DDR5-4800 (JEDEC); its 5600 profile is XMP, and AMD's official limit is DDR5-5200.
- **Build 1, maybe:** a BIOS update, if the board's BIOS predates the Ryzen 5 7600 --
  ASUS offers USB BIOS FlashBack for this board (file renamed to `PB650MA.CAP`).
- **What does *not* swap:** the DDR5 module cannot go into the MSI board, the 13400
  cannot go into the ASUS board. The SSDs *could* swap (the MSI board has M.2 too, and
  both boards have SATA), but the 990 PRO is the better use of the ASUS PCIe 5.0 slot.

## Part 2 -- Same facts, three operating systems

Windows = the host laptop itself (Windows 11); Linux = Ubuntu Server 24.04 in the VM
`osarch-ubuntu` on the same laptop, over SSH. No Mac was available, so the macOS
column has the commands from the guide, not tested.

| Fact | Windows (PowerShell) | Linux | macOS |
|---|---|---|---|
| CPU model | `Get-CimInstance Win32_Processor` → AMD Ryzen 9 5900HX with Radeon Graphics | `lscpu` → AMD Ryzen 9 5900HX with Radeon Graphics | `sysctl -n machdep.cpu.brand_string` |
| Cores / threads | `NumberOfCores` / `NumberOfLogicalProcessors` → 8 / 16 | `lscpu` → 2 / 2, `Hypervisor vendor: KVM` | `sysctl hw.physicalcpu hw.logicalcpu` |
| Total memory | `Win32_ComputerSystem` → 15.34 GiB | `free -h` → 1.9 Gi | `sysctl -n hw.memsize` |
| Memory modules and speed | `Win32_PhysicalMemory` → 2 x 8 GiB Micron, DDR4, 3200 MT/s | `sudo dmidecode -t memory` → **nothing** (header only) | `system_profiler SPMemoryDataType` |
| Disk model and type | `Get-PhysicalDisk` → SAMSUNG MZVLB1T0HBLR (SSD, NVMe) + PCIe-4 SSD 512GB (SSD, NVMe) | `lsblk -d -o NAME,MODEL,ROTA,TRAN,SIZE` → `VBOX HARDDISK`, SATA, `ROTA 0` | `diskutil info disk0` |
| Free space | `Get-Volume C` → 294.1 of 952.8 GB | `df -h /` → 5.0G of 11G | `df -h /` |
| Architecture | `$env:PROCESSOR_ARCHITECTURE` → AMD64 | `uname -m` → x86_64 | `uname -m` |

The same processor is "AMD64" to Windows and "x86_64" to Linux -- two names for one
instruction set. Inside the VM the commands describe **the hypervisor, not the
hardware**: 2 vCPUs instead of 16 threads, "VBOX HARDDISK" on a SATA bus instead of two
NVMe drives, a KVM hypervisor signature although it is VirtualBox, and no memory
modules at all, because VirtualBox publishes no SMBIOS memory tables. Only the CPU model
name passes through.

### More detail: the physical laptop vs the VM

| Fact | Windows, physical laptop | Ubuntu in the VM (same laptop) | Why they differ |
|---|---|---|---|
| Machine | HP OMEN by HP Laptop 16-c0xxx, board HP 8902 | `innotek GmbH` / `VirtualBox` | the guest sees the board VirtualBox emulates |
| L3 cache | 16 MiB | "32 MiB (2 instances)" | each vCPU reports the full L3 as its own and `lscpu` adds them up -- wrong inside the VM |
| Virtualization | `VirtualizationFirmwareEnabled True` | no `svm` flag, only `hypervisor` | no nested virtualization offered |
| Firmware | UEFI, AMI F.26 | UEFI, `innotek GmbH`, "VirtualBox", 12/01/2006 | the VM's own EFI with a fixed old date |
| Graphics / NIC | AMD Radeon (iGPU) + Radeon RX 6600M | VMware SVGA II, Intel 82540EM | emulated devices chosen for driver support |

## What did not work the first time

**Most makers' pages refused a script.** Fetching the spec pages from the command line
worked for AMD, ASUS, Crucial, Samsung and Corsair, but Intel, MSI and Kingston answered
`403 Forbidden` (Kingston with a "Just a moment..." bot check), and two Samsung / Intel
links from search engines were dead (404, or a redirect to a different SKU -- SKU
230494 is now the i5-13600KF; the i5-13400 is 230495). The facts came from the makers'
datasheet PDFs instead (MSI, Kingston, Samsung), which are plain files. The photos had
to be saved from the pages in a normal browser. The first Ryzen 5 7600 picture turned out
to come from a shop and carried its watermark -- against "use the maker, not a shop" -- so
it was replaced with AMD's own image.

**The ASUS CPU support list is not in the page source.** The tech-spec page says
"refer to www.asus.com for CPU support list"; that list is loaded by script, so the
exact first BIOS for the Ryzen 5 7600 is not quoted here -- only that the board
supports the Ryzen 7000 series and the current BIOS version.

**`sudo dmidecode` failed over SSH.** The first collection printed
`sudo: unable to run /dev/shm/.ap: No such file or directory` for every `dmidecode`
line: systemd-logind empties a user's `/dev/shm` when their last session closes, so the
password helper from Lab 4 was gone. Recollected with the helper created inside each
command.

**Memory modules are empty in the VM.** A filtered `dmidecode -t memory | grep ...`
returned nothing, which looked like a broken grep; the raw output shows the real
reason -- it stops after `SMBIOS 2.5 present.`

## Evidence

- [evidence/photos/](evidence/photos/) -- one photo per part from its maker's page
- [evidence/windows-specs.txt](evidence/windows-specs.txt) -- Windows 11 on the laptop, each command above its output (UTF-8)
- [evidence/linux-specs.txt](evidence/linux-specs.txt) -- Ubuntu in the VM, each command above its output
- macos-specs.txt -- not made: no Mac in the pair
