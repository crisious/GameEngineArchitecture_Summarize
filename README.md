**한국어** · [English](README.en.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md)

# 게임 엔진 아키텍처 요약 노트

**Game Engine Architecture (2nd Edition) · 한·영 대조 학습 기록**

제이슨 그레고리(Jason Gregory)의 『Game Engine Architecture』 영문 원서(2판)와 한국어 번역본 『게임 엔진 아키텍처』를 함께 읽으며, 상용 게임 엔진의 계층 구조와 개발 도구 체계를 도표와 함께 정리한 스터디 노트입니다.

[엔진 계층 구조](#엔진-계층-구조) · [정리 목차](#정리-목차) · [자료 구성](#자료-구성)

![런타임 게임 엔진 아키텍처 전체 계층 다이어그램](assets/arch.jpg)

## 엔진 계층 구조

하드웨어·드라이버·OS 위에서 플랫폼 독립 계층, 코어 시스템, 리소스 매니저, 렌더링·물리·애니메이션·오디오 서브시스템, 게임플레이 기반과 개별 게임 전용 로직이 어떻게 맞물리는지를 중심으로 다루고 있습니다.

## 정리 목차

| 구분 | 문서 | 주요 내용 |
| --- | --- | --- |
| **전체 색인** | [`SUMMARY.md`](SUMMARY.md) · [`contents.md`](contents.md) | 요약 노트 목차 구성 |
| **Part 1 개요** | [`part1foundations.md`](part1foundations.md) | Part 1. Foundations (기초편 들어가기) |
| **Chapter 1** | [`chapter1-typicalgameteamstructure.md`](chapter1-typicalgameteamstructure.md) | 개발팀 직군 구조(엔지니어·아티스트·디자이너), 데이터 주도 아키텍처, 장르별 엔진 특징과 런타임 엔진 계층 분석 |
| **Chapter 2** | [`chapter2-toolsofthetrade.md`](chapter2-toolsofthetrade.md) | 버전 관리, C/C++ 빌드 파이프라인, 디버거·메모리/성능 프로파일러 등 실무 도구 정리 |

## 자료 구성

- [`assets/`](assets/): 런타임 엔진 아키텍처 전체 계층도([`assets/arch.jpg`](assets/arch.jpg)) 및 1장 세부 구조 도표(`1_1.PNG` ~ `1_34.PNG`)
- [`_config.yml`](_config.yml): 정적 문서 렌더링 설정
