To seamlessly incorporate new fonts into your Maplibre style, follow these simplified steps:

1. **Font Selection:**
   Obtain the desired TTF or OTF font files from reputable sources like Google Fonts.

2. **Optimization with Glyphhanger:**
   Enhance performance and reduce file size by optimizing fonts using Glyphhanger. For instance, the Noto Sans font saw a drastic reduction from ~583 KB to just 47 KB with this tool. Execute for selected font:
```sh
glyphhanger --subset=NotoSans-Bold.ttf --formats=ttf --US_ASCII --whitelist=U+0104,U+0105,U+010C,U+010D,U+0116,U+0117,U+0119,U+201C,U+201E,U+0022,U+2013,U+012E,U+012F,U+0030,U+0031,U+0032,U+0033,U+0034,U+0035,U+0036,U+0037,U+0038,U+0039,U+003D,U+0041,U+005A,U+0061,U+007A,U+0160,U+016A,U+0172,U+017D,U+0161,U+016B,U+0173,U+017E
```

3. **Glyph Generation:**
   Utilize tools such as [MapLibre Font Maker](https://maplibre.org/font-maker/) to generate necessary glyphs. Place these glyphs in the designated "glyphs" directory within your style repository.

By adhering to these streamlined procedures, you'll ensure that your fonts are not only visually appealing but also optimized for efficient performance, enhancing overall user experience.