---
title: "SearchBar2"
date: 2019-08-06T12:00:00Z
weight: 11
---

`RedCorners.Forms.SearchBar2` is an extended version of `SearchBar` with a few iOS-specific features and a bindable property that lets the view model know immediately when its text is changed.

### Properties

#### `Action<string> TextChangeAction`

This bindable property lets the view model know immediately when the text in the `SearchBar` has changed, without a need to submit the text. This is useful in building auto-complete experiences. For example:

```xml
<rf:SearchBar2 TextChangeAction="{Binding TextChangeAction}" />
```

```c#
// View Model
public Action<string> TextChangeAction => query => 
    Console.WriteLine(query);
```

### iOS-Specifics

#### `ICommand CancelCommand`, `object CancelCommandParameter`

This _Command_ is executed when the user taps on the _Cancel_ button on the iOS SearchBar.

#### `bool IsCancelVisible`

This property toggles the visibility of the _Cancel_ button on the iOS SearchBar.