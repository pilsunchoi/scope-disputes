# NOTICE — 자료에 관한 고지

이 저장소의 라이선스는 둘로 나뉜다.

| 대상 | 라이선스 |
|---|---|
| 코드 — 노트북 | [MIT](LICENSE) |
| 이 저장소가 만든 데이터·글·그림 — 연결·판단·코딩 테이블, 코딩 지침, 문서 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko) |

CC BY 4.0을 따르는 것을 쓰거나 다시 배포할 때는 Pilsun Choi와 이 저장소를 출처로 밝힌다.
아래 원자료는 어느 쪽의 대상도 아니며 각 제공기관의 조건을 따른다. 원자료에서 온 값은
그 조건도 함께 따르고, 원자료의 조건이 더 엄격하면 그것이 앞선다.

테이블(`data/`의 CSV)은 아래 공개 자료를 모아 가공한 것이다.

## 원자료

| 자료 | 제공 | 조건 |
|---|---|---|
| 덤핑방지관세 부령(현행과 폐지된 판)과 별표 | 국가법령정보센터 | 법령은 보호받지 않는 저작물(저작권법 제7조) |
| HSK 10단위 연도별 별표(「관세·통계통합품목분류표」 고시) | 국가법령정보센터 행정규칙 | 고시는 보호받지 않는 저작물(저작권법 제7조) |
| 조세심판원 결정문 | 조세심판원 심판결정례 | 결정은 보호받지 않는 저작물(저작권법 제7조) |
| 관세청 과세전적부심사·심사청구 결정, 법원 판결 요지 | 관세청 관세법령정보포털(CLIP) | 결정·판결은 보호받지 않는 저작물(저작권법 제7조) |
| 조세심판 통계연보 | 조세심판원 | 국가가 업무상 작성해 공표한 저작물(저작권법 제24조의2) — **출처표시 의무**. 공개 범위를 대조하는 데만 썼다 |
| 반덤핑조사 사건 목록과 상세, 조사대상물품 범위 안내서, 보도자료 | 무역위원회 | 국가가 업무상 작성해 공표한 저작물(저작권법 제24조의2) — **출처표시 의무** |
| 「무역위원회 30년의 발자취」(2017) 부록 "조사건별 조치내역" | 무역위원회 | 같음. 부록 표를 구조화해 `ktc-book-*.csv`에 담았다 |

자료별 주소와 받은 방법은 대시보드 「DB 구축」 탭의 「원천」에 있다: <https://pilsunchoi.github.io/scope-disputes/>

**저작권법 제24조의2에 따라 이용할 때는 출처를 밝혀야 한다(제37조).
이 DB를 쓰거나 다시 배포할 때는 위 기관들을 출처로 밝히고, 기준 시점(2026년 9월 수집)을 함께 적는다.**

위 기관들이 이 DB를 후원하거나 확인한 것으로 오인하게 하는 표시를 해서는 안 된다.

## 가린 정보

결정문에서 가려진 청구인·회사명은 이 DB에서도 가린 채 둔다. 가려진 이름을 다른 자료로 되살려 붙이지 않는다.

## 우리가 만든 것

원자료에 없고 이 저장소가 판단해 만든 값이 있다. 어느 것도 기관의 공식 판단이 아니다.

- 연결: 분쟁 결정과 조치(`dispute-measure-links.csv`), 조치와 무역위원회 사건(`measure-ktc-links.csv`), 손으로 정한 짝(`matching-manual.csv`).
- 판정: HSK 개정이 열거 번호에 준 영향(`hsk-revision-measures.csv`, `hsk-revision-codes.csv`).
- 초벌: 범위 문장 코딩(`coding/coder-a.csv`), 결정문 추출(`dispute-extract.csv`, `dispute-citations.csv`), 보도자료 추출. Claude가 만든 초벌이며 연구자의 검토를 거치는 중이다. 코딩 규칙은 [`data/coding/codebook.md`](data/coding/codebook.md)에 있다.

재배포하거나 인용할 때는 이 값들이 이 저장소의 판단이고, 초벌은 검토 전이라는 점을 함께 밝힌다.

---

This repository is licensed in two parts: the code under the MIT licence in
`LICENSE`, and the data, text and figures created here under CC BY 4.0
(https://creativecommons.org/licenses/by/4.0/). Neither covers the third-party source data. The tables in this repository compile and process public records. Statutes, administrative
notices, and the decisions and judgments of the Tax Tribunal, the Korea Customs Service and
the courts are not protected works under Article 7 of the Korean Copyright Act. Materials of
the Korea Trade Commission and the Tax Tribunal's statistical yearbook are works made public
by the State and may be used under Article 24-2, which requires the source to be credited.
None of these bodies sponsors or has reviewed this database. Links, judgements and the
first-pass coding and extraction are this repository's own work, not official determinations;
the first-pass coding and extraction were drafted by Claude and are still under review.
