# Naver Board Ratio (FastAPI) — No Pandas
- C 확장 컴파일이 없어 Render Python 3.13에서도 빌드가 매우 안정적
- Excel 저장은 openpyxl로 처리

## Render 설정
- Build: pip install --upgrade pip setuptools wheel && pip install -r requirements.txt
- Start: uvicorn app:app --host 0.0.0.0 --port $PORT
