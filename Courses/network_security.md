# 🛡️ 네트워크 보안

**커리큘럼**

1. [트래픽 흐름 이해](#1-트래픽-흐름-이해)
    - [네트워크 주소](#1-네트워크-주소)
    - [전송모드(Cast 모드)](#2-전송모드)
    - [계층별 장비](#3-계층별-장비)
    - [DNS(Domain Name System)](#4-dnsdomain-name-system)
    - [트래픽 흐름](#5-트래픽-흐름)
2. [TCP/IP 프로토콜 분석](#2-tcpip-프로토콜-분석)
    - [OSI 7 참조모델](#1-osi-7-참조모델)
    - [TCP/IP 프로토콜 스택](#2-tcpip-프로토콜-스택)
    - [TCP(Transmission Control Protocol)](#3-tcptransmission-control-protocol)
    - [UDP(User Datagram Protocol) Header](#4-udpuser-datagram-protocol-header)
    - [IP(Internet Protocol) Header](#5-ipinternet-protocol-header)
    - [ICMP(Internet Control Message Protocol)](#6-icmpinternet-control-message-protocol)
    - [LAN](#7-lan)
    - [Ethernet Frame](#8-ethernet-frame)
    - [ARP(Address Resolution Protocol) Header](#9-arpaddress-resolution-protocol-header)
3. [Sniffing 환경구성과 Wireshark](#3-sniffing-환경구성과-wireshark)
    - [Wireshark](#1-wireshark)
    - [LAN card 모드](#2-lan-card-모드)
    - [Packet Sniffing 환경](#3-packet-sniffing-환경)
    - [Wireshark 필터](#4-wireshark-필터)
    - [네트워크 보안 실습 환경 구성](#5-네트워크-보안-실습-환경-구성)
4. [네트워크 공격](#4-네트워크-공격)
    - [정보보안의 기본 3대 요소](#정보보안의-기본-3대-요소)
    - [CIA를 기반한 공격 유형 분류](#cia를-기반한-공격-유형-분류)
    - [Scanning](#1-scanning)
    - [Spoofing](#2-spoofing)
    - [Sniffing](#3-sniffing)
    - [Session Hijacking](#4-session-hijacking)
    - [MITM(Man-In-The Middle)](#5-mitmman-in-the-middle)
    - [Evil Twin(이블트윈)](#6-evil-twin이블트윈)
    - [서비스 거부 공격(DoS, Denial of Service)](#7-서비스-거부-공격dos-denial-of-service)
5. [사내망과 보안망 구성](#6-사내망과-보안망-구성)
    - [네트워크 서비스](#1-네트워크-서비스)
    - [사내망 구성 이해](#2-사내망-구성-이해)
    - [보안망 구성 이해](#3-보안망-구성-이해)

---

# 1. 트래픽 흐름 이해

네트워크 보안
- Day 1. 네트워크 일반(개요)
- Day 2~3. TCP/IP 스택 프로토콜 패킷분석 => Wireshark
- Day 4~5. 네트워크 공격 패킷 분석
    - 네트워크 공격 실습
- Day 6~7. NIDS 관제룰

![1797167752619](image/network_security/1797167752619.png)

기업 환경의 기본 네트워크 구성은 각 지점의 근거리 통신망(LAN)과 지점 간을 연결하는 광역 통신망(WAN)으로 나뉜다.

- 좌측 LAN(서울 본사, `192.168.1.0/24`): `Gateway-1`(`Fa0/0: 192.168.1.254/24`) - `SWITCH-1` - PC `A`(`192.168.1.10`), PC `B`(`192.168.1.20`)
- 중앙 WAN 구간: 통신사업자(예: KT)가 본사와 지사 게이트웨이 사이를 연결하는 구간이다. 구름 모양 기호를 무조건 공용 인터넷(Internet)으로 단정하지 않고, 본·지사 연결 WAN 구간으로 구분한다.
- 우측 LAN(대전 지사, `192.168.5.0/24`): `Gateway-2`(`Fa0/0: 192.168.5.254/24`) - `SWITCH-2` - PC `C`(`192.168.5.10`)

## 1) 네트워크 주소

네트워크 통신에서는 OSI 7계층 기준으로 4가지 주소를 사용한다.

| 계층 | 주소 명칭 | 성격 및 용도 | 구성 |
| --- | --- | --- | --- |
| 2계층 | MAC Address | 물리적 주소 · LAN 구간 통신 | 제조회사 + 일련번호 |
| 3계층 | IP Address | 논리적 주소 · WAN 및 망 간(LAN↔LAN) 통신 | 네트워크 ID + 호스트 ID |
| 4계층 | Port Number | 서비스·애플리케이션 식별 및 데이터 송수신 번호 | - |
| 7계층 | FQDN | 문자 주소 · 사람이 기억하기 쉬운 호스트 식별자 | 호스트명 + 도메인명 |

> MAC / IP / FQDN 모두 **그룹주소 + 고유번호(명)** 구조이다.

### 논리적 주소(3계층 주소)

논리적 주소에는 AppleTalk, IPX, IP 등 여러 체계가 있으며, 현재 PC 환경에서 사용하는 3계층 주소가 IP Address이다.
- IP address 구성: `Network ID(그룹 주소) + Host ID(일련번호)`
- Subnet Mask 기능: IP address의 Network ID와 Host ID를 구분한다.
    - IP 주소만으로는 Network ID와 Host ID의 경계를 구분할 수 없으므로 반드시 서브넷 마스크를 함께 사용한다.
- Network ID 계산 공식: `IP Address & Subnet Mask = Network ID`
    - 간이 계산 규칙: `255 == 1`, `& == ×`
        - 255는 1, &는 곱셈으로 생각
    - 예시: `192.168.1.10 & 255.255.255.0 = 192.168.1.0` (`192.168.1.0` 망의 10번째 PC)
    - 네트워크 ID는 `192.168.1`처럼 끝자리를 생략하지 않고 연산 결과 그대로 `.0`까지 포함해 `192.168.1.0`으로 표기한다.
    
#### Windows 네트워크 설정 및 `ipconfig` 확인

실행창에서 `ncpa.cpl`을 입력해 네트워크 연결 창을 열고 `인터넷 프로토콜 버전 4(TCP/IPv4)` 속성에서 IP 주소, 서브넷 마스크, 기본 게이트웨이, DNS 서버 주소를 확인한다.

```
이더넷 어댑터 이더넷:
   IPv4 주소 . . . . . . . . . : 192.168.200.131
   서브넷 마스크 . . . . . . . : 255.255.255.0
   기본 게이트웨이 . . . . . . : 192.168.75.1

무선 LAN 어댑터 Wi-Fi:
   미디어 상태 . . . . . . . . : 미디어 연결 끊김
```
- `이더넷 어댑터`는 유선 LAN 카드, `무선 LAN 어댑터`는 무선 LAN 카드이며 그 뒤의 텍스트(`이더넷`, `Wi-Fi` 등)가 어댑터 이름이다.
- 위 예시 PC(`192.168.75.20` / `255.255.255.0`)는 `192.168.200.0` 망의 131번째 호스트이다.

#### 내부망과 외부망

일반적으로 폐쇄망을 내부망이라 부르기도 하지만, 트래픽 흐름 분석에서는 송신자와 수신자의 Network ID 일치 여부로 구분한다.
- 송신자: 데이터를 보내는 측 / 수신자: 데이터를 받는 측

![1797168878730](image/network_security/1797168878730.png)

- 내부망: 송신자와 수신자의 Network ID가 동일 (예: `192.168.1.10` ↔ `192.168.1.20`)
- 외부망: 송신자와 수신자의 Network ID가 다름 (예: `192.168.1.10` ↔ `192.168.5.10`)
- 데이터 전송 전 수신지가 내부망인지 외부망인지 판단하고 통신 사전 준비를 수행하는 주체는 송신자 PC의 운영체제(OS)다(OS의 주요 기능: 파일 관리, 스케줄링, 네트워크 관리).

### 물리적 주소(2계층 주소)

랜카드(NIC, Network Interface Card)는 Token Ring, FDDI, Ethernet 등 여러 종류가 있으며, 현재 사용하는 Ethernet Card의 48비트 하드웨어 주소(LAN 카드에 부여된 주소)가 MAC Address이다.

![1797169483704](image/network_security/1797169483704.png)

- 길이 및 표기: 48비트 = 16진수 12자리 (예: `00-40-D0-15-81-C5`). IP와 달리 구분자 규칙이 엄격하지 않아 `00-40-D0-...`, `00:40:D0:...`, `0040.D015.81C5` 등이 혼용된다.
    - (한 자리 = 4bit) * 12자리 = 48비트
- 구조:
    - 1~24비트(앞 6자리): 제조회사 식별번호(OUI / Vendor Code), IEEE가 라이선스를 통해 관리 (예: Intel `00-A0-C9`, 3Com `00-50-DA`, Realtek `00-40-D0`)
    - 25~48비트(뒤 6자리): 카드의 일련번호
- `ipconfig /all` 확인 예시: `Realtek PCIe GbE Family Controller`의 물리적 주소 `74-D4-DD-3C-93-D7`에서 앞 `74-D4-DD`는 Realtek에 할당된 OUI, 뒤 `3C-93-D7`은 일련번호다.
    ```
    ipconfig/all
    무선 LAN 어댑터 Wi-Fi:

    연결별 DNS 접미사. . . . :
    설명. . . . . . . . . . . . : Intel(R) Wi-Fi 6 AX201 160MHz
    물리적 주소 . . . . . . . . : 04-EC-D8-A3-4D-DC
    DHCP 사용 . . . . . . . . . : 예
    자동 구성 사용. . . . . . . : 예
    링크-로컬 IPv6 주소 . . . . : fe80::3e9f:c5fc:dcbd:7277%10(기본 설정)
    IPv4 주소 . . . . . . . . . : 192.168.200.131(기본 설정)
    서브넷 마스크 . . . . . . . : 255.255.255.0
    임대 시작 날짜. . . . . . . : 2026년 12월 7일 월요일 오전 8:41:49
    임대 만료 날짜. . . . . . . : 2026년 12월 7일 월요일 오전 11:41:59
    기본 게이트웨이 . . . . . . : 192.168.200.254
    DHCP 서버 . . . . . . . . . : 192.168.200.254
    DHCPv6 IAID . . . . . . . . : 419753176
    DHCPv6 클라이언트 DUID. . . : 00-01-00-01-32-71-DB-EB-74-D4-DD-3C-44-6B
    DNS 서버. . . . . . . . . . : 1.214.68.2
                                    61.41.153.2
    Tcpip를 통한 NetBIOS. . . . : 사용
    ```
- 7번째 비트 - U/L 비트 (Universally / Locally Administered): 첫 번째 바이트(`0000 00[0]0`)의 왼쪽에서 7번째 비트로 주소 관리 주체를 구분한다.
    - `0` (전역 관리, Universal / 공인 MAC): IEEE가 공식 할당한 고유 하드웨어 MAC 주소
    - `1` (지역 관리, Local / 사설 MAC): 사용자가 소프트웨어적으로 변경하거나 가상화 환경(VMware·가상 랜카드)등에서 임의로 할당해 사용하는 주소



### FQDN(Fully Qualified Domain Name, 7계층 주소)

FQDN(Fully Qualified Domain Name)은 `Host Name + Domain Name`으로 구성된 문자 주소다.

![1797169691096](image/network_security/1797169691096.png)

- 예시: `test.com` 도메인 영역 안에 서버 호스트 `www.test.com`, `ftp.test.com`, `smtp.test.com`과 클라이언트 호스트 `gildong.test.com`이 존재한다.
    - `www.test.com` → 호스트명 `www` + 도메인명 `test.com` (같은 도메인에 `ftp`, `smtp`, `gildong` 등)
- 호스트명 명명 관례: 기업 서버는 `www`, `ftp`, `smtp`처럼 프로토콜명을 호스트명으로 써서 주소만 보고 역할을 파악할 수 있게 하고, 개인 페이지나 클라이언트 PC는 개인 계정명을 사용하는 경우가 많다.
- 서버 vs 클라이언트 보유 주소 개수:
    - 실제 통신 필수 주소: 2계층(MAC)과 3계층(IP) 주소 2개다. FQDN은 네트워크 통신 자체에는 필요하지 않다.
    - 서버(3개 보유: FQDN, IP, MAC): 사람이 숫자 IP보다 문자 주소를 기억하기 쉬우므로 서비스 접근성과 고객 유치를 위해 도메인 비용을 들여 FQDN을 함께 운영한다.
    - 클라이언트(2개 보유: IP, MAC): 도메인을 운영할 필요가 없으므로 IP와 MAC만 사용한다.

### MAC/IP/FQDN Address

- 세 주소 체계의 공통 구조 (`그룹 주소 + 고유번호/명`):
    - MAC = `제조회사(OUI) + 일련번호`
    - IP = `네트워크 ID + 호스트 ID`
    - FQDN = `호스트명 + 도메인명`

![1797169931566](image/network_security/1797169931566.png)

### 주소 변환 프로토콜과 보안 관점

네트워크 주소와 관련된 핵심 서비스 프로토콜은 `DNS`, `ARP`, `DHCP`, `NAT` 4가지다.

| 변환 방향 | 담당 프로토콜 | 특징 |
| --- | --- | --- |
| 문자 주소(FQDN)를 기반으로 (수신지) IP를 찾아주는 것 | DNS | 정방향 조회 |
| IP를 기반으로 문자 주소(FQDN)를 찾아주는 것 | DNS | 역방향 조회 (양방향 모두 DNS가 담당) |
| IP를 기반으로 (수신지) MAC Address를 찾아주는 것 | ARP | IP와 MAC은 1:1 대응 |
| MAC Address를 기반으로 IP를 찾아주는 것 | RARP | Reverse ARP (별도 프로토콜로 분리) |

DNS, ARP, DHCP는 네트워크에서 상시 동작하는 기본 프로토콜이므로 취약점을 노린 공격이 빈번하다. 보안 분석은 ① 운영 체계 이해 → ② 취약점 확인 → ③ 대응 방안 수립 순서로 접근한다.
    - 네트워크 보안 = 네트워크 해킹 기술 + 대응방안


### 포트번호(4계층 주소)

포트 번호(Port Number)는 데이터를 송수신하는 서비스·애플리케이션을 식별하기 위해 부여하는 16비트 번호(`0 ~ 65535`, $2^{16}$=65,536개)이다.
- 아파트 비유 (`192.168.1.10:80`): IP 주소는 아파트 번지(건물 정문까지 도착), 포트 번호는 세대 호수(최종 프로그램까지 전달)에 해당한다.
- Process ID(PID)와 포트 번호의 차이
    | 구분 | 부여 대상 | 예시 |
    | --- | --- | --- |
    | Process ID (PID) | 실행되어 CPU를 배당받는 모든 프로그램 | 계산기, 메모장, 크롬, 멜론, MS Word |
    | 포트 번호 | 네트워크를 통해 데이터를 송수신하는 프로그램에만 부여 | 크롬, 멜론, MS 365(클라우드 연동 시) / 계산기·단독 실행 Word는 미부여 |

#### 포트 번호 3대 분류

| 분류 | 범위 | 설명 및 관리 방식 | 성향 및 예시 |
| --- | --- | --- | --- |
| Well-Known Port | `0 ~ 1023` | ICANN이 특정 애플리케이션용으로 미리 예약한 포트 · 주로 서버 프로그램에 관리자가 설정 | · 영구적인 성향이 강하기 때문에 static 성향이 있다.<br>· HTTP(`80`), HTTPS(`443`), FTP(`20/21`), SSH(`22`), Telnet(`23`), SMTP(`25`), DNS(`53`) |
| Registered Port | `1024 ~ 49151` | 신규 애플리케이션에 등록해서 사용할 수 있는 포트이다. public 하게 사용할 신규 서버 애플리케이션은 IANA에 가서 등록해야 한다. 사내 전용 앱은 IANA에 가서 등록하지 않고 사용할 수 있다. | 신규 서비스 서버(예: 메신저 서버) |
| Dynamic Port | `49152 ~ 65535` | 주로 클라이언트 프로그램에 **운영체제**가 부여하는 동적 포트이다. 자동으로 할당하고 임시로 회수하고 다시 배정할 수 있기 때문에 동적 포트라고 한다. 개인적인 목적으로 사용할 수 있다. | 동적(임시) 성향 · 크롬 탭 3개 실행 시 각각 `50010`, `50020`, `50030` 할당 후 탭 종료 시 회수·재할당한다. 크롬을 실행해서 3개의 탭을 실행하면 3개의 프로그램처럼 느껴지지만, 작업관리자에서 종료하면 다 같이 종료되기 때문에 1개의 프로그램처럼 느껴지기도 한다. |
- 서버·클라이언트 포트 대역 구분은 위반 시 통신이 금지되는 강제 규정은 아니지만, 원활한 통신과 역할 식별을 위한 묵시적 규율이다.
- 송신·수신 포트 쌍 전환: 클라이언트가 `192.168.10.10:50010`에서 웹 서버 `200.10.10.10:80`으로 요청을 보내면, 서버의 응답 패킷은 송신지 `200.10.10.10:80`, 수신지 `192.168.10.10:50010`으로 주소 쌍이 맞바뀐다.<br>
    ![1797171180647](image/network_security/1797171180647.png)<br>
    ![1797171193986](image/network_security/1797171193986.png)

#### `services` 파일과 포트 지정 우선순위

Well-Known Port의 본질은 "클라이언트에게 잘 알려진 포트"라는 점이다. 브라우저에 `http://www.test.com`을 입력하면 클라이언트 OS가 아래 파일에서 `http`에 대응하는 `80`을 조회해 목적지 포트를 자동으로 붙인다.

- 파일 경로: `C:\Windows\System32\drivers\etc\services`
    - 운영체제가 세팅해 놓은 well-known port이다.
        | 서비스 | 포트/프로토콜 | 별칭 | 설명 |
        | --- | --- | --- | --- |
        | ftp-data | 20/tcp | | FTP, data |
        | ftp | 21/tcp | | FTP, control |
        | ssh | 22/tcp | | SSH Remote Login Protocol |
        | telnet | 23/tcp | | |
        | http | 80/tcp | www, www-http | World Wide Web |
        | https | 443/tcp | MCom | HTTP over TLS/SSL |
        | https | 443/udp | MCom | HTTP over TLS/SSL |
    - "일반적으로 ~번 포트로 정의되어 있다"고 말한다.
- 두 프로그램 사이에 데이터 통신을 주고 받으며 작업을 하면 포트번호를 부여받아야 하지만, 단독으로(stand-alone) 처리되는 경우 포트번호가 부착되지 않는다. 
- Q. ms word는 포트번호가 필요할까?<br>
    A. 클라우드를 사용하지 않는 경우 포트 번호가 없겠지만, ms365와 같은 프로그램에서 사용하면 포트번호도 부착되어서 관리한다.
- Q. 멜론은 포트번호가 필요할까?<br>
    A. 멜론 서버로부터 데이터를 주고 받으므로 포트 번호가 필요하다.
- Q. 내 컴퓨터에 설치되어 있는 모든 프로그램들은 포트번호를 반드시 가지고 있다.( O, X )<br>
    A. X. 포트 번호가 있는 프로그램도 있고, 없는 프로그램도 있다.
- Q. Apache 포트 번호를 관리자가 8,000번으로 세팅해도 된다?<br>
  A. 관리자가 설정하기 때문에 세팅은 해도 되지만, 클라이언트는 헷갈릴 것이다. <br>
    → 원활한 웹서비스가 제공되지 못할 것이다.<br>
    하지만 사이트 리뉴얼 시 일반 고객 접근을 막기 위해 웹 서버 포트를 임시로 `8000`번으로 바꾸고, 내부 담당자만 `http://www.naver.com:8000`처럼 포트를 직접 명시해 점검한다. URL에 수동으로 명시한 포트(`:8000`)가 `services` 파일의 자동 조회(`80`)보다 1순위로 우선 적용된다.<br>
    → 이 경우 http://www.naver.com/:8000 을 수동으로 입력해줘야 한다.

## 2) 전송모드

| 전송 모드 | 송신지 : 수신지 관계 | 대상 범위 | DNS / ARP 필요 여부 |
| --- | --- | --- | --- |
| Unicast | `1 : 1` | 특정 1개 호스트 | DNS(수신 IP), ARP(수신 MAC) 필요 |
| Broadcast | `1 : m` | 불특정 다수 전체 | DNS, ARP 불필요 (OS가 자동 세팅) |
| Multicast | `1 : n` | 특정 다수 그룹 | ARP 불필요 (IP→MAC 자동 매핑) |

- 캐스트 모드에서 송신자 개수는 항상 1로 보므로, 전송 모드는 송신지 주소가 아니라 수신지 주소를 기준으로 판별한다.
- 보안관제의 핵심 업무인 패킷 분석에서는 망 내에 흐르는 패킷이 어느 전송 모드인지 즉시 구분할 수 있어야 한다.

### Unicast 전송모드

데이터 전송은 받는 사람과 보내는 사람 주소를 모두 적어야 하는 등기우편과 같다.
- 6개 주소 필수 원칙: `송신/수신 Port`, `송신/수신 IP`, `송신/수신 MAC` 6가지가 모두 채워지지 않으면 패킷은 송출되지 않는다.
- 문자 주소의 위치: `get www.test.com` 같은 문자 주소는 편지 주소에 기입되지 않는다. 편지 주소에는 L4주소(Port), L3주소(IP), L2주소(MAC Address)가 반드시 포함되어야 한다.<br>
    ![1797207813095](image/network_security/1797207813095.png)
- 주소 결정 3단계 (`192.168.1.10` → `www.test.com` / `192.168.1.20`):
    1. OS: 송신 동적 포트(`50030`) 할당 및 `services` 파일 참조로 수신 포트(`80`) 결정<br>
    ![1797207828748](image/network_security/1797207828748.png)
    2. DNS: 문자 주소로 수신지 IP(`192.168.1.20`) 획득
    3. ARP: IP 주소로 수신지 MAC(`1111.2222.2222`) 획득
- L2 헤더 순서 주의: 패킷의 전송 앞단(선두) 기준으로 L4·L3는 송신→수신 순서지만, L2(이더넷) 헤더는 `수신지 MAC`이 가장 먼저 오고 그 뒤에 `송신지 MAC`이 위치한다.

### Broadcast 전송모드
브로드캐스트 주소는 가상 주소이며, 시스템(PC·라우터·스위치·방화벽 등에 탑재된 운영체제)이나 애플리케이션 운영을 위해 OS 설치 시 자동 할당된다.

| 구분 | 주소 예시 | 용도 및 특징 |
| --- | --- | --- |
| Local (Limited) Broadcast IP | `255.255.255.255` | 애플리케이션 운영 시 사용 · 현재 망 내부로 한정(701호 안에서만 들리고 문 밖 702호·703호로 나가지 못함). |
| Directed Broadcast IP | `192.168.1.255/24` | 서울 본사(`192.168.1.0`)와 대전 지사(`192.168.1.0`)가 중간망을 두고 떨어진 비연속 네트워크 등에서 특정 대상 망 전체로 데이터 전송 시 사용. <br>수신지 주소에 브로드캐스트 주소가 들어있는 것을 브로드캐스트 패킷이라고 한다.<br>의미: 우리망에 계신 여러분~ |
| Broadcast MAC | `FFFF.FFFF.FFFF` (`FF-FF-FF-FF-FF-FF`, `FF:FF:FF:FF:FF:FF`) | Local·Directed 구분 없이 단일 주소 사용 |

- 유니캐스트인지 브로드캐스트인지는 수신지 주소를 보고 결정해야 한다.
- DHCP 예시: DHCP 서버(`192.168.1.10`, 포트 `67`)가 클라이언트(포트 `68`)로 패킷을 보낼 때 수신지 IP(`255.255.255.255`)와 수신지 MAC(`FFFF.FFFF.FFFF`)이 자동 세팅되므로 DNS·ARP가 필요 없다.
- 모든 호스트가 수신하는 원리: Windows, Linux, macOS 등 OS 종류와 무관하게 모든 호스트가 `255.255.255.255`와 `FFFF.FFFF.FFFF`를 기본 보유하므로 브로드캐스트 패킷을 열람할 수 있다.

![1797208069533](image/network_security/1797208069533.png)

#### 브로드캐스트 전송 예제

![1797208176687](image/network_security/1797208176687.png)

- 송신자는 수신IP에 BIP(`255.255.255.255`), 수신지MAC에 BMAC(`FFFF.FFFF.FFFF`)을 넣어 보낸다.
- 스위치는 수신지MAC이 브로드캐스트 주소이므로, 송신 포트를 제외한 모든 포트로 프레임을 보낸다(Flooding).
- 모든 호스트는 자기 고유 IP/MAC 외에 BIP/BMAC도 자기 주소로 가지고 있다. 그래서 수신지 주소가 자기 주소와 일치한다고 보고 프레임을 받아들인다.

### Multicast

멀티캐스트 주소 역시 가상 주소로, OS 또는 멀티캐스트 기반 애플리케이션(예: `afreecaTV / SOOP`) 설치·활성화 시 자동 할당된다.
- Multicast IP 대역: 첫 옥텟이 `224 ~ 239` (`224.0.0.0 ~ 239.255.255.255`, 예: `227.154.65.50`). `192.168.1.255`처럼 첫 옥텟이 `224~239`가 아닌 주소는 특정 망 전체를 가리키더라도 멀티캐스트가 아니라 Directed Broadcast이다.<br>
    ![1797208708007](image/network_security/1797208708007.png)
- 이종 ISP 구간: 서버와 클라이언트가 KT·LGU+·SKB 등 서로 다른 통신사업자 망에 있을 때는 단순 IP만으로 전달되지 않고 네트워크 장비에 별도 멀티캐스트 프로토콜 설정이 필요하다.
- Multicast MAC 자동 매핑 (`0100.5EXX.XXXX`):
    - 예시:  Multicast주소(`227.154.65.50`)에 대한 MAC address(`0100.5E1A.4132`) Mapping 적용<br>
        ![1797208804930](image/network_security/1797208804930.png)
    - MAC 상위 25비트(`01-00-5E` + 25번째 비트 `0`)를 고정하고, IPv4의 하위 23비트를 2진수 변환 후 4비트씩 묶어 16진수로 그대로 복사한다(`154` 하위 7비트 `0011010` + 앞의 `0` → `1A`, `65` → `41`, `50` → `32`).
    - IP에서 MAC이 수학적으로 자동 변환되므로 ARP의 도움을 받지 않는다.
- 25번째 비트 주의사항: 16진수 `01-00-5E`는 24비트까지만 표현하므로, 25번째 비트가 `1`이라면 `01-00-5E`로 시작하더라도 멀티캐스트 MAC이 아니다. 따라서 실무에서 멀티캐스트 패킷 여부는 MAC만 보지 말고 반드시 수신지 IP(`224~239`)로 판별한다.

    ```
    227.154.65.50 = 11100011.1|0011010.01000001.00110010
                                └─ 하위 23비트 ─┘
    MAC = 01-00-5E-(0)0011010-01000001-00110010 = 01-00-5E-1A-41-32
    ```

#### 멀티캐스트 전송 예제

![1797222415546](image/network_security/1797222415546.png)

- 송신자는 수신IP에 멀티캐스트 그룹 주소(`227.154.65.50`), 수신지MAC에 이를 매핑한 MMAC(`0100.5E1A.4132`)을 넣어 보낸다.
- 방송을 시청 중인 호스트(192.168.1.10, 192.168.1.30)는 그룹에 가입해 MIP/MMAC을 자기 주소로 가지고 있다(초록 테두리). 그래서 프레임을 받아들인다.
- 그룹에 가입하지 않은 호스트(192.168.1.20, 192.168.1.40)는 수신지 주소가 자기 주소와 다르므로 프레임을 버린다.
- 브로드캐스트는 모든 호스트가 받지만, 멀티캐스트는 그룹에 가입한 특정 다수만 받는다.

### 단일 PC의 주소 구성과 `arp -a` 실제 확인

단일 PC에는 유니캐스트·브로드캐스트·멀티캐스트 주소가 모두 공존하며, 할당 시점과 패킷 필드 용도가 다르다.

- 할당 시점:
    - OS 설치 시 자동 세팅: Local Broadcast(`255.255.255.255`) + 기본 Multicast 주소(5개)
    - TCP/IP IP 주소 설정 후 결정: Unicast IP(`192.168.1.10`) + 해당 망의 Directed Broadcast(`192.168.1.255`)
- 송·수신 필드 용도:
    - 유니캐스트 주소: 송신지·수신지 겸용
    - 브로드캐스트 / 멀티캐스트 주소: 수신 전용 (송신지는 항상 1명이므로 송신지 IP/MAC 필드에는 절대 올 수 없음)

실제 Windows PC(`192.168.75.20`)에서 `arp -a`를 실행하면 아래와 같이 Unicast(동적), Broadcast(정적 2개), Multicast(정적 5개)를 직접 구분할 수 있다.

```
인터페이스: 192.168.75.20 --- 0xf
    인터넷 주소            물리적 주소            유형
    192.168.75.1          b0-38-6c-02-46-6b     동적   ← Unicast
    192.168.75.7          e8-88-88-a4-85-a3     동적   ← Unicast
    ...
    192.168.75.255        ff-ff-ff-ff-ff-ff     정적   ← Directed Broadcast
    224.0.0.2             01-00-5e-00-00-02     정적   ← Multicast
    224.0.0.22            01-00-5e-00-00-16     정적   ← Multicast (IGMPv3)
    224.0.0.251           01-00-5e-00-00-fb     정적   ← Multicast
    224.0.0.252           01-00-5e-00-00-fc     정적   ← Multicast
    239.255.255.250       01-00-5e-7f-ff-fa     정적   ← Multicast (Device discovery)
    255.255.255.255       ff-ff-ff-ff-ff-ff     정적   ← Local Broadcast
```

OS 버전·보안 프로그램·환경에 따라 PC에 표시되는 항목 개수는 달라질 수 있다.

### 주소 정리

- 우리 컴퓨터는 세 가지 유형의 주소가 세팅되어 있다. 이는 운영체제가 설치되면서 기본적으로 설정된다.
- Unicast IP / MAC: `192.168.1.10` / `1111.2222.1111`
    - 내 컴퓨터에 설정된 IP 주소의 용도는 송신지, 수신지 IP 겸용이다.
- Broadcast IP / MAC: `255.255.255.255` / `ffff.ffff.ffff`, `192.168.1.255` / `ffff.ffff.ffff`
    - 기본적으로 2개의 브로드캐스트주소가 설정된다.
    - 내 컴퓨터에 설정된 브로드캐스트 주소는 수신지에만 올 수 있다.
    - 브로드캐스트 주소가 없다면 브로드캐스트 패킷을 수신할 수 없다.
    - 송신지 주소에 브로드캐스트 주소가 올 수 없다.
        - 왜냐하면 전송모드의 송신지는 항상 1개이기 때문이다.
- Multicast IP / MAC
    - 기본적으로 5개의 멀티캐스트 주소가 설정된다.
    - 멀티캐스트 패킷을 수신하기 위한 용도로 설정된다.

### ARP(Address Resolution Protocol)

- ARP(Address Resolution Protocol)는 목적지 IP 주소에 대응하는 MAC 주소를 조회하는 프로토콜이다.

#### ARP 패킷 종류★

1. ARP request 패킷★
    - 송신지가 수신지의 MAC 주소를 조회하기 위해 보내는 **질의 패킷**
    - **브로드캐스트** 방식
        - 본인과 상관 없는 브로드캐스트 패킷은 바로 폐기한다. 이를 위해 브로드캐스트 주소가 설정되어 있어야 한다.
    - 송신지 PC `A`(`192.168.1.10 / A.M`)가 목적지 MAC에 `FFFF.FFFF.FFFF`를 넣어 동일 망 전체에 질의한다. 망 내 모든 PC가 브로드캐스트 주소를 보유하고 있어 패킷을 열어 보며, 목적지 IP(`192.168.1.20`)와 불일치하는 `C`, `D`는 폐기한다.
2. ARP reply 패킷★
    - ARP request에 대한 **응답 패킷**
    - **유니캐스트** 방식
    - IP가 일치하는 `B`(`192.168.1.20 / B.M`)는 Request 안에 이미 들어 있던 `A`의 IP와 MAC 정보를 이용해 A에게 1:1 유니캐스트로 자신의 MAC을 응답한다.

#### ARP Cache Table

- IP 주소와 MAC 주소의 대응 관계를 저장한 테이블
- 확인 명령어: `arp -a`
    - 실행 결과
        ```
        C:\Users\EZ>arp -a

        인터페이스: 192.168.200.131 --- 0xa
        인터넷 주소           물리적 주소             유형
        192.168.200.254       bc-e0-01-4d-75-b7     동적    ← Unicast
        192.168.200.255       ff-ff-ff-ff-ff-ff     정적    ← Direct Broadcast
        224.0.0.22            01-00-5e-00-00-16     정적    ← Multicast
        224.0.0.251           01-00-5e-00-00-fb     정적    ← Multicast
        224.0.0.252           01-00-5e-00-00-fc     정적    ← Multicast
        239.255.255.250       01-00-5e-7f-ff-fa     정적    ← Multicast
        255.255.255.255       ff-ff-ff-ff-ff-ff     정적    ← Local Broadcast
        ```
- 매 패킷 전송마다 ARP를 반복하면 비효율이 크므로, 운영체제는 조회된 IP ↔ MAC 대응 관계를 ARP Cache Table(`arp -a`)에 저장하고 우선 참조한다.

| 구분 | 동적 (Dynamic) | 정적 (Static) |
| --- | --- | --- |
| 등록 주체(ARP Cache Table만의 특징) | ARP 프로토콜을 통해서 목적지 MAC Address 정보를 취득했다. | OS가 수동으로 등록(브로드캐스트·멀티캐스트 주소)하거나 관리자가 수동으로 설정한다. |
| 휘발성(Cache Table의 일반적인 특징) | 있음 (전원 OFF → ON 시 삭제) | 없음 (비휘발성·영구성) |
| Aging Time(Cache Table의 일반적인 특징) | 적용 (미사용 시 자동 삭제 · Windows 11 기준 15~45초, 평균 30초) | 미적용 |

- window11에서 arp cache table의 에이징 타임은 몇인가?
    - 기본값 30초(Base Reachable Time)를 기준으로 15~45초 사이에서 무작위로 정해진다.

### 게이트웨이 역할과 주소 선택 규칙

- 기능: 망(3.0)과 망(5.0)을 연결시켜 외부망으로 나가는 출구 역할을 하는 장비이다.
- 게이트웨이로 사용할 수 있는 장비: 라우터, 멀티레이어 스위치, 게이트웨이(e.g. `방화벽`)
- 목적지가 외부망인 경우 게이트웨이를 사용한다.
- 사용 시점: 목적지가 외부망일 때만 사용한다. 외부망 통신이 전혀 없는 완전한 내부망 전용 환경이라면 게이트웨이 주소를 설정하지 않아도 내부망 통신(`1.10 ↔ 1.20`)은 정상 동작한다.
- 다중 출구 선택: 동일 망에 출구가 `192.168.1.254`와 `192.168.1.253` 두 개 있다면, Default Gateway에 입력한 주소가 외부로 나가는 출구로 선택된다.
- 필수 일치 원칙: 게이트웨이 장비에 내부망 인터페이스(`192.168.1.254`)와 외부망 인터페이스(`192.168.3.1` 등)가 공존할 때, PC의 기본 게이트웨이에는 반드시 내 PC와 같은 Network ID를 가진 내부망 쪽 인터페이스 IP(`192.168.1.254`)를 설정해야 한다. 외부망 측 IP(`3.1` 등)를 입력하면 통신이 불가능하다.
- cmd -> `ipconfig`
    ```
    무선 LAN 어댑터 Wi-Fi:
    연결별 DNS 접미사. . . . :
    링크-로컬 IPv6 주소 . . . . : fe80::3e9f:c5fc:dcbd:7277%10
    IPv4 주소 . . . . . . . . . : 192.168.200.131
    서브넷 마스크 . . . . . . . : 255.255.255.0
    기본 게이트웨이 . . . . . . : 192.168.200.254
    ```
    - 외부망과 통신할 때 IPv4 주소, 기본 게이트웨이 주소가 동일해야 한다.
- 외부망과 통신할 일이 없다. 그렇다면 게이트웨이 주소는 설정하지 않아도 된다. (o, x)<br>
    (o) 게이트웨이 설정은 목적지가 외부일 때만 사용하기 때문에, 내부에서만 통신한다면 게이트웨이를 설정할 필요는 없다.

### Cisco Packet Tracer `Basic_01.pkt` 환경과 `ping` 내부 6단계

- 설정
    - interface 
        - show device Labels 해제
        - Always Show Port Labels 체크
    - Font
        - CLI 13
- PC 이미지 클릭 -> Desktop -> Command Prompt -> `ipconfig /all` -> 우클릭 해서 복사 -> 사진 밑 메모장에 붙여넣기.
    ```
    Physical Address................: 00D0.BABC.AE1D
    IP Address......................: 192.168.1.20
    Subnet Mask.....................: 255.255.255.0
    Default Gateway.................: 192.168.1.254
    ```
- 장비 클릭 -> Config -> FastEthernet -> MAC Address와 IP Address를 확인할 수 있다. 
    - IP만으로 통신할 수 없기 때문에 항상 MAC Address도 알고 있어야 한다.
- PC -> Command Prompt
    ```
    PC>arp -a
    Internet Address      Physical Address      Type

    PC>ping 192.168.1.20

    Pinging 192.168.1.20 with 32 bytes of data:

    Reply from 192.168.1.20: bytes=32 time=94ms TTL=128
    Reply from 192.168.1.20: bytes=32 time=62ms TTL=128
    Reply from 192.168.1.20: bytes=32 time=62ms TTL=128
    Reply from 192.168.1.20: bytes=32 time=62ms TTL=128

    Ping statistics for 192.168.1.20:
        Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
    Approximate round trip times in milli-seconds:
        Minimum = 62ms, Maximum = 94ms, Average = 70ms
    ```
    실행 직후 `arp -a`를 조회하면 목적지 MAC이 동적으로 등록된다.
    ```
    Internet Address      Physical Address      Type
    192.168.1.20          00d0.babc.ae1d        dynamic
    ```
    - ping은 2개의 별도 ICMP 패킷으로 동작: 질의(Echo Request, Sent = 4)와 응답(Echo Reply, Received = 4)으로 구성되며, 왕복 소요 시간을 RTT(Round Trip Time, 단위 ms)로 측정한다.
    - `ping 192.168.1.20` 했을 때 내부 6단계 흐름★ 
        1. ARP cache table을 조회한다. 
        2. 있으면 상관 없지만, 없다면 ARP request를 보낸다.
        3. ARP reply를 받게 된다.
        4. ARP cache table에 목적지 주소가 등록이 된다.
        5. Echo Request
        6. Echo Reply. ARP Reply를 받지 못하면 Echo Request 자체가 전송되지 않는다.
    - `ping` 실패 메시지 2종 비교:
        - `ping 192.168.5.10` → `Reply from 192.168.1.254: Destination host unreachable.` (게이트웨이 라우터가 경로 부재로 폐기 후 직접 회신)
        - `ping 192.168.3.2` → `Request timed out.` (상대 장비가 다운되었다는 뜻이 아니라, 제한 시간 내에 Echo Reply가 도착하지 않았음을 의미한다. 응답이 아예 오지 않았거나 제한 시간 이후 지연 도착한 경우 모두 발생한다.)
        ```Switch>
        Switch>en
        Switch#sh mac-add
                Mac Address Table
        -------------------------------------------

        Vlan    Mac Address       Type        Ports
        ----    -----------       --------    -----

        1    0001.9684.c001    DYNAMIC     Fa0/1
        
        PC>ping 192.168.1.20

        Pinging 192.168.1.20 with 32 bytes of data:

        Reply from 192.168.1.20: bytes=32 time=48ms TTL=128
        Reply from 192.168.1.20: bytes=32 time=62ms TTL=128
        Reply from 192.168.1.20: bytes=32 time=62ms TTL=128
        Reply from 192.168.1.20: bytes=32 time=62ms TTL=128

        Ping statistics for 192.168.1.20:
            Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
        Approximate round trip times in milli-seconds:
            Minimum = 48ms, Maximum = 62ms, Average = 58ms

        Switch#sh mac-add
                Mac Address Table
        -------------------------------------------

        Vlan    Mac Address       Type        Ports
        ----    -----------       --------    -----

        1    0000.0c54.dc12    DYNAMIC     Fa0/2
        1    0001.9684.c001    DYNAMIC     Fa0/1
        1    00d0.babc.ae1d    DYNAMIC     Fa0/3
        ```

## 3) 계층별 장비

### 데이터 전달 방식: **Forwarding**과 **Flooding**

허브(L1), 스위치(L2), 라우터(L3)는 송·수신지 거리가 멀 때 중간에서 데이터를 받아 넘기는 데이터 전달 기능을 공통으로 가진다. 이때 장비 설명의 '포트(Port)'는 4계층 논리적 포트 번호가 아니라 랜 케이블이 꽂히는 물리적 인터페이스를 뜻한다.

![1797222537096](image/network_security/1797222537096.png)

- Forwarding(포워딩): 송신지 포트에서 목적지가 연결된 단일 수신지 포트로만 전송 (효율적)
- Flooding(플러딩): 송신지 포트를 제외한 나머지 모든 포트로 전송 (목적지 외 호스트가 불필요한 프레임을 수신·폐기해야 하므로 오버헤드 발생)

### 계층별 네트워크 장비

암기★
| 구분 | 등급 | 경로 DB | 유니캐스트 처리 | 브로드·멀티캐스트 처리 | 특징 |
| --- | --- | --- | --- | --- | --- |
| Hub (L1; 전자, 전기로 동작하므로 주소는 없다.) | 하 | 없음 | Flooding | Flooding | 오버헤드 최대 |
| Switch (L2; MAC Address) | 중 | MAC Address Table | MAC Address Table에 목적지 정보가 있으면 → Forwarding <br> MAC Address Table에 목적지 정보가 없으면 → Flooding | Flooding | 전달 효율 우수 · 사내망 전달에 적합 |
| Router (L3; IP Address) | 상 | Routing Table | 경로 DB에 있으면 등록 → Forwarding <br> 경로 DB에 없으면 → Drop | Drop (폐기) | 외부망 연결 · 필터 제어(`Drop`) · Media Translation |

#### Switch

스위치는 2계층 주소(MAC)를 기준으로 판단하며, 경로 DB로 `MAC Address Table`(`목적지 MAC : 물리적 출구 포트`)을 사용한다.

![1797222569378](image/network_security/1797222569378.png)

- 동작 절차: ① 수신 프레임의 목적지 MAC 확인 → ② `MAC Address Table` 조회 → ③ 경로가 있으면 Forwarding, 없으면 Flooding
- 오개념 주의: "Forwarding = 유니캐스트, Flooding = 브로드캐스트"가 아니다. 목적지 MAC이 테이블에 미등록된 유니캐스트 패킷도 Flooding으로 전달된다.
- 경로 DB 미등록 핵심 규칙: `MAC Address Table`에는 브로드캐스트 주소(`FFFF.FFFF.FFFF`)와 멀티캐스트 주소(`0100.5E...`)가 절대 등록되지 않는다(단일 출구 번호가 존재할 수 없기 때문). 따라서 스위치는 브로드캐스트·멀티캐스트 패킷을 수신하면 항상 미등록 상태로 처리해 무조건 Flooding한다.

- `Switch0` 동적 학습 확인 (`sh mac-add`)
    - `Switch0` CLI에서 관리자 모드(`en`) 진입 후 `sh mac-add`를 실행해 `PC0 → PC2` `ping` 전후의 변화를 확인한다.

```
# 트래픽 발생 전
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0001.9684.c001    DYNAMIC     Fa0/1

# PC0 → PC2 ping 이후
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0000.0c54.dc12    DYNAMIC     Fa0/2
   1    0001.9684.c001    DYNAMIC     Fa0/1
   1    00d0.babc.ae1d    DYNAMIC     Fa0/3
```
`MAC Address Table`은 약 90%를 스위치가 통과 트래픽을 보고 동적(`DYNAMIC`)으로 자동 학습하며, 나머지 약 10%는 보안 이슈 대응 등을 위해 관리자가 정적으로 관리한다.

- MAC Address Table, Routing table과 ARP cache table의 구성 차이점
    - 네트워크 테이블은 데이터를 내보낼 출구번호(경로 DB 여부)의 포함 여부로 구분한다.

        | 테이블명 | 구성 형태 | 경로 DB 여부 |
        | --- | --- | --- |
        | MAC Address Table | `MAC Address : 출구번호` | O (2계층 스위치) |
        | Routing Table | `IP Address : 출구번호` | O (3계층 라우터) |
        | ARP Cache Table | `IP Address : MAC Address` | X (주소 대응 테이블) |

    - ARP Cache Table의 동적(Dynamic)과 정적(Static) 구분: 휘발성과 에이징 타임(Aging time)은 캐시 테이블 자체의 성향이다. 동적 항목은 ARP 프로토콜(Request → Reply)을 통해 자동 취득되어 전원 종료나 에이징 타임 만료 시 소멸하고, 정적 항목은 자주 쓰는 주소가 삭제되지 않도록 관리자·사용자·OS가 수동으로 고정 등록해 둔 정보이다.
    - 계층별 장비 전송 방식 요약: 허브(L1)는 경로 DB 없이 모든 패킷을 Flooding하고, 스위치(L2)는 경로 DB에 있으면 Forwarding, 없거나 브로드캐스트면 Flooding한다. 라우터(L3)는 경로 DB에 있을 때만 Forwarding하며, 미등록 경로와 브로드캐스트 패킷은 폐기(Drop)한다(폐기는 전달 방식이 아니다).

#### Router

![1797222683271](image/network_security/1797222683271.png)

- Router(3계층 장비): 경로 DB인 Routing Table(목적지 IP address : 출구 번호)을 참조한다. 경로가 있으면 Forwarding, 없으면 Drop(폐기)한다. 라우팅 테이블에도 브로드캐스트·멀티캐스트 주소는 등록되지 않으므로 라우터는 브로드캐스트·멀티캐스트 패킷을 폐기(Drop)한다.
    - 지하철역 비유: 경로 안내표에 없는 `사평역`을 물었을 때, 스위치는 "열린 문으로 다 나가보세요(Flooding)", 라우터는 "없는 역이니 나가지 마세요(Drop)"라고 처리하는 차이와 같다.
    - `Router0(R1)` CLI `sh ip route` 확인 결과:
        ```
        R1>en
        R1#sh ip route
        Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
            D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
            N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
            E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
            i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
            * - candidate default, U - per-user static route, o - ODR
            P - periodic downloaded static route

        Gateway of last resort is not set

        C    192.168.1.0/24 is directly connected, FastEthernet0/0
        C    192.168.3.0/24 is directly connected, Serial0/0
        ```

#### Hub

![1797307993016](image/network_security/1797307993016.png)

- Dummy Hub(1계층 장비): 주소 개념과 경로 DB가 전혀 없는 전기·전자 신호 중계 장비로, 유니캐스트·브로드캐스트·멀티캐스트 구분 없이 모든 패킷을 무조건 Flooding하여 오버헤드가 가장 크다. 무조건 flooding이기 때문에 주소가 필요 없다.
- 전달 장비가 다 허브로 구성되어 있다면 어떻게 될까?
    - 데이터 전송 받으면 flooding으로 전송한다. 
    - 안 받아도 되는 애들이 패킷을 받아 오버헤드를 발생시킨다.
    - 목적지까지 데이터 전달 가능/오버헤드
- 전달 장비로 라우터를 쓴다면 전달될까?
    - 라우팅 테이블에 없는 경우, 폐기를 하기 때문에 전달이 안 될 수 있다.
    - 목적지까지 데이터 전달 불가능할 수 있다.
- 전달 장비로 스위치를 쓴다면 전달될까?
    - 목적지까지 데이터 전달 가능하다.
    - 허브보다는 오버헤드가 적다.

### 정적 라우팅(C/S)과 양방향 통신

PC A(192.168.1.10) - ROUTER-1(R1) - ROUTER-3(실습 R2) - PC C(192.168.5.10) 구조에서 라우팅 테이블(C: 직접 연결, S: 정적 경로) 유무에 따른 통신 성패는 다음과 같다.

① 초기 상태: 각 라우터에는 직접 연결된 네트워크(C)만 등록되어 있다.
![1797731650442](image/network_security/1797731650442.png)
- echo request는 도착. echo reply는 도착하지 못 한다.

② ROUTER-1에 192.168.5.0 네트워크로 가는 정적 경로(S, 출구 s0/0)를 추가한다.
![1797731674784](image/network_security/1797731674784.png)

- echo request는 도착. echo reply는 도착하지 못 한다.

③ ROUTER-3에 192.168.1.0 네트워크로 가는 정적 경로(S, 출구 s0/1)를 추가한다.
![1797731698571](image/network_security/1797731698571.png)
- echo request는 도착. echo reply도 도착. → 통신이 잘 된다.

| 단계 | `ROUTER-1 (R1)` 테이블 | `ROUTER-3 (R2)` 테이블 | `PC A → PC C` (`ping 5.10`) 결과 및 원인 |
| --- | --- | --- | --- |
| 1단계 (`C`만 존재) | `C 1.0 fa0/0`, `C 3.0 s0/0` | `C 3.0 s0/1`, `C 5.0 fa0/0` | 실패: R1에 `5.0` 경로 없음 → R1에서 Echo Request 폐기 후 `192.168.1.254`가 `Destination host unreachable.` 회신 (`ping 3.2`도 Request는 도착하나 R2에 `1.0` 경로가 없어 Reply 폐기) |
| 2단계 (단방향 `S`) | `C 1.0`, `C 3.0`, `S 192.168.5.0 s0/0` | `C 3.0`, `C 5.0` (`1.0` 미등록) | 실패: Echo Request는 PC C까지 도착하지만, 되돌아오는 Echo Reply(`5.10 → 1.10`)가 R3에서 `1.0` 경로 미존재로 폐기 |
| 3단계 (양방향 `S`) | `C 1.0`, `C 3.0`, `S 192.168.5.0 s0/0` | `S 192.168.1.0 s0/1`, `C 3.0`, `C 5.0` | 성공: Echo Request와 Echo Reply 모두 양방향 경로가 존재해 정상 왕복 |

### Media Translation ★

- 목적지가 외부망으로 전달할 때 적용된다.
- 3계층 이상의 장비에서 처리
- 패킷이 출발지에서 목적지까지 가는 동안 3계층 장비를 거칠 때마다 L2 헤더(프레임 헤더)를 변경
    - 3계층 주소(IP 주소): 변환 없음
    - 2계층 주소: 스위칭 환경에 따라 변환
- 송신지에서 수신지까지 3계층 변함이 없음. 2계층 주소가 계속 변함.
- **바뀌는 것은 L2 헤더, 바뀌는 장비는 L3 장비(라우터)이다.**
- "Media"인 이유: 링크마다 매체가 다를 수 있기 때문이다. 예를 들어 Fa0/0(Ethernet)으로 들어와 s0/0(Serial, H이C/PPP)으로 나가면 L2 헤더 형식 자체가 Ethernet 프레임에서 Serial 프레임으로 바뀐다.
- L2 스위치는 MAC 테이블을 보고 프레임을 해당 포트로 전달할 뿐 헤더를 바꾸지 않는다. 그래서 같은 네트워크 안에서는 Media Translation이 일어나지 않는다.

#### 외부망 통신 시 최초 목적지 MAC 결정 원리

`PC-1`(`172.16.21.7 / 0000.ad12.6666`)이 외부망의 `FTP` 서버(`172.16.34.250 / 0000.ea54.5555`)로 접속할 때, 최초 프레임의 Destination MAC은 `5555`가 아니라 자신의 게이트웨이(`RouterA Fa0/1`, `172.16.21.254`)의 MAC인 `2222`가 된다.

1. `PC-1`이 목적지 MAC을 조회하기 위해 보내는 ARP Request는 브로드캐스트이다.
2. `SwitchA`는 이를 플러딩해 `RouterA`까지 전달하지만, 라우터(`RouterA`)는 브로드캐스트 패킷을 폐기(Drop)하므로 ARP Request는 절대 외부망(`34.0`망)으로 넘어가지 못한다.
3. 따라서 송신 호스트는 외부망 최종 서버의 MAC 주소를 알 수 없으며, 목적지가 외부망일 때는 자신의 게이트웨이 MAC을 Destination MAC으로 기입해 게이트웨이까지 프레임이 도달하게 한다.

![1797731746356](image/network_security/1797731746356.png)

- ❶ 프레임을 받으면 L2 헤더를 벗겨 낸다(역캡슐화).
- ❷ L3 헤더의 목적지 IP로 라우팅 테이블을 보고 출구 인터페이스와 next-hop을 결정한다.
- ❸ 나가는 링크에 맞는 새 L2 헤더를 붙여 내보낸다.
    - 송MAC: 라우터의 출구 인터페이스 MAC
    - 수MAC: next-hop(다음 라우터 또는 최종 호스트)의 MAC(ARP로 알아낸다)

- 총 몇 개의 망으로 구성?
    - 21.0망
    - 25.0망
    - 34.0

#### 구간별 헤더 변화: L3(IP) 고정 vs L2(MAC) 교체

Media Translation은 외부망 통신 시 3계층 이상 장비(라우터)에서 처리되는 동작으로, 패킷이 출발지에서 최종 목적지까지 이동하면서 라우터를 지날 때마다 3계층 주소(IP)는 유지되고 2계층 주소(MAC)만 새 LAN 구간에 맞게 교체된다. 각 LAN 구간마다 별도의 ARP가 동작하며, 네트워크 공격자들이 이 메커니즘을 자주 악용한다.

| 이동 구간 | Source IP | Destination IP | Source MAC | Destination MAC |
| --- | --- | --- | --- | --- |
| ① `PC-1 → RouterA` (`172.16.21.0` 망) | `172.16.21.7` | `172.16.34.250` | `6666` (`PC-1`) | `2222` (`RouterA Fa0/1`) |
| ② `RouterA → RouterB` (`172.16.25.0` 망) | `172.16.21.7` | `172.16.34.250` | `9999` (`RouterA Fa0/0`) | `3333` (`RouterB Fa0/1`) |
| ③ `RouterB → FTP` (`172.16.34.0` 망) | `172.16.21.7` | `172.16.34.250` | `7777` (`RouterB Fa0/0`) | `5555` (`FTP`) |

- 수신 IP와 수신 MAC의 비동기화 원리: `[송신 IP 192.168.1.10 | 수신 IP 192.168.5.10 | 송신 MAC A.M | 수신 MAC R.M]`처럼 목적지 IP(5.10)와 목적지 MAC(게이트웨이 R.M)이 서로 다른 장비의 주소여도 통신은 정상 성립한다. 2계층 스위치는 L2 헤더(R.M)만 보고 게이트웨이 포트로 전달하며, 3계층 게이트웨이는 L3 헤더(5.10)를 보고 라우팅을 수행하기 때문이다.

![1797732109103](image/network_security/1797732109103.png)

#### `ACL.pkt` 외부망 라우팅·ARP 캐시 검증

- C:\Users\EZ\Downloads\수업자료\수업자료\LabFile\Router\ACL
    - 목적지가 외부망이면 내 컴퓨터는 게이트웨이까지만 전달하면 된다. 게이트웨이의 MAC Address가 필요하다.

5개 네트워크 대역으로 구성된 `ACL.pkt` 토폴로지에서 외부망 통신 시 ARP 캐시 테이블과 라우팅 테이블의 실제 동작을 검증한다.

- 토폴로지 구성:
    - 서울 본사 (`192.168.30.0/24`): 중앙 라우터(`Fa0/0: 30.1`, `S0/0: 20.2`, `S0/1: 40.1`), `DHCP Server`(`192.168.30.2`)
    - 대전 지사 (`192.168.10.0/24`): `R1`(`Fa0/0: 10.1`, `S0/0: 20.1`), `Switch0`, `PC0`(`10.10`, GW `10.1`, DNS `10.20`, MAC `000D.BDA5.551D`), `Server0(DNS)`(`10.20`, MAC `0001.96C5.ECC8`)
    - 광주 지사 (`192.168.50.0/24`): 우하단 라우터(`Fa0/0: 50.1`, `S0/0: 40.2`), `PC1`(`50.10`, GW `50.1`, DNS `10.20`), `Server1(Web)`(`50.20`)
    - WAN 링크: 서울↔대전 `192.168.20.0/24`, 서울↔광주 `192.168.40.0/24`

    ```
    PC>ping 192.168.50.20

    Pinging 192.168.50.20 with 32 bytes of data:

    Request timed out.
    Reply from 192.168.50.20: bytes=32 time=185ms TTL=125
    Reply from 192.168.50.20: bytes=32 time=187ms TTL=125
    Reply from 192.168.50.20: bytes=32 time=187ms TTL=125

    Ping statistics for 192.168.50.20:
        Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
    Approximate round trip times in milli-seconds:
        Minimum = 185ms, Maximum = 187ms, Average = 186ms
    ```
    - 첫 번째 echo-request는 거리가 멀면 길을 닦아 놓는 역할을 한다. → 제한된 시간 안에 응답이 오지 않을 수 있다.

##### PC0(192.168.10.10) 내부망 vs 외부망 ping 후 arp -a 비교

| 실행 명령 | 대상 구분 | `ping` 결과 | `arp -a` 등록 결과 |
| --- | --- | --- | --- |
| `ping 192.168.10.20` | 내부망 | 4/4 성공 (`TTL=128`) | `192.168.10.20` → `0001.96c5.ecc8` (목적지 MAC 저장) |
| `ping 192.168.30.2` | 외부망 | 4/4 성공 (`TTL=126`) | `192.168.10.1` → `0060.47da.9601` (게이트웨이 MAC 저장) |
| `ping 192.168.50.20` | 외부망 | 1차: 첫 패킷 `Request timed out.` 후 3/4 성공 (`TTL=125`) / 2차: 4/4 성공 | `10.1`·`10.20`만 유지 (`50.20` MAC은 저장되지 않음) |

- 원거리 첫 `ping`의 타임아웃 현상: 첫 번째 패킷은 경로상 장비들의 ARP·MAC 캐시를 채우며 경로를 여는 과정에서 시간 초과(`Request timed out.`)가 발생할 수 있으며, 2번째 패킷부터는 캐시를 이용해 정상 응답한다. 1회 타임아웃만으로 통신 장애로 단정하지 않는다.
- 실제 PC `arp -a` 해석: 동적 항목에는 항상 동일 내부망의 IP와 MAC만 기록된다. ARP 캐시에 기본 게이트웨이(예: `192.168.75.1`)의 MAC이 등록되어 있다면 외부망 통신 시도가 있었음을 확인할 수 있다.
- 테이블 관리 주체 비교: 스위치의 `MAC Address Table`은 약 90% 이상 자동(DYNAMIC)으로 채워지지만, 라우터의 `Routing Table`은 100% 관리자가 직접 구성·관리해야 하며 오설정 시 통신 장애로 이어진다.

#### HTTP 웹 서버, DNS 서버, 그리고 `hosts` 파일

##### `ACL.pkt` HTTP 웹 서버와 DNS 서버 구축

1. HTTP 웹 서버 설정: 광주 지사 `Server1`(`192.168.50.20`)의 `Services > HTTP`에서 `index.html` 내용을 `Hello~~~Gildong`으로 수정한다.
2. DNS 미구성 상태 테스트: `PC0`(`10.10`) 브라우저에서 `http://192.168.50.20`은 정상 접속되지만, `http://www.test.com`은 `Host Name Unresolved` 오류가 발생한다.
3. DNS 서버 구축: 대전 지사 `Server0`(`192.168.10.20`)의 `Services > DNS`를 활성화하고 A 레코드 2건을 등록한다.
    - `test.com` → `192.168.50.20` (`A Record`)
    - `www.test.com` → `192.168.50.20` (`A Record`)
4. 도메인 접속 검증:
    - 대전 `PC0`(`10.10`)에서 `http://www.test.com` 접속 시 `Hello~~~Gildong`이 출력된다.
    - 광주 `PC1`(`50.10`, DNS=`192.168.10.20`)에서 `http://test.com` 접속 시 원격 대전 DNS까지 왕복 질의하므로 첫 요청 지연 후 재시도(`Go`)에서 정상 출력된다.
- 게이트웨이 vs DNS 서버 위치 제약:
    - 게이트웨이: 반드시 내 PC와 동일한 네트워크 대역에 존재해야 한다.
    - DNS 서버: 내부망에 있을 필요 없이 외부망(원격지) 서버를 자유롭게 지정할 수 있다(단, 거리가 멀면 이름 풀이 지연 발생).

##### Windows DNS 조회 도구, DNS 캐시 테이블, `hosts` 파일

실제 Windows 환경에서 도메인 이름 풀이와 관련된 3가지 핵심 요소(DNS 서버, DNS 캐시 테이블, `hosts` 파일)를 확인한다.

- DNS 서버 조회 (`nslookup`):

```
> nslookup www.naver.com
서버:    one.one.one.one
Address: 1.1.1.1

권한 없는 응답:
이름:    www.naver.com.nheos.com
Addresses:  223.130.192.247
            223.130.192.248
            223.130.200.219
            223.130.200.236
Aliases:  www.naver.com
```

- 통신사 가입 시 KT(`168.126.x.x`), SK 등 통신사 DNS가 제공되며, 퍼블릭 DNS(`1.1.1.1`, `8.8.8.8`)를 기본·보조로 설정해 사용할 수도 있다.
- 대형 포털은 실제 서버 IP를 직접 노출하지 않고 가상 IP와 CDN·CNAME 별칭 체인을 사용하므로 조회 시점과 DNS 서버에 따라 반환 IP가 달라질 수 있다.
- DNS 캐시 테이블 (`ipconfig /displaydns`):
    - 문자 주소(FQDN)와 IP 주소의 대응 관계를 저장하는 테이블이다. `ping www.naver.com` 실행 직후 `ipconfig /displaydns`를 조회하면 `www.naver.com` → `www.naver.com.nheos.com` → `www.naver.com.edgekey.net` → `e6030.a.akamaiedge.net`(CNAME 레코드, 유형 5) → 최종 A 레코드(`23.49.204.248`, 유형 1)와 짧은 TTL(예: 2초)을 확인할 수 있다.
- `hosts` 파일 (`C:\Windows\System32\drivers\etc\hosts`):
    - 외부 DNS 서버와 별도로 내 컴퓨터 안에서 로컬 DNS 서버 역할을 수행하는 파일이다.
    - `192.168.50.20 www.test.com` 형식으로 IP와 문자 주소를 1:1 수동 등록해 놓으면 `www.test.com`의 IP를 `192.168.50.20`으로 인지한다.
    - 보안 관점: ARP 캐시 테이블(`arp -a`), DNS 캐시 테이블(`ipconfig /displaydns`), `hosts` 파일은 네트워크 보안 공격 분석 시 핵심 점검 대상이다.

## 4) DNS(Domain Name System)

- DNS Server는 문자 주소 : IP Address 레코드들로 구성되어 있는 DB이다.
- DNS에서 주소를 조회하는 작업을 Lookup이라 한다.

### DNS 주소 조회 방법

- 정방향 조회: 문자 주소(도메인)를 기반으로 IP 주소를 조회
- 역방향 조회: IP 주소를 기반으로 문자 주소를 조회
- DNS 클라이언트: DNS 서버에게 DNS 서비스를 제공받는 컴퓨터 (예: DNS `192.168.1.253`이 설정된 PC)
    - 메시지 용어: ARP의 Request/Reply와 달리 DNS는 DNS 클라이언트가 DNS 서버에게 보내는 질의 메시지를 **DNS Query**, DNS 서버가 DNS 클라이언트에게 보내는 응답 메시지를 **DNS Response**라고 부른다.

### DNS Cache Table

- OS가 DNS 서버로부터 응답받은 FQDN과 IP 대응 관계를 저장하는 테이블이다.
- 운영체제는 DNS 서버로부터 도메인 네임에 대한 IP 주소를 응답받으면 해당 내용을 DNS 캐시 테이블에 반영
- 확인 명령어: `ipconfig /displaydns`
    - arp cache table 확인 명령어: arp -a

### Hosts 파일

- 내 컴퓨터 내부에서 로컬 DNS 서버 역할
- 외부 DNS 서버보다 먼저 참조되는 정적 매핑 파일(이름 해석 파일)이다.
- 도메인 이름을 특정 IP 주소로 직접 매핑해 주는 로컬 설정 파일
- 경로: `C:\Windows\System32\drivers\etc\hosts`
    - 예) `192.168.10.30  www.open.net`

## 5) 트래픽 흐름

### 내부망 트래픽 흐름

![1797732155152](image/network_security/1797732155152.png)

클라이언트가 브라우저에 `http://www.test.com`을 입력하면 송신지 PC의 운영체제(OS)가 아래 4단계를 순서대로 수행해 6가지 주소(송·수신 Port, 송·수신 IP, 송·수신 MAC)를 완성한다.

![1797732202371](image/network_security/1797732202371.png)
1. DNS를 이용하여 **수신지 IP 주소 조회**
    - IP 주소 알아내는 방법<br>
    ⓐ DNS 캐시 조회 (`ipconfig /displaydns`)<br>
    ⓑ `hosts` 파일 조회 (`\windows\system32\drivers\etc\hosts`)<br>
    ⓒ DNS 서버 질의 (DNS Request/Response)<br>
    → IP 주소를 조작하여 위조 사이트로 연결시킬 수 있다.

![1797732249821](image/network_security/1797732249821.png)

2. **내부망**/외부망 판별
    - 송신자 서브넷 마스크를 이용해 송신지 IP와 수신지 IP를 각각 AND 연산하여 Network ID를 비교한다.
        - `192.168.1.10 & 255.255.255.0 = 192.168.1.0`, `192.168.1.20 & 255.255.255.0 = 192.168.1.0` → 같으므로 내부망
    - 내부망: 송신지와 수신지의 네트워크 ID가 동일한 경우

![1797732271813](image/network_security/1797732271813.png)

3. **수신지 MAC 주소 조회**
    - ARP 캐시 조회 (`arp -a`)
    - 정보가 없으면 ARP Request/Reply 이용 → ARP 캐시 테이블에 `192.168.1.20 1111.2222.2222` 저장

![1797732456216](image/network_security/1797732456216.png)
4. 수신지로 트래픽 전송
    - 6가지 주소가 완성되면 내부망은 목적지로 직접 전송하고, 외부망은 게이트웨이로 전송한 뒤 Media Translation을 거쳐 목적지까지 전달한다.

    | 수MAC | 송MAC | 송IP | 수IP | 송Port | 수Port | 전송데이터 |
    | --- | --- | --- | --- | --- | --- | --- |
    | 1111.2222.2222 | 1111.2222.3333 | 192.168.1.10 | 192.168.1.20 | 50030 | 80 | Get /www.test.com |
- 1~4단계 명령 작업을 누가 하는가? 내 컴퓨터의 운영체제

### 외부망 트래픽 흐름

- 라우터가 있다는 것은 망이 분리되었다는 의미이다.

![1797732496336](image/network_security/1797732496336.png)

1. DNS를 이용하여 수신지 IP 주소 조회 (내부망과 동일) → `172.16.2.10`

![1797732520873](image/network_security/1797732520873.png)

2. 송신자 서브넷 마스크를 이용하여 수신지가 내부망/**외부망**에 존재하는지 확인
    - `192.168.1.10 & 255.255.255.0 = 192.168.1.0`, `172.16.2.10 & 255.255.255.0 = 172.16.2.0` → 다르므로 외부망
    - 외부망이면 게이트웨이를 이용해야 한다!

![1797732644621](image/network_security/1797732644621.png)

3. **GateWay의 MAC 주소 조회**
    - ARP 캐시 테이블 조회 → `192.168.1.1 4444.5555.6666`
    - 없으면 ARP Request/Reply 전송

![1797732679025](image/network_security/1797732679025.png)

4. **Media Translation** 방법으로 수신지로 트래픽 전송

### 보안 관점

사용자는 문자 주소를 입력하지만 실제 패킷은 IP 주소를 기준으로 이동한다. 따라서 공격자가 1단계의 DNS 캐시 테이블, hosts 파일, DNS 서버 중 하나를 변조하면 사용자를 정상 IP 대신 위조 사이트 IP로 리다이렉트할 수 있으며, 3단계의 ARP 캐시 테이블 역시 주요 공격 대상이 된다.

---

# 2. TCP/IP 프로토콜 분석

## 1) OSI 7 참조모델

- ISO(국제 표준 기구)가 서로 다른 시스템 간의 통신을 허용하기 위해 만든 모델이다(OSI: Open System Interconnection).
- OSI 참조모델은 네트워크가 제공하는 기능을 7개의 계층으로 나누어 식별한다.

![1797732708867](image/network_security/1797732708867.png)

- 두 시스템간에 원격으로 데이터를 주고받기 위해서는 7개의 통신 기능이 필요하다. 이를 정리해 놓은 것이 OSI 참조모델이다.
- 개방형 시스템(Open System) vs 폐쇄형 시스템(Close System): 랜카드·IP 설정·공유 프로그램 등이 갖춰져 원격 접근이 가능한 상태가 개방형 시스템이며, 통신은 양측 모두 개방형 시스템일 때 성립한다. 외부 접근이 차단된 로컬 전용 환경은 폐쇄형 시스템(폐쇄망)에 해당한다.
- 7계층 구성 및 보안 영역 매핑(위에서 아래 순 암기: `아(A)파(P)서(S) 탈(T)났(N)다(D) 피(P)`).

| 계층 | 이름 | 주요 기능 | 구분 |
| --- | --- | --- | --- |
| 7 | Application | - 사용자에게 User Interface(UI)를 제공하고 **UI 통해 전송할 원본 데이터를 생성**한다.<br>&nbsp;&nbsp;&nbsp;&nbsp;· 프로토콜별 클라이언트 프로그램 예시: `HTTP`(크롬, 엣지), `FTP`(WS_FTP), `Telnet`(PuTTY), `SMTP`(Outlook Express, 웹메일) | 상위 3계층 (Software 기능) |
| 6 | Presentation | - 3가지 기능을 담당하며 필수와 선택으로 나뉜다.<br>- 부호화(Encoding, 필수): 문자를 컴퓨터가 이해하는 이진 체계로 변환하는 작업(e.g. `ASCII`, `UNICODE`, `BCD` 등). <br>- 압축(Compression, 선택): 데이터 크기를 줄이는 작업(e.g. `png`, `jpg`, `mp4`, `zip` 등)<br>- 암호화(Encryption, 선택): 기밀성 보장 작업(e.g. `RSA`, `DES` 등) | 상위 3계층 |
| 5 | Session | - End-to-End 호스트 사이에서 Application(서비스)의 연결 설정(개시), 유지, 해지를 결정하며 핵심 역할은 지속적 인증이다.<br>- 서비스 개시: 최초 인증 및 ID/PW를 확인 후 인증값 발급<br>- 서비스 유지: 지속적 인증(서비스 요청할 때 서버가 발급해준 인증값 제시)<br>&nbsp;&nbsp;&nbsp;&nbsp;- 지속적 인증: 처음에 전화했던 사람이 여전히 그 사람인지 확인하는 용도<br>&nbsp;&nbsp;&nbsp;&nbsp;- HTTP의 Stateless 한계: HTTP는 이전 인증 상태를 유지하지 못하므로 5계층 도움이 없으면 페이지 이동마다 ID·PW를 반복 입력해야 한다.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;· **지속적 인증을 이용하지 않은 경우**: 요청할 때마다 `ID, PW`를 다시 보낸다.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ ❶ C → S: `ID, PW` 전송 → S가 인증 → 고객 page 응답<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ ❷ C → S: 조회 page 요청 + `ID, PW` 다시 전송 → S가 인증 → 조회 page 응답<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ ❸ C → S: 게시판 page 요청 + `ID, PW` 다시 전송 → S가 인증 → 게시판 page 응답<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;· **지속적 인증을 이용한 경우**: 처음 한 번만 `ID, PW`를 보내고, 이후에는 인증값을 보낸다.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ ❶ C → S: `ID, PW` 전송 → S가 인증 후 **인증값**(Session ID, Cookie ID)을 만든다 → `인증값`과 고객 page 응답<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ ❷ C → S: 조회 page 요청 + `인증값` 전송 → S가 인증값으로 사용자를 확인 → 조회 page 응답<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ ❸ C → S: 게시판 page 요청 + `인증값` 전송 → S가 인증값으로 사용자를 확인 → 게시판 page 응답<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;◦ 인증값을 만들고 관리하는 것이 5계층(Session) 서버의 역할이다.<br>- 서비스 해지: 인증값 만료<br>- 보안 관점: 공격자가 통신 중 인증값을 가로채는 공격이 5계층 세션 하이재킹(Session Hijacking)이다. 은행 사이트 등이 10분 등 세션 타임아웃(유효시간 제한)을 두는 이유는 인증값이 탈취되더라도 장시간 악용되지 못하게 효력을 제한하기 위함이다. | 상위 3계층 |
| 4 | Transport | - End-to-End(망의 끝점인 Endpoint, 과거 호칭 Host 간) 사이에서 데이터 송수신 가능 상태를 사전 점검(3-Way Handshaking)하고 가상회선(Virtual Circuit)을 설정·유지·해지한다.<br>- 서비스를 이용할 수 있는지 확인하는 계층이다.<br>- 송수신지 간의 상태 점검(데이터의 송수신 가능 상태 확인)<br>- **3 Way Handshaking**: 클라이언트와 서버가 서로 통신할 준비가 되어 있는지 확인하는 과정이다.<br>&nbsp;&nbsp;&nbsp;&nbsp;· 클라이언트: 서버가 정상적으로 활성화되어 있는지 확인한다.<br>&nbsp;&nbsp;&nbsp;&nbsp;· 서버: 클라이언트가 수신할 준비가 되어 있는지 확인한다.<br>&nbsp;&nbsp;&nbsp;&nbsp;· 가상회선 **설정**: 서버와 서비스가 모두 활성화되어 있다.<br>&nbsp;&nbsp;&nbsp;&nbsp;· 가상회선 **유지**: 서버가 정상 동작 중이고, 그 서비스를 아직 제공하고 있다.<br>&nbsp;&nbsp;&nbsp;&nbsp;· 가상회선 **해지**: 서버가 비활성화되었거나, 서버는 활성화되어 있지만 서비스가 비활성화된 상태이다. | 중계 계층 (Mid이eware 기능) |
| 3 | Network | - 최적 경로 결정(**Routing**)을 수행한다.<br>- router, routing, route의 차이<br>&nbsp;&nbsp;&nbsp;&nbsp;- **router**: 기기(장비)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;· 전달 기능도 하지만, 전달 장비로는 적절하지 않다.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;· 라우팅 기능에 더 초점을 맞춘 장비이다.<br>&nbsp;&nbsp;&nbsp;&nbsp;- **routing**: 목적지로 가는 최적 경로를 선정하는 작업을 한다.<br>&nbsp;&nbsp;&nbsp;&nbsp;- **route**: 선정된 최적 경로<br>- 라우팅 테이블에는 최적 경로(Best Route)만 등록된다. | 하위 3계층 (Hardware 기능) |
| 2 | Data Link | - 스위치·허브 등 공유 장비로 연결된 LAN 구간에서 3가지 기능을 수행한다.<br>- **데이터 전달(forwarding)**<br>&nbsp;&nbsp;&nbsp;&nbsp;- 라우터는 폐기를 하기 때문에 적절하지 않다.<br>&nbsp;&nbsp;&nbsp;&nbsp;- 문제: 데이터 충돌 → 데이터 전송 실패 → 데이터 재전송 → 데이터 전송 지연<br>- **오류 제어(error control)**: 무결성(오염도)을 점검하는 것<br>&nbsp;&nbsp;&nbsp;&nbsp;- 송신지: 원본 데이터에 오류 검출 코드를 캡슐화해서 첨부한다(LAN card가 첨부).<br>&nbsp;&nbsp;&nbsp;&nbsp;- 수신지: 오류 검출 코드를 기반으로 원본 데이터의 무결성을 점검한다(LAN card가 점검).<br>- **공유 매체 접근 제어(media access control)**<br>&nbsp;&nbsp;&nbsp;&nbsp;- 공유 매체에서 발생하는 데이터 충돌과 전송 지연 방지<br>&nbsp;&nbsp;&nbsp;&nbsp;- `CSMA/CD`: 유선 LAN card(공유 장비가 아니라 PC의 랜카드)에 들어 있다.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;· `CSMA/CD` 기술이 장착된 LAN card를 Ethernet Card라고 한다.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;· Ethernet Card를 사용하는 망을 ethernet 망이라고 한다.<br>&nbsp;&nbsp;&nbsp;&nbsp;- `CSMA/CA`: 무선 LAN card에 들어 있다.<br>- ISO vs IEEE 구분: ISO는 Data Link를 1개 계층으로 정의했으나, IEEE는 기능이 많아 오류 제어 중심의 `LLC(Logical Link Control)`와 매체 접근 제어 중심의 `MAC(Media Access Control)` 2개 서브계층으로 분리했다. | 하위 3계층 |
| 1 | Physical | 상위 계층 데이터를 물리적으로 전달하기 위한 전기적·기계적·기능적·절차적 수단을 정의gks다(예: 전용회선 WAN 케이블 `V.35`의 커넥터 형태와 핀별 규격). | 하위 3계층 |

**Q.** pc는 몇 계층 장비인가?<br>
**A.** 컴퓨터는 크롬이나 outlook와 같은 애플리케이션을 가지고 있고, 랜카드, 운영체제를 모두 가지고 있으므로 7개의 기능을 모두 가지고 있어야 돌아가는 7계층 장비이다. 

### 장비별 수직 계층 포함 관계

OSI 7계층은 평면적 나열이 아니라 아래 계층이 받쳐주어야 위 계층이 동작하는 수직 구조이다. N계층 장비는 1계층부터 N계층까지의 기능을 모두 포함한다.

- L3 장비(라우터) = L1 + L2 + L3 포함 / L2 장비(스위치) = L1 + L2 포함 / PC = L1~L7 전체 포함
- 실무 응용: 스위치가 부족할 때 라우터의 3계층 기능(라우팅 테이블)을 끄고 2계층 기능(MAC Address Table)만 활성화하는 다운그레이드 방식으로 스위치처럼 전환해 사용할 수 있다.

- Ethernet 헤더는 주소 순서가 반대인 것에 주의해야 한다.
    - TCP 헤더(SrcPort | DstPort), IP 헤더(SrcIP | DstIP)는 근원지가 먼저 온다.
    - Ethernet 헤더(DstMAC | SrcMAC)는 목적지 MAC이 먼저 온다.
    - 목적지 MAC이 먼저 오는 이유: 프레임은 앞에서부터 비트 단위로 도착하므로, 목적지 MAC을 맨 앞에 두면 프레임을 다 받기 전에 빨리 판단할 수 있다.
        - LAN 카드: 목적지 MAC(6바이트)만 읽고 내 것이 아니면 바로 폐기한다.
        - 스위치: 목적지 MAC만 읽고 MAC 테이블을 조회해 바로 해당 포트로 전달을 시작할 수 있다(Cut-through 방식).
- Service program이 원본데이터(data)를 만든다. 
- TCP Header나 IP Header는 4, 3계층이므로 OS가 생성한다.
- Ethernet Header는 LAN card가 만든다.
- CRC: 오류검출 코드값(FCS)

### 캡슐화, 역캡슐화

![1796994653464](image/network_security/1796994653464.png)

- 송신 데이터는 원본 데이터와 제어 데이터로 구성된다. 제어 데이터 중 원본 데이터 앞에 붙는 제어 데이터를 헤더(Header), 뒤에 붙는 제어 데이터를 트레일러(Trailer)라고 하며, 상위 계층에서 내려와 누적된 본체 영역을 페이로드(Payload)라고 한다.
- 원본 데이터(Data) → TCP 헤더(송신/목적지 Port) 추가 = **Segment** <br>
    → IP 헤더(송신/목적지 IP) 추가 = **Packet** <br>
    → Ethernet 헤더(목적지/송신 MAC) + CRC(Trailer) 추가 = **Frame** <br>
    → 네트워크 어댑터 카드
- 각 단계에서 헤더 뒤에 붙은 상위 계층 데이터를 Payload라고 한다.

#### 캡슐화(Encapsulation)

송신지 PC가 상위 계층에서 하위 계층(L7 → L1)으로 내려가며 계층별 제어 정보를 추가하는 과정이다.
- 송신자측에서 주로 진행된다.
- HTTP Data를 전달하기 위해서 L4, L3, L2(어떤 2계층 구간에서 돌아가는냐에 따라 다르다. Ethernet LAN카드를 쓰면 Ethernet 헤더가 부착된다.) 헤더가 부착되어야 한다.
- 원본 데이터 생성(응용 계층): 클라이언트·서버 애플리케이션이 생성한다(HTTP: Chrome·Apache·Nginx, FTP: WS_FTP, SSH·Telnet: PuTTY·Xshell, DNS: BIND).
- L4(TCP/UDP)·L3(IP) 헤더 생성: 운영체제(OS)가 생성한다.
- L2(Ethernet) 헤더 및 트레일러 생성: 랜카드(LAN Card, NIC)가 생성한다.
- DNS 전송 계층 구분: DNS는 UDP와 TCP 두 방식을 모두 사용하지만 약 80~90%는 일반 질의·응답(UDP)이며, DNS 서버 간 DB 동기화(영역 전송) 등 신뢰성이 필요한 작업에서는 TCP를 사용한다.
- 4계층 TCP 단독 전송 시 캡슐화: 상위 응용 데이터 없이 TCP 제어 패킷만 전송할 때는 `[Ethernet][IP][TCP]`(4 → 3 → 2계층) 구조로만 부착된다.

#### De-encapsulation(역캡슐화)

수신지 PC가 하위 계층에서 상위 계층(L1 → L7)으로 올라가며 제어 정보를 검증·제거하는 과정이다. 목적지 주소가 불일치하거나 무결성 오류가 발견되면 즉시 폐기한다.

#### 중계장비 동작

스위치는 L2까지만 역캡슐화해 수신지 MAC과 MAC Address Table을 확인한 뒤 재캡슐화하고, 라우터는 L3까지만 역캡슐화해 수신지 IP와 Routing Table을 확인한 뒤 재캡슐화한다. 

- 중계장비를 7계층 장비를 둬도 된다. (o, x)<br>
    o. 7계층은 라우터 기능 가지고 있으므로 가능은 하다. 하지만 중계 구간에 L7 장비를 그대로 두면 매번 L7까지 해체·조립하느라 극심한 지연이 발생하므로 해당 구간에 필요한 계층 장비만 배치해야 한다.

### 통신 모델과 Protocol

| 통신체계 | 프로토콜 종류 | 용도 |
| --- | --- | --- |
| TCP/IP | HTTP, Telnet, TCP, UDP... | 미국방성에서 만든 통신 모델. 인터넷과 LAN에서 사용 |
| IPX/SPX | IPX, SPX, NPC... | Novel사의 Netware 시스템에서 사용 |
| AppleTalk | DDP, RTMP, ATP... | Apple사 제품의 LAN에서 사용 |
| DECnet | DPR, NSP, SCP... | 구 DEC사의 미니컴퓨터에서 사용 |
| XNS | IDP, SPP, PEP... | Xerox사의 네트워크에 사용 |

#### 독점적(상업적) vs 비독점적(비상업적) 프로토콜

- 상업적·독점적 프로토콜(Vendor-Specific Protocols)
    - 특정 업체에서 개발한 프로토콜이다.
    - 타 프로토콜과 호환이 불가능하다. 
    - 라이선스·독과점 문제가 생긴다. 
    - IPX/SPX(Novell), AppleTalk(Apple), DECnet(DEC), XNS(Xerox) 등
- 비상업적 통신 모델: TCP/IP
    - 인터넷은 누구나 접속하는 퍼블릭 망이므로 미 국방성에서 출발해 대학·연구기관으로 확산된 비상업적·개방형 프로토콜인 TCP/IP가 표준으로 채택되었다.
    - TCP/IP, 802.3 등

### OSI 모델과 TCP/IP 모델 비교

**TCP/IP 개정 배경**: TCP/IP는 1960년대에 먼저 등장했고 1980년대 초 OSI 7계층 표준이 발표된 이후 이를 반영해 4계층으로 체계화·개정되었다.

| OSI 7계층 | TCP/IP 4계층 | PC 내 실제 구현 주체 | 비고 |
| --- | --- | --- | --- |
| 7 Application · 6 Presentation · 5 Session | Application | 웹 브라우저(크롬), 메일 클라이언트 등 서비스 S/W | OSI Application과 범위가 다름(7·6·5 통합) |
| 4 Transport | Transport | 운영체제(OS) | 포트·세션 전송 제어 |
| 3 Network | Internet | 운영체제(OS) | 자격증 시험에서는 반드시 `Internet` 계층으로 표기 |
| 2 Data Link · 1 Physical | Network Access | 랜카드(LAN Card) 및 케이블 (Ethernet) | 하드웨어 영역 통합 |

→ 컴퓨터는 7계층의 기능을 모두 가지고 있다.

## 2) TCP/IP 프로토콜 스택

![1796996084967](image/network_security/1796996084967.png)

패킷 분석에서는 프로토콜을 계층별로 수평 암기하는 것이 아니라, 상위 서비스 데이터가 내려오며 어떤 하위 헤더로 캡슐화되는지 수직(위 → 아래)으로 읽어야 한다.

### Application Layer

- HTTP: Web Client와 Web Server 사이에서 **평문의** 웹문서를 송수신한다.
    - 예) aphche
- HTTP**S**: Web Client와 Web Server 사이에서 **암호화된** 웹문서를 송수신한다.
    - 인증서 기반의 암호화 기술을 사용한다.
    - HTTP + SSL
    - 예) apache + 인증서(apache 환경설정에 연동)
- **S**HTTP: Web Client와 Web Server 사이에서 **암호화된** 웹문서를 송수신한다.
    - 키 기반의 암호화 기술을 사용
    - HTTP + SSH: 보안에서 약간 light해서 사용하지 않고, HTTPS를 주로 사용한다.
- FTP: 파일 전송
    - FTP server Pg(page)
        - 20번 port: 일반 데이터 전송
        - 21번 port: 제어 데이터 전송
- FTP**S**: 전송되는 파일을 암호화
    - FTP + SSL(인증서 기반 암호화)
- **S**FTP: 전송되는 파일을 암호화
    - FTP + SSH(키 기반 암호화): 주로 이용
- Telnet: 평문의 명령어 기반의 원격 접속
- SSH: 암호화된 명령어 기반의 원격 접속(Telnet + SSH)
- SNMP(Simple Network Management Protocol): 망 관리하기 위해 사용하는 프로토콜

#### 보안 방식(SSL vs SSH)
응용 계층의 기존 평문 프로토콜에 암호화 보안을 결합할 때 S가 붙는 위치에 따라 기반 기술이 달라진다.

| 구분 | `S` 위치 | 기반 보안 기술 | 특징 | 프로토콜 예시 | 실무 채택 여부 |
| --- | --- | --- | --- | --- | --- |
| SSL 계열 | 뒤 (`...S`) | 인증서 기반 | 암호화·무결성·신뢰성 통합 제공, 상대적으로 무거움 | `HTTPS` (HTTP+SSL, 443), `FTPS` (FTP+SSL) | `HTTPS` 채택 / `FTPS` 미채택 |
| SSH 계열 | 앞 (`S...`) | 키 기반 | 키 기반 암호화 수행, SSL 대비 가벼움 | `SHTTP` (HTTP+SSH), `SFTP` (FTP+SSH) | `SFTP` 채택 / `SHTTP` 미채택 |

- 실무 채택 기준: 웹 서비스는 결제·개인정보·인증 등 높은 신뢰성과 무결성이 요구되므로 인증서 기반의 HTTPS(예: Apache + 인증서)를 채택하고 SHTTP는 사용하지 않는다. 반대로 파일 전송은 인증서 기반 암호화가 너무 무거워 FTPS 대신 키 기반의 SFTP를 채택한다.

#### 주요 응용 계층 프로토콜과 기본 포트

| 프로토콜 | 전송 계층 | 기본 포트 | 주요 역할 및 실무 포인트 |
| --- | --- | --- | --- |
| `HTTP` | TCP | `80` | WC와 WS사이에서 평문화 웹 문서 송수신 |
| `HTTPS` | TCP | `443` | WC와 WS사이에서 암호화된 웹 문서 송수신 |
| `FTP` | TCP | `20`, `21` | `20`번은 일반 데이터 전송, `21`번은 제어 데이터(인증·수신 확인). 방화벽 정책 설정 시 `21`번뿐 아니라 `20`번도 함께 고려해야 하며 Active/Passive 모드에 따라 동작이 달라질 수 있음 |
| `Telnet` | TCP | `23` | 평문화된 원격 접속 |
| `SSH` | TCP | `22` | 암호화된 원격 접속 |
| `DNS` | UDP / TCP | `53` | 도메인-IP 조회(주로 UDP) 및 서버 간 DB 동기화(TCP) |
| `TFTP` | UDP | `69` | 인증·연결 절차 없이 단순·경량으로 수행하는 파일 전송 |
| `SNMP` | UDP (기본) | `161` | 네트워크 장비·서버의 설정, 성능, 로그를 중앙에서 수집·관제 |

#### SNMP 중앙 관제 구조와 보안 영역·망별 통신 원리

- SNMP(Simple Network Management Protocol) 동작 구조: 중앙의 `SNMP Manager` 서버가 관리 대상 장비(라우터·스위치·방화벽·서버) 내부에 탑재된 `SNMP Agent` 및 `MIB`(관리 정보 DB)와 통신하여 장비 상태와 로그를 수집·모니터링한다. 기본 전송은 빠른 수집을 위해 UDP(`161`)를 사용하지만, 실무에서는 중요 로그 유실을 막기 위해 TCP로 전환해 운영하기도 한다.
- 보안 영역 구분:
    - Application(7계층) 영역은 애플리케이션 보안에 해당하며, 그중 `HTTP`/`HTTPS`는 공격 빈도가 매우 높아 웹 보안(웹 해킹)으로 독립 분리해 다룬다.
    - Transport(4계층) + Internet(3계층) 영역이 네트워크 보안의 핵심이며, 3·4계층 분석 대상 핵심 5개 프로토콜은 `TCP`, `UDP`, `IP`, `ARP`, `ICMP`이다.
- 내부망 vs 외부망 통신 원리: 동일 LAN 내부망에서는 L2 MAC 주소만으로 통신이 가능하지만, 외부망(인터넷 구간)을 통과할 때는 L3(IP)와 L4(TCP/UDP)가 필수적으로 동작한 뒤 목적지 LAN에 도착해 다시 L2 MAC 주소로 최종 전달된다.

### Network 계층(3, 4계층)

외부망 통신을 할 때 사용(내부망 통신할 때는 LAN개념만 이용해도 된다.)
- Transport Layer
    - TCP 방식의 수업
        - 장점: 상호 신뢰성이 있다.
        - 단점: 진도가 느림. 
    - UDP 방식의 수업
        - 장점: 빠르게 전달이 가능하다.
        - 단점: 상호 신뢰성이 없다.
- Internet Layer
    - 필수: `IP` / 유틸리티: `IGMP`(LAN 구간 멀티캐스트), `ICMP`, `ARP`, `RARP`
    - 상위 데이터 전송 시 `IP` 헤더는 필수 부착, 유틸리티는 필요 시만 사용한다.

### Network Access Layer

- `LAN or WAN` (Ethernet Card, `CSMA/CD`)
- 2계층 헤더·트레일러(`FCS`/`CRC`) 및 물리 전송

## 3) TCP(Transmission Control Protocol)

### TCP(Transmission Control Protocol) Header

![1796996677856](image/network_security/1796996677856.png)

- C:\Users\EZ\Downloads\수업자료\수업자료\추적파일\http_google
    - 분석 결과가 아니라 오리지날로 보는 방법
        - TCP 우클릭 → 프로토콜 설정 → Allow subdissector to reassemble TCP streams 해제 & Analyze TCP sequence numbers 해제
- 기본 20바이트이며, 옵션을 포함하면 최대 60바이트로 구성된다.
    - 가변 길이 헤더를 가지고 있다고 한다. → 가변 길이 헤더는 반드시 HLEN을 가지고 있어야 한다. HLEN의 길이가 데이터의 길이를 의미한다.
- 흐름제어와 관련있는 필드는 window size 와 window Scale이다.
- 신뢰성 관련 필드는 sequence number, acknowledgement number이다.
- checksum: 오류 검출 코드
    - TCP헤더의 오류 검출 코드는 운영체제가 만들어서 붙여준다.
    - CRC는 랜카드가 부착하는 오류 검출 코드이다.
- Payload가 생략될 수 있다.
- `URG` (Urgent) 플래그와 `Urgent Pointer`: 전송 순서를 바꿔 긴급하게 먼저 보내야 하는 패킷에 `URG=1`을 마킹하며, 여러 패킷에 `URG=1`이 설정된 경우 `Urgent Pointer` 값(예: `UP=100`, `200`, `300`)으로 우선순위를 구분한다. 과거 멀티미디어·품질 제어에 쓰였으나 현재는 거의 사용하지 않는다.

### TCP 기능

- TCP는 애플리케이션(FTP, SSH, Telnet, HTTP, HTTPS)의 비서 역할을 한다.
- TCP는 Data를 싣고 갈 수도 있고, 싣고 가지 않을 수도 있다. 예를 들어 3-way handshake나 4-way handshake 과정의 TCP 세그먼트에는 Data가 없다.

1. 데이터 전송 전: `3 way handshake`로 송수신지 간 상태 확인 및 가상 회선 수립
2. 데이터 전송 중: 신뢰성, 오류제어, 흐름제어 수행
3. 데이터 전송 후: `4 way handshake`로 세션 종료 확인

### TCP Flags 6비트

- 데이터 전송 전 과정<br>
    ![1796779774494](image/network_security/1796779774494.png)<br>
- 데이터 전송 후 과정
    - 000001
- 데이터 전송 중 과정
    - 나머지 Flags

#### 제어 플래그(Flags) 6비트 순서와 보안관제 관점 판별 기준

| 비트 순서 | 플래그 | 의미 | 보안관제 비정상 패킷 판별 관점 |
| --- | --- | --- | --- |
| 1 | `URG` | Urgent (긴급 데이터) | 정상 흐름에서는 전송 전 `SYN=1`, 전송 후 `FIN=1`(실제 종료 패킷에서는 `ACK`와 함께 사용될 수 있음), 전송 중에는 `SYN=0`·`FIN=0` |
| 2 | `ACK` | Acknowledgement (수신 확인) | `SYN=1`과 `FIN=1`이 동시에 켜져 있거나 단계 순서가 맞지 않으면 비정상(공격) 패킷으로 간주해 폐기(Drop) |
| 3 | `PSH` | Push (상위 계층 즉시 전달) | - |
| 4 | `RST` | Reset (강제 연결 초기화·종료) | - |
| 5 | `SYN` | Synchronize (연결 요청·동기화) | - |
| 6 | `FIN` | Finish (정상 연결 종료 요청) | - |

### TCP 연결 설정(3-Way Handshaking)

3-Way Handshake는 데이터 전송 전 송수신지 간 통신 가능 상태를 사전 확인하고 양방향 가상 회선을 수립하는 과정이다.

![1796998949183](image/network_security/1796998949183.png)

- 핵심 응답 번호 공식:`AN = SN + 이` (단, `3-Way Handshake`와 `4-Way Handshake`에서는 실제 데이터 길이 `이`이 `0`이어도 제어 플래그 점유를 반영해 잠정적으로 `이 = 1`로 계산)
- 1단계 (Client → Server):
    - 클라이언트가 `SYN=1`, `SP=1606`, `DP=80`, `SN=300`(클라이언트 초기화 번호 ISN/INI), `AN=0`으로 연결 요청을 전송한다.
    - 상태 전이: Client `Closed` → `SYN Sent`
- 2단계 (Server → Client, 포트 상태에 따른 분기):
    - 포트가 닫혀 있는 경우(비활성): 서버가 `ACK=1`, `RST=1`, `AN=301`을 회신하고 연결 시도를 즉시 종료한다(반드시 암기해야 할 포트 닫힘 응답 패턴).
    - 포트가 열려 있는 경우(정상): 서버가 `ACK=1`, `AN=301`(`300+1`), `SYN=1`, `SN=100`(서버 독립 초기화 번호), `SP=80`, `DP=1606`을 회신한다. 이 시점에 Client → Server 방향 가상 회선이 수립된다.
    - 상태 전이: Server `Listen` → `SYN Received`
    - syn과 ack이 1이므로 2번째 단계이다.<br>![1796782882219](image/network_security/1796782882219.png)
- 3단계 (Client → Server):
    - 클라이언트가 `ACK=1`, `SN=301`, `AN=101`(`100+1`)을 회신한다. 이 시점에 Server → Client 방향 가상 회선(virtual channel)도 수립되어 양방향 통신이 가능해진다.
    - 상태 전이: Client `Established`, Server `Established`
- 연결 지향(Connection-Oriented)의 의미: 대형마트에 출발하기 전 휴무일 여부를 미리 전화로 확인하는 것처럼, 1~3번 패킷으로 상대 서비스가 열려 있음을 확인한 뒤에만 4번 실제 응용 데이터(`HTTP GET`)를 전송한다.

#### netstat 실습과 3-Way Handshake의 본질

3계층 주소 확인이 `ipconfig`라면, 4계층 포트 및 연결 상태 확인은 `netstat` 명령어를 사용한다.

- 주요 옵션:
    - `netstat -an`: 호스트명·서비스명 변환 없이 IP와 포트 번호를 숫자로 그대로 표시<br>
    ![1796780880691](image/network_security/1796780880691.png)
    - `netstat -ano`: 각 연결을 점유 중인 프로세스 식별자(`PID`)까지 함께 출력. 확인한 `PID`는 Windows 작업 관리자의 `자세히` 탭에서 역추적할 수 있다(예: `0.0.0.0:135 LISTENING`의 `PID 1884` → `svchost.exe`).<br>
    ![1796781003949](image/network_security/1796781003949.png)
    - 로컬 주소: 나
        - 135, 445 -> 포트 번호
- 주요 상태 해석:
    - `LISTENING`: 서버 측 포트가 개방되어 연결 요청을 대기 중인 상태이다.
    - `ESTABLISHED`: 3-Way Handshake가 완료되어 가상 회선이 수립된 상태(예: `127.0.0.1:39001 ↔ 127.0.0.1:61145`)
        - http://127.0.0.1:2000 => 현재 이 컴퓨터에 설치된 프로그램 중에 2000번째 프로그램을 웹 브라우저로 보여줘.
        - http://localhost:8000 => 현재 이 컴퓨터에 설치된 프로그램 중에 8000번째 프로그램을 웹 브라우저로 보여줘.
- 루프백 주소(`127.0.0.1` = `localhost`): 현재 내 컴퓨터 자신을 가리키는 주소이다(예: `http://127.0.0.1:2000`, `http://localhost:8000`).
- 3-Way Handshake의 핵심 본질: 3-Way Handshake는 물리적인 컴퓨터 간 연결이 아니라 프로그램(프로세스) 간의 연결 설정이다. 따라서 서로 다른 PC 사이뿐 아니라 동일 PC 내부의 두 프로그램 사이(`127.0.0.1` ↔ `127.0.0.1` `ESTABLISHED`)에서도 정상적으로 발생한다.
    - ` TCP    127.0.0.1:39001        127.0.0.1:61145        ESTABLISHED     16296`
        - 127.0.0.1 내 컴퓨터 안에 39001 프로그램과 61145 프로그램이 있는데 39001 프로그램이 syn를 던져서 61145이 `syn + ack`를 던진 상태이다.

- Q. 3WHS의 일부분이다. 괄호 부분을 모두 합한 값은?

    ![1797001241033](image/network_security/1797001241033.png)

    그 다음 sn은 374가 될 것이다.
    
    A. ❶1 + ❷0 + ❸0 + ❹1 + ❺768 + ❻1 + ❼0 + ❽768 + ❾1 + ❿374 = **1914**
    - SYN 패킷은 1바이트를 소비한 것으로 보므로 AN = 상대 SN + 1이다.
    - 대화로 풀면 다음과 같다.

        ```
        ① Client: SYN=1, ACK=0, SN=767, AN=0
           "연결하자! 내 번호는 767부터 시작할게."

        ② Server: SYN=1, ACK=1, SN=373, AN=768
           "알겠어(ACK). 767 받았으니 768부터 보내 줘(AN = 767 + 1).
            나도 연결할게(SYN). 내 번호는 373부터 시작할게(SN)."

        ③ Client: SYN=0, ACK=1, SN=768, AN=374
           "알겠어(ACK). 373 받았으니 374부터 보내 줘(AN = 373 + 1).
            네가 768 달라고 했으니 768부터 보낼게(SN)."
        ```

    - 내 다음 SN = 상대가 마지막으로 보낸 AN

- 번호 체인 규칙: 이전 단계의 `AN`이 다음 단계(반대 방향)의 `SN`이 되며, 이 연결 고리는 `4-Way Handshake`로 세션이 종료될 때까지 끊어지지 않고 이어진다.
- 보안 관점(4계층 vs 5계층 세션 하이재킹): 4계층에서는 `Sequence Number`가 사실상 통신 상대를 확인하는 인증값 역할을 한다. 중간자 공격(MITM)으로 이 시퀀스 번호를 가로채 세션을 탈취하는 것이 4계층 세션 하이재킹이며, 웹 쿠키·세션 인증값을 탈취하는 것이 5계층 세션 하이재킹이다.

### 정상적인 트래픽 전송 과정

![1797002395414](image/network_security/1797002395414.png)
- 수신 호스트는 `AN = SN + Data Size`로 응답한다.
- SN=5000(500) → AN=5500 / SN=5500(600) → AN=6100 / SN=6100(300) → AN=6400
- 속도가 느릴 수 밖에 없다 → 흐름 제어 기술이 출현했다.
- AN을 통해 TCP의 신뢰성을 더해준다.
- 정상 전송 시 `SN`/`AN` 누적: `SN=5000`(`500B` 전송) → `AN=5500` 수신 → `SN=5500`(`600B` 전송) → `AN=6100` 수신 → `SN=6100`(`300B` 전송) → `AN=6400` 수신.
- `Sequence Number`의 이중 역할
    1. 데이터 전송 순서 표시
    2. 단편화 시 재조립 번호 역할(`500B`, `600B`, `300B`처럼 단편화가 필요 없는 작은 데이터에도 전송 순서를 위해 `SN`이 부여됨).

### 비정상적인 트래픽 전송 과정

![1797002385235](image/network_security/1797002385235.png)

- 부분 손실 시 재전송: `SN=5000`으로 `500B`를 보냈으나 수신 측이 `AN=5200`을 회신하면 뒤 `300B` 손실을 인지하고 재전송한다. 다시 `AN=5400`이 오면 남은 `100B`를 재전송해 `AN=5500`을 확인한 뒤에야 다음 데이터를 보낸다.
- TCP 헤더에 데이터 크기 필드가 없는 이유: TCP 헤더에는 페이로드 길이를 알려주는 필드가 없다. 수신 측에 크기 힌트를 주지 않았는데도 송신 측이 계산한 정확한 `AN` 값이 회신된다면, 데이터가 중간에 유실되지 않고 무사히 도착했음을 확신할 수 있다.
- `HLEN` (Header Length, 4 bits): TCP 헤더는 기본 `20B`에 옵션 최대 `40B`가 추가되는 `20~60B` 가변 길이 구조이다. 헤더가 끝나는 지점(데이터 시작점)을 정확히 알아야 하므로 `HLEN` 필드가 반드시 필요하다.

#### 송신측에서 재전송 시도

![1797002594382](image/network_security/1797002594382.png)

- ACK 유실·미수신 시 재전송 타이머: 응답(ACK)이 일정 시간 동안 오지 않으면 재전송하며, 기준 타이머는 대략 RTT × 2이다. 여기서 TCP의 RTT(왕복 지연 시간)는 3-Way Handshake 시점에 양측이 측정해 기록해 둔다.
    - RTT는 3-way-handshaking에서 결정된다.

### 트래픽 흐름제어

흐름 제어(Flow Control)는 수신 측 처리 능력에 맞춰 송신 측이 한 번에 연속 전송할 수 있는 최대 데이터 용량(`Window Size`, 단위: bytes)을 조절하는 기능이다. `Window Size`는 수신 측의 `LAN Card(버퍼) → RAM → CPU` 리소스 사양에 따라 결정된다.

![1797039492887](image/network_security/1797039492887.png)

- 수신 측이 `Window Size=3000`을 제시하면 송신 측은 2개 세그먼트(`1400+1400=2800B`)를 연속 전송하고, 수신 측은 `AN=7800`을 1회 응답한다.
- 이어 수신 측이 여유 공간 부족으로 `Window Size=1000`으로 축소 통보하면, 송신 측은 `SN=7800`(`1000B`) 1개만 전송하고 `ACK=8800`을 수신한다.
- 3-Way Handshake에서 최대 `Window Size`를 교환하더라도 처음부터 최대치를 한꺼번에 보내지 않고 2개 → 4개 → 8개처럼 2의 배수승으로 점진적으로 늘려 전송한다.
- `Window Scale(WS)`: 기본 TCP 헤더의 `Window size` 필드는 16비트(최대 `65,535B`)로 제한된다. 고성능 장비·광케이블 환경에서 이 한계를 확장하기 위해 TCP Options의 `Window scale` 옵션을 사용한다. 예를 들어 1번 패킷의 기본값이 `8192B`이고 `Shift count: 2`(배율 ×4)이면 실제 최대 윈도우 크기는 `8192 × 4 = 32,768B`가 된다.

- 흐름 제어 시나리오의 L7·MSS 관점 역추론:
    - `SN=5000(1400)`, `SN=6400(1400)`, `SN=7800(1000)`, `SN=8800(800)` 구성은 원래 7계층에서 생성된 `3,800B` 데이터 1개와 `800B` 데이터 1개를 `MSS=1,400` 기준으로 분할(`1400+1400+1000`과 `800`)한 결과이다.

#### `http_google.pcapng` 1~12번 전체 흐름 확인

![1796791993089](image/network_security/1796791993089.png)

- 1~3번(3WHS) 
- 4번(HTTP GET, Len=627, PSH, ACK) 
- 5번(TCP ACK)
    - 5번째 라인은 응답을 하는 패킷이기 때문에 데이터가 없다. ACK넘버를 보고 파악.
- 6·7번(HTTP 200 OK + Continuation 각 1406B 2연속 전송)
    - Q. 왜 6, 7연속해서 줬을까?
        - Window Size확인: 클라이언트의 Win=16872 범위 안에서는 ACK를 기다리지 않고 연속으로 보낼 수 있다.
        - Window Scale을 옵션으로 줘서 Win 필드의 최대값(65535)보다 더 큰 용량을 알려줄 수 있다. (Win 값 × WS 배수)
- 8번(묶음 TCP ACK): 확인
- 9·10번(HTTP 2연속): 데이터 연속으로 보내기
- 11번(묶음 TCP ACK) 
- 12번(Continuation): 매 패킷마다 1:1로 ACK를 보내지 않고 수신 가능한 범위 안에서 연속 전송 후 묶음 ACK를 회신한다.

#### 연속 전송 중 누락 처리(`SACK`)와 TCP 헤더 기능별 필드·`Checksum` vs `CRC`

![1797039516338](image/network_security/1797039516338.png)

- 연속 전송 중 중간 누락과 `SACK`: `SN + Data Size = 다음 SN` 규칙(`3000+1400=4400`, `4400+1400=5800`, `5800+1400=7200`)에 따라 `4400`, `5800`(누락), `7200` 3개가 연속 전송되면, 수신 측은 시퀀스 불연속을 통해 `5800` 누락을 인지한다(`NAK=5800`).
    - OS 기본 정책: 누락 지점 포함 연속 구간 3개 패킷을 전부 재전송한다.
    - `SACK`(`SACK_PERM`) 활성화 시: 누락된 `5800`번 세그먼트만 선택적으로 재전송해 대역폭 낭비를 줄인다(TCP/IP 옵션 설정 변경은 Windows OS 레지스트리 편집기에서 수행).
- TCP 헤더 기능별 담당 필드 정리:
    - 연결성: `Source/Destination Port`, `Sequence Number`, `Acknowledgement Number`, `SYN`/`ACK`/`FIN`
    - 신뢰성: `Sequence Number`, `Acknowledgement Number`
    - 흐름 제어: `Window Size`, `Window Scale`
    - 오류 제어: `Checksum`, `Acknowledgement Number`
- 오류 제어 주체별 비교(`Checksum` vs `CRC`):
    - 송신자 측 오류 제어: `AN` 확인을 통한 미수신·부분 손실 재전송
    - 수신자 측 오류 제어: 4계층 `Checksum`은 OS가 TCP 헤더와 Data를 검증하며, 2계층 `CRC`는 랜카드(NIC)가 프레임 전체를 검증한다.
- 흐름 제어 시나리오의 L7·MSS 관점 역추론:
    - `SN=3000(1400)`~`SN=8600(1000)` 5개 세그먼트는 `6,600B` 단일 데이터를 `MSS=1,400`으로 5분할한 것이며, 3WHS에서 `MSS=1,400`을 사전에 공유했기 때문에 중간 `5800`이 유실되어도 수신 측이 누락 구간을 파악해 `NAK=5800`을 요청할 수 있다.

#### Window Size가 0인 경우

![1797038765969](image/network_security/1797038765969.png)

- 수신 측 버퍼가 가득 차면 Window size 0을 보낸다.
- 송신 측은 전송을 멈추고 Keep Alive로 상태를 확인한다.
- Window size 1000이 오면 800 + 200바이트를 보낸다.
- `Zero Window`와 `Keep-Alive`: 수신 측 버퍼·리소스가 가득 차 더 이상 받을 수 없으면 `Window size: 0`을 통보한다. 이는 무한대 전송 허용이 아니라 송신 중단 지시이다. 송신 측은 전송을 멈추고 대기하다가 주기적으로 `Keep-Alive` 패킷을 보내 수신 가능 여부를 확인하며, 수신 측이 `Window size: 1000` 등으로 회복 응답을 보내면 전송을 재개하고 무응답이면 세션을 종료한다.

### TCP 연결 종료(4-way Handshake)

4-Way Handshake(4-Way Termination)는 양방향으로 열려 있던 가상 회선을 한 방향씩 순차적으로 닫는 과정이다. 먼저 Server → Client 방향이 종료되고, 클라이언트가 TIME_WAIT(2MSL)을 대기한 뒤 Client → Server 방향까지 완전히 종료된다.
- 양쪽이 각자 FIN("이제 안 보낸다")을 보내고 상대가 ACK("알았다")로 답하는 과정이 두 번 일어나서 4번이 된다.

![1797040576089](image/network_security/1797040576089.png)

1. 1단계 (Client → Server): 클라이언트가 `FIN` 전송 (`Established` → `FIN_WAIT_1`).
2. 2단계 (Server → Client): 서버가 `FIN`을 수신해 `CLOSE_WAIT` 상태로 진입하고 `ACK` 회신. 클라이언트는 `ACK`를 받고 `FIN_WAIT_2`로 전환.
3. 3단계 (Server → Client): 서버 내부 애플리케이션이 `Close()` 종료 처리를 마치면 서버가 `FIN` 전송 (`CLOSE_WAIT` → `LAST_ACK`).
4. 4단계 (Client → Server): 클라이언트가 `FIN`을 받고 `TIME_WAIT(2MSL)` 상태로 전환하며 최종 `ACK` 회신. 서버는 `ACK` 수신 즉시 `CLOSED`, 클라이언트는 `2MSL` 경과 후 `CLOSED`.
- 3-way가 아니라 4-way인 이유
    - 연결 설정 때는 서버가 SYN과 ACK를 한 패킷(SYN+ACK)으로 합쳐 보낸다.
    - 종료 때는 서버에 아직 보낼 데이터가 남아 있을 수 있어서 ACK(②)를 먼저 보내고, Application 정리(④)가 끝난 뒤 FIN(⑤)을 따로 보낸다.
- 먼저 끊자고 한 쪽(Client)이 TIME_WAIT을 가지므로, 마지막에 CLOSED되는 쪽도 Client이다.
- 2MSL: MSL(Max Segment Lifetime)의 2배만큼 기다린다.
- 패킷 판별 요령: 2번 ACK와 5번 FIN이 같은 방향(Server → Client)으로 연속 전송
- 세션 종료 순서: Server → Client 방향 먼저 종료 후, 2MSL 경과 뒤 Client → Server 종료
- 상태 확인 명령: Windows CMD에서 netstat -an / netstat -ano (PID 역추적)

#### 실무 장애 포인트

1. `CLOSE_WAIT` 과다 누적: 서버에 `CLOSE_WAIT` 상태가 비정상적으로 많이 쌓여 있다면 네트워크 회선 문제가 아니라 서버 애플리케이션의 `Close()` 종료 처리 로직 이상을 점검해야 한다.
2. `TIME_WAIT(2MSL)`의 필요성: 클라이언트가 마지막 4단계 `ACK`를 보낸 직후 즉시 `CLOSED`로 닫아버리면, 만약 그 마지막 `ACK`가 네트워크에서 유실되어 서버가 `FIN`을 재전송했을 때 클라이언트가 응답할 수 없다. 그 결과 서버는 소켓을 닫지 못하고 리소스를 계속 점유하다 장애·다운으로 이어질 수 있으므로, 클라이언트는 마지막 `ACK` 유실에 대비해 `2MSL` 동안 대기한다.
    ![1797040313143](image/network_security/1797040313143.png)


### WireShark 툴에 익숙해지기

#### `dns_axfr.pcapng` - TCP 전체 생명주기와 4-Way 판별 요령

![1796795053936](image/network_security/1796795053936.png)

`dns_axfr.pcapng`(총 11개 패킷, `172.16.16.164:1108` ↔ `172.16.16.139:53`)는 TCP 기반 DNS 영역 전송(DB 백업, `AXFR`, `contoso.local`)의 전송 전·중·후 전체 흐름을 한 번에 보여준다. 53번은 DNS이다.

- No.1~3: `3-Way Handshake` (`SYN` → `SYN, ACK` → `ACK`)
- No.4~7: `DNS` 데이터 송수신 및 `ACK`
- No.8~11: `4-Way Handshake` (`FIN, ACK` → `ACK` → `FIN, ACK` → `ACK`)
- 4-Way Handshake 판별 요령: 플래그 이름만 보지 말고 반드시 방향(송·수신 IP 위치)을 함께 확인해야 한다. 정상적인 4-Way라면 가운데 2번째 `ACK`(No.9)와 3번째 `FIN, ACK`(No.10)이 같은 방향(`172.16.16.139` → `172.16.16.164`)으로 연속 전송된다.

#### `http_espn.pcapng` - 대용량 추적파일 분석 전략("숲 → 나무")

패킷이 수백~수만 개에 달하는 추적파일(`http_espn.pcapng`, 956개 패킷)을 1번부터 무작정 읽는 것은 비효율적이므로, 전체 흐름(숲)을 먼저 파악한 뒤 의심 구간(나무)으로 좁혀 들어갑니다.

- `통계 > 플로우 그래프(Flow Graph)`: 시간순 패킷 시퀀스를 화살표 다이어그램으로 자동 시각화한다. `All Flows`와 `TCP Flows` 전환이 가능하며, `내보내기(E)`로 PNG나 PDF(`espn.pdf`) 파일로 저장할 수 있다. 목적지 포트 `53`(`4.2.2.1`)은 DNS, 포트 `80`은 HTTP 웹 서버로 우선 추정한다.<br>![1796795579409](image/network_security/1796795579409.png)

- `통계 > 대화(Conversations)`: 계층별 통신 쌍을 한눈에 집계한다(`Ethernet · 1`, `IPv4 · 14`, `TCP · 25`(모두 포트 80), `UDP · 14`(모두 `4.2.2.1:53`)).<br>
    ![1796795932575](image/network_security/1796795932575.png)
    - 트래픽 규모 파악: 단순 패킷 수보다 `바이트(Bytes)` 기준으로 정렬해 실제 송수신 용량을 확인한다(최다 `205.234.218.129` `440kB`, 최소 `199.181.132.250` `1kB`).
        - 가장 많이 방문한 사이트는 패킷이 가장 큰 주소이다.
    - 보안관제 관점: 트래픽이 많은 정상 대형 사이트보다 평소 잘 가지 않거나 소량만 통신한 희귀 사이트가 이상 징후 및 악성 통신의 핵심 관제 대상이다.
    - `Ethernet` 탭에 MAC 쌍이 1개만 표시되는 이유<br>![1796796992661](image/network_security/1796796992661.png)
        - 통신한 14개 IP가 모두 외부망 서버이므로, 2계층 프레임에서는 클라이언트 MAC(`00:21:70:b0:56:f0`, `172.16.0.122`)과 게이트웨이 MAC(`00:26:0b:31:07:33`) 1쌍만 기록되기 때문이다.
        - 주소 A는 외부망에 접근한 것이므로 gateway mac address만 있으면 된다. -> 주소 B는 gateway의 주소이다.

#### 필터링·패킷 추출과 HTTP `301 Redirect`·`200 OK` 통합 흐름

- `필터로 준비` vs `필터로 적용`: 대화 목록에서 특정 통신 쌍 우클릭 시 `필터로 준비`는 디스플레이 필터 입력창에 구문만 채워 주고(Enter 필요), `필터로 적용`은 즉시 필터링을 실행한다(예: `ip.addr==172.16.0.122 && ip.addr==199.181.132.250`).<br>
![1796796137033](image/network_security/1796796137033.png)

- 지정 패킷 추출 및 포맷 변환: `파일 > 지정한 패킷 내보내기`에서 `표시된 패킷`만 선택해 별도 파일로 저장할 수 있다. 저장 형식은 구버전 `.pcap`과 최신 `.pcapng`(Next Generation)를 지원하므로 타사 분석기와 연동할 때 형식 변환 용도로도 활용한다.
- `172.16.0.122` ↔ `199.181.132.250` (No.3~8) 분석: 클라이언트가 `GET / HTTP/1.1` 요청 시 `User-Agent`, `Accept-Language`, `Accept-Encoding`, `Accept-Charset` 등 브라우저·환경 정보를 함께 전달하고, 서버가 `301 Moved Permanently`(`Location: http://espn.go.com/`, 영구 이전 리다이렉트)로 응답한 뒤 클라이언트가 `ACK`를 보냅니다.
- `172.16.0.122` ↔ `63.85.36.8` (No.418~424) 분석: 3WHS 이후 특정 리소스 URI(`GET /mas/js/external_alc.js HTTP/1.1`)를 요청하면 `ACK` → `200 OK (application/x-javascript)` → `ACK` 순으로 정상 수신한다.
- `http_espn.pcapng` No.1~17 통합 흐름<br>
    ![1796797338697](image/network_security/1796797338697.png)
    - 1: 접속할 사이트(www.espn.com)의 ip를 dns서버에게 물어본다.(3-way handshake가 없으므로 udp로 통신) 
    - 2: ip address(`199.181.132.250`)를 알려준다.
    - 3 ~ 5: 3-way handshake
    - 6: 1차 DNS(UDP): `www.espn.com` 질의(GET / HTTP/1.1 요청) → `199.181.132.250` 응답
    - 7: 1차 TCP 3WHS: HTTP/1.1 `301 Moved Permanently`(`http://espn.go.com/`로 이동 안내) → `ACK`
    - 8: 알겠다.
    - 9: 2차 DNS(UDP): `http://espn.go.com/`의 ip주소 dns서버에게 질의
    - 10: http://espn.go.com/의 ip주소는 `68.71.208.11` 응답.
    - 11 ~ 13: 2차 TCP 3WHS: `GET /` 요청 → `200 OK` 정상 웹페이지 수신
    - 14: 68.71.208.11로 get요청을 보낸다.

#### Wireshark TCP 분석기 재활성화와 TCP 이상 징후 4종

해제했던 `Allow subdissector to reassemble TCP streams`와 `Analyze TCP sequence numbers`를 다시 활성화하면, Wireshark가 `SN`/`AN` 흐름을 자동 추적해 이상 징후를 Info 열에 검은 배경·붉은 글씨와 대괄호(`[...]`) 태그로 강조 표시한다. 대괄호는 메타데이터를 붙여서 이상하다는 것을 알려준다.

- `tcp_dupack.pcapng` (9패킷)<br>
    ![1796798842248](image/network_security/1796798842248.png)
    - 주요 관찰 패턴 및 Wireshark 표시: `[TCP Dup ACK 1#1~#3]` 3회 연속 후 `[TCP Fast Retransmission]`
    - 발생 원인 및 실무 해석: 중간 패킷 누락 시 수신 측이 동일 ACK를 3회 반복 통보하면 타이머 만료 전 송신 측이 즉시 빠른 재전송 수행
- `tcp_retransmissions.pcapng` (6패킷, `10.3.30.1`→`10.3.71.7`)<br>
    ![1796798996395](image/network_security/1796798996395.png)
    - 주요 관찰 패턴 및 Wireshark 표시: 동일 데이터(`Len=648`)를 약 2배 간격(`0.0s→0.2s→0.6s→1.2s→2.4s→4.8s`)으로 `[TCP Retransmission]`
    - 발생 원인 및 실무 해석: 데이터를 보내면 응답(ACK)이 와야 하는데, 수신 측 ACK 미도착으로 재전송 간격을 점진적으로 늘리며 재시도
- `tcp_zerowindowdead.pcapng` (8패킷, `195.81.202.68:80`↔`172.31.136.85:38760`)<br>
    ![1796799112360](image/network_security/1796799112360.png)
    - 주요 관찰 패턴 및 Wireshark 표시: `[TCP ZeroWindow]`(`Window: 0`) ↔ `[TCP Keep-Alive]` 간격 확대(약 3초→6초→13초)
        - 85번이 68번에게 window size가 0이라고 알린다.
        - 3초 쉬었다가 keep-alive으로 재개할지 물어본다.
        - 6초 -> 13초로 점점 늘려간다.
    - 발생 원인 및 실무 해석: 실무 장애 시 `ZeroWindow`를 보낸 호스트(`172.31.136.85`)의 CPU·RAM 리소스 포화 여부 점검
- `tcp_syn_scan.pcap` (130,646패킷, `10.40.219.42`↔`10.40.201.225`)<br>
    ![1796799414604](image/network_security/1796799414604.png)
    - 주요 관찰 패턴 및 Wireshark 표시: `TCP Flows` 그래프에서 포트 `21`·`143`·`135` 등 `SYN` 전송 시 다수의 붉은 `[RST, ACK]` 확인
        - `[RST, ACK]`는 세션을 끊을 때 보내는 것이다.
    - 발생 원인 및 실무 해석: 닫힌 포트를 대상으로 대량 `SYN`을 보내 개방 포트를 탐색하는 포트 스캔 패턴
        - 21번 포트 열어놨어요? RST, ACK: 아니요, 안 열어놨어요. → 더 이상의 작업은 없다.

### TCP Option Header

- 최대 40바이트까지 사용할 수 있다.
- 1바이트 옵션과 다중 바이트 옵션이 제공된다.

| Kind(Type) | Length | 옵션 | 구분 |
| --- | --- | --- | --- |
| 0 | - | End of option list(EOL/EOP) | Single-byte |
| 1 | - | No operation(NOP) | Single-byte |
| 2 | 4 | Maximum Segment Size(MSS, 2B) | Multiple-byte |
| 3 | 3 | Window Scale Factor(Shift count, 1B) | Multiple-byte |
| 8 | 10 | Timestamp Value(4B) + Timestamp Echo Reply(4B) | Multiple-byte |
| 11 / 12 / 13 | 6 | Connection Count / New Connection Count / Connection Count Echo (4B) | Multiple-byte |

- 이 외에 SACK-permitted, SACK 옵션도 있다.
- **NOP(Kind 1)**
    - 빈 칸 채우기(padding) 용도이다.
    - TCP 헤더는 블록당 32bits(4byte)를 맞춰야 한다.
    - 1byte나 2byte 등 원하는 byte만큼 띄우고 옵션을 시작할 수 있다.
    - 보통 뒤에는 EOP, 앞에는 NOP를 사용한다.
    - NOP는 여러 번 사용할 수 있다.
- **EOP(Kind 0)**
    - 빈 칸 채우기(padding) 용도이다.
    - 3-byte option 뒤 빈 공간 1byte를 EOP로 채운다.
    - EOP는 오직 한 번만 사용된다.
- **MSS(Kind 2)**
    - 목적지에서 수신할 수 있는 세그먼트 데이터 부분의 최대 크기이다.
    - 16비트이므로 최대 65535바이트의 값을 가질 수 있다.
    - 수신 호스트에 의해 결정되며, 하위 계층의 MTU 값에 의해 결정된다.
    - TCP 연결 성립 과정에서 SYN Flag와 함께 사용하며, 상대 시스템의 MSS를 파악한 이후의 세그먼트에서는 사용하지 않는다.
- **Window Scale Factor(Kind 3, 윈도우 확장 인자)**
    - 윈도우 확장 인자는 1바이트이다.
    - 기본 헤더의 윈도우 최대 크기(16비트)는 65535바이트라서 광섬유 전송처럼 그 이상을 보내야 하는 경우에 부족하다.
    - 새로운 윈도우 크기 = 기본 헤더의 Window 크기 × $2^{\text{윈도우 확장 인자}}$
        - 예) 값이 2이면 65535 × $2^2$까지 전송할 수 있다.
- **Timestamp(Kind 8)**
    - Timestamp value에 출발 시간을 기록하고, 상대가 Timestamp echo reply에 돌려준 값으로 RTT를 측정한다.
    - TCP는 RTT(Round Trip Time)에 기초해 재전송 타임아웃 길이를 결정한다.
    - 예) Time 4720에 Timestamp 4720을 보내고, Time 4732에 echo reply 4720을 받으면 RTT = 4732 − 4720 = 12이다.

### TCP Checksum 생성 방법


① IP 프로토콜 + 송신지 IP + 수신지 IP + TCP Total length<br>
② TCP 헤더의 합 (Checksum 필드 제외)<br>
③ TCP 데이터의 합<br>
④ ① + ② + ③ 합산<br>
⑤ 자리 올림 값을 합산<br>
⑥ 합산 결과를 이진화 후 1의 보수화<br>

## 4) UDP(User Datagram Protocol) Header

- Data 전송을 위해 사전에 필요한 Process가 없는 비연결형(Connectionless) 방식이다.
- 최선형 전달(Best-Effort Delivery) 프로토콜 방식이다.
- 신뢰성을 보장하지 못한다.
    - 오류가 발견되면 폐기를 하기 때문에 재전송은 없다.

![1797043836268](image/network_security/1797043836268.png)

- UDP 8바이트 고정 길이 헤더 구성(4개 필드, 각 16비트 = 2바이트; TCP는 가변길이 헤더 20 bytes ~ 60 bytes):
    - `Source Port` (16 bits, `0~65535`)
    - `Destination Port` (16 bits, `0~65535`)
    - `Total Length` (16 bits): UDP 헤더(`8B`) + UDP Data 전체 길이. 예: `Total Length = 90B`이면 순수 Data는 `90 - 8 = 82B`.
    - `Checksum` (16 bits): 오류 검출 시 패킷을 폐기만 하며 TCP처럼 재전송을 요청하지 않는다.
- 항상 Payload(Data)가 있다.
    - TCP는 3WHS나 4WHS에서 data생략되지만, UDP는 항상 data를 싣고 가고 있다. UDP는 상태를 확인하는 작업이 없기 때문이다. 그러므로 항상 data를 payload하고 있다. 


- `udp_dnsrequest.pcapng` 실측 분석<br>
    ![1796800029802](image/network_security/1796800029802.png)
    - 단 1개 패킷, `192.168.100.138:1060` → `192.168.100.1:53`, `wireshark.org A` 질의
        - DNS Data (UDP Payload): `31B`
        - UDP Total Length: `8B`(UDP 헤더) + `31B`(DNS Data) = `39B`
        - Wireshark Frame Length: `14B`(Ethernet 헤더) + `20B`(IP 헤더) + `8B`(UDP 헤더) + `31B`(DNS Data) = `73B`
    - Domain Name System(query)의 내용이 data에 들어간다.

### UDP Checksum 생성 방법

① IP 프로토콜 + 송신지 IP + 수신지 IP + UDP length<br>
② UDP 헤더 합<br>
③ UDP 데이터 합<br>
④ ① + ② + ③ 합산<br>
⑤ 자리 올림 값을 합산<br>
⑥ 합산 결과를 이진화 후 1의 보수화<br>

### UDP vs TCP 데이터 전송

| 구분 | UDP | TCP |
| --- | --- | --- |
| 성격 | Message-Oriented Transport Protocol<br>(메시지(7계층의 data)를 나누지 않고 하나의 단위 그대로 보낸다.) | Stream-Oriented Transport Protocol<br>(메시지(7계층의 data)가 크면 조각(세그먼트)으로 나눠 연속된 흐름으로 보낸다. 이것을 stream이라고 한다.) |
| 단편화 | 상위 계층에서 payload된 데이터를 **단편화하지 않는다**. | 상위 계층에서 payload된 데이터를 **단편화(MSS 단위로 분할)한다**. |
| 특징 | 데이터 전송이 완료되기 전까지 다른 데이터 흐름에 영향을 받지 않는다. | 데이터를 나누어 전송해 네트워크 자원을 더 효율적으로 관리할 수 있다. |

#### UDP 기반의 애플리케이션 데이터 전송

![1797052363948](image/network_security/1797052363948.png)

- 4계층 동작: `UDP(8B)+4,000B = 4,008B` UDP는 단편화 성향이 없기 때문에 7계층에서 4계층으로 그대로 전달한다(Payload 된다).
- 3계층(IP) 동작: `4,008B > 1,500B` → L3 단편화 3조각 (1번 조각에만 UDP 헤더 포함)
    - UDP Header와 4000byte를 고려해서 첫 번째 데이터의 크기를 결정한다.
- 최종 전송 조각 구성
    1. `1,500B`(`IP 20 + UDP 8 + Data 1,472`, `ID=1234`, `Offset=0`, `MF=1`) 
    2. `1,500B`(`IP 20 + Data 1,480`, `MF=1`) 
    3. `1,068B`(`IP 20 + Data 1,048`, `MF=0`)
- 평가: L3 단편화 발생 → 재조립 부하 큼

#### TCP 기반의 애플리케이션 데이터 전송: `MSS = 5000B`

![1797052401935](image/network_security/1797052401935.png)

- TCP는 단편화 기능을 가지고 있다.
- MSS 사이즈가 5000byte인데 들어온 데이터가 4000byte이다. 그렇기 때문에 단편화를 하지 않고 
- TCP는 MSS에 따라 단편화를 할 수도 있고 안 할 수도 있다.
- 4계층 동작: `4,000 < 5,000` → 단편화 안 하고(`TCP 20B + 4,000B = 4,020B`) 7계층에서 4계층으로 그대로 Payload된다.
- 3계층(IP) 동작: `4,020B > 1,500B` → L3 단편화 3조각 (1번 조각에만 TCP 헤더 포함)
- 최종 전송 조각 구성
    1. `1,500B`(`IP 20 + TCP 20 + Data 1,460`, `ID=1`, `Offset=0`, `MF=1`) 
    2. `1,500B`(`IP 20 + Data 1,480`, `Offset=185`, `MF=1`) 
    3. `1,080B`(`IP 20 + Data 1,060`, `Offset=370`, `MF=0`)
- 평가: L3 단편화 발생 → 재조립 시간 증가

#### TCP 기반의 애플리케이션 데이터 전송: `MSS = 2000B`

![1797052473329](image/network_security/1797052473329.png)

- 4계층 동작: `4,000 > 2,000` → L4 단편화 2조각 (`SN=1100` `2,020B`, `SN=3100` `2,020B`)
    - MSS(2000byte)로 분할한 뒤 TCP 헤더 부착한다.
    - 데이터가 분할되면 분할된 데이터마다 sequence number를 부착한다.
    - 앞에 있는 SN=1100이면 두 번째 SN은 SN+DN(데이터 길이)을 해서 3100이 된다.
- 3계층(IP) 동작: 각 `2,020B > 1,500B` → 세그먼트마다 다시 2조각씩 L3 단편화 (총 4조각)
    - MTU가 1500으로 되어 있다. 그럼 또다시 단편화를 한다.
    - **MSS는 변할 수 있는 가변**이다. 반면 **MTU는 고정**이다.
- 최종 전송 조각 구성: `SN=1100` 분할(`1,460B`+`540B`) + `SN=3100` 분할(`1,460B`+`540B`)
- 평가: 가장 비효율적(L4·L3 이중 단편화)

#### TCP 기반의 애플리케이션 데이터 전송: `MSS = 1400B`

![1797052590092](image/network_security/1797052590092.png)

- 4계층 동작: `4,000 > 1,400` → L4 단편화 3조각 (`SN=1100` `1,400B`, `SN=2500` `1,400B`, `SN=3900` `1,200B`)
    - 7 → 4계층으로 내려올 때 단편화가 진행된다.
- 3계층(IP) 동작: `1,440B`/`1,440B`/`1,240B` (`≤ 1,500B`) → L3 단편화 없음 (단순 캡슐화)
    - 4 → 3계층으로 내려올 때는 MTU를 넘어가지 않으므로 단편화 작업 없이 그대로 내려온다.
- 최종 전송 조각 구성
    1. `ID=232, SN=1100` (`1,440B`) 
    2. `ID=233, SN=2500` (`1,440B`) 
    3. `ID=234, SN=3900` (`1,240B`)
    - id는 데이터(TCP Header ~ 1400byte)의 번호이다.
- 평가: 최적 방식 (L4에서 단편화 완료)

#### 시퀀스 번호(`SN`) 및 IP `ID` 부여 규칙

다음 세그먼트 SN = 현재 SN + 현재 Data Length(1100 + 1400 = 2500, 2500 + 1400 = 3900). `MSS = 1400B`인 경우처럼 3계층 단편화가 없으면 Flags·Offset은 불필요하지만, IP ID는 데이터 고유 번호이므로 232, 233, 234처럼 순차 부여된다.

#### Wireshark `http_google.pcapng` MSS 교환

- 3-Way Handshake에서의 `MSS` 교환 확인 (`http_google.pcapng`, `172.16.16.128:1606` ↔ `74.125.95.104:80`):
    - `#1 [SYN]` (Client → Server): `Header Length: 32 bytes`, `Options (12 bytes)` 안에 `TCP Option - Maximum segment size: 1460 bytes` (`Kind: 2`, `Length: 4`, `MSS Value: 1460`), `WS=4`, `SACK_PERM`. 클라이언트 OS가 `1460 + TCP 20 + IP 20 = 1500` 이하가 되도록 결정한 값이다.<br>
    ![1797055068475](image/network_security/1797055068475.png)
    - `#2 [SYN, ACK]` (Server → Client): `MSS=1406`, `SACK_PERM`, `WS=64`. 서버 OS가 헤더 옵션 크기를 고려해 결정한 값이다.<br>
    ![1797055152743](image/network_security/1797055152743.png)
    - 3-Way Handshake는 단순 포트 개방 확인뿐 아니라 실제 전송 조건(`MSS`, `WS`, `SACK`)을 상호 합의하는 절차이다.
- `PSH` (Push) 플래그와 Wireshark 검증 (`Allow subdissector to reassemble TCP streams`, `Relative sequence numbers` 해제 상태):
    - `MSS`보다 작은 데이터를 보낼 때 "단편화·재조립 기다리지 말고 바로 올려보내라"는 의미로 `PSH=1`을 마킹하며, 대용량 단편화 전송 시 마지막 조각에도 "조각의 끝이므로 조립하라"는 의미로 `PSH=1`이 마킹된다.
    - `#4` (`HTTP GET`, `Length=681`, `TCP payload=627B`): 작은 데이터 → `Flags: 0x018 (PSH, ACK)` (`Push: Set`).
    - `#6` (`200 OK`, `Length=1460`, `Segment Len=1406`) · `#7` (`Continuation`, `Length=1460`): 대용량 분할 중간 조각 → `Flags: 0x010 (ACK)` (`Push: Not set`).
    - `#10` (`Length=356`) · `#12` (`Length=591`): 작은 크기·마지막 조각 → `Flags: 0x018 (PSH, ACK)` (`Push: Set`).

### TCP와 UDP 비교

TCP와 UDP는 우열 관계가 아니라 서비스 목적에 따른 선택이다.

| 비교 항목 | TCP | UDP |
| --- | --- | --- |
| 통신 방향 및 절차 | 양방향 · 연결 설정(출석 확인) → 요청/응답 → 누락 시 재전송 → 상호 종료 협상 | 단방향 · 사전 확인·응답 없이 일방 전송 후 종료 |
| 신뢰성 및 속도 | 높음(누락 방지) / 절차가 많아 상대적으로 느림 | 낮음(성공·실패 미확인) / 빠름 |
| 대표 적용 사례 | `FTP`(100MB 중 99MB만 수신 응답 시 재전송), `HTTP`(글자·조사 누락 시 정보 왜곡 방지) | `TFTP`(100MB 중 90MB만 도착해도 미확인 종료), 실시간 빠른 전달 우선 서비스 |
| 연결 방식 | Connection oriented(연결 지향성; `3-Way Handshake`) | Connectionless(비연결성) |
| 순서 제어(Sequencing) | Sequencing 지원(`Sequence Number`가 있으므로 데이터 전송 순서가 있다.) | Sequencing 지원하지 않음(sn대로 처리하지 않는다.) |
| 오류 제어(Error Control) | Error control을 한다<br>(`SN`, `AN`를 통해 오류 제어를 해서 재전송할 수 있다.) | Error control 하지 않음<br>(checksum으로 데이터가 깨진 걸 알아도 버리고, 재전송을 요청하지 않는다.<br>SN, AN이 없어서 무엇이 빠졌는지도 모른다.) |
| 흐름 제어(Flow Control) | Flow control을 한다(`Window Size`) | Flow control 하지 않음 |
| 전송 방식 | Unicast 전송 | Unicast, Multicast, Broadcast 전송 |
| 통신 모드 | Full duplex(전이중) | Half duplex(반이중) |
| 데이터 특성 | 유실이 허용되지 않는 데이터 전송(웹, 파일 등) | 실시간 Traffic 전송<br>(VoIP, Multimedia, 화상회의 등) |

- 실시간 트래픽 확인: Zoom 수업이 진행 중인 상태에서 Wireshark로 `Wi-Fi` 인터페이스를 실시간 캡처하면 음성·영상 전송용 `UDP`와 `RTCP` 패킷이 대량으로 잡히는 것을 확인할 수 있다. 보안관제 환경에서도 대량 로그·환경설정 수집은 기본값으로 UDP를 많이 사용한다.

## 5) IP(Internet Protocol) Header

TCP, UDP, IP 헤더가 HLEN과 Total length 필드를 각각 보유하는 이유는 헤더의 가변 길이 여부와 데이터 생략 가능 여부로 결정된다.

![1797048070101](image/network_security/1797048070101.png)

### TCP·UDP·IP 헤더 특성 비교

| 프로토콜 | 헤더 길이 | 길이 관련 필드 | Payload 특성 | 핵심 특징 및 암기 포인트 |
| --- | --- | --- | --- | --- |
| `TCP` | 가변 (`20~60B`, 기본 `20B` + Options 최대 `40B`) | `HLEN` (4 bits) | 생략 가능 | 포트 각 16비트(`0~65535`, 총 `65,536`개: Well-known·Registered·Dynamic), `SN`/`AN` 각 32비트, 4행 좌측 16비트 = `HLEN(4b) + Reserved(6b, 추후 확장용) + Flags(6b)`. Options를 적극 활용함 |
| `UDP` | 고정 (`8B`) | `Total length` (16 bits) | 항상 있음 | 기능이 단순해 헤더가 짧음. `Data length = Total length - 8B`. `Checksum(16b)`은 OS가 삽입하며 오류 시 폐기만 하고 재전송 요청 안 함 |
| `IP` | 가변 (`20~60B`, 기본 `20B` + Option 최대 `40B`) | `HLEN` (4 bits) + `Total length` (16 bits) | 항상 있음 | TCP(가변 길이)와 UDP(Payload 항상 포함) 성향을 모두 보유하나 Option은 거의 미사용. `Header checksum(16b)`은 데이터가 아닌 IP 헤더 자체의 무결성만 점검 |

- 가변길이 헤더(20~60byte) → Header Length가 반드시 있어야 한다. → TCP 성향을 가지고 있다.
    - 가변 길이면 기능이 많은 것을 의미한다.
- 항상 데이터(Payload)를 싣고 감. 쓰레기 값이라도 넣어야 한다. → total length 속성을 가지고 있어야 한다. → UDP 성향을 가지고 있다.
- 보안관제 관점(TCP Flags 6비트 위치 순서): 좌→우 기준 URG · ACK · PSH · RST · SYN · FIN (U A P R S F, 우측 LSB부터 FIN → SYN → RST → PSH → ACK → URG) 순서로 고정되어 있다. 공격자가 가짜 헤더를 제작해 보내는 변조 공격 시 플래그 위치를 뒤바꿔 전송하는 경우가 있으므로, 플래그 순서 확인을 통해 정상 헤더 여부를 판별할 수 있다.

#### 체크섬 오프로드(Checksum Offload) 개념과 설정 확인

오류 검출은 본래 3·4계층(IP·TCP·UDP)의 `Checksum`을 OS(소프트웨어)가 담당하고, 2계층(Ethernet)의 `CRC`를 랜카드(NIC, 하드웨어)가 담당한다. 계층마다 중복 검사를 수행하면 OS CPU 부담이 커지므로, 3·4계층 체크섬 계산 작업을 랜카드(NIC; 2계층)로 위임하는 기능이 체크섬 오프로드(Checksum Offload)이다.

- 확인 경로: 실행 창 `ncpa.cpl` → 네트워크 어댑터 속성 → `구성` → `고급` 탭 → `IPv4 체크섬 오프로드`, `TCP 체크섬 오프로드`, `UDP 체크섬 오프로드` 항목 확인
- 설정 의미 구분:
    - `Rx 및 Tx 사용`: 송수신 오류 검출(Checksum) 작업을 랜카드(NIC)로 오프로드(위임)하여 하드웨어에서 처리
        - 오프로드(Offload)는 "짐을 내려놓는다"는 뜻이다. 원래 CPU(운영체제)가 하던 일을 랜카드(NIC) 하드웨어에게 넘기는 것을 말한다.
        - 오프로드 Rx/Tx 사용: 랜카드에서 오류 검수를 검사해라.
    - `사용 안 함`: 오프로드를 끄고 원래 담당자인 OS가 직접 소프트웨어로 체크섬 처리

### IP 헤더 주요 필드

- VER
    - 버전을 명시하는 이유: IP에는 IPv4와 IPv6가 있고 헤더 구조가 서로 다르기 때문에, 맨 앞 Version 필드(4 또는 6)를 보고 나머지 헤더를 어떻게 읽을지 결정한다.
- Service Type
    - 서비스 품질(QoS; Quality of Service) 지정. 
    - 멀티미디어 등 실시간 트래픽 전송 시 패킷의 우선순위·품질 요구 반영. 
    - ToS(Type of Service)라고도 한다. 
    - 라우터는 이 값을 보고 음성·영상처럼 지연에 민감한 패킷을 먼저 처리할 수 있다.
- Identification★
- Flags★
    - 첫 번째 비트는 사용하지 않는다.
    - 두 번째 비트를 체크하면 단편화 하지마라는 뜻이다.
    - 세 번째 비트가 1이면 뒤에 더 조각이 있다는 뜻이다.
- Fragmentation offset★
- Time to live
- Protocol: 나 지금 누구 싣고 가고 있어~
    - `SAP`(Service Access Point)는 현재 헤더가 어떤 상위 계층 프로토콜 데이터를 싣고 가는지를 명시하는 지점이다. IP 헤더의 SAP가 `Protocol` 필드이다.
    - SAP (개념: "윗 계층 가리키는 이정표")<br>
    ├─ L2: EtherType   ← SAP의 한 사례<br>
    ├─ L3: Protocol    ← SAP의 한 사례<br>
    └─ L4: Port 번호   ← SAP의 한 사례
    - Wireshark 검증: `http_google.pcapng` #4(`HTTP GET`) → IPv4 `Protocol: TCP (6)`, `udp_dnsrequest.pcapng` #1(`DNS`) → IPv4 `Protocol: UDP (17)`.<br>
        ![1796869163692](image/network_security/1796869163692.png)<br>
        ![1796869194581](image/network_security/1796869194581.png)
    - `C:\Windows\System32\drivers\etc\protocol` 파일 확인
        - tcp        6     TCP          # Transmission control protocol
        - udp        17    UDP          # User datagram protocol
    - 보안 관점: 양측 PC의 `protocol` 번호 매핑이 다르게 변조되면 엉뚱한 프로토콜 분석기를 불러와 패킷이 비정상 해석되며, 공격자가 분석을 방해하기 위해 의도적으로 설정을 꼬아두는 경우도 있다.
- Header checksum -> data가 아닌 Header만의 무결성을 확인한다.

### 식별(Identification) 필드

- IP 패킷의 식별 필드 값은 패킷의 유일함을 보장한다.
- 식별 필드 값을 통해 캡처한 패킷이 재전송 패킷인지, 네트워크 장애인 루프 상황에서 만들어진 복제 패킷인지 판단할 수 있다.
- 값의 범위는 0~65,535이다.
- 시스템에서 순차적으로 증가시켜 사용한다.
- 패킷 수가 많으면 식별 필드 값은 재사용될 수 있다.
- 단편화된 조각들은 같은 식별 값을 갖는다. 예) Frame 1, Frame 2 모두 `Identification: 0x7474 (29812)`

### Type of Service Field

![1797049359333](image/network_security/1797049359333.png)

- 데이터그램이 라우터에서 어떻게 처리되어야 하는지 정의한다.
- 총 8비트로 구성. 최초 3비트는 우선순위(Precedence), 다음 4비트는 TOS 설정용(D, T, R, C), 나머지 1비트는 예약이다.
- 예) Telnet은 D=1로 설정해 지연시간을 최대한 단축시키도록 요구한다.
- 현재 시스템에서는 TOS, 우선순위 항목을 지원하지 않고 기본값을 사용한다.
- 서비스 종류 및 혼잡 알리믕ㄹ 나타내며 DSCP(6비트) 필드와 ECN(2비트) 필드로 구성된다.
    - **DSCP(Differentiated Service Code Point)**: 요구하는 서비스의 우선순위 유형을 나타낸다.<br>
    ![1797084870406](image/network_security/1797084870406.png)
    - **ECN(Explicit Congestion Notification)**: 라우터가 패킷을 즉각 폐기하지 않고 최종 노드에 혼잡을 알리는 용도이다.

        | 구분 | 내용 |
        | --- | --- |
        | `00` | 패킷이 ECN 기능을 사용하지 않음 |
        | `01` 또는 `10` | 발신 측에서 종단점이 ECN 기능을 수용함을 나타냄 |
        | `11` | 라우터가 혼잡이 발생했음을 알리고자 하는 표식 |

### MTU

- 네트워크 기기(Lan 카드)가 전송할 수 있는 **최대 전송 단위**(Maximum Transfer Unit)이다(↔ mTU: 최소 전송 단위).
- 네트워크 환경에 따라 각각의 크기는 다르다.
- 현재 대부분 Ethernet 환경이므로 MTU는 1500바이트로 통용된다.

    | 전송매체 | MTU(bytes) |
    | --- | --- |
    | Internet IPv4 Path MTU | 최소 68 |
    | Internet IPv6 Path MTU | 최소 1280 |
    | Ethernet v2 | 1500 |
    | Ethernet LLC, SNAP, PPPoE | 1492 |
    | Ethernet Jumbo Frames | 1501~9216 |
    | WLAN(802.11) | 7981 |
    | Token Ring(802.5; 4Mbps) | 4464 |
    | Token Ring(16Mbps) | 17,914 |
    | FDDI | 4352 |
    | X.25 | 576 |
    | PPP | 296 |

![1797050978188](image/network_security/1797050978188.png)

### 단편화(Fragmentation)

- 상위 계층에서 내려온 데이터가 2계층 전송 매체가 한 번에 보낼 수 있는 최대 크기인 MTU보다 크면, 3계층(IP)에서 매체 MTU에 맞춰 여러 조각으로 나누어 전송하는 작업을 IP 단편화(Fragmentation)라고 한다.
- MTU가 큰 네트워크에서 MTU가 작은 네트워크로 데이터그램이 전송될 경우 데이터그램을 나누어 보내야 한다.
- 주요 전송 매체별 MTU 크기:
    - Ethernet v2: `1500B` (LLC·SNAP·PPPoE `1492B`, Jumbo Frame `1501~9216B`)
    - WLAN (802.11): `7981B` / Token Ring: `4464B` / FDDI: `4352B`
    - IPv4 Path MTU 최소값: `68B` / IPv6 최소 MTU: `1280B`
- 분할 및 재조립 원칙: 단편화는 송신지(4계층 아니면 3계층: OS)에서 수행하며, 조각들은 네트워크 경로에 따라 순서가 뒤바뀌어 도착할 수 있으므로 중간 라우터가 아닌 최종 수신지에서만 원본으로 재조립한다.
- IP 단편화 3대 필드:
    - `Identification` (16 bits): 같은 원본 데이터에서 쪼개진 조각임을 표시하는 식별 번호
    - `Flags` (3 bits): 핵심 비트는 `MF`(More Fragments)이며, 뒤에 이어지는 조각이 더 있으면 `1`, 마지막 조각이면 `0`
    - `Fragmentation offset` (13 bits): 원본 데이터 내에서 현재 조각이 시작되는 위치(8바이트 단위 값으로 기록)
- Offset은 8바이트 단위로 기록한다(Offset = 시작 바이트 / 8).
- 보안 관점: 단편화를 수행하는 쪽보다 조각을 모아 원래대로 복원하는 수신지 재조립 부하가 훨씬 크다. 이를 악용해 조작된 단편화 패킷을 대량 전송하여 수신 서버의 리소스를 고갈시키는 공격이 단편화 DDoS 공격이므로, 실무에서는 가급적 3계층 단편화가 발생하지 않도록 설계한다.

#### Fragmentation 예제

![1797050247161](image/network_security/1797050247161.png)

- 4,000B 데이터 단편화 계산 예(`ID = 14,567`, IP 헤더 `20B` 포함 기준):
    - 조각 1: `Offset = 0`, `MF = 1`, 전체 `1420B` (헤더 `20B` + 데이터 `1400B`)
        - flag1: 내 뒤에 패킷이 있다.
    - 조각 2: `Offset = 175` (`1400 ÷ 8`), `MF = 1`, 전체 `1420B` (헤더 `20B` + 데이터 `1400B`)
        - flag1: 내 뒤에 패킷이 있다.
    - 조각 3: `Offset = 350` (`2800 ÷ 8`), `MF = 0`, 전체 `1220B` (헤더 `20B` + 데이터 `1200B`)
        - flag0: 내 뒤에 패킷이 없다.

![1797050276606](image/network_security/1797050276606.png)
- Fragment 2를 다시 나눠도 마지막 조각이 아니므로 2.2의 MF는 1로 유지된다.


#### `ip_frag_source.pcapng` 단편화 패킷 분석

`ip_frag_source.pcapng`(총 6개 패킷, `10.10.0.3` ↔ `192.168.0.128`)는 원본 3,508B 크기의 ICMP Echo Request/Reply가 각각 3개 조각으로 단편화된 실측 사례이다.

| 패킷 번호 | 방향 및 역할 | IP ID | Frame Length | IP Total Length | IP Data | Fragment Offset | MF | 비고 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `#1` | `10.10.0.3 → 192.168.0.128` (Request 1/3) | `0x7474` (`29812`) | `1514B` | `1500B` | `1480B` | `0` | `1` | 첫 조각 |
| `#2` | `10.10.0.3 → 192.168.0.128` (Request 2/3) | `0x7474` (`29812`) | `1514B` | `1500B` | `1480B` | `1480` | `1` | 중간 조각 |
| `#3` | `10.10.0.3 → 192.168.0.128` (Request 3/3) | `0x7474` (`29812`) | `582B` | `568B` | `548B` | `2960` | `0` | `[Reassembled in #3]` (`1480+1480+548=3508B`) |
| `#4`~`#6` | `192.168.0.128 → 10.10.0.3` (Reply 1~3/3) | `0x07f8` (`2040`) | `1514` / `1514` / `582B` | `1500B` / `1500B` / `568B` | `1480B` / `1480B` / `548B` | `0` / `1480` / `2960` | `1` / `1` / `0` | `[Reassembled in #6]` |

- Wireshark 단편화 판별 요령<br>
    1. 동일한 Identification 값 확인
        - 1~3패킷의 Identification이 동일하다. → 원래 id는 고유해야 한다. 이는 단편화가 되어 있거나 이상하다는 것을 의미한다.
    2. Fragment Offset이 일정 배수로 증가하는지(잘려졌을 때 데이터의 상대적 시작위치) 확인한다.<br>
        - 첫 번째 offset: 0     More Fragments: Set
        - 두 번째 offset: 1480  More Fragments: Set
        - 세 번째 offset: 2960  More Fragments: Not set
    3. MF 비트가 1 → 1 → 0으로 마무리되는지 확인.
- 4 ~ 6: 3계층에서 단편화 되었다. 

#### 핵심 4대 크기 비교(`1460`·`1500`·`1514`·`1518`)

Ethernet v2 환경에서 TCP 세그먼트가 캡슐화될 때 계층별로 형성되는 4가지 대표 크기는 반드시 구분해 두어야 한다.

| 크기 | 명칭 | 구성 내역 |
| --- | --- | --- |
| `1460B` | `MSS` (Maximum Segment Size) | TCP 헤더(`20B`)를 제외한 순수 4계층 페이로드(Stream) 최대 크기 (OS가 동적으로 결정) |
| `1500B` | `MTU` (Maximum Transfer Unit) | IP 헤더(`20B`) + TCP 헤더(`20B`) + Payload(`1460B`) |
| `1514B` | Wireshark Frame `Length` | Ethernet 헤더(`14B`) + MTU(`1500B`) (`FCS`(trailer) `4B` 미표시) |
| `1518B` | 실제 전송 Ethernet 프레임 크기 | Ethernet 헤더(`14B`) + MTU(`1500B`) + `FCS`(`4B`) |

### MSS(Maximum Segment Size)

![1797052252319](image/network_security/1797052252319.png)

- 목적지에서 수신할 수 있는 세그먼트 데이터 부분의 최대 크기
- 16비트이므로 최대 65535바이트의 값을 가질 수 있음
- TCP의 연결 성립과정, SYN Flag와 함께 사용해 상대 시스템의 MSS를 파악된 이 후의 세그먼트에서는 사용 안 됨
- MSS = MTU − IP Header(최소 20 Byte) − TCP Header(최소 20 Byte)
- Ethernet: Ethernet Header(14) + [IP Header(20) + TCP Header(20) + Payload(1460)] + FCS(4) → MTU 1500, MSS 1460
- 수신 호스트에 의해 결정되며 하위 계층의 MTU값에 의해 결정
- MTU는 정해져 있지만, MSS 사이즈는 고정되어 있지 않다. 3, 4계층에 따라 달라지며, 운영체제가 MSS를 확정한다.
- MSS는 4계층, MTU는 3계층

#### L3 vs L4 재조립 효율 비교와 최적 `MSS` 계산

- 4계층 단편화를 유도하는 이유: 단편화보다 목적지에서의 재조립(Reassembly)에 훨씬 많은 시간이 소요된다. 3계층(IP) 재조립은 `ID`·`Flags`·`Fragmentation Offset` 3가지를 모두 대조해야 하지만, 4계층(TCP) 재조립은 `Sequence Number(SN)` 하나만 연속적으로 묶으면 되므로 훨씬 빠르고 효율적이다.
- 최적 `MSS` 계산 공식: `MTU`는 이더넷 기준 `1,500B`로 고정되어 있으나 `MSS`는 IP·TCP 헤더 크기에 따라 달라지는 가변값이다.
    - `최적 MSS = MTU - IP 헤더 크기(20~60B) - TCP 헤더 크기(20~60B)`
        - 최적의 MSS는 3계층에서 단편화를 하지 않게 하기 위한 세그먼트의 크기이다.
    - 계산 예 1: `IP 헤더 20B`, `TCP 헤더 40B` → `1500 - (20 + 40) = 1,440B`
    - 계산 예 2: `IP 헤더 40B`, `TCP 헤더 40B` → `1500 - (40 + 40) = 1,420B`
- TCP header가 25바이트, IP header가 25바이트라면 최적의 MSS는 얼마인가?
    - MTU는 1500, IP는 25, TCP는 25 → 1500 − 25 − 25 = 1450
    - 최적의 MSS 사이즈는 1450이다.
    - 이렇게 되면 3계층에서 단편화를 하지 않아도 된다.

#### [참고] netsh 명령어

netsh 명령어는 로컬 또는 원격 구성의 네트워크 설정을 변경하는 마이크로소프트 유틸리티이다(관리자 권한으로 실행). 고속 랜카드·광케이블 환경에서는 기본 이더넷 `MTU(1,500B)`보다 큰 점보 프레임(Jumbo Frame)으로 MTU를 증량할 수 있으며, MTU가 커지면 MSS도 함께 커진다. 점보 프레임은 최대 약 9000바이트의 데이터를 전송할 수 있는 이더넷 프레임이다.

**변경 수단**
1. `netsh` 명령어    
    ```
    C:\>netsh interface show interface
    C:\>netsh interface ipv4 show global
    C:\>netsh interface ipv4 show interfaces

    * MTU 설정 변경 ("6"은 show interfaces의 색인 번호)
    C:\>netsh interface ipv4 set subinterface "6" mtu=9000 store=persistent
    ```
    ![1796867576761](image/network_security/1796867576761.png)
    - 조회: `netsh interface ipv4 show interfaces` (`interfaces` 끝에 `s` 필수; 출력 컬럼: `색인`, `메트릭`, `MTU`, `상태`, `이름`. 물리/가상 NIC는 `1500`, `Loopback Pseudo-Interface 1`은 논리적 인터페이스라 `4294967295`로 표시되므로 고려 불필요)
    - 변경 예시(실습 미적용): `netsh interface ipv4 set subinterface "6" mtu=9000 store=persistent` (`"6"`은 대상 NIC 색인 번호, `store=persistent`는 영구 저장)
2. 레지스트리 편집기
3. NIC 고급 속성(`점보 프레임`)
    - NIC 속성 확인: `ncpa.cpl` → `이더넷` 우클릭 → `속성` → `구성` → `고급` 탭 → `점보 프레임` (기본값 `사용 안 함`, 선택지 `4088 Bytes` · `9014 Bytes`). 
        - MTU 사이즈를 직렬화할 수 있다. 
    - 어댑터 속성 → 고급 → 점보 패킷(4088/9014바이트)에서도 설정할 수 있다.

**실무 핵심 주의사항**

내 PC의 MTU만 9,000B로 늘려도 경로상의 모든 중계 장비(스위치·라우터) MTU가 동일하게 9,000B 이상이 아니면 효과가 없다. L2 스위치는 단편화를 못 하며, MTU가 작은 라우터를 만나면 송신자에게 재단편화를 요청하는 메시지가 돌아와 오히려 통신 속도가 더 느려진다. 따라서 사내망 전체 장비의 MTU를 먼저 통일한 뒤 PC에 적용해야 한다.

### TTL(Time To Live)

`TTL` (Time To Live, 8 bits): 패킷의 수명을 제한하기 위해 데이터그램이 통과할 수 있는 최대 **홉(Hop: 라우터와 라우터 사이의 구간)** 수를 지정한다.

- 동작 원리: 송신 OS가 IP 헤더에 초기 TTL(예: `3`)을 담아 보내면 로컬 게이트웨이까지는 TTL이 바뀌지 않는다. 그 이후 라우터를 하나 통과할 때마다 TTL 값이 1씩 감소(`3 → 2 → 1 → 0`)한다. `TTL = 0`이 되면 해당 라우터에서 즉시 폐기한다. 즉, **TTL은 목적지까지 가기 위한 최대 홉수를 의미**한다.
- 필요성: TTL이 없거나 지나치게 크면(예: `1000`) 목적지 장애 시 패킷이 망 내부를 무한히 떠도는 루핑(Looping) 현상이 발생하고, 반대로 너무 작으면 목적지에 도달하기 전 중간에서 폐기된다.

![1797058849361](image/network_security/1797058849361.png)

- OS 종류와 버전에 따라 기본 TTL 값이 다르다.
    | OS/Version | TCP TTL | UDP TTL |
    | --- | --- | --- |
    | Linux | 64 | 64 |
    | HP/UX 10.01 | 64 | 64 |
    | Solaris 2.z | 255 | 255 |
    | Windows Server 2008 | 128 | 128 |
    | Windows 10 | 64 | 64 |

#### TTL 변경 방법

- 레지스트리 편집기: `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`
        - Name: `DefaultTTL` / Type: `REG_DWORD` / Valid Range: `1-255`
- `netsh` 명령어: `netsh interface ipv4 set global defaultcurhoplimit=64` (확인: `netsh interface ipv4 show global`)
        
### Header checksum

- 헤더의 오류를 검증하기 위해 사용한다.
- 계산 방식은 Version 필드부터 목적지 IP 필드까지(Checksum 필드 제외) 16비트씩 모두 더한다.
- 예) Src `10.40.219.42` → Dst `10.40.201.225`

    ```
    Version/ToS   : 4500
    Total Length  : 0040
    ID            : 1042
    Flags         : 4000
    TTL/Protocol  : fe06
    Source IP     : 0a28 + db2a
    Destination IP: 0a28 + c9e1
    ----------------------------
    합계          : 34ce3
    자리 올림     : 3 + 4ce3 = 4ce6
    2진화         : 0100 1100 1110 0110
    1의 보수      : 1011 0011 0001 1001 = B319  ← Header Checksum 0xb319
    ```

## 6) ICMP(Internet Control Message Protocol)

### ICMP 등장 배경

- IP Protocol은 송신 시스템과 수신 시스템 사이에서 패킷을 최적의 경로로 전달하는 것이 주된 목적이다.
- IP Protocol은 신뢰성이 없는 비연결형 프로토콜이다.
- IP Protocol은 에러 발생 원인이나 진단 기능, 상황 정보를 지원하지 않는다.

&nbsp;&nbsp;&nbsp;&nbsp; → ICMP가 IP의 단점을 보완한다.

- 인프라 담당자가 상위 애플리케이션 없이 사내망만 먼저 구축한 상태에서도 3계층 단에서 통신 가능 여부와 장애 원인을 진단할 수 있도록 IP를 보완(Support)하는 프로토콜이 `ICMP`(Internet Control Message Protocol)이다.

![1797060254613](image/network_security/1797060254613.png)

### IP 기생(캡슐화) 구조

- ICMP는 IP 몸에 기생한다.
    - ICMP는 독립 전송되지 않고 항상 IP 헤더의 데이터 영역(`Frame Header | IP Header | ICMP Message | Trailer`)에 들어가 IP 몸에 기생한다.

#### Wireshark 실시간 캡처 기반 `ping`·단편화(`-l`, `-f`)·`tracert`·TTL(`-i`) 분석

Wireshark 실시간 캡처(`이더넷` 인터페이스, 디스플레이 필터 `icmp` 또는 `ip.addr==192.168.200.254`)와 Windows CMD(`ipconfig`로 확인한 PC `192.168.200.131`, 게이트웨이 `192.168.200.254`)를 병행하여 IP 헤더 조작과 응답을 검증했다.

1. 기본 `ping 192.168.200.254`: 32B 데이터 4회 왕복(`Echo Request` 4개 + `Echo Reply` 4개 = 8패킷, `Type 8/0` ↔ `Type 0/0`, `Data 32 bytes`, 응답 `TTL=64`).
    - 실제로 Wireshark에서 `ping` 패킷을 열면 3계층 프로토콜임에도 `Ethernet II → IPv4 → ICMP` 3단으로 표시된다.<br>
    ![1796870236692](image/network_security/1796870236692.png)
2. 데이터 크기 지정 `ping -l 100 192.168.200.254` 및 `ping -l 4000 192.168.200.254`:<br>
    ![1796870413197](image/network_security/1796870413197.png)
    - `-l 100`: `Data (100 bytes)`, 전체 패킷 길이 `142B`. 실제 앱 없이 원하는 용량의 전송 가능 여부를 가짜 데이터로 테스트할 때 사용.
    - `-l 4000` (MTU 1,500B 초과): 필터를 `ip.addr==192.168.200.254`로 넓혀 보면 요청·응답 각각 3조각(`IPv4 1514B` + `IPv4 1514B` + `ICMP 1082B`)으로 분할·재조립됨을 확인. 단편화는 ICMP가 아니라 3계층 IP가 수행한다.
3. 단편화 금지 `ping -f 192.168.200.254` 및 `ping -l 4000 -f 192.168.200.254`:
    - IPv4 `Flags (3 bits)` 구성: 1번째 비트 `Reserved bit(0)`, 2번째 비트 `Don't fragment(DF)`(`-f` 옵션 시 `1` 마킹, `0x02`), 3번째 비트 `More fragments(MF)`.
    - `-l 4000 -f` 실행 시 `패킷 조각화가 필요하지만 DF가 설정되어 있습니다.` 메시지와 함께 100% 손실 발생. 점보 프레임 환경 구축 후 단편화 없이 큰 프레임이 통과하는지 검증하는 용도로 활용한다.
    - IPv4에만 해당
4. 경로 추적 `tracert 8.8.8.8`과 TTL 조작 `ping -i 7 8.8.8.8`:<br>
    ![1796871346485](image/network_security/1796871346485.png)
    - `tracert`는 `ping`의 확장 명령으로 목적지까지 거치는 모든 게이트웨이(라우터) IP, 홉 수(내 PC → `8.8.8.8` 총 15홉, 7번째 홉 `100.81.1.1`), 각 구간별 3회 왕복 응답 시간(RTT)을 확인해 지연 구간을 찾는 데 사용한다.
    - `ping -i 7 8.8.8.8`: IP 헤더의 `Time to Live`를 강제로 `7`로 지정해 전송하면 7번째 게이트웨이(`100.81.1.1`)에서 TTL이 `0`이 되어 폐기되고, 목적지(`8.8.8.8`)가 아닌 7번째 게이트웨이가 `Type 11, Code 0 (Time-to-live exceeded in transit)` 오류 메시지를 회신한다(CMD: `100.81.1.1의 응답: 전송하는 동안 TTL이 만료되었습니다.`).
5. 도움말: `ping -?`
- 핵심 결론: `ICMP`는 IP 헤더 필드(데이터 크기, `DF` 플래그, `TTL` 등)를 직접 수정·조작해가며 목적지 도달 여부와 장애 구간을 진단하는 프로토콜이다.

### ❶ ICMP 메시지 종류

- 오류 보고 메시지(Error Reporting Message)
    - IP 패킷 처리 도중 발생한 문제를 보고한다.
- 질의 메시지(Query Message)
    - 다른 호스트로부터 특정 정보를 획득한다.
    - 네트워크 문제를 진단한다.

### ❷ ICMP Header

![1797060150608](image/network_security/1797060150608.png)

- 총 8Byte로 구성된다.
- Type: ICMP의 업무, 즉 어떤 용도로 사용되는 ICMP인지 나타낸다.
- Code: ICMP Type의 세부 내용을 나타내며, Type과 조합해 ICMP 메시지의 목적과 용도를 나타낸다.
- Checksum: ICMP 메시지의 이상 유무를 판단한다.
- 테스트용 더미(가짜) 데이터 기본 크기: Windows `32B`, Linux `64B`

### ❸ ICMP Code

<table>
    <thead>
        <tr><th>Type</th><th>Code</th><th>Description</th><th>의미 및 발생 주체</th><th>Query</th><th>Error</th></tr>
    </thead>
    <tbody>
        <tr><td align="center">0</td><td align="center">0</td><td>Echo Reply (ping reply)</td><td>ping 응답</td><td align="center">*</td><td></td></tr>
        <tr><td align="center" rowspan="7">3</td><td></td><td>Destination unreachable</td><td>목적지 도착 불가 (대분류). 라우터가 패킷을 라우팅할 수 없거나 호스트가 전달할 수 없을 때, 이를 판단한 라우터·호스트가 패킷을 폐기하고 출발지 호스트에 알린다.</td><td></td><td></td></tr>
        <tr><td align="center">0</td><td>Network unreachable</td><td>라우팅 테이블에 목적지 네트워크 없음 (라우터 생성)</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">1</td><td>Host unreachable</td><td>마지막 라우터가 목적지 호스트와 통신 불가</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">2</td><td>Protocol unreachable</td><td>IP 헤더 Protocol 필드의 상위 프로토콜 사용 불가 (목적지 호스트 생성)</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">3</td><td>Port unreachable</td><td>목적지 포트 닫힘 (목적지 호스트 생성)</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">4</td><td>Fragmentation needed for DF = 1</td><td>MTU보다 큰데 DF=1이라 단편화 불가 (라우터 생성)</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">5</td><td>Source Route Failed</td><td>소스 라우팅(경로 직접 지정) 실패</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">4</td><td align="center">0</td><td>Source quench</td><td>발신지 억제. 링크 혼잡으로 패킷이 폐기됐음을 송신자에게 알린다. 혼잡 상황만 알릴 뿐 원인은 주지 않으며, 수신 시스템 자체가 혼잡을 유발했다고 단정할 수는 없다. (현재는 폐기됨)</td><td></td><td align="center">*</td></tr>
        <tr><td align="center" rowspan="5">5</td><td></td><td>Redirect</td><td>재지정 (대분류). 특정 목적지에 대해 더 나은 경로를 가진 다른 라우터가 있음을 알린다.</td><td></td><td></td></tr>
        <tr><td align="center">0</td><td>Redirect for network</td><td>해당 네트워크에 대한 더 나은 경로 안내 (라우터 생성)</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">1</td><td>Redirect for host</td><td>해당 호스트에 대한 더 나은 경로 안내 (라우터 생성)</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">2</td><td>Redirect for type of service and network</td><td>ToS 기준 네트워크 경로 재지정</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">3</td><td>Redirect for type of service and host</td><td>ToS 기준 호스트 경로 재지정</td><td></td><td align="center">*</td></tr>
        <tr><td align="center">8</td><td align="center">0</td><td>Echo request</td><td>ping 요청</td><td align="center">*</td><td></td></tr>
        <tr><td align="center">9</td><td align="center">0</td><td>Router advertisement</td><td>라우터가 자신의 존재를 호스트에게 광고</td><td align="center">*</td><td></td></tr>
        <tr><td align="center">10</td><td align="center">0</td><td>Router solicitation</td><td>호스트가 라우터를 탐색·요청</td><td align="center">*</td><td></td></tr>
        <tr><td align="center">11</td><td align="center">0</td><td>Time exceeded</td><td>전송 도중 TTL 만료로 패킷이 폐기되었음을 알린다.</td><td></td><td align="center">*</td></tr>
    </tbody>
</table>

## 7) LAN

### LAN 분류

| 구분 | Ethernet/802.3 LAN | TokenRing/802.5 LAN |
| --- | --- | --- |
| 기관 | 1980년 DEC, Intel, Xerox 표준 발표 → IEEE 표준 | 1972년 IBM사에서 처음 고안 → IEEE 표준 |
| 토폴로지 | 버스형, 스타형 | 링형 |
| 기본 전송매체 | 10 BASE 2, 10 Base T | 10 BASE 2 |
| 매체 접근 방식 | CSMA/CD | Token Passing |

- **Bus Topology**: 하나의 버스(공유 매체)에 호스트들이 연결되고, 양 끝에 터미네이터를 둔다(Barrel, T 커넥터, Terminator 사용).
- **Star Topology**: 허브를 중심으로 호스트들이 연결된다.
- **Cable 표기**: `100 BASE FX` = 속도(100) + 채널(BASE) + 케이블 타입(FX)

    | | 10Base5 | 10BaseT | 100BaseTX | 100BaseFX |
    | --- | --- | --- | --- | --- |
    | Max. Segment Length | 500m | 100m | 100m | 400m |
    | Topology | Bus | Star | Star | Point-to-Point |

### CSMA/CD(Carrier Sense Multiple Access with Collision Detection)

1. 전송을 원하는 호스트는 네트워크 캐리어를 감지해 전송이 가능한지 검사한다.
2. 전송이 가능하면 전송을 시작하고, 콜리전이 감지되면 잼(JAM) 신호를 브로드캐스트한다.
3. 목적지 호스트는 데이터의 CRC 값을 검사해 데이터가 이상 없이 도달했는지 확인한다.
4. CRC 값에 이상이 없으면 상위 계층으로 데이터를 보내고, 이상이 있으면 폐기한다.
5. 콜리전으로 전송하지 못한 경우 Back-off 알고리즘에 따라 랜덤한 시간이 지난 후 다시 전송을 시도한다.

![1797063194466](image/network_security/1797063194466.png)

![1797063317121](image/network_security/1797063317121.png)

## 8) Ethernet Frame

2계층 데이터 단위인 프레임은 LAN 규격과 랜카드에 따라 형식이 달라지며, 이더넷 망에서는 두 가지 유형이 함께 나타난다.

#### Ethernet Frame(DIX 2.0)

![1797062329045](image/network_security/1797062329045.png)

![1796878114034](image/network_security/1796878114034.png)

#### IEEE 802.3 & IEEE 802.2

![1797062390948](image/network_security/1797062390948.png)

![1796878042995](image/network_security/1796878042995.png)

#### Ethernet Frame(DIX 2.0)과 IEEE 802.3 비교

| 구분 | `Ethernet II` (DIX 2.0) | `IEEE 802.3 & IEEE 802.2` |
| --- | --- | --- |
| 필드 구조 | `Preamble(8) \| Dst MAC(6) \| Src MAC(6) \| Type(2) \| DATA(46~1500) \| FCS(4)` | `Preamble(7) \| SFD(1) \| Dst MAC(6) \| Src MAC(6) \| Length(2) \| 802.2 LLC(4) \| DATA(42~1497) \| FCS(4)` |
| 핵심 차이 | 3계층 프로토콜을 지정하는 `Type`(SAP) 사용 | `Type` 대신 `Length` + `802.2 Header(LLC)` 사용 (IEEE는 L2를 `LLC 802.2`와 `MAC 802.3`으로 분리) |
| Wireshark 실물 (`ethernetframe.pcapng`) | `#1 VRRP` (`224.0.0.18` 멀티캐스트): `Ethernet II`, `Type: IPv4 (0x0800)` | `#2 STP`: `IEEE 802.3 Ethernet`, `Length: 39` → `Logical-Link Control` → `Spanning Tree Protocol` |
| 생성 주체 구분 (관제 관점) | 호스트(PC·클라이언트·서버 등 7계층 단말)가 생성 | 스위치 등 2계층 네트워크 장비가 생성 |

LAN구간에는 스위치나 허브가 올 수 있다.

## 9) ARP(Address Resolution Protocol) Header

![1797063941338](image/network_security/1797063941338.png)

- ARP(Address Resolution Protocol)는 IP 주소를 기반으로 상대방의 MAC 주소를 찾는 프로토콜(3계층 프로토콜로서 2계층 헤더와 함께 캡슐화됨)이다.
- Ethernet II의 SAP = `Type` 필드: 2계층 `Type` 필드에는 오직 3계층 프로토콜만 들어가며(TCP·UDP 같은 4계층은 표기 불가), `Type = 0x0806`이 ARP를 의미한다. ARP 데이터는 28 bytes이다.
- `arp_resolution.pcapng` 실물 대조:
    - `#1 ARP Request`: L2 Dst MAC = `ff:ff:ff:ff:ff:ff`(Broadcast), `Type: ARP (0x0806)`, `Opcode: request (1)`(`0x0001`), Sender `192.168.0.114` (`00:16:ce:6e:8b:24`), Target IP `192.168.0.1`, Target MAC `00:00:00:00:00:00`(모르므로 00으로 비워 요청), `Length: 42`.<br>
    ![1796879092894](image/network_security/1796879092894.png)
    - `#2 ARP Reply`: L2 Dst MAC = `00:16:ce:6e:8b:24`(Unicast), `Type: ARP (0x0806)`, `Opcode: reply (2)`(`0x0002`), 송수신자 반전(Sender `192.168.0.1` / `00:13:46:0b:22:ba` → Target `192.168.0.114`), `Length: 46`.<br>
    ![1796879113310](image/network_security/1796879113310.png)
        - 1번이 114번에게 unicast 방식으로 reply
    - 판별 요령: 패킷 내부를 열기 전에도 L2 목적지가 `ff:ff:ff:ff:ff:ff`(Broadcast)면 Request, 특정 MAC(Unicast)이면 Reply일 가능성이 높다.

### ARP Request / Reply 동작

브로드캐스트 패킷은 허브(L1)와 스위치(L2)가 플러딩(Flooding)하고 라우터(L3)는 폐기(Drop)한다. ARP 패킷을 수신한 모든 OS는 2계층 역캡슐화 후 아래 2단계 순서로 ARP Cache Table을 처리한다.

1. 1단계 (송신지 IP 캐시 존재 여부 확인 → `Update`): ARP 헤더의 송신지 IP가 내 ARP Cache Table에 이미 등록되어 있으면 새 정보로 덮어쓰기(Update)하고 Aging Time(휘발성 타이머, 예: 30초)을 초기화(연장)한다. 랜카드 교체 등으로 MAC이 바뀌었을 때 PC 부팅 시 자동으로 ARP Request를 보내 주변 PC 캐시를 갱신하는 원리도 이에 해당한다.<br>
    ![1797074886941](image/network_security/1797074886941.png)
    - System A(`130.23.43.20` / `B23455102210`) → System B(`130.23.43.25` / `46EF45983AB`)
    - **ARP Request**: A가 Operation `0x0001`, Target MAC `0x000000000000`으로 채우고, 이더넷 목적지 MAC을 `0xFFFFFFFFFFFF`(브로드캐스트)로 보낸다.
    - ARP request는 broadcast 방식이다.
2. 2단계 (수신지 IP 일치 여부 확인 → 신규 등록 및 `Reply`): ARP 헤더의 수신지 IP가 내 IP와 일치하면, 먼저 송신지 IP–MAC 매핑을 내 캐시 테이블에 신규 등록한 뒤(요청 수신 시) ARP Reply를 회신한다.<br>
    ![1797074912456](image/network_security/1797074912456.png)
    - **ARP Reply**: B가 Request 안의 A 정보를 자기 ARP Cache Table에 저장(`130.23.43.20 B234-5510-2210`)하고, Operation `0x0002`로 A에게 유니캐스트로 응답한다.
    - ARP 수행 후 A의 캐시에는 `130.23.43.25 46EF-4598-3AB`, B의 캐시에는 `130.23.43.20 B234-5510-2210`이 등록된다.
3. ARP 수행 후 캐쉬 테이블<br>
![1797075357666](image/network_security/1797075357666.png)

#### ARP Request 수신 ①

Client(`192.168.1.10` / `1111.1111.1111`) → Server(`192.168.1.20` / `2222.2222.2222`), 같은 스위치에 PC(`192.168.1.30` / `3333.3333.3333`) 연결

![1797076319008](image/network_security/1797076319008.png)

- 수신 호스트 및 초기 상태: PC `1.30` (캐시에 `1.10-1111` 있음)
- 1단계 (송신지 IP `Update`): 있음 → `Update O` (덮어쓰기 + Aging Time 연장)
- 2단계 (수신지 IP 일치 여부 및 처리): 불일치(`1.20 ≠ 1.30`) → `Reply X`

| 단계 | 동작 |
| --- | --- |
| ❶ | Client가 `Get /www.test.com` 전송 시 수신 MAC(`????`)을 알기 위해 ARP Cache Table을 조회한다 → 비어 있다. |
| ❷ ARP Request | 수MAC `FFFF.FFFF.FFFF`, 송MAC `1111.1111.1111`, Protocol `0x0806`, ARP Header 송신지 `1111.1111.1111/192.168.1.10`, 수신지 `0000.0000.0000/192.168.1.20`으로 브로드캐스트한다. 스위치는 Server와 `192.168.1.30` 모두에게 Flooding한다. `192.168.1.30`은 자기 IP가 아니므로 폐기한다. |
| ❸ (Server) | Server는 Request에 들어 있던 Client 정보(`192.168.1.10 1111.1111.1111`)를 자기 ARP Cache Table에 저장한다. |
| ❹ ARP Reply | Server가 수MAC `1111.1111.1111`, 송MAC `2222.2222.2222`, ARP Header 송신지 `2222.2222.2222/192.168.1.20`, 수신지 `1111.1111.1111/192.168.1.10`으로 유니캐스트 응답한다. |
| ❺ | Client의 ARP Cache Table에 `192.168.1.20 2222.2222.2222`가 등록되고, 비어 있던 수MAC을 채워 데이터를 전송한다. |

#### ARP Request 수신 ②

![1797075813540](image/network_security/1797075813540.png)

- 수신 호스트 및 초기 상태: PC `1.30` (캐시 비어 있음)
- 1단계 (송신지 IP `Update`): 없음 → `Update X`
- 2단계 (수신지 IP 일치 여부 및 처리): 불일치(`1.20 ≠ 1.30`) → `Reply X`
- 컴퓨터는 전원을 키는 순간 현재 이 컴퓨터의 mac address를 보낸다. 

| 단계 | 동작 |
| --- | --- |
| ❶ (전송) | Client(`192.168.1.10`)가 `192.168.1.20`의 MAC을 몰라 "당신의 MAC을 채워주세요"라며 ARP Request를 **브로드캐스트**(수MAC `FFFF.FFFF.FFFF`)로 보낸다. |
| ❷ (스위치 Flooding) | 스위치는 브로드캐스트를 받으면 전 포트로 **Flooding** → `192.168.1.20`과 `192.168.1.30` **양쪽 모두 수신**한다. (cf. 허브도 flooding / 라우터는 브로드캐스트를 폐기) |
| ❸ (수신·역캡슐화) | 각 호스트는 수신 MAC이 브로드캐스트라 프레임을 받아 **역캡슐화**하고, 2계층 주소 확인 후 3계층(ARP 헤더)을 본다. |
| ❹ (송신지 IP → Update 판정) | 송신지 IP(`192.168.1.10`)가 자기 ARP Cache에 있으면 **Update**(덮어쓰기 + aging time 초기화). <br>· `192.168.1.30`: 캐시 비어 있음 → **Update X** <br>· `192.168.1.20`: 캐시 비어 있음 → **Update X** (대신 수신지 일치 시 신규 등록) |
| ❺ (수신지 IP → Reply 판정) | 수신지 IP가 자기 IP와 일치하면 **Reply O**, 불일치면 **Reply X**. <br>· **`192.168.1.30`**: `1.20 ≠ 1.30` → **Reply X** (즉 update·reply 둘 다 안 함) <br>· **`192.168.1.20`**: `1.20 == 1.20` → `1.10-1111` 등록 후 **Reply O** |

#### ARP Request 수신 ③

![1797075865750](image/network_security/1797075865750.png)

- 수신 호스트 및 초기 상태: Server `1.20` (캐시 비어 있음)
- 1단계 (송신지 IP `Update`): 없음 → `Update X`
- 2단계 (수신지 IP 일치 여부 및 처리): 일치(`1.20 == 1.20`) → `1.10-1111` 신규 등록 후 `Reply O`

| 단계 | 동작 |
| --- | --- |
| ❶ (전송) | Client(`192.168.1.10`)가 `192.168.1.20`의 MAC을 몰라 ARP Request를 **브로드캐스트**(수MAC `FFFF.FFFF.FFFF`)로 보낸다. |
| ❷ (스위치 Flooding) | 스위치는 브로드캐스트를 전 포트로 **Flooding** → `192.168.1.20`(Server)도 수신한다. |
| ❸ (수신·역캡슐화) | Server(`192.168.1.20`)는 수신 MAC이 브로드캐스트라 프레임을 받아 **역캡슐화**하고, 3계층(ARP 헤더)을 본다. |
| ❹ (송신지 IP → Update 판정) | 송신지 IP(`192.168.1.10`)가 자기 ARP Cache에 있는지 확인 → **비어 있음 → Update X**. |
| ❺ (수신지 IP → 등록 + Reply 판정) | 수신지 IP가 자기 IP와 **일치**(`1.20 == 1.20`) → 송신지 정보 `192.168.1.10 1111.1111.1111`을 **신규 등록**한 뒤, 자기 MAC을 **유니캐스트로 Reply O**. |

#### ARP Reply 수신 ④

1. ARP Reply 수신<br>
    ![1797078401095](image/network_security/1797078401095.png)
2. ARP Reply 수신<br>
    ![1797078437166](image/network_security/1797078437166.png)

- 수신 호스트 및 초기 상태: Client `1.10` (캐시 비어 있음)
- 1단계 (송신지 IP `Update`): 없음 → `Update X`
- 2단계 (수신지 IP 일치 여부 및 처리): 일치(`1.10 == 1.10`) → `1.20-2222` 신규 등록 (`Reply` 불필요)
- 192.168.1.20도 192.168.1.10의 mac address를 등록한다. 왜냐하면 추후에 192.168.1.10의 mac address가 필요한 순간이 오기 때문이다. 

| 단계 | 동작 |
| --- | --- |
| ❶ (전송) | Server(`192.168.1.20`)가 ARP Reply를 Client(`192.168.1.10`) MAC으로 **유니캐스트**로 보낸다. |
| ❷ (스위치 전달) | 스위치는 수신 MAC(`1.10`)을 이미 학습해 두었으므로, Flooding 없이 **해당 포트로만 Forwarding**한다. |
| ❸ (수신·역캡슐화) | Client(`192.168.1.10`)는 수신 MAC이 자기 것이라 프레임을 받아 **역캡슐화**하고, 3계층(ARP 헤더)을 본다. |
| ❹ (송신지 IP → Update 판정) | 송신지 IP(`192.168.1.20`)가 자기 ARP Cache에 있는지 확인 → **비어 있음 → Update X**. |
| ❺ (수신지 IP → 등록) | 수신지 IP가 자기 IP와 **일치**(`1.10 == 1.10`) → 송신지 정보 `192.168.1.20 2222.2222.2222`을 **신규 등록**. 이미 Reply를 받은 상황이라 **다시 Reply하지 않는다**. |

- Server가 Reply 전 Client MAC을 미리 등록하는 이유: Ping 등 네트워크 통신은 대부분 양방향이므로, 곧바로 응답을 보낼 때 다시 ARP Request를 보내는 번거로움을 없애기 위함이다. 결과적으로 1회 교환만으로 양측 모두 상대 정보를 등록한다.
- 보안 관점 (`ARP Spoofing` 취약점): 클라이언트가 ARP Request를 보낸 적이 전혀 없는데도 갑작스러운 ARP Reply가 도착하면, OS는 수신지 IP만 일치해도 송신지 정보를 캐시 테이블에 그대로 등록·갱신한다. 공격자가 이를 악용해 조작된 MAC이 담긴 ARP Reply를 보내 피해자의 ARP Cache Table을 오염시키는 공격이 `ARP Spoofing`이다.
    - OS마다 조금 다르다. Windows는 대체로 그냥 받아들인다. Linux는 기본 설정에서 처음 보는 IP는 새로 등록하지 않지만, 이미 있는 항목은 갱신한다. 그래서 Linux에서도 스푸핑이 통한다.

---

# 3. Sniffing 환경구성과 Wireshark

## 1) Wireshark

보안관제사가 망 내 트래픽을 모니터링하는 행위는 기술적으로 도청(Sniffing)에 해당한다. Wireshark는 패킷 분석기인 동시에 도청 원리로 동작하므로 공격 관점에서는 스니퍼(Sniffer)다. 패킷 수집을 위해서는 먼저 랜카드(NIC)를 일반 모드(내 주소가 아니면 폐기)에서 무차별 모드(Promiscuous Mode: 모든 도달 패킷을 CPU로 전달)로 전환해야 한다(Unix/Linux: ifconfig eth0 promisc, Windows: npcap 설치). 실무에서는 장시간 직접 수집 시 부하 문제를 피하기 위해 수집과 분석 도구를 분리한다.

- 일반 모드 vs 무차별 모드(Promiscuous mode): 일반 모드의 랜카드는 수신지 MAC·IP가 본인 주소와 다르면 패킷을 폐기한다. 관제사가 타인 간 트래픽 복제본(`Copy of Traffic`)을 받아 열람하려면 L2·L3 주소 필터링을 해제해 모든 패킷을 CPU와 스니핑 애플리케이션으로 전달하는 무차별 모드로 전환해야 한다.

### **Wireshark 5.0.0 설치 및 기본 조작**

`www.wireshark.org`에서 `Wireshark-5.0.0-x64.exe`를 내려받아 설치한다.

- 설치 시 핵심 옵션:
    - 구성 요소: `Wireshark`와 추후 CLI 수집용 `TShark` 유지 (`Androiddump`, `Etwdump`, `Randpktdump` 미선택)
    - 추가 작업: `Wireshark Desktop Icon` 체크 권장
    - `Install Npcap 1.85`: Windows 무차별 모드 전환용 핵심 드라이버이므로 반드시 설치(Npcap 설치 옵션 3개는 기본 미체크 진행)
    - `Install USBPcap`: 미선택, 설치 완료 후 재부팅은 `I want to manually reboot later` 선택
- 활성 캡처 인터페이스 선택: `CMD`에서 `ipconfig`를 실행해 IPv4 주소·서브넷 마스크·기본 게이트웨이가 정상 할당된 어댑터 이름(유선 `이더넷`, 무선 `Wi-Fi` 등)을 확인하고, Wireshark 목록 우측의 스파크라인(Sparkline, 실시간 물결 파형)이 움직이는 인터페이스를 더블클릭해 수집을 시작한다.
- 기본 화면·툴바 정리:
    - 캡처 제어: 파란 상어 지느러미(시작/재시작), 빨간 사각형(중단)
    - 컬럼 정리: 패킷 목록 헤더 우클릭에서 `Delta` 체크 해제 후 7개 기본 컬럼(`No.`, `Time`, `Source`, `Destination`, `Protocol`, `Length`, `Info`) 사용
    - 탐색 화살표 5종: 이전 패킷(`↑`), 다음 패킷(`↓`), 지정 번호 이동(`Ctrl+G`), 첫 패킷, 마지막 패킷 및 우측 색상별 점프가 가능한 지능 바(Intelligent Scrollbar)
- MAC 이름 해석 해제 및 전송 방식 판별:
    - 표시 필터에 `arp`를 입력하면 초기에는 OUI가 제조사명(`EFMNetworks_...`, `QuantaComput_...`)으로 표기된다.
    - `편집 > 설정 > Name Resolution > Resolve MAC addresses` 체크를 해제하면 6바이트 원본 16진수 MAC 주소가 표시된다.
    - 전송 방식(유니캐스트/브로드캐스트/멀티캐스트)은 반드시 `Destination`(수신지) 주소를 기준으로 판별한다(브로드캐스트 MAC `FF:FF:FF:FF:FF:FF`, 멀티캐스트 MAC `01:00:5E...` 여부 확인).

#### **추적파일 기반 Wireshark 패킷 구조와 헤더 필드 분석**

실습용 추적파일(`http_google.pcapng`, `udp_dnsrequest.pcapng`, `arp_resolution.pcapng`)을 열어 3대 패널과 실제 캡슐화 헤더를 대조한다.

##### **Wireshark 3대 패널과 메타데이터 규칙**

`보기(V)` 메뉴에서 3개 패널을 토글할 수 있다.

1. 패킷 목록(Packet List): 언제(`Time`), 누가(`Source` — IPv4·IPv6·MAC 가능), 누구한테(`Destination`), 어떤 류의 데이터를(`Protocol`), 얼마만큼(`Length` — 원본 데이터와 모든 헤더 합산 Total Length) 보냈는지 요약(`Info`)한다.
2. 패킷 자세한 정보(Packet Details): 선택한 패킷의 계층별 필드를 꺾쇠(`>`) 트리로 보여준다.
3. 패킷 바이트(Packet Bytes): 실제 전송되는 16진수(Hex) 값과 ASCII 문자를 표시하며, 자세한 정보에서 특정 계층을 클릭하면 해당 바이트 구간이 반전된다. 보안관제에서는 패킷 바이트 창에서 공격 시그니처를 직접 찾아야 하는 경우가 많다.
- 대괄호(`[ ]`) 메타데이터 규칙: Wireshark가 분석 편의를 위해 덧붙인 속성 정보이다. 첫 번째 `Frame` 항목은 대괄호 메타데이터로만 구성되어 있으므로 실제 패킷 계층 수를 셀 때 제외한다(물리 계층은 전기적 신호 영역이므로 Wireshark에서는 7·4·3·2계층만 확인 가능).
- Ethernet FCS 표시 주의사항: `Ethernet II` 우클릭 → `프로토콜 설정 > Assume packets have FCS`를 `Always`로 바꾸면 FCS(CRC)가 보이지만, 원래 랜카드(하드웨어)가 수행하는 오류 검출을 소프트웨어가 처리하면서 `[Malformed Packet]` 등 오탐 경고가 다수 발생한다. 분석 시 기본값(`According to heuristic`)으로 유지한다.

##### **프로토콜별 수직 캡슐화 대조와 생성 주체**

추적파일 3종을 열어 `Frame` 메타데이터를 제외한 실제 계층 꺾쇠 개수를 비교하면 다음과 같다.

| 패킷 유형 | 실습 파일 예시 | 계층 꺾쇠 수 | 실제 캡슐화 구조 |
| --- | --- | --- | --- |
| HTTP (TCP 계열 서비스) | `http_google.pcapng` 4번 (`681B`) | 4개 | `Ethernet II(2)` → `IPv4(3)` → `TCP(4)` → `HTTP(7)` |
| DNS (UDP 기반) | `udp_dnsrequest.pcapng` 1번 (`73B`) | 4개 | `Ethernet II(2)` → `IPv4(3)` → `UDP(4)` → `DNS(7)` |
| TCP 자체 패킷 | `http_google.pcapng` 1번 (`SYN`, `66B`) | 3개 | `Ethernet II(2)` → `IPv4(3)` → `TCP(4)` |
| ARP | `arp_resolution.pcapng` 1·2번 (`42B`/`46B`) | 2개 | `Ethernet II(2)` → `ARP(3)` (IP와 동급 3계층이므로 IP 헤더 없음) |

- `arp_resolution.pcapng` 판별: 1번 패킷은 수신지 MAC이 `ff:ff:ff:ff:ff:ff`이므로 브로드캐스트, 2번 패킷은 특정 호스트 MAC(`00:16:ce:6e:8b:24`)이므로 유니캐스트이다.
- 계층별 생성 주체와 장애 대응: 7~5계층 원본 데이터는 서비스 프로그램(크롬·Outlook Express·PuTTY 등), 4·3계층 헤더(TCP/UDP·IP)는 운영체제(OS), 2계층 헤더·트레일러(MAC·CRC)는 랜카드(LAN Card)가 생성한다. 장애 대응이나 주소 설정 변경 시 문제가 발생한 계층의 생성 주체를 정확히 찾아 조치해야 한다.

##### **TCP · IPv4 · Ethernet 헤더 필드 매칭 (`http_google.pcapng` 4번 패킷)**

4번 HTTP 패킷(`172.16.16.128:1606` → `74.125.95.104:80`, 총 681바이트)에서 확인한 각 계층 헤더 필드는 다음과 같다.

- TCP 헤더(기본 20바이트, 옵션 포함 시 최대 60바이트):
    - `Source Port: 1606`, `Destination Port: 80`
    - `Sequence Number: 1 (relative)` / `raw: 2882491768`, `Acknowledgment Number: 1 (relative)` / `raw: 2775577374` (필드는 각각 1개이며 `raw`가 실제 전송값, `relative`는 Wireshark가 보기 쉽게 변환한 상대값)
    - `Header Length: 20 bytes (5)`
    - `Flags: 0x018 (PSH, ACK)` — 6개 플래그(`URG`, `ACK`, `PSH`, `RST`, `SYN`, `FIN`)로 TCP의 현재 작업 상태를 표시
    - `Window: 4218`, `Checksum: 0xfc70 [unverified]`, `Urgent Pointer: 0` (옵션 없음)
- IPv4 헤더(기본 20바이트, 옵션 포함 시 최대 60바이트):
    - `Version: 4`, `Header Length: 20 bytes (5)`, `Differentiated Services Field: 0x00 (DSCP: CS0, ECN: Not-ECT)`
    - `Total Length: 667`, `Identification: 0x40f4 (16628)`, `Flags: 0x2 (Don't fragment)`, `Fragment Offset: 0`
    - `Time to Live: 128`, `Protocol: TCP (6)`, `Header Checksum: 0x5df9 [validation disabled]`
    - `Source Address: 172.16.16.128`, `Destination Address: 74.125.95.104`
- Ethernet II 프레임(최소 64바이트 ~ 최대 1518바이트):
    - `Destination: 00:05:5d:21:99:4c`, `Source: 00:21:6a:5b:7d:4a` (4·3계층과 달리 수신지 MAC이 송신지 MAC보다 앞에 위치), `Type: IPv4 (0x0800)`
    - 프레임 시작을 알리는 `Preamble(8B)`과 말미 `FCS(4B)`는 Wireshark 기본 화면에서 생략된다.

### Wireshark `http_google` 실습

- spark line → 데이터가 들어오고 있음을 알려준다.
- capturing from Wi-Fi: 패킷이 수집되고 있다.
- 편집 - 설정 - name resolution 해제
- 패킷 자세한 정보(Packet Detail): [ ] -> 메타 데이터: 속성 정보
    - `Frame` 줄: 패킷 안의 헤더가 아니라 Wireshark가 붙인 수집 정보(번호, 수집 시각, 길이, 인터페이스)이다.
    - 실제 헤더는 `Ethernet II`(2계층) → `Internet Protocol`(3계층) → `Transmission Control Protocol`(4계층) 3개이며, 데이터가 있으면 `HTTP` 등 상위 계층이 이어진다.
    - 프로토콜 설정 -> Assume packets have FCS -> According to heuristic
    - TCP는 4계층에서 부터 시작하기 때문에 4 - 3 - 2 총 3개, HTTP는 꺽쇠가 4개가 나와야 한다.
        - TCP 계열의 서비스는 7계층. TCP자체는 4계층이다.
    - 용량이 작은 데이터는 flag에 push가 마크 되어 있다.
        - 큰 조각은 push에 체크가 되어 있지 않다.
        - 단편화의 마지막 조각에 psh가 체크되어 있으므로 단편화 데이터 중 psh가 마킹된 데이터를 받으면 재조립하면 된다.
- arp_resolution
    - 자세한 내용에 왜 꺽쇠가 2개밖에 없을까?<br>
        arp는 3계층 프로토콜이다. http나 dns는 7계층에서 시작하니까 HTTP → TCP → IP → ethernet / DNS → UDP →IP → Ethernet / ARP → ethernet

### 패킷 수집과 패킷 분석

<table>
    <thead>
        <tr><th></th><th>LINUX</th><th>MS-Window</th></tr>
    </thead>
    <tbody>
        <tr><td><b>패킷수집</b></td><td align="center"><b>TCPdump</b><br>Linux 환경에서 사용하는 커맨드라인 수집 도구이다.</td><td align="center"><b>TShark</b><br>Windows 환경(Wireshark 설치 시 함께 설치)에서 사용하는 커맨드라인 수집 도구이다.</td></tr>
        <tr><td><b>패킷분석</b></td><td align="center" colspan="2"><b>Wireshark</b><br>수집된 패킷을 GUI로 분석하는 도구이다.</td></tr>
    </tbody>
</table>

## 2) LAN card 모드

### 일반 모드
        
관제사 컴퓨터의 LAN card는 반드시 일반모드에서 무차별 모드로 변경시켜 놓아야 한다.

### 무차별 모드(Promiscuous mode)★

- 데이터 링크 계층(L2)과 네트워크 계층(L3)의 주소 필터링을 해제한 모드
- (수신) 주소 지정에 관계없이 호스트의 프로세서에 모든 패킷을 전달
- 패킷이 CPU에 전달되면 분석을 위해 패킷 스니핑 애플리케이션에 넘겨짐
- 유닉스 또는 리눅스에서는 `ifconfig eth0 promisc`로 설정
- Window에서는 `Npcap` 설치로 무차별 모드 설정 → 일반모드에서 무차별 모드로 전환시켜주는 프로그램

![1797080761941](image/network_security/1797080761941.png)

## 3) Packet Sniffing 환경

### ❶ 허브 환경에서의 스니핑

![1797081270018](image/network_security/1797081270018.png)

- 허브는 들어온 프레임을 모든 포트로 내보내므로, 같은 허브에 연결된 PC에서 Promiscuous Mode만 켜면 다른 PC의 트래픽을 볼 수 있다.
- 유니캐스트·브로드캐스트·멀티캐스트 구분 없이 모든 포트로 플러딩(Flooding)하므로 스니퍼가 망 내 타 PC의 통신을 모두 수집할 수 있다(가시성 창 `Visibility Window` = 망 전체, 공격자 입장의 이상적 망이나 현대 사내망에서는 거의 미사용).

### ❷ 스위치 환경에서 스니핑 방법(그림 ★)

![1797081346202](image/network_security/1797081346202.png)

- 스위치는 목적지 MAC이 연결된 포트로만 프레임을 전달한다.
- MAC Address Table(MAT)의 약 90%를 스위치 스스로 학습해 유니캐스트는 대상 포트로만 포워딩(Forwarding)한다(ARP·DHCP·DNS 등 브로드/멀티캐스트와 포워딩 비율은 거의 반반). 따라서 스위치 망에서는 타 PC 간 1:1 유니캐스트가 관제사 PC로 도달하지 않아 관제 범위(Visibility Window)가 내 PC로 국한된다.
- 다른 PC의 트래픽을 보려면 별도의 구성이 필요하다.
- 스위치 환경에서 관제범위를 합법적으로 넓히기 위한 세 가지 방법★: 포트 미러링, 허빙 아웃, 탭 사용

#### 포트 미러링(`Port Mirroring` / `SPAN`)

![1797081396313](image/network_security/1797081396313.png)

- 동작 원리 및 구성 예시: 관제 대상(Target) 포트의 송·수신(`In/Out`) 패킷을 스위치에서 복사해 관제사 포트로 전달.
    - 스위치의 SPAN/RSPAN으로 복사된 트래픽을 수집한다.
Cisco 예시: `monitor session 1 source interface Fa0/7` / `monitor session 1 destination interface Fa0/8` / 확인 `SW1#show monitor`
- 실무·보안관제 특징: 실무에서 매우 자주 쓰는 용어이나, 관제사가 직접 설정할 수 없고 스위치 담당자에게 요청·협의해야 한다.

- **SPAN(Switched Port Analyzer)**: 한 스위치 안에서 Source 포트의 트래픽을 Destination 포트로 복사한다.<br>
    ![1797081930323](image/network_security/1797081930323.png)
    ```
    Switch(config)# monitor session 1 source interface Fa0/7
    Switch(config)# monitor session 1 destination interface Fa0/8
    Switch# show monitor
    ```
    - 7번에서 오가는 패킷을 복사해달라

- **RSPAN(Remote SPAN)**: 다른 스위치에 연결된 포트의 트래픽을 RSPAN 전용 VLAN을 통해 원격 스위치의 모니터링 포트로 전달한다.<br>
    ![1797082090178](image/network_security/1797082090178.png)
    ```
    Switch(config)# vlan 100
    Switch(config-vlan)# remote-span
    ```

    - 양쪽 스위치의 RSPAN VLAN 번호는 일치해야 하지만, monitor session 번호는 달라도 된다.

#### 허빙 아웃(`Hubbing Out`)

![1797081527879](image/network_security/1797081527879.png)

- 동작 원리 및 구성 예시: 스위치 하단에 허브(HUB)를 연결하고 Target과 Sniffer를 허브에 꽂아 플러딩을 유도한다.
    - 감시 대상 PC와 스위치 사이에 허브를 끼워 넣고, 그 허브에 분석 PC를 연결한다.
- 실무·보안관제 특징: 편법적 방식이라 실무 거의 미사용. 보안이 철저한 기업은 임의 허브 연결 탐지 시 해당 포트를 강제 폐쇄한다.

#### 탭 사용(`Tapping` / `TAP`)

![1797081562077](image/network_security/1797081562077.png)

- 동작 원리 및 구성 예시: `TAP`(Test Access Ports): 통신 중단·영향 없이 양방향 패킷을 복사하는 전용 H/W 장비.
휴대용(3포트 `Aggregated Tap`: A↔B TX/RX를 모니터 포트 1개로 통합) / 고정형(12·24포트 `Aggregation TAP`: 스위치–라우터 길목 상시 설치)
    - 회선에 설치한 TAP 장비로 복사된 트래픽을 수집한다.
- 실무·보안관제 특징: 실무 보안관제 주력 방식. 스위치 담당자 협조 불필요. 장비 장애 시에도 원본 통신이 끊기지 않도록 내부 이중 회로 설계(고가 장비)

- TAP(Test Access Ports)
    - 데이터 흐름의 중단 없이, 네트워크에 전혀 영향을 주지 않으면서 트래픽을 모니터링 할 수 있게 해주는 모니터링 장비이다.
    - 최근 네트워크 탭은 스위치처럼 12포트, 24포트가 있어 많은 수의 장비를 동시에 사용 가능하다.
- Aggregated Tap<br>
    ![1797082390690](image/network_security/1797082390690.png)
    - 3개 포트로 구성된다.
    - 양방향 트래픽을 스니핑하기 위한 물리적 모니터 포트를 하나만 갖고 있다.
- Aggregation TAP<br>
    ![1797082579279](image/network_security/1797082579279.png)
    - 1개 이상의 Network Links 또는 Ports에서 수집한 Packet Data들을, 1개의 NIC를 사용하는 Monitor 또는 그 이상의 여러 Monitor 장비로 보내 분석할 수 있게 해 주는 TAP이다.

## 4) Wireshark 필터

- Wireshark 시작 화면에는 인터페이스 목록과 각 인터페이스의 트래픽량을 보여 주는 sparkline이 표시된다.
- Wireshark 필터는 패킷 수집 시점부터 대상을 제한하는 캡처 필터(Capture Filter)와, 수집 완료 후 화면 표시만 거르는 디스플레이 필터(Display Filter)로 나뉜다.

### 캡처 필터(Capture Filter) 실습 (Wireshark v5.0.0)

- 시작 화면의 스파크라인(Sparkline)으로 활성 랜카드(`이더넷`, `Wi-Fi`)를 식별한다.
- `캡처 → 캡처 필터`에서 `+`로 북마크(예: 이름 `Gildong`, 표현식 `tcp`)를 등록할 수 있으나, 5.0.0 환경에서 북마크 선택만으로 필터가 미적용되는 경우가 있어 인터페이스(`이더넷`) 선택 후 `...using this filter:` 입력창에 직접 `tcp`를 입력하고 `Enter`로 수집을 시작한다.
    - 패킷이 캡처(수집)될 때 지정한다.
    - 지정된 표현식에 포함되거나 제외된 패킷만 캡처한다.
- 실무 팁: 캡처 필터를 `tcp port 443`처럼 처음부터 좁게 잡으면 중요 패킷을 놓칠 수 있으므로, 캡처 필터는 넓게(`tcp` 등) 잡아 수집한 뒤 디스플레이 필터로 정밀 분석하는 것이 좋다.
- 수집 후 `파일 → 지정한 패킷 내보내기...`로 별도 저장(예: `20261210_PM15.pcapng`).

#### 가상 인터페이스 정체 확인

`캡처 → 옵션(Ctrl+K)` → `입력` 탭 우하단 `인터페이스 관리...` → `인터페이스 설명`에서 `WAN Miniport`, `Hyper-V Virtual Ethernet Adapter`, `VMware Virtual Ethernet Adapter(VMnet1/8)`, `VirtualBox Host-Only`, 물리 `Realtek PCIe GbE Family Controller` 등을 구분한다.


#### 캡처 자동 저장·분할 및 자동 중지 설정 (`캡처 → 캡처 옵션(Ctrl+K)`)

1. 사전 준비: 바탕화면에 `20261210` 폴더 생성 후 빈 텍스트 파일의 확장자를 `.pcapng`로 변경해 `20261210.pcapng` 생성.
2. `출력` 탭: `영구 파일로 캡처`에 `20261210.pcapng` 지정, 형식 `pcapng`(구버전 연동 시 `pcap`), 압축 `없음`. `자동으로 새 파일 생성하기` 체크 후 조건 설정(`100`개 패킷 / `10`킬로바이트 / `30`초). 조건은 모두 `OR` 조건(하나라도 만족하면 즉시 `YYYYMMDDHHMMSS_NNNNN` 형태로 새 파일 분할). 장시간 수집 시 용량 고갈 방지를 위해 오래된 파일부터 덮어쓰는 `링 버퍼 파일 개수` 옵션 제공.
    - 링 버퍼 파일 개수: 최대 생성되는 파일의 개수를 제한할 수 있다.
        - 2로 설정해놓으면 2개가 넘었을 때 계속 덮어쓴다.
        - 체크하지 않으면 파일이 무한대로 생성된다.
3. `옵션` 탭: `다음 이후 자동으로 캡처 중지` 역시 `OR` 조건(`3`개 파일 체크 시 파일 3개 생성 후 자동 중지 확인).
4. `입력` 탭: 대상 인터페이스(`이더넷`) 및 캡처 필터(`tcp`) 재확인 후 시작(인터페이스 재선택 시 출력·옵션이 초기화될 수 있으므로 주의).

### 디스필레이 필터(Display Filter)

- 원하지 않는 패킷을 숨긴다.
- 지정된 표현식을 기반으로 원하는 패킷을 본다.

#### `http_espn.pcapng`(총 956개 패킷) 디스플레이 필터 작성법 실습

- 문법 검사 색상: 오류 시 주황색(예: `htt`), 정상 시 녹색(예: `http` → 503개 표시).
- 필드명 조회 요령: 패킷 상세 창에서 항목을 클릭하면 하단 상태 표시줄에 정확한 `프로토콜명.필드명`이 표시된다.
    - L2: `eth.dst`, `eth.src`, `eth.type` / L3: `ip.version`, `ip.hdr_len`, `ip.src`, `ip.dst`, `ip.addr`(송·수신지 무관) / L4: `tcp.srcport`, `tcp.dstport`, `tcp.seq`, `tcp.flags.fin`, `tcp.flags.syn`, `tcp.flags.ack`
- 우클릭 필터 조작:
    - `필터로 적용 → 선택됨`: 입력과 동시에 즉시 실행
    - `필터로 준비 → 선택됨`: 필터 바에 식만 올려두고 실행하지 않아 IP·값을 직접 수정할 때 유용
    - 복합 조건 추가 시 `선택됨`을 누르면 앞 조건이 덮어쓰이므로 `...그리고 선택됨` (`&&`)을 사용
- 실습 필터 예시:
    - 송·수신지 복합 조건: `ip.src == 199.181.132.250 && ip.dst == 172.16.0.122` → 2개(`#4 [SYN, ACK]`, `#7 HTTP 301`)
    - 3-Way Handshake 1단계(`[SYN]` 단독) 추출: `tcp.flags.syn == 1`만 쓰면 2단계(`[SYN, ACK]`)까지 50개가 잡히므로, `(tcp.flags.syn == 1) && (tcp.flags.ack == 0)`으로 작성해 1단계 패킷 25개만 정확히 추출한다.

## 5) 네트워크 보안 실습 환경 구성

VMware 가상 네트워크(VMnet8)는 스위치가 아니라 허브(HUB) 개념으로 동작하여 한 호스트의 패킷이 다른 호스트로 플러딩(Flooding)되므로, 패킷 스니핑과 보안관제 실습에 유리한 환경이다.

- 공격자가 스위치를 허브화 시키는 이유: 스위치 환경에서는 다른 호스트 간의 통신이 공격자에게 오지 않으므로, 허브처럼 플러딩하게 만들어 도청할 수 있는 환경을 만들기 위해서이다.
    - 예시: A가 B에게 데이터를 보내고, 공격자 C가 같은 스위치에 연결되어 있는 경우

        | 구분 | 정상 스위치 | 허브화된 스위치 |
        | --- | --- | --- |
        | MAC Address Table | B의 포트 번호가 등록되어 있다. | 가짜 MAC으로 가득 차서 B를 등록하지 못한다. |
        | 전달 방식 | **Forwarding**: B의 포트로만 전달한다. | **Flooding**: 송신 포트를 제외한 모든 포트로 전달한다. |
        | 공격자 C | A → B 패킷을 받지 못한다. | A → B 패킷을 같이 받는다. |

    - 스위치는 목적지 MAC이 테이블에 없으면 Flooding하며, 공격자는 이 정상 동작을 악용한다.
    - 들어온 패킷을 보려면 공격자 PC에서 Promiscuous Mode(무차별 모드)를 켜야 한다.
    - 암호화되지 않은 통신(HTTP, FTP, Telnet 등)은 아이디와 비밀번호가 그대로 노출된다.
    - 대표적인 공격: [스위치 재밍(Switch Jamming)](#1-스위치-재밍-switch-jamming)

![1797083499886](image/network_security/1797083499886.png)

| 장비명 | OS / 역할 | IP 주소 | 계정 및 비고 |
| --- | --- | --- | --- |
| Gateway / DNS | 가상 게이트웨이·DNS 겸용 | 192.168.10.2/24 | 기본 게이트웨이 및 DNS 동일 |
| Kali | 공격자·관제 툴 탑재 | 192.168.10.10/24 | kali / kali (eth0, MAC 00:0c:29:19:99:b1) |
| Metasploitable2 | 모의 취약 리눅스 서버 | 192.168.10.20/24 | msfadmin / msfadmin (MAC 00:0c:29:a3:2e:5c) |
| Client (Windows) | 일반 클라이언트 | 192.168.10.30/24 | 방화벽 비활성화 필요 (MAC 00:0c:29:f7:10:b3) |
| NIDS | Ubuntu 중앙 관제 서버 | 192.168.10.100/24 | 다음 주 화요일 본격 구축 실습 예정 |

- NIDS(Ubuntu) 고정 IP 및 화면 잠금 해제: Settings → Network → Wired 톱니바퀴 → IPv4 → Manual에서 Address 192.168.10.100, Netmask 255.255.255.0, Gateway·DNS 192.168.10.2 입력 후 Apply. 작업 중 잠금 방지를 위해 Settings → Power → Screen Blank를 Never로, Privacy & Security → Screen Lock 항목을 모두 Off로 변경한다. 기본 Ubuntu에는 net-tools가 없어 `ifconfig` 대신 `ip addr` 명령어로 인터페이스 IP를 확인한다.
- 통신 점검 및 Windows 방화벽 트러블슈팅: Windows Client에서 타 호스트로의 `ping`은 모두 정상 응답(TTL=64)하지만, Kali에서 Client로 `ping 192.168.10.30` 실행 시 응답이 차단된다. 원인은 망 불량이 아니라 Windows 방화벽의 ICMP Echo Reply 차단 정책이므로, 제어판 → 시스템 및 보안 → Windows Defender 방화벽 → Windows Defender 방화벽 설정 또는 해제에서 개인·공용 네트워크를 모두 사용 안 함으로 변경하면 즉시 정상 응답(ttl=128)을 수신한다.

### VMware 가상 실습망(192.168.10.0/24) 점검

1. VMware 설치
    - 네트워크 환경 구성
        - 192.168.10.0
        - 255.255.255.0
        - GW 192.168.10.2
        - DNS 192.168.10.2
    - <br>![1796889119710](image/network_security/1796889119710.png)
    - kali, meta -> open a virtual machine
    - window, ubuntu -> create a new virtual machine
2. Kali(공격용 프로그램)
    - 서버와 클라이언트 모두 공격할 수 있다
    - 압축 풀고 네트워크 환경 구성
        - 192.168.10.10
        - 255.255.255.0
        - GW 192.168.10.2
        - DNS 192.168.10.2
    - edit virtual machine seetting
        - network adapter 
            - custom > hub: VMnet8 (NAT)
    - <br>![1796890250226](image/network_security/1796890250226.png)
    ![1796890265855](image/network_security/1796890265855.png)
    ![1796890286730](image/network_security/1796890286730.png)
    - id: kali / pw: kali
3. Metaspolitable(서버)
    ```
    $sudo su – root
    #ifconfg
    #cd /etc/network
    #nano interfaces
    auto eth0
    iface eth0 inet static
    address 192.168.10.20
    network 192.168.10.0
    netmask 255.255.255.0
    gateway 192.168.10.2
    broadcast 192.168.10.255
    #ifdown eth0
    #ifup eth0
    ```
    - 압축 풀고 네트워크 환경 구성
        - 192.168.10.20
        - 255.255.255.0
        - GW 192.168.10.2
        - DNS 192.168.10.2
    - ip를 수동으로 직접 입력해줘야 한다.
    - edit virtual machine seetting
        - network adapter 
            - custom > hub: VMnet8 (NAT)
    - <br>![1796890421002](image/network_security/1796890421002.png)
    - id: msfadmin / pw: msfadmin
    - 마우스 포인터 잘 안 보일 때: ctrl + alt
4. Windows10(Client)
    - 설치하고 네트워크 설정
    ![1796889669984](image/network_security/1796889669984.png)
    ![1796889687365](image/network_security/1796889687365.png)
    ![1796889699383](image/network_security/1796889699383.png)
    ![1796889736426](image/network_security/1796889736426.png)
    ![1796889760876](image/network_security/1796889760876.png)
    ![1796889777376](image/network_security/1796889777376.png)
    ![1796889824887](image/network_security/1796889824887.png)
    ![1796889930160](image/network_security/1796889930160.png)
    ![1796889970153](image/network_security/1796889970153.png)
    - client 기준으로 ping test가 되어야 한다.
    - 방화벽 해제
        ![1796949609970](image/network_security/1796949609970.png)
        ![1796949650782](image/network_security/1796949650782.png)
        ![1796949676439](image/network_security/1796949676439.png)
5. ubuntu(컴퓨터의 본체를 만들기)
    - 설치하고 네트워크 설정
    - ![1796890042950](image/network_security/1796890042950.png)
    ![1796890082112](image/network_security/1796890082112.png)
    ![1796890092779](image/network_security/1796890092779.png)
    ![1796890126673](image/network_security/1796890126673.png)
    ![1796890171971](image/network_security/1796890171971.png)
    ![1796890188577](image/network_security/1796890188577.png)
    ![1796948582503](image/network_security/1796948582503.png)
    ![1796948620414](image/network_security/1796948620414.png)
    ![1796948638326](image/network_security/1796948638326.png)
    ![1796948742171](image/network_security/1796948742171.png)

---

# 4. 네트워크 공격

## 정보보안의 기본 3대 요소

- **기밀성(Confidentiality)**: 인가된 사용자만 정보에 접근(read)할 수 있도록 보장하는 원칙이다.
- **무결성(Integrity)**: 인가된 사용자가 정당한 방법으로만 정보를 변경할 수 있도록 데이터의 정확성과 일관성을 유지하는 원칙이다. 비인가자가 수정하면 데이터가 오염되었다(무결성이 깨졌다)고 표현한다.
- **가용성(Availability)**: 인가된 사용자가 필요한 시점에 언제든지 정보와 시스템에 정상 접근해 사용할 수 있도록 보장하는 원칙(접근성)이다.

## CIA를 기반한 공격 유형 분류

| 구분 | 내용 | 공격 유형 |
| --- | --- | --- |
| 기밀성 침해 | 정보 수집 및 도청 (제3자가 데이터를 열람·엿듣기) | 스캐닝(Scanning)<br>스니핑(Sniffing)<br>중간자 공격(MITM, Man-in-the-Mid이e) |
| 무결성 및 인증 침해 | 위장 및 변조 | 스푸핑(Spoofing)<br>세션 하이재킹(Session Hijacking)<br>이블 트윈(Evil Twin) |
| 가용성 침해 | 서비스 거부 공격 (정상 사용자 접근 방해) | DoS / DDoS |

- 위장 vs 위조 vs 변조 구분(모두 무결성 침해 범주):
    - 위장: 아닌데 맞는 것처럼 속이는 행위(예: 타인인 척 사칭).
    - 위조: 원래 없던 상태에서 가짜를 새롭게 생성·창출하는 행위(예: 새로 인쇄한 위조지폐).
    - 변조: 원래 있던 내용을 수정하는 행위(예: 성적표 B를 A로 수정하거나 수표 금액에 0을 추가).
- 기밀성 침해(정보 수집·도청): 스캐닝(Scanning), 스니핑(Sniffing), 중간자 공격(MITM). 스니핑은 내용을 변조하지 않고 엿듣기만 해도 수동적(Passive) 공격에 해당하며, 변조까지 수행하면 능동적(Active) 공격이 된다.
- 무결성·인증 침해(위장·변조): 스푸핑(ARP·IP·DNS·이메일), 세션 하이재킹, 이블 트윈(Evil Twin). 실무에서는 스니핑(도청)을 수행하기 위해 스푸핑 기술을 선행·결합한다.

## 1) Scanning

Scanning은 공격 전 대상 네트워크와 시스템의 취약점을 파악하기 위해 다양한 패킷을 보내고 그 응답을 분석하는 사전 정보 수집 단계의 공격 기법이다.

**모의해킹 순서**
1. 공격 전 공격 대상(target) 선정 → Scanning
2. 공격 대상의 정보 수집(Scanning)
3. 공격 대상의 취약점 검색
4. 취약점을 이용한 공격을 통한 정보 수집
5. 목적 달성 했으면 백도어 설치
6. 로그 삭제

### Scanning하는 방법

#### IP Scanning(Ping Sweep, 활성 호스트 확인)

- 특정 IP 대역에 ICMP Echo request 등을 보내 어떤 호스트가 활성화 되어 있는지를 확인한다.
    
#### Port Scanning

- 활성화된 호스트의 **개방된 포트를 확인**한다.
- 방화벽으로 잠겨져 있지 않은 포트를 확인하는 것이다.
- 열려있는지만 확인하는 작업인데 공격이라고 본다. 공격이라고 간주하므로 실제 서버한테 하면 안 된다. 공격 전 사전준비라고 생각해서 경찰청에서 연락올 수도 있다!
- Port Scanning을 할 수 있는 툴: `nmap`

#### 취약점 스캐닝(Vulnerability Scanning)

- 활성화된 호스트의 OS 종류, 소프트웨어 버전, 개방된 포트를 파악 후 보안 취약점을 자동으로 검색한다.
- 보안관제 관점(스캔·시그니처): nmap과 취약점 스캐너는 공격자 전용 도구가 아니라 보안관제사·사내망 유지보수 담당자가 서버 안전성을 자체 점검하고 사전 조치를 요청하는 기본 도구이다. 관제 실무에서는 패킷만 보고도 어떤 공격이 유입되었는지 고유한 시그니처를 파악하는 능력이 핵심이다.

### KALI Linux 도구 구조

- 좌상단 Applications 메뉴의 01 - Reconnaissance(Information Gathering)에는 nmap, zenmap, burpsuite, dirb, gobuster 등의 공격용 툴들이, 16 - Forensics에는 침해대응·관제 도구가 수록되어 있다.<br>
    ![1796950679763](image/network_security/1796950679763.png)
- Kali 도구는 모의탄이 아닌 실제 공격 도구(실탄)이므로 실제 운영 서버를 대상으로 절대 스캔·공격해서는 안 되며, 반드시 metaspolitable와 같은 격리된 가상 모의해킹 망에서만 실습해야 한다.
- wireshark 열기<br>
    ![1796951546207](image/network_security/1796951546207.png)
    ![1796951713149](image/network_security/1796951713149.png)
        - ethernet 0 선택

#### IP Scanning(Ping Sweep) 실행

- 전원이 켜져 있는 컴퓨터 찾기
- 명령어: `fping -g 192.168.10.0/24` (-g는 대역 지정 옵션으로 192.168.10.1~254까지 순차 탐색)
- 실행결과
    ```
    192.168.10.2 is alive
    192.168.10.10 is alive
    192.168.10.20 is alive
    192.168.10.30 is alive
    192.168.10.100 is alive
    ```
    - ping을 254까지 보낸 것이다.
    - 192.168.10.1, 10.2(게이트웨이), 10.10(Kali), 10.20(Metasploitable2), 10.30(Client), 10.100(NIDS)의 생존을 확인했다.
- 일반 ping은 기본 4회 전송하지만, fping -g는 호스트당 Echo Request를 1회만 전송해 신속히 생존 여부(is alive)를 확인한다.

#### ICMP보다 ARP가 압도적으로 많은 이유와 디스플레이 필터 검증

대역 전체에 Ping Sweep을 수행했는데도 Wireshark 캡처(총 772개 패킷)에서는 ICMP가 10개에 불과하고 ARP가 762개로 압도적이다. 목적지 MAC 주소를 모르면 ICMP 패킷 자체를 보낼 수 없기 때문이다.

- Q. ping이면 Echo Request, Echo Reply가 와야 할 것 같지만, wireshark에서는 ARP가 많이 잡힌다. 그 이유는 무엇일까?<br>
    A. ICMP를 보내기 전에 상대 MAC을 알아야 해서 254개 IP마다 ARP Request를 브로드캐스트한다. 켜져 있는 호스트만 ARP Reply를 하고 그 뒤에 Echo Request/Reply가 오간다. ARP Request에 대해 ARP Reply가 돌아오지 않는 미활성 호스트는 4~6단계가 진행되지 않으므로 ICMP 패킷도 전송되지 않는다. 따라서 보안관제 관점에서 단시간 내 특정 호스트가 대량의 ARP Request(Broadcast)를 송출하는 현상은 비정상 IP 스캔 시그니처로 탐지해야 한다.
    - 패킷을 본다는 것은 wireshark를 보고 판단하는 것이다. 공격자가 terminal 화면을 본다.
- ping 실행할 때 내부 동작
    ① ARP 캐시 테이블에서 목적지 MAC 조회<br>
    ② 없으면 ARP Request 전송(Broadcast)<br>
    ③ ARP Reply 수신(Reply가 오지 않으면 그 이후의 과정은 없다.)<br>
    ④ ARP 캐시 테이블에 목적지 MAC 주소 등록<br>
    ⑤ ICMP Echo Request 전송
    ⑥ ICMP Echo Reply 수신
- Wireshark 디스플레이 필터 검증(패킷 상세 우클릭 → Prepare as Filter → Selected / ...and Selected 활용)
    - ping 관련 패킷 보고 싶다면 디스플레이 필터에다가 icmp를 치면 된다. ping 관련 프로토콜은 ICMP이다.

    | 분석 목적 | Wireshark 디스플레이 필터 | 확인 결과 |
    | --- | --- | --- |
    | ARP Request만 추출 | `arp.opcode == 1` | 753개 (미활성 호스트 포함 대량 질의) |
    | ARP Reply만 추출 | `arp.opcode == 2` | 9개 (살아있는 호스트만 응답) |
    | ICMP Echo Request만 추출 | `icmp.type == 8 && icmp.code == 0` | 5개 |
    | ICMP Echo Reply만 추출 | `icmp.type == 0 && icmp.code == 0` | 5개 |

### nmap(network mapper)

- 스캔 도구(port scanning 도구)
- 운영체제 종류 및 사용 서비스에 대한 정보 스캔도구

| 스캔 옵션 | 내용 |
| --- | --- |
| `-sT` | connect( ) 함수를 이용한 Open 스캔 |
| `-sS` | 세션을 성립시키지 않는 TCP syn 스캔 |
| `-sF` | Fin 패킷을 이용한 스캔 |
| `-sN` | Null 패킷을 이용한 스캔 |
| `-sX` | XMas 패킷을 이용한 스캔 |
| `-sU` | UDP 포트 스캔 |
| `-sA` | Ack 패킷에 대한 TTL 값의 분석 |

![1797127233099](image/network_security/1797127233099.png)

#### TCP Full Open Scan

```
$ nmap -sT [대상IP]
```

- connect() 함수로 완전한 3-Way Handshake(SYN → SYN/ACK → ACK)를 맺어 개방 포트를 확인한다.
    - 열린 포트는 타겟이 ACK+SYN으로 응답(ACK만으로는 부족하며 상대 송신 준비를 알리는 SYN이 함께 와야 열림)한다. 
    - 닫힌 포트는 RST+ACK(빨간색 패킷, 송·수신 포트 반전)로 응답한다.
    - 방화벽 차단 시에는 Ping으로 호스트 생존이 확인되었음에도 SYN에 무응답이다.
- SYN/ACK에 ACK 패킷을 전송함으로써 연결을 완료한다.
- 스캔하고자 하는 포트에 접속을 시도해 완전한 TCP 연결을 맺어 신뢰성 있는 결과를 얻는다.
- 단점(공격자 관점): 완전한 세션을 수립해 속도가 느리고 타겟 로그와 `netstat`에 공격자 IP가 그대로 남는다.
- 실행 결과
    ```
    ┌──(root㉿kali)-[~]
    └─# nmap -sT 192.168.10.20
    Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-10 20:54 -0500
    mass_dns: warning: Unable to open /etc/resolv.conf. Try using --system-dns or specify valid servers with --dns-servers: No such file or directory (2)
    mass_dns: warning: Unable to determine any DNS servers. Reverse DNS is disabled. Try using --system-dns or specify valid servers with --dns-servers
    Nmap scan report for 192.168.10.20
    Host is up (0.00090s latency).
    Not shown: 977 closed tcp ports (conn-refused)
    PORT     STATE SERVICE
    21/tcp   open  ftp
    22/tcp   open  ssh
    23/tcp   open  telnet
    25/tcp   open  smtp
    53/tcp   open  domain
    80/tcp   open  http
    111/tcp  open  rpcbind
    139/tcp  open  netbios-ssn
    445/tcp  open  microsoft-ds
    512/tcp  open  exec
    513/tcp  open  login
    514/tcp  open  shell
    1099/tcp open  rmiregistry
    1524/tcp open  ingreslock
    2049/tcp open  nfs
    2121/tcp open  ccproxy-ftp
    3306/tcp open  mysql
    5432/tcp open  postgresql
    5900/tcp open  vnc
    6000/tcp open  X11
    6667/tcp open  irc
    8009/tcp open  ajp13
    8180/tcp open  unknown
    MAC Address: 00:0C:29:EA:39:09 (VMware)

    Nmap done: 1 IP address (1 host up) scanned in 0.19 seconds
    ```
    - 실습망 대상별 스캔 결과: Metasploitable2(10.20)는 21·22·23·25·53·80·139·445·3306 등 23개 open, Windows Client(10.30)는 135·139·445·5357 4개 open, NIDS(10.100)는 0개 open.

##### TCP Full Open Scan 패킷 분석

공격에 대한 패턴을 찾는 것을 시그니처라고 한다.
![1796954170540](image/network_security/1796954170540.png)
1. 송신지 IP / 수신지 IP 확인<br>
    ![1796954415137](image/network_security/1796954415137.png)
    - 송신지 ip는 주로 192.168.10.10이다. 수신지 ip는 주로 192.168.10.20이다.
2. 송신지 Port / 수신지 Port 확인<br>
3. 공격 시그니처 확인. 패킷이 많을 때는 Statistics → Conversations(IPv4·TCP 탭)와 Statistics → Flow Graph(Flow type을 TCP Flows로 전환)를 먼저 확인한다.
    - 10 → 20: SYN을 보낸다.
    - 20 → 10: RST, ACK가 많이 왔다.
    - port scan은 4계층 공격이므로 tcp flow만 보면 된다.<br>
    ![1796955863843](image/network_security/1796955863843.png)
- 3WHS 2단계(열린 포트 응답) 추출 필터: `tcp.flags.ack == 1 && tcp.flags.syn == 1`<br>
    ![1796956416710](image/network_security/1796956416710.png)

![1797128263277](image/network_security/1797128263277.png)

##### OS 탐지 옵션(대문자 -O)

- `nmap -sT -O 192.168.10.20` → Linux 2.6.9 - 2.6.33 확인
- `nmap -sT -O 192.168.10.30` → Microsoft Windows 10 1709 - 22H2 확인
- 타겟 선정 시에는 단순히 열린 포트가 많은 대상이 아니라, 공격자가 보유한 공격 도구와 일치하는 서비스 포트가 열린 대상을 선정한다.

#### Stealth Scan (스텔스 스캔)

- **TCP 헤더를 조작**하여 특수한 패킷을 만들어 스캔 대상의 시스템에 보내어 그 응답으로 포트 활성화 여부를 알아내는 기법이다.
- TCP의 약점
    - 이상하게 헤더를 설정해서 보내면 열린 포트에 대해서 TCP는 답을 하지 않는다.
    - 닫힌 포트에 대해서는 이상한 헤더가 들어와도 대답을 친절하게 해준다.
- 3Way Handshaking 연결 기법을 이용한 것이 아니다.
- 세션을 성립하지 않고 공격 대상 시스템 포트 활성화 여부를 알아내기 때문에 공격 대상 시스템에 로그를 남기지 않는다.
    - 시스템 관리자는 어떤 IP를 가진 공격자가 시스템을 스캔했는지 확인할 수 없다.
- Stealth Scan 공통 원리(TCP의 약점 악용):
    - 3-Way Handshake 없이 비정상적인 TCP 플래그 패킷을 전송한다.
    - TCP는 열린 포트의 경우 세션 없는 비정상 패킷을 무시(무응답)하는 반면, 닫힌 포트는 비정상 패킷에도 친절하게 RST+ACK로 응답한다.
    - 따라서 RST+ACK가 오면 닫힘(Closed), 응답이 없으면 열림 또는 방화벽 차단으로 판단해 nmap 결과에 open|filtered(|는 OR 의미)로 표시된다.

##### TCP Half Open Scan

```
$ nmap -sS [대상IP]
```

- 열린 포트로부터 SYN+ACK를 받으면 마지막 ACK 대신 즉시 단독 RST를 보내 세션을 강제 종료(한쪽만 맺고 끊음)하여 타겟 로그를 남기지 않는다.
    - 세션에 대한 로그가 남는 TCP Full Open scan을 보완하기 위한 기법
    - 세션을 완전히 연결하지 않음
    - 로그를 남기지 않아 추적이 불가능하도록 하는 기법
- 닫힌 포트의 RST+ACK는 Full Open과 동일하므로, 공격자 → **서버 방향의 단독 RST 패킷**(`tcp.flags.reset==1 && tcp.flags.ack==0`, 23개 포착)이 Half Open Scan의 핵심 시그니처이다.
    - 공격대상으로부터 SYN/ACK 패킷을 받으면 공격자는 RST 패킷을 보내 연결을 끊음
        - TCP Half Open Scan에서는 RST를 많이 볼 수 있다.

![1797129572737](image/network_security/1797129572737.png)

**네트워크 Scanning 실습**

- TCP Half Open Scan 시그니처 찾기: 3WHS 이용한 Scan
    - 명령어: `nmap -sS 192.168.10.20`
    - RST 패킷이 많이 나오면 TCP Half Open Scan인지 의심해야 한다. RST/ACK가 나오면 TCP Full Open Scan 일수도 있다. 하나의 Source에서 다양한 포트로 rst를 보낸 것이 TCP Half Open Scan의 시그니처이다.
    - 디스플레이 필터: `tcp.flags.reset==1 && tcp.flags.ack==0`

##### FIN scan

```
$ nmap -sF [대상IP]
```

- TCP 헤더 내에서 FIN 플래그를 설정하여 공격 대상으로 메시지를 전송
- 포트가 열려 있는 경우 응답이 없음
- 세션 없이 종료 요청(FIN 단독) 전송. 필터: `tcp.flags.fin==1`

![1797129743197](image/network_security/1797129743197.png)

- **Target은 해당 포트가 Open 상태이면 Packet 무시**
- **Target은 닫힌 모든 포트에 대해 RST packet을 보냄**

| 스캔 결과 | 응답 패킷 상태 | 의미 |
| --- | --- | --- |
| Open \| Filtered | 응답 없음(No Response) | 포트가 열려 있거나, 방화벽이 패킷을 차단함 |
| Closed | RST 패킷 수신 | 포트가 확실히 닫혀 있음 |
| Filtered | ICMP 에러 수신 또는 응답 없음 | 방화벽(ACL 등)에 의해 통신이 차단됨 |

**네트워크 Scanning 실습**

- 명령어: `nmap -sF 192.168.10.20`
- 열린 포트이거나 차단정책(방화벽)으로 차단되어 있는 경우 응답을 받지 못할 수 있다.
```
PORT     STATE         SERVICE
21/tcp   open|filtered ftp
22/tcp   open|filtered ssh
```
- 하나의 Source에서 하나의 Destination에 여러 포트 번호를 바꿔가면서 보낼 때 FIN을 보냈다면 FIN port scan이다. SYN을 보냈다면 Full 또는 Half open scan이다.

##### Xmas scan

```
$ nmap -sX [대상IP]
```

- 데이터 전송 플래그(PSH·URG)와 세션 종료 플래그(FIN)를 동시에 1로 설정한 모순 패킷([FIN, PSH, URG])을 전송한다.

![1797129903257](image/network_security/1797129903257.png)

- **Target은 해당 포트가 Open 상태이면 Packet 무시**
    - 포트가 열려 있는 경우 응답이 없다.
- **Target은 닫힌 모든 포트에 대해 RST packet을 보냄**

**네트워크 Scanning 실습**

- 명령어: `nmap -sX 192.168.10.20`
- Q. 아래의 패킷 캡처 기록은 포트스캔인가, 그 이유?<br>
    ![1796965001068](image/network_security/1796965001068.png)<br>
    A. 단시간에 송신지 하나가 한 서버에게 포트 번호를 바꿔가면서 질의를 던지고 있다. 특히 이 공격은 XMas공격이다. 왜냐하면 플래그를 바꿔가며 보내고 있기 때문이다.

##### Null scan

```
$ nmap -sN [대상IP]
```

- TCP 헤더 내에 플래그 값을 설정하지 않은 패킷([], Flags: 0x000)을 전송한다. 정상 TCP 통신에서는 플래그가 최소 1개 이상 켜지므로 명백한 이상 패킷이다.

![1797129940881](image/network_security/1797129940881.png)

- **Target은 해당 포트가 Open 상태이면 Packet 무시**
- **Target은 닫힌 모든 포트에 대해 RST packet을 보냄**

**네트워크 Scanning 실습**

- 명령어: `nmap -sN 192.168.10.20`
- 단시간에 송신지 하나가 한 서버에게 포트 번호를 바꿔가면서 질의를 던지고 있다. 이 공격은 Null Scan이다. 플래그 부분에 아무것도 표시가 되지 않은 것이다. 그럼에도 불구하고 대답을 해준다는 것은 Null Scan을 의심해야 한다.

### TCP ACK Scan

```
$ nmap -sA [대상IP]
```

- 방화벽의 정책을 설계하는 데 사용
- 대상 포트가 열려 있는지 확인하는 용도보다는, 주로 방화벽의 필터링 규칙을 파악
    - 방화벽이 해당 패킷을 어떻게 처리하는가를 확인하기 위한 것
    - 보안 장비의 필터링 수행 여부 판별하기 위한 목적
- 방화벽이 상태 보존형(Stateful)인지 아닌지를 판별하기 위해 사용

![1797131232918](image/network_security/1797131232918.png)

| 응답 결과 | 판단 (Nmap 기준) | 의미 |
| --- | --- | --- |
| RST (Reset) | Unfiltered (비필터링) | 패킷이 방화벽을 통과해 대상 OS까지 도달함<br>OS는 세션을 맺은 적이 없으므로 ACK를 받았으므로 연결을 끊으라는 RST를 보냄<br>포트의 오픈 여부는 알 수 없음 |
| 응답 없음 (Drop) | Filtered (필터링) | 방화벽이 중간에서 패킷을 차단함. |
| ICMP 에러 | Filtered (필터링) | 방화벽이 명시적으로 패킷을 거부함 (Type 3, Code 13 등)<br>Type 3 : Destination Unreachable<br>Code 13 : Administratively Prohibited |

![1797131291311](image/network_security/1797131291311.png)

- **ACK 스캔은 포트가 Open인지 Closed인지 구분하지 못함**
- **둘 다 똑같이 RST를 보내기 때문**
- **오직 방화벽 통과 여부만 확인 가능**

### UDP Scan

```
$ nmap -sU [대상서버IP]
```

- UDP(User Datagram Protocol)는 단방향 통신이다. 
- UDP는 3-way handshake와 같은 절차가 없다.
- UDP 패킷을 전송 시 열려 있는 포트로부터 특정 UDP 응답값으로 수신한다.
- UDP는 자기가 문제가 있다는 것을 상대방에게 ICMP를 통해 알려준다.
    - 수신측의 포트가 닫혀 있는 경우 ICMP Port Unreachable 에러 메시지를 통해 포트 활성화 유무 확인
    - Destination unreachable<br>!![1796965507607](image/network_security/1796965507607.png)
        - kali(192.168.10.10)가 물어봤더니 192.168.10.20이 unreachable이라고 대답했다.
        - Type: 3 / Code: 3이다.
        - SourcePort는 44422이고, Destination Port는 18081포트이므로, 44422포트가 닫혀 있다고 192.168.10.10에게 알려주는 것이다.

![1797131551372](image/network_security/1797131551372.png)

## 2) Spoofing

Spoofing은 네트워크상에서 공격자가 자신의 신원(IP 주소, MAC 주소, 이메일 발신자 등)을 정상적인 사용자나 신뢰할 수 있는 시스템인 것처럼 **위조(위장)** 하는 무결성·인증 침해 기법이다. 실무에서는 스니핑(Sniffing; 도청 공격)을 하기 위해 이용하는 기술이다.

| 공격 유형 | 타겟 계층 | 식별 정보 | 공격기법 |
| --- | --- | --- | --- |
| ARP Spoofing | 2계층 | MAC 주소 | 공격자가 특정 IP의 MAC 주소가 자신의 것인 처럼 허위 ARP Reply 패킷을 전송 |
| IP Spoofing | 3계층 | IP 주소 | IP 인증 우회<br>- 특정 IP만 접속 가능한 서버에 침투 시 사용<br>패킷 헤더의 발신지 IP를 조작<br>공격자가 전송하는 패킷의 소스 IP 주소를 신뢰받는 호스트의 IP 주소로 변조하는 기법 |
| DNS Spoofing | 응용 계층 | 도메인/IP 매핑 | 사용자가 특정 도메인을 요청했을 때, 실제 DNS 서버보다 빨리 조작된 응답을 보내어 공격자의 서버로 접속하게 만듦 |
| 이메일 Spoofing | 응용 계층 | 이메일 헤더 | 이메일의 발신자 주소를 신뢰할 수 있는 사람이나 기관으로 위조하는 방식<br>발신자의 진위 여부를 강력하게 검증하지 않는다는 점을 악용 |

### ARP Spoofing

- 공격자가 특정 호스트의 MAC 주소를 자신의 MAC 주소로 위조한 ARP Reply 패킷을 만들어 희생자에게 지속적으로 전송
- 희생자의 ARP Cache에 특정 호스트의 MAC 정보가 공격자의 MAC 정보로 변경
- 희생자로부터 특정 호스트로 나가는 패킷을 공격자가 스니핑
- 공격자는 IP forward 기능으로 가로챈 패킷을 실제 게이트웨이로 다시 보내, 사용자들이 공격을 눈치채지 못하게 한다. 이를 ARP Redirect라고 한다.

### ARP Spoofing & Redirect

![1797131938855](image/network_security/1797131938855.png)

- ARP의 취약점(Request를 보낸 적이 없어도 Reply가 오면 수신지 IP 일치 시 송신지 정보를 ARP cache table에 등록·갱신)을 악용한다. ARP Spoofing의 최종 타겟은 피해자의 ARP 캐시 테이블이다.
- 공격자(Kali, 192.168.10.10)가 피해자(Client, 192.168.10.30)에게 ARP spoofing이라는 프로그램을 이용해서 위조된 ARP Reply(L2 수신지 MAC은 피해자 MAC 유니캐스트, ARP 송신지 IP는 게이트웨이 192.168.10.2 + 송신지 MAC은 공격자 MAC)를 지속적으로 전송한다.
    - PCA의 MAC address는 R1의 MAC address여야 하는데 공격자의 mac address가 들어갔다.
- 피해자가 외부망 통신 시 변조된 게이트웨이 MAC을 참조해 패킷을 보내면 스위치가 공격자에게 전달한다. 이때 공격자가 패킷을 차단하면 통신이 끊겨 발각되므로, 도청·변조 후 실제 게이트웨이로 다시 넘겨주는 Redirect 작업까지 함께 수행한다.
    - R1이 자신의 MAC 주소를 등록하기 전에 공격자가 계속 Reply를 보낸다.
-  공격자가 게이트웨이인 것처럼 위장해서 ARP table에 자신의 주소를 채워 넣는 것을 ARP Spoofing이라고 한다.    
- 공격자는 도청을 위해 ARP Spoofing을 사용했다. 이를 위해 ARP cache table에 잘못된 정보를 넣어 둔 것이다.

#### ARP Spoofing 실습

수신지 MAC address를 속일 때 ARP Spoofing Attack를 사용하고 수신지 ip address를 속일 때 DNS Spoofing을 사용한다. 

1. Client에서 kali IP주소, MAC address 확인
    ```
    ┌──(kali㉿kali)-[~]
    └─$ ifconfig
    eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
            inet 192.168.10.10  netmask 255.255.255.0  broadcast 192.168.10.255
            ether 00:0c:29:b1:59:69  txqueuelen 1000  (Ethernet)
    ```
    - ether: ethernet mac address
    - 작업할 때 관리자에서 작업해야 한다.
2. 공격 전 Client에서 `ping 192.168.10.10`, `ping 192.168.10.2` 실행 후 `arp -a` 확인 → 게이트웨이(10.2: 00-50-56-ec-50-69)와 Kali(10.10: 00-0c-29-19-99-b1)의 MAC이 서로 다름을 확인.
    - 공격 전 (`192.168.10.30`의 ARP Cache Table)
        ```
        C:\Users\Ikjun>arp -a

        인터페이스: 192.168.10.30 --- 0x3
        인터넷 주소           물리적 주소           유형
        192.168.10.2          00-50-56-f5-fc-71     동적
        192.168.10.10         00-0c-29-b1-59-69     동적
        192.168.10.100        00-0c-29-db-b2-f1     동적
        192.168.10.255        ff-ff-ff-ff-ff-ff     정적
        224.0.0.22            01-00-5e-00-00-16     정적
        224.0.0.251           01-00-5e-00-00-fb     정적
        224.0.0.252           01-00-5e-00-00-fc     정적
        239.255.255.250       01-00-5e-7f-ff-fa     정적
        ```
3. Kali(root 권한)에서 Wireshark(eth0) 캡처 시작 후 공격 실행: <br>`arpspoof -i eth0 -t 192.168.10.30 192.168.10.2` <br>(-i eth0: 내 인터페이스 MAC 전달, -t 192.168.10.30: 타겟 IP, 192.168.10.2: 위장할 대상 IP)
    - 공격자(kali) `ifconfig`: `eth0` inet `192.168.10.10`, ether `00:0c:29:bc:ad:00`
4. 공격 후 Client `arp -a` 재확인 → 192.168.10.2와 192.168.10.10이 모두 Kali MAC(00-0c-29-19-99-b1)으로 동일하게 변조됨을 확인.
    - 공격 후 (`192.168.10.2`의 MAC이 공격자 MAC `00-0c-29-bc-ad-00`으로 바뀐다)
        ```
        C:\Users\Ikjun>arp -a

        인터페이스: 192.168.10.30 --- 0x3
        인터넷 주소           물리적 주소           유형
        192.168.10.2          00-0c-29-b1-59-69     동적
        192.168.10.10         00-0c-29-b1-59-69     동적
        192.168.10.100        00-0c-29-db-b2-f1     동적
        192.168.10.255        ff-ff-ff-ff-ff-ff     정적
        224.0.0.22            01-00-5e-00-00-16     정적
        224.0.0.251           01-00-5e-00-00-fb     정적
        224.0.0.252           01-00-5e-00-00-fc     정적
        239.255.255.250       01-00-5e-7f-ff-fa     정적
        ```
    - `ctrl + z` 눌러서 종료할 수 있다.

**보안관제·시험 출제 핵심 포인트**
- Q. 아래의 공격은 성공했나 안 했나?<br>
    ![1796969927590](image/network_security/1796969927590.png)<br>
    A. 공격 성공했다. `arp -a`에서 서로 다른 IP(게이트웨이와 공격자)가 동일한 MAC 주소를 가리키면 ARP Spoofing 성공으로 판별한다.

- Q. 왜 공격자(kali)가 계속 ARP Reply를 보내는 것인가?<br>
    ![1796971226065](image/network_security/1796971226065.png)
    A. ARP cache는 휘발성이므로 일정 시간이 지나면 만료되어 사라진다. 또 진짜 게이트웨이도 주기적으로 자기 실제 MAC 주소를 알리는 ARP Reply를 보낸다. 그래서 ARP Reply를 한 번만 보내면, cache가 만료되거나 정상 ARP Reply로 덮어지면서 피해자의 cache가 원래 MAC 주소로 되돌아가 공격이 풀린다. 위조 상태를 유지하려면 cache가 되돌아가기 전에  Aging Time을 계속 연장해 변조 상태를 유지하기 위해 공격자가 약 2초 간격으로 ARP Reply를 계속 난사한다. 그래서 arpspoof 명령이 끝나지 않고 계속 실행되는 것이다. Wireshark에서는 Request 없이 ARP Reply가 반복 송출되며 duplicate use of 192.168.10.2 detected 경고가 표시된다.

### IP Spoofing

- IP Spoofing(3계층)은 공격자가 패킷의 송신지 IP 주소를 신뢰할 수 있는 정상 호스트(또는 타인)의 IP 주소로 위조해 시스템의 접근 통제를 우회하거나 공격자의 신원을 숨기는 공격이다. -  Trust 관계
    - 예컨대 사내망 동일 대역 PC와 서버 간 IP 기반 신뢰관계(Trust)가 설정된 경우, 정상 PC를 다운시킨 뒤 공격자가 그 IP로 위조해 무단 접속할 수 있다. 
        - Trust 관계: 같은 대역대(회사망)는 별도로 id, pw를 물어보지 않고 작업을 하는 관계를 맺는다.
    - 대응책은 IP 기반 인증(Trust 관계)을 사용하지 않는 것이다.
- 이메일 Spoofing(응용 계층): 발신자 진위를 검증하지 않는 취약점을 악용해 공공기관(국세청 등)으로 발신자 헤더를 사칭·변조해 발송하는 공격이다.
- 공격자의 ip가 192.168.3.10이면 1.20인 것처럼 ip를 위장해서 접속하는 것을 ip spoofing이라고 한다. 보통 송신지 ip주소를 속인다.

![1797137190586](image/network_security/1797137190586.png)

### DNS Spoofing

- DNS Spoofing 원리: 문자 주소(도메인)에 대해 위조된 IP를 응답하는 공격이다. 
    -DNS 질의와 응답 과정에 공격자가 개입하여, 위조된 IP 주소를 전달함으로써 실제 목적지가 아닌 다른 곳으로 패킷을 전달 시키는 공격
- DNS Spoofing 공격 지점: DNS 캐시, `C:\Windows\System32\drivers\etc\hosts.txt` 파일, DNS 서버
- DNS Spoofing 공격 방법
    - LAN 구간에서 위조된 IP 주소를 DNS reply를 전달
    - DNS 서버의 캐시 정보를 오염시켜 잘못된 DNS reply를 전달
        - LAN 구간에서는 실제 DNS 서버보다 동일 LAN의 공격자가 더 빠르게 위조 DNS Response 패킷을 보내면 클라이언트가 먼저 도착한 DNS Response을 채택하고 뒤늦은 정상 DNS Response은 폐기(Drop)한다(시간차 공격).
        - client가 www.test.com의 ip주소가 뭐냐고 query를 DNS 서버로 날렸을 때 공격자도 알게 된다. DNS 서버와 공격자 둘 다 응답을 해주려고 한다. 클라이언트는 먼저 대답하는 사람의 말을 들으려고 한다. 그래서 공격자가 먼저 알려주는 공격을 할 수 있다. 

![1797137514481](image/network_security/1797137514481.png)

#### DNS Spoofing 실습

- DNS Table 생성
    ```
    # cd /
    # vi dns 또는 nano /dns
    192.168.10.10 www.naver.com
    :wq!
    # cat /dns로 확인
    ```
    - DNS DB에 저장하는 것과 유사하다.
- DNS Spoofing 수행
    ```
    # dnsspoof -f /dns
    ```
    - `/dns`: DNS table 파일이름

- 실습환경에서 gateway가 DNS서버이다.
- 동일 LAN에서 클라이언트의 DNS 질의를 Kali로 유도하기 위해 ARP Spoofing 공격을 병행해야 한다.
1. 공격 전 Client에서 `nslookup www.naver.com`으로 정상 네이버 IP 응답 확인.<br>
    ![1796972695153](image/network_security/1796972695153.png)<br>
    ![1796972725886](image/network_security/1796972725886.png)<br>
    ![1796972773519](image/network_security/1796972773519.png)
2. Kali 터미널 1에서 ARP Spoofing 유지(여기서는 192.168.10.2가 DNS 서버 역할): `arpspoof -i eth0 -t 192.168.10.30 192.168.10.2`
3. Kali 터미널 2(root 권한)에서 최상위 경로에 위조 DNS 테이블 파일 `/dns` 생성: `nano /dns` 실행 후 `192.168.10.10 www.naver.com` 입력(Ctrl+O 저장, Ctrl+X 종료, `cat /dns`로 확인).
4. DNS Spoofing 실행: `dnsspoof -f /dns` (udp dst port 53 대기 상태로 전환)
5. Client 검증: `ping www.naver.com` → 192.168.10.10 응답(TTL=64), `ipconfig /displaydns` 및 `nslookup www.naver.com`에서 www.naver.com이 192.168.10.10으로 반환되는 것을 확인한다.
    - 문자주소에 대해 잘못된 데이터를 준다. 이런 것을 DNS Spoofing이라고 한다.
    - `ctrl + z` 눌러서 종료할 수 있다.

#### Web Spoofing

- DNS Spoofing 성공 시 위조된 사이트로의 이동을 유도한다.
- 정상적인 웹 서비스에 접근하는 것을 차단한다.
- DNS 서버의 캐시 정보를 조작하여 사용자를 가짜 사이트로 유도하는 공격이다.

![1797149268357](image/network_security/1797149268357.png)

### Pharming Attack

- 피싱(Phishing)+ 조작(Farming)의 합성어
- 정상 사이트에 접속하더라도 가짜 사이트로 접속을 유도하여 금융거래정보를 빼낸 후 금전적인 피해를 입히는 사기 수법
- 피싱(Phishing) vs 파밍(Pharming):
    - 피싱: 낚시(Fish)처럼 유사 철자 링크(예: naver 대신 never) 클릭을 유도해 사용자 부주의를 노리는 공격(문자 기반은 스미싱)이다. 사용자가 주의하면 예방 가능하다.
    - 파밍: 사용자가 브라우저에 정상 URL을 정확히 입력했음에도 DNS·ARP 스푸핑 등으로 위조 사이트로 이동시켜 정보를 탈취하는 공격이다.

![1797149549685](image/network_security/1797149549685.png)

- Q. 네트워크 공격을 당하는 이유?<br>
A. 사용자는 문자 주소(도메인)만 인지하지만 실제 통신은 IP·MAC 주소로 이루어진다. 실제 데이터 전송할 때는 ip나 mac address가 필요하기 때문에 이를 조작하여 공격하는 것이다. 사용자가 알고 있는 주소와 실제 데이터 전송에 필요한 주소 간 갭(Gap)을 메우는 DNS와 ARP의 취약점을 악용해 주소를 위조하는 것이 네트워크 공격의 핵심이다.

#### Social-Engineer Toolkit (SET; 사회공학적 공격 기법) 

**사회공학적 사이트 복제 체험**
- 현재는 HTTPS/SSL 인증서와 브라우저 보안 강화로 단순 파밍에는 한계가 있어 겉화면 복제만 체험한다.
- Kali(root 권한)에서 `setoolkit` 실행 → 1) Social-Engineering Attacks → 2) Website Attack Vectors → 3) Credential Harvester Attack Method → 2) Site Cloner → POST back IP는 기본값(192.168.10.10) Enter → 복제 URL에 http://www.google.com 입력(포트 80 대기).
- Windows 브라우저에서 http://192.168.10.10 접속 시 주소창은 Kali IP이지만 Google 메인 화면이 그대로 출력되고 Kali 터미널에 접속 로그가 기록된다.

## 3) Sniffing

Sniffing은 네트워크상에서 오가는 데이터 패킷을 가로채 그 안의 내용(ID/PW·금융 정보·기밀 문서 등)을 엿보는 수동적 도청 공격 기법이다.

### 1. 스위치 재밍 (Switch Jamming)

- 스위치를 허브화(Hub)시켜 모든 트래픽을 플러딩(Flooding)하는 스위치 장비의 취약점을 이용한 공격이다.
- 스위치의 MAC 주소 테이블을 가짜 MAC 주소로 가득 채워(버퍼 오버플로우) 플러딩 방식으로 데이터를 전달시켜 도청하는 방식이다.
    - 스위치의 MAC 주소 테이블(MAT)은 캐시 메모리 특성(휘발성, Aging Time, 용량 한계 초과 시 가장 오래된 항목부터 삭제·덮어쓰기)을 가진다.
    - 공격자가 MAC 주소 생성기로 가짜 MAC 패킷을 대량 전송해 MAT를 가득 채우면 기존 정상 단말의 매핑 정보가 유실되어, 스위치가 정상 통신 패킷도 모든 포트로 플러딩하게 되며 공격자가 이를 도청한다.
    - mac address가 없는 것처럼 해서 forward 방식으로 전송하지 못하고 데이터를 flooding 방식으로 전달하게 하는 것이다.
- 대응 방안: 스위치에서 대응해야 한다.

**① MAC 주소 테이블 채우기 (공격자가 가짜 MAC을 플러딩)**

![1797163491786](image/network_security/1797163491786.png)

- Attacker(Mac C)가 Port 3으로 가짜 MAC(`X`, `Y`, ...)을 계속 보내 MAC 주소 테이블을 가득 채운다(버퍼 오버플로우).

**② 플러딩으로 도청 (스위치가 허브처럼 동작)**

![1797163606377](image/network_security/1797163606377.png)

- 테이블이 가득 차면 스위치는 목적지를 못 찾아, A → B 프레임을 Port 2(Mac B)뿐 아니라 Port 3(Attacker)으로도 플러딩한다. → Attacker가 도청한다.

### 2. ARP Spoofing(ARP Redirect)

- LAN 상에서 공격자가 자신의 MAC 주소를 다른 정상 기기(게이트웨이 공유기나 피해자 PC)의 MAC 주소인 것처럼 속여, 네트워크 트래픽을 자신에게로 가로채는 공격
    - MAC 주소 기반이므로 같은 LAN 구간에서만 가능하다.
- 클라이언트와 서버 양측의 ARP 캐시 테이블을 모두 공격자 MAC으로 변조해 유니캐스트 트래픽을 공격자에게 집중시킨 뒤, 도청 후 정상 목적지로 Redirect한다.

![1797163921860](image/network_security/1797163921860.png)

![1797163904485](image/network_security/1797163904485.png)

### 3. ICMP Redirect(ICMP Type 5, Code 0~3)

- ICMP Type 5: 라우터가 호스트에게 더 효율적인 최적의 경로를 알려주기 위해 보내는 제어 메시지
- 공격자가 ICMP Redirect 메시지를 위조해 피해자의 공격대상 라우팅 테이블을 변조하고 트래픽을 가로채는 기법이다.

![1797164058144](image/network_security/1797164058144.png)

- 정상 동작: 사내망에 게이트웨이 라우터가 2대 이상(라우터 A·B) 있을 때 호스트가 비효율적인 라우터 A로 패킷을 보내면, 라우터 A가 패킷을 라우터 B로 전달해 주면서 동시에 호스트에게 ICMP Type 5(Redirect) 메시지를 보내 다음부터는 최적 경로인 라우터 B를 경유하도록 안내한다.

![1797164437296](image/network_security/1797164437296.png)

- 공격 악용: 공격자가 게이트웨이로 위장해 피해자에게 가짜 ICMP Type 5 패킷을 전송한다. 이로 인해 피해자가 공격자를 라우터로 인식해 외부망 트래픽을 모두 공격자에게 보내고 공격자가 실제 라우터로 Relay하며 도청한다.
- 대응 방안: 라우터뿐 아니라 PC 자체에서도 ICMP Redirect 메시지를 수신하지 않도록 비활성화 설정하여 방어해야 한다.

### 4. Port Mirroring 악용

**스위치 환경 스니핑 시험 핵심 포인트**

스위치 환경에서 관제 범위(Visibility Window)를 넓히는 3가지 방법 중 포트 미러링(Cisco SPAN: `monitor session 1 source interface Fa0/7` → `monitor session 1 destination interface Fa0/8`, 확인 `show monitor session 1`)을 공격자가 스위치에 악용 설정하면 타겟 포트의 모든 송·수신 패킷을 자신에게 복제해 도청할 수 있다. (단, 스위치 담당자가 사전 보안 설정을 해두면 스위치 대상 공격은 방어 가능하다.)

## 4) Session Hijacking

- 사용자와 서버 간에 이미 인증이 완료되어 활성화된 '세션(연결 상태)'을 공격자가 가로채, 아이디나 비밀번호 없이 정상 사용자인 것처럼 행세하며 권한을 탈취하는 공격이다. 계층에 따라 가로채는 대상이 다르다.

- 5계층(세션 계층) 세션 하이재킹: ID/PW 인증 후 발급된 인증값(쿠키 ID, Session ID - 최근에는 주로 Session ID)을 가로채는 공격이다.
- 4계층(전송 계층) TCP Session Hijacking: 3-Way Handshake로 수립된 연결에서 최초 생성·추적되는 시퀀스 번호(SN, Sequence Number)를 스니핑한 뒤 클라이언트 IP로 스푸핑하여 RST로 기존 세션을 끊고 새 연결을 이어받아 ID/PW 없이 명령을 실행하는 공격이다.
    - 이 수업은 네트워크 보안 과목이므로 4계층에서 공격(TCP Session Hijacking)을 할 것이다.
- 주요 피해 사례
    1. 무단 계정 접근: 공격자가 비밀번호를 모르더라도 피해자의 로그인된 세션을 그대로 이용해 개인정보를 열람하거나 계정을 탈취한다.
    2. 금전적 피해: 인터넷 뱅킹 세션이 탈취될 경우 무단 송금이나 결제가 발생한다.
    3. 시스템 장악: 관리자(Admin)의 원격 접속(Telnet 등)이나 관리자 페이지 세션이 하이재킹 되면 서버 전체의 제어권을 빼앗긴다.

### TCP Session Hijacking

![1797165579806](image/network_security/1797165579806.png)

**TCP Session Hijacking 4단계 메커니즘**

1. 정상 연결(Established): 클라이언트와 서버 간 TCP 세션을 수립한다.
2. 스니핑(감청): 공격자가 중간에서 클라이언트·서버 IP, 송·수신 포트 번호, 현재 시퀀스 번호(SN)를 확보한다.
    - 서버의 어떤 세션(프로세스)을 끊을 것인지 지정하기 위해 필요하다.
    - 세션을 끊을 때 RST 패킷을 전송한다.
3. 서버 연결 끊기(RST): 공격자가 IP 스푸핑으로 클라이언트 IP를 위장하고, 가로챈 정확한 SN을 담아 서버에 RST 패킷을 보내 기존 세션을 끊는다.
    - 서버가 다음에 받을 것으로 기대하는 정확한 순서 번호가 일치해야만 서버가 해당 RST 패킷을 신뢰하고 연결을 종료한다.
    - IP와 포트 번호만 맞춰서 RST 패킷을 보내더라도, 시퀀스 번호가 현재 진행 중인 대화의 순서와 다르면 서버는 이를 이전의 잘못된 패킷이나 공격으로 간주하고 무시(폐기)하므로 정확한 SN이 필수다.
4. 새 세션 연결 및 명령 주입: 클라이언트 IP로 위장한 공격자가 서버와 세션을 이어받아 ID/PW 재인증 없이 임의 명령을 수행한다.

![1797166984637](image/network_security/1797166984637.png)

#### Telnet 평문 스니핑 확인 실습

- 허브 망 환경에서 Kali Wireshark(eth0, 디스플레이 필터 `telnet`) 캡처를 켠 뒤, Windows Client의 Xshell(또는 PuTTY)로 Metasploitable2(192.168.10.20, 프로토콜 TELNET, 포트 23)에 접속해 msfadmin / msfadmin 로그인 및 `sudo su - root`를 수행한다.
    - client와 meta사이에 session을 맺어서 작업하는 것을 kali가 session을 끊고, kali가 10.10인 것처럼 meta와 작업하려고 한다. 
    1. metasploitable로 가서 관리자 계정으로 로그인
        - `sudo su - root`
    2. kali > wireshart만 켜놓기(패킷 수집x)
    3. client > xshell > 개인 및 교육 용도로 무료 사용 > xshell 설치 또는 putty
    4. 새로운 세션 등록<br>
        ![1796986965293](image/network_security/1796986965293.png)<br>
        ![1796986987651](image/network_security/1796986987651.png)
    - client에서 metasploitable를 접속한 것이다.
    ![1796987227594](image/network_security/1796987227594.png)
    - 20과 30사이의 통신을 보는 것이다.
    ![1796987308070](image/network_security/1796987308070.png)
    - meta가 client에게 접속할 때 보여주는 화면
    - metasploitable login이라는 표시가 있다.
    ![1796987372461](image/network_security/1796987372461.png)
    ![1796987387298](image/network_security/1796987387298.png)
- Kali Wireshark에 로그인 배너, 입력한 ID(1바이트씩 전송), 평문 비밀번호(msfadmin)가 그대로 노출되므로 실무에서 Telnet은 절대 사용하면 안 된다.

#### session hijacking 공격 실습

**shijack 도구 실행 절차**

1. 강사님 GitHub에서 `shijack.tar` 다운로드 및 압축 해제 → root 권한으로 압축 해제 폴더 이동(`cd /home/kali/Downloads/shijack`).<br>
    ![1796977254833](image/network_security/1796977254833.png)
2. Wireshark에서 Client(192.168.10.30) → Server(192.168.10.20) Telnet 패킷의 Source Port를 확인한다. Telnet 재접속 때마다 클라이언트 송신지 포트가 바뀌므로 반드시 다시 확인해야 한다.<br>
    ![1796987713036](image/network_security/1796987713036.png)
    - Client IP: 192.168.10.30 / Port: 53688
    - Server IP: 192.168.10.20 / Port: 23
3. 실행 문법 및 시연 명령어: `./shijack-lnx eth0 192.168.10.30 57897 192.168.10.20 23`
    - ./shijack-lnx 인터페이스명 송신지IP 송신지Port 수신지IP 수신지 Port
    - ./shijack-lnx eth0 송신지IP 송신지Port 수신지IP 수신지 Port<br>
    ![1796987853385](image/network_security/1796987853385.png)
    - 원래는 SEQ 받고 mkdir을 해야 한다.
4. 시퀀스 번호 탈취 성공 시 터미널에 Got packet! SEQ = 0x... ACK = 0x... 및 Starting hijack session 문구가 출력되며, 이후 입력하는 명령(`mkdir /openeasy`, `mkdir /SKS` 등)이 ID/PW 없이 Metasploitable2로 주입된다. 동시에 피해자 Xshell은 SOCKET ERROR 10053으로 세션이 강제 종료된다(종료는 Ctrl+C).
    - 작업할 때 알았던 Session ID를 통해 client와 meta가 하던 작업을 이어서 할 수 있다.

#### 보안관제 핵심 탐지 포인트(L2 송신지 MAC 대조)

세션 하이재킹이 성공하면 피해자 Xshell 연결은 끊겨 있는데도 Wireshark에는 192.168.10.30 → 192.168.10.20 Telnet 패킷이 계속 증가한다. 공격자가 IP 스푸핑으로 Source IP를 정상 클라이언트(192.168.10.30)로 위장했기 때문이다.

- 실제 공격자 식별 방법: kali가 명령어를 보냈는지 client가 명령어를 보냈는지 IP로 진위를 가릴 수 없을 때는 반드시 2계층 Ethernet II 헤더의 송신지 MAC 주소(Source MAC)를 확인해야 한다. IP는 위장을 했어도 MAC address는 위장하지 못한다.
- 패킷 대조 검증: IPv4 Source Address는 위장된 클라이언트 IP(192.168.10.30)로 표시되지만, 공격자가 MAC 주소까지 위장하지는 못했으므로 Ethernet II Source MAC에는 정상 클라이언트 MAC(00:0c:29:f7:10:b3)이 아닌 Kali의 실제 MAC 주소(00:0c:29:19:99:b1)가 그대로 기록된다.

## 5) MITM(Man-In-The Middle)

- 네트워크로 통신하는 두 당사자(예: 사용자와 웹사이트 서버) 사이에 공격자가 끼어들어 오가는 데이터를 실시간으로 도청하거나 변조하는 공격
- SSL vs SSH 구분
    - SSL/HTTPS(인증서 기반 암호화 기술): 공개키와 해시 함수를 모두 포함해 **기밀성·무결성·신뢰성**을 통합 검증하므로 전자상거래·결제 등에 사용한다.
    - SSH(키 기반 암호화 기술): **기밀성** 검증에 초점을 맞추며 가벼워 Telnet 대체 원격 접속에 사용한다.SSH는 키 기반 (SHTTP = HTTP + SSH)이다.
- 공격 종류
    - SSH MITM: 암호화 키(공개키)를 가로채는 공격(클라이언트 공개키 요청 시 공격자가 중간에서 가로채 복호화 후 재암호화 전달).
    - SSL MITM: 인증서를 가로채는 공격으로, 중간에 별도 SSL 세션을 생성해 도청하는 SSL Sniffing과 HTTPS를 평문 HTTP로 낮춰 전달하는 SSL Strip이 있다.
        - 예: SSL Sniffing, SSL Strip

| Sniffing | MITM |
| --- | --- |
| 비암호화(평문) 채널에서의 가로채기(`http_google.pcapng`에서는 GET 요청과 Cookie가 평문 그대로 노출). | 암호화 채널에서의 고도화된 가로채기(`facebook_login.pcap`의 HTTPS 443 트래픽은 Encrypted Application Data로 암호화되어 단순 스니핑 불가). |
| - MAC주소와 IP주소 변조 공격사용 | - Spoofing을 통해 패킷을 가로챔<br>- 가로챈 패킷 내용 변조 후 재전송 |

### SSH MITM(공개키 가로채기)

![1797211019893](image/network_security/1797211019893.png)

- 클라이언트가 서버에 SSH 접속을 요청 시 공격자는 SSH 서버인 것처럼 위장하여 자신의 공개키를 클라이언트에서 전달하고, 서버에게는 자신이 클라이언트인 것처럼 공개키를 요청

![1797211041550](image/network_security/1797211041550.png)

- 암호화 키를 가로채는 공격
    - 키는 기밀성 검증에만 초점을 맞췄다.
    - 키 기반은 보안에 취약하다.
    - Telnet에는 SSH를 같이 쓴다.

### SSL Sniffing(SSL MITM)

![1797211066308](image/network_security/1797211066308.png)

- 공격자는 임의의 인증서를 생성한 뒤 클라이언트에게 보내 별도의 SSL 세션을 생성하고, 이를 중간에 스니핑

### SSL Strip(SSL MITM)

![1797211086183](image/network_security/1797211086183.png)

- 공격자는 클라이언트와 서버 간의 모든 암호화된 HTTPS 데이터를 HTTP로 변조하여 클라이언트에게 전달
- 인증서를 가로채는 공격
    - 인증서에는 공개키와 해시함수가 들어있어서 기밀성, 무결성, 신뢰성을 검증할 수 있다. 

## 6) Evil Twin(이블트윈)

- 공격자가 카페, 공항 등의 정상적인 공용 Wi-Fi와 동일한 이름(SSID)을 가진 가짜 무선 액세스 포인트(AP; 공유기)를 개설하여, 사용자를 속여 접속하게 만든 뒤 모든 통신 데이터를 가로채고 정상 AP로 Relay하는 무선 네트워크 중간자 공격(MITM)
- Spoofing(정상 AP로 위조)과 MITM(감청·변조)이 결합된 대표적인 **무선** 해킹 기법
- 유선에서 공격자가 게이트웨이로 위장한다면, 무선에서는 AP로 위장하는 구조이다.

## 7) 서비스 거부 공격(DoS, Denial of Service)

- 공격 대상의 자원을 고의적으로 고갈시켜, 정상적인 사용자가 서비스를 이용하지 못하게 만드는 공격(가용성 파괴 공격)
- 서버 다운 시 고객인 클라이언트도 함께 피해 발생
- 공격 목적
    - 금전요구
    - 개인적 원한
    - 경쟁상에 의한 공격/청부
    - 핵티비즘: 사회·정치적 주장 표출

### DoS (Denial of Service, 서비스 거부 공격)

- 특정 공격 PC 또는 서버 1대에서 공격 대상 서버 1대로 과도한 트래픽 또는 패킷을 전송하는 1:1 형태
- 1:1 형태의 한계: 공격자 1대 → 서버 1대 구조는 서버 측이 CPU·RAM·대역폭을 증설하자 다운 효과가 떨어졌다.

![1797211117095](image/network_security/1797211117095.png)

### DDoS (Distributed Denial of Service, 분산서비스거부공격)

- 서버와 차단 장비의 성능이 높아짐에 따라 DoS와 같은 1:1 공격은 더 큰 효과를 낼 수 없게 되었다.
- 서버 성능 향상에 맞서 공격을 N:1로 분산·확장한 공격이다.
    - 공격자가 여러 명이라서 공격을 당할 수 밖에 없다.
- 악성코드에 감염된 여러 대의 좀비들을 이용하여 동시에 공격하므로 N:1 형태를 띤다.

![1797211139598](image/network_security/1797211139598.png)

![1797211155496](image/network_security/1797211155496.png)

- 계층 구조: 공격자(Attacker) → 마스터(Master / C&C 서버: 시점이 다른 감염 PC의 악성코드를 주기적 업데이트하고 공격 당일 일제 명령 하달) → 에이전트(Agent: 좀비 PC에 감염된 악성코드, 다수의 좀비 PC가 형성한 망이 봇넷) → 공격 대상. 공격자가 C&C 뒤에 숨어 추적이 어렵다.

### 2011년 3월 4일 DDoS

![1797214086289](image/network_security/1797214086289.png)

- 2011년 3·4 DDoS: P2P 인기 영상 파일에 악성코드를 삽입해 유포, 감염 좀비 PC 10만여 대와 70개국 746대 공격명령서버를 동원해 주요 사이트 40개를 동시 공격. 특히 주요 DNS 서버를 공격하면 실제 웹서버가 살아있어도 사용자가 인터넷 전체가 마비된 것처럼 느끼는 심리전·교란 효과가 발생한다.

### 2026년 DDoS 공격 사례

| 시기 | 공격 대상 | 공격 배후 및 조직 | 주요 특징 및 기술적 수법 |
| --- | --- | --- | --- |
| 2월 | 주요 방산 기업 및 금융사<br>(방위사업청, HD현대, 다산, 풍산, 신한은행, 하나금융그룹 등) | 친무슬림 핵티비스트 그룹 '리퍼섹(RipperSec)' | 정치적 목적 공격, "이스라엘과 무기 거래 중단" 메시지 유포 |
| 상반기 | 국가 안보 및 무역 기관<br>(육군 특수전사령부, 부산지역관세) | 미식별 핵티비스트 및 다크웹 위협 그룹 | - 대규모 좀비 PC를 동원한 봇넷 공격<br>- 국가 행정망 및 군 주요 인프라 마비시도 |
| 10월 | **국내 금융권 연쇄 타격**<br>**(KB국민은행, 시중은행, 저축은행, 캐피털사 등)** | 중국계 대형 디도스 대행 조직 '갓넷(GodNet)' 및 '비타스(VITAS)' | **- 서비스형 디도스 결제 이용**<br>- 생성형 AI 기술을 결합한 고도화된 타격<br>**- 디도스 후 내부 개인정보유출연계** |
| 10월 | 주요 행정 및 정부 기관<br>(대한민국 국세청, 조세심판원, KISA 등) | 국외 서버 경유 해킹 그룹 | - DNS·CLDAP 대규모 프로토콜 반사 증폭 수법 |

### DDoS 공격 유형 변화

- AI 결합 및 빌드 속도 단축
    - 공격자들이 생성형 AI를 취약점 탐색과 자동화 스크립트 작성에 도입하면서 초단기 기습 공격이 대폭 늘어났다
- 연막 작전(Smokescreen) 악용
    - 단순히 사이트를 다운시키는 것에 그치지 않고, 보안팀의 시선을 디도스 방어에 묶어둔 사이 오픈소스 공급망 침투 및 API 키 탈취를 자행한다.

### 서비스 거부 공격 유형

DoS 공격은 질의응답 구조(특히 질문을 받으면 반드시 응답해야 하는 TCP 등)의 취약점을 악용하며, 네트워크 대역폭 고갈(ICMP Flood·UDP Flood)과 서버 자원 고갈(Ping of Death·SYN Flood·Teardrop·HTTP GET Flood·Slowloris·CC Attack·Hulk DoS)로 나뉜다.

| 구분 | 내용 |
| --- | --- |
| 네트워크 대역폭 고갈 | 네트워크 통로 자체를 막아버리는 공격방식<br>ICMP Flood (Smurf Attack), UDP Flood |
| 서버 자원 고갈 | 서버의 커넥션 정보나 CPU/메모리 처리 능력을 소모 시킴<br>Ping of Death, SYN Flood, Teardrop |
| 서버 자원 고갈 | 웹 서버나 DB 같은 특정 애플리케이션의 로직을 공략<br>HTTP GET Flood<br>Slowloris (Slow HTTP Header Dos)<br>Cache Control(CC) Attack<br>Hulk DoS |

### TCP SYN Flooding Attack


- Kali 실습 명령어(root 권한 전환 `sudo su - root`, Wireshark eth0 캡처):
    - `hping3 --rand-source 192.168.10.20 -p 80 -S --flood`
    - 옵션 의미: --rand-source(가짜 송신지 IP 랜덤 생성), -p 80(목적지 포트 80), -S(SYN=1), --flood(최대 속도 대량 발송).
    - 주의사항: --flood를 길게 실행하면 공격자 VM이 먼저 다운될 수 있으므로 시그니처만 확인하고 즉시 Ctrl+C로 중단해야 한다.
- Wireshark 시그니처 분석(SYN Flooding vs TCP Port Scan 비교):
    | 비교 항목 | TCP Port Scan | TCP SYN Flooding |
    | --- | --- | --- |
    | 송신지 IP (Source IP) | 공격자의 실제 존재하는 IP 그대로 노출 | --rand-source로 존재하지 않는 가짜 IP 랜덤 위조 |
    | 목적지 포트 (Dest Port) | 1, 2, ... 등 목적지 포트 번호를 계속 변경 | 특정 서비스 포트(예: 80번) 하나만 집중 요청 |
    | 후속 패킷 시그니처 | 열린 포트에서 3WHS 완료(또는 단독 RST) | 서버의 SYN/ACK 이후 ACK 미도착, 붉은 RST 대량 발생 |
    
- 원리: TCP 3-Way Handshake 취약점을 악용해 송신지 IP를 존재하지 않는 가짜 IP로 위조해 SYN을 대량 발송한다. 타겟 서버는 존재하지 않는 클라이언트를 위해 시퀀스 번호와 백로그(backlog) 큐 리소스를 점유한 채 돌아오지 않을 ACK를 대기하다 과부하로 다운된다.
- 서비스를 제공하는 시스템은 수용할 수 있는 수가 제한
    - 한정되어 있는 연결을 모두 사용하여 다른 사람이 사용하지 못하게 하는 공격
- SYN Flooding 공격을 이용하여 Web Server의 HTTP 서비스를 지연 또는 정지시킴
    - 10초 내에 패킷 50여만개의 SYN 전송
- Kali 실습 명령어(root 권한 전환 `sudo su - root`, Wireshark eth0 캡처):
    - `hping3 --rand-source 192.168.10.20 -p 80 -S --flood`
    - 옵션 의미
        - --rand-source(가짜 송신지 IP 랜덤 생성)
        - -p 80(목적지 포트 80)
        - -S(SYN=1)
        - --flood(최대 속도 대량 발송)
    - 주의사항: --flood를 길게 실행하면 공격자 VM이 먼저 다운될 수 있으므로 시그니처만 확인하고 즉시 Ctrl+C로 중단해야 한다.
- TCP Full Open Scan과 SYN Flooding Attack 시그니처의 차이점
    | 비교 항목 | TCP Port Scan | TCP SYN Flooding |
    | --- | --- | --- |
    | 송신지 IP (Source IP) | 공격자의 실제 존재하는 IP 그대로 노출 | --rand-source로 존재하지 않는 가짜 IP 랜덤 위조 |
    | 목적지 포트 (Dest Port) | 1, 2, ... 등 목적지 포트 번호를 계속 변경 | 특정 서비스 포트(예: 80번) 하나만 집중 요청 |
    | 후속 패킷 시그니처 | - 열린 포트에서 3WHS 완료(또는 단독 RST)<br>- `tcp.flags.syn==0 && tcp.flags.ack==1 && tcp.flags.reset==0`로 디스플레이 필터 적용하면 검색된 필터가 있다. | - 서버의 SYN/ACK 이후 ACK 미도착, 붉은 RST 대량 발생<br>- ACK만 마킹된 패킷을 검색하기 위해 `tcp.flags.syn==0 && tcp.flags.ack==1`로 디스플레이 필터 적용하면 검색된 패킷이 하나도 없다. |

![1797214276314](image/network_security/1797214276314.png)

#### 실습

- 공격자 화면<br>
    ![1797212036802](image/network_security/1797212036802.png)
- 관제사 화면<br>
    ![1797212125618](image/network_security/1797212125618.png)
- 공격의 시그니처
    - 3WHS 맺어서 원활하게 데이터 통신을 하는 것이 아니다.
    - 서버를 다운시키는 것이 TCP SYN Flooding Attack 공격의 목적이다. 
    - 여러 송신지 IP주소에서 하나의 수신자 IP주소로 다량의 SYN 패킷을 보냈다.
    - SYN만 있으면 여러 사람이 우리 서버로 접근하려고 하는구나라고 생각할 수 있다.
    - 하지만 정상적이라면 ACK, SYN가 많이 잡혀 있어야 한다. 마지막 단계에는 ACK가 와야 하는데 RST가 많이 온다.
    - 공격자가 만든 IP는 진짜 IP가 아니다. rand-source는 가짜로 생성된 ip 주소이다. rand-source가 송신지 ip를 가짜로 만드는 것이다. 그렇기 때문에 공격자가 존재하지도 않는 곳에 SYN, ACK보냈다. 그래서 절대로 ACK가 돌아오지 않을 것이다. 공격 대상은 존재하지도 않는 대상에게 Session을 생성해서 SN을 만든 것이다. 단 시간에 많은 리소스를 사용하게 되는 것이다. 

### Fragmentation Flooding Attack

- 원리: 네트워크 기기가 전송할 수 있는 최대전송단위인 MTU를 초과하는 초대형 ICMP Echo Request를 전송해 3계층(IP) 단편화를 유발한다. 단편화보다 수신 측의 재조립에 훨씬 많은 시간이 걸리며, 서버는 조각들을 재조립한 뒤 Echo Reply를 보내기 위해 다시 단편화까지 수행하다 과부하로 다운된다.
    - 문자열 65000 바이트로 네트워크에 ping전송
- 실행 명령어: 기본 명령어는 `hping3 --icmp --rand-source 192.168.10.20 -d 65000 --flood`이나, 실습 시 VM 다운 방지를 위해 `-d 3000`으로 축소 실행한다.

![1797214305785](image/network_security/1797214305785.png)

#### 실습

![1797215286432](image/network_security/1797215286432.png)
- 공격자가 단편화 공격을 실행했을 때 화면

![1797215262772](image/network_security/1797215262772.png)
- 3,000바이트 기준 1514, 1514, 82바이트로 분할된 IPv4 Fragmented 패킷이 대량 포착된다(실습망은 허브 환경이라 타겟의 Reply까지 보이지만, 실제 기업 스위치 망에서는 보안관제사의 스니핑 구성을 통해 확인).
- 단편화는 IPv4가 하지만 응답은 ICMP가 한다.

- 시그니처
    - `ip.flags.mf == true && ip.frag_offset > 0`
    - `(ip.flags.mf == True) && !(ip.frag_offset == 0)`<br>
        ![1797216201371](image/network_security/1797216201371.png)
    - Packet Bytes(하단 16진수 영역) 확인<br>
        ![1797216219975](image/network_security/1797216219975.png)
        - 단편화된 1514바이트 패킷의 데이터 영역에 가짜 데이터로 16진수 58 58 58 58...(ASCII XXXX...) 패턴이 반복된다. 실제 공격 시그니처는 상단·중단 헤더보다 하단 Packet Bytes에 숨어있는 경우가 훨씬 많으므로 관제사는 반드시 바이트 영역까지 확인해야 한다.

### Smurf Attack

- 기존 --rand-source 공격이 존재하지 않는 가짜 IP를 썼다면, 증폭·반사 공격은 송신지 IP를 실제 존재하는 공격 대상(희생자) IP로 스푸핑한다.
- 3계층 IP 스푸핑과 ICMP의 특성을 결합한 대표적인 3계층에서의 **증폭 반사** 공격 기법이다.
    - 증폭(Amplification): 공격자는 소량의 요청 패킷 1개만 보내도, 다수의 서버(호스트)로부터 대량의 응답 패킷이 공격 대상에게 한꺼번에 집중되게 함으로써 서버의 가용성을 떨어뜨리고 서비스 불능 상태를 유도한다.
        - echo request 1개만 보냈는데 reply는 65536개 만들어내는 증폭 공격이다.
    - 반사(Reflection): 출발지 IP를 희생자 IP로 위조해 요청을 받은 정상 서버들의 응답이 희생자에게 집중되게 만든다.

![1797214332866](image/network_security/1797214332866.png)

- 공격 형태
    - 단계 1. 송신지 IP를 희생자의 IP로 위조한 패킷 생성
    - 단계 2. 위조된 패킷을 증폭 네트워크에 ICMP Echo request 브로드캐스팅
    - 단계 3. 증폭 네트워크 내의 다수의 호스트가 희생자에게 다량의 echo reply 전송

![1797216420082](image/network_security/1797216420082.png)

- Directed Broadcast(특정 망 전체 대상, 예: 172.16.255.255; Local Broadcast는 255.255.255.255)를 악용한다.
- 공격자(1.1.1.1)가 Src IP를 타겟(10.10.10.10)으로 위조하고 Dst IP를 증폭 네트워크 Directed Broadcast(172.16.255.255)로 Echo Request를 보내면, 해당 망 내 모든 호스트가 일제히 타겟으로 Echo Reply를 전송한다.
    - '작은 패킷'들이 모여 '거대한 트래픽'을 만듦 (증폭 효과)
    - 결과: 희생자의 네트워크 대역폭 고갈 및 서비스 중단
    - 대응 방안: 브로드캐스트 차단, ICMP 필터링
- 명령어: `hping3 --icmp --spoof 10.10.10.10 --flood 172.16.255.255` (별도 대역 구성이 필요해 단일 대역 실습망에서는 실행 생략).

### DRDoS(Distributed Reflective Denial of Service)

- 공격자(10.0.0.10)가 송신지 IP를 타겟(192.168.100.200)으로 위조(Spoofing)해 실제 정상 운영 중인 다수의 반사 서버(정상 TCP 서버·라우터)로 SYN을 전송하면, 반사 서버들이 타겟으로 SYN-ACK를 반사 전송한다(4계층에서의 증폭 반사 공격).
    - 공격 대상이 syn-ack 를 받게 해서 공격 대상을 다운 시키는 공격이다. 공격자가 자신의 ip를 공개하지 않는다. → 반사 공격의 일종이다.
    - 실제 존재하는 서버와 세션을 맺는다.
- 기존 SYN Flooding(가짜 랜덤 IP라 세션 미성립)과 달리 실제 존재하는 다수의 정상 서버를 경유한다. 이로 인해 공격 대상이 정상 서버들과 대량 세션을 맺어 리소스가 소모되며, 공격자의 실제 위치를 추적하기 어렵다.

![1797214522832](image/network_security/1797214522832.png)

# 5. 암호화와 인증서

## 1) 암호화의 역할

암호화 기술(특히 키 기반 암호화)은 기밀성(Confidentiality), 신뢰성(Authenticity), 무결성(Integrity)을 제공하며, 현대 암호화 트래픽(HTTPS·VPN)과 MITM 공격을 이해하기 위한 필수 기반이다.

### 대칭키(Symmetric Key)

- 암호화 키 = 복호화 키(비밀키, Secret Key)
- 키를 가진 사람이 곧 인가자이며 패스워드와 비슷한 개념이다(대표 알고리즘: DES, 3DES). 
- 키를 전달할 때 이메일 등은 제3자가 가로챌 수 있어 안전한 키 전달 방식(USB 등)이 과제이다.

![1797220320458](image/network_security/1797220320458.png)

- 송신자(Alice)와 수신자(Bob)가 동일한 비밀키(1234)를 사용하여 평문을 암호화하고 복호화한다.

![1797225676145](image/network_security/1797225676145.png)

#### Kali Linux OpenSSL 3DES 실습

1. 평문 생성(Alice): `echo 'This is the plain text' > p1.txt` (`cat p1.txt`로 확인)
2. 3DES 암호화(Alice): `openssl enc -e -des3 -salt -in p1.txt -out p2.bin`
    - 옵션: enc(암복호화), -e(암호화), -des3(3DES), -salt(암호 강도 향상용 랜덤 솔트 추가), -in/-out(입출력 파일). 프롬프트에 키 역할의 비밀번호 1234 입력 후 `cat p2.bin`으로 바이너리 암호문 확인(23B → 40B).
3. 3DES 복호화(Bob): `openssl enc -d -des3 -in p2.bin -out p3.txt` (-d: 복호화, 동일 키 1234 입력) → `cat p3.txt`로 평문 복원 확인.

```bash
sudo su - root
mkdir /TEST
cd TEST
┌──(root㉿kali)-[~]
└─# echo 'This is the plain text' > p1.txt 

┌──(root㉿kali)-[~]
└─# cat p1.txt
This is the plain text

┌──(root㉿kali)-[~]
└─# openssl enc -e -des3 -salt -in p1.txt -out p2.bin
enter DES-EDE3-CBC encryption password:
Verifying - enter DES-EDE3-CBC encryption password:
# p1 입력 p2 암호문 만들 때 des3 알고리즘을 사용한다.
# 지금 입력하는 게 키이다.

┌──(root㉿kali)-[~]
└─# ls -l 
total 8
-rw-r--r-- 1 root root 23 Dec 13 23:36 p1.txt
-rw-r--r-- 1 root root 40 Dec 13 23:40 p2.bin

┌──(root㉿kali)-[~]
└─# cat p2.bin
Salted__}l���T��T�f'�����1�3�Jr'�+>H�   

┌──(root㉿kali)-[~]
└─# openssl enc -e -d -des3 -in p2.bin -out p3.txt
enter DES-EDE3-CBC decryption password:
*** WARNING : deprecated key derivation used.
Using -iter or -pbkdf2 would be better.
# 암호화할 때 사용했던 알고리즘 그대로 이용

┌──(root㉿kali)-[~]
└─# ls    
p1.txt  p2.bin  p3.txt
                                                                                                               
┌──(root㉿kali)-[~]
└─# cat p3.txt
This is the plain text
```

### 비대칭키(Asymmetric / Public Key / Pair Key)

- 비대칭키 특징
    - 암호화 키 ≠ 복호화 키. 
    - 공개되는 공개키(Public Key)와 발행 주체만 보관하는 개인키(Private Key)가 쌍(Pair)으로 생성된다(대표 알고리즘: RSA).
- 공개키 암호화 흐름(기밀성 보장)
    1. 수신자(Bob)가 키 쌍을 생성해 자신의 공개키를 송신자(Alice)에게 전달한다.
    2. Alice가 Bob의 공개키로 암호화해 전송한다.
    3. Bob만 가진 개인키로 복호화하므로 제3자 열람이 불가능하다.

#### ① Public Key 암호화(Confidentiality 제공)

![1797225584181](image/network_security/1797225584181.png)

![1797225557726](image/network_security/1797225557726.png)

1. 개인키 생성(Bob): `openssl genrsa -out private.pem 2048` (`cat private.pem`으로 PRIVATE KEY 확인)
2. 공개키 추출(Bob): `openssl rsa -in private.pem -out public.pem -outform PEM -pubout` (`cat public.pem`으로 PUBLIC KEY 확인)
3. 공개키 암호화(Alice): `openssl pkeyutl -encrypt -inkey public.pem -pubin -in p3.txt -out p4.ssl` (-pubin: 공개키 입력 지정)
4. 개인키 복호화(Bob): `openssl pkeyutl -decrypt -inkey private.pem -in p4.ssl -out p5.txt` → `cat p5.txt`로 평문 복원 확인.

##### Kali Linux OpenSSL RSA 실습

```bash
──(root㉿kali)-[~]
└─# openssl genrsa -out private.pem 2048          
                                                                                                               
┌──(root㉿kali)-[~]
└─# ls
p1.txt  p2.bin  p3.txt  private.pem

┌──(root㉿kali)-[~]
└─# cat private.pem 
-----BEGIN PRIVATE KEY-----
MII...
...
...g==
-----END PRIVATE KEY-----

                 ┌──(root㉿kali)-[~]
└─# openssl rsa -in private.pem -out public.pem -outform PEM -pubout    
writing RSA key
                                                                                                               
┌──(root㉿kali)-[~]
└─# ls
p1.txt  p2.bin  p3.txt  private.pem  public.pem
# 개인키에 대한 공개키를 만든 것이다. 이를 페어라고 한다.

┌──(root㉿kali)-[~]
└─# cat public.pem 
-----BEGIN PUBLIC KEY-----
MII...
...
...QAB
-----END PUBLIC KEY-----
# 이 키를 Alice에게 넘겨줘야 한다.

┌──(root㉿kali)-[~]
└─# openssl pkeyutl -encrypt -inkey public.pem -pubin -in p3.txt -out cip.ssl
                                                                                                               
┌──(root㉿kali)-[~]
└─# ls
cip.ssl  p1.txt  p2.bin  p3.txt  private.pem  public.pem
                                                                                                               
┌──(root㉿kali)-[~]
└─# cat cip.ssl   
A�4�...

┌──(root㉿kali)-[~]
└─# openssl pkeyutl -decrypt -inkey private.pem -in cip.ssl -out p4.txt

┌──(root㉿kali)-[~]
└─# cat p4.txt
This is the plain text
```

#### ② Private Key 암호화(Authenticity 제공)

![1797225467821](image/network_security/1797225467821.png)

- 개인키 암호화 흐름(인증·신뢰성 보장)
    1. 송신자(Alice)가 키 쌍을 생성해 자신의 공개키를 Bob에게 배포
    2. Alice가 오직 자신만 가진 개인키로 암호화해 전송
    3. Bob이 Alice의 공개키로 정상 복호화되면 진짜 Alice가 보냈음을 신뢰할 수 있다.
- 주의점: 누구나 공개키로 복호화할 수 있으므로 기밀성은 깨질 수 있으며, 오직 송신자 신원 증명(인증)이 목적이다.

- Alice는 비대칭키는 공개키로만 암호화하는 것이 아니라 개인키로도 암호화할 수 있으며, 어떤 키를 쓰느냐에 따라 목적이 달라집니다.
    - **기밀성을 보장**하기 위해서는 공개키(public key)를 이용해서 암호화해야 한다. 수신자는(받는 쪽에서는) 개인키(private)를 이용해서 복호화 하는 것이다. 
    - **인증(신뢰성)을 보장**하기 위해서 개인키를 이용해서 암호화해야 한다. 수신자는 공개키를 이용해서 복호화 한다. 상대방에게 자신을 인증하는 용도이므로 기밀성은 깨질 수 있다.
- Alice가 Private Key로 암호화하는 것을 전자서명했다고 할 수 있다.

#### ③ Hash Function & Digest(Integrity 제공)

![1797225453715](image/network_security/1797225453715.png)

- 암호화 vs 해시 알고리즘 구분:
    - 암호화 알고리즘: 양방향성(원문 → 암호문 → 복호화해 원문 복원 가능).
    - 해시 알고리즘: 단방향성(원문 → 일정한 길이의 해시값 출력, 원본 크기가 1GB·5GB여도 고정 길이 문자열로 압축되므로 원문 복원 불가).
        - 해시 값은 일정한 길이의 문자열(2048byte, 1024byte)이다.
    - 실무 패스워드 저장: 웹 서버에 비밀번호를 암호화값이 아닌 해시값으로 저장하므로 운영자도 원래 비밀번호를 볼 수 없으며, 비밀번호 찾기 시 기존 비밀번호 대신 임시 랜덤값을 새로 발급한다.

- 전자서명(Digital Signature) 기반 애플리케이션 단 무결성 검증 절차:
    - 사전 준비: Alice가 자신의 공개키와 사용할 해시 알고리즘(예: MD5)을 Bob에게 전달.
    - 송신자(Alice): ① 원본 데이터에 해시 함수 적용 → Digest(해시값) 생성 → ② Digest를 Alice의 개인키로 암호화(전자서명) → ③ Bob에게 원본 데이터와 전자서명 2개를 함께 전송.
    - 수신자(Bob): ① 수신한 원본에 동일 해시 함수 적용해 Digest 추출 → ② 수신한 전자서명을 Alice의 공개키로 복호화해 Digest 추출 → ③ 두 Digest가 일치하면 변조 없음(무결성 보장), 다르면 전송 중 오염(변조)으로 판별한다.

- 개인키로 암호화한 것을 전자 서명이라고 한다.
    - 1Gb를 암호화한 Hash(1024byte)가 있다.
- Bob의 해시값이 동일하면 전송하는 도중에 오염되지 않았고, 두 개의 파일에 대한 해시값이 다르면 오염된 것이다.
    - Bob은 원본 데이터가 아니라 **해시값을 비교**해서 무결성을 점검한다.

##### MD5 무결성 실습(`MD.zip` 압축 해제 후 `md5.exe` 실행)

1. md5.ext 실행<br>
    ![1797226744785](image/network_security/1797226744785.png)
2. 취소 클릭<br>
    ![1797226759460](image/network_security/1797226759460.png)
3. TST.TXT 파일의 내용을 기반으로 한 해시값이다.<br>
    ![1797226774296](image/network_security/1797226774296.png)
4. `TST.txt`(alogorithm., 43자) vs `TST1.txt`(algorithm., 42자)<br>
    ![1797226872514](image/network_security/1797226872514.png)
    - 원본 파일을 보면 algorithm의 스펠링이 다르다.<br>
        ![1797226953380](image/network_security/1797226953380.png)
        - TST.TXT 파일과 TST1.TXT의 내용이 다르다.
        - 알파벳 1글자 차이로 해시값 완전 불일치(The Codes Do Not Match).
5. `TST1.txt`(42자) vs `TST2.txt`(끝에 공백 1자 추가, 43자)<br>
    ![1797227060845](image/network_security/1797227060845.png)
    - 눈으로 보긴엔 똑같지만, TST2.TXT 마지막에 공백이 들어갔다.<br>
        ![1797227158378](image/network_security/1797227158378.png)
        - TST1.TXT과 TST2.TXT 파일의 내용이 다른 것으로 나온다.
        - 눈으로 같아 보여도 공백 1자 차이로 해시값 완전 불일치.
6. `TST2.txt` vs `TST3.txt`<br>
    ![1797227192169](image/network_security/1797227192169.png)
    - TST2.TXT과 TST3.TXT 파일의 내용이 같은 것으로 나온다.
    - 내용 완전 일치 → 해시값 일치(The Codes Match).

### Hash Algorithm

- 해시: 하나의 문자열을, 이를 상징하는 더 짧은 길이의 값이나 키로 변환하는 것이다.
- MD 알고리즘
    - MD2, MD4, MD5 이렇게 세 가지가 있다.
    - MD5 알고리즘은 MD4의 확장판으로, MD4보다 속도가 빠르지는 않지만 데이터 보안성에 있어
    더 많은 확신을 제공
- SHA 알고리즘
    - 160비트의 값을 생성하는 해시 함수로, MD4가 발전한 형태이다.
    - MD5보다 조금 느리지만 좀 더 안전한 것으로 알려져 있다.

| 알고리즘 | 블록 크기 | 해시 결과값 길이 | 해시 강도 |
| :---: | :---: | :---: | :---: |
| SHA-1 | 512비트 | 160비트 | 0.625 |
| SHA-256 | 512비트 | 256비트 | 1 |
| SHA-384 | 1024비트 | 384비트 | 1.5 |
| SHA-512 | 1024비트 | 512비트 | 2 |

## 2) SSL/TLS

- 응용계층을 보호하는 프로토콜
- SSL/TLS는 대표적인 5계층 프로토콜이며, HTTPS(= HTTP + SSL)는 인증서 기반 암호화를 수행한다.
- 웹 브라우저에 기본적으로 탑재되어 있다.
    - 웹 서버(예: 네이버)는 인증기관(CA)에서 발급받은 인증서를 클라이언트에게 전달해 오리지널 사이트임을 증명하며, 이 인증서 안에 공개키와 해시 함수(지문) 정보가 담겨 전달된다.
    - Chrome 네이버 인증서 확인: 주소창 좌측 아이콘 → 이 연결은 안전하다 → 인증서 세부 정보에서 발급 대상(*.naver.com), 발급 기관(DigiCert CA), SHA-256 지문, 세부정보 탭의 대상 공개 키와 서명 알고리즘(PKCS #1 SHA-256, RSA)을 확인했다.
- IETF에서 TLS 1.0 발표, SSL 3.1 이라고도 한다.
- TLS 프로토콜은 SSL 프로토콜을 사용할 수 있도록 구성한다.

| SSL(Secure Socket Layer) | TLS(Transport Layer Security) |
| :---: | :---: |
| 응용계층을 보호하는 프로토콜 | 전송 계층 상위에서 동작하여 응용계층 암호화 HTTP 패킷 보호가 주용도 |

- `facebook_login.pcap` 
  - 실무에서는 HTTP 대신 TLS 패킷을 많이 보게 된다.

### SSL/TLS Protocol Stack

![1797230242879](image/network_security/1797230242879.png)

#### HTTP와 HTTPS

![1797249523386](image/network_security/1797249523386.png)

#### SSL/TLS Processing

암호화 기술
- 대칭키: 데이터 암호화 기술 → 비밀키(session key)를 만들어야 한다.
- 비대칭키: 공개키/개인키가 있어야 한다.
    - 서버가 인증서에 넣어준(insert한) 공개키의 목적: 클라이언트가 생성한 비밀키(세션키)를 암호화해서 서버에게 안전하게 전송하기 위한 목적이다.
        - 이로 인해 client와 server가 똑같은 비밀키를 갖게 된다.
        - server는 암호화할 때 사용한 키로 복호화해서 데이터를 읽는다.
1.
![1797230396320](image/network_security/1797230396320.png)

- 인증서 안에다 공개키를 넣어서 배포를 해주는 것이다.
- 암호화할 때 똑같은 키를 사용해야 하는데 그냥 보내면 위험하니까 비밀키를 보낼 때 공개키로 암호화해서 보내라는 것이다. 

2.
![1797230460927](image/network_security/1797230460927.png)
- 세션키를 암호화해서 서버에게 전달을 한다.
- server는 private key로 풀어보니 세션키를 갖게 되는 것이다.
- 암호화할 때 사용하는 대칭키를 서로 동일하게 갖게 되는 것이다.
- 서버가 개인키와 공개키를 만들어서 공개키를 넣어준 용도는 서로 똑같은 키(대칭키)를 공유해야 하는데 제3자가 보면 위험하니 **세션키를 암호화**시켜서 보내라는 것이다.

3.
![1797230510572](image/network_security/1797230510572.png)
- server는 대칭키(session key)를 가지고 client가 보낸 data를 해독한다.
- 실제 데이터를 전송할 때 비밀키(세션키)를 이용한다.

## 3) 공개 키 기반 구조(Public Key Infrastructure, PKI)

- 메시지의 암호화 및 전자서명을 제공하는 복합적인 보안 시스템 환경이다.
- 공개 키를 효과적으로 운용하기 위해 정해진 많은 규격이나 선택 사양이 있다.
    - 디지털 인증서 생성, 관리, 저장, 배분, 취소 (폐지)에 필요한 하드웨어, 소프트웨어, 사람,
정책 및 절차라고 정의한다.
- 공인인증서가 신분증과 같은 효력을 발휘하려면 검증 기관이 필요하다.
- 공개 키 기반 구조는 '인터넷에서 신분증을 검증해주는 관청' 역할을 한다.
- 인증 기관(Certification Authority, CA)에서 공인인증서를 이용하여 증명할 수 있다.

### ① X.509 인증서

### ② 인증서 발급절차

![1797310810904](image/network_security/1797310810904.png)

# 6. 사내망과 보안망 구성

## 1) 네트워크 서비스
- DNS
- ARP
- DHCP
- NAT

### 공유기 기능

![1797229935199](image/network_security/1797229935199.png)

- 가정용 유·무선 공유기 3대 기능: LAN 포트(내부 PC)와 WAN 포트(ISP 모뎀)를 연결하는 ① 게이트웨이(L3 라우팅 테이블) ② DHCP 서버(IP 구성 정보 DB) ③ NAT(NAT 테이블) 기능을 모두 갖춘 서버급 장비이다.
- 공유기는 3계층 장비이다.

### DHCP(Dynamic Host Configuration Protocol)

- 네트워크상에서 동적으로 IP 주소 및 기타 구성 정보 등을 부여하고 관리하는 동적 호스트 구성 프로토콜 프로토콜이다.
- 실무에서는 게이트웨이·서버 고정 IP와의 충돌 방지를 위해 제외 주소를 설정하고 임대 기간(Lease Time)을 지정한다.
    - 네트워크 구성 정보
        - 기본 정보: ① IP주소, ② 서브넷 마스크, ③ 디폴트 라우터
        - 추가 정보: ④ 네임서버(DNS)의 IP주소, ⑤ 임대기간
            - 임대기간: DHCP 서버가 할당해준 IP주소의 사용 가능한 기간

#### 고정(Static)/유동(Dynamic) IP address

- 고정(Static) IP: 관리자·사용자가 수동으로 설정한다(서버는 주소가 바뀌면 신뢰도가 떨어지므로 고정 IP 사용, 클라이언트도 가능).
- 유동(Dynamic) IP: DHCP 서버에서 주기적으로 자동 임대(클라이언트 전용, 통신사 가정 회선은 보통 10일 주기로 변경).
- 내 PC 확인 방법: CMD에서 `ipconfig /all` 실행 시 DHCP 사용 : 예 여부 확인, 또는 `ncpa.cpl` → 어댑터 속성 → TCP/IPv4 속성에서 자동으로 IP 주소 받기 체크 여부 확인.
    - `ipconfig /all` 입력
        ```
        무선 LAN 어댑터 Wi-Fi:

        연결별 DNS 접미사. . . . :
        설명. . . . . . . . . . . . : Intel(R) Wi-Fi 6 AX201 160MHz
        물리적 주소 . . . . . . . . : 04-EC-D8-A3-4D-DC
        DHCP 사용 . . . . . . . . . : 예
        ```
        - DHCP를 사용하고 있다.

#### DHCP 환경 구성

![1797233070587](image/network_security/1797233070587.png)

#### DHCP 처리 과정

![1797233098808](image/network_security/1797233098808.png)

- IPv4 DHCP는 Discover → Offer → Request → Ack 4단계 모두 브로드캐스트(Broadcast)로 동작한다.

#### Packet Tracer DHCP 구성 실습

- 파일 위치: `LabFile\Router\ACL.pkt`
- 망 대역 192.168.30.0/24
- 고정 IP: 서버
- 유동 IP: 클라이언트

- (Start) IP address: 192.168.30.11
- Subnet mask: 255.255.255.0
- Gateway: 192.168.30.1
- DHCP 서버 192.168.30.2
- DNS Server: 192.168.10.20
- 제외주소: 192.168.30.1 ~ 192.168.30.10로 가정

1. DHCP 더블클릭 > Config > DHCP
    - Default Gateway <br>
    ![1797231341508](image/network_security/1797231341508.png)
    -  Add가 아닌 Save 클릭
2. DHCP Client > Desktop > IP Configuration
    - PC2의 IP Configuration을 Static → DHCP로 재요청해 192.168.30.11 자동 할당을 확인했다.
3. 신규 PC3를 Copper Straight-Through 케이블로 Switch1에 연결해 192.168.30.12 자동 할당을 확인했다.
    - Q. 새로 추가된 Client는 DHCP 서버를 알까?<br>
    A. 모른다. DHCP의 취약점

#### DHCP 보안 취약점

- 클라이언트는 최초 IP 할당 전 정상 DHCP 서버의 IP 주소를 알지 못하므로(Windows TCP/IPv4 설정에도 DHCP 서버 주소 입력란 없음), 위조(가짜) DHCP 서버가 먼저 응답해 잘못된 IP·게이트웨이·DNS를 할당하면 트래픽이 공격자 쪽으로 우회·탈취된다.

### NAT(Network Address Translation)

- 네트워크 주소를 변환시켜주는 서비스(A 주소를 B 주소로 변환하는 기술)이다.
    - 사설↔공인뿐 아니라 사설↔사설 변환도 포함된다.
- 흔히 사설 IP를 공인 IP로 바꾸는 패턴만 떠올리기 쉽지만, 비용 여유가 있는 기업은 내부 직원 PC에도 공인 IP를 부여한 뒤 내부 주소 은닉(보안)을 위해 공인 IP → 공인 IP로 NAT를 적용하기도 한다. 사설 ↔ 사설, 공인 ↔ 공인 모두 NAT에 해당한다.
- 송신지 또는 수신지 IP address를 다른 주소로 변환
- Source NAT(SNAT)와 Destination NAT(DNAT)로 구분된다.

![1797233039573](image/network_security/1797233039573.png)

- 송신지 IP주소가 바뀐 것을 Source NAT이라고 한다.
- 수신지 IP 주소가 바뀐 것을 DNAT이라고 한다.


#### 사설 IP와 공인 IP 주소

- Private IP Address 대역(IETF RFC 1918)★(필수 암기)
    - A Class: 10.0.0.0 ~ 10.255.255.255(10.X.X.X)
        - 10으로 시작하면 사설 IP Address이다.
    - B Class: 172.16.0.0 ~ 172.31.0.0(172.16.X.X ~ 172.31.X.X)
    - C Class: 192.168.0.0 ~ 192.168.255.255(192.168.X.X)
- Private IP Address 제외하면 공인 IP이다.
- 퀴즈 판별
    1. 10.1.1.10(사설)
    2. 172.15.1.10(공인 - 16~31 범위 밖)
    3. 172.30.1.10(사설)
    4. 192.16.1.10(공인 - 168 아님)

![1797233133403](image/network_security/1797233133403.png)

- Q. NAT 테이블을 사용하는 이유는 무엇인가?<br>
  A. ① 공인 IP 임대 경비를 절감할 수 있고, ② 외부에서 내부 실제 PC·서버 IP를 숨기는 히든 처리돼서 보안이 강화된다. 기업망에서는 주로 라우터 안쪽 방화벽에 NAT 기능을 올린다.

#### 사설 IP 주소를 공인 IP 주소로 변환

- NAT 테이블

    | 변환 전 | 변환 후 |
    | --- | --- |
    | 192.168.1.10 | 30.1.120.8 |
    | 192.168.1.20 | 30.1.120.8 |
    | 192.168.1.30 | 30.1.120.8 |
    - 공인 IP이다.
- 192.168.1.30 → www.test.com(200.10.10.10) 접속 시

    | 구분 | 송신지 IP | 수신지 IP |
    | --- | --- | --- |
    | 사설망(A) | 192.168.1.30 | 200.10.10.10 |
    | 인터넷(B) | 30.1.120.8 | 200.10.10.10 |

- Q. 사설망이 인터넷을 직접 통과할 수 없는 이유는 무엇인가?<br>
  A. ISP(KT·LG U+·SKB) 라우터의 라우팅 테이블에는 공인 IP만 등록되어 있어 사설 IP 패킷은 폐기(Drop)된다. 따라서 내부 무료 사설망에서 외부 인터넷으로 나갈 때는 통신사로부터 임대받은 공인 IP로 변환하는 NAT가 필요하다. 
    - 사설IP로는 갈 수는 있으나, 돌아올 수 없다. 왜냐하면 사설 IP에 대한 라우팅 테이블이 없기 때문이다. 그래서 사설 IP는 내부망에서만 사용해야 한다. 

- Q. 사설망 구축하는 이유는 무엇인가?
  A. 같은 망에 있는 장치끼리 내부 업무를 봐야 하기 때문이다. 하지만 인터넷 망에 접근할 수 없다. 내부망을 사용하면서 외부망을 사용하려면 NAT기능을 사용할 수밖에 없다.
- 인터넷 비용: 15,000 ~ 30,000
    - 장비 임대료: 공유기, 모뎀
    - 회선 임대료: 500MB, 1GB
    - 공인 IP 임대료

#### Source NAT

![1797233338330](image/network_security/1797233338330.png)
![1797233343170](image/network_security/1797233343170.png)
![1797233382145](image/network_security/1797233382145.png)

- SNAT(Source NAT, 클라이언트 측): 송신지 IP 주소를 변환한다.
- 사설 IP(`192.168.1.10`)가 공인 IP(`11.11.11.11`)로 변경되었다.

#### Destination NAT

![1797233388955](image/network_security/1797233388955.png)

- DNAT(Destination NAT, 서버 측): 수신지 IP 주소를 변환한다.
- 공인 IP(`22.22.22.22`)가 사설 IP(`192.168.2.20`)로 변경이 되었다.
- 일반적으로 Client에서는 snat, 서버는 dnat을 한다.
- 관제 포인트: nslookup 등으로 조회되는 네이버 등 외부 서버의 IP는 실제 서버에 직접 부여된 IP가 아니라 NAT(보안장비) 앞단의 변환 전 공인 IP인 경우가 대부분이다.

### PAT(Port Address Translation)

![1797294972390](image/network_security/1797294972390.png)

- 등장 배경: 공유기 뒤에 내부 PC A(192.168.1.10), B(192.168.1.20), C(192.168.1.30)가 있다고 하자. 할당된 공인 IP는 30.1.120.8 하나뿐인 다대일(n:1) 환경에서 외부로 나가는 것은 가능해도 응답이 돌아왔을 때 어느 PC로 전달해야 할지 구분할 수 없는 IP 중복 문제가 발생한다.
- 동작 원리: 송신지 IP와 송신지 포트 번호를 동시에 변환하고 라우터 변환 테이블(Translation Table)에 기록한다. 예를 들어 내부 PC B(10.6.6.62:3333)와 C(10.6.6.63:3333)가 같은 송신지 포트로 외부 웹서버(28.2.4.6:80)에 동시 요청하더라도, 라우터가 공인 IP는 동일하게 32.8.2.66으로 바꾸되 송신지 포트를 각각 8888, 9999로 다르게 변환한다. 응답 패킷이 돌아오면 변환된 포트 번호를 보고 원래 PC를 정확히 찾아 전달한다.

- NAT vs PAT
    - NAT: IP만 변경
        - SNAT: 송신지 IP 변환
        - DNAT: 수신지 IP 변환
    - PAT: IP + Port 번호 변경
        - 다수가 똑같은 ip로 나가면 ip 중복이 일어난다. ip중복이 일어나더라도 마지막 연결하기 구별하기 위해 IP번호만 변경해서는 안 되며, Port 번호도 변경되어야 한다.
        - SPAT: 송신지 IP, 송신지 Port 변환
        - DPAT: 수신지 IP, 수신지 Port 변환

![1797295079653](image/network_security/1797295079653.png)

#### Port Forwarding(포트 포워딩, 수신지 망 변환)

![1797244051579](image/network_security/1797244051579.png)

- 개념 및 목적: HTTP(80/443), FTP(20·21), RDP(3389) 같은 공식 Well-known 포트를 그대로 쓰지 않고, 보안상 내부 실제 서버 포트를 2000·2001·2002 등 임의의 비표준 포트로 숨겨 운영하는 서버 망에서 사용한다.
    - 웹 서버는 굳이 HTTP(80), FTP(21)로 세팅할 필요가 없다. 이 서버가 어떤 서비스 제공하는지 알릴 필요 없고, 다양한 포트로 설정할 수 있다.
- 동작 원리: 앞단 공유기나 L3·L4 스위치에 포트 포워딩 테이블을 구성해 수신지 IP와 수신지 포트 번호를 동시에 변환한다. 외부 클라이언트(192.168.2.10, 송신 포트 50030)가 200.1.1.10:80으로 접속하면 장비가 테이블을 참조해 내부 웹서버 192.168.1.10:2000으로 변환해 전달한다(200.1.1.10:21 → 192.168.1.20:2001, 200.1.1.10:3389 → 192.168.1.30:2002).
    - 중계 장비 L3, L4 스위치와 공유기는 포트 포워딩 기능이 있다.
- 수신지 포트와 수신지 ip를 실제 ip로 주소를 변경한 다음 실제 주소로 변경하는 방법이다.
- 포트 포워딩 작업은 수신지 망에서 진행이 되고, 수신지 IP와 수신지 Port번호를 변경하는 작업이다.
- 서버 쪽에서는 Port Forwarding, 클라이언트 쪽에서는 PAT를 실행한다.
- 실무에서는 Port도 같이 변경하는 경우가 많다.
- PAT와 Port Forwarding은 NAT을 기반으로 해서 나온 기술이다.

![1797244067119](image/network_security/1797244067119.png)

### 기업망에서의 NAT

![1797244166872](image/network_security/1797244166872.png)

### NAT vs PAT vs Port Forwarding

| 구분 | 주요 적용 위치 | 변환 대상 | 핵심 목적 |
| --- | --- | --- | --- |
| SNAT / DNAT | 송신지 망 / 수신지 망 | 송신지 IP 또는 수신지 IP만 변환 | 주소 변환 및 내부 IP 은닉 |
| PAT | 송신지 망 (n:1 환경) | 송신지 IP + 송신지 Port 동시 변환 | 공인 IP 1개를 다수 내부 PC가 공유 시 응답 구분 |
| Port Forwarding | 수신지 망 (서버 운영 측) | 수신지 IP + 수신지 Port 동시 변환 | 외부에는 공식 포트만 노출, 내부 실제 포트 은닉 |

## 2) 사내망 구성 이해

사내망 설계는 서브네팅으로 IP 네트워크를 먼저 디자인한 뒤 장비를 도입하며, 전체 구성 장비의 약 90%가 스위치이다.

### 다계층 스위치(Multilayer Switch)

| 구분 | L2 Switch | L3 Switch | L4 Switch | L7 Switch |
| --- | --- | --- | --- | --- |
| OSI 7계층 | 2계층 | 3계층 | 4계층 | 7계층 |
| 기반주소 | 수신지 MAC Address | 수신지 IP address | 수신지 IP address<br>+ 수신지 Port Number | 수신지 IP address<br>+ 수신지 Port Number<br>+ Data(Text) |
| 기능 | Switching<br>- Learning<br>- Forwarding<br>- Filtering | Switching<br>**Routing** | L3 Switch<br>**Load Balance** | L4 Switch<br>**Security**(WAF) |
| 주요 용도 | Frame 전송<br>액세스 계층 기본 장비<br>(라우팅 불가) | Packet 전송<br>사내망 내부 게이트웨이 역할 | SLB(동일 기능 서버 분산)<br>FLB(다중 방화벽 분산)<br>예: 80 vs 443 포트별 분배 | FLB<br>SLB<br>Security: <br>&nbsp;&nbsp;&nbsp;&nbsp;URL 텍스트 기반 분배<br>&nbsp;&nbsp;&nbsp;&nbsp;(www vs m. 분기) <br>&nbsp;&nbsp;&nbsp;&nbsp;+ 본문(Body) 악성코드 탐지·차단 |

- 스위치는 L2 스위치와 다계층 스위치(MLSW: L3·L4·L7)로 나뉘며 상위 계층으로 갈수록 하위 기능이 누적된다. 
- MLSW의 공통 특징인 라우팅 기능은 필수가 아니라 선택적으로 활성화한다.
- 사내망은 스위치로 구성된 경우가 많다.<br>
    ![1797252829833](image/network_security/1797252829833.png)
- 빨간색 박스가 있는 스위치는 라우터 기능이 활성화된 스위치이다.<br>
    ![1797252837568](image/network_security/1797252837568.png)
- 빨간색 박스가 없는 스위치는 라우터 기능이 비활성화된 스위치이다.<br>
    ![1797252846465](image/network_security/1797252846465.png)

#### L4 Switch

![1797244278541](image/network_security/1797244278541.png)

- L4 스위치는 특정 서버에 몰리지 않게 분산해주는 역할(Load Balance)을 한다. Load Balance 역할을 하는 장비를 Load Balancer라고 한다.
- 은행 번호표 발급기처럼 대표 IP(예: 200.1.1.10) 앞단에서 트래픽을 뒷단 동일 기능 서버(SLB)나 다중 방화벽(FLB)에 균등 분산한다(서버가 1대면 불필요).
- 수신지 ip주소 보고 인터페이스(출구 방향) 결정
- 방화벽을 여러 대 뒀다면 이 때는 반드시 L4 스위치를 둬야 한다.
    - 한 방화벽에 트래픽이 몰리는 것을 방지하는 역할이다.

- FLB(Firewall Load Balancing)는 방화벽 등 보안 장비에 트래픽을 분산하고 이중화하는 방식이다.
- SLB(Server Load Balancing)는 여러 서버에 트래픽을 골고루 나누는 방식이다. 

#### L7 Switch(텍스트 분배 + WAF)

![1797244319371](image/network_security/1797244319371.png)

- Wireshark `http_google.pcapng` 4번 패킷에서 L4 스위치는 TCP 헤더까지만 보지만 L7 스위치는 HTTP 본문(Host 등 텍스트)까지 열람한다. 
   - 악성코드는 Body 부분에 있기 때문에 L7장비는 보안 장비로 사용할 수 있다.
- 따라서 같은 443 포트라도 PC 접속(www.test.com)과 모바일 접속(m.test.com)을 구분해 분산하고, 웹방화벽(WAF) 기능까지 1대 장비로 겸용할 수 있어 웹 서버 앞단에 널리 배치한다.

### Network Hierarchical Diagram

- Access Layer(액세스 계층)
    - PC나 서버와 같은 엔드 포인트(ES; End System)들을 네트워크에 연결해 동일 LAN 통신·공유를 지원하는 계층이다.
    - L2 스위치를 사용한다(허브는 보안·성능 이슈로 미사용).
    - 종단 사용자들의 네트워크 접속점
    - PC나 서버들은 100m 안에서 액세스 계층 장비들과 연결
- Distribution Layer(디스트리뷰션 계층)
    - 액세스 계층의 집합점
    - 라우팅(경로지정)·정책·보안·게이트웨이 역할을 수행
    - L3 스위치(MLSW)를 이중화(HA, High Availability: 장애 시 무중단) 배치
        - 라우터 vs MLSW 배치 기준: 라우터는 S/W 전달 방식, 스위치는 H/W 전달 방식이라 사내망 내부 게이트웨이에 라우터를 두면 속도가 급락한다. 따라서 사내망 내부는 MLSW를 쓰고, 라우터는 사내 LAN과 통신사 WAN처럼 이기종망이 만나는 경계에 배치한다.
    - Media Translation와 보안 적용지점
- Core Layer(코어계층)
- 건물동·디스트리뷰션 계층의 집합점으로 패킷 가공없이 대용량 고속 스위칭(High-Speed Switching)에 집중한다.

#### Network Design

**1 Network Design**

![1797252865837](image/network_security/1797252865837.png)

**2 Network Design**

![1797244443584](image/network_security/1797244443584.png)

- 고가용성(HA)를 위해 이중화 구성을 했다. 한 대가 다운되더라도 다른 장비로 외부망 접근할 수 있다.
- 라우터가 Distribution layer에 와도 된다. 하지만 라우터가 오면 전송 속도가 느려질 수 있다. 스위치가 훨씬 빠르다.
- 대형 캠퍼스·Server Farm(IDC): 사내 인트라넷용 Private 서버와 대외용 Public 서버를 모아 별도 IDC(데이터센터; Internet Data Center)로 운영.

**3 Network Design**

![1797244467777](image/network_security/1797244467777.png)

**4 Network Design**

![1797244522777](image/network_security/1797244522777.png)

- 어떤 pc가 어떤 server로 연결될지 모르니 full mesh로 구성한다. 어느 쪽으로나 ping이 되게 끔 하는 것이 infra 담당자의 역할이다.
- Full Mesh는 홉이 적어 빠르지만 비용·관리 부담이 크고 신규 건물 추가(확장성)에 불리하다. 

**5 Network Design**

![1797244535978](image/network_security/1797244535978.png)

- 코어를 도입하면 확장성이 크게 좋아지며, 속도가 저하되는 단점을 막기 위해 코어 스위치에는 라우팅 등 패킷 가공 기능을 올리지 않는다.
- 처리율(Throughput): Access와 Core 모두 전달 장비이지만 대용량 동시 처리율(Throughput) 차이가 장비 가격과 성능을 결정한다(가정용 공유기에 10명이 붙으면 느려지는 것과 동일 원리).

**6 Network Design**

![1797244550725](image/network_security/1797244550725.png)

- 중규모 기업(17층 본사 + 과천센터): 각 층은 L2 스위치(Cisco 2000번대), 중앙 핵심 게이트웨이는 백본(Backbone) 스위치(MLSW 이중화·Full Mesh)이다.
- Q. 4층 서버실에 26대의 컴퓨터가 있는데 L4스위치를 사용하지 않고 L3 스위치를 사용했다는 것은 무슨 의미일까?<br>
  A. 동일 기능 중복 서버가 없어 로드 밸런싱이 필요 없는 고유 서버 구성임을 의미한다.
- 가운데 위에 있는 박스가 DMZ구간이다.
    - 가운데 위에 있는 박스 아래는 내부망(Intranet), Internet, 과천센터는 외부망으로 본다.
    - (Internet와 과천센터에 연결된) 라우터는 우리 회사와 통신 업자를 연결해주는 마지막단 장비이다. 방화벽이 우리 회사 장치라면 라우터에 두어야 한다.

**7 Network Design**

![1797244563877](image/network_security/1797244563877.png)

- 소규모 사무실(SOHO; Small Office Home Office, 4~6명): 모뎀 + 공유기 하단에 스위치를 연결해 직원 PC·프린터 구성.
- 가정집: 모뎀(또는 셋톱박스) + 유·무선 공유기에 PC를 직접 연결.
    - SOHO나 우리 집 공유기 구성은 비슷하다.
    
#### Cisco Catalyst 스위치

- 시스코 사는 2017년 부터 Catalyst 9000 시리즈 공개
- Catalyst 9000 시리즈 부터 제품 체계 개편
    - 모두 스위치의 제품 앞자리는 동일
    - 두번째 숫자가 2,3이면 액세스용
    - 두번째 숫자가 4,5,6이면 코어용

| 기존 제품 | Catalyst 9000 시리즈 |
| --- | --- |
| Catalyst 6800 | Catalyst 9600 |
| Catalyst 4500-X | Catalyst 9500 |
| Catalyst 4500E | Catalyst 9400 |
| Catalyst 3650, Catalyst 3850 | Catalyst 9300 |
| Catalyst 2960-X | Catalyst 9200 |

| Layer | 설치 위치 | 제품 명 | 대역폭 |
| --- | --- | --- | --- |
| Access | 층별단자함<br>강의실 | Catalyst 9200 (8/12/24/48)<br>Catalyst 9300(24/48) | 1G<br>10G Uplink |
| Distribution | 건물<br>메인통신실 | Catalyst 9400(24/48)<br>Catalyst 9500(12/24/32/40/48) | 10~25G |
| Core | 메인전산소 | Catalyst 9500<br>Catalyst 9600 | 40G~100GB |

| 시리즈 | 형태 | 단일 본체 기준 포트 수 | 스태킹/슬롯 풀 확장 시 최대 포트 수 |
| --- | --- | --- | --- |
| Cat 9200 | 고정형 | 8 / 12 / 24 / 48 포트 | 최대 384 포트 (8대 스태킹) |
| Cat 9300 | 고정형 | 24 / 48 포트 | 최대 384 포트 (8대 스태킹) |
| Cat 9500 | 고정형 | 12 / 24 / 32 / 40 / 48 포트 | |
| Cat 9400 | 모듈형 | 슬롯당 24 / 48 포트 장착 가능 | 최대 384 포트 |
| Cat 9600 | 모듈형 | 슬롯당 24 / 30 / 48 포트 | 최대 224 포트 |

- 스태킹(Stacking)
    - 고정형 박스 스위치들을 여러 특수 케이블로 연결해 마치 한대의 장비처럼 쓰는 기술
- 슬롯(slot) & 모듈
    - 모듈형 섀시 스위치의 빈 슬롯에 부품을 꽂아 쓰는 포트개수를 확장 시킬 수 있음
    - 포트가 모자라면 카드를 사서 해당 모듈에 꽂기만 하면 됨
    - (예) C9407R은 모듈형 스위치로 물리적 슬롯이 7개 제공되는 스위치로 슬롯(모듈 또는 라인카드)에 따라 12포트~ 58포트 카드를 끼울 수 있음

## 3) 보안망 구성 이해

보안 장비와 보안망 구성

### 보안망 구성도

- 방화벽을 기준으로 세 구역으로 구분한다.<br>
    ![1797296354262](image/network_security/1797296354262.png)
    - 라우터 소유 및 스위치 구분: 물리적인 경계 라우터는 통신사 장비가 아니라 우리 회사의 마지막 단 장비이다. 라우터 기준 회사 내부 쪽 스위치를 LAN 스위치(LAN SW), 라우터 바깥 통신사업자(ISP) 쪽 스위치를 WAN 스위치(WAN SW)라고 구분한다.
    - 방화벽 설치 위치: 방화벽이 우리 회사 자체 장비라면 라우터 안쪽(내부 구간)에 배치하며, 자체 방화벽을 둘 여력이 없어 통신사나 장비사가 제공하는 방화벽 서비스를 이용하는 경우라면 라우터 바깥쪽(ISP 구간)을 사용한다.

- 방화벽을 기준으로 최대 4구역으로 구분할 수 있다.<br>
    ![1797296452728](image/network_security/1797296452728.png)
    1. Internet(Untrust Zone): 방화벽 → 라우터 → 통신사업자(KT·LGU+·SKB)로 이어지는 신뢰할 수 없는 외부 구간.
    2. Intranet(Private / Trust Zone): 방화벽 안쪽 직원 PC와 내부 전용 서버가 위치한 신뢰 구간으로, 외부에서 직접 접근하지 못하도록 통제·차단한다.
    3. DMZ(Public / Service Zone, 비무장지대): 외부망과 내부망 사이의 중간 지대로, 내부·외부 사용자 모두 접근해야 하는 대외 공개 서버(웹서버 등)를 배치한다. 공개 웹서버를 Intranet에 두면 내부망이 직접 노출되므로 반드시 DMZ로 분리한다.
    4. Extranet(대외망): 협력사(Co-Company) 등 타사와 서비스 연동이 필요할 때 방화벽에 랜카드를 추가 장착해 전용선이나 VPN 등으로 연동하는 구간이다.

- DMZ는 상황에 따라 여러 개가 만들어질 수 있다.<br>
    ![1797296493530](image/network_security/1797296493530.png)
    - DMZ 다중 구성(DMZ 1·DMZ 2 등): 웹 서비스는 보통 3-Tier 구조(웹 서버 + WAS + DB)로 구성되어 고객 중요 데이터가 포함되므로, 공격자가 Intranet 대신 DMZ 웹서버만 노려 침투하는 경우가 많다. DMZ를 웹 구간과 DB 구간 등으로 다중 분리하면 공격자가 내부 망 구조를 파악하기 어렵게 만들 수 있다.
    - 
### 보안 장비 설치 모드

![1797296520243](image/network_security/1797296520243.png)

| 비교 항목 | In-Line 모드 | Out-of-Path (Mirror) 모드 |
| --- | --- | --- |
| 배치 구조 | 물리적 전송 경로 선상에 직렬로 직접 배치(모든 트래픽이 IPS와 방화벽을 통과할 수 밖에 없다.) | 실제 전송 경로 옆(밖)에 병렬 배치, TAP·스위치 포트 미러링으로 복제 패킷 수신(패킷이 지나가는 경로 옆에 NIDS가 설치되어 있다.) |
| 적용 장비 | Anti-DDoS, 방화벽(Firewall), IPS (차단 목적) | NIDS, Anti-APT, Network Forensic (탐지·분석 목적) |
| 장점 | 공격 패킷을 실시간 탐지하고 즉각 차단 가능 | 장비 장애가 나도 원본 네트워크 가용성에 무영향(초고성능 불필요) |
| 단점 | 장애·성능 저하 시 전체 네트워크 마비(가용성 저하) 위험, 고가 | 복제 패킷 분석 사이 원본은 이미 서버에 도달하므로 실시간 차단 불가 |
| 핵심 보완 | 보안 회로 고장 시 스위치처럼 통과시키는 Bypass(우회) 이중 회로 필수 | 스위치 관제 확장 3가지: 포트 미러링, TAP(전용 복사 장비), 허빙 아웃 |

- 기본 보안 솔루션 3종(방화벽·IDS·IPS)과 기타 솔루션(NAC·UTM·VPN) 가운데, 보안관제 직무(SK쉴더스 등)의 주력 영역은 IDS(침입탐지시스템) 구간이다.

#### In-Line 모드

<table><tr>
<td width="20%">

![1797296532106](image/network_security/1797296532106.png)

</td>
<td>

- 물리적 네트워크 경로 상에 보안장비를 설치하는 것이다.
- 네트워크을 통과하는 **모든 트래픽들이 보안장비를 거쳐 가도록 하는 모드**이다.
- 패킷 차단 목적의 장비에 적용된다(e.g. `Anti-DDoS`, `Firewall`, `IPS` 등).
- 장점: 실시간 패킷을 탐지하고 차단
- 단점: 장비에 장애가 발생 할 경우 전체 네트워크 장애로 확산 될 위험성 (전체 네트워크 가용성에 영향을 줄 수 있음)
    - 장애가 발생할 경우 패킷이 통과하지 못해서 네트워크 장애가 발생할 수 있다. 그래서 In-Line에 설치하는 장비들은 성능이 좋아야 한다.

</td>
</tr></table>

#### Out-of-Path(Mirror) 모드

<table><tr>
<td width="30%">

![1797296541699](image/network_security/1797296541699.png)

</td>
<td>

- 미러링 장비(예. TAP)를 통해 복제된 패킷을 받아서 탐지하는 모드이다.
- 패킷 차단 기능이 없는 탐지 목적의 장비에 적용한다.
    - IDS, Anti-APT, Network Forensic 등
- 네트워크 경로를 벗어난 곳에 위치한다.
- 장점: 전체 네트워크 가용성에 영향을 주지 않으면서 패킷을 탐지할 수 있다.
- 단점: 실시간 탐지는 가능하지만 복제(복사)된 패킷을 탐지하기 때문에 실시간 패킷을 차단하기 어렵다.

</td>
</tr></table>

### 보안 솔루션

- 방화벽
- IDS
- IPS

보안 관제는 IDS를 하는 것이다.

#### 방화벽(Firewall)

- 학습 전제: 현대 방화벽은 차세대(NGFW)까지 고도화되었지만, IDS와 IPS가 탄생한 역사적 배경을 이해하기 위해 초창기 1세대 방화벽 기준으로 원리와 한계를 먼저 짚는다.
    - 1세대: 방화벽은 들어오는 패킷들의 3, 4계층 헤더 정보(ip와 port 번호)를 기반으로 접근 제어룰을 만든다.
- 핵심 기능 - 접근 제어(Access Control): 단순 차단기가 아니라 허용(Permit/Allow)과 차단(Deny/Drop)을 결정하는 접근 통제 시스템이다.
    - 문지기·명단 비유: 입구에 선 문지기가 수강생 명단(접근 제어 룰)을 보고 통과 여부를 가리는 원리이다.
    - 화장실 비유(양방향 제어): 외부 → 내부뿐만 아니라 내부 → 외부(수업 중 화장실 출입 통제)까지 방화벽을 통과하는 6가지 모든 방향(외부 ↔ 내부, 외부 ↔ DMZ, 내부 ↔ DMZ)에 룰을 적용할 수 있다.
- Rule Set(룰셋)과 3·4계층 헤더 기반 제어:
    - 방화벽 운영자는 접근 제어 룰의 집합체인 룰셋을 작성한다.
    - 문지기의 3가지 질문은 패킷 헤더에 대응한다: 어디서 왔는지(송신지 IP), 어디로 가는지(수신지 IP), 무슨 서비스를 받으려는지(수신지 포트 번호). 여기에 사용자 ID(인증)와 시간대 조건을 더해 Permit/Deny를 결정한다.
    - 1세대 방화벽은 3계층(IP)과 4계층(포트) 헤더 정보를 기준으로 제어하므로, 사내 카카오톡·P2P 차단 시 해당 서비스의 서버 IP 대역과 포트 목록(예: 소리바다·구루구루·파일구리 포트, 카카오톡 TCP 80·8080·5223·5228·9282·10000~10010 및 서버 IP 대역)을 파악해 룰셋에 반영해야 한다.

| 기능 | 내용 |
| --- | --- |
| **접근 제어**<br>(Access Control) | 미리 정의된 보안 규칙(Security Policy; 접근 제어룰, 보안 룰)에 따라 패킷을 통과시킬지(Allow), 버릴지(Drop/Deny) 결정한다. 외부사용자를 접근할 뿐만 아니라 내부 사용자가 외부로 갈지 결정을 할 수 있다. 방화벽을 통과하는 모든 트래픽에 대해 접근 제어룰을 만들 수 있다. |
| 상태 유지 검사<br>(Stateful Inspection) | 세션(Session)의 상태를 기억<br>내부에서 외부로 나간 요청에 대한 '응답 패킷'은 별도의 규칙 없이도 자동으로 통과 |
| **주소 변환**<br>(NAT: Network Address Translation) | 사설 IP 주소를 공인 IP 주소로 변환<br>내부 서버의 실제 IP 주소를 알 수 없게 만듦 |
| 로깅 및 감사<br>(Logging & Auditing) | 네트워크 트래픽 패턴 분석 및 침해 사고 발생 시 추적 자료로 사용 |
| 차세대 방화벽 기능<br>(NGFW: Next-Generation Firewall) | 단순 포트·도메인 차단을 넘어 애플리케이션·콘텐츠 단위 제어(예: 유튜브 도메인 전체 차단이 아니라 특정 콘텐츠만 선별 제어, 카카오톡·메신저·사용자 AD 인증 연동 제어)를 지원한다. <br>사용자 인증: IP가 아닌 '누구'인지(AD 연동 등)에 따른 제어<br>1세대 방화벽과 달리 IPS급 기능을 통합하여 악성 코드나 공격 패턴을 실시간으로 탐지하고 차단한다. |

##### 방화벽(Firewall) 정책 설정(rule set) 예제 표

**보안망 구성도 그림 참고**

| 트래픽방향 | 사용자 | 송신지IP | 수신지IP | 허용포트 | 시간대 | Permit/Deny |
| --- | --- | --- | --- | --- | --- | --- |
| 외부→내부 | | 몇몇 서비스를 제외한 모든 서비스 불가 | 몇몇 서비스를 제외한 모든 서비스 불가 | 몇몇 서비스를 제외한 모든 서비스 불가 | 몇몇 서비스를 제외한 모든 서비스 불가 | 몇몇 서비스를 제외한 모든 서비스 불가 |
| 외부→DMZ | 모든사용자 | 모든 네트워크 | DMZ 네트워크 | HTTP, SMTP, POP3 | 모든 시간대 | Permit |
| 내부→외부 | 내부 네트워크 모든 사용자 | 내부 네트워크 | 모든 네트워크 | 의심포트 권고 사항을 제외한 대부분 모든 포트 허용 | 특정 커뮤니티 웹사이트 근무 시간대 제외 | Permit |
| 내부→DMZ | 인증을 거친 사용자 | 내부 네트워크 | DMZ 네트워크 | HTTP, SMTP, POP3 | 모든 시간대 | Permit |
| DMZ→외부 | DMZ 네트워크 사용자 | DMZ 네트워크 | 모든 네트워크 | HTTP, SMTP, POP3 | 모든 시간대 | Permit |
| DMZ→내부 | VOIP SIP를 제외한 모든 서비스 불가 | | | | | |

- P2P 사용 포트

    | 서비스 | TCP | UDP |
    | --- | --- | --- |
    | 소리바다 | 22322, 22323, 7675 | 8719, 4665, 4672 |
    | 구루구루 | 9292, 9293, 8282, 31200 | 22321, 7674 |
    | 파일구리 | 9493 | 9493 |

- 메신저 사용 포트

    | 서비스 | 사용 하는 포트 | 서버 IP 주소 (변경될수 있음) |
    | --- | --- | --- |
    | Kakaotalk | TCP 80, 43<br>TCP 8080<br>5223, 5228<br>9282<br>10000 – 10010 | 210.103.248.0/21<br>203.133.160.0/19<br>113.27.148.0/23<br>61.251.98.128/25<br>203.238.180.0/24 etc |

![1797298891927](image/network_security/1797298891927.png)

- 이중화 보안망에서의 FLB: 대기업은 ISP 회선(예: LG·KT)과 라우터·방화벽을 이중화하며, 방화벽이 2대 이상 배치되면 부하 분산을 위해 방화벽 앞뒤에 L4 스위치를 두어 FLB(Firewall Load Balancing)를 수행한다.
- 방화벽 기타 기본 기능: 접근 제어와 함께 주소 변환(NAT) 기능이 기본 탑재되어 실무에서 방화벽을 NAT 장비로 겸용하는 경우가 많으며, VPN 기능은 벤더 라이선스 추가 시 활성화하는 선택 사양으로 제공된다.

##### (1세대) 방화벽(Firewall) 한계

1. 방어 규칙에 포함되지 않은 공격 차단 불가(휴먼 오류): 사람이 룰을 작성하므로 누락된 대상은 그대로 통과한다.
2. 방화벽을 경유하지 않는 공격 차단 불가(휴먼 오류): 케이블 배선 실수나 라우팅 정책 설정 오류로 트래픽이 방화벽을 우회해 유입될 수 있다(실제 군부대 우회 유입 사례).
3. 내부 네트워크의 악의적 공격·유출 차단 불가: 내부 직원이 기밀이 담긴 노트북을 들고 퇴근하거나 문서 출력·USB 복사 등으로 반출하면 방화벽을 거치지 않으므로 막을 수 없다 → 이메일 첨부파일 통제 등을 포함한 별도 DLP(기업 정보유출방지 솔루션) 도입이 필요하다.
4. 페이로드(데이터)에 담긴 악성코드·바이러스 차단 불가(가장 치명적 한계): 1세대 방화벽은 3·4계층 헤더만 검사하므로 데이터 영역에 숨어 들어오는 악성코드를 잡아내지 못한다.
    - 메일에 첨부된 악성 코드를 막을 수 없다.
    - 악성코드 탐지율이 낮다.
5. DoS / DDoS 공격 차단 불가: 웹 서비스용으로 공식 개방해 둔 포트(예: 80번)로 들어오는 SYN Flooding 같은 공격은 정상 접근처럼 보여 막지 못한다.

#### 침입 탐지 시스템(IDS; Intrusion Detection System)

- IDS 등장 배경: 1세대 방화벽만으로는 전체 공격의 절반 수준밖에 막지 못하므로, 방화벽을 뚫고 내부망에 유입된 공격자(특히 악성코드)를 찾아내 관리자에게 알리고 로그를 남기기 위해 IDS(침입탐지시스템)가 등장했다.
- 초창기에 만들어진 방화벽은 문제가 너무 많았다.
    - 방화벽이 절대적인 방어 수단은 아니었다.
- ids는 방화벽이 놓친 악성 코드 공격을 찾아내는 장비이다.
- 공격을 탐지하고 관리자에게 공격 알림을 통해 공격에 대처할 수 있게 해 주는 보안 시스템
- 전달하는 패킷의 내용이나 로그를 분석하여 공격 여부를 탐지한다.
    - 악성코드 탐지 가능(악성 코드 탐지율이 높다.)
- HIDS(Host-based IDS)와 NIDS(Network-based IDS)로 분류
    - 공격자를 탐지하는 시스템이다.

![1797298974597](image/network_security/1797298974597.png)

##### HIDS(Host-based IDS)

- 특정 서버(호스트)에 프로그램을 직접 설치해 **호스트의 자원 사용 실태, 로그 등을 분석하여 침입 여부(이상 징후) 탐지**한다.
- 무결성 체크 기능이 주요 기능
    - 무결성 점검에 의해 침입여부 식별
    - 최초 설치 시 초기 데이타베이스에 중요 파일들에 대한 해시값을 저장한다.
    - 주기적으로 중요 파일의 해시값 변조 유무를 검사/탐지/분석하여 결과를 보고한다.
- 무결성 체크 원리: 기준 시점(예: 12/15)에 주요 폴더의 파일 해시값을 저장해 두고, 다음 날(12/16) 다시 계산한 해시값과 비교해 값이 다르면 변조(침입)로 탐지한다.
- 오픈 소스 IDS: Tripwire(트립와이어)

##### NIDS(Network-based IDS)

- 특정 PC가 아니라 네트워크 구간(세그먼트: 인트라넷·DMZ·외부망 등) 단위로 1대씩 설치해 망 내 침입 시도를 탐지한다.
- 네트워크 세그먼트 당 하나의 장비만 설치하면 되므로 설치가 용이하다.
- 패킷 수집을 위해 mirroring 기능 이용해서 Out-of-Path방식으로 이용한다.
    - Mirroring: 패킷을 복사한 다음 복사한 패킷을 NIDS 장비로 전달
    - 스위치의 미러링 포트를 이용하거나 TAP 장비를 통해 패킷 복사
- 수집된 패킷은 분석을 위해 필터링과 축약과정(reduction)이 필요하다.
    - 필터링은 불요한 정보를 제거하는 과정으로 지정된 수준의 데이터만 수집한다.
    - 축약은 통계적/수학적 기법을 적용하여 반복되는 데이터를 줄이는 과정이다.
- 기본적으로 Out-of-Path 모드(스위치 포트 미러링 또는 TAP)로 운영하며, 탐지 시 보안관제팀이 침해대응팀(CERT)에 전달해 통제·대응한다.
- 참고: NIDS에도 차단 기능(Drop)이 기본 탑재되어 있어 In-Line으로 배치하면 차단 설정 자체가 가능하지만, 차단 기능이 약하고 성능 부담이 크므로 실무에서는 탐지(알림·로그 생성)에 집중한다.
- 시그니처(Signature) 기반 탐지 룰 생성 원리:
    - 비유: 수업 중 정상 수강생(필기·실습)과 비정상 수강생(마우스 클릭 게임·수면)이 섞여 있을 때, 조교에게 특정 행위('잠', '클릭')를 룰로 주고 일치하는 학생을 찾아내는 것과 같다. 또한 연쇄살인 현장의 리본처럼 공격 패킷에는 1~3바이트 크기의 고유 시그니처가 남는다.
    - 실무 관제 프로세스: 매일 오후 1시에 사내망이 느려진다면 12:00~1:30 구간 패킷을 장기간 수집한 뒤, Wireshark로 특이 패킷의 고유 시그니처(예: ★, △)를 도출해 탐지 룰로 등록한다. 이후 동일 공격 패킷이 처음 유입되는 순간 즉시 로그 기록과 관리자 알림을 받을 수 있다.

##### IDS 탐지 방법

| | 오용탐지(Misuse Detection) | 이상탐지(Anomaly Detection) |
|---|---|---|
| **특징** | - **시그니처 기반의 탐지** | - **행동 기반의 탐지** |
| **동작 원리** | - 알려진 공격법이나 보안 정책에 위반하는 행동에 대한 패턴 탐지<br>- 공격 분석 결과를 바탕으로 패턴 설정<br>- 패턴(시그니처)과 비교하여 일치하는 경우 불법 침입으로 간주 | - 정상범위(normal)을 벗어나는 데이터를 탐지하는 방법<br>- 정량적인 분석, 통계적 분석을 사용<br>- 형태 관찰, 프로파일 생성, 프로파일 기반으로 이상여부를 확인<br>- I/O 사용량, 로그인 횟수, 패킷양 등 |
| **'잠' 비유** | '잠'을 시그니처로 등록하면 잠깐 졸아도 무조건 공격자로 탐지 | 8시간 중 6~7시간 자는지 vs 30분씩 3번 자는지 양·시간으로 판단 |
| **장점** | - (기존 공격에 대해) 오탐률(false positive)이 낮음<br>- 트로이 목마, 백도어 공격 탐지 가능 | - 미탐률(false negative)이 낮음<br>- 인공지능 알고리즘 사용으로 스스로 판단하여 수작업의 패턴 업데이트 불필요<br>- 알려지지 않는 새로운 공격 탐지 가능 |
| **단점** | - (신규 공격에 대해) 미탐률(false negative)이 높음<br>- 새로운 공격 탐지를 위해 지속적인 공격 패턴 갱신 필요<br>- 패턴에 없는 새로운 공격에 대해서는 탐지 불가능 | - (통계만 가지고 작업을 하다보니) 오탐률(false positive)이 높음<br>- 정상과 비정상 구분을 위한 임계치 설정이 어려움 |
| **주 적용 장비** | 전통적 NIDS(Snort 등) 중심 | IPS에서 적극 활용 |

- 실무에서는 두 방법을 적절히 조합해서 운영한다.
- Zero-day Attack: 신규 프로그램의 보안 패치가 나오기 전, 공격 패턴도 공개되지 않은 상태에서 감행되는 공격으로 오용탐지에서는 탐지 룰이 없어 미탐률이 높아진다.

##### 침입 탐지 시스템 한계

- 오탐지(False Positive: 정상인데 공격으로 오인)와 미탐지(False Negative: 공격인데 놓침)가 공존하므로 두 탐지 방식을 적절히 배합해야 한다.
    - 공격에 대한 패턴을 모르다면 분석과 탐지가 어려움
    - 유명한 기존 공격들에 대해서는 만들어 놓은 탐지룰이 많을 것이다.
    - 하지만 신규 공격에 대해서는 탐지룰이 없다. 이로 인해 신규 공격을 탐지하지 못해 미탐률이 높다.
- 실시간 차단 불가의 전제조건: NIDS가 차단 기능이 전혀 없는 것이 아니라, 일반적으로 Out-of-Path 모드로 설치해 운영하기 때문에 실시간 공격을 막을 수 없다.
- 단편화(Fragmentation), 난독화, 암호화된 악성 트래픽은 탐지가 어렵다.

#### 침입 방지 시스템(IPS; Intrusion Prevention System)

- 등장 배경: 1세대 방화벽(악성코드 탐지 약함)의 차단(blocking) 기능과 IDS(차단 기능 약함)의 탐지(detection) 기능을 결합한 고가 보안 장비이다.
- 동작 방식: 이상행위 탐지(anomaly detection) 기반으로 알려지지 않은 공격에 대응한다.
    - 전통적인 NIDS는 오용 탐지 기법을 사용한다.
- 사전 예방을 위해 In-Line 모드로 설치하는 능동형 보안 솔루션이다
    - IDS = 탐지 후 사후에 조치를 취하는 기술
    - IPS = 예방적이고 사전에 조치를 취하는 기술
- 문지기 vs 사복경찰 비유: 방화벽이 관리자가 만든 룰대로만 거르는 문지기(정적 차단)라면, IPS는 룰을 일일이 넣지 않아도 망 내 수상한 패킷을 스스로 판단해 즉시 신분검색·차단하는 사복경찰(능동 차단)이다.
- 실시간 패킷에 대한 침입 차단, 인터넷 웜, 악성 코드 및 해킹에 기인한 유해 트래픽 차단한다.
    - 방화벽보다 Advanced된 기능이다.

![1797301921975](image/network_security/1797301921975.png)

##### 침입 차단 시스템 필터들

![1797301939973](image/network_security/1797301939973.png)

| 필터 | 기능 |
| --- | --- |
| 1 | 방화벽필터<br>- 액세스 제어 및 패킷 필터링 기능 (IP, 포트 등 패킷 필드별로 막을 패킷 정의) |
| 2 | 트래픽 모니터링 및 QoS 필터<br>- 프로토콜별, 서비스별, IP 영역별 QoS 기능 제공 |
| 3 | 프로토콜 무결성 확인 필터<br>- FTP, DNS, 메일, 웹 등 TCP/IP 프로토콜 동작 표준에 위반하는 패킷 조사 |
| 4 | Signature 이상 감시 필터: 악성 코드, 취약성, 웜에 대한 탐지 및 차단 |
| 5 | DoS/DDoS 스캔 필터 |
| 6 | L7 필터: TCP /IP 단편화, 웹 우회 공격 등 L7 프로토콜 디코딩을 통한 필터 |
| 7 | 데이터 콘텐츠 내용을 기준으로 필터링 여부 결정 |

- 다단계 필터링과 7단계 필터: 방화벽 앞뒤에 IPS를 배치해서 1·2차 필터를 구성하는 다단계 필터 역할을 수행할 수 있다.
- IPS가 차단을 맡고 기존 방화벽은 NAT 전용으로 활용할 수 있다. 
- IPS는 방화벽 필터 → 트래픽·QoS → 프로토콜 무결성 → 시그니처 이상 감시 → DoS/DDoS 스캔 → L7 디코딩 → 데이터 콘텐츠 필터링 등 최대 7단계 검사를 수행한다. 모든 필터를 켜면 In-Line 구간에서 병목이 발생할 수 있어, 제조사(예: Fortinet)의 핵심 경쟁력은 전용 CPU·프로세서 성능에 있다.
    - 보안 장비는 모든 기능을 다 올려도 거뜬히 처리할 수 있는 것이 보안 회사들의 목표이다.

![1797304577152](image/network_security/1797304577152.png)

### Web Application Firewall(WAF, 웹 방화벽)

- 웹 컨텐츠(HTTP/HTTPS)를 분석하여 공격을 탐지 및 차단하는 기능을 가진 방화벽이다.
    - OWASP Top 10의 웹 공격에 사용되는 요청 파라미터 패턴을 분석한다.
    - 웹 공격만 전용적으로 차단하는 방화벽이다.
- 일반 방화벽은 웹 서비스를 위해 80·443 포트를 열어두므로 웹 해킹에 취약하다. WAF는 일반 방화벽 뒤, 웹 서버 앞단(Client → 방화벽 → WAF → Web Server → WAS → DB)에 배치되어 HTTP/HTTPS 웹 콘텐츠를 분석하고 웹 공격만 전용으로 차단한다.

![1797303246564](image/network_security/1797303246564.png)

### NAC(Network Access Control)

- NAC 기반 구성도<br>
    ![1797303231246](image/network_security/1797303231246.png)

- 사내망을 아무리 요새화해도 재택근무자·외부 직원 단말이 감염된 채 접속하면 내부망이 뚫린다. NAC은 외부 단말이 인트라넷 접속 시 처음 만나 ① 회사 지급 장비 여부(고정값인 MAC 주소·시리얼 번호) 및 직원 인증, ② 안티바이러스 설치 여부, ③ OS 보안 패치 설치 여부를 점검해 통과(YES) 시에만 내부 서버 접근을 허용하고, 미준수(NO) 시 차단 후 재설치를 유도한다.

### UTM(Universal Threat Management, 통합보안 장비)

- 다양한 보안 기능을 하나의 장비로 통합하여 제공하는 보안 솔루션
- 네트워크는 간단해져서 투자 비용은 줄고 관리는 쉬워짐
- 중소 규모의 네트워크를 중심으로 많이 적용되고 있는 장비
- 방화벽·IDS/IPS·VPN·URL 필터링·안티바이러스 등을 한 장비에 통합해 웹 화면의 탭(Tab) 형태로 관리한다. 비용과 관리 부담이 적어 중소기업·초중고교 등 소규모 망에 적합하지만, Throughput(처리율) 한계로 대량 트래픽이 오가는 대기업에는 부적합하다.

![1797304478509](image/network_security/1797304478509.png)

### VPN(Virtual Private Network, 가상 사설망)

네트워크는 공용망(Public Network, 인터넷)과 개인망(Private Network, 사설망)으로 나뉜다. 과거 본사-지사 연결에 쓰던 전용회선은 안전하지만 비용이 매우 비싸고, 일반 인터넷망은 저렴하지만 스니핑 등 기밀성 위험이 크다. VPN은 인터넷과 같은 공중망을 이용하여 마치 사설망을 사용하듯 네트워크를 안전하게 연결하기 위한 통신 터널을 만들어 데이터를 안전하게 전송하는 시스템이다.
  - 가짜의 사설망은 공용망이라는 의미이다. 개인망처럼 안전하게 사용하게 해주는 망이다. 
  - 데이터를 전송하기 위해 사용하는 망은 공용망인데, 개인망처럼 느껴지게 해준다는 망이다.

![1797303188891](image/network_security/1797303188891.png)

#### 계층별 암호화 프로토콜과 VPN

- VPN: 캡슐화 기술(암호화 header를 추가시킴)
    - header: 제어 정보

| 계층 | 암호화 프로토콜 | VPN |
| --- | --- | --- |
| 2계층 | PPTP(MS), L2F(Cisco)<br>L2TP(MS+Cisco) | L2TP VPN<br>PPTP VPN |
| 3계층 | IPSec | IPSec VPN |
| 4계층 | TLS | SSL VPN |
| 5계층 | SSL | SSL VPN |

#### Cisco ASA VPN

![1797304412707](image/network_security/1797304412707.png)

- VPN = 캡슐화 기술 = 터널 기술
- 실무 배치 및 구성 유형: 전용 장비도 있으나 실무에서는 주로 방화벽(예: Cisco ASA)에 VPN 기능을 올려 사용하며, 소규모 회사는 라우터의 VPN 기능을 활용한다.
    - Site-to-Site VPN(망 대 망, n:n): 본사 ↔ 지사 간 연결에 주로 IPSec 사용.
    - Remote Access VPN(개인 대 그룹, 1:n): 재택·외근자가 본사 접속 시 사용. IPSec은 안전하지만 협상 과정이 무거워 최근에는 가벼운 SSL/TLS 기반 SSL VPN 에이전트를 노트북에 설치해 주로 사용한다. 에이전트를 켜면 단말 실제 IP(예: 192.168.1.10) 대신 Virtual IP가 할당되어 인터넷 구간(암호화 구간)을 통과한다(내부 구간은 평문).
- 녹색 부분은 평문이고 빨간색 부분은 암호화된 것이다.

### SSL/TLS

- 응용계층을 보호하는 프로토콜
- 웹 브라우저에 기본적으로 탑재되어 있음
- TLS 프로토콜은 SSL 프로토콜을 사용할 수 있도록 구성
- SSL/TLS 프로토콜이라는 용어 사용
- SSL과 TLS의 관계 및 계층: SSL 1.0 → 2.0 → 3.0을 거쳐 SSL 3.1이 TLS 1.0으로 개명되었다(SSL 3.1 = TLS 1.0, SSL의 자녀가 TLS). 원래 SSL은 5계층(세션 계층) 프로토콜이었으나 TLS로 발전하며 4계층(전송 계층)까지 커버하게 되어 4.5계층으로 보기도 하며, 계층상으로는 5계층으로 정리한다.

| SSL(Secure Socket Layer) | TLS(Transport Layer Security) |
| --- | --- |
| 응용계층을 보호하는 프로토콜 | 전송 계층 상위에서 동작하여 응용계층 암호화<br>HTTP 패킷 보호가 주용도 |

#### SSL/TLS Protocol stack

![1797339968460](image/network_security/1797339968460.png)

![1797339995514](image/network_security/1797339995514.png)

![1797228239054](image/network_security/1797228239054.png)

- 인증서 안에는 공개 키와 사용하는 해시 알고리즘이 들어있다.
    - 우리 사이트 위조 사이트 아니라고 말하기 위해 인증서를 보낸 것이다.
- HTTPS는 인증서 기반의 암호화이다.

#### SSL/TLS Processing(1)

- 대칭키 + 비대칭키 역할 분담(핵심 원리):
    - 실제 데이터 암호화는 속도가 빠른 대칭키(비밀키 / 세션키)로 수행한다.
    - 서버가 인증서 안에 넣어 전달하는 공개키(비대칭키)의 진짜 목적은 실제 데이터 암호화가 아니라, 클라이언트가 생성한 세션키(대칭키)를 안전하게 암호화해 서버로 전달하는 것이다.

- 3단계 흐름(크롬 https://www.naver.com 인증서 세부 정보의 주체 공개 키 확인 시연)
    1. 서버가 공개키·개인키 쌍을 생성해 두고, 클라이언트 접속 시 인증서 안에 공개키를 담아 전달한다.<br>
    ![1797340253248](image/network_security/1797340253248.png)
    2. 클라이언트(OS·브라우저)가 대칭키인 세션키를 생성한 뒤, 서버 인증서의 공개키로 세션키를 암호화해 전송한다.<br>
    ![1797340329347](image/network_security/1797340329347.png)
    3. 서버가 오직 자신만 가진 개인키로 이를 복호화해 양측이 동일한 세션키를 공유하고, 이후 실제 데이터 통신은 모두 이 세션키(대칭키)로 암·복호화한다.<br>
    ![1797340378350](image/network_security/1797340378350.png)

#### SSL/TLS Processing(2)

![1797340516880](image/network_security/1797340516880.png)

- 점선은 선택, 실선은 필수라서 점선은 안 보일 수 있다.

❶: 나 이런 알고리즘 암호화 세트 쓸 수 있어<br>
❷: 인증서, 공개키 넣을 수 있다.<br>
❸: 너도 인증서 있다면 알려줘

##### SSL/TLS Handshake 절차 및 Wireshark(facebook_login.pcap) 대조 분석

- Client 172.16.0.122(포트 54595) ↔ Server 69.63.180.173(포트 443).
- Frame 1~3(TCP): SSL/TLS는 TCP 기반이므로 먼저 TCP 3-Way Handshake(SYN → SYN, ACK → ACK)를 완료한다.<br>
    ![1797340834323](image/network_security/1797340834323.png)
- Frame 4(Client Hello): 클라이언트가 자신이 지원하는 보안 알고리즘 조합 목록인 Cipher Suite(실습 패킷에서는 35개)를 서버에 제시한다.<br>
![1797310544859](image/network_security/1797310544859.png)
- Frame 5(Server Hello, Certificate, Server Hello Done): 서버가 클라이언트 목록 35개 중 최적의 1개(실습 패킷: TLS_RSA_WITH_RC4_128_MD5)를 골라 협상(Negotiation)을 확정하고, subjectPublicKeyInfo에 서버 공개키가 담긴 인증서(Certificate)를 전송한다. 일반 웹 접속에서는 선택 항목인 Certificate Request(클라이언트 인증서 요청)가 생략된다.<br>
![1797310953858](image/network_security/1797310953858.png)
- Frame 7(Client Key Exchange, Change Cipher Spec, Encrypted Handshake Message): 클라이언트가 세션키를 서버 공개키로 암호화해 전송하고 암호화 전환을 통보한다.
- Frame 8~11: 서버의 Change Cipher Spec / Finished 이후, 암호화된 Application Data로 실제 데이터를 송수신한다.

#### SSL/TLS Processing(3)

![1797340714937](image/network_security/1797340714937.png)

#### Cipher Suite

- [프로토콜]*[키교환]*[인증]*WITH*[대칭암호]_[해시]
    - (예) `TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA (0xc00a)`, `TLS_DHE_RSA_WITH_AES_256_CBC_SHA (0x0039)`

| 구성 | 예 | 설명 |
| --- | --- | --- |
| 프로토콜 | TLS | 암호 프로토콜<br>(예) SSL_RSA_WITH_RC4_128_MD5<br>(예) DTLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 |
| 키교환 | ECDHE | 키 교환 알고리즘(Key Exchange)<br>대칭키(Session Key)를 생성하기 위한 비대칭키 알고리즘 |
| 인증 | ECDSA | 인증 알고리즘(Authentication), 상대방 확인 용도 |
| 대칭암호 | AES_128_CBC | 대칭 암호알고리즘, 실제 데이터 암호화 시 사용 기술 |
| 해시 | SHA | 해시 알고리즘, 무결성 및 검증 알고리즘 |

#### Key 생성의 3단계 프로세스

| 단계 | 내용 |
| --- | --- |
| Pre-Master Secret 생성 및 공유 | 클라이언트가 무작위 숫자를 생성<br>- Client Hello와 Server Hello 교환 시 생성된 랜덤 데이터 조합<br>- 클라이언트는 서버의 공개키로 이 값을 암호화해서 보냄<br>- 서버(자신의 비공개키 보유)와 클라이언트만이 이 값을 알게 됨 |
| Master Secret 도출 | Pre-Master Secret, Client Random 난수, Server Random 난수 값을 PRF(Pseudo-Random Function)함수를 적용<br>48바이트 길이의 Master Secret 생성 |
| Session Key (Key Block) 생성 | Master Secret을 용도별로 쪼개서 실제 사용할 Session Key들을 만듦<br>- 생성된 Master Secret을 다시 PRF 함수에 넣어 충분히 긴 길이의 Key Block을 생성 (이 긴 데이터를 용도에 맞게 잘라서 사용)<br>- 보통 4개 혹은 6개의 키가 나옴<br>Client Write MAC Key: 클라이언트가 메시지 무결성(인증)을 위해 쓰는 키<br>Server Write MAC Key: 서버가 메시지 무결성(인증)을 위해 쓰는 키<br>Client Write Encryption Key: 클라이언트가 데이터를 암호화할 때 쓰는 대칭키<br>Server Write Encryption Key: 서버가 데이터를 암호화할 때 쓰는 대칭키 |

### IPSec(IP Security)

- IETF(국제 인터넷 기술 위원회)에서 IP 보안을 위하여 설계한 표준이다.
- IP계층 보안에 대해 안정적이고 표준화된 기초를 제공한다.
- 종단 노드구간 또는 보안/터널 게이트웨이 구간에 IP 패킷 보안 서비스를 제공하는 네트워크 계층의 보안 프로토콜이다.
- IP계층에서 직접 보안 서비스를 제공함에 따라 상위 계층 프로그램의 변경이 필요하지 않다.

#### IPSec Transport Mode와 Tunnel Mode

| 구분 | 전송 모드 (Transport Mode) | 터널 모드 (Tunnel Mode) |
| --- | --- | --- |
| 주요 용도 | Host-to-Host (PC 간 직접 통신)<br>종단 장치(End-point)가 암호화 수행 | Site-to-Site (VPN 장비 간 통신)<br>VPN 게이트웨이(방화벽, 라우터)가 암호화 수행 |
| 패킷 구조 | Original IP Header + ESP Header + Encrypted(TCP/UDP+Data) + ESP Trailer + ESP Integrity(HMAC) | New IP Header + ESP Header + Encrypted(Original IP Header+TCP/UDP+Data) + ESP Trailer + ESP Integrity(HMAC) |
| IP 헤더 | 기존 IP 헤더를 그대로 사용 | 새로운 IP 헤더(New IP Header) 추가 |
| 암호화 범위 | 3계층 헤더 미암호화, 4계층부터 암호화<br>페이로드(데이터)만 암호화 | 3계층 헤더(Original IP; 기존 IP 헤더)까지 통째로 암호화 |
| 캡슐화 | IP 헤더와 데이터 사이에 ESP/AH 삽입 | 기존 패킷 전체를 ESP/AH로 감쌈 |
| IP 노출 여부 | 실제 송·수신지 IP 노출 | 새 3계층 헤더(New IP, 예: 1.1.1.1) 부착 → 실제 IP(예: 192.168.1.10) 미노출 |
| 기밀성·무결성 | 데이터 암호화(기밀성) + ESP Header~Trailer 해시값 HMAC 검증(무결성) | 데이터+IP 헤더 은닉(기밀성) + HMAC 검증(무결성), 도착지 VPN에서 역캡슐화 |

##### IPSec Transport Mode

![1797341376359](image/network_security/1797341376359.png)

- 3계층 헤더는 암호화하지 않고 4계층 헤더부터 암호화 시킨다.
- ESP Header ~ ESP Trailer 부분을 해시 시켜서 해시값을 전달

##### IPSec Tunnel Mode

![1797341504316](image/network_security/1797341504316.png)

- 오리지널 헤더 자체를 암호화해서 새로운 IP Header가 부착된다.

#### ESP Integrity(HMAC) 필드 생성과 검증 과정

![1797341542972](image/network_security/1797341542972.png)

| 구분 | 과정 |
| --- | --- |
| 송신자 | - Hash(ESP Header + Encrypted Data + ESP Trailer, Secret key)<br>- 인증값(ICV)을 HMAC 필드에 넣어 전송<br>* ICV: Integrity Check Value |
| 수신자 | - 패킷을 받으면 똑같은 영역을 가져와서 자신이 가진 키로 다시 계산<br>- 수신지가 계산한 ICV값과 송신자가 전송한 ICV값 비교<br>- 값이 정확히 일치하면 인증 성공(무결성 검증) |

- HMAC(Hash-based Message Authentication Code)
    - 비밀 키(Secret Key)와 데이터에 대한 해시 값을 산출
- ICV 값의 비교로 무결성 뿐만 아니라 비밀키를 통해 인증도 수행 (무결성, 인증 동시 수행)
    - 송수신자만 알고 있는 비밀 키가 없으면 올바른 인증값(ICV)을 만들어낼 수 없음

##### HMAC(Hash-based Message Authentication Code)

- 해시를 활용한 메시지 인증 방식으로 **해시 알고리즘은 아님**
- **해시 알고리즘을 도구로 사용하는 인증 메커니즘**
- 데이터의 무결성 뿐만 아니라 송신자의 신원(Authentication)도 확인
- 비밀 키가 없는 사람은 절대로 같은 값을 만들어낼 수 없으므로, '바꿔치기 공격'이 불가능

- Hash Algorithm

    | 항목 | MD5 | SHA-1 | SHA-256 |
    | --- | --- | --- | --- |
    | 출력 비트수 | 128 bits | 160 bits | 256 bits |
    | 보안 수준 | 매우 낮음 (위험) | 낮음 (권장 안 함) | 높음 (표준) |
    | 연산 속도 | 매우 빠름 | 빠름 | 보통 |

    - 무결성만 검증

#### IPSec VPN과 SSL VPN

| 구분 | IPsec VPN | SSL VPN |
| --- | --- | --- |
| 작동 계층 | 3계층 (Network Layer) | 4~7계층 (Transport / Application) |
| 연결 방식 | Site-to-Site (지점-본사) 중심 | Client-to-Site (사용자-본사) 중심 |
| 클라이언트 | 전용 소프트웨어/하드웨어 필요 | 웹 브라우저 (Clientless 가능) |
| 보안성 | 강력함 (단말 간 터널 형성) | 애플리케이션 단위의 세밀한 제어 가능 |
| 방화벽 통과 | 포트 차단 등 설정이 복잡함 | HTTPS(443) 포트 사용으로 통과가 쉬움 |
| 주요 사용자 | 본사-지사 간 상시 연결 | 재택근무자, 출장자, 외부 협력업체 |

#### 본사 VPN과 NAC 연동 구조

![1797341771158](image/network_security/1797341771158.png)

- 왜 VPN이 앞이고 NAC이 뒤인가?
    - 재택근무자 PC가 암호화 터널로 본사에 접속할 때, 암호화된 상태에서는 NAC이 패킷과 단말 내부 상태를 검사할 수 없으므로 반드시 VPN 게이트웨이를 먼저 거친다.

1. 1단계(본사 VPN 게이트웨이): 사용자 인증 및 HMAC 무결성 검사 후 암호화(캡슐화)를 풀어 평문으로 변환하고 가상 사설 IP(Virtual LAN IP)를 할당한다(인터넷 구간 보안 담당).
2. 2단계(본사 NAC 센서·정책 서버): 평문화된 상태에서 단말의 백신 설치·업데이트, OS 보안 패치, 단말 무결성을 점검한다(내부망 진입 단말 상태 검증 담당).
3. 3단계(최종 접근 제어): 정책 준수(YES) 시 ERP·그룹웨어·파일 서버 등 사내 핵심 업무망 접근을 허용하고, 미준수(NO) 시 격리·치료망(Quarantine VLAN)으로 유도해 백신·패치 조치 후 재접속·재검증한다.

- VPN: 인터넷 구간 보안(인증, 암호화, 무결성) 담당
- NAC: 내부망 진입 단말 상태(무결성, 정책) 검증 담당

### 보안망 구성도

![1797341955681](image/network_security/1797341955681.png)

Intranet Zone 세분화: 방화벽 안쪽 내부망도 일반 직원 PC가 위치한 Worker Zone(WebProxy → Switch)과 내부 직원 전용 서버·DB가 위치한 Server Zone(IPS → 내부 서버·DB)으로 분리한다. 워커존 직원이 서버존에 접근할 때도 내부 방화벽 인증을 거쳐야 한다.

![1797341999173](image/network_security/1797341999173.png)

- DMZ Zone 퍼블릭 서버와 특화 보안 장비:
    - 대표 퍼블릭 서버 3종: Web Server, Email Server(과거 네이버 메일 등 홍보·대외 서비스용), DNS Server(구글 8.8.8.8·KT 등 대외 제공).
    - 서버별 특화 보안 배치: 웹 서버 앞단에는 WAF + L4 로드밸런서를 두거나, 최근에는 로드밸런싱과 웹 방화벽 기능을 모두 제공하는 L7 스위치로 통합 배치하는 편이 유리한다. 이메일 서버 앞단에는 스팸 차단 시스템을 배치하며, NIDS는 필요한 모든 구간에 설치할 수 있다.

![1797345067190](image/network_security/1797345067190.png)

내부 우회 침투 시나리오(은행 지점 단말 사례): 본사 데이터센터(IDC, Server Zone)는 보안 검수 1등급 수준으로 방어가 철저해 직접 침투가 어렵다. 공격자는 상대적으로 보안이 약한 Worker Zone(예: 은행 지역 지점 단말기) 취약점에 1차 안착한 뒤 직원 ID/PW를 탈취해 내부 라인을 타고 본사 서버존으로 침투한다. 특히 AI 등장 이후 단말기 취약점 탐색이 쉬워지면서 이런 경로의 공격이 증가하고 있다.

![1797345182859](image/network_security/1797345182859.png)

- 대규모 기업망 구성: 인터넷 존(라우터 → L4 FLB → 다중 방화벽 → L4 → IPS/VPN), DMZ 존(IPS → 방화벽 → WAF 3중 필터링), 인트라넷 존(워커존 + 업무서버 존 + DB/SAN 스토리지 존)으로 다중화·세분화된다.
- 보안관제(통합서버존) 영역: 전 구간의 네트워크 장비·보안 장비·서버로부터 로그와 패킷을 실시간 수집해 통합로그관리시스템 기반으로 이상징후를 분석한다.
    - NMS: 라우터·스위치·방화벽·IPS·VPN 등 네트워크 및 보안 장비의 로그·패킷 분석.
    - SMS: 웹·업무·DB 서버 및 OS에서 올라오는 로그·패킷 분석.
    - 직무별 역할 구분
        - 인프라 담당자(네트워크 망 구축)
        - 서버 담당자(서버 구축·운영)
        - 보안 담당자(보안 장비 구축·정비)
        - 보안관제 담당자(관제 영역에서 로그·패킷 분석 및 이상징후 탐지, CERT팀과 침해 대응 협업).

![1797345364476](image/network_security/1797345364476.png)
5번째 PBL 과제 안내: 이중화된 기업망 구성도를 보고 인터넷 존 / DMZ 존 / 인트라넷 존 영역을 직접 구분하는 과제가 부여된다.

### Snort(NIDS) 실습

#### 실습 환경 토폴로지 및 NFV·Snort vs Suricata 개념

- 실습 토폴로지(중앙 HUB 연결, VMware 4대 VM 실행):
    - Gateway: 192.168.10.2/24
    - Kali(공격자): 192.168.10.10/24 (계정 kali / kali)
    - Metasploitable2(타겟 서버): 192.168.10.20/24
    - Client(Windows): 192.168.10.30/24
    - NIDS(Ubuntu 24.04, 호스트명 ikjun): 192.168.10.100/24 (계정 ikjun / 1234)
- NFV(Network Functions Virtualization, H/W·S/W 분리): 원래 NIDS는 전용 하드웨어 장비이지만, 최근에는 H/W와 S/W를 분리하는 NFV 개념으로 일반 Ubuntu 서버(H/W) 위에 NIDS 프로그램(S/W)을 설치해 활용한다.
    - NIDS는 굳이 하드웨어가 필요하지 않다.
- Snort vs Suricata: Snort는 대표적인 오픈소스 시그니처 기반 NIDS이다. 현업에서는 최신 엔진인 Suricata를 많이 쓰지만 Snort의 탐지 룰 문법을 그대로 계승하므로 Snort로 기본기를 익힌다. 단, Snort는 오래된 엔진이라 최신 리눅스 랜카드명인 ens33에서 패킷 수집이 원활하지 않을 수 있어 eth0으로 변경해 사용한다(Suricata는 변경 불필요).

#### NIDS 랜카드명 변경(ens33 → eth0) 및 고정 IP 재설정 트러블슈팅

1. 관리자 전환 및 net-tools 설치(NIDS 터미널):
    
    ```bash
    sudo su - root
    apt update
    apt install -y net-tools
    ifconfig
    ```
    
    - 기존 인터페이스명이 ens33(192.168.10.100)임을 확인한다.
2. GRUB 부트 설정 수정(`/etc/default/grub`, GitHub LAN card Trans 파일 참고):
    
    ```bash
    nano /etc/default/grub
    ```
    
    - 리눅스 설정 변경 시 기존 줄을 지우지 말고 앞에 #으로 주석 처리한 뒤 아래에 새 설정을 추가한다.

    ![1797314747663](image/network_security/1797314747663.png)
    ```
    #GRUB_CMDLINE_LINUX=""
    GRUB_CMDLINE_LINUX="find_pressed=/preseed.cfg auto noprompt priority=critical locale=en_US net.ifnames=0 biosdevname=0"
    ```
   - 핵심 옵션: `net.ifnames=0`(전통적 eth0/eth1 네이밍 유지), `biosdevname=0`(BIOS 자동 장치명 비활성화).
   - nano 저장 및 종료: Ctrl+O → Enter → Ctrl+X.
3. GRUB 반영 및 재부팅:
    
    ```bash
    grub-mkconfig -o /boot/grub/grub.cfg
    reboot
    ```
    
    - 출력 끝에 done 확인 후 재부팅한다.
4. 재부팅 후 고정 IP 재설정 및 트러블슈팅:
    - 재부팅 후 `ifconfig`로 eth0 변경을 확인하면, 인터페이스명 변경으로 기존 IPv4 설정이 초기화되어 Connection failed 알림이 뜬다.
    - GUI Settings → Network → Wired 톱니바퀴 → IPv4 → Manual 선택 후 Address 192.168.10.100, Netmask 255.255.255.0, Gateway 192.168.10.2, DNS 192.168.10.2 입력 → Apply 클릭.
    - 주의(실습 트러블슈팅): Apply 직후 `ifconfig`에 IP가 보이지 않는다면 Network 화면에서 Wired 토글 스위치가 꺼져 있는 상태이다. Wired 토글을 켜서 주황색 ON(Connected) 상태로 활성화한 뒤 `ifconfig`로 eth0의 192.168.10.100 적용을 최종 확인한다.

#### Snort 설치·구동 확인 및 디렉터리 구조·룰 3분류

1. Snort 설치 및 검증(반드시 root 권한으로 실행):
    
    ```bash
    apt install -y snort
    snort -V
    systemctl status snort
    ```
    
    - 설치 도중 TUI 입력 창(Address range for the local network)에서 기본값(192.168.0.0/16)을 지우고 실습 대역인 192.168.10.0/24를 입력한다.
    - `snort -V`(대문자 V)로 Version 2.9.20 GRE 설치 확인, `systemctl status snort`로 active (running) 상태를 확인한다.
2. 핵심 디렉터리 및 파일 탐색(`/etc/snort`, `/etc/snort/rules`):
    - snort.conf: Snort 전체 동작을 제어하는 중앙(메인) 환경설정 파일(9단계 설정, HOME_NET/EXTERNAL_NET 변수 및 RULE_PATH 포함).
    - `/etc/snort/rules`: 공격·프로토콜별 탐지 룰 파일(backdoor.rules, dos.rules, ftp.rules, scan.rules, local.rules 등) 위치. #으로 시작하는 줄은 주석이며 alert로 시작하는 줄이 실제 룰이다.
    ![1797317944184](image/network_security/1797317944184.png)
3. Detection Rule(탐지 룰) 3가지 분류:
    - 무료 룰: 오래되고 유명한 기존 공격에 대해 기본 제공되는 룰(`/etc/snort/rules/*.rules`).
    - `cat backdoor.rules | less`<br>
        ![1797318045954](image/network_security/1797318045954.png)
    - 유료 룰: 최근 등장한 신규 공격을 탐지하기 위해 기업이 구매·적용하는 룰.
    - 자체 생성 룰(local): 회사 정책에 맞춰 직접 작성하는 룰(`/etc/snort/rules/local.rules`, 초기 상태는 주석만 존재).<br>
    ![1797318363149](image/network_security/1797318363149.png)
        - 현재는 local rules가 없다.

#### 무료 룰 탐지 실험(Xmas vs Null Scan) 및 로그 확인 방식

- Snort 탐지 결과 확인 방식 2가지<br>
    ① 관리자 콘솔 실시간 알림(`snort -A console -c /etc/snort/snort.conf`)<br>
    ② 로그 파일 실시간 확인(`tail -f /var/log/snort/snort.alert.fast` - 수업 기본 방식). 로그에는 발생 시간, 탐지 메시지, 공격자 IP:Port → 대상 IP:Port가 필수 기록된다.
- 기존 무료 룰 비교 실험(NIDS에서 `systemctl restart snort` 후 `tail -f /var/log/snort/snort.alert.fast` 대기):
    - Kali에서 Xmas Scan 실행(`nmap -sX 192.168.10.20`): 내장 무료 룰([1:1228:7] SCAN nmap XMAS)로 다수 포트가 즉시 탐지된다.
    - Kali에서 Null Scan 실행(`nmap -sN 192.168.10.20`): Null Scan 전용 무료 룰이 없어 일반 TCP 스캔 룰([1:628:7] SCAN nmap TCP)로 극소수만 잡힌다 → 이처럼 기본 룰에 없는 공격을 잡기 위해 자체 로컬 룰 작성이 필요하다.

#### Snort 룰 문법 구조 및 적용 4단계 파이프라인

- 룰 헤더(Header): [Action] [Protocol] [Src IP] [Src Port] [Direction] [Dst IP] [Dst Port]
    - Action: 공격이 발견됐을 때 어떻게 하겠다.
        - alert(관리자 알림 + 로그 기록, 대표 액션)
        - drop(패킷 폐기).
    - Protocol: tcp, udp 등 검사할 프로토콜 지정.
    - IP / Port: 알 수 없거나 전체를 볼 때 any 사용.
    - Direction: 단방향은 ->, 양방향 모니터링은 <> 사용.
        - 송신지 ip port <-> 수신지 ip port
        - 송신지 ip port -> 수신지 ip port
- 룰 옵션(Option, 괄호 내부 작성 규칙):
    - 하나의 필드 안에서 필드명과 값은 콜론(:)으로, 필드와 필드 사이는 세미콜론(;)으로 구분한다.
    - `msg:"...";`: 로그에 출력될 공격 설명(기존 내장 룰과 구분하기 위해 본인 영문 ID 병기 권장).
    - 핵심 시그니처: 헤더 기반(`flags:UPF;` 등) 또는 페이로드 데이터 기반(`content:"login incorrect"; nocase;` - nocase는 대소문자 무시).
    - sid: 로컬 룰 고유 번호는 관례적으로 300만(3000000) 이상을 부여한다.
- 허브(HUB)망 기반 NIDS 탐지 원리(도형 비유): VMware 실습망이 허브 구조이므로 NIDS에 ★ 탐지 룰을 적용해 두면, Kali가 Metasploitable2로 ○·□·△·★ 패킷을 보낼 때 허브가 NIDS 랜카드(eth0)로 동일 패킷을 복사 전달하고, NIDS가 ★을 매칭해 즉시 로그를 기록한다.
- 로컬 룰 작성·검증·적용 4단계(경로·옵션 주의점 포함):
    1. 룰 작성: `nano /etc/snort/rules/local.rules` (주의: rules 디렉터리 포함 확인) → Ctrl+O, Enter, Ctrl+X 저장.
    2. 문법 검사: `snort -T -c /etc/snort/snort.conf` → 패킷 캡처 없이 오타·문법만 검사하여 Snort successfully validated the configuration! 확인.
    3. 인터페이스 적용: `snort -i eth0 -c /etc/snort/snort.conf` → 주의: 반드시 소문자 -i를 사용해야 한다(대문자 -I 입력 시 Can't set DAQ BPF filter to 'eth0' 구문 오류 발생). 정상 구동 시 Commencing packet processing 출력.
    4. 공격 실행 및 로그 확인: Kali에서 공격 실행 후 NIDS 별도 터미널의 `tail -f /var/log/snort/snort.alert.fast`에서 작성한 메시지와 sid 탐지 확인.<br>
    ![1797318868925](image/network_security/1797318868925.png)
    - 로그 파일 필수 항목: 시간(`12/15-16:13:16.499850`)
    
#### 실습 예제 1. Stealth Xmas Port Scan 탐지(헤더 기반 시그니처, 공격자 → 서버 방향)

- 시그니처: TCP 헤더 플래그 중 URG, PSH, FIN이 모두 1(`flags:UPF;`).
- `/etc/snort/rules/local.rules` 입력 원문:
    
    ```
    alert tcp 192.168.10.10 any -> 192.168.10.20 any (msg:"XMas Port SCAN Ikjun";flags:UPF;sid:3000001;)
    ```
    ![1797320569899](image/network_security/1797320569899.png)
    
- rule test: `snort –T –c /etc/snort/snort.conf`<br>
- 랜카드에 적용: `snort –i eth0 –c /etc/snort/snort.conf`
- 공격 실행(Kali): `nmap -sX 192.168.10.20`
    ![1797320980646](image/network_security/1797320980646.png)
    - 오류가 없다는 말이다.
- 탐지 결과(snort.alert.fast): 기존 내장 룰([1:1228:7] SCAN nmap XMAS)과 로컬 룰([1:3000001:0] Xmas Port Scan Detection Ikjun)이 동시 탐지됨을 확인한다.<br>
    ![1797321262917](image/network_security/1797321262917.png)

#### 실습 예제 2. Password Cracking Attack Detection Rule 예제

- password를 알아내는 공격을 password cracking attack이라고 한다.<br>
    ![1797321654936](image/network_security/1797321654936.png)
- NIDS에서 `INFO TELNET login incorrect`을 확인할 수 있다.<br>
    ![1797321711759](image/network_security/1797321711759.png)
    - 보안담당자는 login incorrect를 보고 공격중임을 알 수 있다. 
    - NIDS입장에서는 관리자에게 알리고 로그를 남길 수 있다.
- 시그니처 도출: Kali에서 `telnet 192.168.10.20` 접속 후 msfadmin 계정에 틀린 비밀번호를 3회 입력하면 서버(192.168.10.20:23)가 매번 Login incorrect 응답을 반환하고 3회 실패 시 연결을 종료한다. 따라서 트래픽 방향은 서버 23번 포트에서 외부 모든 IP·포트(`192.168.10.20 23 -> any any`)로 설정한다.
- `/etc/snort/rules/local.rules` 2번째 줄 추가 원문(기존 실행 중이던 Snort는 Ctrl+Z로 중지 후 -T 재검증 및 -i eth0 재적용):
    
    ```
    alert tcp 192.168.10.20 23 -> any any (msg:"Telnet Password Cracking By Ikjun";content:"login incorrect";nocase;sid:3000002;)
    ```

- 탐지 결과(snort.alert.fast): [1:3000002:0] Telnet Password Cracking By Ikjun과 기존 내장 룰([1:718:9] INFO TELNET login incorrect)이 함께 기록됨을 확인한다.
    ![1797323310044](image/network_security/1797323310044.png)

#### 실습 예제 3. SYN Flooding Attack Detection Rule 예제

1. nano /ect/snort/local.rules 
- 참고 룰 예제<br>
    ```alert tcp any any -> 192.168.10.0/24 80 (msg:"TCP SYN Flooding Attack"; flags:S; threshold:type threshold, track by_src, count 2, seconds 10; sid:3000005;)```
- 공격 명령(Kali): `hping3 --rand-source 192.168.10.20 -p 80 -S --flood`
- 탐지 결과<br>
    ![1797324083347](image/network_security/1797324083347.png)

#### 실습 예제 4. Null Scan 예제

#### snort.conf 변수 구조

- snort.conf 네트워크 변수(HOME_NET, EXTERNAL_NET):
    - 무료 배포 룰(scan.rules 등)은 회사마다 내부망·외부망 IP 대역이 다르기 때문에 특정 IP를 고정하지 않고 `$EXTERNAL_NET any -> $HOME_NET any`처럼 변수를 사용한다.
    - 각 회사는 `/etc/snort/snort.conf`의 9단계 설정 중 `ipvar HOME_NET`(예: 192.168.10.0/24)과 `ipvar EXTERNAL_NET`, 포트 변수, `var RULE_PATH /etc/snort/rules`만 자사 환경에 맞게 지정하면 모든 룰이 일괄 적용된다.

### 7일 과정 마무리·현업 관제 구조

- 7일 학습 연결 고리: 트래픽 흐름·네트워크 장비 이해 → TCP/IP 프로토콜 분석·Wireshark 스니핑 → 네트워크 공격 시그니처 실습 → 사내망·보안망 및 보안 솔루션 구성 → Snort NIDS 구축과 탐지 룰 작성까지 하나의 세트로 연결된다.
- 현업 적용: Snort 룰은 네트워크 공격뿐 아니라 향후 학습할 애플리케이션 공격 탐지까지 확장 가능하며, 현업에서는 Snort가 백그라운드 IDS 엔진 역할을 맡고 관제 담당자는 그 위에 연동된 별도 모니터링 UI 툴에서 업무를 수행한다.