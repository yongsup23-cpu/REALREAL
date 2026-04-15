[출석 프로그램 Render 배포 설명]

1. 이 파일들을 GitHub 저장소 맨 바깥에 올리세요.
   - app.py
   - attendance.db
   - requirements.txt
   - render.yaml

2. Render에서 New + -> Blueprint 를 누르세요.

3. GitHub 저장소를 연결하고 Create Blueprint 를 누르세요.

4. 배포가 끝나면 onrender.com 주소가 생깁니다.
   그 주소가 직원들이 접속하는 웹주소입니다.

[중요]
- 이 버전은 Render 무료 플랜에서 실행되도록 만든 버전입니다.
- 무료 플랜은 영구 디스크를 지원하지 않으므로, 서버 재배포/재시작 시 SQLite 데이터가 초기화될 수 있습니다.
- 즉, 테스트나 단기 운영에는 적합하지만, 출석 데이터를 오래 보관하려면
  1) Render 유료 디스크 사용 또는
  2) Render Postgres 같은 외부 DB 사용
  이 필요합니다.

[배포 후 확인]
- 메인화면 접속
- 교육생 목록 확인
- QR 생성 확인
- 휴대폰으로 QR 접속 확인
- 출석 반영 확인

[주의]
- render.yaml 파일 안에 disk: 문구가 있으면 안 됩니다.
