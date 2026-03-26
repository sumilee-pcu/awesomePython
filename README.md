# Awesome Python 한국어판

Python 프레임워크, 라이브러리, 도구, 학습 리소스를 정리한 한국어 가이드입니다.

이 저장소는 [vinta/awesome-python](https://github.com/vinta/awesome-python)을 바탕으로 만든 비공식 한국어판입니다.  
원문의 큐레이션 방향을 존중하되, 한국어 사용자가 빠르게 탐색할 수 있도록 카테고리와 설명을 한국어로 정리했습니다.

- 원문 저장소: [vinta/awesome-python](https://github.com/vinta/awesome-python)
- 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 참고: 프로젝트 이름과 링크는 원문 표기를 유지했습니다.

# 목차

## AI & ML

- [AI와 에이전트](#ai와-에이전트)
- [딥러닝](#딥러닝)
- [머신러닝](#머신러닝)
- [자연어 처리](#자연어-처리)
- [컴퓨터 비전](#컴퓨터-비전)

## 웹 개발

- [웹 프레임워크](#웹-프레임워크)
- [웹 API](#웹-api)
- [웹 서버](#웹-서버)
- [인증](#인증)
- [관리자 패널과 CMS](#관리자-패널과-cms)

## 데이터와 백엔드

- [HTTP 클라이언트](#http-클라이언트)
- [웹 스크래핑](#웹-스크래핑)
- [ORM과 데이터베이스](#orm과-데이터베이스)
- [캐싱과 직렬화](#캐싱과-직렬화)
- [데이터 분석과 시각화](#데이터-분석과-시각화)

## 개발자 도구

- [코드 분석](#코드-분석)
- [테스트](#테스트)
- [문서화](#문서화)
- [비동기와 병렬 처리](#비동기와-병렬-처리)
- [빌드와 배포](#빌드와-배포)

## 운영과 인터페이스

- [DevOps와 작업 큐](#devops와-작업-큐)
- [CLI 개발](#cli-개발)
- [GUI 개발](#gui-개발)
- [텍스트와 문서 처리](#텍스트와-문서-처리)
- [미디어 처리](#미디어-처리)

## 기타

- [Python 구현체와 툴체인](#python-구현체와-툴체인)
- [보안](#보안)
- [학습 리소스](#학습-리소스)

---

## AI와 에이전트

_AI 애플리케이션, LLM 연동, 에이전트 시스템 구축에 유용한 도구입니다._

- [autogen](https://github.com/microsoft/autogen) - 에이전트형 AI 애플리케이션을 구축하기 위한 프레임워크입니다.
- [crewai](https://github.com/crewAIInc/crewAI) - 역할 기반 AI 에이전트 협업을 오케스트레이션하는 프레임워크입니다.
- [dspy](https://github.com/stanfordnlp/dspy) - 프롬프트를 직접 다듬기보다 프로그램 구조로 언어 모델을 제어하게 돕습니다.
- [langchain](https://github.com/langchain-ai/langchain) - LLM 애플리케이션을 구성 요소 단위로 조합해 만들 수 있게 해줍니다.
- [pydantic-ai](https://github.com/pydantic/pydantic-ai) - 구조화된 스키마 기반의 생성형 AI 앱을 위한 Python 에이전트 프레임워크입니다.
- [instructor](https://github.com/567-labs/instructor) - LLM 출력에서 구조화된 데이터를 안정적으로 추출할 수 있게 해줍니다.
- [llama-index](https://github.com/run-llama/llama_index) - LLM 애플리케이션을 위한 데이터 연결 계층을 제공합니다.
- [mem0](https://github.com/mem0ai/mem0) - AI 에이전트를 위한 메모리 레이어를 제공합니다.
- [transformers](https://github.com/huggingface/transformers) - NLP, 비전, 오디오용 사전학습 트랜스포머 모델을 손쉽게 활용할 수 있게 합니다.
- [vllm](https://github.com/vllm-project/vllm) - 고성능 LLM 추론 및 서빙 엔진입니다.

## 딥러닝

_신경망과 모델 학습을 위한 핵심 프레임워크입니다._

- [jax](https://github.com/jax-ml/jax) - 자동 미분과 JIT 컴파일을 제공하는 고성능 수치 계산 라이브러리입니다.
- [keras](https://github.com/keras-team/keras) - JAX, TensorFlow, PyTorch 백엔드를 지원하는 고수준 딥러닝 라이브러리입니다.
- [pytorch](https://github.com/pytorch/pytorch) - 동적 신경망과 GPU 가속으로 널리 쓰이는 프레임워크입니다.
- [pytorch-lightning](https://github.com/Lightning-AI/pytorch-lightning) - PyTorch 학습 코드를 더 구조적으로 작성하게 해줍니다.
- [stable-baselines3](https://github.com/DLR-RM/stable-baselines3) - 강화학습 알고리즘의 PyTorch 구현체 모음입니다.
- [tensorflow](https://github.com/tensorflow/tensorflow) - Google이 만든 대표적인 딥러닝 프레임워크입니다.

## 머신러닝

_전통적인 머신러닝과 예측 모델링에 유용한 라이브러리입니다._

- [catboost](https://github.com/catboost/catboost) - 범주형 데이터 처리에 강한 그래디언트 부스팅 라이브러리입니다.
- [feature_engine](https://github.com/feature-engine/feature_engine) - sklearn 호환 특성 엔지니어링 도구 모음입니다.
- [h2o](https://github.com/h2oai/h2o-3) - 확장 가능한 오픈소스 머신러닝 플랫폼입니다.
- [lightgbm](https://github.com/lightgbm-org/LightGBM) - 속도와 성능에 강한 그래디언트 부스팅 프레임워크입니다.
- [mindsdb](https://github.com/mindsdb/mindsdb) - 데이터베이스 위에서 ML 모델을 쉽게 운영하게 해줍니다.
- [pgmpy](https://github.com/pgmpy/pgmpy) - 확률 그래프 모델과 베이지안 네트워크를 위한 라이브러리입니다.
- [scikit-learn](https://github.com/scikit-learn/scikit-learn) - 가장 대표적인 Python 머신러닝 라이브러리입니다.
- [spark.ml](https://github.com/apache/spark) - 분산 환경에서 동작하는 Apache Spark의 머신러닝 라이브러리입니다.
- [xgboost](https://github.com/dmlc/xgboost) - 성능과 확장성으로 널리 쓰이는 부스팅 라이브러리입니다.

## 자연어 처리

_사람의 언어를 분석하고 처리하는 데 쓰이는 라이브러리입니다._

- [gensim](https://github.com/piskvorky/gensim) - 토픽 모델링과 벡터 표현 작업에 유용합니다.
- [nltk](https://github.com/nltk/nltk) - 자연어 처리 입문과 전통적 NLP 작업에 널리 쓰입니다.
- [spacy](https://github.com/explosion/spaCy) - 실제 서비스 환경에 적합한 산업용 NLP 라이브러리입니다.
- [stanza](https://github.com/stanfordnlp/stanza) - 다양한 언어를 지원하는 Stanford NLP Group의 라이브러리입니다.
- [funnlp](https://github.com/fighting41love/funNLP) - 중국어 NLP용 도구와 데이터셋을 모아둔 저장소입니다.
- [jieba](https://github.com/fxsjy/jieba) - 중국어 형태소 분할에 널리 쓰이는 라이브러리입니다.

## 컴퓨터 비전

_이미지 인식과 시각 정보 처리를 위한 라이브러리입니다._

- [easyocr](https://github.com/JaidedAI/EasyOCR) - 다양한 언어를 지원하는 즉시 사용 가능한 OCR 도구입니다.
- [kornia](https://github.com/kornia/kornia/) - PyTorch 기반 컴퓨터 비전 및 기하 처리 라이브러리입니다.
- [opencv](https://github.com/opencv/opencv-python) - 가장 널리 쓰이는 오픈소스 컴퓨터 비전 라이브러리입니다.
- [pytesseract](https://github.com/madmaze/pytesseract) - Tesseract OCR의 Python 래퍼입니다.

## 웹 프레임워크

_웹 애플리케이션 구축을 위한 대표 프레임워크입니다._

- [bottle](https://github.com/bottlepy/bottle) - 의존성이 거의 없는 단일 파일 기반 마이크로 프레임워크입니다.
- [django](https://github.com/django/django) - Python 웹 개발의 표준에 가까운 풀스택 프레임워크입니다.
- [flask](https://github.com/pallets/flask) - 단순하고 유연한 마이크로 프레임워크입니다.
- [pyramid](https://github.com/Pylons/pyramid) - 작고 빠르며 현실적인 구성을 지향하는 웹 프레임워크입니다.
- [fasthtml](https://github.com/AnswerDotAI/fasthtml) - HTML 앱을 빠르게 구성하는 데 초점을 둡니다.
- [masonite](https://github.com/MasoniteFramework/masonite) - 현대적인 개발자 경험을 지향하는 웹 프레임워크입니다.
- [litestar](https://github.com/litestar-org/litestar) - 프로덕션 환경을 고려한 ASGI 프레임워크입니다.
- [microdot](https://github.com/miguelgrinberg/microdot) - 매우 작은 웹 프레임워크로 MicroPython까지 고려합니다.
- [reflex](https://github.com/reflex-dev/reflex) - Python만으로 반응형 풀스택 웹 앱을 만들 수 있게 해줍니다.
- [robyn](https://github.com/sparckles/Robyn) - Rust 런타임을 활용한 고성능 비동기 웹 프레임워크입니다.
- [starlette](https://github.com/Kludex/starlette) - 고성능 비동기 서비스 구축용 경량 ASGI 프레임워크입니다.
- [tornado](https://github.com/tornadoweb/tornado) - 웹 프레임워크이자 비동기 네트워킹 라이브러리입니다.

## 웹 API

_REST API와 GraphQL API를 만들 때 자주 쓰이는 도구입니다._

- [django-ninja](https://github.com/vitalik/django-ninja) - 타입 힌트 기반의 빠른 Django API 프레임워크입니다.
- [django-rest-framework](https://github.com/encode/django-rest-framework) - Django에서 API를 구축할 때 가장 널리 쓰이는 툴킷입니다.
- [strawberry-django](https://github.com/strawberry-graphql/strawberry-django) - Django용 Strawberry GraphQL 통합입니다.
- [apiflask](https://github.com/apiflask/apiflask) - Flask 기반 경량 API 프레임워크입니다.
- [connexion](https://github.com/spec-first/connexion) - OpenAPI 명세 기반의 스펙 우선 프레임워크입니다.
- [falcon](https://github.com/falconry/falcon) - 고성능 API와 백엔드 서비스 구축용 프레임워크입니다.
- [fastapi](https://github.com/fastapi/fastapi) - 타입 힌트와 문서 자동 생성으로 인기 높은 API 프레임워크입니다.
- [sanic](https://github.com/sanic-org/sanic) - 빠른 실행에 초점을 둔 비동기 웹 프레임워크입니다.
- [strawberry](https://github.com/strawberry-graphql/strawberry) - 타입 어노테이션 중심의 GraphQL 라이브러리입니다.
- [webargs](https://github.com/marshmallow-code/webargs) - 요청 인자 파싱을 쉽게 해줍니다.

## 웹 서버

_ASGI, WSGI, RPC 서버 관련 도구입니다._

- [daphne](https://github.com/django/daphne) - ASGI와 WebSocket용 프로토콜 서버입니다.
- [granian](https://github.com/emmett-framework/granian) - Rust 기반의 고성능 Python HTTP 서버입니다.
- [hypercorn](https://github.com/pgjones/hypercorn) - ASGI와 WSGI를 모두 지원하는 서버입니다.
- [uvicorn](https://github.com/Kludex/uvicorn) - 매우 널리 쓰이는 ASGI 서버입니다.
- [gunicorn](https://github.com/benoitc/gunicorn) - 전통적인 Python WSGI 서버입니다.
- [uwsgi](https://github.com/unbit/uwsgi) - 호스팅 환경에서 오랫동안 쓰여 온 서버 스택입니다.
- [waitress](https://github.com/Pylons/waitress) - 멀티스레드 기반 WSGI 서버입니다.
- [grpcio](https://github.com/grpc/grpc) - Google의 HTTP/2 기반 RPC 프레임워크입니다.
- [rpyc](https://github.com/tomerfiliba-org/rpyc) - Python용 원격 프로시저 호출 라이브러리입니다.

## 인증

_OAuth, JWT, 권한 처리를 위한 라이브러리입니다._

- [authlib](https://github.com/authlib/authlib) - OAuth와 JOSE 관련 구현을 제공합니다.
- [django-allauth](https://github.com/pennersr/django-allauth) - Django 인증 통합 라이브러리입니다.
- [django-oauth-toolkit](https://github.com/django-oauth/django-oauth-toolkit) - Django용 OAuth 2 기능 모음입니다.
- [oauthlib](https://github.com/oauthlib/oauthlib) - OAuth 요청 서명 로직 구현체입니다.
- [pyjwt](https://github.com/jpadilla/pyjwt) - Python용 JWT 구현입니다.
- [django-guardian](https://github.com/django-guardian/django-guardian) - 객체 단위 권한 처리를 지원합니다.
- [django-rules](https://github.com/dfunckt/django-rules) - 데이터베이스 의존 없이 권한 규칙을 구성할 수 있습니다.

## 관리자 패널과 CMS

_운영 화면과 콘텐츠 관리 시스템 관련 도구입니다._

- [ajenti](https://github.com/ajenti/ajenti) - 서버 관리용 웹 패널입니다.
- [django-grappelli](https://github.com/sehmaschine/django-grappelli) - Django Admin의 UI를 개선합니다.
- [django-unfold](https://github.com/unfoldadmin/django-unfold) - 현대적인 Django Admin UI를 제공합니다.
- [flask-admin](https://github.com/pallets-eco/flask-admin) - Flask용 관리자 인터페이스 프레임워크입니다.
- [flower](https://github.com/mher/flower) - Celery 운영 모니터링 도구입니다.
- [func-to-web](https://github.com/offerrall/FuncToWeb) - Python 함수에서 바로 웹 UI를 생성합니다.
- [django-cms](https://github.com/django-cms/django-cms) - Django 기반 엔터프라이즈 CMS입니다.
- [indico](https://github.com/indico/indico) - 이벤트 관리 시스템입니다.
- [wagtail](https://github.com/wagtail/wagtail) - Django 기반의 강력한 CMS입니다.

## HTTP 클라이언트

_HTTP 통신을 다루기 위한 기본 라이브러리입니다._

- [aiohttp](https://github.com/aio-libs/aiohttp) - 비동기 HTTP 클라이언트/서버 프레임워크입니다.
- [furl](https://github.com/gruns/furl) - URL 조작을 편하게 해줍니다.
- [httpx](https://github.com/encode/httpx) - 현대적인 Python HTTP 클라이언트입니다.
- [requests](https://github.com/psf/requests) - 가장 널리 쓰이는 HTTP 요청 라이브러리입니다.
- [urllib3](https://github.com/urllib3/urllib3) - 연결 풀링과 재시도 전략을 지원하는 저수준 HTTP 라이브러리입니다.

## 웹 스크래핑

_웹 페이지 수집, 추출, 브라우저 자동화에 유용한 도구입니다._

- [browser-use](https://github.com/browser-use/browser-use) - AI 에이전트가 웹사이트를 활용할 수 있게 브라우저 자동화를 제공합니다.
- [crawl4ai](https://github.com/unclecode/crawl4ai) - LLM 친화적인 구조화 웹 크롤러입니다.
- [mechanicalsoup](https://github.com/MechanicalSoup/MechanicalSoup) - 단순한 웹 상호작용 자동화 라이브러리입니다.
- [scrapy](https://github.com/scrapy/scrapy) - 웹 크롤링과 스크래핑의 대표 프레임워크입니다.
- [feedparser](https://github.com/kurtmckee/feedparser) - RSS/Atom 피드 파서입니다.
- [html2text](https://github.com/Alir3z4/html2text) - HTML을 Markdown 텍스트로 변환합니다.
- [trafilatura](https://github.com/adbar/trafilatura) - 웹 본문 추출과 수집에 강한 라이브러리입니다.
- [playwright](https://github.com/microsoft/playwright-python) - 신뢰성 높은 브라우저 자동화 라이브러리입니다.
- [selenium](https://github.com/SeleniumHQ/selenium) - 웹 테스트와 자동화에 널리 쓰이는 표준 도구입니다.

## ORM과 데이터베이스

_데이터 모델링, 쿼리 작성, 데이터베이스 연결에 필요한 도구입니다._

- [mongoengine](https://github.com/MongoEngine/mongoengine) - MongoDB용 문서 객체 매퍼입니다.
- [ormar](https://github.com/collerek/ormar) - async 지원과 Pydantic 연동을 갖춘 ORM입니다.
- [peewee](https://github.com/coleifer/peewee) - 작고 표현력이 좋은 ORM입니다.
- [piccolo](https://github.com/piccolo-orm/piccolo) - async 우선 ORM과 쿼리 빌더입니다.
- [pony](https://github.com/ponyorm/pony/) - Python 표현식을 SQL로 변환해 주는 ORM입니다.
- [sqlalchemy](https://github.com/sqlalchemy/sqlalchemy) - Python의 대표적인 SQL 툴킷이자 ORM입니다.
- [tortoise-orm](https://github.com/tortoise/tortoise-orm) - asyncio 친화적인 ORM입니다.
- [asyncpg](https://github.com/MagicStack/asyncpg) - PostgreSQL용 고성능 비동기 드라이버입니다.
- [psycopg](https://github.com/psycopg/psycopg) - PostgreSQL의 사실상 표준 Python 드라이버입니다.
- [pymssql](https://github.com/pymssql/pymssql) - Microsoft SQL Server용 드라이버입니다.
- [pymongo](https://github.com/mongodb/mongo-python-driver) - MongoDB 공식 Python 드라이버입니다.
- [redis-py](https://github.com/redis/redis-py) - Redis용 Python 클라이언트입니다.
- [sqlite3](https://docs.python.org/3/library/sqlite3.html) - Python 표준 라이브러리의 SQLite 인터페이스입니다.
- [tinydb](https://github.com/msiemens/tinydb) - 간단한 문서 지향 경량 데이터베이스입니다.

## 캐싱과 직렬화

_캐시, 데이터 검증, 직렬화에 자주 쓰이는 도구입니다._

- [beaker](https://github.com/bbangert/beaker) - 세션 및 캐시 라이브러리입니다.
- [diskcache](https://github.com/grantjenks/python-diskcache) - 빠른 디스크 기반 캐시 라이브러리입니다.
- [dogpile.cache](https://github.com/sqlalchemy/dogpile.cache) - dogpile 락 기반 캐시 라이브러리입니다.
- [marshmallow](https://github.com/marshmallow-code/marshmallow) - 객체 직렬화/역직렬화 도구입니다.
- [orjson](https://github.com/ijl/orjson) - 빠른 JSON 라이브러리입니다.
- [pickle](https://docs.python.org/3/library/pickle.html) - Python 표준 직렬화 도구입니다.
- [pydantic](https://github.com/pydantic/pydantic) - 타입 힌트 기반 데이터 검증 및 설정 관리 도구입니다.

## 데이터 분석과 시각화

_데이터 처리, 검증, 그래프 시각화에 널리 쓰이는 라이브러리입니다._

- [aws-sdk-pandas](https://github.com/aws/aws-sdk-pandas) - pandas와 AWS 서비스를 연결해 주는 라이브러리입니다.
- [numpy](https://github.com/numpy/numpy) - 과학 계산의 핵심 배열 라이브러리입니다.
- [pandas](https://github.com/pandas-dev/pandas) - 데이터 분석의 표준에 가까운 라이브러리입니다.
- [polars](https://github.com/pola-rs/polars) - 성능 중심의 현대적 DataFrame 라이브러리입니다.
- [pyspark](https://github.com/apache/spark/tree/master/python) - Apache Spark의 Python API입니다.
- [cerberus](https://github.com/pyeve/cerberus) - 경량 데이터 검증 라이브러리입니다.
- [great-expectations](https://github.com/great-expectations/great_expectations) - 데이터 파이프라인 테스트와 문서화 도구입니다.
- [pandera](https://github.com/unionai-oss/pandera) - pandas DataFrame 검증에 특화된 라이브러리입니다.
- [altair](https://github.com/vega/altair) - 선언적 통계 시각화 라이브러리입니다.
- [bokeh](https://github.com/bokeh/bokeh) - 브라우저 기반 대화형 시각화 라이브러리입니다.
- [matplotlib](https://github.com/matplotlib/matplotlib) - Python 2D 시각화의 기본 도구입니다.
- [plotly](https://github.com/plotly/plotly.py) - 인터랙티브 그래프와 대시보드 도구입니다.
- [seaborn](https://github.com/mwaskom/seaborn) - 통계 시각화를 쉽게 해주는 라이브러리입니다.

## 코드 분석

_정적 분석, 타입 검사, 코드 포맷팅을 위한 도구입니다._

- [black](https://github.com/psf/black) - 타협하지 않는 Python 코드 포매터입니다.
- [mypy](https://github.com/python/mypy) - Python 정적 타입 체커입니다.
- [pyright](https://github.com/microsoft/pyright) - 속도가 빠른 타입 체커입니다.
- [ruff](https://github.com/astral-sh/ruff) - 매우 빠른 린터이자 포매터입니다.
- [wemake-python-styleguide](https://github.com/wemake-services/wemake-python-styleguide) - 엄격한 Python 스타일 가이드입니다.
- [yapf](https://github.com/google/yapf) - Google 스타일 기반 포매터입니다.

## 테스트

_테스트 자동화와 품질 검증 도구입니다._

- [coverage](https://github.com/nedbat/coveragepy) - 코드 커버리지를 측정합니다.
- [doctest](https://docs.python.org/3/library/doctest.html) - 문서 내 예제를 테스트합니다.
- [factory-boy](https://github.com/FactoryBoy/factory_boy) - 테스트용 객체 생성 도구입니다.
- [hypothesis](https://github.com/HypothesisWorks/hypothesis) - 속성 기반 테스트 프레임워크입니다.
- [nox](https://github.com/wntrblm/nox) - Python 자동화 세션 도구입니다.
- [pytest](https://github.com/pytest-dev/pytest) - 가장 널리 쓰이는 Python 테스트 프레임워크입니다.
- [tox](https://github.com/tox-dev/tox) - 여러 환경에서 테스트를 자동화합니다.

## 문서화

_프로젝트 문서 작성과 API 문서 생성에 유용한 도구입니다._

- [mkdocs](https://github.com/mkdocs/mkdocs) - 빠르고 단순한 프로젝트 문서 사이트 생성기입니다.
- [pdoc](https://github.com/pdoc3/pdoc) - API 문서를 자동 생성합니다.
- [sphinx](https://github.com/sphinx-doc/sphinx) - Python 문서 생태계의 사실상 표준입니다.

## 비동기와 병렬 처리

_비동기 I/O, 동시성, 병렬 처리에 쓰이는 핵심 라이브러리입니다._

- [anyio](https://github.com/agronholm/anyio) - asyncio와 trio 위에서 동작하는 고수준 비동기 프레임워크입니다.
- [asyncio](https://docs.python.org/3/library/asyncio.html) - Python 표준 비동기 I/O 프레임워크입니다.
- [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html) - 비동기 실행을 위한 고수준 인터페이스입니다.
- [gevent](https://github.com/gevent/gevent) - greenlet 기반 네트워킹 라이브러리입니다.
- [multiprocessing](https://docs.python.org/3/library/multiprocessing.html) - 프로세스 기반 병렬 처리 도구입니다.
- [trio](https://github.com/python-trio/trio) - 구조화된 비동기 프로그래밍에 강점이 있습니다.
- [twisted](https://github.com/twisted/twisted) - 이벤트 기반 네트워킹 엔진입니다.
- [uvloop](https://github.com/MagicStack/uvloop) - 매우 빠른 asyncio 이벤트 루프입니다.

## 빌드와 배포

_패키징, 빌드, 실행 파일 배포에 유용한 도구입니다._

- [build](https://github.com/pypa/build) - Python 패키지 빌드 도구입니다.
- [invoke](https://github.com/pyinvoke/invoke) - Python으로 태스크 자동화를 구성합니다.
- [pdm](https://github.com/pdm-project/pdm) - 현대적인 패키지/프로젝트 관리자입니다.
- [pyenv](https://github.com/pyenv/pyenv) - Python 버전 관리 도구입니다.
- [pyenv-win](https://github.com/pyenv-win/pyenv-win) - Windows용 pyenv입니다.
- [uv](https://github.com/astral-sh/uv) - 매우 빠른 Python 버전 및 패키지 관리자입니다.
- [virtualenv](https://github.com/pypa/virtualenv) - 가상환경 생성 도구입니다.
- [conda](https://github.com/conda/conda/) - 크로스플랫폼 패키지 관리자입니다.
- [pip](https://github.com/pypa/pip) - Python 기본 패키지 설치 도구입니다.
- [pipx](https://github.com/pypa/pipx) - CLI 중심 Python 앱을 격리 설치합니다.
- [poetry](https://github.com/python-poetry/poetry) - 의존성 관리와 패키징을 통합합니다.
- [bandersnatch](https://github.com/pypa/bandersnatch/) - PyPI 미러링 도구입니다.
- [devpi](https://github.com/devpi/devpi) - 내부 PyPI 서버와 릴리스 도구를 제공합니다.
- [warehouse](https://github.com/pypa/warehouse) - PyPI의 차세대 구현입니다.
- [cx-Freeze](https://github.com/marcelotduarte/cx_Freeze) - Python 프로그램을 독립 실행 파일로 만듭니다.
- [Nuitka](https://github.com/Nuitka/Nuitka) - Python 프로그램을 컴파일해 배포할 수 있게 합니다.
- [pyarmor](https://github.com/dashingsoft/pyarmor) - Python 코드 난독화 도구입니다.
- [pyinstaller](https://github.com/pyinstaller/pyinstaller) - Python 프로그램을 패키징해 실행 파일로 만듭니다.
- [shiv](https://github.com/linkedin/shiv) - 자기완결형 zipapp 빌드 도구입니다.

## DevOps와 작업 큐

_운영 자동화, 분산 처리, 백그라운드 작업에 유용한 도구입니다._

- [ansible](https://github.com/ansible/ansible) - 에이전트리스 IT 자동화 플랫폼입니다.
- [cloudinit](https://github.com/canonical/cloud-init) - 클라우드 인스턴스 초기화 도구입니다.
- [docker](https://github.com/docker/docker-py) - Docker Python SDK입니다.
- [fabric](https://github.com/fabric/fabric) - 원격 실행과 배포 자동화 라이브러리입니다.
- [honcho](https://github.com/nickstenning/honcho) - Procfile 기반 프로세스 관리 도구입니다.
- [dask](https://github.com/dask/dask) - 병렬 분석 컴퓨팅 라이브러리입니다.
- [ray](https://github.com/ray-project/ray) - 확장 가능한 Python/AI 실행 프레임워크입니다.
- [celery](https://github.com/celery/celery) - 대표적인 분산 작업 큐입니다.
- [dramatiq](https://github.com/Bogdanp/dramatiq) - 빠르고 신뢰성 있는 작업 처리 라이브러리입니다.
- [huey](https://github.com/coleifer/huey) - 작고 단순한 작업 큐입니다.
- [rq](https://github.com/rq/rq) - Redis 기반의 간단한 작업 큐입니다.
- [apscheduler](https://github.com/agronholm/apscheduler) - 고급 작업 스케줄러입니다.
- [schedule](https://github.com/dbader/schedule) - 사람이 읽기 쉬운 구문의 스케줄러입니다.
- [loguru](https://github.com/Delgan/loguru) - 사용성이 뛰어난 로깅 라이브러리입니다.
- [logging](https://docs.python.org/3/library/logging.html) - Python 표준 로깅 시스템입니다.
- [structlog](https://github.com/hynek/structlog) - 구조화된 로그를 쉽게 다루게 해줍니다.

## CLI 개발

_명령줄 애플리케이션과 터미널 UI를 만들 때 유용한 도구입니다._

- [argparse](https://docs.python.org/3/library/argparse.html) - Python 표준 명령줄 인자 파서입니다.
- [asciimatics](https://github.com/peterbrittain/asciimatics) - 텍스트 기반 UI와 애니메이션 라이브러리입니다.
- [cement](https://github.com/datafolklabs/cement) - CLI 애플리케이션 프레임워크입니다.
- [click](https://github.com/pallets/click) - Python CLI 개발의 대표 라이브러리입니다.
- [cliff](https://github.com/openstack/cliff) - 명령 확장형 CLI 프레임워크입니다.
- [fire](https://github.com/google/python-fire) - Python 객체에서 CLI를 자동 생성합니다.
- [prompt-toolkit](https://github.com/prompt-toolkit/python-prompt-toolkit) - 고급 대화형 CLI 앱용 라이브러리입니다.
- [rich](https://github.com/Textualize/rich) - 터미널 포맷팅과 리치 텍스트 출력에 강합니다.
- [textual](https://github.com/Textualize/textual) - 현대적인 터미널 UI 프레임워크입니다.
- [typer](https://github.com/fastapi/typer) - 타입 힌트 기반 CLI 프레임워크입니다.

## GUI 개발

_데스크톱 또는 데이터 앱 UI를 만들 때 유용한 라이브러리입니다._

- [customtkinter](https://github.com/TomSchimansky/CustomTkinter) - tkinter 기반 현대적 UI 라이브러리입니다.
- [eel](https://github.com/python-eel/Eel) - Python과 웹 기술로 데스크톱 앱을 만듭니다.
- [flet](https://github.com/flet-dev/flet) - Flutter 기반 멀티플랫폼 앱 프레임워크입니다.
- [kivy](https://github.com/kivy/kivy) - 멀티터치 친화적 UI 라이브러리입니다.
- [pyqt](https://www.riverbankcomputing.com/software/pyqt/intro) - Qt용 Python 바인딩입니다.
- [pyside](https://wiki.qt.io/Qt_for_Python) - Qt for Python 공식 프로젝트입니다.
- [streamlit](https://github.com/streamlit/streamlit) - Python 스크립트를 데이터 앱으로 빠르게 전환합니다.
- [tkinter](https://docs.python.org/3/library/tkinter.html) - Python 표준 GUI 툴킷입니다.
- [ttkbootstrap](https://github.com/israel-dryer/ttkbootstrap) - tkinter/ttk의 현대적 테마 확장입니다.
- [wxpython](https://github.com/wxWidgets/Phoenix) - wxWidgets 기반 GUI 라이브러리입니다.

## 텍스트와 문서 처리

_텍스트 파싱, HTML/XML 처리, 오피스/PDF/Markdown 작업에 유용한 도구입니다._

- [babel](https://github.com/python-babel/babel) - 국제화와 지역화 처리를 돕습니다.
- [chardet](https://github.com/chardet/chardet) - 문자 인코딩 탐지 라이브러리입니다.
- [ftfy](https://github.com/rspeer/python-ftfy) - 깨진 유니코드 문자열을 복구합니다.
- [pygments](https://github.com/pygments/pygments) - 구문 강조 라이브러리입니다.
- [pyparsing](https://github.com/pyparsing/pyparsing) - 파서 생성 프레임워크입니다.
- [beautifulsoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) - HTML/XML 파싱의 대표 도구입니다.
- [lxml](https://github.com/lxml/lxml) - 빠르고 강력한 HTML/XML 처리 라이브러리입니다.
- [pyquery](https://github.com/gawel/pyquery) - jQuery 스타일 HTML 조작 라이브러리입니다.
- [xmltodict](https://github.com/martinblech/xmltodict) - XML을 딕셔너리처럼 다룰 수 있습니다.
- [docling](https://github.com/docling-project/docling) - 문서를 구조화된 데이터로 변환합니다.
- [openpyxl](https://openpyxl.readthedocs.io/en/stable/) - Excel 파일 읽기/쓰기 라이브러리입니다.
- [python-docx](https://github.com/python-openxml/python-docx) - Word 문서를 읽고 수정합니다.
- [python-pptx](https://github.com/scanny/python-pptx) - PowerPoint 문서를 생성하고 수정합니다.
- [pypdf](https://github.com/py-pdf/pypdf) - PDF 분할, 병합, 변환 도구입니다.
- [reportlab](https://www.reportlab.com/opensource/) - PDF 문서 생성 도구입니다.
- [weasyprint](https://github.com/Kozea/WeasyPrint) - HTML/CSS를 PDF로 렌더링합니다.
- [markdown-it-py](https://github.com/executablebooks/markdown-it-py) - CommonMark 호환 Markdown 파서입니다.
- [markdown](https://github.com/waylan/Python-Markdown) - Python Markdown 구현입니다.
- [mistune](https://github.com/lepture/mistune) - 빠른 Markdown 파서입니다.
- [pyyaml](https://github.com/yaml/pyyaml) - YAML 처리 라이브러리입니다.

## 미디어 처리

_이미지, 오디오, 비디오, 게임 개발 관련 라이브러리입니다._

- [pillow](https://github.com/python-pillow/Pillow) - Python 이미지 처리의 표준 라이브러리입니다.
- [python-qrcode](https://github.com/lincolnloop/python-qrcode) - QR 코드 생성 라이브러리입니다.
- [pyvips](https://github.com/libvips/pyvips) - 저메모리 고성능 이미지 처리 라이브러리입니다.
- [scikit-image](https://github.com/scikit-image/scikit-image) - 과학용 이미지 처리 라이브러리입니다.
- [thumbor](https://github.com/thumbor/thumbor) - 이미지 처리 서비스 플랫폼입니다.
- [gtts](https://github.com/pndurette/gTTS) - 텍스트를 음성으로 변환합니다.
- [librosa](https://github.com/librosa/librosa) - 오디오 분석 라이브러리입니다.
- [pydub](https://github.com/jiaaro/pydub) - 오디오 조작을 쉽게 해줍니다.
- [moviepy](https://github.com/Zulko/moviepy) - 스크립트 기반 영상 편집 도구입니다.
- [vidgear](https://github.com/abhiTronix/vidgear) - 비디오 처리 프레임워크입니다.
- [arcade](https://github.com/pythonarcade/arcade) - 현대적 Python 게임 프레임워크입니다.
- [panda3d](https://github.com/panda3d/panda3d) - 3D 게임 엔진입니다.
- [pygame](https://github.com/pygame/pygame) - 게임 개발에 널리 쓰이는 Python 라이브러리 모음입니다.
- [pyopengl](https://github.com/mcfletch/pyopengl) - OpenGL 바인딩입니다.
- [renpy](https://github.com/renpy/renpy) - 비주얼 노벨 엔진입니다.

## Python 구현체와 툴체인

_언어 구현체, 내장 확장, 함수형/시간 관련 유틸리티입니다._

- [cpython](https://github.com/python/cpython) - 가장 널리 쓰이는 기본 Python 구현체입니다.
- [cython](https://github.com/cython/cython) - Python 코드를 최적화 가능한 확장 코드로 변환합니다.
- [ironpython](https://github.com/IronLanguages/ironpython3) - .NET 생태계와 친화적인 Python 구현체입니다.
- [micropython](https://github.com/micropython/micropython) - 임베디드 환경용 경량 Python 구현체입니다.
- [pypy](https://github.com/pypy/pypy) - 빠른 실행 속도를 목표로 하는 구현체입니다.
- [attrs](https://github.com/python-attrs/attrs) - 클래스 보일러플레이트를 크게 줄여 줍니다.
- [bidict](https://github.com/jab/bidict) - 양방향 딕셔너리 자료구조입니다.
- [box](https://github.com/cdgriffith/Box) - 점 표기법 접근이 가능한 딕셔너리 확장입니다.
- [coconut](https://github.com/evhub/coconut) - 함수형 스타일을 강화한 Python 계열 언어입니다.
- [functools](https://docs.python.org/3/library/functools.html) - 고차 함수 유틸리티를 제공합니다.
- [funcy](https://github.com/Suor/funcy) - 실용적인 함수형 프로그래밍 도구 모음입니다.
- [more-itertools](https://github.com/erikrose/more-itertools) - `itertools`를 보완하는 유틸리티 모음입니다.
- [returns](https://github.com/dry-python/returns) - 타입 안전한 함수형 추상화를 제공합니다.
- [toolz](https://github.com/pytoolz/toolz) - 함수형 유틸리티 라이브러리입니다.
- [dateparser](https://github.com/scrapinghub/dateparser) - 사람이 읽는 날짜 표현을 파싱합니다.
- [dateutil](https://github.com/dateutil/dateutil) - `datetime` 모듈 확장 라이브러리입니다.
- [pendulum](https://github.com/python-pendulum/pendulum) - 날짜/시간 처리를 더 편하게 만들어 줍니다.
- [zoneinfo](https://docs.python.org/3/library/zoneinfo.html) - Python 표준 시간대 지원 모듈입니다.

## 보안

_암호화와 보안 점검에 관련된 도구입니다._

- [cryptography](https://github.com/pyca/cryptography) - Python에서 암호학 기능을 안전하게 사용할 수 있게 해줍니다.
- [paramiko](https://github.com/paramiko/paramiko) - SSHv2 프로토콜 라이브러리입니다.
- [pynacl](https://github.com/pyca/pynacl) - NaCl 암호 라이브러리의 Python 바인딩입니다.
- [mitmproxy](https://github.com/mitmproxy/mitmproxy) - 인터랙티브한 TLS 지원 HTTP 프록시입니다.
- [setoolkit](https://github.com/trustedsec/social-engineer-toolkit) - 사회공학 테스트 도구 모음입니다.
- [sherlock](https://github.com/sherlock-project/sherlock) - 사용자명 기반 소셜 계정 탐색 도구입니다.
- [sqlmap](https://github.com/sqlmapproject/sqlmap) - SQL 인젝션 자동 점검 도구입니다.

## 학습 리소스

새 라이브러리를 찾거나 Python 관련 정보를 꾸준히 따라가려면 아래 리소스도 유용합니다.

### 뉴스레터

- [Awesome Python Newsletter](http://python.libhunt.com/newsletter)
- [Pycoder's Weekly](https://pycoders.com/)
- [Python Tricks](https://realpython.com/python-tricks/)
- [Python Weekly](https://www.pythonweekly.com/)

### 팟캐스트

- [Django Chat](https://djangochat.com/)
- [PyPodcats](https://pypodcats.live)
- [Python Bytes](https://pythonbytes.fm)
- [Talk Python To Me](https://talkpython.fm/)
- [The Real Python Podcast](https://realpython.com/podcasts/rpp/)

# 기여

기여는 언제나 환영합니다. 자세한 내용은 [CONTRIBUTING.md](./CONTRIBUTING.md)를 확인해 주세요.

---

원문 저장소는 훨씬 더 넓은 범위와 세부 항목을 포함하고 있습니다.  
이 저장소는 우선 한국어로 빠르게 탐색 가능한 버전을 목표로 시작했으며, 이후 원문과의 동기화를 계속 확장할 수 있습니다.
