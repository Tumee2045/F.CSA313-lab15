# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

**Овог нэр:** Х.Түмэн-Амгалан  
**Оюутны код:** B232270063  
**GitHub:** Tumee2045  
**Хэлбэр:** ганцаараа (нөөц хувилбар) — self-review + AI review

`results/versions.txt`:

```
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment Temurin-17.0.20.1+1 (build 17.0.20.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.20.1+1 (build 17.0.20.1+1, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Java version: 17.0.20.1, vendor: Eclipse Adoptium
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI (`mvn -B verify`):
1. **Checkstyle** — кодын хэв маяг (`checkstyle.xml`), validate шатанд
2. **Surefire** — нэгжийн тестүүд, test шатанд
3. **JaCoCo** — шугамын хамралт ≥ 80%, verify шатанд

Эхлэлийн байдал (`results/mvn-verify-start.txt`): 0 Checkstyle зөрчил, 4 тест ногоон, хамралтын хаалга давсан, BUILD SUCCESS.

## Хэсэг 1: Branch protection (ruleset `protect-main`)

Settings → Rules → Rulesets, Target: default branch (`main`), Enforcement: Active:

- **Require a pull request before merging** — Required approvals: 0 (ганцаараа; GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй)
- **Require status checks to pass** — `build`; **Require branches to be up to date before merging**
- **Block force pushes**
- **Restrict deletions**
- Зөвшөөрөгдсөн merge арга: Squash
- **Bypass list: хоосон**

`main` руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2-3: PR #1 ба review

PR #1: https://github.com/Tumee2045/F.CSA313-lab15/pull/1 — `multiply`, `divide` + 6 тест (`assertThrows` орсон), CI ногоон (`results/mvn-verify-pr1.txt`: Tests run: 10).

PR нээснээс 1+ цагийн дараа "өөр хүний нүдээр" `review-checklist.md`-ийн дагуу self-review хийж 4 inline сэтгэгдэл бичсэн,
мөн AI (Claude)-д diff-ээ өгч review хийлгэсэн (`review-ai.md`, 6 олдвор).
Олдвор бүрд PR дээр хариулж, зөвшөөрсөнийг шинэ commit-оор засаад (`results/mvn-verify-pr1-fix.txt`: Tests run: 13) squash merge хийсэн.

| # | Олдвор | Эх | Checklist-ийн чиглэл | Авторын хариу |
|---|--------|----|----------------------|---------------|
| 1 | `multiply(Integer.MAX_VALUE, 2)` → `-2` (int overflow) | self + AI | Correctness | Зассан — `Math.multiplyExact` + 2 тест |
| 2 | `divide(Integer.MIN_VALUE, -1)` → overflow | self + AI | Correctness | Зассан — тусгай шалгалт, `ArithmeticException` + тест |
| 3 | Javadoc сөрөг тоог 0 руу таслахыг хэлэхгүй (`divide(-7, 2) == -3`) | self + AI | Readability | Зассан — Javadoc нэмсэн |
| 4 | Тестүүд хязгаарын утга (`MAX_VALUE`/`MIN_VALUE`) шалгадаггүй | self | Tests | Зассан — 3 хязгаарын тест |
| 5 | 0-д хуваахад `ArithmeticException` шидэх нь жишиг | AI | Design | Няцаасан — `IllegalArgumentException` санаатай сонголт, PR тайлбар ба тесттэй нийцтэй |
| 6 | Аргуудыг `static` болгох | AI | Design | Няцаасан (худал дохио) — `add`/`subtract` instance арга, API тогтворгүй болно |
| 7 | Алдааны мессеж дотоод мэдээлэл задруулна | AI | Security | Няцаасан (худал дохио) — мессеж "0-д хуваах боломжгүй", дотоод мэдээлэлгүй |

AI-ийн 6 олдвороос 3 нь бодит, 3 нь худал дохио / амтын асуудал байсан.

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

PR #2: https://github.com/Tumee2045/F.CSA313-lab15/pull/2 — 3 commit, Checks түүх: улаан → улаан → ногоон.

**Commit 1 — `feat: percent (deliberately bad)`** — Checkstyle улаан (`results/pr2-1-checkstyle.txt`), CI логийн гол мөрүүд:

```
[ERROR] Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal ...maven-checkstyle-plugin:3.3.1:check (checkstyle-check) ...: You have 6 Checkstyle violations.
```

**Commit 2 — `style: percentOf naming, braces and spacing (no tests yet)`** — JaCoCo улаан (`results/pr2-2-coverage.txt`):

```
[INFO] You have 0 Checkstyle violations.
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Удирдамжид 0.70 гэж бичсэн ч энд 0.75 гарсан: PR #1-ийн review-ийн засвар `Calculator`-т тесттэй 2 мөр
(overflow шалгалт) нэмсэн тул нийт хамрагдсан мөрийн тоо өссөн. Тестгүй 3 мөр хаалгыг унагаахад хангалттай хэвээр.

**Commit 3 — `test: percentOf tests including b == 0`** — 3 тест (b == 0 орсон), ногоон (`results/pr2-3-green.txt`: Tests run: 16, All coverage checks have been met, BUILD SUCCESS).

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven lifecycle нь шатуудыг дарааллаар ажиллуулдаг:
`validate → compile → test → package → verify`. Checkstyle `validate` шатанд холбогдсон тул зөрчил олмогц build
тэнд зогсож, дараагийн шатууд (тест, `verify` шатны JaCoCo `check`) огт ажиллаагүй. Тиймээс хаалгууд нэг нэгээрээ
харагддаг: хэв маягийг засахад л тест, хамралтын шат хүртэл явж, хамралтын алдаа ил гарсан.

## Дүгнэлт

Review нь CI-ийн барьж чадахгүй алдааг олсон: PR #1-ийн CI ногоон, хамралт 80%-иас дээш байсан ч `multiply`, `divide` хоёулаа
`Integer.MAX_VALUE`, `Integer.MIN_VALUE` дээр чимээгүй буруу утга буцааж байсан — тест хязгаарын утгыг шалгаагүй л бол CI үүнийг мэдэх боломжгүй.
Харин CI хүн амархан алгасдаг зүйлийг найдвартай барьсан: нэршил, `{}`-гүй if, операторын зай зэрэг 6 хэв маягийн зөрчил,
тестгүй 3 мөрийг механикаар илрүүлж, merge товчийг түгжсэн.
AI review хурдан бөгөөд бодит 2 overflow-г олсон ч олдворын хагас нь худал дохио байсан тул олдвор бүрийг жишээ оролтоор шалгах шаардлагатай байлаа.
PR-ууд жижиг (≈60-80 мөр) байсан нь review-г 1 цаг хүрэхгүй хугацаанд мөр бүрээр нь хийх боломж олгосон — "жижиг PR, түргэн эргэлт" зарчим ажилласан.
Branch protection нь энэ бүх процессыг заавал дагахаар болгосон: шууд push татгалзагдаж, ногоон CI-гүй PR merge хийгдэхгүй.
Курсын төсөлд би feature бүрийг тусдаа branch, PR болгож, хамтрагчаараа (эсвэл checklist-ээр) review хийлгээд, CI-ийн гурван хаалгыг заавал давуулах байдлаар хэрэглэнэ.
