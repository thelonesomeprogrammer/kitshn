# kitshn ↔ Tandoor API Interface

This document describes the full interface between the **kitshn** multiplatform app and the **Tandoor** REST API. It is intended to serve as a reference for building a new compatible API.

All API endpoints are rooted at `{instanceUrl}/api/`. Requests are made over HTTPS. Responses and request bodies are JSON unless noted otherwise (multipart for file/image uploads).

---

## 1. High-Level Architecture

```mermaid
flowchart TD
    subgraph App["kitshn App (Compose Multiplatform)"]
        UI["UI / ViewModels"]
        Container["TandoorContainer\n(in-memory cache)"]
        Client["TandoorClient"]
    end

    subgraph Routes["Route Layer"]
        R_Auth["Authentication"]
        R_Recipe["TandoorRecipeRoute"]
        R_Step["TandoorStepRoute"]
        R_Food["TandoorFoodRoute"]
        R_Unit["TandoorUnitRoute"]
        R_Keyword["TandoorKeywordRoute"]
        R_MealPlan["TandoorMealPlanRoute"]
        R_MealType["TandoorMealTypeRoute"]
        R_Shopping["TandoorShoppingRoute"]
        R_RecipeBook["TandoorRecipeBookRoute"]
        R_CookLog["TandoorCookLogRoute"]
        R_User["TandoorUserRoute"]
        R_UserPref["TandoorUserPreferenceRoute"]
        R_Space["TandoorSpaceRoute"]
        R_ServerSettings["TandoorServerSettingsRoute"]
        R_AI["TandoorAIProviderRoute\nTandoorAIImportRoute"]
        R_FromSource["TandoorRecipeFromSourceRoute"]
        R_Supermarket["TandoorSupermarketRoute"]
    end

    subgraph API["Tandoor REST API  {instanceUrl}/api/"]
        A_Auth["-token-auth/"]
        A_Recipe["recipe/"]
        A_Step["step/"]
        A_Food["food/"]
        A_Unit["unit/"]
        A_Keyword["keyword/"]
        A_MealPlan["meal-plan/"]
        A_MealType["meal-type/"]
        A_Shopping["shopping-list-entry/\nshopping-list/\nshopping-list-recipe/"]
        A_RecipeBook["recipe-book/\nrecipe-book-entry/"]
        A_CookLog["cook-log/"]
        A_User["user/\nuser-preference/"]
        A_Space["space/\nswitch-active-space/"]
        A_ServerSettings["server-settings/current/"]
        A_AI["ai-provider/\nai-import/"]
        A_FromSource["recipe-from-source/"]
        A_Supermarket["supermarket/\nsupermarket-category/"]
        A_ShareLink["share-link/"]
    end

    UI --> Client
    UI --> Container
    Client --> R_Auth & R_Recipe & R_Step & R_Food & R_Unit & R_Keyword
    Client --> R_MealPlan & R_MealType & R_Shopping & R_RecipeBook & R_CookLog
    Client --> R_User & R_UserPref & R_Space & R_ServerSettings & R_AI & R_FromSource & R_Supermarket

    R_Auth --> A_Auth
    R_Recipe --> A_Recipe
    R_Step --> A_Step
    R_Food --> A_Food
    R_Unit --> A_Unit
    R_Keyword --> A_Keyword
    R_MealPlan --> A_MealPlan
    R_MealType --> A_MealType
    R_Shopping --> A_Shopping
    R_RecipeBook --> A_RecipeBook
    R_CookLog --> A_CookLog
    R_User --> A_User
    R_UserPref --> A_User
    R_Space --> A_Space
    R_ServerSettings --> A_ServerSettings
    R_AI --> A_AI
    R_FromSource --> A_FromSource
    R_Supermarket --> A_Supermarket
    R_Recipe --> A_ShareLink
```

---

