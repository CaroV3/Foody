## Phase 1: Environment Setup & Core Connection

**Goal:** Establish a functional React Native local development environment using Expo, configure SQLite drivers for both mobile and web fallbacks, and verify basic query execution.

- [ ] **Project Initialization:**
  - [ ] Initialize a new React Native project using the Expo SDK.
  - [ ] Configure React Navigation to support a standard tab navigation shell.
  - [ ] Add platform-specific split support (Mobile-first with React Native Web support for desktop testing).
- [ ] **Local Storage & Database Driver Setup:**
  - [ ] Install `expo-sqlite` as the primary native database engine.
  - [ ] Configure a fallback library (such as `sql.js` or `wa-sqlite`) to handle operations in web/desktop browser environments.
  - [ ] Create a database adapter module that abstracts driver differences, exposing a unified query execution interface.
- [ ] **Health-Check Verification:**
  - [ ] Write a bootstrap SQL query to check connection status (e.g., `SELECT 1;`).
  - [ ] Create a simple React Context (`DatabaseContext`) that holds the initialization state of the local database.
  - [ ] Build a temporary debug panel in the UI to display connection success or log failure errors.
- [ ] **Testing Point 1: Verify Core Connection**
  - [ ] Start the development server using the Expo CLI.
  - [ ] Run the application on a mobile emulator/device and a desktop browser.
  - [ ] Confirm that both platforms successfully run the bootstrap query and display a "Database Connected" status indicator in the UI.

## Phase 2: Database Schema & Hooks Layer

**Goal:** Define and execute the relational SQLite schema, initialize seed data, and build custom React hooks to manage queries.

- [ ] **Database Schema Definition:**
  - [ ] Write the SQL DDL statements for the following tables:
    - [ ] `settings`: Store unit preferences (`metric`, `imperial`, `count`).
    - [ ] `ingredients`: Store ingredient metadata and classifications.
    - [ ] `inventory`: Manage actual kitchen stock partitioned by physical zones (`pantry`, `fridge`, `freezer`) and track expiration dates.
    - [ ] `recipes`: Store cooking recipes and cooking steps.
    - [ ] `recipe_ingredients`: Join table mapping recipes to ingredients with quantity metrics.
    - [ ] `meal_plans`: Calendar scheduling table.
    - [ ] `shopping_lists` and `shopping_items`: Store active and archived grocery details.
  - [ ] Implement a migration/bootstrap script to execute these DDL queries on initial launch.
- [ ] **Seed Data Initialization:**
  - [ ] Write seed scripts to populate default units and standard staple ingredients (e.g., onions, garlic, salt).
  - [ ] Seed a small set of mock recipes and inventory records for development testing.
- [ ] **Database State Layer:**
  - [ ] Create custom hook `useSQLiteQuery` to handle asynchronous SQL reads, managing loading states and caching.
  - [ ] Create custom hook `useSQLiteTransaction` to handle multi-query executions safely.
- [ ] **Testing Point 2: Verify Schema & Hooks**
  - [ ] Inspect the local database using a SQLite browser tool (or logs) to confirm tables are created correctly.
  - [ ] Query the `ingredients` and `settings` tables in the app to verify seed data displays correctly.

## Phase 3: Core Workspace UI & Navigation

**Goal:** Implement the primary visual interfaces for the four main workspaces, ensuring adaptive layouts for mobile and desktop screens.

- [ ] **Responsive Navigation Framework:**
  - [ ] Implement React Navigation with bottom tabs on mobile devices.
  - [ ] Add a left sidebar or wide top bar layout for desktop/web screens.
- [ ] **Inventory Workspace UI:**
  - [ ] Create a segmented filter control for physical zones: `Pantry`, `Fridge`, and `Freezer`.
  - [ ] Implement filter tags (`long shelf life`, `fresh ingredients`, `common staples`, `snacks`).
  - [ ] Build a layout listing items in cards, displaying quantity, unit, and expiration status indicators.
- [ ] **Recipes Workspace UI:**
  - [ ] Design search input and category tag chips, incorporating dietary classifications (`vegan`, `vegetarian`) and meal types (`breakfast`, `lunch`, `dinner`, `quick`, `filling`, `comfort`).
  - [ ] Build a master-detail split-pane for desktop (list on left, details and cooking steps on right) and a modal stack on mobile.
- [ ] **Weekly Planner Workspace UI:**
  - [ ] Implement a horizontal swipable weekly strip for mobile and a 7-day calendar grid for desktop.
  - [ ] Build recipe assignment dialog interfaces.
- [ ] **Shopping List Workspace UI:**
  - [ ] Create structured category lists with functional checkboxes for grocery items.
  - [ ] Implement basic layout for the manual item additions form and archive view.
