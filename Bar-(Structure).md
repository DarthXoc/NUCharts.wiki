# Bar (Structure)

## Description
Properties used in the drawing of bars on a bar chart

## Properties

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| cornerRadii | [[CornerRadii\|CornerRadii-(Structure)]] | CornerRadii(bottomLeft: CGFloat.zero, bottomRight: CGFloat.zero, topLeft: 4.0, topRight: 4.0)| The bar's corner radii |
| negativeColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | .systemRed | The bar's negative color |
| negativeSelectedColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | [.systemRed, .black] | The bar's negative positive color when it has been selected |
| positiveColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | self.tintColor | The bar's positive color |
| positiveSelectedColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | [self.tintColor, .black] | The bar's positive color when it has been selected |
| spacing | [CGFloat](https://developer.apple.com/documentation/coregraphics/cgfloat) | 16.0 | The spacing between bars |
| width | [CGFloat](https://developer.apple.com/documentation/coregraphics/cgfloat) | 32.0 | The bar's width |