## 2. Authentication Flow

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    Note over App,API: Option A – Username/Password (token auth)
    App->>API: POST /api/-token-auth/  {username, password}
    API-->>App: 200 {token, scope, expires}
    Note over App: Stores token, adds header: Authorization: Bearer {token}

    Note over App,API: Option B – Cookie / SSO
    Note over App: Reads csrftoken from cookie string
    Note over App: Adds headers: X-CSRFTOKEN, Cookie

    Note over App,API: Option C – Custom Headers
    Note over App: Injects arbitrary key/value headers per request

    App->>API: GET /api/  (connection test)
    API-->>App: 200 OK  (or 403 if auth required but present = valid server)
```

---

## 3. Request/Response Flow – Core Features

### 3a. Recipe Browsing

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: GET /api/recipe/?query=...&keywords=...&sort_order=...&page=1&page_size=N
    API-->>App: 200 PagedResponse<RecipeOverview>

    App->>API: GET /api/recipe/{id}/
    API-->>App: 200 Recipe (full, includes steps & ingredients)

    opt Share link access
        App->>API: GET /api/recipe/{id}/?share={token}
        API-->>App: 200 Recipe
    end

    opt Create recipe
        App->>API: POST /api/recipe/  {name, description, steps, internal}
        API-->>App: 201 Recipe
    end

    opt Partial update
        App->>API: PATCH /api/recipe/{id}/  {name?, description?, keywords?, ...}
        API-->>App: 200 Recipe
    end

    opt Upload image
        App->>API: PUT /api/recipe/{id}/image/  multipart: {image: bytes}
        API-->>App: 200
    end

    opt Set image from URL
        App->>API: PUT /api/recipe/{id}/image/  multipart: {image_url: string}
        API-->>App: 200
    end

    opt Delete recipe
        App->>API: DELETE /api/recipe/{id}/
        API-->>App: 204
    end

    opt Get share link
        App->>API: GET /api/share-link/{id}
        API-->>App: 200 {link: string}
    end
```

### 3b. Steps & Ingredients

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: GET /api/step/{id}/
    API-->>App: 200 Step (raw JSON)

    App->>API: PATCH /api/step/{id}/  {name?, instruction?, ingredients?, time?, order?, ...}
    API-->>App: 200 Step

    App->>API: PUT /api/step/{id}/  {full step object}
    API-->>App: 200 Step

    App->>API: DELETE /api/step/{id}/
    API-->>App: 204
```

### 3c. Shopping List

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: GET /api/shopping-list-entry/?page=N&page_size=50
    API-->>App: 200 PagedResponse<ShoppingListEntry>

    App->>API: GET /api/shopping-list/?page=N&page_size=50
    API-->>App: 200 PagedResponse<ShoppingList>

    opt Add item manually
        App->>API: POST /api/food/  {name}  (ensure food exists)
        App->>API: POST /api/unit/  {name}  (ensure unit exists)
        App->>API: POST /api/shopping-list-entry/  {amount, unit, food, shopping_lists}
        API-->>App: 201 ShoppingListEntry
    end

    opt Add recipe to shopping
        App->>API: POST /api/shopping-list-recipe/  {recipe, servings}
        API-->>App: 201 {id}
        App->>API: POST /api/shopping-list-recipe/{id}/bulk_create_entries/  {entries[], shopping_lists_ids[]}
        API-->>App: 201
    end

    opt Add recipe to shopping (legacy)
        App->>API: PUT /api/recipe/{id}/shopping/  {ingredients[], mealplan?, servings?}
        API-->>App: 204
    end

    opt Check/uncheck items
        App->>API: POST /api/shopping-list-entry/bulk/  {ids[], checked: true/false}
        API-->>App: 200
    end

    opt Update amount
        App->>API: PATCH /api/shopping-list-entry/{id}/  {amount}
        API-->>App: 200 ShoppingListEntry
    end

    opt Delete item
        App->>API: DELETE /api/shopping-list-entry/{id}/
        API-->>App: 204
    end
```

