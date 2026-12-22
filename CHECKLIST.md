# Dataset review checklist

Use this list before you merge a new dataset file or a pull request.

## 1. File and format

- [ ] The file opens in Excel. It has one sheet named `Sheet1`.
- [ ] Row 1 has the headers: `Hindi`, `English`, `Persian`, `Literal translation`, `Sentiment`.
- [ ] Font is Arial. Row 1 height is 24.
- [ ] Column widths match `Dataset.xlsx` (A 35.75, B 28.88, C 39.63, D 23.75).
- [ ] No merged cells, no autofilter, and no data past column E.

## 2. Rows and text

- [ ] Count the data rows. Write the number in the PR or commit message.
- [ ] No fully blank rows.
- [ ] No duplicate rows (same Hindi and same English).
- [ ] Hindi cells use Devanagari script. Persian cells use Persian script.
- [ ] No junk values: `nbsp`, `?`, `n/a`, `skip`.
- [ ] Sentiment is `positive`, `negative`, `neutral`, or blank.
- [ ] Rows with Hindi and English also have a literal translation and a sentiment.
- [ ] Multi-idiom cells (with `|`) are intentional and listed in the PR.

## 3. Compare with the last version

- [ ] No Persian value from `Dataset_v2.xlsx` is lost.
- [ ] List the new rows.
- [ ] List the removed rows. Check that the content is still in the file under a new Hindi key or a merged row.
- [ ] List the changed cells (Persian, English, literal, sentiment).
- [ ] Check that English and literal translation still match the Hindi idiom. A renamed Hindi key can break the match.

## 4. Before merge

- [ ] The pull request is open and mergeable.
- [ ] Read the PR description.
- [ ] If TSV parts changed, rebuild and check: `cd Dataset_v2 && python3 build_v2.py`.
- [ ] Write down the open issues in the PR or in the review comment.

## 5. After merge

- [ ] Pull `main` to your local folder: `git pull`.
- [ ] Open the new file. Spot-check 5 rows against sources.
- [ ] Check the new file on GitHub with the public link.
