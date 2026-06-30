프로젝트 이름
Amazon Keyword Analyzer
프로젝트 소개
이 프로젝트는 Amazon PPC 캠페인 키워드 데이터를 분석하는 반복적인 작업을 더 쉽게 처리하기 위해 만든 공개 도구입니다. CSV로 추출한 키워드 데이터를 입력하면 성과 지표 계산부터 분류, 엑셀 리포트 생성까지 자동으로 처리합니다.
만든 이유
Amazon 광고 운영 업무를 하면서 매번 수동으로 정리하던 키워드 데이터를 일정한 형식으로 바꾸고, ACOS·CTR·CVR 같은 지표를 계산해 효율/비효율 키워드를 구분하는 과정이 번거로워서 시작했습니다. 사용자가 CSV 파일 하나만 입력하면 분석된 엑셀 리포트를 바로 확인할 수 있도록 만드는 것이 목표입니다.
주요 기능
입력된 키워드 CSV(한글/영문 컬럼명 모두 지원)를 정해진 구조로 정리합니다.
CTR, CVR, CPC, ACOS 등 파생 지표를 자동으로 계산합니다.
키워드를 효율 / 비효율 / 기회 / 저노출 네 가지로 자동 분류합니다.
결과물을 차트가 포함된 엑셀(.xlsx) 파일로 확인할 수 있습니다.
예시 파일(sample_data.csv)을 통해 사용 방법을 쉽게 이해할 수 있습니다.
반복되는 키워드 분석 업무를 줄일 수 있는 기본 흐름을 제공합니다.
사용 방법
예시 파일(sample_data.csv)을 확인합니다.

분석하고 싶은 키워드 CSV 파일을 준비합니다 (keyword, impressions, clicks, spend, sales, orders 컬럼 포함).

아래 명령어로 실행 후 생성된 엑셀 리포트를 확인합니다.

pip install -r requirements.txt

python main.py --input sample_data.csv --output keyword_report.xlsx

필요에 따라 --target-acos 옵션으로 효율/비효율 판단 기준을 조정할 수 있습니다.

python main.py --input sample_data.csv --output keyword_report.xlsx --target-acos 25
앞으로의 계획
다양한 캠페인 데이터를 활용한 사용 예시 추가
README 문서 보완 (스크린샷, 결과 예시 등)
Amazon Ads API 연동을 통한 데이터 자동 수집 기능 추가
주차별/캠페인별 추이 비교 등 더 다양한 분석 템플릿 제공
잘못된 형식의 CSV 입력 시 오류 처리 방식 개선

