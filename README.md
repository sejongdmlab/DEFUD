# DEFUD

This article provides executables of all frameworks and all datasets used in our research of Damped Dynamic Profit Utility Pattern Mining.

The executables include all the frameworks, such as DEFUD, IncDEFIM, ILDHUP*, DHUPL*, dPULM*, DUOCA*, PIDUL* and dPIHAUPA* and all the datasets which are used in our experiment: DataCo, E-Shop, QPMP, SIEC, Accidents, Mushroom, Retail, Kosarak, and T10N10KD1000K—T30N30KD1000K.

All executables were compiled to run on 64-bit architectures.

Please refer to the following guide:

1. Note that the name of the executable for each algorithm is as follows:

| Original Name   | DEFUD | IncDEFIM | ILDHUP* | DHUPL* | dPULM* | DUOCA* | PIDUL* | dPIHAUPA* |
| --------------- | ----- | -------- | ------- | ------ | ------ | ------ | ------ | --------- |
| Executable Name | DEFUD | IncDEFIM | ILDHUP  | DHUPL  | dPULM  | DUOCA  | PIDUL  | dPIHAUPA  |

2. The parameters of the executables are as follows:

 for DEFUD, ILDHUP*, DHUPL*, dPULM*, DUOCA*, PIDUL*, and dPIHAUPA*
```bash
[0]          [1]            [2]                              [3]                            [4]                     [5]
[Executable] [Threshold(%)] [Dynamic Profit Data Path(.txt)] [Total Number of Transactions] [Total Number of Items] [Decaying Factor]
```

for IncDEFIM
```bash
[0]          [1]            [2]                              [3]                            [4]                    
[Executable] [Threshold(%)] [Dynamic Profit Data Path(.txt)] [Total Number of Transactions] [Total Number of Items]
```

3. Next, the file name and the parameters of each dataset are as follows:

|  Dataset     | Database Size     | Number of Items | Average Transaction Length |
| ------------ | ----------------- | --------------- | -------------------------- |
| DataCo       | 172,933           | 4,441           | 18.0                       |
| E-Shop       | 164,474           | 24,564          | 13.0                       |
| QPMP         | 737,453           | 206             | 23.0                       |
| SIEC         | 35,040            | 68              | 8.0                        |
| Accidents    | 340,183           | 468             | 33.8                       |
| Mushroom     | 8,124             | 119             | 23.0                       |
| Retail       | 88,162            | 16,469          | 10.3                       |
| Kosarak      | 990,002           | 41,270          | 8.1                        |
| T10N10KD1000K| 1,000,000         | 10,000          | 10.0                       |
| T15N15KD1000K| 1,000,000         | 15,000          | 15.0                       |
| T20N20KD1000K| 1,000,000         | 20,000          | 20.0                       |
| T25N25KD1000K| 1,000,000         | 25,000          | 25.0                       |
| T30N30KD1000K| 1,000,000         | 30,000          | 30.0                       |

The datasets can be found at https://drive.google.com/file/d/1u3m2mjnazIKyC7IrOq5YGQ4Niat1S97L/view?usp=sharing.

4. For example
```bash
DEFUD.exe 0.09  ..\Data\SIEC.txt 35040 68 0.999992909
```
will run DEFUD on SIEC, with the threshold set at minimum utility : 0.09% and decaying factor : 0.999992909
```bash
IncDEFIM.exe 7 ..\Data\Mushroom.txt 8124 119
```
will run IncDEFIM on Mushroom, with the threshold set at minimum utility : 7%

5. The output directory "/out" is required for writing result patterns for all algorithms.