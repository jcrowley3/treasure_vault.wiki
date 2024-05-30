### Table Schema Documentation

#### Character Table

- **Table Name**: `characters`
- **Columns**:
  - `id` (UUID, Primary Key): Unique identifier for the character.
  - `name` (String): Name of the character.
  - `class` (Enum): Class of the character.
  - `level` (Integer): Level of the character.
  - `created_at` (Timestamp): Timestamp when the character was created.
  - `updated_at` (Timestamp): Timestamp when the character was last updated.

#### Item Table

- **Table Name**: `items`
- **Columns**:
  - `id` (UUID, Primary Key): Unique identifier for the item.
  - `name` (String): Name of the item.
  - `rank` (Enum): Rank or rarity of the item.
  - `attunement` (Boolean): Whether the item requires attunement.
  - `class_requirements` (Array of Enums or Foreign Key): Class-specific requirements for the item.
  - `type` (Enum): Type of the item (e.g., ring, armor, wand, etc.).
  - `created_at` (Timestamp): Timestamp when the item was created.
  - `updated_at` (Timestamp): Timestamp when the item was last updated.

#### Character Items Table

- **Table Name**: `character_items`
- **Columns**:
  - `id` (UUID, Primary Key): Unique identifier for the character-item entry.
  - `character_id` (UUID, Foreign Key): The ID of the character.
  - `item_id` (UUID, Foreign Key): The ID of the item.
  - `status` (Enum): Status of the item (e.g., equipped, stored, lost).
  - `notes` (String): Notes on where and when the item was acquired.
  - `created_at` (Timestamp): Timestamp when the character-item entry was created.
  - `updated_at` (Timestamp): Timestamp when the character-item entry was last updated.