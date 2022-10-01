<img width="1412" alt="image" src="https://user-images.githubusercontent.com/20448972/193423465-a0e506cd-4bd9-4729-b5d2-5119b5de88b9.png">
공공api 명세서에는 매입임대 id가 없어서 찾아보았다. 주거복지 === 매입임대 ..

혹시라도 세부 유형 코드도 있을까 싶어 찾아봤지만 매입임대만 코드를 사용하지 않는다. -> 단어로 검색 // response를 보니 AIS_TP_CD 26이다
<img width="1052" alt="image" src="https://user-images.githubusercontent.com/20448972/193423831-0fcbedea-719a-49b9-8526-085f80d65814.png">




- 매입임대 주택 공고 목록 키워드 검색 : 해당 공고 코드, 링크 얻을 수 있음
apis.data.go.kr/B552555/lhLeaseNoticeInfo1/lhLeaseNoticeInfo1?serviceKey=YOURSERVICEKEY&PG_SZ=10&PAGE=1&PAN_NT_ST_DT=2022.09.01&UPP_AIS_TP_CD=13&PAN_NM=청년

- 특정 공고 코드로 공급별 모집인원, 공급호수 알수 있음
http://apis.data.go.kr/B552555/lhLeaseNoticeSplInfo1/getLeaseNoticeSplInfo1?serviceKey=YOURSERVICEKEY&SPL_INF_TP_CD=131&CCR_CNNT_SYS_DS_CD=03&PAN_ID=2015122300012438&UPP_AIS_TP_CD=13&AIS_TP_CD=26

- 특정 공고 코드로 첨부 파일 다운로드 링크 알수 있음 ( 가장 중요 )
apis.data.go.kr/B552555/lhLeaseNoticeDtlInfo1/getLeaseNoticeDtlInfo1?serviceKey=YOURSERVICEKEY&SPL_INF_TP_CD=131&CCR_CNNT_SYS_DS_CD=03&PAN_ID=2015122300012438&UPP_AIS_TP_CD=13&AIS_TP_CD=26

<img width="1434" alt="image" src="https://user-images.githubusercontent.com/20448972/193424745-21c3091a-3eae-4700-af77-9fea59061ae8.png">
