## 개요
[86Box](https://86box.net/)는 영국의 Sarah Walker가 개발한 [PCem](https://pcem-emulator.co.uk/)의 포크로 PCem의 느린 업데이트와 사용자를 배려하지 않은 악랄한 GUI로 불편함을 겪고 있을 2015년 당시 슬로베니아의 [OBattler](https://github.com/86Box)가 포크하여 지금까지 개발 중인 x86의 아키텍처를 에뮬레이션 해주는 에뮬레이터로, 1981년에 출시된 [IBM PC 5150](https://upload.wikimedia.org/wikipedia/commons/6/69/IBM_PC_5150.jpg)에 탑제된 8088을 비롯하여 8086, 80286, 80386, 80486, 펜티엄 등의 프로세서를 지원한다.

또한 해당 OS에서 가장 최적화된 하드웨어 세팅으로 사전 설치된 OS 환경도 제공하고 있다.

## 상세
[x86](https://ko.wikipedia.org/wiki/X86) 아키텍처로 한정되지만, 같은 x86 아키텍처이면서 일본 NEC의 독자 PC 규격인 [PC-9800 시리즈](https://ko.wikipedia.org/wiki/PC-9800_%EC%8B%9C%EB%A6%AC%EC%A6%88)는 지원하지 않는다. 그 외에도 [PowerPC](https://ko.wikipedia.org/wiki/%ED%8C%8C%EC%9B%8CPC), [MIPS](https://ko.wikipedia.org/wiki/MIPS_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98), [DEC Alpha](https://ko.wikipedia.org/wiki/DEC_%EC%95%8C%ED%8C%8C), [IA64](https://ko.wikipedia.org/wiki/%EC%95%84%EC%9D%B4%ED%85%8C%EB%8B%88%EC%97%84), [ARM](https://ko.wikipedia.org/wiki/ARM_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)의 에뮬레이션도 지원하지 않는다. 이들을 에뮬레이션 하려면 [QEMU](https://ko.wikipedia.org/wiki/QEMU)를 사용하면 된다.

* ### 프로세서 퍼포먼스
상기 서술된 x86 아키텍처 프로세서를 지원하며, Pentium 2 기반 프로세서인 클라매스, 데슈츠, 멘도시노 까지 지원한다.

현시점에서 우리가 일반적으로 사용하는 호스트 CPU의 성능으로 에뮬레이터에서 최대의 성능을 낼 수 있는 프로세서는 [Pentium MMX](https://ko.wikipedia.org/wiki/%ED%8E%9C%ED%8B%B0%EC%97%84#P55C) 166MHz 정도이며, 이것도 [Windows 98](https://ko.wikipedia.org/wiki/%EC%9C%88%EB%8F%84%EC%9A%B0_98)을 설치 했을 때의 얘기이다. 리소스를 보다 적게 잡아먹는 [Windows 95](https://ko.wikipedia.org/wiki/%EC%9C%88%EB%8F%84%EC%9A%B0_95)의 경우에는 Pentium MMX 233이나 [AMD](https://ko.wikipedia.org/wiki/%EC%96%B4%EB%93%9C%EB%B0%B4%EC%8A%A4%ED%8A%B8_%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C_%EB%94%94%EB%B0%94%EC%9D%B4%EC%8B%9C%EC%8A%A4)의 [K6-2](https://en.wikipedia.org/wiki/AMD_K6-2) 정도는 충분히 사용 가능하다.

* ### 그래픽 카드 퍼포먼스
머신 자체에 내장된 그래픽 카드를 제외하고 [ISA](https://ko.wikipedia.org/wiki/ISA_%EB%B2%84%EC%8A%A4)나 [VLB](https://ko.wikipedia.org/wiki/VESA_%EB%A1%9C%EC%BB%AC_%EB%B2%84%EC%8A%A4), [PCI](https://ko.wikipedia.org/wiki/PCI_%EB%B2%84%EC%8A%A4)를 사용하는 그래픽 카드들을 사용 가능하며 [글라이드](https://ko.wikipedia.org/wiki/%EA%B8%80%EB%9D%BC%EC%9D%B4%EB%93%9C)를 지원하는 [3dfx Voodoo](https://ko.wikipedia.org/wiki/3dfx)도 지원한다. 과거에는 3D 가속을 하려면 설정에서 Voodoo를 따로 지정해 줘야 했지만 지금은 Voodoo 3를 지원하기 때문에 Voodoo 3로 그래픽 출력과 3D 가속을 동시에 할 수 있다. 그 외에도 [S3](https://ko.wikipedia.org/wiki/S3_%EA%B7%B8%EB%9E%98%ED%94%BD%EC%8A%A4)이나 [Trident](https://ko.wikipedia.org/wiki/%ED%8A%B8%EB%9D%BC%EC%9D%B4%EB%8D%98%ED%8A%B8_%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%8A%A4), [Tseng](https://ko.wikipedia.org/wiki/Tseng_Labs), [ATI](https://ko.wikipedia.org/wiki/ATI_%ED%85%8C%ED%81%AC%EB%86%80%EB%A1%9C%EC%A7%80%EC%8A%A4), [Cirrus Logic](https://ko.wikipedia.org/wiki/%EC%8B%9C%EB%9F%AC%EC%8A%A4_%EB%A1%9C%EC%A7%81) 등 여러 VGA를 지원한다.

여담으로 한글 ROM이 내장된 [삼보](https://ko.wikipedia.org/wiki/%EC%82%BC%EB%B3%B4%EC%BB%B4%ED%93%A8%ED%84%B0), [삼성](https://ko.wikipedia.org/wiki/%EC%82%BC%EC%84%B1%EC%A0%84%EC%9E%90) 한글 VGA도 구현되어 있으니 한글 MS-DOS 5.0 이하를 구동할 사람들에겐 도움이 될지도 모르겠다.

## 장점
지금은 구하기 힘든 구형 컴퓨터를 에뮬레이터로 그 당시의 하드웨어와 비슷한 환경을 구축할 수 있으며, 당시에 컴퓨터를 사용했던 사람들의 체감을 느껴볼 수 있다는 장점이 있다. 이 외에도 구형 OS, 베타 버전을 설치해서 재밌게 가지고 놀 수도 있다.

[440BX](https://en.wikipedia.org/wiki/Intel_440BX)의 에뮬레이션이 가능함에 따라 [ACPI](https://ko.wikipedia.org/wiki/ACPI)를 필요로 하는 [Windows 7](https://ko.wikipedia.org/wiki/%EC%9C%88%EB%8F%84%EC%9A%B0_7) 설치가 가능하다.

## 단점
소프트웨어로 에뮬레이션하다보니 설치하는 OS와 그 밑에 설치하는 소프트웨어에 따라 퍼포먼스 하락이 심하고, 그마나 퍼포먼스가 잘 나오는 프로세서는 2014년에 출시 된 [Intel](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%85%94)의 [하스웰](https://ko.wikipedia.org/wiki/%ED%95%98%EC%8A%A4%EC%9B%B0_(%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98))과 2017년에 출시 된 [AMD](https://ko.wikipedia.org/wiki/%EC%96%B4%EB%93%9C%EB%B0%B4%EC%8A%A4%ED%8A%B8_%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C_%EB%94%94%EB%B0%94%EC%9D%B4%EC%8B%9C%EC%8A%A4)의 [라이젠](https://ko.wikipedia.org/wiki/%EB%9D%BC%EC%9D%B4%EC%A0%A0) 이후의 데스크탑 기준 Pentium MMX 166MHz 정도라는 것이다. 이 외에도 완벽한 하드웨어 에뮬레이션이 아니라서 실제로 [파이프라인 버스트 캐시](https://en.wikipedia.org/wiki/Pipeline_burst_cache)가 메인보드에 내장되어 있다 하더라도 에뮬레이터에서는 캐시가 없는 것으로 나온다. 처음부터 캐시가 있다고 BIOS와 PCB에 설계된 메인보드라면(메인보드에 따라 캐시가 납땜 되어 있는 경우와 슬롯에 장착해야하는 경우가 있음) 제대로 나오지만 사실 이 캐시도 제대로 동작하는지는 전혀 알 수 없다.

## 지원 OS
* [IBM PC-DOS](https://ko.wikipedia.org/wiki/PC-DOS) 및 [MS-DOS](https://ko.wikipedia.org/wiki/MS-DOS)와 그 호환 DOS
* [Microsoft](https://ko.wikipedia.org/wiki/%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C%EC%86%8C%ED%94%84%ED%8A%B8) Windows 7 이하
* [BeOS](https://ko.wikipedia.org/wiki/BeOS)
* [OS/2](https://ko.wikipedia.org/wiki/OS/2) 등

## 지원 CPU
* [8086](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%85%94_8086)/[8088](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%85%94_8088)
* [80286](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%85%94_80286)
* [80386](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%85%94_80386)
* [80486](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%85%94_80486)
* [Pentium(P5, P54, P54C)](https://ko.wikipedia.org/wiki/%ED%8E%9C%ED%8B%B0%EC%97%84#P5,_P54,_P54C)
* [Pentium MMX(P55C)](https://ko.wikipedia.org/wiki/%ED%8E%9C%ED%8B%B0%EC%97%84#P55C)
* [Pentium Pro](https://ko.wikipedia.org/wiki/%ED%8E%9C%ED%8B%B0%EC%97%84_%ED%94%84%EB%A1%9C)
* [Pentium 2](https://ko.wikipedia.org/wiki/%ED%8E%9C%ED%8B%B0%EC%97%84_II)
* [Celeron](https://ko.wikipedia.org/wiki/%EC%85%80%EB%9F%AC%EB%A1%A0#%ED%8E%9C%ED%8B%B0%EC%97%84_II_%EA%B3%84%EC%97%B4_%EC%85%80%EB%9F%AC%EB%A1%A0)
* 위 CPU의 호환 CPU 와 FPU

## 지원 그래픽 카드
* [Trident](https://ko.wikipedia.org/wiki/%ED%8A%B8%EB%9D%BC%EC%9D%B4%EB%8D%98%ED%8A%B8_%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%8A%A4)
* [Cirrus Logic](https://ko.wikipedia.org/wiki/%EC%8B%9C%EB%9F%AC%EC%8A%A4_%EB%A1%9C%EC%A7%81)
* [Tseng Labs](https://ko.wikipedia.org/wiki/Tseng_Labs)
* [3dfx Voodoo](https://ko.wikipedia.org/wiki/3dfx)
* [S3 Graphics](https://ko.wikipedia.org/wiki/S3_%EA%B7%B8%EB%9E%98%ED%94%BD%EC%8A%A4)
* [CGA](https://ko.wikipedia.org/wiki/%EC%BB%AC%EB%9F%AC_%EA%B7%B8%EB%9E%98%ED%94%BD%EC%8A%A4_%EC%96%B4%EB%8C%91%ED%84%B0)
* [MDA](https://ko.wikipedia.org/wiki/%EB%AA%A8%EB%85%B8%ED%81%AC%EB%A1%AC_%EB%94%94%EC%8A%A4%ED%94%8C%EB%A0%88%EC%9D%B4_%EC%96%B4%EB%8C%91%ED%84%B0)
* [EGA](https://ko.wikipedia.org/wiki/%EA%B0%95%ED%99%94_%EA%B7%B8%EB%9E%98%ED%94%BD_%EC%96%B4%EB%8C%91%ED%84%B0)
* [Hercules](https://ko.wikipedia.org/wiki/%ED%97%88%ED%81%98%EB%A0%88%EC%8A%A4_%EA%B7%B8%EB%9E%98%ED%94%BD_%EC%B9%B4%EB%93%9C) 등

## 지원 사운드 카드
* [Sound Blaster 16](https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9A%B4%EB%93%9C_%EB%B8%94%EB%9D%BC%EC%8A%A4%ED%84%B0_16)
* [Sound Blaster Pro](https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9A%B4%EB%93%9C_%EB%B8%94%EB%9D%BC%EC%8A%A4%ED%84%B0#%EC%82%AC%EC%9A%B4%EB%93%9C_%EB%B8%94%EB%9D%BC%EC%8A%A4%ED%84%B0_%ED%94%84%EB%A1%9C)
* [Sound Blaster AWE32](https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9A%B4%EB%93%9C_%EB%B8%94%EB%9D%BC%EC%8A%A4%ED%84%B0_AWE32)
* [Sound Blaster AWE64](https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9A%B4%EB%93%9C_%EB%B8%94%EB%9D%BC%EC%8A%A4%ED%84%B0_AWE64)
* [Adlib](https://ko.wikipedia.org/wiki/%EC%95%A0%EB%93%9C%EB%A6%BD_(%EA%B8%B0%EC%97%85))
* Crystal
* [Ensoniq Audio](https://ko.wikipedia.org/wiki/%EC%97%94%EC%86%8C%EB%8B%89_%EC%98%A4%EB%94%94%EC%98%A4PCI)
* [C-Media](https://ko.wikipedia.org/wiki/C-Media) 등

## 사전 설치된 환경
* ### Windows 95
CPU: Intel Pentium MMX 166MHz<br>
M/B: AOpen AX59 Pro<br>
RAM: 128MB<br>
FDD: A 3.5inch 1.44MB, B 5.25inch 1.2MB<br>
VGA: 3dfx Voodoo 3 3000 AGP<br>
HDD: 4GB<br>
SOUND: Creative Sound Blaster AWE64<br>
OS: Microsoft Windows 95 OSR 2.5 Korean Full<br>
![20220524-231812-17017](https://user-images.githubusercontent.com/58142826/170062748-57d2f591-c626-42a7-bf49-2ae5a2e438e2.png)
* ### MS-DOS
CPU: Intel 486DX2-66<br>
Machine: Samsung SPC-7700P-LW<br>
RAM: 16MB<br>
FDD: A 3.5inch 1.44MB, B 5.25inch 1.2MB<br>
VGA: Tseng Labs ET4000AX<br>
HDD: 324MB<br>
SOUND: Creative Sound Blaster 16<br>
OS: Microsoft MS-DOS 6.22 English<br>
![20220525-001627-246246](https://user-images.githubusercontent.com/58142826/170072132-a177df18-25b1-44ac-859e-ed6a0f0e753f.png)