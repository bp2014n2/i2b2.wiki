[[HPCC ECL for i2b2]]
#[[Measurements|Measurements on HPCC]]
#Create INDEX (general)
    table_record := RECORD
      //columns
    END;
    table := DATASET('i2b2demodata::table',table_record,FLAT);
    table_idx := INDEX(table, {//indexed columns}, {//further columns for index table}, 'i2b2demodata::table_idx');
    BUILD(table_idx,SORT ALL,OVERWRITE);
#Indices for i2b2 on HPCC
    observation_fact_record := RECORD
    UNSIGNED5   encounter_num;
    UNSIGNED5   patient_num;
    STRING50    concept_cd;
    STRING50    provider_id;
    STRING25    start_date;
    STRING100   modifier_cd;
    UNSIGNED5   instance_num;
    STRING50    valtype_cd;
    STRING255   tval_char;
    DECIMAL18_5 nval_num;
    STRING50    valueflag_cd;
    DECIMAL18_5 quantity_num;
    STRING50    vunits_cd;
    STRING25    end_date;
    STRING50    location_cd;
    STRING      observation_blob;
    DECIMAL18_5 confidence;
    STRING25    update_date;
    STRING25    download_date;
    STRING25    import_date;
    STRING50    sourcesystem_cd;
    UNSIGNED5   upload_id;
    END;

    observation_fact := DATASET('~i2b2demodata::observation_fact', observation_fact_record, FLAT);
    observation_fact_idx := INDEX(observation_fact, {provider_id, patient_num}, '~i2b2demodata::observation_fact_idx_inverted_provider_id');

#Create Payload INDEX - better performance
    observation_fact_idx_inverted_provider_id := INDEX(observation_fact, {provider_id}, {patient_num}, '~i2b2demodata::observation_fact_idx_inverted_provider_id');

#Build INDEX 
    BUILD(observation_fact_idx_inverted_provider_id, OVERWRITE);

#Build sorted INDEX - better perfomance
    BUILD(observation_fact_idx_inverted_provider_id, SORT ALL, OVERWRITE);

# Build (remaining) INDEX for Query (Level 1)

    provider_dimension_record := RECORD
    STRING50    provider_id;
    STRING700   provider_path;
    STRING850   name_char;
    STRING      provider_blob;
    STRING25    update_date;
    STRING25    download_date;
    STRING25    import_date;
    STRING50    sourcesystem_cd;
    UNSIGNED5   upload_id;
    END;

    provider_dimension := DATASET('~i2b2demodata::provider_dimension', provider_dimension_record, FLAT);
    provider_dimension_inverted := INDEX(provider_dimension, {provider_path}, {provider_id}, '~i2b2demodata::provider_dimension_idx_inverted');
    BUILD(provider_dimension_inverted, SORT ALL, OVERWRITE);

# Level 1 Query with INDEX

    provider_dimension := DATASET('~i2b2demodata::provider_dimension', provider_dimension_record, FLAT);
    provider_dimension_inverted := INDEX(provider_dimension, {provider_path}, {provider_id}, '~i2b2demodata::provider_dimension_idx_inverted');
    bedingung := provider_dimension_inverted(provider_path[1..18] = '\\PROVIDER\\ARZT\\01\\');
    bedingung_as_set := SET(TABLE(bedingung, {provider_id}), provider_id);

    observation_fact := DATASET('~i2b2demodata::observation_fact', observation_fact_record, FLAT);
    observation_fact_idx_inverted_provider_id := INDEX(observation_fact, {provider_id}, {patient_num}, '~i2b2demodata::observation_fact_idx_inverted_provider_id');

    ergebnis := observation_fact_idx_inverted_provider_id(provider_id IN bedingung_as_set);
    ergebnis_grouped := TABLE(ergebnis, {patient_num}, patient_num);
    count(ergebnis_grouped);
