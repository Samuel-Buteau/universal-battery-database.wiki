# Table of contents

- [`all_data` | `Key.ALL_DATA`](#-all-data-----keyall-data-)
- [`Key.MAIN`](#-keymain-)
- [`my_data` | `Key.MY_DATA`](#-my-data-----keymy-data-)
- [`cyc_grp_dict` | `Key.CYC_GRP_DICT`](#-cyc-grp-dict-----keycyc-grp-dict-)


## `all_data` | `Key.ALL_DATA`

Dictionary indexed by barcode. Each barcode yields:

```python
{Key.ALL_REF_MATS, Key.CYC_GRP_DICT}
```


## `Key.MAIN`
Numpy structured array with dtype:
```python
[
    (N, "f4"),
    (V_CC, "f4", len(voltage_grid)),
    (Q_CC, "f4", len(voltage_grid)),
    (MASK_CC, "f4", len(voltage_grid)),
    (I_CV, "f4", fit_args[Key.I_MAX]),
    (Q_CV, "f4", fit_args[Key.I_MAX]),
    (MASK_CV, "f4", fit_args[Key.I_MAX]),
    (I_CC, "f4"), (I_PREV, "f4"),
    (V_PREV_END, "f4"), (V_END, "f4"),
    (Q_CC_LAST, "f4"), (Q_CV_LAST, "f4"),
    (Key.TEMP, "f4"),
]
```


## `my_data` | `Key.MY_DATA`

Dictionary:
```python
{
    Key.MAX_CAP, Key.GRID_V, Key.Q_GRID, Key.TEMP_GRID, Key.GRID_SIGN,
    Key.CELL_TO_POS, Key.CELL_TO_NEG, Key.CELL_TO_ELE, Key.CELL_TO_LAT,
    Key.ALL_DATA,
}
```



## `cyc_grp_dict` | `Key.CYC_GRP_DICT`

Groups of steps indexed by group averages of
```python
(
    end_current_prev, constant_current, end_current,
    end_voltage_prev, end_voltage, sign,
)
```
Each group is a dictionary indexed by:
```python
{
    Key.MAIN, Key.I_CC_AVG, Key.I_PREV_END_AVG, Key.Q_END_AVG,
    Key.V_PREV_END_AVG, Key.V_END_AVG, Key.Key.V_CC_LAST_AVG,
}
```
