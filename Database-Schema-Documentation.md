### Character Table

- **Table Name**: `characters`
- **Columns**:
  - `id` (UUID, Primary Key): Unique identifier for the character.
  - `name` (String): Name of the character.
  - `class` (Enum): Class of the character.
  - `level` (Integer): Level of the character.
  - `created_at` (Timestamp): Timestamp when the character was created.
  - `updated_at` (Timestamp): Timestamp when the character was last updated.

### Equipment Table (WIP/Proposed)

- **Table Name**: `equipment`
- **Columns**:
  - `id` (UUID, Primary Key): Unique identifier for the equipment.
  - `name` (String): Name of the equipment.
  - `cost` (Integer): cost of the equipment in gold(gp).
  - `weight` (Integer): weight of the equipment in pounds(lbs).
  - `attributes` (Enum): Type of the equipment (e.g., piercing, slashing, radiant, etc.).
  - `tags` (Array of Enums or Foreign Keys): tags for the equipment.(e.g., instrument, utility, consumable, etc.)
  - `created_at` (Timestamp): Timestamp when the equipment was created.
  - `updated_at` (Timestamp): Timestamp when the equipment was last updated.

### Magic Item Table

- **Table Name**: `magic_items`
- **Columns**:
  - `id` (UUID, Primary Key): Unique identifier for the item.
  - `name` (String): Name of the item.
  - `type` (Enum): Type of the item (e.g., ring, armor, wondrous item, etc.).
  - `attunement` (Boolean): Whether the item requires attunement.
  - `rarity` (Enum): Rank or rarity of the item.
  - `tags` (Array of Enums or Foreign Keys): tags for the item.(e.g., wizard, utility, jewelry, etc.)
  - `magic_bonus` (Enum): Bonus given by the item.
  - `created_at` (Timestamp): Timestamp when the item was created.
  - `updated_at` (Timestamp): Timestamp when the item was last updated.

### Character Items Table

- **Table Name**: `character_inventory`
- **Columns**:
  - `id` (UUID, Primary Key): Unique identifier for the character-item entry.
  - `character_id` (UUID, Foreign Key): The ID of the character.
  - `item_id` (UUID, Foreign Key): The ID of the item.
  - `status` (Enum): Status of the item (e.g., equipped, stored, lost).
  - `quantity` (Integer): Number of items (useful for stackable items like potions).
  - `acquired_from` (String): How or where the item was acquired (e.g., loot, purchase).
  - `acquired_date` (Timestamp): When the item was acquired.
  - `notes` (String): Notes on where and when the item was acquired.
  - `created_at` (Timestamp): Timestamp when the character-item entry was created.
  - `updated_at` (Timestamp): Timestamp when the character-item entry was last updated.