## User Data Model 
Field | Type | Description
-- | -- | --
userId | string | Unique identifier for the user.
f_name | string | The user's first name.
l_name | string | The user's last name.
email | string | The user's email address.
phone_number | string | The user's phone number.
location | object | Object containing latitude and longitude.
address | string | The user's physical address.
favourites | array | Array of strings representing favourite items.
referral_code | string | Code used for referring new users.
referrals | integer | The number of referrals made by the user.

## Restaurant Data Model

Field | Type | Description
-- | -- | --
restaurantId | string | Unique identifier for the restaurant.
name | string | The name of the restaurant.
location | object | Object containing latitude and longitude.
address | string | The restaurant's physical address.
rating_counts | object | Object holding the count of ratings (1 to 5 stars).
average_rating | number | The average rating of the restaurant.
menus | array | Array of menu IDs associated with the restaurant.

## Food Data Model

Field | Type | Description
-- | -- | --
foodId | string | Unique identifier for the food item.
name | string | The name of the food item.
description | string | Description of the food item.
nutritionalData | object | Object containing nutritional information.
menuId | string | Identifier for the menu this item belongs to.

## Menu Data Model

Field | Type | Description
-- | -- | --
menuId | string | Unique identifier for the menu.
name | string | The name of the menu.
restaurantId | string | Identifier for the associated restaurant.
foods | array | Array of food item IDs in the menu.




