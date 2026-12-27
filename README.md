<p align="center">
  <img src="assets/icon.png" alt="STORM ANDROID FILES" width="128" height="128"/>
</p>

<h1 align="center">STORM ANDROID FILES</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows_%26_Android-3b82f6?style=for-the-badge&logo=android&logoColor=white" alt="Platform Windows & Android"/>
  <img src="https://img.shields.io/badge/Language-Python-06b6d4?style=for-the-badge&logo=python&logoColor=white" alt="Language Python"/>
  <img src="https://img.shields.io/badge/UI-PyQt6-10b981?style=for-the-badge" alt="UI PyQt6"/>
  <img src="https://img.shields.io/badge/Protocol-ADB_USB_%26_Wi--Fi-8b5cf6?style=for-the-badge" alt="Protocol ADB USB & Wi-Fi"/>
  <img src="https://img.shields.io/badge/Streaming-scrcpy_60_FPS-f59e0b?style=for-the-badge" alt="Streaming scrcpy 60 FPS"/>
  <img src="https://img.shields.io/badge/Themes-Dark_%26_Light-ec4899?style=for-the-badge" alt="Themes Dark & Light"/>
</p>

## Описание

**STORM ANDROID FILES** - профессиональное десктопное приложение на Python и PyQt6 для комплексного управления Android-устройствами через ADB по кабелю USB и беспроводной сети Wi-Fi. Программа объединяет полноценный двухсторонний файловый менеджер с 6 режимами отображения, пакетный установщик APK с очередью задач и поддержкой перетаскивания (Drag & Drop), встроенный предпросмотр и интеграцию с scrcpy при 60 FPS, а также инструменты дистанционного управления питанием, вводом текста и мониторинга телеметрии устройства.

## Происхождение и форки

Проект **STORM ANDROID FILES** создан в рамках экосистемы STORM как единый графический центр управления Android-смартфонами, планшетами и ТВ-приставками без необходимости запоминать консольные команды ADB. Приложение объединяет проводник, установщик пакетов, трансляцию экрана scrcpy и телеметрию устройства в одном компактном окне с настраиваемыми темами и запоминанием параметров подключения.

## Описание технологического стека

- **Язык и среда выполнения**: Python - основная логика приложения, асинхронные очереди передачи файлов и взаимодействие с подпроцессами ADB/scrcpy.
- **Графический интерфейс**: PyQt6 - нативные виджеты, Drag & Drop обработчики, 6 режимов отображения файлов и система сменных тем оформления.
- **Инструментарий Android**: ADB (Android Debug Bridge) для файловых операций (Push/Pull), установки APK и управления питанием, а также scrcpy для потоковой трансляции экрана при 60 FPS.
- **Сервисы и конфигурация**: Механизм автообновления через GitHub Releases и локальное сохранение IP-адресов, геометрии окна и активной темы.

## Ключевые возможности

- **Подключение по USB и Wi-Fi**: Быстрое сопряжение по IP-адресу и кабелю с автоматическим обнаружением подключенных Android-устройств и переключением в сетевой режим ADB (tcpip 5555) одной кнопкой.
- **Полноценный файловый менеджер**: Навигация по внутренней памяти и SD-карте, 6 режимов просмотра (списки и значки), создание папок, переименование и удаление файлов.
- **Быстрая передача файлов (Push / Pull)**: Загрузка и скачивание данных с поддержкой Drag & Drop и очередью фоновых операций.
- **Пакетный APK-инсталлятор**: Установка одного или нескольких APK-файлов перетаскиванием в окно программы с наглядным индикатором прогресса и статуса.
- **Трансляция экрана и scrcpy**: Встроенный предпросмотр экрана и полная интеграция со scrcpy для управления устройством в реальном времени без задержек при 60 FPS.
- **Дистанционное управление и питание**: Эмуляция текстового ввода с клавиатуры ПК, вызов системных кнопок (Back, Home, Menu) и управление состояниями питания (Reboot, Shutdown, Recovery).
- **Мониторинг состояния устройства**: Отображение уровня заряда батареи, версии Android, модели смартфона или планшета и объема свободного пространства.
- **Темы оформления и автообновление**: Набор темных и светлых тем ("Hacker Green", "Deep Space", "Cyberpunk" и др.), сохранение IP-адресов и положения окна, а также встроенный механизм обновлений через GitHub Releases.

