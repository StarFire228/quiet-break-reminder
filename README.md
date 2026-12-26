# quiet-break-reminder

**RU** | [EN](#english)

Тихая напоминалка размяться для Windows. Раз в час активной работы показывает обычное уведомление в углу экрана и играет короткий звук. Никаких окон посреди экрана и обязательных 5-минутных перерывов: можно спокойно доиграть катку или дописать код, а размяться чуть позже.

<p align="center"><img src="docs/settings.png" width="440" alt="Окно настроек"></p>

## Как работает

- Живёт значком с листиком у часов. Наведи мышь — увидишь, сколько осталось до разминки. Клик — окно настроек. Правый клик — меню: «Напомнить сейчас», «Пауза на час» (рейтинговая катка, созвон), «Настройки», «Выход».
- В окне настроек: интервал напоминаний, через сколько минут тишины считать, что ты отошёл, учитывать ли звук от видео, звуковой сигнал и запуск вместе с Windows.
- Считает только время, когда ты за компьютером. Если на компьютере играет звук (смотришь видео или стрим), это тоже считается: таймер не сбрасывается, даже если мышь лежит без дела. Отсчёт начинается заново, только если несколько минут (по умолчанию 5) нет ни мыши с клавиатурой, ни звука — значит, отошёл.
- Уведомление само пропадает примерно через 25 секунд. В нём одно конкретное упражнение и одной строкой — зачем оно. Упражнения перемешиваются и проходят полный круг без повторов внутри каждой группы.
- Звук играет отдельно от уведомления, поэтому его слышно, даже когда Windows прячет уведомления во время полноэкранной игры.
- Работает в фоне без окна консоли. Чистый PowerShell и встроенный в Windows WPF, ничего ставить не нужно.
- Ведёт лог `razminka.log` рядом со скриптом: когда сбрасывался таймер и когда показывалось напоминание.

## Упражнения и откуда они

60 карточек разминки длительностью от нескольких секунд до 5 минут: 52 обычных упражнения и паузы для ходьбы, силовых, равновесия, подвижности спины, шеи, кистей и отдыха глаз, плюс 8 упражнений на турнике. Для некоторых движений подойдёт устойчивый стул, стена, ступенька или лёгкая бутылка воды.

Если включить **«Есть турник»**, примерно каждое третье напоминание будет предлагать упражнение на перекладине: вис, подтягивания прямым и обратным хватом, подъём коленей в висе, работу лопатками, контролируемое опускание, удержание наверху или подтягивания с опорой ног. Обычные и турниковые карточки перемешиваются отдельно. В каждой группе упражнение повторится только после того, как закончатся остальные карточки этой группы.

Выполняй движения в комфортной амплитуде, с удобной нагрузкой, без рывков и задержки дыхания. При необходимости используй устойчивую опору. Если упражнение вызывает боль или у тебя есть ограничения по здоровью, пропусти его и при необходимости проконсультируйся с врачом или физиотерапевтом. Эти короткие паузы — дополнение к регулярной физической активности.

### Источники и исследования

У каждой карточки в списке `$exercises` в [`razminka.ps1`](razminka.ps1) есть номер источника. Продолжительность и число повторений рассчитаны на короткую бытовую разминку. Когда в исследовании применялся специальный режим тренировок, его результаты относятся именно к этому режиму. В частности, наблюдаемая связь силы, баланса и долголетия не доказывает, что конкретное упражнение само по себе продлит жизнь.

1. **Общая физическая активность.** ВОЗ рекомендует сокращать время сидения и заниматься силовыми упражнениями для всех основных групп мышц не менее двух дней в неделю. [ВОЗ](https://www.who.int/europe/news-room/fact-sheets/item/physical-activity/), [CDC](https://www.cdc.gov/physical-activity-basics/health-benefits/adults.html).
2. **Перерывы с ходьбой.** В небольшом эксперименте с 11 взрослыми 5 минут ходьбы каждые 30 минут сидения уменьшали подъём глюкозы после еды и артериальное давление. Результаты предварительные. [Columbia University, 2023](https://www.cuimc.columbia.edu/node/25711).
3. **Движение и глюкоза.** В перекрёстном испытании с 24 взрослыми с диабетом 2 типа трёхминутные перерывы с лёгкой ходьбой или комплексом упражнений каждые 30 минут уменьшали послепищевые показатели глюкозы. Отдельный обзор исследований также обнаружил пользу активности вскоре после еды. [Dempsey и др., 2016](https://pubmed.ncbi.nlm.nih.gov/27208318/), [обзор, 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10036272/).
4. **Короткие подъёмы по лестнице.** У малоподвижных молодых взрослых интенсивные короткие подъёмы трижды в день, три дня в неделю в течение шести недель умеренно улучшили аэробную выносливость. При домашней разминке нагрузку стоит подбирать по своим возможностям. [Jenkins и др., 2019](https://pubmed.ncbi.nlm.nih.gov/30649897/).
5. **Отжимания и сердце.** В наблюдательном исследовании 1104 мужчин-пожарных более высокие результаты теста с отжиманиями были связаны с меньшей частотой сердечно-сосудистых событий. [Yang и др., 2019](https://pubmed.ncbi.nlm.nih.gov/30768197/).
6. **Хват и долголетие.** В многонациональном исследовании PURE меньшая сила кистевого хвата была связана с большей смертностью у почти 140 тысяч участников. Хват измеряли динамометром. [Leong и др., 2015](https://pubmed.ncbi.nlm.nih.gov/25982160/).
7. **Камбаловидная мышца и движения ног сидя.** В исследованиях контролируемых длительных подъёмов пятки изучали улучшение обмена глюкозы и липидов. Эффект нескольких обычных домашних повторов требует отдельной проверки. [Hamilton и др., 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9404652/), [пилотное исследование, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11946342/).
8. **Силовые упражнения для шеи и плеч.** Два рандомизированных исследования обнаружили уменьшение боли у людей с частыми или хроническими симптомами после регулярных тренировок с эластичным сопротивлением, в том числе по 2 минуты в день. [Andersen и др., 2011](https://pubmed.ncbi.nlm.nih.gov/21177034/), [2014](https://pubmed.ncbi.nlm.nih.gov/24490152/).
9. **Равновесие.** NHS приводит стойку на одной ноге, боковые шаги, ходьбу по линии и подъём на ступеньку среди домашних упражнений на баланс. В наблюдательном исследовании 1702 человек 51–75 лет способность выполнить 10-секундную стойку на одной ноге оказалась связана с выживаемостью. [NHS](https://www.nhs.uk/live-well/exercise/balance-exercises/), [Araújo и др., 2022](https://bjsm.bmj.com/content/bjsports/early/2022/06/22/bjsports-2021-105360.full.pdf).
10. **Сила и подвижность ног и рук.** Рекомендации физиотерапевтов NHS по вставанию со стула, работе бёдер, разгибаниям коленей, движению стоп, подъёму на носки и сгибанию рук. [NHS](https://www.nhs.uk/live-well/exercise/strength-exercises/), [Kingston and Richmond NHS](https://www.kingstonandrichmond.nhs.uk/patients-and-families/patient-leaflets/home-exercise-programme-falls-prevention), [Ashford and St Peter’s NHS](https://www.asph.nhs.uk/therapies-exercise), [Royal National Orthopaedic Hospital](https://www.rnoh.nhs.uk/patients-and-visitors/patient-information-guides/functional-fitness-exercise-pack).
11. **Подвижность после сидения.** Мягкие упражнения для шеи, грудного отдела, плеч, рук, бёдер и икр из руководств NHS и физиотерапевтов для людей за рабочим столом. [NHS — сидя](https://www.nhs.uk/live-well/exercise/sitting-exercises/), [NHS — растяжка](https://www.nhs.uk/live-well/exercise/flexibility-exercises/), [Mersey Care](https://www.merseycare.nhs.uk/msk-work/desk-based-jobs), [Worcestershire NHS](https://www.worcsacute.nhs.uk/leaflets/stretching-exercises-physiotherapy/), [Leeds NHS — движение подбородка](https://www.leedsth.nhs.uk/patients/resources/acute-neck-sprains/).
12. **Мышцы корпуса и спина.** Описание моста, планки, «птицы-собаки», статического упора животом, подъёма колена и мягких движений позвоночника. [Mayo Clinic](https://www.mayoclinic.org/healthy-lifestyle/fitness/in-depth/core-strength/art-20546851), [DynamicHealth NHS](https://www.dynamichealth.nhs.uk/help-and-advice/lower-back-pain/).
13. **Изометрические упражнения и давление.** Обзор 270 рандомизированных испытаний обнаружил снижение давления в покое от регулярных тренировок, включая статические нагрузки. [Edwards и др., 2023](https://bjsm.bmj.com/content/early/2023/08/31/bjsports-2022-106503), [British Heart Foundation](https://www.bhf.org.uk/informationsupport/heart-matters-magazine/news/behind-the-headlines/can-planks-lower-blood-pressure).
14. **Кисти и пальцы.** Описание мягкой растяжки запястий, движения сухожилий и упражнений для противопоставления большого пальца. [NHS — сухожилия](https://leaflets.ekhuft.nhs.uk/tendon-glide-exercises/html/), [Plymouth NHS — кисть](https://www.plymouthhospitals.nhs.uk/display-pil/pil-hand-exercises-6145), [Mayo Clinic — растяжка рук](https://www.youtube.com/watch?v=0b5hBuJihWQ).
15. **Глаза и экран.** Американская академия офтальмологии объясняет, почему при близкой зрительной работе уменьшается частота моргания и могут появляться сухость и дискомфорт, и рекомендует периодически переводить взгляд вдаль. [American Academy of Ophthalmology](https://aao.org/eye-health/tips-prevention/digital-devices-your-eyes).
16. **Дыхание и стресс.** NHS рекомендует спокойное дыхание без форсирования. В рандомизированном исследовании ежедневные пятиминутные дыхательные практики улучшали настроение участников. [NHS](https://www.nhs.uk/mental-health/self-help/guides-tools-and-activities/breathing-exercises-for-stress/), [Balban и др., 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC9873947/).
17. **Короткие перерывы и усталость.** Метаанализ исследований микропауз обнаружил улучшение субъективной бодрости и уменьшение утомления. Общее улучшение производительности было менее определённым. [Albulescu и др., 2022](https://doi.org/10.1371/journal.pone.0272460).
18. **Ходьба и творческое мышление.** В экспериментальных исследованиях и последующем обзоре ходьба помогала придумывать больше разных идей. [Stanford University, 2014](https://news.stanford.edu/stories/2014/04/walking-vs-sitting-042414), [метаанализ, 2026](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0347878).
19. **Силовые упражнения и здоровье.** Метаанализ когортных исследований обнаружил связь регулярной силовой активности с меньшей смертностью и риском некоторых хронических заболеваний. [Momma и др., 2022](https://bjsm.bmj.com/content/early/2022/01/19/bjsports-2021-105061).
20. **Турник.** Методические материалы о подтягиваниях прямым и обратным хватом, работе лопатками, облегчённых и эксцентрических вариантах, статических удержаниях и подъёме коленей. [Cleveland Clinic](https://health.clevelandclinic.org/pull-ups), [NASM](https://www.nasm.org/resource-center/exercise-library/pull-up), [US Marine Corps — Pull-up Training Guide](https://www.marines.mil/Portals/1/Docs/PullupTrainingGuide.pdf), [PureGym — подъём ног в висе](https://www.puregym.com/exercises/abs/hanging-leg-raises/).
21. **Венозный возврат.** Икроножные мышцы при движении сжимают вены ног и помогают крови возвращаться к сердцу. [Cleveland Clinic](https://my.clevelandclinic.org/health/body/23360-veins).

Если долго сидишь без перерывов, интервал 30–45 минут может помогать чаще вставать и двигаться. Настрой его так, чтобы было удобно соблюдать разминку.

## Нагрузка и приватность

**На FPS в играх не влияет.** Замер на 12-поточном процессоре во время работы: около 125 мс процессорного времени за 30 секунд, то есть примерно **0,03% CPU**. Память — до ~180 МБ: это сам PowerShell и графическая библиотека Windows для окна настроек.

Что программа делает на самом деле:

| Как часто | Что | Как |
|---|---|---|
| раз в секунду | узнаёт, играет ли сейчас звук | спрашивает у Windows текущий уровень громкости на выходе — одно число, то же, что показывает индикатор в микшере |
| раз в секунду | узнаёт, когда последний раз двигалась мышь или нажималась клавиша | `GetLastInputInfo` — Windows хранит только время последнего ввода |
| раз в час | показывает уведомление и играет звук | стандартные уведомления Windows |

Остальное время программа спит.

Чего программа **не** делает:

- не смотрит на экран и не делает скриншотов;
- не записывает и не слушает звук и микрофон — знает только громкость на выходе, без содержимого;
- не знает, какие клавиши нажимались, — только время последнего нажатия;
- не ходит в интернет;
- не требует прав администратора.

Весь код — в одном файле [`razminka.ps1`](razminka.ps1), его легко проверить самому.

Проверить нагрузку у себя (PowerShell):

```powershell
$p = Get-CimInstance Win32_Process -Filter "Name='powershell.exe'" | ? CommandLine -like '*razminka.ps1*' | select -First 1
$pr = Get-Process -Id $p.ProcessId; $a = $pr.TotalProcessorTime; sleep 20; $pr.Refresh()
"CPU: {0:N3}%" -f (($pr.TotalProcessorTime - $a).TotalMilliseconds / 20000 / [Environment]::ProcessorCount * 100)
```

## Установка

1. Скачай репозиторий (**Code → Download ZIP**) и распакуй в постоянную папку.
2. Запусти `install.cmd`.

Готово: напоминалка запущена, у часов появился значок с листиком, и откроется окно настроек. В меню «Пуск» появится ярлык «Разминка» — он открывает настройки. Программа будет стартовать сама при входе в Windows (это можно выключить в настройках).

Если значка у часов не видно, нажми стрелку ^ рядом с часами. Чтобы значок был виден всегда, перетащи его оттуда на панель задач.

Проверить, как выглядит уведомление: кнопка «Показать пример» в настройках или

```powershell
powershell -ExecutionPolicy Bypass -File .\razminka.ps1 -Test
```

## Удаление

Запусти `uninstall.cmd`. Он уберёт автозапуск и ярлык из «Пуска» и остановит напоминалку. Потом можно удалить папку.

## Требования

Windows 10/11 и встроенный Windows PowerShell 5.1.

---

## English

A quiet stretch-break reminder for Windows. After every hour of active computer use it shows a regular notification in the corner of the screen and plays a short sound. No window in the middle of your screen and no forced 5-minute breaks: finish your match or your task, then stretch.

<p align="center"><img src="docs/settings.png" width="440" alt="Settings window"></p>

The interface and notifications are in Russian.

### How it works

- Lives as a leaf icon next to the clock. Hover to see how long until the next break. Click to open settings. Right-click for a menu: remind now, pause for an hour (ranked match, a call), settings, exit.
- Settings: reminder interval, how many quiet minutes mean you walked away, whether video sound counts as presence, the reminder sound, and starting with Windows.
- Only time you actually spend at the computer counts. Sound playing on the PC (watching a video or a stream) counts as being there too, so the timer keeps going even when the mouse sits still. The timer resets only after a few minutes (5 by default) with neither input nor sound — you walked away.
- The notification disappears on its own after about 25 seconds. It suggests one specific exercise with a one-line reason why. 60 short break suggestions include 52 exercises and pauses for walking, strength, balance, mobility, hand exercises and eye rest, plus 8 pull-up bar cards. Turn on "Есть турник" (pull-up bar) in settings to receive a bar exercise about one third of the time. Each group shuffles independently and goes through its full list before repeating. Sources for every card are numbered in the `$exercises` list in `razminka.ps1` and explained in the Russian section above. Use a comfortable range of motion and level of effort; stop any movement that causes pain. Not medical advice.
- The sound plays separately from the notification, so you hear it even when Windows hides notifications during fullscreen games.
- Runs in the background with no console window. Pure PowerShell plus the WPF built into Windows, nothing to install.
- Writes a log to `razminka.log` next to the script: timer resets and reminders shown.

### Performance and privacy

**No effect on in-game FPS.** Measured on a 12-thread CPU while running: about 125 ms of CPU time per 30 seconds, roughly **0.03% CPU**. Memory is up to ~180 MB: the PowerShell runtime plus the Windows UI library for the settings window.

What it actually does:

| How often | What | How |
|---|---|---|
| every second | checks whether sound is playing | asks Windows for the current output peak level — a single number, the same one the volume mixer meter shows |
| every second | checks when the mouse/keyboard was last used | `GetLastInputInfo` — Windows only stores the time of the last input |
| every hour | shows a notification and plays a sound | standard Windows notifications |

The rest of the time it sleeps.

What it does **not** do:

- no screen capture or screenshots;
- no audio or microphone recording — it only reads the output level, not the content;
- no keylogging — only the time of the last input;
- no network access;
- no admin rights required.

All the code is in a single file, [`razminka.ps1`](razminka.ps1), easy to review yourself. The PowerShell snippet in the Russian section above measures CPU usage on your machine.

### Install

1. Download the repo (**Code → Download ZIP**) and extract it to a permanent folder.
2. Run `install.cmd`.

That's it: the reminder is running, a leaf icon appears next to the clock, and the settings window opens. A Start menu shortcut named "Разминка" opens settings later. It starts automatically when you sign in to Windows (you can turn that off in settings).

If you don't see the icon, click the ^ arrow next to the clock; drag the icon to the taskbar to keep it visible.

Preview the notification with the "Показать пример" button in settings, or:

```powershell
powershell -ExecutionPolicy Bypass -File .\razminka.ps1 -Test
```

### Uninstall

Run `uninstall.cmd`. It removes autostart and the Start menu shortcut and stops the reminder. Then you can delete the folder.

### Requirements

Windows 10/11 with the built-in Windows PowerShell 5.1.

## License

[MIT](LICENSE)
