# 클라우드 보안

- 주교재
    - AWS로 시작하는 인프라 구축의 정석/ 나카가키 겐지 지음 | 김모세 옮김(제이펍)
- 참조교재 
    - 그림으로 이해하는 AWS 구조와 기술/ 오가사와라 시게타카,성창규(길벗)
    - 그림과 작동 원리로 쉽게 이해하는 AWS 구조와 서비스 / 우에노 후미아키 외/양현 외(위키북스)
- 참조 사이트 : AWS 도큐먼트(docs.aws.amazon.com)
AWS 자습서(aws.amazon.com/ko/getting-started/hands-on)


# 📑 목차
- [1. AWS 시작하기](#aws-start)
- [2. AWS 계정 만들기](#aws-account)
- [3. 안전한 조작 준비하기](#aws-iam)
- [4. 가상 네트워크 만들기](#aws-network)
- [5. &#91;점프&#93; 서버 준비하기](#aws-ec2)
- [6. 웹 서버 준비하기](#aws-web)
- [7. 로드 밸런서 준비하기](#aws-elb)
- [8. 데이터베이스 서버 준비하기](#aws-db)
- [9. 이미지 저장 장소 준비하기](#aws-s3)
- [10. 커스텀 도메인과 DNS 준비하기](#aws-dns)
- [14. 서비스 모니터링하기](#aws-monitoring)
- [15. 요금 확인하기](#aws-billing)
- [16. 부록](#aws-appendix)
- [17. 부록A - 그 외 서비스](#aws-etc)
- [18. 부록B - AWS 보안 개요](#aws-security)
- [부록C. 지속적 학습 및 자격증 취득 팁](#aws-cert)

# <a id="aws-start"></a>1. AWS 시작하기

- AWS 개요
- 클라우드
- AWS 제공 솔루션
- AWS Global 인프라

## AWS 개요

- AWS는 Amazon Web Service사가 제공하는 클라우드 플랫폼이다.
- 애플리케이션을 구축하고 운영하는 환경을 **인프라스트럭처**(infrastructure)라고 부른다. AWS는 이러한 인프라스트럭처를 구축하는 다양한 **AWS서비스**(기능 그룹)를 제공한다.

![1798432616252](image/cloud_security/1798432616252.png)

- 클라우드 컴퓨팅 서비스 ★
    - **인터넷 기반의 IT 리소스** 접근
    - 다양한 **하드웨어 및 소프트웨어 리소스** 제공
    - **온디맨드(On-Demand) 방식**의 신속한 리소스 배포
    - 사용량 기반의 **종량 요금제(Pay-as-you-go)**

> ※ 용어: 온프레미스<br>
> - 서버 같은 장비를 회사가 직접 사서 회사 안(자체 전산실이나 데이터센터)에 두고 운영하는 방식<br>
>
> 생각해보기: 클라우드 컴퓨팅 VS. 온프레미스

## 클라우드

**클라우드**(cloud; **클라우드 컴퓨팅**)는 인터넷 등 네트워크를 통해 서버, 스토리지, 네트워크와 같은 컴퓨터 리소스를 서비스로 제공하는 비즈니스를 말한다.

### AWS vs On-premise

| 구분 | 온프레미스 | 클라우드 |
| --- | --- | --- |
| 인프라 | 직접 소유 및 관리 | 서비스 제공업체의 인프라 활용 |
| 리소스 확보 | 계획, 구매 및 설치 | 온디맨드 방식의 신속한 배포 |
| 용량 산정 | 미래 수요를 예측하여 사전 확보 | 수요에 따른 유연한 리소스 조정 |
| 비용 구조 | 초기 투자 비용(CapEx) 중심 | 운영 비용(OpEx) 중심 |
| 물리적 인프라 관리 | 고객이 직접 관리 | 클라우드 제공업체가 관리 |
| 비즈니스 민첩성 | 상대적으로 제한적 | 신속한 요구사항 대응 가능 |

### 소유(온프레미스)

**소유**는 모든 리소스를 기업 안에서 관리하는 방식이다.
![1798432599111](image/cloud_security/1798432599111.png)

### 임대

컴퓨터 리소스를 소유하기란 매우 어려운 만큼 대안으로 **임대**(rent)라는 형태가 등장했다.

### 클라우드

**클라우드**를 이용하면 컴퓨터 리소스를 시간 단위 또는 분 단위로 임대할 수 있다.
![1798432584489](image/cloud_security/1798432584489.png)

### 컴퓨터 리소스 확보 방법 비교

| 항목 | 소유 | 임대 | 클라우드 |
| :---: | :---: | :---: | :---: |
| **초기 투자** | 매우 높음 | 높음 | **낮음** |
| **조달 기간** | 수 주~수개월 | 수 시간~수일 | **수 분** |
| **운용 비용** | 매우 높음 | **낮음** | **낮음** |
| **운용 후 증감** | 어려움 | 약간 어려움 | **간단함** |
| **독립성** | **높음** | 약간 낮음 | 약간 낮음 |

### 클라우드의 장점

#### 고정 비용 → 변동 비용
소유 형태에서는 초기에 수천만 원에서 수억 원에 달하는 투자를 하고 3~5년에 걸쳐 투자 비용을 회수했다. 그러나 클라우드 형태에서는 매월 수십만 원에서 수백만 원만 지불한다. 

#### 규모의 경제
클라우드 제공자는 이용자를 모아 거대한 시스템을 구축한다. 기기를 대량 구매할 수 있으므로 개별 이용자의 비용은 낮아진다.

#### 성장을 고려한 용량 예측 불필요

클라우드는 기기를 간단히 늘리고 줄일 수 있다. 처음엔 작은 규모로 시작했다가 사업의 성장과 함께 규모를 늘릴 수 있어 불필요한 낭비가 사라진다.

#### 검증 및 개발 기간 단축

#### 데이터센터 유지 보수 불필요

#### 글로벌 전개 가능

### 클라우드 컴퓨팅 서비스 모델

![1798432548998](image/cloud_security/1798432548998.png)

| 구분 | 주요 개념 | AWS 서비스 예시 |
| --- | --- | --- |
| IaaS | 서버, 네트워크, 스토리지 등 인프라 제공 | EC2, EBS, VPC |
| PaaS | 애플리케이션 실행 및 개발을 위한 관리형 플랫폼 제공 | Elastic Beanstalk |
| SaaS | 완성된 소프트웨어를 서비스 형태로 제공 | Amazon QuickSight |

클라우드라고 해도 제공하는 서비스 수준에 따라 그 형태는 다양하다.
![1798432531310](image/cloud_security/1798432531310.png)

#### IaaS

IaaS(Infrastructure as a Service)는 인프라스트럭처 부분, 다시 말해 서버나 네트워크를 임대 형식과 마찬가지의 서비스로 제공한다.

![1798432517264](image/cloud_security/1798432517264.png)

#### PaaS

PaaS(Platform as a Service)는 애플리케이션을 작동하는 데 필요한 플랫폼(웹 서버, 데이터베이스 등) 자체를 서비스로 제공한다.

![1798432475562](image/cloud_security/1798432475562.png)

#### SaaS

SaaS(Software as a Service)는 클라우드 제공자가 전용 애플리케이션까지 제공한다.

![1798432466425](image/cloud_security/1798432466425.png)

### 클라우드 컴퓨팅의 주요 서비스

![1798432438592](image/cloud_security/1798432438592.png)

## AWS 제공 솔루션

AWS가 제공하는 문서에는 IT 시스템의 종류를 솔루션이라 정의한다.

### 엔터프라이즈 애플리케이션

**엔터프라이즈 애플리케이션**(enterprise application)이란 서버, 데이터베이스, 네트워크 장비 등을 조합해서 만든 하나의 대규모 시스템이다. 
![1798432385125](image/cloud_security/1798432385125.png)

### 서버리스 애플리케이션

서버리스 애플리케이션(serverless application)은 애플리케이션을 움직이는 인프라스트럭처를 AWS 기능으로 모두 관리하는 시스템이다.
![1798432408591](image/cloud_security/1798432408591.png)

### AI와 머신러닝

AI나 머신러닝에서는 대량의 데이터를 고성능 서버로 분석하고 특정한 문제를 해결하는 모델을 만든다.
![1798432306822](image/cloud_security/1798432306822.png)

### 이 책에서 다루는 AWS 서비스 목록

| 카테고리 | 서비스명 | 설명 | 장 |
| :---: | :---: | --- | :---: |
| **컴퓨팅** | EC2 | 리눅스나 윈도우 등을 작동하는 서버 | 5장, 6장 |
| **스토리지** | S3 | 대량의 데이터를 안전하게 보존하는 저장소 | 9장 |
| **데이터베이스** | ElastiCache | 레디스나 멤케시드 등 캐시 서비스를 작동하는 서버 | 12장 |
| **데이터베이스** | RDS | MySQL이나 Oracle 등 데이터베이스를 작동하는 서버 | 8장 |
| **관리 및 거버넌스** | CloudWatch | AWS로 구축한 서비스의 모니터링 수행 | 14장 |
| **보안, 자격 증명 및 규정 준수** | Identity and Access Management(IAM) | AWS의 리소스를 사용하기 위한 사용자 및 권한을 설정 | 3장 |
| **보안, 자격 증명 및 규정 준수** | Certificate Manager | SSL 서버 증명서 관리 | 10장 |
| **네트워킹 및 컨텐츠 전송** | Elastic Load Balancing | 대량의 요청을 효율적으로 받는 시스템 | 7장 |
| **네트워킹 및 컨텐츠 전송** | Route 53 | 인터넷에서의 도메인명 해결을 수행하는 시스템 | 10장 |
| **네트워킹 및 컨텐츠 전송** | VPC | 가상 네트워크 인프라스트럭처 구축 | 4장 |
| **고객 참여(customer engagement)** | Simple Email Service | 이메일 송수신 | 11장 |
| **청구 및 비용 관리** | Billing and Cost Management | 월별 운용 비용 관리 | 15장 |
| **청구 및 비용 관리** | Pricing Calculator | AWS 이용 예상 견적 계산 | 15장 |

### 구성 예시

![1798432219132](image/cloud_security/1798432219132.png)

![1798432206475](image/cloud_security/1798432206475.png)

![1798432183519](image/cloud_security/1798432183519.png)

- 온프레미스와 AWS를 함께 사용하는 구성

![1798432159056](image/cloud_security/1798432159056.png)

![1798432104008](image/cloud_security/1798432104008.png)

## AWS Global 인프라 ★

- AWS 글로벌 데이터센터의 구성 및 운영 방식
- 리전(Region)과 가용 영역(Availability Zone, AZ)의 개념 및 관계
    - 리전: 가용 영역을 2개 이상 모아 놓은 것
    - 가용 영역: 데이터 센터를 1개 이상 모아 놓은 것
- 물리적으로 분리된 가용 영역을 기반으로 하는 인프라 구성
- AWS Management Console을 통한 리전 선택 및 리소스 배포
- 서비스 이용자의 위치와 네트워크 지연 시간(Latency)을 고려한 리전 선정

### 각 리전에는 여러 가용 영역이 있다

![1798431965747](image/cloud_security/1798431965747.png)

### 리전 선택의 의미

![1798431554523](image/cloud_security/1798431554523.png)

### 리전 선택의 기준

- 우리는 왜 서울 리전을 선택할까?
    - **지연 시간(Latency):** 서비스 이용자와 물리적으로 가까운 리전 선정
    - **컴플라이언스(Compliance):** 국가별 법률, 규제 및 데이터 관리 요구사항 고려
    - **서비스 가용 여부:** 리전별 AWS 서비스 및 기능 지원 여부 확인
    - **비용(Cost):** 동일 서비스에 대한 리전별 요금 차이 고려

### 글로벌 시스템 구축 가능

- AWS 글로벌 인프라
    - 리전(Region)
    - 가용 영역(Availability Zone, AZ)
    - 데이터센터(Datacenter)

> ※ 출처: [AWS 글로벌 인프라 - 리전과 가용 영역 현황](https://aws.amazon.com/ko/about-aws/global-infrastructure/)

![1798431503729](image/cloud_security/1798431503729.png)

> 출처: https://cloudacademy.com/blog/aws-global-infrastructure/

- 리전 이름: us-east-1 → 미국동부(버지니아 북부)
    - 레이턴시를 가장 짧게 할 수 있도록, 비즈니스 클라이언트에게 더 가까운 곳에 있는 리전을 선택하는 것이 좋다.
- 가용영역 이름
    - us-east-1a
    - us-east-1b
    - us-east-1c

![1798431398870](image/cloud_security/1798431398870.png)

- 리전 선택: 시스템을 구축하는 리전(지역)을 콘솔에서 간단하게 선택할 수 있다.
![2026-12-28_131716](image/cloud_security/2026-12-28_131716.png)
> 출처: https://docs.aws.amazon.com/ko_kr

### AWS 클라우드 특징 이해

- 서버의 자원과 수를 설정에서 쉽게 변경
    ![1798431328185](image/cloud_security/1798431328185.png)

- 장애를 예상한 설계
    ![1798431289988](image/cloud_security/1798431289988.png)

### AWS 글로벌 인프라

- 리전, 가용 영역 및 데이터센터 간의 계층적 구성 관계
- AWS 글로벌 인프라를 활용한 신속한 서비스 배포 및 글로벌 비즈니스 확장
- 리전 및 가용 영역의 식별 코드 체계
    - 서울 리전: **`ap-northeast-2`**
    - 도쿄 리전: **`ap-northeast-1`**
    - 서울 가용 영역: **`ap-northeast-2a`** ~ **`ap-northeast-2d`**
- 데이터센터
- 엣지 로케이션

![1798431254335](image/cloud_security/1798431254335.png)

> 출처: https://aws.amazon.com/ko/global-accelerator/features/

## AWS 정리

### AWS 장점

- 정리하여 이야기해보기: AWS 장점
    - 초기 대규모 투자비용 불필요: 종량 요금제
    - 유지관리에 드는 비용 및 관리 노력
        - 다양한 사전 구축 서비스를 활용한 개발 시간 및 비용 절감
    - 규모의 경제(Economies of Scale)를 통한 비용 절감
    - 전세계 원하는 곳에
        - 글로벌 인프라를 활용한 신속한 서비스 배포
    - 빠르게 서비스 배포
    - 유연한 용량 계획 ★
        - 수요 변화에 따른 유연한 리소스 확장 및 축소
    - 과다·과소 프로비저닝(Over/Under Provisioning) 문제 완화

### 참조 사이트

- AWS Document: https://docs.aws.amazon.com
- AWS FaQ: https://aws.amazon.com/ko/faqs
- AWS WhitePaper: https://aws.amazon.com/ko/whitepapers
- AWS Youtube 강좌채널: https://www.youtube.com/channel/UCM9urpxJaoPf-j1cV9pGszg
- AWS 무료 디지털 강좌 ★: https://explore.skillbuilder.aws/learn
- AWS re:Invent: https://reinvent.awsevents.com/

## 요약 키워드

- AWS란
    - 아마존 웹 서비스로 아마존이 제공하는 클라우드 컴퓨팅 시스템이다.
- 클라우드 장점
- AWS 제공 솔루션
- AWS 글로벌 인프라

# <a id="aws-account"></a>2. AWS 계정 만들기

- AWS 계정이란?
- AWS 계정 생성하기
- 로그인하기
- AWS 관리 콘솔 이용법

## AWS 계정이란?

AWS 계정은 AWS의 리소스르 관리하는 데 사용한다. 서로 다른 AWS 계정 사이에는 AWS 리소스를 공유할 수 없다.
![1798431182786](image/cloud_security/1798431182786.png)

### AWS 계정 생성 시 준비물
![1798431214077](image/cloud_security/1798431214077.png)

### 루트 사용자

AWS 계정을 처음에 생성하면 사용자도 자동으로 만들어진다. 이 사용자를 **루트 사용자**라고 부른다. 루트 사용자는 AWS 계정에 관한 모든 AWS 서비스를 조작할 수 있는 강력한 권한을 가진다. 따라서 일반적으로는 AWS 계정 안에 개발자에게 필요한 권한만 가지는 별고 사용자를 만들고, 이 사용자로 개발을 진행한다.

## AWS 계정 생성하기

- 프리티어 계정 및 제한

### 계정 생성 순서

1. 'AWS에 가입' 화면에서 이메일 주소, 암호, 암호 확인, AWS 계정 이름을 입력하고 `계속(1/5단계)`를 누른다.
2. 연락처 정보를 입력한다.
    - 사용 계획(비즈니스 / 개인), 전체 이름, 전화번호, 국가 또는 리전, 주소, 우편 번호를 입력한다.
    - AWS 이용계약에 동의하고 `계속(2/5단계)`를 누른다.
3. 결제 정보를 입력한다.
    - 신용카드 번호, 만료 날짜, 카드 소유자 이름, 청구지 주소를 입력한다.
4. 자격 증명을 확인한다.
    - 확인 코드를 받을 방법(문자 메시지(SMS) / 음성 통화), 국가 코드, 휴대전화 번호를 입력한다.
    - 보안 검사 문자를 입력하고 `SMS 전송(4/5단계)`를 누른다.

## 로그인하기

1. `콘솔에 로그인`을 누른다.
2. `루트 사용자`를 선택하고 루트 사용자 이메일 주소를 입력한 후 `다음`을 누른다.
    - 루트 사용자: 무제한 액세스 권한이 필요한 작업을 수행하는 계정 소유자이다.
    - IAM 사용자: 일일 작업을 수행하는 계정 내 사용자이다.
3. 비밀번호를 입력하고 `로그인`을 누른다.
4. AWS 관리 콘솔 화면을 확인한다.

## AWS 관리 콘솔 이용법

1. 화면 오른쪽 위에서 리전 이름을 확인한다.
2. 리전 이름을 눌러 `아시아 태평양(서울) ap-northeast-2`를 선택한다.
    - 실습에서는 부여된 리전으로 접속해야 한다.
3. `서비스` 메뉴를 누른다.
4. 로그아웃할 때는 화면 오른쪽 위의 계정 이름을 누르고 `로그아웃`을 누른다.

### AWS 접근 도구

- 관리 콘솔
- CLI
    - 장점: 반복적인 업무 자동화

- SDK

1. i-123456780이라는 이름의 EC2 인스턴스를 시작한다.
    ```bash
    aws ec2 start-instances --instance-ids i-12345678
    ```

2. S3 패키지의 목록을 표시한다.

    ```bash
    aws s3 ls
    ```

## 실습1 - AWS 콘솔 살펴보기

- AWS 접근: 콘솔 로그인

1. 콘솔로 로그인한다.
2. 콘솔을 살펴본다.

## 요약 키워드

- AWS 계정 생성
- 로그인하기
- AWS 관리 콘솔 이용

# <a id="aws-iam"></a>3. 안전한 조작 준비하기

- IAM
    - user, group, role
    - policy
- IAM 대시보드를 이용해 안전성 확인하기

## IAM - AWS의 사용법과 계정

### AWS 접근 도구

- 관리 콘솔
    - 서비스 설정 화면이다. 웹 브라우저에서 사용할 수 있다.
- CLI
    - 명령어로 조작 가능한 명령줄 도구이다. 관리 콘솔에서 할 수 없는 것도 가능하다.
- SDK
- IAM
    - 서비스를 사용하기 위한 사용자 계정이다. 그룹이나 정책 등을 일괄로 관리할 수 있다.

- AWS CLI에 대한 명령어 예

1. i-12345678이라는 이름의 EC2 인스턴스를 시작한다.

```bash
aws ec2 start-instances --instance-ids i-12345678
```

2. S3 패키지의 목록을 표시한다.

```bash
aws s3 ls
```

### root 사용자

- AWS 계정 생성 email
- 무한 권한

```mermaid
flowchart LR
    root["AWS 계정<br>(root 사용자)"]
    mail["이메일 주소"]
    pw["암호"]
    contact["연락처"]
    pay["결제 정보"]
    auth["웹 브라우저에서 이러한 정보를 입력하여 인증하고,<br>AWS의 각종 기능을 설정한다"]

    root --- mail
    root --- pw
    root --- contact
    root --- pay
    mail --> auth
    pw --> auth
```

## IAM - 루트 사용자

- AWS 계정 로그인
    - 처음 계정 생성하면 루트 사용자만 존재: 가입시 사용한 email주소와 패스워드를 입력
    - 루트 사용자의 권한
        - 서비스에 대한 모든 권한
        - 계정 자체 구성 변경
        - 계약 해지
        - 지원 플랜 변경
- AWS 계정에 로그인하는 사용자는 '루트 사용자'와 'IAM 사용자' 두 가지 유형이 있다.
- '루트 사용자'는 메일 주소와 비밀번호로 로그인할 수 있다.

> ★ **루트 사용자는 일상적인 작업을 위해 사용하지 않도록 권고**
> - IAM 서비스 권한을 갖는 IAM 사용자를 생성하고
> - IAM 서비스 이용 권한을 갖는 IAM 사용자는 목적에 맞는 IAM 사용자를 생성하고 권한을 부여한 후
> - IAM 사용자를 통해 일상적인 작업을 실행

## IAM: 인증 및 권한 제어

### 인증

```mermaid
sequenceDiagram
    participant U as 👤 사용자
    participant A as AWS

    rect rgb(225, 239, 255)
        U->>A: 내 ID는 'alice'입니다. 비밀번호는 'alicepwd'입니다.
    end
    rect rgb(255, 235, 220)
        A->>U: ID와 비밀번호 조합을 확인했으므로 인증합니다.
    end
```

| ID | 비밀번호 |
| :---: | :---: |
| **alice** | **alicepwd** |
| bob | bobpwd |
| : | : |

### 접근 허가

```mermaid
sequenceDiagram
    participant A as 👤 alice(일반 사용자)
    participant W as AWS
    participant B as 👤 bob(관리자)

    rect rgb(255, 235, 220)
        A->>W: 서버를 만들어주세요.
        W->>A: 당신은 그 권한이 없습니다.
    end
    rect rgb(225, 245, 225)
        B->>W: 서버를 만들어주세요.
        W->>B: 알겠습니다.
    end
```

| ID | 정보 |
| :---: | :---: |
| alice | 로그인, 열람 |
| bob | 로그인, 열람, **서버 생성** |
| : | : |

### User, Group, Policy

- User VS. root

```mermaid
flowchart LR
    subgraph person["🔑 사람"]
        a["👤 사용자 A"]
        b["👤 사용자 B"]
    end
    subgraph service["⛑️ 서비스, 애플리케이션"]
        x["EC2<br>사용자 X"]
        y["PHP<br>사용자 Y"]
        z["Apache<br>사용자 Z"]
    end
```

### 사용자와 그룹

- 개별 접근 허가: 사용자가 많으면 권한 부여가 어렵다.

```mermaid
flowchart TB
    root["👤 루트 사용자"]
    u1["👤 사용자"]
    u2["👤 사용자"]
    u3["👤 사용자"]

    root -->|"허가"| u1
    root -->|"허가"| u2
    root -->|"허가"| u3
```

- 그룹에 접근 허가: 그룹에만 권한을 부여하면 되니 편리하다.

```mermaid
flowchart TB
    root["👤 루트 사용자"]
    subgraph group["그룹"]
        u1["👤 사용자"]
        u2["👤 사용자"]
        u3["👤 사용자"]
    end

    root -->|"허가"| group
```

## IAM - AWS IAM과 접근 권한

### 다단계 인증과 다요소 인증(MFA)

| 다단계 인증 | 다요소 인증(MFA) |
| :---: | :---: |
| 종류를 따지지 않고 2번 이상 인증한다 | 두 종류 이상의 인증을 사용한다 |

### User, Group, Policy

- IAM 정책에 그룹이나 사용자를 연결한다.
- 정책을 변경하면 연결된 그룹이나 사용자의 권한이 바뀐다.

```mermaid
flowchart LR
    subgraph gx["IAM 그룹 X"]
        a["🔑 IAM 사용자 A"]
        b["🔑 IAM 사용자 B"]
        c["🔑 IAM 사용자 C"]
    end
    d["🔑 IAM 사용자 D"]
    e["🔑 IAM 사용자 E"]
    i["🔑 IAM 사용자 I"]
    p1["📄 정책 ①"]
    p2["📄 정책 ②"]
    subgraph gy["IAM 그룹 Y"]
        f["🔑 IAM 사용자 F"]
        g["🔑 IAM 사용자 G"]
        h["🔑 IAM 사용자 H"]
    end

    gx --- p1
    d --- p1
    e --- p1
    p1 --- gy
    e --- p2
    i --- p2
    p2 --- gy
```

### IAM 사용자

- AWS 계정내에서 만들어진 사용자
- 개별 사용자는 고유한 자격증명을 소유
    - 관리콘솔: 사용자이름/암호
    - CLI/SDK: Access key ID/Security Access key
- 부여된 권한의 범위내에서만 AWS 작업 가능
    - IAM사용자의 업무 역할에 따라 권한을 부여

```mermaid
flowchart LR
    admin["👤 관리자"]
    dev["👤 개발자"]
    audit["👤 보안감사자"]
    ec2["Instance"]
    s3["S3"]
    trail["AWS CloudTrail"]

    admin --> ec2
    admin --> s3
    admin --> trail
    dev --> ec2
    audit -.-> s3
    audit -.-> trail
```

### IAM 그룹

- 권한을 그룹에 연결하면 그룹내 사용자들에게 상속의 방식으로 부여
- IAM 사용자는 여러 그룹의 멤버 가능

```mermaid
flowchart TB
    admins["👥 Admins"] --> ag
    devs["👥 Developers"] --> dg
    sec["👥 Security"] --> sg

    subgraph ag[" "]
        a1["관리자A"]
        a2["관리자B"]
    end
    subgraph dg[" "]
        d1["개발자A"]
        d2["개발자B"]
        d3["개발자C"]
    end
    subgraph sg[" "]
        s1["감사자A"]
        s2["감사자B"]
    end
```

## IAM - AWS IAM 정책

### 정책

- 정책: 어떤 서비스 기능에 어떤 조작을 할 수 있는지 정의
    - IAM 사용자, 그룹 및 IAM 역할, AWS 리소스에 정책을 연결
    - JSON 형식의 정책문서
- 관리형 정책: 재사용 가능
    - AWS 관리형 정책: AWS 제공 → 사용이 편하다
    - 고객 관리형 정책: 고객이 직접 생성 → 세밀한 권한 설정이 가능하다.
- inline 정책: 싱글 identity(IAM 사용자, 그룹, 역할)에 연결(policy:identity = 1:1)

### 정책 문서의 구성 요소

| 요소 | 설명 |
| :---: | --- |
| **Effect** | 허용, 거부(Allow, Deny) |
| **Action** | 서비스 특정 작업 |
| **Resource** | 리소스 이름(ARN) |

- 허용 예

```json
{
    "Version": "2012-10-17",
    "Statement": {
        "Effect": "Allow",
        "Action": "s3:ListBucket",
        "Resource": "arn:aws:s3:::example_bucket"
    }
}
```

- 거부 예

```json
{
    "Version": "2012-10-17",
    "Statement": {
        "Effect": "Deny",
        "Action": "ec2:*",
        "Resource": "*"
    }
}
```

- 전체 허용 + 특정 버킷 거부 예

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "FullAccess",
            "Effect": "Allow",
            "Action": ["s3:*"],
            "Resource": ["*"]
        },
        {
            "Sid": "DenyCustomerBucket",
            "Action": ["s3:*"],
            "Effect": "Deny",
            "Resource": ["arn:aws:s3:::customer", "arn:aws:s3:::customer/*"]
        }
    ]
}
```

- Condition 예

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "ec2:RunInstances",
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ec2:RebootInstances"
            ],
            "Resource": "*",
            "Effect": "Allow",
            "Condition": {
                "StringEquals": {
                    "ec2:Region": "us-east-2"
                }
            }
        }
    ]
}
```

> ※ 자료 출처: AWS Document(docs.aws.amazon.com)

### 정책 평가 우선순위

```mermaid
flowchart TB
    start{{"Decision starts with Deny"}}
    eval["Evaluate all applicable policies"]
    q1{"Is there an explicit deny?"}
    d1(["Final decision: Deny<br>(explicit deny)"])
    q2{"Is there an Allow?"}
    allow(["Final decision is Allow"])
    d2(["Final decision is Deny<br>(implicit deny)"])

    start --> eval --> q1
    q1 -->|"Yes"| d1
    q1 -->|"No"| q2
    q2 -->|"Yes"| allow
    q2 -->|"No"| d2

    classDef deny fill:#f08080,stroke:#a33,color:#000
    classDef ok fill:#a8d88a,stroke:#484,color:#000
    class d1,d2 deny
    class allow ok
```

### IAM 작동 방식

```mermaid
flowchart TB
    subgraph main["AWS Account ID 123456789012"]
        principal["Principal<br>User, Role, Federated User, Application"]
        request["Request<br>Actions/Operations, Resources,<br>Request information"]
        authz["Authorization<br>Identity-based policies, Other policies,<br>Resource-based policies"]
        actions["Actions(Console) or Operations(API/CLI)<br>EC2: RunInstances, StartInstances, StopInstances<br>IAM: CreateUser, DeleteUser, GetUser<br>S3: CreateBucket, DeleteBucket, ListBucket"]
        resources["Resources<br>EC2: Instances, Security groups, Volumes<br>IAM: Groups, Roles, Users<br>S3: Buckets, Objects"]
    end
    subgraph other1["AWS Account ID 012345012345"]
        u1["User"] --> r1["Request"]
    end
    subgraph other2["AWS Account ID 112233445566"]
        u2["User"] --> r2["Request"]
    end

    principal -->|"Authentication"| request
    request --> authz --> actions --> resources
    authz -.- u2
```

> 출처: https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-structure.html

## IAM 대시보드를 이용해 안전성 확인하기

### 액세스 키 삭제

1. 화면 오른쪽 위의 계정 이름을 누르고 `보안 자격 증명` 메뉴를 클릭한다.
2. `액세스 키(액세스 키 ID 및 비밀 액세스 키)`를 펼친다.
3. 액세스 키의 `삭제`를 누른다.

### MFA 활성화

1. `보안 자격 증명` 화면에서 `멀티 팩터 인증(MFA)`을 펼친다.
2. `MFA 활성화`를 누른다.
3. 가상 MFA 디바이스(예: Google Authenticator)를 사용한다.

### IAM 사용자 추가

1. IAM 대시보드에서 `사용자`를 선택하고 `사용자 추가`를 누른다.
2. 접근 권한 설정에서 `그룹에 사용자 추가`를 선택한다.
3. `다음: 태그`를 누른다.

### 사용자 그룹 생성

1. IAM 대시보드에서 `액세스 관리` → `사용자 그룹`을 선택하고 `그룹 생성`을 누른다.
2. 사용자 그룹 이름을 `Developers`로 설정한다.
3. 권한 정책 `PowerUserAccess`, `IAMFullAccess`를 연결하고 `그룹 생성`을 누른다.
4. 그룹을 선택한 후 `사용자 추가`를 누른다.
5. 추가할 사용자를 선택하고 `사용자 추가`를 누른다.

### 암호 정책 설정

1. IAM 대시보드에서 `액세스 관리` → `계정 설정`을 선택하고 `암호 정책 변경`을 누른다.
2. 최소 암호 길이를 `10`자로 하고, 소문자와 숫자 필수를 선택한다.
3. `변경 내용을 저장합니다`를 누른다.

## 실습6 - IAM을 통한 인증 및 권한 제어

1. 관리자 유저로 콘솔에 로그인한다.
    - skxxxx로 로그인
2. IAM > User에서 IAM User `testuserxxxxx`를 생성한다.
    - 정책 부여 X
    - 콘솔 로그인 암호 설정
3. `testuserxxxxx`로 로그인하여 작업을 확인한다. (S3 → X)
4. 관리자 유저로 로그인하여 `testuserxxxxx`에 정책(`AmazonS3FullAccess`)을 부여한다.
5. `testuserxxxxx`로 로그인하여 작업을 확인한다. (S3 → O)
    - 버킷 생성 및 객체 업로드

## 실습7 - AWS CLI 접근 및 사용

### CLI 접근을 위한 Access key id, Secret access key 생성

1. IAM > User로 이동한다.
2. 유저(`testuserxxxxx`) → `보안 자격 증명` → `액세스 키 만들기`를 누른다.
3. 액세스 키 및 보안 키를 복사한다.
4. `aws configure`로 CLI에 접근한다.

### AWS CLI 설치 및 경험

```bash
aws configure
aws s3 ls
aws s3 ls s3://bucketname
aws s3 cp s3://bucketname/object .
ls
```

## IAM - AWS IAM 역할

- 역할(Role): 임시 권한 부여
    - User의 임시 권한 필요시
    - 서비스가 서비스를 액세스 할 때
    - 자격 증명 연동
- 역할에 부여하는 정책
    - 권한 정책
    - 신뢰 정책

```mermaid
flowchart LR
    trust["① Trust<br>Who can assume this role<br>(Defined by the role trust policy)"]
    role["⛑️ IAM Role"]
    perm["② Permissions<br>What you can do after assuming a role<br>(Defined by IAM permissions policies)"]

    trust --- role --- perm
```

### 서비스가 서비스를 액세스 할 때

```mermaid
flowchart LR
    ec2["⛑️ EC2 Instance"]
    s3["S3 Bucket"]

    ec2 --> s3
```

### 계정간의 AWS 리소스 접근

```mermaid
sequenceDiagram
    participant U as 👤 IAM User<br>(Dev Account 111111111111)
    participant R as ⛑️ IAM/STS Role<br>(Prod Account 999999999999)
    participant S as Resources<br>(Prod Account)

    rect rgb(225, 239, 255)
        U->>R: ① API call to STS:AssumeRole
    end
    rect rgb(255, 235, 220)
        R->>U: ② Return temporary security credentials
    end
    rect rgb(225, 245, 225)
        U->>S: ③ Call AWS APIs using temporary security credentials
    end
```

> ※ 그림 출처: AWS(aws.amazon.com)

## 생각해보기 - 권한 부여 권장 가이드

- root 사용 지양: root의 Access key 및 Secret key 발급하지 않기
- 최소 권한 부여
- 관리형 정책
- 미사용 user, role, 정책은 정기적 검토를 통한 제거
- 권한 위임: role 사용
- MFA 설정
- 정책 검증

## IAM - 권한 경계

- 권한 경계(Permission Boundary)
    - IAM에서 권한의 최대 범위를 제한
    - 유저 혹은 역할에 부여할 수 있는 최대 권한을 설정
    - 자격 증명 기반 정책과 권한 경계 모두에서 허용되는 작업만 수행하도록 허용: 교집합 허용

```mermaid
flowchart LR
    boundary["Permissions boundary"]
    identity["Identity-based policy"]
    effective["✅ Effective permissions"]

    boundary --> effective
    identity --> effective
```

- 예시
    - 권한 경계: `AmazonS3ReadOnlyAccess`(AWS 관리형)
    - IAM 정책

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:*",
                "cloudwatch:*",
                "ec2:*"
            ],
            "Resource": "*"
        }
    ]
}
```

## 요약 키워드

- IAM 기능: 인증, 권한 제어
- User, group, role, policy
- 권한 경계

# <a id="aws-network"></a>4. 가상 네트워크 만들기

- 네트워크
- VPC
- 서브넷과 가용 영역
- 인터넷 게이트웨이
- NAT 게이트웨이
- 라우팅 테이블
- 보안 그룹과 NACL

## 네트워크

### 4장에서 만드는 리소스

```mermaid
flowchart TB
    subgraph scope["인프라스트럭처 설정 범위 (Region)"]
        subgraph vpc["VPC"]
            igw["Internet gateway"]
            sgweb["Security group for WebService"]
            router(("Router"))
            subgraph az1["Availability Zone 1"]
                subgraph pub1["Public subnet"]
                    nat1["NAT gateway 1"]
                    sgadmin["Security group for Admin"]
                end
                pri1["Private subnet"]
            end
            subgraph az2["Availability Zone 2"]
                subgraph pub2["Public subnet"]
                    nat2["NAT gateway 2"]
                end
                pri2["Private subnet"]
            end
        end
    end
```

### 네트워크 중요 용어

- On-Premise Network

```mermaid
flowchart TB
    net(("☁️ 인터넷"))
    subgraph dc["데이터센터"]
        router["Router"]
        core["백본장비"]
        subgraph fe["Frontend"]
            fw["🧱 Firewall"]
            l4["L4장비"]
            web["WEB × 3"]
        end
        subgraph be1["Backend"]
            sw1["Switch"]
            app1["APP × 3"]
        end
        subgraph be2["Backend"]
            sw2["Switch"]
            app2["APP × 3"]
        end
        subgraph dbz["DataBase"]
            sw3["Switch"]
            act[("Active")]
            stb[("Standby")]
        end
    end

    net --- router
    router --- fw --- l4 --- web
    router --- core
    core --- sw1 --- app1
    core --- sw2 --- app2
    core --- sw3
    sw3 --- act
    sw3 --- stb
```

- AWS VPC Network

```mermaid
flowchart TB
    net(("☁️ 인터넷"))
    subgraph region["AWS 리전"]
        subgraph vpc["VPC"]
            igw["Internet gateway"]
            alb["Application 로드밸런서"]
            router(("Router"))
            subgraph aza["가용영역 A"]
                subgraph puba["Public subnet"]
                    nacl["NACL"]
                    ec2a["보안그룹 - EC2"]
                end
                subgraph pria["Private subnet"]
                    appa["APP"]
                    dba[("RDS - DB Active")]
                end
            end
            subgraph azb["가용영역 B"]
                subgraph pubb["Public subnet"]
                    nat["NAT gateway"]
                end
                subgraph prib["Private subnet"]
                    appb["APP"]
                    dbb[("RDS - Standby")]
                end
            end
        end
    end

    net --- igw
    igw --- nacl --- ec2a
    igw --- alb --- router
    ec2a --- appa
    router --- appa --- dba
    router --- appb --- dbb
    appb -.-> nat -.-> igw
```

## VPC

- VPC(Virtual Private Cloud)
    - AWS에서 생성할 수 있는 프라이빗 가상 네트워크
    - 단일 리전에 연결
    - 사설IP CIDR 블록을 지정. 충분한 IP 개수를 갖도록 설정해야 한다.
        - 10.0.0.0 ~ 10.255.255.255 (10.0.0.0/8)
        - 172.16.0.0 ~ 172.31.255.255 (172.16.0.0/12)
        - 192.168.0.0 ~ 192.168.255.255 (192.168.0.0/16)
- 네트워크 장비에 해당하는 리소스를 VPC 안에 추가해나간다.

### VPC 생성

1. VPC 대시보드의 `가상 프라이빗 클라우드` → `VPC`를 선택한다.
2. VPC 설정을 입력한다.
    - 이름 태그: `sample-vpc`
    - IPv4 CIDR: `10.0.0.0/16`
    - IPv6 CIDR 블록: 없음
    - 테넌시: 기본값
3. 생성된 VPC를 확인한다.

### 기본 VPC

- 기본 VPC를 사용하면 간단히 네트워크를 구성할 수 있다.

```mermaid
flowchart LR
    subgraph aws["AWS"]
        igw["인터넷 게이트웨이"]
        subgraph vpc["VPC"]
            router(("라우터"))
            subgraph az1["가용 영역"]
                subgraph s1["서브넷 ①"]
                    e1["EC2 인스턴스"]
                end
            end
            subgraph az2["가용 영역"]
                subgraph s2["서브넷 ②"]
                    e2["EC2 인스턴스"]
                end
            end
        end
    end
    net(("🌐 인터넷"))

    e1 --- router
    e2 --- router
    router --- igw --- net
```

## 서브넷과 가용 영역

- 서브넷
    - VPC를 더 작은 단위로 분할한 하위 네트워크
        - 서브넷 CIDR 블록은 사용할 IP 개수를 고려 결정
        - 서브넷 CIDR 블록은 VPC CIDR블록의 하위 조각
    - 서브넷은 하나의 가용영역(AZ)에 속함
    - 서브넷간 IP 주소는 중복될 수 없음
- 서브넷을 나눠서 서브넷별로 역할을 다르게 할 수 있다.

```mermaid
flowchart LR
    subgraph aws["AWS"]
        subgraph v1["VPC ①"]
            a["서브넷 A"]
            b["서브넷 B"]
        end
        subgraph v2["VPC ②"]
            c["서브넷 C"]
        end
    end
```

- 서브넷: VPC 세그먼트(VPC 네트워크 쪼갠 단위)
    - Public Subnet
        - 연결된 라우팅 테이블에 Internet gateway 항목이 있음
        - 외부에 공개되어야 할 노드 배포
    - Private Subnet
        - 연결된 라우팅 테이블에 Internet gateway 항목이 없음
        - 외부 접근 차단 노드 배포

```mermaid
flowchart TB
    subgraph region["리전"]
        subgraph vpc["VPC 10.1.0.0/16 (주소 65,536개)"]
            subgraph az1["가용 영역 1"]
                p1["퍼블릭 서브넷<br>10.1.0.0/20<br>(주소 4,096개)"]
                v1["프라이빗 서브넷<br>10.1.32.0/20<br>(주소 4,096개)"]
            end
            subgraph az2["가용 영역 2"]
                p2["퍼블릭 서브넷<br>10.1.16.0/20<br>(주소 4,096개)"]
                v2["프라이빗 서브넷<br>10.1.48.0/20<br>(주소 4,096개)"]
            end
        end
    end
```

### 서브넷 구성 권장 가이드

- 다중화를 위해 두 개 이상의 가용 영역을 이용한다.
- 하나의 가용 영역 안에 Public과 Private이라는 두 개의 역할을 가진 서브넷을 생성한다.

```mermaid
flowchart TB
    net(("☁️ Internet"))
    subgraph region["Seoul Region (ap-northeast-2)"]
        subgraph vpc["VPC"]
            igw["Internet Gateway"]
            subgraph a["Availability Zone (ap-northeast-2a)"]
                pa["Public subnet A"]
                va["Private subnet A"]
            end
            subgraph c["Availability Zone (ap-northeast-2c)"]
                pc["Public subnet C"]
                vc["Private subnet C"]
            end
        end
    end

    net --- igw
```

> ※ 그림 출처: AWS(aws.amazon.com)

### CIDR

| 구분 | 표기 |
| :---: | --- |
| 네트워크 범위 표기 | `172.31.0.0/16` (범위 내에 가장 첫 번째 IP 주소 / CIDR) |
| 범위 | 172.31.0.0 ~ 172.31.255.255 (65,536개분) |
| CIDR 표기 | /16 |
| 서브넷 마스크 표기 | 255.255.0.0 |
| 10진수 | 2의 16승 = 65536 (32 - 16 = 16) |

- /24의 경우: 2^8 = 256 (32 - 네트워크 길이 = 32 - 24 = 8)

| CIDR | 2진수 | 네트워크 주소 | 호스트 주소 |
| :---: | --- | :---: | :---: |
| 10.0.0.0/16 | `00001010 00000000` `00000000 00000000` | /16 | 2^16 = **65,536**개 |
| 10.0.0.0/28 | `00001010 00000000 00000000 0000` `0000` | /28 | 2^4 = **16**개 |

### 서브넷의 CIDR 설계 방법 예

| 서브넷의 CIDR 블록 | 구성 | 서브넷 수 | 리소스 수 |
| --- | --- | :---: | :---: |
| `00001010.00000000.XXXXXXXX.XXXXXXXX` | VPC 16비트 + 서브넷 8비트 + 리소스 8비트 | 256 | 251 |
| `00001010.00000000.XXXX XXXX.XXXXXXXX` | VPC 16비트 + 서브넷 4비트 + 리소스 12비트 | 16 | 4091 |
| `00001010.00000000.XX XXXXXX.XXXXXXXX` | VPC 16비트 + 서브넷 2비트 + 리소스 14비트 | 4 | 16379 |

- Master CIDR Block: `10.10.0.0/16`
    - Subnet 1: 10.10.1.0/24
    - Subnet 2: 10.10.2.0/24
    - Subnet 3: 10.10.3.0/24
    - Subnet 4: 10.10.4.0/24
    - Subnet 5: 10.10.5.0/24

### 가용 영역과 ID

| 가용 영역 | ID |
| :---: | :---: |
| ap-northeast-2a | apne2-az1 |
| ap-northeast-2b | apne2-az2 |
| ap-northeast-2c | apne2-az3 |
| ap-northeast-2d | apne2-az4 |

### 서브넷 생성

1. VPC 대시보드에서 `서브넷`을 선택하고 `서브넷 생성`을 누른다.
2. 서브넷 생성 정보를 입력한다.
    - VPC ID: `sample-vpc`
    - 서브넷 이름: `sample-subnet-public01`
    - 가용 영역: `ap-northeast-2a`
    - IPv4 CIDR 블록: `10.0.0.0/20`
3. 생성한 서브넷을 확인한다.
4. 같은 방법으로 서브넷 4개를 생성한다.

| 서브넷 이름 | IPv4 CIDR |
| --- | :---: |
| sample-subnet-public01 | 10.0.0.0/20 |
| sample-subnet-public02 | 10.0.16.0/20 |
| sample-subnet-private01 | 10.0.64.0/20 |
| sample-subnet-private02 | 10.0.80.0/20 |

## Amazon 네트워크 환경의 생성

- VPC 사용 절차

```mermaid
flowchart TB
    s1["① AWS에 로그인한다<br>리전을 선택하고 관리 콘솔에 접속한다<br>VPC 대시보드에 접속한다"]
    s2["② VPC를 생성한다<br>VPC 이름을 정한다<br>CIDR 블록을 설정한다<br>테넌시(하드웨어의 점유 여부)를 선택한다"]
    s3["③ 서브넷을 설정한다<br>서브넷 이름을 정한다<br>대상 VPC를 선택한다<br>가용 영역을 선택한다<br>CIDR 블록(서브넷)을 설정한다"]
    s4["④ 인터넷에 연결한다<br>인터넷 게이트웨이(IGW)를 생성한다<br>IGW와 VPC를 연결한다<br>라우팅을 설정(라우팅 테이블을 생성하고 설정)한다"]

    s1 --> s2 --> s3 --> s4
```

## 인터넷 게이트웨이

- 인터넷 게이트웨이
    - VPC와 인터넷간 통신 가능하게 하는 관리형 게이트웨이 서비스
    - IPv4, IPv6 지원

```mermaid
flowchart TB
    net(("☁️ Internet"))
    subgraph vpc["VPC"]
        igw["Internet gateway"]
        subgraph az1["Availability Zone 1"]
            p1["Public subnet"]
            v1["Private subnet"]
        end
        subgraph az2["Availability Zone 2"]
            p2["Public subnet"]
            v2["Private subnet"]
        end
    end

    net <-->|"패킷 경로"| igw
    igw <--> v1
    igw <--> v2
```

### 인터넷 게이트웨이 생성

1. VPC 대시보드에서 `인터넷 게이트웨이`를 선택하고 `인터넷 게이트웨이 생성`을 누른다.
2. 이름 태그에 `sample-igw`를 입력한다.
3. 생성된 인터넷 게이트웨이에서 `작업` → `VPC에 연결`을 누른다.
4. 연결할 VPC를 선택한다.
5. 상태가 `Attached`로 변경된 것을 확인한다.

## NAT 게이트웨이

- NAT 게이트웨이
    - NAT(네트워크 주소 변환) 서비스
    - 프라이빗 인스턴스가 VPC 외부로 통신 가능, VPC 외부에서 프라이빗 인스턴스와의 연결 불가

```mermaid
flowchart BT
    subgraph vpc["VPC"]
        subgraph az1["Availability Zone 1"]
            v1["Private subnet"]
            subgraph p1["Public subnet"]
                n1["NAT gateway"]
            end
        end
        subgraph az2["Availability Zone 2"]
            v2["Private subnet"]
            subgraph p2["Public subnet"]
                n2["NAT gateway"]
            end
        end
        igw["Internet gateway"]
    end
    net(("☁️ Internet"))

    v1 -->|"패킷 경로"| n1 --> net
    v2 --> n2 --> net
```

### NAT 게이트웨이 생성

1. VPC 대시보드에서 `NAT 게이트웨이`를 선택하고 `NAT 게이트웨이 생성`을 누른다.
2. NAT 게이트웨이 설정을 입력한다.
    - 이름: `sample-ngw-01`
    - 서브넷: `sample-subnet-public01`
    - 연결 유형: 퍼블릭
    - 탄력적 IP 할당 ID: `탄력적 IP 할당`을 누른다.
3. 생성된 NAT 게이트웨이를 확인한다.
4. 같은 방법으로 NAT 게이트웨이 2개(`sample-ngw-01`, `sample-ngw-02`)를 생성한다.

## 라우팅 테이블

- 라우팅 테이블
    - 패킷을 전달하는 경로를 설정하는 이정표 역할
- 라우팅 테이블에는 어떤 주소(CIDR 블록)와 통신하기 위해서는 어떤 대상에게 데이터를 전달해야 하는지가 적혀있다.

| 도착지 | 대상 |
| --- | --- |
| 172.31.0.0/16 | local |
| 0.0.0.0/0 | igw-xxxxxxxxxxxxxxxx |

- 도착지: 목적지 IP 주소(CIDR 블록)에 대응하는 대상(출발지)을 정의한다.
- 기본 VPC의 경우 VPC CIDR 주소의 범위는 모두 로컬 통신이 된다.
- 인터넷과 통신하는 경우는 인터넷 게이트웨이(igw)를 대상으로 한다.
- 0.0.0.0/0은 전체 네트워크를 의미하며 첫 번째 줄의 172.31.0.0/16 이외의 통신을 여기서 정의할 대상(인터넷 게이트웨이)에 할당한다.

### 라우팅 테이블이 가진 정보

| 속한 서브넷 | 송신 대상지 | 타깃 | 용도 |
| :---: | :---: | :---: | --- |
| Public Subnet 1, Public Subnet 2 | 10.0.0.0/16 | Local | VPC 안의 다른 리소스 |
| Public Subnet 1, Public Subnet 2 | 0.0.0.0/0 | Internet Gateway | 기타 모든 통신 대상지 |
| Private Subnet 1 | 10.0.0.0/16 | Local | VPC 안의 다른 리소스 |
| Private Subnet 1 | 0.0.0.0/0 | NAT Gateway 1 | 기타 모든 통신 대상지 |
| Private Subnet 2 | 10.0.0.0/16 | Local | VPC 안의 다른 리소스 |
| Private Subnet 2 | 0.0.0.0/0 | NAT Gateway 2 | 기타 모든 통신 대상지 |

### 라우팅 테이블이 있을 경우

```mermaid
flowchart BT
    subgraph vpc["VPC"]
        subgraph az1["Availability Zone 1"]
            subgraph v1["Private subnet 1"]
                a2["A'"]
                b["B"]
            end
            subgraph p1["Public subnet 1"]
                a["A"]
                n1["NAT gateway 1"]
            end
        end
        subgraph az2["Availability Zone 2"]
            subgraph v2["Private subnet 2"]
                c["C"]
            end
            subgraph p2["Public subnet 2"]
                n2["NAT gateway 2"]
            end
        end
    end
    x["X (Internet)"]

    a -->|"①"| a2
    b -->|"②"| n1 --> x
    c -->|"③"| n2 --> x
```

### 라우팅 테이블 생성

1. VPC 대시보드에서 `라우팅 테이블`을 선택하고 `라우팅 테이블 생성`을 누른다.
2. 이름에 `sample-rt-public`을 입력하고 VPC는 `sample-vpc`를 선택한 후 생성한다.
3. 생성한 라우팅 테이블을 선택하고 `라우팅` 탭 → `라우팅 편집`을 누른다.
4. `라우팅 추가`를 누른다.
5. 대상에 `0.0.0.0/0`, 타깃에 인터넷 게이트웨이를 선택하고 `변경 사항 저장`을 누른다.
6. `서브넷 연결` 탭 → `서브넷 연결 편집`을 누른다.
7. `sample-subnet-public01`, `sample-subnet-public02`를 선택하고 `연결 저장`을 누른다.
8. 라우팅 테이블(`sample-rt-public`, `sample-rt-private01`, `sample-rt-private02`)의 서브넷 연결을 확인한다.

## ENI & EIP

- ENI(Elastic Network Interface)
    - VPC에서 가상 네트워크 카드를 나타내는 논리적 네트워킹 구성 요소
    - EC2 연결가능
    - IP 주소, MAC 주소 부여 가능
    - EIP 연결 가능
    - 보안 그룹 부여 가능
- EIP(Elastic IP)
    - 고정 공인 IP
    - EC2나 ENI 연결

```mermaid
flowchart LR
    eth0["eth0"]
    eth1["eth1<br>Security Group 1"]
    eth2["eth2<br>Security Group 2"]
    subgraph ec2["EC2 instance"]
        ip1["ip 172.31.1.6"]
        ip2["ip 172.31.1.69"]
        ip3["ip 172.31.1.156"]
    end

    eth0 -.-> ip1
    eth1 -.-> ip2
    eth2 -.-> ip3
```

## 보안 그룹과 NACL

### 보안그룹

- 보안그룹
    - 인스턴스 레벨의 가상 방화벽
    - 기본값
        - 인바운드 모두 허락 X
        - 아웃바운드 모두 허락

```mermaid
flowchart TB
    admin["관리자<br>👥 Users, 💻 Client<br>IP 주소 x.x.x.x"]
    general["일반<br>💻 Client, 📱 Mobile client, 👥 Users"]
    net(("☁️ Internet"))
    subgraph vpc["VPC"]
        igw["Internet gateway"]
        sgadmin["Security group for Admin<br>(IP 주소 x.x.x.x)"]
        sgweb["Security group for WebService<br>(포트 80, 443)"]
        w1["Availability Zone 1<br>Private subnet - 웹 서버"]
        w2["Availability Zone 2<br>Private subnet - 웹 서버"]
    end

    admin -.-> net
    general --> net
    net --> igw
    igw -.-> sgadmin
    igw --> sgweb
    sgadmin -.-> w1
    sgadmin -.-> w2
    sgweb --> w1
    sgweb --> w2
```

### 보안 그룹 예

- 점프 서버용 보안 그룹 설정 항목

| 항목 | 값 | 설명 |
| :---: | --- | --- |
| 보안 그룹 이름 | sample-sg-bastion | 보안 그룹에 붙이는 이름 |
| 설명 | for bastion server | 보안 그룹의 대상이나 용도 설명 |
| VPC | sample-vpc | 보안 그룹을 생성할 VPC |
| 인바운드 규칙 | 유형: SSH<br>소스: 0.0.0.0/0 | 유형에는 외부로부터의 접속을 허가하는 포트 번호 또는 프로토콜을 지정<br>소스에는 외부로부터의 접속을 허가하는 IP 주소를 지정<br>0.0.0.0/0은 임의의 위치(즉, 모든 위치)로부터의 접속을 허가 |

- 로드 밸런서용 보안 그룹 설정 항목

| 항목 | 값 | 설명 |
| :---: | --- | --- |
| 보안 그룹 이름 | sample-sg-elb | 보안 그룹에 붙이는 이름 |
| 설명 | for load balancer | 보안 그룹의 대상이나 용도 설명 |
| VPC | sample-vpc | 보안 그룹을 생성할 VPC |
| 인바운드 규칙 | 유형: HTTP, 소스: 0.0.0.0/0<br>유형: HTTPS, 소스: 0.0.0.0/0 | 유형에는 외부로부터의 접속을 허가하는 포트 번호 또는 프로토콜을 지정<br>소스에는 외부로부터의 접속을 허가하는 IP 주소를 지정<br>0.0.0.0/0은 임의의 위치(즉, 모든 위치)로부터의 접속을 허가 |

### 보안 그룹 생성

1. VPC 대시보드의 `보안` → `보안 그룹`을 선택하고 `보안 그룹 생성`을 누른다.
2. 기본 세부 정보를 입력한다.
    - 보안 그룹 이름: `sample-sg-bastion`
    - 설명: `for bastion server`
    - VPC: `sample-vpc`
3. 인바운드 규칙에서 `규칙 추가`를 누른다.
4. 유형은 `SSH`, 소스는 `0.0.0.0/0`을 선택한다.
5. 아웃바운드 규칙을 확인하고 `보안 그룹 생성`을 누른다.

### 체인 다이어그램

```mermaid
flowchart TB
    dns["Amazon DNS Route53"]
    users["👥 Users making HTTP & HTTPS request<br>to the Web Servers via the ELB"]
    elb["Elastic Load Balancer(ELB)"]
    web["3 Web-Server EC2 Instances<br>Subnet: 10.0.0.0/24<br>Availability Zone: us-west-2a"]

    dns <--> users
    dns <--> elb
    elb <--> web
```

- Security Group for the ELB (Incoming Traffic)

| Type | Protocol | Port Range | Source |
| :---: | :---: | :---: | --- |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| Custom TCP Rule | TCP | 3000 | 10.0.0.0/16 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

- Web Server Security Group (Incoming Traffic)

| Type | Protocol | Port Range | Source |
| :---: | :---: | :---: | --- |
| HTTP | TCP | 80 | sg-fe949b9b (ELB Security Group) |
| SSH | TCP | 22 | 205.251.233.55/32 |
| Custom TCP Rule | TCP | 3000 | sg-fe949b9b (ELB Security Group) |

> ※ 그림 출처: AWS(aws.amazon.com)

### NACL

- NACL
    - 서브넷 단위의 네트워크 방화벽
    - 기본값
        - 인바운드, 아웃바운드 모두 허락

```mermaid
flowchart TB
    out(("외부"))
    subgraph vpc["VPC"]
        router(("Router"))
        aclA["Network ACL A"]
        aclB["Network ACL B"]
        s1["Subnet 1"]
        s2["Subnet 2"]
    end

    out <--> router
    router <--> aclA <--> s1
    router <--> aclB <--> s2
```

```mermaid
flowchart LR
    pc["💻 172.31.1.2/32"]
    other["💻 Other traffic"]
    subgraph vpc["VPC 10.0.1.0/16"]
        sub["Subnet 10.0.1.0/24<br>EC2"]
    end

    pc --- sub
    other --x sub
```

- NACL 규칙(Inbound, Outbound 동일)

| Rule number | Type | Protocol | Port range | Source / Destination | Allow/Deny |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 100 | All traffic | All | All | 0.0.0.0/0 | Allow |
| * | All traffic | All | All | 0.0.0.0/0 | Deny |

```mermaid
flowchart TB
    subgraph vpc["VPC 10.0.0.0/16"]
        i1["Instance"] <--> sg1["Security Group"]
        i2["Instance"] <--> sg1
        i3["Instance"] <--> sg2["Security Group"]
        i4["Instance"] <--> sg3["Security Group"]
        sg1 <--> sn1["Subnet 10.0.0.0/24"]
        sg2 <--> sn2["Subnet 10.0.1.0/24"]
        sg3 <--> sn2
        sn1 <--> acl1["Network ACL"] <--> rt1["Routing Table"] <--> router(("Router"))
        sn2 <--> acl2["Network ACL"] <--> rt2["Routing Table"] <--> router
    end
    router <--> vpg["Virtual Private Gateway"]
    router <--> igw["Internet Gateway"]
```

- 네트워크 ACL과 보안 그룹

```mermaid
flowchart TB
    in(("⬇️"))
    subgraph vpc["VPC"]
        subgraph acl["네트워크 ACL (기본 설정)"]
            subgraph pub["Public subnet"]
                subgraph sg1["보안 그룹 1 (세부 설정)"]
                    e1["EC2 × 2"]
                end
                subgraph sg2["보안 그룹 2 (세부 설정)"]
                    e2["EC2"]
                end
            end
        end
    end

    in --> sg1
    in --> sg2
```

## 실습10 - AWS 네트워크 구성

- 다음과 같은 네트워크를 구성한다. (콘솔 > VPC)

```mermaid
flowchart TB
    subgraph region["Seoul Region (ap-northeast-2)"]
        subgraph vpc["MyVPC (10.0.0.0/16)"]
            igw["Internet Gateway"]
            subgraph a["Availability Zone (ap-northeast-2a)"]
                p1["MyPubSubnet (10.0.1.0/24)<br>NAT Gateway"]
                v1["MyPriSubnet (10.0.3.0/24)"]
            end
            subgraph c["Availability Zone (ap-northeast-2c)"]
                p2["MyPubSubnet2 (10.0.2.0/24)"]
                v2["MyPriSubnet2 (10.0.4.0/24)"]
            end
        end
    end
```

1. 기본 VPC(Default VPC)를 삭제한다.
2. 주어진 리전에서 VPC(`MyVPC`), Subnet(2개의 AZ에 퍼블릭 서브넷, 프라이빗 서브넷 하나씩)을 생성한다. (위 그림 참조)
3. IGW를 생성하여 VPC에 연결한다. → 라우팅 테이블을 생성한다. → 라우팅 테이블을 퍼블릭 서브넷에 연결한다.
4. NAT GW를 `MyPubSubnet`에 생성한다.
5. 라우팅 테이블을 생성하여 프라이빗 서브넷에 연결한다.
6. 마무리: **NAT, EIP만 삭제(릴리스)**한다. 시간이 조금 걸린다. (그 외 리소스는 유지)

## 요약 키워드

- 네트워크
- VPC
- 서브넷과 가용 영역
- 인터넷 게이트웨이
- NAT 게이트웨이
- 라우팅 테이블
- 보안 그룹과 NACL

# <a id="aws-ec2"></a>5. [점프] 서버 준비하기

- 참조 - EC2 개요
- [점프] 서버란?
- SSH 접속에 필요한 키 페어 준비하기
- [점프] 서버 준비하기
- 접속 확인하기

## EC2 개요

- EC2(Elastic Compute Cloud): AWS 컴퓨팅 플랫폼 기본
    - 컴퓨팅 리소스(CPU, 메모리 등)를 가진 서버 노드 기능, 인스턴스
        - 인스턴스: 가상 머신과 유사한 기능
        - 러닝하는 시간에 비례해서 비용을 지불한다.
    - 지원 운영 체제: Linux, Windows, Mac OS
    - 실행 중일 때만 비용이 발생

### 임대 서버와 클라우드의 차이

![1798440437133](image/cloud_security/1798440437133.png)

### 서버와 인스턴스

- 인스턴스란 가상 서버를 말한다. (서버 = EC2 인스턴스)
![1798440449501](image/cloud_security/1798440449501.png)

### 온프레미스와 EC2

- EC2에서는 하드웨어와 OS가 준비된 상태로 시작한다.

![1798440472972](image/cloud_security/1798440472972.png)

| 구분 | 온프레미스 서버 | EC2 |
| :---: | --- | --- |
| 비용지불 형태 | 설비투자 | 운영비용 |
| 용량 산정 | 사전 계획 | 사용 후 변경(모니터링 후 변경) |
| (배포) 시간 | 구매 + 배송기간 | 인스턴스 런치 시간(콘솔, CLI) |
| 하드웨어 스펙 | 제조사별 스펙 시트 | 인스턴스 Type과 사이즈 |

### AWS 상의 가상 서버를 구축하는 절차

![1798440489143](image/cloud_security/1798440489143.png)

### EC2 인스턴스 Launch 시 설정하는 주요 내용

![1798440508893](image/cloud_security/1798440508893.png)

### 인스턴스 주요 요소

![1798440519515](image/cloud_security/1798440519515.png)

### AMI와 인스턴스 유형 ★

- AMI(Amazon Machine Image): 루트 볼륨 템플릿
    - OS + α
- 고객 생성 AMI
- AMI는 인스턴스를 생성하기 위한 금형과 같은 것이다.

![1798440543542](image/cloud_security/1798440543542.png)

### AMI 활용

- AMI에서는 같은 설정의 서버를 얼마든지 생성할 수 있다.
- AMI가 없었다면 한 대씩 설정해야 한다. (OS 설치 → 아파치 설치 → 소프트웨어 설치)

![1798440576095](image/cloud_security/1798440576095.png)

- 개인이 만든 AMI는 복제와 배포가 가능하다.

![1798440597594](image/cloud_security/1798440597594.png)

### 인스턴스 유형

- 인스턴스 유형: 인스턴스의 용량(크기)

![1798440632269](image/cloud_security/1798440632269.png)

- 인스턴스 유형(type)
    - 인스턴스 유형에 따라 인스턴스에 사용되는 호스트 컴퓨터의 하드웨어가 결정
    - 각 인스턴스 유형은 서로 다른 컴퓨팅, 메모리 및 스토리지 기능을 제공
- 인스턴스 유형의 선택<br>
    ![1798440662170](image/cloud_security/1798440662170.png)
    - 표기 예시 `t2.micro`: `t2`는 인스턴스 유형(대략적인 용도), `micro`는 인스턴스 크기(CPU나 탑재 메모리의 용량 등의 성능)이다.
    - t2: 버스트 가능한 범용 유형의 2번째 세대
    - 인스턴스 크기: nano, micro, small, medium, large, xlarge, 2xlarge, 4xlarge, …
    - ※ 인스턴스 패밀리, 세대 등에 따라 제공되는 인스턴스 유형과 크기가 다를 수 있음
    - 가상 서버의 성능을 결정하며, 나중에 변경 가능
- 인스턴스 요금 옵션
    - 온디맨드
    - 예약
    - 스팟

### 실습2 - 간단한 EC2 인스턴스 생성

1. 콘솔 > EC2에서 EC2를 생성한다. **(할당 리전 확인)**
    - 이름 입력<br>
    ![1798436495768](image/cloud_security/1798436495768.png)
    - 애플리케이션 선택: Amazon Linux2 (Amazon Linux2023)<br>
    ![1798436509688](image/cloud_security/1798436509688.png)
    - 인스턴스 유형: t2.micro (t3.micro)<br>
    ![1798436531292](image/cloud_security/1798436531292.png)
    - 키 페어 없이 계속 진행<br>
    ![1798436544977](image/cloud_security/1798436544977.png)
        - ssh remote login을 하려면 키 페어가 필요하다.
    - `새 기본 VPC생성` 클릭: Default VPC가 없으면 간단히 네트워크 환경 만들기<br>
    ![1798436637193](image/cloud_security/1798436637193.png)
    - 기본 VPC 설정 클릭<br>
    ![1798436661937](image/cloud_security/1798436661937.png)
    - 기본 설정된 VPC 확인<br>
    ![1798436694096](image/cloud_security/1798436694096.png)
    - `편집` 버튼 클릭<br>
    ![2026-12-28_145413](image/cloud_security/2026-12-28_145413.png)
    - VPC, 서브넷(아무거나), 퍼블릭 IP 자동할당 `활성화` 확인<br>
    ![1798436867454](image/cloud_security/1798436867454.png)
        - 공인 IP 자동 할당: 활성화
    - 인스턴스 시작 클릭<br>
    ![2026-12-28_144934](image/cloud_security/2026-12-28_144934.png)

2. EC2 생성 후, 상세 내용을 살펴본다.
    - `모든 인스턴스 보기` 클릭
3. 실습 마무리: EC2를 종료(삭제)한다.
    - 인스턴스 종료하기
        ![2026-12-28_145122](image/cloud_security/2026-12-28_145122.png)
        - `종료중` → `종료됨`
        - 종료하면 더 이상 과금되지 않는다.

### User Data

- 인스턴스 생성시 일반적인 구성 작업을 자동으로 수행하는 스크립트
    ```bash
    #!/bin/bash
    yum update -y
    service httpd start
    chkconfig httpd on
    ```
    - 리눅스 쉘 스크립트이다.

### 인스턴스 수명 주기
- instance life cycle
- 인스턴스의 상태 전환

![1798440704626](image/cloud_security/1798440704626.png)

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

### Amazon EBS와 스냅샷

#### EBS(Elastic Block Store) 기능

- EC2의 스토리지

#### EBS 유형<br>
![1798440884122](image/cloud_security/1798440884122.png)
- 애플리케이션이 필요한 스토리지 성능에 따라 볼륨 유형을 선택 가능
- EBS의 읽기/쓰기 성능은 IOPS(Input/Output Per Second) 단위 사용

| 볼륨 유형 | 개요 |
| --- | --- |
| 범용 SSD(gp2, gp3) | 균형 잡힌 범용 타입으로 일반적인 용도로 사용 |
| 프로비저닝된 IOPS SSD(io1, io2, io2 Block Express) | 고성능 스토리지가 필요한 경우 사용. 필요한 IOPS를 사용자 지정 가능 |
| 처리량 최적화 HDD(st1) | 저비용 마그네틱 스토리지 |
| Cold HDD(sc1) | st1보다 훨씬 저렴한 비용의 마그네틱 스토리지. 접근 빈도가 낮을 때 사용 |

#### EC2 생성 시 EBS 생성: 스토리지 볼륨 설정

- 루트 볼륨(OS 볼륨) 유형과 크기
- 데이터 볼륨 추가 가능: 루트 볼륨 외 데이터를 저장할 볼륨

#### EBS 백업: 스냅샷

- 스냅샷은 특정 시점의 서버 상태이다.

![1798441023885](image/cloud_security/1798441023885.png)

### Amazon EC2 연결 접근

- EC2 연결 방법: SSH
    - 서버에 SSH로 접속한다.
        ![1798441205232](image/cloud_security/1798441205232.png)
    - 키 페어를 사용해서 서버에 로그인한다.
        ![1798441210394](image/cloud_security/1798441210394.png)

## [점프] 서버란?

리소스에 대한 설정을 모든 리소스에 수행하기란 매우 어려우며 설정이 누락될 가능성도 높다. 따라서 모든 리소스에 접속할 수 있는 입구인 **점프 서버**를 준비하고, 해당 서버를 경유해야만 각 리소스에 접속할 수 있는 방식을 많이 사용한다.

점프 서버는 EC2(Amazon Elastic Compute Cloud, Amazon EC2)를 이용해 구축할 수 있다. 점프 서버 자체는 목적한 리소스로의 통로 이외의 용도는 없다. 점프 서버로의 접속 방법은 OS 종류에 따라 다양하지만 실습에서는 SSH(Secure Shell)를 이용해 접속한다. SSH를 경유하려면 비밀 키와 공개 키라는 키 페어를 준비해야 한다.

## SSH 접속에 필요한 키 페어 준비하기

윈도우 10 이전의 윈도우 OS에서는 PuTTY라는 오픈 소스 SSH 클라이언트가 널리 사용되었다. 이때는 ppk형식을 이용한다. 한편 윈도우 10이나 맥, 리눅스 등의 OS에서는 ssh 명령어를 제공한다. 이때는 pem형식을 이용한다.

1. EC2 대시보드의 `네트워크 및 보안` → `키 페어`를 선택하고 `키 페어 생성`을 누른다.
2. 키 페어 정보를 입력한다.
    - 이름: `yourname`
    - 키 페어 유형: RSA
    - 프라이빗 키 파일 형식: `.pem`(OpenSSH와 함께 사용) / `.ppk`(PuTTY와 함께 사용)
3. 키 페어 생성 완료를 확인하고 다운로드된 `yourname.pem` 파일을 보관한다.

## [점프] 서버 준비하기

1. EC2 대시보드에서 `인스턴스`를 선택하고 `인스턴스 시작`을 누른다.
2. AMI 선택: `Amazon Linux 2 AMI (HVM)`을 선택한다.
    - **AMI 선택 목록**

    | 탭 이름 | 설명 |
    | :---: | --- |
    | 나의 AMI | 생성한 EC2 인스턴스의 백업(백업은 운용자가 자유롭게 만들 수 있음) |
    | AWS Marketplace | AWS에 등록된 서드 파티 AMI |
    | 커뮤니티 AMI | 커뮤니티에서 생성한 AMI |
3. 인스턴스 유형 선택: `t2.micro`(프리 티어 사용 가능)를 선택한다.
4. 인스턴스 세부 정보를 구성하고 `다음: 스토리지 추가`를 누른다.
    - 네트워크: `sample-vpc`
    - 서브넷: `sample-subnet-public01`
    - 퍼블릭 IP 자동 할당: 활성화
5. 스토리지를 확인(루트 8GiB, 범용 SSD)하고 `다음: 태그 추가`를 누른다.
6. 보안 그룹 구성: `기존 보안 그룹 선택`에서 `default`, `sample-sg-bastion`을 선택한다.
    - 일반적으로 보안 그룹은 용도별로 생성한 뒤 이들을 조합해 리소스에 설정한다. 
    - **설정할 보안 그룹**
        | 보안 그룹 | 설명 |
        | :---: | --- |
        | default | VPC 안의 모든 리소스로부터 통신을 허가 |
        | sample-sg-bastion | 임의의 외부로부터 SSH 통신을 허가 |
7. 검토 화면에서 `시작하기`를 누른다.

### 접속 확인하기

1. 인스턴스(`sample-ec2-bastion`) 요약 화면에서 `연결`을 누른다.
2. `EC2 인스턴스 연결` 탭에서 퍼블릭 IP 주소와 사용자 이름(`ec2-user`)을 확인한다.
3. `연결`을 누른다.

### Tagging

- 생각해 보기: 태그는 꼭 필요할까?, 태그의 의미는 무엇일까?
    - 여러 EC2 인스턴스를 만들면 어떤 인스턴스가 어떤 용도로 쓰이는지 파악하기 어려워진다. 따라서 인스턴스를 식별하는 정보로 태그를 이용한다.
- Tag
    - 리소스 구성의 위한 메타데이터 키페어(예: Name=WebServer1, Team=Prod1)
    - 리소스 이름, 별명, 팀 구분 등을 위해 사용
- Tagging의 장점
    - 관리 편의
        - Tag 별 리소스 쿼리 가능
        - Tag 별 권한 제어 가능
        - 리소스 그룹 지정
    - 비용 관리 용이
- 태그 편집기


### 실습3 - 인스턴스 생성 및 연결

1. 콘솔 > EC2에서 EC2를 생성한다.
    - 인스턴스 시작
        ![2026-12-28_161218](image/cloud_security/2026-12-28_161218.png)
    - 이름 입력: MyTestServer02
    - Amazon Linux2023
    - t2.micro (t3.micro)
    - 키페어 생성
        ![2026-12-28_161319](image/cloud_security/2026-12-28_161319.png)
        - 키 이름 입력 후 키페어 생성
            ![2026-12-28_161640](image/cloud_security/2026-12-28_161640.png)
    - Default VPC
    - 서브넷: `편집` 눌러서 서브넷 아무거나 하나 선택
    - 공인 IP 자동할당: 활성화
    - 보안 그룹: 22
    - `인스턴스 시작` 버튼 클릭
2. EC2 생성 후, 상세 내용을 살펴본다.
    - `모든 인스턴스 보기` 클릭
3. EC2에 연결하여 명령쉘로 들어간다.
    - 연결 선택<br>
    ![2026-12-28_163020](image/cloud_security/2026-12-28_163020.png)
    - `EC2 인스턴스 연결` > `연결` 클릭<br>
    ![2026-12-28_163103](image/cloud_security/2026-12-28_163103.png)
4. SSH로 연결한다. (SSM Session Manager로 연결)
    - 시작에서 `git bash` 입력
        ```bash
        EZ@DESKTOP-UB7JF3T UCRT64 ~
        $ cd Downloads

        EZ@DESKTOP-UB7JF3T UCRT64 ~/Downloads
        $ ls *KP*
        MyKP001.pem
        ```
    - 퍼블릭 IPv4 주소 복사
    ![2026-12-28_162636](image/cloud_security/2026-12-28_162636.png)
        ```bash
        ssh -i MyKP001.pem ec2-user@35.87.205.12
        ```
5. 실습 마무리: EC2를 종료(삭제)한다.
    - 점프 서버의 연결을 끊을 때는 `logout` 또는 `exit` 명령을 입력하거나 키보드에서 `Ctrl+D`키를 누른다.
#### Key pair 선택 (참조)

- 생성된 EC2 인스턴스에 SSH로 접근(Login)은 keypair를 이용
    - ※ 일반적인 SSH 인증 방식: ID/패스워드, Public/Private key pair
    - → AWS EC2는 Public/Private key pair 인증 방식을 사용
- AWS Systems Manager 서비스의 session manager
    - Key Pair 없이 EC2 인스턴스 접근(login)
    - EC2 Instance profile에 SSM 권한이 부여되어 있어야 함
    - 예) AWS 관리형 정책: `AmazonSSMManagedInstanceCore`

![1798441238225](image/cloud_security/1798441238225.png)

### 실습4 - EBS 생성 및 연결(EC2에 디스크 추가)

1. 만들어져있는 EC2가 존재하는지 확인한다.
2. 콘솔 > EC2 > EBS > 볼륨 > 볼륨 생성에서 EBS(1G, gp3)를 생성한다.
3. EBS 연결: 볼륨 선택 → 작업 > 볼륨 연결(인스턴스 선택)
4. EC2에 연결하여(connect or ssh) File system으로 사용한다.

    ```bash
    df -k
    sudo mkfs /dev/sdf
    sudo mkdir /appdir
    sudo mount /dev/sdf /appdir
    df -k
    cd /appdir
    sudo touch a b c d
    sudo mkdir A B C D
    ls
    ```

5. 실습 마무리
    - EC2 중지(stop)
    - EBS 연결분리 및 삭제
    - EC2 종료하기(terminate)

## 요약 키워드

- EC2 기능
- EC2 주요 요소
- EC2 생성
- EC2 ssh 연결
- EBS 기능 및 사용

# <a id="aws-web"></a>6. 웹 서버 준비하기

- 실습을 통한 웹 서버 구현
    - 웹 서버 준비하기 및 접속 확인하기

## 웹 서버란?

- 웹 서버의 역할

```mermaid
flowchart LR
    client["💻 PC 브라우저<br>📱 모바일 애플리케이션"]
    subgraph server[" "]
        web["웹 서버"]
        html["📄 HTML 파일"]
        prog["⚙️ 프로그램"]
    end
    db[("DB 서버")]

    client -->|"요청"| web
    web -->|"HTML/JSON 등"| client
    html -->|"로딩"| web
    prog -->|"실행 결과"| web
    prog -->|"SQL"| db
    db -->|"검색 결과"| prog
```

## 웹 서버 준비하기 - EC2 리뷰

1. AMI 선택: `Amazon Linux 2 AMI (HVM)`을 선택한다.
2. 인스턴스 유형 선택: `t2.micro`를 선택하고 `다음: 인스턴스 세부 정보 구성`을 누른다.
3. 인스턴스 세부 정보를 구성한다.
    - 네트워크: `sample-vpc`
    - 서브넷: `sample-subnet-private`
    - 퍼블릭 IP 자동 할당: 비활성화
4. 스토리지를 추가하고 `다음: 태그 추가`를 누른다.
5. 기존 키 페어(`yourname | RSA`)를 선택하고, 프라이빗 키 파일에 액세스할 수 있음을 확인한 후 `인스턴스 시작`을 누른다.
6. EC2 인스턴스 `web01` 완성을 확인한다.

## 실습11 - 웹서버 인스턴스 생성 및 연결

1. 이전 실습의 네트워크 환경을 확인한다.
2. 콘솔 > EC2 > EC2 생성에서 웹서버를 생성한다.
    - Amazon Linux2 [Amazon Linux2023]
    - t2.micro [t3.micro]
    - NW 환경: **MyVPC > MyPubSubnet**
    - 공인 IP 자동 할당: **활성화**
    - 보안 그룹: 80, 443 (, 22)
    - 사용자 데이터(UserData)

```bash
#!/bin/sh

dnf upgrade -y
dnf install -y httpd wget php-mysqli php
echo "My home page Emma" >> /var/www/html/index.html
systemctl start httpd
systemctl enable httpd
```

3. 웹브라우저를 통해 웹서버에 접근한다.
4. Security Group을 변경해 접근해본다. (인바운드룰 80 삭제 후 접근)

```mermaid
flowchart TB
    subgraph region["Seoul Region (ap-northeast-2)"]
        subgraph vpc["MyVPC (10.0.0.0/16)"]
            igw["Internet Gateway"]
            subgraph a["Availability Zone (ap-northeast-2a)"]
                p1["MyPubSubnet (10.0.1.0/24)<br>WebServer (T2)"]
                v1["MyPriSubnet (10.0.3.0/24)"]
            end
            subgraph c["Availability Zone (ap-northeast-2c)"]
                p2["MyPubSubnet2 (10.0.2.0/24)"]
                v2["MyPriSubnet2 (10.0.4.0/24)"]
            end
        end
        ami["Amazon Machine Image (Web Application)"]
    end
```

5. 실습 마무리
    - WebServer(EC2) AMI를 생성한다: `myami01`
    - EC2를 종료한다.

> ※ 다음 실습 활용을 위해 MyVPC와 AMI는 삭제하지 않는다.

### 웹서버 네트워크 연결 문제시

- 네트워크 문제 해결 접근 방법
    - 보안 그룹 확인하기
    - 공인IP 할당
    - 퍼블릭 서브넷에 위치
        - 서브넷에 연결된 라우팅 테이블에 IGW가 있는지

# <a id="aws-elb"></a>7. 로드 밸런서 준비하기

- 로드 밸런서란?
- 로드 밸런서 생성하기
- EC2 AutoScaling

## 로드 밸런서란?

- ELB 기능
    - 클라이언트 요청 트래픽들을 여러 대상들에게 자동 분산

### 한줄서기

- 여러 계산대에 사람이 한 줄로 서 있다가, 가장 앞에 있는 빈 계산대로 이동 = 한줄서기
- 비슷한 작동: 요청을 균등하게 여러 웹 서버에 분산 = 로드 밸런서

```mermaid
flowchart LR
    q["👥 계산 대기자(요청)"]
    c1["계산대(웹 서버)"]
    c2["계산대(웹 서버)"]
    c3["계산대(웹 서버)"]
    c4["계산대(웹 서버)"]

    q --> c1
    q --> c2
    q --> c3
    q --> c4
```

### 로드 밸런서에 의한 트래픽 분산

```mermaid
flowchart LR
    subgraph before["로드 밸런서가 없을 때"]
        u1["👥 일반 사용자"] -->|"트래픽 집중"| s0["서버"]
    end
    subgraph after["로드 밸런서가 있을 때"]
        u2["👥 일반 사용자"] --> lb["로드 밸런서<br>(잘 분배하므로 트래픽이 집중되지 않는다)"]
        lb --> s1["서버"]
        lb --> s2["서버"]
        lb --> s3["서버"]
    end
```

### ELB 장점

- 상태 확인을 통한 애플리케이션 고가용성
- HTTPS 지원
- 애플리케이션 자동 크기 조정 지원

```mermaid
flowchart LR
    pc["💻 PC 브라우저"]
    mobile["📱 모바일 애플리케이션"]
    bad["👤 부정 사용자"]
    lb["로드 밸런서<br>② SSL 처리"]
    w1["웹 서버"]
    w2["웹 서버"]
    w3["웹 서버"]
    w4["웹 서버 ❌"]

    pc -->|"대량 요청"| lb
    mobile --> lb
    bad --x|"③ 부정 요청 대응"| lb
    lb -->|"① 요청 분산"| w1
    lb --> w2
    lb --> w3
    lb --x w4
```

### ELB 종류

- ALB(Application Load Balancer)
    - L7 레이어의 애플리케이션 컨텐츠 기반 로드 분산
    - HTTP, HTTPS 기반
    - 추가적인 보안 계층
- NLB(Network Load Balancer)
    - L4 레이어의 IP, Port 기반 로드 분산
    - TCP, UDP 기반

| 유형 | 특징 | 용도 |
| :---: | --- | --- |
| **ALB(Application Load Balancer)** | HTTP나 HTTPS 접근에 특화됨 | 웹사이트나 REST API를 제공하는 사이트 |
| **Network Load Balancer** | 다양한 통신에 대응할 수 있음 | 게임, 채팅 등 |
| **Classic Load Balancer** | 앞의 두 로드 밸런서가 등장하기 전에 사용됨 | 특별히 Classic Load Balancer를 선택해야 하는 경우는 거의 없음 |

## Elastic Load Balancing

- ALB: 애플리케이션 컨텐츠 기반 로드 분산
    - URL, HTTP 헤더 조건(예, Host) 및 메서드, 소스 IP 주소 등 기반으로 규칙을 구성하여 요청을 라우팅

```mermaid
flowchart LR
    user["👤 사용자"] --> alb["ALB"]
    alb -->|"example.com/blog"| g1["대상 그룹"]
    alb -->|"example.com/cafe"| g2["대상 그룹"]
    alb -->|"example.com/game"| g3["대상 그룹"]
```

## 로드 밸런서 생성하기

### 가용 영역 지정

- 로드 밸런서가 이용하는 가용 영역에 포함된 퍼블릭 서브넷을 지정한다.

```mermaid
flowchart TB
    net(("☁️ Internet"))
    subgraph vpc["VPC"]
        alb["Application Load Balancer"]
        subgraph az1["Availability Zone 1"]
            p1["Public subnet"]
            subgraph v1["Private subnet"]
                w1["웹 서버"]
            end
        end
        subgraph az2["Availability Zone 2"]
            p2["Public subnet"]
            subgraph v2["Private subnet"]
                w2["웹 서버"]
            end
        end
    end

    net --> alb
    alb --> w1
    alb --> w2
```

### 로드 밸런서와 대상 그룹

```mermaid
flowchart LR
    client["💻📱 클라이언트"]
    subgraph lbs["로드 밸런서 설정"]
        lb["로드 밸런서 sample-elb<br>HTTP, HTTPS"]
    end
    subgraph tg["대상 그룹 설정"]
        t1["Target group 1"]
        t2["Target group 2"]
    end

    client --> lb
    lb -->|"조건-1"| t1
    lb -->|"조건-2"| t2
```

### 생성 순서

1. EC2 대시보드의 `로드 밸런싱` → `로드밸런서`를 선택하고 `로드 밸런서 생성`을 누른다.
2. 로드 밸런서 유형에서 `Application Load Balancer`의 `Create`를 누른다.
3. VPC와 가용 영역을 설정한다.
    - VPC: `sample-vpc`
    - ap-northeast-2a: `sample-subnet-public01`
    - ap-northeast-2c: `sample-subnet-public02`
4. 리스너 및 라우팅에서 `HTTP:80` 리스너의 `Create target group`을 누른다.
5. 대상 그룹의 Health checks를 설정하고 `Next`를 누른다.
    - Health check protocol: `HTTP`
    - Health check path: `/`
6. 타깃으로 웹 서버 인스턴스 2대를 선택하고 포트(`3000`)를 입력한 후 `Include as pending below` → `Create target group`을 누른다.

### 작동 확인

1. `대상 그룹` → `Targets` 탭에서 Health status가 `healthy`인지 확인한다.
2. `로드밸런서` → `설명` 탭에서 DNS 이름을 복사한다.
3. 웹 브라우저로 DNS 이름에 접속하여 `hello world`가 표시되는지 확인한다.

## ELB(추가)

- 관리형 서비스
    - Load Balancer 설정, 운영, 확장, 관리를 AWS가 대신 처리
        - 요청 트래픽에 맞는 자동 확장
        - 고가용성: 여러 AZ 걸쳐
        - 관리: 패치, 업데이트 등
        - 인증서(CA) 적용 및 암호화 전송 가능
        - 모니터링
    - 참고) 비관리형 Load Balancer: Nginx, HAProxy
        - 직접 구축, 설정, 관리
- 라우팅 알고리즘
    - ALB
        - 라운드 로빈(Round Robin - 기본)
        - 최소 미처리 요청수(Least Outstanding Requests, LOR)
        - 가중치 무작위(Weighted Random)
    - NLB
        - 흐름 해시 알고리즘(Flow Hash Algorithm)

## EC2 오토 스케일링

### 오토 스케일링의 필요

- 요일별 필요 용량(Capacity). 막대 높이는 그림을 보고 옮긴 상대값이다.

```mermaid
xychart-beta
    title "Capacity by Day of the Week"
    x-axis [Su, M, T, W, Th, F, Sa]
    y-axis "Capacity" 0 --> 100
    bar [25, 75, 93, 100, 50, 62, 15]
```

- 고정 용량: 최대치에 맞추면 남는 부분이 Unused Capacity가 된다.
- Auto Scaling: 필요에 따라 용량을 조정한다. (Auto Scaling adjusting capacity as needed)

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

### 로드 처리를 위해 EC2의 개수 자동 조정

```mermaid
flowchart LR
    subgraph low["액세스가 적어질 때 - 서버를 줄여서 비용을 감소"]
        u1["👥 일반 사용자"] --> e1["ELB"] --> s1["서버"]
        a1["Auto Scaling"] --- s1
    end
    subgraph high["액세스가 많아질 때 - 서버를 늘려서 액세스에 대응"]
        u2["👥 일반 사용자"] --> e2["ELB"]
        e2 --> s2["서버"]
        e2 --> n1["NEW! 서버"]
        e2 --> n2["NEW! 서버"]
        a2["Auto Scaling"] --- s2
        a2 --- n1
        a2 --- n2
    end
```

### AmazonEC2 Auto Scaling란?

- 애플리케이션의 부하를 처리할 수 있는 EC2 인스턴스 수량을 min과 max 수량 사이에서 자동 추가 및 제거를 통해 유지

> ※ 확장 / 축소 개념
> - Scale-out vs Scale-in
> - Scale-up vs Scale-down

```mermaid
flowchart TB
    subgraph asg["Auto Scaling group"]
        subgraph max["Maximum size"]
            subgraph des["Desired capacity"]
                subgraph min["Minimum size"]
                    m["🟧 인스턴스"]
                end
                d["🟧 인스턴스"]
            end
            x["⬜ Scale out as needed"]
        end
    end
```

### 오토 스케일링 장점과 요소

- 오토 스케일링 장점
    - 향상된 가용성
    - 비용 절감
- 오토 스케일링 요소
    - ASG(Auto Scaling Group)
        - min/max/desired
    - 시작 템플릿: 인스턴스 구성 정보 지정
        - AMI, 인스턴스 유형, 보안그룹, 키페어 등
    - 오토스케일링 정책

### 오토 스케일링 정책

- 수동
- 자동
    - 예약된 일정
    - 초기값 유지
    - 동적 조정정책
        - 단순 조정정책
        - 단계 조정정책
        - 대상추적 조정정책
- 예측 기반

## ELB, 오토 스케일링 & CloudWatch

```mermaid
flowchart TB
    users["👥 Users"]
    subgraph cloud["Amazon Web Services Cloud"]
        subgraph region["Region"]
            subgraph vpc["VPC"]
                alb["Application Load Balancer"]
                subgraph asg["Auto Scaling group"]
                    subgraph sg["Amazon EC2 security group"]
                        i1["Availability Zone<br>Subnet - Instances"]
                        i2["Availability Zone<br>Subnet - Instances"]
                        i3["Availability Zone<br>Subnet - Instances"]
                    end
                end
            end
        end
    end

    users -->|"HTTP/S requests"| alb
    alb --> asg
```

```mermaid
flowchart LR
    elb["ELB<br>Auto Scaling Group(Amazon EC2)"]
    cw["CloudWatch"]
    as["Auto Scaling"]

    elb ==> cw ==> as ==> elb
```

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

## 실습12 - ELB & ASG의 활용을 통한 고가용성

1. 기존 NW 환경을 확인한다.
2. 보안그룹을 생성한다: `sgalb`, `sgweb`
3. 대상그룹을 생성한다: 콘솔 > EC2 > 대상그룹 - `mytg`
4. ELB를 생성한다: 콘솔 > EC2 > ELB - `myalb`
    - ALB 선택: 두개의 퍼블릭 서브넷에 외부 ELB
5. 런치템플릿을 생성한다: 콘솔 > EC2 > 런치 템플릿 - `xxxxlt`(`emmalt`)
    - AMI(이전 실습에서 만든 고객 생성 AMI), t2.micro, 보안그룹
6. AutoScaling 그룹을 생성한다: 콘솔 > EC2 > AutoScaling 그룹 - `myasg`
    - 초기값유지(2:2:2), ALB 대상 그룹으로 연동, ELB로 상태확인
7. 대상 그룹 상태를 확인한다. (상태 확인: healthy)
8. 확장을 확인한다. (EC2 종료 후 확장 확인)
9. 마무리
    - ASG & ELB 삭제
    - 대상 그룹 삭제
    - AMI 등록 취소 & AMI 스냅샷 삭제
    - 실행 중 인스턴스 삭제

```mermaid
flowchart TB
    subgraph region["Seoul Region (ap-northeast-2)"]
        subgraph vpc["MyVPC (10.0.0.0/16)"]
            igw["Internet Gateway"]
            alb["Application Load Balancer<br>myelb01.elb.amazonaws.com"]
            subgraph a["Availability Zone (ap-northeast-2a)"]
                p1["MyPubSubnet (10.0.1.0/24)"]
                v1["MyPriSubnet (10.0.3.0/24)"]
            end
            subgraph c["Availability Zone (ap-northeast-2c)"]
                p2["MyPubSubnet2 (10.0.2.0/24)"]
                v2["MyPriSubnet2 (10.0.4.0/24)"]
            end
            subgraph asg["Auto Scaling group"]
                w1["Web Instance"]
                w2["Web Instance"]
            end
        end
        ami["Amazon Machine Image (Web Application)"]
    end

    igw --> alb --> asg
```

## 요약 키워드

- 로드 밸런서 기능 및 종류
- 로드 밸런서 생성 및 작동 확인
- EC2 AutoScaling

# <a id="aws-db"></a>8. 데이터베이스 서버 준비하기

- 데이터베이스 서버란?
- RDS
- 파라미터 그룹/옵션 그룹 생성하기
- 서브넷 그룹 생성하기
- 데이터베이스 생성하기
- DynamoDB

## 데이터베이스 서버란?

### 관계형 데이터베이스의 특징

- SQL이라는 언어로 질의한다.
- 참조 관계인 여러 테이블로 데이터를 관리한다.

```sql
SELECT *
FROM purchase
WHERE
    dt > '2019/11/01'
```

- 사용자 테이블

| ID | 이름 | 성별 |
| :---: | :---: | :---: |
| 1 | 민수 | 남 |
| 2 | 지선 | 여 |

- 제품 테이블

| ID | 제품명 | 단가 |
| :---: | :---: | ---: |
| 1 | 데스크톱PC | 798,000 |
| 2 | 노트북 | 1,580,000 |
| 3 | 태블릿 | 340,000 |

- 구매 테이블

| 사용자 ID | 제품 ID | 구매일 |
| :---: | :---: | :---: |
| 1 | 1 | 2019/11/02 |
| 1 | 3 | 2019/12/20 |
| 2 | 1 | 2019/10/14 |
| 2 | 1 | 2019/10/14 |
| 2 | 2 | 2020/01/04 |

### DBMS

- 데이터베이스에 대한 명령

```mermaid
flowchart LR
    prog["👤💻 프로그램<br>(관리 도구)"] -->|"SQL 문"| dbms["DBMS"] -->|"조작"| db[("데이터베이스")]
```

- 다양한 DBMS

| DBMS | URL |
| --- | --- |
| MySQL | https://www.mysql.com/ |
| PostgreSQL | https://www.postgresql.org/ |
| MariaDB | https://mariadb.org/ |
| Amazon Aurora | https://aws.amazon.com/ko/rds/aurora/ |

### 데이터베이스 종류

```mermaid
flowchart LR
    root["데이터베이스의 종류"]
    root --- r["관계형 데이터베이스(RDBMS)"]
    root --- n["비관계형 데이터베이스(NoSQL)"]
    n --- kv["키 밸류 스토어 데이터베이스"]
    n --- doc["문서 기반 데이터베이스"]
    n --- g["그래프 데이터베이스"]
```

## RDS

- Amazon RDS 기능: 관계형 데이터베이스의 관리형 서비스
- RDS를 사용한다면 클라우드에서 데이터베이스를 이용할 수 있다.
- 현재 사용하고 있는 데이터베이스를 그대로 이전할 수 있다.
    - Amazon Aurora, PostgreSQL, MySQL, MariaDB, Oracle Database, SQL Server

> ※ 용어: 비관리형 DB

### 관리형 서비스와 비관리형 서비스

| 항목 | On-premise | EC2 | RDS / Aurora |
| :---: | :---: | :---: | :---: |
| App optimization | 🟦 | 🟦 | 🟦 |
| Scaling | 🟦 | 🟦 | 🟧 |
| High availability | 🟦 | 🟦 | 🟧 |
| Database backups | 🟦 | 🟦 | 🟧 |
| DB s/w patches | 🟦 | 🟦 | 🟧 |
| DB s/w installs | 🟦 | 🟦 | 🟧 |
| OS patches | 🟦 | 🟦 | 🟧 |
| OS installation | 🟦 | 🟧 | 🟧 |
| Server maintenance | 🟦 | 🟧 | 🟧 |
| Rack & stack | 🟦 | 🟧 | 🟧 |
| Power, HVAC, Network | 🟦 | 🟧 | 🟧 |

- 🟦 Custom managed / 🟧 AWS managed

> 출처: https://www.bespinglobal.com/blog/tech-blog-180327-rds/

| 항목 | 매니지드 서비스(RDS) | 독자 도입(EC2의 MySQL 등) |
| :---: | :---: | :---: |
| 데이터 관리 | 직접 | 직접 |
| 모니터링 | RDS 조작 범위 | 직접 |
| 데이터베이스 제품 | RDS 조작 범위 | 직접 |
| 스케일링 | RDS 조작 범위 | 직접 |
| OS | RDS 조작 범위 | 직접 |

- RDS 조작 범위는 AWS 이용자는 의식할 필요 없다.

### RDS 인스턴스 크기

```mermaid
flowchart LR
    root["인스턴스 클래스"]
    root --- s["표준"] --- s1["db.m5, db.m4,<br>db.m3, db.m1"]
    root --- m["메모리 최적화"] --- m1["db.x1e, db.x1,<br>db.r5, db.r4,<br>db.r3, db.m2"]
    root --- b["버스트 성능"] --- b1["db.t3, db.t2"]
```

> ※ 유연한 수직확장

### Multi-AZ

- 프라이머리 인스턴스 & 예비 복제본(Standby replica)를 다중 AZ 배포: 장애 조치를 통한 고가용성
- 데이터는 프라이머리에서 동기화된다.

```mermaid
flowchart LR
    subgraph seoul["서울 리전"]
        subgraph a["AZ"]
            p[("프라이머리 인스턴스")]
        end
        subgraph b["AZ"]
            s[("예비 복제본")]
        end
    end

    p --> s
```

- 응용 프로그램은 인스턴스가 아닌 엔드포인트에 접속한다.
- 프라이머리 인스턴스에 장애가 발생하면 엔드포인트의 목적지는 자동으로 예비 복제본으로 변경되고 예비 복제본이 프라이머리로 승격된다.

```mermaid
flowchart TB
    app["응용 프로그램"]
    ep["엔드포인트<br>db1.123456789012.region.rds.amazonaws.com"]
    subgraph seoul["서울 지역"]
        subgraph a["AZ"]
            p[("프라이머리 인스턴스 💥 장애")]
        end
        subgraph b["AZ"]
            s[("예비 복제본 → 프라이머리")]
        end
    end

    app --> ep --> s
```

### 읽기 전용 복제본

- 프라이머리 인스턴스에서 복제된 읽기 전용 인스턴스
- 읽기가 많은 경우 읽기 전용 복제본으로 읽기 부하를 분산

```mermaid
flowchart TB
    app["접속처 응용 프로그램"]
    p[("프라이머리 인스턴스")]
    r1[("읽기 전용 복제본")]
    r2[("읽기 전용 복제본")]

    app -->|"쓰기 처리"| p
    app -.->|"읽기 처리"| p
    app -.->|"읽기 처리"| r1
    app -.->|"읽기 처리"| r2
```

### RDS 접근 제어

- NACL과 Security group을 이용 접근제어
- EC2와 RDS 모두 네트워크 ACL과 보안 그룹에서 접근 제어를 수행
- 네트워크 ACL은 서브넷마다 설정. 같은 ACL을 여러 서브넷에 설정할 수 있음
- 인스턴스에 보안 그룹을 설정(프라이머리, 예비 공통)한다.

```mermaid
flowchart TB
    subgraph vpc["VPC (10.0.0.0/16)"]
        subgraph acl1["네트워크 ACL"]
            subgraph s0["프라이빗 서브넷 (10.0.0.0/24)"]
                subgraph g1["보안 그룹"]
                    e1["EC2"]
                end
            end
        end
        subgraph acl2["네트워크 ACL"]
            subgraph s1["프라이빗 서브넷 (10.0.1.0/24)"]
                subgraph g2["보안 그룹"]
                    e2["EC2"]
                end
            end
        end
        subgraph dbsg["보안 그룹"]
            subgraph s2["프라이빗 서브넷 (10.0.2.0/24) + 네트워크 ACL"]
                r1[("프라이머리")]
            end
            subgraph s3["프라이빗 서브넷 (10.0.3.0/24) + 네트워크 ACL"]
                r2[("프라이머리")]
            end
        end
    end
```

### RDS 데이터베이스 백업

- 자동 백업(보존기간 0~35일): 지정한 일 수 만큼의 스냅샷 자동 유지
    - 0은 자동백업 비활성화
    - 첫번째 전체 스냅샷 이후 후속 스냅샷은 증분식(변경분만 저장)
- 수동 백업: 수동 스냅샷 생성(35일 이상 백업 보존)
- 특정 시점 복원(PITR, Point in Time Recovery): 특정 시간을 지정하여 복원(최소 5분전, 보전 기간 내)

### RDS 구성

```mermaid
flowchart LR
    subgraph rds["RDS 구성"]
        engine[("데이터베이스 엔진")]
        pg["📄 파라미터 그룹"]
        og["📄 옵션 그룹"]
        sg["📄 서브넷 그룹"]
    end
```

## 파라미터 그룹

- 파라미터 그룹: 주로 데이터베이스 엔진 고유 설정, DB 튜닝 설정

1. RDS 대시보드에서 `파라미터 그룹`을 선택하고 `파라미터 그룹 생성`을 누른다.
2. 세부 정보를 입력하고 `생성`을 누른다.
    - 파라미터 그룹 패밀리: `mysql8.0`
    - 유형: `DB Parameter Group`
    - 그룹 이름: `sample-db-pg`
    - 설명: `sample parameter group`

## 옵션 그룹

- 옵션 그룹: RDS 고유 설정, AWS 데이터베이스 모니터링 관련 설정

1. RDS 대시보드에서 `옵션 그룹`을 선택하고 `그룹 생성`을 누른다.
2. 세부 정보를 입력하고 `생성`을 누른다.
    - 이름: `sample-db-og`
    - 설명: `sample option group`
    - 엔진: `mysql`
    - 메이저 엔진 버전: `8.0`

## 서브넷 그룹 생성하기

- 서브넷 그룹: DB 인스턴스를 여러 가용 영역에 분산 배치하기 위한 서브넷 모임, 가용성 및 성능을 높일 수 있음

1. RDS 대시보드에서 `서브넷 그룹`을 선택하고 `DB 서브넷 그룹 생성`을 누른다.
2. 세부 정보를 입력한다.
    - 이름: `sample-db-subnet`
    - 설명: `sample db subnet`
    - VPC: `sample-vpc`
3. 서브넷 추가에서 가용 영역(`ap-northeast-2a`, `ap-northeast-2c`)을 선택한다.
4. 서브넷(`10.0.64.0/20`, `10.0.80.0/20`)을 선택하고 `생성`을 누른다.

## 데이터베이스 생성하기

### RDS 사용 절차

```mermaid
flowchart TB
    s1["① AWS에 로그인한다<br>리전을 선택하고 관리 콘솔에 접속한다<br>RDS 대시보드에 접속한다"]
    s2["② DB 인스턴스를 생성한다<br>DB를 생성한다<br>엔진을 선택한다<br>템플릿을 선택한다<br>DB 사양을 지정한다<br>상세 설정(DB 설정)을 한다"]
    s3["③ RDS에 접속한다<br>EC2에서 RDS로 접속한다<br>DB 클라이언트(관리 도구)에서 접속한다"]
    s4["④ 데이터를 입력한다<br>기존 데이터 가져오기<br>신규 데이터의 입력, 삭제, 변경하기"]

    s1 --> s2 --> s3 --> s4
```

### 생성 순서

1. RDS 대시보드에서 `데이터베이스`를 선택하고 `데이터베이스 생성`을 누른다.
2. 엔진 옵션: `MySQL`(MySQL Community, 8.0.23)을 선택한다.
3. 템플릿: `프리 티어`를 선택한다.
4. 설정을 입력한다.
    - DB 인스턴스 식별자: `sample-db`
    - 마스터 사용자 이름: `admin`
    - 마스터 암호와 암호 확인
5. 스토리지를 설정한다.
    - 스토리지 유형: 범용 SSD(gp2)
    - 할당된 스토리지: 20GiB
    - 스토리지 자동 조정 활성화(최대 1000GiB)
6. 가용성 및 내구성: `대기 인스턴스를 생성하지 마세요`를 선택한다.
7. 연결을 설정한다.
    - VPC: `sample-vpc`
    - 서브넷 그룹: `sample-db-subnet`
    - 퍼블릭 액세스: 아니요
    - VPC 보안 그룹: `default`
    - 데이터베이스 포트: `3306`
8. 데이터베이스 인증: `암호 인증`을 선택한다.
9. 추가 구성에서 DB 파라미터 그룹(`sample-db-pg`), 옵션 그룹(`sample-db-og`)을 선택한다.
10. `데이터베이스 생성`을 누른다.

### 작동 확인

1. `데이터베이스` → `sample-db` → `연결 & 보안` 탭에서 엔드포인트와 포트(`3306`)를 확인한다.

```mermaid
flowchart LR
    subgraph ready["데이터베이스 준비"]
        u1["👤 관리 콘솔"] --> r1[("RDS")]
    end
    subgraph use["데이터베이스 사용"]
        u2["👤 DB 관리 도구"] -->|"🌐"| r2[("RDS")]
        ec2["EC2와 애플리케이션"] --> r2
    end
```

## 실습14 - RDS 생성 연결

1. 보안그룹을 생성한다: `sgdb`(3306)
2. DB서브넷그룹을 생성한다: 콘솔 > RDS > DB서브넷그룹
    - `Mydbsubnetgrp01`: 두개의 퍼블릭 서브넷
3. DB 인스턴스를 생성한다: 콘솔 > RDS > DB 생성
    - MySQL, Free tier
    - DB 인스턴스 식별자: `myrdsxxxx01`
    - DB 관리자 유저, 패스워드 설정: `dbadmin` / `abcd1234`
    - db.t2.micro(db.t3.micro)
    - 스토리지 크기: 20G, 스토리지 자동 확장 활성화 체크 해제
    - MyVPC, 공개 접근: 예
    - DB 서브넷 그룹: `mydbsubnetgrp01` 선택
    - 보안그룹: `sgdb` O, `default` X
    - 향상된 모니터링 체크 해제
    - 초기 DB 생성: `mydbxxxx01`
4. SQL 클라이언트 도구 또는 CloudShell을 이용하여 연결한다.
5. 간단한 SQL을 실행한다.
6. 마무리: DB 인스턴스를 삭제한다.

```mermaid
flowchart LR
    client["SQL Client"]
    subgraph region["Seoul Region (ap-northeast-2)"]
        subgraph vpc["MyVPC (10.0.0.0/16)"]
            igw["Internet Gateway"]
            p1["MyPubSubnet (10.0.1.0/24)<br>RDS"]
            p2["MyPubSubnet2 (10.0.2.0/24)"]
            v1["MyPriSubnet (10.0.3.0/24)"]
            v2["MyPriSubnet2 (10.0.4.0/24)"]
        end
    end

    client --> igw --> p1
```

## DynamoDB

- DynamoDB
    - 키-값 데이터 유형의 비관계형(NoSQL) 데이터베이스
    - 단순 데이터 구조: 복잡한 검색보다 고속 데이터 검색
    - 스키마 유연성이 높음
    - 완전 관리형 서비스, 서버리스

| PersonID (Partition key) | Attributes |
| :---: | --- |
| 101 | LastName: Smith, FirstName: Fred, Phone: 555-4321 |
| 102 | LastName: Jones, FirstName: Mary, Address: `{"Street":"123 Main","City":"Anytown","State":"OH","ZIPCode":12345}` |
| 103 | LastName: Stephens, FirstName: Howard, FavoriteColor: Blue, Address: `{"Street":"123 Main","City":"London","PostalCode":"ER3 5K8"}` |

### DynamoDB 기능 및 특징

- 일관된 성능: 00 ms 미만의 성능
- 무제한 처리량
- 서버관리 불필요: 테이블과 기본 키(파티션키, 정렬키-optional) 생성 후 즉시 사용
- 사례
    - 수백만 사용자 및 초당 수백만 건의 요청 처리
    - 모바일 게임 순위표, 장바구니 및 고객 프로필

### DynamoDB 가용성

- 데이터 중복 저장: 3개의 AZ에 데이터 복제
- 변경된 데이터는 즉시 다른 AZ에 복사된다.
- PITR을 활성화하면 원하는 시점으로 데이터를 되돌릴 수 있다.

```mermaid
flowchart TB
    subgraph ddb["DynamoDB"]
        a1["AZ 1<br>테이블 A: 레코드 ①, ②"]
        a2["AZ 2<br>테이블 A: 레코드 ①, ②"]
        a3["AZ 3<br>테이블 A: 레코드 ①, ②"]
        pitr["PITR 백업"]
    end

    a1 --> a2
    a1 --> a3
    a1 --> pitr
    pitr --> a2
```

- 백업
    - 자동 백업으로 특정 시점 복원 가능
    - 수동 백업 지원

## 실습15 - DynamoDB 테이블 생성

1. 테이블을 생성한다: 콘솔 > DynamoDB > 테이블, `mytbl01`
    - 기본키 설정(파티션키): `id`
2. 테이블에 데이터를 추가한다(항목 생성).
    - 추가 항목 생성시 다른 속성 추가해서 생성 해보기(`name`, `addr`, `phone`, `class` …)
3. 테이블을 검색한다: DynamoDB > 항목 탐색
    - 스캔
    - 쿼리
4. 항목을 삭제한다.
5. 마무리: 테이블을 삭제한다.

## 그외 AWS 데이터베이스

- AWS에는 관계형 데이터베이스나 키 밸류 스토어 데이터베이스 이외에도 다양한 데이터베이스가 있다.
    - DocumentDB(문서 기반 데이터베이스)
    - Neptune(그래프 데이터베이스)
    - Timestream(시계열 데이터베이스)
    - Quantum Ledger Database(장부 데이터베이스)

| 데이터베이스 유형 | 사용 사례 | AWS 서비스 |
| :---: | --- | --- |
| 관계형 | 기존 애플리케이션, 전사적 자원 관리(ERP), 고객 관계 관리(CRM), 전자 상거래 | Amazon Aurora, Amazon RDS, Amazon Redshift |
| 키-값 | 높은 트래픽의 웹 애플리케이션, 전자 상거래 시스템, 게임 애플리케이션 | Amazon DynamoDB |
| 인 메모리 | 캐싱, 세션 관리, 게임 순위표, 지리 공간 애플리케이션 | Amazon ElastiCache, Amazon MemoryDB for Redis |
| 문서 | 콘텐츠 관리, 카탈로그, 사용자 프로필 | Amazon DocumentDB(MongoDB 호환) |
| 와이드 컬럼 | 장비 관리, 플릿 관리 및 경로 최적화에 사용하는 대규모 산업용 앱 | Amazon Keyspaces |
| 그래프 | 부정 탐지, 소셜 네트워킹, 추천 엔진 | Amazon Neptune |
| 시계열 | 사물 인터넷(IoT) 애플리케이션, DevOps, 산업용 텔레메트리 | Amazon Timestream |
| 원장 | 레코드 시스템, 공급망, 등록, 은행 거래 | Amazon Ledger Database Services(QLDB) |

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

## 요약 키워드

- 데이터베이스 유형
- 관리형 서비스 VS. 비관리형 서비스
- Amazon RDS
- Amazon DynamoDB

# <a id="aws-s3"></a>9. 이미지 저장 장소 준비하기

- 스토리지
- S3
- S3 버킷 생성하기
- S3 접근 제어
- S3 다양한 기능
- S3 클래스 이해

## 스토리지

- 다양한 데이터 저장 매체
    - SSD, 하드 디스크
    - 드롭박스, 원드라이브 등
    - USB 메모리

### 스토리지와 메모리 비교

| 항목 | 스토리지 | 메모리 |
| :---: | --- | --- |
| 속도 | 느림 | 빠름 |
| 용량당 비용 | 낮음 | 높음 |
| 데이터 저장 기간 | 영구적 | 전원을 끄면 사라짐 |
| 사용 방법 | 우선 메모리에 로딩해서 사용 | 직접 사용 |
| 용도 | 텍스트나 이미지 등을 장기간 저장하는 장소 | 프로그램 작동에 필요한 정보를 일시적으로 보존하는 장소(변수 등) |

## S3

- S3(Simple Storage Service)
    - **객체기반** 클라우드 스토리지 서비스(데이터 저장 및 관리)

### S3 조작 범위

| 항목 | 매니지드 서비스(S3) | 독자 도입(EBS 등) |
| :---: | :---: | :---: |
| 데이터 관리 | 직접 | 직접 |
| 모니터링 | S3 조작 범위 | 직접 |
| 스케일링 | S3 조작 범위 | 직접 |
| OS | S3 조작 범위 | 직접 |

- S3 조작 범위는 AWS 이용자는 의식할 필요 없다.

### 리전 범위 객체 저장소

- VPC와 S3의 관계: S3는 VPC 바깥쪽에 생성

```mermaid
flowchart TB
    net(("☁️ Internet"))
    subgraph vpc["VPC"]
        alb["Application Load Balancer"]
        w1["웹 서버"]
        w2["웹 서버"]
        db[("데이터베이스 서버")]
    end
    s3["S3"]

    net --> alb
    net -->|"인터넷으로부터 직접 접근"| s3
    w2 -->|"VPC로부터 접근"| s3
```

### S3 기능: 파일 업로드와 다운로드

```mermaid
sequenceDiagram
    participant U as 👤 사용자
    participant S as 🌐 S3

    rect rgb(225, 239, 255)
        U->>S: 이 파일이 필요하다(GET)
        S->>U: 파일 전송(다운로드)
    end
    rect rgb(255, 235, 220)
        U->>S: 이 파일을 저장한다(PUT)
        U->>S: 파일 전송(업로드)
    end
```

### S3 특징

- S3는 견고한 서비스

| 특징 | 설명 |
| :---: | --- |
| 확장성 | EC2와 마찬가지로 확장, 축소가 쉽다. 사용 목적에 맞게 다양한 스토리지 클래스가 준비되어 있고 수명 주기 정책을 사용하여 자동으로 이동이 가능하다. |
| 가용성·내구성 | 99.999999999%의 데이터 내구성을 가지고 있어 장애나 오류, 위협에 강하다. S3 객체는 최소 4개의 가용 영역에 자동으로 복제되어 보존되기 때문에 어느 한쪽에 장애가 발생하더라도 계속 사용할 수 있다. |
| 신뢰성 | 암호화 기능과 접근 관리 도구가 있어 공격으로부터 지키기 쉽다. 각종 규정을 준수하며 감사 기능을 갖추고 있다. |
| 다양한 관리 기능 | 스토리지 클래스 분석, 수명 주기 정책 등을 시작으로 각종 관리 기능이 있다. 관리 기능을 사용하면 실제 사용 환경에 맞는 스토리지 클래스를 선택하는 것이 가능하다. |
| 스마트한 기능 | S3 Select라는 데이터에 쿼리를 실행하는 기능과 서비스가 있다. 그 외에 Amazon Athena, Amazon Redshift Spectrum 등의 분석 서비스와 호환되고, AWS Lambda와 연동할 수 있다. |

> ※ 규정 준수: PCI-DSS, HIPAA/HITECH, FedRAMP, 유럽 연합(EU) 데이터 보호 규칙 및 FISMA 등 규정 준수 프로그램을 유지한다.

### 버킷과 객체 의미

```text
bucketname.s3.regioncode.amazonaws.com/img01.jpg
```

- 버킷: S3에서 관리하는 데이터의 한 단위. 버킷은 여러 개 만들 수 있음

```mermaid
flowchart TB
    subgraph s3["S3"]
        subgraph bucket["버킷"]
            obj(("객체"))
            subgraph folder["폴더"]
                o1(("객체"))
                o2(("객체"))
                o3(("객체"))
            end
        end
    end
```

## S3 버킷 생성하기

1. Amazon S3에서 `버킷`을 선택하고 `버킷 만들기`를 누른다.
2. 일반 구성을 입력한다.
    - 버킷 이름: `aws-intro-sample-upload`
    - AWS 리전: 아시아 태평양(서울) `ap-northeast-2`
3. `모든 퍼블릭 액세스 차단`을 선택한다.
4. 생성한 버킷을 확인한다.

## 실습5 - 간단한 S3 생성 및 사용

1. 콘솔 > S3 > 버킷 생성에서 간단한 S3 버킷을 생성한다. (버킷 이름 유일하게)
2. 버킷 생성 후 파일을 업로드 및 다운로드한다.
3. 실습 마무리
    - 객체 삭제
    - 버킷 삭제

## 버킷 정책과 사용자 정책

- 버킷 정책: 버킷 단위로 설정
- 사용자 정책: 사용자 단위로 설정
- ACL

```mermaid
flowchart BT
    u1["👤 일반 사용자"]
    u2["👤 일반 사용자"]
    admin["👤 관리자"]
    b1["🪣 버킷 1"]
    b2["🪣 버킷 2"]
    b3["🪣 버킷 3"]

    u1 -->|"접속"| b1
    u1 --x b2
    u2 -->|"접속"| b2
    admin -->|"접속"| b1
    admin -->|"접속"| b2
    admin -->|"접속"| b3
```

- S3에 대한 액세스 제한을 설정할 수 있다.
    - 보안 주체(누가), 작업(무엇을), 리소스(어떤 것에 대해), 효과(가능 or 불가능)

```mermaid
flowchart LR
    u["👤 일반 사용자<br>보안 주체(누가)"]
    r1["🪣 리소스 (어떤 것에 대해)"]
    r2["🪣 리소스"]

    u -->|"⭕ GET 작업(무엇을)"| r1
    u --x|"불가능"| r2
```

### 버킷 정책 예

```json
{
    "Version": "2012-10-17",
    "Id": "Policy1713767923497",
    "Statement": [
        {
            "Sid": "Stmt1713767920754",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::emma0505/*"
        }
    ]
}
```

### 버킷 정책 예2

```json
{
    "Version": "2012-10-17",
    "Id": "Policy1713927288834",
    "Statement": [
        {
            "Sid": "Stmt1713927275059",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:user/alice"
            },
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::emma0505/img01.jpg"
        }
    ]
}
```

## 실습8 - 버킷 정책을 활용한 S3 권한 제어

1. 콘솔 > S3 > 버킷 생성에서 S3 버킷을 생성한다. (버킷 이름 유일하게)
2. 버킷 생성 후 파일을 업로드 및 다운로드한다.
3. 퍼블릭 권한 주기: 버킷 > 권한 > 버킷정책
4. 실습 마무리
    - 객체 삭제
    - 버킷 삭제

## 생각해보기 - 어떻게 접근 권한을 제어하면 좋을까?

- 퍼블릭 권한 제한
- 정책: IAM 정책 & 버킷 정책
- 최소 권한의 원칙

> ※ S3 데이터 보호 및 가용성
> - 암호화
> - 잠금 기능
> - 버전 관리
> - 복제

## S3 비용

- S3 요금 = 저장 용량 + 전송량
    - 저장 용량: 데이터를 저장한 양에 따라 과금 (데이터 저장 요금)
    - 전송량: 데이터를 주고받은 전송량에 따라 과금 (데이터 전송 요금)

## 스토리지 클래스 및 수명주기

### S3 수명 주기

- 스토리지 클래스는 사용자의 사용 목적에 따라 선택할 수 있다.

| 클래스 | 설명 |
| :---: | --- |
| Standard | Standard |
| IT | 상황에 따라서 계층을 바꿀 수 있다 |
| IA | 저장 비용은 싸지만 전송량에 대한 비용이 비싸다 |
| Glacier | 아카이브를 사용하는 데 적합하다 |

- 액세스 빈도에 따라 두 계층을 이동한다.

```mermaid
flowchart LR
    hot["빈번한 액세스 계층"] <-->|"액세스 빈도에 따라 계층을 이동한다"| cold["간헐적 액세스 계층"]
```

| 구분 | Standard | Standard - Infrequent Access | Reduced Redundancy Storage |
| :---: | :---: | :---: | :---: |
| 내구성 | 높다 (99.999999999%) | 높다 (99.999999999%) | 낮다 (99.99%) |
| 가용성 | 높다 (99.99%) | 조금 낮다 (99.9%) | 높다 (99.99%) |

- Standard 클래스와 Glacier 클래스의 차이

```mermaid
flowchart LR
    subgraph normal["일반적인 스토리지 클래스"]
        u1["👤 사용자"] <--> s["일반적인 스토리지 클래스"]
    end
    subgraph gl["Glacier"]
        files["📦 파일"] --> g["❄️ Glacier"] -->|"다른 버킷으로 옮긴다"| b["🪣 버킷"] --> u2["👤 사용자"]
    end
```

### S3 수명주기

- 객체가 정기적으로 수행할 작업을 설정할 수 있다.

```mermaid
flowchart LR
    std["표준 클래스"] -->|"다른 클래스로 이동"| low["적은 비용의 클래스"] -->|"다른 클래스로 이동"| arc["아카이브용 클래스"]
    std -->|"유지 기간 종료"| t1["🗑️ 쓰레기통"]
    low -->|"유지 기간 종료"| t2["🗑️ 쓰레기통"]
    arc -->|"유지 기간 종료"| t3["🗑️ 쓰레기통"]
```

## S3 웹 사이트 호스팅

- S3 추가 기능: 정적 웹 사이트 호스팅
- S3를 웹 서버로 사용한다.

```mermaid
flowchart LR
    subgraph file["파일 서버로 사용한다"]
        u0["👤 일반 사용자"] --> f["🪣 버킷"]
    end
    subgraph web["웹 서버로 사용한다"]
        u1["👤 일반 사용자"] --> w["🌐🪣 버킷"]
        u2["👤 일반 사용자"] --> w
        u3["👤 일반 사용자"] --> w
    end
```

- 버킷명과 URL: `http://gihyo.bucket.marvelous.sample`에서 `gihyo.bucket.marvelous.sample` 부분을 버킷명으로 지정한다.

## S3 버전 관리

- 버전 관리의 의미: 버전 관리를 통해 파일 복원

```mermaid
flowchart LR
    keep["버전을 관리한다<br>ver1, ver2, …, 바로 이전 버전, 최신 버전"]
    copy["바로 이전 버전을 복사한다"]
    del["최신 버전을 삭제한다"]

    keep -->|"복원하려면"| copy
    keep -->|"복원하려면"| del
```

## Glacier

- Glacier
    - 저렴한 데이터 보관 및 장기 백업
        - 몇 개월, 몇 년 또는 수십 년 동안 데이터를 비용 효율적으로 저장 가능
    - 안전성, 내구성
    - 복원 시간

```mermaid
flowchart LR
    s3["S3"] --> gl["Glacier"]
```

## 실습9 - S3를 이용한 정적 웹사이트 호스팅 및 버전관리

1. 콘솔 > S3 > 버킷 생성 (버킷 이름 유일하게)
2. 버킷 생성 후 파일을 업로드한다: `Index.html`
3. 속성 > 정적 웹사이트 호스팅을 활성화한다.
4. 웹페이지를 로드한다. (→ X)
5. S3 퍼블릭 권한을 갖게 한다(버킷정책). 정책생성기를 활용한다.
6. 웹페이지를 로드한다. (→ O)
7. 속성 > 버전관리 enable로 버전관리를 활성화한다.
8. 삭제 후 복원을 확인한다. (객체 > 버전표시: 삭제마커 취소)
9. 마무리: 객체 및 버킷을 삭제한다.

## S3 복제

- S3 복제의 의미: 다른 리전의 버킷에 객체를 복사한다.
- 해외에 데이터를 보존할 때는 주의가 필요하다.

```mermaid
flowchart LR
    subgraph seoul["서울 리전"]
        a["🪣 버킷"]
    end
    subgraph use["미국 동부 리전"]
        b["🪣 버킷"]
    end

    a --> b
```

## 데이터 분석 서비스와 연계

- S3 활용 예: 분석을 위한 데이터 저장소

```mermaid
flowchart LR
    athena["Athena"] <--> bucket["🪣 버킷 (객체)"]
    red["Redshift (SELECT)"] <--> bucket
    select["S3 Select"] <--> bucket
```

## CloudFront - S3와 연계

- CloudFront 개요
    - AWS CDN 관리형 서비스
    - CDN(Contents Delivery Network): 컨텐츠 전송 네트워크
        - 데이터 사용량이 많은 애플리케이션의 웹페이지 로드 속도를 높이기 위한 서버들의 네트워크
    - 캐시의 장점
        - 서버 로드 줄이고, 지연시간 단축
- 엣지 서버에 의해 웹 콘텐츠를 캐시한다.

```mermaid
flowchart LR
    u["👤 일반 사용자"]
    edge["엣지 서버<br>(캐시)"]
    s3["🌐 S3<br>(원본)"]

    u -->|"이 페이지가 보고 싶다"| edge
    edge --> u
    s3 --> edge
```

### Amazon CloudFront의 요금

- HTTP인지 HTTPS인지에 따라 요금이 다르다.
- 요청은 1만건 단위로 과금된다.
- 전송량(GB) 단위로 과금한다.
- S3에서 엣지 서버로의 전송은 무료이다.
- 캐시 삭제는 1,000건까지 무료이다.

## 요약 키워드

- S3 기능
- S3 생성 및 활용
- S3 접근 제어 방법
- S3 클래스와 수명주기
- S3의 다양한 기능 활용
- CloudFront 기능

# <a id="aws-dns"></a>10. 커스텀 도메인과 DNS 준비하기

- 도메인 이름이란?
- Route 53의 기능 알아보기
- Certificate Manager
- 도메인 이름 취득하기
- 퍼블릭 DNS에 리소스 정보 추가하기
- 프라이빗 DNS 준비하기
- SSL 서버 인증서 발행하기

## 도메인 이름이란?

### 도메인 이름 시스템

- 도메인 이름: `jpub.co.kr`

```mermaid
flowchart TB
    com["com"]
    kr["kr"]
    uk["uk"]
    kr --- co["co"]
    kr --- or["or"]
    kr --- go["go"]
    co --- jpub["jpub"]
    co --- atm["a-tm"]
    co --- google["google"]
    co --- amazon["amazon"]

    classDef pick fill:#f2d5c4,stroke:#333,color:#000
    class kr,co,jpub pick
```

### 이름 결정: 같은 도메인

```mermaid
sequenceDiagram
    participant P as 💻 PC
    participant R as Amazon Route 53<br>(jpub.co.kr을 관리)

    rect rgb(225, 239, 255)
        P->>R: A-① b.jpub.co.kr의 IP 주소는?
    end
    rect rgb(255, 235, 220)
        R->>P: A-② 222.222.222.222입니다.
    end
```

| 레코드 | IP 주소 |
| :---: | :---: |
| a.jpub.co.kr | 111.111.111.111 |
| b.jpub.co.kr | 222.222.222.222 |

### 이름 결정: 다른 도메인

```mermaid
sequenceDiagram
    participant P as 💻 PC
    participant R as Amazon Route 53<br>(jpub.co.kr을 관리)
    participant C as .co.kr DNS 서버
    participant G as .google.co.kr DNS 서버

    rect rgb(225, 239, 255)
        P->>R: B-① google.co.kr의 IP 주소는?
    end
    rect rgb(255, 235, 220)
        R->>C: B-② google.co.kr의 IP 주소는?
    end
    rect rgb(225, 245, 225)
        C->>G: B-③ google.co.kr의 IP 주소는?
    end
    rect rgb(240, 230, 250)
        G->>P: B-④ 80.80.80.80입니다.
    end
```

### DNS 질의 흐름

```mermaid
sequenceDiagram
    participant U as 👤 End user
    participant D as DNS resolver
    participant Root as DNS root name server
    participant TLD as .com TLD name server
    participant R53 as Amazon Route 53 name server
    participant W as Web server 192.0.2.44

    rect rgb(225, 239, 255)
        U->>D: ② www.example.com
        D->>Root: ③ www.example.com
        Root->>D: Go to name server for .com TLD
    end
    rect rgb(255, 235, 220)
        D->>TLD: ④ www.example.com
        TLD->>D: Go to Route 53 name server
    end
    rect rgb(225, 245, 225)
        D->>R53: ⑤ www.example.com
        R53->>D: ⑥ 192.0.2.44
        D->>U: ⑦ 192.0.2.44
    end
    rect rgb(240, 230, 250)
        U->>W: ⑧ http://www.example.com
        W->>U: ⑨ Web page for www.example.com
    end
```

- ① End user가 `www.example.com`을 입력한다.

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

## Route 53의 기능 알아보기

- Route53: 가용성, 확장성 뛰어난 DNS 서비스

### 도메인 이름 등록

```mermaid
sequenceDiagram
    participant R as Amazon Route 53<br>(jpub.co.kr을 관리)
    participant D as .co.kr DNS 서버

    rect rgb(225, 239, 255)
        R->>D: ① jpub.co.kr 도메인 등록을 요청합니다.
    end
    rect rgb(255, 235, 220)
        D->>R: ② 등록을 처리했습니다.
    end
```

### 퍼블릭 DNS

```mermaid
flowchart LR
    pc["💻 PC"]
    r53["Amazon Route 53<br>(jpub.co.kr을 관리)<br>a.jpub.co.kr 111.111.111.111<br>b.jpub.co.kr 222.222.222.222"]

    pc -->|"b.jpub.co.kr의 IP 주소는?"| r53
    r53 -->|"222.222.222.222입니다."| pc
```

### 프라이빗 DNS

```mermaid
flowchart LR
    web["web1, web2"]
    r53["Amazon Route 53<br>(클라우드 내부 관리)<br>web1 10.0.0.1<br>web2 10.0.0.2<br>db 10.0.0.101"]

    web -->|"DB의 IP 주소는?"| r53
    r53 -->|"10.0.0.101입니다."| web
```

### 퍼블릭 DNS와 프라이빗 DNS 비교

| 항목 | 퍼블릭 DNS | 프라이빗 DNS |
| :---: | --- | --- |
| 용도 | 시스템에 공개하는 서버의 도메인 이름 결정 | 시스템 내 서버의 이름 결정 |
| 도메인 이름 취득 | 필요 | 불필요 |
| 관리하는 IP 주소 | 퍼블릭 IP 주소 | 프라이빗 IP 주소 |

## 도메인 이름 취득하기

1. Route 53에서 `등록된 도메인` → `도메인 등록`을 누른다.
2. 도메인 이름(`aws-intro-sample`, `.com`)을 입력하고 `확인`을 누른다.
3. 사용 가능한 도메인을 장바구니에 담고 `계속`을 누른다.
4. 연락처 세부 정보를 입력하고 `계속`을 누른다.
    - 연락처 유형, 이름, 이메일, 전화번호, 주소, 개인 정보 보호 설정
5. 이메일 검증 안내를 확인한다. (15일 이내에 이메일의 링크를 클릭하지 않으면 해당 도메인을 인터넷에서 사용할 수 없게 된다.)
6. 도메인 자동 갱신 여부를 선택하고 약관에 동의한 후 주문을 완료한다.
7. `대기 중인 요청`에서 상태(`도메인 등록 진행 중`)를 확인한다.
8. `등록된 도메인`에서 등록된 도메인을 확인한다.
9. `호스팅 영역`에서 도메인을 선택하고 `세부 정보 보기`를 누른다.

## 퍼블릭 DNS에 리소스 정보 추가하기

### 점프 서버(bastion) 레코드

1. 호스트 영역 세부 정보에서 `레코드 생성`을 누른다.
2. 라우팅 정책에서 `단순 라우팅`을 선택하고 `다음`을 누른다.
3. `단순 레코드 정의`를 누른다.
4. 레코드를 입력하고 `단순 레코드 정의`를 누른다.
    - 레코드 이름: `bastion`
    - 레코드 유형: `A`(IPv4 주소 및 일부 AWS 리소스로 트래픽 라우팅)
    - 값/트래픽 라우팅 대상: bastion 퍼블릭 IP 주소
    - TTL(초): `300`

### 로드 밸런서 관련 설정 항목

| 항목 | 값 | 설명 |
| :---: | --- | --- |
| 레코드 이름 | www | 도메인 이름과 결합해 만드는 웹 서버에 접근하기 위한 도메인 이름 |
| 레코드 유형 | A - IPv4 주소 및 일부 AWS 리소스로 트래픽 라우팅 | IP 주소를 그대로 지정하는 유형 |
| 값/트래픽 라우팅 대상 | Application/Classic Load Balancer에 대한 별칭 | 라우팅 대상지 설정 방법 |
| 값/트래픽 라우팅 대상 | 아시아 태평양(서울) | 로드 밸런서가 위치한 리전 |
| 값/트래픽 라우팅 대상 | 로드 밸런서 | 리전을 선택하면 로드 밸런서를 선택할 수 있음 |

1. 같은 방법으로 위 항목을 입력해 로드 밸런서 레코드를 정의한다.
2. `레코드 생성`을 눌러 설정 내용을 Route 53에 반영한다.

### Route53 라우팅 정책

- 단순 라우팅
- 가중치 기반 라우팅
- 지연시간 라우팅
- 지리 위치 라우팅
- 다중 응답 라우팅
- 장애 조치 라우팅

```mermaid
flowchart TB
    traffic["Inbound network traffic<br>tictactoe.go-aws.com"]
    r53["Amazon Route 53"]
    subgraph e["Region us-east-1 (Active)"]
        e1["AZ us-east-1a<br>TicTacToe Game Server"]
        e2["AZ us-east-1b<br>TicTacToe Game Server"]
        et["Global table"]
    end
    subgraph w["Region us-west-1 (Standby)"]
        w1["AZ us-west-1a<br>TicTacToe Game Server"]
        w2["AZ us-west-1b<br>TicTacToe Game Server"]
        wt["Global table"]
    end
    ddb[("Amazon DynamoDB")]

    traffic --> r53
    r53 --> e
    e1 --> et
    e2 --> et
    w1 --> wt
    w2 --> wt
    et --- ddb
    wt --- ddb
```

> ※ 그림 출처: AWS(aws.amazon.com)

## 프라이빗 DNS 준비하기

1. VPC 대시보드에서 `sample-vpc`를 선택하고 `세부 정보`의 DNS 호스트 이름, DNS 확인 설정을 확인한다. (`작업` 메뉴에서 변경한다.)
2. Route 53의 `호스팅 영역` → `호스팅 영역 생성`을 누른다.
3. 호스팅 영역을 설정한다.
    - 도메인 이름: `home`
    - 설명: `aws-intro-sample의 호스팅 영역`
    - 유형: `프라이빗 호스팅 영역`
4. 연결할 VPC(아시아 태평양(서울), `sample-vpc`)를 선택하고 `호스팅 영역 생성`을 누른다.
5. `home` 도메인을 선택하고 `세부 정보 보기`를 누른다.
6. `레코드 생성` → `단순 라우팅` → `단순 레코드 정의`를 누른다.
7. EC2 3대의 레코드를 추가한다.

| 레코드 이름 | 레코드 유형 | 값 |
| :---: | :---: | --- |
| bastion | A | bastion 프라이빗 IP 주소 |
| web01 | A | web01 프라이빗 IP 주소 |
| web02 | A | web02 프라이빗 IP 주소 |

8. RDS의 `연결 & 보안` 탭에서 엔드포인트를 확인하고 RDS 레코드를 추가한다.

| 레코드 이름 | 레코드 유형 | 값 |
| :---: | :---: | --- |
| db | CNAME(다른 도메인 이름과 일부 AWS 리소스로 트래픽 라우팅) | RDS 엔드포인트 |

## SSL 서버 인증서 발행하기

1. AWS Certificate Manager 대시보드에서 `인증서 요청`을 누른다.
2. `퍼블릭 인증서 요청`을 선택하고 `다음`을 누른다.
3. 완전히 정규화된 도메인 이름에 `www.aws-intro-sample.com`을 입력한다.
4. 검증 방법은 `DNS 검증 - 권장`을 선택한다.
5. 발급 확인 화면에서 상태가 `검증 대기 중`인 것을 확인한다.
6. `Route 53에서 레코드 생성`을 누르고 `레코드 생성`을 누른다.
7. 도메인 검증 상태가 `성공`인 것을 확인한다.
8. 로드 밸런서의 `리스너` 탭에서 `리스너 추가`를 누른다.
9. 리스너를 설정하고 `Add`를 누른다.
    - Protocol / Port: `HTTPS` / `443`
    - Forward to: `sample-tg`
    - Default SSL certificate: From ACM, 발급한 인증서
10. 웹 브라우저에서 `https://` 주소로 접속해 `hello world`와 SSL 서버 인증서 활성화를 확인한다.
11. 인증서 내용(발급 대상, 발급자 `Amazon`, 유효 기간)을 확인한다.

## 요약 키워드

- 도메인 네임 서비스
- Route53의 기능
- Certificate Manager
- 퍼블릭 DNS에 리소스 정보 추가
- 프라이빗 DNS
- SSL 서버 인증서 발행

# <a id="aws-monitoring"></a>14. 서비스 모니터링하기

- 모니터링이란?
- 주요 모니터링 항목
- CloudWatch
- 리소스 모니터링하기
- CloudTrail

## 모니터링이란?

- 모니터링
    - 장애에 대한 미연 방지 및 사고에 대한 신속 대응을 위한 서비스 상태 파악

### 대시보드

- 다양한 리소스 정보를 한 장소로 집약

```mermaid
flowchart LR
    subgraph web["웹 서비스"]
        lb["로드 밸런서"]
        ws["웹 서버"]
        db[("데이터베이스 서버")]
        st["스토리지"]
    end
    dash["대시보드<br>그래프, OK/WARN 상태, 로그"]

    lb --> dash
    ws --> dash
    db --> dash
    st --> dash
```

### 경보

```mermaid
flowchart LR
    subgraph web["웹 서비스"]
        lb["로드 밸런서"]
        ws["웹 서버"]
        db[("데이터베이스 서버")]
        st["스토리지"]
    end
    mon["모니터링"]
    admin["👤 관리자"]

    mon --> lb
    mon --> ws
    mon --> db
    mon --> st
    mon -->|"긴급"| phone["📱 스마트폰"] --> admin
    mon -->|"일반"| mail["📫 메일"] --> admin
```

### 지속적인 정보 수집

- 긴 기간의 그래프(4/1~3/1)에서 튀는 구간을 확대(5/5~6/6)해서 확인한다.

## 주요 모니터링 항목

| 항목 | 내용 |
| :---: | --- |
| 생사 모니터링 | 응답 없음 → 고장, 폭주(이상 작동), 단절 등 어떤 문제가 발생 |
| CPU 사용률 | 낮음 / 높음(실행할 수 없는 처리) |
| 메모리 사용률 | 낮음 / 높음(메모리가 부족한 처리) |
| 디스크 용량 | 사용량 낮음 / 높음(쓰기가 불가능) |
| 네트워크 트래픽 | 업로드, 다운로드. 리소스 네트워크는 모든 클라이언트가 공유 |

### 리소스 모니터링 항목

| 구분 | 생사 모니터링 | CPU 사용률 | 메모리 사용률 | 디스크 용량 | 네트워크 트래픽 | 기타 |
| :---: | :---: | :---: | :---: | :---: | :---: | --- |
| EC2 | ○ | ○ | ○ | ○ | △ | - |
| RDS | ○ | ○ | ○ | △ | △ | SQL 레이턴시(latency), 처리량(throughput) 등 |
| ALB | - | - | - | - | ○ | - |
| S3 | - | - | - | ○ | ○ | - |

## CloudWatch

- CloudWatch 주요기능
    - 지표
    - 경보(알람)
    - Logs
    - Event

| 기능 | 설명 |
| :---: | --- |
| 수집 | 지속해서 정보를 수집한다. 리소스와 관계된 로그를 실시간으로 수집하고 기록한다. |
| 모니터링 | 집중 관리 기능을 제공한다. 수집한 정보를 보기 쉽게 그래프로 표현하거나, 이러한 그래프를 모아 한 장소에서 열람할 수 있다. |
| 액션 | 주로 경보 기능을 제공한다. 경보는 SNS, 메일, API 호출 등 다양한 형태로 이용자가 즉시 확인하기 쉽게 제공할 수 있다. |

```mermaid
flowchart LR
    res["Resources that use CloudWatch"]
    custom["Your custom data"]
    subgraph cw["Amazon CloudWatch"]
        metrics["Metrics"]
        alarm["Amazon CloudWatch Alarm"]
        stats["Available Statistics"]
    end

    res --> metrics
    custom --> metrics
    alarm --> sns["SNS email notification"]
    alarm --> asg["Auto Scaling"]
    stats --> console["AWS Management Console"]
    stats --> consumer["Statistics Consumer"]
```

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

## 리소스 모니터링하기

- 대시보드와 위젯

| 위젯 그룹 | 위젯 |
| :---: | --- |
| EC2 | CPU Utilization, Status Check Failed |
| Load Balancer | RequestCount, HealtyHostCount |

### 경보 시스템

```mermaid
flowchart LR
    m["지표(CPU 사용률)"]
    c1["조건(주의: 70%)"]
    c2["조건(경고: 90%)"]

    m --- c1 --- a1["알림(메일)"]
    m --- c2
    c2 --- a2["알림(메일)"]
    c2 --- a3["알림(SMS)"]
```

### 대시보드 생성

1. CloudWatch에서 `대시보드` → `대시보드 생성`을 누른다.
2. 대시보드 이름에 `sample`을 입력하고 `대시보드 생성`을 누른다.
3. `위젯 추가`를 누르고 `텍스트` 위젯을 선택한다.
4. 마크다운에 제목을 입력하고 위젯을 생성한다.

```markdown
# EC2
```

5. `위젯 추가`에서 데이터 소스로 `지표`를 선택한다.
6. 편집 아이콘을 눌러 위젯 제목(`CPU 사용률`)을 추가한다.
7. EC2 → 인스턴스별 지표에서 `CPUUtilization`을 검색해 인스턴스 3대(bastion, web01, web02)를 선택한다.
8. `옵션` 탭에서 왼쪽 Y축을 최소 `0`, 최대 `100`으로 설정하고 `위젯 생성`을 누른다.
9. 생성된 위젯의 크기와 위치를 조정하고 대시보드를 저장한다.

### 경보의 작동

- 3번의 기간 동안 임계값(Threshold)을 넘으면 액션이 실행된다. (After 3 periods over threshold, an action is invoked)
- 1번의 기간만 임계값을 넘으면 액션은 실행되지 않는다. (Only one period over threshold, no action is invoked)

```mermaid
xychart-beta
    title "Threshold(3) / Value"
    x-axis "Time Periods" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
    y-axis "Units" 0 --> 6
    line [3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3]
    line [1, 1, 4, 4, 4, 2, 2, 1, 5.5, 2, 0]
```

### 경보 생성

1. CloudWatch에서 `경보` → `경보 생성`을 누른다.
2. `지표 선택`을 누르고 web01의 `CPUUtilization`을 선택한다.
3. 조건을 설정하고 `다음`을 누른다.
    - 통계: 평균, 기간: 5분
    - 임계값 유형: 정적, `보다 큼` `70`
    - 경보를 알릴 데이터 포인트: 1/1
4. 작업 구성에서 알림을 설정한다.
    - 경보 상태 트리거: `경보 상태`
    - SNS 주제: `새 주제 생성`(`Default_CloudWatch_Alarms_Topic`)
    - 알림을 수신할 이메일 입력 후 `주제 생성`
5. 이름과 설명을 추가한다.
    - 경보 이름: `sample-alarm-cpuutilization-web01-warning`
    - 경보 설명: `web01의 CPU 사용률 경고`
6. 미리 보기를 확인하고 `경보 생성`을 누른다.
7. 생성한 경보를 확인한다. (메일에서 SNS 구독 확인)

## Amazon CloudTrail

- CloudTrail: AWS 모든 이벤트 로그(+콘솔 로그인 이벤트)
    - Who
    - When
    - What

```json
{"Records": [{
    "eventVersion": "1.0",
    "userIdentity": {
        "type": "IAMUser",
        "principalId": "EX_PRINCIPAL_ID",
        "arn": "arn:aws:iam::123456789012:user/Alice",
        "accountId": "123456789012",
        "accessKeyId": "EXAMPLE_KEY_ID",
        "userName": "Alice"
    },
    "eventTime": "2014-03-06T21:01:59Z",
    "eventSource": "ec2.amazonaws.com",
    "eventName": "StopInstances",
    "awsRegion": "us-east-2",
    "sourceIPAddress": "205.251.233.176",
    "userAgent": "ec2-api-tools 1.6.12.2",
    "requestParameters": {
        "instancesSet": {"items": [{"instanceId": "i-ebeaf9e2"}]},
        "force": false
    },
    "responseElements": {"instancesSet": {"items": [{
        "instanceId": "i-ebeaf9e2",
        "currentState": {
            "code": 64,
            "name": "stopping"
        },
        "previousState": {
            "code": 16,
            "name": "running"
        }
    }]}}
}]}
```

> ※ 자료 출처: AWS Document(docs.aws.amazon.com)

## 실습17 - CloudTrail을 통한 감사

1. CloudTrail에서 이벤트 로그를 확인한다.
2. 추적을 생성한다. (S3에 기록, 감사 자료 활용)
3. 마무리: 추적 삭제, S3 버킷 및 객체 삭제

## 실습18 - CloudWatch 지표 확인 및 알람 설정

1. CloudWatch에서 지표를 확인한다.
2. 경보를 설정한다.
    - 예: EC2 CPU Utilization 20% 이상 1분 간격으로 1번
    - (EC2 CPU Utilization 80% 이상 5분 간격으로 연속 3번)
3. 알림(SNS) 구독 메일 주소를 등록하고 구독을 확인한다.
4. EC2 부하 테스트를 한다.

```bash
sudo yum install stress
sudo stress --timeout 600 --cpu 1
```

5. 마무리: 알람 삭제, SNS 주제 & 구독 삭제, EC2 삭제

## 요약 키워드

- 모니터링이란?
- 주요 모니터링 항목
- CloudWatch를 통한 AWS 리소스 모니터링
- CloudTrail을 이용한 로그 수집

# <a id="aws-billing"></a>15. 요금 확인하기

- 요금 관리 방식
- Billing and Cost Management
- 예산 작성하기
- 일일 요금 확인하기
- 청구서 확인하기

## 요금 관리 방식

### PDCA 사이클

```mermaid
flowchart LR
    plan["PLAN(계획)<br>예산<br>EC2 35$, RDS 100$,<br>ALB 23$, S3 10$"]
    do["DO(실행)<br>이용료<br>Amazon EC2, Amazon RDS"]
    check["CHECK(평가)<br>지표"]
    act["ACT(개선)<br>EC2 대수 개선<br>RDS 성능 개선<br>기타"]
    judge{"판단"}

    plan --> do --> check --> act --> plan
    plan --> judge
    do --> judge
    check --> judge
    judge --> act
```

## Billing and Cost Management

| 요금 | 기능 |
| :---: | --- |
| 예상 비용 | AWS 요금 계산기 |
| 예산 | 예산 |
| 월 요금 | 비용 탐색기(Cost Explorer), 경보 |
| 판단 | 청구, CloudWatch |
| 개선 | (특별히 없음) |

### AWS 요금 계산기

1. AWS 요금 계산기에서 언어를 `한국어`로 선택하고 `예상 비용 생성`을 누른다.
2. 서비스를 검색(`vpc`)해 `구성`을 누른다.
3. 리전과 서비스 설정(NAT 게이트웨이 수, 처리 데이터)을 입력하고 `내 예상 비용에 추가`를 누른다.
4. `서비스 추가`로 다른 서비스를 추가해 예상 요금을 계산한다.
5. 리소스별 예상 요금 비율(NAT, EC2, ALB, RDS, S3, Route 53, CloudWatch)을 확인한다.

## 예산 작성하기

### 예산 세부 설정 항목

| 항목 | 내용 |
| :---: | --- |
| 예산 이름 | 여러 예산을 생성했을 때 쉽게 식별할 수 있도록 이름을 붙인다. |
| 기간 | 월/분기/년 단위로 기간을 설정할 수 있다. |
| 예산 책정 방법 | 고정/월간 계획을 설정할 수 있다. |
| 예산 유효 날짜 | 기간을 지정하거나, 지정하지 않고 예산을 생성할 수 있다. |
| 예산 금액 입력 | 지정한 간격에서의 상한 금액을 설정한다. 항상 지정 금액으로 하는 방법(고정)과, 월별로 금액을 변경하는 방법(월별 예산 계획)을 제공한다. |

### 알림 임곗값 항목

| 항목 | 내용 |
| :---: | --- |
| 임곗값 | 알림을 발생시킬 임곗값을 지정한다(임곗값은 정상 상태와 이상 상태의 경계가 되는 값이다). |
| 트리거 | 알림을 발생시킬 기준 지표이다. 예상(예상 비용)과 실적(실제 비용) 중 어느 한쪽을 지정한다. |
| 이메일 수신자 | 알림 송신 대상지가 될 메일 주소를 지정한다. |
| Amazon SNS 알림 | 경보가 발생했을 때 알림을 수행할 SNS를 지정한다(SNS는 AWS에서 제공하는 알림 서비스를 지정한다). SNS를 기점으로 스마트폰의 단문 메시지를 보내거나 다른 서비스의 API를 호출할 수 있다. |

### 예산 생성 순서

1. AWS Budgets에서 `예산 작성`을 누른다.
2. 예산 유형은 `비용 예산 - 권장`을 선택하고 `다음`을 누른다.
3. 예산 이름(`sample-budget`)과 예산 금액을 설정한다.
4. `알림 임곗값 추가`를 누른다.
5. 임곗값(`100%`), 트리거, 이메일 수신자를 설정하고 `다음`을 누른다.
6. 내용을 확인하고 `예산 작성`을 누른다.

## 일일 요금 확인하기

1. `Cost Explorer`에서 `일별 소비 보기`를 선택한다.
2. 서비스별 일간 이용량 뷰를 확인한다.
3. 그래프를 누적 막대그래프로 변경한다.
4. 필터의 `서비스`에서 원하는 항목을 선택하고 `필터 적용`을 누른다.
5. 필터가 적용된 보고서를 확인한다.

## 청구서 확인하기

1. 결제 메뉴에서 `청구서`를 선택한다.
2. 날짜를 선택하고 예상 총액과 서비스별 요금을 확인한다.

## 요약 키워드

- Billing and Cost Management
- 예산 작성
- 일일 요금 확인
- 청구서 확인

# <a id="aws-appendix"></a>16. 부록

- ~~설정 항목 목록~~
- ~~리소스 삭제 방법~~
- IaC → 모듈 18

# <a id="aws-etc"></a>17. 부록A - 그 외 서비스

- Lambda
- 컨테이너 서비스
- 프라이빗 네트워크 옵션

## AWS Lambda

- Lambda: AWS 서버리스 애플리케이션
    - 애플리케이션 실행을 위한 **서버 인프라를 생성, 관리할 필요없이** 간편하게 애플리케이션 생성 실행
    - 지원 SDK: Python, Java, .NET, Node.js, Go, Ruby

```mermaid
flowchart LR
    src["이벤트 소스"]
    fn["λ Lambda<br>런타임 및 구성 정의<br>java, python 등 런타임<br>이벤트 수신 핸들러<br>IAM 실행 역할<br>리소스 및 시간 제한 등"]
    svc["AWS 서비스"]
    code["📄 함수코드, 종속패키지"]

    src -->|"호출"| fn
    fn -.->|"응답(선택적)"| src
    fn --> svc
    code --> fn
```

### Lambda 활용 예시

- 이벤트에 따라 함수가 자동으로 실행된다.

```mermaid
sequenceDiagram
    participant U as 📄 JPG 파일
    participant S as 🪣 S3 버킷
    participant L as λ 썸네일 생성 함수

    rect rgb(225, 239, 255)
        U->>S: ① 파일을 저장한다
    end
    rect rgb(255, 235, 220)
        S->>L: ② 파일 저장이 트리거가 되어 함수가 호출된다
    end
    rect rgb(225, 245, 225)
        L->>S: ③ 썸네일을 생성한다
    end
```

- 매일 12:00에 Lambda 함수 실행

```mermaid
flowchart LR
    eb["EventBridge"] -->|"함수 실행"| fn["Lambda"] -->|"정지/기동"| ec2["EC2"]
```

### Lambda의 실행

- Lambda를 호출하는 서비스

| Lambda가 이벤트를 읽는 서비스 | Lambda 함수를 동기적으로 호출하는 서비스 | Lambda 함수를 비동기적으로 호출하는 서비스 |
| --- | --- | --- |
| Kinesis<br>DynamoDB<br>SQS | ELB<br>ALB<br>Cognito<br>Lex<br>Alexa<br>API Gateway<br>CloudFront<br>Kinesis Data Firehose | S3<br>SNS<br>SES<br>CloudFormation<br>CloudWatch Logs<br>CloudWatch Events<br>CodeCommit<br>Config |

### Lambda의 특징

- 권한
    - 실행역할, 정책
- 메모리 구성: 128~10240M
- 시간 제한: 1초~15분
- 실행 시에만 요금 부과

### Lambda 실행역할

```mermaid
flowchart LR
    logs["③ Amazon CloudWatch Logs"]
    fn["① AWS Lambda function"]
    ddb[("② Amazon DynamoDB table")]
    role["④ AWS IAM role"]
    policy["⑤ AWS IAM policy"]

    fn -->|"Logs"| logs
    fn <-->|"API calls"| ddb
    fn -->|"Execution role"| role
    role -->|"Access policy"| policy
```

> ※ 그림 출처: AWS(aws.amazon.com)

### Lambda 생성 및 실행 예

1. `함수 생성`을 클릭한 후 함수이름, 사용할 런타임, 권한 구성(configuration)을 정의한다.
2. 코드를 등록한다(직접 작성 또는 업로드). 업로드 시 코드와 필요한 종속 파일 모두를 zip으로 묶어 업로드한다.

## AWS 컨테이너 서비스

### 컨테이너

- 가상화 방식의 무겁고 느린 애플리케이션 서비스를 해결하기 위한 프로세스 격리 방안
- 애플리케이션 코드+런타임+라이브러리+시스템도구 등을 하나의 인스턴스로 패키징
- 컨테이너 오케스트레이션: 컨테이너를 자동으로 시작, 중지 및 관리

```mermaid
flowchart TB
    subgraph vm["가상머신 방식 (GB)"]
        direction TB
        v1["가상머신<br>애플리케이션<br>라이브러리<br>바이너리<br>운영체제"]
        v2["가상머신<br>애플리케이션<br>라이브러리<br>바이너리<br>운영체제"]
        hv["하이퍼바이저"]
        os1["운영체제"]
        hw1["하드웨어"]
        v1 --- hv
        v2 --- hv
        hv --- os1 --- hw1
    end
    subgraph ct["컨테이너 방식 (MB)"]
        direction TB
        c1["컨테이너<br>애플리케이션"]
        c2["컨테이너<br>애플리케이션"]
        lib["라이브러리 / 바이너리"]
        eng["컨테이너 조정 엔진"]
        os2["운영체제"]
        hw2["하드웨어"]
        c1 --- lib
        c2 --- lib
        lib --- eng --- os2 --- hw2
    end
```

### 컨테이너 오케스트레이션

- 컨테이너 배포, 크기 조정, 모니터링, 장애 등 관리를 자동화

```mermaid
flowchart TB
    subgraph monitor["상태 모니터링"]
        t1["컨테이너 오케스트레이션 도구"]
        n1["노드<br>(컨테이너를 실행하는 단일 서버)"]
        t1 -->|"이상 상태가 된 컨테이너를 감지해 종료 지시"| n1
        t1 -->|"컨테이너가 종료된 노드에 새 컨테이너를 시작하라는 지시"| n1
    end
    subgraph scale["스케일링"]
        t2["컨테이너 오케스트레이션 도구"]
        n2["여유 공간이 있는 노드"]
        n3["노드"]
        n3 -->|"① 다수의 클라이언트가 시스템을 이용하므로<br>대량의 컨테이너가 필요 → 도구에서 감지"| t2
        t2 -->|"② 노드의 여유 공간에 필요한<br>컨테이너를 시작하도록 지시"| n2
    end
```

### ECS와 ECR

- ECS(Elastic Container Service)
    - 컨테이너화 된 애플리케이션의 쉬운 배포, 관리, 크기 조정에 도움을 주는 관리형 컨테이너 오케스트레이션 서비스
- ECR(Elastic Container Registry)
    - 컨테이너 이미지 저장 서비스

```mermaid
flowchart TB
    img["Container image"] --> reg["Container registry<br>(Amazon ECR, Docker Hub, self-hosted registry)"]
    def["Task definition"]
    svc["Service<br>Task definition, Service description"]
    subgraph cluster["Amazon ECS cluster (Region, VPC)"]
        az1["AZ 1<br>Container instances (ECS agent, Tasks)"]
        az2["AZ 2<br>Container instances (ECS agent, Tasks)"]
    end

    def --> az1
    svc --> az2
    az1 --> reg
```

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

### ECS 시작 유형

- EC2: EC2 기반의 컨테이너 조정, EC2 비용 지불
- Fargate: 서버리스 컨테이너 서비스
    - 인스턴스 구성 및 관리 불필요
- ECR: 컨테이너 이미지 저장 서비스

```mermaid
flowchart RL
    ecr["ECR"] --> ecs["ECS"]
    ecs -->|"컨테이너 생성"| fg
    subgraph fg["Fargate"]
        c["컨테이너 × 4"]
    end
```

### AWS 제공하는 컨테이너 관련 서비스

| 구분 | 설명 | 서비스 |
| :---: | --- | --- |
| 레지스트리 | 이미지 저장, 공유, 배포 | Amazon Elastic Container Registry(Amazon ECR) |
| 오케스트레이션 | 컨테이너 시작, 종료, 일정예약, 모니터링, 배포 및 장애관리 등 컨테이너 관리 자동화 도구 | Amazon Elastic Kubernetes Service(Amazon EKS), Amazon Elastic Container Service(Amazon ECS) |
| 컨테이너 호스팅 | 컨테이너가 실행되는 컴퓨팅 서비스 | AWS Fargate, Amazon EC2 |

```mermaid
flowchart LR
    reg["레지스트리"] -->|"레지스트리에서<br>컨테이너 이미지 끌어오기"| orc["오케스트레이션"] -->|"컴퓨팅 리소스에<br>컨테이너 배포"| host["컨테이너 호스팅"]
```

## 실습16 - Lambda 실행

- Lambda: 썸네일 이미지 생성

```mermaid
flowchart LR
    console["AWS Management Console"] --> src["Source bucket"]
    src --> fn["Create thumbnail function<br>(Permissions Policy)"]
    fn --> dst["Destination bucket"]
```

1. S3 버킷을 생성한다. (원본: `mybucket####`, 대상본: `mybucket####-resized`)
2. IAM 역할 및 정책을 확인한다: CloudWatch logs와 S3 접근 권한을 가진 역할
    - `LambdaS3Role####` / `LambdaS3Policy####`
3. 함수 배포 패키지를 생성한다: `lambda_function.zip` (소스 코드 템플릿 다운로드)
4. Lambda 함수(이미지 크기 조정 함수)를 생성한다: 콘솔 > 람다 > 함수 > `CreateThumbnail`
5. Lambda 트리거를 구성한다: 원본 버킷(`mybucket####`)에 이미지 업로드시 함수 호출
6. 함수를 테스트한다: 원본 버킷에 이미지파일 업로드 후, 대상 버킷(`mybucket####-resized`)에 썸네일이미지 및 사이즈 확인
7. 마무리: 람다 함수 삭제, S3 버킷들 삭제

### 참고내용 - LambdaS3Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "logs:PutLogEvents",
                "logs:CreateLogGroup",
                "logs:CreateLogStream"
            ],
            "Resource": "arn:aws:logs:*:*:*"
        },
        {
            "Effect": "Allow",
            "Action": ["s3:GetObject"],
            "Resource": "arn:aws:s3:::*/*"
        },
        {
            "Effect": "Allow",
            "Action": ["s3:PutObject"],
            "Resource": "arn:aws:s3:::*/*"
        }
    ]
}
```

### 참고내용 - lambda_function.py

```python
import boto3
import os
import sys
import uuid
from urllib.parse import unquote_plus
from PIL import Image
import PIL.Image

s3_client = boto3.client('s3')

def resize_image(image_path, resized_path):
    with Image.open(image_path) as image:
        image.thumbnail(tuple(x / 2 for x in image.size))
        image.save(resized_path)

def lambda_handler(event, context):
    for record in event['Records']:
        bucket = record['s3']['bucket']['name']
        key = unquote_plus(record['s3']['object']['key'])
        tmpkey = key.replace('/', '')
        download_path = '/tmp/{}{}'.format(uuid.uuid4(), tmpkey)
        upload_path = '/tmp/resized-{}'.format(tmpkey)
        s3_client.download_file(bucket, key, download_path)
        resize_image(download_path, upload_path)
        s3_client.upload_file(upload_path, '{}-resized'.format(bucket), 'resized-{}'.format(key))
```

> ※ 자료 출처: AWS Document(docs.aws.amazon.com)

## VPC와 다른 네트워크 연결

- AWS VPN(Virtual Private Network)
    - AWS 클라우드와 온프레미스 사이에 보안 연결
- AWS Direct Connect
    - AWS 클라우드와 온프레미스 사이에 네트워크 전용선 연결

```mermaid
flowchart LR
    aws["AWS 서비스"]
    dx["AWS Direct Connect 연결 거점"]
    lan["🏢 사내 LAN이나 다른 네트워크"]

    aws ---|"전용선"| dx
    dx ---|"전용선"| lan
    aws ---|"가상 사설망(VPN)"| lan
```

```mermaid
flowchart LR
    internet(("☁️ Internet"))
    subgraph vpc["VPC"]
        pub["Public subnet<br>Security group A - EC2 instances"]
        pri["Private subnet<br>Security group B - EC2 instances"]
        router(("Router"))
        igw["Internet gateway"]
        vgw["VPN gateway"]
    end
    subgraph dc["Corporate data center"]
        cgw["Customer gateway"]
    end

    pub --- router
    pri --- router
    router --- igw --- internet
    router --- vgw
    vgw ---|"VPN connection"| cgw
```

### AWS Direct Connect

```mermaid
flowchart LR
    subgraph aws["AWS"]
        subgraph vpc["VPC"]
            sub["서브넷<br>인스턴스 × 2"]
            gw["사설 게이트웨이"]
        end
        ddb[("DynamoDB")]
        s3["S3"]
    end
    subgraph base["AWS Direct Connect 연결 거점"]
        ep["Direct Connect 엔드포인트"]
        r["라우터"]
    end
    subgraph lan["사내 LAN"]
        fw["라우터나 FW"]
    end

    gw <-->|"프라이빗 연결"| ep
    ep ---|"프라이빗 연결"| r
    r ---|"프라이빗 연결"| fw
    fw ---|"퍼블릭 연결"| r
    ep --> ddb
    ep --> s3
```

### VPN과 Direct Connect 연결 이중화

- 연결을 중복해 장애 시 전환 가능
- 프라이빗 서브넷만 해당. ALB도 프라이빗 네트워크에서 접속 가능

```mermaid
flowchart LR
    subgraph dc["데이터 센터"]
        pc["💻 클라이언트 PC"]
        sv["서버"]
        c1["Customer gateway (라우터)"]
        c2["Customer gateway (라우터)"]
    end
    vgw["Virtual Private Gateway"]
    subgraph vpc["VPC"]
        alb["Application Load Balancer<br>(ap-subnet 1, 2)"]
        w1["db-subnet 1<br>웹 서버"]
        w2["db-subnet 2<br>웹 서버"]
    end

    pc --> c1
    sv --> c2
    c1 ---|"Direct Connect"| vgw
    c2 ---|"VPN"| vgw
    vgw --- alb
    alb --> w1
    alb --> w2
```

### VPC 피어링

- VPC와 VPC 간에 사설 네트워크 연결
- IGW를 거치지 않고, 피어링 전용 GW 사용

```mermaid
flowchart LR
    b["VPC B"] ---|"VPC peering connection"| a["VPC A"]
    a ---|"VPC peering connection"| c["VPC C"]
```

```mermaid
flowchart LR
    x1["VPC (10.1.0.0/16)"] x--x|"CIDR 블록이 중복되면 연결 불가"| x2["VPC (10.1.0.0/16)"]
    y0["VPC (10.0.0.0/16)"] <-->|"VPC 피어링"| y1["VPC (10.1.0.0/16)"]
    y0 <-->|"VPC 피어링"| y3["VPC (10.3.0.0/16)"]
    y1 <-->|"VPC 피어링"| y3
```

- 연결할 VPC마다 피어링 필요

### VPC 피어링 제약

- 전이적 연결 불가
- 중복된 CIDR 주소 연결 불가
- CIDR 블록이 같으면 직접 연결할 수 없다.
- 이하에서 /16 이하 범위의 지정을 권장한다.
    - 10.0.0.0 ~ 10.255.255.255 (10.0.0.0/8)
    - 172.16.0.0 ~ 172.31.255.255 (172.16.0.0/12)
    - 192.168.0.0 ~ 192.168.255.255 (192.168.0.0/16)

### Transit 게이트웨이

- 다수의 네트워크들을 허브 앤 스포크 형식으로 사설 연결
- VPC 연결을 중앙 관리

```mermaid
flowchart TB
    tgw["Transit Gateway(전송 게이트웨이)"]
    v1["VPC (10.0.0.0/16)"]
    v2["VPC (10.1.0.0/16)"]
    v3["VPC (10.3.0.0/16)"]
    cgw["고객 게이트웨이"]
    dx["AWS Direct Connect 게이트웨이"]

    tgw --> v1
    tgw --> v2
    tgw --> v3
    cgw ---|"VPN 연결"| tgw
    tgw --- dx
```

## VPC 엔드포인트

- VPC 엔드포인트 기능
    - AWS 서비스 및 VPC 엔드포인트 서비스에 비공개로 연결
    - IGW, NAT 없이도 프라이빗한 통신 가능
- VPC와 VPC를 사용하지 않는 서비스를 직접 연결할 수 있다.

```mermaid
flowchart LR
    subgraph region["Region"]
        subgraph vpc["VPC (10.0.0.0/16)"]
            subgraph s1["Subnet 1"]
                e1["EC2 instance<br>Private IP: 10.0.0.7<br>Public IP: 198.51.100.3"]
            end
            subgraph s2["Subnet 2"]
                e2["EC2 instance<br>Private IP: 10.0.1.7"]
                eni["Endpoint network interface<br>Private IP: 10.0.1.6"]
            end
            igw["Internet gateway"]
        end
        kin["Amazon Kinesis Streams"]
    end
    net(("Internet"))

    e1 -->|"Default DNS name"| igw --> net --> kin
    e1 -->|"Endpoint hostname"| eni
    e2 -->|"Endpoint hostname"| eni
    eni --> kin
```

- Default DNS name: `kinesis.us-east-1.amazonaws.com`
- Endpoint-specific DNS hostname: `vpce-123-ab.kinesis.us-east-1.vpce.amazonaws.com`
- 오른쪽 그림처럼 Default DNS name과 endpoint hostname이 모두 엔드포인트를 거치게 할 수도 있다.

### VPC 엔드포인트 종류

- 인터페이스 유형

```mermaid
flowchart LR
    subgraph vpc["VPC"]
        subgraph sub["서브넷"]
            e["EC2 × 3"] --- r(("라우터")) --- eni["ENI"]
        end
    end
    eni --- api["API 게이트웨이"]
```

- 게이트웨이 유형

```mermaid
flowchart LR
    subgraph vpc["VPC"]
        subgraph sub["서브넷"]
            e["EC2 × 3"] --- r(("라우터"))
        end
    end
    r --- s3["S3"]
    r --- ddb[("DynamoDB")]
```

```mermaid
flowchart TB
    subgraph region["AWS Region"]
        ddb[("Amazon DynamoDB")]
        s3["Amazon S3"]
        ifs["Interface VPC Endpoint Services<br>API Gateway, CloudFormation, CloudWatch,<br>CloudWatch Events, CloudWatch Logs, CodeBuild,<br>Config, EC2 API, Elastic Load Balancing API,<br>Key Management Service, Kinesis Data Streams,<br>SageMaker Runtime, Secrets Manager,<br>Security Token Service, Service Catalog, SNS,<br>SQS, Systems Manager, and more ..."]
        subgraph vpc["VPC"]
            gw["Gateway VPC Endpoints"]
            subgraph az1["Availability Zone - Subnet"]
                e1["EC2 Instance"] --- n1["Elastic Network Interface"]
            end
            subgraph az2["Availability Zone - Subnet"]
                e2["EC2 Instance"] --- n2["Elastic Network Interface"]
            end
        end
    end

    gw --> ddb
    gw --> s3
    n1 -.-|"Interface VPC Endpoint"| ifs
    n2 -.- ifs
```

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

## 프라이빗 노드 접근

- Bastion을 통한 프라이빗 노드 접근

```mermaid
flowchart LR
    u["👤"]
    subgraph vpc["VPC"]
        subgraph pub["Public Subnet"]
            b["Bastion Host<br>Security Group"]
        end
        subgraph pri["Private Subnet"]
            p["Private Resource × 3<br>Security Group"]
        end
    end

    u --> b --> p
```

## 실습13 - VPC endpoint 구성

```mermaid
flowchart TB
    subgraph region["Seoul Region (ap-northeast-2)"]
        subgraph vpc["MyVPC (10.0.0.0/16)"]
            igw["Internet Gateway"]
            subgraph a["Availability Zone (ap-northeast-2a)"]
                p1["MyPubSubnet (10.0.1.0/24)<br>Bastion"]
                v1["MyPriSubnet (10.0.3.0/24)<br>prinode"]
            end
            subgraph c["Availability Zone (ap-northeast-2c)"]
                p2["MyPubSubnet2 (10.0.2.0/24)"]
                v2["MyPriSubnet2 (10.0.4.0/24)"]
            end
            ep["VPC endpoint"]
        end
        s3["S3"]
    end

    v1 <--> ep --> s3
```

1. 퍼블릭 노드와 프라이빗 노드를 생성한다. (그림 참조)
2. 퍼블릭 노드(Bastion)로 ssh 연결한다.
    - S3에 업로드되어 있는 ssh 키 파일(.pem)을 다운로드한다(CLI 접근).
    - 퍼블릭 노드에서 프라이빗 노드로 ssh 연결한다.

```bash
aws configure
aws s3 ls
aws s3 ls s3://bucketname
aws s3 cp s3://bucketname/PriKeyFileName .
ls
chmod 400 PriKeyFileName
ssh -i PriKeyFileName ec2-user@PriNodeIP
```

3. 프라이빗 노드(PriNode)에서 S3에 접근한다. (NAT GW 없는 환경이라 가정, → X)

```bash
aws configure
aws s3 ls
```

4. VPC 엔드포인트를 생성한다: VPC > 엔드포인트 > 엔드포인트 생성
    - AWS 서비스: S3
    - 유형: Gateway
    - 라우팅 테이블: **기존 private 라우팅 테이블 연결 후 확인**
5. VPC 엔드포인트를 이용해 프라이빗 접근을 확인한다. (→ O)

```bash
aws s3 ls
```

6. 마무리: VPC 엔드포인트 삭제, S3 삭제, EC2들 종료

## 요약 키워드

- Lambda
- 컨테이너 서비스
- 프라이빗 네트워크 옵션
    - VPN & Direct Connect
    - VPC 피어링 & Transit 게이트웨이
    - VPC 엔드포인트

# <a id="aws-security"></a>18. 부록B - AWS 보안 개요

- 클라우드 보안 개요
- AWS 로그 수집
- AWS 주요 보안 서비스

## 클라우드 보안

### 보안의 3 요소

- 기밀성(Confidentiality)
    - 인가된 사용자에게만 허가
    - 비밀스럽게 유지되며, 특정 인물만 볼 수 있는 기밀정보
- 무결성(Integrity)
    - 부적절한 정보 변경이나 삭제로부터 보호
- 가용성(Availability)
    - 신뢰할 수 있는 정보의 접근과 사용

> "인가된 사용자만이 손상되지 않은 상태에서 필요할 때 사용할 수 있어야 한다"

```mermaid
flowchart TB
    i(("무결성<br>Integrity"))
    c(("기밀성<br>Confidentiality"))
    a(("가용성<br>Availability"))

    c --- i
    i --- a
    c ---|"정보보안 3요소"| a
```

### 생각해 보기: 온프레미스 보안 VS. 클라우드 보안

- AWS 보안 혜택
    - 안전한 데이터 유지
    - 규정 준수 요구 준수
    - 비용 절감
    - 빠르고 간편한 확장

### 공동 책임 모델

```mermaid
flowchart TB
    subgraph customer["CUSTOMER - RESPONSIBILITY FOR SECURITY 'IN' THE CLOUD"]
        direction TB
        d["CUSTOMER DATA"]
        p["PLATFORM, APPLICATIONS, IDENTITY & ACCESS MANAGEMENT"]
        o["OPERATING SYSTEM, NETWORK & FIREWALL CONFIGURATION"]
        e["CLIENT-SIDE DATA ENCRYPTION & DATA INTEGRITY AUTHENTICATION<br>SERVER-SIDE ENCRYPTION (FILE SYSTEM AND/OR DATA)<br>NETWORKING TRAFFIC PROTECTION (ENCRYPTION, INTEGRITY, IDENTITY)"]
        d --- p --- o --- e
    end
    subgraph aws["AWS - RESPONSIBILITY FOR SECURITY 'OF' THE CLOUD"]
        direction TB
        s["SOFTWARE<br>COMPUTE, STORAGE, DATABASE, NETWORKING"]
        h["HARDWARE/AWS GLOBAL INFRASTRUCTURE<br>REGIONS, AVAILABILITY ZONES, EDGE LOCATIONS"]
        s --- h
    end

    customer --- aws
```

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

- 공동 책임 모델: AWS와 사용자 간의 책임 공유
- Infrastructure Services → Managed Services로 갈수록 Customer Responsibility는 적어지고(More → Less), Customizable 범위도 줄어든다(More → Less).

| 계층 | Infrastructure Services<br>(Amazon EC2) | Container Services<br>(Amazon RDS) | Managed Services<br>(AWS S3, AWS KMS, DynamoDB) |
| --- | :---: | :---: | :---: |
| Customer Data | Customer | Customer | Customer |
| Platform & Application Management | Customer | AWS | AWS |
| OS, Network, Firewall Configuration | Customer | AWS | AWS |
| Firewall Configuration | - | Customer | - |
| Network Traffic Protection | Customer | Customer | AWS |
| Server-side Encryption | Customer | - | AWS |
| Client-side Data Encryption | Customer | Customer | Customer |
| Compute / Storage / Database / Network | AWS | AWS | AWS |
| Hardware / AWS Global Infrastructure | AWS | AWS | AWS |

> 출처: https://aws.amazon.com/ko/blogs/industries/applying-the-aws-shared-responsibility-model-to-your-gxp-solution/

### AWS 보안을 고려한 설계 접근 방식

- 요구사항 이해
- 요구사항에 맞춰 안전한 환경 구성
    - 예: S3 객체 데이터 암호화, IAM 권한 설정, 보안그룹 설정..
- 템플릿 사용 강제 적용
- **검증 활동 수행**

### 보안 향상 고려 사항

- Ten places your security group should spend time

| 번호 | 항목 | 번호 | 항목 |
| :---: | --- | :---: | --- |
| 1 | Accurate account info | 6 | Centralize AWS CloudTrail logs |
| 2 | Use MFA | 7 | Validate IAM roles |
| 3 | No hard-coding secrets | 8 | Take action on GuardDuty findings |
| 4 | Limit security groups | 9 | Rotate your keys |
| 5 | Intentional data policies | 10 | **Being involved in dev cycle** |

> ※ 자료 출처: AWS Blog(aws.amazon.com/blogs)

## 백업(보안 사고 대비 복구)

- 생각해보기 - 백업이 왜 필요한가?
- 고객의 데이터 보호 책임: AWS 공동 책임 모델
- EC2, EBS, S3, 데이터베이스 데이터
    - 자산 분류, 위험 및 비용 등을 고려한 보호 방법 결정
- 데이터 보호도 필요
    - IAM 권한 설정, 암호화 옵션
- EC2: AMI, EBS 스냅샷 활용
- Database
    - RDS: 자동 백업 저장(0~35일)
    - Aurora: 보존 기간내 신속 복원 가능(1~35일 지정 가능)
    - DynamoDB: 특정시점 복구를 위한 자동 백업(~35일)
- S3: 리전간 복제 고려
- AWS Backup: Cloud Backup 솔루션

### 리뷰

- 접근 및 권한 제어
    - IAM
    - 보안 그룹 & NACL
- 모니터링 및 로그 수집
    - CloudWatch
    - CloudTrail
- AMI
    - AMI Baking
        - Full Baking
        - Half Baking
        - Raw Baking
    - 보안 규정 요구 사항에 맞는 내용으로 AMI 생성
    - 민감 정보 등이 없는지 점검

## AWS 로그 수집

- 로그 수집의 기본 원칙
    - 최대한 오래, 많이 로그 수집이 기본
    - 문제에 대한 원인 파악하여, 개선 자료로 활용
    - 리뷰: CloudTrail
- 다양한 로그 활성화
    - VPC 흐름 로그
    - CloudWatch Logs
    - S3 액세스 로그
    - ELB 액세스 로그

### VPC 흐름 로그

- **VPC 내 로그를 수집**하여 장애나 문제 발생 시 원인 파악, 분석 등의 용도로 활용
- Subnet, ENI 등을 대상으로 활성화 가능
- 로그 게시를 S3나 CloudWatch logs로 선택 가능
- Account-id, src_addr, dst_addr, src_port, dst_port, packets, bytes, **action(ACCEPT or REJECT)**

```mermaid
flowchart LR
    subgraph vpc["VPC (Availability Zone)"]
        p1["Private subnet<br>EC2 instance"]
        p2["Private subnet<br>EC2 instance"]
        fl["Flow log"]
    end
    p1 -.- fl
    p2 -.- fl
    fl <--> s3["Amazon S3 bucket"]
    fl <--> cw["CloudWatch Logs"]
```

```mermaid
flowchart LR
    fl["VPC Flow Logs"]
    fl --> cwl["Amazon CloudWatch Logs"] --> alarm["Amazon CloudWatch Alarm"]
    fl --> s3["Amazon S3"] --> siem["SIEM tool"]
```

> ※ 그림 출처: AWS Document(docs.aws.amazon.com), AWS(aws.amazon.com)

### CloudWatch Logs

- 로그 수집 및 모니터링, 저장
    - 기존 시스템, 애플리케이션 및 사용자 지정 로그
    - 거의 실시간 모니터링 가능
- 예: EC2 애플리케이션 로그, VPC 흐름로그, CloudTrail 등
- 특정 구문, 값 또는 패턴에 대한 로그 모니터링
- CloudWatch 경보와 연계하여, 알림 가능

### S3 액세스 로그

- **S3 버킷에 수행된 요청에 대한 상세 내용 저장**
- 고객 기반 이해 및 보안 및 액세스 감사 유용
- 활성화 필요
- 로그 필드
    - 버킷, 버킷 소유자, 요청시간, 원격 IP, 요청자, 작업, 객체키(객체이름), 총시간(요청수신후 응답완료시간) 등

```mermaid
sequenceDiagram
    participant U as 👤 사용자
    participant B as 🪣 User Bucket
    participant L as 🪣 Logging Bucket

    rect rgb(225, 239, 255)
        U->>B: request
        B-->>U: 응답
    end
    rect rgb(225, 245, 225)
        B->>L: request Logs
    end
```

### ELB 액세스 로그

- **로드 밸런서에 전송된 요청에 대한 자세한 정보 저장**
- 트래픽 패턴 분석 문제 해결 유용
- 활성화 필요
- 로그 필드
    - 요청 받은 시간, 클라이언트 IP, 지연시간, 요청 경로 등

## AWS 주요 보안 서비스

- AWS SSM(Systems Manager)
- CloudFormation
- EventBridge
- Amazon Inspector
- AWS Config
- AWS GuardDuty
- AWS Shield
- AWS WAF(Web Application Firewall)
- KMS
- Network Firewall

### AWS SSM(Systems Manager)

- 다수의 EC2 운영 및 애플리케이션, 보안 관리
    - 인벤토리, **패치관리자**, 세션관리자, 명령어실행 등

```mermaid
flowchart LR
    console["AWS Management Console"]
    subgraph cloud["AWS Cloud"]
        ssm["AWS Systems Manager<br>State Manager, Inventory, Maintenance Windows,<br>Patch Manager, Session Manager, Fleet Manager"]
        ops["OpsCenter, Explorer, Incident Manager"]
        v1["VPC<br>Linux, Windows, and MacOS instances"]
        v2["VPC<br>Linux, Windows, and MacOS instances"]
        cw["Amazon CloudWatch"]
        s3["Amazon S3"]
        eb["Amazon EventBridge"]
        ct["AWS CloudTrail"]
    end
    iot["Fleet of IoT devices"]
    dc["Corporate data center"]
    other["Other cloud provider"]

    console <--> ssm
    ssm <--> v1
    ssm <--> v2
    v1 --> cw
    v1 --> s3
    v2 --> eb
    v2 --> ct
    ssm <--> iot
    ssm <--> dc
    ssm <--> other
```

> ※ 그림 출처: AWS Document(docs.aws.amazon.com)

### CloudFormation

- CloudFormation(IaC: 코드형 인프라)
    - 코드(템플릿) 내용을 기반으로 AWS 인프라 자동 생성
        - 일관된 AWS 인프라를 신속하게 반복 생성 가능
        - 기능별 모듈화된 소스 코드 작성 가능
    - 용어: stack

| 구분 | 방식 |
| :---: | --- |
| 수동 인프라스트럭처 구축 | 담당자가 설계서를 보고 브라우저에서 수작업으로 조작. 조작 실수가 발생할 가능성, 설계서와 인프라스트럭처 환경의 차이 |
| 자동 인프라스트럭처 구축 | 반영 프로그램이 설계 파일을 읽어 구축. 조작 실수가 발생하지 않음, 구축 시 설계 파일도 포함해 저장 |

```mermaid
flowchart LR
    a["1. Create or use an existing template"] --> b["2. Save locally or in S3 bucket"] --> c["3. Use AWS CloudFormation to create a stack based on your template.<br>It constructs and configures your stack resources."]
```

- 템플릿(JSON or YAML)

```json
{
    "AWSTemplateFormatVersion": "2010-09-09",
    "Description": "A simple EC2 instance",
    "Resources": {
        "MyEC2Instance": {
            "Type": "AWS::EC2::Instance",
            "Properties": {
                "ImageId": "ami-0ff8a91507f77f867",
                "InstanceType": "t2.micro"
            }
        }
    }
}
```

```yaml
AWSTemplateFormatVersion: 2010-09-09
Description: A simple EC2 instance
Resources:
    MyEC2Instance:
        Type: 'AWS::EC2::Instance'
        Properties:
            ImageId: ami-0ff8a91507f77f867
            InstanceType: t2.micro
```

## 실습19 - CloudFormation을 통한 인프라 구성

- CloudFormation을 이용한 간단한 애플리케이션 생성

1. 스택을 생성한다.
    - `lab-network`: Network 환경 자동 생성(VPC, subnet, IGW, RT)
    - `lab-application`: Application 자동 생성(EC2, 보안그룹)
2. 드리프트를 감지한다. (Not checked → IN Sync → Drifted)
3. 마무리: 스택을 삭제한다.
    1. `lab-application` 삭제
    2. `lab-network` 삭제

### EventBridge

- CloudWatch 주요기능 중 Event → EventBridge (CloudWatch Events → EventBridge)
    - 이벤트 관리
        - 규칙(rule)
            - 이벤트 정의, 특정 대상 지정
        - 대상(target)
            - 이벤트 처리 서비스: EC2, Lambda, SNS

```mermaid
flowchart LR
    subgraph src["Event Sources"]
        saas["SaaS Apps"]
        custom["Custom Apps / Microservices"]
        svc["AWS Services"]
    end
    eb["EventBridge<br>(Schema Registry, Schema Discovery,<br>content-based filtering)"]
    subgraph tgt["Targets"]
        t1["AWS Lambda, Amazon SNS"]
        t2["Kinesis Streams, Kinesis Firehose, Step Function"]
        t3["AWS Lambda, Amazon SQS"]
        t4["API Destinations"]
    end

    src -->|"Events"| eb
    eb -->|"Rule1"| t1
    eb -->|"Rule2"| t2
    eb -->|"Rule3"| t3
    eb -->|"Rule4"| t4
```

> ※ 자료 출처: medium.com/awesome-cloud

### Amazon Inspector

- **인스턴스의 워크로드를** 자동으로 검색하여, 소프트웨어 취약성 등을 스캔하는 관리형 서비스
- (잠재적인) 보안 취약성 결과 보고
- Agent 기반
- CVE(Common Vulnerabilities and Exposures) 정보 기반 결과 집계

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant C as AWS Management Console
    participant E as Amazon EC2
    participant A as Inspector agent
    participant I as Amazon Inspector

    rect rgb(225, 239, 255)
        U->>C: ① Login
        C->>E: ② Launch EC2 Instance
    end
    rect rgb(255, 235, 220)
        U->>E: ③ Run commands to install AWS Agent
        A->>E: ④ Install
    end
    rect rgb(225, 245, 225)
        C->>I: ⑤ Create Assessment target and select EC2 Instance
        I->>E: ⑥ Run an assessment
        E-->>U: ⑦ Download assessment report
        Note over E,I: ⑧ 새로운 소프트웨어 설치 또는 새 CVE 게시될 때 자동 재 스캔
    end
```

> ※ 그림 출처: WHIZLABS(www.whizlabs.com/)

- 결과 화면에서는 심각도(Severity), 대상 인스턴스, CVE 번호, 영향받는 패키지(Affected packages)를 확인한다.

### AWS 보안 관련 서비스

```mermaid
flowchart TB
    subgraph aws["AWS"]
        subgraph guard["네트워크(VPC)나 응용 프로그램의 침입 방지"]
            waf["AWS WAF"]
            nacl["네트워크 ACL"]
            sg["보안 그룹"]
        end
        subgraph vpc["VPC"]
            res["EC2, ALB, Amazon RDS"]
        end
        iam["AWS IAM<br>AWS의 인증 및 권한 관리"]
        subgraph account["AWS 계정 전체에 설정하고 관리하는 보안 서비스<br>(설정 관리, 상태 모니터링)"]
            ct["AWS CloudTrail"]
            cfg["AWS Config"]
            gd["Amazon GuardDuty"]
        end
    end
    subgraph dc["데이터 센터 (데이터 센터나 하드웨어는 AWS에서 안전하게 관리)"]
        net["네트워크 기기"]
        sv["서버"]
    end

    guard ---|"+"| vpc
    account --- vpc
    aws --- dc
```

### AWS Config

- 리소스 구성 변경을 지속적으로 모니터링, 변경사항 관리
- Rule 기반 점검
- 규정 준수, 미준수 적용
- 규정 미준수에 대한 보정: 수동 & 자동 (Config > remediation)

규칙 미준수 자원을 발견하면 메일로 알림을 발송한다.

```mermaid
flowchart LR
    cfg["AWS Config"] -->|"① 미준수를 탐지"| s3["S3 버킷"]
    cfg -->|"② 탐지한 이벤트 전달"| eb["Amazon EventBridge"]
    eb -->|"③ 이벤트 알림"| sns["Amazon SNS"]
    sns --> mail["✉️ 메일"]
```

규칙을 준수하지 않는 자원을 자동으로 수정한다.

```mermaid
flowchart LR
    cfg["AWS Config"] -->|"① 미준수(공개) 규칙 탐지"| s3["S3 버킷"]
    cfg -->|"자동 수정"| auto["Automation"]
    auto -->|"② 공개→비공개로 수정"| s3
```

### AWS GuardDuty

- 지능형 위협 탐지 서비스
    - 계정내 워크로드에 악의적인 활동을 모니터링 및 상세 보고
    - Cloudtrail 이벤트 로그, VPC 흐름 로그, DNS 쿼리 로그 등에서 수백억 이벤트 분석

```mermaid
flowchart LR
    ds["Data Sources<br>CloudTrail events, VPC flow logs, DNS logs,<br>S3 data plane events, EKS audit logs,<br>Aurora login events"]
    sa["Security Analytics<br>Machine Learning, Threat Intelligence,<br>Continuous learning"]
    sf["Security Findings<br>Actionable, Accurate, Contextual"]
    ig["Integration<br>Amazon Detective, AWS Security Hub,<br>Amazon EventBridge, AWS Partner Solutions"]
    wp["GuardDuty for AWS workload protection<br>EC2, EKS, ECS, Fargate, Lambda, S3, RDS"]

    ds --> sa --> sf --> ig
    sa --- wp
```

- 탐지 분야

| 분야 | 설명 | 예 |
| :---: | --- | --- |
| 정찰 | 공격자의 정찰로 보이는 활동 | 비정상적 API 활동, 의심스런 로그인 시도, 포트 스캐닝, 알려진 악성IP의 포트 탐색 등 |
| 인스턴스 침해 | 인스턴스를 침해를 나타내는 활동 | 코인채굴활동, 백도어 명령, 의심되는 멜웨어, 비정상적 네트워크 트래픽 볼륨 등 |
| 계정 침해 | 계정 침해를 나타내는 패턴 | 특이한 지리적 위치나 익명으로부터 접근, CloudTrail 로깅 사용 중지, 특이 리전에서 인프라 배포 등 |
| 버킷 침해 | 버킷 침해를 나타내는 활동 | 알려진 IP로부터 S3 무단 액세스, 비정상적 위치에서 S3 데이터 검색 등 |

- 의심스러운 호스트를 자동 차단하는 예

```mermaid
flowchart LR
    gd["① GuardDuty"] --> ev["② EventBridge Events"] --> fn["③ Lambda Function"]
    fn -.-> waf["⑤ AWS WAF"] -.-> rule["WAF filtering rule"]
    fn <-.-> ddb[("④ Amazon DynamoDB<br>Blocked Host State Data")]
    fn -.-> nacl["VPC Network Access Control List"]
    fn -.-> sns["⑥ Amazon SNS"]
```

> ※ 그림 출처: AWS 블로그(aws.amazon.com/ko/blogs)

### DDoS 공격 완화

- DDoS(Distributed Denial of Service) 공격
    - 서비스 중단을 목적으로 대상 서버, 서비스 혹은 네트워크에 대량의 인터넷 트래픽을 시도하는 악의적인 공격

| data unit | layer | DDoS 공격 유형 |
| :---: | --- | --- |
| Data | Application (Network Process to Application) | **애플리케이션 레이어 DDoS 공격**: 완화 정책을 우회하여 애플리케이션의 자원을 소모하도록 하기 위하여 정상으로 보이는 요청 사용. 예) HTTP GET, DNS query floods |
| Data | Presentation (Data Representation and Encryption) |  |
| Data | Session (Interhost Communication) |  |
| Segments | Transport (End-to-End Connections and Reliability) | **상태 고갈 DDoS 공격**: 방화벽, IPS, 로드 밸런서, OS 등의 시스템에 부하를 주기 위하여 프로토콜 과다 사용. 예) TCP SYN flood |
| Packets | Network (Path Determination and Logical Addressing (IP)) | **규모 기반 DDoS 공격**: 네트워크의 처리 가능한 규모보다 더 큰 트래픽을 발생시켜 네트워크 중단 초래. 예) UDP reflection attacks |
| Frames | Data Link (Physical Addressing (MAC and LLC)) |  |
| Bits | Physical (Media, Signal and Binary Transmission) |  |

- Data, Segments 계층은 Host Layers, Packets, Frames, Bits 계층은 Media Layers이다.

### AWS Shield

- DDoS 공격을 방어하기 위해 개발된 AWS 서비스
- AWS 서비스에 내장된 구조로 아키텍처의 큰 변경없이 DDoS 완화를 빠르게 활용
- Shield Standard와 Shield Advanced로 구분

| AWS Shield Standard | AWS Shield Advanced |
| --- | --- |
| 일반적인 레이어 3/4 공격으로부터 보호 (SYN/UDP Floods, Reflection Attacks, 등등)<br>자동으로 감지 및 완화<br>AWS 서비스에 빌트인<br>모든 사용자에게 무료로 제공 | 상시 모니터링 및 감지<br>추가적인 레이어 3/4/7 공격으로부터 보호<br>공격 지표, 경보 및 리포트<br>24X7로 DDoS Response Team (DRT) 지원<br>추가 비용 없이 AWS WAF 사용<br>DDoS 대응에 사용된 추가 자원 비용 보존<br>1년 약정 방식 |

### AWS WAF(Web Application Firewall)

- AWS 웹 애플리케이션 방화벽
- ALB, CloudFront, API Gateway에 적용
- WebACL을 구성하여 규칙(rule)이나 특정 패턴에 따른 허용, 거부 설정 가능
- 규칙(rule) 예
    - IP 주소, HTTP 헤더와 본문, URI 문자열
    - SQL Injection, XSS(Cross Site Scripting)
- OWASP Top10와 CVE(Common Vulnerabilities and Exposures) 관련 규칙들을 자동 갱신

```mermaid
flowchart LR
    waf["AWS WAF<br>Whitelist, Blacklist, SQL Injection, XSS,<br>HTTP Flood, Scanners & Probes,<br>IP Reputation Lists, Bad Bot"]
    waf --> api["API Gateway"]
    waf --> alb["Application Load Balancer"]
    waf --> cf["Amazon Cloudfront"]
```

### DDoS 공격 완화를 위한 대응 가이드

```mermaid
flowchart LR
    u["👥"]
    r53["AWS Shield<br>Route 53"]
    cf["AWS Shield<br>Cloud Front Distribution"]
    waf["AWS WAF"]
    subgraph vpc["VPC"]
        subgraph pub["public subnets"]
            elb["security group<br>AWS Shield + 로드 밸런서"]
        end
        subgraph pri["private subnets"]
            asg["security group<br>Auto Scaling group"]
        end
    end

    u --- r53 --- cf --- elb --- asg
    cf -.- waf
```

- 확장이 가능한 서비스 구조: ELB + AutoScaling
- 공개적으로 노출되는 엔드포인트 노출 최소화
- 웹 애플리케이션 방화벽 사용
- 부하 상황에 대한 서비스 안정성 검증
- 서비스 동작 모니터링 및 경보 설정 (CPUUtilization이 예상 범위를 벗어나 튀는 구간을 확인)
- DDoS 발생시 런북 작성

> ※ 자료 출처: AWS(https://aws.amazon.com/ko/blogs/korea/anti-ddos-for-game)

### KMS(Key Management Service)

- Key 관리의 문제
    - 다수의 키 관리
    - 키 저장 및 교체
    - 키 관리 권한 및 사용 권한 제어
- KMS(Key Management Service)
    - 암호화 키 관리 서비스
    - 키 저장 및 관리, 암호화
    - 봉투 암호화
    - 2계층 키
    - 정책 기반 키 보호
    - 키 교체 자동, 비활성화 및 삭제, 키 사용 감사
- KMS 암호화 지침: 봉투 암호화

```mermaid
flowchart LR
    dk["🔑 Data key"] --> alg["⚙️ Algorithm suite"]
    pt["Plaintext data"] --> alg
    alg --> ct["🔒 Ciphertext"]
    wk["🔑 Wrapping key"] --> enc["⚙️ Encryption algorithm"]
    dk2["🔑 Data key"] --> enc
    enc --> edk["🔒 Encrypted data key"]
    ct --> msg["Encrypted Message"]
    edk --> msg
```

- KMS 키 종류
    - AWS 관리형 키
    - 고객 생성 마스터 키
    - 가져온 키(Import 된 키)

### AWS Network Firewall

- 상태 저장/비저장 호환 방화벽
- IP, Port, 프로토콜 유형 기반 통제
- 도메인 기반 통제
- 침입 방지(Suricata IPS 호환 규칙 지원)

VPC 접근 제어에 사용되는 세 가지 서비스의 포지셔닝은 다음과 같다.

```mermaid
flowchart TB
    igw["인터넷 게이트웨이"]
    subgraph vpc["VPC"]
        subgraph a["AZ A"]
            fa["Network Firewall"]
            ea["네트워크 ACL > 서브넷 > 보안 그룹 > EC2"]
        end
        subgraph b["AZ B"]
            fb["Network Firewall"]
            eb["네트워크 ACL > 서브넷 > 보안 그룹 > EC2"]
        end
    end

    igw <--> fa <--> ea
    igw <--> fb <--> eb
    ea <--> eb
```

| 서비스 | 설명 |
| :---: | --- |
| Network Firewall | VPC 외부와의 통신을 제어한다. IP 주소나 포트 번호 지정을 통한 통신의 허가/거부, Suricata 형식 규칙 지원. 상태 비보존/상태 보존 모두 사용 가능 |
| 네트워크 ACL | 서브넷 간 통신을 제어. IP 주소나 포트 번호를 지정해 통신의 허가/거부. 상태 비보존으로 동작 |
| 보안 그룹 | 개별 인스턴스의 통신을 제어한다. IP 주소나 포트 번호를 지정해 통신을 허가(거부 설정은 할 수 없다). 상태 보존으로 동작 |

## 실습20 - SSM을 이용한 인스턴스 연결

- 이전 EC2 연결 방법: connect & ssh

1. SSM 세션 연결 역할 및 정책을 확인한다: `SSMInstancexxxxRole` / `AmazonEC2RoleforSSM` (연결정책)
2. 콘솔 > EC2에서 EC2를 생성한다.
    - Amazon Linux2023
    - t2.micro(t3.micro)
    - **키페어 무시**
    - My VPC, MyPubSubnet
    - 자동 공인 IP 할당: 활성화
    - **보안 그룹: 인바운드 규칙 항목 삭제**
    - 역할 설정(`SSMInstancexxxxRole`): 고급세부정보 > IAM 인스턴스 프로파일
3. EC2 생성 후, 상세 내용을 살펴본다: 키페어, 역할 및 보안 그룹 확인
4. SSM Session Manager로 연결한다.
    - EC2 선택 후 연결 > session manager로 연결
    - 또는 Systems Manager > session manager로 연결
5. 실습 마무리: 모든 EC2 종료

## 실습21 - Config 설정을 통한 규정 준수

1. Config > 설정에서 Config 기본 설정을 한다.
2. Config > 규칙 > 규칙 추가를 한다.
    - `iam-user-group-membership-check`
    - `s3-bucket-public-read-prohibited`
3. 규정 준수/미준수를 확인한다. (Config 지표 확인)
4. 실습 마무리: Config 규칙 제거, S3 삭제

## 요약 키워드

- 클라우드 보안 일반
- AWS 로그 수집
- 다양한 AWS 보안 서비스
    - AWS SSM(Systems Manager)
    - CloudFormation
    - EventBridge
    - Amazon Inspector
    - AWS Config
    - AWS GuardDuty
    - KMS
    - Network Firewall
- DDoS 완화
    - AWS Shield
    - AWS WAF(Web Application Firewall)

# <a id="aws-cert"></a>부록C. 지속적 학습 및 자격증 취득 팁

## 지속적 학습 & AWS 자격증

- 지속적 학습
    - https://skillbuilder.aws/search
- AWS 자격증 안내
    - https://aws.amazon.com/ko/certification/
    - AWS Certified Solutions Architect - Associate
    - 도움의 팁
        - 부사구 주의
        - 최신 덤프
        - 편의 신청: 30분 연장
        - 한글 시험 신청
        - 합격시 다음 시험을 위한 50% 바우처 활용
        - 시험 센터
