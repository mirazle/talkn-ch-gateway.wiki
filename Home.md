# Coding Rules

## 1. Policy

自分ではない、3年後のメンテナーのため。  
For the maintainer after 3 years, not for yourself. 

## 2. Components managed in 3 layers

<img width="1460" alt="359799949-d8bedb2f-d0e4-464d-849d-f85299a15ec9" src="https://github.com/user-attachments/assets/839a46f3-7195-4a0e-8253-dc1f351ad5a9" />

## 3. Build Component

<img width="553" alt="359784834-39673632-3bc4-4e67-b14d-cbcf6b02c863" src="https://github.com/user-attachments/assets/43df5c01-fd02-4bac-829e-e5d6afd66f63" />

- 主観を持たず、必ずパターン化すること(再利用性)
- 通信のロジック、スタイル等はコンポーネントとは切り分けること
- パターン化したコンポーネントには文字列やコンテンツは含めない。Propsで受け渡すこと。
- 適切なレベル(AtomicDesign)や最低限のサイズを保つこと。

- Always pattern components (reusability)
- Patterned components should not contain strings or content. Always pass it through Props.
- Keep appropriate levels (AtomicDesign) and minimum size.

## 4. Sample

<img width="588" alt="359785150-942fc6b0-af72-4f5c-83cd-26ef7f1d1745" src="https://github.com/user-attachments/assets/935eb552-c4a6-4d5d-ba09-bac7b1cd92f0" />

- 分解・順番。
- タグ構造(render)の把握し易さを優先すること。(ロジック、スタイル、イベント等をタグ構造に含めない)
- ファイルが肥大化するようなら、適切なファイル名を付けて外部から読み込む。
- 静的な定義はコンポーネントの外に書く。その都度、読み込まれて不要なメモリ消費が発生してしまう。

- Order and Modulation.
- Priority should be given to ease of understanding of the overall tag structure. (Do not mix logic, styles, events, etc.)
- If the file is bloated, name the file appropriately and load it from outside.
- Static definitions should be written outside the component. Each time they are loaded, unnecessary memory consumption will occur.


## 5. Names 
```
1. File and Folder Naming
General Rules
    Folder Names: Use kebab-case for all folder names.
        Example: src/components, src/utils
    File Names: Use kebab-case for all files except React components and class files.
        Example: src/utils/format-date.ts
    React Components
        Component File Names: Use PascalCase for React component files.
                Example: src/components/Header.tsx
        Component Naming: The file name should match the default exported component name.
                Example: Header.tsx for Header component.
2. Component Naming
    Descriptive Naming: Use descriptive and specific names for components.
        Example: UserProfileCard.tsx instead of Card.tsx
3. Styles and CSS
    Class Names: Use kebab-case for CSS class names.
        Example: .main-container, .button-primary
4. Constants
    Naming Convention: Use SCREAMING_SNAKE_CASE for constants.
        Example: const API_URL = 'https://api.example.com/';
5. Hooks
    Custom Hooks: Prefix custom hooks with use and use camelCase.
        Example: useAuth.ts, useFetchData.ts
6. Types and Interfaces
    TypeScript Types: Use PascalCase for all TypeScript types and interfaces.
        Example: User, Product
    Interface Prefix: Prefix interfaces with I (optional, based on team preference).
       Example: IUser, IProduct
7. Test Files
    Naming Convention: Name test files after the component or function they are testing.
        Example: Header.test.tsx, formatDate.test.ts
8. API Routes
    File Naming: Use kebab-case for API route file names.
        Example: pages/api/get-user.ts
    Descriptive Names: Use clear and descriptive names for API routes.
        Example: pages/api/users/create.ts
9. Utility Functions
    File Naming: Use camelCase for utility function files.
        Example: src/utils/formatDate.ts
    Function Naming: Use camelCase for utility function names.
        Example: formatDate
10. Configuration Files
    Naming Convention: Use the default naming conventions and place them in the root directory.
        Example: tsconfig.json, jest.config.ts, next.config.js
```