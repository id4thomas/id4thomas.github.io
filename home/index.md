---
layout: home
title: Home
permalink: /

full_name: 송영록 (Youngrok Song)
role: NLP/ML Engineer
photo: /figs/19_.jpg
links:
  - { label: Email, url: "mailto:id2thomas@gmail.com" }
  - { label: GitHub, url: "https://github.com/id4thomas" }
  - { label: Medium, url: "https://medium.com/@id2thomas" }
  - { label: Hugging Face, url: "https://huggingface.co/id4thomas" }

# 최신 항목이 위로. subtitle, url, notes는 생략 가능
timeline:
  - title: 현대오토에버
    subtitle: AI Agent 엔지니어
    period: 2027.01 ~ 재직중
    url: https://www.hyundai-autoever.com

  - title: 무하유 (muhayu)
    subtitle: 선행기술연구유닛 자연어파트 리더
    period: 2022.04 ~ 2026.12
    url: https://www.muhayu.com

  - title: 성균관대학교 인공지능학과 석사
    period: 2020.03 ~ 2022.02
    notes:
      - "[ING Lab](https://nlp.skku.edu) (지도교수 정윤경), NLP 기반 이야기 생성 연구"
      - "GPA 4.25 / 4.5"

  - title: 성균관대학교 소프트웨어학과 학사
    period: 2016.03 ~ 2020.02
    notes:
      - "ING Lab 학부 연구생 (2017 ~ 2019), 네트워크 침입 탐지와 이야기 생성 연구"
      - "GPA 4.01 / 4.5 (전공 4.28 / 4.5)"

skillset:
  - name: 멀티 에이전트 시스템
    description: 의도 기반 라우팅, 목적별 서브그래프로 확장 가능한 에이전트 아키텍처 설계 & 운영
  - name: 생성형 파이프라인
    description: 도메인 요구를 반영한 단계별 설계와 구조화 생성으로 생성 품질 & 안정성 확보
  - name: Python 백엔드
    description: 연 3500개 이상의 고객사가 사용하는 AI 채용 & GPT 킬러 분석 백엔드 개발
  - name: 딥러닝 모델 서빙
    description: 온프레미스 NLP/NLG 추론 서버 구축 (tritonserver/vLLM), 프로파일링 기반 배포 최적화

tech_stack:
  - name: 생성
    items: [LangGraph, llama-index, FastMCP]
  - name: 학습
    items: [PyTorch, transformers, peft]
  - name: 백엔드
    items: [FastAPI, Django, PostgreSQL (pgvector)]
  - name: 배포/서빙
    items: [Docker, vLLM, tritonserver, torchserve]
---
