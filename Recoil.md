>프로젝트에 Recoil을 적용하기 위한 지식 공유 (참조: [Recoil 공식사이트](https://recoiljs.org))

## Recoil Version - Recoil 0.1.1

- 현재 리코일 버전(Recoil 0.1.1)은 정식 배포라기 보다는 실험적인 버전으로 꾸준히 업데이트 중.
- 성능 개선, RN 지원, Side-effect(로깅 등)의 기능을 지원하기 위해 업데이트 중.

## Recoil의 Typescript 지원

- Recoil은 버전 0.0.10 이후로 Typescript를 지원하여 추가로 `@types/**` 모듈을 설치할 필요가 없음.

## Recoil 기본 개념

### RecoilRoot
- `recoilRoot`, `Atom`, `Selector` 3개의 API를 기본으로 동작한다. (편의성을 높여주는 추가 API도 많다.)
- `recoilRoot` 컴포넌트 API를 통해 `ContextAPI`의 `Provider`와 비슷한 방식으로 내부 컴포넌트에서 recoil 데이터에 접근할 수 있다.
- 모든 recoil로 선언한 상태 (global statement)는 `recoilRoot` 내부에서 선언, 호출, 사용이 가능하다.

### Atom
- `recoilRoot` 내부에서 `atom` api를 사용해 상태를 선언 / 참조할 수 있다.
- atom은 key를 통해 상태를 구분하기 때문에 선언시 key property에 다른 atom에서 사용하지 않는 고유 key값을 필요로한다.
- atom으로 선언한 상태는 `useRecoilState`를 통해 참조, 상태 재할당을 할 수 있다. (useState와 사용하는 방법은 비슷)
ex)

```
import {atom, useRecoilState} from 'recoil';

const counter = atom({
  key: 'myCounter',
  default: 0,
});

function Counter() {
  const [count, setCount] = useRecoilState(counter); // useRecoilState의 인자로 atom으로 선언한 변수를 넣어준다
  const incrementByOne = () => setCount(count + 1);

  return (
    <div>
      Count: {count}
      <br />
      <button onClick={incrementByOne}>Increment</button>
    </div>
  );
}
```
- `atom`으로 선언한 상태를 사용하는 API (참조, 재할당 등)는 목적에 따라 다양하다. (`useRecoilValue`, `useSetRecoilState`, `useResetRecoilState`)
- Promise가 포함된 상태는 현재 되도록 사용하지 않는 것을 권장한다.

### Selector
- `selector`는 side effect가 없는 순수 함수로 구성되어 있으며, recoil의 상태를 활용한다.
- Atom 또는 다른 Selector를 받아 사용한다.
- Atom과 마찬가지로 고유 key 값으로 구분된다.
- 함수의 내부 로직으로 상태를 변형하여 return하거나 새로운 값을 변형하여 Atom에 저장하는데 주로 사용된다. (형태가 class의 getter, setter와 유사)
- 비동기 통신으로 데이터를 fetch 하는데 주로 사용되기도 한다.
```
const myQuery = selector({
  key: 'MyQuery',
  get: async ({get}) => {
    return await myAsyncQuery(get(queryParamState));
  }
});
```
- `React.Suspense` API로 비동기 seletor를 호출하는 컴포넌트를 감싸서 쉽게 Concurrent Mode를 지원한다고 한다.
```
import {selector, useRecoilValue} from 'recoil';

const myQuery = selector({
  key: 'MyDBQuery',
  get: async () => {
    const response = await fetch(getMyRequestUrl());
    return response.json();
  },
});

function QueryResults() {
  const queryResults = useRecoilValue(myQuery);

  return (
    <div>
      {queryResults.foo}
    </div>
  );
}

function ResultsSection() {
  return (
    <React.Suspense fallback={<div>Loading...</div>}>
      <QueryResults />
    </React.Suspense>
  );
}
```
