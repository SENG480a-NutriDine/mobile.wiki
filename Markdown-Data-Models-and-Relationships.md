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

# Relationships Description

## Restaurant & Menu:

- A **Restaurant** can have multiple **Menus**. This is represented by the **'menus'** attribute in the **Restaurant entity**, which contains an array of **'menuIds'**. Each **'menuId'** refers to a unique **Menu**.
- A **Menu** is linked to a **Restaurant** by the **'restaurantId'** attribute in the **Menu entity**.

## Menu to Food:

- A **Menu** consists of multiple **Food items**. The relationship is denoted by the **'foods'** attribute in the **Menu entity**, which is an array of **'foodIds'**. Each **'foodId corresponds'** to a unique **Food item**.
- A **Food** is linked to a **Menu** by the **'menuId'** attribute in the **Food entity**.

## User to Food (Favorites):

- A **User** can have a list of **favorite Food items**. This is indicated by the **'favorites'** attribute in the **User entity**, which holds an array of **'foodIds'** that reference the Food items the user has marked as **favorites**.

## User to Restaurant (Ratings):

- If users are able to rate restaurants, there would typically be a **'Ratings'** subcollection in the **'Restaurant'** entity where each document contains a **'userId'** and a **'rating'**. The **average_rating** and **rating_counts** in the **Restaurant entity** would be updated based on these user ratings.