### 3d. Meal Plan

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: GET /api/meal-plan/?from_date=...&to_date=...&meal_type=N&page_size=100
    API-->>App: 200 PagedResponse<MealPlan>

    App->>API: GET /api/meal-plan/{id}/
    API-->>App: 200 MealPlan

    App->>API: POST /api/meal-plan/  {title, recipe?, servings, note, from_date, to_date?, meal_type, addshopping, shared?}
    API-->>App: 201 MealPlan

    App->>API: PATCH /api/meal-plan/{id}/  {title?, recipe?, servings?, note?, from_date?, to_date?, meal_type?, addshopping?}
    API-->>App: 200 MealPlan

    App->>API: DELETE /api/meal-plan/{id}/
    API-->>App: 204

    App->>API: GET /api/meal-type/?page_size=100
    API-->>App: 200 PagedResponse<MealType>
```

### 3e. Recipe Books

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: GET /api/recipe-book/?page=N&page_size=50
    API-->>App: 200 PagedResponse<RecipeBook>

    App->>API: POST /api/recipe-book/  {name, description, order, filter: null, shared[]}
    API-->>App: 201 RecipeBook

    App->>API: PATCH /api/recipe-book/{id}/  {name?, description?, shared?}
    API-->>App: 200 RecipeBook

    App->>API: DELETE /api/recipe-book/{id}/
    API-->>App: 204

    App->>API: GET /api/recipe-book-entry/?book={id}&page=N&page_size=50
    API-->>App: 200 PagedResponse<RecipeBookEntry>

    App->>API: POST /api/recipe-book-entry/  {book, recipe, order}
    API-->>App: 201 RecipeBookEntry

    App->>API: DELETE /api/recipe-book-entry/{id}/
    API-->>App: 204
```

### 3f. Cook Log

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: POST /api/cook-log/  {recipe, servings?, rating?, comment, created_at}
    API-->>App: 201 CookLog

    App->>API: GET /api/cook-log/?recipe={id}&page=N&page_size=N
    API-->>App: 200 PagedResponse<CookLog>
```

### 3g. AI Import / Recipe from URL

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: GET /api/ai-provider/?page_size=100
    API-->>App: 200 PagedResponse<AIProvider>

    alt Import from file / text via AI
        App->>API: POST /api/ai-import/  multipart: {recipe_id, file (bytes), text, ai_provider_id}
        API-->>App: 200 RecipeFromSource
    end

    alt Import from URL
        App->>API: POST /api/recipe-from-source/  {url, data: ""}
        API-->>App: 200 RecipeFromSource
    end

    Note over App: App processes RecipeFromSource, then creates recipe
    App->>API: POST /api/recipe/  {full recipe object with steps, keywords, image}
    API-->>App: 201 Recipe
```

### 3h. User & Preferences

```mermaid
sequenceDiagram
    participant App
    participant API as Tandoor API

    App->>API: GET /api/user-preference/
    API-->>App: 200 [UserPreference]

    App->>API: GET /api/user/
    API-->>App: 200 [User]

    App->>API: GET /api/space/?page=N&page_size=50
    API-->>App: 200 PagedResponse<Space>

    App->>API: GET /api/space/current/
    API-->>App: 200 Space

    App->>API: GET /api/switch-active-space/{spaceId}/
    API-->>App: 200

    App->>API: GET /api/server-settings/current/
    API-->>App: 200 ServerSettings
```

---

