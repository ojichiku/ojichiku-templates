# 日付連動ガントチャート / Project schedule

| 言語 / Language | 見本 / Example | 空欄版 / Blank workbook | 印刷イメージ / Print preview |
| --- | --- | --- | --- |
| 日本語 | [7作業の記入例](sample-ja.xlsx) | [自分の予定を入力](template-ja.xlsx) | [A3横の完成見本](preview-ja.png) |
| English | [Seven sample tasks](sample-en.xlsx) | [Start your schedule](template-en.xlsx) | [A3 landscape preview](preview-en.png) |

## 日本語版の最初の3操作

1. **帯を延ばす。** 記入例の「仕様確認」の終了日（D8）を2027/06/04から2027/06/05に変更します。日数が3から4になり、緑の帯が土曜日まで延びます。進捗率は作業の担当者が入力する値で、帯は予定期間を表します。
2. **作業を追加する。** 見本の最初の空き行（14行目）の青い欄に、作業名・担当・開始日・終了日・進捗率を入力します。開始・終了を同じ日にすると1日の予定です。進捗率は「50%」のように入力します。
3. **別の期間を見る。** 表示開始日（C2）を2027/06/15に変えると、6月15日から7月12日の28日間に切り替わり、「引き渡し準備」の最終日も見えます。自分の予定を書くときは空欄版を使ってください。空欄版のC2は初期状態で今日の日付を表示し、日付で上書きすると固定できます。

1シートにつき24作業（7～30行目）。日数は土日を含む暦日です。終了日が開始日より前なら「終了日を確認」、片側が空欄なら「日付を入力」と表示します。進捗100%は「完了」、今日より前に終了予定で未完了なら「期限超過」です。印刷設定はA3横1ページです。

## First three steps

1. **Extend a bar.** Open the English sample. Change the end date for “Review requirements” (D8) from 4 June 2027 to 5 June 2027. The duration changes from three to four calendar days and the bar extends through Saturday.
2. **Add a task.** In the first empty sample row (row 14), enter a task, owner, start date, end date and progress in the blue cells. Use the same start and end date for a one-day task. Enter progress as a percentage, for example 50%.
3. **Move the window.** Set C2 to 15 June 2027. The calendar now spans 15 June to 12 July, showing the end of “Prepare handover”. Use the blank workbook for your own schedule. Its window starts on today's date until you enter a fixed date in C2.

Each sheet has 24 task rows and displays 28 days at a time. Missing or reversed dates show a text prompt. A task at 100% is complete. An unfinished task whose end date has passed is overdue. Print on one A3 landscape page.
