## Problem & Audience

Managing daily food consumption and grocery shopping can be a complex task for an individual. Many people struggle to keep an accurate mental inventory of what is in their kitchen, which frequently leads to food waste, unnecessary duplicate purchases, or incomplete ingredients when preparing meals. 

The target audience is individuals who want to take control of their personal food supply, minimize domestic food waste, and streamline their weekly meal planning. 

This application functions as a personal, local assistant. It allows a single user to catalog recipes, track inventory across three distinct physical areas, schedule weekly meals, and automatically generate focused grocery lists based on what is currently missing from their kitchen.

## Core Principles

- **Individual Sovereignty & Privacy:** The application operates strictly for the individual user, storing data locally without the need for online accounts, cloud syncing, or internet connectivity to perform core operations.

- **Inventory-Driven Planning:** The system uses the individual's live inventory as the primary filter. Weekly plans and shopping lists are dynamically calculated based on what is physically available in the kitchen, preventing duplicate buys.

- **Low-Friction Management:** Inputting data must be straightforward. The act of completing a grocery list serves as the direct trigger to update the kitchen stock, ensuring that inventory tracking is automated and does not require double manual logging.

## Key Features

### Three-Zone Local Inventory Tracker
- **Physical Zones:** The inventory is categorized into three distinct storage areas: 'Pantry', 'Fridge', and 'Freezer'.
- **Inventory Filters:** Users can filter their inventory by specific attributes: 'long shelf life', 'fresh ingredients', 'common staples' (basic ingredients like onions, garlic, herbs, and spices), and 'snacks'.
- **Perishable Tracking:** Users can set expiration dates for fresh and short-shelf-life ingredients.
- **Local Reminders:** The app triggers local system or browser notifications to alert the user when items are nearing their expiration dates.

### Smart Recipe Book
- **Category Filters:** Recipes can be tagged and filtered using specific classes: 'quick', 'filling', 'cheap', 'fancy', 'light', 'comfort', 'healthy', and 'vegetarian' or 'vegan'.
- **Pantry-Friendly Matching:** A dedicated filter compares recipe ingredients against the current local inventory. It prioritizes recipes that require buying the fewest additional items.

### Weekly Meal Planner
- **Weekly Schedule:** A simple calendar view where the user can assign recipes to specific days.
- **Auto-Extraction:** Ingredients from planned recipes are automatically queued for the grocery list generator.

### Intelligent Grocery List & History
- **Deduplication:** The grocery list automatically filters out ingredients that the user already has in stock.
- **Duplicate Alerts:** If the user manually adds an item to the shopping list that is already present in their pantry, fridge, or freezer, the app displays a warning alert.
- **Manual Additions:** The user can easily add custom, non-recipe items (such as snacks) to their shopping list.
- **Completion and Auto-Transfer:** When the user finalizes their shopping trip and marks the active grocery list as "completed", all purchased items are automatically transferred directly into their assigned physical inventory zones (Pantry, Fridge, or Freezer).
- **Historical Reference:** Users can access the current week's shopping list as well as archived lists from past weeks.

## User Actions & Flows

### Key User Actions
- **Configure Settings:** The user can navigate to the application settings to choose their preferred unit system for ingredients (e.g., Metric units like grams/milliliters, Imperial units like ounces/cups, or generic item counts). This preference applies universally across recipes, stock levels, and generated shopping lists.
- **Manage Recipes:** The user can create, update, or delete personal recipes. In addition to specifying ingredients (using their preferred units of measurement) and categories, the user can optionally input sequential cooking steps if necessary for the recipe's preparation.
- **Log Stock:** The user updates physical stock counts within the pantry, fridge, and freezer in accordance with their configured units, with the option to add expiration dates.
- **Schedule Meals:** The user assigns recipes to specific days in the weekly planner interface.
- **Complete and Auto-Populate:** The user reviews their list, checks off items during shopping, and selects "Complete List". This action archives the shopping list and automatically transfers all checked items into the local inventory database using the designated units.

### Entity Lifecycle: Individual Shopping and Stock Flow
1. **Planning:** The user schedules a "Lentil Soup" recipe for Monday. When they created this recipe, they included optional step-by-step instructions (e.g., Step 1: sauté onions, Step 2: simmer lentils) to assist with cooking later.
2. **Analysis:** The system scans local storage, referencing the user's preferred unit configuration (e.g., Metric). It determines that "500 grams of lentils" are in the pantry, but "300 grams of carrots" and "200 grams of celery" are missing from the fridge.
3. **List Generation:** "Carrots" (300g) and "celery" (200g) are added to the weekly grocery list using the selected units. "Lentils" are bypassed.
4. **Manual Entry & Alert:** The user attempts to manually add "garlic" to the shopping list. The system identifies that "garlic" is already in stock under the 'common staples' filter. A local alert warning is shown: *"Garlic is already in your pantry. Add anyway?"* The user decides to cancel the addition.
5. **Shopping & Selection:** While at the store, the user checks off "carrots" and "celery" on their shopping list.
6. **List Completion & Trigger:** The user taps the "Complete List" button. 
7. **Inventory Import (Auto-Transfer):** Upon list completion, the system processes the checked items and writes them directly into the local inventory database. "Carrots" and "celery" are officially added to the 'Fridge' inventory zone with their fresh status tracking and assigned units enabled, while the grocery list is closed and archived.
8. **Depletion:** When Monday arrives, the user views their scheduled plan, opens the "Lentil Soup" recipe, and follows the structured cooking steps saved on the card. Once the meal is prepared, they confirm the action in the app, and the system decreases the corresponding ingredient counts from the local inventory.

## Data & Tech Constraints

### Source of Truth
The client application's local database (such as IndexedDB, WebSQL, or LocalStorage for web browsers; or a local SQLite database for native wrappers) serves as the single, authoritative source of truth. No remote database or external cloud storage is utilized.

### Data Flow
- **Direct Local Access:** Data flow occurs entirely within the client environment. The UI reads and writes directly to local storage, resulting in near-instantaneous updates.
- **User Preference Persistence:** The chosen unit of measurement (Metric, Imperial, or Item Counts) is saved directly within the local configuration parameters. All modules—including the recipe book, inventory manager, and grocery list generator—reference this preference value to format and display ingredient values.
- **Flexible Schema Support:** The local database schema is designed to support structured, optional fields. For recipes, this includes a dedicated table or array mapping to store ordered sequences of text representing cooking steps, which are parsed and updated only if the user chooses to provide them.
- **List Completion Transaction:** The local storage system processes the "Complete List" action as an atomic transaction. This transaction modifies the status of the shopping list to "Archived" while simultaneously creating or incrementing the corresponding entries in the local inventory database table.
- **No Network Dependency:** The app is designed to function fully offline. Recipe management (including viewing steps), inventory tracking, and list generation do not require an active internet connection.
- **Local Notification API:** Expiration alerts are managed via local browser alarms or the Web Notifications API, scheduled entirely on the client side without server-side cron jobs.

### Conflict Resolution
- **Single-User Architecture:** Because the application is designed for a single user on a single device, multi-user sync conflicts, concurrency issues, and complex "last-write-wins" data mergers are non-existent. Data transitions remain deterministic.