# Users

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```first name```|string|not null|
|```last name```|string|
|```email```|string|not null, unique|
|```password_digest```|string|not null|
|```session_token```|string|not null, unique, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|
# Spot

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```address```|string|not null|
|```city```|string|not null|
|```state```|string|not null|
|```zipcode```|integer|not null|
|```country```|string|not null|
|```name```|string|not null|
|```room_type```|string|not null|
|```price```|integer|not null|
|```description```|string|not null|
|```amenities```|string|not null|
|```num_guests```|integer|not null|
|```num_beds```|integer|not null|
|```num_bedrooms```|integer|not null|
|```num_guest```|integer|not null|
|```img_url```|string|not null|
|```user_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|
# Review

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```body```|text|not null|
|```rating```|integer|not null|
|```spot_id```|integer|not null, indexed|
|```author_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|
# Spot Rental Requests

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```spot_id```|integer|not null, indexed|
|```start_date```|date|not null|
|```end_date```|date|not null|
|```user_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|
