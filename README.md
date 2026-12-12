<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/hop-lockup-dark.svg">
    <img src="assets/brand/hop-lockup-light.svg" alt="hop" width="200">
  </picture>
</p>

<p align="center">Install Linux next to Windows without a USB stick.</p>

<p align="center">
  <img src="docs/screenshot.png" alt="The hop window: install elementary OS next to Windows, with 120 GB, above a bar showing drive C: split between Windows and Linux" width="760">
</p>

## What it is

hop is a single Windows app that installs Linux alongside Windows. Pick a system, choose a drive, drag
to choose how much space it gets, and click Install. There's no USB stick to find and nothing to install
first.

## What it does

- **Downloads from official sources.** It gets the ISO from the project's own server, or the mirror the project
  sends people to, and verifies its checksum where the project publishes one. You can also use an ISO you already have.
- **Makes room safely.** It checks your PC first, and nothing on the disk changes until those checks pass.
- **Frees space that's stuck.** A drive can show plenty free and still refuse to shrink, because of files Windows can't
  move. Make room clears them in one click and puts your settings back afterwards.
- **Goes where there's room.** Shrink C: or another drive, use free space, or use a second disk inside the
  PC. If C: is full, hop suggests a drive that isn't, and the download can go elsewhere too.
- **Tells you what to click.** It lists the exact choices to make in the Linux installer.
- **Gets you unstuck.** If the PC goes back to Windows, reopening hop explains why and can restart into the BIOS.
- **Cleans up after itself.** Undo gives the space back to the drive it came from, and it can also remove
  another Linux already on the drive.
- **Can replace Windows entirely, for the systems where hop has seen it work:** Ubuntu, Xubuntu, Ubuntu Budgie, Ubuntu Cinnamon, Edubuntu, Ubuntu Studio, Zorin OS, Fedora Workstation, Ultramarine, elementary OS, Debian, Arch and Omarchy. It's a separate choice with its own warning, and you have to
  type ERASE. hop only makes the installer, which copies itself to memory so it can erase the disk it started
  from when you tell it to. It needs more memory than the ISO's size, and it's only offered for systems where
  hop has seen it erase a disk and start again afterwards.

**Systems:** elementary OS, Ubuntu and its flavours (Budgie, Xubuntu, Cinnamon, Edubuntu,
Studio), Linux Mint, Pop!_OS, Zorin OS, Debian, Fedora Workstation, Ultramarine, CachyOS, Arch Linux and Omarchy.
Other Ubuntu-based ISOs should work too, if you choose the file yourself. Kubuntu isn't
supported, because its ISO has a file too big for FAT32. CachyOS, Arch, Omarchy and Pop!_OS need Secure Boot off.
Omarchy also needs BitLocker fully off on its disk, not paused, and hop refuses until it is. hop won't turn it off for you.
Debian, CachyOS, Linux Mint and Zorin OS can't go on a second disk yet, and Omarchy only from your own 4.0 ISO.
Lubuntu and Ubuntu Unity are listed but refused for now: their installer is a different one, and hop hasn't seen
them start afterwards.

**Needs:** Windows 10 (1803 or newer) or 11, on a UEFI PC with a GPT disk, which is nearly every PC sold with
them. Linux has to go on a disk inside the PC, not a USB drive.

<p align="center">
  <img src="docs/make-room.gif" alt="A drive bar with 92 GB free that Windows can't release. After Make room, the mark moves back and hop can use all of it" width="760">
</p>

## How it works

A USB installer is just a FAT32 drive with the ISO's files on it. hop makes the same thing on your
internal disk:

```
Before   [ EFI ][ C: Windows                              ][ Recovery ]
After    [ EFI ][ C: Windows       ][ Installer ][ Linux  ][ Recovery ]
```

1. **Download and check** the ISO, and confirm it's a system hop can install.
2. **Make room** after the drive you chose, using free space first and shrinking the drive only if needed.
3. **Copy** the ISO's files onto a small FAT32 partition, and check each one.
4. **Add a startup entry** with the ISO's signed boot loader, for the next restart only.
5. **Restart.** The Linux installer opens and installs into the space hop made.

More detail is in [How hop works](docs/ARCHITECTURE.md).

## Use it

Download `hop.exe` from [Releases](../../releases) and run it. Windows asks for administrator access, and
SmartScreen may warn because hop isn't code-signed yet: click **More info → Run anyway**.

If something goes wrong, see [Troubleshooting](docs/TROUBLESHOOTING.md).

## Build it

You need the .NET SDK, on any OS. The result is `bin/Release/hop.exe`.

```
dotnet build -c Release
```

See [Contributing](CONTRIBUTING.md) to help, or to add a Linux system.

## License

[MIT](LICENSE). Instrument Sans is under the SIL Open Font License. Linux logos belong to their projects
and are listed in [SOURCES.md](assets/logos/SOURCES.md). hop isn't affiliated with any of them.


## Batch Processing

For large data operations, use Spring Batch.

### Example: Daily cleanup
```java
@Configuration
public class CleanupJobConfig {
    @Bean
    public Job cleanupJob(JobBuilderFactory jbf, Step deleteOldStep) {
        return jbf.get("daily-cleanup")
            .start(deleteOldStep)
            .build();
    }

    @Bean
    public Step deleteOldStep(StepBuilderFactory sbf,
                              ItemReader<Item> reader,
                              ItemWriter<Item> writer) {
        return sbf.get("delete-old")
            .<Item, Item>chunk(100)
            .reader(reader)
            .writer(writer)
            .build();
    }
}
```

### Trigger manually
```java
jobLauncher.run(cleanupJob, new JobParametersBuilder()
    .addLong("timestamp", System.currentTimeMillis()).toJobParameters());
```

### Monitor
`/actuator/batch-jobs` — job status, step progress, item counts.


## Benchmarks

We track performance across releases. Latest results (v1.2.0, macOS M2 Pro, 32GB RAM):

| Operation | p50 | p95 | p99 | Notes |
|-----------|-----|-----|-----|-------|
| GET /api/items | 3ms | 12ms | 28ms | N=1000 items |
| POST /api/items | 5ms | 15ms | 34ms | Including validation |
| Bulk insert (100) | 42ms | 98ms | 165ms | Single transaction |

Benchmark source: `benchmarks/` directory. Run with `./gradlew jmh`.


## FAQ

**Q: Is hop free for commercial use?**
A: Yes! hop is licensed under the MIT License — do whatever you want.

**Q: Which Java versions are supported?**
A: Java 17 (LTS) and Java 21 (LTS). Older versions are not supported.

**Q: Can I use hop with PostgreSQL instead of MySQL?**
A: Absolutely. hop uses Spring Data JPA — any Hibernate-supported DB works.

**Q: Where do I ask more questions?**
A: Open a GitHub Issue or join our [Discord](https://discord.gg/hop).


## 🚧 Pre-release Notice
This is a 0.x unstable release.
Public APIs can break without prior notice.
Do not run this on production critical workloads.
## License
[![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
