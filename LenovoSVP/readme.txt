Place Lenovo patch data here for the "Lenovo Supervisor Password Unlock" patch.

Required structure:
  lenovo_patch_data/
  ├── DXE/         ← UEFI DXE driver files (.ffs, .bin, etc.)
  └── VOLUMES/     ← Firmware volume pattern files

These are specific to Lenovo BIOS generation and are NOT included
with this tool. Obtain them from the original patch package.
