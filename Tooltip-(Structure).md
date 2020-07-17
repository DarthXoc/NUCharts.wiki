# Tooltip (Structure)

## Description
Properties used in the drawing of tooltips

## Properties

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| arrow | [[TooltipArrow\|TooltipArrow-(Structure)]] | TooltipArrow()| The tooltip's arrow |
| backgroundColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | .systemBackground | The tooltip's background color |
| border | [[Border\|Border-(Structure)]] | Border() | The tooltip's border |
| cornerRadii | [[CornerRadii\|CornerRadii-(Structure)]] | CornerRadii(bottomLeft: 4.0, bottomRight: 4.0, topLeft: 4.0, topRight: 4.0) | The tooltip's corner radii |
| titleColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | .label | The title label's color |
| titleFont | [UIFont](https://developer.apple.com/documentation/uikit/uifont) | .preferredFont(forTextStyle: .body) | The title label's font |
| tooltipSpacing | [[TooltipSpacing\|TooltipSpacing-(Structure)]] | TooltipSpacing(top: 8.0, left: 8.0, bottom: 8.0, right: 8.0, middle: .zero) | Spacing applied to the left, top, right and bottom edges of the tooltip as well as between the labels |
| valueColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | .secondaryLabel | The value label's color |
| valueFont | [UIFont](https://developer.apple.com/documentation/uikit/uifont) | .preferredFont(forTextStyle: .subheadline) | The value label's font |