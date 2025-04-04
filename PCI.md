# PostgreSQL Compatibility Index
Copy each folder with my variants of the PCI scripts from [here](https://github.com/pmpwsk/bachelor/tree/main/PCI%20scripts).
Each folder contains a file `pci_autotest.py` which is to be executed with:

- `sudo apt install python3 python3-psycopg2 python3-tabulate`
- `cd psql` (or another folder)
- `python3 pci_autotest.py`

The script will output the results and write them to `pci_report.json`.