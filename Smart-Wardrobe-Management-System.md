## Introduction
The Smart Wardrobe Management System is a console-based application developed in Kotlin, designed to efficiently manage user profiles and their respective wardrobes. This system facilitates operations like creating and managing user accounts, adding, updating, and deleting clothing items from the wardrobe, and suggesting outfits based on various criteria.

## System Overview
The system is modular, comprising several Kotlin files, each serving a distinct purpose:

- **UserAPI.kt**: Manages user-related operations.
- **WardrobeAPI.kt**: Handles wardrobe-related functionalities.
- **User.kt**: Defines the User model.
- **Wardrobe.kt**: Represents the wardrobe structure and functionalities.
- **Clothing.kt**: (Content not available; assumed to define the Clothing model.)
- **PersistenceManager.kt**: Responsible for data persistence.
- **OutfitSuggester.kt**: Provides outfit suggestions.
- **JsonUtil.kt**: Assumed to handle JSON-related operations.
- **ScannerInput.kt**: Manages console inputs.
- **ConsoleView.kt**: Controls the console-based user interface.

## Module Descriptions

### UserAPI
- **Purpose**: Handle all user-related actions, such as creating, deleting, and authenticating users.
- **Key Functions**:
  - `createUser`: Registers a new user.
  - `deleteUser`: Removes a user from the system.
  - `findUser`: Retrieves user information.
  - `authenticateUser`: Verifies user credentials.
  - `updateUser`: Updates user details.

### WardrobeAPI
- **Purpose**: Manage wardrobe operations including adding, updating, and deleting clothing items.
- **Key Functions**:
  - `addClothingToWardrobe`: Adds a new clothing item.
  - `updateClothingInWardrobe`: Updates existing clothing details.
  - `deleteClothingFromWardrobe`: Removes a clothing item.
  - `getAllClothing`: Lists all clothing items.
  - `getClothingById`: Retrieves a specific clothing item.
  - `setWardrobe`: Assigns a new wardrobe to the user.

### User
- **Purpose**: Define the User entity with attributes and functionalities.
- **Key Functions**:
  - `checkPassword`: Verifies user's password.
  - `getWardrobe`: Retrieves the user's wardrobe.

### Wardrobe
- **Purpose**: Represent and manage a collection of clothing items.
- **Key Functions**:
  - `addClothing`: Adds a new item.
  - `updateClothing`: Updates an existing item.
  - `deleteClothing`: Deletes an item.
  - `getAllClothing`: Lists all items.
  - `getClothesByType`: Retrieves items by type.

### PersistenceManager
- **Purpose**: Handle saving, loading, and deleting user data.
- **Key Functions**:
  - `saveUserData`: Stores user data.
  - `loadUserData`: Loads user data.
  - `deleteUserData`: Deletes user data.

### OutfitSuggester
- **Purpose**: Suggest outfits based on wardrobe content and criteria like current month.
- **Key Functions**:
  - `suggestOutfit`: Provides outfit suggestions.

### ScannerInput
- **Purpose**: Handle user inputs from the console.
- **Key Functions**:
  - Various functions to read integers, doubles, strings, and characters.

### ConsoleView
- **Purpose**: Manage the application's user interface in the console.
- **Key Functions**:
  - `startApplication`: Initiates the application.

## Usage Instructions
1. **Starting the Application**: Run `ConsoleView.kt` to initiate the program.
2. **User Management**: Create, update, and authenticate users through `UserAPI`.
3. **Wardrobe Management**: Use `WardrobeAPI` to add, update, or delete clothing items.
4. **Outfit Suggestions**: Utilize `OutfitSuggester` for recommendations.
5. **Data Persistence**: Rely on `PersistenceManager` for saving and retrieving user data.

## Conclusion
This system offers a comprehensive solution for managing a digital wardrobe. It's designed with modularity and ease of use in mind, ensuring a smooth user experience while providing robust wardrobe management functionalities.
