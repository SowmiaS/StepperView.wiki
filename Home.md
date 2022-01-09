Welcome to the StepperView wiki!
## Configuring the StepLine

Below is the composable function for `StepperViewLine` and the users can configure `color` and `width` of the StepperViewLine.

```kotlin
@Composable
fun StepperViewLine(modifier: Modifier,
    color: Color = Color.Blue,
    width: Dp = 2.dp){
}
```

## Configuring the StepIndicator

Below is the composable function for `StepperViewIndicator` and the users can configure `border`, `size`, `color` and `contentPadding` of the StepperViewLine.

```kotlin
@Composable
@Composable
fun StepperViewIndicator(
    modifier: Modifier,
    border: BorderStroke = BorderStroke(1.dp, Color.Blue),
    contentPadding: PaddingValues = PaddingValues(5.dp),
    size: Dp = 10.dp,
    color: Color = Color.Yellow
) {}
```
