## User Side

- `KIDoc` 생성 (on device)
- `KIDoc` 암호화 및 저장(on device)
- `KIDHash = HASH(KIDDoc)` 기록 (on chain)

- 회원가입 신청 / 회원정보 요청 수신 (from SP)
- 사용자 컨펌 (passphrase 입력, on device)
- `KIDoc` 복호화 (on device)
- `KIDoc` 제출 (to SP)

## Provider Side

- `KIDoc` 수신
- `KIDHash` 계산
- `KIDHash` 검증 (on chain)
- `KIDoc` 저장/관리 (?????)
