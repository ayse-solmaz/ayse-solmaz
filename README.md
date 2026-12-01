# Ayşe Solmaz

[![Site](https://img.shields.io/badge/Site-ayse--solmaz.github.io-0ea5e9?style=flat-square&logo=githubpages&logoColor=white)](https://ayse-solmaz.github.io/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-ayse--solmaz-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/ayse-solmaz)
[![Kaggle](https://img.shields.io/badge/Kaggle-aysenursolmaz-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/aysenursolmaz)

Küçük dil modellerini sıfırdan eğitmek, LoRA ile ince ayar ve ajan sistemleri üzerine çalışıyorum; bir yandan Flutter ve React Native ile mobil uygulama geliştiriyorum.

## Dil modelleri ve ajanlar

- **[glm53-flash-learning](https://github.com/ayse-solmaz/glm53-flash-learning)** — PyTorch'ta sıfırdan 25.7M parametrelik model. Kodu çalıştırıp ödül veren RL ile görülmemiş testte **32 → 53** doğru; eğitim tek laptop CPU'sunda. 🤗 [model](https://huggingface.co/ayse-solmaz/glm53-flash-from-scratch)
- **[turkish-lora-layers](https://github.com/ayse-solmaz/turkish-lora-layers)** — Qwen2.5-0.5B'de LoRA yeri ve rank ablation'ı: MLP attention'dan, üst katmanlar alttan iyi, rank belirleyici. Base modelde eğitilmemiş `<|im_end|>` token'ını bulup düzelttim. 🤗 [8 adapter](https://huggingface.co/collections/ayse-solmaz/turkish-lora-placement-study-6ada38f915d1e48957badcb6)
- **[airlab-agent-tool-calls](https://github.com/ayse-solmaz/airlab-agent-tool-calls)** — 60 koşuluk ölçüm: kısa dönem hafıza gereksiz tool çağrılarını **%93** azalttı, başarıyı %80'den %95'e çıkardı.
- **[mcp-gateway](https://github.com/ayse-solmaz/mcp-gateway)** — MCP sunucularını önekli araç isimleriyle tek uç noktada toplar; araç filtresiyle araç listesi **%65 daha az token** (18.499 → 6.452). ruff + pytest CI.
- **[ai-kurgu](https://github.com/ayse-solmaz/ai-kurgu)** — Konuşmalı videoyu yerel modellerle kurgulayan ajan sistemi. Altyazı ve b-roll saniyeye değil **kelime kimliklerine** bağlı, kesimde hiçbir şey kaymıyor.
- **[gib-mcp](https://github.com/ayse-solmaz/gib-mcp)** — Vergi mevzuatını okuyan MCP sunucusu; gib.gov.tr'nin belgelenmemiş JSON uç noktalarını JS paketlerinden çıkardım. 5 araç, 10 belge türü.
- **[multi-agent-research-system](https://github.com/ayse-solmaz/multi-agent-research-system)** — Arayan, kaynak okuyan, rapor yazan ve raporu puanlayıp 8'in altında yeniden yazdıran ajan ekibi. `LangGraph` · `Streamlit`

## Mobil

- **[yuvmi](https://github.com/Busenuryurdakul/yuvmi)** — Expo React Native istemci, Go/PostgreSQL API ve Next.js landing'den oluşan monorepo; iki kişilik ekip, korumalı `main` ve karşılıklı PR review. Mobil cam UI, Bugün pager'ı ve Faz 1–4 MVP'si merge edildi. [PR'larım](https://github.com/Busenuryurdakul/yuvmi/pulls?q=is%3Apr+author%3Aayse-solmaz)
- **[sky-app](https://github.com/skylab-kulubu/sky-app)** — YTÜ SKY LAB kulübünün resmî Flutter uygulaması. Palet kuantizasyonunu arka plan isolate'ine taşıyan performans düzeltmem upstream'e merge edildi: [PR #48](https://github.com/skylab-kulubu/sky-app/pull/48).
- **[to-do-app](https://github.com/ayse-solmaz/to-do-app)** — Flutter: Hive CE ile cihaz üzerinde kalıcı saklama, Firebase Auth, kaydırarak silme. · **[ai-chat](https://github.com/ayse-solmaz/ai-chat)** — Flutter + Gemini 2.5 Flash sohbet uygulaması.

## Araçlar ve siteler

- **[ai-radar](https://github.com/ayse-solmaz/ai-radar)** — ~50 kaynağı her sabah tarayıp son 36 saati tek sayfada toplayan AI haber radarı; GitHub Actions ile kendini güncelliyor. [Canlı](https://ayse-solmaz.github.io/ai-radar/)
- **[hackathon-radar](https://github.com/ayse-solmaz/hackathon-radar)** — Başvurusu açık hackathon, datathon ve yarışmalar: kapanmışları eler, son başvuruya göre sıralar. Sunucu ve veritabanı yok. [Canlı](https://ayse-solmaz.github.io/hackathon-radar/)
- **[azula](https://github.com/ayse-solmaz/azula)** — Pipeline ve eğitim hatalarını soruşturan AI çalışma alanı: kök neden, kanıt ve düzeltme önerisi; Council modunda birden fazla model tartışıp nihai hükme bağlıyor.

Şu sıralar mekanistik yorumlanabilirlik üzerine çalışıyorum: küçük modellerde activation patching ve ablation.

Tüm repolar: [github.com/ayse-solmaz?tab=repositories](https://github.com/ayse-solmaz?tab=repositories)

## Teknolojiler

`Python` · `PyTorch` · `Hugging Face` · `PEFT` · `LangChain` · `LangGraph` · `MCP` · `Flutter` · `React Native` · `TypeScript` · `Go` · `PostgreSQL` · `Docker` · `GitHub Actions`
