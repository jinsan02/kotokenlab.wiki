# KoTokenLab · 설계와 검증

## 데이터 구조

원장 한 줄은 실험 실행을 가리킵니다. 원문 바이트 수를 고정하고 모델·토크나이저 조건과 시드를 대응시켜 문서별 차이를 해석합니다.

```mermaid
flowchart LR
    N0["조건과 시드"] --> N1["실험 실행"] --> N2["원장 행"] --> N3["문서별 BPB 비교"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["원문"] --> N1["원본과 치환 토크나이저"] --> N2["같은 원문 추가 학습"] --> N3["문서별 BPB"]
```

원문의 바이트 수를 기준으로 두 조건을 대조합니다. 어떤 실험을 채택했는지는 원장에 남기고, 대표 쌍의 최종 평가는 별도로 읽습니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 측정 조건 | [docs/img/conditions.svg](https://github.com/jinsan02/kotokenlab/blob/dde6471bbf97a98561a50ce9e8b96f63b1c14b00/docs/img/conditions.svg) |
| 실험별 기록 | [experiments/LEDGER.tsv](https://github.com/jinsan02/kotokenlab/blob/dde6471bbf97a98561a50ce9e8b96f63b1c14b00/experiments/LEDGER.tsv) |
| 최종 판정 | [reports/tables/core_claims.md](https://github.com/jinsan02/kotokenlab/blob/dde6471bbf97a98561a50ce9e8b96f63b1c14b00/reports/tables/core_claims.md) |

## 검증 결과와 범위

토큰 수는 30.2% 줄었습니다. 같은 원문으로 추가 학습한 뒤에도 별도 Final Test 5,067문서에서 치환 모델의 한국어 BPB가 원본보다 0.348637 높았습니다(시드 42 대표 쌍).

[Final Test 결과표](https://github.com/jinsan02/kotokenlab/blob/dde6471bbf97a98561a50ce9e8b96f63b1c14b00/reports/tables/heldout.md) · [기존 상세 문서](https://github.com/jinsan02/kotokenlab/blob/dde6471bbf97a98561a50ce9e8b96f63b1c14b00/README.md)

## 결과를 다시 확인하는 방법

같은 원문, 같은 학습 예산인지 먼저 확인합니다. 토큰 수와 BPB를 따로 읽고, 최종 문서 구간을 학습 시드 전체에 대한 신뢰구간으로 해석하지 않습니다.
