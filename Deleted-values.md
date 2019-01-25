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
