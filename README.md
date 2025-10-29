# 🚀BM 비중 데이터 전처리
> 컨설팅 1실 해외팀 이민아

## 📂프로젝트 개요
> 월별 BM(벤치마크) 비중 데이터를 자동으로 정리·통합·매핑하는 파이썬 프로젝트입니다.
> 
> 여러 엑셀 시트에 흩어진 데이터를 한 번에 변환하고, 불필요한 컬럼 제거 및 코드 매핑까지 자동으로 수행합니다.

## 🧾 프로젝트 소개

이 프로젝트는 펀드의 Benchmark 데이터를 자동으로 정리하고 관리하기 위한 도구입니다.
특히, 자산별·국가별 비중 통계(평균, 합계 등) 을 효율적으로 산출할 수 있도록 설계되었습니다.
반복적인 수작업을 최소화하고, 데이터를 일관된 형식으로 관리함으로써
리포트 작성 및 분석 업무의 효율성을 높이는 것을 목표로 합니다.

### 📊초기 데이터 
<img width="1156" height="640" alt="image" src="https://github.com/user-attachments/assets/a1750677-358b-4d68-8d1f-6a636ecc96c0" />

### ⚙️ 주요 기능 (Features)

|단계|설명|결과물|
|--|--|--|
|1️⃣ 시트 필터링|BM_통합_최종.xlsx 파일에서 2023년 7월 ~ 2025년 7월(202307~202507) 시트만 선택|대상 시트 목록|
|2️⃣ EQUITY_RETURN|각 시트 내 EQUITY_RETURN이 포함된 컬럼 자동 탐지 후 제거(수익률 정보 사용 X)|BM_컬럼제거_통합.xlsx|
|3️⃣ 데이터 변환|각 시트별 국가별 비중 데이터를 통합 형식(기준일, 자산구분, 데이터ID, 비중)으로 변환|BM 통합_데이터 변환.xlsx|
|4️⃣ BM코드 매핑|자산구분(ASSET_ID)에 따라 BM코드 자동 매핑|BM 통합_데이터 변환_BM코드 매핑.xlsx|
|5️⃣ 불필요한 행 정리|비중이 없거나 0인 행 자동 제거|최종 클린 데이터셋|



### 🧩 BM 코드 매핑 테이블
|자산구분(ASSET_ID)|BM코드|
|--|--|
|Barclays Global Aggregate (USD Hedged)|ZCXK000002|
|Bloomberg Barclays Global Aggregate - Corp(USD Hedged)|ZCXK000002|
|MSCI ACWI NR USD|ZCXK000001|
|MSCI EM NR USD|ZDHK000002|
|MSCI USA NR USD|ZDHK000003|
|MSCI WI NR USD|ZDHK000001|

### 📊최종 변환 데이터
<img width="1138" height="567" alt="image" src="https://github.com/user-attachments/assets/bc71cd2d-08c2-4678-80bb-136cd389f26a" />

## 🏆 장점

✅ 시트 자동 인식 및 필터링

🧹 불필요 컬럼 제거

🔄 데이터 일괄 변환

📈 BM 코드 자동 매핑

💾 엑셀 자동 저장 및 백업

