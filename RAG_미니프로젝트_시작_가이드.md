# RAG 미니프로젝트 시작 가이드

## 결론

새 작업 폴더가 아래 경로라면:

```text
E:\2026-EST-Learn\Python\Pythod\mino_rag_project
```

추천 진행 순서는 다음입니다.

```text
폴더 세팅
→ 원본 데이터 준비
→ pandas DataFrame 생성
→ ChromaDB 로컬 저장
→ 검색 함수 만들기
→ Q&A Agent에 Tool 연결
→ agent_app 패키지 분리
→ Streamlit 실행
→ 서비스 문구와 데이터 다듬기
```

---

## 1. 새로운 작업 폴더에서 RAG 미니프로젝트 시작

먼저 PowerShell에서 작업 폴더로 이동합니다.

```powershell
cd E:\2026-EST-Learn\Python\Pythod\mino_rag_project
```

프로젝트 기본 구조는 아래처럼 잡는 것을 추천합니다.

```text
mino_rag_project/
├─ data/
│  └─ raw_documents.jsonl
├─ chroma_db/
├─ agent_app/
│  ├─ __init__.py
│  ├─ app.py
│  ├─ config.py
│  ├─ rag_store.py
│  └─ tools.py
├─ .env
├─ build_index.py
├─ test_search.py
└─ requirements.txt
```

---

## 2. 작업 폴더 기준 시작 세팅

### 2-1. 가상환경

이미 `py311`을 사용한다면 아래처럼 활성화합니다.

```powershell
conda activate py311
```

Conda 명령이 안 잡히면 직접 실행합니다.

```powershell
C:\Users\user\anaconda3\envs\py311\python.exe --version
```

### 2-2. 필수 패키지

최소 필수 패키지는 아래 정도입니다.

```text
openai
chromadb
sentence-transformers
pandas
python-dotenv
pydantic
streamlit
```

설치:

```powershell
python -m pip install openai chromadb sentence-transformers pandas python-dotenv pydantic streamlit
```

### 2-3. `.env` 파일

작업 폴더에 `.env` 파일을 만듭니다.

```env
OPENAI_API_KEY=sk-...
PROVIDER=openai
```

API 키는 코드에 직접 쓰지 말고 `.env`로 관리합니다.

---

## 3. 원본 데이터 포맷과 예시 데이터

처음에는 `JSONL` 포맷을 추천합니다.

이유:

1. 문서 1개를 한 줄로 관리하기 쉽습니다.
2. `title`, `category`, `text`, `source` 같은 메타데이터를 넣기 좋습니다.
3. 나중에 CSV나 DB로 바꾸기도 쉽습니다.

파일 위치:

```text
data/raw_documents.jsonl
```

예시 데이터:

```jsonl
{"id":"doc_001","title":"서비스 개요","category":"intro","source":"sample","text":"미노 RAG 서비스는 1인 개발자와 1인 사업자가 자신의 문서로 Q&A 챗봇을 만들 수 있도록 돕는 미니 프로젝트입니다."}
{"id":"doc_002","title":"주요 기능","category":"feature","source":"sample","text":"주요 기능은 문서 업로드, 문서 청킹, ChromaDB 저장, 의미 기반 검색, LLM 답변 생성, Streamlit 화면 제공입니다."}
{"id":"doc_003","title":"대상 사용자","category":"customer","source":"sample","text":"이 서비스는 강의 자료, 사업 FAQ, 제품 설명서, 블로그 글을 기반으로 질문 답변 시스템을 만들고 싶은 사람에게 적합합니다."}
{"id":"doc_004","title":"RAG 흐름","category":"rag","source":"sample","text":"RAG 파이프라인은 원본 문서 준비, 청킹, 임베딩, 벡터DB 저장, 질문 검색, LLM 답변 생성 순서로 구성됩니다."}
{"id":"doc_005","title":"ChromaDB 저장","category":"database","source":"sample","text":"ChromaDB는 PersistentClient를 사용하면 작업 폴더 안의 chroma_db 폴더에 데이터를 저장할 수 있습니다."}
{"id":"doc_006","title":"API 키 관리","category":"security","source":"sample","text":"OpenAI API 키는 코드에 직접 작성하지 않고 .env 파일이나 Streamlit secrets에 저장해야 합니다."}
{"id":"doc_007","title":"검색 품질","category":"quality","source":"sample","text":"검색 품질을 높이려면 문서를 너무 길게 저장하지 말고 제목, 카테고리, 본문을 명확히 나누는 것이 좋습니다."}
{"id":"doc_008","title":"Streamlit 화면","category":"ui","source":"sample","text":"Streamlit 앱에는 질문 입력창, 검색된 근거 문서 표시 영역, 최종 답변 출력 영역을 구성할 수 있습니다."}
{"id":"doc_009","title":"운영 주의점","category":"operation","source":"sample","text":"온라인 서비스로 운영하려면 API 키 보호, 서버 저장소 유지, 동시 사용자 처리, 비용 관리를 고려해야 합니다."}
{"id":"doc_010","title":"확장 방향","category":"roadmap","source":"sample","text":"추후에는 PDF 업로드, 관리자 화면, 사용자별 문서 분리, 외부 벡터DB 연동, 답변 출처 표시 기능으로 확장할 수 있습니다."}
```

