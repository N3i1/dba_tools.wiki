Oracle Exadata


`dcli -g ./cell_group -l os_username -e list cell`

Please note:

dcli logs into celadmin by default
cel_group is a txt based list Exadata storage cells

Exadata cell

Show current image:

`# imageinfo`
`# imagehistory`

List disk storage details

`# lssci -v`

Physical disk are controlled by LSI MegaRaid

`# /opt/MegaRAID/MedgaCli/MegaCli64 -ShowSummary -aALL`