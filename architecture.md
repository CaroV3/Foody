## Architecture Overview

This system design defines a local-first, offline-only application architecture optimized primarily for mobile execution, with built-in support for desktop environments via standard modern browsers or standalone desktop wrappers. The application stores all user data locally on the user's current device, eliminating the need for remote cloud synchronization, external user authentication, or a persistent internet connection.

```
+-------------------------------------------------------------------------------+
|                                React Native UI                                |
|        (Adapts via React Native Web for Mobile Screen vs Desktop Wide View)   |
+-------------------------------------------------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
|                              React Navigation                                 |
|         (Dynamic Layout: Bottom Tabs on Mobile / Left Sidebar on Desktop)     |
+-------------------------------------------------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
|                           Application State Layer                             |
|                 (React Context / Custom Database Hooks)                       |
+-------------------------------------------------------------------------------+
                 |                                              |
                 v                                              v
+----------------------------------+          +---------------------------------+
|          Notification Bridge     |          |       Local Storage Bridge      |
| Mobile: Expo Notifications API   |          | Mobile: Native SQLite           |
| Desktop: Web Notifications API   |          | Desktop: SQLite WASM / IndexedDB|
+----------------------------------+          +---------------------------------+
                 |                                              |
                 v                                              v
+-------------------------------------------------------------------------------+
|                             Device Hardware / OS                              |
|                       (Local Storage & System Alarms)                         |
+-------------------------------------------------------------------------------+
```

### Core Architecture Components

1. **Local Database Engine (SQLite / SQLite WASM)**: 
   SQLite acts as the single source of truth for the application. On mobile platforms, the database engine runs via native drivers. On desktop/web platforms, it utilizes a WebAssembly (WASM) compiled SQLite build backed by IndexedDB or Origin Private File System (OPFS) to execute structured, relational queries directly within the desktop browser, maintaining schema and transactional parity.

2. **State Management & Database Synchronization**:
   Since the database is strictly local to the device, the state layer manages the lifecycle of SQL connections (native or WASM-based), executes queries on background threads to keep the UI responsive, and triggers re-renders when data mutations occur.

3. **Routing & Navigation (React Navigation)**:
   A responsive tab-and-drawer navigation layout serves as the root structure, organizing the application into four primary workspaces:
   * **Inventory Workspace**: Managed via a view that list-segments ingredients across three storage zones.
   * **Recipes Workspace**: Renders saved recipes and filters them using categorical tags or stock availability metrics.
   * **Planner Workspace**: Displays a weekly schedule mapping calendar days to specific recipe assignments.
   * **Shopping Workspace**: Lists active and archived grocery items, and manages the transactional state changes when checking out.

4. **Notifications Module**:
   Perishable ingredients close to their expiration dates trigger local OS-level alerts. On mobile platforms, these are scheduled via the Expo Notifications API. On desktop platforms, they use the Web Notifications API and service workers to manage reminders directly on the client side without relying on external push-notification services.

---

### Key Architectural Decisions

#### Local Storage & Database Engine

We select `expo-sqlite` as the primary database driver, integrated with a SQLite WASM fallback layer (such as SQL.js or Wa-SQLite) for desktop browser builds. This hybrid strategy allows the application to run the identical relational schema and execution logic on both mobile devices and desktop clients. SQLite allows the application to evaluate complex relational queries—such as matching ingredients across recipes and inventory tables—entirely on the client side without loading entire datasets into runtime memory.

#### State Management

We select a React Context-based state architecture paired with custom React Hooks (e.g., `useSQLiteQuery`). Since this is a single-user application running on a local SQLite or SQLite-WASM instance, global state synchronization does not face multi-user concurrency issues. Wrapping database interactions in targeted custom hooks provides clean data fetching, performance-sensitive caching, and simple state invalidation, avoiding the overhead of external state engines across both mobile and desktop targets.

## Data Models & State

### Relational Database Schema (SQLite)

The schema utilizes foreign keys to ensure relational integrity, such as preventing orphan items in shopping lists and recipe ingredients. This schema remains identical across native mobile SQLite databases and desktop browser-based WASM-SQLite instances.

