# Privacy Policy — Sakan | سياسة الخصوصية | Politique de Confidentialité

**App:** Sakan — Building Management System  
**Developer:** Omar Hasan / umrhsn  
**Last Updated:** August 9, 2026  
**Contact:** [your-email@example.com]

---

This policy is available in **English**, **Arabic (عربي)**, and **French (Français)** below.

---

# English

## Privacy Policy for Sakan

### 1. Introduction

Welcome to **Sakan**, a building management application developed by **Omar Hasan (umrhsn)**. This
Privacy Policy explains how Sakan handles information when you use our mobile application on
Android (and other platforms).

We are committed to protecting your privacy. Please read this policy carefully.

---

### 2. Information We Collect

#### 2.1 Data You Enter Into the App (Stored Locally on Your Device)

Sakan stores all data **exclusively on your device** using an offline-first local database (Isar).
No data is transmitted to our servers or any third-party servers.

The data you enter and that is stored locally includes:

| Category                    | Examples                                                                               |
|-----------------------------|----------------------------------------------------------------------------------------|
| **Flat / Unit Information** | Unit name, flat number, owner/resident name                                            |
| **Payment Records**         | Monthly dues paid/owed per flat, payment dates, amounts                                |
| **Expense Records**         | Building expenses, descriptions, categories, amounts, dates                            |
| **Extra Collections**       | One-off collections (e.g., elevator repair), per-flat contributions                    |
| **Financial Settings**      | Monthly due amounts, effective dates, fund opening balance                             |
| **App Preferences**         | Theme (light/dark), language (Arabic/English/French), currency, accessibility settings |

**All of this data remains on your device at all times.** We have no access to it, and it is never
uploaded to any server.

#### 2.2 Data Collected by Third Parties (Google AdMob)

Sakan displays **banner advertisements** served by **Google AdMob**. By using the app, you agree
that Google may collect certain data for the purpose of serving relevant ads, including:

- **Device identifiers** (e.g., Android Advertising ID)
- **Approximate location** (based on IP address)
- **App usage data** for ad personalization

