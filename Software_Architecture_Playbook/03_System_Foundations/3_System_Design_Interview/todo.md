## TODO — System Design Interview

По важности. Последний пункт самый быстрый: одна карточка.

### moved from oold bandwidth

conclusions, must be in deep dive:
**It fits:** the network of one server carries 1.25 GB per second, so this is about 1%.
Even with 10 KB per request it is only 8%, so without photos and other files there is usually no problem.

**In an estimation, this is not calculated:** compare the peak QPS with the known range of the system, separately for
reads and writes. An optimization only moves the real value closer to the upper or the lower end of that range.

### 1. Несколько пользователей берут одно и то же

**Куда:** `3.4.05_Deep_Dives.md`, карточка вида `… — which options?`.

**Проблема:** два покупателя видят последний билет, оба проходят проверку, и с обоих списывают деньги. То же с местом
в кино, водителем такси, последним товаром на складе.

**Почему важно:** у Hello Interview это отдельный типовой паттерн (Dealing with Contention). Его варианты:
- условная запись (conditional write)
- пессимистичная блокировка
- оптимистичная блокировка (проверка версии)
- уровни изоляции
- распределённая блокировка

**Что уже есть:** проблема названа в `3.4.02`, `3.4.03` и `3.4.04`, решения подробно разобраны в `5.1.x`.
Не хватает короткого выбора: какой вариант когда.

**Не забыть:** место держат за пользователем, пока он платит, и освобождают по таймауту.

Источник: https://www.hellointerview.com/learn/system-design/patterns/dealing-with-contention (текст частично платный)

### 2. Как закончить интервью

**Куда:** `3.4.04_End-to-End_Flow_&_Discussion_Points.md`, в самый конец. Возможно, ещё шаг в `3.4.01`.

**Проблема:** сейчас всё заканчивается на deep dive, шага «подвести итог» нет.

**Что советует Design Gurus:** закончить тремя темами, примерно по три предложения. Нового не добавлять, только выводы
об уже готовом дизайне:
- **Что сломается первым при нагрузке в 10 раз больше.** Пример с Twitter: кэш лент, около 25 млн записей в секунду
  вместо 2,5 млн. Решение: сильнее разделить кэш (sharding) и поставить буфер перед записью.
- **Стоимость** — см. пункт 3.
- **Эксплуатация:** какие метрики покажут проблему заранее (cache hit rate, длина очереди, p99), и как откатить
  рискованную часть (canary, feature flag).

Источник: https://www.designgurus.io/system-design-interview/framework

### 3. Стоимость

**Куда:** `3.4.05_Deep_Dives.md` или вместе с пунктом 2.

**Проблема:** в карточках почти не сказано, сколько стоит дизайн.

**Что сказать на интервью, три части:**
- что в системе дороже всего
- чем это уменьшить
- чем за это заплатим

**Пример из Design Gurus, Twitter:** дороже всего хранилище твитов и память кэша лент. Сократить TTL кэша, и общая
стоимость падает примерно на 30%. Плата: чаще собираем ленту при чтении, p99 немного хуже.

**Дополнительные примеры, не из Design Gurus:**
- вторая копия системы в другом регионе: может стоить вдвое дороже (подтверждено, AWS Prescriptive Guidance) → нужна,
  только если этого требует availability
- видео: дороже всего трафик CDN → редкие видео отдавать не через CDN → они загружаются медленнее
  (моё предположение, перед карточкой найти подтверждение)

Источник: https://www.designgurus.io/system-design-interview/framework

### 4. Напомнить про consistency в конце сбора требований

**Куда:** `3.4.01_Interview_Framework_&_Requirements.md`, последней карточкой, после
`Reliability requirements — what to find out?`.

**Проблема:** карточка `Consistency, freshness, accuracy — at which interview step to ask?` объясняет, почему эти вопросы
откладываем. Но нет карточки, которая напомнит сказать об этом вслух. Руководства спрашивают про consistency в самом
начале, и интервьюер может решить, что про неё забыли.

**Идея карточки:** требования собраны, что сказать перед следующим шагом?
- коротко повторить требования и получить согласие
- сказать, что consistency, freshness и accuracy уточнишь в deep dive, когда появятся копии данных


### Data store write bottleneck — how to run the solution discussion?
<details><summary>Show details</summary>

Worked example, to study when we get to databases:
Book 1 (Liu), Chapter 2 → Step 6: Deep Dive Design → How to Frame a Solution Discussion →
Example Flow of a Solution Discussion.

Ridesharing: driver location updates at 500k QPS, one database handles ~20–30k QPS. Options discussed:
- update location less often;
- store locations in memory instead of on disk;
- shard the database.

To understand first: what 500k QPS means, how many QPS one database handles, and how each option's trade-offs follow.

</details>


