# TitleBar

You can use `RedCorners.Forms.TitleBar` to add customizable title bars to your views. In order to use `TitleBar` in XAML, first you need to include the namespace inside your root element:

```
xmlns:rf="clr-namespace:RedCorners.Forms;assembly=RedCorners.Forms"
```

**Video: [https://www.youtube.com/watch?v=EUuuqSCjZ_Y](https://www.youtube.com/watch?v=EUuuqSCjZ_Y)**

The most basic `TitleBar` contains a back button and a text. You can define it like this:

```xml
<rf:TitleBar Title="Hello, World!" />
```

If you are in a modal page and you want to have a back button that pops the modal page, you can use the default `PopCommand` like this:

```xml
<rf:TitleBar
    Title="Explore"
    IsBackButtonVisible="True"
    BackCommand="{Static rf:Values.PopCommand}">
</rf:TitleBar>
```

## Properties

### `View Background`

This optional bindable property allows you to set any Xamarin.Forms `View` as the background of the `TitleBar`. You can use this to put a custom background image on the `TitleBar`, or even an animated GIF!

```xml
<rf:TitleBar
    Title="Custom Background"
    IsBackButtonVisible="True"
    BackCommand="{Static rf:Values.PopCommand}">
    <rf:TitleBar.Background>
        <Image Source="https://freefrontend.com/assets/img/css-background-patterns/simple-pattern-with-css3.png" HorizontalOptions="Fill" 
        VerticalOptions="Fill" 
        Aspect="AspectFill" 
        HeightRequest="1" />
    </rf:TitleBar.Background>
</rf:TitleBar>
```

**Note: If you want an `Image` to fit the background and not mess with the size of the `TitleBar`, you have to set a small `HeightRequest` on it, even if its `VerticalOptions` is set to `Fill`. Without setting a `HeightRequest`, it expands the `TitleBar` and ruins your design.**

<img src="https://raw.githubusercontent.com/saeedafshari/RedCorners.Forms/master/Screenshots/TitleBar%20(7).png" height="400" />

```xml
<rf:TitleBar ...>
    <rf:TitleBar.Background>
        <ff:CachedImage 
            Source="https://media.giphy.com/media/U3qYN8S0j3bpK/giphy.gif" 
            HorizontalOptions="Fill" 
            VerticalOptions="Fill" 
            Aspect="AspectFill" 
            HeightRequest="1" />
    </rf:TitleBar.Background>
    ...
</rf:TitleBar>
```

![](https://raw.githubusercontent.com/saeedafshari/RedCorners.Forms/master/Screenshots/AnimatedTitleBar.gif)



### `View ToolBar`

You can assign a `View` to the `ToolBar` property to add buttons and other visual elements on the `ToolBar`. In XAML, if you add an element inside the `TitleBar`, it automatically gets assigned to the `ToolBar`:

```xml
<rf:TitleBar
    Title="Buttoned TitleBar"
    IsBackButtonVisible="True"
    BackgroundColor="#c62828"
    BackCommand="{Static rf:Values.PopCommand}">
    <StackLayout Orientation="Horizontal" Spacing="28" VerticalOptions="Center">
        <rf:ImageButton2 
            Source="menuabout" 
            CommandParameter="About clicked!" 
            Command="{Binding MessageCommand}" 
            HeightRequest="28" 
            WidthRequest="28" />
        <rf:ImageButton2 
            Source="menumap" 
            CommandParameter="Pin clicked!" 
            Command="{Binding MessageCommand}" 
            HeightRequest="28" 
            WidthRequest="28" />
    </StackLayout>
</rf:TitleBar>
```

**Note: Use `rf:ImageButton2` instead of Xamarin.Forms' built-in `ImageButton`. It's much cooler!**

<img src="https://raw.githubusercontent.com/saeedafshari/RedCorners.Forms/master/Screenshots/TitleBar%20(4).png" height="400" />
<img src="https://raw.githubusercontent.com/saeedafshari/RedCorners.Forms/master/Screenshots/TitleBar%20(5).png" height="400" />

### `double ContentHeightRequest`, `Thickness ContentMargin`

`ContentHeightRequest` controls the height of the inside of the `TitleBar`. `ContentMargin` sets the margin of the inside container, and its default is set to `0`:

```xml
<rf:TitleBar
    Title="Custom Height"
    IsBackButtonVisible="True"
    BackgroundColor="#c62828"
    BackCommand="{Static rf:Values.PopCommand}"
    ContentHeightRequest="100" />
```

<img src="https://raw.githubusercontent.com/saeedafshari/RedCorners.Forms/master/Screenshots/TitleBar%20(8).png" height="400" />

### `LayoutOptions VerticalOptions`, `bool FixTopPadding`, `bool FixBottomPadding`

You can move the `TitleBar` anywhere, and one way of doing this is by setting its `VerticalOptions`. If you set `VerticalOptions` to `End` in a `Grid`, you will get a bottom bar.

To compensate for different safe insets on iOS devices (e.g. iPhone X series), you can set `FixTopPadding="True"` if your `TitleBar` is on top, and `FixBottomPadding="True"` if your `TitleBar` is on the bottom:

```xml
<Grid BindingContext="{Reference vm}" RowSpacing="0">
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <rf:HorizontalShadow2 />
    <rf:TitleBar
        Grid.Row="1"
        Title="Bottom TitleBar"
        IsBackButtonVisible="True"
        BackgroundColor="#c62828"
        BackCommand="{Static rf:Values.PopCommand}"
        FixTopPadding="False"
        FixBottomPadding="True">
        <StackLayout Orientation="Horizontal" Spacing="28" VerticalOptions="Center">
            <rf:ImageButton2 Source="menuabout" CommandParameter="About clicked!" Command="{Binding MessageCommand}" HeightRequest="28" WidthRequest="28" />
            <rf:ImageButton2 Source="menumap" CommandParameter="Pin clicked!" Command="{Binding MessageCommand}" HeightRequest="28" WidthRequest="28" />
        </StackLayout>
    </rf:TitleBar>
</Grid>
```

<img src="https://raw.githubusercontent.com/saeedafshari/RedCorners.Forms/master/Screenshots/TitleBar%20(6).png" height="400" />

### `bool? IsBackButtonVisible`, `ImageSource CustomBackImage`

If you wish to use a custom image for the back/menu button, you can set `CustomBackImage` to your image. Otherwise, a default icon (either the hamburger menu or a back arrow) is shown, depending on the value of `IsBackButtonVisible`.

- If `IsBackButtonVisible` is set to `true`, `TitleBar` assumes that it is in a modal page and shows a back arrow icon for the back button.
- If `IsBackButtonVisible` is set to `false`, `TitleBar` assumes that it is in a top-level page and shows a hamburger menu icon for the back button.
- If `IsBackButtonVisible` is not set (default behavior), it looks at the `IsModal` property of the binding context, assuming a `BindableModel` is its view model. Depending on the `IsModal` property, it does one of the above scenarios. If the binding context is not a `BindableModel`, it shows the default icon, which is the back arrow.

### `ICommand BackCommand`, `object BackCommandParameter`

You can use these bindable properties to set the behavior of the back button. For example, to pop a modal page, you can do this:

```xml
<rf:TitleBar
    Title="About"
    IsBackButtonVisible="True"
    BackCommand="{Static rf:Values.PopCommand}" />
```

### `Color TextColor`, `double FontSize`, `string FontFamily`, `FontAttributes FontAttributes`

You can use these bindable properties to customize the appearence of your `TitleBar`'s text.

