# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.30 | 0.30 | 1.00 | 943 | 5929 | live |
| base-tool-few | tool | few | 0.40 | 0.40 | 1.00 | 1904 | 9656 | live |
| base-sql-few | sql | few | 0.40 | 0.30 | 0.87 | 471 | 1278 | live |
| adapted-tool-zero | tool | zero | 0.57 | 0.50 | 1.00 | 1006 | 4515 | live |
| adapted-sql-few | sql | few | 0.23 | 0.20 | 0.93 | 471 | 2230 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.4,
  "adapted": 0.5
 },
 "tokens_per_solved": {
  "base_best": 9656,
  "adapted": 4515
 },
 "regression": {
  "contract": "sql",
  "base": 0.3,
  "adapted": 0.2,
  "delta": -0.1
 }
}
```
