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


