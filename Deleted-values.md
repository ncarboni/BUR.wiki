Series of column to be deleted

Reason: EMPTY/NULL
Verification with SQL query:

```sql
SELECT <table_name>
FROM bur_letter
WHERE <table_name> IS NOT NULL
OR <table_name> != '';
```
<table_name> is a variable indicating the name of the table.

Column deleted in OpenRefine:

+ place_compilation
+ response_letter_url
+ place_compilation_id
+ bur_answer_url
+ place_historical_compilation
+ place_historical_departure_city_id
+ place_stamp_departure_id
+ place_historical_departure
+ place_historical_destination
+ provenance_id
+ rights_holder_id
+ envelope_recipient_country_id
+ envelope_recipient_city_id
+ envelope_sender_country_id
+ envelope_sender_city_id
+ envelope_recipient_position
+ envelope_sender_institution
+ envelope_receiver_person
+ envelope_sender_person
+ envelope_sender_person2
+ envelope_sender_person3
+ envelope_sender_person4
+ envelope_sender_person5
+ envelope_sender_person_id
+ envelope_sender_person2_id
+ envelope_sender_person3_id
+ envelope_sender_person4_id
+ envelope_sender_person5_id
+ transcription_time
+ file_path
+ envelope_sender_institution_korbo_resource
+ envelope_receiver_person_korbo_resource
+ envelope_sender_person_korbo_resource
+ envelope_sender_person2_korbo_resource
+ envelope_sender_person3_korbo_resource
+ envelope_sender_person4_korbo_resource
+ envelope_sender_person5_korbo_resource
+ place_compilation_korbo_resource
+ place_historical_departure_city_korbo_resource
+ place_stamp_departure_korbo_resource
+ envelope_recipient_city_korbo_resource
+ provenance_korbo_resource
+ rights_holder_korbo_resource
+ n7tra_schema_path
+ n7tra_xsl_parameter
+ n7tra_xsl_path
+ place_historical_departure_city
+ place_stamp_departure
+ envelope_recipient_city
+ envelope_sender_city
+ provenance
+ rights_holder
+ book_number
+ place_historical_departure_country_id
+ envelope_sender_text
+ envelope_sender_person4_korbo_resource
+ envelope_recipient_text
+ envelope_recipient_country_id
+ envelope_recipient_city_id

From the list:

This are **keys**:
+ place_compilation_id
+ place_historical_departure_city_id,
+ place_historical_departure_country_id
+ place_stamp_departure_id
+ envelope_recipient_country_id
+ envelope_recipient_city_id
+ envelope_sender_country_id
+ envelope_sender_city_id
+ provenance_id
+ rights_holder_id

Query used to drop

```sql
ALTER TABLE bur_letter 
DROP place_compilation,
DROP response_letter_url,
DROP bur_answer_url,
DROP place_historical_compilation,
DROP place_historical_departure,
DROP place_historical_destination,
DROP envelope_recipient_position,
DROP envelope_sender_institution,
DROP envelope_receiver_person,
DROP envelope_sender_person,
DROP envelope_sender_person2,
DROP envelope_sender_person3,
DROP envelope_sender_person4,
DROP envelope_sender_person5,
DROP envelope_sender_person2_id,
DROP envelope_sender_person3_id,
DROP envelope_sender_person4_id,
DROP envelope_sender_person5_id,
DROP transcription_time,
DROP file_path,
DROP envelope_sender_institution_korbo_resource,
DROP envelope_receiver_person_korbo_resource,
DROP envelope_sender_person_korbo_resource,
DROP envelope_sender_person2_korbo_resource,
DROP envelope_sender_person3_korbo_resource,
DROP envelope_sender_person4_korbo_resource,
DROP envelope_sender_person5_korbo_resource,
DROP place_compilation_korbo_resource,
DROP place_historical_departure_city_korbo_resource,
DROP place_stamp_departure_korbo_resource,
DROP envelope_recipient_city_korbo_resource,
DROP provenance_korbo_resource,
DROP rights_holder_korbo_resource,
DROP n7tra_schema_path,
DROP n7tra_xsl_parameter,
DROP n7tra_xsl_path,
DROP place_historical_departure_city,
DROP place_stamp_departure,
DROP envelope_recipient_city,
DROP envelope_sender_city,
DROP provenance,
DROP rights_holder,
DROP book_number,
DROP envelope_sender_text,
DROP envelope_recipient_text;
```
