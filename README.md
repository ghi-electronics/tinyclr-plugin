# TinyCLR OS skill for Claude Code

This plugin helps Claude Code write, build, deploy and debug C# apps for [GHI Electronics TinyCLR OS](https://www.ghielectronics.com/docs/tinyclr/) 3.x on SITCore hardware: the SC13xxx, SC20100 and SC20260 chips and modules, and FEZ boards such as the FEZ Portal, FEZ Bit and FEZ Duino.

TinyCLR runs .NET on microcontrollers, but it isn't desktop .NET. Code that compiles on a PC can fail the device build, fail at deploy, or behave differently at run time. Without help, an AI assistant tends to assume desktop .NET. This skill gives Claude the TinyCLR-specific rules, so it gets them right the first time.

Claude loads the skill automatically when a project uses `GHIElectronics.TinyCLR.*` packages, or when you mention TinyCLR, SITCore or a FEZ board. You can also run it directly with `/tinyclr:tinyclr`.

## What it covers

- **Versions and projects:** firmware, extension and NuGet packages must match exactly. It covers the deploy errors a mismatch causes, `.props` imports, and packages that need hand-written copy targets.
- **Runtime limits:** what v3 supports (generics, LINQ-to-Objects, async/await) and what it doesn't (multidimensional arrays, `await Task<T>`, some format specifiers, a 64 KB IL limit per assembly). It also lists gaps found on real devices.
- **Performance and memory:** the IL interpreter, background threads that slow the UI, finalizable `System.Drawing` objects, TLS memory needs, and the extended heap.
- **Peripherals:** GPIO, PWM, ADC/DAC, signal capture and generation, SPI, I2C, UART, USB host and client, CAN/CAN-FD, Modbus, 1-Wire.
- **Networking and security:** Wi-Fi (ATWINC15x0), Ethernet, PPP, HTTP, MQTT, Azure, AWS, TLS client and server, cryptography, secure storage, IP protection.
- **Storage, display and system services:** FAT and TinyFileSystem, SQLite, displays, the UI library, fonts, image decoding, touch, camera, audio, VNC, watchdog, RTC, power, in-field update.
- **Hardware and tools:** chip and module specs, special pins, board recovery, TinyCLR Config, v2 → v3 migration, and a FEZ Portal pin and display reference.
- **Safety rules:** Claude must ask before any irreversible operation, such as disabling the debug interface or writing OTP memory, and before flashing or erasing a board.

## Install

From this repository:

```
/plugin marketplace add ghi-electronics/tinyclr-plugin
/plugin install tinyclr@tinyclr-tools
```

To try a local copy:

```
claude --plugin-dir ./tinyclr-plugin
```

## Example prompts

- "My FEZ Portal app builds, but deploying fails with `the reference mscorlib cannot be used with this version of the firmware`. Fix the project."
- "Write a TinyCLR app for the FEZ Portal that joins Wi-Fi and shows the time from an SNTP server on the display."
- "My TinyCLR app's screen gets slower the longer it runs. Find out why and fix it."
- "My app crashes at boot and I can't deploy to the board any more. How do I recover it?"

## What this plugin contains

It contains only Markdown instructions: [`skills/tinyclr/SKILL.md`](skills/tinyclr/SKILL.md) and the reference files in [`skills/tinyclr/references/`](skills/tinyclr/references/). It has no scripts, executables, hooks or MCP servers, and it collects no data. Claude reads the files when the skill is relevant.

The plugin runs nothing itself, but its instructions can lead Claude to do two things, under your normal Claude Code permissions:

- **Read GHI's public documentation** at https://www.ghielectronics.com/docs/tinyclr/ for anything the skill doesn't cover.
- **Run the TinyCLR tools you already have installed**, such as MSBuild, TinyCLR Config and the Font Converter, to build, deploy to or recover a board. The skill tells Claude to ask you before any irreversible operation, and before flashing or erasing a board.

## Privacy

This plugin contains only Markdown instructions. It does not collect, store or transmit personal data. If Claude reads a page of GHI's public documentation, that is an ordinary web request to ghielectronics.com, covered by the [GHI Electronics privacy policy](https://www.ghielectronics.com/policies/#privacy).

## Sources and accuracy

The content comes from two places:

1. **GHI's TinyCLR documentation** at https://www.ghielectronics.com/docs/tinyclr/, as of December 2026 (TinyCLR 3.0.4.1000).
2. **Hands-on findings** from building apps on a FEZ Portal running firmware 3.0.3.1000. These are marked *observed* in the skill, and many were confirmed by inspecting the library IL.

Details can change between TinyCLR releases. When something here disagrees with the current release notes, trust the release notes, and please open an issue.

## Troubleshooting

- **Claude doesn't use the skill:** run `/plugin` to check that the plugin is installed and enabled, then run `/tinyclr:tinyclr` to load the skill directly.
- **An answer looks wrong for your version:** tell Claude which firmware and package versions you use, and compare with the [release notes](https://www.ghielectronics.com/docs/tinyclr/release-notes).

## Support

Ask questions on the [GHI Electronics forum](https://forums.ghielectronics.com), or use the [contact page](https://www.ghielectronics.com/contact/) for anything private, including security concerns. For mistakes in the skill, open an issue in this repository.

## License

MIT. See [LICENSE](LICENSE).