This data is collected and processed by **Google LLC** according
to [Google's Privacy Policy](https://policies.google.com/privacy). We do not receive or store this
data ourselves.

You can opt out of personalized ads via: **Settings → Google → Ads → Opt out of Ads Personalization
**.

---

### 3. How We Use Your Data

Since all your data is stored locally on your device, we use it **only to provide the app's features
**:

- Display financial summaries, payment statuses, and expense reports
- Generate PDF reports for printing or sharing
- Perform backup/restore via your device's file system or share sheet
- Provide CSV import functionality for migrating from Excel sheets

We do **not** use your data for analytics, profiling, or marketing.

---

### 4. Data Storage & Security

- **Local Storage:** All building management data is stored in an **Isar NoSQL database** on your
  device. App preferences are stored in **SharedPreferences**.
- **Encryption:** Sensitive database configuration data is protected using **Flutter Secure Storage
  ** (AES encryption via Android Keystore / iOS Keychain).
- **No Internet Access for Data:** The app does not send your building or financial data over the
  internet. The internet permission is requested solely for loading Google AdMob advertisements.
- **Backup:** You can manually export your data as a JSON backup file via **Settings → Backup**. You
  are responsible for where you save or send this file.

---

### 5. Permissions We Request

| Permission             | Purpose                                                                |
|------------------------|------------------------------------------------------------------------|
| `INTERNET`             | Required to load Google AdMob banner ads                               |
| `ACCESS_NETWORK_STATE` | Required by Google AdMob SDK to check connectivity                     |
| Storage Read/Write     | Required to export PDF reports and import/export JSON/CSV backup files |

---

### 6. Children's Privacy

Sakan is intended for use by **building administrators and property managers** and is not directed
at children under the age of 13. We do not knowingly collect personal information from children.

---

### 7. Data Sharing

We **do not sell, trade, or share** your personal data with any third party, except as described in
Section 2.2 regarding Google AdMob's own data practices.

---

### 8. Your Rights

Since all data is stored locally on your device:

- **Access & Export:** You can view all your data within the app, and export it via the built-in
  backup feature.
- **Deletion:** You can delete any record from within the app, or uninstall the app to remove all
  data from your device.
- **Portability:** The JSON backup feature allows you to export all your data in a portable format
  at any time.

---

### 9. Changes to This Policy

We may update this Privacy Policy from time to time. Any changes will be reflected with a new "Last
Updated" date. We encourage you to review this policy periodically.

---

### 10. Contact Us

**Omar Hasan**  
**Company:** umrhsn  
**Email:** [your-email@example.com]

---
---

# عربي — سياسة الخصوصية

## سياسة الخصوصية لتطبيق سكن (Sakan)

### 1. المقدمة

مرحبًا بك في **سكن**، تطبيق إدارة المباني الذي طوّره **عمر حسن (umrhsn)**. توضّح سياسة الخصوصية هذه
كيفية تعامل التطبيق مع المعلومات عند استخدامه على هاتفك المحمول.

نحن ملتزمون بحماية خصوصيتك. يُرجى قراءة هذه السياسة بعناية.

---

### 2. المعلومات التي نجمعها

#### 2.1 البيانات التي تدخلها في التطبيق (مخزّنة محليًا على جهازك)

يخزّن تطبيق **سكن** جميع البيانات **حصريًا على جهازك** باستخدام قاعدة بيانات محلية تعمل دون إنترنت (
Isar). لا يتم إرسال أي بيانات إلى خوادمنا أو خوادم أطراف ثالثة.

البيانات التي تدخلها وتُحفظ محليًا تشمل:

| الفئة                     | أمثلة                                                                          |
|---------------------------|--------------------------------------------------------------------------------|
| **معلومات الشقق/الوحدات** | اسم الوحدة، رقم الشقة، اسم المالك/الساكن                                       |
| **سجلات الدفعات**         | الاشتراكات الشهرية المدفوعة/المستحقة لكل شقة، تواريخ الدفع، المبالغ            |
| **سجلات المصروفات**       | مصروفات المبنى، الوصف، الفئات، المبالغ، التواريخ                               |
| **التحصيلات الإضافية**    | تحصيلات خاصة (مثل إصلاح المصعد)، مساهمة كل شقة                                 |
| **الإعدادات المالية**     | مبالغ الاشتراك الشهري، تواريخ السريان، الرصيد الافتتاحي للصندوق                |
| **تفضيلات التطبيق**       | المظهر (فاتح/داكن)، اللغة (عربي/إنجليزي/فرنسي)، العملة، إعدادات إمكانية الوصول |

**تبقى جميع هذه البيانات على جهازك في جميع الأوقات.** لا يمكننا الوصول إليها، ولا يتم رفعها إلى أي
خادم.

#### 2.2 البيانات التي تجمعها أطراف ثالثة (Google AdMob)

يعرض تطبيق سكن **إعلانات بانر** يقدّمها **Google AdMob**. باستخدام التطبيق، فإنك توافق على أن Google
قد تجمع بيانات معينة لغرض عرض إعلانات مناسبة، تشمل:

- **معرّفات الجهاز** (مثل معرف إعلانات Android)
- **الموقع التقريبي** (بناءً على عنوان IP)
- **بيانات استخدام التطبيق** لتخصيص الإعلانات

تُجمع هذه البيانات وتُعالَج بواسطة **Google LLC** وفقًا
لـ [سياسة خصوصية Google](https://policies.google.com/privacy). نحن لا نتلقى هذه البيانات ولا
نخزّنها.

يمكنك إلغاء الاشتراك في الإعلانات المخصصة من: **الإعدادات ← Google ← الإعلانات ← إلغاء الاشتراك في
تخصيص الإعلانات**.

---

### 3. كيفية استخدام بياناتك

بما أن جميع بياناتك مخزّنة محليًا، نستخدمها **فقط لتوفير ميزات التطبيق**:

- عرض الملخصات المالية وحالات الدفع وتقارير المصروفات
- إنشاء تقارير PDF للطباعة أو المشاركة
- إجراء النسخ الاحتياطي/الاستعادة عبر نظام ملفات جهازك
- توفير وظيفة استيراد CSV للترحيل من جداول Excel

نحن **لا** نستخدم بياناتك للتحليل أو التنميط أو التسويق.

---

### 4. تخزين البيانات وأمانها

- **التخزين المحلي:** يتم تخزين جميع بيانات إدارة المبنى في قاعدة بيانات **Isar NoSQL** على جهازك.
- **التشفير:** تُحمى البيانات الحساسة باستخدام **Flutter Secure Storage** (تشفير AES عبر Android
  Keystore / iOS Keychain).
- **لا اتصال إنترنت للبيانات:** إذن الإنترنت مطلوب فقط لتحميل إعلانات Google AdMob.
- **النسخ الاحتياطي:** يمكنك تصدير بياناتك يدويًا كملف JSON من **الإعدادات ← النسخ الاحتياطي**. أنت
  مسؤول عن مكان حفظ هذا الملف.

---

### 5. الأذونات التي نطلبها

| الإذن                  | الغرض                                                        |
|------------------------|--------------------------------------------------------------|
| `INTERNET`             | مطلوب لتحميل إعلانات Google AdMob البانر                     |
| `ACCESS_NETWORK_STATE` | مطلوب من SDK Google AdMob للتحقق من الاتصال                  |
| التخزين (قراءة/كتابة)  | مطلوب لتصدير تقارير PDF واستيراد/تصدير ملفات النسخ الاحتياطي |

---

### 6. خصوصية الأطفال

التطبيق مخصص لـ**مديري المباني والعقارات** وليس موجهًا للأطفال دون سن 13 عامًا.

---

### 7. مشاركة البيانات

نحن **لا نبيع أو نتاجر أو نشارك** بياناتك الشخصية مع أي طرف ثالث، باستثناء ما هو موضح في القسم 2.2
فيما يتعلق بممارسات Google AdMob.

---

### 8. حقوقك

- **الوصول والتصدير:** يمكنك عرض جميع بياناتك داخل التطبيق وتصديرها عبر ميزة النسخ الاحتياطي.
- **الحذف:** يمكنك حذف أي سجل من داخل التطبيق، أو إلغاء تثبيت التطبيق لإزالة جميع البيانات.
- **قابلية النقل:** تتيح لك ميزة النسخ الاحتياطي بصيغة JSON تصدير جميع بياناتك في أي وقت.

---

### 9. التغييرات على هذه السياسة

قد نحدّث هذه السياسة من وقت لآخر. ستنعكس أي تغييرات بتاريخ "آخر تحديث" جديد.

---

### 10. تواصل معنا

**عمر حسن**  
**الشركة:** umrhsn  
**البريد الإلكتروني:** [your-email@example.com]

---
---

# Français — Politique de Confidentialité

## Politique de Confidentialité de Sakan

### 1. Introduction

Bienvenue dans **Sakan**, une application de gestion d'immeuble développée par **Omar Hasan (umrhsn)
**. Cette Politique de Confidentialité explique comment Sakan traite les informations lorsque vous
utilisez notre application mobile.

Nous nous engageons à protéger votre vie privée. Veuillez lire attentivement cette politique.

---

### 2. Informations que Nous Collectons

#### 2.1 Données que Vous Saisissez dans l'Application (Stockées Localement sur Votre Appareil)

Sakan stocke toutes les données **exclusivement sur votre appareil** grâce à une base de données
locale hors ligne (Isar). Aucune donnée n'est transmise à nos serveurs ou à des serveurs tiers.

| Catégorie                             | Exemples                                                                            |
|---------------------------------------|-------------------------------------------------------------------------------------|
| **Informations sur les appartements** | Nom de l'unité, numéro, nom du propriétaire/résident                                |
| **Enregistrements de paiements**      | Cotisations mensuelles payées/dues, dates, montants                                 |
| **Enregistrements de dépenses**       | Dépenses du bâtiment, descriptions, catégories, montants, dates                     |
| **Collections supplémentaires**       | Collectes ponctuelles (ex. : réparation d'ascenseur), contributions par appartement |
| **Paramètres financiers**             | Montants des cotisations, dates d'entrée en vigueur, solde d'ouverture du fonds     |
| **Préférences de l'application**      | Thème, langue (arabe/anglais/français), devise, accessibilité                       |

**Toutes ces données restent sur votre appareil en permanence.** Nous n'y avons aucun accès et elles
ne sont jamais téléchargées vers un serveur.

#### 2.2 Données Collectées par des Tiers (Google AdMob)

Sakan affiche des **annonces bannières** diffusées par **Google AdMob**. En utilisant l'application,
vous acceptez que Google puisse collecter certaines données, notamment :

- **Identifiants de l'appareil** (par exemple, l'identifiant publicitaire Android)
- **Localisation approximative** (basée sur l'adresse IP)
- **Données d'utilisation** pour la personnalisation des annonces

Ces données sont traitées par **Google LLC** conformément à
la [Politique de Confidentialité de Google](https://policies.google.com/privacy). Nous ne recevons
pas et ne stockons pas ces données.

Refus des annonces personnalisées : **Paramètres → Google → Annonces → Désactiver la
personnalisation des annonces**.

---

### 3. Comment Nous Utilisons Vos Données

Nous utilisons vos données **uniquement pour fournir les fonctionnalités de l'application** :

- Afficher les résumés financiers, statuts de paiement et rapports de dépenses
- Générer des rapports PDF pour l'impression ou le partage
- Effectuer des sauvegardes/restaurations via le système de fichiers de votre appareil
- Fournir une fonctionnalité d'importation CSV pour migrer depuis des feuilles Excel

Nous **n'utilisons pas** vos données à des fins d'analyse, de profilage ou de marketing.

---

### 4. Stockage et Sécurité des Données

- **Stockage local :** Toutes les données sont stockées dans une base de données **Isar NoSQL** sur
  votre appareil.
- **Chiffrement :** Les données sensibles sont protégées par **Flutter Secure Storage** (AES via
  Android Keystore / iOS Keychain).
- **Pas de transfert Internet :** L'autorisation Internet est demandée uniquement pour charger les
  publicités Google AdMob.
- **Sauvegarde :** Vous pouvez exporter vos données en JSON via **Paramètres → Sauvegarde**. Vous
  êtes responsable de la destination du fichier exporté.

---

### 5. Autorisations que Nous Demandons

| Autorisation              | Objectif                                                                         |
|---------------------------|----------------------------------------------------------------------------------|
| `INTERNET`                | Nécessaire pour charger les bannières publicitaires Google AdMob                 |
| `ACCESS_NETWORK_STATE`    | Requis par le SDK Google AdMob pour vérifier la connectivité                     |
| Stockage Lecture/Écriture | Nécessaire pour exporter des rapports PDF et les fichiers de sauvegarde JSON/CSV |

---

### 6. Confidentialité des Enfants

Sakan est destiné aux **gestionnaires d'immeubles** et n'est pas destiné aux enfants de moins de 13
ans. Nous ne collectons pas sciemment d'informations personnelles auprès d'enfants.

---

### 7. Partage des Données

Nous **ne vendons, n'échangeons ni ne partageons** vos données personnelles avec aucun tiers, à
l'exception de ce qui est décrit à la Section 2.2 concernant Google AdMob.

---

### 8. Vos Droits

- **Accès et Export :** Vous pouvez consulter toutes vos données dans l'application et les exporter
  via la sauvegarde intégrée.
- **Suppression :** Vous pouvez supprimer tout enregistrement depuis l'application, ou désinstaller
  l'application.
- **Portabilité :** La sauvegarde JSON vous permet d'exporter toutes vos données à tout moment.

---

### 9. Modifications de Cette Politique

Nous pouvons mettre à jour cette Politique de Confidentialité de temps à autre. Toute modification
sera reflétée par une nouvelle date de "Dernière mise à jour".

---

### 10. Nous Contacter

**Omar Hasan**  
**Société :** umrhsn  
**E-mail :** [your-email@example.com]
