AnimeTaskの使用例を紹介します。  
動きだけでなく、ソースコードの美しさも併せてご覧ください。  
[#AnimeTaskGallery](https://twitter.com/search?q=%23AnimeTaskGallery&src=typed_query&f=live)

## 基本

```csharp
await Easing.Create<OutBounce>(start: -4f, end: 4f, duration: 1f).ToLocalPositionX(rectangle);
await Easing.Create<OutBounce>(to: -4f, duration: 1f).ToLocalPositionX(rectangle);
```

![gif_animation_007](https://user-images.githubusercontent.com/961165/111068779-89ecd200-850d-11eb-8a42-107464bd9d54.gif)
