### PAGE IS OUTDATED: TO BE UPDATED SHORTLY

## User Data Model 
Attribute | Type | Description | Required
-- | -- | -- | --
userId | string | Unique identifier for the user. | True
f_name | string | First name of the user. | True
l_name | string | Last name of the user. | True
email | string | Email address of the user. | True
phone_number | string | Phone number of the user. | True
address | string | Physical address of the user. | True
favorites | string[] | List of food item IDs marked as favorites by the user. | False

## Nutritional Data Model

Attribute | Type | Description | Required
-- | -- | -- | --
calories | { quantity: number; unit: string; } | Total caloric content of the food item. | True
protein | { quantity: number; unit: string; } | Total protein content of the food item. | True
fat | { quantity: number; unit: string; } | Total fat content of the food item. | True
carbohydrates | { quantity: number; unit: string; } | Total carbohydrate content of the food item. | True
fiber | { quantity: number; unit: string; } \| null | Fiber content of the food item, if applicable. | False
glutenFree | boolean | Indicates if the food item is gluten-free. | False
dairyFree | boolean | Indicates if the food item is dairy-free. | False
vegetarian | boolean | Indicates if the food item is suitable for vegetarians. | False
vegan | boolean | Indicates if the food item is vegan. | False

## Food Data Model

Attribute | Type | Description | Required
-- | -- | -- | --
foodId | string | Unique identifier for the food item. | True
name | string | Name of the food item. | True
description | string | Description of the food item. | True
nutritionalData | NutritionalData | Nutritional information of the food item. | True
menuUid | string | Unique identifier of the menu this food item belongs to. | True
restaurantUid | string | Unique identifier of the restaurant offering this food item. | True

## Restaurant Data Model

Attribute | Type | Description | Required
-- | -- | -- | --
restaurantId | string | Unique identifier for the restaurant. | True
name | string | Name of the restaurant. | True
rating_counts | RatingCounts | Rating counts split by rating value (1-5 stars). | True
average_rating | number | Average rating of the restaurant. | True

## Menu Data Model

Attribute | Type | Description | Required
-- | -- | -- | --
menuId | string | Unique identifier for the menu. | True
name | string | Name of the menu. | True
restaurantUid | string | Unique identifier of the restaurant that offers this menu. | True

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


