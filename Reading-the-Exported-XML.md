### Getting the information you need
##### Getting the list of images to load
    Each Animation node contains the attribute "FileName" which corresponds to that animation's image file.
##### Getting the UV data for part of an image
    Each Animation node contains the sub-node "Size" with attributes the width and height of it's image file.
    Each Image node contains the sub-nodes "Size" and "Position".
```C#
double top = (double)Image.Position.Y / (double)Animation.Size.Height;
double left = (double)Image.Position.X / (double)Animation.Size.Width;
double bottom = ( (double)Image.Position.Y + (double)Image.Size.Height ) / (double)Animation.Size.Height;
double right = ( (double)Image.Position.X + (double)Image.Size.Width) / (double)Animation.Size.Width;
```

### Example of exported XML
```XML
﻿<?xml version="1.0" encoding="utf-8"?>
<SpriteSheet Padding="5" Count="3">
  <Animation Name="One Box" FileName="Test_0.png">
    <Size Width="52" Height="52" />
    <Sprites Count="1">
      <Image Name="Box A">
        <Size Width="42" Height="42" />
        <Position X="5" Y="5" />
      </Image>
    </Sprites>
  </Animation>
  <Animation Name="Two Box" FileName="Test_1.png">
    <Size Width="99" Height="52" />
    <Sprites Count="2">
      <Image Name="Box A">
        <Size Width="42" Height="42" />
        <Position X="5" Y="5" />
      </Image>
      <Image Name="Box B">
        <Size Width="42" Height="42" />
        <Position X="52" Y="5" />
      </Image>
    </Sprites>
  </Animation>
  <Animation Name="Three Box" FileName="Test_2.png">
    <Size Width="146" Height="52" />
    <Sprites Count="3">
      <Image Name="Box A">
        <Size Width="42" Height="42" />
        <Position X="5" Y="5" />
      </Image>
      <Image Name="Box B">
        <Size Width="42" Height="42" />
        <Position X="52" Y="5" />
      </Image>
      <Image Name="Box C">
        <Size Width="42" Height="42" />
        <Position X="99" Y="5" />
      </Image>
    </Sprites>
  </Animation>
</SpriteSheet>
```