Box's hardware is designed around a Jetson Nano and hardware interface boards by EduArt.

## Side view
<!-- TODO: update image -->
![side view of Box without enclosure, with numbered components](images/Internals.jpg)

1. Motor Controller boards *use CAN commands for motor control*
2. Jetson nano
3. Batteries
4. Ethernet to CAN converter *translates commands (Jetson has no built-in CAN)*

## Power board
<!-- TODO: update image -->
![power board](images/Power_Board.jpg)

This board routes power to all components, contains a fuse and connects the power switch.

```
❲jetson gpio❳───❲transistor❳──┬─❲enable signal❳
                              └─❲LED❳

⦗battery⦘━━⦗fuse⦘━┳━⦗power ports⦘
                  ┗━⦗charging port⦘
```

### Battery, Charging & Fuse

> [!NOTE]
> Fuse: 4~7A slow-blow (träge)
> Battery: 6s1p, self-balancing
> Battery charging: max 25.2v @ 3A, reccomend: 25v @ 2A

Charging is done via the yellow XT60 connector wired to the power board.
A suitable battery charger or lab bench PSU is used for charging.

> [!CAUTION]
> The fuse protects the battery, reverse polarity on the charging port will fry Box's circuitry!

> **If using lab bench PSU**:
> 1. Set PSU to desired charging voltage and current to 0A, then turn off
> 2. Connect battery *(as PSU is off, reverse polarity will only short the battery and blow the fuse)*
> 3. Turn on PSU and turn up current to desired charging current

### Enable/LED

A compact transistor setup on the board comprises the enable circuit.
It is wired to 3v3, GND and pin 7 via the 3-pin connector. <!-- TODO: is it really 3v3 and not 5v? -->
The 2-pin connector carries GND and the strengthened enable signal.

