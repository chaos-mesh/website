---
title: Simulate Time Faults
summary: This document describes how to use Chaosd to simulate a time offset scenario.
---

This document describes how to use Chaosd to simulate a time offset scenario. You can create experiments either in command-line mode or service mode.

Clock injection is unavailable on arm64. On supported Linux hosts, specify the PID of the target process.

## Parameters for simulating time faults

| Configuration item | Abbreviation | Service mode field | Description | Type | Value |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `time-offset` | `-t` | time-offset | Specifies the length of time offset. | string | Required. Use a signed Go duration, such as `-5m` or `11s`. |
| `clock-ids-slice` | `-c` | clock-ids-slice | Specifies the ID of the clock that will be offset. Multiple clock IDs should be separated by a comma. See the [clock_gettime documentation](https://man7.org/linux/man-pages/man2/clock_gettime.2.html) for details. | string | Defaults to `CLOCK_REALTIME`. If specified, the list must be nonempty. |
| `pid` | `-p` | pid | The identifier of the process. | int | Required. Use a positive PID. |

## Simulate time faults using the command-line mode

Before creating an experiment, you can run the following command to check the options of time faults:

```
chaosd attack clock -h
```

### Quick Example

Prepare test program:

```bash
cat > time.c << EOF
#include <stdio.h>
#include <time.h>
#include <unistd.h>
#include <sys/types.h>

int main() {
    printf("PID : %ld\n", (long)getpid());
    struct  timespec ts;
    for(;;) {
        clock_gettime(CLOCK_REALTIME, &ts);
        printf("Time : %lld.%.9ld\n", (long long)ts.tv_sec, ts.tv_nsec);
        sleep(10);
    }
}
EOF

gcc -o get_time ./time.c
```

Then execute get_time and try to attack it. The following is an example:

```bash
chaosd attack clock -p $PID -t 11s
```

## Simulate time faults using the service mode

Run the test program in [Quick Example](#quick-example), and then use the following command to create a time fault experiment:

```bash
curl -X POST 172.16.112.130:31767/api/attack/clock -H "Content-Type:application/json" -d '{"pid":123, "time-offset":"11s"}'
```
