<img src="assets/hero.svg" width="100%" alt="문예린, Yerin Moon, AI & Data. 흩어진 데이터를 모으고 검증해 쓸 수 있는 AI로 만듭니다">

데이터사이언스를 전공하고 SSAFY에서 데이터 엔지니어링과 AI Agent 프로젝트를 진행했습니다.<br>
데이터를 모으는 데서 끝내지 않고, **맞는 데이터인지 확인하고 실제로 쓰이는 기능까지** 만듭니다.

## 만든 것

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/mungday.svg" width="100%" alt="세 곳을 잇는 산책 코스 그림">
<h3>멍데이</h3>
<b>오늘 산책하기 좋은 시간과 장소를 추천하는 반려견 서비스</b><br>
<sub>2026.12, SSAFY 관통 프로젝트, 2명</sub>
<ul>
<li>날씨·대기질과 서울의 동반 장소 709곳 수집·처리</li>
<li>장소 임베딩, 유사 장소 추천, 코스 추천 계산</li>
<li>RAG 코스 소개의 프롬프트 개선과 평가</li>
</ul>
<code>Kafka</code> <code>Flink</code> <code>Airflow</code> <code>Elasticsearch</code> <code>RAG</code>
</td>
<td width="50%" valign="top">
<img src="assets/planner.svg" width="100%" alt="평가 결과에 따라 다시 계획하는 Agent 그림">
<h3>경제 학습 플래너</h3>
<b>시간이 맞지 않으면 스스로 다시 계획하는 AI Agent</b><br>
<sub>2026.11, SSAFY, 개인</sub>
<ul>
<li>분석, 계획, 실행, 평가, 재계획 흐름 구현</li>
<li>LLM이 정한 Tool과 실행 순서를 서버에서 검증</li>
<li>용어 문서와 경제 통계를 근거로 답변</li>
</ul>
<code>LangGraph</code> <code>FastAPI</code> <code>Chroma</code> <code>RAG</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/news.svg" width="100%" alt="여덟 출처의 기사가 검증을 거쳐 정리되는 그림">
<h3>기사사이</h3>
<b>8개 출처의 뉴스를 모아 관련 기사까지 잇는 데이터 파이프라인</b><br>
<sub>2026.11 ~ 2026.12, SSAFY, 팀</sub>
<ul>
<li>국내 뉴스 수집, 일일 배치, HDFS 적재</li>
<li>임베딩 기반 관련 기사 추천과 웹 화면</li>
<li>검증을 통과한 집계만 게시</li>
</ul>
<code>Airflow</code> <code>Spark</code> <code>HDFS</code> <code>pgvector</code>
</td>
<td width="50%" valign="top">
<img src="assets/debate.svg" width="100%" alt="매수와 매도 관점이 마주 보는 그림">
<h3><a href="https://github.com/Moon-ye-rin/multi-agent-trading">Bull vs Bear 시황 브리핑</a></h3>
<b>매수와 매도 Agent가 토론하는 주식 시황 브리핑</b><br>
<sub>2026.03 ~ 2026.06, BITAmin, 팀</sub>
<ul>
<li>섹터 데이터 수집과 분석 Agent</li>
<li>뉴스 헤드라인 수집</li>
<li>Streamlit 대시보드</li>
</ul>
<code>Multi-Agent</code> <code>LLM</code> <code>Streamlit</code>
</td>
</tr>
</table>

<sub>링크가 없는 프로젝트는 현재 비공개 저장소입니다.</sub>

## 논문

<img src="assets/pothole.svg" width="100%" alt="점으로 그린 도로 위 포트홀 그림">

> **트리 기반 머신러닝 기법을 활용한 포트홀 발생 주요 요인 분석**<br>
> **문예린**(제1저자) 외 6명, 한국통신학회 학술대회, 2025.02
>
> 도로·교통·기상 등 8종의 서울시 데이터 333,858건을 통합해 XGBoost, LightGBM, CatBoost를 비교했습니다. LightGBM에서 풍속과 교통량이 주요 변수로 나타났습니다.<br>
> <sub>LightGBM F1 0.81, 1:1 언더샘플링 데이터 기준</sub>

## 사용하는 기술

| 분야 | 기술 |
| --- | --- |
| **데이터 파이프라인** | <img alt="Kafka" src="https://img.shields.io/badge/Kafka-1B2148?style=flat-square&logo=apachekafka&logoColor=white"> <img alt="Flink" src="https://img.shields.io/badge/Flink-1B2148?style=flat-square&logo=apacheflink&logoColor=FF8A73"> <img alt="Spark" src="https://img.shields.io/badge/Spark-1B2148?style=flat-square&logo=apachespark&logoColor=E25A1C"> <img alt="Airflow" src="https://img.shields.io/badge/Airflow-1B2148?style=flat-square&logo=apacheairflow&logoColor=7D93FF"> <img alt="HDFS" src="https://img.shields.io/badge/HDFS-1B2148?style=flat-square&logo=apachehadoop&logoColor=FFDD9B"> |
| **저장과 검색** | <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-1B2148?style=flat-square&logo=postgresql&logoColor=7D93FF"> <img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-1B2148?style=flat-square&logo=elasticsearch&logoColor=FFDD9B"> <img alt="Chroma" src="https://img.shields.io/badge/Chroma-1B2148?style=flat-square"> |
| **AI와 분석** | <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1B2148?style=flat-square&logo=langgraph&logoColor=white"> <img alt="RAG" src="https://img.shields.io/badge/RAG-1B2148?style=flat-square"> <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-1B2148?style=flat-square&logo=pytorch&logoColor=EE4C2C"> <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-1B2148?style=flat-square&logo=tensorflow&logoColor=FF8A73"> <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1B2148?style=flat-square&logo=scikitlearn&logoColor=F7931E"> <img alt="LightGBM" src="https://img.shields.io/badge/LightGBM-1B2148?style=flat-square"> <img alt="Pandas" src="https://img.shields.io/badge/Pandas-1B2148?style=flat-square&logo=pandas&logoColor=white"> |
| **서비스와 환경** | <img alt="Django" src="https://img.shields.io/badge/Django-1B2148?style=flat-square&logo=django&logoColor=white"> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-1B2148?style=flat-square&logo=fastapi&logoColor=4FD1B5"> <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-1B2148?style=flat-square&logo=streamlit&logoColor=FF4B4B"> <img alt="Docker" src="https://img.shields.io/badge/Docker-1B2148?style=flat-square&logo=docker&logoColor=7D93FF"> |
| **언어** | <img alt="Python" src="https://img.shields.io/badge/Python-1B2148?style=flat-square&logo=python&logoColor=FFDD9B"> <img alt="SQL" src="https://img.shields.io/badge/SQL-1B2148?style=flat-square"> <img alt="Java" src="https://img.shields.io/badge/Java-1B2148?style=flat-square&logo=openjdk&logoColor=white"> <img alt="R" src="https://img.shields.io/badge/R-1B2148?style=flat-square&logo=r&logoColor=7D93FF"> |

## 걸어온 길

| 시기 | 활동 |
| --- | --- |
| **2026** | SSAFY 16기, Google Analytics 4 자격 |
| **2025** | 빅데이터 연합동아리 BITAmin 16기, 학술대회 논문 게재, SQLD, [알고리즘 스터디](https://github.com/Moon-ye-rin/aljalddakggalco) |
| **2024** | 교내 소학회 AM.SWU, ADsP |
| **2022** | 서울여자대학교 데이터사이언스학과 입학 |

## 연락처

myr1106@naver.com