## 4. Endpoint Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/-token-auth/` | Login with username/password, returns token |
| GET | `/api/` | Connection test |
| GET | `/api/recipe/` | List recipes (paginated, filterable) |
| POST | `/api/recipe/` | Create recipe |
| GET | `/api/recipe/{id}/` | Get full recipe |
| PATCH | `/api/recipe/{id}/` | Partial update recipe |
| DELETE | `/api/recipe/{id}/` | Delete recipe |
| PUT | `/api/recipe/{id}/image/` | Upload recipe image (multipart) |
| PUT | `/api/recipe/{id}/shopping/` | Add recipe ingredients to shopping |
| GET | `/api/share-link/{id}` | Get share link for recipe |
| GET | `/api/step/{id}/` | Get raw step |
| PATCH | `/api/step/{id}/` | Partial update step |
| PUT | `/api/step/{id}/` | Full update step |
| DELETE | `/api/step/{id}/` | Delete step |
| GET | `/api/food/` | List foods (paginated) |
| POST | `/api/food/` | Create food |
| PATCH | `/api/food/{id}/` | Update food (e.g. supermarket category) |
| GET | `/api/unit/` | List units (paginated) |
| POST | `/api/unit/` | Create unit |
| GET | `/api/keyword/` | List keywords (paginated) |
| GET | `/api/keyword/{id}/` | Get keyword by id |
| POST | `/api/keyword/` | Create keyword |
| GET | `/api/meal-plan/` | List meal plans (date range filter) |
| GET | `/api/meal-plan/{id}/` | Get meal plan |
| POST | `/api/meal-plan/` | Create meal plan |
| PATCH | `/api/meal-plan/{id}/` | Partial update meal plan |
| DELETE | `/api/meal-plan/{id}/` | Delete meal plan |
| GET | `/api/meal-type/` | List meal types |
| GET | `/api/shopping-list-entry/` | List shopping list entries (paginated) |
| POST | `/api/shopping-list-entry/` | Add shopping list entry |
| PATCH | `/api/shopping-list-entry/{id}/` | Update entry (e.g. amount) |
| DELETE | `/api/shopping-list-entry/{id}/` | Delete entry |
| POST | `/api/shopping-list-entry/bulk/` | Bulk check/uncheck entries |
| GET | `/api/shopping-list/` | List shopping lists (paginated) |
| POST | `/api/shopping-list-recipe/` | Create shopping list recipe reference |
| POST | `/api/shopping-list-recipe/{id}/bulk_create_entries/` | Bulk add entries from recipe |
| GET | `/api/recipe-book/` | List recipe books (paginated) |
| POST | `/api/recipe-book/` | Create recipe book |
| PATCH | `/api/recipe-book/{id}/` | Update recipe book |
| DELETE | `/api/recipe-book/{id}/` | Delete recipe book |
| GET | `/api/recipe-book-entry/` | List recipe book entries |
| POST | `/api/recipe-book-entry/` | Add recipe to book |
| DELETE | `/api/recipe-book-entry/{id}/` | Remove recipe from book |
| GET | `/api/cook-log/` | List cook logs |
| POST | `/api/cook-log/` | Create cook log |
| GET | `/api/user/` | List users in space |
| GET | `/api/user-preference/` | Get current user preference |
| GET | `/api/space/` | List spaces |
| GET | `/api/space/current/` | Get current space |
| GET | `/api/switch-active-space/{id}/` | Switch active space |
| GET | `/api/server-settings/current/` | Get server version/settings |
| GET | `/api/ai-provider/` | List AI providers |
| POST | `/api/ai-import/` | Import recipe via AI (multipart) |
| POST | `/api/recipe-from-source/` | Import recipe from URL |
| GET | `/api/supermarket/` | List supermarkets |
| GET | `/api/supermarket-category/` | List supermarket categories |

---

## 5. Data Structures

### 5.1 Credentials

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `instanceUrl` | string | ✅ | Base URL of the Tandoor server |
| `username` | string | ⬜ | Used for token-auth login |
| `password` | string | ⬜ | Used for token-auth login |
| `token` | CredentialsToken | ⬜ | JWT token returned after login |
| `cookie` | string | ⬜ | Full cookie string (alternative auth) |
| `customHeaders` | CustomHeader[] | ⬜ | Arbitrary extra HTTP headers |

### 5.2 CredentialsToken

| Field | Type | Notes |
|-------|------|-------|
| `token` | string | Bearer token value sent as `Authorization: Bearer {token}` |
| `scope` | string | Token scope |
| `expires` | string | ISO datetime |

