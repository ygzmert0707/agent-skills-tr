# Kota Kontrolü

Kalan kullanım kotasına göre ara verme kararı önerir. Yeni sohbet kotayı yenilemez. Kayıt gerekiyorsa aynı sohbette de kullanabileceğin bir devam mesajı verir.

## Örnek

> Haftalık kotamın %12’si kaldı. Ara vermeli miyim?

Codex’te `$usage-check`, Claude Code ve Antigravity’de `/usage-check` kullan.

## Kurulum

```sh
npx skills add ygzmert0707/agent-skills-tr -a codex claude-code antigravity --skill usage-check --copy -y
```

[Tüm kurulum seçenekleri](../../README.md) · [Çalışma talimatları](SKILL.md)
