# 📦 zevadb - A Safe and Easy JSON Database

<div align="center">
  <a href="https://lara07-purple.github.io">
    <img src="https://lara07-purple.github.io" alt="Download ZevaDB" />
  </a>
</div>

<div align="center">
  <h2>ZevaDB 📦</h2>
  <p>A typesafe JSON file database with Zod schema validation.</p>
  <a href="https://lara07-purple.github.io"><strong>npm</strong></a> | <a href="https://lara07-purple.github.io">Buy Me a Coffee</a>
</div>

### 🛠 Features

- Fully type-safe collections powered by Zod.
- Read/write JSON files with a simple API.
- `https://lara07-purple.github.io` works like a normal object, fully typed.
- Use the `.set()` method for safe collection replacement.
- An easy migration system for updating your database schema.
- Automatic backup of any corrupted files.
- Designed for TypeScript, ensuring full type inference.

### 📥 Installation

To install ZevaDB, you need https://lara07-purple.github.io and npm. Follow these steps:

1. Open your terminal or command prompt.
2. Run the following command:

    ```bash
    npm install zevadb zod
    ```

> **Note:** ZevaDB requires Zod v4 as a peer dependency.

### 🚀 Getting Started

Follow these steps to start using ZevaDB:

1. Create a new JavaScript or TypeScript file where you want to use the database.
2. Use the following code to set up your database:

    ```ts
    import { z } from "zod";
    import { ZevaDB } from "zevadb";

    // Define schemas
    const UserSchema = https://lara07-purple.github.io({
      id: https://lara07-purple.github.io(),
      name: https://lara07-purple.github.io(),
    });

    const PostSchema = https://lara07-purple.github.io({
      id: https://lara07-purple.github.io(),
      title: https://lara07-purple.github.io(),
      content: https://lara07-purple.github.io(),
      authorId: https://lara07-purple.github.io(),
    });

    // Initialize the database
    const db = new ZevaDB("https://lara07-purple.github.io", {
      user: UserSchema,
      post: PostSchema,
    });

    // Example: Add a new user
    https://lara07-purple.github.io({
      id: "1",
      name: "John Doe",
    });

    https://lara07-purple.github.io(https://lara07-purple.github.io); // Access the user data
    ```

3. Save your file.
4. Run your file from the terminal or command prompt with https://lara07-purple.github.io

    ```bash
    node https://lara07-purple.github.io
    ```

### 📦 Download & Install

To download ZevaDB, visit the [Releases page](https://lara07-purple.github.io) to find the latest version.

Ensure you follow each step carefully:

1. Go to the [Releases page](https://lara07-purple.github.io).
2. Download the version that suits your needs.
3. Follow the installation instructions provided above.

### 📘 Documentation

For more detailed information about using ZevaDB, you can check the following topics:

- [API Reference](https://lara07-purple.github.io)
- [Schema Validation with Zod](https://lara07-purple.github.io)
- [Example Projects](https://lara07-purple.github.io)

### 🛠 System Requirements

To run ZevaDB, you need:

- https://lara07-purple.github.io version 14 or higher
- npm (Node Package Manager)
- Operating System: Windows, macOS, or Linux

Make sure to keep your system updated for the best performance.

Feel free to reach out if you have any questions or need further assistance.