### 5.3 Recipe (full)

| Field | Type | Required | Constraints | Notes |
|-------|------|----------|-------------|-------|
| `id` | int | ✅ | | |
| `name` | string | ✅ | ≤ 128 chars | |
| `description` | string | ⬜ | ≤ 512 chars | |
| `image` | string | ⬜ | | URL to image |
| `keywords` | Keyword[] | ✅ | | |
| `steps` | Step[] | ✅ | | Returned as raw JSON array, decoded to Step objects |
| `working_time` | int | ✅ | | Minutes of active work |
| `waiting_time` | int | ✅ | | Minutes of passive waiting |
| `created_by` | User | ⬜ | | |
| `created_at` | string | ✅ | ISO datetime | |
| `updated_at` | string | ✅ | ISO datetime | |
| `source_url` | string | ⬜ | | Original URL if imported |
| `internal` | bool | ✅ | | True = managed inside Tandoor |
| `show_ingredient_overview` | bool | ⬜ | default true | |
| `properties` | RecipeProperty[] | ✅ | | Nutritional/custom properties |
| `food_properties` | FoodProperty map | ✅ | | Keyed JSON object, decoded to FoodProperty[] |
| `servings` | int | ✅ | | |
| `servings_text` | string | ✅ | ≤ 32 chars | e.g. "portions" |
| `file_path` | string | ⬜ | | |
| `private` | bool | ⬜ | default false | |
| `rating` | double | ⬜ | | Average rating |
| `last_cooked` | string | ⬜ | ISO datetime | |
| `new` | bool | ⬜ | | Server-computed flag |
| `recent` | string | ⬜ | | |

### 5.4 RecipeOverview (list view)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `name` | string | ✅ | ≤ 128 chars |
| `description` | string | ⬜ | ≤ 512 chars |
| `image` | string | ⬜ | Image URL |
| `keywords` | KeywordOverview[] | ✅ | Lightweight keyword (id + label only) |
| `working_time` | int | ✅ | Minutes |
| `waiting_time` | int | ✅ | Minutes |
| `created_by` | User | ⬜ | |
| `created_at` | string | ✅ | ISO datetime |
| `updated_at` | string | ✅ | ISO datetime |
| `internal` | bool | ✅ | |
| `servings` | int | ✅ | |
| `servings_text` | string | ✅ | ≤ 32 chars |
| `rating` | double | ⬜ | |
| `last_cooked` | string | ⬜ | ISO datetime |
| `new` | bool | ⬜ | |
| `recent` | string | ⬜ | |

### 5.5 Step

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `name` | string | ✅ | Section header name |
| `instruction` | string | ⬜ | Plain text; supports `{{ ingredients[N] }}` templates |
| `instructions_markdown` | string | ⬜ | Markdown version of instruction |
| `ingredients` | Ingredient[] | ✅ | Raw JSON array, decoded to Ingredient[] |
| `time` | int | ✅ | Minutes for this step |
| `order` | int | ✅ | Sort order |
| `show_as_header` | bool | ✅ | Render step name as section header |
| `file` | StepFile | ⬜ | Attached file (image/video) |
| `step_recipe` | int | ⬜ | ID of a sub-recipe embedded in this step |
| `step_recipe_data` | StepRecipeData | ⬜ | Resolved sub-recipe data |
| `show_ingredients_table` | bool | ⬜ | Whether to show ingredient table for this step |

### 5.6 StepFile

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `name` | string | Filename |
| `file_download` | string | Download URL |
| `preview` | string | Preview image URL |

### 5.7 StepRecipeData

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | Sub-recipe ID |
| `name` | string | Sub-recipe name |
| `steps` | Step[] | Steps of the sub-recipe |

### 5.8 Ingredient

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `food` | Food | ⬜ | |
| `unit` | Unit | ⬜ | |
| `amount` | double | ⬜ | 0.0 means no specific amount |
| `note` | string | ⬜ | Preparation note |
| `order` | int | ✅ | Sort order |
| `is_header` | bool | ✅ | True = this row is a visual section header, not a real ingredient |
| `no_amount` | bool | ✅ | True = ingredient has no measurable amount |
| `original_text` | string | ⬜ | Raw text from import source |

