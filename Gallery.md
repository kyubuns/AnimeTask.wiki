AnimeTaskの使用例を紹介します。  
動きだけでなく、ソースコードの美しさも併せてご覧ください。  
[#AnimeTaskGallery](https://twitter.com/search?q=%23AnimeTaskGallery&src=typed_query&f=live)

「AnimeTaskでこういうアニメーションはどう書くの？」  
「こういうのは出来るの？」  
というお題、挑戦状、受付中です。  
[twitterへのリプライ](https://twitter.com/kyubuns)か、[メッセージフォーム](https://kyubuns.dev/message.html)からどうぞ。

## 動きの合成

```csharp
await Easing.Create<OutQuad>(start: -9f, end: -4f, duration: 0.5f).ToLocalPositionX(rectangle);
await UniTask.WhenAll(
    Easing.Create<InQuad>(start: -4f, end: 4f, duration: 0.5f).ToLocalPositionX(rectangle),
    Easing.Create<InQuad>(start: 1f, end: 0.5f, duration: 0.5f).ToLocalScaleX(rectangle),
    Easing.Create<InQuad>(start: 1f, end: 4f, duration: 0.5f).ToLocalScaleY(rectangle)
);
await Easing.Create<InQuad>(start: 4f, end: 9f, duration: 0.5f).ToLocalPositionX(rectangle);
```

![gif_animation_013](https://user-images.githubusercontent.com/961165/111398263-7bb5d600-8706-11eb-9252-e18b33f131e4.gif)

## スコア表示

```csharp
var score = new IntReactiveProperty(0);
score.SubscribeToText(targetText, x => $"Target: {x:0000}");

var displayScore = new FloatReactiveProperty(0f);
displayScore.SubscribeToText(scoreText, x => $"Score: {x:0000}");

score.SubscribeTask(async (x, cancellationToken) =>
{
    await Easing.Create<Linear>(to: x, duration: 0.5f).ToReactiveProperty(displayScore, cancellationToken);
});

await Anime.Delay(0.5f);

score.Value = 100;
await Anime.Delay(0.75f);

score.Value = 1000;
await Anime.Delay(0.75f);

score.Value = 5000;
await Anime.Delay(0.3f);

score.Value = 0;
await Anime.Delay(0.5f);
```

![gif_animation_012](https://user-images.githubusercontent.com/961165/111242551-bd7d4880-8642-11eb-85c8-5f27e3c8a971.gif)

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
