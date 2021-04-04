React 홈페이지에서 추천하는 테스트 라이브러리 2개 비교

https://ko.reactjs.org/docs/test-utils.html#overview



# Enzyme vs React Testing Library

https://medium.com/wesionary-team/react-testing-library-vs-enzyme-afd29db380ac



### Enzyme

Airbnb에서 개발한 리액트 테스팅 라이브러리.

리액트 컴포넌트의 세부 구현 사항을 테스트 할 수 있는 메카니즘을 제공한다. 테스트를 작성하는 동안 리액트 컴포넌트의 state, props, children 컴포넌트에 대한 접근을 제공한다.

assertion을 실행하기 위해 이런 정보들을 제공한다.

Enzyme 공식 홈페이지에 나와있는 Enzyme에 대한 설명

> Enzyme is a JavaScript Testing utility for React that makes it easier to test your React Components’ output. You can also manipulate, traverse, and in some ways simulate runtime given the output.



### React Testing Library

React Testing Library은 가벼운 테스팅 라이브러리이다. react-dom과 react-dom/test-utils 위에 가벼운 유틸 함수를 제공한다.

> The more your tests resemble the way your software is used, the more confidence they can give you.

Enzyme과 달리 컴포넌트의 구현 세부 사항에 중점을 두지 않고 있다. 

React Testing Library는 렌더 로직을 사용하여 어설션을 실행한다. 테스트는 사용자의 관점에서 수행된다. 이것이 이 라이브러리가 state, prop과 같은 컴포넌트의 속성에 대한 접근을 제공하지 않는 이유이다. 어설션은 React Testing Library에서 제공하는 유틸리티로 접근 할 수있는 DOM 요소에서 만들어진다.



### 주요 차이점


1. 개념적 차이

Enzyme에서 우리는 컴포넌트의 state와 props를 사용하여 컴포넌트를 테스트 한다. 이것은 일반적으로 테스트가 취약하다는 것을 의미한다. 예를 들어 이미 컴포넌트에 대한 테스트를 작성했으며 제대로 실행되고 있다고 가정해 보자. 그러나 누군가가 state의 변수 이름이나 컴포넌트의 prop을 변경하면 컴포넌트의 기능이 변경되지 않았더라도 테스트가 실패한다. 이러한 종류의 동작은 테스트의 취약함을 보여준다.

React Testing Library에서는 사용자 관점에서 컴포넌트를 테스트한다. 드롭 다운 컴포넌트를 테스트한다고 가정해 보자. state 및 prop에 따라 컴포넌트를 테스트하지 않는다. 대신 DOM 요소를 사용하여 사용자가 상호 작용하는 방식을 테스트한다. React Testing Library와 관련하여 찾을 수있는 기본 원칙은 다음과 같다.

> If it relates to rendering components, it deals with DOM nodes rather than component instances, nor should it encourage dealing with component instances.



2. Shallow or Deep rendering

React Testing Library에서는 DOM을 사용하여 테스트한다. 따라서 얕거나 깊은 렌더링이 없다. 

그러나 Enzyme에서는 얕거나 깊은 렌더링이 있다. 얕은 렌더링을 사용하면 테스트중인 컴포넌트의 하위 컴포넌트 동작을 기반으로 테스트를 assertion 하지 않도록 할 수 있다.

Enzyme은 DOM 요소의 전체 렌더링도 제공한다.

고차 컴포넌트 안에 래핑 된 컴포넌트를 테스트하려는 경우에 유용 할 수 있다.



3. 운영 방법

Enzyme을 사용하면 컴포넌트의 state, props 및 기타 내부요소에 따라 컴포넌트를 테스트 할 수 있지만 컴포넌트의 DOM에 액세스 할 수도 있다.

따라서 enzyme을 사용하면 내부를 테스트 할 수는 없지만 DOM도 테스트 할 수 있다.

React Testing Library에서는 DOM에 따라 컴포넌트를 테스트하도록 강제하고 컴포넌트 내부에 액세스 할 수있는 수단을 제공하지 않는다. 



4. 설정 

Enzyme에서 React와 함께 작동하도록 어댑터를 설정해야 한다.

다른 라이브러리와 함께 Enzyme을 사용할 수 있도록하는 다른 어댑터가 있다. 

```jsx
import Enzyme from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

Enzyme.configure({ adapter: new Adapter() });
```

각 테스트마다 어댑터를 설정해야하므로 어댑터를 파일로 설정하고 내보내고 다른 곳에서 사용하는 것이 좋다. 

하지만 React Testing Library에서는 직접 설치할 수 있으며 사용할 수 있다. 이전 기사에서 React Testing Library에서 테스트를 작성하는 단계를 볼 수 있다. 



### 결론

- Enzyme: 사용자 관점에서 DOM을 테스트 하는 것에 큰 의미가 없어 컴포넌트 내부를 테스트 해야 하는 경우
- React Testing Library: DOM 테스트만으로 충분한 경우

따라서 사용 사례에 따라 이 두 라이브러리 중에서 선택하는 것이 좋겠다. (혹은 둘 다)