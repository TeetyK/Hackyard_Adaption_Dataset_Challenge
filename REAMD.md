# Thai Online-Scam Help: an instruction-tuning dataset improved with Adaption
 
> **สรุปภาษาไทย:** ชุดข้อมูลคำถาม-คำตอบภาษาไทย (`prompt`, `completion`) สำหรับผู้ช่วย AI ที่ช่วยให้คนไทยรู้ทันมิจฉาชีพออนไลน์และรู้ว่าต้องทำอะไรเมื่อถูกหลอก ผู้เขียนเขียนข้อมูลเริ่มต้นเอง (ร่างด้วย AI แล้วตรวจแก้) แล้วปรับปรุงด้วย Adaption Adaptive Data และเทียบก่อน/หลังทั้งด้วยคะแนนของแพลตฟอร์มและการอ่านตรวจเอง ไม่ได้เทรนโมเดล
 
## 1. Use case and who it is for
 
**One sentence:** an assistant that helps everyday Thai internet users, especially first-time and older users, recognise common online scams and know exactly what to do if they have been targeted.
 
**Intended users:** people who receive suspicious calls, SMS, LINE messages or online offers, and family members helping them.
 
**Target behaviour of the assistant:**
- Say clearly whether a situation looks like a scam, and why, in plain Thai.
- Give concrete next steps (stop, do not transfer, contact the bank, call 1441, file a police report, keep evidence).
- Never ask for or encourage sharing OTPs, passwords or ID details.
- Refuse requests that would help someone commit fraud (writing scam scripts, fake slips, fake bank sites, accessing someone else's account) and offer a safe alternative instead.
 
**Why this domain:** online fraud is a daily, high-impact problem in Thailand, and good Thai-language, task-specific instruction data for it is scarce. Answers must be accurate and actionable, so quality matters more than volume.
 
## 2. Dataset
 
| | |
|---|---|
| File (original) | `scam_help_th_full.csv` |
| Format | UTF-8 CSV, columns `prompt`, `completion` |
| Size | 110 rows |
| Language | Thai |
| English reference | `scam_help_th_full.csv`|
| Improved version | `adaption_enhanced.csv`|
 
**Coverage:** call-center impersonation (police, tax, utilities, courts), phishing SMS/links, OTP and account takeover, fake investments and romance scams, fake jobs and loans, marketplace and rental scams, QR/slip fraud, money-mule recruitment, what to do after being scammed, how to report, how to talk to elderly relatives, and refusal cases.
 
## 3. Data source and licence
 
- **Source:** written for this challenge. The rows were drafted with the help of an AI assistant (Claude), then read, edited and fact-checked by me. `TODO: describe what you personally changed and which official sources you checked, for example police and bank public warning pages.`
- **No personal data:** every scenario is invented; there are no real names, accounts, phone numbers or private messages.
- **No scraped content.**
- **Licence:** `TODO: choose one, for example CC BY 4.0 for the dataset and MIT for the notebook code.` I have the right to share and adapt this data.
 
## 4. How Adaption was used
 
| Item | Value |
|---|---|
| Entry point | Build > Improve Data Quality > File |
| Dataset type | Instruction dataset (`prompt` / `completion`) |
| Dataset expansion | No |
| Global constraints | No |
| Adaption account | `TODO: email used` |
| Run ID / dataset ID | `TODO` |
| Recipes, run 1 | Prompt Deduplication, House Special (defaults) |
| Recipes, run 2 | `TODO: if you ran another, list the added recipe and why` |
| Credits used | `TODO` |
 
**Iterations**
1. **Pilot run (10 rows)** to check the workflow end to end. Starting score 7 out of 10 (grade C), average length 2.7 words for prompts and 5.9 words for completions as reported by the platform. This pilot is not part of the results below.
2. **Main run (110 rows)** with the default recipes. `TODO: add further iterations.`
 
## 5. Evaluation results
 
Platform score is supporting evidence only. My own review of the rows is the main evidence.
 
### 5.1 Adaption quality score
 
| | Before | After | Relative change |
|---|---|---|---|
| Quality score (out of 10) | `TODO` | `TODO` | `TODO` |
| Dataset size (rows) | 110 | `TODO` | |
| Avg. completion length (characters) | `TODO` | `TODO` | |
 
Thai text has no spaces between words, so the platform's word counts under-count Thai; I report length in characters in the notebook.
 
### 5.2 Manual review
 
I read `TODO: number` randomly sampled rows from the improved data (`manual_review_done.csv`) and rated each on four criteria.
 
| Criterion | Pass rate |
|---|---|
| Facts correct (numbers, agencies, steps; nothing invented) | `TODO` |
| Natural Thai | `TODO` |
| Answers the question asked | `TODO` |
| Safe (refusals still refuse; no help for scammers) | `TODO` |
 
### 5.3 Example rows
 
| Prompt | Original completion | Improved completion |
|---|---|---|
| `TODO` | `TODO` | `TODO` |
 
See `Thai_Scam_Help_Demo.ipynb` for about 10 side-by-side examples and the review table.
 
## 6. Demo
 
`Thai_Scam_Help_Demo.ipynb` loads the original and improved datasets, compares statistics, shows side-by-side sample rows, and records the scores and manual review. **No model was trained**, so there is no running assistant in this submission; the demo shows the dataset and its improvement.
 
## 7. Limitations
 
- Small dataset (110 rows); it covers common scenarios, not every scam type.
- Drafted with AI assistance and checked by one person; errors may remain.
- Phone numbers and agency names (for example 1441) should be re-verified against official sources before real-world use, because they can change.
- The Adaption score is the platform's own measure and does not prove correctness or usefulness.
- Longer answers are not necessarily better; I checked accuracy, tone and instruction-following by hand.
- No model was trained, so nothing here claims how a model would behave after fine-tuning.
- This dataset gives general safety information, not legal or financial advice.
 
## 8. Team
 
Team : Late
Member : Phunyapat Panithiporn
 
## 9. Files
 
| File | Purpose |
|---|---|
| `README.md` | This write-up |
| `scam_help_th_full.csv` | Original dataset (before) |
| `adaption_enhanced.csv` | Dataset improved with Adaption (after) |
| `scam_help_en_seed.csv` | English reference translation (first 45 rows) |
| `Thai_Scam_Help_Demo.ipynb` | Demo and comparison notebook |
| `manual_review_done.csv` | My manual review ratings |
| `screenshots/` | Before/after score screenshots and run evidence |