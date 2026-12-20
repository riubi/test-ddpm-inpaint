# Инпейнтинг предобученной DDPM (RePaint)

Ruslan Papina, группа М25-555

ДЗ №2 по генеративным моделям. Берём безусловную DDPM `anton-l/ddpm-butterflies-128` и без дообучения заставляем её дорисовывать дырки в фото бабочки: свой forward, свой reverse-шаг, склейка по маске и resampling (jump-back) из статьи RePaint.

Отчёт и ответы на вопросы части 5: [REPORT.md](REPORT.md)

## Что где

- `repaint.ipynb` - весь код, уже прогнан: baseline, маски, ручной RePaint, resampling, эксперименты
- `data/papilio_machaon.jpg` - фото бабочки
- `results/` - все картинки из ноутбука и json с временем и метриками шва
- `requirements.txt` - версии библиотек

Модель: `anton-l/ddpm-butterflies-128` (Smithsonian Butterflies, 128x128). Вторая модель из задания, `huggan/ddpm-flowers-128`, сейчас на HF не открывается (401), так что бабочки.

Фото: [Papilio machaon MHNT CUT 2013 3 11 Cahors Female Dorsal](https://commons.wikimedia.org/wiki/File:Papilio_machaon_MHNT_CUT_2013_3_11_Cahors_Female_Dorsal.jpg), автор Didier Descouens, Wikimedia Commons, лицензия CC BY-SA 4.0. Взял превью 960 px, в ноутбуке дополняю до квадрата цветом фона и ужимаю до 128x128.

## Результаты

RePaint в таблице при T=250 (через `scheduler.set_timesteps`), MPS на MacBook Air M2.

| что | вызовов UNet | время |
|---|---:|---:|
| baseline `DDPMPipeline`, 4 картинки, 100 шагов | 100 (батч 4) | 38 с |
| RePaint U=1, 3 маски | 250 (батч 3) | 109 с |
| RePaint U=1, 2 маски | 250 (батч 2) | 70 с |
| RePaint U=10, jump=10, 2 маски | 2410 (батч 2) | 689 с |

Ручной `p_sample` совпадает с `scheduler.step` до 2.4e-07.

Без resampling (U=1), шаги и итог:

![шаги](results/part3_steps_center.png)

![U=1](results/part3_final.png)

С U=10 шов мягче и контур крыла заходит внутрь дырки. Но заливка внутри белая, как фон в обучающих данных:

![resampling](results/part4_resampling.png)

Разные маски и число шагов:

![маски](results/part5_masks.png)

![T](results/part5_steps.png)

Остальное в `results/`: промежуточные шаги для каждой маски и несколько сидов на почти пустой маске.

## Как запустить

Python 3.11. На MacBook Air M2 (MPS) полный прогон ~20 минут, из них 11 на U=10. При первом запуске скачаются веса с HF (~455 МБ).

```bash
uv venv --python 3.11 .venv && source .venv/bin/activate
uv pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 repaint.ipynb
```

Если веса уже лежат в `weights/ddpm-butterflies-128` (структура как на HF), ноутбук возьмёт их оттуда.
