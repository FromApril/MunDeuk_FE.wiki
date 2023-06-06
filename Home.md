# 프론트엔드 설계(아키텍쳐) 

## 컴포넌트 설계
### 데이터
- 데이터를 중심으로 컴포넌트를 설계 & 분리할 수 있다.
- 역할까지 고려해서 컴포넌트의 기능을 수정하면 좋다.

### 인터페이스
- 컴포넌트를 사용하는 쪽을 고려해서 설계한다.
- 인터페이스를 보고 어떤 컴포넌트인지 짐작할 수 있도록 한다.

### 확장성
- 컴포넌트의 이름과 props가 응집도의 정도를 결정할 수 있다.
- 컴포넌트의 역할에 따라 이름, props를 수정해서 컴포넌트를 일반화시킴으로써 범용적(확장)으로 사용할 수 있다.
- props에 필요한 컴포넌트를 주입 (DI, 의존성 주입)함으로써, 컴포넌트를 유연하게 사용할 수 있다.



## 참고

설계 관련 포스팅
- [프론트엔드와 SOLID 원칙 | 카카오엔터테인먼트](https://fe-developers.kakaoent.com/2023/230330-frontend-solid/)
- [프론트엔드 아키텍처의 가장 최근 트렌드는? | 요즘IT](https://yozm.wishket.com/magazine/detail/1663/)
- [더 나은 컴포넌트 설계하기](https://velog.io/@juno7803/%EB%8D%94-%EB%82%98%EC%9D%80-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EA%B3%84%ED%95%98%EA%B8%B0#2-2-%EC%9D%91%EC%A7%91%EB%8F%84-%EC%9E%88%EB%8A%94-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8)
- [좋은 컴포넌트를 설계하기 위해 고려해야 할 6가지(feat. chatGPT)](https://velog.io/@jellyjw/%EC%A2%8B%EC%9D%80-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EB%A5%BC-%EC%84%A4%EA%B3%84%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%B4-%EA%B3%A0%EB%A0%A4%ED%95%B4%EC%95%BC-%ED%95%A0-6%EA%B0%80%EC%A7%80feat.-chatGPT)

UML 관련 포스팅
- [[UML] 클래스 다이어그램 (Class Diagram) :: 불곰](https://brownbears.tistory.com/577)
- [UML: 클래스 다이어그램과 소스코드 매핑](https://www.nextree.co.kr/p6753/)