- [ ] **Testing Point 3: Verify UI & Navigation**
  - [ ] Verify navigation state updates correctly when clicking tabs on both mobile views and desktop widths.
  - [ ] Confirm mock data displays correctly within all designed workspaces under different screen sizes.

## Phase 4: Core Logic & User Actions

**Goal:** Write local SQL-driven application logic to handle data modifications, calculations, and the atomic checkout transaction.

- [ ] **Settings Integration:**
  - [ ] Implement preference selection within settings (`metric`, `imperial`, `count`).
  - [ ] Ensure the selected unit updates across the application and adjusts displayed labels.
- [ ] **Inventory & Recipe CRUD Operations:**
  - [ ] Connect the UI forms to insert, update, or delete items within the local `inventory` and `recipes` tables.
  - [ ] Integrate sequential cooking steps parsing using `cooking_steps_json`.
- [ ] **Category & Tag Filtering Logic:**
  - [ ] Implement local SQL queries to filter recipes based on dietary tags (`vegan`, `vegetarian`) and meal-type classifications (`breakfast`, `lunch`, `dinner`).
- [ ] **Pantry-Friendly Matching & Gap Analysis:**
  - [ ] Implement the SQL gap-analysis query in the database layer.
  - [ ] Connect the query to the recipe search view toggle to sort recipes based on missing items.
- [ ] **Automatic Grocery List Generation:**
  - [ ] Implement the automated extraction SQL query referencing planned meals.
  - [ ] Build the mechanism to filter out in-stock ingredients using inventory counts.
- [ ] **Defensive Shopping Interactions:**
  - [ ] Implement the duplicate warning check when a user attempts to manually add an existing inventory item to a shopping list.
- [ ] **Atomic Checkout Transaction:**
  - [ ] Implement the `BEGIN TRANSACTION` block to move checked grocery items into corresponding inventory physical zones and archive the active list status.
- [ ] **Testing Point 4: Verify Transaction & Gap Queries**
  - [ ] Run the Pantry-Friendly search query to confirm that recipes with the fewest missing ingredients bubble to the top.
  - [ ] Verify that filtering recipes by category tags (e.g., displaying only 'vegan' or 'lunch' items) yields the correct filtered subset from the database.
  - [ ] Add items to a shopping list, mark them checked, complete the list, and verify that the items appear in the inventory database while the shopping list is archived.

## Phase 5: Local Notifications & Polishing

**Goal:** Implement client-side notification routing for perishables and refine interactive features.

- [ ] **Cross-Platform Notification Bridge:**
  - [ ] Integrate the `expo-notifications` module for iOS and Android.
  - [ ] Configure the Web Notifications API wrapper to handle browser alarms.
  - [ ] Implement scheduling logic to trigger an alert 24 hours prior to an item's expiration date.
- [ ] **Visual Polishing:**
  - [ ] Apply color-coded warning states to expiring items (Red: expired, Amber: within 48 hours, Green: stable).
  - [ ] Refine typography, margins, and active states for list views.
- [ ] **Depletion Logic:**
  - [ ] Add a preparation confirmation flow to meal cards that deducts used ingredient amounts from the local inventory.
- [ ] **Testing Point 5: Verify Automation and UX**
  - [ ] Set an inventory item to expire in less than 24 hours and confirm that a local notification triggers on the target platform.
  - [ ] Test the full depletion flow to verify that cooking a scheduled meal decreases stock levels in the SQLite database.

## Phase 6: Deployment

**Goal:** Configure application build targets and bundle production-ready assets for mobile and web platforms.

- [ ] **Mobile Deployment Configuration (Expo EAS):**
  - [ ] Configure the `app.json` file with iOS and Android configuration details.
  - [ ] Create an `eas.json` file defining release build profiles.
- [ ] **Web Deployment Configuration:**
  - [ ] Optimize build configuration for local-first static web distribution.
  - [ ] Ensure SQLite WASM files and service worker configuration files load correctly in the production build output.
- [ ] **Production Asset Bundling:**
  - [ ] Run native builds via Expo CLI and EAS Build.
  - [ ] Run static bundling command to produce web hosting assets.
- [ ] **Post-Deployment Validation:**
  - [ ] Perform smoke tests on final production builds to verify local SQLite databases initialize and run correctly offline.

## Future Enhancements

- [ ] **Structured Backup Export:** Implement a raw JSON import/export tool to back up local data securely without cloud dependencies.
- [ ] **Local Network Synchronization:** Explore peer-to-peer syncing options over local Wi-Fi to share data between secondary household devices.
- [ ] **Barcode Scanning Integration:** Add optional local device camera scanning to identify common staple items.