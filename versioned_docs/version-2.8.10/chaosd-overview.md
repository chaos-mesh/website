---
title: Chaosd Introduction
---

[Chaosd](https://github.com/chaos-mesh/chaosd) injects faults into Linux hosts through a command-line tool or an HTTP service. It records experiments and recovery data in SQLite so that you can inspect experiments and recover supported faults.

:::info

These guides use **Chaosd v1.7.1** for CLI and HTTP examples. For v1.5 and v1.6, check the version notes and [release history](https://github.com/chaos-mesh/chaosd/releases). The website version selector tracks Chaos Mesh. If you use Chaosd through a controller, check [PhysicalMachineChaos compatibility](simulate-physical-machine-chaos.md) before upgrading.

:::

## Supported fault types

The CLI supports the following fault types. Run `chaosd attack <command> --help` for available actions and flags.

| Command | Faults |
| :-- | :-- |
| `process` | Stop or kill processes. |
| `network` | Delay, loss, corruption, duplication, partition, DNS, bandwidth, port occupation, flood, and interface failure. |
| `stress` | CPU and memory pressure. |
| `disk` | Read load, write load, and disk fill. |
| `host` | Shutdown and reboot. |
| `jvm` | Method latency, return values, exceptions, stress, garbage collection, Byteman rules, and MySQL client faults. |
| `clock` | Time offsets in a target process. |
| `kafka` | Disk fill, message flood, and broker I/O faults. |
| `redis` | Sentinel faults and cache faults. |
| `file` | Create, modify, delete, rename, append, and replace file contents. |
| `http` | Abort or delay HTTP traffic, apply proxy configuration, and send requests. |
| `vm` | Stop a virtual machine through libvirt. |
| `user-defined` | Run custom attack and recovery commands. |

In Chaosd v1.5.0, host and file faults are available through the CLI only. **Chaosd v1.6.0** adds `POST /api/attack/host` and `POST /api/attack/file`. See [Simulate Host Faults](simulate-host-console-in-physical-nodes.md) for shutdown and reboot examples and their recovery limits.

For the other fault types, the HTTP service accepts `POST /api/attack/<kind>`. The custom command endpoint uses `user_defined`. HTTP requests use JSON configuration fields, which can differ from CLI flag names.

## Specify experiment parameters

- In v1.7 and later, omit `--uid` or the JSON field `uid` to generate a UUID. If you supply one, use a valid UUID that no active experiment uses. An empty string or JSON `null` is invalid.
- Omit optional parameters to use their defaults. Explicit `0` or `false` can change the behavior or fail validation. Write boolean flags as `--fallocate=false`. A space before `false` makes it a separate argument.
- For HTTP requests with a `schedule`, set a positive `duration` for each run, such as `1m30s`. The `request` action for `http` is an exception. It finishes after `count` GET requests. You can optionally set a positive `duration` to control when the scheduler closes the run.
- For immediate experiments, follow the duration rules for the selected action. For example, `network down` needs a duration, while disk reads and writes can finish after processing the requested amount of data.

## Operating environment

Prebuilt archives for Chaosd v1.5.0 and later support Linux **amd64** and **arm64**, and require **glibc 2.34 or later**. Older archives retain their original requirements. When building from source, runtime requirements depend on the libraries in the build environment.

Clock injection is unsupported on arm64. Other runtime tools depend on the selected fault. For example, network faults use tools such as `tc`, `ipset`, and `iptables`; CPU stress uses `stress-ng`, and memory stress uses `memStress`. Run experiments with the privileges required by the target operation, often root or Linux capabilities.

## Download and deploy

:::info

The `latest` archives are no longer updated or published from `main`. Use a versioned release archive.

Before upgrading from v1.6.0 to v1.7, recover active network experiments. Chaosd v1.7 needs additional information to reapply network rules when experiments overlap.

:::

1. Select a released Chaosd version and the architecture of the Linux host. Use `amd64` for x86-64 or `arm64` for AArch64. The following example uses v1.7.1.

   ```bash
   export CHAOSD_VERSION=v1.7.1
   export CHAOSD_ARCH=amd64
   ```

   Set `CHAOSD_VERSION` to a version listed in [Chaosd releases](https://github.com/chaos-mesh/chaosd/releases). Choose a version that meets the minimum requirement of the feature you want to use.

2. Download the archive:

   ```bash
   curl -fsSLO "https://mirrors.chaos-mesh.org/chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}.tar.gz"
   ```

3. Extract the archive and move the entire directory, including `tools`, to `/usr/local`:

   ```bash
   tar -xzf "chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}.tar.gz"
   sudo mv "chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}" /usr/local/
   ```

4. Add the directory to `PATH` and check the installed version:

   ```bash
   export PATH="/usr/local/chaosd-${CHAOSD_VERSION}-linux-${CHAOSD_ARCH}:$PATH"
   chaosd version
   ```

Keep the `tools` directory beside the `chaosd` executable. Chaosd adds the bundled tools to its search path and uses the bundled Byteman unless `BYTEMAN_HOME` is set.

## Work modes

- Command-line mode: Run `chaosd attack <command>` to create an experiment and `chaosd recover <UID>` to recover a supported fault.
- Service mode: Run Chaosd in the background and send HTTP requests to create or recover experiments. See [Deploy Chaosd server](simulate-physical-machine-chaos.md#deploy-chaosd-server) for TLS configuration when connecting from Chaos Mesh.

For local use, start the service on the loopback address:

```bash
chaosd server --host 127.0.0.1 --port 31767
```

The default bind address is `0.0.0.0`. Plain HTTP has no authentication. Use TLS with client certificate verification when exposing the service to Chaos Mesh.

Chaosd stores `chaosd.dat` beside its executable. That directory must be writable by the account running stateful commands. Preserve the database and fault-created backups until recovery is complete. Moving the executable changes the database and helper locations. See [Search and recover experiments](chaosd-search-recover.md) for recovery limits and scheduled experiments.
