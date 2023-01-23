Storage Cells:

Cell Software Components:

1. Cell Server (CELLSRV)
2. Management Server (MS)
3. Restart Server (RS)

Users:

 cellmonitor - CellCLI LIST command
 celladmin
 root

Starting, Stopping or Restarting CELLSRV

`
# CellCLI> alter cell startup services cellsrv
# CellCLI> alter cell shutdown services cellsrv [FORCE]
# CellCLI> alter cell restart services cellsrv
`
Print current status of CELLSRV

`
# CellCLI> list cell attributes cellsrvStatus detail
`