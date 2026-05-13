# CLAUDE.md

이 파일은 이 저장소에서 작업하는 Claude Code(claude.ai/code)에게 제공되는 안내 문서입니다.

---

## 프로젝트 개요

**영수증 지출 관리 앱 (Receipt Expense Tracker)** — 사용자가 영수증 이미지/PDF를 업로드하면 AI(Upstage Vision LLM)가 자동으로 내용을 추출·구조화하는 경량 웹 애플리케이션입니다.

현재 코드는 아직 작성되지 않은 상태입니다. 전체 기획 명세는 `PRD_영수증_지출관리앱.md`와 `프로그램개요서_영수증_지출관리앱_v2.md`를 참고하세요. `images/` 폴더에는 OCR 테스트용 샘플 영수증이 포함되어 있습니다.

---

## 예정 디렉토리 구조

```
receipt-tracker/
├── frontend/
│   ├── src/
│   │   ├── pages/          # Dashboard.jsx, UploadPage.jsx, ExpenseDetail.jsx
│   │   ├── components/     # DropZone, ParsePreview, ExpenseCard, SummaryCard,
│   │   │                   # FilterBar, Badge, Modal, Toast, Header, ProgressBar,
│   │   │                   # ReceiptImage, EditForm
│   │   └── api/axios.js    # Axios 인스턴스; baseURL은 VITE_API_BASE_URL 사용
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── main.py             # FastAPI 진입점; CORS 설정, 라우터 등록
│   ├── routers/            # upload.py, expenses.py, summary.py
│   ├── services/
│   │   ├── ocr_service.py        # LangChain + ChatUpstage 비전 체인
│   │   └── storage_service.py    # expenses.json 읽기/쓰기 헬퍼
│   ├── data/expenses.json
│   └── requirements.txt
├── vercel.json
└── .env
```

---

## 개발 명령어

