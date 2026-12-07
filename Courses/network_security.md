# 🛡️ 네트워크 보안

**커리큘럼**

1. [트래픽 흐름 이해](#01-트래픽-흐름-이해)
    - [네트워크 주소](#1-네트워크-주소)
    - [전송모드](#2-전송모드)
    - [계층별 장비](#3-계층별-장비)
    - [DNS(Domain Name System)](#4-dnsdomain-name-system)
    - [트래픽 흐름](#5-트래픽-흐름)

---

## 01. 트래픽 흐름 이해

네트워크 보안
- Day 1. 네트워크 일반(개요)
- Day 2~3. TCP/IP 스택 프로토콜 패킷분석 => Wireshark
- Day 4~5. 네트워크 공격 패킷 분석
    - 네트워크 공격 실습
- Day 6~7. NIDS 관제룰

### 1) 네트워크 주소

OSI 7 Layer
| 계층 | 주소 | 구성 |
| --- | --- | --- |
| 2계층 | MAC Address | 제조회사 + 일련번호 |
| 3계층 | IP Address | 네트워크 ID + 호스트 ID |
| 4계층 | Port number | - |
| 7계층 | FQDN | 호스트명 + 도메인명 |

> MAC / IP / FQDN 모두 **그룹주소 + 고유번호(명)** 구조이다.

- **논리적 주소(3계층 주소, IP)**
    - 예시
        - Appletalk
        - IPX
        - IP
    - IP address 구성 = Network ID(그룹주소) + Host ID(일련번호)
    - Subnet Mask 기능: IP address의 Network ID와 Host ID를 구분한다.
    - IP address & Subnet mask = Network ID (255는 1, &는 곱셈으로 생각)

    ```
      192.168.1.10
    & 255.255.255.0
    ---------------
      192.168.1.0    ← Network ID
    ```
    - cmd → ipconfig
        - 유선 LAN 카드: 이더넷 어댑터 이더넷
        - 무선 LAN 카드: 무선 LAN 어댑터 Wi-Fi
    - 실행 → ncpa.cpl → 활성화된 네트워크 더블클릭 → 속성 → 인터넷 프로토콜 버전 4(TCP/IPv4) → 속성<br>
    ```
    IPv4 주소 . . . . . . . . . : 192.168.200.131
    서브넷 마스크 . . . . . . . : 255.255.255.0
    ```
    → 192.168.200.0 망의 131번째 PC이다.

- **내부망과 외부망**
    - 송신자: 데이터를 보내는 측 / 수신자: 데이터를 받는 측
    - 내부망: 송수신지의 네트워크 ID가 동일
    - 외부망: 송수신지의 네트워크 ID가 다름
    - 수신지의 컴퓨터가 내부망에 있는지 외부망에 있는지를 결정하는 것은 송신자 **컴퓨터의 운영체제**가 한다.
        - 내 컴퓨터에서 네트워크 관련 업무는 운영체제가 담당한다.
    - 예) A(192.168.1.10) → B(192.168.1.20)는 내부망, A → C(192.168.5.10)는 외부망

- **물리적 주소(2계층 주소, MAC)**
    - Network Interface Card(NIC; LAN 카드) 또는 Ethernet Card에 부여되는 주소(LAN 카드에 부여된 주소)
        - LAN 카드의 종류
            - Token Ring
            - FDDI
    - 데이터링크 계층의 MAC 계층에서 사용하는 **48비트** 하드웨어 주소
        - Ethernet Card에 부여된 주소 = MAC 주소
        - 한 자리= 4bit * 12자리 = 48비트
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
    
    - 앞 24비트: 제조회사 식별번호(OUI) / 뒤 24비트: 카드의 일련번호
        - 예) 물리적 주소 . . . . . . . . : `04-EC-D8-A3-4D-DC`
        - 대표적인 제조회사 식별번호: Intel `00-A0-C9`, 3Com `00-50-DA`, Realtek `00-40-D0`
        - 설명을 보고 Intel에서 만든 LAN카드이고, A3-4D-DC번째 만들어낸 LAN카드이다.
        - 제조사 코드(Vendor Code) 관리 기관: IEEE
    - **7번째 비트**
        - **U/L 비트**(Universally / Locally Administered): 주소의 관리 주체를 지정
            - 0: 전역 관리(Universal) - IEEE가 공식적으로 할당한 일반적인 고유 MAC 주소
            - 1: 지역 관리(Local) - 사용자가 소프트웨어적으로 변경하거나 가상 환경 등에서 임의로 할당해 사용하는 주소

- **FQDN(Fully Qualified Domain Name, 7계층 주소)**
    - Host Name + Domain Name
        - 서버들의 호스트 명은 프로토콜 명을 쓰고 있다. → 서버에 접속하지 않아도 기능을 클라이언트에게 알려준다.
    - 예) `www.test.com` → 호스트명 `www` + 도메인명 `test.com` (같은 도메인에 `ftp`, `smtp`, `gildong` 등)

- **MAC/IP/FQDN Address**

    <div align="center">

    $$\displaystyle \left. \substack{ \displaystyle \text{(2계층) MAC 주소 구성} = \text{제조회사} + \text{일련번호} \cr \displaystyle \text{(3계층) IP 주소 구성} = \text{네트워크ID} + \text{호스트ID} \cr \displaystyle \text{(7계층) FQDN 주소 구성} = \text{호스트명} + \text{도메인명} } \right\rbrace \text{그룹주소} + \text{고유번호(명)}$$

    </div>

    - 예)
        - Client PC A: `192.168.1.10` / `1111.2222.3333`
        - Server B: `www.test.com` / `192.168.1.20` / `3333.4444.5555`

- **DNS와 ARP**
    - 네트워크 주소 관련 서비스 프로토콜: `DNS`, `ARP`, `DHCP`, `NAT`
        - 네트워크 보안에서는 네트웨크 프로토콜의 취약점을 이용한 공격을 파악해야 한다.
            1. 프로토콜의 운영 체계를 이해해야 한다.
            2. 취약점 확인
            3. 대응 방안
        - 네트워크 보안 = 네트워크 해킹 기술 + 대응방안
    - DNS: Hostname(`www`) → IP Address(`192.168.200.3`)
        - 문자 주소를 기반으로 (수신지) IP를 찾아주는 것
        - IP를 기반으로 문자 주소를 찾아주는 것
    - ARP: IP Address(`192.168.200.3`) → MAC Address(`00-00-E8-CD-03-E0`)
        - IP를 기반으로 (수신지) MAC Address를 찾아주는 것
        - RARP: MAC Address를 기반으로 IP를 찾아주는 것
    - DHCP
    - NAT

- **포트번호(4계층 주소)**
    - 데이터 송수신 번호, 서비스 번호 또는 애플리케이션 번호(프로그램에 부착된 번호)
    - 애플리케이션에 부착해 전송한다.
    - 포트 번호는 $2^{16}$개(0~65535)이다.
        - 묵시적인 규칙이다.
            | 구분 | 범위 | 설명 |
            | --- | --- | --- |
            | Well-Known Port(Server Programme) | 0 ~ 1023 | ICANN이 특정 애플리케이션용으로 미리 예약한 포트 <br>관리자가 세팅해 놓는다.<br>영구적인 성향이 강하기 때문에 static 성향이 강하다. <br>(클라이언트들에게) 잘 알려진 port |
            | Registered Port | 1024 ~ 49151 | 신규 애플리케이션에 등록해서 사용할 수 있는 포트<br>public 하게 사용할 신규 서버 애플리케이션은 IANA에 가서 등록해야 한다. 내부 서버용 애플리케이션은 IANA에 갈 필요는 없다. |
            | Dynamic Port(Client Programme) | 49152 ~ 65535 | **운영체제**가 부여하는 동적 포트<br>개인적인 목적으로 사용 가능<br>임시로 수거했다가 다시 배정할 수 있기 때문에 동적 포트라고 한다. |
        - 크롬을 실행해서 3개의 탭을 실행하면 3개의 프로그램처럼 느껴지지만, 작업관리자에서 종료하면 다 같이 종료되기 때문에 1개의 프로그램처럼 느껴진다.
    - 송신: 송신지 `192.168.10.10:50010` → 수신지(Web Server) `200.10.10.10:80`

        ```mermaid
        flowchart LR
            subgraph PC["PC 192.168.10.10"]
                P1["Port 50010"]
            end
            NET(("Internet"))
            subgraph WEB["Web Server 200.10.10.10"]
                P2["Port 80"]
            end
            P1 -- "송신지 192.168.10.10:50010<br>수신지 200.10.10.10:80" --> NET --> P2
            linkStyle 0,1 stroke:#c00000,stroke-width:3px
        ```

    - 수신(응답): 송신지 `200.10.10.10:80` → 수신지 `192.168.10.10:50010` (송/수신지가 뒤바뀜)

        ```mermaid
        flowchart RL
            subgraph WEB["Web Server 200.10.10.10"]
                P2["Port 80"]
            end
            NET(("Internet"))
            subgraph PC["PC 192.168.10.10"]
                P1["Port 50010"]
            end
            P2 -- "송신지 200.10.10.10:80<br>수신지 192.168.10.10:50010" --> NET --> P1
            linkStyle 0,1 stroke:#c00000,stroke-width:3px
        ```
    - 컴퓨터 1동 APT 65536세대
        - 192.168.1.10 번지
        - 192.168.1.10:80 → 80: 포트 번호까지 적어줘야 정확하게 배달할 수 있다.
    - 포트 번호 vs ProcessID
        - 계산기: ProcessID가 부착되어 있다.
        - 크롬: 
            - ProcessID가 부착되어 있다.
            - 포트번호가 부착되어 있다.
        - 두 프로그램 사이에 데이터 통신을 주고 받으며 작업을 하면 포트번호를 부여받아야 하지만, 단독으로(stand-alone) 처리되는 경우 포트번호가 부착되지 않는다. 
        - Q. ms word는 포트번호가 필요할까?<br>
          A. 클라우드를 사용하지 않는 경우 포트 번호가 없겠지만, ms365와 같은 프로그램에서 사용하면 포트번호도 부착되어서 관리한다.
        - Q. 멜론은 포트번호가 필요할까?<br>
          A. 멜론 서버로부터 데이터를 주고 받으므로 포트 번호가 필요하다.
        - Q. 내 컴퓨터에 설치되어 있는 모든 프로그램들은 포트번호를 반드시 가지고 있다.( O, X )
          A. X. 포트 번호가 있는 프로그램도 있고, 없는 프로그램도 있다.

- Q. Apache 포트 번호를 관리자가 8,000번으로 세팅해도 된다?<br>
  A. 관리자가 설정하기 때문에 세팅은 해도 되지만, 클라이언트는 헷갈릴 것이다. <br>
    → 원활한 웹서비스가 제공되지 못할 것이다.<br>
    하지만 홈페이지 리뉴얼을 하는 경우, 고객들이 리뉴얼 과정을 볼 수 있으므로 일시적으로 8000번으로 포트변경을 변경할 수 있다. <br>
    → 이 경우 http:www.naver.com:8000으로 수동으로 입력해줘야 한다.

- C:\Windows\System32\drivers\etc\services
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

    - 일반적으로 ~번 포트로 정의되어 있다.

### 2) 전송모드

| 모드 | 관계 |
| --- | --- |
| Unicast | 1 : 1 |
| Broadcast | 1 : m (불특정 다수) |
| Multicast | 1 : n (특정 다수) |

- 전송모드는 송신지 개수(항상 1개)와 수신지 개수를 기준으로 한다.
- 보안 관제 => packet 분석, log 분석

- **Unicast**
    - 클라이언트(192.168.1.10 / 1111.2222.1111)가 서버 `www.test.com`(192.168.1.20 / 1111.2222.2222)에 `get www.test.com` 전송
    - 패킷의 각 필드를 채우는 주체
    - 등기 우편
        - 보내는 사람(송신지 주소)
        - 받는 사람(수신지 주소)
        - 편지 주소에는 문자주소가 기입되지 않는다. 편지 주소에는 L4주소(Port), L3주소(IP), L2주소(MAC Address)가 반드시 포함되어야 한다.
            | 필드 | 값 | 채우는 방법 |
            | --- | --- | --- |
            | 수신 Port | 80 | ❶ OS |
            | 송신 Port | 50030 | OS |
            | 수신 IP | 192.168.1.20 | ❷ DNS |
            | 송신 IP | 192.168.1.10 | - |
            | 송신지 MAC | 1111.2222.1111 | - |
            | 수신지 MAC | 1111.2222.2222 | ❸ ARP |

- **Broadcast**
    - Broadcast IP 주소
        - 가상 주소
        - 시스템/애플리케이션 운영 시 사용하는 주소
            - 시스템: 운영체제(PC, 라우터, 스위치, 방화벽 → 모든 네트워크 장비에도 운영체제가 있다.)
        - 운영체제 설치할 때 자동으로 할당된다.
        - Limited Broadcast(local broadcast; BIP): `255.255.255.255`
            - 애플리케이션 운영할 때 사용
            - 브로드캐스트는 절대 문 밖을 넘어가서는 안 된다(원칙).
        - Directed Broadcast: `192.168.1.255/24`
            - 데이터 전송할 때 사용
            - 그러나 비연속 네트워크일 경우 문 밖을 나가서 데이터를 전달해야 하면, Directed Broadcast를 이용한다.
        - 수신지 주소에 브로드캐스트 주소가 들어있는 것을 브로드캐스트 패킷이라고 한다.
    - Broadcast MAC 주소(BMAC): `FFFF.FFFF.FFFF` (`FF-FF-FF-FF-FF-FF`, `FF:FF:FF:FF:FF:FF`)
    - 유니캐스트인즈 브로드캐스트인지는 수신지 주소를 보고 결정해야 한다.
    
        | 수MAC | 송MAC | 송IP | 수IP | 송Port | 수Port | 전송데이터 |
        | --- | --- | --- | --- | --- | --- | --- |
        | **FFFF.FFFF.FFFF** | 1111.2222.1111 | 192.168.1.10 | **255.255.255.255** | 67 | 68 | DHCP Data |

        ```mermaid
        flowchart RL
            APP["DHCP APP<br>DHCP Server<br>IP 192.168.1.10<br>MAC 1111.2222.1111"]
            subgraph PKT["Broadcast 패킷"]
                direction RL
                DATA["전송데이터<br>DHCP Data"]
                PORT["송Port 67<br>수Port 68"]
                BIP["수IP<br>255.255.255.255"]
                BMAC["수MAC<br>FFFF.FFFF.FFFF"]
            end
            CL["클라이언트<br>(모든 호스트)"]

            APP -- "① 애플리케이션이<br>데이터 생성" --> DATA
            DATA -- "② OS가<br>포트번호 부착" --> PORT
            PORT -- "③ 브로드캐스트 서비스<br>→ BIP" --> BIP
            BIP -- "④ BIP → BMAC" --> BMAC
            BMAC == "전송" ==> CL

            classDef bc fill:#d9d9d9,stroke:#555,color:#000
            class BIP,BMAC bc
            linkStyle 0,1,2,3 stroke:#4caf50,stroke-width:2px
            linkStyle 4 stroke:#c00000,stroke-width:3px
        ```

    - 브로드캐스트 전송 예제

        | 수신IP | 송신IP | 송신지MAC | 수신지MAC |
        | --- | --- | --- | --- |
        | **255.255.255.255** | 192.168.1.10 | 1111.2222.1111 | **FFFF.FFFF.FFFF** |

        ```mermaid
        flowchart LR
            S["<b>송신자</b><br>IP#nbsp;192.168.1.10<br>MAC#nbsp;1111.2222.1111<br>─────────<br><b>BIP#nbsp;255.255.255.255</b><br><b>BMAC#nbsp;FFFF.FFFF.FFFF</b>"]
            SW{{"SWITCH"}}
            H1["IP#nbsp;192.168.1.20<br>MAC#nbsp;1111.2222.2222<br>─────────<br><b>BIP#nbsp;255.255.255.255</b><br><b>BMAC#nbsp;FFFF.FFFF.FFFF</b>"]
            H2["IP#nbsp;192.168.1.30<br>MAC#nbsp;1111.2222.3333<br>─────────<br><b>BIP#nbsp;255.255.255.255</b><br><b>BMAC#nbsp;FFFF.FFFF.FFFF</b>"]
            H3["IP#nbsp;192.168.1.40<br>MAC#nbsp;1111.2222.4444<br>─────────<br><b>BIP#nbsp;255.255.255.255</b><br><b>BMAC#nbsp;FFFF.FFFF.FFFF</b>"]

            S -- "수MAC FFFF.FFFF.FFFF<br>수IP 255.255.255.255" --> SW
            SW -- "Flooding" --> H1
            SW -- "Flooding" --> H2
            SW -- "Flooding" --> H3

            classDef host stroke:#4caf50,stroke-width:3px
            classDef sw fill:#d9d9d9,stroke:#555,color:#000
            class S,H1,H2,H3 host
            class SW sw
            linkStyle 0,1,2,3 stroke:#c00000,stroke-width:2px
        ```

        - 송신자는 수신IP에 BIP(`255.255.255.255`), 수신지MAC에 BMAC(`FFFF.FFFF.FFFF`)을 넣어 보낸다.
        - 스위치는 수신지MAC이 브로드캐스트 주소이므로, 송신 포트를 제외한 모든 포트로 프레임을 보낸다(Flooding).
        - 모든 호스트는 자기 고유 IP/MAC 외에 BIP/BMAC도 자기 주소로 가지고 있다(초록 테두리). 그래서 수신지 주소가 자기 주소와 일치한다고 보고 프레임을 받아들인다.

- **Multicast**
    - Multicast IP 주소(MIP): `224 ~ 239.X.X.X` (예: `230.10.10.10`)
        - 가상 주소
        - 시스템/애플리케이션 운영할 때 사용하는 주소
        - 운영체제 / 애플리케이션 설치할 때 자동 할당
    - 같은 멀티캐스트 그룹(예: 방송 시청자 `227.154.65.50`)에 가입한 호스트만 수신한다.
    - Multicast MAC 주소(MMAC) 형식: `0100.5EXX.XXXX`
        - IP 주소의 하위 23비트를 MAC 주소 뒤 23비트에 매핑
        - 예) `227.154.65.50` → `0100.5E1A.4132`

            ```
            227.154.65.50 = 11100011.1|0011010.01000001.00110010
                                        └─ 하위 23비트 ─┘
            MAC = 01-00-5E-(0)0011010-01000001-00110010 = 01-00-5E-1A-41-32
            ```
        - 16진수로 표현할 수 있는 것은 24비트까지 -> `0100.5E`로 시작한다고 해서 무조건 멀티캐스트 패킷이라고 할 수 없다. -> 수신IP 주소로 결정해야 한다.


    - 멀티캐스트 전송 예제

        | 수신IP | 송신IP | 송신지MAC | 수신지MAC |
        | --- | --- | --- | --- |
        | **227.154.65.50** | 200.10.10.10 | 2222.4444.6666 | **0100.5E1A.4132** |

        ```mermaid
        flowchart LR
            S["<b>송신자 (방송 서버)</b><br>IP#nbsp;200.10.10.10<br>MAC#nbsp;2222.4444.6666"]
            H1["IP#nbsp;192.168.1.10<br>MAC#nbsp;1111.2222.1111<br>─────────<br><b>MIP#nbsp;227.154.65.50</b><br><b>MMAC#nbsp;0100.5E1A.4132</b>"]
            H2["IP#nbsp;192.168.1.20<br>MAC#nbsp;1111.2222.2222"]
            H3["IP#nbsp;192.168.1.30<br>MAC#nbsp;1111.2222.3333<br>─────────<br><b>MIP#nbsp;227.154.65.50</b><br><b>MMAC#nbsp;0100.5E1A.4132</b>"]
            H4["IP#nbsp;192.168.1.40<br>MAC#nbsp;1111.2222.4444"]

            S -- "수신 (그룹 가입)" --> H1
            S -. "폐기" .-> H2
            S -- "수신 (그룹 가입)" --> H3
            S -. "폐기" .-> H4

            classDef member stroke:#4caf50,stroke-width:3px
            classDef other stroke:#999,color:#777
            class H1,H3 member
            class H2,H4 other
            linkStyle 0,2 stroke:#1f5fa8,stroke-width:3px
            linkStyle 1,3 stroke:#999,stroke-width:1px
        ```

        - 송신자는 수신IP에 멀티캐스트 그룹 주소(`227.154.65.50`), 수신지MAC에 이를 매핑한 MMAC(`0100.5E1A.4132`)을 넣어 보낸다.
        - 방송을 시청 중인 호스트(192.168.1.10, 192.168.1.30)는 그룹에 가입해 MIP/MMAC을 자기 주소로 가지고 있다(초록 테두리). 그래서 프레임을 받아들인다.
        - 그룹에 가입하지 않은 호스트(192.168.1.20, 192.168.1.40)는 수신지 주소가 자기 주소와 다르므로 프레임을 버린다.
        - 브로드캐스트는 모든 호스트가 받지만, 멀티캐스트는 그룹에 가입한 특정 다수만 받는다.
```
C:\Users\EZ>arp -a

인터페이스: 192.168.200.131 --- 0xa
  인터넷 주소           물리적 주소           유형
  192.168.200.112       7c-0a-3f-49-f4-20     동적
  192.168.200.128       c8-12-0b-51-90-bc     동적
  192.168.200.254       bc-e0-01-4d-75-b7     동적
  192.168.200.255       ff-ff-ff-ff-ff-ff     정적
  224.0.0.22            01-00-5e-00-00-16     정적
  224.0.0.251           01-00-5e-00-00-fb     정적
  224.0.0.252           01-00-5e-00-00-fc     정적
  239.255.255.250       01-00-5e-7f-ff-fa     정적
  255.255.255.255       ff-ff-ff-ff-ff-ff     정적
  ```
- arp -a: **ARP 캐시 테이블**(IP 주소와 MAC 주소의 대응 관계를 저장한 테이블)을 확인하는 명령어이다.
    - 192.168.200.255: direct broadcast
    - 255.255.255.255: local broadcast
    - 224.0.0.22: multicast address
    - 224.0.0.251: multicast address
    - 224.0.0.252: multicast address
    - 239.255.255.250: multicast address
    - 총 2개의 브로드캐스트 주소와 4개의 멀티캐스트 주소가 있다.

- **주소 정리**
    - Unicast IP / MAC: `192.168.1.10` / `1111.2222.1111`
    - Broadcast IP / MAC: `255.255.255.255` / `ffff.ffff.ffff`, `192.168.1.255` / `ffff.ffff.ffff`
    - Multicast IP / MAC
        - `224.0.0.22`(IGMPv3) / `01-00-5e-00-00-16`
        - `239.255.255.250`(Device discovery) / `01-00-5e-7f-ff-fa`

- **ARP(Address Resolution Protocol)**
    - IP 주소에 대응되는 MAC 주소를 조회·변환해 주는 서비스
    - ARP 패킷 종류
        - ❶ ARP request: 송신지가 수신지의 MAC 주소를 조회하기 위해 보내는 질의 패킷, **브로드캐스트** 방식
        - ❷ ARP reply: ARP request에 대한 응답 패킷, **유니캐스트** 방식
    - **ARP Cache Table**: IP 주소와 MAC 주소의 대응 관계를 저장한 테이블
        - 확인 명령어: `arp -a`
        - 유형: 동적(학습된 항목) / 정적(브로드캐스트·멀티캐스트 주소 등)

### 3) 계층별 장비

- **Forwarding과 Flooding**
    - Forwarding: 하나의 송신지 포트에서 하나의 수신지 포트로 트래픽 전송
    - Flooding: 송신지 포트를 제외한 나머지 포트들로 트래픽 전송

| 장비 | 계층 | 기준 | 동작 |
| --- | --- | --- | --- |
| Switch | 2계층 | MAC Address Table (목적지 MAC → 출구번호) | 테이블에 있으면 Forwarding, 없으면(예: D.M) Flooding |
| Router | 3계층 | Routing Table (목적지 네트워크 → 출구번호) | 테이블에 있으면 Forwarding, 없으면(예: 192.168.4.10) 폐기 |
| Hub | 1계층 | 없음 | 항상 송신 포트를 제외한 모든 포트로 전송(Flooding) |

- **Media Translation**
    - 3계층 이상의 장비에서 처리
    - 패킷이 출발지에서 목적지까지 가는 동안 3계층 장비를 거칠 때마다 L2 헤더(프레임 헤더)를 변경
        - 3계층 주소(IP 주소): 변환 없음
        - 2계층 주소: 스위칭 환경에 따라 변환
    - 예) PC_1(172.16.21.7) → RouterA → RouterB → FTP(172.16.34.250)

        | 구간 | Source IP | Destination IP | Source MAC | Destination MAC |
        | --- | --- | --- | --- | --- |
        | PC-1 → RA | 172.16.21.7 | 172.16.34.250 | 6666 | 2222 |
        | RA → RB | 172.16.21.7 | 172.16.34.250 | 9999 | 3333 |
        | RB → FTP | 172.16.21.7 | 172.16.34.250 | 7777 | 5555 |

    - 외부망으로 보낼 때 송신 호스트는 수신지 MAC 자리에 **게이트웨이(라우터) MAC(R.M)** 을 넣는다.
        - 예) A(192.168.1.10) → 192.168.5.10: 송MAC `A.M`, 수MAC `R.M`

