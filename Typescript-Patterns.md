## Union types instead of enums
The general consensus is to use union types of string literals instead of enums:

```typescript
type ENVIRONMENT = 'PROD' | 'UAT' | 'DEV'
```