## Поддерживаемые платформы и форматы

- **Windows (десктопный клиент)**: Поставляется в виде автономного исполняемого файла `.exe`, не требует сложного развертывания окружения.
- **Android (целевые устройства)**: Поддерживает любые смартфоны, планшеты и медиаустройства с включенной отладкой по USB или ADB по сети Wi-Fi (`tcpip 5555`).

## Установка и запуск

- **Готовая сборка для Windows**: Скачайте актуальный исполняемый файл `.exe` (шаблон `STORM_ANDROID_FILES_*.exe`) из раздела GitHub Releases и запустите программу.
- **Подготовка Android-устройства**: Включите отладку по USB (USB Debugging) в параметрах разработчика на смартфоне или планшете и подтвердите RSA-ключ при первом подключении.
- **Запуск по Wi-Fi**: Подключите устройство по USB, нажмите кнопку перехода в режим ADB Wi-Fi (`tcpip 5555`), после чего соединяйтесь по локальному IP-адресу без кабеля.
- **Обновление приложения**: Используйте встроенный модуль автообновления, который проверяет новые релизы на GitHub и устанавливает их автоматически.

## Благодарности

- **Программы и утилиты**: Android Debug Bridge (ADB) для взаимодействия с устройствами и scrcpy для низколатентной трансляции и управления экраном при 60 FPS.
- **Технологии и библиотеки**: Python и графический фреймворк PyQt6 для создания нативного десктопного интерфейса с поддержкой Drag & Drop.
- **Протоколы и сервисы**: Протокол отладки ADB (USB и TCP/IP через порт 5555) и система доставки обновлений через GitHub Releases.
- **Дизайн и экосистема**: Коллекция тем оформления ("Hacker Green", "Deep Space", "Cyberpunk" и светлые палитры) в единой программной среде STORM.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

****STORM ANDROID FILES** - Professionelles Desktop-Werkzeug zur Steuerung von Android-Geraeten ueber ADB mit Dateimanager, APK-Installer und scrcpy.**

- **ADB-Verbindung per USB & Wi-Fi**: Automatische Geraeteerkennung sowie Ein-Klick-Aktivierung des Netzwerk-Debuggings (tcpip 5555).
- **Umfassender Dateimanager**: Verwaltung von internem Speicher und SD-Karte mit 6 Ansichtsmodi und Drag & Drop-Warteschlange.
- **Stapel-APK-Installer**: Installieren Sie APK-Pakete per Drag & Drop inklusive Fortschritts- und Statusanzeige.
- **scrcpy-Bildschirmspiegelung**: Integrierte Vorschau und verzoegerungsfreie Echtzeitsteuerung mit 60 FPS.
- **Fernsteuerung & Monitoring**: Texteingabe, System- und Power-Tasten sowie Anzeige von Akku, Speicherplatz und Android-Details.

Laden Sie die aktuelle `.exe`-Datei aus den GitHub Releases herunter und starten Sie die Anwendung bei aktiviertem USB-Debugging.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

****STORM ANDROID FILES** - Professional desktop manager for Android devices over ADB featuring file management, Drag & Drop APK installation, and scrcpy screen mirroring.**

- **USB & Wi-Fi ADB Connection**: Automatic device discovery with one-click network debugging mode (tcpip 5555).
- **Full-Featured File Manager**: Manage Internal and SD storage across 6 view modes with Drag & Drop Push/Pull task queues.
- **Batch APK Installer**: Drag-and-drop single or multiple APK packages with live progress and status tracking.
- **scrcpy Screen Mirroring**: Built-in screen preview and low-latency 60 FPS real-time device control.
- **Remote Control, Monitoring & Themes**: Keyboard text input, system/power actions, device telemetry, themes, and GitHub Releases auto-update.

