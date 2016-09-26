It is possible to generate random data using the following constants:  

- random_first_name
- random_first_name_male
- random_first_name_female
- random_last_name
- random_name
- random_name_male
- random_name_female
- random_email
- random_email_local_part
- random_city
- random_country
- random_phone
- random_state_abbreviation
- random_state
- random_zip_code
- random_word 
- random_text
- random_paragraph

###Examples

```xml
<edit_text_id>random_first_name</edit_text_id>
```
should use random first name as input for EditText with id #edit_text_id'. E.g. Joe or Mary
 
```xml
<edit_text_id>My name is &random_first_name;</edit_text_id>
```
should use 'My name is ' plus random first name as input for EditText with id #edit_text_id'. E.g. My name is Joe or My name is Mary