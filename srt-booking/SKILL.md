---
name: srt-booking
phase: v1
---

# SRT 예매

## 이 스킬이 하는 일

SRTrain 라이브러리 위에 `scripts/srt_booking.py` helper를 얹어 SRT 열차 조회, 호차별 좌석번호 확인, 예약, 예약 확인, 취소를 처리한다.

## 언제 이 스킬을 쓰는가

- 사용자가 SRT 좌석 현황·예매·취소·매진 시 대안을 묻는 경우
- 예: "수서에서 부산 가는 SRT 찾아줘", "11A 좌석 비어있어?"
- 실결제 확정까지 자동화해야 하는 경우나 KTX 예매인 경우는 제외

## 사전 요건

- Python 3.10+
- SRTrain 패키지 (`python3 -m pip install SRTrain`)
- 환경변수 `KSKILL_SRT_ID`, `KSKILL_SRT_PASSWORD`

### 크리덴셜 확인 순서

1. 기존 환경변수
2. 에이전트 시크릿 볼트
3. `~/.config/k-skill/secrets.env`
4. 사용자에게 직접 요청 (채팅으로 전달받지 않음)

## 운영 절차

1. **의존성 설치** — SRTrain 없으면 설치
2. **크리덴셜 확보** — 위 순서대로
3. **열차 조회** — `search` 서브커맨드로 후보 요약 출력
4. **좌석 상세 확인** — 요청 시 `seats` 서브커맨드로 호차·좌석 조회 (예약 아님)
5. **예약** — 열차 확정 후 SRTrain API로 예약
6. **예약 확인·취소** — 예약 재조회 후 처리

공격적인 재시도 루프나 결제 자동화는 하지 않는다.
