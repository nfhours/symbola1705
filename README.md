# symbola1705

Data for the book «Symbola et emblemata», Amsterdam, 1705 («Символы и емблемата») of https://github.com/nfhours/library.
Published via GitHub Pages: https://nfhours.github.io/symbola1705/

Source scans (public domain): Getty Research Institute via Internet Archive, https://archive.org/details/symbolaetemblema00lafe

## Структура
- `book.json`: паспорт книги, надписи, темы и группы, страница «Книга» на трёх языках, размеры картинок
- `entries.json`: 840 гравюр: девиз на восьми языках, смысл, что нарисовано, пояснение, история (у 60); ru / en / fr
- `img/<номер>.webp`: гравюра в полном размере, вокруг круга прозрачно; `thumb/<номер>.webp`: для списков
- `str/<номер>.webp`: строка русского девиза, как она напечатана в книге
- `str/en/`, `str/fr/`: то же для английского и французского девиза; у № 168 английского в книге нет
- `stena/<номер>.webp`: круги для стены «Гравюры» и страницы «Книга»
- `kniga/`: титул и страница книги
- `lib-thumb.webp`: миниатюра для библиотеки

Сборка: `tools/build_symbola1705.py` в nfhours/library. Править здесь руками не нужно: следующая сборка перезапишет.
Старые опечатки в русских девизах стоят намеренно: так в книге.