Download the latest `.exe` release from GitHub Releases, enable USB Debugging on your Android device, and launch the app.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

****STORM ANDROID FILES** - Herramienta profesional de escritorio para administrar dispositivos Android mediante ADB con gestor de archivos, instalador APK y scrcpy.**

- **Conexion ADB por USB y Wi-Fi**: Deteccion automatica de dispositivos y modo de depuracion en red (tcpip 5555) con un clic.
- **Gestor de archivos completo**: Control total de memoria interna y tarjeta SD con 6 modos de vista y cola Drag & Drop.
- **Instalador de APK por lotes**: Arrastra y suelta paquetes APK con indicador de progreso y estado en tiempo real.
- **Duplicacion de pantalla con scrcpy**: Vista previa integrada y control fluido a 60 FPS sin latencia.
- **Control remoto y monitoreo**: Entrada de texto, botones de sistema y energia, temas visuales y estado de bateria y almacenamiento.

Descarga el ejecutable `.exe` desde GitHub Releases, activa la depuracion USB en Android y ejecuta la aplicacion.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

****STORM ANDROID FILES** - Outil bureautique professionnel pour gerer les appareils Android via ADB avec gestionnaire de fichiers, installateur APK et scrcpy.**

- **Connexion ADB USB et Wi-Fi**: Detection automatique des appareils et passage au mode reseau (tcpip 5555) en un clic.
- **Gestionnaire de fichiers complet**: Gestion de la memoire interne et carte SD avec 6 modes d'affichage et file Drag & Drop.
- **Installateur APK par lots**: Glissez-deposez vos fichiers APK avec suivi de progression et statut en direct.
- **Diffusion d'ecran scrcpy**: Apercu integre et controle en temps reel sans latence a 60 FPS.
- **Controle a distance et suivi**: Saisie de texte, touches systeme, gestion d'alimentation, themes et etat batterie/stockage.

Telechargez l'executable `.exe` depuis GitHub Releases, activez le debogage USB sur Android et lancez le programme.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

****STORM ANDROID FILES** - Strumento desktop professionale per gestire dispositivi Android tramite ADB con file manager, installer APK e mirroring scrcpy.**

- **Connessione ADB USB e Wi-Fi**: Rilevamento automatico dei dispositivi e attivazione della modalita di rete (tcpip 5555) in un clic.
- **Gestore file completo**: Controllo di memoria interna e scheda SD con 6 modalita di vista e coda Drag & Drop.
- **Installer APK in batch**: Trascina e rilascia pacchetti APK con indicatore di avanzamento e stato.
- **Mirroring schermo scrcpy**: Anteprima integrata e controllo in tempo reale a bassa latenza a 60 FPS.
- **Controllo remoto e monitoraggio**: Inserimento testo, tasti di sistema e alimentazione, temi grafici e stato di batteria e memoria.

Scarica l'eseguibile `.exe` da GitHub Releases, attiva il debug USB su Android e avvia il programma.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

****STORM ANDROID FILES** - Ferramenta desktop profissional para gerenciar dispositivos Android via ADB com gerenciador de arquivos, instalador APK e scrcpy.**

- **Conexao ADB via USB e Wi-Fi**: Deteccao automatica de dispositivos e ativacao do modo de rede (tcpip 5555) com um clique.
- **Gerenciador de arquivos completo**: Controle de armazenamento interno e SD com 6 modos de exibicao e fila Drag & Drop.
- **Instalador de APK em lote**: Arraste e solte arquivos APK com acompanhamento de progresso e status.
- **Espelhamento de tela scrcpy**: Pre-visualizacao integrada e controle em tempo real a 60 FPS sem atrasos.
- **Controle remoto e monitoramento**: Entrada de texto, botoes do sistema e energia, temas visuais e dados de bateria e espaco livre.

Baixe o executavel `.exe` em GitHub Releases, ative a depuracao USB no Android e execute o aplicativo.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

