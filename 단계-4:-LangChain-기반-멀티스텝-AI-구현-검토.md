## Langchain 사용 이유
- 본 서비스는 사용자의 생체 데이터와 섭취 습관을 기반으로 주간 카페인 리포트를 자동 생성하는 구조를 갖는다.
- 이 과정에서 외부 카페인과 수면과 건강의 연관관계에 관한 데이터와 결합된 응답 생성이 필요하며, 단순한 프롬프트 생성기로는 처리가 어렵다.
- LangChain은 이러한 RAG 기반의 멀티스텝 추론을 체계적으로 구현할 수 있는 프레임워크로,
사용자 데이터 → 문서 검색 → 프롬프트 구성 → 모델 호출의 흐름을 모듈화하여 높은 유지보수성과 확장성을 보장한다.
- 특히, 프롬프트 템플릿화와 리트리버/LLM 분리가 가능하여,
다양한 사용자 시나리오와 모델 전환에도 유연하게 대응할 수 있는 구조를 갖춘 것이 주요 이점이다.

###  LangChain 기반 리포트 생성 흐름도

| 단계 | 처리 내용 | 작동 방식 |
|------|-----------|-----------|
| **1. 사용자 입력 수집** | 유저의 평균 섭취량, 수면 질, 커피 섭취 시간 등의 데이터를 입력으로 받음 | 이 값들은 LangChain의 `PromptTemplate` 변수에 매핑됨 (`{avg_caffeine}`, `{sleep_quality}` 등) |
| **2. 프롬프트 템플릿 구성** | 사용자 정보를 포함한 리포트 생성용 템플릿 구성 | `PromptTemplate` 객체에 `.format()`을 통해 값이 바인딩되어 프롬프트로 변환됨 |
| **3. 문서 검색 (Retriever)** | 카페인과 건강에 관한 관련 문서를 벡터 DB(pgvector)에서 검색 | LangChain의 `.as_retriever()`를 통해 자동으로 유사 문서를 추출 |
| **4. 프롬프트 완성** | 검색된 문서(context)와 사용자 정보가 포함된 최종 프롬프트 구성 | `{context}` 자리에는 리트리버가 반환한 문서 텍스트가 삽입되어 LLM 입력이 준비됨 |
| **5. LLM 호출 및 응답 생성** | 완성된 프롬프트를 LLM(OpenChat 3.5 GPTQ)으로 전달해 리포트를 생성 | `RetrievalQAChain` 또는 `LLMChain`이 내부적으로 `llm.generate()` 수행 |
| **6. 결과 반환 및 저장** | 생성된 리포트를 유저 DB에 저장 | 추후에 클라이언트는 db를 통해 접근 |

### 체인 구성 요소 및 외부 리소스

| 분류 | 이름 | 역할 | 설명 |
|------|------|------|------|
| 도구 | PromptTemplate | 프롬프트 생성 | 사용자 입력과 context를 합쳐 문장 구성 |
| 도구 | Retriever (pgvector) | 문서 검색 | 사용자 입력과 유사한 벡터 문서를 검색 |
| 도구 | LLM (HuggingFacePipeline) | 응답 생성 | OpenChat 3.5 GPTQ 모델로 리포트 생성 |
| 도구 | LLMChain | 실행 체인 | PromptTemplate과 LLM을 묶어서 실행 |
| 도구 | RetrievalQAChain | 전체 흐름 통합 | 문서 검색 + 프롬프트 생성 + 응답을 묶음 |
| 외부 리소스 | chroma | 벡터 DB | 유사도 기반으로 문서 검색 수행 |
| 외부 리소스 (선택) | EFSA 문서 등 | 지식 소스 | 벡터화된 문서의 실제 출처 |


### 프롬프터 구성 일부 
```python
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain


template = """
당신은 카페인 건강 코치입니다. 아래 정보를 바탕으로 리포트를 작성해주세요.

[사용자 정보]
- 평균 섭취량: {avg_caffeine}mg
- 하루 권장 섭취량: {recommended_limit}mg
- 수면 질: {sleep_quality}
- 늦은 밤 섭취일 수: {late_night_days}
- 수면 전 100mg 초과일 수: {over_100mg_days}

[작성 조건]
- 문장 수 5개 이내, 반복 표현 금지, 마지막은 다음 주 조언 포함
리포트를 작성해주세요:
"""

prompt = PromptTemplate.from_template(template)

chain = LLMChain(llm=your_llm, prompt=prompt)

result = chain.run({
    "avg_caffeine": 170,
    "recommended_limit": 300,
    "sleep_quality": "bad",
    "late_night_days": 4,
    "over_100mg_days": 3
})

print(result)

```

### 추후 고려중인 멀티스텝 체이닝
- 트렌드 비교: 지난주의 유저 데이터를 llm 을 통해 요약 ->  이번주 데이터와 같이 프롬프트에 넣어서 유저의 행태 변화에 대해서 추적할수 있음 
- 리포트 품질 체크: 단일스텝으로 만들어진 리포트를 다시 프롬프트에 넣고 리포트 품질을 체크하는 llm을 사용해서 리포트의 품질을 더 균일화 할수 있음


### 랭그래프 흐름도 
![image](https://github.com/user-attachments/assets/890a1269-3134-4124-95a0-5192ba800ba3)
