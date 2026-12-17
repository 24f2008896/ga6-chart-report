# GA6 chart without a CSV — report

`report.json` contains the exact whole-dollar revenue for each date code
(D01–D12) read from the interactive chart's hover/select tooltips.

Assignment ID: `93e59cbbd1258edd7316c990`

Method: each date button was selected in the browser, the digit image shown
in the tooltip was exported, enlarged, and read. Values were cross-checked
against the chart's bucket positions (1 bucket = $5,000: e.g. D09 bucket 17
reads $83,685 ≈ $85k; D10 bucket 3 reads $14,970 ≈ $15k). See `extract.txt`
for the reproducible extraction script/instructions.
