[[HPCC ECL for i2b2]]
~~~ecl
Layout_ProDim := RECORD
  STRING50 provider_id;
  STRING700 provider_path;
  STRING850 name_char;
  STRING provider_blob;
  STRING25 update_date;
  STRING25 download_date;
  STRING25 import_date;
  STRING50 sourcesystem_cd;
  UNSIGNED5 upload_id;
END;

proDim := DATASET('~i2b2demodata::provider_dimension.csv',Layout_ProDim,CSV(separator('|')));
OUTPUT(proDim,,'~i2b2demodata::provider_dimension',OVERWRITE);
~~~