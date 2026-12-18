# PR #1 — AI review (Claude, Anthropic)

**PR:** https://github.com/Tumee2045/F.CSA313-lab15/pull/1 — `feat: multiply and divide with tests`
**Хэрэгсэл:** Claude (Anthropic) — PR-ын diff (`git diff main...feature/multiply-divide`) болон `review-checklist.md`-ийг өгч, 6 чиглэлээр review хийлгэсэн.

**Ашигласан prompt:**

```
Чи Java код review хийгч. Доорх PR-ын diff-ийг review-checklist.md-ийн
6 чиглэлээр (Correctness, Tests, Readability, Security, Design, Process) шалга.
Олдвор бүрт: файл:мөр, чиглэл, ноцтой байдал (high/medium/low),
асуудлыг баталгаажуулах жишээ оролт, санал болгох засвар.
Эргэлзсэн зүйлээ асуулт хэлбэрээр бич.
<diff>
```

## AI-ийн олдворууд ба миний шийдвэр

AI 6 олдвор өгсөн. Олдвор бүрийг жишээ оролтоор өөрөө шалгаж, хүлээж авах эсэхийг шийдсэн.

| # | Файл:мөр | Чиглэл | AI-ийн олдвор | Шалгалт | Шийдвэр |
|---|----------|--------|---------------|---------|---------|
| 1 | Calculator.java:23 | Correctness | `a * b` int overflow-г чимээгүй өнгөрөөнө | `multiply(Integer.MAX_VALUE, 2)` → `-2` (буруу) | **Хүлээж авсан** — `Math.multiplyExact` + тест |
| 2 | Calculator.java:35 | Correctness | `divide(Integer.MIN_VALUE, -1)` overflow | → `-2147483648` (буруу, +2147483648 байх ёстой) | **Хүлээж авсан** — тусгай шалгалт + `ArithmeticException` + тест |
| 3 | Calculator.java:27 | Readability | Javadoc нь сөрөг тоог 0 руу таслана гэдгийг хэлэхгүй | `divide(-7, 2)` → `-3` (−4 биш) | **Хүлээж авсан** — Javadoc-д нэмсэн |
| 4 | Calculator.java:33 | Design | 0-д хуваахад `ArithmeticException` шидэх нь Java-гийн жишиг | — | **Татгалзсан** — PR-ын тайлбар болон тест `IllegalArgumentException`-ийг санаатайгаар сонгосон (буруу оролт = аргументын алдаа); дүрэм зөрчөөгүй |
| 5 | Calculator.java:22,31 | Design | Аргуудыг `static` болговол дуудахад хялбар | — | **Татгалзсан (худал дохио)** — одоо байгаа `add`/`subtract` instance арга; зөвхөн 2-ыг нь static болговол API тогтворгүй болно |
| 6 | Calculator.java:33 | Security | Алдааны мессеж дотоод мэдээлэл задруулж магадгүй | Мессеж: "0-д хуваах боломжгүй" | **Татгалзсан (худал дохио)** — мессежид stack, зам, нууц мэдээлэл алга |

## Дүгнэлт

- 6 олдвороос 3 нь бодит (50%), 3 нь худал дохио эсвэл амтын асуудал байлаа.
  Checklist-ийн "~25% нь худал дохио" гэсэн санамжаас ч өндөр — AI-ийн олдвор бүрийг шалгах шаардлагатай.
- Бодит 2 алдаа (overflow) нь хязгаарын утга (`Integer.MAX_VALUE`, `Integer.MIN_VALUE`) — миний тестүүд зөвхөн жижиг тоог шалгасан тул CI ногоон байсан ч алдааг барьж чадаагүй.
  Энэ нь "CI ногоон = код зөв" биш гэдгийг харуулж байна.
- Хүлээж авсан 3 олдворыг `fix: review findings` commit-оор зассан, тус бүрд тест нэмсэн.