```
   +--------------------+               +-------------------+
   |      recipes       |               |    ingredients    |
   +--------------------+               +-------------------+
   | id (PK)            |               | id (PK)           |
   | name               |               | name              |
   | category_tags      |               | category_type     |
   | cooking_steps_json |               | is_staple (BOOL)  |
   +--------------------+               +-------------------+
             |                                    |
             | 1                                  | 1
             |                                    |
             |           +--------------------+   |
             +---------> | recipe_ingredients | <+
                       +--------------------+
                       | id (PK)            |
                       | recipe_id (FK)     |
                       | ingredient_id (FK) |
                       | quantity           |
                       | unit               |
                       +--------------------+
```

#### Table Definitions

1. **`settings`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `unit_system`: `TEXT CHECK(unit_system IN ('metric', 'imperial', 'count')) NOT NULL DEFAULT 'metric'`

2. **`ingredients`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `name`: `TEXT UNIQUE NOT NULL`
   * `category_type`: `TEXT CHECK(category_type IN ('long_shelf_life', 'fresh_ingredients', 'common_staple', 'snack')) NOT NULL`
   * `is_staple`: `INTEGER DEFAULT 0` (Boolean 0 or 1)

3. **`inventory`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `ingredient_id`: `INTEGER UNIQUE REFERENCES ingredients(id) ON DELETE CASCADE`
   * `zone`: `TEXT CHECK(zone IN ('pantry', 'fridge', 'freezer')) NOT NULL`
   * `quantity`: `REAL NOT NULL CHECK(quantity >= 0)`
   * `unit`: `TEXT NOT NULL`
   * `expiration_date`: `TEXT` (ISO 8601 string, nullable)

4. **`recipes`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `name`: `TEXT NOT NULL`
   * `category_tags`: `TEXT` (Comma-separated or JSON array of tags, e.g., "quick,comfort,vegetarian")
   * `cooking_steps_json`: `TEXT` (Serialized JSON array of sequential text steps; optional and parsed dynamically)

5. **`recipe_ingredients`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `recipe_id`: `INTEGER REFERENCES recipes(id) ON DELETE CASCADE`
   * `ingredient_id`: `INTEGER REFERENCES ingredients(id) ON DELETE RESTRICT`
   * `quantity`: `REAL NOT NULL`
   * `unit`: `TEXT NOT NULL`

6. **`meal_plans`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `date`: `TEXT NOT NULL` (ISO 8601 string representation of the target date)
   * `recipe_id`: `INTEGER REFERENCES recipes(id) ON DELETE CASCADE`

7. **`shopping_lists`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `week_start_date`: `TEXT NOT NULL`
   * `status`: `TEXT CHECK(status IN ('active', 'archived')) NOT NULL DEFAULT 'active'`

8. **`shopping_items`**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `shopping_list_id`: `INTEGER REFERENCES shopping_lists(id) ON DELETE CASCADE`
   * `ingredient_id`: `INTEGER REFERENCES ingredients(id) ON DELETE CASCADE`
   * `quantity`: `REAL NOT NULL CHECK(quantity >= 0)`
   * `unit`: `TEXT NOT NULL`
   * `is_checked`: `INTEGER DEFAULT 0`
   * `is_manual`: `INTEGER DEFAULT 0`
   * `target_zone`: `TEXT CHECK(target_zone IN ('pantry', 'fridge', 'freezer')) NOT NULL`

---

### Core Data Flows & Operations

#### 1. List Completion Transaction (Atomic Action)
When the user marks the active shopping list as completed, all checked items must transfer to the specified inventory zones, and the active list status must update to `archived`. This operation is handled as an atomic transaction to prevent partial state updates.

```sql
BEGIN TRANSACTION;

-- 1. Insert or update the checked items into the inventory table
INSERT INTO inventory (ingredient_id, zone, quantity, unit)
SELECT 
    si.ingredient_id, 
    si.target_zone, 
    si.quantity, 
    si.unit
FROM shopping_items si
INNER JOIN shopping_lists sl ON si.shopping_list_id = sl.id
WHERE sl.status = 'active' AND si.is_checked = 1
ON CONFLICT(ingredient_id) DO UPDATE SET
    quantity = inventory.quantity + excluded.quantity;

-- 2. Archive the active shopping list
UPDATE shopping_lists 
SET status = 'archived' 
WHERE status = 'active';

COMMIT;
```