---

## 4. pandas DataFrame 생성 예시

`raw_documents.jsonl`을 읽어서 DataFrame으로 만드는 예시입니다.

```python
import pandas as pd

DATA_PATH = "data/raw_documents.jsonl"

df = pd.read_json(DATA_PATH, lines=True)

print(df.shape)
print(df.head())
print(df.info())
```

필수 컬럼을 확인합니다.

```python
required_columns = {"id", "title", "category", "source", "text"}
missing = required_columns - set(df.columns)

if missing:
    raise ValueError(f"필수 컬럼이 없습니다: {missing}")

df["text"] = df["text"].fillna("").str.strip()
df = df[df["text"] != ""].reset_index(drop=True)

print(f"사용 가능한 문서 수: {len(df)}")
```

---

## 5. ChromaDB로 RAG DB 구축

메모리 저장이 아니라 작업 폴더 안에 직접 저장합니다.

저장 위치:

```text
chroma_db/
```

`build_index.py` 예시:

```python
import pandas as pd
import chromadb
from chromadb.utils import embedding_functions


DATA_PATH = "data/raw_documents.jsonl"
CHROMA_PATH = "./chroma_db"
COLLECTION_NAME = "mino_docs"


def chunk_text(text: str, chunk_size: int = 300, overlap: int = 50) -> list[str]:
    chunks = []
    start = 0

    while start < len(text):
        end = start + chunk_size
        chunk = text[start:end].strip()
        if chunk:
            chunks.append(chunk)
        start += chunk_size - overlap

    return chunks


df = pd.read_json(DATA_PATH, lines=True)
df["text"] = df["text"].fillna("").str.strip()
df = df[df["text"] != ""].reset_index(drop=True)

embedding_fn = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="jhgan/ko-sroberta-multitask"
)

chroma_client = chromadb.PersistentClient(path=CHROMA_PATH)

try:
    chroma_client.delete_collection(COLLECTION_NAME)
except Exception:
    pass

collection = chroma_client.create_collection(
    name=COLLECTION_NAME,
    embedding_function=embedding_fn,
    metadata={"hnsw:space": "cosine"}
)

documents = []
metadatas = []
ids = []

for _, row in df.iterrows():
    chunks = chunk_text(row["text"])

    for chunk_index, chunk in enumerate(chunks):
        documents.append(chunk)
        metadatas.append({
            "doc_id": row["id"],
            "title": row["title"],
            "category": row["category"],
            "source": row["source"],
        })
        ids.append(f"{row['id']}_chunk_{chunk_index}")

collection.add(
    documents=documents,
    metadatas=metadatas,
    ids=ids
)

print(f"저장 완료: {collection.count()}개 청크")
print(f"저장 위치: {CHROMA_PATH}")
```

실행:

```powershell
python build_index.py
```

실행 후 `chroma_db` 폴더가 생기면 정상입니다.

---

## 6. 검색 테스트와 검색 함수 만들기

먼저 단독 검색 테스트 파일을 만듭니다.

`test_search.py` 예시:

```python
import chromadb
from chromadb.utils import embedding_functions


CHROMA_PATH = "./chroma_db"
COLLECTION_NAME = "mino_docs"


embedding_fn = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="jhgan/ko-sroberta-multitask"
)

chroma_client = chromadb.PersistentClient(path=CHROMA_PATH)
collection = chroma_client.get_collection(
    name=COLLECTION_NAME,
    embedding_function=embedding_fn
)


def search_knowledge_base(query: str, n_results: int = 3) -> str:
    results = collection.query(
        query_texts=[query],
        n_results=n_results
    )

    docs = results["documents"][0]
    metas = results["metadatas"][0]
    distances = results["distances"][0]

    if not docs:
        return "관련 문서를 찾을 수 없습니다."

    lines = []
    for i, (doc, meta, distance) in enumerate(zip(docs, metas, distances), start=1):
        lines.append(
            f"[{i}] 제목: {meta['title']} / 거리: {distance:.3f}\n{doc}"
        )

    return "\n\n".join(lines)


if __name__ == "__main__":
    question = "RAG 서비스는 어떤 흐름으로 구성되나요?"
    print(search_knowledge_base(question, n_results=3))
```

