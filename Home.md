# "Esri union" test case 1. 

This is a union between [table one](https://github.com/larsop/esri_union/blob/master/src/test/sql/regress/esri_union-pre-data_2.sql)

    TABLE ar250_flate_rute_3_flate (sl_sdeid integer,artype integer,arskogbon integer,artreslag integer,ardyrking integer,arveget integer,
    areal numeric(18,5),rute_id integer,ssbid character varying(15),arkartstd character varying(8),
    geo public.geometry(Polygon,4258));

![ar250](https://github.com/larsop/esri_union/blob/master/ar250_flate_rute_3_flate.jpeg)

AND [table two](https://github.com/larsop/esri_union/blob/master/src/test/sql/regress/esri_union-pre-data_1.sql)

    TABLE sk_grl_flate (komid integer,objekttype character varying(40),sl_sdeid integer,
    geo public.geometry(Polygon,4258));

![ar250](https://github.com/larsop/esri_union/blob/master/sk_grl_flate.jpeg)