### 4) DNS(Domain Name System)

- **DNS 주소 조회 방법**
    - 정방향 조회: 문자 주소를 기반으로 IP 주소를 조회
    - 역방향 조회: IP 주소를 기반으로 문자 주소를 조회
- DNS 클라이언트: DNS 서버에게 DNS 서비스를 제공받는 컴퓨터 (예: DNS `192.168.1.253`이 설정된 PC)
    - DNS Query: DNS 클라이언트가 DNS 서버에게 보내는 질의 메시지
    - DNS Response: DNS 서버가 DNS 클라이언트에게 보내는 응답 메시지
- **DNS Cache Table**
    - FQDN과 IP 주소의 대응 관계를 저장한 테이블
    - 운영체제는 DNS 서버로부터 도메인 네임에 대한 IP 주소를 응답받으면 해당 내용을 DNS 캐시 테이블에 반영
    - 확인 명령어: `ipconfig /displaydns`
- **Hosts 파일**
    - 도메인 이름을 특정 IP 주소로 직접 매핑해 주는 로컬 설정 파일
    - DNS 서버보다 먼저 참조되는 이름 해석 파일
    - 경로: `C:\Windows\System32\drivers\etc\hosts`
        - 예) `192.168.10.30  www.open.net`

### 5) 트래픽 흐름

