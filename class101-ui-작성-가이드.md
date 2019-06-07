## HTMLAttributes 전달

v6부터는 className외에는 HTMLAttributes 속성들은 {HTMLElement}Attributes 속성을 통해 전달합니다.

```ts
// Don't
interface Props extends React.HTMLAttributes<HTMLDivElement> {
  // ...
  loading?: boolean
}

// Do
interface Props {
  // ...
  loading?: boolean;
  className?: string;
  divAttributes: React.HTMLAttributes<HTMLDivElement>
}
```

(history: https://github.com/pedaling/class101-ui/pull/25#discussion_r262352472)


## Icon 추가

**src/Icon/svgs** 에 추가 혹은 대체할 svg 아이콘을 넣고 프로젝트 루트에서 다음을 실행해주세요.

```
yarn svgr
```

**src/Icon/index.ts**에서 다음과 같은 형태로 추가된 아이콘이 export 되었는지 확인해주세요.  
(해당 파일을 직접 수정하지 마세요!)

```ts
import React from 'react';

export interface IconProps {
  size?: number;
  fillColor?: string;
  accentColor?: string;
  className?: string;
  style?: React.CSSProperties;
}

export { default as Add } from './generated/Add';
export { default as AddCircleOutline } from './generated/AddCircleOutline';
```
