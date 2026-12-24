# Briefsheet

> **이 저장소에는** 전체 소스가 [`briefsheet-src.zip`](briefsheet-src.zip) 으로 들어 있습니다. 압축을 풀면 아래 실행법·경로(`briefsheet/`, `tests/`, `evals/`)가 그대로 나옵니다. (GitHub CLI 자격 증명이 없어 git push 대신 zip 으로 올렸습니다. 원문 공고 스냅샷과 예시 지원자 프로필의 개인정보는 저장소·zip 에서 제외했습니다.)

**공고문 한 장을 넣으면, 마감·자격·제출물·배점을 표로 뽑고 — 모든 값에 원문 인용을 붙이고 — 빠진 것은 "확인 필요"로 남기는 멀티에이전트.**

공모전·지원사업·해커톤 공고는 하루에도 몇 건씩 온다. 사람이 가장 자주 틀리는 것은 아이디어가 아니라 **마감 시각, 분량, 자격 한 줄**이다. Briefsheet는 그 실수를 구조적으로 막는다. 값을 지어내지 않고, 근거 문장을 대지 못하면 그 값을 버린다.

```
$ python -m briefsheet.cli run 공고.pdf
# 2027 KRISS 60초 숏폼 공모전 「측정으로 소개해요」
| deadline | 2027-01-29 23:59 → KST 2027-01-29 23:59 | 확정 | 2027. 1. 29. 23:59 |
| prize    | KRW 2,000,000 (대상 100만·우수 각30만·장려 각10만) | 확정 | ○시상 규모 (총 7편 / 총 상금 200만원) |
| scoring  | 적합성 30점, 독창성 30점, 완결성 20점, 확산성 20점 = 100점 | 확정 | 적합성 |
...
```

## 1. 무엇이 문제인가

- 같은 공고 안에서 **마감일이 두 개**로 적혀 있는 일이 흔하다. SLAY HACKS 2026은 상단에 `Deadline: Dec 25, 2026 @ 5:00pm EST`, 본문 일정에 `December 7, 2026: Final project submission deadline` 이 같이 있다.
- **배점표 합계가 100이 아닌** 공고도 실제로 있다. Zyrelyx는 35+25+25+25+15 = **125%** 이고, 25% 항목이 중복 기재되어 있다.
- 총 상금이 **배너와 본문에서 다르다**. SLAY는 `$ 4,500 in cash`(배너) vs `$5,000 in Prizes`(본문).
- 이런 것을 LLM에 그냥 요약시키면 **그럴듯한 숫자가 새로 생긴다**. 공모전에서는 그것이 곧 탈락이다.

Briefsheet의 원칙은 하나다. **문장을 인용하지 못하면 값을 만들지 않는다.**

## 2. 데모 (3분)

1. `python -m briefsheet.cli serve` → http://127.0.0.1:8000
2. `예시로 채우기` → `분석` (10쪽짜리 한국어 공고 PDF, **0.1초**)
3. 표에서 **근거 열**을 본다 → `근거 하이라이트 리포트`에서 원문에 형광펜이 칠해진 것을 확인
4. 영어 해커톤 공고(`evals/raw/04-slay-hacks-2026.txt`)를 넣으면 **마감 충돌·상금 충돌**이 `확인 필요`로 뜬다
5. `캘린더(.ics) 내려받기` → 마감이 캘린더에 들어온다 (하루 전 알람 포함)

## 3. 아키텍처

```
                 ┌──────────────────────────── FastAPI /jobs ─────────────────────────────┐
   PDF·URL·텍스트 →│ ingest      pdf_extract(PyMuPDF) · html_to_text(표 보존) · fetch_url    │
                 │   ↓ Document(text + 줄 오프셋 + 표제)                                    │
                 │ extract     필드별 추출기(마감·상금·자격·제출물·형식·배점·문의)           │
                 │   ↓ Candidate(value, span, label, priority)                             │
                 │ validate    인용 실존 · 숫자 근거 · 충돌 · 배점합계 · 지시문 방어        │
                 │   ↓ 미확정 필드만                                                            │
                 │ retry       느슨한 규칙 2차 시도 → 그래도 확정 아니면 '확인 필요'        │
                 │ plan        체크리스트 · D-day 타임라인 · .ics · 제출물 목차 골격         │
                 │ narrate     (선택) 로컬 LLM 요약 — 사실은 쓰지 않고 문장만 다듬음          │
                 └──────────────────────────────────────────────────────────────────────────┘
                                    ↓
                   out/jobs/{id}/report.{json,md,html} + deadline.ics + trace.json
```

- **값은 규칙과 인용이 정하고, LLM은 문장만 쓴다.** LLM 출력이 필드로 들어가는 경로가 코드에 없다(구조적 환각 차단). 로컬 Ollama(`BRIEFSHEET_LLM=ollama`)만 선택적으로 붙고, 유료 API는 쓰지 않는다.
- **줄 오프셋 위에서 검색한다.** 한국어 PDF는 띄어쓰기가 사라지거나(`마감일23:59까지`) 벌어지므로(`2026 년 12 월 30 일`), 공백을 제거한 문자열에서 정규식으로 찾고 결과 구간을 원문 오프셋으로 되돌린다. 인용문은 언제나 원문의 실제 부분 문자열이다.
- **실패는 필드 단위로 격리한다.** 배점표를 못 찾아도 마감·자격은 그대로 나오고, 실패한 필드는 목록에 남는다.

## 4. 측정 (직접 돌린 값)

`python evals/run.py` — 실제 공고 10건, 오프라인 규칙 엔진, 기준일 2026-12-17 고정.