실행:

```powershell
python test_search.py
```

확인할 것:

1. 관련 문서가 검색되는가?
2. `거리` 값이 함께 출력되는가?
3. `n_results=1`, `3`, `5`로 바꿨을 때 결과가 달라지는가?

---

## 7. Q&A Agent 완성: Agent에 Tool 연결

Agent는 검색 함수를 Tool처럼 호출하고, 검색 결과를 LLM 답변에 사용하게 만듭니다.

간단한 OpenAI 기반 예시:

```python
import os
import json
from dotenv import load_dotenv
from openai import OpenAI
from test_search import search_knowledge_base


load_dotenv()

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
MODEL = "gpt-4o-mini"


tools = [
    {
        "type": "function",
        "function": {
            "name": "search_knowledge_base",
            "description": "문서 DB에서 질문과 관련된 근거 문서를 검색합니다.",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string"},
                    "n_results": {"type": "integer", "default": 3}
                },
                "required": ["query"]
            }
        }
    }
]


def qa_agent(question: str) -> str:
    messages = [
        {
            "role": "system",
            "content": "문서 근거를 우선 사용해 답하세요. 근거가 부족하면 부족하다고 말하세요."
        },
        {"role": "user", "content": question}
    ]

    first = client.chat.completions.create(
        model=MODEL,
        messages=messages,
        tools=tools,
        temperature=0.2
    )

    message = first.choices[0].message

    if not message.tool_calls:
        return message.content or ""

    messages.append(message)

    for tool_call in message.tool_calls:
        if tool_call.function.name == "search_knowledge_base":
            args = json.loads(tool_call.function.arguments)
            result = search_knowledge_base(
                query=args["query"],
                n_results=args.get("n_results", 3)
            )

            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result
            })

    final = client.chat.completions.create(
        model=MODEL,
        messages=messages,
        temperature=0.2
    )

    return final.choices[0].message.content or ""
```

테스트:

```python
print(qa_agent("미노 RAG 서비스의 주요 기능은 뭐야?"))
```

---

## 8. `agent_app` 패키지로 분리하기

처음부터 파일을 나누면 유지보수가 편합니다.

### 8-1. `agent_app/config.py`

```python
import os
from dotenv import load_dotenv
from openai import OpenAI


load_dotenv()

MODEL = os.getenv("OPENAI_MODEL", "gpt-4o-mini")
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY", "")

client = OpenAI(api_key=OPENAI_API_KEY)
```

### 8-2. `agent_app/rag_store.py`

```python
import chromadb
from chromadb.utils import embedding_functions


CHROMA_PATH = "./chroma_db"
COLLECTION_NAME = "mino_docs"


embedding_fn = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="jhgan/ko-sroberta-multitask"
)


def get_collection():
    chroma_client = chromadb.PersistentClient(path=CHROMA_PATH)
    return chroma_client.get_collection(
        name=COLLECTION_NAME,
        embedding_function=embedding_fn
    )
```

### 8-3. `agent_app/tools.py`

```python
from agent_app.rag_store import get_collection


def search_knowledge_base(query: str, n_results: int = 3) -> str:
    collection = get_collection()
    results = collection.query(query_texts=[query], n_results=n_results)

    docs = results["documents"][0]
    metas = results["metadatas"][0]
    distances = results["distances"][0]

    if not docs:
        return "관련 문서를 찾을 수 없습니다."

    lines = []
    for i, (doc, meta, distance) in enumerate(zip(docs, metas, distances), start=1):
        lines.append(f"[{i}] {meta['title']} / 거리 {distance:.3f}\n{doc}")

    return "\n\n".join(lines)
```

### 8-4. `agent_app/app.py`

```python
import json
import streamlit as st
from agent_app.config import client, MODEL
from agent_app.tools import search_knowledge_base


st.set_page_config(page_title="미노 RAG Q&A", page_icon="🔎")
st.title("미노 RAG Q&A")
st.caption("내 문서를 기반으로 질문에 답하는 RAG 미니 프로젝트")


tools = [
    {
        "type": "function",
        "function": {
            "name": "search_knowledge_base",
            "description": "문서 DB에서 질문과 관련된 근거 문서를 검색합니다.",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string"},
                    "n_results": {"type": "integer", "default": 3}
                },
                "required": ["query"]
            }
        }
    }
]


def qa_agent(question: str) -> str:
    messages = [
        {"role": "system", "content": "문서 근거를 우선 사용해 한국어로 답하세요."},
        {"role": "user", "content": question},
    ]

    first = client.chat.completions.create(
        model=MODEL,
        messages=messages,
        tools=tools,
        temperature=0.2
    )

    message = first.choices[0].message

    if message.tool_calls:
        messages.append(message)

        for tool_call in message.tool_calls:
            args = json.loads(tool_call.function.arguments)
            result = search_knowledge_base(
                query=args["query"],
                n_results=args.get("n_results", 3)
            )
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result
            })

        final = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            temperature=0.2
        )
        return final.choices[0].message.content or ""

    return message.content or ""


question = st.text_input("질문을 입력하세요")

if question:
    with st.spinner("문서를 검색하고 답변을 생성하는 중..."):
        answer = qa_agent(question)
        st.write(answer)
```

