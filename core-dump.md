1. 
    `ulimit -c`
    `ulimit -c unlimited`
2.
    `# cat /etc/sysctl.conf`
    `kernel.core_pattern = /var/core/%t-%e-%p-%c.core`
`kernel.core_uses_pid = p`
`# sysctl -p`
`# ls /var/core`
`1223267175-a.out-2B20-18446744073709551615.core`

Naming of core dump files
       By  default, a core dump file is named core, but the /proc/sys/kernel/core_pattern file (since Linux 2.6 and 2.4.21) can be set to define a template that is
       used to name core dump files.  The template can contain % specifiers which are substituted by the following values when a core file is created:
           %%  a single % character
           %p  PID of dumped process
           %u  (numeric) real UID of dumped process
           %g  (numeric) real GID of dumped process
           %s  number of signal causing dump
           %t  time of dump, expressed as seconds since the Epoch, 1970-01-01 00:00:00 +0000 (UTC)
           %h  hostname (same as nodename returned by uname(2))
           %e  executable filename (without path prefix)
           %c  core file size soft resource limit of crashing process (since Linux 2.6.24)

3. core pattern helper
# cat /etc/sysctl.conf
kernel.core_pattern = |/usr/local/sbin/core_helper %t %e %p %c
kernel.core_uses_pid = 0
# sysctl -p
# cat /usr/local/sbin/core_helper
#!/bin/sh
exec gzip - > /var/core/$1-$2-$3-$4.core.gz
