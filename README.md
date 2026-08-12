# Персональные PDF-сертификаты для Tilda Members

Готовый браузерный генератор персональных PDF-сертификатов для закрытых страниц Tilda Members.

Пользователь нажимает кнопку, скрипт получает его имя из профиля Tilda, добавляет имя в SVG-шаблон и скачивает PDF. Сервер, база данных и GitHub Pages не нужны.

## Возможности

- работает на любых страницах Tilda Members;
- можно подключить несколько страниц профиля;
- имя на русском и других языках отображается корректно;
- SVG-шаблон сохраняет векторное качество;
- сертификат можно заблокировать до нужной даты и времени;
- есть тестовый режим до наступления даты открытия;
- генерация происходит непосредственно в браузере пользователя;
- подходит для компьютеров, планшетов и мобильных браузеров.

## Состав репозитория

- certificate.svg - SVG-шаблон сертификата;
- js/jspdf.umd.min.js - библиотека jsPDF;
- js/svg2pdf.umd.min.js - библиотека svg2pdf.js;
- README.md - эта инструкция;
- LICENSES.md - информация об исходных библиотеках.

## Как подключить файлы без GitHub Pages

Файлы можно раздавать через jsDelivr. Для этого репозиторий должен быть публичным.

Формат ссылок:

~~~text
https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@main/certificate.svg
https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@main/js/jspdf.umd.min.js
https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@main/js/svg2pdf.umd.min.js
~~~

Для этого репозитория ссылки выглядят так:

~~~text
https://cdn.jsdelivr.net/gh/DiasMazhenov/tilda-certificate-assets@main/certificate.svg
https://cdn.jsdelivr.net/gh/DiasMazhenov/tilda-certificate-assets@main/js/jspdf.umd.min.js
https://cdn.jsdelivr.net/gh/DiasMazhenov/tilda-certificate-assets@main/js/svg2pdf.umd.min.js
~~~

При использовании в другом проекте замени USERNAME/REPOSITORY на данные своего GitHub-репозитория.

## 1. Подключение Tilda Members

В настройках сайта Tilda открой раздел добавления HTML-кода в Head и добавь Members-библиотеку:

~~~html
<script src="https://cdn.postnikovmd.com/tilda@1.6/members.min.js"></script>
~~~

Этот скрипт подключается один раз на уровне сайта. Не добавляй его повторно в блок T123.

## 2. Подготовка элементов в Tilda

У кнопки скачивания сертификата укажи CSS-класс:

~~~text
certificate-download
~~~

У элемента, в котором выводится имя пользователя, укажи CSS-класс:

~~~text
profile-name
~~~

Если в другом проекте используются другие классы, их нужно заменить в функциях getButtonRoot и getProfileName.

## 3. Код для блока T123

Создай HTML-блок T123 и вставь код ниже целиком.

Код ниже является рабочим примером. Для нового проекта нужно изменить настройки даты, ссылок, страниц и координат имени.

~~~html
<!-- T123: персональный сертификат для offline-member и online-member -->

<script src="https://cdn.jsdelivr.net/gh/DiasMazhenov/tilda-certificate-assets@main/js/jspdf.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/gh/DiasMazhenov/tilda-certificate-assets@main/js/svg2pdf.umd.min.js"></script>

<style>
  .certificate-disabled {
    opacity: 0.5 !important;
    pointer-events: none !important;
    cursor: not-allowed !important;
  }

  .certificate-loading {
    opacity: 0.7 !important;
    pointer-events: none !important;
  }
</style>

