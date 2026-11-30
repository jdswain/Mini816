# Task for Claude Code in the em16 repo: add the Mini816 rev B floppy controller

The Mini816 board (rev B, branch `v2` of https://github.com/jdswain/Mini816)
adds an Intel 82077AA floppy disk controller. Add it to em16's Mini816
machine configuration (profile). The authoritative hardware description is
`docs/em16-profile.md` on the `v2` branch, section 10 "Floppy disk
controller", plus the I/O map, VIA and interrupt sections. Read it first.
Ask Jason before changing anything outside the Mini816 profile and the new
FDC device, or before changing shared emulator interfaces.

## What changed on the board (rev A to rev B)

* **New:** 82077AA at `$00:C030-$00:C03F`. A2-A0 select the register; the
  8 registers repeat at `$C038`. Accesses are ordinary stretched I/O cycles,
  like the VIA, SCC and VDP (io_cycle_clks = 8, unchanged).
* **VIA CB2** is now the FDC interrupt input (it was a spare, pulled up).
  The 82077AA INT is active high. While DOR bit 3 (DMA gate / interrupt
  enable) is clear, INT is tristated and the pull-up makes CB2 read high.
  Once DOR bit 3 is set, CB2 follows INT. Software sets CB2 to positive
  edge input. The FDC does **not** drive IRQB directly; only the VIA does.
* **Removed:** TIM-Bus. `$C080-$CFFF` is now open bus, but it is still a
  stretched I/O cycle. Drop any TIM-Bus slot devices or select logic from
  the Mini816 profile. NMIB now comes only from the NMI button.
* **Reset:** the FDC is reset with the CPU (its active-high RESET comes from
  the CPLD as NOT RESB). Software can also reset it through DOR bit 2.
* CPU and flash are now PLCC packages: no software-visible change.

## The 82077AA as wired

* PC/AT mode (IDENT high, MFM pin open). Register offsets:
  * 0 SRA, 1 SRB (status A/B, read only, PS/2 style. Minimal values are fine)
  * 2 DOR: drive select bits 1-0, /RESET bit 2, DMA gate bit 3, motor enables bits 4-7
  * 3 TDR (tape drive register; can be a plain read/write register)
  * 4 read MSR (RQM bit 7, DIO bit 6, NDM bit 5, CB bit 4, drive busy bits 3-0);
    write DSR (data rate bits 1-0, power-down bit 6, software reset bit 7)
  * 5 FIFO (data)
  * 7 read DIR (bit 7 = disk changed); write CCR (data rate bits 1-0)
* **No DMA.** /DACK is tied high and TC low. Software uses non-DMA mode:
  SPECIFY with ND = 1, then moves every byte through the FIFO (offset 5),
  either polling MSR (RQM, DIO, NDM set during the execution phase) or on
  the interrupt. In non-DMA mode the 82077AA raises INT for each byte in
  the execution phase when the FIFO is disabled, or at the FIFO threshold
  when it is enabled (CONFIGURE). The operation ends at the end of the track
  or at EOT, as on real hardware, because TC is never asserted.
* 24 MHz crystal: data rates 500 kbit/s (code 0, 1.44M) and 250 kbit/s
  (code 2, 720K). A read must fail (no address mark, ST0 abnormal
  termination) when the data rate doesn't suit the disk, as real hardware
  does: drivers probe density this way.
* Drives: up to two, DS0/ME0 and DS1/ME1 (DOR drive select 0 and 1).
  Drives 2 and 3 don't exist. 3.5" drives, 80 cylinders, 2 heads.
* DSKCHG (DIR bit 7) is set when a disk image is inserted or removed and
  cleared by a seek to a different cylinder with a disk present, as on a PC.
  Write protect (ST3 bit 6) comes from a read-only image.

## Commands to implement

At least: SPECIFY, SENSE DRIVE STATUS, RECALIBRATE, SENSE INTERRUPT STATUS,
SEEK, READ DATA, READ DELETED DATA (as READ DATA with no deleted sectors),
WRITE DATA, READ ID, FORMAT TRACK, VERSION (returns $90), CONFIGURE,
DUMPREG, and LOCK. Unknown opcodes return ST0 = $80 (invalid command), as
on the real chip. Implement multi-track (MT) and multi-sector reads and
writes, the result phase (ST0, ST1, ST2, C, H, R, N), and the interrupt
after seek, recalibrate and reset (cleared by SENSE INTERRUPT STATUS; after
a reset, four SENSE INTERRUPT STATUS commands return each drive's status,
as on a PC).

Timing: it doesn't need to be cycle exact, but it must not complete
instantly. Model at least a byte period per FIFO byte at the selected data
rate (32 us at 250 kbit/s, 16 us at 500 kbit/s), and a few milliseconds for
seeks. That way polling and interrupt-driven drivers both behave as on
hardware. Make the step and settle times configurable, with a fast option
for testing.

## Disk images and configuration

* Raw sector images: 737,280 bytes = 720K (80 x 2 x 9 x 512) and
  1,474,560 bytes = 1.44M (80 x 2 x 18 x 512); choose the geometry by size.
  Sector order is cylinder, then head, then sector 1..N.
* Profile settings: `fd0_image` and `fd1_image` (path or empty = no disk),
  and a read-only flag for each. If em16 has a UI or monitor command for
  changing media, add insert and eject for fd0/fd1, setting DSKCHG.
* FORMAT TRACK on an image writes the fill byte to the sectors of that
  track. Refuse (abnormal termination) if the formatted geometry doesn't
  match the image size.

## Tests

* Unit tests for the FDC: reset and SENSE INTERRUPT STATUS sequence,
  SPECIFY/RECALIBRATE/SEEK with interrupts, READ ID, and multi-sector
  READ DATA and WRITE DATA in non-DMA mode, checked byte for byte against
  the image file. Wrong data rate fails. Write-protected image fails writes.
  DSKCHG behaviour.
* An integration test that runs 65816 code through the Mini816 profile and
  reads sector 1 of a test image through `$C030`, polling MSR. Then do the
  same with the interrupt via VIA CB2 (IFR bit 3 = CB2) and IRQB.

When done, report to Jason what you implemented, anything in this spec you
couldn't follow or that conflicts with em16's existing structure, and how to
run the tests. Commit on a branch and don't merge it without his say-so.
