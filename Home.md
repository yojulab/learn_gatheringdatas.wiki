### Data 구조
- 정형 데이터 + 비정형 데이터 
![https://blog.naver.com/data_station/222493237460](https://github.com/yojulab/learn_datasets/blob/main/docs/images/sortofdatasets.png)

#### DIKW 피라미드 도식화 (Data / Information / Knowledge / wisdom)
|구성 | 설명 | 
| -- | -- |
| Data | 객관적 사실 / 순수한 수치 및 기호 / 가공 없는 상태
| Information | 가공 및 처리 / 데이터 간의 연관관계가 규명 되어 있는 상태 |
|Knowledge | 정보를 기반으로 찾아낸 규칙/ 정보로부터 일반화 된 결과물 |
| Wisdom | 상황이나 맥락에 적용할 수 있는 요소 / Insight |

#### Big Data 특징 (7V) / 3V (Volume + Variety + Velocity)

| 특징 | 설명 |
| -- | -- |
|규모 (Volume)|빅데이터 규모 / 데이터 사이즈 / 크기와 관련한 IT 기술|
|다양성 (Variety)|정형데이터 + 비정형 데이터 + 반정형 데이터|
|속도 (Velocity)|데이터 수집 분석 활용에서 처리속도 / 스트리밍 / IOT|
|신뢰성 (Veracity)|데이터 전처리 (Noise)|
|가치 (Value)| 데이터로부터 얻는 Insight|
|정확성 (Validity)|데이터가 갖는 정확성 및 유효성|
|휘발성 (Volatility)|데이터가 수집되어 있는 기간|

### Data 타입
|유형|종류|설명|
|--|--|--|
|수치형|이산형|변수의 값을 셀 수 있는 자료|
||연속형| 모든 구간의 값을 가질 수 있는 숫자 자료|
|범주형|명목형|데이터 간 크기와 순서가 존재하지 않는 자료|
||순서형|특정 기준에 따라 순서의 의미를 갖는 자료|
#### 타입별 검증
| | |Output (Y)| |
|--|--|--|--|
| | |문자형(Character)|수치형(Numeric)|
|**Input (X)**|문자형(Character)|Chi-square |t-test, 분산 분석|
| |수치형(Numeric)|Logistic regression|상관분석, 회귀분석|