<script>
(function () {
  "use strict";

  var RELEASE_AT = Date.parse("2026-10-02T17:00:00+05:00");
  var TEST_MODE = new URLSearchParams(window.location.search).get("certificate_test") === "1";
  var TEMPLATE_URL = "https://cdn.jsdelivr.net/gh/DiasMazhenov/tilda-certificate-assets@main/certificate.svg";
  var PAGE_PATHS = ["/offline-member", "/online-member"];
  var CERTIFICATE_WIDTH_PT = 792;
  var CERTIFICATE_HEIGHT_PT = 612;
  var NAME_X = 1650;
  var NAME_Y = 1210;
  var NAME_MAX_WIDTH = 2200;
  var NAME_MAX_FONT_SIZE = 120;
  var NAME_MIN_FONT_SIZE = 58;

  if (PAGE_PATHS.indexOf(window.location.pathname) === -1) {
    return;
  }

  function isAvailable() {
    return TEST_MODE || Date.now() >= RELEASE_AT;
  }

  function getButtonRoot() {
    return document.querySelector(".certificate-download");
  }

  function getButtonLabelElement(root) {
    return root.querySelector(".tn-atom__button-text") || root.querySelector(".tn-atom") || root;
  }

  function setButtonState() {
    var root = getButtonRoot();
    if (!root) {
      return;
    }

    var available = isAvailable();
    var label = getButtonLabelElement(root);

    root.classList.toggle("certificate-disabled", !available);
    root.setAttribute("aria-disabled", String(!available));
    root.setAttribute("title", available ? "Скачать сертификат" : "Сертификат станет доступен 2 октября в 17:00");

    if (label) {
      label.textContent = available
        ? "Скачать сертификат"
        : "Сертификат станет доступен 2 октября в 17:00";
    }
  }

  function getProfileName() {
    var element = document.querySelector(".profile-name");
    if (!element) {
      return "";
    }

    var atom = element.querySelector(".tn-atom");
    var value = (atom || element).textContent || "";
    value = value.replace(/\s+/g, " ").trim();

    if (!value || value === "Ваше имя" || value === "Имя пользователя") {
      return "";
    }

    return value;
  }

  function getFontSize(name) {
    var estimatedWidth = name.length * 62;
    return Math.max(
      NAME_MIN_FONT_SIZE,
      Math.min(NAME_MAX_FONT_SIZE, Math.floor(NAME_MAX_FONT_SIZE * NAME_MAX_WIDTH / Math.max(NAME_MAX_WIDTH, estimatedWidth)))
    );
  }

  function createNameImage(documentObject, name) {
    var canvas = document.createElement("canvas");
    var scale = 2;
    var canvasWidth = NAME_MAX_WIDTH * scale;
    var canvasHeight = 220 * scale;
    var fontSize = getFontSize(name) * scale;
    var context = canvas.getContext("2d");

    canvas.width = canvasWidth;
    canvas.height = canvasHeight;

    context.clearRect(0, 0, canvasWidth, canvasHeight);
    context.font = "700 " + fontSize + "px Arial, Helvetica, sans-serif";
    context.fillStyle = "#001A33";
    context.textAlign = "center";
    context.textBaseline = "middle";
    context.fillText(name, canvasWidth / 2, canvasHeight / 2);

    var image = documentObject.createElementNS("http://www.w3.org/2000/svg", "image");
    var imageX = NAME_X - NAME_MAX_WIDTH / 2;
    var imageY = NAME_Y - 110;
    var imageHref = canvas.toDataURL("image/png");

    image.setAttribute("x", String(imageX));
    image.setAttribute("y", String(imageY));
    image.setAttribute("width", String(NAME_MAX_WIDTH));
    image.setAttribute("height", "220");
    image.setAttribute("preserveAspectRatio", "none");
    image.setAttribute("href", imageHref);
    image.setAttributeNS("http://www.w3.org/1999/xlink", "xlink:href", imageHref);

    return image;
  }

  async function buildCertificate() {
    var name = getProfileName();
    if (!name) {
      throw new Error("Имя пользователя ещё не загрузилось. Обнови страницу и попробуй снова.");
    }

    if (!window.jspdf || typeof window.jspdf.jsPDF !== "function") {
      throw new Error("Не загрузилась библиотека jsPDF.");
    }

    var response = await fetch(TEMPLATE_URL, { cache: "no-store" });
    if (!response.ok) {
      throw new Error("Не удалось загрузить SVG-шаблон сертификата.");
    }

    var svgText = await response.text();
    var svgDocument = new DOMParser().parseFromString(svgText, "image/svg+xml");
    var svgElement = svgDocument.documentElement;

    if (!svgElement || svgElement.nodeName.toLowerCase() !== "svg") {
      throw new Error("SVG-шаблон имеет некорректную структуру.");
    }

    svgElement.appendChild(createNameImage(svgDocument, name));

    var pdf = new window.jspdf.jsPDF({
      orientation: "landscape",
      unit: "pt",
      format: [CERTIFICATE_WIDTH_PT, CERTIFICATE_HEIGHT_PT],
      compress: true
    });

    if (typeof pdf.svg !== "function") {
      throw new Error("Не подключилась библиотека svg2pdf.js.");
    }

    await pdf.svg(svgElement, {
      x: 0,
      y: 0,
      width: CERTIFICATE_WIDTH_PT,
      height: CERTIFICATE_HEIGHT_PT
    });

    pdf.save("certificate.pdf");
  }

  function init() {
    var root = getButtonRoot();
    if (!root || root.dataset.certificateInitialized === "1") {
      return;
    }

    root.dataset.certificateInitialized = "1";
    setButtonState();

    root.addEventListener("click", function (event) {
      if (!isAvailable()) {
        event.preventDefault();
        event.stopPropagation();
        return;
      }

      event.preventDefault();
      event.stopPropagation();
      root.classList.add("certificate-loading");

      buildCertificate()
        .catch(function (error) {
          console.error("Certificate generation error:", error);
          alert(error.message || "Не удалось создать сертификат.");
        })
        .finally(function () {
          root.classList.remove("certificate-loading");
          setButtonState();
        });
    }, true);

    window.setInterval(setButtonState, 1000);
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", init);
  } else {
    init();
  }
}());
</script>

