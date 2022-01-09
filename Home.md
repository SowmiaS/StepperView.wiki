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
## FAQ?
1. How to create a StepIndicator without a border?

      You can create a StepIndicator without border by passing in the border parameter with `0.dp` size.
      ```kotlin
      StepperViewIndicator(border  = BorderStroke(0.dp)){
      }
      ```
2. How to have space between indicator and line?
   The Indicator and Line are vertically aligned. So you can use simple ( top or bottom or both )padding to the Line.
      ```kotlin
      StepperViewLine(modifier = Modifier.padding(start = 0.dp, top = 10.dp, end = 0.dp, bottom = 10.dp )){
      }
      ```
3. Can we have the line start from the indicator but have space above the next indicator?
   The Indicator and Line are vertically aligned. So you can use simple top padding alone to the Line.
      ```kotlin
      StepperViewLine(modifier = Modifier.padding(start = 0.dp, top = 10.dp, end = 0.dp, bottom = 0.dp )){
      }
      ```
4. How can we have space between step and indicator and line?
    The Step and Indicator are horizontally aligned. So you can use simple start and end padding to either step.
    The Indicator and Line are vertically aligned. So you can use simple top padding alone to the Line.
      ```kotlin
      Step(modifier = Modifier.padding(start = 10.dp, top = 10.dp, end = 10.dp, bottom = 0.dp )){
      }
      ```
