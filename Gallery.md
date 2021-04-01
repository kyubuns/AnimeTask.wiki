AnimeTaskの使用例を紹介します。  
動きだけでなく、ソースコードの美しさも併せてご覧ください。  
[#AnimeTaskGallery](https://twitter.com/search?q=%23AnimeTaskGallery&src=typed_query&f=live)

「AnimeTaskでこういうアニメーションはどう書くの？」  
「こういうのは出来るの？」  
というお題、挑戦状、受付中です。  
[twitterへのリプライ](https://twitter.com/kyubuns)か、[メッセージフォーム](https://kyubuns.dev/message.html)からどうぞ。

# LICENSE

[MIT LICENSE](https://github.com/kyubuns/AnimeTask/blob/main/LICENSE) will be applied to this code as well as the AnimeTask itself.

## マップ名表示

![gif_animation_036](https://user-images.githubusercontent.com/961165/113364052-7d7dcb80-938d-11eb-97ac-b7ffb46dc9d4.gif)

```csharp
await UniTask.WhenAll(
    Easing.Create<InQuart>(start: 0f, end: 1f, duration: 0.2f).ToLocalScaleY(square),
    Easing.Create<InQuart>(start: 0f, end: 1f, duration: 0.2f).ToColorA(square)
);

await Easing.Create<InQuart>(to: 30f, duration: 0.5f).ToAnchoredPositionX(text);
await Easing.Create<Linear>(to: -30f, duration: 1f).ToAnchoredPositionX(text);
await Easing.Create<OutQuart>(to: -2000f, duration: 0.5f).ToAnchoredPositionX(text);

await UniTask.WhenAll(
    Easing.Create<OutQuart>(start: 1f, end: 0f, duration: 0.2f).ToLocalScaleY(square),
    Easing.Create<OutQuart>(start: 1f, end: 0f, duration: 0.2f).ToColorA(square)
);
```

## スロット

![gif_animation_024](https://user-images.githubusercontent.com/961165/113223954-49d76e80-92c5-11eb-86e2-0aabc4363dc1.gif)

```csharp
foreach (var text in texts)
{
    var cancellationToken = text.GetAnimationCanceller().Token;
    UniTask.Create(async () =>
    {
        while (true)
        {
            cancellationToken.ThrowIfCancellationRequested();
            text.text = Random.Range(0, 10).ToString();
            await UniTask.Yield(cancellationToken: cancellationToken);
        }
    }).Forget();
}

await Anime.Delay(1f);

foreach (var text in texts)
{
    text.GetAnimationCanceller().Cancel();
    text.color = prefabs.White;
    text.text = Random.Range(0, 10).ToString();
    await Easing.Create<InQuart>(to: 1.5f, duration: 0.1f)
        .Concat(Easing.Create<OutQuart>(to: 1f, duration: 0.1f))
        .ToLocalScale(text);
    await Anime.Delay(1f);
}
```

## FIRST

![gif_animation_040](https://user-images.githubusercontent.com/961165/113072188-6ca04f00-9201-11eb-9a34-0f4ab3a1dad6.gif)

```csharp
await Easing.Create<OutQuart>(to: 1f, duration: 0.3f).ToLocalScaleY(one);
await Anime.Delay(0.2f);
await Easing.Create<InOutQuart>(to: 0.3f, duration: 0.3f).ToLocalScale(one);
await Anime.Delay(0.2f);

await UniTask.WhenAll(
    Easing.Create<OutQuart>(to: -200f, duration: 0.3f).ToLocalPositionX(one),
    UniTask.Create(async () =>
    {
        await Anime.Delay(0.1f);
        f.color = r.color = Color.white;
        await UniTask.WhenAll(
            Easing.Create<OutQuart>(start: -250f, end: -400f, duration: 0.1f).ToLocalPositionX(f),
            Easing.Create<OutQuart>(start: -150f, end: 0f, duration: 0.1f).ToLocalPositionX(r)
        );
        await Anime.Delay(0.05f);
        s.color = Color.white;
        await Easing.Create<OutQuart>(start: 150f, end: 200f, duration: 0.05f).ToLocalPositionX(s);
        t.color = Color.white;
        await Easing.Create<OutQuart>(start: 350f, end: 400f, duration: 0.05f).ToLocalPositionX(t);
    })
);
```

## サークルメニュー

![gif_animation_014](https://user-images.githubusercontent.com/961165/112911777-1368ea80-9131-11eb-8f20-eec29b0f067e.gif)

```csharp
async UniTask Animation(Disc disc, int i, float start, float end)
{
    await Easing.Create<InOutQuart>(start, end, duration: 1f)
        .Convert(x =>
        {
            var r = x * Mathf.PI + (Mathf.PI * 2.0f / 8f) * i;
            return new Vector3(Mathf.Sin(r), Mathf.Cos(r), 0.0f) * x * 3f;
        })
        .ToLocalPosition(disc);
}

var discs = Enumerable.Range(0, 8).Select(x => prefabs.CreateDisc()).ToArray();
await UniTask.WhenAll(discs.Select((disc, i) => Animation(disc, i, start: 0f, end: 1f)));
await UniTask.Delay(TimeSpan.FromSeconds(0.25));
await UniTask.WhenAll(discs.Select((disc, i) => Animation(disc, i, start: 1f, end: 0f)));
await UniTask.Delay(TimeSpan.FromSeconds(0.25));
```

## 重力

![gif_animation_037](https://user-images.githubusercontent.com/961165/112774258-105bf480-9074-11eb-87d6-608087212327.gif)

```csharp
await Enumerable.Range(0, 32).Select((x, i) => UniTask.Create(async () =>
{
    await Anime.Delay(i * 0.1f);
    var disc = prefabs.CreateDisc(Vector3.zero);
    await Moving.Gravity(
        velocity: new Vector3(Random.Range(-xRange, xRange), Random.Range(yRangeMin, yRangeMax)),
        acceleration: Vector3.down * 9.8f,
        duration: 3f
    ).ToLocalPosition(disc);
}));
```

## ランダム

![gif_animation_038](https://user-images.githubusercontent.com/961165/112734858-a49e5c80-8f8b-11eb-9c36-8c2c6aad7282.gif)

```csharp
public class RandomMoveAnimator : IAnimator<Vector3>
{
    public (Vector3, float) Update(float time)
    {
        const float duration = 2f;
        var value = Random.insideUnitCircle;
        return (value, Mathf.Min(time, duration));
    }
}

var disc = prefabs.CreateDisc(Vector3.zero);
await new RandomMoveAnimator().ToLocalPosition(disc);
```

## 画面転換-ブロック

![gif_animation_019](https://user-images.githubusercontent.com/961165/112702045-9a218b80-8ed5-11eb-9288-1388d32d1cd5.gif)

```csharp
var blocks = Enumerable.Range(-5, 10).SelectMany(x =>
{
    return Enumerable.Range(-4, 8).Select(y =>
    {
        return prefabs.CreateSquare(new Vector3(x, y, 0f));
    });
}).ToArray();

var closeAnimation = Easing.Create<OutElastic>(start: 0f, end: 1f, duration: 1f);
await blocks.Shuffle().Select((x, i) => Animator.Delay<float>(i * 0.03f).Concat(closeAnimation).ToLocalScale(x));

var openAnimation = Easing.Create<OutQuart>(start: 1f, end: 0f, duration: 1f);
await blocks.Shuffle().Select((x, i) => Animator.Delay<float>(i * 0.03f).Concat(openAnimation).ToLocalScale(x));
```

## アクションゲーム風ダメージ表示

![gif_animation_027](https://user-images.githubusercontent.com/961165/112554381-84df2b00-8e09-11eb-9e2b-4a1a8c14fbc6.gif)

```csharp
await Enumerable.Range(0, 8).Select(x =>
    UniTask.Create(async () =>
    {
        await Anime.Delay(Random.Range(0, 1f));

        var position = Random.insideUnitCircle * 300f;
        var text = prefabs.CreateText(Random.Range(1, 100).ToString(), position);
        text.fontSize = 40;
        await Easing.Create<InQuart>(start: 1.5f, end: 1.0f, duration: 0.2f).ToLocalScale(text);
        await Anime.Delay(0.8f);
        await UniTask.WhenAll(
            Easing.Create<Linear>(to: position.y + 60f, duration: 0.2f).ToLocalPositionY(text),
            Easing.Create<Linear>(to: 0f, duration: 0.2f).ToColorA(text)
        );
    })
);
```

## RPGのダメージ表記

![gif_animation_035](https://user-images.githubusercontent.com/961165/112400131-08861280-8d4b-11eb-845f-c179ac01b7e8.gif)

```csharp
await texts.Select((text, i) => UniTask.Create(async () =>
{
    await Anime.Delay(i * 0.1f);
    await Easing.Create<OutQuart>(to: 125f, duration: 0.1f).ToLocalPositionY(text);
    await Easing.Create<OutBounce>(to: 0f, duration: 0.3f).ToLocalPositionY(text);
}));
```

## 距離から移動時間計算

![gif_animation_020](https://user-images.githubusercontent.com/961165/112236460-e07fac00-8c83-11eb-9d05-b2e26e3caafd.gif)

```csharp
await rectangles.Select(
    rectangle => Easing.Create<OutQuart>(Vector3.zero, duration: l => l / 10f).ToLocalPosition(rectangle)
);

await UniTask.Delay(TimeSpan.FromSeconds(0.2));

await rectangles.Zip(randomPositions, ValueTuple.Create).Select(
    x => Easing.Create<OutQuart>(x.Item2, duration: l => l / 10f).ToLocalPosition(x.Item1)
);

await UniTask.Delay(TimeSpan.FromSeconds(0.2));
```

## ダメージ量が見えるHPゲージ

![gif_animation_023](https://user-images.githubusercontent.com/961165/112076173-481ef400-8bbd-11eb-94d6-c32e14ef077d.gif)

```csharp
var hp = new FloatReactiveProperty(maxHp);
var displayHp = new FloatReactiveProperty(hp.Value);

hp.Zip(hp.Skip(1), ValueTuple.Create).SubscribeTask(async (x, cancellationToken) =>
{
    displayHp.Value = x.Item1;
    await UniTask.Delay(TimeSpan.FromSeconds(0.2f), cancellationToken: cancellationToken);
    await Easing.Create<Linear>(to: x.Item2, duration: 0.4f).ToReactiveProperty(displayHp, cancellationToken);
});

hp.Subscribe(x => image.fillAmount = x / maxHp).AddTo(image);
displayHp.Subscribe(x => red.fillAmount = x / maxHp).AddTo(red);

await Anime.Delay(0.3f);

hp.Value = 80;
await Anime.Delay(0.9f);

hp.Value = 50;
await Anime.Delay(0.9f);

hp.Value = 0;
await Anime.Delay(0.9f);

hp.Value = 100;
await Anime.Delay(0.9f);
```

## タイトル画面

![gif_animation_022](https://user-images.githubusercontent.com/961165/111925913-ffe4d080-8aed-11eb-81ac-bc3ff1c057de.gif)

```csharp
await texts.Select((text, i) => UniTask.Create(async () =>
{
    var y = startY - i * spacing;
    await UniTask.Delay(TimeSpan.FromSeconds(i * 0.2f));
    await UniTask.WhenAll(
        Easing.Create<OutQuart>(start: y - 200f, end: y, duration: 1f).ToAnchoredPositionY(text),
        Easing.Create<OutQuart>(start: 0f, end: 1f, duration: 1f).ToColorA(text)
    );
}));

await UniTask.Delay(TimeSpan.FromSeconds(1));
await Easing.Create<InQuart>(start: 0f, end: 1f, duration: 0.5f).ToColorA(square);

foreach (var text in texts) GameObject.Destroy(text);

await UniTask.Delay(TimeSpan.FromSeconds(0.5));
await Easing.Create<OutQuart>(start: 1f, end: 0f, duration: 0.5f).ToColorA(square);
```

## しゅわしゅわ

![gif_animation_016](https://user-images.githubusercontent.com/961165/111890646-cac57900-8a2e-11eb-9430-7b7831e7c441.gif)

```csharp
await Enumerable.Range(0, 256).Select(async i =>
{
    var disc = prefabs.CreateDisc();
    var r = Random.Range(0f, Mathf.PI * 2f);
    var x = Random.Range(-6f, 6f);
    var startY = Random.Range(-12f, -7f);
    var endY = Random.Range(2f, 8f);
    var duration = Random.Range(2f, 4f);
    await UniTask.WhenAll(
        Easing.Create<InQuart>(start: r, end: r + Mathf.PI * 2f, duration).Convert(p => Mathf.Sin(p) + x).ToLocalPositionX(disc),
        Easing.Create<InQuart>(start: startY, end: endY, duration).ToLocalPositionY(disc),
        Easing.Create<InQuart>(start: 1f, end: 0f, duration).ToColorA(disc)
    );
});
```

## サムネイル

![gif_animation_015](https://user-images.githubusercontent.com/961165/111858073-6b596180-8979-11eb-985f-b180b1e29f45.gif)

```csharp
var animations = new List<UniTask>();
for (var x = 0; x < 8; ++x)
{
    for (var y = 0; y < 6; ++y)
    {
        var rectangle = prefabs.CreateRectangle(
            position: new Vector3(x * (width + margin), -y * (height + margin), 0f),
            size: new Vector2(baseSize, baseSize)
        );

        var delay = TimeSpan.FromSeconds((x + y) * 0.1f);
        animations.Add(UniTask.Create(async () =>
        {
            await UniTask.Delay(delay);
            await UniTask.WhenAll(
                Easing.Create<OutBounce>(width, 0.5f).ToLocalScaleX(rectangle),
                Easing.Create<OutBounce>(height, 0.5f).ToLocalScaleY(rectangle)
            );
            await UniTask.Delay(TimeSpan.FromSeconds(1));
            await UniTask.WhenAll(
                Easing.Create<InQuart>(baseSize, 0.5f).ToLocalScaleX(rectangle),
                Easing.Create<InQuart>(baseSize, 0.5f).ToLocalScaleY(rectangle)
            );
        }));
    }
}
await animations;
```

## アイコンメニュー

![gif_animation_018](https://user-images.githubusercontent.com/961165/111719606-9079a180-889f-11eb-8583-7e0aac160f36.gif)

```csharp
IEnumerable<UniTask> MenuCategoryAnimation(Vector1EasingAnimator baseAnimation)
{
    return categories.Select((x, i) =>
    {
        var distance = (i + 1) * 1.5f;
        return baseAnimation
            .Convert(d => startX + Mathf.Min(d, distance))
            .ToLocalPositionX(x);
    });
}

var maxDistance = (categoryNum + 1) * 1.5f;
var openAnimation = Easing.Create<InOutQuart>(start: 0f, end: maxDistance, duration: 0.6f);
await MenuCategoryAnimation(openAnimation);

await UniTask.Delay(TimeSpan.FromSeconds(0.4));

var closeAnimation = Easing.Create<InOutQuart>(start: maxDistance, end: 0f, duration: 0.6f);
await MenuCategoryAnimation(closeAnimation);

await UniTask.Delay(TimeSpan.FromSeconds(0.4));
```

## ボタン

![gif_animation_017](https://user-images.githubusercontent.com/961165/111553746-55f10580-87c8-11eb-872f-6c5aa2b0ae9c.gif)

```csharp
await Easing.Create<InQuart>(to: 0.8f, duration: 0.1f).ToLocalScale(button);
await UniTask.Delay(TimeSpan.FromSeconds(0.5));
await Easing.Create<OutElastic>(to: 1f, duration: 0.4f).ToLocalScale(button);
```

## 動きの合成

![gif_animation_013](https://user-images.githubusercontent.com/961165/111398263-7bb5d600-8706-11eb-9252-e18b33f131e4.gif)

```csharp
await Easing.Create<OutQuad>(start: -9f, end: -4f, duration: 0.5f).ToLocalPositionX(rectangle);
await UniTask.WhenAll(
    Easing.Create<InQuad>(start: -4f, end: 4f, duration: 0.5f).ToLocalPositionX(rectangle),
    Easing.Create<InQuad>(start: 1f, end: 0.5f, duration: 0.5f).ToLocalScaleX(rectangle),
    Easing.Create<InQuad>(start: 1f, end: 4f, duration: 0.5f).ToLocalScaleY(rectangle)
);
await Easing.Create<InQuad>(start: 4f, end: 9f, duration: 0.5f).ToLocalPositionX(rectangle);
```

## スコア表示

![gif_animation_012](https://user-images.githubusercontent.com/961165/111242551-bd7d4880-8642-11eb-85c8-5f27e3c8a971.gif)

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

## 点滅

![gif_animation_003](https://user-images.githubusercontent.com/961165/111151708-2c22bd80-85d3-11eb-84e6-da377f662a21.gif)

```csharp
while (true)
{
    await Easing.Create<InCubic>(to: 0f, duration: 0.3f).ToColorA(rectangle);
    await Easing.Create<OutCubic>(to: 1f, duration: 0.3f).ToColorA(rectangle);
}
```

## 回転

![gif_animation_010](https://user-images.githubusercontent.com/961165/111069877-7abc5300-8512-11eb-90cd-3035e0369e13.gif)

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

## 基本

![gif_animation_007](https://user-images.githubusercontent.com/961165/111068779-89ecd200-850d-11eb-8a42-107464bd9d54.gif)

```csharp
await Easing.Create<OutBounce>(start: -4f, end: 4f, duration: 1f).ToLocalPositionX(rectangle);
await Easing.Create<OutBounce>(to: -4f, duration: 1f).ToLocalPositionX(rectangle);
```