#### 2. Pantry-Friendly Matching (Ingredient Gap Analysis)
To calculate which recipes require buying the fewest additional items, a query compares recipe requirements against current stock in the `inventory` table:

```sql
SELECT 
    r.id, 
    r.name,
    COUNT(ri.ingredient_id) AS total_ingredients,
    SUM(CASE WHEN inv.ingredient_id IS NOT NULL AND inv.quantity >= ri.quantity THEN 1 ELSE 0 END) AS in_stock_count,
    (COUNT(ri.ingredient_id) - SUM(CASE WHEN inv.ingredient_id IS NOT NULL AND inv.quantity >= ri.quantity THEN 1 ELSE 0 END)) AS missing_count
FROM recipes r
LEFT JOIN recipe_ingredients ri ON r.id = ri.recipe_id
LEFT JOIN inventory inv ON ri.ingredient_id = inv.ingredient_id
GROUP BY r.id
ORDER BY missing_count ASC;
```

#### 3. Automatic Grocery List Generation
This query extracts required ingredients from all recipes scheduled in active meal plans, subtracting what is already in stock.

```sql
SELECT 
    ri.ingredient_id,
    SUM(ri.quantity) AS required_quantity,
    ri.unit,
    COALESCE(inv.quantity, 0) AS current_inventory,
    i.category_type
FROM meal_plans mp
INNER JOIN recipe_ingredients ri ON mp.recipe_id = ri.recipe_id
INNER JOIN ingredients i ON ri.ingredient_id = i.id
LEFT JOIN inventory inv ON ri.ingredient_id = inv.ingredient_id
WHERE mp.date >= date('now', 'weekday 0', '-7 days') -- Filter for current planning window
GROUP BY ri.ingredient_id, ri.unit
HAVING required_quantity > current_inventory;
```

## Component Breakdown

The interface adaptively detects screen real estate and changes configuration between a mobile interface and a wide desktop interface.

```
+---------------------------------------------------------------------------------+
| Mobile Screen Flow:                                                             |
| [ Bottom Tab Bar ] -> (Inventory | Recipes | Meal Plan | Shopping)              |
+---------------------------------------------------------------------------------+
| Desktop Screen Flow:                                                            |
| +-----------------------------------------------------------------------------+ |
| | Top Navigation Bar: [ Inventory ]   [ Recipes ]   [ Meal Plan ]  [ Shopping ] | |
| +-----------------------------------------------------------------------------+ |
| | [Main Work Pane]                                                            | |
| | (Renders responsive multi-column layouts:                                   | |
| |  e.g., Recipe Cards side-by-side with step instructions)                    | |
| +-----------------------------------------------------------------------------+ |
+---------------------------------------------------------------------------------+
```

### 1. Inventory Management Tab

#### Visual Hierarchy & Layout
* **Adaptive Viewports**:
  * **Mobile View**: Single-column vertical scroll with a top segmented control for zones (`Pantry`, `Fridge`, `Freezer`).
  * **Desktop View**: Multi-column list view where all three zones are visible side-by-side or rendered with a static, wide-pane top bar navigation layout.
* **Category Tag Chips (Filter Bar)**: Quickly filters the list by `long shelf life`, `fresh ingredients`, `common staples`, or `snacks`.
* **Inventory List (FlatList / Grid)**: Renders cards for each tracked item, optimized for rendering speed.
* **Add / Edit Modal**: Form containing fields for Ingredient Name, Storage Zone, Quantity, Unit, and Expiration Date.

