# Usage Guide

## Basic Implementation

### 1. Initialize Variables
```abap
DATA:
  ref_table_des   TYPE REF TO cl_abap_structdescr,
  tabname         TYPE ddobjname VALUE 'T301',
  lt_components   TYPE abap_compdescr_tab.
```

### 2. Configure Table Name
Change the `tabname` variable to your desired SAP table:
```abap
tabname = 'YOUR_TABLE_NAME'.
```

### 3. Execute
Run the program using:
- Transaction SE38 or
- Eclipse ADT

## Configuration Options
- Modify record limit (default: 100 rows)
- Add field selections
- Implement custom data processing