****STORM ANDROID FILES** - Cong cu desktop chuyen nghiep quan ly thiet bi Android qua ADB voi trinh quan ly tep, cai dat APK va trinh chieu scrcpy.**

- **Ket noi ADB qua USB & Wi-Fi**: Tu dong nhan dien thiet bi va bat che do go loi mang (tcpip 5555) chi voi mot nut bam.
- **Trinh quan ly tep toan dien**: Quan ly bo nho trong va the SD voi 6 che do xem va hang doi truyen Drag & Drop.
- **Cai dat APK hang loat**: Keo va tha cac tep APK de cai dat kem thanh tien trinh va trang thai truc quan.
- **Phan chieu man hinh scrcpy**: Xem truoc tich hop va dieu khien thoi gian thuc do tre thap o 60 FPS.
- **Dieu khien tu xa & giam sat**: Nhap van ban, phim he thong/nguon, theo doi pin/bo nho, giao dien da dang va tu cap nhat.

Tai tep `.exe` moi nhat tu GitHub Releases, bat USB Debugging tren Android va khoi chay chuong trinh.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

****STORM ANDROID FILES** - прафесійны дэсктопны інструмент для кіравання Android-прыладамі праз ADB з файлавым менеджарам, APK-інсталятарам i scrcpy.**

- **Падключэнне ADB па USB i Wi-Fi**: Аўтаматычны пошук прылад i пераключэнне ў сеткавы рэжым (tcpip 5555) адной кнопкай.
- **Магутны файлавы менеджар**: Праца з унутранай памяццю i SD-картай, 6 рэжымаў прагляду i чарга перадачы Drag & Drop.
- **Пакетны ўсталёўшчык APK**: Перацягвайце APK-файлы для ўсталёўкі з адсочваннем прагрэсу i статусу.
- **Трансляцыя экрана scrcpy**: Убудаваны перадпрагляд i кіраванне ў рэальным часе без затрымак пры 60 FPS.
- **Дыстанцыйнае кіраванне i маніторынг**: Увод тэксту, сістэмныя кнопкі, кіраванне сілкаваннем i звесткі аб батарэі i памяці.

Спампуйце выканальны файл `.exe` з раздзела GitHub Releases i запусціце яго, уключыўшы адладку па USB на Android.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

****STORM ANDROID FILES** - профессиональный инструмент для управления Android-устройствами через ADB с файловым менеджером, APK-инсталлятором и трансляцией экрана scrcpy.**

- **Подключение по USB и Wi-Fi**: Автоматическое обнаружение Android-устройств и перевод в сетевой режим ADB (tcpip 5555) одной кнопкой.
- **Файловый менеджер (6 режимов)**: Полное управление внутренней памятью и SD-картой с поддержкой Drag & Drop и очереди передачи.
- **Пакетная установка APK**: Перетаскивание одного или нескольких APK-файлов в окно с отображением прогресса и статуса.
- **Трансляция экрана scrcpy**: Встроенный предпросмотр и управление устройством в реальном времени при 60 FPS.
- **Управление, мониторинг и темы**: Эмуляция ввода, кнопки питания и навигации, данные о батарее и памяти, светлые/темные темы и автообновление.

Скачайте актуальный `.exe` из раздела GitHub Releases, включите отладку по USB на Android и запустите приложение.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

****STORM ANDROID FILES** - професійний десктопний інструмент для керування Android-пристроями через ADB із файловим менеджером, інсталятором APK та scrcpy.**

- **Підключення ADB через USB та Wi-Fi**: Автоматичне виявлення пристроїв і перемикання у мережевий режим (tcpip 5555) в один клік.
- **Повноцінний файловий менеджер**: Керування внутрішньою пам'яттю та SD-картою, 6 режимів перегляду та черга передачі Drag & Drop.
- **Пакетний інсталятор APK**: Перетягуйте APK-файли для встановлення з індикацією прогресу та статусу.
- **Трансляція екрана scrcpy**: Вбудований попередній перегляд і керування в реальному часі без затримок при 60 FPS.
- **Дистанційне керування та моніторинг**: Введення тексту, системні клавіші, керування живленням, теми оформлення та дані про батарею й пам'ять.