~~~

## Что изменить для другого проекта

В начале скрипта измени следующие значения:

~~~js
var RELEASE_AT = Date.parse("2026-10-02T17:00:00+05:00");
~~~

Дата и время открытия сертификата в формате ISO. Часовой пояс для Астаны: +05:00.

~~~js
var TEMPLATE_URL = "https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@main/certificate.svg";
~~~

Ссылка на SVG-шаблон в своем публичном GitHub-репозитории.

~~~js
var PAGE_PATHS = ["/offline-member", "/online-member"];
~~~

Адреса страниц Tilda Members, на которых должна работать кнопка.

~~~js
var NAME_X = 1650;
var NAME_Y = 1210;
~~~

Координаты имени внутри SVG-шаблона размером 3300 × 2550. Чтобы опустить имя ниже, увеличь NAME_Y. Чтобы поднять выше, уменьши это значение.

Если в проекте используются другие CSS-классы, измени:

~~~js
document.querySelector(".certificate-download")
document.querySelector(".profile-name")
~~~

## 4. Тестирование

До наступления даты сертификат заблокирован. Для теста добавь к адресу страницы:

~~~text
?certificate_test=1
~~~

Например:

~~~text
https://example.com/member?certificate_test=1
~~~

После публикации страницы обнови её с очисткой кеша браузера.

## Важные замечания

- members.min.js подключается в Head только один раз.
- jsPDF и svg2pdf подключаются внутри T123.
- Старый и новый код генератора нельзя подключать одновременно.
- Имя формируется через Canvas, поэтому обычный SVG-тег text для имени использовать не нужно.
- Если репозиторий или файл перемещён, обнови TEMPLATE_URL и ссылки на библиотеки.
- После загрузки новых файлов в GitHub jsDelivr может некоторое время использовать кешированную версию.

## Лицензии

Информация об исходных библиотеках находится в файле LICENSES.md.

