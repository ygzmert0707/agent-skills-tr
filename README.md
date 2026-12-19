[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

# Ajan Becerileri

[English edition](https://github.com/ygzmert0707/agent-skills) · Codex, Claude Code ve Google Antigravity için bağımsız kullanılabilen altı Türkçe beceri.

| Beceri | İşlev |
|---|---|
| [Ödev Yol Haritası](skills/odev-yol-haritasi/) | Ödev yönergesini adımlara ve teslim kontrollerine ayırır. |
| [Model Seç](skills/model-sec/) | Göreve uygun tek bir model veya düşünme seviyesi önerir. |
| [Orkestratör Ajan](skills/orchestrator-agent/) | Alt ajanların görevlerini dağıtır ve sonuçlarını doğrular. |
| [Bağlam Kontrolü](skills/context-check/) | Yeni sohbet gerekip gerekmediğini değerlendirir. |
| [Kota Kontrolü](skills/usage-check/) | Kalan kullanım kotasına göre ara verme kararı önerir. |
| [Proje Promptları](skills/project-prompts/) | Başlangıç ve devam talimatlarını ayrı dosyalara yazar. |

## Kurulum

Git ve Node.js kurulu bir ortamda proje klasöründen çalıştır. [Skills CLI](https://github.com/vercel-labs/skills) dosyaları projeye kopyalar. Aynı adlı becerilerin üstüne yazılabileceği için proje başına tek dil seç. Yerel düzenlemelerini önce yedekle.

**Üç ortam birlikte**

```sh
npx skills add ygzmert0707/agent-skills-tr -a codex claude-code antigravity --skill '*' --copy -y
```

**Yalnızca bir ortam** için uygun satırı seç.

```sh
# Codex
npx skills add ygzmert0707/agent-skills-tr -a codex --skill '*' --copy -y
# Claude Code
npx skills add ygzmert0707/agent-skills-tr -a claude-code --skill '*' --copy -y
# Google Antigravity
npx skills add ygzmert0707/agent-skills-tr -a antigravity --skill '*' --copy -y
```

PowerShell veya POSIX kabuğunda yukarıdaki komutları kullan. Windows Komut İstemi için yıldızı çift tırnak içine al. Kullanıcı genelinde kurmak için `-g` ekle. Tek beceri için yıldız yerine klasör adını yaz.

## Kullanım

Yeni bir oturum aç. [Codex](https://developers.openai.com/codex/skills/) için `$project-prompts`, [Claude Code](https://code.claude.com/docs/en/skills) ve [Antigravity](https://antigravity.google/docs/skills/) için `/project-prompts` yazıp proje fikrini ekle. Elle kurulumda seçtiğin beceri klasörünü bütünüyle Codex ve Antigravity için `.agents/skills/`, Claude Code için `.claude/skills/` altına kopyala.

Bağlam kontrolü sohbetin doluluğunu, kota kontrolü hesapta kalan kullanımı değerlendirir. İkisi de çağrıldığında çalışır. Göstergeye erişemezlerse sana sorarlar. Dosya yazılmasını istemiyorsan yalnız sohbet içinde devir iste.

Model ve alt ajan erişimi oturuma bağlıdır. Bu paket izin vermez veya hesap ayarlarını değiştirmez. Yalnız Markdown talimatları ve isteğe bağlı Codex arayüz bilgileri içerir.

## Katkılar

Tasarım Yagiz Mert’e aittir. Yazım, çeviri ve doğrulamada Codex kullanıldı. Orkestrasyon yaklaşımında [Paul Berg](https://github.com/paulrberg/agent-skills/tree/main/skills/orchestration) ve [Parallel](https://github.com/am-will/codex-skills/tree/main/skills/parallel) çalışmalarından yararlanıldı. Bunların ayrıca kurulması gerekmez.

## Lisans

Bu proje MIT Lisansı kapsamında lisanslanmıştır.
Detaylar için [LICENSE](LICENSE) dosyasına bakınız.
