AnimeTaskの使用例を紹介します。  
動きだけでなく、ソースコードの美しさも併せてご覧ください。  
[#AnimeTaskGallery](https://twitter.com/search?q=%23AnimeTaskGallery&src=typed_query&f=live)

## 点滅

```csharp
while (true)
{
    await Easing.Create<InCubic>(to: 0f, duration: 0.3f).ToColorA(rectangle);
    await Easing.Create<OutCubic>(to: 1f, duration: 0.3f).ToColorA(rectangle);
}
```

![gif_animation_003](https://user-images.githubusercontent.com/961165/111151708-2c22bd80-85d3-11eb-84e6-da377f662a21.gif)

## 回転

```csharp
await UniTask.WhenAll(
    Enumerable.Range(1, 8)
        .Select(async i =>
        {
            var disc = prefabs.CreateDisc(new Vector3(0f, 3f));
            await Anime.Delay(i * 0.1f);
            await Easing.Create<InOutCubic>(0.0f, Mathf.PI * 2.0f, 2f)
                .Convert(x => new Vector3(Mathf.Sin(x), Mathf.Cos(x), 0.0f) * 3.0f)
                .ToLocalPosition(disc);
        })
);
```

![gif_animation_010](https://user-images.githubusercontent.com/961165/111069877-7abc5300-8512-11eb-90cd-3035e0369e13.gif)

## 基本

```csharp
await Easing.Create<OutBounce>(start: -4f, end: 4f, duration: 1f).ToLocalPositionX(rectangle);
await Easing.Create<OutBounce>(to: -4f, duration: 1f).ToLocalPositionX(rectangle);
```

![gif_animation_007](https://user-images.githubusercontent.com/961165/111068779-89ecd200-850d-11eb-8a42-107464bd9d54.gif)