Завантажте виконуваний файл `.exe` з розділу GitHub Releases, увімкніть налагодження по USB на Android та запустіть програму.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

****STORM ANDROID FILES** - ADB کے ذریعے Android ڈیوائسز کے انتظام، فائل ٹرانسفر، APK انسٹالیشن اور scrcpy اسکرین مررنگ کے لیے پروفیشنل ڈیسک ٹاپ ٹول۔**

- **USB اور Wi-Fi کے ذریعے ADB کنکشن**: ڈیوائس کی خودکار شناخت اور ایک کلک میں نیٹ ورک ڈیبگنگ موڈ (tcpip 5555)۔
- **مکمل فائل مینیجر**: انٹرنل اور SD اسٹوریج کا انتظام، 6 ویو موڈز اور Drag & Drop ٹرانسفر قطار۔
- **بیچ APK انسٹالر**: ڈریگ اینڈ ڈراپ کے ذریعے متعدد APK فائلوں کی انسٹالیشن مع پیش رفت اور اسٹیٹس۔
- **scrcpy اسکرین مررنگ**: بلٹ ان اسکرین پری ویو اور 60 FPS پر کم تاخیر کے ساتھ رئیل ٹائم کنٹرول۔
- **ریموٹ کنٹرول اور مانیٹرنگ**: ٹیکسٹ ان پٹ، سسٹم و پاور بٹنز، بیٹری اور اسٹوریج کی معلومات اور تھیمز۔

GitHub Releases سے `.exe` فائل ڈاؤن لوڈ کریں، Android پر USB Debugging فعال کریں اور ایپ چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

****STORM ANDROID FILES** - اداة سطح مكتب احترافية لادارة اجهزة Android عبر ADB مع نقل الملفات وتثبيت APK وبث الشاشة scrcpy.**

- **اتصال ADB عبر USB وWi-Fi**: اكتشاف تلقائي للاجهزة مع تفعيل وضع الشبكة (tcpip 5555) بنقرة واحدة.
- **مدير ملفات متكامل**: ادارة الذاكرة الداخلية وبطاقة SD مع 6 اوضاع عرض ودعم السحب والافلات.
- **تثبيت حزم APK بالدفعات**: اسحب ملفات APK وافلتها للتثبيت مع متابعة التقدم والحالة مباشرة.
- **بث الشاشة عبر scrcpy**: معاينة مدمجة وتحكم فوري بزمن استجابة منخفض ومعدل 60 اطارا في الثانية.
- **التحكم عن بعد والمراقبة**: ادخال النص وازرار النظام وادارة الطاقة وعرض البطارية والمساحة المتاحة.

قم بتنزيل ملف التشغيل `.exe` من قسم GitHub Releases وتشغيله بعد تفعيل تصحيح اخطاء USB على جهاز Android.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

****STORM ANDROID FILES** - ADB के माध्यम से Android डिवाइस प्रबंधन, फाइल ट्रांसफर, APK इंस्टॉलेशन और scrcpy स्क्रीन मिररिंग के लिए पेशेवर डेस्कटॉप टूल।**

- **USB और Wi-Fi ADB कनेक्शन**: स्वचालित डिवाइस पहचान और एक क्लिक में नेटवर्क डिबगिंग मोड (tcpip 5555)।
- **संपूर्ण फाइल मैनेजर**: 6 व्यू मोड, Internal/SD स्टोरेज प्रबंधन और Drag & Drop ट्रांसफर कतार।
- **बैच APK इंस्टॉलर**: प्रगति और स्टेटस ट्रैकिंग के साथ ड्रैग-एंड-ड्रॉप APK इंस्टॉलेशन।
- **scrcpy स्क्रीन मिररिंग**: इन-बिल्ट स्क्रीन प्रीव्यू और 60 FPS पर लो-लेटेंसी रीयल-टाइम नियंत्रण।
- **रिमोट कंट्रोल और मॉनिटरिंग**: टेक्स्ट इनपुट, सिस्टम/पावर बटन, बैटरी, स्टोरेज और थीम सपोर्ट।

