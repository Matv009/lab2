-- Подготовка данных: в исходной базе у всех лабораторий заведующий заполнен,
-- а столбца «этаж» нет, поэтому добавляем столбец etazh и 3 лаборатории с пустым zav_lab.
ALTER TABLE lab ADD COLUMN IF NOT EXISTS etazh integer;

UPDATE lab SET etazh = CASE
    WHEN nom_lab IN (1, 4, 7, 10) THEN 1
    WHEN nom_lab IN (2, 5, 8)     THEN 2
    ELSE 3
END
WHERE etazh IS NULL;

INSERT INTO lab (nazv, rod, zav_lab, kolv, nal_obor, nom_kaf, etazh)
SELECT v.nazv, v.rod, NULL, v.kolv, v.nal_obor, v.nom_kaf, v.etazh
FROM (VALUES
    ('Лаборатория сетевых технологий', 'Настройка сетей',        16, TRUE,  1, 2),
    ('Лаборатория робототехники',      'Проектирование роботов', 12, FALSE, 4, 1),
    ('Лаборатория микропроцессоров',   'Программирование МК',    14, TRUE,  7, 2)
) AS v(nazv, rod, kolv, nal_obor, nom_kaf, etazh)
WHERE NOT EXISTS (SELECT 1 FROM lab l WHERE l.nazv = v.nazv);

-- 1. Выбрать номера компьютерных лабораторий с вакантной должностью заведующего лабораторией.
SELECT nom_lab, nazv, zav_lab
FROM lab
WHERE zav_lab IS NULL OR TRIM(zav_lab) = '' OR zav_lab ILIKE '%вакан%';

-- 2. Выбрать номера всех лабораторий, входящих в состав выпускающих кафедр.
SELECT l.nom_lab, l.nazv, k.nazv_kaf
FROM lab l
JOIN kafedri k ON l.nom_kaf = k.nom_kaf
WHERE k.vip_kaf = TRUE;

-- 3. Создать таблицу, содержащую данные 1 запроса с указанием кафедр и данных из таблицы «лаборатории».
DROP TABLE IF EXISTS tabli;
SELECT l.nom_lab,
       l.nazv,
       l.rod,
       l.zav_lab,
       l.kolv,
       l.nal_obor,
       l.etazh,
       l.nom_kaf,
       k.kod_kaf,
       k.nazv_kaf,
       k.vip_kaf
INTO tabli
FROM lab l
JOIN kafedri k ON l.nom_kaf = k.nom_kaf
WHERE l.zav_lab IS NULL OR TRIM(l.zav_lab) = '' OR l.zav_lab ILIKE '%вакан%';

-- 4. Добавить в созданную таблицу все лаборатории кафедр, названия которых начинаются на согласные буквы.
INSERT INTO tabli
(nom_lab, nazv, rod, zav_lab, kolv, nal_obor, etazh, nom_kaf, kod_kaf, nazv_kaf, vip_kaf)
SELECT l.nom_lab, l.nazv, l.rod, l.zav_lab, l.kolv, l.nal_obor, l.etazh,
       l.nom_kaf, k.kod_kaf, k.nazv_kaf, k.vip_kaf
FROM lab l
JOIN kafedri k ON l.nom_kaf = k.nom_kaf
WHERE UPPER(LEFT(k.nazv_kaf, 1)) NOT IN ('А', 'Е', 'Ё', 'И', 'О', 'У', 'Ы', 'Э', 'Ю', 'Я')
  AND l.nom_lab NOT IN (SELECT nom_lab FROM tabli);

-- 5. Увеличить количество рабочих мест в 2 раза всем лабораториям, имеющим проектное оборудование.
UPDATE tabli
SET kolv = kolv * 2
WHERE nal_obor = TRUE;

-- 6. Из созданной таблицы удалить все записи для лабораторий, находящихся на 2 этаже.
DELETE FROM tabli
WHERE etazh = 2;

-- 7. Посчитать количество лабораторий и среднее количество оборудованных рабочих мест на каждой кафедре.
SELECT nom_kaf,
       nazv_kaf,
       COUNT(*) AS kol_lab,
       ROUND(AVG(kolv), 2) AS sred_kolv_mest
FROM tabli
GROUP BY nom_kaf, nazv_kaf
ORDER BY nom_kaf;
