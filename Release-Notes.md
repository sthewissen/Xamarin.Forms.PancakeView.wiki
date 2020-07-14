## Xamarin.Forms PancakeView 2.0.1.698
_Released Tuesday, July 14, 2020_
### What's New in this Release
* Made `Color` properties on markup extensions bindable.
* Some small housekeeping fixes.

### Thank you 🎉
Thank you to the community for helping to make Xamarin.Forms.PancakeView even better! This release, we received amazing contributions from these individuals. Give them a big round of applause! 👏

| Author | Description | PR |
| ------------- | ------------- | ------------- |
| dhindrik | Made Color bindable in MarkupExtensions | [GH-110](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/110)  |

***

## Xamarin.Forms PancakeView v2.0.0.691
_Released Friday, July 10, 2020_
### What's New in this Release
* Made `GradientStop` properties bindable.
* Introduced `Border` object to configure borders.
* Added `Border` markup extension.
* Introduced `Shadow` object to configure borders.
* Added `Shadow` markup extension.
* Added/fixed `DrawingStyle` enumeration for iOS/macOS.
* macOS support.
* Enabled [SourceLink](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/internals/sourcelink).
* Revamped Android renderer.
* Added `GradientStartPoint` and `GradientEndPoint` to allow for more gradient options.

### API Changes
* Deprecating `BackgroundGradientAngle` - Use `BackgroundGradientStartPoint` and `BackgroundGradientEndPoint` instead.
* Deprecating `BorderThickness` - Use `Border` instead.
* Deprecating `BorderDashPattern` - Use `Border` instead.
* Deprecating `BorderGradientStops` - Use `Border` instead.
* Deprecating `BorderColor` - Use `Border` instead.
* Deprecating `BorderDrawingStyle` - Use `Border` instead.
* Deprecating `BorderGradientAngle` - Use `Border.GradientStartPoint` and `Border.GradientEndPoint` instead.

### Thank you 🎉
Thank you to the community for helping to make Xamarin.Forms.PancakeView even better! This release, we received amazing contributions from these individuals. Give them a big round of applause! 👏

| Author | Description | PR |
| ------------- | ------------- | ------------- |
| winnicki | Doing a lot of awesome border related work | [GH-85](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/85)  |
| craigwi | UWP: changing the Content after creation result in a crash | [GH-104](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/104)  |

***

## Xamarin.Forms PancakeView 1.4.2
_Released Tuesday, April 21, 2020_
### What's New in this Release

* Addition of BorderDashPattern | [GH-87](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/87)
* Addition of Shadow | [GH-90](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/90)

### API Changes
* Deprecating `BackgroundGradientStartColor` - Use `BackgroundGradientStops` instead.
* Deprecating `BackgroundGradientEndColor` - Use `BackgroundGradientStops` instead.
* Deprecating `BorderGradientStartColor` - Use `BorderGradientStops` instead.
* Deprecating `BorderGradientEndColor` - Use `BorderGradientStops` instead.
* Deprecating `BorderIsDashed` - Use `BorderDashPattern` instead.
* Deprecating `HasShadow` - Use `Shadow` instead.
* Deprecating `Elevation` - Use `Shadow` instead.

***

## Xamarin.Forms PancakeView 1.4.1
_Released Tuesday, April 14, 2020_
### What's New in this Release

* Basic shadow support for UWP | [GH-73](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/73)
* Basic WPF support | [GH-82](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/82)

### Thank you 🎉
Thank you to the community for helping to make Xamarin.Forms.PancakeView even better! This release, we received amazing contributions from these individuals. Give them a big round of applause! 👏

| Author | Description | PR |
| ------------- | ------------- | ------------- |
| yurkinh | PancakeView implementation for WPF | [GH-73](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/73)  |
| jhonatanfernando | Adding Shadow effect on UWP | [GH-82](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/82)  |

***

## Xamarin.Forms PancakeView 1.3.7
_Released Friday, December 27, 2019_
### What's New in this Release

* Reverted [GH-62](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/62)

***

## Xamarin.Forms PancakeView 1.3.6
_Released Monday, November 11, 2019_
### What's New in this Release

* [GH-65](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/65) Reverts [GH-61](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/61)
* [GH-66](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/66) FIX: Fixes checking for Android API levels when using Elevation.

***

## Xamarin.Forms PancakeView 1.3.5
_Released Monday, November 6, 2019_
### What's New in this Release