GitHub Releases से `.exe` फाइल डाउनलोड करें, Android पर USB Debugging चालू करें और ऐप चलाएं।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

****STORM ANDROID FILES** - ADB-এর মাধ্যমে Android ডিভাইস পরিচালনার জন্য ফাইল ম্যানেজার, APK ইনস্টলার ও scrcpy সমর্থিত পেশাদার ডেস্কটপ টুল।**

- **USB ও Wi-Fi ADB সংযোগ**: স্বয়ংক্রিয় ডিভাইস শনাক্তকরণ ও এক ক্লিকে নেটওয়ার্ক ডিবাগিং (tcpip 5555) মোড।
- **শক্তিশালী ফাইল ম্যানেজার**: Internal/SD স্টোরেজ ব্যবস্থাপনা, ৬টি ভিউ মোড এবং Drag & Drop ফাইল স্থানান্তর।
- **ব্যাচ APK ইনস্টলার**: ড্র্যাগ-অ্যান্ড-ড্রপের মাধ্যমে একাধিক APK ইনস্টলেশন ও অগ্রগতির লাইভ স্ট্যাটাস।
- **scrcpy স্ক্রিন মিররিং**: বিল্ট-ইন প্রিভিউ এবং কম ল্যাটেন্সিতে 60 FPS রিয়েল-টাইম নিয়ন্ত্রণ।
- **রিমোট কন্ট্রোল ও মনিটরিং**: টেক্সট ইনপুট, সিস্টেম ও পাওয়ার বাটন এবং ব্যাটারি, Android সংস্করণ ও স্টোরেজ তথ্য।

GitHub Releases থেকে `.exe` ফাইলটি ডাউনলোড করে চালু করুন এবং Android ডিভাইসে USB ডিবাগিং সক্রিয় করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

****STORM ANDROID FILES** - ファイル管理、APK一括導入、scrcpy画面ミラーリングを備えたADB経由のAndroid管理デスクトップツール。**

- **USB/Wi-Fi ADB接続**: デバイス自動検出とワンクリックのネットワークデバッグ(tcpip 5555)切り替えに対応。
- **高機能ファイルマネージャ**: 6種類の表示モードとDrag & Drop転送キューで内部ストレージやSDカードを管理。
- **一括APKインストーラ**: ドラッグ&ドロップで複数のAPKを連続インストールし進捗と状態を表示。
- **scrcpy画面ミラーリング**: 内蔵プレビューと60 FPSの低遅延リアルタイム操作を提供。
- **リモート操作と状態監視**: テキスト入力、システム/電源操作、バッテリーや空き容量の監視、テーマ切替を搭載。

GitHub Releasesから`.exe`をダウンロードし、Android端末でUSBデバッグを有効にして起動してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

****STORM ANDROID FILES** - 基于 ADB 的专业 Android 桌面管理工具，集文件管理、APK 批量安装与 scrcpy 实时投屏于一体。**

- **USB 与 Wi-Fi ADB 连接**: 自动识别设备，并支持一键切换至网络调试模式 (tcpip 5555)。
- **全功能文件管理器**: 支持内部存储与 SD 卡管理、6 种视图模式以及 Drag & Drop 传输队列。
- **批量 APK 安装器**: 通过拖放即可安装单个或多个 APK，并实时显示进度与状态。
- **scrcpy 屏幕投屏**: 内置屏幕预览并深度集成 scrcpy，实现 60 FPS 低延迟实时操控。
- **远程控制与状态监控**: 支持键盘文本输入、系统及电源按键、主题切换、电量与存储监控及自动更新。

从 GitHub Releases 下载最新 `.exe` 文件，在 Android 设备开启 USB 调试后直接运行即可。

</div>

</details>
