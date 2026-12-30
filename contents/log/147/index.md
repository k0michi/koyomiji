# today().equals(daysOf(2026).at(-1))

```js
function daysOf(year) {
  const days = [];
  let date = new Temporal.PlainDate(year, 1, 1);

  while (date.year === year) {
    days.push(date);
    date = date.add({ days: 1 });
  }

  return days;
}

function today() {
  return Temporal.Now.plainDateISO();
}
```

とすると、今日は

```js
today().equals(daysOf(2026).at(-1)) // true
```

すなわち、2026年最後の日ですね。

今年は、私生活がひたすらに忙しく、あまり趣味的な時間を取れない一年でした。

来年は学生生活が終わり、お仕事が始まるので、また別の方角で忙しくなるのでしょうけれど……。

しかしもっと趣味的な創作と開発に時間を割けたらいいなと思っているところです。

まずは、修士論文を書き上げる必要があるのですが。