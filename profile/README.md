<div align="center">

# Evidence Chunker

**표가 포함된 PDF에서 RAG가 정답을 놓치지 않도록**

Docling으로 파싱한 PDF의 표·캡션·설명 단락을 하나의 검색 단위(Evidence Unit)로 묶어 RAG 정답률을 높이는 파이썬 라이브러리입니다.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/EvidenceChunker/Evidence-Chunker/blob/main/LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://github.com/EvidenceChunker/Evidence-Chunker/blob/main/pyproject.toml)

</div>

---

## 문제

RAG 파이프라인에서 표가 포함된 PDF는 정답률이 유독 낮습니다. 원인은 파싱이 아니라 청킹입니다.

Docling은 표와 캡션을 정확히 인식하고 연결까지 하지만, 청킹 단계에서 이 연결이 다시 끊어져 캡션과 실제 표 데이터가 서로 다른 청크로 분리 저장됩니다.

Evidence Chunker는 Docling 위에서 표·캡션·설명 단락을 하나의 검색 단위(Evidence Unit)로 묶어, 청킹 단계에서 재분리되는 문제를 해결합니다.

```mermaid
flowchart LR
    PDF([PDF]) --> Docling[Docling]
    Docling --> Parser[Parser]
    Parser --> Chunker["EvidenceChunker"]
    Chunker --> Split[Split]
    Split --> Export[Export]
    Export --> RAG([RAG])

    %% GitHub 호환용 Nord Deep 스타일 지정
    style PDF fill:#EBCB8B,stroke:#D08770,stroke-width:1.5px,color:#2E3440
    style Docling fill:#E5E9F0,stroke:#8FBCBB,stroke-width:1.5px,color:#3B4252
    style Parser fill:#D8DEE9,stroke:#4C566A,stroke-width:1.5px,color:#2E3440
    style Chunker fill:#88C0D0,stroke:#5E81AC,stroke-width:2.5px,color:#2E3440
    style Split fill:#A3BE8C,stroke:#4C566A,stroke-width:1.5px,color:#2E3440
    style Export fill:#B48EAD,stroke:#4C566A,stroke-width:1.5px,color:#2E3440
    style RAG fill:#EBCB8B,stroke:#D08770,stroke-width:1.5px,color:#2E3440

```

## 결과

90개 PDF, 2,725문항 기준(baseline: Docling `HybridChunker` 단독)

| 지표 | baseline | Evidence Chunker | 갭 |
| --- | --- | --- | --- |
| Recall | 0.574 | 0.625 | +5.1pp |
| EM | 0.314 | 0.569 | +25.5pp |

## 저장소

| repository | 비고 |
| --- | --- |
| [Evidence-Chunker](https://github.com/EvidenceChunker/Evidence-Chunker) | 메인 라이브러리 (`pip install evidence-chunker`) |
| [demo-repository](https://github.com/EvidenceChunker/demo-repository) | 시연영상용 코드 |

## 문서

- [README](https://github.com/EvidenceChunker/Evidence-Chunker#readme)
- [Wiki](https://github.com/EvidenceChunker/Evidence-Chunker/wiki)
- [Benchmark](https://github.com/EvidenceChunker/Evidence-Chunker/wiki/Benchmark)

## 라이선스

Apache License 2.0
