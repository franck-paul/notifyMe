# Changelog

## 9.1 — 2026-12-17

- Wait for user interaction on errors (if catched) and warning notices

## 9.0 — 2026-11-08

- DC 2.40+
- Use adminPageNotificationErrorV2 rather than deprecated adminPageNotificationError, DC 2.40+
- Use Html/Form/Note rather than Para when it is applicable
- Enforces some verification before registering module

## 8.0 — 2026-08-03

- Use field() rather than f() (readability)
- Avoid using magic _get(), _set() methods of MetaRecord (2.39+)
- Avoid using magic methods for user preferences and blog settings (2.39+)
- Use MetaRecord::strField(), MetaRecord::intField() and MetaRecord::boolField() whenever is possible

## 7.0 — 2026-05-14

- Use images/favicon.svg rather than deleted favicon.ico (since DC 2.38)
- Harmonize usage of App::blogWorkspace()::NS_... and App::userWorkspace()::WS_... (and use short version of constant name for types)

## 6.2 — 2026-03-31

- DA -&gt; DC

## 6.1 — 2025-09-22

- Use backend services rather than static calls

## 6.0 — 2025-09-07

- DC 2.36 compliance

## 5.1 — 2025-07-14

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.0 — 2025-01-09

- 2.33 compliance

## 4.3.1 — 2024-10-11

- Better with a correct counter

## 4.3 — 2024-10-08

- Ignore also alternative emails and urls of connected user

## 4.2 — 2024-08-26

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.1 — 2023-10-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.0 — 2023-10-24

- Use instanced item constants rather than interface ones
- 2.28 compliance

## 3.0 — 2023-08-26

- Dotclear 2.27 compliance, PHP 8.1+

## 2.2.4 — 2023-06-27

- Add local static $init variable

## 2.2.3 — 2023-05-22

- Minify fix

## 2.2.2 — 2023-05-21

- Minify resources

## 2.2.1 — 2023-05-21

- Fix argument type for getPostMedia()

## 2.2 — 2023-05-15

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.1 — 2023-05-10

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.0.1 — 2023-05-04

- Fix argument type

## 2.0 — 2023-05-01

- Prepare 2.26

## 1.2 — 2022-12-29

- use dotclear.jsonServicesGet() rather than dotclear.services()

## 1.1 — 2022-12-29

- Minified versions
- New install

## 1.0 — 2022-11-30

- Dotclear 2.24 compliance

## 0.9.1 — 2022-08-14

- Usual oups :-)

## 0.9 — 2022-08-12

- Update default branch in _define.php for alternative repository
- Add alternative repository

## 0.8 — 2021-08-07

- Dotclear 2.19 compliance

## 0.7 — 2020-04-06

- Avoid double pass
- Add user interaction option
- No more inline JS
- ES6 is coming
- short notation for array (array() → [])

## 0.6 — 2016-12-28

- 2.11 dependency
- behaviors modification update
- Bugfixes and an extra option for Dotclear error messages
- Add an option to replace Dotclear standard notices (success, warning, error), next release will be 0.6, Dotclear 2.11 min

## 0.5 — 2016-08-16

- REST only in admin mode
- Using dcPage::cssLoad, dcPage::jsLoad and dcPage::getPF is a better way to load plugin resources

## 0.4 — 2015-09-27

- Add a 4 seconds timeout for notification display
- Avoid using same var's name as global's ones

## 0.3 — 2015-07-09

- - Add per-notification activation - Do not notify on own comments/trackbacks (we presume that you know what you have juste done)
- README completed

## 0.2 — 2015-07-08

- Second relaease 0.2, with currently edited entry survey
- README.md edited online with Bitbucket

## 0.1 — 2015-07-07

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.
