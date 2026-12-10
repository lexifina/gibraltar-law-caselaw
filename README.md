# Gibraltar law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Gibraltar's case law, which global-law reads at `gibraltar/national/caselaw/`.

Judgments of the Supreme Court of Gibraltar and the Court of Appeal of Gibraltar as the Gibraltar Courts Service publishes them ([gcs.gov.gi/judgments](https://www.gcs.gov.gi/judgments), 1996 on), the Gibraltar Law Reports as HM Government of Gibraltar publishes them ([gibraltarlaws.gov.gi/judgments](https://www.gibraltarlaws.gov.gi/judgments), 1812 on), and judgments of the Judicial Committee of the Privy Council on appeal from Gibraltar (jcpc.uk). A reported judgment that is also on the Courts Service register is one decision here, with its law-report citation in the file header. One file and one commit per decision, in the order the decisions were given, each commit dated the day of judgment and credited to the court. The text is the text layer of the court's or the report's PDF; 186 decisions published only as page scans with no text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`); OCR text is checked (an English vocabulary test, the year of judgment) and goes through the same protection. Protected matters (children, family disputes, sexual offences, mental health, asylum) are left out. Layout: `judgments/<year>/<citation>-<title>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 1,345 decisions from 1812-06-10 to 2026-12-10 (87.7% of the 1,534 decisions the Courts Service register, the Gibraltar Law Reports and jcpc.uk list together); 189 held back (protected matters, scanned reports not yet read by OCR or held by its checks, entries without a date).

| Court | Decisions here |
|---|---:|
| Judicial Committee of the Privy Council | 47 |
| Court of Appeal of Gibraltar | 311 |
| Supreme Court of Gibraltar | 985 |
| Court of Gibraltar | 2 |
