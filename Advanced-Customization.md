### Understanding customization options

In addition to the standard customization elements described [here](https://github.com/libreliodev/iOS/wiki/Customization), it's possible to customize additional elements, and give the app a really distinctive design.


#### Tab bar

The tab bar appears at the bottom of almost all screens in the app. The size of this bar, as well as the size of the icons are not customizable. However, it's possible to customize:
- the drawing of the icons
- the color of the icons in different states (active or not)
- the color of the background of the bar (which is blank by default)



#### Kiosk view

The kiosk view displays the magazine covers, and makes it possible to buy the magazines or read them. It includes a tab bar as the bottom, which can be customized as specified above.

This view includes 3 subviews:
- A header view which appears at the top, and may include the latest cover in larger size
- A grid view which displays all other covers in smaller size
- A modal view, which appears over the grid view when a small cover is tapped, and displays a large cover and additional info and buttons.

These subviews include different graphic elements, which are either optional or required (marked in bold below). The size, position, font, and color of all these elements is customizable. Here is a list of all available graphic elements:
* **Covers**
* Texts
 * Title
 * Subtitle
* Buttons
 * **Preview**
 * **Download**
 * **Read**
 * Subscribe
 * Subscribe for 1 month
 * Subscribe for 6 months
 * Subscribe for 1 year
* Banner (can be managed via DoubleClick)



### Preparing the comps and customized graphic elements

#### Tab bar

Specific icons should be provided in 3 sizes:
- `iconxxx.png`: 28x28. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/icon.png)
- `iconxxx@2x.png`: 56x56. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/icon@2x.png)
- `iconxxx@3x.png`: 84x84. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/icon@3x.png) 

#### Kiosk view

Comps need to be prepared so that Librelio or the developer of your choice customizes this view, with these [technical instructions](https://github.com/libreliodev/iOS/wiki/Xibs). 3 comps are needed, each in 4 versions:
- Header
 - iPad portrait. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskHeader-Portrait.png)
 - iPad landscape. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskHeader-Landscape.png)
 - iPhone portrait. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskHeader-667h@2x.png)
 - iPhone landscape. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskHeader-667w@2x.png)
- Grid
 - iPad portrait. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskGrid-Portrait.png)
 - iPad landscape. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskGrid-Landscape.png)
 - iPhone portrait. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskGrid-667h@2x.png)
 - iPhone landscape. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskGrid-667w@2x.png)
- Modal
 - iPad portrait. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskModal-Portrait.png)
 - iPad landscape. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskModal-Landscape.png)
 - iPhone portrait. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskModal-667h@2x.png)
 - iPhone landscape. [Example](https://raw.githubusercontent.com/wiki/libreliodev/iOS/KioskModal-667w@2x.png)