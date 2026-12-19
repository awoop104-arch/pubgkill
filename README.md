README.md

-# PUBG 킬링 관리 웹 배포 패키지
듀오 / 듀오 / 스쿼드 모드별 팀 구성, 티어, 감점( 0,-1-10), 킬핸디(010), 팀 별을 꼭 해야 하고 브라우저를 브라우저에서 함께 사용할 수 있도록 만드는 배포용 파일 세트입니다.

포함된 파일
app.py: FastAPI 백엔드 + 웹 UI
requirements.txt: 스타일패키지 목록
render.yaml: 무료 웹 서비스 배포 설정 렌더링
무료 외부 클럭(GitHub + Render)
GitHub에 새 작성자 생성 후 app.py, requirements.txt, render.yaml파일을 업로드합니다.
Render 에 가입/로그인한 뒤 New + -> Web Service 를 선택하고 해당 GitHub를 연결합니다.
설정 확인:
빌드 명령: pip install -r requirements.txt
시작 명령: uvicorn app:app --host 0.0.0.0 --port $PORT
인스턴스 유형: Free
배포가 가능해지기 위해 노력 https://...하는 사람들과 함께 공유합니다.
로컬에서 미리 테스트하기
pip install -r requirements.txt
python app.py
브라우저에서 http://localhost:8000접속해 동작을 수행할 수 있습니다.
