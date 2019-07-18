Welcome to the cdpcm wiki!

## note sql:

-- select distinct std_area from data_tab order by std_area asc;

-- select distinct disea_gr from data_tab order by disea_gr asc;

-- select * from data_tab;

-- select COUNT(DISTINCT std_area) from data_tab GROUP BY std_area order by std_area asc;

-- SELECT disea_gr, disea_sgrp FROM data_tab WHERE disea_gr='EnOcc' ORDER BY disea_sgrp

WITH tmp AS(
SELECT disea_gr, disea_sgrp, title, std_area, 
COUNT(DISTINCT std_area) AS total
FROM data_tab 
WHERE disea_gr='NATI' AND disea_sgrp='Smoking' 
GROUP BY disea_gr, disea_sgrp, title, std_area
HAVING COUNT(title) > 1
ORDER BY disea_sgrp)

SELECT  unnest(string_to_array(std_area, ', ')) as prov, SUM(total) 
	FROM tmp 
	GROUP BY prov
							  
-- 	SELECT g.geom, unnest(string_to_array(std_area, ', ')) as pro, SUM(total) 
-- 	FROM tmp t
-- 	LEFT JOIN gis_prov g ON g.pv_th = t.pro	
--  GROUP BY t.pro	
--  ORDER BY pro
-- SELECT std_area, SUM(total) FROM tmp GROUP BY total, std_area


## final
CREATE VIEW joinmap AS
WITH tmp AS(
SELECT disea_gr, disea_sgrp, title, std_area,
unnest(string_to_array(std_area, ', ')) as prov,
COUNT(DISTINCT std_area) AS total			   
FROM data_tab 
WHERE disea_gr='NATI' AND disea_sgrp='Smoking' 
GROUP BY disea_gr, disea_sgrp, title, std_area	
HAVING COUNT(title) > 1
ORDER BY disea_sgrp)

SELECT gis_prov.pv_th, gis_prov.geom, SUM(total)
	FROM tmp 
	LEFT JOIN gis_prov ON tmp.prov = gis_prov.pv_th
	GROUP BY tmp.prov,gis_prov.pv_th, gis_prov.geom		

SELECT gis_prov.pv_th, gis_prov.geom, SUM(total) 
FROM tmp 
INNER JOIN gis_prov ON tmp.prov = gis_prov.pv_th
GROUP BY tmp.prov,gis_prov.pv_th, gis_prov.geom
