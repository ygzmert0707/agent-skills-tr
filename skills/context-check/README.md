# Bağlam Kontrolü

Yeni sohbet gerekip gerekmediğini değerlendirir. Gerekirse kayıtları günceller ve yeni sohbet için tek bir devam mesajı verir.

## Örnek

> Bağlamın %82’si doldu. Büyük bir inceleme öncesinde devir gerekli mi?

Codex’te `$context-check`, Claude Code ve Antigravity’de `/context-check` kullan.

## Kurulum

```sh
npx skills add ygzmert0707/agent-skills-tr -a codex claude-code antigravity --skill context-check --copy -y
```

[Tüm kurulum seçenekleri](../../README.md) · [Çalışma talimatları](SKILL.md)
