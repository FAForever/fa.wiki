Tables are extensively discussed in the [main article](Performance-and-Lua-tables) on performance surrounding Lua tables. In this article we'll zoom into the second technique that is discussed in the main article: reduction of hash operations. We will do so by carefully dissecting a small example: we will not only look at the Lua code, but also look at the byte code generated from the Lua code. The former is what we write when we develop, the latter is what the game executes.

The example we will use is the logic surrounding the moving arms of the [UEF Naval factory](https://github.com/FAForever/fa/blob/deploy/fafdevelop/units/UEB0103/UEB0103_script.lua) as it is building a unit. You can find all the changes in [#4704](https://github.com/FAForever/fa/pull/4704). 

Before you continue we highly recommend you to read chapter 7 of [The implementation of Lua 5.0](http://www.lua.org/doc/jucs05.pdf). Chapter 7 is about the virtual machine. In particular figure 5 on page 13 is a useful reference. 

# Background

## Virtual machine

# Performance and hash operations

## Baseline

<table>
<tr>
<td> Lua code </td> <td> Byte code </td>
</tr>
<tr>
<td> 

```lua
StartArmsMoving = function(self)
    TSeaFactoryUnit.StartArmsMoving(self)
    if not self.ArmSlider then
        self.ArmSlider = CreateSlider(self, 'Right_Arm')
        self.Trash:Add(self.ArmSlider)
    end
end,
```

</td>
<td>

```lua
{ table: 201E2708 
  "(  16)    0 - GETUPVAL       1    0    0",
  "(  16)    1 - GETTABLE       1    1  250",
  "(  16)    2 - MOVE           2    0    0",
  "(  16)    3 - CALL           1    2    1",
  "(  17)    4 - GETTABLE       1    0  251",
  "(  17)    5 - TEST           1    1    1",
  "(  17)    6 - JMP            0    9",
  "(  18)    7 - GETGLOBAL      1    2",
  "(  18)    8 - MOVE           2    0    0",
  "(  18)    9 - LOADK          3    3",
  "(  18)   10 - CALL           1    3    2",
  "(  18)   11 - SETTABLE       0  251    1",
  "(  19)   12 - GETTABLE       1    0  254",
  "(  19)   13 - SELF           1    1  255",
  "(  19)   14 - GETTABLE       3    0  251",
  "(  19)   15 - CALL           1    3    1",
  "(  21)   16 - RETURN         0    1    0",
  maxstack=4,
  numparams=1
}
```

</td>
</tr>
</table>

<table>
<tr>
<td> Lua code </td> <td> Byte code </td>
</tr>
<tr>
<td> 

```lua
MovingArmsThread = function(self)
    TSeaFactoryUnit.MovingArmsThread(self)
    while true do
        if not self.ArmSlider then return end
        self.ArmSlider:SetGoal(0, 0, 40)
        self.ArmSlider:SetSpeed(40)
        WaitFor(self.ArmSlider)
        self.ArmSlider:SetGoal(0, 0, 0)
        WaitFor(self.ArmSlider)
    end
end,
```

</td>
<td>

```lua
{ table: 20595AA0 
  "(  24)    0 - GETUPVAL       1    0    0",
  "(  24)    1 - GETTABLE       1    1  250",
  "(  24)    2 - MOVE           2    0    0",
  "(  24)    3 - CALL           1    2    1",
  "(  25)    4 - JMP            0   26",
  "(  26)    5 - GETTABLE       1    0  251",
  "(  26)    6 - TEST           1    1    1",
  "(  26)    7 - JMP            0    1",
  "(  26)    8 - RETURN         0    1    0",
  "(  27)    9 - GETTABLE       1    0  251",
  "(  27)   10 - SELF           1    1  252",
  "(  27)   11 - LOADK          3    3",
  "(  27)   12 - LOADK          4    3",
  "(  27)   13 - LOADK          5    4",
  "(  27)   14 - CALL           1    5    1",
  "(  28)   15 - GETTABLE       1    0  251",
  "(  28)   16 - SELF           1    1  255",
  "(  28)   17 - LOADK          3    4",
  "(  28)   18 - CALL           1    3    1",
  "(  29)   19 - GETGLOBAL      1    6",
  "(  29)   20 - GETTABLE       2    0  251",
  "(  29)   21 - CALL           1    2    1",
  "(  30)   22 - GETTABLE       1    0  251",
  "(  30)   23 - SELF           1    1  252",
  "(  30)   24 - LOADK          3    3",
  "(  30)   25 - LOADK          4    3",
  "(  30)   26 - LOADK          5    3",
  "(  30)   27 - CALL           1    5    1",
  "(  31)   28 - GETGLOBAL      1    6",
  "(  31)   29 - GETTABLE       2    0  251",
  "(  31)   30 - CALL           1    2    1",
  "(  25)   31 - JMP            0  -27",
  "(  33)   32 - RETURN         0    1    0",
  maxstack=6,
  numparams=1
}
```

</td>
</tr>
</table>

<table>
<tr>
<td> Lua code </td> <td> Byte code </td>
</tr>
<tr>
<td> 

```lua
StopArmsMoving = function(self)
    TSeaFactoryUnit.StopArmsMoving(self)
    if not self.ArmSlider then return end
    self.ArmSlider:SetGoal(0, 0, 0)
    self.ArmSlider:SetSpeed(40)
end,
```

</td>
<td>

```lua
{ table: 201E2050 
  "(  36)    0 - GETUPVAL       1    0    0",
  "(  36)    1 - GETTABLE       1    1  250",
  "(  36)    2 - MOVE           2    0    0",
  "(  36)    3 - CALL           1    2    1",
  "(  37)    4 - GETTABLE       1    0  251",
  "(  37)    5 - TEST           1    1    1",
  "(  37)    6 - JMP            0    1",
  "(  37)    7 - RETURN         0    1    0",
  "(  38)    8 - GETTABLE       1    0  251",
  "(  38)    9 - SELF           1    1  252",
  "(  38)   10 - LOADK          3    3",
  "(  38)   11 - LOADK          4    3",
  "(  38)   12 - LOADK          5    3",
  "(  38)   13 - CALL           1    5    1",
  "(  39)   14 - GETTABLE       1    0  251",
  "(  39)   15 - SELF           1    1  254",
  "(  39)   16 - LOADK          3    5",
  "(  39)   17 - CALL           1    3    1",
  "(  40)   18 - RETURN         0    1    0",
  maxstack=6,
  numparams=1
}
```

</td>
</tr>
</table>

## Reduction of hash operations via `self`

## Reduction of hash operations via `_G`

# Other performance improvements

## 
