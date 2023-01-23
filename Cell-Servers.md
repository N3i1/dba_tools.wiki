Storage Cells:

Cell Software Components:

1. Cell Server (CELLSRV)
2. Management Server (MS)
3. Restart Server (RS)

Users:

 cellmonitor - CellCLI LIST command
 celladmin
 root

Starting, Stopping or Restarting CELLSRV, MS

`CellCLI> alter cell startup services cellsrv || ms`

`CellCLI> alter cell shutdown services cellsrv || ms [FORCE]`

`CellCLI> alter cell restart services cellsrv || ms`

Print current status of CELLSRV

`CellCLI> list cell attributes cellsrvStatus || msStatus detail`