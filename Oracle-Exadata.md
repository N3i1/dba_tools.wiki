Oracle Exadata

[Storage Cells](https://github.com/N3i1/dba_tools/wiki/Cell-Servers)


Administer all storage cells via DCLI 

`dcli -g ./cell_group -l os_username -e list cell`

Please note:

* dcli logs into celadmin by default
* cel_group is a txt based list Exadata storage cells

### Exadata Cell Admin

Show current image:

`# imageinfo`

`# imagehistory`

List physical disk storage details

`# lssci -v`

Physical disk are controlled by LSI MegaRaid, to get more information:

`# /opt/MegaRAID/MedgaCli/MegaCli64 -ShowSummary -aALL`

CELLCLI

 `CellCLI> list physicaldisk where disktype=HardDisk attributes name,phyicalSize`