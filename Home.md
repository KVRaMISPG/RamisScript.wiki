# RamisScript: Путь к совершенству кремния / Master Guide
*(c) 2026 KV/RaMIS Project Group*

---

Добро пожаловать в официальную базу знаний и руководство по языку **RamisScript (RSMC)** — baremetal-языку системного программирования и автономному JIT-компилятору с нулевым оверхедом. Проект создан с нуля 15-летним разработчиком Валерием Кравченко.

Выберите язык руководства / Select your documentation language:

* 🇷🇺 **[Русская версия (RU)](#руководство-на-русском-языке-ru)**
* 🇬🇧 **[English Version (EN)](#english-manual-en)**

---

## 🇷🇺 Руководство на русском языке (RU)

Полное пошаговое руководство по архитектуре, синтаксису и низкоуровневому программированию на RamisScript:

1. **[[RU-01-Манифест|Глава 1. От мечты об операционной системе к компилятору на FASM]]**
2. **[[RU-02-Синтаксис|Глава 2. Базовый синтаксис, функции и подпрограммы]]**
3. **[[RU-03-Режимы|Глава 3. Философия нулевого оверхеда: система mode и enable]]**
4. **[[RU-04-Инъекции|Глава 4. Аппаратные инъекции: HEX, C и ассемблер]]**
5. **[[RU-05-FAQ|Глава 5. FAQ (Частые вопросы)]]**
6. **[[RU-06-Благодарности|Глава 6. Посвящения и благодарности]]**
7. **[[RU-07-Словарь|Глава 7. Словарь терминов для начинающих (Для дедушек и новичков)]]**
8. **[[RU-08-Лицензия|Глава 8. Лицензия MIT]]**

---

## 🇬🇧 English Manual (EN)

Comprehensive reference manual and tutorial for the RamisScript low-level engine:

1. **[[EN-01-Manifesto|Chapter 1. From an OS Dream to a FASM Compiler]]**
2. **[[EN-02-Syntax|Chapter 2. Basic Syntax, Functions & Subroutines]]**
3. **[[EN-03-Modes|Chapter 3. Zero-Overhead Philosophy: mode & enable Systems]]**
4. **[[EN-04-Injections|Chapter 4. Hardware Injections: HEX, C & Assembly]]**
5. **[[EN-05-FAQ|Chapter 5. FAQ]]**
6. **[[EN-06-Acknowledgments|Chapter 6. Dedications & Acknowledgements]]**
7. **[[EN-07-Glossary|Chapter 7. Glossary for Beginners]]**
8. **[[EN-08-License|Chapter 8. License]]**

---

### 🚀 Быстрый старт (Quick Start)

```bash
# Клонирование и установка / Clone and install
git clone [https://github.com/KVRaMISPG/RamisScript.git](https://github.com/KVRaMISPG/RamisScript.git)
cd RamisScript
chmod +x install.sh
./install.sh

# Запуск аппаратных утилит через JIT / Run instantly via JIT
ramisc -jit examples/utils.rsmc
```