# 개요
이 프로그램의 기반이 되는 [86Box](https://86box.net/)는 영국의 Sarah Walker가 개발한 [PCem](https://pcem-emulator.co.uk/)의 포크로 PCem의 느린 업데이트와 사용자를 배려하지 않은 악랄한 GUI로 불편함을 겪고 있을 2015년 당시 슬로베니아의 [OBattler](https://github.com/86Box)가 포크하여 지금까지 개발 중인 x86의 아키텍처를 에뮬레이션 해주는 에뮬레이터로, 1981년에 출시된 [IBM PC 5150](https://upload.wikimedia.org/wikipedia/commons/6/69/IBM_PC_5150.jpg)에 탑제된 8088을 비롯하여 8086, 80286, 80386, 80486, 펜티엄 등의 프로세서를 지원한다.

하지만 이 프로그램은 하나의 머신을 이용하여 다른 사용자들이 쉽게 OS들을 사용할 수 있도록 도와주며, 하나의 머신이기 때문에 IBM PC를 에뮬레이션 해주는 PCE와 다를 바는 없으나 CPU 사용 범위나 RAM의 용량을 직접 지정해 줄 수 있어서 다른 사용자들과 차별화된 환경을 제공한다.

# 상세
슈퍼 소켓 7을 이용하여 Pentium 뿐만이 아니라 AMD의 K6-3도 사용 가능하고, AGP를 지원하기 때문에 3dfx의 Voodoo 3 3000을 사용 가능하다. PCI, ISA가 모두 있기 때문에 DOS부터 Windows 까지 다양한 OS를 하나의 머신으로 사용이 가능하다.

* ### 메인보드 사양
AOPen AX59 Pro

칩셋: VIA MVP3
3SDR, 2EDO
2IDE, 1FDD, 1AGP, 4PCI, 2ISA
1MB Pipeline Burst Cache

## 지원 OS
* [IBM PC-DOS](https://ko.wikipedia.org/wiki/PC-DOS) 및 [MS-DOS](https://ko.wikipedia.org/wiki/MS-DOS)와 그 호환 DOS
* [Microsoft](https://ko.wikipedia.org/wiki/%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C%EC%86%8C%ED%94%84%ED%8A%B8) Windows 7 이하
* [BeOS](https://ko.wikipedia.org/wiki/BeOS)
* [OS/2](https://ko.wikipedia.org/wiki/OS/2)
등

## 지원 CPU
* Pentium, Pentium MMX, Mobile Pentium MMX, Pentium OverDrive, Pentium OverDrive MMX, WinChip, WinChip 2, WinChip 2A, K6, K6-2, K6-2+, K6-III, K6-III+

## 지원 그래픽 카드
* 8비트 ISA, 16비트 ISA, PCI, AGP 등 해당 머신에서 지원하는 모든 그래픽 카드

## 지원 사운드 카드
* 8비트 ISA, 16비트 ISA, PCI, AGP 등 해당 머신에서 지원하는 모든 사운드 카드