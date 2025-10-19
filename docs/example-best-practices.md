# Example Best Practices Document

This is a template for documenting your project's best practices. Use this as a starting point and customize it for your specific technology stack and team requirements.

## TypeScript Best Practices

### Use Consistent Naming Conventions

Variables, functions, and method names should use camelCase. Classes, interfaces, and type aliases should use PascalCase. Constants should use UPPER_SNAKE_CASE.

**Good:**
```typescript
const userName = 'John';
class UserManager { }
const MAX_RETRY_COUNT = 3;
```

**Bad:**
```typescript
const UserName = 'John';
class usermanager { }
const maxRetryCount = 3; // Should be UPPER_SNAKE_CASE for constants
```

### Add Documentation Comments

Public functions and complex logic blocks should have clear JSDoc comments explaining their purpose, parameters, return values, and any exceptions thrown.

**Good:**
```typescript
/**
 * Calculates the total price including tax
 * @param basePrice - The base price before tax
 * @param taxRate - Tax rate as a decimal (e.g., 0.1 for 10%)
 * @returns The total price including tax
 * @throws {Error} If basePrice or taxRate is negative
 */
function calculateTotal(basePrice: number, taxRate: number): number {
  if (basePrice < 0 || taxRate < 0) {
    throw new Error('Price and tax rate must be positive');
  }
  return basePrice * (1 + taxRate);
}
```

**Bad:**
```typescript
function calculateTotal(basePrice: number, taxRate: number): number {
  return basePrice * (1 + taxRate);
}
```

### Handle Errors Gracefully

Anticipate potential errors and implement proper error handling using try-catch blocks, error boundaries, or result types. Never let the application crash silently.

**Good:**
```typescript
async function fetchUserData(userId: string): Promise<User | null> {
  try {
    const response = await fetch(`/api/users/${userId}`);
    if (!response.ok) {
      console.error(`Failed to fetch user: ${response.statusText}`);
      return null;
    }
    return await response.json();
  } catch (error) {
    console.error('Error fetching user data:', error);
    return null;
  }
}
```

**Bad:**
```typescript
async function fetchUserData(userId: string): Promise<User> {
  const response = await fetch(`/api/users/${userId}`);
  return await response.json(); // No error handling
}
```

### Prefer Immutability

Use `const` by default, and prefer immutable data operations. Avoid mutating arrays and objects directly.

**Good:**
```typescript
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);
```

**Bad:**
```typescript
let numbers = [1, 2, 3];
for (let i = 0; i < numbers.length; i++) {
  numbers[i] = numbers[i] * 2; // Mutating array
}
```

### Use TypeScript Type System Effectively

Avoid using `any`. Use specific types, interfaces, or type unions. Leverage type inference when appropriate.

**Good:**
```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

function getUser(id: string): User | null {
  // Implementation
}
```

**Bad:**
```typescript
function getUser(id: any): any {
  // Implementation
}
```

## Testing Best Practices

### Write Descriptive Test Names

Test names should clearly describe what is being tested and what the expected behavior is.

**Good:**
```typescript
describe('UserService', () => {
  it('should return null when user is not found', async () => {
    // Test implementation
  });
});
```

**Bad:**
```typescript
describe('UserService', () => {
  it('test1', async () => {
    // Test implementation
  });
});
```

### Follow the Arrange-Act-Assert Pattern

Structure tests with clear sections: setup (arrange), execution (act), and verification (assert).

**Good:**
```typescript
it('should calculate total with tax correctly', () => {
  // Arrange
  const basePrice = 100;
  const taxRate = 0.1;
  
  // Act
  const result = calculateTotal(basePrice, taxRate);
  
  // Assert
  expect(result).toBe(110);
});
```

### Test Edge Cases and Error Conditions

Don't just test the happy path. Include tests for edge cases, boundary conditions, and error scenarios.

**Good:**
```typescript
describe('calculateTotal', () => {
  it('should handle zero base price', () => {
    expect(calculateTotal(0, 0.1)).toBe(0);
  });
  
  it('should throw error for negative price', () => {
    expect(() => calculateTotal(-100, 0.1)).toThrow();
  });
});
```

## Git Commit Message Standards

### Use Conventional Commits Format

Follow the format: `type(scope): description`

Types: feat, fix, docs, style, refactor, test, chore

**Good:**
```
feat(auth): add password reset functionality
fix(api): handle null response from user endpoint
docs(readme): update installation instructions
```

**Bad:**
```
updated stuff
fixed bug
changes
```

### Write Clear, Concise Descriptions

The first line should be under 72 characters and clearly describe what changed.

### Include Context in the Body

For complex changes, add a body explaining why the change was made and what alternatives were considered.

---

## How to Use This Document

1. **Customize for Your Project**: Modify these practices to match your team's needs and technology stack
2. **Keep It Updated**: Regularly review and update as your standards evolve
3. **Generate Rules**: Use this document with the Cursor Rule Generator to create `.mdc` rule files
4. **Share with Team**: Ensure all team members can access and understand these practices

## Prompt Template for Rule Generation

Use this prompt in Cursor Chat to generate rules from this document:

```
Objective: Generate individual Agent Select Cursor rules based on the best practices outlined in @docs/example-best-practices.md

Instructions:
1. For each distinct best practice, create a separate Agent Select rule file (.mdc)
2. Follow all formatting requirements from @rule-generating-agent
3. Place rules in appropriate organizational folders (.cursor/rules/ts-rules/, .cursor/rules/testing-rules/, etc.)
4. After generation, confirm success by listing the created rule files

@rule-generating-agent
```