### 8-5. `agent_app/__init__.py`

```python
"""Mino RAG Streamlit app package."""
```

---

## 9. Streamlit 실행 방법

작업 폴더로 이동합니다.

```powershell
cd E:\2026-EST-Learn\Python\Pythod\mino_rag_project
```

먼저 ChromaDB 인덱스를 만듭니다.

```powershell
python build_index.py
```

그 다음 Streamlit을 실행합니다.

```powershell
python -m streamlit run agent_app/app.py
```

브라우저에서 확인합니다.

```text
http://localhost:8501
```

---

## 10. 나만의 서비스로 다듬는 방법

### 10-1. 데이터 바꾸기

`data/raw_documents.jsonl`의 `text`를 내 서비스 자료로 바꿉니다.

예시 주제:

```text
내 강의 자료
내 사업 FAQ
내 제품 설명서
내 블로그 글
내 업무 매뉴얼
```

### 10-2. 화면 문구 바꾸기

`agent_app/app.py`에서 아래 부분을 바꿉니다.

```python
st.title("미노 RAG Q&A")
st.caption("내 문서를 기반으로 질문에 답하는 RAG 미니 프로젝트")
```

### 10-3. 답변 톤 바꾸기

시스템 메시지를 수정합니다.

```python
{"role": "system", "content": "문서 근거를 우선 사용해 초보자도 이해하기 쉽게 한국어로 답하세요."}
```

### 10-4. 검색 개수 조정

`n_results`를 조정합니다.

```python
n_results=3
```

기준:

```text
1 = 답변이 짧고 근거가 부족할 수 있음
3 = 보통 추천
5 = 근거는 많지만 산만해질 수 있음
```

---

## 11. 1~10단계 중 필요 없을 수 있는 처리

아래 단계는 상황에 따라 생략할 수 있습니다.

| 단계 | 생략 가능 여부 | 이유 |
|---|---:|---|
| pandas DataFrame 생성 | 부분 생략 가능 | 데이터가 아주 작으면 JSONL을 바로 읽어도 됩니다. |
| Agent Tool-calling | 생략 가능 | 단순 Q&A라면 검색 결과를 직접 프롬프트에 넣어도 됩니다. |
| `agent_app` 패키지 분리 | 학습 초반에는 생략 가능 | 한 파일 `app.py`로도 실행은 됩니다. |
| Streamlit | 생략 가능 | 노트북에서만 테스트할 거면 필요 없습니다. |
| 온라인 서비스 고려 | 초반에는 생략 가능 | 로컬 MVP에서는 배포 설계까지 바로 할 필요는 없습니다. |

다만 서비스 형태로 만들 계획이라면 `agent_app` 분리와 Streamlit 실행은 하는 편이 좋습니다.

---

## 12. 서비스 개발에 반드시 필요한 필수 단계만 정리

서비스로 최소 동작하려면 아래 단계는 꼭 필요합니다.

```text
1. 환경 준비
2. 원본 데이터 준비
3. ChromaDB 저장
4. 검색 함수 만들기
5. LLM 답변 함수 만들기
6. Streamlit 화면 만들기
7. 실행 테스트
```

필수 파일 기준으로 줄이면 아래와 같습니다.

```text
mino_rag_project/
├─ data/
│  └─ raw_documents.jsonl
├─ chroma_db/
├─ agent_app/
│  ├─ app.py
│  ├─ config.py
│  ├─ rag_store.py
│  └─ tools.py
├─ .env
└─ build_index.py
```

가장 짧은 필수 흐름:

```text
raw_documents.jsonl 작성
→ build_index.py 실행
→ ChromaDB에 저장
→ search_knowledge_base()로 검색 확인
→ qa_agent()로 답변 생성
→ streamlit run agent_app/app.py
```

최소 실행 명령:

```powershell
cd E:\2026-EST-Learn\Python\Pythod\mino_rag_project
python build_index.py
python -m streamlit run agent_app/app.py
```

이 단계까지 되면 "내 문서를 기반으로 질문에 답하는 로컬 RAG 서비스"의 최소 버전은 완성입니다.
