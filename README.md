# Veri-Dosyasi

`portfolio-midas` teknik analiz testleri için ham fiyat verisi. Kaynak: TradingView (MCP `get-ohlcv`), 1 saatlik barlar, normal seans, bölünmeye göre düzeltilmiş.

## ohlcv_1h/

Sütunlar: `t` (bar açılış zamanı, UTC), `o`, `h`, `l`, `c`, `v`.

| Hisse | Borsa | Bar | Başlangıç | Son |
|---|---|---|---|---|
| RKLB | NASDAQ | 8000 | 2022-05-13 | 2026-12-09 |
| SGML | NASDAQ | 8000 | 2022-05-06 | 2026-12-09 |
| UAMY | NYSE | 8000 | 2021-08-17 | 2026-12-09 |
| CRWV | NASDAQ | 2981 | 2025-03-28 | 2026-12-09 |
| WYFI | NASDAQ | 2355 | 2025-08-07 | 2026-12-09 |
| BIENY | BIST | 8000 | 2023-09-26 | 2026-12-10 |
| MIATK | BIST | 8000 | 2023-09-12 | 2026-12-10 |
| SASA | BIST | 8000 | 2023-09-27 | 2026-12-10 |
| SMRTG | BIST | 8000 | 2023-09-27 | 2026-12-10 |
| THYAO | BIST | 8000 | 2023-09-27 | 2026-12-10 |

BIST dosyalarının son günü (2026-12-10) seans ortasında çekildi, yarım gündür.

## Kullanım (yeni Claude Code oturumunda)

1. Oturuma iki repoyu da ekle: `portfolio-midas` ve `Veri-Dosyasi`.
2. Veriyi betiklerin baktığı yere kopyala:

```bash
mkdir -p portfolio-midas/teknik/is/test && cp Veri-Dosyasi/ohlcv_1h/*_1h.csv portfolio-midas/teknik/is/test/
```

3. Testler: `teknik/kod/v25_*.py`, `v26_trend_test.py` (ör. `python3 teknik/kod/v26_trend_test.py`).

Veriyi güncellemek için: TradingView MCP `get-ohlcv` ile 1h, 8000 bar → aynı biçimde `ohlcv_1h/<HİSSE>_1h.csv`.
