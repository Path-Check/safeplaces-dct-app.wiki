## General

#### No magic numbers or strings

Use constants for numbers

```diff
- arr.slice(0, 14);
+ arr.slice(0, MAX_EXPOSURE_DAYS);
```

## Modules

#### Use named exports

Named exports have slightly better developer ergonomics in IDEs. The IDE can read the named export in files across the project even if you have not imported it before.

Default exports are not easily discovered and lead to inconsistent names.

```js
export const MY_CONST = 1234;
export class MyClass {}
```

Imports will always use consistent names. Names can be overridden with `as`, if needed. 

```
import {MyClass} from './MyClass';
import {MY_CONST as CONST} from './MyClass';
```

## React components (general)

#### Use functional components

```jsx
export const MyComponent = () => {
  return <View />;
}
```

#### Use object spread assignment

This will clearly express inputs and outputs.

```jsx
export const MyComponent = ({navigation, label}) => {
  return <View onPress={() => navigation.foo()}>{label}</View>;
}
```

#### JSDoc comment your input props

This will help the IDE infer types

```jsx
/**
 * @param {{
 *   navigation: Navigation;
 *   label: string;
 * }} param0
 */
export const MyComponent = ({navigation, label}) => {
  return ...;
}
```

#### Use components, not methods, to group smaller abstractions of functionality

```diff
  <View>
-   {getSpecialViewStuff(label, color)}
+   <SpecialViewStuff label={label} color={color} />
  </View>
```

#### Use hooks

[Hooks](https://reactjs.org/docs/hooks-overview.html) will keep your components concise.

```jsx
export const MyComponent = () => {
  const [message, setMessage] = useState('hello');

  return <Text>{message}</Text>;
}
```

#### Keep complicated state or "business logic" out of views

Write [custom hooks](https://reactjs.org/docs/hooks-custom.html), with tests, to keep components small and reactive

```jsx
export const MyComponent = () => {
  // example, not a real hook
  const [state, enable, disable] = useLocationTrackingState()

  return (
    <Text onPress={() => disable()}>
      {state === ENABLED ? 'Enabled': 'Disabled'}
    </Text>
  );
}
```

## Common components

#### Theme

Wrap your views with `<Theme>` to ensure correctly colored text, backgrounds (and eventually buttons and inputs). `<Theme>` tags can be nested, they will change all children's colors.

Read the [docs](https://github.com/tripleblindmarket/covid-safe-paths/blob/721eaee1a102c2bcb37d95ca6238df5ea1c65bdf/app/constants/themes.js#L80-L111)

```jsx
<Theme use="default" setBackground>
  <Typography>Violet on light violet background</Theme>
  <Typography secondary>Light violet</Theme>
  <Theme use="charcoal" setBackground>{/* charcoal background with white text */}</Theme>
</Theme>
```

#### Typography

Use `<Typography>` where possible. It assigns text color, size and line heigth.

Read the [docs](https://github.com/tripleblindmarket/covid-safe-paths/blob/721eaee1a102c2bcb37d95ca6238df5ea1c65bdf/app/components/Typography.js#L16-L42)

```jsx
<Typography monospace>Regular color, monospace, regular size (18px/24px)</Theme>
<Typography secondary use="body3">Muted color, smaller text (15px/24px)</Theme>

{/* styles for spacing are allowed */}
<Typography style={{paddingVertical: 8}}>Extra spacing</Theme>
```