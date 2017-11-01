# "Esri union" [Test case 1 (test 1 to 11)](https://github.com/larsop/esri_union/blob/master/src/test/sql/regress/esri_union.sql)

This is a union between [table one](https://github.com/larsop/esri_union/blob/master/src/test/sql/regress/esri_union-pre-data_2.sql)

    TABLE ar250_flate_rute_3_flate (sl_sdeid integer,artype integer,arskogbon integer,artreslag integer,ardyrking integer,arveget integer,
    areal numeric(18,5),rute_id integer,ssbid character varying(15),arkartstd character varying(8),
    geo public.geometry(Polygon,4258));

![ar250](https://github.com/larsop/esri_union/blob/master/ar250_flate_rute_3_flate.jpeg)

AND [table two](https://github.com/larsop/esri_union/blob/master/src/test/sql/regress/esri_union-pre-data_1.sql)

    TABLE sk_grl_flate (komid integer,objekttype character varying(40),sl_sdeid integer,
    geo public.geometry(Polygon,4258));

![ar250](https://github.com/larsop/esri_union/blob/master/sk_grl_flate.jpeg)

THEN we get this result TABLE sl_lop.res_ar250_sk_grl 
    t1_sl_sdeid   | integer                 | 
    t1_arveget    | integer                 | 
    t1_ardyrking  | integer                 | 
    t1_rute_id    | integer                 | 
    t1_artype     | integer                 | 
    t1_arkartstd  | character varying(8)    | 
    t1_arskogbon  | integer                 | 
    t1_ssbid      | character varying(15)   | 
    t1_areal      | numeric(18,5)           | 
    t1_artreslag  | integer                 | 
    t2_sl_sdeid   | integer                 | 
    t2_objekttype | character varying(40)   | 
    t2_komid      | integer                 | 
    geom          | geometry(Geometry,4258) | 
    id            | integer                 | not null default nextval('sl_lop.res_ar250_sk_grl_id_seq'::regclass)

![res_ar250_sk_grl_](https://github.com/larsop/esri_union/blob/master/res_ar250_sk_grl.jpeg)

The grid generated was 

![res_ar250_sk_grl_](https://github.com/larsop/esri_union/blob/master/grid_ar250_sk_grl.jpeg)

# There is also presentation around this code at 

https://2016.foss4g-na.org/sites/default/files/slides/Esri_Union_presentation.pdf