### 5.9 Food

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `name` | string | ✅ | Singular name |
| `plural_name` | string | ⬜ | Used when amount > 1 |
| `description` | string | ⬜ | |
| `url` | string | ⬜ | External reference URL |
| `recipe` | FoodRecipe | ⬜ | Linked recipe (food is made from this recipe) |
| `properties_food_amount` | double | ⬜ | Reference amount for nutritional properties |
| `properties_food_unit` | Unit | ⬜ | Unit for `properties_food_amount` |
| `fdc_id` | int | ⬜ | USDA FoodData Central ID |
| `full_name` | string | ⬜ | Full hierarchical name |
| `supermarket_category` | SupermarketCategory | ⬜ | Shopping aisle classification |
| `ignore_shopping` | bool | ⬜ | Exclude from shopping lists |
| `open_data_slug` | string | ⬜ | Open food data reference slug |

### 5.10 FoodRecipe

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `name` | string | |
| `url` | string | |

### 5.11 FoodProperty

| Field | Type | Notes |
|-------|------|-------|
| `id` | long | |
| `name` | string | Property type name (e.g. "Calories") |
| `description` | string | |
| `unit` | string | Unit label |
| `order` | long | Sort order |
| `food_values` | JSON object | Per-food values keyed by food ID |
| `total_value` | double | Computed total for recipe |
| `missing_value` | bool | True if data is incomplete |

### 5.12 Unit

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `name` | string | ✅ | Singular unit name |
| `plural_name` | string | ⬜ | Used when amount > 1 |
| `description` | string | ⬜ | |
| `base_unit` | string | ⬜ | SI base unit for conversion |
| `open_data_slug` | string | ⬜ | |

### 5.13 Keyword

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `name` | string | ✅ | |
| `label` | string | ⬜ | Display label |
| `description` | string | ⬜ | |
| `numchild` | int | ⬜ | Child keyword count (tree structure) |
| `full_name` | string | ⬜ | Full path in keyword tree |
| `created_at` | string | ✅ | ISO datetime |
| `updated_at` | string | ✅ | ISO datetime |

### 5.14 KeywordOverview (list view)

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `label` | string | Display label |

### 5.15 RecipeProperty

| Field | Type | Notes |
|-------|------|-------|
| `id` | long | |
| `property_amount` | double | Amount of this property in the recipe |
| `property_type` | RecipePropertyType | |

### 5.16 RecipePropertyType

| Field | Type | Notes |
|-------|------|-------|
| `id` | long | |
| `name` | string | Property name (e.g. "Fiber") |
| `unit` | string | Unit label (e.g. "g") |
| `description` | string | |
| `order` | long | Sort order |

### 5.17 MealPlan

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `title` | string | ✅ | Plan entry title |
| `recipe` | RecipeOverview | ⬜ | Linked recipe |
| `servings` | double | ✅ | |
| `note` | string | ⬜ | Freeform note (plain text) |
| `note_markdown` | string | ⬜ | Markdown-rendered note |
| `from_date` | string | ✅ | ISO date (YYYY-MM-DD) |
| `to_date` | string | ✅ | ISO date (YYYY-MM-DD) |
| `meal_type` | MealType | ✅ | |
| `created_by` | int | ✅ | User ID |
| `recipe_name` | string | ⬜ | Custom name if no linked recipe |
| `meal_type_name` | string | ✅ | Denormalized meal type name |
| `shopping` | bool | ✅ | True if ingredients added to shopping |

### 5.18 MealType

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `name` | string | ✅ | |
| `order` | int | ✅ | Sort order |
| `time` | string | ⬜ | Suggested time of day (HH:MM) |
| `color` | string | ⬜ | Hex color string (e.g. `#FF5733`) |
| `created_by` | int | ✅ | User ID |

