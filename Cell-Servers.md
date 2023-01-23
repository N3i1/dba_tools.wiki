Storage Cells:

Cell Software Components:

1. Cell Server (CELLSRV)
2. Management Server (MS)
3. Restart Server (RS)

Users:

 cellmonitor - CellCLI LIST command
 celladmin
 root

### Starting, Stopping or Restarting CELLSRV, MS

OS: `celld status || service cell status`

Note: `systemctl status celld`

`CellCLI> alter cell startup services cellsrv || ms || rs`

`CellCLI> alter cell shutdown services cellsrv || ms || rs[FORCE]`

`CellCLI> alter cell restart services cellsrv || ms || rs`

### Print current status of CELLSRV

`CellCLI> list cell attributes cellsrvStatus || msStatus || rsStatus detail`

### v$ views

`V$CELL

V$CELL_STATE

V$CELL_THREAD_HISTORY

V$CELL_REQUEST_TOTALS`

`/` is the root file system.

`/opt/oracle` is where the Exadata software is installed.

`/var/log/oracle` is where the cells’ OS and crash logs are stored.

The `/dev/md5` and `/dev/md6` are the system partitions, active and mirror copy.

The `/dev/md7` and `/dev/md8` are the Exadata software installation, active and mirror copy.

The `/dev/md11` is mapped with `/var/log/oracle`.

At any given point in time, only four multidevice (MD) mount points can be mounted on the cell.

Approximately 29GB of space per disk is used for this purpose.