* [GH-61](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/61) Fixes Android Border leaking
* [GH-62](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/62) Fix addition of duplicate items in iOS

### Thank you 🎉
Thank you to the community for helping to make Xamarin.Forms.PancakeView even better! This release, we received amazing contributions from these individuals. Give them a big round of applause! 👏

| Author | Description | PR |
| ------------- | ------------- | ------------- |
| Shanmukha Ranganath | Fixes Android Border leaking | [GH-61](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/61)  |
| cryophobia | Fix addition of duplicate items in iOS | [GH-62](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/62)  |

***

## Xamarin.Forms PancakeView 1.3.4
_Released Monday, October 18, 2019_
### What's New in this Release

* [GH-57](https://github.com/sthewissen/Xamarin.Forms.PancakeView/issues/57) FIX: PancakeView CornerRadius & HasShadow or Elevation

***

## Xamarin.Forms PancakeView 1.3.3
_Released Monday, September 22, 2019_
### What's New in this Release

* [GH-51](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/51) Fixes CGPath AddLine spamming console on iOS
* [GH-49](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/49) UWPancakeView
* [GH-45](https://github.com/sthewissen/Xamarin.Forms.PancakeView/issues/45) FIX: The BindableProperty "BackgroundGradientStops" is readonly
* [GH-42](https://github.com/sthewissen/Xamarin.Forms.PancakeView/issues/42) FIX: PancakeView with HasShadow & CornerRadius shows up incorrect

### API Changes
* The XAML for `BackgroundGradientStops` and `BorderGradientStops` has changed and now takes a `GradientStopCollection` which is a list of `GradientStop` object.

```
<yummy:PancakeView.BorderGradientStops>
   <yummy:GradientStopCollection>
      <yummy:GradientStop Color="#f3855b" Offset="0" />
      <yummy:GradientStop Color="#fbcf93" Offset="0.2" />
      <yummy:GradientStop Color="#fbe960" Offset="0.4" />
      <yummy:GradientStop Color="#a0e67a" Offset="0.6" />
      <yummy:GradientStop Color="#33c6ee" Offset="0.8" />
      <yummy:GradientStop Color="#c652ba" Offset="1" />
   </yummy:PancakeView.GradientStopCollection>
</yummy:PancakeView.BorderGradientStops>
```

***

## Xamarin.Forms PancakeView 1.2.1
_Released Monday, September 16, 2019_
### What's New in this Release

* [GH-37](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/37) NuGet licence infomation
* [GH-40](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/40) [Android] Handle object disposed exception
* [GH-43](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/43) Improved the gradient list XAML

### API Changes
* The XAML for `BackgroundGradientStops` and `BorderGradientStops` has changed and now takes a simple list of GradientStop object.

```
<yummy:PancakeView.BorderGradientStops>
    <yummy:GradientStop Color="#f3855b" Offset="0" />
    <yummy:GradientStop Color="#fbcf93" Offset="0.2" />
    <yummy:GradientStop Color="#fbe960" Offset="0.4" />
    <yummy:GradientStop Color="#a0e67a" Offset="0.6" />
    <yummy:GradientStop Color="#33c6ee" Offset="0.8" />
    <yummy:GradientStop Color="#c652ba" Offset="1" />
</yummy:PancakeView.BorderGradientStops>
```

### Thank you 🎉
Thank you to the community for helping to make Xamarin.Forms.PancakeView even better! This release, we received amazing contributions from these individuals. Give them a big round of applause! 👏

| Author | Description | PR |
| ------------- | ------------- | ------------- |
| IeuanWalker | NuGet licence infomation | [GH-37](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/37)  |
| adrianknight89 | [Android] Handle object disposed exception | [GH-40](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/40)  |

***

## Xamarin.Forms PancakeView 1.1.8
_Released Friday, August 23, 2019_
### What's New in this Release

* [GH-32](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/32) Added support for polygonal shapes
* [GH-33](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/33) Fixed some property changed implementations

### Thank you 🎉
Thank you to the community for helping to make Xamarin.Forms.PancakeView even better! This release, we received amazing contributions from these individuals. Give them a big round of applause! 👏

| Author | Description | PR |
| ------------- | ------------- | ------------- |
| Shanmukha Ranganath  | Support for polygonal shapes  | [GH-32](https://github.com/sthewissen/Xamarin.Forms.PancakeView/pull/32)  |