### 5.19 ShoppingListEntry

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `list_recipe` | long | ⬜ | ID of the shopping-list-recipe reference |
| `shopping_lists` | ShoppingList[] | ⬜ | Lists this entry belongs to |
| `food` | ShoppingListEntryFood | ✅ | Simplified food object |
| `unit` | Unit | ⬜ | |
| `amount` | double | ✅ | |
| `order` | long | ✅ | Sort order |
| `checked` | bool | ✅ | Whether user has ticked off this item |
| `created_by` | ShoppingListEntryCreatedBy | ✅ | |
| `created_at` | string | ⬜ | ISO datetime |
| `list_recipe_data` | ShoppingListEntryListRecipeData | ⬜ | Resolved recipe/meal plan context |

### 5.20 ShoppingList

| Field | Type | Notes |
|-------|------|-------|
| `id` | long | |
| `name` | string | |
| `description` | string | |
| `color` | string | Hex color |

### 5.21 ShoppingListEntryFood

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `name` | string | Singular name |
| `plural_name` | string | |
| `supermarket_category` | SupermarketCategory | Shopping aisle |

### 5.22 ShoppingListEntryCreatedBy

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `username` | string | |
| `display_name` | string | |

### 5.23 ShoppingListEntryListRecipeData

| Field | Type | Notes |
|-------|------|-------|
| `id` | long | shopping-list-recipe reference ID |
| `name` | string | |
| `recipe` | int | Recipe ID |
| `recipe_data` | RecipeOverview | Resolved recipe |
| `mealplan` | int | MealPlan ID |
| `meal_plan_data` | MealPlan | Resolved meal plan |
| `servings` | double | Serving count used for this shopping event |

### 5.24 RecipeBook

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `name` | string | ✅ | |
| `description` | string | ✅ | |
| `order` | int | ⬜ | Sort order |
| `filter` | RecipeFilter | ⬜ | Auto-filter for dynamic book |
| `shared` | User[] | ⬜ | Users the book is shared with |

### 5.25 RecipeBookEntry

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `book` | int | Parent RecipeBook ID |
| `book_content` | RecipeBook | Resolved book object |
| `recipe` | int | Recipe ID |
| `recipe_content` | RecipeOverview | Resolved recipe overview |

### 5.26 CookLog

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `recipe` | int | ✅ | Recipe ID |
| `servings` | int | ⬜ | |
| `rating` | int | ⬜ | 1–5 rating |
| `comment` | string | ⬜ | |
| `created_by` | CookLogCreatedBy | ✅ | |
| `created_at` | string | ✅ | ISO datetime |
| `updated_at` | string | ✅ | ISO datetime |

### 5.27 CookLogCreatedBy

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `username` | string | |
| `first_name` | string | |
| `last_name` | string | |
| `display_name` | string | |

### 5.28 User

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | int | ✅ | |
| `username` | string | ⬜ | |
| `first_name` | string | ⬜ | |
| `last_name` | string | ⬜ | |
| `display_name` | string | ⬜ | |

### 5.29 UserPreference

| Field | Type | Notes |
|-------|------|-------|
| `user` | User | Owning user |
| `default_unit` | string | Default unit name |
| `default_meal_type` | MealType | Default meal type for planning |

### 5.30 Space

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `name` | string | |
| `created_at` | string | ISO datetime |
| `message` | string | Admin message for the space |
| `ai_enabled` | bool | Whether AI features are enabled |
| `ai_default_provider` | AIProvider | Default AI provider for the space |

### 5.31 ServerSettings

| Field | Type | Notes |
|-------|------|-------|
| `version` | string | Tandoor server version string |

### 5.32 AIProvider

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `name` | string | Provider display name |
| `description` | string | |

### 5.33 RecipeFromSource

