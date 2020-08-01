# Slice (Structure)

## Description
Used in the drawing of slices

## Properties

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| border | [[Border?\|Border-(Structure)]] | nil | The slice's border |
| color | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | self.tintColor | The color used by slices; this color will be stepped down incrimentally when the data source method pieChart(colorForItemAt:selected:) has not been implemented |
| selectedColor | [UIColor](https://developer.apple.com/documentation/uikit/uicolor) | [self.tintColor, .black] | The color used by selected slices; this color will be stepped down incrimentally when the data source method pieChart(colorForItemAt:selected:) has not been implemented |