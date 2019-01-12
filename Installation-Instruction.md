# Installation Instruction
In order to follow this instruction, you must know how to patch DSDT with MaciASL. If not, read [this](https://www.tonymacx86.com/threads/guide-patching-laptop-dsdt-ssdts.152573/)

## 0. Install this kext together with VirtualSMC and Lilu
## 1. Patching DSDT
### 1.1. Patching ALS
### 1.1.1. If your laptop doesn't have ALS
You need to fake one. Apply this patch:
```
into_all device label ALS0 remove_entry;
into scope label _SB insert begin
Device(ALS0)\n
{\n
    Name(_HID, "ACPI0008")\n
    Name(_CID, "smc-als")\n
    Name(_ALI, 150)\n
    Name(_ALR, Package()\n
    {\n
        Package() { 100, 150 },\n
    })\n
}
end;
into method label ALSS parent_label ATKD remove_entry;
into method label ALSC parent_label ATKD remove_entry;
into device label ATKD insert begin
Method (ALSS, 0, NotSerialized)\n
{\n
    Return (^^ALS0._ALI)\n
}
end;
into device label ATKD insert begin
Method (ALSC, 1, NotSerialized)\n
{\n
    // This method does nothing\n
}
end;
```
### 1.1.2. If your laptop has ALS
Apply this patch:
```
into method label ALSS parent_label ATKD remove_entry;
into device label ATKD insert begin
Method (ALSS, 0, NotSerialized)\n
{\n
    If (CondRefOf(^^PCI0.LPCB.EC0.RALS))\n
    {\n
        Return (^^PCI0.LPCB.EC0.RALS ())\n
    }\n
    Return (0x012C)\n
}
end;
```
Then find method `ALSC` and check if it's in device `ATKD`. If not, apply this patch:
```
into method label ALSC parent_label ATKD remove_entry;
into device label ATKD insert begin
Method (ALSC, 0, NotSerialized)\n
{\n
    If (CondRefOf(^^PCI0.LPCB.EC0.ALSC))\n
    {\n
        Return (^^PCI0.LPCB.EC0.ALSC (Arg0))\n
    }\n
    Return (0)\n
}
end;
```
### 1.2. Patching keyboard backlight
Add this  to device `ATKD`:
```
Name (KBPW, Buffer ()
{
    0x00, 0x10, 0x20, 0x30, 0x40, 0x50, 0x60, 0x70, 0x80, 0x90, 0xA0, 0xB0, 0xC0, 0xD0, 0xE0, 0xF0, 0xFF
})

Method (SKBV, 1, NotSerialized)
{
    KBLV = Arg0 / 16;
    <custom code>
    Return (Arg0)
}
```
Replace `<custom code>` with the code in the first `if statement` in method `SLKB`. Also, replace `PWKB` with `KBPW`.

For example, on KabyLake method `SLKB` is:
```
Method (SLKB, 1, NotSerialized)
{
    Store (And (Arg0, 0x7F), KBLV)
    If (And (Arg0, 0x80))
    {
        Store (0x0900, Local0)
        Add (Local0, 0xF0, Local0)
        WRAM (Local0, KBLV)
        Store (DerefOf (Index (PWKB, KBLV)), Local0)
    }
    Else
    {
        Store (Zero, Local0)
    }

    ST9E (0x1F, 0xFF, Local0)
    Return (One)
}
```
Therefore, `<custom code>` would be:
```
    Store (0x0900, Local0)
    Add (Local0, 0xF0, Local0)
    WRAM (Local0, KBLV)
    Store (DerefOf (Index (KBPW, KBLV)), Local0)
```
### 1.3. Patching Fn keys
Reboot after finishing previous part, and check which Fn keys aren't working. Apply patches you need:
```
# Replacing method _Q0A for F1 key to work
into Method label _Q0A replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x5E)\n
    }
end;

# Replacing method _Q0B for F2 key to work
into Method label _Q0B replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x7D)\n
    }
end;

# Replacing method _Q0C for F3 key to work
into Method label _Q0C replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0xC5)\n
    }
end;

# Replacing method _Q0D for F4 key to work
into Method label _Q0D replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0xC4)\n
    }
end;

# Replacing method _Q0E for F5 key to work
into Method label _Q0E replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x20)\n
    }
end;

# Replacing method _Q0F for F6 key to work
into Method label _Q0F replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x10)\n
    }
end;

# Replacing method _Q10 for F7 key to work
into Method label _Q10 replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x35)\n
    }
end;

# Replacing method _Q11 for F8 key to work
into Method label _Q11 replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x61)\n
    }
end;

# Replacing method _Q12 for F9 key to work
into Method label _Q12 replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x6B)\n
    }
end;

# Replacing method _Q13 for F10 key to work
into Method label _Q13 replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x32)\n
    }
end;

# Replacing method _Q14 for F11 key to work
into Method label _Q14 replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x31)\n
    }
end;

# Replacing method _Q15 for F12 key to work
into Method label _Q15 replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x30)\n
    }
end;

# Replacing method _Q76 for ALS toggle A key to work
into Method label _Q76 replace_content begin 
    If (ATKP)\n
    {\n
        \_SB.ATKD.IANE (0x7A)\n
    }
end;

```
## 2. Installing AsusSMCDaemon (only if you have Sleep and Airplane Fn keys)
Run `install_daemon.sh` as root