# Subsystem: `low-level`

This spec describes how Machinegod will talk to hardware and to code in other languages. Ordinary code
keeps its full memory guarantee. Low-level work climbs four steps, each of which gives up a stated part
of that guarantee, and uses the lowest one that does the job (ADR-0009, four steps to low-level code).
All of this is in the roadmap's backlog: M9 covers hardware on Linux, and M14 covers programs with no
operating system. The syntax may still change.

## Why there are four steps

Most languages offer one switch: safe or unsafe. That puts a serial port and a boot loader in the same
category. Splitting low-level work into steps keeps most of it safe, and leaves a short list of files
that need a person's attention. The cost is more to design and learn.

| Step | Use it for | What can still go wrong |
| :- | :- | :- |
| 1. Devices through the operating system | Serial ports, USB, pins, and sensors that the system already manages | The device is used wrongly. Memory stays safe. |
| 2. Described devices | Reading and writing hardware registers | The description is wrong. Memory stays safe if the addresses are right. |
| 3. Separate processes | C libraries, and drivers that can't be trusted | The library or driver fails. The program sees an error and can restart it. |
| 4. Unsafe modules | What no other step can do: boot code, special processor instructions, direct C calls, and custom memory management | Anything. A person approves each one. |

## Step 2: described devices

A register is an address that controls a device. A device is described once, as data, and the compiler
writes the register access, so no one handles addresses or bit shifts by hand.

```rust
device Uart {
  status: read u32 at 0x00 { ready: bit 5, sent: bit 7 }
  data: write u32 at 0x04 { byte: bits 0..8 }
  errors: read write u32 at 0x08 { overrun: bit 3 clear_on_one }
  control: read write u32 at 0x0C {
    enable: bit 0,
    parity: bits 9..11 { None = 0, Even = 2, Odd = 3 },
  }
}

fn send(uart: Uart, byte: u8) -> Result<(), Timeout> uses device, clock {
  wait_until(10.ms(), || uart.status.read().ready)?
  uart.data.write(byte: byte)
  Ok(())
}
```

- **Import, don't type.** `mgod device import` will read the chip maker's register file, such as one in
  the System View Description (SVD) format, for the exact part number. Agents often invent registers, or
  use those of a similar chip.
- **A board file** will list the devices on one board, their addresses and pins, and known hardware
  faults. `look` will show those faults beside the register they affect.
- **Side effects are part of the description.** `clear_on_one` marks a flag that is cleared by writing 1
  to it, so changing a neighboring field can't clear it by accident. `read_once` marks data that reading
  removes, so a second read or a debugger can't lose it. Each field can also have its own read and write
  rules.
- **The compiler checks** that registers and fields don't overlap, that values fit, and that nothing
  writes to a read-only register. Every access happens, in the order written.
- **One owner.** A device can be opened once, so two parts of a program can't drive it at the same time.
- **Dangerous fields,** such as one that erases storage, are marked in the description. Writing one needs
  `uses device.dangerous`, so it shows in the signature, and layer rules can forbid it.
- **Fixed-size numbers,** `u8` to `u64` and `i8` to `i64`, are spelled as in Rust. They are for devices,
  binary formats, and unsafe modules.

The register file for the Pico 2's chip shows why side effects matter. It lists 54 devices, 2,307
registers, and 10,224 fields. In it, 459 fields are cleared by writing 1, 59 change when they are read,
and 93 registers mix fields with different access rules. The counts come from
[RP2350.svd in `pico-sdk`](https://github.com/raspberrypi/pico-sdk/blob/master/src/rp2350/hardware_regs/RP2350.svd)
at commit `079c6f3`.

### Direct memory access

Direct memory access (DMA) lets a device read and write memory by itself. The program hands the buffer
over and gets it back when the transfer ends, so it can't touch the buffer in between:

```rust
let transfer = dma.start(buffer)
let buffer = transfer.wait()?
```

If a transfer fails or is abandoned, the device is stopped before the buffer is freed. Freeing it first
is a classic way to corrupt memory. Linux doesn't normally let a program start DMA by itself, so this
waits for M14.

### Interrupts

An interrupt makes the processor stop what it is doing and run a short function. An `interrupt fn` will
own whatever it uses, and pass data on through a queue of a fixed size. The compiler will refuse one
that allocates memory or waits, and check everything it calls. Interrupts exist only in programs with no
operating system, so they also wait for M14.

### Fake devices

Each description will also produce a fake device for tests: `test "sends a byte" with Uart.fake(...)`.
Fuzzing makes the fake return any value that the description allows, including ones that a healthy device
never would. `mgod run` and `mgod test` will use fakes unless started with `--real`, so an agent can't
touch hardware by accident.

## Step 3: separate processes

ADR-0010 (C libraries in their own process) is the decision behind this step.

- The compiler will read a C header and generate the calls, so using a C library needs no unsafe module.
- The program and the library exchange typed messages. The library's process gets only the files,
  devices, and memory it was granted.
- Each call costs more than a direct one. Where that is too slow, an unsafe module can call the library.
- A driver with raw access is still an unsafe module, but running it here limits the damage it can do.
- With no operating system, the chip's memory protection does the same job, where it has any.

M8 builds the first of these, for a database library.

## Step 4: unsafe modules

- The whole file is unsafe. It starts with `unsafe module`, and `mgod.toml` lists it with a reason.
  `unsafe` anywhere else is refused, with a message that points to steps 1 to 3.
- Only these files can use raw addresses, assembly, and `extern "C"`.
- Ordinary code calls its public functions without any marking, so each one must be safe for every input
  it accepts. It states its limits with `requires` and `ensures`, which are checked while the program
  runs, and it never exposes a raw address.
- Tests run it in a checked mode that tracks every byte: whether it is valid, set, and in use.
- **A person approves the exact contents.** Any change cancels the approval, and `mgod verify` fails
  until it is renewed. An agent could run the approval command, so an approval counts only in a commit
  signed with a key that agents can't use.
- `mgod audit` lists every unsafe module in a program, including those in its packages. A package that
  contains one must be allowed by name. Its effects are declared but can't be proven.

## What no design can make safe

- A description or data sheet that is wrong, or a hardware fault that nobody has listed
- Physical results, such as a motor that starts or a chip that is damaged
- Exact timing
- DMA on chips that can't limit it. The compiler sets the address and length from the buffer, but a
  faulty device can still write anywhere.
- A mistake inside an unsafe module

## Invariants

1. No ordinary code can reach a raw address.
2. Every register access in the source happens once, in order.
3. A changed unsafe module never passes `mgod verify` without a new approval.
4. No command touches real hardware without `--real`.
5. A program that writes a dangerous field says so in its signature.

## Tests

M9 adds a test for each invariant, on fakes and on a Raspberry Pi 4. It also compares the fakes with
traffic recorded from a real device, because a driver can pass its tests and still fail on the hardware.
