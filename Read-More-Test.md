Welcome to the Spoon-Knife wiki!

<h1> heading </h1>

<details> 
<summary>Error logs</summary>
<div>
<pre>
```
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Linux version 3.0.101-0.47.106.59-default (geeko@buildhost) (gcc version 4.3.4 [gcc-4_3-branch revision 152973] (SUSE Linux) ) #1 SMP Wed Jan 23 09:00:24 UTC 2019 (624897e)
[    0.000000] Command line: root=UUID=0d8e66e5-cb3d-47cc-88d9-3c3187338034 showopts splash=verbose ignore_loglevel console=ttyS0,115200n8 rd_NO_LVMC
```
</div> 
</details>




Error log:

- <details><summary>Example</summary>
  <div>
  <pre>   
```
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Linux version 3.0.101-0.47.106.59-default (geeko@buildhost) (gcc version 4.3.4 [gcc-4_3-branch revision 152973] (SUSE Linux) ) #1 SMP Wed Jan 23 09:00:24 UTC 2019 (624897e)
[    0.000000] Command line: root=UUID=0d8e66e5-cb3d-47cc-88d9-3c3187338034 showopts splash=verbose ignore_loglevel console=ttyS0,115200n8 rd_NO_LVMCONF
[    0.000000] x86/fpu: Using 'eager' FPU context switches.
[    0.000000] BIOS-provided physical RAM map:
[    0.000000]  BIOS-e820: 0000000000000000 - 000000000009e000 (usable)
[    0.000000]  BIOS-e820: 000000000009e000 - 00000000000a0000 (reserved)
[    0.000000]  BIOS-e820: 00000000000e0000 - 0000000000100000 (reserved)
[    0.000000]  BIOS-e820: 0000000000100000 - 0000000040000000 (usable)
[    0.000000]  BIOS-e820: 00000000fc000000 - 0000000100000000 (reserved)
[    0.000000] debug: ignoring loglevel setting.
[    0.000000] NX (Execute Disable) protection: active
[    0.000000] DMI 2.7 present.
[    0.000000] DMI: Xen HVM domU, BIOS 4.2.amazon 08/24/2006
[    0.000000] Kernel/User page tables isolation: enabled
[    0.000000] e820 update range: 0000000000000000 - 0000000000010000 (usable) ==> (reserved)
[    0.000000] e820 remove range: 00000000000a0000 - 0000000000100000 (usable)
[    0.000000] No AGP bridge found
[    0.000000] last_pfn = 0x40000 max_arch_pfn = 0x400000000
[    0.000000] MTRR default type: write-back
[    0.000000] MTRR fixed ranges enabled:
[    0.000000]   00000-9FFFF write-back
[    0.000000]   A0000-BFFFF write-combining
[    0.000000]   C0000-FFFFF write-back
[    0.000000] MTRR variable ranges enabled:
[    0.000000]   0 base 0000F0000000 mask 3FFFF8000000 uncachable
[    0.000000]   1 base 0000F8000000 mask 3FFFFC000000 uncachable
[    0.000000]   2 disabled
[    0.000000]   3 disabled
[    0.000000]   4 disabled
[    0.000000]   5 disabled
[    0.000000]   6 disabled
[    0.000000]   7 disabled
[    0.000000] x86 PAT enabled: cpu 0, old 0x7040600070406, new 0x7010600070106
[    0.000000] found SMP MP-table at [ffff8800000fbc50] fbc50
[    0.000000] initial memory mapped : 0 - 20000000
[    0.000000] Base memory trampoline at [ffff880000099000] 99000 size 20480
[    0.000000] init_memory_mapping: 0000000000000000-0000000040000000
[    0.000000]  0000000000 - 0040000000 page 2M
[    0.000000] kernel direct mapping tables up to 0x3fffffff @ [mem 0x1fffe000-0x1fffffff]
[    0.000000] nmi ring buffer: 262144
[    0.000000] RAMDISK: 378d3000 - 37ff0000
[    0.000000] ACPI: RSDP 00000000000ea020 00024 (v02    Xen)
[    0.000000] ACPI: XSDT 00000000fc00e2a0 00054 (v01    Xen      HVM 00000000 HVML 00000000)
[    0.000000] ACPI: FACP 00000000fc00df60 000F4 (v04    Xen      HVM 00000000 HVML 00000000)
[    0.000000] ACPI: DSDT 00000000fc0021c0 0BD19 (v02    Xen      HVM 00000000 INTL 20090123)
[    0.000000] ACPI: FACS 00000000fc002180 00040
[    0.000000] ACPI: APIC 00000000fc00e060 000D8 (v02    Xen      HVM 00000000 HVML 00000000)
[    0.000000] ACPI: HPET 00000000fc00e1b0 00038 (v01    Xen      HVM 00000000 HVML 00000000)
[    0.000000] ACPI: WAET 00000000fc00e1f0 00028 (v01    Xen      HVM 00000000 HVML 00000000)
[    0.000000] ACPI: SSDT 00000000fc00e220 00031 (v02    Xen      HVM 00000000 INTL 20090123)
[    0.000000] ACPI: SSDT 00000000fc00e260 00033 (v02    Xen      HVM 00000000 INTL 20090123)
[    0.000000] ACPI: Local APIC address 0xfee00000
[    0.000000] No NUMA configuration found
[    0.000000] Faking a node at 0000000000000000-0000000040000000
[    0.000000] Initmem setup node 0 0000000000000000-0000000040000000
[    0.000000]   NODE_DATA [000000003ff99000 - 000000003ffbffff]
[    0.000000]  [ffffea0000000000-ffffea0000dfffff] PMD -> [ffff88003e600000-ffff88003f3fffff] on node 0
[    0.000000] Zone PFN ranges:
[    0.000000]   DMA      0x00000010 -> 0x00001000
[    0.000000]   DMA32    0x00001000 -> 0x00100000
[    0.000000]   Normal   empty
[    0.000000] Movable zone start PFN for each node
[    0.000000] early_node_map[2] active PFN ranges
[    0.000000]     0: 0x00000010 -> 0x0000009e
[    0.000000]     0: 0x00000100 -> 0x00040000
[    0.000000] On node 0 totalpages: 262030
[    0.000000]   DMA zone: 56 pages used for memmap
[    0.000000]   DMA zone: 5 pages reserved
[    0.000000]   DMA zone: 3921 pages, LIFO batch:0
[    0.000000]   DMA32 zone: 3528 pages used for memmap
[    0.000000]   DMA32 zone: 254520 pages, LIFO batch:31
[    0.000000] ACPI: PM-Timer IO Port: 0xb008
[    0.000000] ACPI: Local APIC address 0xfee00000
[    0.000000] ACPI: LAPIC (acpi_id[0x00] lapic_id[0x00] enabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x01] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x02] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x03] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x04] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x05] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x06] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x07] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x08] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x09] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x0a] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x0b] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x0c] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x0d] lapic_id[0x00] disabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x0e] lapic_id[0x00] disabled)
[    0.000000] ACPI: IOAPIC (id[0x01] address[0xfec00000] gsi_base[0])
[    0.000000] IOAPIC[0]: apic_id 1, version 17, address 0xfec00000, GSI 0-47
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 5 global_irq 5 low level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 10 global_irq 10 low level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 11 global_irq 11 low level)
[    0.000000] ACPI: IRQ0 used by override.
[    0.000000] ACPI: IRQ2 used by override.
[    0.000000] ACPI: IRQ5 used by override.
[    0.000000] ACPI: IRQ9 used by override.
[    0.000000] ACPI: IRQ10 used by override.
[    0.000000] ACPI: IRQ11 used by override.
[    0.000000] Using ACPI (MADT) for SMP configuration information
[    0.000000] ACPI: HPET id: 0x8086a201 base: 0xfed00000
[    0.000000] SMP: Allowing 15 CPUs, 14 hotplug CPUs
[    0.000000] nr_irqs_gsi: 64
[    0.000000] PM: Registered nosave memory: 000000000009e000 - 00000000000a0000
[    0.000000] PM: Registered nosave memory: 00000000000a0000 - 00000000000e0000
[    0.000000] PM: Registered nosave memory: 00000000000e0000 - 0000000000100000
[    0.000000] Allocating PCI resources starting at 40000000 (gap: 40000000:bc000000)
[    0.000000] Booting paravirtualized kernel on bare hardware
[    0.000000] setup_percpu: NR_CPUS:4096 nr_cpumask_bits:15 nr_cpu_ids:15 nr_node_ids:1
[    0.000000] PERCPU: Embedded 28 pages/cpu @ffff88003fc00000 s82560 r8192 d23936 u131072
[    0.000000] pcpu-alloc: s82560 r8192 d23936 u131072 alloc=1*2097152
[    0.000000] pcpu-alloc: [0] 00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 --
[    0.000000] Built 1 zonelists in Node order, mobility grouping on.  Total pages: 258441
[    0.000000] Policy zone: DMA32
[    0.000000] Kernel command line: root=UUID=0d8e66e5-cb3d-47cc-88d9-3c3187338034 showopts splash=verbose ignore_loglevel console=ttyS0,115200n8 rd_NO_LVMCONF
[    0.000000] bootsplash: verbose mode.
[    0.000000] PID hash table entries: 4096 (order: 3, 32768 bytes)
[    0.000000] xsave/xrstor: enabled xstate_bv 0x7, cntxt size 0x340
[    0.000000] Checking aperture...
[    0.000000] No AGP bridge found
[    0.000000] Memory: 1007784k/1048576k available (4601k kernel code, 456k absent, 40336k reserved, 7555k data, 1392k init)
[    0.000000] Hierarchical RCU implementation.
[    0.000000] NR_IRQS:262400 nr_irqs:1208 16
[    0.000000] Console: colour VGA+ 80x25
[    0.000000] console [ttyS0] enabled
[    0.000000] allocated 8388608 bytes of page_cgroup
[    0.000000] please try 'cgroup_disable=memory' option if you don't want memory cgroups
[    0.000000] hpet clockevent registered
[    0.000000] Fast TSC calibration using PIT
[    0.000000] Detected 2400.112 MHz processor.
[    0.028007] Calibrating delay loop (skipped), value calculated using timer frequency.. 4800.22 BogoMIPS (lpj=9600448)
[    0.033844] pid_max: default: 32768 minimum: 301
[    0.036207] kdb version 4.4 by Keith Owens, Scott Lurndal. Copyright SGI, All Rights Reserved
kdb_cmd[0]: defcmd archkdb "" "First line arch debugging"
kdb_cmd[8]: defcmd archkdbcpu "" "archkdb with only tasks on cpus"
kdb_cmd[15]: defcmd archkdbshort "" "archkdb with less detailed backtrace"
kdb_cmd[22]: defcmd archkdbcommon "" "Common arch debugging"
[    0.056156] Security Framework initialized
[    0.060023] AppArmor: AppArmor initialized
[    0.062713] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes)
[    0.068165] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes)
[    0.072107] Mount-cache hash table entries: 256
[    0.076131] Initializing cgroup subsys cpuacct
[    0.080012] Initializing cgroup subsys memory
[    0.082635] Initializing cgroup subsys devices
[    0.084010] Initializing cgroup subsys freezer
[    0.088008] Initializing cgroup subsys net_cls
[    0.092007] Initializing cgroup subsys blkio
[    0.094620] Initializing cgroup subsys perf_event
[    0.108884] mce: CPU supports 2 MCE banks
[    0.112037] Spectre V2 mitigation: Mitigation: Full generic retpoline
[    0.116009] Spectre V2 mitigation: Spectre v2 / SpectreRSB mitigation: Filling RSB on context switch
[    0.124010] Spectre V2 mitigation: Retpolines enabled, force-disabling IBRS due to !SKL-era core
[    0.128016] Speculative Store Bypass: Vulnerable
[    0.136154] SMP alternatives: switching to UP code
[    0.146426] ACPI: Core revision 20110413
[    0.154836] Enabling x2apic
[    0.156009] Enabled x2apic
[    0.156016] Switched APIC routing to physical x2apic.
[    0.164371] ..TIMER: vector=0x30 apic1=0 pin1=2 apic2=0 pin2=0
[    0.208914] CPU0: Intel(R) Xeon(R) CPU E5-2676 v3 @ 2.40GHz stepping 02
[    0.216012] Performance Events: unsupported p6 CPU model 63 no PMU driver, software events only.
[    0.216012] NMI watchdog disabled (cpu0): hardware events not enabled
[    0.220032] Brought up 1 CPUs
[    0.223489] Total of 1 processors activated (4800.22 BogoMIPS).
[    0.228452] devtmpfs: initialized
[    0.233006] print_constraints: dummy:
[    0.236039] Time: 12:02:39  Date: 04/14/20
[    0.238374] NET: Registered protocol family 16
[    0.240145] ACPI: bus type pci registered
[    0.244476] PCI: Using configuration type 1 for base access
[    0.248552] bio: create slab <bio-0> at 0
[    0.253528] ACPI: EC: Look up EC in DSDT
[    0.260230] ACPI: Interpreter enabled
[    0.263060] ACPI: (supports S0 S3 S4 S5)
[    0.265495] ACPI: Using IOAPIC for interrupt routing
[    0.337425] ACPI: No dock devices found.
[    0.340026] PCI: Ignoring host bridge windows from ACPI; if necessary, use "pci=use_crs" and report a bug
[    0.344173] ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
[    0.352302] pci_root PNP0A03:00: host bridge window [io  0x0000-0x0cf7] (ignored)
[    0.356026] pci_root PNP0A03:00: host bridge window [io  0x0d00-0xffff] (ignored)
[    0.364025] pci_root PNP0A03:00: host bridge window [mem 0x000a0000-0x000bffff] (ignored)
[    0.372026] pci_root PNP0A03:00: host bridge window [mem 0xf0000000-0xfbffffff] (ignored)
[    0.380232] pci 0000:00:00.0: [8086:1237] type 0 class 0x000600
[    0.385847] pci 0000:00:01.0: [8086:7000] type 0 class 0x000601
[    0.395070] pci 0000:00:01.1: [8086:7010] type 0 class 0x000101
[    0.401296] pci 0000:00:01.1: reg 20: [io  0xc100-0xc10f]
[    0.405525] pci 0000:00:01.3: [8086:7113] type 0 class 0x000680
[    0.408065] * Found PM-Timer Bug on the chipset. Due to workarounds for a bug,
[    0.408067] * this clock source is slow. Consider trying other clock sources
[    0.417825] pci 0000:00:01.3: quirk: [io  0xb000-0xb03f] claimed by PIIX4 ACPI
[    0.420813] pci 0000:00:02.0: [1013:00b8] type 0 class 0x000300
[    0.424357] pci 0000:00:02.0: reg 10: [mem 0xf0000000-0xf1ffffff pref]
[    0.428277] pci 0000:00:02.0: reg 14: [mem 0xf3000000-0xf3000fff]
[    0.433708] pci 0000:00:03.0: [5853:0001] type 0 class 0x00ff80
[    0.436422] pci 0000:00:03.0: reg 10: [io  0xc000-0xc0ff]
[    0.440293] pci 0000:00:03.0: reg 14: [mem 0xf2000000-0xf2ffffff pref]
[    0.449191] ACPI: PCI Interrupt Routing Table [\_SB_.PCI0._PRT]
[    0.452405]  pci0000:00: Unable to request _OSC control (_OSC support mask: 0x1e)
[    0.638626] ACPI: PCI Interrupt Link [LNKA] (IRQs *5 10 11)
[    0.645212] ACPI: PCI Interrupt Link [LNKB] (IRQs 5 *10 11)
[    0.650119] ACPI: PCI Interrupt Link [LNKC] (IRQs 5 10 *11)
[    0.657997] ACPI: PCI Interrupt Link [LNKD] (IRQs *5 10 11)
[    0.664875] vgaarb: device added: PCI:0000:00:02.0,decodes=io+mem,owns=io+mem,locks=none
[    0.672049] vgaarb: loaded
[    0.676062] PCI: Using ACPI for IRQ routing
[    0.680045] PCI: pci_cache_line_size set to 64 bytes
[    0.684555] reserve RAM buffer: 000000000009e000 - 000000000009ffff
[    0.688149] NetLabel: Initializing
[    0.692046] NetLabel:  domain hash size = 128
[    0.696045] NetLabel:  protocols = UNLABELED CIPSOv4
[    0.700058] NetLabel:  unlabeled traffic allowed by default
[    0.704064] HPET: 3 timers in total, 0 timers will be used for per-cpu timer
[    0.708063] hpet0: at MMIO 0xfed00000, IRQs 2, 8, 0
[    0.713245] hpet0: 3 comparators, 64-bit 62.500000 MHz counter
[    0.724098] Switching to clocksource hpet
[    0.727415] AppArmor: AppArmor Filesystem Enabled
[    0.729432] pnp: PnP ACPI init
[    0.732147] ACPI: bus type pnp registered
[    0.734638] pnp 00:00: [mem 0x00000000-0x0009ffff]
[    0.737373] system 00:00: [mem 0x00000000-0x0009ffff] could not be reserved
[    0.741300] system 00:00: Plug and Play ACPI device, IDs PNP0c02 (active)
[    0.745804] pnp 00:01: [bus 00-ff]
[    0.747943] pnp 00:01: [io  0x0cf8-0x0cff]
[    0.750593] pnp 00:01: [io  0x0000-0x0cf7 window]
[    0.753497] pnp 00:01: [io  0x0d00-0xffff window]
[    0.756404] pnp 00:01: [mem 0x000a0000-0x000bffff window]
[    0.759588] pnp 00:01: [mem 0xf0000000-0xfbffffff window]
[    0.763268] pnp 00:01: [mem 0x00000000 window]
[    0.766191] pnp 00:01: Plug and Play ACPI device, IDs PNP0a03 (active)
[    0.769723] pnp 00:02: [mem 0xfed00000-0xfed003ff]
[    0.772199] pnp 00:02: Plug and Play ACPI device, IDs PNP0103 (active)
[    0.775650] pnp 00:03: [io  0x0010-0x001f]
[    0.777834] pnp 00:03: [io  0x0022-0x002d]
[    0.780228] pnp 00:03: [io  0x0030-0x003f]
[    0.782446] pnp 00:03: [io  0x0044-0x005f]
[    0.784774] pnp 00:03: [io  0x0062-0x0063]
[    0.786923] pnp 00:03: [io  0x0065-0x006f]
[    0.789200] pnp 00:03: [io  0x0072-0x007f]
[    0.791363] pnp 00:03: [io  0x0080]
[    0.793265] pnp 00:03: [io  0x0084-0x0086]
[    0.795473] pnp 00:03: [io  0x0088]
[    0.798446] pnp 00:03: [io  0x008c-0x008e]
[    0.802152] pnp 00:03: [io  0x0090-0x009f]
[    0.805063] pnp 00:03: [io  0x00a2-0x00bd]
[    0.807390] pnp 00:03: [io  0x00e0-0x00ef]
[    0.809502] pnp 00:03: [io  0x08a0-0x08a3]
[    0.811728] pnp 00:03: [io  0x0cc0-0x0ccf]
[    0.814561] pnp 00:03: [io  0x04d0-0x04d1]
[    0.816922] system 00:03: [io  0x08a0-0x08a3] has been reserved
[    0.819991] system 00:03: [io  0x0cc0-0x0ccf] has been reserved
[    0.823718] system 00:03: [io  0x04d0-0x04d1] has been reserved
[    0.828882] system 00:03: Plug and Play ACPI device, IDs PNP0c02 (active)
[    0.834164] pnp 00:04: [dma 4]
[    0.836247] pnp 00:04: [io  0x0000-0x000f]
[    0.839438] pnp 00:04: [io  0x0081-0x0083]
[    0.842310] pnp 00:04: [io  0x0087]
[    0.844748] pnp 00:04: [io  0x0089-0x008b]
[    0.847523] pnp 00:04: [io  0x008f]
[    0.850303] pnp 00:04: [io  0x00c0-0x00df]
[    0.853485] pnp 00:04: [io  0x0480-0x048f]
[    0.856616] pnp 00:04: Plug and Play ACPI device, IDs PNP0200 (active)
[    0.861368] pnp 00:05: [io  0x0070-0x0071]
[    0.864886] pnp 00:05: [irq 8]
[    0.867035] pnp 00:05: Plug and Play ACPI device, IDs PNP0b00 (active)
[    0.873363] pnp 00:06: [io  0x0061]
[    0.876582] pnp 00:06: Plug and Play ACPI device, IDs PNP0800 (active)
[    0.881959] pnp 00:07: [irq 12]
[    0.884245] pnp 00:07: Plug and Play ACPI device, IDs PNP0f13 (active)
[    0.889195] pnp 00:08: [io  0x0060]
[    0.893851] pnp 00:08: [io  0x0064]
[    0.896385] pnp 00:08: [irq 1]
[    0.898925] pnp 00:08: Plug and Play ACPI device, IDs PNP0303 PNP030b (active)
[    0.908110] pnp 00:09: [io  0x03f0-0x03f5]
[    0.914518] pnp 00:09: [io  0x03f7]
[    0.919116] pnp 00:09: [irq 6]
[    0.922012] pnp 00:09: [dma 2]
[    0.934375] pnp 00:09: Plug and Play ACPI device, IDs PNP0700 (active)
[    0.938985] pnp 00:0a: [io  0x03f8-0x03ff]
[    0.941542] pnp 00:0a: [irq 4]
[    0.943402] pnp 00:0a: Plug and Play ACPI device, IDs PNP0501 (active)
[    0.947350] pnp 00:0b: [io  0x10c0-0x1141]
[    0.949948] pnp 00:0b: [io  0xb044-0xb047]
[    0.952347] system 00:0b: [io  0x10c0-0x1141] has been reserved
[    0.955851] system 00:0b: [io  0xb044-0xb047] has been reserved
[    0.959626] system 00:0b: Plug and Play ACPI device, IDs PNP0c02 (active)
[    0.985514] pnp: PnP ACPI: found 12 devices
[    0.987982] ACPI: ACPI bus type pnp unregistered
[    0.996361] PCI: max bus depth: 0 pci_try_num: 1
[    0.999590] pci_bus 0000:00: resource 0 [io  0x0000-0xffff]
[    1.003527] pci_bus 0000:00: resource 1 [mem 0x00000000-0x3fffffffffff]
[    1.007500] NET: Registered protocol family 2
[    1.010843] IP route cache hash table entries: 32768 (order: 6, 262144 bytes)
[    1.015489] TCP established hash table entries: 131072 (order: 9, 2097152 bytes)
[    1.020514] TCP bind hash table entries: 65536 (order: 8, 1048576 bytes)
[    1.024693] TCP: Hash tables configured (established 131072 bind 65536)
[    1.028955] TCP reno registered
[    1.031268] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    1.034892] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    1.039127] NET: Registered protocol family 1
[    1.041883] pci 0000:00:00.0: Limiting direct PCI/PCI transfers
[    1.045573] pci 0000:00:01.0: PIIX3: Enabling Passive Release
[    1.049197] pci 0000:00:01.0: Activating ISA DMA hang workarounds
[    1.053398] pci 0000:00:02.0: Boot video device
[    1.056567] PCI: CLS 0 bytes, default 64
[    1.058958] Unpacking initramfs...
[    1.157701] Freeing initrd memory: 7284k freed
[    1.162301] futex hash table entries: 4096 (order: 7, 524288 bytes)
[    1.166988] Initialise module verification
[    1.169965] audit: initializing netlink socket (disabled)
[    1.174038] type=2000 audit(1586865759.172:1): initialized
[    1.193931] bounce pool size: 64 pages
[    1.196486] HugeTLB registered 2 MB page size, pre-allocated 0 pages
[    1.201341] VFS: Disk quotas dquot_6.5.2
[    1.204712] Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    1.213024] msgmni has been set to 495
[    1.218058] alg: No test for stdrng (krng)
[    1.221606] Asymmetric key parser 'x509' registered
[    1.224524] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
[    1.229320] io scheduler noop registered
[    1.233081] io scheduler deadline registered
[    1.245299] io scheduler cfq registered (default)
[    1.249871] GHES: HEST is not enabled!
[    1.253995] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    1.261807] serial8250: ttyS0 at I/O 0x3f8 (irq = 4) is a 16550A
[    1.269642] 00:0a: ttyS0 at I/O 0x3f8 (irq = 4) is a 16550A
[    1.274931] Non-volatile memory driver v1.3
[    1.278930] Linux agpgart interface v0.103
[    1.282800] Fixed MDIO Bus: probed
[    1.286408] i8042: PNP: PS/2 Controller [PNP0303:PS2K,PNP0f13:PS2M] at 0x60,0x64 irq 1,12
[    1.302383] serio: i8042 KBD port at 0x60,0x64 irq 1
[    1.316491] serio: i8042 AUX port at 0x60,0x64 irq 12
[    1.320613] mousedev: PS/2 mouse device common for all mice
[    1.326207] input: AT Translated Set 2 keyboard as /devices/platform/i8042/serio0/input/input0
[    1.337020] cpuidle: using governor ladder
[    1.342063] cpuidle: using governor menu
[    1.345901] EFI Variables Facility v0.08 2004-May-17
[    1.350929] TCP cubic registered
[    1.354399] Registering the dns_resolver key type
[    1.359156] Loading module verification certificates
[    1.363780] MODSIGN: Loaded cert 'SUSE Linux Enterprise Secure Boot Signkey: 3fb077b6cebc6ff2522e1c148c57c777c788e3e7'
[    1.374199] MODSIGN: Loaded cert 'SUSE Linux Enterprise Secure Boot Signkey: 3fb077b6cebc6ff2522e1c148c57c777c788e3e7'
[    1.385548] PM: Hibernation image not present or could not be loaded.
[    1.392549] registered taskstats version 1
[    1.397481]   Magic number: 0:273:26
[    1.407266] Freeing unused kernel memory: 1392k freed
[    1.413327] Write protecting the kernel read-only data: 10240k
[    1.425030] Freeing unused kernel memory: 1524k freed
[    1.432564] Freeing unused kernel memory: 892k freed
doing fast boot
[    1.488287] SCSI subsystem initialized
[    1.492762] Fusion MPT base driver 4.28.00.01suse
[    1.496949] Copyright (c) 1999-2010 LSI Corporation
[    1.502350] Fusion MPT SPI Host driver 4.28.00.01suse
[    1.514146] xen-platform-pci 0000:00:03.0: PCI INT A -> GSI 28 (level, low) -> IRQ 28
[    1.521208] Xen version 4.2.
[    1.523738] Hypercall area is 1 pages.
[    1.527222] xen-platform-pci 0000:00:03.0: I/O protocol version 1
[    1.537358] suspend: event channel 5
[    1.544150] Unable to read sysrq code in control/sysrq
[    1.557497] blkfront: device/vbd/768: ring-pages=1 nr_ents=32
[    1.565842] libata version 3.00 loaded.
[    1.574465] ata_piix 0000:00:01.1: version 2.13
[    1.584511] ata_piix 0000:00:01.1: setting latency timer to 64
[    1.595416] scsi0 : ata_piix
[    1.603233] scsi1 : ata_piix
[    1.607769] ata2: PATA max MWDMA2 cmd 0x1f0 ctl 0x3f6 bmdma 0xc100 irq 14
[    1.614162] ata3: PATA max MWDMA2 cmd 0x170 ctl 0x376 bmdma 0xc108 irq 15
[    1.624248] xen-vbd: registered block device major 3
[    1.629023] blkfront: hda: barrier or flush: disabled
[    1.637168]  hda: hda1 hda2 hda3
[    1.779817] ata2.01: NODEV after polling detection
[    1.785553] ata2.00: ATA-7: QEMU HARDDISK, 0.10.2, max UDMA/100
[    1.790574] ata2.00: 62914560 sectors, multi 16: LBA48
[    1.797486] ata2.00: configured for MWDMA2
[    1.800840] scsi 0:0:0:0: Direct-Access     ATA      QEMU HARDDISK    0.10 PQ: 0 ANSI: 5
[    1.815913] VMware vmxnet3 virtual NIC driver - version 1.4.8.0-k-NAPI
[    1.826041] VMware PVSCSI driver - version 1.0.1.0-k
FATAL: Module vmxnet not found.
[    1.843236] xen_mem: Initialising balloon driver.
[    1.848439] Initialising virtual ethernet driver.
[    1.877293] alua: device handler registered
[    1.886598] rdac: device handler registered
[    1.894078] hp_sw: device handler registered
[    1.902257] emc: device handler registered
Creating device nodes with udev
[    1.914252] udev: starting version 147
ata_id[315]: HDIO_GET_IDENTITY failed for '/dev/.tmp-block-3:0'
[    1.981832] sd 0:0:0:0: [sda] 62914560 512-byte logical blocks: (32.2 GB/30.0 GiB)


[    2.007907] sd 0:0:0:0: [sda] Write Protect is off
[    2.011962] sd 0:0:0:0: [sda] Mode Sense: 00 3a 00 00
[    2.016324] sd 0:0:0:0: [sda] Write cache: disabled, read cache: enabled, doesn't support DPO or FUA
[    2.027065]  sda: sda1 sda2 sda3
[    2.029949] sd 0:0:0:0: [sda] Attached SCSI disk
[    2.034915] ACPI: acpi_idle registered with cpuidle
[    2.089676] input: ImExPS/2 Generic Explorer Mouse as /devices/platform/i8042/serio1/input/input1
[    2.192100] Refined TSC clocksource calibration: 2399.999 MHz.
[    2.196882] Switching to clocksource tsc
mount: devpts already mounted or /dev/pts busy
mount: according to mtab, devpts is already mounted on /dev/pts

Boot logging started on /dev/ttyS0(/dev/console) at Tue Apr 14 06:02:40 2020

Trying manual resume from /dev/sda2

Invoking userspace resume from /dev/sda2

resume: libgcrypt version: 1.5.0

[    2.645497] PM: Marking nosave pages: 000000000009e000 - 0000000000100000
[    2.651566] PM: Basic memory bitmaps created
[    2.657596] PM: Basic memory bitmaps freed
Trying manual resume from /dev/sda2

[    2.669561] PM: Starting manual resume from disk
[    2.672385] PM: Hibernation image partition 8:2 present
[    2.676059] PM: Looking for hibernation image.
Invoking in-kernel resume from /dev/sda2

[    2.682215] PM: Image not found (code -22)
[    2.684626] PM: Hibernation image not present or could not be loaded.
Waiting for device /dev/root to appear:  ok

fsck from util-linux 2.19.1

[/sbin/fsck.ext3 (1) -- /] fsck.ext3 -a /dev/sda1

/dev/sda1: recovering journal

/dev/sda1 has gone 257 days without being checked, check forced.

/dev/sda1: Inode 12193 is in use, but has dtime set.  FIXED.

/dev/sda1: Inode 12193 has imagic flag set.  



/dev/sda1: UNEXPECTED INCONSISTENCY; RUN fsck MANUALLY.

	(i.e., without -a or -p options)

fsck failed. Mounting root device read-only.

Mounting root /dev/root

mount -o ro,acl,user_xattr -t ext3 /dev/root /root

[   15.298728] kjournald starting.  Commit interval 15 seconds
[   15.301613] EXT3-fs (sda1): mounted filesystem with ordered data mode

INIT: version 2.86 booting

System Boot Control: Running /etc/init.d/boot
Mounting sysfs at /sys7[?25l
[80C[10D[1;32mdone[m8[?25h
Copying static /dev content7[?25l
[80C[10D[1;32mdone[m8[?25h
Mounting devpts at /dev/pts7[?25l
[80C[10D[1;32mdone[m8[?25h

Boot logging started on /dev/ttyS0(/dev/console) at Tue Apr 14 06:02:57 2020

Mounting debugfs at /sys/kernel/debug7[?25l
[80C[10D[1;32mdone[m8[?25h

[m[?25hNo efivars filesystem driver available.[m[?25hStarting udevd: 7[?25l
[80C[10D[1;32mdone[m8[?25h

Loading drivers, configuring devices: [   19.768139] udev: starting version 147
[   20.282109] sd 0:0:0:0: Attached scsi generic sg0 type 0
ata_id[623]: HDIO_GET_IDENTITY failed for '/dev/hda'




[   20.486199] input: Power Button as /devices/LNXSYSTM:00/LNXPWRBN:00/input/input2
[   20.489765] ACPI: Power Button [PWRF]
[   20.491522] input: Sleep Button as /devices/LNXSYSTM:00/LNXSLPBN:00/input/input3
[   20.495143] ACPI: Sleep Button [SLPF]
[   20.508657] input: PC Speaker as /devices/platform/pcspkr/input/input4
[   20.799547] rtc_cmos 00:05: rtc core: registered rtc_cmos as rtc0
[   20.804598] rtc0: alarms up to one day, 114 bytes nvram, hpet irqs
[   20.814329] FDC 0 is a S82078B
[   21.281068] piix4_smbus 0000:00:01.3: SMBus base address uninitialized - upgrade BIOS or use force_addr=0xaddr
7[?25l
[80C[10D[1;32mdone[m8[?25h

[m[?25hActivating swap-devices in /etc/fstab...

[   22.982071] Adding 1051644k swap on /dev/hda2.  Priority:-1 extents:1 across:1051644k SS
7[?25l[1A
[80C[10D[1;32mdone[m8[?25h7[?25l[1A
[80C[10D[1;31mfailed[m8[?25hblogd: no message logging because /var file system is not accessible
Loading console font lat9w-16.psfu  -m trivial G0:loadable
7[?25l[1A
[80C[10D[1;32mdone[m8[?25hLoading keymap assuming iso-8859-15 euro
Loading /usr/share/kbd/keymaps/i386/qwerty/us.map.gz
7[?25l[1A
[80C[10D[1;32mdone[m8[?25h[   26.153056] BIOS EDD facility v0.16 2004-Jun-25, 1 devices found
Start Unicode mode
7[?25l[1A
[80C[10D[1;32mdone[m8[?25h
fsck failed.  Please repair manually and reboot. The root
file system is currently mounted read-only. To remount it
read-write do:

   bash# mount -n -o remount,rw /

Attention: Only CONTROL-D will reboot the system in this
maintanance mode. shutdown or reboot will not work.

Give root password for maintenance

(or type Control-D to continue):
```
</div>
</details>