> Python 런타임은 `uv`로 관리한다 (`uv` 설치: https://docs.astral.sh/uv/).
> 가상환경은 프로젝트 루트의 `venv/`에 위치하며, Python 3.12를 사용한다.

### 백엔드
```powershell
# 최초 환경 구성 (uv 사용)
uv venv --python 3.12 venv
uv pip install -r backend/requirements.txt --python .\venv\Scripts\python.exe

# 개발 서버 실행
.\venv\Scripts\python.exe -m uvicorn backend.main:app --reload
# → http://localhost:8000
# → http://localhost:8000/docs  (Swagger UI)
```

### 프론트엔드
```powershell
cd frontend
npm install
npm run dev       # → http://localhost:5173
npm run build     # 프로덕션 빌드
```

### 의존성 추가
```powershell
# 백엔드 패키지 추가
uv pip install <패키지명> --python .\venv\Scripts\python.exe
# requirements.txt 갱신
uv pip freeze --python .\venv\Scripts\python.exe > backend/requirements.txt
```

---

## 환경변수

| 변수명 | 위치 | 설명 |
|--------|------|------|
| `UPSTAGE_API_KEY` | `.env` / Vercel 환경변수 | Upstage API 인증 키 |
| `VITE_API_BASE_URL` | `.env` / Vercel 환경변수 | 백엔드 기본 URL; 기본값 `http://localhost:8000`; `.env.production`에서 `""`(빈값)으로 설정하면 Vercel 동일 도메인 상대 경로 사용 |
| `DATA_FILE_PATH` | 백엔드 자동 감지 | expenses.json 저장 경로; `VERCEL=1` 감지 시 자동으로 `/tmp/expenses.json` 사용 |

---

## 아키텍처

### 데이터 흐름
1. 사용자가 React 프론트엔드 `DropZone`에서 JPG/PNG/PDF 업로드
2. 프론트엔드가 `multipart/form-data`로 `POST /api/upload` 호출
3. 백엔드에서 파일 검증(형식: JPG/PNG/PDF, 크기: ≤10MB), PDF는 `pdf2image`로 이미지 변환
4. 이미지를 Base64로 인코딩하여 **LangChain 체인**(`ChatUpstage` + `PromptTemplate` + `JsonOutputParser`)을 통해 Upstage `document-digitization-vision` 모델에 전달
5. 구조화된 JSON이 프론트엔드 `ParsePreview` 컴포넌트에 반환되어 사용자가 확인·수정
6. 저장 시: `backend/data/expenses.json`에 append 저장되며, 동시에 `localStorage`에도 동기화 (Vercel 서버리스 파일시스템은 휘발성이므로 localStorage가 영속성 폴백으로 동작)

### 백엔드 레이어
- **`routers/`** — 얇은 HTTP 핸들러; 검증과 응답 형성만 담당
- **`services/ocr_service.py`** — 모든 LangChain/Upstage 로직; 라우터를 건드리지 않고 교체 가능
- **`services/storage_service.py`** — 단일 JSON 파일에 대한 `load_expenses()`, `save_expenses()`, `append_expense()` 함수

### 프론트엔드 라우팅
| 경로 | 페이지 | 역할 |
|------|--------|------|
| `/` | `Dashboard.jsx` | 지출 목록 + 합계 + 날짜 필터 |
| `/upload` | `UploadPage.jsx` | DropZone → OCR → ParsePreview |
| `/expense/:id` | `ExpenseDetail.jsx` | 지출 상세 조회/수정/삭제 |

---

## API 엔드포인트

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/api/upload` | 영수증 업로드; 파싱된 지출 JSON 반환 |
| GET | `/api/expenses` | 지출 목록 조회; `?from=YYYY-MM-DD&to=YYYY-MM-DD` |
| DELETE | `/api/expenses/{id}` | UUID로 삭제; 없으면 404 |
| PUT | `/api/expenses/{id}` | UUID로 부분 업데이트 |
| GET | `/api/summary` | 합계 및 카테고리별 통계; `?month=YYYY-MM` |

---

## 데이터 스키마 (expenses.json)

```json
{
  "id": "uuid-v4",
  "created_at": "ISO8601 UTC",
  "store_name": "string",
  "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM | null",
  "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{ "name": "", "quantity": 0, "unit_price": 0, "total_price": 0 }],
  "subtotal": 0,
  "discount": 0,
  "tax": 0,
  "total_amount": 0,
  "payment_method": "string | null",
  "raw_image_path": "uploads/filename"
}
```

---

## 주요 제약사항

- **Vercel 서버리스**: 모든 파일 I/O는 `/tmp/` 경로 사용; 일반 파일시스템은 컨테이너 재시작 시 초기화됨.
- **pdf2image**는 Poppler 설치 필요. Vercel(Amazon Linux 환경)에는 내장되어 있으나, Windows 로컬 환경에서는 별도 설치 필요.
- **LLM 프롬프트**: OCR 시스템 프롬프트는 모델이 JSON 객체만 반환하도록 명시해야 함 — 체인이 `JsonOutputParser`를 사용하므로 주변 텍스트가 포함되면 파싱 실패.
- **localStorage 동기화**: 저장 시 항상 `localStorage`에도 기록하고, API 응답 불가 시 폴백으로 읽어야 함. Vercel 서버리스 컨테이너 재시작으로 JSON 파일이 유실될 수 있음.
- **오류 처리 규칙**: 파일 검증 오류 → 400, OCR/LLM 실패 → 500; 프론트엔드는 5xx에 빨간 Toast + 재시도 버튼, 4xx에 노란 Toast 표시.
- **Toast 규칙**: `fixed bottom-4 right-4`, 3초 자동 소멸, 중복 발생 시 최신 메시지만 표시.

---

## 스타일 컨벤션

- **프레임워크**: TailwindCSS v3, 4px 기반 간격 시스템
- **주요 색상**: `indigo-600` (`#4F46E5`) — CTA 버튼에 사용
- **폰트**: Pretendard → Noto Sans KR → 시스템 sans-serif
- **카드**: `bg-white rounded-xl border border-gray-200 shadow-sm hover:shadow-md transition-shadow duration-200 p-4`
- **입력 필드**: `border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent`
- **커스텀 애니메이션** (`tailwind.config.js`): `slide-up` (Toast), `scale-in` (Modal), `fade-in` (페이지 전환)
- **반응형 그리드**: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4`

---

## 기술 스택 버전

```
# backend/requirements.txt
fastapi==0.111.0
uvicorn[standard]==0.29.0
python-multipart==0.0.9
langchain==0.3.25
langchain-core==0.3.63
langchain-upstage==0.3.0
pillow==10.3.0
pdf2image==1.17.0
python-dotenv==1.0.1
```

```
# frontend/package.json (주요 의존성)
react: ^18
vite: ^5
tailwindcss: ^3
axios: ^1
react-router-dom: ^6
```

### PRD 문서 동시에 업데이트
* Source Code가 변경되거나 라이브러리 버전이 변경되면 반드시 @PRD_영수증_지출관리앱.md 같이 업데이트 합니다.
* 기능 구현이 완료되면 @PRD_영수증_지출관리앱.md 문서에 있는 수락 기준과 완료 기준의 Check Box에 완료된 사항들도 모두 체크표시 하세요.