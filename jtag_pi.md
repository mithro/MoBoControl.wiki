side project - maybe relevant to moboco, maybe not.

<table>
<tr><th>jtag</th></tr>
<tr><th>name</th><th>target pi</th><th>host pi</th><th>host pico</th></tr>
<tr> <td>TRST</td> <td>7</td> <td>22</td> <td></td> </tr>
<tr> <td>TDO</td> <td>9</td> <td>5</td> <td></td> </tr>
<tr> <td>TCK</td> <td>11</td> <td>13</td> <td></td> </tr>
<tr> <td>TDI</td> <td>10</td> <td>26</td> <td></td> </tr>
<tr> <td>TMS</td> <td>25</td> <td>12</td> <td></td> </tr>
</table>

```
(04:56:02 PM) clever: 2024-10-13 16:19:50 < clever> so this means tck=11, tms=25, tdi=10, tdo=9
(04:56:05 PM) clever: 2024-10-13 16:19:56 < clever> and trst=7

    gpio_config(22, kBCM2708Pinmux_ALT4);// TRST
    gpio_config(5, kBCM2708Pinmux_ALT5); // TDO
    gpio_config(13, kBCM2708Pinmux_ALT5); // TCK
    gpio_config(26, kBCM2708Pinmux_ALT4); // TDI
    gpio_config(12, kBCM2708Pinmux_ALT5); // TMS
```