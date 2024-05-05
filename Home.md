## 개요

진행하면서 실험한 내용을 간단하게 정리한다. 정리하는 내용은 두 가지다.

- 알아본 내용
- 난제

개발 + 학습 속도를 늦추지 않기 위해 난제를 모은다. 그리고 일부 기능이 완성될 때마다 해결한다.

## 첫 번째 이터레이션

### 요구사항
사용자는 들어가고 싶은 채널을 구독해 메시지를 받고 전달하고 싶은 채널에 메시지를 전달한다.

### 난제 모음집

- [2024‐04‐16 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9016-%EA%B8%B0%EB%A1%9D)
  - ~~[난제 1 : 통신 방법 간의 차이 이해 어려움](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9016-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C--%ED%86%B5%EC%8B%A0-%EB%B0%A9%EB%B2%95-%EA%B0%84%EC%9D%98-%EC%B0%A8%EC%9D%B4-%EC%9D%B4%ED%95%B4-%EC%96%B4%EB%A0%A4%EC%9B%80)~~
- [2024‐04‐17 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9017-%EA%B8%B0%EB%A1%9D)
  - ~~[난제 1 : fire-and-forgot 방식 이해 어려움](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9017-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C-1--fire-and-forgot-%EB%B0%A9%EC%8B%9D-%EC%9D%B4%ED%95%B4-%EC%96%B4%EB%A0%A4%EC%9B%80)~~
  - ~~[난제 2 : pub/sub 동작 방식 이해 어려움](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9017-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C-2--pubsub%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%8F%99%EC%9E%91%ED%95%98%EB%8A%94%EA%B0%80)~~
- [2024‐04‐18 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9018-%EA%B8%B0%EB%A1%9D)
  - ~~[난제 1 : 객체가 인코딩 되지 않는 어려움](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9018-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C--%EA%B0%9D%EC%B2%B4%EA%B0%80-%EC%9D%B8%EC%BD%94%EB%94%A9-%EB%90%98%EC%A7%80-%EC%95%8A%EB%8A%94-%EC%96%B4%EB%A0%A4%EC%9B%80)~~

### 해결 모음집

- [2024‐04‐18 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9018-%EA%B8%B0%EB%A1%9D)
  - [난제 해결 : fire-and-forgot 방식이 동작하지 않았던 이유](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9018-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C-%ED%95%B4%EA%B2%B0--fire-and-forgot-%EB%B0%A9%EC%8B%9D%EC%9D%B4-%EB%8F%99%EC%9E%91%ED%95%98%EC%A7%80-%EC%95%8A%EC%95%98%EB%8D%98-%EC%9D%B4%EC%9C%A0)
  - [난제 해결 : 객체가 인코딩 되지 않는 문제 해결](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9018-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C-%ED%95%B4%EA%B2%B0--%EA%B0%9D%EC%B2%B4%EA%B0%80-%EC%9D%B8%EC%BD%94%EB%94%A9-%EB%90%98%EC%A7%80-%EC%95%8A%EB%8A%94-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [2024‐04‐20 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9020-%EA%B8%B0%EB%A1%9D)
  - [난제 해결 : pub/sub 동작 방식 정리](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9020-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C-%ED%95%B4%EA%B2%B0--pubsub-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D-%EC%A0%95%EB%A6%AC)
- [2024‐04‐22 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9022-%EA%B8%B0%EB%A1%9D)
  - [난제 해결 : 통신 방법 간의 차이 이해](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9022-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C-%ED%95%B4%EA%B2%B0--%ED%86%B5%EC%8B%A0-%EB%B0%A9%EB%B2%95-%EA%B0%84%EC%9D%98-%EC%B0%A8%EC%9D%B4-%EC%9D%B4%ED%95%B4)

## 두 번째 이터레이션

### 요구사항
시스템 성능을 측정하고 메서드 분기마다 실행 시간을 측정해 스케일링 방식을 고려한다.
덤으로 페이로드 양 변화도 확인해보자.

### 난제 모음집

- [2024‐04‐28 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9028-%EA%B8%B0%EB%A1%9D)
  - ~~[난제 : prometheus-rsocket-spring 일부 데이터 수집 불가](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9004%E2%80%9028-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C--prometheus-rsocket-spring-%EC%9D%BC%EB%B6%80-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%98%EC%A7%91-%EB%B6%88%EA%B0%80)~~

### 해결 모음집

- [2024‐05‐04 기록](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9005%E2%80%9004-%EA%B8%B0%EB%A1%9D)
  - [난제 해결 : prometheus-rsocket-spring 일부 데이터 수집 안되는 이유](https://github.com/this-is-spear/hello-chat-system/wiki/2024%E2%80%9005%E2%80%9004-%EA%B8%B0%EB%A1%9D#%EB%82%9C%EC%A0%9C-%ED%95%B4%EA%B2%B0--prometheus-rsocket-spring-%EC%9D%BC%EB%B6%80-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%98%EC%A7%91-%EC%95%88%EB%90%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)


## 세 번째 이터레이션

### 요구사항
스케일링 방식에 맞게 시스템 구성을 고려하고 서버를 유연하게 교체할 수 있는 방식을 고려한다.


## 네 번째 이터레이션

### 요구사항
사용자들이 메시지를 작성하고 확인하는 UI를 구체화한다.
