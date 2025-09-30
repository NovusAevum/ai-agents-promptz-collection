# TypeScript: Strict & Clean Code Mandate

> Code is written once but read a hundred times. Our types are a binding contract, and we do not tolerate ambiguity. We write code for humans first, computers second.

---

## 1. The Foundation: `tsconfig.json`
All projects MUST enable strict mode. This is the bedrock of type safety and is not up for debate.
```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "forceConsistentCasingInFileNames": true,
    // ... and other strict flags
  }
}



## 2. The any Anti-Pattern: Forbidden
The any type nullifies the benefits of TypeScript and is strictly forbidden in our codebase.

👍 Do: Use unknown for safety
When a type is truly unknown, use unknown and perform type checking before using the variable. This forces safe code.


``TypeScript

function processUnknown(data: unknown) {
  if (typeof data === 'string') {
    console.log(data.toUpperCase()); // Safe: data is known to be a string here
  }
}



👎 Don't: Use any as a shortcut

``TypeScript

// FORBIDDEN - This throws away all type safety
function processAny(data: any) {
  console.log(data.toUpperCase()); // Unsafe: This will crash if data is not a string
}


## 3. Naming Conventions
Interfaces & Types: PascalCase (e.g., interface UserProfile). The I prefix (e.g., IUserProfile) is a legacy pattern and is forbidden.

Functions & Variables: camelCase (e.g., const userProfile).

Enums: PascalCase for the enum name and its members (e.g., enum UserRole { Admin, Editor }).



## 4. Best Practices
Utility Types: Embrace utility types like Pick, Omit, Partial, and Readonly to create new types from existing ones without duplication.

Enums vs. Union Types: Prefer string literal union types for simple, fixed sets of values. Use enums when you need a numeric value or a more complex object.
type Status = 'Pending' | 'Success' | 'Failed'; // Preferred for simplicity

Readonly: Mark properties and array types as readonly whenever they should not be mutated. This prevents a large class of bugs.
const config: Readonly<AppConfig> = { ... };