# Point (Structure)

## Description
Properties used in the drawing of points on a line

## Properties

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| circumference | [CGFloat](https://developer.apple.com/documentation/coregraphics/cgfloat) | 8.0 | The circumference of the point |
| negativeColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | .systemRed | The point's color if drawn below the zero axis |
| negativeColorSelected | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | [.systemRed, .black]| The point's color when it has been selected if drawn below the zero axis |
| positiveColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | self.tintColor | The point's color if drawn above the zero axis |
| positiveColorSelected | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | [self.tintColor, .black]| The point's color when it has been selected if drawn above the zero axis |
| fill | [Bool](https://developer.apple.com/documentation/swift/bool) | false | Determines if the point is drawn filled or hollow |
| width | [CGFloat](https://developer.apple.com/documentation/coregraphics/cgfloat) | 2.0 | The width of the border drawn around the point (if fill is set to false) |