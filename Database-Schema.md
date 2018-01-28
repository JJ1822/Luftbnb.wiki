# users

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```username```|string|not null, unique|
|```img_url```|string|not null|
|```password_digest```|string|not null|
|```session_token```|string|not null, unique, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|