This documents the alternative drivers used in MTG Studio for database acceess.

We execute 10 consequitive runs on Windows 11 Home (version 10.0.26200.6899)
Machine: Asus ROG Flow Z13 16GB ram, i5-125000H (2.5 GHz), 12 Cores, 16 Logical Processors
Card Pool size: 110'039 cards

| Achitecture | OS  | Bits | Lib | Database Driver | Executable Size (MB) | Memory Footprint (MB)  | Time to Load All Cards (seconds) | Commment |
|-------------|-----|------|-----|-----------------|----------------------|------------------------|----------------------------------|----------|
| x64         | Win | 32   | VCL | Mormot 3.40.0   | value4               | value5                 | value6                           | Default driver |
| x64         | Win | 32   | VCL | Mormot 3.7.2    | value1               | value2                 | value3                           |
| x64         | Win | 32   | VCL | DBExpress 3.8.10.2 | | | | |
| x64         | Win | 32   | VCL | FireDAC 3.42.0  | | | | |
| x64         | Win | 64   | VCL | DBExpress ?     | | | | |
| x64         | Win | 64   | VCL | FireDAC ?       | | | | |
| x64         | Win | 32   | FMX | DBExpress ?     | | | | |
| x64         | Win | 32   | FMX | FireDAC ?       | | | | |
| x64         | Win | 64   | FMX | DBExpress ?     | | | | |
| x64         | Win | 64   | FMX | FireDAC ?       | | | | |