#### Interaction Design & Alerts
* **Perishable Warning System**: Items in the `Fridge` or `Freezer` with an expiration date display a color-coded status indicator (Red for expired, Amber for expiring within 48 hours, Green for stable).
* **Cross-Platform Notification Bridge**:
  Saving or updating an item with an expiration date schedules an OS alert. The implementation falls back gracefully on desktop environments:
  ```javascript
  import { Platform } from 'react-native';
  import * as Notifications from 'expo-notifications';

  async function scheduleExpirationAlert(itemName, expirationDateStr) {
    const expirationDate = new Date(expirationDateStr);
    const alertTime = new Date(expirationDate.getTime() - (24 * 60 * 60 * 1000)); // Alert 24 hours prior

    if (alertTime <= new Date()) return;

    if (Platform.OS === 'web') {
      if ('Notification' in window && Notification.permission === 'granted') {
        const delay = alertTime.getTime() - Date.now();
        setTimeout(() => {
          new Notification("Ingredient Expiring Soon", {
            body: `Your ${itemName} will expire tomorrow. Plan a meal to use it!`,
          });
        }, delay);
      }
    } else {
      await Notifications.scheduleNotificationAsync({
        content: {
          title: "Ingredient Expiring Soon",
          body: `Your ${itemName} will expire tomorrow. Plan a meal to use it!`,
        },
        trigger: alertTime,
      });
    }
  }
  ```

---

### 2. Recipe Book Tab

#### Visual Hierarchy & Layout
* **Search and Category Filters**: Text input accompanied by tags representing category filters (`quick`, `filling`, `cheap`, `fancy`, `light`, `comfort`, `healthy`, `vegetarian`, `vegan`).
* **Pantry-Friendly Matching Toggle**: When enabled, the interface reorganizes the list using the gap-analysis query results, showing recipes with the lowest `missing_count` first.
* **Responsive Detail Card**:
  * **Mobile Layout**: Standard stacked modal view.
  * **Desktop Layout**: Split-pane layout displaying the ingredient checklist on the left and the scrollable cooking steps on the right.

---

### 3. Weekly Meal Planner Tab

#### Visual Hierarchy & Layout
* **Dynamic Calendar Strip**:
  * **Mobile Layout**: Horizontal swipable single-line calendar strip.
  * **Desktop Layout**: Standard grid block showing the full 7-day schedule simultaneously.
* **Day-Specific Plan Card**: Lists assigned recipes for each selected day.
* **Recipe Selection Dialog**: An overlay allowing users to select a recipe from the database and bind it to a date in `meal_plans`.
* **Auto-Queue Interface**: Displays a quick action button to automatically send missing ingredients from all planned meals directly into the active shopping list.

---

### 4. Intelligent Shopping List Tab

#### Visual Hierarchy & Layout
* **Unified Shopping List (FlatList)**: Grouped into Category headers (e.g., Produce, Pantry Staples, Dairy). Shows a list of items with clear checkboxes.
* **Deduplicated Visual Feedback**: Items that are automatically generated highlight their target zone. Manual additions display user-configured metadata.
* **Historical Archive Tab**: Provides read-only access to completed and archived lists from past shopping cycles.

#### Defensive Interaction Flows
* **Duplicate Prevention Alert**: When a user attempts to manually add an item already present in the active inventory (or already on the active shopping list), the application triggers a warning overlay:
  ```
  +--------------------------------------------+
  |               Duplicate Alert              |
  +--------------------------------------------+
  | "Garlic" is already in your Pantry under   |
  | common staples. Do you still wish to add   |
  | this to your active shopping list?         |
  |                                            |
  |         [ Cancel ]       [ Add Anyway ]    |
  +--------------------------------------------+
  ```
* **Auto-Transfer Confirmation**: Tapping "Complete List" triggers a bottom-sheet modal verifying that all checked items are correct and confirms their target zones before executing the SQLite write transaction.

---

### 5. Settings Tab

#### Visual Hierarchy & Layout
* **Unit Preference Panel**: A three-way selector allowing the user to select their default global standard: `Metric System (g, ml)`, `Imperial System (oz, cups)`, or `Count-based (pcs, items)`.
* **Unit Standardization Rules**: Saving a preference updates the local `settings` table. This system preference acts as the primary parser for all UI units across recipes, stocks, and active lists on both mobile and desktop screens.