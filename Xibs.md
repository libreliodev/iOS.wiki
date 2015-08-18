In order to perform an [advanced customization](https://github.com/libreliodev/iOS/wiki/Advanced-Customization), a developer must change the default xibs provided in the standard app:
* [WAGridCell.xib](https://github.com/libreliodev/iOS/blob/master/Classes/WAGridCell.xib)
* [WAGridHeader.xib](https://github.com/libreliodev/iOS/blob/master/Classes/WAGridHeader.xib)
* [WAGridModal.xib](https://github.com/libreliodev/iOS/blob/master/Classes/WAGridModal.xib)

Some example of advanced customization are available in [this private repository](https://github.com/libreliodev/client-customizations/tree/master/num/iOS).

### Using specific xibs, depending on size and orientation
Standard iOS prefixes can be added to the name of the xib to have specific versions depending on size and orientation, for example `WAGridHeader-Landscape~ipad.nib`


### Adding fixed elements
In order to add fixed elements, always use a **negative tag**

### Adding variable and/or interactive elements
Variable and/or interactive elements can be added using a tag corresponding to [this Enum](https://github.com/libreliodev/iOS/blob/master/Classes/WAParserProtocol.h#L31)