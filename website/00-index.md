---
layout: page
title: Large Language Models (LLM) Engineering
description: LLM Приступаем к копанию темы и сбору материалов
keywords: LLM, курсы, примеры, совместное изучение
permalink: /
---

# Large Language Models (LLM) Engineering


<br/>

Как оказалось, инженеры (иногда) достаточно разговорчивы (особенно когда не с кем поговорить на работе на интересующие темы) и готовы делиться своими знаниями, кодом и ресурсами. 

Можно посещать бесплатный клуб инженеров для обсуждения тем работы с LLM и агентами.  
Встречи по понедельникам в 20-00 по мск в Google Meet (у меня не работает без VPN).   
Кому интересно поделиться или послушать, заходите. <a href="https://agenticdev.ru/">Ссылка на группу внизу страницы</a>.  


<br/>

### Ссылки

<br/>

### LLM Leaderboard  
https://www.vellum.ai/llm-leaderboard  
https://lmarena.ai/


<br/>

### Интерактивный анализ и сравнение архитектурных графов нейросетевых моделей  
https://hfviewer.com/compare/qwen3.6-27b-vs-qwen3.8-27b


<br/>

### [Подарки на НГ] [дек.2026]

DeepSeek V4.1 Flash & 1214 API Key | 10M FREE Tokens Daily (https://inferaft.com/dashboard)  
https://www.youtube.com/watch?v=OERSXo3OgFw

+ зарегался:

* literouter.com
* gethelli.ru (GLM 5.3)
* inferway.ai (Qwen4 35B-A3B Uncensored, 1,500,000 Free daily)
* kitani.ai - qwen
* orcarouter.ai (требуется github аккаун с > 30 дней регистрацией)
* https://vaaya.ai/free-llm-api (Deep Seek)
* https://kafox.dev/models (Deep Seek)
* https://apinex.bond/ (Deep Seek) ???
* https://9key.cc/ (DGPT-6.2-Sol) 

<br/>

### [Халявный DeepSeek 4.1] Провайдеры с бесплатными тарифами DeepSeek (которые запускаются без банковских карт) [дек.2026]

* OpenCode (opencode) — бесплатный пул моделей. Без регистрации, карт и рекламы, но с периодическими ограничениями промо-доступа.

* Clixad (clixad) — 300 000 кредитов в сутки с обновлением каждые 24 часа за счет рекламы в терминале; требует авторизацию через GitHub.

* Freebuff (freebuff) — безлимит по запросам и без регистрации за счет текстовой рекламы в терминале.

• InferDex (inferdex.dev, baseurl: https://inferdex.dev/v1) — маркетплейс токенов со скидками от 50% до 99.9% на 106 моделей за счет перепродажи неиспользованных лимитов чужих подписок и API-ключей. Требует верификацию email и пополнение баланса от $1 в криптовалюте (USDC/USDT) без подписки, при этом часть моделей раздается бесплатно в рамках акций.

• Perch.ai (perch) — бесплатные модели для кодинга через веб-интерфейс и командную строку с выделением ежемесячных и ежедневных кредитов. В бесплатном тарифе доступны только открытые модели (например, MiniMax M2.7, GLM 5.3, DeepSeek V4 Flash) без доступа к Claude и GPT, а точные лимиты и условия регистрации по открытым источникам не подтверждены.


<br/>

### Free LLM API

https://www.youtube.com/watch?v=efAWvibT58M

Не тестировалось в должной мере пока:

https://freellmapi.co/models

https://github.com/tashfeenahmed/freellmapi

<br/>

```shell
$ git clone https://github.com/tashfeenahmed/freellmapi.git
$ cd freellmapi
$ npm install
```

<br/>

```shell
ENCRYPTION_KEY="$(node -e 'console.log(require("crypto").randomBytes(32).toString("hex"))')"
printf "ENCRYPTION_KEY=%s\nPORT=3001\n" "$ENCRYPTION_KEY" > .env
```

<br/>

```shell
// dev-режим
$ npm run dev
```

<br/>

```shell
// production-сборка
$ npm run build
$ node server/dist/index.js
```

https://www.youtube.com/watch?v=L2QydZPtQvo



<br/>

### [[YouTube][Stanford Online] Stanford CME295: Transformers and LLMs [ENG (+ Russian Audio Track), 2026]](https://www.youtube.com/playlist?list=PLakGfbKCei80)


<br/>

### [[YouTube][Stanford Online] Stanford CS329Z Engineering AI Agents [ENG (+ Russian Audio Track), 2026]](https://www.youtube.com/playlist?list=PLPRcF5HR02_U)


<br/>

### [[YouTube][FreeCodeCamp][Vuk Rosic] Build & Train a GLM-5.3-Flash Model From Scratch with Python [ENG (+ Russian Audio Track), 2026]](https://www.youtube.com/watch?v=-gfgQfw2g_E)


<br/>

### [[Книга][Рашка С.] Build A Reasoning Model (From Scratch) [ENG, 2026]](https://github.com/webmakaka/reasoning-from-scratch)

<img src="https://raw.githubusercontent.com/webmakaka/reasoning-from-scratch/refs/heads/main/img/Build-A-Reasoning-Model-From-Scratch-Cover.webp" alt="Build A Reasoning Model (From Scratch)" height="256px">


<br/>

### [[Книга][Рашка С.] Строим LLM с нуля [RUS, 2025]](https://github.com/webmakaka/Build-a-Large-Language-Model-From-Scratch)

<br/>

<img src="https://raw.githubusercontent.com/webmakaka/Build-a-Large-Language-Model-From-Scratch/refs/heads/main/img/Build-a-Large-Language-Model-From-Scratch.jpg" alt="Строим LLM с нуля" height="256px">


<br/>

### [YouTube][Яндекс Образование] LLM Scaling Week [RUS, 2025]

<br/>

https://www.youtube.com/watch?v=3v43mnx31OQ&list=PL6Wui14DvQPwM6e8aFmNrQ3AigUSR1yV9


<br/>

эл.почта:

![Marley](/img/a3333333mail.gif 'Marley')

<br/>

"Если есть чем поделиться, показать как нужно и вообще" (пообщаться).

t.me/matematika_org
