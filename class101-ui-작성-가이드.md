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