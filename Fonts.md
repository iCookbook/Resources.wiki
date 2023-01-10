# `Fonts`

The use of fonts in the application is centralized and described here.

We have serif font _"Ney York"_ and list of app's fonts. All fonts have dynamic size.

It was described as `class` in order to find its' bundle. Keyword `final` is for static dispatch => better perfomance.

## Declaration

```swift
public final class Fonts
```

## Properties

### `bundle`

Bundle of this class.

#### Declaration

```swift
private static let bundle = Bundle(for: Fonts.self)
```

## Methods

### `registerFonts()`

Registers appliation's custom fonts.

#### Declaration

```swift
public static func registerFonts()
```

### `largeTitle()`

We will discuss about all fonts in here. Here's the first and only example:

#### Declaration

```swift
public static func largeTitle() -> UIFont
```

Source code:

```swift
public static func largeTitle() -> UIFont {
    let fontMetrics = UIFontMetrics(forTextStyle: .largeTitle)
    return fontMetrics.scaledFont(for: newYork(ofSize: 36, weight: .bold))
}
```

## Troubleshooting

**Problem:**

| Expectation | Reality |
|:--|:--|
| ![image](https://user-images.githubusercontent.com/60363270/211327574-4dfbf020-8857-4011-9290-d6806c6ca990.png) | ![image](https://user-images.githubusercontent.com/60363270/211327558-c7d2471f-8c74-4bc0-ae55-d3fd05a4d8b7.png) |

There is no way to register fonts the way we used to do it: it will not work just to put them in the `info.plist`.

First of all, which one of these two?

<img width="360" alt="image" src="https://user-images.githubusercontent.com/60363270/211327863-c75fbb9b-03d3-440d-8f0c-af9cd3c0495e.png">

That is why we used this algorithm:

1. Find bundle where the fonts are stored and url to them
  ```swift
  let bundle = Bundle(path: path),
  let fontURL = bundle.url(forResource: fontName, withExtension: fontExtension)
  ```
2. Create `CGDataProvider` instance to provide CoreGraphics data
  ```swift
  let fontDataProvider = CGDataProvider(url: fontURL as CFURL) 
  ```
3. Create `CGFont` instance
  ```swift
  let font = CGFont(fontDataProvider)
  ```
4. And then (optionally) define the result of registering font with `CTFontManagerRegisterGraphicsFont` method.
  ```swift
  let success = CTFontManagerRegisterGraphicsFont(font, &error)
  ```

Full code is described [here](https://github.com/iCookbook/Resources/blob/master/Resources/Fonts/Fonts.swift) on line 134