- **내부망 트래픽 흐름**
    1. DNS를 이용하여 **수신지 IP 주소 조회**
        - ⓐ DNS 캐시 조회 (`ipconfig /displaydns`)
        - ⓑ Hosts 파일 조회 (`\windows\system32\drivers\etc\hosts`)
        - ⓒ DNS 서버 이용 (DNS Request/Response)
    2. 송신자 서브넷 마스크를 이용하여 수신지가 **내부망**/외부망에 존재하는지 확인
        - `192.168.1.10 & 255.255.255.0 = 192.168.1.0`, `192.168.1.20 & 255.255.255.0 = 192.168.1.0` → 같으므로 내부망
    3. **수신지 MAC 주소 조회**
        - ARP 캐시 조회 (`arp -a`)
        - 없으면 ARP Request/Reply 이용 → ARP 캐시 테이블에 `192.168.1.20 1111.2222.2222` 저장
    4. 수신지로 트래픽 전송

        | 수MAC | 송MAC | 송IP | 수IP | 송Port | 수Port | 전송데이터 |
        | --- | --- | --- | --- | --- | --- | --- |
        | 1111.2222.2222 | 1111.2222.3333 | 192.168.1.10 | 192.168.1.20 | 50030 | 80 | Get /www.test.com |

- **외부망 트래픽 흐름**
    1. DNS를 이용하여 수신지 IP 주소 조회 (내부망과 동일) → `172.16.2.10`
    2. 송신자 서브넷 마스크를 이용하여 수신지가 내부망/**외부망**에 존재하는지 확인
        - `192.168.1.10 & 255.255.255.0 = 192.168.1.0`, `172.16.2.10 & 255.255.255.0 = 172.16.2.0` → 다르므로 외부망
    3. **GateWay의 MAC 주소 조회**
        - ARP 캐시 조회 → `192.168.1.1 4444.5555.6666`
        - 없으면 ARP Request/Reply 전송
    4. **Media Translation** 방법으로 수신지로 트래픽 전송

        | 수MAC | 송MAC | 송IP | 수IP | 송Port | 수Port | 전송데이터 |
        | --- | --- | --- | --- | --- | --- | --- |
        | 4444.5555.6666 | 1111.2222.3333 | 192.168.1.10 | 172.16.2.10 | 50030 | 80 | Get /www.test.com |
