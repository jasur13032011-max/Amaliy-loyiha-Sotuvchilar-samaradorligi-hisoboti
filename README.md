# Amaliy-loyiha-Sotuvchilar-samaradorligi-hisoboti
[sotuvchilar_samaradorligi_hisoboti.sql](https://github.com/user-attachments/files/36885425/sotuvchilar_samaradorligi_hisoboti.sql)
-- ============================================================================
-- AMALIY LOYIHA: SOTUVCHILAR SAMARADORLIGI HISOBOTI (PostgreSQL)
-- ============================================================================
-- Sxema: mahsulotlar, sotuvlar, sotuv_qatorlari
-- Test ma'lumotlari: generate_series orqali 12 000 ta sotuv_qatorlari qatori (> 10 000)

DROP TABLE IF EXISTS sotuv_qatorlari;
DROP TABLE IF EXISTS sotuvlar;
DROP TABLE IF EXISTS mahsulotlar;

-- 1. Sxema yaratish
CREATE TABLE mahsulotlar (
    id      SERIAL PRIMARY KEY,
    nomi    VARCHAR(120)   NOT NULL,
    narx    NUMERIC(12, 2) NOT NULL CHECK (narx > 0)
);

CREATE TABLE sotuvlar (
    id         SERIAL PRIMARY KEY,
    sotuvchi   VARCHAR(100) NOT NULL,
    hudud      VARCHAR(60)  NOT NULL,
    sana       DATE         NOT NULL
);

CREATE TABLE sotuv_qatorlari (
    id           SERIAL PRIMARY KEY,
    sotuv_id     INT            NOT NULL REFERENCES sotuvlar(id),
    mahsulot_id  INT            NOT NULL REFERENCES mahsulotlar(id),
    miqdor       INT            NOT NULL CHECK (miqdor > 0),
    birlik_narx  NUMERIC(12, 2) NOT NULL CHECK (birlik_narx > 0)
);

-- 2. Boshlang'ich ma'lumotlar va generate_series orqali >= 10 000 qator yaratish
INSERT INTO mahsulotlar (id, nomi, narx)
SELECT
    g,
    'Mahsulot #' || g,
    (50 + (g * 17) % 950)::NUMERIC(12, 2)
FROM generate_series(1, 50) AS g;

-- 1 500 ta sotuv (3 ta hudud: Toshkent, Samarqand, Buxoro; har birida 3 sotuvchi = 9 sotuvchi)
INSERT INTO sotuvlar (id, sotuvchi, hudud, sana)
SELECT
    g,
    CASE ((g - 1) % 9) + 1
        WHEN 1 THEN 'Aziz Karimov'
        WHEN 2 THEN 'Dilnoza Olimova'
        WHEN 3 THEN 'Bekzod Tursunov'
        WHEN 4 THEN 'Malika Yusupova'
        WHEN 5 THEN 'Nodir Sobirov'
        WHEN 6 THEN 'Otabek Qodirov'
        WHEN 7 THEN 'Shahzoda Alimova'
        WHEN 8 THEN 'Ulugbek Nazarov'
        ELSE 'Jasur Rahimov'
    END AS sotuvchi,
    CASE ((g - 1) % 3)
        WHEN 0 THEN 'Toshkent'
        WHEN 1 THEN 'Samarqand'
        ELSE 'Buxoro'
    END AS hudud,
    (DATE '2025-01-01' + (((g - 1) % 180) || ' days')::INTERVAL)::DATE AS sana
FROM generate_series(1, 1500) AS g;

-- 12 000 ta sotuv_qatorlari qatori (talab: kamida 10 000 qator)
INSERT INTO sotuv_qatorlari (id, sotuv_id, mahsulot_id, miqdor, birlik_narx)
SELECT
    g,
    ((g - 1) % 1500) + 1 AS sotuv_id,
    ((g - 1) % 50) + 1 AS mahsulot_id,
    ((g * 3) % 5) + 1 AS miqdor,
    (50 + (((g - 1) % 50) * 17) % 950)::NUMERIC(12, 2) AS birlik_narx
FROM generate_series(1, 12000) AS g;

-- ============================================================================
-- HISOBOT SO'ROVI: SOTUVCHILAR SAMARADORLIGI VA HAR HUDUDDAN TOP-2 SOTUVCHI
-- ============================================================================
-- Ushbu so'rov sotuvlar, sotuv_qatorlari va mahsulotlar jadvallarini birlashtirib,
-- har bir sotuvchi uchun oylik tushumni, o'tgan oyga nisbatan foizdagi o'zgarishni
-- (MoM), yil boshidan jamlanma tushumni (YTD), o'z hududidagi o'rnini va hudud
-- tushumidagi ulushini hisoblaydi hamda har hududdan TOP-2 sotuvchini ajratadi.
-- CTE va WINDOW bandlari so'rovni o'qilishi ravshan bosqichlarga bo'lish va
-- takrorlanuvchi oyna ta'riflarini bir joyda saqlash uchun tanlangan.
WITH oylik_tushum AS (
    -- 1-CTE (Tayyorlash bosqichi): jadvallarni bog'lab, har bir sotuvchi, hudud va
    -- oy kesimida oylik tushumni yig'adi.
    SELECT
        s.hudud,
        s.sotuvchi,
        DATE_TRUNC('month', s.sana)::DATE AS oy,
        SUM(sq.miqdor * COALESCE(sq.birlik_narx, m.narx))::NUMERIC(14, 2) AS oylik_tushum
    FROM sotuvlar s
    JOIN sotuv_qatorlari sq ON sq.sotuv_id = s.id
    JOIN mahsulotlar m ON m.id = sq.mahsulot_id
    GROUP BY
        s.hudud,
        s.sotuvchi,
        DATE_TRUNC('month', s.sana)::DATE
),
boyitilgan_metrikalar AS (
    -- 2-CTE (Boyitish bosqichi): MoM o'zgarish (LAG + NULLIF), yil boshidan
    -- jamlanma tushum (oshkora ROWS freymi bilan), hududdagi jami tushum va ulushni
    -- window funksiyalar hamda WINDOW bandi yordamida hisoblaydi.
    SELECT
        hudud,
        sotuvchi,
        oy,
        oylik_tushum,
        LAG(oylik_tushum) OVER w_sotuvchi_oy AS otgan_oy_tushum,
        ROUND(
            ((oylik_tushum - LAG(oylik_tushum) OVER w_sotuvchi_oy) * 100.0)
            / NULLIF(LAG(oylik_tushum) OVER w_sotuvchi_oy, 0),
            2
        ) AS mom_ozgarish_foiz,
        SUM(oylik_tushum) OVER (
            PARTITION BY hudud, sotuvchi
            ORDER BY oy
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS ytd_jamlanma_tushum,
        SUM(oylik_tushum) OVER (PARTITION BY hudud) AS hudud_jami_tushum,
        ROUND(
            (oylik_tushum * 100.0)
            / NULLIF(SUM(oylik_tushum) OVER (PARTITION BY hudud), 0),
            2
        ) AS hudud_ulushi_foiz,
        SUM(oylik_tushum) OVER (PARTITION BY hudud, sotuvchi) AS sotuvchi_jami_tushum
    FROM oylik_tushum
    WINDOW w_sotuvchi_oy AS (PARTITION BY hudud, sotuvchi ORDER BY oy)
),
sotuvchi_reyting AS (
    -- 3-CTE: Har bir sotuvchining umumiy ko'rsatkichlari asosida hudud ichidagi
    -- o'rnini ROW_NUMBER (tie-breaker bilan) va RANK orqali aniqlaydi.
    SELECT
        hudud,
        sotuvchi,
        oy,
        oylik_tushum,
        COALESCE(otgan_oy_tushum, 0.00) AS otgan_oy_tushum,
        COALESCE(CAST(mom_ozgarish_foiz AS TEXT), 'Boshlangich oy') AS mom_ozgarish_foiz,
        ytd_jamlanma_tushum,
        sotuvchi_jami_tushum,
        hudud_jami_tushum,
        hudud_ulushi_foiz,
        ROW_NUMBER() OVER (
            PARTITION BY hudud, oy
            ORDER BY oylik_tushum DESC, sotuvchi ASC
        ) AS oylik_hudud_orni,
        DENSE_RANK() OVER w_hudud_jami_reyting AS hudud_umumiy_orni
    FROM boyitilgan_metrikalar
    WINDOW w_hudud_jami_reyting AS (
        PARTITION BY hudud
        ORDER BY sotuvchi_jami_tushum DESC
    )
),
top2_sotuvchilar AS (
    -- 4-CTE: Window funksiya WHERE da ishlamasligi sababli (SQL bajarilish tartibida
    -- WHERE window funksiyalardan oldin ishlaydi), har hududdan TOP-2 sotuvchini
    -- alohida CTE bosqichida ajratadi.
    SELECT *
    FROM sotuvchi_reyting
    WHERE hudud_umumiy_orni <= 2
)
-- Yakuniy natija: har hududdan eng yaxshi ikki sotuvchining oylik samaradorligi
SELECT
    hudud,
    hudud_umumiy_orni,
    oylik_hudud_orni,
    sotuvchi,
    oy,
    oylik_tushum,
    otgan_oy_tushum,
    mom_ozgarish_foiz,
    ytd_jamlanma_tushum,
    sotuvchi_jami_tushum,
    hudud_jami_tushum,
    hudud_ulushi_foiz
FROM top2_sotuvchilar
ORDER BY hudud, hudud_umumiy_orni, sotuvchi, oy;
sotuvchilar_samaradorligi_hisoboti
 SQL 

sotuvchilar_samaradorligi_hisoboti
 SQL 

sotuvchilar_samaradorligi_hisoboti
 SQL 

sotuvchilar_samaradorligi_hisoboti
 SQL 

sotuvchilar_samaradorligi_hisoboti
 SQL 

sotuvchilar_samaradorligi_hisoboti
 SQL 

sotuvchilar_samaradorligi_hisoboti
 SQL 
Skript 50 ta mahsulot, 1 500 ta sotuv va generate_series orqali hosil qilingan 12 000 ta sotuv_qatorlari qatori asosida ishga tushirilib, natijalar tekshirildi .

Hisobot arxitekturasi va asosiy bosqichlar
Sxema va test ma'lumotlari: mahsulotlar, sotuvlar va sotuv_qatorlari jadvallari yaratildi; generate_series yordamida 3 ta hudud (Toshkent, Samarqand, Buxoro) va 9 ta sotuvchi bo'yicha 12 000 qator test ma'lumoti kiritildi .

Bosqichma-bosqich CTE tuzilmasi:

oylik_tushum (tayyorlash bosqichi): uch jadvalni birlashtirib, har bir hudud, sotuvchi va oy bo'yicha oylik_tushum ni hisoblaydi .

boyitilgan_metrikalar (boyitish bosqichi): LAG + NULLIF bilan MoM foiz o'zgarishini (birinchi oydagi NULL ni COALESCE orqali qayta ishlab), ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW oshkora freymi bilan jamlanma tushumni, SUM(...) OVER (PARTITION BY hudud) (tartiblashsiz) bilan hudud tushumini va WINDOW bandi bilan oyna ta'riflarini hisoblaydi .

sotuvchi_reyting va top2_sotuvchilar: ROW_NUMBER (tie-breaker sotuvchi ASC bilan) va DENSE_RANK orqali o'rinlarni aniqlaydi; window funksiya WHERE bandida ishlamasligi sababli hudud_umumiy_orni <= 2 filtri alohida CTE da qo'llaniladi .

Tekshirilgan natijadan namuna (Buxoro hududi, TOP-2 sotuvchi)
Hudud	Umumiy o'rin	Oylik o'rin	Sotuvchi	Oy	Oylik tushum	MoM (%)	Jamlanma (YTD)	Hudud ulushi (%)
Buxoro	1	2	Bekzod Tursunov	2025-01-01	346 344.00	Boshlangich oy	346 344.00	6.26
Buxoro	1	1	Bekzod Tursunov	2025-02-01	382 664.00	10.49	729 008.00	6.92
Buxoro	2	3	Otabek Qodirov	2025-01-01	255 512.00	Boshlangich oy	255 512.00	4.62
Buxoro	2	2	Otabek Qodirov	2025-02-01	339 888.00	33.02	595 400.00	
6.15

Fayldagi barcha so'rovlar ustida nima hisoblanishi va nega shu SQL vositasi tanlangani izohlab yozilgan .