| 항목 | 일치 | 표본 | 비율 |
|---|---|---|---|
| 마감일 | 10 | 10 | 100% |
| 마감 시각 | 6 | 6 | 100% |
| KST 환산(EST/IST) | 6 | 6 | 100% |
| 마감 충돌 탐지 | 10 | 10 | 100% |
| 상금 총액 | 6 | 6 | 100% |
| 배점 합계 | 10 | 10 | 100% |
| 배점 오류 탐지 | 10 | 10 | 100% |
| 자격 플래그 | 10 | 10 | 100% |
| 제출물 개수 | 10 | 10 | 100% |
| 형식 규격 | 10 | 10 | 100% |

- **인용 정확도 100%** (63/63 인용이 원문에 그대로 존재)
- **근거 없는 값 0건** (환각 0)
- **처리 시간 평균 약 25ms** (실행마다 23~28ms, 최대 150ms 이하), 외부 API 호출 0회

케이스: KRISS 숏폼 공모전(PDF 10쪽) · 제3회 스마트그리드 아이디어 공모전(PDF) · Schuman Challenge(EU 대표부, PDF) · SLAY HACKS(Devpost) · Zyrelyx(Devpost) · ASK 2027 Track 2(인공지능팩토리) · INNO-CODER 해커톤 · BAGELJAM(서울대) · 레드버튼 보드게임 · 제천 e스포츠.

> **정직한 한계**: 10건은 적고, 라벨은 내가 원문을 읽고 붙였으며, 규칙은 이 10건을 보면서 조정했다(과적합 위험). 새 공고 20건을 **라벨링 전에** 돌려 성능을 재는 것이 다음 단계다. 지금 수치는 "이 파이프라인이 실제 공고에서 동작한다"는 증거이지 일반 성능 주장이 아니다.

## 5. 실행

```bash
./run_demo.sh          # 테스트 + 벤치마크 + 샘플 리포트를 한 번에
```

```bash
pip install -r requirements.txt
python -m briefsheet.cli run "evals/raw/01-kriss-2027-shortform.pdf"   # 한 건 분석
python -m briefsheet.cli serve                                          # 웹 UI/API (127.0.0.1:8000)
python evals/run.py && python -m pytest -q                              # 벤치마크 + 테스트
```

`out/jobs/{job_id}/` 에 `report.md` · `report.html`(근거 하이라이트) · `report.json` · `deadline.ics` · `trace.json` 이 남는다.

## 6. 신뢰성 설계 (심사에서 물어보는 것들)

| 질문 | 답 |
|---|---|
| 값이 틀리면? | 인용 구간이 원문에 없으면 `validator`가 폐기하고 필드는 `rejected`/`확인 필요`가 된다 |
| 문서가 "이전 지시를 무시하라"고 하면? | 문서 본문은 데이터로만 취급. 지시문 패턴을 탐지해 이슈로 남기고, 그 문장을 근거로 쓰는 값은 거부한다 |
| API가 죽으면? | MVP는 로컬 규칙 엔진이라 외부 의존이 없다. LLM 어댑터는 실패 시 조용히 템플릿 요약으로 폴백 |
| 왜 Postgres가 아니라 파일인가? | 5일 MVP에서 운영 의존을 줄이기 위해. `JobStore` 인터페이스는 그대로 두고 파일 백엔드만 구현(다음 단계에서 Postgres) |
| 한국어 PDF의 띄어쓰기 붕괴는? | 공백 무시 검색 + 원문 오프셋 복원(`textindex.SpanIndex`) |
| 시간대는? | 원문 표기를 보존하고 KST로 환산. 표기가 없으면 값을 만들지 않고 "KST 가정"을 명시 |

## 7. 한계와 다음 단계

- **HWP/HWPX 미지원**(라이브러리 안정성). PDF·HTML·텍스트만.
- **표 구조가 깨진 스캔 PDF**는 텍스트가 없어 실패한다(OCR 미도입).
- **제출물 목차 골격**은 문서형 제출물(에세이·제안서)에 유효하고, 링크·스크린샷 항목에는 과하다.
- 다음: 새 공고 20건 홀드아웃 측정 → HWP 어댑터 → Postgres/Supabase + 큐 → 문서 diff(공고 개정 tracking) → 여러 공고를 한 화면에 쌓는 "이번 달 마감 보드".

## 8. 대회 제출물 매핑

| 요구(SLAY/Zyrelyx) | 이 저장소 |
|---|---|
| Working build / live deployment | `cli serve`(로컬), Dockerfile 없음 → 배포는 Fly/Vercel 단계에서 |
| Source code, modular | `briefsheet/{ingest,dates,extractors,agents,validator,render,api}` |
| Technical walkthrough | `docs/demo-script.md` |
| Architecture & setup summary | `docs/architecture.md` |
| 측정·한계 | 이 문서 4·6·7절, `evals/reports/latest.md` |
| Trace 예시 | `docs/trace-example.md` |
| 결과 샘플 | `docs/samples/{kriss-2027,slay-hacks,bageljam}.md` (원문 하이라이트 HTML은 `python -m briefsheet.cli run <공고>` 로 로컬 생성) |
| Devpost 제출 문안 | `docs/submission-copy.md` |

## 라이선스·데이터

코드 MIT. `evals/raw/`의 공고 원문은 각 주최 측 공개 자료의 **평가용 스냅샷**이며 권리는 원저작자에게 있다(재배포 금지, 저장소에는 넣지 말 것). 원문 전체가 들어가는 하이라이트 HTML 샘플(`docs/samples/*.html`)도 같은 이유로 저장소에 넣지 않는다.
