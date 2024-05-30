### Character Endpoint

- **GET /character**
  - **Description**: Retrieve all characters.
  - **Response**: JSON array of character objects.

- **GET /character/{id}**
  - **Description**: Retrieve a specific character by ID.
  - **Parameters**:
    - `id` (path) - The ID of the character.
  - **Response**: JSON object of the character.

- **GET /character/item-class/{class}**
  - **Description**: Retrieve characters by item class.
  - **Parameters**:
    - `class` (path) - The item class.
  - **Response**: JSON array of character objects.

- **POST /character**
  - **Description**: Create a new character.
  - **Request Body**: JSON object with character details.
  - **Response**: JSON object of the created character.

- **PUT /character/{id}**
  - **Description**: Update a character by ID.
  - **Parameters**:
    - `id` (path) - The ID of the character.
  - **Request Body**: JSON object with updated character details.
  - **Response**: JSON object of the updated character.

- **DELETE /character/{id}**
  - **Description**: Delete a character by ID.
  - **Parameters**:
    - `id` (path) - The ID of the character.
  - **Response**: Success message.

- **PATCH /character/{id}/items**
  - **Description**: Update item status or delete items from the character.
  - **Parameters**:
    - `id` (path) - The ID of the character.
  - **Request Body**: JSON object with item updates.
  - **Response**: Success message.

### Magic Item Endpoint

- **GET /magic_item/random**
  - **Description**: Retrieve a random item or multiple items by rank or random exclusion.
  - **Response**: JSON array of item objects.

- **GET /magic_item**
  - **Description**: Retrieve items by name (partial match allowed).
  - **Parameters**:
    - `name` (query) - The name of the item.
  - **Response**: JSON array of item objects.

- **POST /magic_item**
  - **Description**: Create a new item (via CSV upload or structured POST request).
  - **Request Body**: JSON object with item details or CSV file.
  - **Response**: JSON object of the created item.

- **PUT /magic_item**
  - **Description**: Update items (via CSV or individually).
  - **Request Body**: JSON object with updated item details or CSV file.
  - **Response**: JSON object of the updated item.

- **DELETE /magic_item/{id}**
  - **Description**: Delete an item by ID.
  - **Parameters**:
    - `id` (path) - The ID of the item.
  - **Response**: Success message.

### Character Inventory Endpoint

- **GET /inventory/{character_id}**
  - **Description**: Retrieve items by character, status, and date.
  - **Parameters**:
    - `character_id` (path) - The ID of the character.
  - **Response**: JSON array of character-item objects.

- **GET /inventory/magic_item/{item_id}**
  - **Description**: Retrieve characters by item.
  - **Parameters**:
    - `item_id` (path) - The ID of the item.
  - **Response**: JSON array of character IDs.

- **GET /inventory**
  - **Description**: Retrieve all character items.
  - **Response**: JSON array of character-item objects.

- **POST /inventory**
  - **Description**: Create a new character-item entry.
  - **Request Body**: JSON object with character-item details.
  - **Response**: JSON object of the created character-item entry.

- **PUT /inventory/{id}**
  - **Description**: Update a character-item entry by ID.
  - **Parameters**:
    - `id` (path) - The ID of the character-item entry.
  - **Request Body**: JSON object with updated character-item details.
  - **Response**: JSON object of the updated character-item entry.

- **DELETE /inventory/{id}**
  - **Description**: Delete a character-item entry by ID.
  - **Parameters**:
    - `id` (path) - The ID of the character-item entry.
  - **Response**: Success message.