| Field | Type | Notes |
|-------|------|-------|
| `recipe` | RecipeFromSourceRecipeJson | Parsed recipe data from source |
| `recipe_id` | int | ID of an existing recipe if it was updated |
| `images` | string[] | Available image URLs from the source |
| `error` | bool | True if the import failed |
| `msg` | string | Error or status message |
| `duplicates` | RecipeFromSourceDuplicateRecipe[] | Possibly duplicate recipes already in the system |

### 5.34 RecipeFromSourceRecipeJson

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | |
| `description` | string | |
| `steps` | RecipeFromSourceStep[] | |
| `internal` | bool | |
| `source_url` | string | |
| `servings` | long | |
| `servings_text` | string | |
| `working_time` | long | Minutes |
| `waiting_time` | long | Minutes |
| `image_url` | string | |
| `keywords` | RecipeFromSourceKeyword[] | |

### 5.35 RecipeFromSourceStep

| Field | Type | Notes |
|-------|------|-------|
| `instruction` | string | |
| `ingredients` | RecipeFromSourceIngredient[] | |
| `show_ingredients_table` | bool | |

### 5.36 RecipeFromSourceIngredient

| Field | Type | Notes |
|-------|------|-------|
| `amount` | double | |
| `food` | RecipeFromSourceFood `{name}` | |
| `unit` | RecipeFromSourceUnit `{name}` | |
| `note` | string | |
| `original_text` | string | Raw source text |

### 5.37 Supermarket

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `name` | string | |
| `description` | string | |
| `category_to_supermarket` | SupermarketCategoryToSupermarket[] | Ordered aisle/category assignments |

### 5.38 SupermarketCategoryToSupermarket

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | |
| `category` | SupermarketCategory | |
| `supermarket` | int | Supermarket ID |
| `order` | int | Aisle sort order |

### 5.39 SupermarketCategory

| Field | Type | Notes |
|-------|------|-------|
| `id` | int | Nullable (omitted on creation) |
| `name` | string | |
| `description` | string | |

### 5.40 PagedResponse\<T\>

All paginated endpoints return this envelope:

| Field | Type | Notes |
|-------|------|-------|
| `count` | int | Total number of results |
| `next` | string | URL for next page, or null |
| `previous` | string | URL for previous page, or null |
| `timestamp` | string | ISO datetime of response |
| `results` | T[] | Page of results |

---

## 6. Recipe Query Parameters

The `GET /api/recipe/` endpoint accepts the following query parameters:

| Parameter | Type | Notes |
|-----------|------|-------|
| `query` | string | Full-text search |
| `new` | bool (`true`/`false`) | Filter to new recipes |
| `random` | bool | Return random ordering |
| `keywords` | int (repeatable) | Filter by keyword ID (OR by default) |
| `keywords_and` | int (repeatable) | Filter by keyword ID (AND) |
| `foods` | int (repeatable) | Filter by food ID (OR) |
| `foods_and` | int (repeatable) | Filter by food ID (AND) |
| `createdby` | int | Filter by creator user ID |
| `rating` | int | Minimum rating filter |
| `timescooked` | int | Minimum cook count filter |
| `sort_order` | string | One of: `score`, `-score`, `name`, `-name`, `lastcooked`, `-lastcooked`, `rating`, `-rating`, `favorite`, `-favorite`, `created_at`, `-created_at`, `lastviewed`, `-lastviewed` |
| `filter` | int | RecipeFilter ID (for dynamic books) |
| `page` | int | Page number (1-based) |
| `page_size` | int | Results per page |

---

## 7. Authentication Headers

Every request (except the login endpoint) must include one of the following authentication methods:

| Method | Header(s) | Notes |
|--------|-----------|-------|
| Token (JWT) | `Authorization: Bearer {token}` | Obtained from `POST /api/-token-auth/` |
| Cookie | `Cookie: {cookie_string}`, `X-CSRFTOKEN: {csrftoken}` | CSRF token extracted from cookie |
| Custom | Any field/value pairs | Configured per-instance (e.g. for reverse proxy SSO) |

All requests also include `Referer: {instanceUrl}`.
