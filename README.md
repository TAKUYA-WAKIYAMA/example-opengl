

# 環境構築

```Shell
$system_profiler SPHardwareDataType | grep -E "Model Name|Processor|Memory"
>>>
      Model Name: MacBook Air
      Processor Name: Quad-Core Intel Core i7
      Processor Speed: 1.2 GHz
      Number of Processors: 1
      Memory: 16 GB



$system_profiler SPDisplaysDataType
>>>
Graphics/Displays:

    Intel Iris Plus Graphics:

      Chipset Model: Intel Iris Plus Graphics
      Type: GPU
      Bus: Built-In
      VRAM (Dynamic, Max): 1536 MB
      Vendor: Intel
      Device ID: 0x8a51
      Revision ID: 0x0007
      Metal Support: Metal 3
      Displays:
        Color LCD:
          Display Type: Built-In Retina LCD
          Resolution: 2560 x 1600 Retina
          Framebuffer Depth: 30-Bit Color (ARGB2101010)
          Main Display: Yes
          Mirror: Off
          Online: Yes
          Automatically Adjust Brightness: Yes
          Connection Type: Internal
```

以下の記事を参考にした
https://zenn.dev/k41531/articles/aa375915ce4e8c



# How to build/run using VScode

- build: `cmd + shift + b`
- run: `./app`