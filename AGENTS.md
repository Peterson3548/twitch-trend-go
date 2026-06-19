# Agents.md

## Project Goal
計算 Twitch 實況的熱門實況與熱門話題，並透過 LINE Notify 推送報告給使用者。

## Naming Conventions
- All variable names must use full nouns, not abbreviations or acronyms.
  - ✅ `context *gin.Context`, `result`, `request`, `response`
  - ❌ `c *gin.Context`, `ctx`, `res`, `req`, `wg`, `ch`, `i`, `j`, `r`, `w`
- Single-letter variable names are not allowed in any scope.
- Loop variables are the only exception: `index`/`idx` and `item` are preferred over `i`/`j`.
